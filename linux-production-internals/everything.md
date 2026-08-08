Linux Production Internals. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/high-level-lesson.md)
5. [Processes And Threads](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/lessons/L01-processes-and-threads.md)
6. [Proc As An Api](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/lessons/L02-proc-as-an-api.md)
7. [Scheduler And Load](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/lessons/L03-scheduler-and-load.md)
8. [File Descriptors And Limits](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/lessons/L04-file-descriptors-and-limits.md)
9. [Epoll And Event Loops](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/lessons/L05-epoll-and-event-loops.md)
10. [Memory In Production](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/lessons/L06-memory-in-production.md)
11. [Signals And Graceful Shutdown](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/lessons/L07-signals-and-graceful-shutdown.md)
12. [Cgroups And Containers](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/lessons/L08-cgroups-and-containers.md)
13. [The 3am Tool Belt](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/lessons/L09-the-3am-tool-belt.md)
14. [Perf Flamegraphs And Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/lessons/L10-perf-flamegraphs-and-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/linux-production-internals/dictionary.md)


Part 1. Index.

Linux Production Internals.
What a Linux box is actually doing when your service is in trouble, and how to find out.

The ladder.
The Process Spotter
The Source Reader
The Load Decoder
The Descriptor Accountant
The Multiplexer
The Memory Realist
The Graceful Operator
The Container Warden
The Incident Responder
The Systems Profiler

Reference.
Rubric, rate yourself 1 10
Concepts, the route up
Dictionary, every term
Tools, the instrument panel
Debug, the debugging playbook
High level lesson, the whole guide as one file


Part 2. Rubric.

Linux Production Internals, Rate Yourself 1 10.
Read each level top to bottom. Your level is the highest one where every descriptor is true without hedging. Be honest, this guide is about what you can do at 3am with a pager going off, not what you once read. (Theory lives in the operating systems guide; this ladder is the production layer.)

Level 1, The Process Spotter.
You know a process is a running program with a PID, and you can find one with without looking up the flags.
You can explain the difference between a process and a thread in one sentence.
You know kill sends a signal rather than always destroying things, even if you only ever use it with the default.

Level 2, The Source Reader.
You know that top, ps, and friends are just readers of, and you have actually catted files like or yourself.
You can find a process's command line, environment, and working directory from without a tool.
You can read a ps state column and say what R, S, D, and Z mean.

Level 3, The Load Decoder.
You can decode on a 4 core box: what the three numbers are, what counts toward them on Linux (runnable and uninterruptible), and whether this box is CPU bound or possibly stuck on I/O.
You can explain qualitatively how the CFS scheduler decides who runs next (fair share of virtual runtime, per CPU run queues) without pretending to know the exact math.
You can read the line in top and form a hypothesis from it.

Level 4, The Descriptor Accountant.
You know that files, sockets, pipes, and timers are all file descriptors, and that "too many open files" (EMFILE) is a limit problem, not a disk problem.
You can check a process's fd count and limit  and raise the limit at the right layer (ulimit, systemd, container).
You have used lsof (or ) to answer "what does this process actually have open?" during a real leak hunt.

Level 5, The Multiplexer.
You can explain why one nginx worker or one Node process can hold 10,000 connections: non blocking sockets plus epoll wait, not one thread per connection.
You know what the event loop actually is under Node, a loop around epoll, and therefore why CPU heavy work stalls every connection at once.
You can say what level triggered vs edge triggered means and why it matters for the code that consumes readiness.

Level 6, The Memory Realist.
You never panic at "free" memory being low, you know the page cache is reclaimable and read the available column instead.
You can explain RSS vs virtual size and why a JVM or Node process "using 30GB VIRT" may be fine.
You know what the OOM killer is, why it exists (overcommit), where its verdict lands (dmesg), and how oom score shapes who dies.
You have a working position on swap in production and can defend it.

Level 7, The Graceful Operator.
You can walk the full graceful shutdown story: SIGTERM arrives, stop accepting, drain in flight work, exit, and what happens when the grace period ends in SIGKILL.
You know SIGKILL and SIGSTOP cannot be caught, and why a process in D state ignores even SIGKILL.
You know the PID 1 trap in containers: why signals never reach your app, why zombies pile up, and how an init shim or proper handling fixes it.

Level 8, The Container Warden.
You can explain how a container "limit" actually works: cgroups v2 controllers, memory.max leading to reclaim then OOM kill, cpu.max leading to throttling, not a smaller machine.
You can diagnose the classic symptom pair: container OOMKilled (exit 137) vs CPU throttling (slow but alive), and know where to look for each (memory.events, cpu.stat).
You know why a runtime inside a container can misread the host's CPU/memory and what that does to thread pools and heap sizing.

Level 9, The Incident Responder.
Given a vague "the service is slow," you run a methodical sweep (USE style: utilization, saturation, errors) instead of guessing, and each tool you reach for answers a question you formed first.
You can read strace output on a live process and identify what syscall it is stuck in; you know strace's overhead cost and when not to use it.
You can use ss to read socket states (listen backlog, retransmits, TIME WAIT piles) and iostat to separate "disk busy" from "disk saturated."

Level 10, The Systems Profiler.
You can capture a CPU profile with, render a flame graph, and read it correctly (width is time, not call order; plateaus are where the CPU lives).
You choose the observation layer deliberately, counters, /proc, strace, perf, matching overhead and resolution to the question, and you know what each one cannot see.
People bring you the weird ones: you have diagnosed problems that spanned layers (app + kernel + cgroup + disk) and can teach the reasoning, not just the fix.
You know when the answer is not a tool at all: capacity, architecture, or "this box is fine, look elsewhere."


Part 3. Concepts.

Linux Production Internals, The Route Up.
Ten rungs from "what's a PID" to reading flame graphs at 3am. This is the applied OS ladder, the operating systems guide covers theory; this one covers what the box is actually doing in production and how to interrogate it. Canon references: Brendan Gregg, Systems Performance; Michael Kerrisk, The Linux Programming Interface.

Each rung assumes only the rungs below it. Self place with rubric.md first, then climb from your level.

Rung 1, The Process Spotter.

Concepts: what a process is (program + PID + memory + fds), process vs thread, fork/exec, parent/child and the process tree, process states (R/S/D/Z), zombies and orphans, and kill basics.

Handle: A process is a running program wearing a numbered jersey; threads are teammates sharing the same jersey's locker.

Lesson: L01, Processes and Threads

Rung 2, The Source Reader.

Concepts: /proc as the kernel's API, everything the tools show you comes from files; (status, cmdline, environ, cwd, fd/, limits, stack), system wide files (meminfo, loadavg, stat, sys/), why reading /proc directly beats tools when tools lie or are missing.

Handle: top and ps are just fancy cats of /proc, learn the source and no missing tool can blind you.

Lesson: L02, /proc as an API

A slice of what actually looks like, the numbers top and ps are reading:

Rung 3, The Load Decoder.

Concepts: the CFS scheduler qualitatively (fair share of virtual runtime, per CPU run queues, preemption), nice values, context switches (voluntary vs involuntary), load average decoded, the 1/5/15 windows, runnable plus uninterruptible (D state) on Linux, dividing by core count, in top, what "high load, idle CPU" means.

Handle: Load average is the checkout line, not the cashier's speed, and on Linux it counts people frozen mid transaction too.

Lesson: L03, The Scheduler and Load Average

Rung 4, The Descriptor Accountant.

Concepts: the fd table, files, sockets, pipes, timers, eventfds are all fds; soft vs hard limits, RLIMIT NOFILE, EMFILE ("too many open files"), where limits are set at each layer (ulimit / systemd LimitNOFILE / container), counting fds via, lsof for leak hunts, fd leaks as a slow death failure mode.

Handle: Everything is a file descriptor, and the box only prints so many tickets, leaks don't crash you today, they bankrupt you Thursday.

Lesson: L04, File Descriptors and Their Limits

Checking a running process's actual enforced limit, not the config file's claim:

That's soft 1024 / hard 4096, the number that actually governs the process right now, whatever reports in a fresh shell.

Rung 5, The Multiplexer.

Concepts: blocking vs non blocking I/O, the thread per connection dead end and C10K, readiness vs completion, epoll (epoll create/ctl/wait), level triggered vs edge triggered, how nginx workers and Node's event loop (libuv over epoll) hold thousands of sockets, why CPU bound work stalls every connection, listen backlog and accept queues.

Handle: epoll is one doorman watching ten thousand doorbells, Node and nginx are just loops asking "who rang?"

Lesson: L05, epoll and the Event Loops

The shape of the syscall trio underneath every one of those event loops:

One epfd watches thousands of registered sockfds; epoll wait returns only the ones that are actually ready, the doorman only wakes you for doorbells that rang.

Rung 6, The Memory Realist.

Concepts: virtual memory vs RSS, page faults (minor/major), the page cache and why "free" memory looks low ("available" is the truth column), buffers/cache reclaim, overcommit and why the OOM killer exists, oom score and adjusting it, reading the OOM verdict in dmesg, swap and swappiness, the honest production tradeoff.

Handle: Linux hoards free RAM as cache on purpose, unused memory is wasted memory, and "available" is the only number that tells the truth.

Lesson: L06, Memory in Production

Why free panics people and available doesn't, the same box, two readings:

"free" says 412Mi and looks like an emergency; "available" says 12Gi because most of that 13Gi buff/cache is reclaimable on demand. And the kernel's verdict when it isn't reclaimable fast enough:

Rung 7, The Graceful Operator.

Concepts: signals as the kernel's tap on the shoulder, SIGTERM/SIGINT/SIGHUP/SIGKILL/SIGSTOP, catchable vs uncatchable, default dispositions, the graceful shutdown sequence (stop accepting, drain in flight, release, exit) and the SIGKILL deadline, D state processes ignoring SIGKILL, the PID 1 problem in containers (default dispositions vanish, zombies accumulate) and init shims, signal handling in Node.

Handle: SIGTERM is "last call, finish your drink"; SIGKILL is the lights coming on, write servers that leave politely at last call.

Lesson: L07, Signals and Graceful Shutdown

A process has exactly one shutdown state at a time, the grace period is the only window where it controls its own exit.

The handler that makes the left branch possible instead of the box always taking SIGKILL:

Rung 8, The Container Warden.

Concepts: cgroups v2, the unified hierarchy, controllers (cpu, memory, io, pids), memory.max becomes reclaim pressure becomes cgroup OOM kill (exit 137), cpu.max quota becomes throttling (slow, not dead), reading memory.events / memory.stat / cpu.stat, PSI (pressure stall information), why containers are cgroups + namespaces (not small machines), runtimes misreading host CPU/RAM and the thread pool/heap sizing trap.

Handle: A container isn't a smaller computer, it's the same computer with your process on a strict allowance, and the kernel is the accountant.

Lesson: L08, cgroups v2 and How Containers Limit Resources

What those controller files actually contain, the numbers the kernel is enforcing, not an abstraction:

cpu.max here reads "50000 100000", 50ms of CPU time allowed per 100ms period, a hard half core quota. memory.events shows: the cgroup, not the host, pulled the trigger.

Hitting the limit doesn't kill you immediately, reclaim is tried first, and only its failure ends in the OOM kill.

Rung 9, The Incident Responder.

Concepts: the 3am method, question first, tool second; USE (utilization, saturation, errors) as the sweep; the tool belt with "what the output actually tells you": top/htop (where is the pressure), ps (who and in what state), strace (what syscall is it stuck in, and its heavy overhead), lsof (what is it holding), ss (socket states, backlogs, retransmits, TIME WAIT piles), iostat (busy vs saturated disks, await vs util), correlating layers instead of tool hopping.

Handle: Tools don't find problems, questions do; every command you type should be an experiment with a predicted answer.

Lesson: L09, The 3am Tool Belt

Rung 10, The Systems Profiler.

Concepts: /report, sampling vs tracing, building and reading flame graphs (width = time on CPU, plateaus = hot spots, not call order), on CPU vs off CPU analysis, choosing the observation layer (counters becomes /proc becomes strace becomes perf) by overhead and resolution, knowing each tool's blind spots, cross layer diagnosis (app + kernel + cgroup + disk), and the architect's judgment call: when the fix is capacity or design, not a faster function.

Handle: A flame graph is a census of where the CPU actually lives, profile before you optimize, or you're renovating rooms nobody enters.

Lesson: L10, perf, Flame Graphs, and Judgment

Every term above is defined in dictionary.md.


Part 4. High Level Lesson.

Linux Production Internals, The Complete Mini Course.
Ten rungs, one file: from "what's a PID" to reading a flame graph at 3am with a pager going off. This is the applied half of the OS, not the theory of how a scheduler is proven correct, but what the box is doing right now and how you interrogate it. Read straight through once, then keep it open during an incident and jump to the rung that matches your symptom.

This file stands alone, no other file needs to be open to read it. It exists at./rubric.md (self placement) and links out to the individual lessons at through for anyone who wants to go deep on one rung. Canon references throughout: Brendan Gregg, Systems Performance; Michael Kerrisk, The Linux Programming Interface.

Every rung assumes everything below it. If Rung 6 is confusing, the fix is usually to go re read Rung 2 and Rung 3, not to push forward.

Part 1, Rung 1: The Process Spotter.

Tier: 1 of 10
Lesson handle: A process is a running program wearing a numbered jersey; threads are teammates sharing the same jersey's locker.

Intuition.

Every program that runs on Linux becomes a process the instant it starts, and the kernel hands it a jersey number, the PID. That's the whole idea: a process is not the file on disk ( is just static bytes), it's the file in motion, loaded into memory, given a stack, given open files, given a number the rest of the system uses to talk about it. Threads are what happens when one process wants several things happening at once without paying for a second full setup: they share the same memory, the same open files, the same jersey, they're teammates in the same locker room, each running their own play but pulling gear from the same locker.

What's actually happening.

fork is how new processes are born: the kernel clones the calling process's address space (copy on write, so it's cheap until either side writes), duplicates its file descriptor table, and hands the child a new PID. Usually the very next thing the child does is exec, replace its own memory image with a different program entirely. That fork then exec pair is the mechanism behind every shell command you've ever run: your shell forks, the child execs ls, the parent waits.

Every process has a parent (except PID 1, which the kernel starts directly), and the parent/child relationships form a tree you can see with pstree. Processes move through states: R (running or ready to run), S (sleeping, interruptible, waiting on something like a timer or input), D (uninterruptible sleep, waiting on the kernel itself, usually I/O, and it will not respond to signals while there), and Z (zombie, the process has exited but its parent hasn't collected the exit status yet, so the kernel keeps a corpse sized stub around). A zombie that never gets reaped is a bug in the parent, not a leak in the traditional sense, it's holding a PID slot and an entry, nothing more. An orphan is a process whose parent died first; init (or whatever process 1 is) adopts it and becomes responsible for reaping it when it exits.

kill is badly named, it doesn't kill, it sends a signal, and which signal is your choice. sends SIGKILL (Rung 7 covers why that one is special and unstoppable); with no flag sends SIGTERM, a polite request. lists every signal number and name if you forget one at 3am.

The workflow (copy this).

Read the STAT column in output: S is the common resting state, R means it's on CPU or ready to be, D means stuck in the kernel, a suffix means high priority, a means it's in the foreground process group of its terminal.

Produce the artifact.

Pick any long running process on a box you have access to. Run, note its PID and STAT, then run to see its children. Write one sentence explaining, in your own words, the difference between that process and one of its threads (check to see thread rows, or for the raw thread directory).

Pitfalls.
Treating kill as a violent act by default, the default signal is SIGTERM, not SIGKILL, and a well behaved program can catch it and shut down cleanly.
Confusing "no CPU usage" with "not running", an S state process idling on a socket is completely alive.
Assuming a zombie is consuming memory or CPU, it isn't; it's a dead process whose exit status hasn't been collected, which is a parent side bug, not a resource leak.

Terms used.

PID, fork, exec, parent/child, process tree, process state (R/S/D/Z), zombie, orphan, signal, ps, kill.

Going deeper.

L01, Processes and Threads

Part 2, Rung 2: The Source Reader.

Tier: 2 of 10
Lesson handle: top and ps are just fancy cats of /proc, learn the source and no missing tool can blind you.

Intuition.

is not a real filesystem holding real files on disk, it's the kernel's internal state, rendered on the fly as directories and files the moment you read them. Every tool you've ever trusted, top, ps, free, lsof, is, underneath, just opening files in and formatting the numbers nicely. That means when a tool is missing (a stripped down container image with no ps installed), lying (a container unaware tool reporting host stats), or simply not asking the specific question you have, you can go straight to the source it would have read anyway.

What's actually happening.

Every running process gets its own directory, containing dozens of files, each one answering a narrow question:
status, human readable state, memory (VmRSS, VmSize), PPid, thread count, voluntary vs involuntary context switch counts.
cmdline, the exact argv the process was launched with (null byte separated).
environ, its environment variables (null byte separated; requires permission).
cwd, a symlink to its current working directory., a directory of symlinks, one per open file descriptor, pointing at what each one actually is.
limits, the enforced, currently active resource limits for that specific process.
stack, the kernel side call stack, useful when a process is stuck inside the kernel.

Beyond individual processes there are system wide files: (Rung 6 lives here), (Rung 3), (aggregate CPU/interrupt counters since boot), and the tree, which is both readable and writable, it's the live control panel for kernel tunables.

Here's a real slice of, the exact numbers top and ps are reading and reformatting:

voluntary ctxt switches climbing means the process is politely yielding (blocking on I/O, calling sleep); nonvoluntary ctxt switches climbing means the scheduler is preempting it mid work because something else needed the CPU more urgently. That ratio, read cold with no other tool, tells you whether a process is I/O bound or fighting for CPU time.

The workflow (copy this).

If two reads of the same file, a few seconds apart, show different numbers, that's a rate, not a snapshot, and rates are where leaks and thrash reveal themselves. Diffing across two timestamps is the single fastest fd leak check that exists (Rung 4).

Produce the artifact.

Pick a running process. Read its, and, without using ps, top, or lsof at all. Write down what you learned about the process from raw alone.

Pitfalls.
Assuming files persist like normal files, they're generated on read; there's nothing to "corrupt" and nothing to back up.
Not knowing requires matching UID (or root) to read, a permission denied there is expected, not broken.
Forgetting numbers are a point in time read with zero history, you have to sample twice yourself to see a trend.

Terms used.

filesystem, status, cmdline, environ, limits, voluntary/involuntary context switches.

Going deeper.

L02, /proc as an API

Part 3, Rung 3: The Load Decoder.

Tier: 3 of 10
Lesson handle: Load average is the checkout line, not the cashier's speed, and on Linux it counts people frozen mid transaction too.

Intuition.

Load average is one of the most misread numbers in all of operations. It is not "percent CPU used." It's a running average of how many processes were runnable, wanting the CPU, whether or not they got it, plus, uniquely on Linux, how many were stuck in uninterruptible sleep (D state, usually waiting on disk or NFS). Picture a checkout line: load average counts everyone standing in line, whether they're actively being rung up or just waiting their turn. A high number doesn't tell you the cashier is slow, it tells you the line is long, and you have to look closer to know why.

What's actually happening.

The three numbers in are exponentially weighted averages over the last 1, 5, and 15 minutes. Rising then falling (8.12 becomes 6.03 becomes 2.41 read right to left as older to newer is backwards, it's 1 min, 5 min, 15 min left to right) tells you whether pressure is building or easing. To judge whether a load average is "high," divide by the core count: a load of 8 on a 4 core box means, on average, twice as many runnable or D state tasks as there were cores to run them, real queueing. A load of 8 on a 32 core box is nothing.

The CFS (Completely Fair Scheduler) is what decides who actually gets the CPU among the runnable set. Qualitatively: every runnable task accumulates "virtual runtime" while it executes, and CFS always picks the task with the least accumulated virtual runtime next, so no task can hog the CPU forever, and the scheduling stays fair without anyone needing a fixed time slice. Each CPU core has its own run queue, and the kernel periodically rebalances tasks across cores so no core sits idle while another is stacked. nice values bias this: a lower nice value gets more virtual runtime credit per real second, i.e., runs more often relative to its peers.

The critical Linux specific fact: load average counts D state processes, not just runnable ones. That means a box can show a terrifying load average of 40 while every core sits at 0% CPU utilization, because forty processes are all frozen waiting on a stuck disk or a hung NFS mount, not competing for compute at all. This is the classic "high load, idle CPU" trap, and it's why load average alone is never the full diagnosis, it's the first clue, not the verdict.

Both the D box and the R queued box count toward Linux's load average, that's the whole trap in one picture.

The other window into this is top's CPU state line: (user space code running), (kernel/syscall overhead), (CPU idle specifically because it's waiting on I/O to complete), (truly idle). High with high load average confirms the D state theory instantly; high means your own code is the bottleneck and it's time to profile (Rung 10), not blame the disk.

The workflow (copy this).

8.12 load on a 4 core box (nproc says 4) is 2x oversubscribed, and at 79.0 with at 12.4 confirms it's I/O queueing, not a CPU bound app. Next stop: iostat (Rung 9), not perf.

Produce the artifact.

On any box, run and nproc together, compute load per core, then run top once and read only the header line. Write one sentence stating whether the box looks CPU bound, I/O bound, or fine, and which single number told you that.

Pitfalls.
Reading load average as a CPU percentage, it isn't one, and it isn't capped at the core count the way a percentage would be.
Panicking at a raw load number without dividing by nproc first.
Ignoring, a high load average with high and high is a disk story, not a CPU story, and no code optimization fixes it.

Terms used.

CFS, virtual runtime, run queue, nice, load average (1/5/15), D state contribution to load.

Going deeper.

L03, The Scheduler and Load Average

Part 4, Rung 4: The Descriptor Accountant.

Tier: 4 of 10
Lesson handle: Everything is a file descriptor, and the box only prints so many tickets, leaks don't crash you today, they bankrupt you Thursday.

Intuition.

On Linux, "file descriptor" is a much bigger category than "file." An open regular file is one, but so is a TCP socket, a pipe, a timer, an eventfd, a directory handle, anything the kernel hands you a small integer to refer to later is a file descriptor. Every process gets a table of them, and that table has a ceiling. When you hit the ceiling, open (or socket, or accept) starts failing with EMFILE, "too many open files", which is a limit problem, not a disk full problem, and the two get confused constantly.

What's actually happening.

Limits exist in pairs: a soft limit, which is what actually governs the process right now and which the process itself can raise (up to the hard ceiling), and a hard limit, which only a privileged process can raise. These get set at multiple layers, and the lowest one wins: the shell's, a systemd unit's, a container runtime's own fd limit, sometimes a login shell PAM limit on top of all of it. A generous in your shell config means nothing if the systemd unit that actually launches the service caps it at 1024.

The fd table itself is fully inspectable, every open descriptor for a process is a symlink in, and the symlink target tells you what it's pointing at:

Counting entries  and watching that count over time is how you catch a leak in progress, a connection pool that never closes its sockets, a logger that reopens the same file every write instead of holding one handle. And checking the limit that's actually enforced right now, not what a config file claims, is one cat away:

Soft 1024, hard 4096, that's the number governing this process right now, no matter what a fresh shell's reports elsewhere.

lsof is the other tool for this: it enumerates every fd for every process system wide (or filtered to one process, one file, one port), which is how you answer "what does this process actually have open" during a real leak hunt, or "who is holding this port."

Fd leaks are a slow death failure mode, and that's what makes them dangerous, the process runs fine for days, RSS looks stable, CPU is normal, and then one Thursday it silently starts refusing new connections or new file opens because it quietly ran out of tickets.

The workflow (copy this).

A climbing count with no corresponding traffic increase is your leak, confirmed without needing lsof at all. Once confirmed, (or ) tells you what kind is climbing, mostly entries means a connection pool isn't returning connections; the same regular file path repeated many times means a logger reopening on every write instead of holding a handle.

Produce the artifact.

Pick a running server process. Run and. State the soft limit, the current count, and how much headroom is left before EMFILE.

Pitfalls.
Treating EMFILE as a disk space error, it's purely a descriptor table ceiling, unrelated to free disk.
Raising in a shell and assuming the change reaches a systemd managed service, it doesn't; the unit file's own governs that process.
Not distinguishing soft from hard limit, the soft limit is what bites you first, and it's often set far below the hard ceiling on purpose (as headroom the process can claim if it asks).

Terms used.

File descriptor, fd table, RLIMIT NOFILE, soft/hard limit, EMFILE, ulimit, LimitNOFILE, lsof.

Going deeper.

L04, File Descriptors and Their Limits

Part 5, Rung 5: The Multiplexer.

Tier: 5 of 10
Lesson handle: epoll is one doorman watching ten thousand doorbells, Node and nginx are just loops asking "who rang?"

Intuition.

The naive way to serve many clients is one thread per connection, but threads are expensive (stack memory, context switch overhead), and the scheduler starts choking well before you reach ten thousand of them. This is the classic C10K problem: how do you hold ten thousand concurrent connections without ten thousand threads? The answer the kernel provides is epoll: register a pile of sockets once, then ask a single question, "which of these are actually ready?", and get back only the ones with something to do. It's one doorman standing at a panel of ten thousand doorbells, who only tells you which ones just rang, instead of ten thousand people each standing at their own door waiting.

What's actually happening.

Blocking I/O means a call like read doesn't return until data is available, the calling thread is frozen the whole time. Non blocking I/O means the same call returns immediately, either with data or with an "nothing ready yet" error, and the caller has to ask again later. Asking "is it ready yet?" in a tight loop (polling) wastes CPU; epoll inverts it, you register interest once, then block efficiently in epoll wait, and the kernel wakes you the instant something in your registered set changes state.

The syscall trio underneath every event loop server:

One epfd can hold registrations for thousands of sockfds. epoll wait blocks the calling thread, cheaply, at the kernel level, costing nothing while idle, until at least one registered fd is ready, then returns only the ready ones. This is why one nginx worker process, or one Node.js process, can hold ten thousand open connections on a single thread: it's never iterating over all ten thousand asking each one "are you ready?", it's sleeping until the kernel taps it on the shoulder with the short list.

Node's event loop is exactly this pattern under the hood, libuv wraps epoll (on Linux) and the "loop" in "event loop" is a loop that calls the equivalent of epoll wait, gets a batch of ready callbacks, runs them to completion, then goes back to waiting. That single fact explains the biggest Node production gotcha: because it's one thread running one loop, a CPU heavy synchronous block of code, a huge JSON parse, a tight computational loop, occupies the only thread that would otherwise be calling epoll wait and dispatching everyone else's callbacks. Every other connection stalls simultaneously, not just the slow one, because there's no other thread to serve them while the loop is busy.

Level triggered epoll (the default) keeps reporting a fd as ready on every epoll wait call until you've actually drained it, forgiving if your code doesn't read everything available in one pass. Edge triggered only reports the transition to ready once; miss reading everything and you'll never be told again until more data arrives, so edge triggered code must loop reading until it gets an "would block" result every single time.

The listen backlog and accept queue are the other half of this story: incoming connections queue in the kernel before your accept call ever picks them up, and if your app's loop is blocked (by that same CPU heavy work) the accept queue fills and starts dropping or refusing new connections before your code even sees them, a symptom you diagnose with ss (Rung 9).

The workflow (copy this).

There's no single command that "shows you epoll" the way ps shows processes, but you can see its effect: shows connection counts far beyond what a thread per connection model could sustain on one box, and (used sparingly, Rung 9 flags the overhead) shows the loop actually blocking and waking.

Nearly ten thousand established TCP connections on a single worker process is the epoll story made visible, no thread per connection model gets you here.

Produce the artifact.

Explain, in two or three sentences and your own words, why a CPU heavy synchronous computation in one Node.js request handler stalls every other connection on that process, tracing the explanation back to the fact that there is one event loop calling one epoll wait.

Pitfalls.
Assuming more connections automatically means more threads, under epoll, connection count and thread count are decoupled entirely.
Forgetting that CPU bound work still blocks the whole loop, epoll solves I/O wait concurrency, not CPU concurrency; a hot loop needs a worker thread or process, not a bigger epoll set.
Mixing up level triggered and edge triggered, edge triggered code that doesn't loop until "would block" will silently miss data forever.

Terms used.

Blocking/non blocking I/O, C10K, epoll create/epoll ctl/epoll wait, level triggered vs edge triggered, event loop, libuv, listen backlog, accept queue.

Going deeper.

L05, epoll and the Event Loops

Part 6, Rung 6: The Memory Realist.

Tier: 6 of 10
Lesson handle: Linux hoards free RAM as cache on purpose, unused memory is wasted memory, and "available" is the only number that tells the truth.

Intuition.

Linux treats unused RAM as a waste of a resource, not a safety margin, so it aggressively fills "free" memory with page cache, copies of recently read disk blocks, kept around so the next read is instant instead of hitting the disk again. That's why on a healthy, long running box almost always shows a tiny "free" number and a huge "buff/cache" number, it isn't leaking, it's being frugal on your behalf. The number that tells the truth about how much memory a new process could actually get is available, not free.

What's actually happening.

Same box, two readings, and only one of them should make you nervous:

"free" says 412Mi and looks like an emergency. "available" says 12Gi, because almost all of that 13Gi in buff/cache is reclaimable on demand, the kernel will happily evict cache pages the instant a process actually needs the RAM for something else. available is the kernel's own estimate of what a new allocation could get without swapping; it's the column to actually watch.

Virtual memory size (VmSize / VIRT) and resident set size (VmRSS / RSS) are a different axis entirely. VIRT is the total address space a process has mapped, which can include memory it's reserved but never touched, shared libraries counted once per process even though physically resident once, and memory mapped files. RSS is what's actually resident in physical RAM right now. A JVM or Node process showing "30GB VIRT" is very often completely fine, that's address space reservation, not RAM consumption; RSS is the number that matters for "is this process actually using that much memory."

Page faults are how the kernel discovers a process touched memory it hadn't backed with a physical page yet. A minor fault is cheap, the page exists somewhere accessible (already in cache, or a shared library another process already mapped) and the kernel just wires up the mapping. A major fault means the kernel has to go to disk (or swap) to satisfy it, orders of magnitude slower, and a storm of major faults is a real performance event, not a rounding error.

Overcommit is the reason the OOM killer exists at all: Linux, by default, lets processes allocate more virtual memory than physically exists, on the bet that most allocated memory is never fully touched (sparse arrays, over provisioned heaps). That bet mostly pays off, but when enough processes actually do touch what they allocated and physical RAM plus swap genuinely runs out, something has to die, because the kernel promised memory it can't deliver. The OOM killer picks a victim (weighted by oom score, which factors in memory usage and an adjustable oom score adj you can tune per process to protect or sacrifice specific services) and kills it outright. Its verdict is always recorded, never silent:

Swap is the honest production tradeoff: it turns an instant OOM kill into a graceful but brutal slowdown, because swapping a working set in and out of disk is orders of magnitude slower than RAM. Some shops run zero swap on purpose (fail fast and loud via OOM kill rather than degrade silently into a swap thrashing crawl); others run a small swap as a shock absorber for brief spikes. Neither is universally right, it's a call you make deliberately and can defend, not a default you leave unexamined. Swappiness is the kernel tunable that controls how eagerly it reclaims page cache versus swaps out anonymous (process) memory, low swappiness favors keeping processes fully resident and dropping cache first.

The workflow (copy this).

If dmesg shows a kill and you weren't watching for it live, that log line is often the only forensic evidence, which is why persisting and shipping kernel logs off box before an incident (not during) is the move that pays rent later.

Produce the artifact.

Run on any box. State the available number, not the free number, and explain in one sentence why the gap between them is not a problem.

Pitfalls.
Alerting on low "free" memory instead of low "available", this is the single most common false alarm memory metric in production monitoring.
Reading a large VIRT number as a memory emergency without checking RSS.
Assuming swap is always bad or always good, it's a tradeoff between "die fast and loud" and "slow down and maybe recover," and the right answer depends on the workload.

Terms used.

Page cache, available vs free, RSS vs VIRT, minor/major page fault, overcommit, OOM killer, oom score/oom score adj, swap, swappiness.

Going deeper.

L06, Memory in Production

Part 7, Rung 7: The Graceful Operator.

Tier: 7 of 10
Lesson handle: SIGTERM is "last call, finish your drink"; SIGKILL is the lights coming on, write servers that leave politely at last call.

Intuition.

Signals are the kernel's way of tapping a process on the shoulder without going through its normal input channels. Most signals are requests a process can choose to handle, ignore, or let hit its default behavior, SIGTERM says "please wrap up," and a well written server catches it, stops taking new work, finishes what's in flight, and exits cleanly. SIGKILL is different in kind, not just degree: it can never be caught, blocked, or ignored, because the kernel doesn't deliver it to the process at all, it tears the process down directly. That's "last call, finish your drink" versus "the lights just came on and everyone's leaving whether they're done or not."

What's actually happening.

The signals that matter most in production: SIGTERM (the default, catchable, "please stop"), SIGINT (what Ctrl C sends, also catchable), SIGHUP (historically "your terminal hung up," now widely repurposed by daemons to mean "reload your config"), and SIGKILL/SIGSTOP, the two that are uncatchable by design, the kernel guarantees these always work, precisely so there's always a way to force a process to stop no matter how broken its signal handling is.

The graceful shutdown sequence a well written server implements on SIGTERM: stop accepting new connections, let in flight requests finish, release held resources, exit. The orchestrator (systemd, a container runtime, an autoscaler) gives a grace period after sending SIGTERM, if the process hasn't exited by the deadline, it escalates to SIGKILL, which cannot be refused.

A process is in exactly one of these states at a time, the grace period is the only window where the process controls its own exit; miss it, and the kernel decides for you.

The code that makes the "Exited" branch possible instead of every deploy ending in the "Killed" branch:

stops accepting new connections but lets already open ones finish; the callback fires once every in flight connection has closed, and only then does the process actually exit. Skip this handler entirely and Node's default SIGTERM disposition just kills the process on the spot, dropping every in flight request mid response, turning every routine deploy into a burst of failed requests.

A D state process ignoring even SIGKILL isn't a signal handling failure, it's not running any of its own code to ignore anything. It's parked inside a kernel syscall (usually blocked on I/O), and the kernel won't deliver any signal, including SIGKILL, until that syscall returns or the underlying resource unblocks. This is the sharpest edge case in the whole signal story: a process can be in an unkillable state through no fault of its own signal handlers.

Containers surface a distinct trap: PID 1. Outside a container, PID 1 is init (or systemd), which has decades of correct default signal handling and automatically reaps zombie children. Inside a container, whatever command you named as the entrypoint becomes PID 1, and most ordinary programs were never written expecting to be PID 1, so the kernel's default signal dispositions for it behave differently (some signals that would normally have a default action are ignored for PID 1 unless the process explicitly installs a handler), and nothing automatically reaps orphaned/zombie children the way a real init does. The fix is either an explicit signal handler in the app (as above) or a minimal init shim as the actual entrypoint that forwards signals to the real process and reaps zombies on its behalf.

The workflow (copy this).

If a process refuses to die under repeated SIGTERM and checking its state shows D, stop sending signals, none will be delivered until whatever it's blocked on in the kernel resolves. Go find the stuck I/O instead (Rung 9).

Produce the artifact.

Find (or write) a small server's shutdown code and check: does it register a SIGTERM handler? Does that handler stop accepting new work before it exits, or does it exit immediately and let in flight requests drop? Note which behavior you found.

Pitfalls.
Reaching for SIGKILL by default because it "always works", it also always drops in flight work; SIGTERM first, SIGKILL only after the grace period, every time.
Assuming a container entrypoint that isn't a real init will handle signals and reap zombies the way a normal PID 1 does, it won't, unless it was written to.
Treating an unresponsive to SIGKILL process as a signal bug rather than checking ps state for D first.

Terms used.

SIGTERM, SIGINT, SIGHUP, SIGKILL, SIGSTOP, catchable vs uncatchable, default disposition, grace period, D state signal immunity, PID 1 problem, init shim.

Going deeper.

L07, Signals and Graceful Shutdown

Part 8, Rung 8: The Container Warden.

Tier: 8 of 10
Lesson handle: A container isn't a smaller computer, it's the same computer with your process on a strict allowance, and the kernel is the accountant.

Intuition.

A "container" has no hardware boundary at all, there's no smaller virtual machine underneath it. It's the same kernel, the same physical CPUs and RAM, with two kernel features doing all the work: namespaces (which control what a process can see, its own PID tree, its own network stack, its own filesystem view) and cgroups (which control what a process can use, a strict allowance of CPU, memory, I/O, enforced by the kernel like an accountant with a ledger, not a hypervisor with a wall).

What's actually happening.

cgroups v2 organizes this allowance as a unified hierarchy of directories under, with controllers for cpu, memory, io, and pids, each exposing plain files you can read and, at the right layer, write. These aren't abstractions describing a limit, they're the literal enforcement mechanism:

memory.max of 536870912 bytes is a hard 512MiB ceiling. cpu.max reading "50000 100000" means 50ms of CPU time allowed per 100ms period, a hard half core quota, enforced by throttling, not by killing. memory.events is the forensic record: means the process crossed a soft throttle and reclaim threshold twelve times, means it hit the hard ceiling three times, and is the smoking gun, the cgroup, not the host kernel's global OOM killer, pulled the trigger and killed a process inside it. That distinction matters at 3am: a host level OOM kill and a cgroup level OOM kill both end with the same dmesg visible outcome and the same exit code 137 on the container, but they mean different things about whether the host or just this container's allowance was the constraint.

Hitting the limit doesn't kill you instantly, reclaim is tried first, and only reclaim's failure ends in the OOM kill. This is why memory pressure often shows up as a slowdown (heavy reclaim, cache thrashing) well before an actual kill, if you're watching for it.

CPU is a different failure mode entirely: exceeding cpu.max doesn't kill anything, it throttles, the process is simply denied CPU time for the remainder of the period once it's burned its quota, then resumes next period. cpu.stat records throttle counts and total throttled time. The symptom pair every container operator needs to be able to tell apart at a glance: OOMKilled (exit 137, dead) versus CPU throttled (slow, alive, and cpu.stat shows why). They look similar from a dashboard ("the pod is unhealthy") and are diagnosed in completely different files.

PSI (pressure stall information) goes a step further than usage counters, it reports the percentage of time tasks in the cgroup spent stalled waiting for a resource (CPU, memory, or I/O), which is the difference between "usage looks near the limit" and "this container is actively, measurably stalling right now." Usage graphs can look fine right up until the moment reclaim or throttling starts biting; PSI is the earlier, honest signal.

The last trap is subtler and bites at the application layer: a runtime that autosizes itself off host information, a JVM sizing its heap off total host RAM, a thread pool sizing itself off nproc's view of host CPU count, can badly over provision inside a container whose actual cgroup allowance is a fraction of the host. The runtime thinks it has 64GB and 32 cores; the cgroup gives it 512MB and half a core; the mismatch shows up as constant OOM kills or brutal throttling that looks inexplicable until you check what the runtime thought it had versus what the cgroup actually enforces.

The workflow (copy this).

An oom kill counter incrementing in memory.events between two reads is definitive: the cgroup killed something, full stop, no need to guess whether it was memory pressure or something else. A climbing nr throttled / throttled usec in cpu.stat between two reads is the CPU side equivalent, the container is alive but being denied cycles.

Produce the artifact.

If you have access to a container or systemd managed cgroup, find its cgroup path (often visible via for a process inside it) and read memory.max, memory.events, and cpu.max. State the memory ceiling in human units and whether oom kill has ever incremented.

Pitfalls.
Treating a container's reported CPU count or memory total (from inside, via generic host facing tools) as trustworthy, an unaware tool reports the host's numbers, not the cgroup allowance, unless it's specifically cgroup aware.
Confusing OOMKilled and throttled, one is dead (exit 137, check memory.events), one is alive but slow (check cpu.stat), and treating a throttled container as dead (or vice versa) sends you down the wrong runbook.
Letting a runtime autosize heaps/thread pools off host stats instead of pinning them to the actual cgroup limit at deploy time.

Terms used.

cgroups v2, namespaces, controllers (cpu, memory, io, pids), memory.max, memory.events, cpu.max, cpu.stat, PSI, exit 137, cgroup OOM kill vs host OOM kill.

Going deeper.

L08, cgroups v2 and How Containers Limit Resources

Part 9, Rung 9: The Incident Responder.

Tier: 9 of 10
Lesson handle: Tools don't find problems, questions do; every command you type should be an experiment with a predicted answer.

Intuition.

At 3am with a vague "the service is slow" page, the failure mode isn't lack of tools, it's tool hopping: running strace, then iostat, then perf, in no particular order, hoping something looks wrong. The staff engineer method is the opposite: form a question, predict what a specific tool would show if your hypothesis is right, run it, and either the prediction holds (narrow further) or it doesn't (the hypothesis was wrong, form a new one). Every command is an experiment, never a fishing expedition.

What's actually happening.

USE, utilization, saturation, errors, is the sweep that structures the first minute of any vague incident: for each resource (CPU, memory, disk, network), is it utilized (busy doing work), saturated (work is queuing because it can't keep up), or throwing errors? This turns "the service is slow" into a short, ordered checklist instead of an open ended search.

The tool belt, and specifically what each one's output actually tells you (not just what it prints):
top/htop, read the header first: the CPU state line places you in one of three worlds ( high = your code is the bottleneck; high = disk, not compute; high alongside a high load average = D state pileup, not CPU pressure at all) before you even look at the process list.
ps, snapshot of who's running and in what state; the fastest way to confirm or rule out a D state pileup or hunt zombies.
strace, attaches to a single process and shows every syscall it makes, with the last syscall before a hang usually being the answer. Heavy overhead (can slow a process by an order of magnitude by stopping it on every syscall), last resort, bounded window, never left attached to a hot production path.
lsof, every fd a process holds; the tool for fd leak forensics and the "disk full but du shows nothing" mystery (a deleted but still open file keeps its blocks allocated until the fd closes).
ss, socket states straight from the kernel: full accept queue = app not calling accept fast enough; pile = app leaking sockets; wall = connection churn; rising retransmits = real packet loss. Each state names a different layer and a different owner.
iostat, separates "disk busy" from "disk actually saturated." High utilization with low await (average time a request waits) is fine, the device is working but not backed up. Rising await is the real saturation signal.

Recv Q of 412 against a 511 backlog on the LISTEN line is the accept queue nearly full, the app isn't calling accept fast enough, which is an application layer stall (probably a blocked event loop, Rung 5), not a network problem, even though ss is the tool that revealed it.

The escalation ladder, matched to overhead and resolution: counters (, top) are cheap and broad; strace and perf are expensive and surgical. A staff engineer climbs down that ladder only as the question sharpens, cheap tools first, always, and the sharp tools only once cheap tools have narrowed the question to something specific enough to justify the overhead.

Correlating across layers instead of tool hopping means, concretely: iostat await rising together with application p99 latency is disk saturation, confirmed by two independent signals agreeing; iostat calm while app latency rises exonerates the disk and sends you elsewhere. One correlation like that ends more "is it the database or the disk" arguments than any dashboard.

The workflow (copy this).

The four situations that come up constantly, and the first reach for each:
"Box is slow, don't know why." top first, the header row places you in CPU bound, I/O bound, or high load but idle before touching anything sharper.
"Process is wedged, logs say nothing." ps first to confirm state. D becomes go straight to iostat and the mount; even SIGKILL won't move it. R but unproductive becomes now strace earns its overhead.
"Connections hanging or piling up." ss first, the socket state names the layer and the owner before you ever open strace or a packet capture.
"Something vanished, exit 137." dmesg/journal first, the kernel already recorded its own verdict; read the confession before theorizing.

Produce the artifact.

Take any real or hypothetical "the service is slow" report. Write the USE style sweep you'd run, one line per resource (CPU, memory, disk, network), naming the exact tool and the exact number you'd check first for each, before running a single command.

Pitfalls.
Reaching for strace or perf first because they feel thorough, they're the most expensive tools in the belt and should be last, once cheap tools have narrowed the question.
Running a command without first stating what result would confirm versus refute your hypothesis, that's tool hopping wearing the costume of debugging.
Treating one tool's output as the full picture instead of correlating across layers (app latency, disk await, cgroup pressure) to confirm a theory independently.

Terms used.

USE method (utilization/saturation/errors), top/ps/strace/lsof/ss/iostat, accept queue, /, await, tool escalation ladder.

Going deeper.

L09, The 3am Tool Belt

Part 10, Rung 10: The Systems Profiler.

Tier: 10 of 10
Lesson handle: A flame graph is a census of where the CPU actually lives, profile before you optimize, or you're renovating rooms nobody enters.

Intuition.

Once triage (Rung 9) has already proven a bottleneck is on CPU, high, no obvious D state pileup, no disk saturation, the next question isn't "which function is slow," it's "where does the CPU actually spend its time, in aggregate, across the whole call graph." Profiling is a census, not a guess: instead of reading source code and intuiting what's expensive, you sample the running program thousands of times and let the data tell you which rooms of the house are actually crowded.

What's actually happening.

is a sampling profiler: it periodically interrupts the CPU (many times per second) and snapshots the call stack at that instant. This is fundamentally different from tracing (like strace), which intercepts and logs every event, sampling costs far less overhead precisely because it only looks occasionally, at the cost of statistical rather than complete coverage. Aggregate millions of these samples across a running program and a flame graph renders where the CPU actually lived.

Reading a flame graph correctly requires overriding your eye's natural instinct: width is time on CPU, and height is only call depth. The widest plateaus, wherever they sit in the stack, are the hot spots, that's where optimization pays. A tall, thin tower is a deep call chain that might cost almost nothing in aggregate time; it's dramatic looking and usually irrelevant. The disciplined read is: scan for the widest boxes first, ignore height as a signal of importance entirely.

Choosing the observation layer is itself the skill, and it's a deliberate tradeoff between overhead and resolution: system wide counters and top are cheapest and coarsest; sampling gives you per process rates; strace gives you exact syscalls at brutal overhead; perf gives you the full call stack picture at moderate overhead when used for a bounded window. Each layer has a blind spot the layer above it can't see, and knowing the blind spot matters as much as knowing the tool:
Counters/top can't see why, only that pressure exists somewhere.
is a point in time read with no built in history; you supply the sampling.
strace sees every syscall but is blind to what happens between syscalls (pure computation) and its overhead can itself change the timing of what you're observing.
perf's standard flame graph is on CPU only by default, it is fundamentally blind to time spent off CPU: blocked on I/O, waiting on a lock, or sleeping. A process that's slow because it's waiting, not computing, produces a flame graph that looks nearly empty, and that emptiness, read correctly, is the finding. It means the bottleneck is off CPU, and the fix is an off CPU analysis technique, not more of on CPU stacks.

The judgment call this rung is really about: when a flame graph's dominant plateau sits inside the kernel, lock contention, memory reclaim, raw syscall overhead, the fix is architectural (batch the syscalls, change the data structure, reduce lock contention), not a micro optimization of application code. Recognizing a kernel side plateau is what tells a staff engineer to stop tuning a function and start rethinking the design. And sometimes the honest verdict, after profiling and cross layer diagnosis (app, kernel, cgroup, disk all checked and none of them the culprit) is that there's no code fix at all, the answer is more capacity, a different architecture, or "this box is fine, the problem is somewhere else in the system."

The workflow (copy this).

That's the raw sampling step, 99 samples per second, with call graph  capture, for 30 seconds, on PID 4821. The out.perf output is what a flame graph generation step (outside the scope of what to fabricate here, use whatever your organization's standard flame graph tooling is) folds into the visual plateaus you read by width. The discipline that matters more than the exact command is the sequence: triage confirms on CPU first, then you profile, then you read by width, then you decide whether the fix is code, architecture, or capacity.

Produce the artifact.

Describe, from memory and in your own words, what it would mean if you profiled a slow service with perf and the resulting flame graph came back looking nearly empty despite the service clearly being slow in production. Name the actual bottleneck category that finding points to, and what kind of analysis you'd reach for next instead.

Pitfalls.
Profiling before triage has confirmed the bottleneck is on CPU, a flame graph run against an I/O bound problem wastes the exercise and can mislead you into "optimizing" code that was never the bottleneck.
Reading flame graph height as importance, tall towers draw the eye, but width is the only axis that measures cost.
Not recognizing an empty looking flame graph as a positive finding (off CPU time) rather than a failed profiling attempt.
Micro optimizing application code when the wide plateau is actually inside the kernel, the fix there is architectural, and no amount of app level tuning touches it.

Terms used., sampling vs tracing, flame graph, width vs height, on CPU vs off CPU analysis, observation layer overhead/resolution tradeoff, cross layer diagnosis.

Going deeper.

L10, perf, Flame Graphs, and Judgment

Where to go from here.

That's the whole ladder, ten rungs from a PID's first heartbeat to a flame graph's widest plateau. The two companion files that make this ladder actionable in the moment: rubric.md to self place before you climb, and tools.md, which reframes every tool above around the question it answers rather than the flags it takes, the instrument panel this mini course assumes you'll eventually carry into a real incident.


Part 5. Processes And Threads.

The Process Spotter.
A process is a running program wearing a numbered jersey; threads are teammates sharing the same jersey's locker.

Tier: Rung 1, The Process Spotter
Lesson handle: A process is a running program wearing a numbered jersey; threads are teammates sharing the same jersey's locker.

Intuition.

Picture a busy kitchen at a restaurant. Every ticket that comes in gets handed to a cook, and that cook gets a numbered order slip clipped to their station, order number 4821, say. The slip identifies exactly one job in progress: this cook, this stack of ingredients, this pan on this burner. If the cook needs a hand, the head chef doesn't print a new order slip and start a whole new job from scratch, they send over a teammate who shares the same slip, works out of the same pan and the same pile of ingredients, just with an extra set of hands stirring. That's the difference this lesson exists to nail down: the order slip is the process, and the extra hands sharing it are threads.

The number clipped to the slip is the PID, the Process ID. Every time the kitchen starts a brand new job (a new dish from a fresh ticket), it gets its own slip, its own number, its own pan, its own ingredients, and nothing it does touches any other cook's pan unless someone explicitly hands something across. That isolation is the whole point of a process: it's a program (the recipe, inert instructions sitting on disk until someone cooks them) turned into execution (the recipe now actively being followed, with real ingredients committed to a real pan) plus everything that execution needs to exist independently: its own slice of memory, its own PID, its own open resources.

Every process on the box is one of these numbered, independent jobs. nginx running on your server isn't "the nginx program" in the abstract, it's a specific PID, with a specific chunk of memory holding its config and connection state, a specific set of open files and sockets, and a specific place in line for CPU time. Kill that PID and you've stopped that job, not the recipe, you can start a fresh one from the same program a second later and it gets a new number and a clean pan.

Threads break that isolation on purpose, and that's the feature, not a bug. If two cooks are working the exact same dish, one stirring the sauce while the other plates the garnish, they need to see the same pan in real time. If one changes the seasoning, the other has to know immediately, not find out from a separate, disconnected copy of the dish. That's a thread: a separate flow of execution that shares the process's memory, its open files, and its PID's identity, but keeps its own place in the recipe (its own instruction pointer) and its own personal workspace for scratch work (its own stack). Multiple cooks, one pan, one slip, versus multiple slips, multiple pans, that happen to be cooking similar things.

This distinction is the floor everything else in this guide stands on. When Rung 5 explains how one Node process holds ten thousand connections, that's a process fact, one memory space, one event loop. When Rung 6 explains RSS and virtual memory, that's measured per process. When Rung 8 explains cgroup limits, those limits attach to a process (or a whole tree of them). If you're fuzzy on what a process actually is, every rung above this one is standing on sand.

What's actually happening.

A process, concretely. When you run a program, the kernel doesn't just "start the code." It builds a whole record for that execution and hands it a PID, a small non negative integer, unique among currently running processes at any given moment (PIDs get recycled once a process exits and enough time or PID space pressure has passed). That record, the kernel calls it (informally) the process's "task", bundles together everything that makes the execution independent:
A PID, its identity for the rest of the system.
A memory space, its own view of memory, mapped by the kernel's virtual memory system, so process A writing to "address 0x1000" never touches whatever process B has at its own address 0x1000. They're different pages of real RAM underneath, even though the numbers look the same.
A file descriptor table, small integers (0, 1, 2, 3.) that the process uses to refer to open files, sockets, and pipes. fd 0/1/2 are conventionally stdin/stdout/stderr; anything past that is whatever the process opened. (Rung 4 goes deep on this table, for now, just know every process has one and it's how the process reaches the outside world.)
A parent, the PID of whatever process created it.
A state, what it's doing right now (more on this below).
Credentials, which user and group it's running as, which governs what it's allowed to touch.

Where processes come from: fork and exec. On Linux, you never get a new process out of thin air. The only way a new process comes into existence is an existing process calling fork, and the only way a process starts running a different program than the one that forked it is calling exec (in one of its several forms, execve underneath).

fork is deceptively simple and deceptively weird the first time you see it: it duplicates the calling process, same code, same memory contents, same open file descriptors, into a second, independent process with a new PID. The catch that trips everyone up the first time: fork returns twice. Once in the original process (the parent), where it returns the new child's PID. Once in the brand new copy (the child), where it returns. Same call, same line of code, two processes now racing forward from that exact point, each seeing a different return value, which is how each side knows which one it is.

By itself, a forked child is just a clone of its parent, still running the parent's program. That's rarely what you want, usually you forked because you want to run something else. That's what exec does: it replaces the calling process's program in place, same PID, same open file descriptors (unless marked close on exec), but the code, the memory contents, everything about what program is running gets thrown out and replaced by a new one loaded from disk.

The combination is how your shell starts every command you type. You type, hit enter, and the shell:
forks itself, now there are two shells, briefly, one parent and one identical child.
In the child, calls exec with ls and the arguments, the child stops being a shell and becomes ls, still under the same PID that fork handed back.
The parent shell calls wait (blocking until the child exits) so it knows when to print the next prompt.

That's it. That's the mechanism behind every single command your shell ever runs, every server your init system starts, every subprocess any language's standard library spawns. fork gives you a copy; exec turns the copy into something new.

Parent, child, and the process tree. Because every process (except one) came from fork, every process (except one) has a parent, and following that chain all the way up lands you at PID 1, the first process the kernel starts at boot (traditionally init; on most modern distros, systemd). That makes every process on the box a node in one single tree rooted at PID 1. pstree will draw it for you literally; ps with the right flags shows the same relationships as a flat table with a PPid column.

This tree matters for a reason that bites people in production: when a parent exits, its still running children don't get evicted or destroyed, they get reparented, adopted by an ancestor (traditionally PID 1, though modern systems may reparent to a nearer "subreaper" instead). This is exactly how daemonization and container init shims work, and it's the mechanism behind orphans, discussed below.

Process states. At any instant, a process is in exactly one state, and ps will show it to you as a single letter:
R, Running (or runnable). Either actually executing on a CPU right now, or sitting in the run queue waiting its turn, ps doesn't distinguish the two, both show as R.
S, Interruptible sleep. Waiting for something, input on a socket, a timer, a lock, and can be woken early by a signal. This is the state almost every well behaved idle server process sits in almost all the time. A web server with no requests in flight, blocked in epoll wait (Rung 5), is state S.
D, Uninterruptible sleep. Also waiting, but specifically waiting on the kernel (usually I/O) in a way that cannot be interrupted by a signal, not even SIGKILL. This one matters enormously later: Rung 3 shows that D state processes count toward load average even though they're using zero CPU, and Rung 7 shows that a process stuck in D is a process even cannot touch until the underlying I/O completes or times out.
Z, Zombie. The process has already exited, it's not running, it's not sleeping, it's not doing anything, but its entry is still in the process table because its parent hasn't yet collected its exit status via wait. A zombie holds almost no resources; it's basically just a PID and an exit code waiting to be read. It's a corpse waiting to be signed for, not a process still doing work.

Zombies and orphans, precisely. These two terms get confused constantly, and they're opposites of each other:
A zombie is a dead process whose parent is still alive but hasn't reaped it yet. The fix is on the parent: call wait (or waitpid), and the zombie disappears instantly. A handful of transient zombies is completely normal, every child briefly zombies between exiting and its parent noticing. A growing pile of permanent zombies means the parent has a bug: it's spawning children and never reaping them. This is the single most common way containers accumulate zombies, and it's why Rung 7 flags "the PID 1 problem", a container's PID 1 that doesn't reap orphaned children the way a real init system would.
An orphan is a live, still running process whose original parent died first. The kernel doesn't let a live process float free with no parent, it gets reparented (see above) and keeps right on running under its new parent. An orphan is completely healthy; it's just an adoption, not a symptom.

Put together: a process that dies and gets reparented to an adopter that does call wait properly is fine, brief zombie, instantly reaped, no trace left. A process whose parent never calls wait leaves a zombie that lingers forever, one entry in the process table per unreaped child, until the parent itself dies (at which point the zombie gets reparented too, and the new parent may or may not clean it up).

R covers both Running and Runnable above, ps shows both as the same letter. D is Uninterruptible: the one state where even SIGKILL cannot move the process until the kernel I/O it's parked on finishes., reading the table. is the classic snapshot of every process on the box:

Reading this line by line: USER is the credential the process runs as. PID is its identity. / are instantaneous ish usage estimates. VSZ/RSS are virtual size and resident memory (Rung 6 goes deep, for now, RSS is roughly "actual RAM this process is using"). STAT is the state letter from above, sometimes with modifiers appended (s = session leader, l = multithreaded, = foreground process group, the base letter, R/S/D/Z, is what you care about first). START/TIME are wall clock start time and accumulated CPU time. COMMAND is what it's actually running.

Notice PID 5510: STAT is Z and the command is literally annotated, that's ps telling you flat out this is a zombie. Notice PID 1: it's init, PPid less (or PPid 0), the root of the tree everything else hangs from.

kill, not what the name implies. The name kill is a historical accident that confuses beginners forever: kill does not inherently destroy a process. kill sends a signal, any signal, and which signal determines what happens. with no flag sends the default signal, SIGTERM (signal 15), which is a request to terminate that a well behaved process can catch and respond to gracefully (this becomes the entire subject of Rung 7). sends SIGKILL specifically, which the kernel enforces unconditionally and the target process cannot catch, block, or ignore, that's the one people actually mean when they say "kill it, kill it now." lists every signal by name; (SIGHUP) is the classic "reload your config" signal a lot of daemons interpret specially rather than as a termination request at all.

The mental model to walk away with: kill is a mailbox. It delivers an envelope (a signal number) to a PID. What's written inside that envelope, and what the recipient chooses to do upon reading it, are two completely different questions, and the second one is a property of the target process's code, not of kill itself.

The workflow (copy this).

This is the sequence to actually run when you land on a box and need to answer "what is running, what family does it belong to, and is anything obviously dead":

Step 6 is the payoff of understanding parent/child and zombies together, not separately: a zombie's PPid tells you who's supposed to be cleaning up after it right now, and if that's PID 1 instead of the process manager you expected, you've just found evidence of exactly the "PID 1 problem" Rung 7 formalizes, a supervisor that isn't reaping its dead children.

The escalation logic behind this workflow: pstree for shape (who owns whom), for a full census, grep to narrow when you already have a name in mind, the state letter scan to hunt for the two states that represent trouble (Z = something isn't being cleaned up, D = something is stuck in the kernel and won't even respond to SIGKILL), and as the tiebreaker ground truth whenever ps output alone doesn't tell you enough, a preview of Rung 2, where reading directly stops being a fallback and becomes the primary tool.

Produce the artifact.

Do this for real, on any Linux box you have (a laptop VM, a cloud instance, a container, doesn't matter):
Run and paste the header plus five real lines into a notes file. For each of the five, write one sentence identifying what that process is and why it's in the state it's in.
Find (or manufacture) one S state process and explain concretely what it's waiting on, a network socket, a terminal, a timer.
Run on your own shell's PID ( in bash gives you your shell's PID) and read the chain up to PID 1. Write down every hop.
Deliberately create a zombie you can observe: in one terminal, run a tiny script that forks a child which exits immediately, while the parent sleeps for 30 seconds without calling wait, or more simply, run disown it isn't quite the same shape, so instead pick any short lived background job and, while it's between "exited" and "reaped," catch it with in a tight loop. If you can't catch a real one, describe precisely, in your own words, using PPid and STAT, what you'd expect to show for one, and why it disappears the instant its parent calls wait.
Run once and note where SIGTERM (15) and SIGKILL (9) sit in the list, confirming their numbers for yourself instead of trusting memory.

The artifact is your notes file with all five answers, it proves you've actually looked at a live process table and a live signal list, not just read about them.

Pitfalls.

Treating kill as inherently destructive. The single most common beginner misconception, and it causes real damage: reaching for by reflex on anything that's slow to respond, instead of sending the default SIGTERM first and giving the process a chance to shut down cleanly. SIGKILL bypasses any cleanup the process would have done, closing files safely, flushing buffers, finishing an in flight write, and on a database or anything stateful, that can mean corruption, not just an abrupt exit. Default kill (SIGTERM) first, always, unless you have a specific reason to believe the process is already unresponsive to it.

Confusing zombie with orphan. They sound similar and get used interchangeably in casual conversation, but they describe opposite situations: a zombie is dead but unreaped, an orphan is alive but reparented. A zombie is (usually) a bug signal, something isn't calling wait. An orphan is (usually) completely fine, it's just how daemonization and process trees normally work. If you see a growing count of Z state processes, that's the one to actually worry about; a process with an unexpected but low PPid that's happily in state R or S is not automatically a problem.

Believing a process "IS" its program. It's tempting to think of nginx as a single thing running on the box. In reality it's usually a whole small tree, a master process plus several worker processes, each its own PID, each with its own memory and fd table, coordinating over shared resources the master set up before forking them. "Restart nginx" doesn't mean "restart one process," it means orchestrating an entire subtree correctly. This distinction, one program can and usually does correspond to several processes, is exactly what you're checking for with pstree in the workflow above.

Mixing up process and thread when reasoning about isolation. If you're debugging a memory leak, "which process is leaking" and "which thread inside that process is leaking" are very different questions requiring very different tools, memory belongs to the process, not the thread, so no individual thread "leaks" memory in isolation from its process; it's the process's shared heap that grows. Conversely, if two pieces of logic need to communicate near instantly by touching the same in memory data structure, that's a job for threads (shared memory, cheap), not two separate processes talking over a socket or a pipe (isolated memory, comparatively expensive to shuttle data across). Reaching for the wrong one costs either correctness (accidentally shared state you didn't want) or unnecessary overhead (serializing data across a process boundary you didn't need).

Assuming PID numbers mean anything about identity over time. PIDs get reused. A PID you saw an hour ago belonging to a crashed worker might belong to an entirely unrelated process now, the kernel just recycles the integer once it's free. Never assume "same PID means same process" across any gap in your observation; always corroborate with the start time (START/TIME in ps, or 's start time field) if you're trying to track one specific execution across multiple checks.

Forgetting that fork returns twice. If you ever read or write code that calls fork directly, the single most common bug is treating the return value as if it only matters in the parent, or forgetting to branch on it at all. Both the parent and the child continue executing from the exact same point in the code, with everything (memory contents, open files, program counter position, minus the actual return value) identical, the return value is the only thing distinguishing which one you're in. Get that branch wrong and you get double the work happening, or a child that never calls exec and just keeps running as an unintended second copy of the parent.

Terms used.
process, an independent, running instance of a program: a PID, a memory space, a file descriptor table, and a state, as tracked by the kernel.
PID (Process ID), the small integer identifying a process, unique among currently running processes, reused after a process exits.
PPid (Parent PID), the PID of the process that created a given process via fork.
thread, a separate flow of execution within a process, sharing that process's memory and file descriptors but with its own instruction pointer and stack.
fork, the syscall that duplicates the calling process into a new, independent child process with a new PID; returns twice (child's PID in the parent, 0 in the child).
exec, the syscall family that replaces the calling process's program in place (same PID, new code/memory), used after fork to run something other than a copy of the parent.
process tree, the hierarchy formed by every process's parent/child relationship, rooted at PID 1.
PID 1, the first process started by the kernel at boot (traditionally init, commonly systemd today); the ultimate ancestor of every other process and the default adopter of reparented orphans.
reparenting, when a process's parent exits before it does, the kernel assigns it a new parent (an ancestor, often PID 1 or a nearer subreaper) rather than letting it exist parentless.
process state, what a process is doing at a given instant, shown by ps as a single letter: R, S, D, or Z.
R (Running/runnable), executing on a CPU right now, or waiting in the run queue for its turn.
S (interruptible sleep), blocked waiting on something (I/O, a timer, a lock) in a way that can be woken by a signal.
D (uninterruptible sleep), blocked waiting on the kernel (typically I/O) in a way that cannot be interrupted even by SIGKILL.
Z (zombie), a process that has exited but whose exit status hasn't yet been collected (waited on) by its parent.
orphan, a live process whose original parent has exited and which has been reparented; not inherently a problem.
wait / waitpid, the syscall a parent calls to collect a child's exit status, which removes the child's zombie entry from the process table.
signal, an asynchronous notification delivered to a process by the kernel (or by another process via kill), identified by a number/name (e.g., SIGTERM, SIGKILL, SIGHUP).
SIGTERM, the default signal sent by plain kill; a catchable, ignorable request to terminate.
SIGKILL, an uncatchable, unblockable, unignorable signal that forces immediate termination; sent via., the classic command for a full, one time snapshot of every process on the system, including user, PID, resource usage, state, and command.
kill, the command/syscall that sends a signal to a PID; despite the name, does not inherently destroy anything, the signal chosen and the target's handling of it determine the outcome.

Going deeper.

This lesson deliberately stayed qualitative, a process as a bundle of PID, memory, fds, and state, and the fork/exec mechanism that creates one. The very next rung stops treating that bundle as a black box: L02, /proc as an API shows you that everything just printed is itself sourced from files under, and that reading them directly is strictly more powerful than trusting any tool's summary of them, a skill that pays off the moment a tool is missing, stripped out of a container image, or simply lying.

If you want the full mental model of process states properly earning their meaning rather than just being memorized as four letters, hold off until L03, The Scheduler and Load Average, where R and D specifically come back as the two states that actually count toward Linux's load average, the first place this rung's vocabulary gets load bearing consequences.

The zombie/orphan distinction resurfaces with real production teeth in L07, Signals and Graceful Shutdown, where "PID 1 problem in containers" is this lesson's zombie and signal material collided head on with the fact that a container's PID 1 usually isn't a real init system and doesn't reap the way one would.

For the theory beneath all of this, how the kernel actually implements virtual memory isolation between processes, the full syscall level mechanics of fork/exec/wait, and formal definitions this lesson kept intuitive on purpose, see the companion Operating Systems guide. This guide (the concepts ladder in./concepts.md) stays applied: what you'd actually run, on an actual box, to answer an actual question about actual processes.


Part 6. Proc As An Api.

/proc as an API.
top and ps are just fancy cats of /proc, learn the source and no missing tool can blind you.

Tier: Rung 2, The Source Reader
Lesson handle: top and ps are just fancy cats of /proc, learn the source and no missing tool can blind you.

Intuition.

Imagine every process on the box is a tenant in a building, and the building manager (the kernel) keeps a live folder on each tenant, updated in real time, sitting in a filing cabinet in the lobby. top and ps aren't investigators, they're just clerks who walk to the cabinet, pull a folder, reformat a couple of numbers into columns, and hand you a printout. The folder was never theirs. It belongs to the kernel, and it's always been open to you too, you just never walked over and opened the drawer yourself.

That filing cabinet is. It is a real, mounted filesystem, will show you, but nothing under it lives on disk. There's no spinning platter or SSD block holding; the moment you open that path, the kernel generates the content on the spot from its own in memory bookkeeping about process 4821, and the moment you close it, that snapshot is gone. is not a place files are stored. It's a place questions get answered.

This matters more than it sounds like it should, because at 3am, half your tools have already failed you. Maybe the container image is distroless and doesn't ship ps. Maybe top reports numbers that contradict what your monitoring says, and you don't know which one is lying. Maybe the one tool you need was never installed and you don't have permission to install it now, mid incident, on a production box. In every one of those situations, is still there, because it isn't a package, it's the kernel talking directly to you through the one interface it can never be missing. Rung 1 taught you what a process is. This rung teaches you where the kernel writes that down, so that no missing tool can ever leave you blind again.

What's actually happening.

Every tool you've used to inspect a running system, ps, top, htop, lsof, free, even parts of, is, underneath, opening files in and parsing them. There is no separate, secret kernel API that only top gets to call. is the API. It happens to be exposed as a filesystem because that lets any programming language, and any human with a terminal, read it with the same primitives they already know: cat, open, read. No special syscall, no library, no root required for most of it. You are one cat away from exactly the same ground truth top is reading.

Two neighborhoods: per process and system wide.

has two kinds of content, and knowing the difference is the map you need.

Per process, under, one directory per living process, named by its PID, containing files and subdirectories that describe that process specifically:

System wide, directly under, files that describe the whole machine, not any one process:

That filters out the numeric entries, because every numeric name you see when you is a PID. and you're looking at the live roster of every process on the box, for free, with no tool at all.

The per process files worth knowing cold.

status, the human readable summary. State, memory, thread count, context switch counts:

is the same R/S/D/Z vocabulary from Rung 1's process states, now sourced straight from the kernel instead of a ps column. VmRSS is the actual resident memory, the number that matters more than VmSize (you'll use this distinction hard in Rung 6). And the context switch pair at the bottom is a preview of Rung 3: a process with a high voluntary count is yielding politely (blocking on I/O, waiting on a lock); a high involuntary count means the scheduler is yanking the CPU away from it mid work because something else needs it.

cmdline, the exact command line the process was launched with, NUL separated instead of space separated:

That matters, cmdline's arguments are separated by null bytes, not spaces, so a raw cat can print them running together with no visible gap. This is also the file that answers "wait, what was this process actually invoked with?" when truncates a long command line in its terminal width and you need the whole thing.

environ, the process's environment variables at the moment it started, also NUL separated:

This is how you answer "what config did this process actually start with" without trusting a deploy script's claims or a file that might have changed since launch, the running process's own environment, read straight from the kernel, settles the argument.

cwd, a symlink to the process's current working directory:

Useful the moment a process is writing files somewhere unexpected, or a relative path in a log message doesn't make sense until you know where "relative" meant for that process., a directory of symlinks, one per open file descriptor, each pointing at what it's actually open on:

This is Rung 4's whole toolbox in one directory: is the fastest fd leak check that exists, count the entries, wait, count again, and a climbing number is a leak, no lsof required. Reading the symlink targets tells you what is leaking, a socket opened once and reused, or the same log file reopened ten thousand times.

limits, the actually enforced soft and hard limits for this running process, right now, regardless of what any config file claims:

That single line settles "did my ulimit change actually take effect on the process that's running", a question that config files, deploy scripts, and fresh shells all answer with confident guesses, and answers with fact.

stack (root only on most systems), a snapshot of the process's kernel space call stack, useful when a process is stuck inside the kernel and you need to know where.

The system wide files worth knowing cold.

meminfo, the raw numbers free is formatting for you:

's entire output is this file, unit converted and column aligned. When Rung 6 teaches you why MemFree looks alarming and MemAvailable is the number that actually matters, this is the file that number comes from.

loadavg, the three numbers uptime and the top header show you:

The first three fields are your 1/5/15 minute load averages, Rung 3's whole subject. The fourth field, is runnable or blocked processes over total processes currently on the box. The fifth is the most recently created PID.

stat, system wide CPU time counters, the source for ///:

Those fields are cumulative jiffies in user, nice, system, idle, iowait, and a few interrupt categories, top diffs two reads of this file a second apart and turns the delta into the percentages you're used to seeing., a much deeper tree, the tunable and reportable knobs of the kernel itself (, and more). You'll meet its cgroup relevant corner in Rung 8, when becomes the interface for reading and setting container resource limits, a filesystem as API in exactly the same spirit as.

Why this beats the tool, not just supplements it.

Three separate reasons, and they compound:
The tool can be missing. A minimal container image often doesn't ship ps, top, or lsof at all. requires nothing installed, it's part of the kernel's contract with userspace, present as long as the kernel is running.
The tool can be lying, or summarizing away exactly the detail you need. truncates long command lines. top's memory column may not distinguish RSS from shared pages the way you need it to in the moment. The tool made an editorial choice about what to show you; didn't.
The tool can misreport inside a container. An unaware top running inside a cgroup limited container can report the host's CPU count and memory total rather than the container's actual allowance, the single most common way top lies, and a preview of the whole of Rung 8. inside that same container reflects what the container's view of memory actually is (subject to its own caveats you'll meet later), and the cgroup files under are the real authority once you get there.

None of this means throw away top and ps, they're faster for the 90% case and you'll use them constantly. It means: when they disagree with each other, when one is missing, or when the incident has gotten past the point where a summary is good enough, you already know exactly which file answers your question, and you don't need permission or an install to read it.

Every tool in that diagram is downstream of. You reading it directly isn't a workaround, it's the shortest possible path to the same truth.

The workflow (copy this).

This is the sequence for "I need to know what a specific process is actually doing, right now, without trusting any tool's summary of it."
Confirm the PID. or if ps is available; if not, and eyeball the numeric directories against process names via step 2.
Read status first., state, PPid, RSS, thread count, context switch counts. This is your one file overview; almost everything else is a drill down from something you notice here.
Confirm identity and origin. and, what was it launched as, and from where. Settles "is this even the process I think it is."
Check what it's holding. for a count, for the targets. Compares against limits in the next step.
Check what it's allowed to hold. If the fd count from step 4 is climbing toward this ceiling, you've found your incident before you opened a second tool.
Zoom out to the machine., is this process's behavior a symptom of a machine wide condition, or is it the whole story by itself?
Sample, don't just snapshot. Any of steps 2 6, read twice a few seconds apart, diffed by eye or by. A single read is a photograph; two reads is a rate, and a rate is what actually diagnoses a leak or a thrash.

Produce the artifact.

The artifact for this rung is a two minute investigation of a real, currently running process on any Linux box you have shell access to (a VM, a container, WSL, anything with ), written up as a short transcript. Do this now, not hypothetically:

Six lines of real command, six blocks of real output, no tool but cat, pgrep, ls, and grep (all of which are themselves just talking to or reading its structure). If you can produce this transcript on demand, on any box, for any process, you've cleared this rung, you no longer need top or ps to be installed, only the kernel to be running.

Pitfalls.
Treating reads as a stable snapshot across multiple files. Each file you open is generated at the moment you open it, but you're not opening all of them atomically. If you and then a second later, the process may have changed state in between. For anything you need internally consistent, read fast and treat small windows as noise, not truth.
Forgetting the NUL separator trap on cmdline and environ. A raw with arguments that contain no spaces of their own can look like one word when it's actually several arguments run together, always pipe through or before trusting what you're reading.
Reading VmSize (virtual memory) when you meant VmRSS (resident memory). A process can show a VmSize in the tens of gigabytes and still be using a few hundred megabytes of actual RAM, this exact confusion is the seed of Rung 6's entire lesson on memory panic, and it starts right here in status.
Assuming a PID directory you just listed still exists by the time you read it. Processes exit between your and your, you'll occasionally get "No such file or directory" on a perfectly correct path, and that's not a bug in your command, it's the process having exited a moment earlier. Handle it as an expected outcome, not a mystery.
Not knowing a container can make itself partially lie. Depending on how a container's is mounted, some system wide files (meminfo, stat) can reflect the host's totals rather than the container's cgroup limited view. You'll get the full, precise story in Rung 8, for now, just know that "I read it straight from " is strong evidence, not an absolute guarantee, inside a container.
Using strace or heavier tools before checking first. costs nothing to read and slows nothing down. Reaching for a tracer or profiler before you've read the free, zero overhead answer that was sitting in the whole time is exactly the tool hopping Rung 9 will later tell you to stop doing.

Terms used., a pseudo filesystem, generated live by the kernel on each read, that exposes process and system state as files; the source every inspection tool ultimately reads from.
PID, process ID; also the name of each process's directory under., human readable per process summary: state, memory, thread count, context switch counts., the exact, NUL separated argument list a process was launched with., the process's environment variables at launch, NUL separated., symlink to the process's current working directory., directory of symlinks, one per open file descriptor, pointing at what each is open on., the actually enforced soft/hard resource limits for that running process., kernel space call stack snapshot for a process (often root only)., system wide memory statistics; the source free formats., the 1/5/15 minute load averages plus runnable/total process counts., system wide cumulative CPU time counters, the source of ///., a sibling pseudo filesystem for kernel tunables and reportable state, including the cgroup interface met in Rung 8.
RSS (resident set size), the memory a process actually has resident in RAM right now, as opposed to virtual size.

Going deeper.
Rung 1 (concepts.md) if process states (R/S/D/Z) or the fork/exec model aren't solid yet, this rung assumes them.
Rung 3 (concepts.md) picks up and and teaches you to actually decode them against the scheduler.
Rung 4 (concepts.md) goes deep on and as the core of fd leak hunting.
Rung 8 (concepts.md) is where 's occasional container blind spot gets fully explained, and takes over as the authority on resource limits.
tools.md, the entry in the toolbox table lays out exactly which file answers which question, side by side with every other instrument in the panel.
rubric.md, Level 2 is the self check for this rung; if every bullet is true without hedging, you're ready for Rung 3.
Michael Kerrisk, The Linux Programming Interface, the canonical, exhaustive reference for every file under, if you want the man page level detail this lesson intentionally left out.


Part 7. Scheduler And Load.

The Scheduler and Load Average.
Load average is the checkout line, not the cashier's speed, and on Linux it counts people frozen mid transaction too.

Tier: Rung 3, The Load Decoder
Lesson handle: Load average is the checkout line, not the cashier's speed, and on Linux it counts people frozen mid transaction too.

Intuition.

Picture a grocery store with four checkout lanes, that's your four core box. The store manager doesn't post "the cashiers are working at 80% speed." They post a number that actually matters to a shopper deciding whether to walk in: how many people are in line right now. That's load average. It isn't a percentage, it isn't bounded at 100, and it has nothing to say about how fast any individual cashier is scanning items. A load average of 4.0 on a 4 core box means, on average, four "customers", four things wanting to run, existed at once. If that number sits at 4.0, your four lanes are exactly full: no one's idle, no one's backed up. At 8.0 on the same box, you have twice as many people as lanes; half of them are standing in line doing nothing while a cashier works someone else's order.

Now the twist that trips up almost everyone who learned load average on another Unix and assumes Linux behaves the same way: Linux's line doesn't just count people who are next in queue for the cashier. It also counts people who are frozen mid transaction, the customer whose card reader locked up, who is standing there unable to move forward or step aside, blocking nothing about the register but visibly still "in line" by any honest count. That's a process in D state, uninterruptible sleep, almost always waiting on I/O (disk, NFS, a device that isn't answering). Linux load average is defined as the number of processes that are either runnable (R, actively running or waiting their turn for a CPU) or uninterruptible (D, blocked on I/O and unwakeable by ordinary means). Both count as "in line," and load average makes no distinction between them in the raw number. This is the single fact that separates someone who can read uptime from someone who can only recite it: the number can be high because the CPUs are genuinely oversubscribed, or high because a disk somewhere fell over and a pile of processes are stuck waiting for blocks that aren't coming back, and those two situations call for completely different responses. One means "buy more compute or optimize the hot path." The other means "go stare at the storage layer, because your CPUs might be sitting there bored."

The three numbers you see, are not three independent snapshots. They're exponentially weighted moving averages of that queue length, sampled continuously and decayed over three windows: 1 minute, 5 minutes, and 15 minutes. Read them like a car's dashboard, not like three separate speedometers: the 1 minute number is "right now," the 15 minute number is "the trend," and the shape across all three tells the story. Climbing (1min 5min 15min) means load is building. Falling (1min 5min 15min) means whatever spiked is subsiding. Flat and equal across all three means you're looking at a steady, sustained state, which itself is a fact worth knowing, because a permanently elevated load average with flat numbers means "this is normal for this box," not "something just broke."

What's actually happening.

The CFS scheduler, qualitatively.

Underneath every one of those numbers sits the kernel's task scheduler, on essentially every modern Linux system, the Completely Fair Scheduler (CFS). You don't need the calculus to reason about production incidents, but you do need the mental model, because "why is my process not getting CPU time even though the box isn't at 100%" is a real question CFS answers.

CFS's organizing idea is virtual runtime (vruntime): every runnable task accumulates a vruntime value that increases the longer it actually runs on a CPU. The scheduler's entire job, at every decision point, is embarrassingly simple to describe: run whichever runnable task has the lowest vruntime. That's it. A task that's been running a lot has a high vruntime and gets skipped in favor of a task that's been waiting and therefore has a low one. The tasks are kept in a red black tree ordered by vruntime specifically so "find the lowest" is a cheap operation, but the mechanics of the tree aren't what you need, the fairness policy is: over any sufficiently long window, every runnable task gets an equal slice of CPU time, weighted by its priority.

That weighting is where nice values come in. Every process has a nice value from 20 (highest priority, "least nice" to everyone else) to +19 (lowest priority, "most nice," steps out of the way). Nice values don't grant a hard priority tier the way real time scheduling does, they change the rate at which a task's vruntime accumulates. A process at nice 10 accrues vruntime more slowly for the same amount of real CPU time, so it keeps winning the "lowest vruntime" comparison and gets scheduled more often. A process at nice +10 accrues it faster and gets pushed to the back of the line more readily. The practical read: nice values bias how much of the fair share each task gets, without ever fully starving the low priority task the way a strict priority scheduler would.

One more structural fact that matters for multi core reasoning: CFS doesn't run one global queue for the whole box. Each CPU core has its own run queue, and the scheduler periodically load balances tasks across cores to keep them roughly even. This is why you can have a load average that looks moderate on paper but a single core pegged at 100% while three sit idle, a single threaded hot loop lives on one core's run queue, and no amount of "other cores are free" rebalances CPU bound work that literally cannot be split, because it's one thread. htop's per core bars exist precisely to catch this the moment top's aggregate number would hide it.

Context switches: voluntary vs involuntary.

Every time CFS swaps which task occupies a core, that's a context switch, the kernel saves one task's registers and state, loads another's, and hands the core over. These come in two flavors that tell opposite stories:
Voluntary context switches happen when a task gives up the CPU on its own, it calls a blocking syscall (waiting on a socket, a lock, a disk read) and has nothing to do until that completes, so it steps aside politely.
Involuntary context switches happen when the scheduler yanks a task off the CPU mid run because its time slice expired or a higher priority task became runnable, the task wanted to keep running and didn't get to.

A process with mostly voluntary switches is behaving like a well mannered I/O bound service: it does a little work, waits, does a little more. A process racking up involuntary switches is CPU hungry and getting preempted constantly, a sign of real contention for cores, not a design choice. You saw exactly these two counters in Rung 2's look at:

That nginx worker is voluntarily yielding constantly (waiting on sockets, as you'd expect from an event driven server) and almost never getting forcibly preempted, a healthy signature. A process where those numbers flip, thousands of involuntary switches, few voluntary ones, is a CPU bound task fighting for a scarce resource.

Load average, decoded precisely.

Now put the two pieces together. The load average sampler asks, at regular intervals: how many tasks are currently in state R (running or runnable, sitting in some core's CFS run queue waiting their turn) plus how many are in state D (uninterruptible sleep, blocked on I/O, most commonly disk, network filesystems, or certain device drivers, and not interruptible by signals, which is why D state processes ignore even ). That sum, decayed across the 1/5/15 minute windows, is the number uptime prints.

This is the mechanical reason a Linux load average can be high while every CPU sits idle: if forty processes are all parked in D state waiting on a slow or hung disk, none of them are consuming CPU, can read 95%, and load average will still report 40 something, because D state processes count toward the queue length regardless of whether a CPU is involved at all. This is not a bug or a quirk to work around; it's the defining feature that makes Linux load average a genuinely useful "how much is this box straining" number rather than a narrower "how busy is the CPU" number, provided you know to ask which kind of straining you're looking at.

The universal first move: normalize by core count. A load average of 8.0 means something completely different on a 2 core box (4x oversubscribed, you are in real trouble) than on a 32 core box (25% utilized, plenty of headroom). Always divide the number you see by nproc. Nothing about the raw number is interpretable without that division.

8.12 / 4 = 2.03, this box, on a 4 core machine, currently has roughly twice as many things wanting to run as it has cores to run them on. That's genuinely loaded, and the fact that the 15 minute figure (2.41 / 4 ≈ 0.6) is much lower than the 1 minute figure tells you this is a recent, sharp spike, not a slow, sustained climb. Something changed in roughly the last few minutes.

Reading.

tells you how many are queued. It never tells you why. The CPU state breakdown in top's header row is where "why" starts to answer itself, because it splits time spent on CPU into buckets:
us (user), time spent running your application's own code. High us with a high load average means the CPU bound story: your code, or code you called, is the bottleneck. The next tool is a profiler (Rung 10), not a disk check.
sy (system), time spent inside the kernel on behalf of processes: syscalls, context switching, memory management. A spike here often means a chatty syscall loop, a context switch storm from too many small tasks fighting for cores, or a fork bomb.
wa (iowait), a CPU sitting idle specifically because the task it would run next is blocked waiting on I/O to complete. This is the number that, paired with a high load average and D state processes, confirms "this box is I/O bound, not CPU bound" without a shadow of a doubt.
id (idle), genuinely nothing to do. High id alongside a high load average is the tell for "the queue is full of D state waiters, not runnable work", the checkout line customers are frozen, not backed up behind a slow cashier.

Put the load average and the CPU state line side by side and you can form a real hypothesis before touching anything sharper:

The workflow (copy this).

This is the exact sequence to run, in order, the moment someone says "the box feels slow" and you haven't yet decided what "slow" means:

The workflow's logic, spelled out: uptime finds the queue, nproc scales it, top's header decides CPU bound vs I/O bound vs idle pileup, ps for D state names the specific frozen processes, and iostat confirms or exonerates the disk as the actual cause. Each step either narrows the hypothesis or kills it, you never run a step whose answer you can't predict in advance (the meta rule from Rung 9, which this rung is training you toward).

Every arrow in this tree is a prediction you make before you type the next command, that's what separates the workflow from tool hopping.

Produce the artifact.

The artifact for this rung isn't a file you generate, it's a written diagnosis, because the whole point of Rung 3 is producing a defensible sentence, not a screenshot. Here's what a real one looks like, built from the transcript above:
Diagnosis: Load average of 8.12/6.03/2.41 on a 4 core box (normalized ≈2.0, sharply rising over the last minute vs. the 15 minute baseline). top's header shows 82.1% wa against only 3.8% us, CPU is almost entirely idle waiting, not computing. Three workers (PIDs 4821, 5102, 5104) are in D state, parked on a filesystem inode lock per. confirms the underlying disk (nvme0n1) at 99.8% utilization with 184ms average wait, genuine saturation, not a false alarm from a merely busy but fast device. Conclusion: this is an I/O bound incident, not a CPU or application logic problem. No amount of Node code optimization will move this number. The fix is disk capacity, request batching, or finding what's driving 8.2MB/s of writes against a device that can't currently keep up with it, not touching the application.

That paragraph is the deliverable. It has four load bearing pieces every real diagnosis needs: the normalized number (not the raw one), the category the CPU state line put you in, the named processes actually stuck, and independent confirmation from a second tool (iostat) rather than resting on inference alone. Skip any one of those four and you have a guess dressed up as a diagnosis.

Pitfalls.
Reading the raw load average without dividing by core count. "Load average is 8, that's really high!" means nothing on its own, on a 32 core box it's a rounding error. Always normalize first; it's the single most common way people over or under react to this number.
Treating load average as a CPU percentage. It has no ceiling at 100 and no ceiling at all, it's a count, not a fraction. A load average of 40 on a 4 core box is a real, sane number during a bad incident; it isn't a display bug.
Assuming high load always means "buy more CPU." On Linux specifically, a high load average with high and processes stuck in D state means the opposite: the CPUs are bored, and the bottleneck is a disk, an NFS mount, or a device, throwing more cores at that changes nothing.
Forgetting that D state processes ignore. A process blocked in an uninterruptible kernel wait can't respond to any signal, including SIGKILL, until the underlying I/O either completes or times out (this comes back with teeth in Rung 7). Trying to kill your way out of a D state pileup is a wasted step, you have to fix or wait out the underlying I/O stall.
Confusing nice value with a hard priority guarantee. A nice +19 process still gets some CPU time under CFS, it isn't starved to zero the way it would be under a strict priority scheduler. If you need a task to categorically never compete with others, nice value isn't the right knob; that's a different scheduling class entirely.
Reading only the 1 minute number. A 1 minute spike with a low 15 minute average is a passing burst; the same 1 minute number with an equally high 15 minute average is a sustained, structural problem. The shape across all three windows is the actual signal, a single number from uptime in isolation tells you less than half the story.
Mistaking "one core pegged, others idle" for "the box has capacity." Aggregate load average and aggregate can look moderate while a single threaded hot loop maxes out one CFS run queue. Per core visibility (htop's per core bars, or ) catches what the aggregate number hides.
Chasing spikes as if they were application bugs without checking for a switching storm. High system time can mean your code is making a syscall in a tight loop, but it can also mean something external, a fork bomb, a container with an absurdly low CPU quota causing throttling induced thrashing (Rung 8), is forcing pathological amounts of context switching that has nothing to do with the process you're staring at.

Terms used.
CFS (Completely Fair Scheduler), the default Linux task scheduler; picks the runnable task with the lowest vruntime to run next, aiming for equal CPU share over time, weighted by nice value.
vruntime, a per task accounting value that increases as a task consumes CPU time; CFS always prefers to run the task with the lowest vruntime among those runnable.
nice value, a per process priority hint from 20 (highest) to +19 (lowest) that changes the rate a task's vruntime accrues, biasing how much CPU share it gets without hard starving it.
run queue, the set of runnable tasks a given CPU core is choosing among; CFS maintains one per core and load balances across them.
context switch, the kernel swapping which task occupies a CPU core; voluntary when the task yields itself (blocking on I/O, a lock), involuntary when the scheduler preempts it mid run.
process state R, runnable: either currently executing on a CPU or waiting in a run queue for its turn.
process state D, uninterruptible sleep: blocked on I/O (commonly disk or network filesystem) and unable to respond to signals, including SIGKILL, until the wait resolves.
load average, an exponentially decayed moving average, over 1/5/15 minute windows, of the count of processes in state R plus state D; a queue length metric, not a CPU percentage metric.
/ / /, the CPU state breakdown in top's header: user space execution time, kernel/system time, time idle waiting on I/O, and genuinely idle time, respectively.
iowait, CPU time counted as idle specifically because the next runnable work is blocked on I/O rather than because there's truly nothing to do.
await (from iostat), the average time an I/O request spends waiting to be serviced by a device; the number that separates "disk is busy" from "disk is saturated."
wchan, the kernel function name a sleeping process is currently blocked inside, readable per process to see where in the kernel a D state process is parked.

Going deeper./concepts.md, the full ten rung ladder this lesson belongs to; Rung 2  is the prerequisite for reading 's context switch counters directly, and Rung 9  turns this rung's workflow into the broader USE method sweep across every subsystem, not just CPU and I/O./rubric.md, self check against the Level 3 descriptors before moving to Rung 4./tools.md, the top/htop and iostat entries there go deeper on power moves (sorting by hypothesis, correlating await with app level p99 latency) than this lesson has room for././operating systems/ index.md, the theory side guide for anyone who wants the actual scheduling algorithms and complexity guarantees behind CFS, rather than the applied "what do I do at 3am" version taught here.


Part 8. File Descriptors And Limits.

File Descriptors and Their Limits.
The kernel hands out a fixed number of tickets per process, files, sockets, pipes, and timers all draw from the same pool, and running out doesn't crash you, it starves you one denied open at a time.

Tier: Rung 4, The Descriptor Accountant
Lesson handle: Everything is a file descriptor, and the box only prints so many tickets, leaks don't crash you today, they bankrupt you Thursday.

Intuition.

Picture a hotel coat check counter. Every time you hand something over, a coat, an umbrella, a suitcase, the attendant gives you a numbered ticket and hangs your item on a numbered hook. Doesn't matter what it is: coat, umbrella, briefcase, they all get the same kind of ticket, filed on the same wall of hooks. The attendant only has so many hooks. Once they're full, the next person in line gets turned away at the counter, even if the thing they're carrying is tiny.

That's a file descriptor table. Every process gets a numbered array of "tickets" (small integers: 0, 1, 2, 3.) and every open thing the process is using, a regular file, a TCP socket, a pipe between two processes, a timerfd, an eventfd, a directory it's watching with inotify, occupies one slot in that array. The kernel doesn't care what's behind the ticket. read and write and close all take the same kind of integer and dispatch to wildly different kernel subsystems depending on what's actually hanging on that hook. This is the load bearing idea of the whole rung: "file descriptor" is a much bigger category than "file." fd 3 might be. fd 4 might be a socket to a client in Ohio. fd 5 might be a pipe feeding a log line to a child process. They're all just integers in the same table, and the table has a printed limit on its cover.

And here's the part that makes this rung specifically dangerous in production: the coat check counter doesn't fall over when it's full. It just starts refusing new coats. Your service doesn't crash when it leaks file descriptors, it keeps serving the requests it can already handle, and it quietly refuses every new thing that needs a descriptor: new client connections, new files it tries to open, new outbound calls to a database. From the outside this looks like the service "getting flaky," not "the service is broken", which is exactly why fd exhaustion is a favorite 3am mystery. Nobody restarted anything, nothing paged loudly, and yet new connections are failing while old ones work fine. That's the signature of an emptying pool of hooks, not a dead attendant.

The other half of the intuition: the hook count isn't one number, it's two, and they mean different things. There's a soft limit, the number currently enforced, which the process (or an admin) can raise on its own up to a ceiling, and a hard limit, the ceiling itself, which only a privileged process can raise. Think of it as: the soft limit is how many hooks are currently unlocked for use, and the hard limit is how many hooks exist on the wall at all. A process bumping its own soft limit up to the hard limit at startup is completely normal and expected; a process trying to open more fds than its hard limit allows gets told no, permanently, until someone with more privilege changes the wall itself.

What's actually happening.

The fd table, concretely.

Every process has a small table (visible to you as ) where each entry is a file descriptor, an integer, and each integer maps to an open file description in the kernel, which in turn points at whatever's actually open: an inode on disk, a socket's protocol state, a pipe's ring buffer, a timer's countdown. Three fds exist by convention in almost every process before it opens anything at all:

fd 0/1/2 are stdin/stdout/stderr (redirected to and log files here, completely ordinary for a daemon). fd 3 and 4 are sockets, you can tell because the symlink target is rather than a path; use ss to find out which connection that inode corresponds to (Rung 9's tool belt covers this pairing). fd 5 is a real file on disk. fd 6 is a pipe, probably feeding logs to a child process or a log rotation helper. Every one of these is a "file descriptor" in the kernel's eyes, and every one of them counts against the same limit. This is the single fact that trips people up the first time: a process that "only has 50 files open" can still hit EMFILE if it also has 950 sockets open, because the counter doesn't distinguish.

Soft limit, hard limit, EMFILE.

RLIMIT NOFILE is the kernel's resource limit knob for "how many fds can this process have open at once." It comes in the pair described above:
Soft limit, the limit actually enforced right now. A process can raise its own soft limit up to the hard limit without any special privilege (this is what well behaved daemons do at startup, bump the soft limit to match the hard limit so they aren't needlessly constrained).
Hard limit, the ceiling. Raising the hard limit itself requires privilege (CAP SYS RESOURCE or root), which is why it's set by an administrator or a service manager, not by application code.

When a process tries to open one more fd than its current soft limit allows, the call fails and errno is set to EMFILE, "too many open files." This is worth memorizing on sight because the name is misleading: it has nothing to do with disk space, disk being full, or actual files in the conventional sense. It means "this process's fd table is full," full stop, and the fix is either "raise the limit" or "stop leaking," never "free up disk space."

There's a sibling error, ENFILE, which is the system wide open file table being exhausted rather than one process's table, much rarer on a modern box with sane defaults, but worth knowing the name exists so you don't confuse the two when reading a log.

Where the limit is actually set, and why it stacks.

This is the part that turns "raise the limit" from a one line fix into a real debugging exercise, because the limit isn't set in one place. It's set at every layer between the kernel and your application, and the lowest number in the stack wins, raising a limit at one layer does nothing if a layer below it is still clamping you tighter.

Each layer can only tighten what the layer above it allowed, the effective limit at E is the minimum of every value above it, not the maximum.

Walking that in order:
The kernel wide ceiling, fs.nr open, a sysctl, caps the absolute maximum any process on the box can ever request, no matter what any other layer says. You will rarely need to touch this; it's usually generous by default.
The service manager, on a systemd box, the unit file's directive sets the hard (and optionally soft) limit for every process that unit spawns. This is the layer most production incidents actually live in, because it's easy to set once at deploy time and forget, and it's not the same number a developer's local shell has.
The container runtime, if the process is in a container, the runtime can impose its own ulimits on the container independent of what the systemd unit on the host says, and independent of the host's own defaults. A container that looks like it should have 65536 fds available can still be silently capped lower by its runtime config.
The interactive shell, in a shell only affects that shell and whatever it execs, and it resets to the distro/PAM default in a fresh session. This is the number a developer sees when they type at a terminal and the number that is almost never the number their production daemon is actually running under, because the daemon wasn't started from that shell.

The trap this produces, over and over: someone raises LimitNOFILE in the systemd unit, redeploys, and the process still hits EMFILE, because the container runtime underneath is still enforcing its own lower ceiling, or a stale PAM limits.conf is clamping the login session that launched a supervisor process which then spawned the real daemon. The fix is never "raise the limit" in the abstract; it's "find which layer is actually the binding constraint," and the only way to know that for certain is to ask the running process itself, not any config file describing what it's supposed to have.

Asking the process, not the config.

Every layer above is a claim about what the limit should be. Only one file tells you what it actually is for a specific running process, right now:

Read left to right: soft limit 1024, hard limit 4096. That process can open up to 1024 fds before hitting EMFILE on this run, and it (or something with the right privilege) could raise that soft limit up to 4096 without a restart, but not past 4096 without a privileged intervention and possibly a restart. This is the number that governs the process right now, not what reports in a fresh terminal, not what the systemd unit file claims, not what the container image's Dockerfile comments say it should be. If those three sources of "should be" disagree with, the file wins, because it's reading the kernel's actual bookkeeping for that PID, not a description of intent.

Counting what's actually open.

The fastest fd leak check that exists is counting entries in:

987 open fds against a soft limit of 1024 is not "fine", it's a process fifteen tickets away from refusing new work, and if that number climbs by a few dozen every time you sample it a few seconds apart, you've confirmed a leak in progress without needing any other tool:

Fifteen new fds in five seconds, on a process that isn't obviously handling fifteen new long lived connections, is the fd leak equivalent of watching the RSS climbing every refresh signature in top, a trend across two reads, not a single alarming number.

Counting tells you how many. It doesn't tell you what kind, is this fifteen new client sockets that should have closed, fifteen log files reopened in a retry loop, fifteen leaked pipes from a subprocess spawner? For that you read the actual symlink targets, which is where lsof earns its keep.

lsof for leak hunts.

lsof ("list open files") is the ledger view of the same information gives you, but formatted for reading and searchable across the whole system rather than one process at a time:

The signature leak hunt move: run this against a process whose fd count is climbing and look for the same target repeated many times, dozens or hundreds of lines pointing at the same remote address, or the same log file path opened over and over instead of being reused. That repetition is the leak, named. A connection pool that opens a new socket per request and never returns it to the pool looks exactly like this: one line per leaked connection, all pointing at the same downstream service, accumulating without bound.

lsof's other signature job, adjacent to leak hunting but worth knowing by name: the "disk is full but du shows nothing" mystery. A process holding an fd open to a file that's since been deleted keeps that file's disk blocks allocated until the fd closes, the space is gone, but no directory entry exists for du to walk and count. lsof is the tool that shows a file as while still open, which is the only way to see the ghost and know which process to restart to reclaim the space.

Why this is a slow death, not a crash.

The reason this rung earns the phrase "leaks don't crash you today, they bankrupt you Thursday": a leaked fd is cheap. One extra socket sitting in costs a few hundred bytes of kernel memory and one integer slot in a table with a thousand plus slots. Losing one slot changes nothing observable. The failure only becomes visible once the accumulated leak crosses the soft limit, and because most leaks accumulate slowly (one per request that hits a rare code path, one per retry without cleanup, one per connection pool miss), the crossing point can be days away from when the leak was introduced. The deploy that shipped the bug is long forgotten by the time the on call engineer sees the first EMFILE in the logs. That gap is the whole reason this is a staff level skill rather than a beginner one: recognizing the shape of a slow accumulation from a handful of samples, and tracing it back to a code path that stopped closing something, days after the code that caused it shipped.

The failure is invisible for almost the entire lifetime of the leak, then arrives all at once, and even then it only blocks new work, which is why it reads as "flaky" instead of "down."

The workflow (copy this).

When a service is refusing new connections, throwing EMFILE in logs, or you simply suspect a leak before it bites:
Confirm the symptom, not the theory. Grep logs for EMFILE, or a spike in failed open/accept/connect calls. This tells you fd exhaustion is the actual mechanism, not a guess.
Check the enforced limit for the live process.

Note both numbers. If soft is already near the hard ceiling, raising the soft limit further requires raising the hard ceiling too, which means going up a layer.
Count current usage.

Compare against the soft limit from step 2. If it's within a few percent of the limit, you've found your ceiling; proceed to step 4 to find why.
Sample the count twice, a few seconds apart, to distinguish steady state from a leak.

Flat between samples under similar load: this is steady state usage, and the fix is raising the limit at the right layer (step 6). Climbing between samples: this is an active leak, and the fix is in the application code (step 5), and raising the limit only buys time, not a cure.
If it's a leak, name what's leaking.

Look for many entries pointing at the same target, same remote address, same file path, same pipe pattern. That repetition names the code path (a connection pool that doesn't return connections, a retry loop that reopens instead of reusing, a subprocess spawner that never closes its end of a pipe).
If it's legitimate steady state usage exceeding the limit, find the binding layer and raise it there, not everywhere.
Walk the stack from the bottom: is this process under systemd ( in the unit), in a container (runtime ulimit config), or launched from a shell (, PAM limits.conf)? Raise the limit at the layer that's actually clamping it, and confirm the change took effect by re reading after a restart, never trust the config file's claim without that final read.
Verify. After a fix (code fix for a leak, limit raise for legitimate usage), repeat step 4's two sample check under real load. Flat counts, no more EMFILE in logs, is your confirmation, not the absence of complaints, which can just mean nobody's hit the ceiling yet again.

Produce the artifact.

Take a real process on a Linux box you have access to (a dev VM, a container, anything long running, a web server, a database, even your own shell) and produce, in order:
Its enforced soft/hard RLIMIT NOFILE, read from, not from in a fresh shell.
A current fd count via.
Two samples of that count five seconds apart, to state, with evidence, not assumption, whether that process is at steady state or actively leaking right now.
If lsof is available, the categorized breakdown of what's actually open: how many regular files, how many sockets, how many pipes, and for any repeated target, what it is.

Write the four numbers/observations down with the exact commands that produced them. The artifact is the transcript, not a summary, if you can't produce real output from a real box, the exercise hasn't been done yet.

Pitfalls.
Treating EMFILE as a disk space problem. The name "too many open files" sounds like storage. It is never storage. It is always the fd table. Checking in response to EMFILE wastes the first five minutes of every incident where someone hasn't internalized this rung.
Raising the limit in the wrong layer and declaring victory. Bumping in a systemd unit does nothing if the container runtime underneath is still enforcing a lower ceiling. The fix must target the layer that's actually the minimum in the stack, confirmed by re reading after the change, not assumed from the config that was edited.
Trusting in an interactive shell as the production number. It's the limit for that shell and its children, reset to a distro default on every fresh login, and very often not the number the actual daemon process inherited, especially if that daemon was started by systemd or a container entrypoint rather than from that shell.
Confusing steady state usage with a leak. A process that legitimately holds 900 fds because it's serving 900 concurrent long lived connections is not leaking, raising its limit is the correct and complete fix. A process climbing toward that number over hours with load unchanged is leaking, raising its limit only delays the same crash. The two sample trend check in the workflow is what tells them apart; a single snapshot cannot.
Forgetting that sockets, pipes, and timers count the same as files. Someone auditing "open files" by grepping lsof output for regular files  and concluding there's no leak, while the same process is bleeding sockets, has looked at a fraction of the table and missed the actual leak entirely.
Chasing a leak with lsof alone, without the two sample count first. lsof is a snapshot; a leak that opens and closes rapidly, cycling through many short lived fds, may not show an alarming picture in one pass even while the rate of churn is the real problem (exhausting some other resource, like ephemeral ports, faster than fds themselves). Confirm the trend with cheap repeated counts before reaching for the heavier tool.
Assuming the hard limit is infinite because it's "just a config." Hard limits require privilege to raise for a reason, and a process running as an unprivileged user genuinely cannot get past its hard ceiling no matter how the code is written, the fix has to happen at deploy/ops time, not in application logic.

Terms used.
File descriptor (fd), a small non negative integer, private to a process, that the kernel uses as a handle to an open file, socket, pipe, or similar resource. Everything a process has open, of any kind, is represented as one of these.
Open file description, the kernel side object an fd points to; tracks things like the current file offset and access mode. Multiple fds (in the same or different processes) can point at the same open file description, e.g. after fork.
RLIMIT NOFILE, the specific resource limit governing how many fds a process may have open simultaneously.
Soft limit, the currently enforced ceiling on open fds; a process can raise it (without special privilege) up to the hard limit.
Hard limit, the absolute ceiling on the soft limit; raising the hard limit itself requires privilege.
EMFILE, the errno returned when a process tries to exceed its own soft RLIMIT NOFILE. "Too many open files," scoped to this process.
ENFILE, the sibling errno for the rarer case of the system wide open file table being exhausted, rather than one process's limit., the shell built in for reading/setting the fd limit for the current shell and its child processes; not authoritative for a process started by another supervisor (systemd, a container entrypoint)., the systemd unit file directive that sets the fd limit for processes launched by that unit, independent of any interactive shell's ulimit., a directory of symlinks, one per open fd of that process, whose targets name what's actually open (a path, etc.). Counting entries is the cheapest fd leak check available., the file exposing the actually enforced soft/hard limits for a running process, the ground truth over any config file's claim.
lsof, "list open files," a userspace tool that formats and searches the same open fd information across processes, including sockets, pipes, and deleted but still open files.
Fd leak, a bug where a process repeatedly acquires fds (opens files, sockets, pipes) without releasing them, causing fd usage to climb over time until it crosses the soft limit.

Going deeper.

The next rung, L05, epoll and the Event Loops, depends directly on this one: an event driven server holding ten thousand sockets open simultaneously is, from this rung's point of view, ten thousand entries in one process's fd table, which is exactly why raising LimitNOFILE is one of the first production tuning steps for any high connection count service, and why the fd accounting instincts from this lesson are load bearing for understanding what epoll is actually multiplexing over.

For the tool belt view of lsof and alongside the rest of the 3am instrument panel, including where they sit relative to ss, strace, and the others in the escalation order, see tools.md. For self assessment against this rung's bar, see rubric.md. The full ladder this lesson is one rung of lives in concepts.md.

For the underlying kernel data structures behind file descriptors, the per process fd table, the system wide open file table, and the inode layer beneath both, the theory side of this material lives in the Operating Systems guide; this lesson deliberately stayed at the production diagnosis level rather than the kernel internals level.


Part 9. Epoll And Event Loops.

The Multiplexer.
One doorman, ten thousand doorbells, epoll is how a single thread answers every ringing socket without ever standing in front of a door it doesn't need to.

Tier: Rung 5, The Multiplexer
Lesson handle: epoll is one doorman watching ten thousand doorbells, Node and nginx are just loops asking "who rang?"

Intuition.

Picture an apartment building with ten thousand units, each with its own doorbell. The old way to staff this building: hire ten thousand doormen, one per door, each one standing there doing nothing until their specific bell rings. That's thread per connection. It works fine for ten doors. At ten thousand doors you've hired ten thousand people, and payroll (context switch overhead, per thread stack memory, scheduler bookkeeping) crushes you before a single package gets delivered. This is the wall known as C10K, the point in the late 1990s where "one OS thread per connection" stopped being an engineering choice and became a load bearing failure mode.

The fix isn't a smarter doorman hiring algorithm. It's replacing the doormen with one person and a panel of ten thousand lights. Every doorbell wires to a light on the panel instead of to a dedicated human. That one person's entire job is: stare at the panel, and when a light turns on, go answer that specific door. They are never standing at a door that isn't ringing. They are never idle but assigned. One person, ten thousand potential callers, and the only work performed is work that's actually ready.

That panel is epoll. The one person is the event loop. And "ready" is the key word, the doorman isn't told what the visitor wants, only that someone is there. Figuring out what they want (reading the actual bytes off the socket) is still a separate step the doorman does after the light tells them where to look. This distinction, being told a door is ready to be answered, versus being told the whole delivery has already been carried up and left on the table, is readiness vs completion, and it's the seam that separates epoll style I/O from newer completion based models. epoll tells you where to look, not what's there.

What's actually happening.

Blocking I/O and why thread per connection dies.

A normal blocking read on a socket does exactly what it sounds like: the calling thread parks until data shows up. If nginx or your app server spun up one OS thread per client connection, each thread would spend nearly its entire life blocked inside read, waiting. The kernel still has to schedule those threads, give each one a stack (typically megabytes, not bytes), and context switch between them. At 10,000 concurrent idle but connected clients, completely normal for a chat app, a long poll API, or anything holding connections open, you have 10,000 threads that exist purely to wait. The machine grinds down not from work but from bookkeeping about waiting.

Non blocking I/O changes the contract: instead of parking until data arrives, the syscall returns immediately, either with the data or with an error meaning "nothing's ready yet, ask me later." That solves the parking problem but creates a new one, if you have one thread and ten thousand sockets, and none of them block, how does that thread know which of the ten thousand actually has something to do? Calling read on all ten thousand every loop iteration just to find the three that are ready is its own disaster, that's the naive select/poll approach, and it's O(n) per wakeup, which falls over long before C10K.

epoll: readiness notification that scales.

epoll is the Linux answer: register your sockets once, then ask the kernel "which of these are ready?" and get back only the ready ones, not a scan of everything, a direct list. The kernel maintains the interest list internally (an event source tied to file descriptors) so the cost of epoll wait scales with the number of ready events, not the number of registered ones. That's the whole trick. Ten thousand registered, idle sockets cost you nothing per wakeup; three ready sockets cost you exactly three entries in the return list.

The syscall trio, concretely:
epoll create1 makes the panel itself, one epoll instance (epfd), independent of how many doorbells eventually wire into it.
epoll ctl wires a doorbell to the panel. EPOLL CTL ADD registers sockfd for EPOLLIN (readable) events; there's also EPOLL CTL MOD to change what you're watching for on an existing fd, and EPOLL CTL DEL to unwire it.
epoll wait is the doorman standing at the panel. It blocks (here, means "wait forever") until at least one registered fd is ready, then fills with only the fds that actually have something to say and returns n, the count.

One epfd can have thousands of fds registered against it. epoll wait never walks all of them to figure out who's ready, the kernel already knows, because it updates its own internal readiness list as data arrives on each socket, and epoll wait just hands you the current contents of that list.

Level triggered vs edge triggered.

There are two ways epoll can report "ready," and mixing them up produces some of the ugliest, hardest to reproduce bugs in this whole area.

Level triggered (the default, EPOLLIN) means: as long as there is unread data sitting in the socket's buffer, epoll wait will keep telling you that fd is ready, every single call, until you actually read all of it. This is forgiving, if you read some of the available data and move on to service other fds, the socket just stays "ready" and you'll be reminded next time around. It behaves the way you intuitively expect a doorbell to behave: the light stays on until someone actually answers the door.

Edge triggered (EPOLLET) means: you are notified exactly once, at the transition from not ready to ready, the moment new data arrives. If you don't drain the socket completely on that notification (loop read until you get EAGAIN), no more notifications are coming for that data. It's like a doorbell that only rings once, on the exact moment a new visitor first steps into the lobby, if you weren't listening, or you got distracted mid delivery, no more rings alert you that the visitor is still there. Edge triggered is more efficient (fewer epoll wait wakeups) but strictly demands the consuming code loop until it hits EWOULDBLOCK/EAGAIN on every readiness event, or data silently stalls in the buffer with no future notification to remind you it's there. This is precisely why the concept note in the ladder calls out that level vs edge triggered "matters for the code that consumes readiness", get the drain loop wrong under edge triggered and you've built a event loop with an invisible off by one connections that just. stop.

How nginx and Node actually use this.

nginx runs a small, fixed pool of worker processes, typically one per CPU core, set by worker processes. Each worker runs its own event loop around epoll (nginx calls this the epoll event module, one of several pluggable I/O backends it supports), and each worker independently holds thousands of connections. This is why nginx tuning talks about worker connections (the per worker fd ceiling) multiplied by worker processes for total capacity, and why one worker pegged at 100% CPU doesn't take down the others, they're separate processes with separate epoll instances.

Node.js takes a different shape: a single main thread runs the event loop, and under the hood that event loop is built on libuv, which on Linux wraps epoll for network I/O (and uses a separate thread pool for things the OS can't do async, like some filesystem calls and DNS). When you write in Node, you are, at the syscall layer, registering a callback that libuv's epoll loop will eventually notice is ready and invoke. This is why a single Node process can hold ten thousand open sockets on modest hardware and feel totally idle at 0% CPU while doing it, those ten thousand sockets aren't costing anything until their doorbells actually ring.

Why CPU bound work stalls every connection.

Here's the part that trips people up in production, and it's the direct, unavoidable consequence of the single loop design: the event loop is one thread. It alternates between "ask epoll who's ready" and "run the callback for each ready fd." If one of those callbacks does something CPU heavy and synchronous, parsing a huge JSON payload, running a regex against a pathological input, doing a tight synchronous loop over a large array, the loop cannot go back to epoll wait until that callback returns. Every other connection, including ones with data sitting ready right now, waits. Not because they're not ready, because the one doorman is still standing at a different door doing something that isn't answering it.

This is the single most important operational consequence of this whole rung: in a single threaded event loop server, one slow synchronous handler stalls every connection on that process, not just the one that triggered it. It's the direct opposite of the thread per connection model, where one slow request only ever blocks its own thread. You traded "ten thousand threads of overhead" for "one shared lane that everyone must take turns in", and the price of that trade is that anyone hogging the lane blocks the whole building.

Listen backlog and accept queues.

Before any of this readiness machinery even applies to a new connection, that connection has to be accepted. A listening socket has a backlog, a queue of completed but not yet accepted TCP connections, sized by the second argument to listen (and capped by kernel settings). If your app's event loop is busy running that slow synchronous handler from the paragraph above, it's also not calling accept, and new connections pile up in that backlog instead of ever reaching your code. Once the backlog is full, the kernel starts refusing new connection attempts outright, from the client's perspective this looks like the server timed out or actively refused the connection, even though the process is technically alive.

You can observe this queue directly and see exactly this symptom mid incident:

On a LISTEN line, is the current depth of the accept queue and is the configured backlog limit, so against a backlog means the queue is nearly full: the app isn't calling accept fast enough to keep up, and it's about to start silently dropping new connection attempts. This is the same tool and the same reading covered in tools.md's ss section, it's worth internalizing that a stalled event loop and a filling accept queue are the same failure, observed from two different vantage points.

Here's the shape of the whole story end to end, a new connection's path from wire to your callback, and where a CPU bound handler jams the works:

And the readiness cycle itself, as a conversation between the loop and the kernel:

Notice the loop body: epoll wait blocks the whole time there's nothing to do, costing zero CPU, and the moment it returns, the app's own callback execution is the only thing standing between "loop is free again" and "loop is stuck." That's the entire mental model this rung asks you to hold: readiness notification is nearly free; what you do with each notification is the only thing that can hurt you.

The workflow (copy this).

This is the diagnostic sequence for "connections are slow / hanging / getting refused" on an epoll based server (nginx, Node, most modern async servers).
Confirm the process is actually alive and not swapped/killed., if it's gone, this isn't a multiplexer problem, it's Rung 6/7/8 territory (OOM, crash, signal).
Check the accept queue on the listening socket. for the port in question. climbing toward (the backlog) means new connections aren't being accepted fast enough, the event loop is busy or blocked, not "the network is broken."
Form the hypothesis: is the loop blocked, or just genuinely overloaded? Check CPU for that process/worker. A single core pegged at 100% (visible in htop's per core view) with the accept queue filling is the single threaded hot loop signature, one callback is hogging the loop. Low CPU with a filling queue instead points at something else entirely (the process is stuck in D state on I/O, or actually deadlocked, different diagnosis, different rung).
If CPU is pegged and it's a Node process, find the synchronous culprit. This is where you'd reach for perf and a flame graph (Rung 10) if you have the access and it's warranted, the wide plateau in an on CPU flame graph is your blocking handler. Short of that, a stack sample or knowing your own code (regex on user input, synchronous JSON.parse on a huge body, a tight loop over an unbounded array) usually points straight at it.
For nginx specifically, check whether it's one worker or all of them. shows the worker processes; if only one is pegged, that's one worker's connections stalling while the rest of the pool is fine, confirms the per process isolation is doing its job, and the fix is in whatever that one worker is executing (a slow upstream, a pathological request), not the whole fleet.
Fix at the right layer. The multiplexer itself is not what's broken, it's doing exactly what it's built to do (report readiness cheaply). The fix is always in what runs after readiness is reported: move CPU bound work off the loop (a worker thread, a worker process, a queue), bound the size of synchronous operations, or increase parallelism (more nginx workers, cluster mode in Node) if the load is legitimately more than one loop can serve.

Produce the artifact.

The artifact for this rung is a live before/after read of the accept queue that ties the concept to something you actually ran, not just a definition you can recite.

Healthy: is (or small and stable), every completed connection is being accepted about as fast as it arrives.

Now put load on it while a synchronous handler is running (a deliberately blocking route is the easiest way to reproduce this on your own box, a handler that does something like a tight CPU loop for a second or two before responding), and read it again mid storm:

jumped to against a backlog while the process is technically still up and technically still "running." That gap between "the process is alive" and "the process is actually answering the door" is the artifact, it's the difference top's process list alone will never show you, because from top's point of view the process just looks busy, not stalled. Pair that reading with or htop showing one core pinned at 100%, and you have the full diagnostic pair: high CPU on the process, growing on its listening socket, same incident, two vantage points, one conclusion, the event loop is stuck executing a handler and isn't coming back to accept or epoll wait until it finishes.

Pitfalls.
Assuming a live process means a healthy process. A Node process stuck in a synchronous handler is 100% alive, still appears in ps, and is completely deaf to new work. "Is it running" and "is it answering" are different questions, and only the second one matters to a user hitting refresh.
Blaming the network when the real problem is the accept queue. "Connections are timing out" gets misdiagnosed as a network issue constantly. Check on the listening socket before you touch a firewall rule or a load balancer config, a filling accept queue with a healthy network underneath produces the exact same user facing symptom as an actual network outage.
Writing edge triggered code that doesn't drain the socket. If you ever hand roll epoll (rare in application code, usually you're one layer above it in libuv or nginx's own abstraction, but it happens in low level services), forgetting to loop read to EAGAIN under EPOLLET means data silently stops flowing on that connection with no error and no further notification. It looks like the peer stopped sending, when really you stopped listening.
Treating "the event loop" as magic instead of "epoll wait in a while loop." Once you've internalized the syscall trio, stops being a mystical framework concept and becomes a specific, boring, mechanical thing: block on epoll wait, iterate the ready list, run callbacks, repeat. That demystification is the actual point of this rung, it's what lets you reason about why a slow callback breaks everything else, instead of just being told that it does.
Assuming more worker processes or more Node cluster workers is a free fix. It buys you more independent event loops (more doormen, each with their own panel), which does help when load is legitimately parallel. It does nothing for a single request that's pathologically slow on its own, that request still stalls whichever one loop it lands on. Scaling out workers and fixing a blocking handler are solving two different problems that happen to produce the same symptom.
Confusing "high load average" from Rung 3 with this rung's stall. A stalled event loop from a CPU bound handler shows up as high and a pegged core, not as the D state driven load average inflation covered in Rung 3. Different mechanism, similar sounding "the box feels slow" complaint, the CPU state line in top is what tells them apart.

Terms used.
C10K, the historical shorthand for the "ten thousand concurrent connections" scaling wall that thread per connection architectures hit; the problem epoll style multiplexing exists to solve.
blocking I/O, a syscall (like a plain read) that parks the calling thread until the operation completes.
non blocking I/O, a syscall that returns immediately, either with data or with an indication that none is available yet, so the caller never parks.
readiness vs completion, readiness notification (epoll) tells you an fd can be read/written now, and you still have to perform the I/O yourself; completion notification tells you an I/O operation already finished and here's the result. epoll is a readiness model.
epoll create1 / epoll ctl / epoll wait, the three syscalls that make up the epoll interface: create an epoll instance, register/modify/remove interest in a file descriptor, and block until some registered fd is ready.
level triggered, the default epoll notification mode: you keep getting notified about an fd as long as unread data (or writable space) remains on it.
edge triggered (EPOLLET), a notification mode where you're told only once, at the transition into readiness; the consumer must fully drain the fd on each notification or miss future data silently.
event loop, the pattern of repeatedly calling epoll wait (directly or via a library like libuv) and dispatching callbacks for whatever comes back ready.
libuv, the C library underneath Node.js that implements its event loop, wrapping epoll on Linux for network I/O and a thread pool for blocking operations the OS can't do asynchronously.
listen backlog, the size limit, set via listen, on the queue of completed but not yet accepted TCP connections a listening socket will hold.
accept queue, the actual queue of those completed, waiting connections; its current depth is what 's column shows on a LISTEN line.
worker processes / worker connections, nginx configuration directives controlling how many worker processes run (each with its own event loop) and how many connections each one may hold open at once.

Going deeper./concepts.md, the full ten rung ladder this lesson belongs to; Rung 4 (fd limits) and Rung 9 (the 3am tool belt, including ss) are the closest neighbors./tools.md, the ss entry covers the accept queue and socket state reading used throughout this lesson in full depth, including the //retransmit distinctions this lesson didn't need but the next incident might././networking/ index.md, TCP handshake mechanics, backlog tuning, and the wire level detail underneath "a connection completes and joins the accept queue."././nodejs/ index.md, libuv, the event loop phases, and Node specific patterns for keeping CPU bound work off the main thread (worker threads, clustering)././concurrency/ index.md, the broader landscape of concurrency models this single threaded loop plus multiplexer approach sits within, alongside thread pools and actor models.


Part 10. Memory In Production.

Memory in Production.
Linux hoards free RAM as cache on purpose, unused memory is wasted memory, and "available" is the only number that tells the truth.

Tier: Rung 6, The Memory Realist
Lesson handle: Linux hoards free RAM as cache on purpose, unused memory is wasted memory, and "available" is the only number that tells the truth.

Intuition.

Picture a restaurant kitchen at the end of a busy lunch rush. The walk in fridge is packed, not because the kitchen hoards food, but because prepped ingredients sitting in the fridge are cheaper to grab than driving to the supplier every time an order comes in. A line cook glancing at the fridge and yelling "we're almost empty, we have no room for tonight's delivery!" would be wrong twice over: the fridge isn't full of things nobody can touch, and clearing it out to make the shelves look emptier would only mean re buying everything tomorrow at a worse price. The kitchen manager doesn't ask "how much empty shelf space is there right now", she asks "how much of what's on those shelves can I evict in thirty seconds if a big order comes in." That second number is the only one that predicts whether tonight's rush causes a problem.

Linux runs the same kitchen. Every time your process reads a file, the kernel keeps a copy of those disk blocks in RAM, the page cache, on the theory that you, or the next process, will probably want them again soon, and RAM is a thousand times faster than disk. That cache isn't a leak, isn't "used" in any sense that should worry you, and isn't idle: it's food in the walk in, ready to be evicted the instant something more important needs the shelf. A box that reports 400MB "free" and 13GB "buff/cache" is not a box on the edge of an outage. It's a box running exactly as designed, RAM that isn't holding your data is RAM the kernel considers wasted, so it fills the rest with whatever disk blocks were touched most recently.

The operator who panics at the free column and starts in production is the line cook clearing the walk in to impress an inspector, and then tomorrow's rush is slower because everything has to be re fetched from the supplier (disk) instead of grabbed off the shelf (cache). The operator who's earned this rung reads a different column, understands why it exists, and only starts worrying when that column, not the misleading one, gets small. And when memory genuinely runs out, this rung is also about knowing exactly what happens next: not a graceful error, not a polite retry, but a kernel process, the OOM killer, walking into the kitchen and picking someone to fire, on purpose, because the alternative (the whole restaurant seizing up) is worse.

What's actually happening.

Virtual memory vs RSS: the map and the territory.

Every process on Linux believes it has its own private, enormous address space, on a 64 bit system, conceptually up to 128TB of user space addresses to play with. That's the map. It is almost entirely fiction. The map is a table of promises: "if you ever touch this address, I'll figure out where the real data lives." The actual physical RAM a process is using right now, the territory, is a much smaller number called the Resident Set Size (RSS).

reports both, and the gap between them is normal, not alarming:

That's a process with a 3GB virtual address space (VmSize) but only 403MB actually resident in physical RAM (VmRSS). This is completely ordinary for a JVM or a Node process that memory maps large files, reserves address space for a heap it hasn't fully touched yet, or links in shared libraries counted once per library but mapped into every process that uses them. A JVM reporting "30GB VIRT" in top is very often fine, it reserved that address space up front for heap flexibility and garbage collector bookkeeping; it hasn't necessarily touched anywhere near 30GB of physical pages. The number that tells you what's actually costing you RAM is RSS, not VIRT, and even RSS double counts shared library pages across every process mapping them, which is why summing RSS across and comparing it to free's total will never quite add up.

Page faults: how virtual becomes real.

The mechanism that turns a virtual address into a physical page is the page fault, not a bug, a normal part of how memory works on every modern OS. When a process touches a virtual address for the first time, the CPU's memory management unit finds no physical page mapped there yet and traps into the kernel. The kernel then does one of two things:
Minor fault: the kernel needs to map a physical page, but the data is already somewhere accessible, a copy on write page shared with the parent after fork, or a page already sitting in the page cache from an earlier read. This is cheap: no disk I/O, just kernel bookkeeping to wire up the page table entry.
Major fault: the data genuinely isn't in RAM anywhere and has to be pulled from disk, a fresh mmap'd file region nobody's touched, or (in the worst case) a page that got swapped out and now has to be swapped back in. This is expensive: it means an actual disk read sits between the process and the instruction it was trying to execute.

A process that's mostly taking minor faults is warming up normally or benefiting from copy on write. A process suddenly taking a burst of major faults is either reading cold data off disk for the first time at scale, or, far more ominously, thrashing against swap. ps and both expose fault counters, and a rising major fault rate on a process that used to be quiet is one of the clearest early warning signs that memory pressure has turned into an active problem, before load average or even move.

The page cache and why free lies to you.

This is the crux of the whole rung. Linux treats unused RAM as a missed opportunity. Every block read from disk gets cached; every block written gets buffered before it's flushed. Over time, on a box that's been up for more than a few minutes, nearly all "free" RAM migrates into this cache, because the kernel would rather have something useful sitting there than nothing.

Five columns, and three different stories depending which one you read:
used (2.1Gi), RAM actually allocated to running processes' RSS. This is closer to "your workload's real footprint" than any other column here.
free (412Mi), RAM touched by nothing at all, not even cache. This is the number that panics people, and it is almost always the wrong number to look at. A healthy long running box drives this toward zero on purpose, because the kernel is filling every spare page with cache.
(13Gi), page cache (file data) plus buffers (block device metadata). This is the walk in fridge: reclaimable on demand, evicted first before anything painful happens.
available (12Gi), the kernel's own estimate of how much memory a new application could get without triggering swap, accounting for how much of is realistically reclaimable right now. This is the column that answers the only question that actually matters: "if something asks for a gigabyte right now, does it get it instantly, or does something bad happen?"

Read this row honestly: free says 412Mi and looks like an emergency. available says 12Gi because nearly all of that 13Gi of buff/cache is reclaimable on demand, the kernel can drop clean cache pages instantly, no writeback needed, the moment a process asks for that RAM. The box is not in trouble. It's doing exactly what a well tuned kernel does with spare capacity.

The corollary: the metric worth alerting on is available, trending toward zero, not free, which is supposed to be small. A dashboard that pages someone because "free memory" dropped below 10% on a box that's been up for a week is a dashboard measuring the wrong thing, and it will train your team to ignore pages, the worst outcome an alert can produce.: where free gets its numbers from.

free is, like everything else in this guide's tradition, just a formatted read of:

MemAvailable is computed by the kernel itself, not derived by free after the fact, it's the kernel's own reclaim estimate, factoring in how much of Cached and reclaimable slab is actually free able without stalling anything. Active vs Inactive split working set pages the kernel thinks are in real use from pages that are candidates for reclaim soon, the kernel's own LRU style aging of the cache, deciding what to evict first when the pressure does eventually arrive.

Overcommit and why the OOM killer exists.

Here's the design decision that makes all of this necessary. When a process calls malloc or a JVM reserves heap, the kernel, by default, does not guarantee that physical RAM backs every byte of that allocation. It hands back a virtual address range and a promise, on the reasonable bet that most processes never touch every page they allocate (a JVM reserving 30GB of virtual heap and touching 4GB is the norm, not the exception). This is overcommit: the kernel lets the sum of all allocations across all processes exceed physical RAM plus swap, because in practice it almost never has to make good on all of them at once.

But sometimes it does. Enough processes touch enough of what they allocated, page cache can only be squeezed so far, and swap, if it exists, fills too. At that point the kernel has made a promise it cannot keep to someone, and it has exactly one honest move left: kill a process to free its memory immediately, rather than let every process on the box grind to a halt fighting over the last few pages. That's the OOM killer, not a bug, not a crash, a deliberate last resort mechanism that exists because overcommit exists. Overcommit without an OOM killer would mean the kernel occasionally lies with no recovery plan; the OOM killer is the recovery plan.

oom score and who dies.

The OOM killer doesn't pick a victim at random. Every process has an oom score, the kernel's live computed badness rating, weighted heavily by how much RAM the process is actually using (RSS driven, roughly proportional to the process's share of total memory), with root and privileged processes given some protection. You can read it directly:

And you can bias it, per process, without changing how much memory it's allowed to use, via oom score adj, a range from 1000 (never kill this, effectively immune) to +1000 (kill this first, always):

This is the deliberate, calm Tuesday afternoon decision the tools guide points at: decide in advance which processes must survive memory pressure, usually the process actually serving traffic, or a small critical daemon, and which are safe to sacrifice, rather than discovering the kernel's priorities for the first time during an incident. A database connection pooler you can restart cleanly is a fine sacrifice; the primary app process holding thousands of live connections is not.

Reading the verdict.

When the OOM killer fires, it doesn't fail silently, it writes its reasoning straight into the kernel log, because this is the single most consequential decision the kernel makes about your workload, and it wants a record:

and here are exactly the VmSize/VmRSS pair from, captured at the moment of death, read them the same way: is the map, is the anonymous (non file backed) memory actually resident, which is the number that mattered to the kill decision. tells you this process had no special protection, the default. If your critical process shows up here with, that's the fix, not a mystery: it should have been biased negative before the incident, not after.

Persist this log off box before the crash, not after. A container that gets OOM killed and then restarted or rescheduled takes its dmesg buffer to the grave with it, the only surviving evidence of why something died is whatever you shipped out before it happened.

Swap and swappiness: the honest tradeoff.

Swap is disk space the kernel can use as an overflow for RAM, pages that haven't been touched recently get written out to make room for pages that have. The production debate about swap isn't "on or off," it's "what do you want to happen under pressure, and how fast." Swap present and used heavily means requests that touch swapped out memory now pay disk read latency instead of RAM read latency, often two to three orders of magnitude slower per access, and if it's happening across a large working set, indistinguishable from the box being nearly dead: high load average, terrible p99 latency, low CPU utilization because everything's blocked on I/O. No swap at all means the only release valve when memory runs out is the OOM killer, a hard, sudden, but fast and bounded failure instead of a slow, mysterious, unbounded one.

vm.swappiness (0, 100) tunes how aggressively the kernel prefers reclaiming page cache versus swapping out anonymous memory when the two compete for eviction; a low value tells the kernel to hang onto anonymous pages and reclaim cache first, favoring latency over cache hit rate. There's a real, defensible production position, many latency sensitive services run with swap disabled entirely, on the reasoning that a fast, visible OOM kill and restart is a better failure mode than a slow, silent swap death that pages an on call engineer with "everything is fine except nothing responds." Others keep a small swap file specifically as a buffer against a transient spike, accepting occasional latency blips in exchange for avoiding a kill. Both are legitimate; what's not legitimate at this rung is having no position at all and discovering the tradeoff live during an incident.

The full picture, end to end.

Overcommit is the promise; page faults are how the promise gets paid; reclaim and swap are the stalling tactics; the OOM killer is what happens when the kernel runs out of stalling tactics.

The order in that diagram is the whole rung condensed into one shape: cache is evicted before swap is touched, and swap is exhausted before anyone dies. If you understand why the kernel insists on that order, cheap and reversible first, expensive and slow second, irreversible last, you understand why panicking at a small "free" number skips five steps of a process that's actually working exactly as intended.

The workflow (copy this).

This is the sequence a staff level operator actually runs, top to bottom, when memory is the suspected problem, each step answers a specific question before moving to the next.

1. Is this box actually under memory pressure, or does it just look that way?

Read available, not free. Here available is 4.2Gi on a 15Gi box, tighter than the earlier example, but not yet an emergency. The swap line matters too: used out of means the kernel has already reached for swap once, which is a real signal worth investigating even if nothing has died yet.

2. Confirm at the source, not the summary.

If free and disagree, or free isn't installed on a stripped container image, this is ground truth, read it directly.

3. Who's actually holding the memory?

RSS in kB, sorted descending, this is the fastest way to name the process actually driving the pressure before you go any deeper on it specifically.

4. Confirm on the specific process: virtual vs resident, and whether swap has touched it.

VmSwap non zero on your top process is the confirmation that pressure has already crossed from "cache getting squeezed" into "your workload's own memory is being swapped out", a strictly worse place to be than step 1 suggested on its own.

5. Is this a leak in progress, or a stable high water mark? Sample the same file again a minute later and diff it.

RSS climbing steadily across samples with no corresponding traffic increase is a leak in progress, not a stable working set, different problem, different fix (a redeploy buys time; a leak needs a root cause).

6. Has the kernel already made a decision about this? Always check before theorizing further, the kernel may have already told you what happened.

If a kill already happened, you're not diagnosing a live risk anymore, you're doing forensics on a completed one, and the PID in this log (4790, not today's 4821) tells you this has happened before and the replacement process is heading the same direction.

7. Decide: reclaim will handle it, swap is the concern, or the OOM killer is imminent, and act accordingly. If step 1's available is comfortable and step 4's VmSwap is zero, there's no action beyond monitoring the trend from step 5. If swap is actively growing, the workflow's job is done, the fix is capacity (more RAM), a leak fix, or a deliberate oom score adj decision for which process should die first, not another round of tool hopping.

Produce the artifact.

The artifact for this rung is a short, honest incident note, the kind a staff engineer writes while triaging, not after, because it forces the discipline of reading the right column before reacting. Fill in real numbers from your own box (or the transcripts above if you're practicing) in this shape:

Fill that out on a real or example box and you have produced the artifact: a document that proves you read available instead of free, checked the source file when the summary was ambiguous, distinguished a stable high water mark from a leak, and consulted the kernel's own verdict before theorizing past it. That's the rung, on paper.

Pitfalls.

Panicking at free instead of reading available. This is the pitfall the entire rung exists to correct. free column near zero on a box that's been up more than a few minutes is the expected steady state, not a symptom. Running drop caches in production to make the free number look better doesn't free anything meaningful, it evicts a working cache and makes the next round of reads slower, trading a cosmetic dashboard fix for a real performance regression.

Confusing VIRT/VmSize with actual memory pressure. A process reporting tens of gigabytes of virtual size is not automatically a process in trouble. JVMs, Go runtimes, and Node all reserve address space liberally. RSS is the number that costs you physical RAM; VmSize is closer to a reservation than a bill.

Treating a major fault burst or a VmSwap uptick as noise. These are the earliest honest signals of real pressure, showing up before load average or move meaningfully. Waiting for the OOM killer to confirm the problem means you've already lost the window where a calm fix (scale up, restart the leaking process, adjust oom score adj) was still an option.

Discovering oom score adj defaults during the incident. Every process starts at unless someone deliberately set it otherwise. If the process that must survive a memory crunch has never been biased, the OOM killer will judge it purely by RSS share like everything else, which very often means it's the largest, most important process on the box that gets picked first, precisely because it's doing the most work.

Not persisting dmesg off box. A container that gets OOM killed and rescheduled takes its kernel log with it. Without shipping logs somewhere durable before the crash, "why did this die" becomes an unanswerable question the moment the container is gone, you're left inferring cause from symptoms instead of reading the kernel's own stated reasoning.

Treating "no swap configured" and "swap thrashing" as the same failure mode. They are opposite problems with opposite fixes. A box with no swap fails fast and loud (OOM kill, clear log entry, clear restart). A box thrashing on swap fails slow and quiet (rising latency, high load, low CPU, no crash, no obvious log line), often mistaken for "the database is slow" or "the network is flaky" for far longer than it should be, because nothing actually died to point the finger at memory.

Assuming a runtime inside a container sees the container's memory, not the host's. This is this rung's preview of Rung 8: a JVM or Node process that autosizes its heap off may be reading the host's total RAM, not the cgroup's memory.max, and will happily configure itself to use far more than it's actually allowed, setting up its own OOM kill before the workload even gets busy. The full mechanism is Rung 8's territory; the memory realist habit to carry forward is simply: never trust a runtime's self reported memory config without checking what ceiling it's actually running under.

Terms used.
Virtual memory / VmSize, the address space a process believes it has; mostly promises, not physical RAM.
RSS (Resident Set Size) / VmRSS, the physical RAM a process is actually using right now; the number that matters for pressure, not VmSize.
Page fault, the trap that occurs when a process touches a virtual address with no physical page mapped yet.
Minor fault, a page fault resolved cheaply, without disk I/O (shared page, already cached data).
Major fault, a page fault that requires an actual disk read; expensive, and a rising rate is an early pressure signal.
Page cache, disk data the kernel keeps in RAM for reuse; the majority of in free's output; reclaimed first under pressure.
available, free's honest column: how much memory a new allocation could get right now without triggering swap, accounting for reclaimable cache.
Overcommit, the kernel's default policy of allowing total virtual allocations to exceed physical RAM plus swap, on the bet most allocations are never fully touched.
OOM killer, the kernel mechanism that kills a process to reclaim memory when reclaim and swap can no longer satisfy demand; a deliberate last resort, not a crash.
oom score / oom score adj, the kernel's live badness rating driving OOM victim selection, and the per process bias ( 1000 to +1000) an operator can set in advance.
Swap, disk space used as RAM overflow; a real production tradeoff between slow but alive and fast but dead under pressure.
vm.swappiness, the kernel tunable (0, 100) controlling how eagerly anonymous memory is swapped out versus page cache being reclaimed first., the source of truth files this rung's tools read from, per Rung 2's whole thesis.

Going deeper./concepts.md, the full ten rung ladder this lesson belongs to; Rung 8 (cgroups and containers) extends this exact page cache and OOM story into the containerized case, where the limit that matters is memory.max, not the host's total RAM./rubric.md, self place before and after this lesson; Level 6 is the honest bar this lesson is written to clear./tools.md, the instrument panel treatment of free, and dmesg, framed as "what question does this answer" rather than "what does this command print."./debug.md, the debugging playbook that sequences these tools (and this rung's workflow) into a live incident response.


Part 11. Signals And Graceful Shutdown.

Signals and Graceful Shutdown.
SIGTERM is "last call, finish your drink"; SIGKILL is the lights coming on, write servers that leave politely at last call.

Tier: Rung 7, The Graceful Operator
Lesson handle: SIGTERM is "last call, finish your drink"; SIGKILL is the lights coming on, write servers that leave politely at last call.

Intuition.

A bar at closing time runs on a two stage protocol, and every regular knows it without being told. First comes last call: the bartender rings a bell, the lights stay warm, and the message is "stop ordering, finish what's in your glass, settle your tab, and head out on your own terms." Nobody gets physically removed at last call. You get time, not infinite time, but a real window, to wrap up whatever you were in the middle of. Then, at the far edge of that window, comes the second stage: the lights snap to full brightness, the music cuts, and anyone still in the room gets walked out by the bouncer whether their drink is finished or not. There is no third stage. Once the lights come on, the conversation about "just five more minutes" is over.

That's the entire shape of process shutdown on Linux, and once you see the bar in it you'll never unsee it. SIGTERM is last call, a request, not a demand, sent by whoever is closing the place down (a deploy script, systemd, an orchestrator scaling down a pod). It's a tap on the shoulder that says "wrap it up," and a well written process listens for it, stops accepting new orders, lets the ones already in flight finish, and closes the tab on its own terms, this is what "graceful shutdown" means, precisely and only. SIGKILL is the lights coming on: unconditional, immediate, and, critically, impossible to negotiate with. A process cannot install a handler for SIGKILL any more than a bar patron can convince the bouncer the lights aren't really on. The kernel doesn't deliver SIGKILL to the process at all in the usual sense; it just terminates it, full stop, no cleanup code runs, no "finally" block fires, no in flight request gets to finish its response.

The reason this rung exists is that most engineers have only ever seen the second stage. becomes muscle memory precisely because it always works, and a process that never learned to respond to last call teaches its operators, through repeated painful experience, that the bouncer is the only tool that reliably ends a shift. But every SIGKILL against a process that never got a chance to drain is a customer physically ejected mid sentence, an in flight HTTP request that gets a connection reset instead of a response, a database write that lands half committed, a file handle that never got flushed. The staff level habit this rung teaches is treating SIGTERM as the default closing mechanism and SIGKILL as the deliberately rare escape hatch for the process that's stuck, wedged, or ignoring last call entirely, and there's one specific, well known failure mode, the D state process, where even the bouncer's SIGKILL has no effect at all, because the process isn't in the room to hear it.

What's actually happening.

Signals: the kernel's tap on the shoulder.

A signal is a small, asynchronous notification the kernel delivers to a process, not a message with a payload, just a number that means "something happened, and here's what." A process can be running its own code at any instruction, and the kernel interrupts it to deliver the signal, running a handler (if one is registered) before returning to whatever the process was doing. The signals that matter for this rung, and their default behavior if the process does nothing at all to handle them:

SIGHUP originally meant "the controlling terminal hung up", the modem line era's version of "the connection dropped", but its default of "terminate" got repurposed by convention: countless long running daemons (nginx, sshd, plenty of others) instead treat an incoming SIGHUP as "reload your configuration without restarting," because it was a signal nothing else was routinely sending them and it was already catchable. SIGINT is what your terminal sends when you press Ctrl+C, a polite interrupt request, catchable and typically used to cancel foreground work cleanly. SIGTERM is the general purpose "please terminate" signal and, unlike SIGHUP, has no competing folk convention, it means what it says, which is exactly why it's the signal every orchestrator, service manager, and deploy tool sends first.

SIGKILL and SIGSTOP are different in kind, not just in severity. They are uncatchable, the kernel does not offer a process any hook to intercept, ignore, or handle them, by design. This isn't a missing feature; it's the whole point. If a process could catch SIGKILL, there would be no signal left that a stuck or hostile process couldn't ignore forever, and the kernel would have no ultimate way to reclaim resources from something that refuses to die. SIGKILL exists specifically as a backstop underneath every layer of application logic, and that's exactly why it should be the last resort rather than the everyday tool, using it routinely throws away the one chance a process had to clean up after itself, every single time.

Catchable vs uncatchable, and what "catching" actually means.

For a catchable signal like SIGTERM, a process can install a signal handler, a function the kernel runs instead of the default action when that signal arrives. This is the entire mechanism that makes graceful shutdown possible: the default behavior of SIGTERM is "terminate immediately," identical in effect to SIGKILL, until a process explicitly overrides that default by registering a handler. Node's version of this is a listener on the process object:

Without that block, a SIGTERM arriving at a Node process does exactly what the default disposition table above says: the process terminates immediately, mid request, no different in practical effect from a SIGKILL except that it could have been different. The handler is what turns "last call" from a formality into an actual negotiation, it's the bartender's bell only doing something because someone in the room is listening for it.

SIGKILL and SIGSTOP skip this entire mechanism. There is no that does anything in any language on any process, because the kernel never gives the process's own code a chance to run in response, it tears down the process directly. This is worth internalizing precisely because it's the single most common mistaken assumption junior engineers carry into this topic: "surely I can clean up on SIGKILL if I really need to." You cannot, on any platform, in any language, ever. If cleanup on kill matters, the design has to move the cleanup to before SIGKILL is ever sent, which is exactly the graceful shutdown sequence's entire reason to exist.

The graceful shutdown sequence.

Four steps, always in this order, and the order is not arbitrary:
Stop accepting new work. The moment SIGTERM arrives, the process closes its listening socket (or tells its load balancer / service registry it's going away) so no new request, connection, or job is routed to it. This has to happen first, or steps 2 and 3 chase a moving target, you can't drain a queue that's still being fed.
Drain in flight work. Requests, connections, or jobs that were already accepted before step 1 are allowed to finish normally, run to completion, write their response, commit their transaction. This is the step that actually earns the name "graceful": it's the difference between a client getting a clean 200 and a client getting a connection reset.
Release resources. Close database connections, flush buffered writes, release locks, close file handles, whatever state the process is holding that shouldn't just vanish. This is standard cleanup, but it only has a chance to run at all because steps 1 and 2 bought it the time to get here.
Exit. The process calls on its own terms, a clean, expected exit rather than a kill. Anything downstream watching this process (a supervisor, an orchestrator, a health check) sees an orderly shutdown instead of an anomaly.

The Node snippet above compresses steps 1, 2, and 4 into three lines: immediately does step 1 (stops accepting new connections) and, crucially, its callback only fires once step 2 completes (every connection already accepted has finished), then is step 4. Step 3 (closing a database pool, flushing a log buffer) would live inside that same callback, before the call, so it runs after drain and before exit, exactly where it belongs.

A process has exactly one shutdown state at a time, the grace period is the only window where it controls its own exit.

The SIGKILL deadline.

Every orchestrator or service manager that sends SIGTERM also starts a clock. systemd calls this TimeoutStopSec; Kubernetes calls it terminationGracePeriodSeconds. Whatever the name, the shape is identical: send SIGTERM, wait N seconds, and if the process hasn't exited on its own by then, send SIGKILL unconditionally. This is not optional and not configurable away except by making N larger, it's the safety net underneath graceful shutdown, guaranteeing that a process which is hung, buggy, or simply ignoring SIGTERM entirely still eventually goes away, so a deploy or a scale down event can never stall forever waiting on one uncooperative process.

The number that matters here is whether your drain time is smaller than the grace period, consistently, under real load, not in the best case. A process handling long lived requests (a slow report generation, a streaming connection, a WebSocket) needs a grace period long enough to actually let those finish; a grace period shorter than realistic drain time doesn't make shutdown faster, it just converts "graceful" shutdowns into SIGKILLs on a schedule, silently, on every single deploy. A representative systemd unit stanza for a service that needs real drain time:

systemd sends SIGTERM (the KillSignal here is actually the default and shown for clarity, systemd sends SIGTERM unless told otherwise), waits up to 30 seconds for the process to exit on its own, and sends SIGKILL if it hasn't. If this service's real p99 drain time under load is 45 seconds, every deploy is quietly hard killing a fraction of in flight requests, and nothing in the logs will announce that plainly, it'll just look like a normal exit 137 restart, indistinguishable from an OOM kill unless someone correlates the timing with a deploy event.

D state and why even SIGKILL can fail to move a process.

This is the sharpest edge in the whole rung, and the one that breaks the "SIGKILL always works" assumption engineers build from experience alone. A process in D state, uninterruptible sleep, the same D you learned to read in ps back at Rung 1, is blocked inside a kernel level operation, almost always I/O, that the kernel has decided cannot be safely interrupted partway through (a low level disk read, certain NFS operations, some driver paths). The kernel will not deliver any signal, including SIGKILL, to a process while it's parked in that state, not because the kernel is refusing on principle, but because signal delivery itself requires briefly running code in the context of that process, and a process wedged inside an uninterruptible kernel operation doesn't get scheduled to run any code, including its own signal delivery path, until the kernel operation it's stuck in resolves one way or another.

The returns immediately and reports success, the signal was queued, but the process is still sitting there in D state afterward, because queuing a signal and delivering it are different things, and delivery is exactly the step that requires the process to be scheduled. This is not a hung terminal or a stale ps reading; the process is genuinely, currently unkillable by any signal until whatever kernel level I/O it's blocked on either completes or times out on its own. The practical operator move here is not a sharper kill command, there isn't one, it's identifying and fixing whatever's actually stuck underneath (a hung mount, a failing disk, an unresponsive NFS server), because the D state process is a symptom, not the disease.

The PID 1 problem in containers.

This is where signals meet a container specific trap that has nothing to do with the application code being wrong and everything to do with a kernel convention nobody thinks about until it bites them. On a normal Linux box, PID 1, init, or systemd on most modern distributions, carries two responsibilities baked into the kernel's behavior toward that specific PID: it reaps zombies (any orphaned child process gets re parented to PID 1, and PID 1 is expected to call wait on them so they don't accumulate as zombies forever), and it receives signals with the kernel's default disposition rules relaxed, specifically, if PID 1 has not explicitly registered a handler for a signal, the kernel does not apply that signal's normal default action to it. A plain on a normal box does nothing, by kernel design, unless init chose to handle it.

Now put your application directly as PID 1 inside a container, which is exactly what happens by default when a Dockerfile's CMD runs your app directly, with no wrapper. Your Node process, or whatever it is, is now PID 1 inside that container's PID namespace, and it inherited both of PID 1's kernel level responsibilities whether it was written with them in mind or not:
Signals silently vanish. Unless the application explicitly registers a SIGTERM handler, the exact snippet from earlier, the SIGTERM that Docker or Kubernetes sends on shutdown does nothing at all, because PID 1's relaxed default disposition rule means "no handler registered" is treated as "ignore it," not "terminate." The container then sits there until the orchestrator's grace period expires and SIGKILL lands, every shutdown becomes a hard kill, and the graceful shutdown sequence never even starts, not because the code forgot to drain, but because the signal never reached any code at all.
Zombies accumulate. If your application spawns any child processes (a shell out, a subprocess for image processing, anything using exec under the hood), and doesn't itself implement zombie reaping, those children's exit status is never collected. On a normal box PID 1 (systemd) does this reaping for free; inside the container, your app is PID 1 and inherited a job it almost certainly never intended to do.

The fix is one of two shapes, and both are common in production:
Handle it explicitly in the app, register the SIGTERM handler (solves the signal problem) and, if the app spawns children, reap them properly. This works but puts container lifecycle plumbing inside application code that shouldn't need to know about PID 1 semantics.
Use a minimal init shim as PID 1 instead, a tiny process (the class of tool commonly used here is something like tini) that becomes PID 1 in your app's place, forwards signals correctly to your actual application process, and reaps zombies on its behalf, restoring normal init semantics without the weight of a full init system. Your app then runs as PID 2 or later, back to receiving the normal default signal dispositions from the table earlier in this lesson, SIGTERM terminates it by default unless it registers a handler, exactly as if it were running outside a container.

The PID 1 trap is not a bug in your application, it's a kernel convention silently applying to whatever process happens to occupy slot 1, whether or not that process was written with the job in mind.

Either fix restores the same guarantee: SIGTERM reaches application code where it can actually be handled, instead of being absorbed by a kernel rule about PID 1 that has nothing to do with what your code does or doesn't do.

The workflow (copy this).

The sequence a staff level operator runs when verifying, or debugging, graceful shutdown, in order, each step answering a question before the next one starts.

1. Does the process even register a SIGTERM handler? Check the code, not the assumption. In Node, grep for the listener; in other runtimes, check for the equivalent signal registration call. If there's no handler, skip straight to step 6, there's nothing to verify, only something to add.

2. Send SIGTERM manually and watch behavior, not just the exit.

A process still alive a few seconds after SIGTERM, in S state and still handling requests, is draining as designed, this is the expected middle of the sequence, not a failure to notice.

3. Confirm new work is actually being refused during the drain window.

A connection refused or reset here, immediately after SIGTERM, confirms step 1 of the sequence (stop accepting) took effect, the listening socket is closed even while in flight work continues underneath.

4. Confirm in flight work actually finishes rather than getting cut. Hold a slow request open across the SIGTERM and watch whether it completes normally or the connection drops.

A clean response after SIGTERM was already sent is the proof that drain is real, not aspirational, this is the single most important check in the whole workflow, because a handler that closes the listen socket but doesn't actually wait for in flight work is a common half implementation that looks correct until it's tested under load.

5. Measure real drain time against the configured grace period. Time step 2 through full exit under realistic load, not an idle process, and compare it against TimeoutStopSec / terminationGracePeriodSeconds.

If measured drain time under load approaches or exceeds this number, every deploy is a coin flip between graceful exit and silent SIGKILL, fix the grace period, the drain logic, or both, before this surfaces as a mystery in production.

6. Check for D state before assuming a kill will work.

If the state is D, stop reaching for, it will queue but not deliver. Go find what kernel level I/O the process is blocked on instead; the signal problem is downstream of an I/O problem.

7. If running in a container, verify what's actually PID 1.

If the application binary itself shows as PID 1 inside the container (not a shim like tini), re run steps 2, 4 specifically against the containerized process, this is exactly the configuration where SIGTERM handling silently no ops even though the identical code works correctly when run outside a container.

Produce the artifact.

The artifact for this rung is a shutdown verification log, proof the graceful path was actually exercised, not just coded and assumed to work. Fill in real observations from your own service (or the transcripts above if practicing) in this shape:

Filling this out honestly, especially steps 4 and 9, the two most commonly assumed but never tested lines, is the artifact: documented proof that "we handle SIGTERM" means something verified, not just something written in a comment above a handler nobody has actually exercised under load.

Pitfalls.

Assuming a SIGTERM handler that exists is a SIGTERM handler that works. Registering and calling immediately inside it, without waiting for 's callback, looks graceful in the code and behaves identically to no handler at all in practice, because it exits before draining anything. The bug is invisible in a diff and only shows up as dropped requests under real deploy traffic.

Setting the grace period once and never re measuring it. Drain time grows as request handling logic grows, as traffic patterns shift, as new slow endpoints get added. A that was generous a year ago can silently become too short today, and the failure mode, some fraction of requests hard killed on every deploy, produces no alert, just a slow bleed of 5xx errors that correlates with deploy timing if anyone bothers to check.

Reaching for as a first move instead of a last one. The muscle memory habit of because "it always works" throws away the drain sequence every single time it's used against a process that could have shut down gracefully instead. It should be reserved for the case this rung actually justifies it: a process confirmed stuck, not merely a process taking longer to respond than expected.

Trying to a D state process repeatedly, expecting the Nth attempt to work. It will not. The signal queues but cannot be delivered until the kernel level I/O resolves. Repeated kill attempts waste operator time that should go toward diagnosing the underlying I/O stall, a hung disk, an unresponsive NFS mount, a driver issue, because that's the actual problem, and the process being unkillable is just the visible symptom of it.

Running an application directly as PID 1 in a container with no signal handling and no init shim. This is the single most common real world graceful shutdown failure this rung diagnoses in practice, and it's silent: local testing (running the app directly, not in a container) shows correct SIGTERM handling, because outside a container the app isn't PID 1 and gets normal signal defaults, the bug only appears in the containerized deployment, which is exactly where nobody's watching for it during development.

Forgetting that child processes need reaping when the app itself is PID 1. Even with SIGTERM correctly handled for the main app, any subprocess spawned from inside a PID 1 application accumulates as a zombie unless something explicitly reaps it, a slow resource leak that looks unrelated to shutdown handling until ps shows a growing pile of Z state entries inside the container.

Confusing a slow shutdown with a hung one. A process still running 20 seconds after SIGTERM, inside a 30 second grace period, actively finishing real in flight work is not stuck, it's the drain step working as designed. Killing it early "to speed up the deploy" defeats the entire point of having sent SIGTERM in the first place.

Terms used.
Signal, an asynchronous kernel delivered notification to a process; a number, not a payload, that can interrupt running code to run a handler.
SIGTERM, the general purpose "please terminate" signal; catchable, and the standard first move of any orchestrator or service manager closing a process down.
SIGKILL, the unconditional termination signal; uncatchable by design, delivered directly by the kernel with no chance for the process to run any cleanup code.
SIGSTOP, the unconditional pause signal; uncatchable, distinct from termination, and outside this lesson's main thread but sharing SIGKILL's uncatchable design.
SIGHUP / SIGINT, catchable signals with strong conventional meanings ("reload config" and "interrupt from terminal," respectively) beyond their literal historical origin.
Default disposition, what happens to a signal if the process registers no handler for it; varies by signal (terminate, ignore, stop) and, for PID 1 specifically, is relaxed by the kernel.
Signal handler, application code registered to run instead of the default disposition when a catchable signal arrives.
Graceful shutdown sequence, stop accepting new work, drain in flight work, release resources, exit, the four ordered steps a well behaved process runs in response to SIGTERM.
Grace period, the window (TimeoutStopSec in systemd, terminationGracePeriodSeconds in Kubernetes) between sending SIGTERM and unconditionally sending SIGKILL if the process hasn't exited.
D state (uninterruptible sleep), a process state where the process is blocked in a kernel operation the kernel will not interrupt to deliver any signal, including SIGKILL.
PID 1, the first process in a PID namespace (or the whole system), which inherits kernel level responsibilities for zombie reaping and relaxed signal defaults, intentionally or not.
Zombie process, a process that has exited but whose exit status hasn't been collected via wait by its parent; accumulates when the parent (including a PID 1 application) doesn't reap children.
Init shim, a minimal PID 1 substitute (the class of tool tini represents) that forwards signals correctly to the real application and reaps zombies on its behalf, restoring normal signal semantics inside a container.

Going deeper./concepts.md, the full ten rung ladder this lesson belongs to; Rung 1's process states (R/S/D/Z) are the prerequisite for this lesson's D state and zombie material, and Rung 8 (cgroups and containers) is the next rung's continuation of the container specific story./rubric.md, self place before and after this lesson; Level 7 is the honest bar this lesson is written to clear./tools.md, the instrument panel treatment of ps (reading the STAT column) and dmesg (reading a kill's aftermath), framed as "what question does this answer."./debug.md, the debugging playbook that sequences a D state or PID 1 signal investigation into a live incident response.


Part 12. Cgroups And Containers.

cgroups v2 and How Containers Limit Resources.
A container isn't a smaller computer, it's the same computer with your process on a strict allowance, and the kernel is the accountant.

Tier: Rung 8, The Container Warden
Lesson handle: A container isn't a smaller computer, it's the same computer with your process on a strict allowance, and the kernel is the accountant.

Intuition.

Picture a big shared house, one furnace, one electrical panel, one water main, that a landlord has divided into rooms and rented out separately. Each tenant gets a locked door (so they can't wander into someone else's room and rifle through their things) and a ration book from the building super: this many kilowatt hours a month, this much hot water, this many amps before the breaker for your room trips. The house didn't get smaller when the landlord did this. The furnace is exactly as big as it ever was. What changed is that now there's a meter on your door and a set of rules for what happens when you exceed your ration.

Two completely different mechanisms are doing work in that picture, and conflating them is the single most common category error people make about containers. The locked door, the thing that stops you from seeing your neighbor's room, their name on the mailbox, their portion of the plumbing, is isolation. It's implemented by Linux namespaces: your process gets its own view of the process table, its own network interfaces, its own mount table, its own hostname. It looks like you have the house to yourself. But isolation alone doesn't stop you from running every appliance in your room at once and browning out the whole building. The ration book and the meter, the thing that actually caps how much furnace, how much amperage, how much water you're allowed to draw, is resource limiting, implemented by cgroups (control groups). A container, on Linux, is the combination of both: namespaces so it can't see the rest of the house, cgroups so it can't take more than its ration from the house. Docker, Kubernetes, containerd, none of them invented a new kind of virtual machine. They're all wiring together kernel features that were already there, and handing you a friendlier command line for it.

This rung is specifically about the ration book, not the locked door, about what happens when your process tries to draw more furnace than the meter allows. And the landlord here is not a forgiving one. Exceed your memory ration and the kernel doesn't ask nicely, it first tries to reclaim what it can (empty the fridge of things you weren't using), and if that's not enough, it walks into your room and evicts a tenant, on purpose, with a note left behind explaining exactly why. Exceed your CPU ration and nothing dies at all, the breaker doesn't trip, it just. slows you down, silently, every period, forever, until someone raises the ration or the workload shrinks. Two completely different failure modes, from two different controllers, and half of every "the container is acting weird" incident in production is someone confusing which one they're looking at. This rung is about reading the meter directly instead of guessing.

What's actually happening.

cgroups v2: one tree, not a pile of separate hierarchies.

The version of cgroups you'll find on any modern Linux distribution is cgroups v2, the "unified hierarchy." Earlier cgroups (v1) let each resource controller (cpu, memory, and so on) maintain its own independent tree, which meant a process could sit in a different group for CPU accounting than it sat in for memory accounting, powerful, but a genuine mess to reason about and administer. cgroups v2 collapsed that into a single tree: one hierarchy of directories under, and every controller that's active applies to whatever group a process belongs to in that tree. A process belongs to exactly one cgroup at a time, full stop, no split brain between "my memory cgroup" and "my CPU cgroup."

The tree is a real directory hierarchy, and cgroups v2 is literally implemented as a filesystem (cgroupfs), every "setting" is a file you can read with cat and, with the right permissions, write to directly:

Two files are worth knowing before any of the controller specific ones: cgroup.controllers lists which controllers are available to enable at this level of the tree, and cgroup.procs lists the actual PIDs currently living in this cgroup, the ground truth for "who is this ration book covering right now."

Two PIDs, one cgroup, one shared ration, every controller listed applies to the combined usage of both.

Finding your own cgroup from inside a container.

A process doesn't have to guess which cgroup it's in, the kernel tells it directly, in. Under the unified v2 hierarchy this is a single line, prefixed:

That path, is a real subdirectory under, and every controller file for this specific container lives at, and so on. (The exact prefix depends on how the container runtime wired itself into systemd versus managing cgroups directly, you may instead see something under or, on Kubernetes, a path under kubepods.slice. The mechanism is identical either way; only the parking spot in the tree differs.) The rest of this lesson uses mygroup as a stand in for whatever that real path resolves to on your box, substitute it and every command below is real, not illustrative.

The memory controller: memory.max, reclaim, and the cgroup OOM kill.

memory.max is the hard ceiling, the number of bytes this cgroup's combined processes may occupy before the kernel intervenes:

536870912 bytes is 512MB, a familiar Docker or a Kubernetes landing in exactly this file. memory.current is the live reading: 498073600 bytes, about 475MB, comfortably under the ceiling right now but climbing toward it.

Rung 6 already taught you that Linux prefers to fill spare RAM with page cache rather than leave it idle, and that reclaiming clean cache pages is cheap and instant. Exactly the same logic applies inside a cgroup, scoped to just this group's ration, when memory.current approaches memory.max, the kernel first tries to reclaim what it can from this cgroup's own page cache before doing anything drastic. memory.stat breaks down what's actually occupying the ration, and it's the file you read to tell "mostly reclaimable cache" from "mostly the process's own working set":

anon, anonymous memory, the process's own heap and stack, not backed by a file and therefore not reclaimable without swap, is the dominant number here at 393MB. file is page cache backed and reclaimable on demand. A cgroup mostly full of file has slack the kernel can squeeze; a cgroup mostly full of anon, like this one, has nowhere to go but up against the wall.

If reclaim can't free enough, the kernel does not let the group exceed its ration and does not silently degrade, it picks a victim from inside that cgroup and kills it. This is the cgroup OOM kill, and it's a scoped version of exactly the mechanism Rung 6 covered for the whole host, except the blast radius is one cgroup instead of the entire box. The event gets recorded right where you'd check it:

Each counter here is a threshold crossing, not a mood: low and high are soft watermarks that trigger increasingly aggressive reclaim without killing anyone (high at 12 means this cgroup got throttled into direct reclaim a dozen times, a warning sign of sustained pressure even with zero kills). max counts how many times an allocation actually hit memory.max and had to be satisfied by the OOM path. oom counts OOM invocations in this cgroup, and oom kill counts actual kills, here, one. That is the smoking gun the exit code alone never tells you.

And the exit code you'll actually see from, or a plain shell is 137, always 137, every time, for this failure mode:

137 is not a mysterious application crash code. It's, 128 signaling "died from a signal" plus signal number 9, SIGKILL, the same uncatchable signal from Rung 7's ladder, just delivered by the cgroup OOM path instead of an operator's. Any time you see exit 137, the question isn't "what bug crashed my app", it's "who hit the ration and who got picked."

The cpu controller: cpu.max, quota, and throttling, the other failure mode entirely.

cpu.max is where the CPU ration lives, and its format is two numbers, not one:

Read it as quota microseconds per period microseconds. The second number, 100000, is the period, 100ms, the accounting window the kernel resets every cycle. The first number, 50000, is the quota, how many CPU microseconds this cgroup's processes are allowed to consume, summed across all cores, within each period. 50000 of 100000 is exactly half a core's worth of CPU time per period, a in Docker or a Kubernetes lands here. Note that this is a time budget, not a core count: a cgroup can burn its whole 50ms quota in the first 10ms of the period by running flat out across two cores for 25ms each, and then it's out of budget for the remaining 90ms of that window, no matter how idle the rest of the machine is.

That "out of budget" state is throttling, and it is the CPU controller's entire failure mode, there is no CPU side OOM kill. Nothing dies. The process simply gets scheduled off the CPU for the remainder of every period once it exhausts quota, and put back on at the start of the next one. From inside the process this looks exactly like the machine got slower, with no error, no log line, no exit code, which is precisely why it's so often misdiagnosed as "the code got slow" instead of "the ration ran out." cpu.stat is where the truth actually lives:

nr periods is how many 100ms accounting windows have elapsed since the cgroup started, 40122 here. nr throttled is how many of those periods this cgroup actually ran out of quota and got cut off early, 6841, or about 17% of all periods. throttled usec is the cumulative time spent sitting throttled, off CPU, waiting for the next period to start, 218430000 microseconds, over 3.5 minutes of wall clock time this process spent artificially stalled, not because it had nothing to do but because it had used up its allowance. A service throttled 17% of periods is not "occasionally a little slow", it is routinely being paused mid request, and no amount of profiling the application code will explain that latency, because the code isn't the bottleneck; the ration is.

The pids and io controllers, briefly.

Two more controllers round out the panel, each guarding a different resource with the same shape, a ceiling and a (or ) reading.

pids.max caps the number of tasks (processes and threads) a cgroup may fork, which exists specifically to contain a fork bomb or a runaway thread leak to one container instead of exhausting the host's entire PID space and taking every other tenant down with it:

io.max rations block device throughput and IOPS per device, in a similar two number style keyed by device major:minor:

That reads as a 50MB/s read and write throughput cap on device, with IOPS left unlimited, the disk side equivalent of cpu.max's throttling story, and diagnosed the same way: check the controller file before blaming the application for slow disk access inside a container.

PSI: pressure, not just usage.

Every controller file above answers "how much are you using against your ceiling", a usage question. PSI (Pressure Stall Information) answers a different and often more urgent question: "how much time is actually being lost waiting because of this resource, right now." A cgroup can be sitting comfortably under memory.max in raw bytes and still be in genuine pain if reclaim is constantly kicking in and stalling every allocation, usage alone won't show you that; PSI will. It's exposed both system wide, in, and per cgroup, right alongside the controller files you've already been reading:

Two lines, two different claims. some means at least one task in this cgroup was stalled waiting on memory during that window, a partial hit, other tasks kept making progress. full means every runnable task in the cgroup was stalled simultaneously, nothing at all was making forward progress, the worst case. The numbers are rolling percentages of wall clock time spent in that stall state over the last 10, 60, and 300 seconds; total is a lifetime microsecond counter. An avg10 of under some means roughly 2.3% of the last ten seconds had at least one task in this cgroup blocked on memory, worth watching, not yet an emergency. If full's avg10 started climbing instead, that's the difference between "one thread is having a rough time" and "this whole container has stopped functioning," and it's visible in PSI well before it shows up as a symptom anywhere else, usage graphs tell you a container is near its limit; PSI tells you it's actively stalling because of it.

Why a container is not a smaller computer.

Put the controller files together and the mental model should now be concrete instead of metaphorical: a container's "4GB of RAM" or "2 CPUs" is not a smaller machine assembled just for it, it's the same host, with a directory of accounting files enforcing a ceiling on one process group's slice of it. The kernel underneath is completely unaware that the concept "container" exists at all; it only knows cgroups, namespaces, and the processes living in them. Nothing about the hardware changed. inside a container still lists every core the physical host has, because is a namespace independent, host wide view, cgroups don't hide it, they only meter what you're allowed to do with what it shows you. That gap between "what the container can see" and "what the container is actually rationed" is where the next failure mode lives.

The runtime misreading trap: heap and thread pool sizing gone wrong.

Language runtimes that auto tune themselves, sizing a thread pool, a garbage collector heap target, a worker count, need some number to size against, and the number that's easiest to read is the host's raw CPU count and RAM total, not the cgroup ration. Historically, and still today in older runtime versions or misconfigured newer ones, that's exactly what happens: a runtime calls the standard interfaces for "how many CPUs do I have" or reads 's MemTotal, gets the host's full 32 cores and 128GB, and confidently sizes itself for a machine it was never actually given.

The consequence is directly downstream of everything above in this lesson. A garbage collected runtime that targets a heap percentage of host RAM inside a cgroup capped at 512MB by memory.max will happily grow its heap toward a target the cgroup can never actually satisfy, it isn't being reckless, it's using an honestly wrong input, and the result is the cgroup OOM kill from earlier in this lesson, self inflicted by a runtime that never checked its own ration before setting its ambitions. A thread pool sized off the host's 32 logical cores, running inside a cgroup throttled to cpu.max of (half a core), will spin up dozens of threads that all contend for that same half core of quota, more threads competing for a fixed ration doesn't get more work done, it just means more context switch overhead and worse throttling, because the CPU quota didn't grow to match the thread count; the runtime just made a resource collision worse by assuming abundance that wasn't there.

Many modern runtime versions have gotten more cgroup aware over time, reading cpu.max and memory.max directly rather than trusting host wide interfaces, but "many" is not "all," and "newer version" is not "the version actually running in your base image." The staff level habit this rung asks for is not memorizing which runtime version fixed this on which date; it's never assuming the fix is in place. Check what your specific runtime actually saw at startup, many log their detected CPU count and heap target on boot, against what cpu.max and memory.max actually say, and pin the sizing explicitly at deploy time if there's any doubt. That's a calm, once per deploy decision instead of a 3am discovery made while a container is mid OOM kill.

The two failure modes, side by side.

Memory pressure escalates through stages, cheap reclaim first, the kill only as a last resort, but once it kills, the process is simply gone, exit 137, no graceful path back.

CPU pressure never kills anything, it just repeatedly pauses the process for the rest of every period it overspends, which reads as latency, not failure, and is invisible unless you check cpu.stat.

Put those two diagrams next to each other and the whole rung is legible at a glance: one controller's failure mode is sudden and terminal (a kill, an exit code, a log entry); the other's is silent and recurring (a stall, no error, no code, just slow). The symptom pair, "container got OOMKilled" versus "container is alive but slow", maps directly onto which of these two diagrams you're actually inside, and memory.events versus cpu.stat is how you tell them apart instead of guessing from the outside.

The workflow (copy this).

This is the sequence for "the container is misbehaving", a staff level operator runs it top to bottom, and each step either confirms or rules out a specific controller before moving to the next.

1. Confirm you're diagnosing the right symptom category first: dead, or alive but slow?

with exit 137 sends you straight to the memory controller (step 3). A container that's still running but reporting high latency sends you to the CPU controller (step 4) instead. Don't run both investigations blind, the exit state already told you which half of this rung applies.

2. Locate the cgroup for this container.

Every command below substitutes that path for mygroup.

3. If OOMKilled: confirm at the cgroup, not just the exit code.

against a memory.max of 512MB confirms the container hit its own ration, not the host's. If the host itself is also under memory pressure (Rung 6's territory), check dmesg too, a host level OOM can also claim a containerized process, and the fix in that case is host capacity, not the container's own limit.

4. If alive but slow: check cpu.stat before touching application code.

nr throttled at roughly 45% of nr periods here is a container spending nearly half its accounting windows out of quota. That number alone reframes the entire investigation: this is not a profiling problem, it's a provisioning problem, and no flame graph (Rung 10) will show a hot function, because the CPU quota, not the code, is the bottleneck.

5. Check PSI to see if the pressure is still building or has already stabilized.

Falling avg10 relative to avg300 on the relevant controller means the pressure episode is easing; rising avg10 means it's actively getting worse right now, not a historical blip you're reading after the fact.

6. Rule out the runtime misreading trap before concluding the ration itself is wrong.

Check what the runtime detected at startup (many log a CPU count or heap target on boot) against what cpu.max/memory.max actually allow. A thread pool or heap sized for the host, not the cgroup, can manufacture throttling or OOM pressure that a correctly sized runtime under the same ration would never have produced. Fix the sizing before concluding you need a bigger ration.

7. Decide: raise the limit, fix the runtime's sizing assumption, or fix the workload, and say which. A memory.max that's genuinely too small for a correctly sized workload needs raising. A cpu.max throttling a workload that's correctly sized but simply has more work than half a core can do needs either more quota or fewer, larger batches of work. A runtime that autosized off the host needs pinning, not a bigger ration to paper over the mis sizing. Naming which of the three you're in is the actual deliverable of this workflow.

Produce the artifact.

The artifact for this rung is a short triage note filled out from the real controller files, not a paragraph of prose about them, the discipline is reading the ration book directly instead of inferring from symptoms alone.

Fill that from a real container under investigation, or from the transcripts above while practicing, and you've produced the artifact: proof you distinguished the two failure modes at the exit code, confirmed the correct controller's own accounting file rather than guessing from CPU graphs or logs, checked pressure trend rather than a single snapshot, and ruled out the runtime sizing trap before asking anyone to change the actual limit.

Pitfalls.

Treating exit 137 as an application bug. It is a signal number, not a stack trace. The application didn't throw an exception or hit a code path that crashed it, it was killed from outside, uncatchably, by the cgroup OOM path. Time spent reading application logs for a root cause of a 137 is time not spent reading memory.events, where the actual answer already lives.

Diagnosing throttling as a code regression. A service that got slower after a deploy is not automatically a code problem. Check cpu.stat's nr throttled before profiling, if the throttle count jumped, the fix is quota or workload shape, and profiling the unchanged application code will burn hours finding nothing, because there's nothing to find there.

Reading memory.current alone and skipping memory.stat. Current usage near the ceiling looks identical whether it's mostly reclaimable page cache (no real danger) or mostly anonymous memory (genuine pressure with nowhere to go). memory.stat's anon versus file split is what tells those two very different situations apart, memory.current by itself cannot.

Assuming or nproc inside a container reflects the cgroup's actual CPU allowance. These are host wide, namespace independent views, they will report every core the physical machine has, regardless of what cpu.max actually rations. Any code, config, or runtime flag that sizes itself off these interfaces is sizing itself off the wrong number, and the container's own limit files are the only honest source.

Confusing cgroups v1's split hierarchy with v2's unified one. Older documentation, older base images, and some legacy tooling still assume separate per controller trees under paths like and. On a v2 host those paths won't exist the same way, everything lives under one unified tree per cgroup. Confirm which version you're on ( existing at all is a v2 tell) before copying commands from an older runbook.

Watching usage graphs and ignoring PSI. A cgroup can sit comfortably under both memory.max and its CPU quota in raw usage terms and still be actively stalling tasks if reclaim or scheduling contention is constant. Usage tells you how full the ration book is; PSI tells you whether that fullness is actually costing anyone time right now. Alerting on usage alone will miss the exact incidents PSI was built to catch.

Believing the runtime's default sizing is cgroup aware without checking. "Newer versions handle this" is not the same as "the version in this base image handles this." The safe default is to verify what the runtime detected at boot against the actual cpu.max/memory.max files, every time, rather than trusting a changelog you haven't personally confirmed applies to your image.

Terms used.
cgroups (control groups), the kernel mechanism that meters and caps resource usage (CPU, memory, I/O, PIDs) for a group of processes; the ration book.
cgroups v2 / unified hierarchy, the current cgroups model, one single tree under instead of per controller separate trees.
Namespace, the separate kernel mechanism providing isolation (a process's own view of PIDs, network, mounts, and so on); the locked door, distinct from and complementary to cgroups.
Controller, a specific resource domain cgroups can meter: cpu, memory, io, pids are the ones this rung covers.
memory.max, the hard byte ceiling for a cgroup's memory usage.
memory.current, the cgroup's live memory usage reading.
memory.stat, the breakdown of what's occupying a cgroup's memory (anonymous vs file backed vs kernel structures), the key to telling reclaimable pressure from real pressure.
memory.events, the counters recording threshold crossings, including oom kill, the cgroup scoped OOM kill count.
Cgroup OOM kill, the scoped version of the host OOM killer (Rung 6), acting only within one cgroup when reclaim can't free enough to stay under memory.max; always exit 137.
cpu.max, the CPU quota, expressed as per accounting window.
Throttling, what happens when a cgroup exhausts its CPU quota mid period: the process is descheduled until the next period, with no error and no kill, slow, not dead.
cpu.stat, the CPU controller's accounting file, including nr periods, nr throttled, and throttled usec.
pids.max, the cap on the number of tasks a cgroup may fork; fork bomb and thread leak containment.
io.max, per device throughput and IOPS caps for a cgroup.
PSI (Pressure Stall Information), some/full percentages of time tasks in a cgroup (or the whole host) spent stalled waiting on a resource, exposed both system wide  and per cgroup (memory.pressure, cpu.pressure, io.pressure); the difference between "near the limit" and "actively stalling because of it."
Runtime misreading / thread pool and heap sizing trap, a language runtime auto sizing itself off host wide CPU/RAM numbers instead of the cgroup's actual cpu.max/memory.max, producing self inflicted throttling or OOM kills.

Going deeper./concepts.md, the full ten rung ladder this lesson belongs to; Rung 6 (the memory realist) is the host wide version of the reclaim then OOM story this rung scopes down to one cgroup, and Rung 7's SIGKILL is the exact signal the cgroup OOM path delivers./rubric.md, self place before and after this lesson; Level 8 is the honest bar this lesson is written to clear./tools.md, the instrument panel treatment of cgroup files and PSI, framed as "is the container's allowance the constraint, not the host?"./debug.md, the debugging playbook that sequences this rung's workflow into a live incident response alongside the other rungs.


Part 13. The 3am Tool Belt.

The 3am Tool Belt.
Tools don't find problems, questions do; every command you type should be an experiment with a predicted answer.

Tier: Rung 9, The Incident Responder
Lesson handle: Tools don't find problems, questions do; every command you type should be an experiment with a predicted answer.

Intuition.

Picture two doctors walking into the same emergency room, same patient, same monitors beeping. The first doctor grabs every instrument off the cart in whatever order they're sitting there, blood pressure cuff, then an MRI, then a biopsy needle, then back to the blood pressure cuff because they forgot what it said the first time. Forty minutes in, they've generated a stack of printouts and no diagnosis, and they've also drawn more blood than the patient can spare. The second doctor stands at the foot of the bed for ten seconds first. Breathing labored or calm? Skin flushed or pale? Alert or unresponsive? Three free observations, no instrument touched yet, and already two thirds of the possible diagnoses are off the table. Then the blood pressure cuff, because now it's answering a specific question ("is this the circulatory story or the respiratory one") instead of just being the first shiny thing on the cart. The biopsy needle, the sharpest, most invasive tool, comes last, on a single named nerve, only after everything cheaper has narrowed the search to that exact spot.

That's the whole difference between a page that eats ten minutes and a page that eats six hours, and it has nothing to do with which tools either doctor knows. Both doctors can operate every instrument on the cart. The one who wins is the one who orders them, cheap and broad first, expensive and narrow last, and who never runs an instrument without first saying out loud what it's going to show. This rung is not a new set of commands to memorize. top, ps, strace, lsof, ss, iostat, you've had all of these available since Rung 1. What's new is the discipline: form the hypothesis, pick the cheapest tool that can confirm or kill it, read the result, and let that result choose the next tool. A staff engineer at 3am doesn't know more commands than a junior. They ask better questions, in the right order, and they stop reaching for a tool the instant it can't teach them anything new.

The name for the sweep that orders those first free observations is USE, Utilization, Saturation, Errors. For any resource (CPU, memory, disk, network), ask: how busy is it (utilization), is work queuing because it can't keep up (saturation), and is it failing outright (errors). Three questions, asked resource by resource, and most incidents reveal their shape before you've run a single "advanced" command. The rest of this lesson is USE made concrete, then the tool belt that answers each question, then the discipline that keeps you from burning the expensive tools on a fishing expedition.

What's actually happening.

USE as the sweep, not a checklist to recite.

USE isn't three boxes to tick off in a postmortem template, it's a filter you run over each resource before you touch a tool. For CPU: utilization is / in top's header, saturation is the run queue backing up (visible as load average exceeding core count while CPU is genuinely busy, not D state), errors are throttling or scheduling anomalies. For memory: utilization is how full memory.current or RSS is, saturation is reclaim pressure and swapping, errors are the OOM kill itself. For disk: utilization is iostat's, saturation is await climbing, errors are I/O failures in dmesg. For network: utilization is throughput, saturation is ss showing queues backing up (accept queue, retransmits), errors are connection resets and drops.

The reason USE works as a sweep, something you run across all four resources quickly, not a deep dive on one, is that it's built to answer the single most valuable question in the first sixty seconds of an incident: which resource is actually the story, and which three are red herrings? A service reporting "slow" could have any of a dozen causes underneath that one word. USE doesn't diagnose the cause; it narrows which resource owns it, in the same sixty seconds a doctor spends reading the monitors before touching the patient.

The method: question first, tool second.

Every tool in this rung's belt answers a specific, narrow question. The discipline is picking the tool because it answers the question you already formed, never picking the question to justify a tool you wanted to run. Concretely, before you type a command, you should be able to finish this sentence: "I expect this to show, and if it shows instead, that rules out." If you can't fill in that sentence, you're not debugging, you're tool hopping, and tool hopping is how the first hour of an incident disappears with nothing to show for it but a terminal full of scrollback.

This is also why the tool belt below is ordered the way it is. top and ps are nearly free, a fraction of a percent of CPU, answers in under a second, safe to run on a system that's already struggling. strace and heavy tracing are expensive, they can slow the very process you're investigating by an order of magnitude, because they stop it on every single syscall. You earn the right to reach for the expensive tool by first using the cheap ones to point at exactly which process, which layer, which resource deserves that scrutiny. Running strace on a hunch, before top and ps have narrowed anything, is the single most common way an incident responder makes things worse, tipping an already struggling process over the edge purely by observing it.

top / htop, where is the pressure?.

This is always the first command, because it's free and it eliminates the most ground per second of any tool on the belt. But the mistake almost everyone makes is diving straight into the process list. The header row comes first, load average and the CPU state breakdown (///), because that single line forks the entire investigation before you've looked at a single process:

Read that line by line before touching the process table below it. Load average 8.41 on, say, a 4 core box is well above the core count, the machine is under real pressure of some kind. at 81.1 tells you immediately what kind: the CPU is 81% idle but waiting, meaning it has almost nothing to actually compute, it's parked waiting on I/O. That's not a CPU bound incident at all; it's an I/O bound one, and it just saved you from profiling application code that was never the bottleneck. Two zombie tasks in the header is a second, independent finding worth a note (Rung 7's parenting story), not the main event here. This is the USE sweep compressed into one glance: utilization (+), saturation (load vs. core count, ), and the process table underneath ready to name who.

Only now do you drop into the process list, and only to confirm the hypothesis the header already gave you, sorted by the column that hypothesis predicts. If was high, you're not sorting by CPU%, you're looking for which process has the most I/O wait time attributed to it, or moving straight to iostat to look at the disk itself.

ps, who, and in what state?.

Where top gives you a live, refreshing sweep of everyone, ps gives you a precise, scriptable snapshot of the one process (or handful) top pointed you at, and the column that matters most in an incident is the state letter, because it's a hard fork in the diagnosis tree:

STAT here is D, uninterruptible sleep, stuck inside the kernel waiting on I/O to complete. That one letter changes everything about what you do next. A process in R state and pegging a core sends you toward CPU investigation, top's per core view, then eventually perf (Rung 10). A process in D state sends you toward the disk or the mount it's blocked on, via iostat, and it comes with a warning worth remembering from Rung 7: even SIGKILL will not move a D state process, because it isn't ignoring the signal by choice, the kernel won't deliver any signal to a task parked mid syscall in uninterruptible sleep. A process in Z (zombie) state isn't a resource problem at all; it's a parent that never called wait, a reaping bug, not a leak or a stall.

etime, elapsed time since the process started, is worth reading alongside the state. A process that's been in D for one second is probably a normal disk wait about to resolve; a process that's been in D for twenty minutes is the wedge itself, and no amount of waiting will fix it.

strace, what syscall is it stuck in?.

This is the sharpest tool on the belt, and it earns its place only after ps has already told you the process is in a state worth investigating at this depth, typically R and doing nothing visibly useful, or you need to see which specific syscall a process is blocked in beyond what the state letter alone tells you. Attaching to a live PID:

That's it, the trace stops there, mid call, because the process itself is stopped there. read on fd 47, waiting, with nothing returning. Cross reference fd 47 against (Rung 4's territory) and you'll typically find a socket, the process isn't broken, it's honestly blocked waiting on a peer that isn't answering. That single stalled line is frequently the entire diagnosis: not "the app is buggy," but "the app is correctly waiting on something downstream that owes it a response."

The other classic strace finds are just as blunt once you see them. A tight loop of a syscall returning EMFILE is the fd ceiling from Rung 4, live. A single open returning ENOENT on a config path explains a "mysterious" startup failure in one line, the file just isn't where the code expects it. And used as a summary rather than a live attach, aggregates syscall counts instead of streaming every one, which is how you catch a caching bug that raw tracing would drown you in:

Seventy thousand open/close pairs in a short capture window is not normal traffic for most services, that's a config file or a template being reopened on every request instead of cached once, and no amount of staring at CPU graphs would have shown you that; only the syscall census does.

But respect the cost every time you reach for it. strace intercepts and pauses the traced process on every single syscall it makes, for a syscall heavy process that can mean an order of magnitude slowdown. Two dangers follow directly from that: you can tip an already struggling production process over the edge purely by attaching to observe it, and the slowdown itself can make a timing dependent bug vanish the instant you go looking for it, a heisenbug, covered properly in the debugging guide. Attach for a bounded window, on a single process, with a specific question, and detach the moment you have your answer. Never leave it running on a hot path.

lsof, what is it holding?.

ps and top tell you a process exists and is under pressure; lsof tells you what that process actually has its hands on, every fd, and since everything on Linux is a file descriptor (Rung 4), that's regular files, sockets, pipes, and devices alike:

Two entries here are worth stopping on. FD 47 is that same socket strace found the process blocked on read ing, lsof confirms it's an ESTABLISHED connection to, so the process isn't broken, it's waiting on that peer specifically. FD 5 is the other classic lsof catch: a log file marked but still open, someone rotated app.log out from under the process, the directory entry is gone, but the process still holds the fd, so the blocks stay allocated and du won't show them anywhere. That's the "disk is full but nothing shows why" mystery solved in one line; restarting or signaling that process to reopen its log file reclaims the space instantly.

The other signature job is a raw fd leak hunt: run (or count entries, which is faster and doesn't require the same permissions) at intervals and watch the number climb. Climbing count, same handful of targets repeated over and over, is a leaked connection pool or a file reopened in a loop, not a genuinely busy process.

ss, what is the network stack's state?.

When the symptom is "connections are hanging, refused, or piling up," ss is the tool that tells apart three failure modes that look identical from the outside but live at completely different layers and belong to completely different owners:

Three different diagnoses, three different owners, in five lines. of 487 against of 511 on the LISTEN line is the accept queue almost full against its backlog, the kernel has 487 completed connections sitting there waiting, and your application isn't calling accept fast enough to drain them; that's a blocked event loop or a starved worker pool (Rung 5's territory), and the fix is in your code, not the network. entries mean your application received the peer's close but never closed its own end of the socket, a straightforward application side leak, and if that count keeps climbing, that's your fd leak in progress (cross reference with lsof). is neither of the above; it's the normal aftermath of a connection your side actively closed, sitting in the kernel's mandatory teardown wait, a wall of these means short lived connection churn, usually a client that isn't reusing connections, and at scale that can exhaust the ephemeral port range.

Read the state column first, always, before reasoning about anything else ss shows you, it's the fastest bisection this whole tool belt offers, because each state name is the diagnosis, not a clue toward one.

iostat, is the disk busy, or actually saturated?.

top's told you the CPU is idle waiting on I/O; iostat is where you go to find out whether the disk underneath is actually the bottleneck or just modestly busy:

Two numbers here, and they can mean opposite things depending which one you trust. at 97.80 looks alarming, "the disk is basically at capacity!", but utilization only measures how much of the sample window the device had some request in flight; a fast device can sit at 100% util and still be bored, easily draining everything queued at it with time to spare. await, 38.42 milliseconds here, is the number that actually tells you whether requests are waiting, and it's the real saturation signal: a rising await means the device can't drain requests as fast as they're arriving, so they're queuing, and that queuing time is the latency your application is feeling. High with low await is a busy but healthy disk; low with high await means something upstream is serializing requests it shouldn't be. The move that ends more "is it the database or the disk" arguments than anything else: correlate await against your application's p99 latency over the same window. If they rise and fall together, the disk is your bottleneck and no code change fixes it. If app latency rises while await stays flat, the disk is exonerated, look elsewhere.

Correlating layers instead of tool hopping.

Every example above wasn't solved by one tool in isolation, it was solved by one tool narrowing the question and a second tool confirming it at a different layer. top's header pointed at I/O wait; iostat confirmed the disk itself was the saturation. ps found a process in D; strace would be wasted there (D state processes usually aren't mid syscall in a way strace illuminates further, they're already visibly parked) but iostat and the mount are where the real story lives. strace found a stuck read on fd 47; lsof named exactly which peer that fd was talking to. ss found piling up; lsof would confirm which fds those sockets correspond to inside the leaking process; diffed over a minute would show the count still climbing right now.

That's the actual craft this rung is teaching: not "know these six commands", you already did, by Rung 4 or 5 you'd touched most of them, but "let each result choose the next tool, and stop the instant a tool can't teach you anything new." The sequence below is that craft made procedural.

Each arrow is a question a free or cheap tool already answered, the expensive tools (strace, deep profiling) only appear at the leaves, after the tree has already been halved twice.

Four tools, four questions, each one earned by the answer before it, never four tools run in parallel hoping one of them says something useful.

The workflow (copy this).

This is the sequence to actually run, top to bottom, the moment a vague "the service is slow" page fires. Each step is cheap, and each step's result picks the next step, don't skip ahead to a tool your current evidence hasn't earned yet.

1. top, read the header, not the process list, first.

Note load average against core count, and the split. Say out loud which of the three worlds you're in (CPU bound, I/O bound, or high load with idle CPU) before doing anything else.

2. ps, get the state of whatever process the symptom points at.

R sends you toward CPU/profiling. D sends you toward iostat and the mount, with the SIGKILL won't help warning noted. Z sends you toward the parent process, not a resource investigation at all.

3. dmesg / journal, before you theorize about any death or restart, read the kernel's own log.

If the kernel already killed something (OOM, cgroup OOM) or logged a hardware/mount error, that fact outranks every theory you'd otherwise build blind.

4. The layer specific tool your evidence has pointed at, only now.
Symptom is connections hanging/refused/piling up becomes, read the state column.
Symptom is high or a D state process becomes, compare await to app p99.
Symptom is climbing memory or fd count becomes or diff counts over a minute.
Symptom is a process visibly stuck (R, doing nothing useful, or you need the exact syscall) becomes, bounded window, detach immediately after.

5. State the finding as a sentence naming the layer and the owner, not just a command output: "the accept queue is full because the event loop is blocked in application code" is a finding; a pasted ss table with no sentence attached is not.

6. Decide: mitigate now, or keep narrowing? If impact is severe and a mitigation is already obvious from what you've found (restart the leaking process, roll back the correlating deploy, drain the wedged box), snapshot the evidence, dmesg, the relevant files, the ss/iostat output, before you touch anything that would erase it, then mitigate. The debugging guide covers this handoff in full; this rung's job ends at "you know which layer owns it and you have the evidence saved."

Produce the artifact.

The artifact is a triage log filled out live, in the order you actually ran the steps, not a tidy summary written after the fact. The discipline being proven is that each entry follows from the one above it, with a predicted answer stated before the command ran.

Fill it from a real incident, or from a deliberate practice run against a box you've induced pressure on (a CPU burn, a deliberately slow draining accept queue, a file held open after deletion), either way, the artifact only counts if every "Predicted before running" line was actually written before you looked at the output. That's the entire rung in one form field.

Pitfalls.

Running strace or another expensive tool first, out of habit or panic. The overhead is real, an order of magnitude slowdown on a syscall heavy process, and attaching to a process that's already struggling can be the thing that pushes it over. Earn the right to use it with top and ps first.

Reading the top process list before the header row. The header is where the world forking information lives (CPU bound vs I/O bound vs D state and idle); jumping straight to "what process is using the most CPU" skips the one line of context that tells you whether CPU is even the right column to be sorting by.

Trusting in iostat as the saturation signal. It measures "busy," not "backed up." A device at 100% util can be fast and fine; await is the number that actually says requests are queuing.

Treating strace's slowdown as harmless observation. It isn't passive. It stops the process on every syscall. On a hot production path this can turn a slow process into a dead one, or make a race condition (a heisenbug) disappear the moment you go looking for it, the debugging guide covers this failure shape directly.

Chasing "the network dropped our connection" without checking ss first. A full accept queue is frequently your application not calling accept fast enough, not a network fault, and ss's state column tells the two apart in one command, before you waste time on packet captures or blaming a load balancer.

Running a tool you can't predict the answer to. If you can't finish "I expect this to show," you're not testing a hypothesis, you're generating scrollback. Stop and re form the question before typing the command, this is Rung 9's single governing rule, straight from the concepts guide.

Forgetting to correlate across layers. Any one tool's output in isolation is a fact, not a diagnosis. A stuck read from strace means nothing actionable until lsof names the peer on the other end of that fd; a full accept queue from ss means nothing actionable until you've confirmed in the app whether the event loop or the worker pool is the one not calling accept. The diagnosis lives in the correlation, not any single command's output.

Terms used.
USE (Utilization, Saturation, Errors), the triage sweep run per resource (CPU, memory, disk, network): how busy, is work queuing, is it failing outright.
top / htop, the live process and system census; read the header row (load average, ) before the process list.
/ / /, CPU time breakdown: user code, kernel/syscall overhead, waiting on I/O with nothing to run, and genuinely idle.
ps state letters (R/S/D/Z), runnable, sleeping, uninterruptible sleep (stuck in the kernel on I/O, ignores SIGKILL), and zombie (exited but unreaped).
strace, a syscall level tracer; shows the exact syscall a process is stuck in or failing on, at heavy per syscall overhead, a last resort, bounded window tool.
lsof, lists every fd (file, socket, pipe, device) a process holds open; the tool for fd leak forensics and deleted but open files.
ss, reads live socket state from the kernel: listen backlog/accept queue depth, retransmits, each state name points at a different owner and layer.
iostat, per device disk statistics; measures busy ness, await measures actual queuing/saturation, the two can disagree.
await, average time an I/O request spends waiting to be serviced; the real disk saturation signal, as distinct from raw utilization.
Accept queue / listen backlog, the kernel held queue of completed connections waiting for the application to call accept; a full queue means the app, not the network, is the bottleneck.
Heisenbug, a timing dependent bug that disappears under observation because the observing tool (notably strace) itself perturbs the timing that produced it.
Correlating layers, confirming a finding from one tool against a second tool at a different layer (app, kernel, network, disk) before treating it as the diagnosis.

Going deeper./concepts.md, the full ten rung ladder; this rung is where the tools from Rungs 1 8 stop being individually memorized facts and become an ordered method under pressure./rubric.md, self place before and after this lesson; Level 9 is the honest bar this lesson is written to clear./tools.md, the deep instrument panel treatment of every tool in this rung's belt, including the blind spot each one has./debug.md, the full debugging playbook: how this layer fails, the hard bugs, the false trails, and when to stop root causing and stabilize, the natural next read after this lesson.


Part 14. Perf Flamegraphs And Judgment.

The Systems Profiler.
A flame graph is a census of where the CPU actually lives, profile before you optimize, or you're renovating rooms nobody enters.

Tier: Rung 10, The Systems Profiler
Lesson handle: A flame graph is a census of where the CPU actually lives, profile before you optimize, or you're renovating rooms nobody enters.

Intuition.

Every rung below this one taught you to read a single instrument, the load average, the fd table, epoll, free, signals, cgroup files, the tool belt. Each of those instruments answers one question well and stays silent about everything else. This rung is not a new instrument. It's the discipline of an architect walking a building that nine different inspectors have already each certified their own floor of, and being asked the one question none of them was hired to answer: where, precisely, does the money actually go, and is spending more of it even the right move?

Picture a city planner trying to decide where to widen a road. She could walk the city and eyeball which buildings look tall and important, the skyscraper downtown, obviously, must be where everyone's headed. Or she could commission an actual census: stop a representative sample of people at regular intervals, all day, every day for a week, and simply write down where each one currently stands. At the end of the week she doesn't have opinions, she has counts, and when she plots those counts as a skyline, width for population, the picture that emerges is often nothing like her eyeball guess. The tall building downtown might have a hundred people in it. The unremarkable strip mall on the edge of town, visited constantly by thousands, is where the real traffic is. Height told her nothing about population; only width did.

That census is exactly what does to a running program, and the skyline it draws is a flame graph. It doesn't reason about your code, doesn't understand your algorithm, doesn't care which function looks important. It interrupts the CPU thousands of times a second, writes down the call stack it finds, who's executing, and who called who, all the way down, and after enough samples, tallies which stacks showed up most. Width in the final picture is sample count, which is a direct, honest proxy for time actually spent on CPU. A function occupying 40% of the horizontal picture was genuinely running 40% of the sampled time. A function buried eleven frames deep isn't automatically the hot one, depth is just how many calls it took to get there, and a deep, narrow spire that never widens is a function nobody spends any real time in, no matter how impressive the call chain looks.

This is the capstone rung because profiling is where every earlier lesson gets tested at once. You don't reach for perf on a hunch, Rung 9 already taught you that tools answer questions, not curiosity, and profiling is the most expensive question in the whole belt, so it only gets asked after cheaper tools have already narrowed the world to "this is on CPU" (Rung 3's, Rung 9's top header). Once you're profiling, you're reading a picture whose blind spots you can only understand by already knowing what "on CPU" excludes, which means understanding process state (Rung 1's R vs D vs S), why a thread can be busy without executing a single instruction (Rung 5's epoll wait), why a cgroup can silently steal CPU seconds from a process that never shows up as slow in its own code (Rung 8's throttling). And the final judgment this rung demands, is the fix a faster function, or is the fix more capacity, a different design, or nothing at all, is the same judgment every rung below has been quietly building toward: tools describe reality, they don't tell you what to do about it. That's still your job, and it's the one no dashboard automates away.

What's actually happening.

Sampling versus tracing, the distinction the whole rung sits on.

Rung 9 introduced strace, and its defining property was overhead: it stops the target process at every single syscall, inspects it, and lets it continue, complete, exhaustive, and brutally expensive, because the kernel is doing extra work on every one of potentially millions of events. That's tracing, instrumenting every occurrence of the thing you're watching.

in its default CPU profiling mode does something fundamentally different: sampling. Instead of instrumenting every instruction or every function call, it arranges for a timer interrupt to fire at a fixed frequency, say, 99 times a second, and on each interrupt, it does one cheap thing: it walks the current call stack, right there in that instant, and records it. It doesn't slow down the 99% of time between interrupts at all, because it isn't watching continuously; it's taking snapshots. The overhead is proportional to sample rate, not to how much work the program is doing, which is why a profiler running at a sane frequency costs a percent or two of CPU instead of strace's order of magnitude tax.

The tradeoff is statistical, not exhaustive: a function that runs for one microsecond between two samples can be invisible to the profiler entirely, it simply never happened to be on the stack at a sample point. Run for long enough at a reasonable rate, though, and the law of large numbers makes the sample proportions converge on the true proportions of time spent. That convergence is the whole reason a flame graph's width is trustworthy: it isn't a guess, it's a statistically sound estimate built from enough independent snapshots that the noise averages out.

and, the raw capture.

Reading that invocation literally: sets the sample frequency to 99Hz (a deliberately non round number, chosen so the sampling clock doesn't accidentally lock into step with some periodic thing in the system, a common convention, not a magic requirement). samples system wide, across every CPU and every process, not just one target. captures the call graph (the full stack), not just the single instruction pointer that was executing, without you'd get what function was running with no idea who called it, which is nearly useless for a flame graph. here is the classic trick for "record everything on the box for 30 seconds and then stop", perf samples for exactly as long as the given command runs, and sleep is a convenient, harmless stand in when you want a fixed duration rather than tracing one specific process.

perf.data is the raw output, a binary file of every stack sample taken. The fastest way to look at it without leaving the terminal is:

Overhead is the percentage of all samples, across every process on the box, that had this symbol on top of the stack, the single flattest, most immediate view of "where is the CPU right now." marks userspace symbols, marks kernel symbols, a running system wide will happily show you both, because the CPU doesn't care whether it's executing your code or the kernel's; a genuinely hot syscall path or a copy page from memory pressure shows up right next to your own functions, which is exactly the cross layer visibility Rung 8 and Rung 9 kept promising and this is the tool that finally delivers it directly.

's flat percentage view is useful for a fast "what's hot" glance, but it collapses the call tree, you lose who called JSON.parse 38% of the time, which matters enormously for deciding whether that 38% is one unavoidable hot path or three separate callers each contributing a slice. That's exactly the information a flame graph exists to preserve.

Building the flame graph: collapse, then render.

perf.data is binary and stack shaped; a flame graph needs it as a specific text format first, one line per unique call stack, with a count of how many samples had exactly that stack, semicolon joined from root to leaf. Brendan Gregg's original FlameGraph toolset (the reference implementation, and still the one most other flame graph tooling either wraps or imitates) does this in two small Perl scripts:

dumps perf.data into a readable, per sample text stream, one full stack trace per line, exactly as captured. is the aggregation step: it walks that stream and merges every sample that shares the identical stack into one line with a count, something like:

That first line says: the stack was captured, verbatim, in 3157 of the 8213 total samples, roughly 38%, matching 's flat number, but now with the ancestry attached instead of just the leaf. flamegraph.pl reads that folded file and renders the SVG: each unique stack becomes a stack of rectangles, one per frame, the root at the bottom, each frame's rectangle width proportional to its sample count.

Every step is lossless aggregation, not analysis, the tool never decides what's "hot," it only counts. The width you read at the end is a direct, unopinionated tally of samples, which is exactly why it's trustworthy.

Reading the picture correctly, width, not height, and never chronological.

The single most important habit this rung asks you to build, and the single most common way flame graphs get misread by someone seeing one for the first time:
Width is time on CPU. The wider a frame, the more total samples landed on it, which is the more total time the CPU was observed executing it (directly, or somewhere beneath it in the stack). This is the only axis that measures magnitude.
Height is call depth, not importance. A frame stacked ten levels up from the root just means ten function calls deep, a deep, narrow spire is an expensive looking call chain that actually costs almost nothing, because it's narrow. A shallow, wide plateau two frames up is where the real cost lives, however unglamorous the function name.
Left to right order is alphabetical, not chronological. Most flame graph renderers sort sibling frames alphabetically by function name so that identical calls from different samples visually merge into the same rectangle instead of scattering, which means the x axis position of a frame tells you nothing about when it ran relative to its neighbors. Two adjacent looking frames may have executed hours apart. If you need "what happened before what," a flame graph is the wrong picture; you want a trace timeline instead.
A plateau is the actual finding. The wide, flat rectangles, usually near the top of a stack, where execution finally stopped doing anything but the actual work, are where the CPU genuinely lives. Everything below a plateau is just the call chain that got you there; the plateau itself is the destination.

The instinct every newcomer has to fight is being pulled toward the tallest, most dramatic looking tower in the picture. Depth is visually compelling and means nothing. Width is boring looking and means everything.

On CPU versus off CPU, the blind spot that decides whether the picture even applies.

Everything above describes on CPU profiling: sampling only captures a stack when a thread is actively executing on a core at the moment the timer interrupt fires. A thread parked in epoll wait (Rung 5), blocked in D state on a stalled disk read (Rung 3, Rung 7), or simply sleeping on a lock is not on a CPU at that instant, the sampling interrupt has nothing to catch, because there's nothing running. The default flame graph is, by construction, blind to every microsecond your program spends waiting.

This is not a minor footnote; it's the single most consequential fact in this rung, because it inverts the naive reading of an "empty" or oddly thin profile. If Rung 9's triage already told you the box is I/O bound, high, a process sitting in D, and you go straight to anyway, you'll get back a flame graph that looks almost boringly uninteresting: some kernel bookkeeping, maybe an idle loop, nothing resembling the smoking gun you were hoping for. The wrong read is "well, perf found nothing, I guess the problem isn't CPU." The right read is: that emptiness is the finding. An on CPU profile with no meaningful plateau, on a service you already know is slow, tells you directly that the slowness lives off CPU, the program is spending its time waiting, not computing, and a fundamentally different observation approach (tracing scheduler events, or the off CPU focused eBPF based tooling that instruments when threads block and for how long, distinct from 's default sampling mode) is what you'd need to see that skyline instead.

Choosing the wrong instrument here doesn't just waste time, it produces a plausible looking but misleading "nothing found," which is worse than no answer at all, because it feels conclusive.

Choosing the observation layer, matching overhead to the actual question.

The tools guide already laid the toolbox out top to bottom, cheap and broad to expensive and narrow. This rung is where that ladder gets its final rung and its actual governing logic made explicit: every layer trades overhead for resolution, and the staff move is picking the cheapest layer that can still answer the specific question in front of you, not reflexively reaching for the most powerful tool available.
Counters (vmstat, the header line of top, cgroup / files), near zero overhead, coarse resolution. They tell you that something is elevated, never why or which specific call.
reads (Rung 2), still cheap, point in time, and become a rate the moment you sample twice and diff. Resolution improves to "this specific process, this specific fact" but still no causal chain.
strace (Rung 9), exhaustive, not statistical, and expensive enough to warp the very timing it's measuring. Answers "which syscall, in what order, with what arguments" with total fidelity, at a cost that makes it unsuitable for anything but a short, deliberate, bounded window.
perf sampling, moderate, tunable overhead (governed by sample frequency), statistical rather than exhaustive, and the only one of the four that shows you the call stack, not just "a syscall happened" but "this specific chain of function calls was on CPU when we looked, over and over, at this proportion of the time."

The question decides the layer, every time. "Is memory pressure elevated right now" is a counters question, don't spin up perf for it. "Which function is burning the CPU that top already told me is pegged" is exactly a perf question, and only a perf question, because nothing cheaper can name a specific function inside a specific call chain. Reaching for perf to answer a question a counter could have answered in one read is the profiler equivalent of strace ing a process that's obviously just fine, expensive theater, not diagnosis.

Cross layer diagnosis, the whole ladder in one incident.

The reason this is the capstone rung and not just "one more tool" is that a real profiling session almost never stays inside one layer. A representative walk through what that actually looks like, tying every earlier rung together:

A service's p99 latency has crept up over the past week. Rung 9's triage sweep: top's header shows moderate, nothing alarming, load average roughly matches core count, this doesn't look like a classic CPU bound or D state wedge story on the surface. But the symptom is real, so you go one layer deeper and check the cgroup this service runs in (Rung 8): cpu.stat shows nr throttled climbing steadily, a meaningful fraction of periods. That's the actual root, the host has spare CPU, top on the host looks calm, but this cgroup's own quota is exhausted routinely, and every throttled period is latency the application never generated and no amount of code level optimization will remove. You confirm with cpu.pressure: rising, not a historical blip.

Now the judgment call. You could still run inside this cgroup and get a flame graph, and it would show you real, honest plateaus, because the code genuinely is on CPU during the periods it's allowed to run. But optimizing whatever function is widest in that picture would be solving the wrong problem: the code isn't inefficient, its ration is too small for the work it's correctly doing. The fix here is a cpu.max change or a workload shape change (batch fewer, larger operations per period instead of many small ones), not a faster function, and running perf first, without checking cpu.stat first, would have handed you a technically accurate flame graph that pointed you at exactly the wrong kind of fix.

Contrast that with a second, superficially similar incident: same symptom, p99 creeping up, but this time cpu.stat shows nr throttled flat at zero, plenty of quota headroom. Now earns its keep, and the flame graph shows a genuinely wide plateau in a JSON parsing routine that's clearly doing more work than it should, called from a code path that re parses the same payload three times per request instead of once. That's a real, fixable, code level hot spot, and the fix genuinely is a faster (or fewer calls) function, because the ration wasn't the constraint this time; the code was.

Same starting symptom, same tool available, two entirely different diagnoses, and the only thing that told them apart was checking the cheaper, cgroup level signal before trusting the more expensive, code level one. That ordering discipline, counters and and cgroup files before perf, before flame graphs, "did the kernel already record a verdict" before theorizing, is Rung 9's whole thesis, now applied at the top of the ladder instead of the bottom.

Two incidents with the identical starting symptom diverge entirely on one cheap check, that check, not the profiler, is what decided whether the eventual fix was infrastructure or code.

The architect's judgment call, what a flame graph does not decide for you.

A flame graph is scrupulously honest about where time goes. It has no opinion whatsoever about what you should do about it, and conflating "I found the hot spot" with "I know the fix" is the single most expensive mistake at this rung. Three genuinely different verdicts can sit behind the exact same wide plateau:
It's a real inefficiency, fix the code. The function is doing unnecessary work: redundant computation, an accidentally quadratic loop, a serialization step nobody needed. This is the case profiling gets famous for, and it's real, but it's also the minority case in a mature, previously profiled system, the easy wins tend to get found early.
It's correctly sized load, the fix is capacity, not code. The widest frame is a hash function, a memcpy, a JSON parse, genuinely necessary work, genuinely already close to as fast as that operation gets, just happening more often than one instance of the service can keep up with. The flame graph is telling the truth: this is where the CPU goes, and it's supposed to. The fix is horizontal scaling, caching to avoid repeating the work, or a cgroup/instance size increase, not a rewrite chasing marginal microseconds out of an already tight function.
It's a kernel side plateau, the fix is architectural, not a faster function at all. When the widest frame sits inside, lock contention, memory reclaim, syscall dispatch overhead, no amount of tightening your own code touches it, because your code isn't where the time is going; the pattern of how your code talks to the kernel is. The fix is fewer, larger syscalls instead of many small ones, a different data structure that needs fewer allocations, or removing a lock that's serializing work that could run in parallel. Recognizing a kernel side plateau is the signal to stop looking at your own function bodies entirely and start looking at your call pattern.

The staff level habit is asking, out loud, before touching a single line of code: is this plateau wide because the code is wasteful, wide because the load genuinely demands this much work, or wide because of how the code talks to the layer below it? Those three answers point at three completely different teams, timelines, and fixes, and a flame graph, for all its honesty about where, will never tell you which of the three you're looking at. That distinction is the actual judgment this entire guide has been building toward, one rung at a time: every earlier lesson taught you to read an instrument faithfully; this one teaches you that reading the instrument faithfully is necessary and not sufficient. The last mile is always a human decision.

The workflow (copy this).

This is the sequence a staff level profiler runs, end to end, and it deliberately front loads everything cheaper than perf, because that ordering is the entire discipline of this rung.

1. Confirm, cheaply, that you're actually looking at an on CPU problem before profiling at all.

High, low, load roughly tracking core count, this is genuinely a CPU bound picture, and profiling is the right next move. Had been the elevated number instead, you'd go to iostat and D state investigation (Rung 9), not perf.

2. If containerized, check the cgroup's own CPU accounting before trusting host level numbers.

nr throttled at a small fraction of nr periods here rules out the throttling story from Rung 8, the cgroup is spending real, unthrottled CPU seconds doing something, which is the precondition for a code level profile actually meaning anything.

3. Capture a sample window at a reasonable frequency.

30 seconds is long enough to average out noise, short enough not to accumulate an unwieldy file. keeps overhead low; raise it only if the workload is short lived and you need more samples in a smaller window.

4. Get the fast flat view first.

This alone often confirms or kills a hypothesis in seconds, if the top symbol isn't remotely where you expected, you've just saved yourself from rendering an SVG to learn what a text table already told you.

5. Build the flame graph for the shape a flat table can't show, the call chain.

6. Read it by width, note the widest plateau and its full ancestry, and ask which of the three verdicts it is. Wasteful code? Correctly sized load? Kernel side pattern? Name it explicitly before proposing a fix.

7. If the profile looks unexpectedly empty or thin, treat that as data, not a dead end. Cross check, process state, and whether the symptom you're chasing is actually off CPU (blocked on I/O, a lock, or a peer), an on CPU profiler cannot see that, and the emptiness is telling you exactly that.

8. State the verdict and the layer, out loud, before touching code. "The widest plateau is application level, it's genuinely wasteful, the fix is code" is a different sentence, and a different next ticket, than "the widest plateau is real work, the fix is capacity" or "the throttling in step 2 was the actual cause and this whole profile was a detour."

Produce the artifact.

The artifact for this capstone rung is a full profiling verdict, proof you walked the ladder in order, not proof you can render a pretty SVG.

Fill that from a real capture, or from the transcripts above while practicing, and you've produced the actual deliverable of this rung: evidence that you didn't jump straight to perf on a hunch, that you can read width honestly instead of chasing tall towers, that you checked for the off CPU blind spot rather than trusting an empty looking profile at face value, and that you named which of the three verdicts you landed on, instead of handing someone a flame graph screenshot and calling that an answer.

Pitfalls.

Reading height as importance. The single most common flame graph misread there is. A deep, narrow spire is an expensive looking call chain that costs almost nothing; a shallow, wide plateau is where the CPU actually lives. Train your eye to scan for width first, ignore depth as a signal of magnitude entirely.

Reading left to right position as chronological order. Sibling frames are typically sorted alphabetically to merge identical calls visually, adjacent rectangles are not "this happened right before that." If you need a timeline, a flame graph is the wrong artifact; you want a trace view instead.

Profiling before triage. Reaching for as the first move on a vague "it's slow" ticket, skipping the free top/ps/cgroup checks that would have told you in five seconds whether this is even an on CPU problem. This is the profiler specific version of Rung 9's core lesson, and it wastes the most expensive tool in the belt on a question a counter could have answered.

Trusting an on CPU profile as complete. The default flame graph is blind to everything off CPU, I/O waits, lock contention, sleeping, D state. A thin or empty looking capture on a service you know is slow doesn't mean "no problem here"; it means the problem is off CPU and you need a different instrument, not a longer capture window.

Optimizing a plateau without naming which of the three verdicts it is. Shaving microseconds off a function that's already doing the minimum necessary work for genuinely elevated load doesn't fix anything, it burns engineering time chasing a number that was never the actual constraint. Say out loud whether the fix is code, capacity, or architecture before writing a single line.

Missing symbols and blaming the tool. A flame graph full of frames or raw hex addresses usually means missing debug symbols, a stripped binary, or a JIT'd language runtime that needs a symbol map generator, not that the profiler is broken. Fix the symbol resolution (debug packages, frame pointers enabled, a runtime specific symbolizer) before concluding the technique doesn't work on your stack.

Profiling with too aggressive a sample rate on a latency sensitive production path. Sampling overhead is real, just much smaller than tracing's, cranking the frequency far past what you need (chasing a rare event) can start to matter on a hot path. Use the lowest frequency that still gives you a statistically solid picture for the duration you can afford to capture.

Confusing a system wide capture with a single process one. captures every process on the box, which is exactly right for "what's using this host's CPU" but will bury your target process's stacks under noise if something else is also busy. Narrow to a specific PID when you already know who you're chasing; go system wide only when you're still discovering who the culprit even is.

Terms used.
Sampling, periodically interrupting execution to record a snapshot (here, a call stack) rather than instrumenting every occurrence; statistical, low overhead, the basis of 's default CPU profiling.
Tracing, instrumenting and recording every occurrence of an event (every syscall, for strace); exhaustive and complete, at much higher overhead., the Linux kernel's sampling profiler frontend; captures periodic stack samples to perf.data., the flat, aggregated view of perf.data, one line per symbol with its overhead percentage; the fast first read before rendering a full flame graph.
Flame graph, a visualization of aggregated call stacks where rectangle width is proportional to sample count (time on CPU) and height is call depth; width is the only axis that measures magnitude.
Folded stack format, the intermediate text format  that collapses identical call stacks into one line with a count, produced by tools like before rendering.
Plateau, a wide, flat region of a flame graph; the actual finding, where the CPU genuinely spends its time.
On CPU profiling, sampling that only captures a thread when it's actively executing on a core; blind to any time spent blocked or waiting.
Off CPU analysis, a separate discipline (tracing scheduler events / block and wake times) needed to see time spent waiting, I/O, locks, sleep, which on CPU sampling cannot show.
Observation layer, the tiered set of instruments (counters becomes becomes strace becomes perf) trading overhead for resolution; choosing the cheapest layer that still answers the question is the core discipline of Rungs 9 and 10 together.
Symbol resolution, mapping raw instruction addresses back to human readable function names; requires debug info, and fails visibly (, raw hex) on stripped binaries or unsymbolized JIT'd code.

Going deeper./concepts.md, the full ten rung ladder this lesson closes out. Every earlier rung supplied one instrument or one failure mode this rung's cross layer diagnosis draws on directly, Rung 3's process states, Rung 5's epoll waiting, Rung 8's throttling, Rung 9's USE sweep and tool belt ordering discipline./rubric.md, self place before and after this lesson; Level 10 is written specifically to require the judgment call this lesson centers, not just the mechanics of running perf./tools.md, the instrument panel entry on perf and flame graphs sits inside the same escalation ladder this lesson formalizes as "choosing the observation layer."./debug.md, the debugging playbook's triage sequence is this rung's cheap checks before profiling discipline applied to a live incident from the very first minute././operating systems/ index.md, the theory beneath the CFS scheduler and interrupt mechanics that make sampling possible at all././profiling benchmarking/ index.md, where this rung's perf/flame graph treatment goes deeper still, into sampling frequency selection, alternative profilers, and off CPU tooling in full.

You've now climbed the whole ladder, from "what's a PID" to standing in front of a flame graph, correctly reading its width, correctly distrusting its silence, and correctly refusing to let it make the final call for you. That refusal is the actual credential. Anyone can run. What the pager needs at 3am is the person who reads the plateau, asks is this code, capacity, or architecture, and answers it, calmly, out loud, before touching anything.


Part 15. Debug.

Linux Production Internals: Debugging at Staff Level.
How a live Linux box actually fails, the order you look at things in the first fifteen minutes and why that order, how to bisect the search space, the classic nightmare bugs of this layer and how to corner each, and the judgment to stop root causing and stabilize.

The concepts guide teaches you to read the box; the tools guide is the instrument panel. This is the third thing: the method, the muscle that turns "the box is slow" into a named cause under time pressure, at 3am, with a pager buzzing. The governing principle, straight from Rung 9: tools don't find problems, questions do. Every move below is a question with a predicted answer.

How this layer fails.

Production Linux doesn't fail like application code. It fails in a small, recognizable taxonomy, learn the shapes and you recognize half your incidents on sight:
Resource exhaustion by a thousand cuts. Fd leaks (Rung 4), memory leaks, and connection leaks don't crash you when they start, they bankrupt you hours later when the last ticket is printed. The signature is a metric climbing linearly with uptime or request count, indifferent to load, ending in a wall: EMFILE ("too many open files"), an OOM kill, or a full accept queue. The failure time is disconnected from the cause time, which is exactly what makes it hard.
The silent throttle. In a container, cpu.max quota exhaustion makes your service slow, not dead (Rung 8). No crash, no error, no log line, just latency creeping up while every host level CPU graph looks calm because the host has plenty of CPU; it's your cgroup allowance that's spent. This is the most under diagnosed failure in the whole domain because nothing breaks.
The OOM verdict. Exit 137 (128+9, SIGKILL) is the kernel's death sentence under memory pressure (Rung 6). Either the host OOM killer picked your process as its victim, or your cgroup hit memory.max and the kernel killed something inside it. It looks like a random crash until you read dmesg and find the kernel already wrote down exactly who it killed and why.
The D state wedge. A process in uninterruptible sleep is stuck in the kernel waiting on I/O that isn't completing (Rung 3, Rung 7). It ignores even SIGKILL, the one thing everyone reaches for doesn't work. The box's load average climbs because D state counts as load on Linux, while the CPU sits idle. "High load, zero CPU" is this failure wearing a mask.
The blocked event loop. One CPU bound operation or one accidentally blocking call stalls every connection a single threaded event loop is holding (Rung 5). Thousands of sockets go unanswered not because the network broke but because the one doorman stopped asking "who rang?" The accept queue overflows and the kernel starts refusing connections your app never sees.
The container illusion. A runtime that autosized its heap and thread pool off the host's CPU and RAM gets itself throttled or OOM killed inside a much smaller cgroup (Rung 8). The app is "correctly configured" for a machine it isn't running on.
The PID 1 problem. As PID 1 in a container, default signal dispositions vanish and reaped children pile up as zombies (Rung 7). Graceful shutdown silently doesn't happen; SIGTERM is ignored not by choice but because nobody installed a handler and PID 1 has no default one.

Notice the through line: most of these are invisible in the obvious place. The host looks fine, the app logs are clean, the CPU is idle, and the box is dying. Staff level debugging here is largely about knowing where the truth hides when the obvious dashboards lie.

The triage sequence.

The first fifteen minutes decide whether you spend one hour or six. The order is not arbitrary, it goes cheapest and broadest to expensive and narrowest, and each step selects the next one:
top header row, place yourself in one of three worlds. Before the process list, read load average and the CPU state line. This single glance forks your entire investigation: high = your code is hot (CPU world), high = you're waiting on disk (I/O world), high load with high = D state, not CPU (the wedge world). You look here first because it's free and it eliminates two thirds of the possibility space in five seconds.
ps, get the state of the suspect. Once top names a process, confirm its state letter. R sends you toward CPU/profiling; D sends you toward I/O and the mount (and warns you SIGKILL won't help); Z means a parenting/reaping bug (Rung 7), not a resource one. You look at state second because it's a hard fork in the tree, the same symptom means different things in R vs D, and getting this wrong sends you down the wrong branch for an hour.
The kernel's own logs, dmesg / journal. Before you theorize about a death, read what the kernel already decided. OOM kills, cgroup kills, hardware errors, and throttle events are all recorded here with the kernel's reasoning (Rung 6, Rung 8). You check this third, early, because if the kernel already killed something, every theory you build without that fact is wasted. The confession is sitting right there.
The right layer's specialist tool, chosen by steps 1, 3. Now you drop to ss (if the symptom is connections), iostat (if step 1 said I/O), (if you suspect a leak), or the cgroup files (if it's containerized and the host looks innocent). You arrive here with a hypothesis, not a fishing rod.

Why this order and not "just run strace"? Because strace and perf are expensive, they can tip a struggling process over or make timing bugs vanish, and they answer narrow questions. Spending them before you've narrowed the world with the free tools is how you burn twenty minutes and a false trail. Cheap and broad first, expensive and narrow last, every time.

Each step is free and eliminates half the remaining tree before you spend anything expensive.

Localizing the fault.

Bisection is the whole game, every move should try to halve the remaining search space. In this domain the productive cuts are:
Cut by layer (app / kernel / cgroup / disk). The fastest bisection is deciding which layer owns the problem. high? The disk half of the tree. Host metrics fine but the container is suffering? The cgroup half, check memory.events and cpu.stat throttling (Rung 8) and you've eliminated the entire host. A flame graph plateau inside the kernel vs inside your code (Rung 10) cuts "my function is slow" from "my syscall pattern is wrong" in one read. Naming the layer discards everything in the other layers.
Cut by state. The process state letter is a free bisection. D state eliminates every CPU theory and every "my code is slow" theory at once, it's blocked in the kernel, full stop, so you go straight to what it's waiting on. R state eliminates the I/O theories. One letter, half the tree gone.
Cut by time correlation. Line the symptom's onset up against a change: a deploy, a traffic spike, a cron job, a log rotation, a certificate rollover. If latency started climbing at the exact minute of a deploy, you've bisected to "the new code/config" without reading a line of it. If it climbs linearly with uptime rather than any event, you've bisected to a leak (Rung 4/6), the cause is accumulation, not any single trigger.
Cut by "does it reproduce off the box." Can you trigger it on a second identical instance, or only this one? Reproduces everywhere becomes it's the code/config/version. Only here becomes it's state on this box: a leak in progress, a full disk, a wedged mount, an fd table near its ceiling. This cut decides whether you debug the artifact or the specific machine.
Cut with sampling. Read the same file twice, seconds apart, and diff (Rung 2). Fd count rising becomes leak, confirmed. Context switch count exploding becomes scheduler thrash. This turns a static box into a rate and localizes "is it accumulating or steady" without any heavyweight tool.

The staff instinct: before each command, say out loud which half of the tree it will eliminate. If a command can't eliminate anything, if you'd learn nothing from either result, don't run it. That's tool hopping, and it's how juniors burn the first hour.

The hard bugs.

Every domain has its nightmares. Here are this layer's, and how a staff engineer corners each:
The heisenbug that dies under observation. A timing dependent bug (a race, a tight loop, a latency sensitive path) disappears the moment you strace it, because strace stops the process on every syscall and warps its timing (Rung 9). You corner it by refusing to change the timing: reach for sampling and counters (perf, reads) that observe without stopping the process, rather than tracing that does. When the bug is timing, your instrument must be timing neutral, or you're studying a different system than the one that's failing.
The uptime linked leak. Fd or memory climbing linearly with uptime, crashing hours after any cause (Rung 4, Rung 6). The trap is that by the time it crashes, the triggering request is long gone from the logs. You corner it by watching the rate, not the crash: diff counts or RSS over time to catch it mid climb, then correlate the climb rate against request types to find which code path leaks. You debug the slope, not the wall.
The silent cgroup throttle. Latency creeping up with every host graph calm, because cpu.max quota is exhausting and throttling your service, slow, not dead (Rung 8). It's a nightmare because nothing errors and the host level monitoring exonerates itself. You corner it by going below the host, straight to cpu.stat's throttle counters and PSI inside the cgroup. If throttled time is climbing, that is the bug, the host was never the place to look.
The D state mystery. Load average climbing, CPU idle, a process frozen and immune to SIGKILL (Rung 3, Rung 7). Terrifying the first time because your reflexes (kill it, restart it) all fail. You corner it by accepting it's stuck in the kernel on I/O and going to the I/O: iostat for a saturated or stalled device, the mount for a hung network filesystem. The process isn't the patient; the storage it's waiting on is. Sometimes the only cure is fixing or force detaching the underlying device.
The prod only ghost. Reproduces in production, never in staging. The cause is almost always state that only exists in prod: real traffic volume hitting the accept queue/backlog limit (Rung 5), an fd table near a ceiling staging never approaches, a page cache/memory pressure regime that only real load produces (Rung 6), or a cgroup limit staging doesn't enforce. You corner it by hunting the difference in state, not the difference in code, the code is identical; what's different is scale, limits, and accumulated state, and one of those three is your bug.

False trails.

These symptoms reliably point people at the wrong cause. Knowing them cold is a staff superpower, because they're where hours vanish:
"Free memory is almost zero, we're out of RAM!" Almost always wrong. Linux deliberately uses free RAM as page cache; unused memory is wasted memory (Rung 6). The free column is a lie of omission, available is the truth column, because the kernel reclaims cache under pressure. Panicking about low "free" sends you tuning memory that was never scarce.
"Load average is 40, the CPU is melting!" Not on Linux. Load counts runnable plus uninterruptible (D state) tasks (Rung 3). A load of 40 with an idle CPU means forty things stuck waiting on I/O, not forty things computing. Chasing CPU capacity here fixes nothing; the bottleneck is disk or a wedged mount.
"Disk utilization is 100%, the disk is saturated!" Maybe not. Utilization only means a request was in flight most of the time; a fast SSD can read "100%" and be bored (tools guide). The real saturation signal is await rising, not utilization pinned. Acting on util alone provisions storage you didn't need.
"The app crashed randomly." The kernel rarely does anything random. Exit 137 is a SIGKILL, and the OOM killer or cgroup wrote its reasoning to dmesg (Rung 6, Rung 8). "Random" almost always means "I didn't read the kernel log yet." The determinism is there; you haven't looked where it's recorded.
"The network is dropping our connections." Often it's your app not accepting them. A full accept queue means the event loop is blocked or the worker pool is starved (Rung 5), the kernel is refusing connections because your code isn't calling accept, and ss shows the overflowing queue. Blaming the network sends you to tcpdump and the load balancer when the bug is a blocking call in your own hot path.
"It's slow, so the code must be slow." Not if it's slow because it's waiting. Off CPU time, blocked on locks, I/O, or a peer, shows up as nothing in a standard on CPU flame graph (Rung 10). An empty looking profile isn't "no problem found"; it's a signpost that your latency is off CPU and you're profiling the wrong axis.

The pattern behind all six: the obvious number is the wrong number. Low "free," high load, pinned utilization, "random" crashes, "the network", each has a truer column one layer over. Staff level is knowing which column actually tells the truth.

When to stop debugging.

Root causing is a luxury an active incident may not afford. The staff judgment is knowing when to stop understanding and start stabilizing, and doing it without destroying the evidence.

Mitigate first when the bleeding is worse than the mystery. If users are down and you have a known lever, roll back the deploy that correlates with onset, restart the process holding the leaked fds or the deleted but open file (tools guide), raise the throttled cgroup's limit, drain traffic off the wedged box, pull it now. You do not owe the incident a root cause while it's actively costing you. Rollback first is correct precisely when the cause is still fuzzy but a change correlation is sharp: you don't need to know why the deploy broke things to know that reverting it stops the bleeding.

But stabilizing blind destroys the crime scene. A restart clears the exact state, the fd table, the memory map, and often the dmesg ring buffer that would have named the cause, and in a container, the replaced instance takes its logs to the grave (tools guide, "setup that pays rent"). So the staff move is to snapshot before you stabilize, and it takes sixty seconds:
Capture the kernel log (dmesg / journal) off the box before the restart, the OOM verdict and throttle records live there and won't survive.
Snapshot the suspect's state you care about (fd count, status, limits, maps) and the relevant ss / cgroup counters, a couple of quick reads freeze the evidence.
Note the exact timestamps and the correlating change, so you can reconstruct the timeline after the fire's out.

Then mitigate. You've bought the users their fix and kept enough forensic state to root cause calmly afterward, which is the whole point, the fix stops the incident, the snapshot lets you make sure it never happens again. The engineer who only restarts is doomed to the same page next week; the one who snapshots then restarts closes the loop.

The line itself: stop root causing and stabilize when (a) the impact is severe and ongoing, (b) you have a mitigation you're confident in even without full understanding, and (c) continued investigation on the live system risks making it worse. Meeting all three, a staff engineer stabilizes without guilt, and preserves the evidence on the way out so the real fix lands in daylight, not at 3am.

See also.
tools.md, the instrument panel these moves reach for.
concepts.md, the ten rung ladder every failure mode here maps to.
Incident Response, the broader on call framing around mitigate vs root cause.
SRE & Reliability Engineering, SLOs, error budgets, and the reliability practice this feeds.
Backend Performance, when the bottleneck turns out to be design or capacity, not the box.


Part 16. Tools.

Linux Production Internals: Tools.
The staff engineer's instrument panel for interrogating a live box, what each tool actually tells you, how to use it past the tutorial, the one power move, and the blind spot that will burn you if you trust it too far.

The concepts guide climbs the ladder from "what's a PID" to reading flame graphs. This guide is the other half of that education: the instruments. A tool is only as good as the question you bring to it (Rung 9's whole thesis), so every entry below is framed as what question does this answer, not what does this command print. When you can name the question first, the tool stops being a magic incantation and becomes an experiment with a predicted result.

The toolbox at a glance.

Read that table top to bottom and you have the natural escalation ladder: cheap and broad at the top (top, ), expensive and surgical at the bottom (strace, perf). A staff engineer climbs down it only as the question sharpens.

Core tools, deeply.

top / htop, the pressure gauge.

What it is: a live, refreshing census of processes ordered by resource use, plus a system wide header (load average, CPU state breakdown, memory).

How a staff engineer actually uses it: not by staring at the process list, by reading the header row first. The CPU state line  tells you which universe you're in before you look at a single process. High (user) means your code is the bottleneck, profile it. High (system) means syscall or kernel overhead, suspect context switch storms, fork bombs, or a chatty syscall loop. High (iowait) means the CPU is idle waiting on disk, your bottleneck is storage, not compute, and no amount of code optimization will help. High with high load average is the classic "load is D state, not CPU" tell (see Rung 3). You decode the header, form a hypothesis, then drop into the process list to confirm it.

Power move: press to sort by the column your hypothesis predicts (memory when you suspect a leak, CPU when you suspect a hot loop) and watch the trend across refreshes, not the snapshot. A process climbing steadily in RSS every refresh is a leak in progress; a process pinned at 100% of one core is single threaded and CPU bound. htop adds per core bars, one core pegged while others idle is the single threaded signature you can see at a glance.

Blind spot: it cannot tell you why a process is in D state or what syscall it's stuck in, it shows you the pressure, never the cause inside the process. It also averages fast events away; a microburst that saturates a core for 200ms between refreshes is invisible here. And inside a container, an unaware top may report the host's CPU count and memory, not your cgroup allowance, the single most common way it lies (Rung 8)., the source of truth.

What it is: the kernel's live API rendered as a filesystem. Every process gets a directory; top, ps, and lsof are all just formatted reads of these files (Rung 2).

How a staff engineer actually uses it: when the tools disagree, are missing (stripped container image), or summarize away the detail you need. status gives you state, memory, and context switch counts (voluntary vs involuntary, the ratio tells you whether a process is yielding politely or being preempted mid work). is a directory of symlinks, counting its entries is the fastest fd leak check that exists, and reading the symlink targets tells you what is leaking (sockets? a single log file opened ten thousand times?). limits shows the actual enforced soft/hard limits for that running process, which settles "did my ulimit change even take effect" arguments in one read. wchan / stack hints at where in the kernel a D state process is parked.

Power move: to catch what a leak or a stuck process is doing, read the same file twice a few seconds apart and diff it. Fd count climbing? That's your leak, confirmed without lsof. Context switch count exploding? That's your scheduler thrash. turns a static snapshot into a rate because you control the sampling.

Blind spot: it's a point in time read with no history, it tells you the state now, never how you got here. And it requires you to know which file answers which question; it rewards the person who learned the map (Rung 2) and stonewalls everyone else.

ss, the socket interrogator.

What it is: the modern socket statistics tool, connection states, per socket queues, timers, and TCP internals, read straight from the kernel.

How a staff engineer actually uses it: to distinguish the three ways "the network is broken" actually present. A pile of connections in or a full accept queue means your app isn't calling accept fast enough, the listen backlog is overflowing and the kernel is dropping connections before your code ever sees them (Rung 5). A wall of means short lived connection churn, usually a client not reusing connections, exhausting ephemeral ports. piling up means your app opened a socket and never closed it, an application bug, not a network one. Rising retransmit counters mean real packet loss between you and the peer. Each state points at a different layer and a different owner, and ss is how you tell them apart in one command.

Power move: watch the accept queue depth on your listening socket under load. If it's climbing toward the backlog limit, your event loop is blocked or your worker pool is starved, the fix is upstream in the app (a blocking call stalling the loop, per Rung 5), not in the kernel. This is the observation that separates "the network is slow" from "my server stopped answering the door."

Blind spot: it shows socket state, not payload or latency, it can't tell you the request was slow, only that the connection existed and in what condition. It sees your side of the conversation; the peer's behavior is inferred, never observed.

The three failure signatures side by side, straight from:

Recv Q of 412 against a 511 backlog on the LISTEN line is the accept queue nearly full, the app isn't calling accept fast enough.

lsof, the open handle ledger.

What it is: "list open files", every fd held by every process, and since everything is a file (Rung 4), that means sockets, pipes, devices, and deleted but still open files too.

How a staff engineer actually uses it: two signature jobs. First, fd leak forensics, which process holds thousands of fds, and are they all the same target (a leaked connection pool, a log reopened in a loop)? Second, the "disk is full but du shows nothing" mystery: a process holding a deleted file keeps its blocks allocated until it closes the fd, lsof is the only tool that reveals the ghost, showing the file as deleted but still open. Also the fast answer to "what's holding port 8080" or "who has this file locked."

Power move: when disk usage and du disagree, go straight to the deleted but open files, that gap is almost always a process (often a logger or a crashed but not reaped worker) clinging to a rotated file. Restarting or signaling that process reclaims the space instantly, no reboot needed.

Blind spot: it's slow and can stall on unresponsive network filesystems (it will happily hang trying to stat an NFS mount that's down). And it's a snapshot, a leak that opens and closes rapidly may not be caught in a single pass; that's when you diff counts over time instead.

strace, the syscall confession.

What it is: a tracer that intercepts and logs every system call a process makes, with arguments and return values.

How a staff engineer actually uses it: as a last resort, on a single process, for a bounded window, never as a first move. You reach for it when a process is wedged or failing and every higher level signal is silent: attach, watch, and the very last syscall before it hangs is the answer. Stuck in a read on a socket? It's waiting on a peer that isn't answering. Looping on a syscall returning EMFILE? You've hit the fd limit (Rung 4). Failing to open a config file with ENOENT? Your "mysterious" startup crash is a missing file in the wrong path. strace makes the invisible failing call visible when logs won't.

Power move: don't trace everything, filter to the syscall family your hypothesis predicts (the network calls, or just the file open calls) and count them. A summary showing ten thousand open/close pairs per second is a caching bug screaming at you; you'd never spot it in the raw firehose.

Blind spot: the overhead is brutal, strace can slow a process by an order of magnitude because it stops the process on every syscall (Rung 9 flags this explicitly). That means two dangers: you can tip a struggling production process over the edge just by observing it, and the slowdown itself can make timing dependent bugs disappear (a heisenbug, see the debug guide). Never leave it attached to a hot production path.

iostat, the disk honesty check.

What it is: per device I/O statistics, throughput, request latency (await), and utilization.

How a staff engineer actually uses it: to answer the one question top's iowait can only hint at, is the disk busy, or actually saturated? Utilization near 100% looks alarming but only means the device had a request in flight most of the time; a fast SSD can be "100% utilized" and still bored. The number that matters is await, the average time requests spend waiting. Rising await is the real saturation signal: requests are queuing because the device can't drain them fast enough. High utilization with low await is fine; low utilization with high await means something upstream is serializing your I/O.

Power move: correlate await with your application's p99 latency. When they rise together, your tail latency is disk saturation and the fix is I/O capacity or fewer/larger requests, not application code. When app latency rises but await is flat, the disk is exonerated and you look elsewhere. This one correlation ends more "is it the database or the disk" arguments than any dashboard.

Blind spot: it reports at the device level, blind to which process or which file is driving the I/O, it tells you the disk is drowning but not who's holding it under. Pair it with per process I/O accounting or lsof to name the culprit.

perf and flame graphs, the CPU census.

What it is: the kernel's sampling profiler. It periodically snapshots the call stack of the CPU; aggregate millions of samples and a flame graph renders where the CPU actually spends its time (Rung 10).

How a staff engineer actually uses it: after triage has already proven the bottleneck is on CPU (high ), never as a fishing expedition. You read a flame graph by width, not height, width is time on CPU, so the widest plateaus are your hot spots regardless of how deep in the stack they sit. Height is just call depth; a tall thin tower is a deep call chain that costs nothing. The staff skill is resisting the eye's pull toward the tall dramatic towers and going straight to the fat plateaus, that's where the CPU lives, and that's the only place optimization pays.

Power move: when the flame graph plateau is inside the kernel (lock contention, memory reclaim, syscall overhead) rather than your code, the fix is architectural, reduce syscalls, batch work, change the data structure, not a faster function. Recognizing a kernel side plateau is what tells you to stop micro optimizing app code and rethink the design (Rung 10's judgment call).

Blind spot: it's an on CPU profiler by default, it is blind to time spent off CPU (blocked on I/O, locks, or sleep). A process that's slow because it's waiting, not computing, shows up as nothing in a standard flame graph. If triage pointed at waiting (high iowait, D state, blocked syscalls) and the flame graph looks empty, that emptiness is the finding: your problem is off CPU, and you need off CPU analysis, not of on CPU stacks.

Choosing under pressure.

The wrong first tool costs you ten minutes and a false trail. Here's the first reach for the situations this domain throws at you most:
"The box is slow / the page fired and I don't know why." top first, always, read the header row (load average + CPU state line) to place yourself in one of three worlds (CPU bound, I/O bound, or high load but idle) before touching anything sharper. The header picks your next tool for you.
"A process is wedged / hung and logs say nothing." ps to confirm the state first. If it's D (uninterruptible sleep), it's stuck in the kernel on I/O, go to iostat and the mount, and know that even SIGKILL won't move it (Rung 7). If it's R but doing nothing useful, now strace earns its overhead to reveal the stuck syscall.
"Connections are hanging, refused, or piling up." ss first, the socket state names the layer and the owner: full accept queue = your app isn't accepting (blocked event loop); pile = your app leaks sockets; wall = connection churn; retransmits = real loss. Do not open strace or tcpdump until ss has told you which of these it is.
"Something got killed / vanished / exited 137." dmesg (or the journal) first, the kernel writes its verdict there. Exit 137 is 128+9 (SIGKILL); the OOM killer records its victim and reasoning in the log (Rung 6), and a cgroup OOM records there too (Rung 8). The kernel already told you what it did; read the confession before you theorize.

The meta rule (Rung 9): every command you type is an experiment with a predicted answer. If you can't say what you expect to see before you hit enter, you're tool hopping, not debugging, stop and re form the question.

Setup that pays rent.

The incident is not the time to add instrumentation. These are the things a staff engineer configures before the page, so that when it fires the box is already telling the truth:
Fix your fd limits before you hit them. Know and set LimitNOFILE at every layer that enforces it, the service manager unit, the container, the login shell, because they stack and the lowest wins (Rung 4). An fd leak that would have bankrupted you Thursday at least gets a headroom cushion, and lets you verify the setting actually took effect on the running process rather than trusting the config file.
Make the OOM killer's decisions legible. Ensure kernel logs (dmesg/journal) are persisted and shipped off box before the crash, because the OOM verdict and the cgroup kill record live there and a rebooted or replaced container takes its dmesg to the grave with it (Rung 6, Rung 8). Tune oom score adj deliberately for processes that must survive pressure, rather than discovering the killer's priorities during the outage.
Instrument container pressure, not just usage. Export the cgroup pressure signals, PSI (pressure stall information) for CPU, memory, and I/O, plus memory.events and cpu.stat throttle counts (Rung 8). Usage graphs tell you a container is near its limit; PSI and the throttle counters tell you it's actively stalling, which is the difference between "looks fine" and "silently throttled to death." CPU throttling makes a service slow, not dead, invisible unless you exported cpu.stat ahead of time.
Teach your app to read its own allowance. Runtimes that autosize thread pools and heaps off the host's CPU and RAM will over provision inside a container and get themselves OOM killed or throttled (Rung 8's heap/thread pool trap). Pin those sizes to the cgroup limit at deploy time, this is a config decision you make once, calmly, not a 3am discovery.
Give yourself an off CPU story too. Standard flame graphs are on CPU only (Rung 10). If your service's pain is latency (waiting on locks, I/O, or peers), decide before the incident how you'll see off CPU time, because a perf flame graph will show you an innocent looking near empty picture right when you most need the truth.
Write servers that leave politely. Implement the graceful shutdown sequence, stop accepting, drain in flight, release, exit, and handle SIGTERM now, in normal development, not as an incident fix (Rung 7). A server that ignores SIGTERM turns every deploy and every autoscale event into a burst of killed in flight requests, and in a container the PID 1 problem means default signal dispositions vanish and zombies accumulate unless you planned for an init shim.

The staff move is the same every time: the moment you wished you had a signal is the moment you learn to provision it before the next incident, so future you inherits a box that answers questions instead of one you have to interrogate blind.

See also.
debug.md, the debugging playbook that puts these tools in sequence.
concepts.md, the ten rung ladder every tool here maps back to.
Operating Systems, the theory beneath the applied box.
SRE & Reliability Engineering, where this instrument panel plugs into on call practice.
Profiling & Benchmarking, going deeper on perf, sampling, and flame graph reading.


Part 17. Dictionary.

Linux Production Internals: Dictionary.
Every term this guide uses, defined plainly, alphabetical. If a word shows up in concepts.md, tools.md, debug.md, or a lesson and you weren't sure exactly what it meant, it's here.

Each entry gives the plain meaning first. Where a term is the main subject of a rung, the entry links to that lesson, that's where the full story, the transcripts, and the pitfalls live. This file is the fast lookup, not the substitute for reading the rung.

A.

accept queue, the actual queue of TCP connections that have finished the handshake but haven't yet been picked up by the application's accept call. Its live depth is what shows as on a LISTEN line; a queue climbing toward the configured backlog means the app isn't calling accept fast enough. See L05, The Multiplexer.

Active / Inactive, the split (and memory.stat inside a cgroup) uses to age cache pages: Active pages the kernel currently believes are in real use, Inactive pages are aging candidates for reclaim first when memory gets tight. See L06, The Memory Realist.

anon (anonymous memory), memory backed by nothing on disk, a process's own heap and stack, as opposed to file backed (cache) memory. It shows up as the anon line in memory.stat and matters because it can't be reclaimed for free the way cache can; under pressure it either gets swapped or triggers an OOM kill. See L08, The Container Warden.

available, the column in free's output (and MemAvailable in ) that estimates how much memory a new allocation could actually get right now without triggering swap, accounting for reclaimable cache. It is the honest number in free's output, read it instead of free (the column). See L06, The Memory Realist.

B.

backlog (listen backlog), the size limit, set as an argument to listen, on how many completed but unaccepted TCP connections a listening socket will hold before the kernel starts refusing new ones. See L05, The Multiplexer.

blocking I/O, a syscall (a plain read, for instance) that parks the calling thread until the operation completes, doing nothing else in the meantime. The reason thread per connection architectures don't scale, see L05, The Multiplexer.

buff/cache, the free column combining page cache (file data cached in RAM) and buffers (block device metadata). Almost all of it is reclaimable on demand, it's the reason free (the column) looks low while available stays high. See L06, The Memory Realist.

buffers, the portion of holding block device metadata rather than file contents; small compared to page cache on most boxes.

C.

C10K, historical shorthand for the "ten thousand concurrent connections" wall that thread per connection servers hit in the late 1990s, because one OS thread per idle connection burns memory and scheduler overhead just to wait. The problem epoll style multiplexing exists to solve. See L05, The Multiplexer.

cgroup (control group), the kernel mechanism that meters and caps resource usage, CPU, memory, I/O, PIDs, for a group of processes. The "ration book" half of what makes a container a container (namespaces are the other half, the "locked door"). See L08, The Container Warden.

cgroup OOM kill, the scoped, per cgroup version of the host wide OOM killer: when a cgroup's processes exceed memory.max and reclaim can't free enough, the kernel SIGKILLs a process from inside that cgroup specifically. Always produces exit code 137. See L08, The Container Warden.

cgroups v2 / unified hierarchy, the current cgroups model: one single tree of directories under, with every active controller applying to whatever group a process belongs to in that one tree (as opposed to cgroups v1's separate tree per controller). See L08, The Container Warden.

cgroupfs, the pseudo filesystem implementation of cgroups v2; every cgroup setting and reading is a real file under you can cat and, with permission, write to directly.

CFS (Completely Fair Scheduler), the default Linux task scheduler. At every decision point it runs whichever runnable task has the lowest accumulated vruntime, which over time gives every task an equal share of CPU, weighted by nice value. See L03, The Load Decoder.

CLOSE WAIT, a TCP socket state meaning the remote side closed the connection and your application hasn't closed its end yet. A pile of these is almost always an application bug (a leaked socket), not a network problem. See tools.md.

cmdline, the file holding the exact, NUL separated argument list a process was launched with; pipe through to read it, since raw arguments run together with no visible gap. See L02, The Source Reader.

container, not a smaller virtual machine, a process (or process tree) confined by namespaces (isolation: it can't see the rest of the host) and cgroups (resource limiting: it can't exceed its ration of the host's real CPU/RAM/IO). See L08, The Container Warden.

context switch, the kernel swapping which task occupies a CPU core: saving one task's state, loading another's. Voluntary switches happen when a task yields itself (blocking on I/O or a lock); involuntary switches happen when the scheduler preempts a task that wanted to keep running. See L03, The Load Decoder.

controller (cgroup controller), a specific resource domain a cgroup can meter and cap: cpu, memory, io, and pids are the ones this guide covers. See L08, The Container Warden.

cpu.max, the cgroup file holding the CPU quota as two numbers, e.g. means half a core's worth of CPU time allowed per 100ms accounting window. See L08, The Container Warden.

cpu.pressure, the per cgroup PSI file for CPU, reporting some/full stall percentages the same way memory.pressure does. See L08, The Container Warden.

cpu.stat, the cgroup file recording CPU accounting counters: nr periods (accounting windows elapsed), nr throttled (windows where quota ran out), and throttled usec (cumulative time spent throttled). See L08, The Container Warden.

cwd, a symlink to a process's current working directory, readable straight from without asking the process itself. See L02, The Source Reader.

D.

D state (uninterruptible sleep), a process blocked inside a kernel operation, almost always I/O, that the kernel will not interrupt to deliver any signal, not even SIGKILL, until the underlying operation resolves. Counts toward Linux load average even though it consumes zero CPU. See L01, The Process Spotter and L07, The Graceful Operator.

daemon, a long running background process, typically detached from any controlling terminal, usually started at boot or on demand by a service manager.

default disposition, what happens to a signal if the receiving process has registered no handler for it: terminate, ignore, or stop, depending on the signal. For PID 1 specifically, the kernel relaxes this, an unhandled signal is treated as ignored rather than applying its normal default. See L07, The Graceful Operator.

dmesg / journal, the interface(s) for reading the kernel's own log ring buffer (dmesg) or the systemd managed system log (journalctl). Where OOM kills, cgroup OOM kills, and hardware errors get recorded with the kernel's own reasoning. See debug.md.

drain (in flight work), the step in graceful shutdown where requests or jobs already accepted before shutdown began are allowed to finish normally, rather than being cut off. See L07, The Graceful Operator.

E.

edge triggered (EPOLLET), an epoll notification mode where a readiness event fires exactly once, at the transition from not ready to ready. The consumer must fully drain the fd (read until EAGAIN) on that one notification, or it silently misses further data with no follow up alert. See L05, The Multiplexer.

EMFILE, the errno a process gets when it tries to open more file descriptors than its own soft RLIMIT NOFILE allows. "Too many open files," scoped to that one process, never a disk space problem despite the name. See L04, The Descriptor Accountant.

ENFILE, the rarer sibling of EMFILE: the system wide open file table is exhausted, not any one process's limit. See L04, The Descriptor Accountant.

environ, the file exposing a process's environment variables as they were at launch, NUL separated. Settles "what config did this process actually start with" without trusting a deploy script's claims. See L02, The Source Reader.

epoll, the Linux readiness notification API: register a set of file descriptors once, then repeatedly ask the kernel which of them are actually ready, getting back only the ready ones instead of scanning everything. What lets one thread hold thousands of connections. See L05, The Multiplexer.

epoll create1 / epoll ctl / epoll wait, the three syscalls that make up epoll: create an epoll instance, register/modify/remove interest in a specific fd, and block until at least one registered fd is ready. See L05, The Multiplexer.

event loop, the pattern of repeatedly calling epoll wait (directly or via a library like libuv) and running a callback for whatever comes back ready. Demystified, it's just "block on epoll wait, iterate the ready list, run callbacks, repeat." See L05, The Multiplexer.

exec, the syscall family that replaces the calling process's program in place, same PID, new code and memory, used right after fork to turn a cloned process into something different than its parent. See L01, The Process Spotter.

exit 137, the exit code: "died from signal 9," i.e. SIGKILL. Seen from a host OOM kill, a cgroup OOM kill, or an operator's own, the code alone doesn't say which, but it always means an uncatchable kill, not an application crash. See L06 and L08.

F.

fd (file descriptor), a small non negative integer, private to a process, that the kernel uses as a handle for anything open: a regular file, a socket, a pipe, a timer, an eventfd. The kernel doesn't distinguish between kinds when counting them against a limit. See L04, The Descriptor Accountant.

fd table (file descriptor table), the per process array mapping small integers to open file descriptions; every process has one, visible as. See L04, The Descriptor Accountant.

flame graph, a visualization of aggregated CPU sampling data where width represents time on CPU (not call order) and height represents call stack depth. Wide plateaus, regardless of depth, are where the CPU actually spends its time. See tools.md and the concepts ladder's Rung 10.

fork, the syscall that duplicates the calling process into a new, independent child process with a new PID; returns twice, the child's PID in the parent, in the child, which is how each side knows which one it is. See L01, The Process Spotter.

free, both the command  that reports memory usage, formatted from, and specifically its free column: RAM touched by nothing at all, not even cache, the number that panics people and is almost always the wrong one to act on. See L06, The Memory Realist.

G.

grace period, the window between a supervisor sending SIGTERM and unconditionally sending SIGKILL if the process hasn't exited, TimeoutStopSec in systemd, terminationGracePeriodSeconds in Kubernetes. See L07, The Graceful Operator.

graceful shutdown sequence, the four ordered steps a well behaved process runs on SIGTERM: stop accepting new work, drain in flight work, release resources, exit. See L07, The Graceful Operator.

H.

hard limit, the absolute ceiling a resource limit's soft limit may be raised to; raising the hard limit itself requires elevated privilege (CAP SYS RESOURCE or root). See L04, The Descriptor Accountant.

heisenbug, a timing dependent bug (a race, a tight loop) that changes behavior or disappears when observed with a tool that alters timing, like strace. Corner it with timing neutral instruments (sampling, counters) instead. See debug.md.

I.

init shim, a minimal PID 1 substitute (the class of tool tini represents) that forwards signals correctly to the real application and reaps its zombie children, restoring normal signal semantics inside a container where the app would otherwise run directly as PID 1. See L07, The Graceful Operator.

io.max, the cgroup file capping per device block I/O throughput and IOPS for a cgroup, keyed by device major:minor. See L08, The Container Warden.

iostat, the tool reporting per device I/O statistics: throughput, await, and utilization. Answers "is the disk busy, or actually saturated?" See tools.md.

iowait, the CPU state bucket in top's header meaning the CPU is idle specifically because the next work it would run is blocked waiting on I/O, not because there's genuinely nothing to do. See L03, The Load Decoder.

K.

kill, the command/syscall that sends a signal to a target PID. Despite the name, it does not inherently destroy anything: what happens depends entirely on which signal is sent and how (or whether) the target handles it. See L01, The Process Spotter.

L.

level triggered, the default epoll notification mode: epoll wait keeps reporting an fd as ready, every call, for as long as unread data remains on it. Forgiving, a partial read just gets you reminded next time. See L05, The Multiplexer.

libuv, the C library underneath Node.js implementing its event loop; wraps epoll on Linux for network I/O and maintains a separate thread pool for operations the OS can't do asynchronously (some filesystem calls, DNS). See L05, The Multiplexer.

limits, the file exposing the actually enforced soft and hard resource limits for a running process, right now, the ground truth over any config file's claim about what the limit should be. See L02 and L04.

LimitNOFILE=, the systemd unit file directive setting the fd limit for processes launched by that unit, independent of any interactive shell's ulimit. See L04, The Descriptor Accountant.

listen backlog, see backlog.

load average, an exponentially decayed moving average, over 1/5/15 minute windows, of the count of processes in state R (runnable) plus state D (uninterruptible sleep). A queue length metric with no upper bound, not a CPU percentage, always normalize by core count before reacting to it. See L03, The Load Decoder.

loadavg, the file holding the three load average numbers plus a runnable/total process count and the most recently created PID; the source uptime and top's header read from. See L02, The Source Reader.

lsof, "list open files," a tool that formats and searches open fd information across processes, including sockets, pipes, and deleted but still open files. See tools.md.

M.

major fault, a page fault that requires an actual disk read to resolve, because the data isn't anywhere in RAM, expensive, and a rising rate is an early sign of real memory pressure. See L06, The Memory Realist.

meminfo, the system wide memory statistics file that free formats and column aligns; read it directly when free is missing, ambiguous, or you need MemAvailable, or the swap fields specifically. See L02 and L06.

memory.current, the cgroup file reporting a cgroup's live memory usage in bytes, compared against memory.max. See L08, The Container Warden.

memory.events, the cgroup file recording threshold crossing counters, low, high, max, oom, oom kill, the record of whether and how many times this cgroup has actually been OOM killed. See L08, The Container Warden.

memory.max, the cgroup file holding the hard byte ceiling on a cgroup's combined memory usage; the source of / Kubernetes resources.limits.memory. See L08, The Container Warden.

memory.pressure, the per cgroup PSI file for memory, reporting some (at least one task stalled) and full (every task stalled) percentages over 10/60/300 second windows. See L08, The Container Warden.

memory.stat, the cgroup file breaking down what's actually occupying a cgroup's memory ration, anon (heap/stack, not reclaimable without swap) versus file (cache, reclaimable on demand), the key to telling harmless pressure from real pressure. See L08, The Container Warden.

minor fault, a page fault resolved cheaply, without disk I/O, because the needed data is already resident somewhere accessible (a copy on write page, an already cached page). See L06, The Memory Realist.

N.

namespace, the kernel mechanism providing a process its own isolated view of some resource, PIDs, network interfaces, mounts, hostname. The "locked door" half of what makes a container a container; distinct from and complementary to cgroups (the "ration book" half). See L08, The Container Warden.

nice value, a per process priority hint from 20 (highest priority) to +19 (lowest) that changes the rate a task's vruntime accrues under CFS, biasing how much CPU share it gets without ever hard starving it the way a strict priority scheduler would. See L03, The Load Decoder.

non blocking I/O, a syscall that returns immediately, either with data or with an indication that none is available yet, so the calling thread never parks waiting for it. See L05, The Multiplexer.

O.

OOM killer, the kernel mechanism that kills a process to reclaim memory when reclaim and swap can no longer satisfy demand. A deliberate last resort that exists specifically because overcommit exists, not a crash or a bug. See L06, The Memory Realist.

oom score / oom score adj, oom score is the kernel's live computed badness rating (roughly proportional to a process's share of memory) driving OOM victim selection; oom score adj ( 1000 to +1000) is the per process bias an operator can set in advance to protect or sacrifice a given process. See L06, The Memory Realist.

open file description, the kernel side object a file descriptor actually points to; tracks things like the current file offset and access mode. Multiple fds, in the same or different processes, can point at the same open file description (after fork, for example). See L04, The Descriptor Accountant.

orphan, a live, still running process whose original parent has exited; the kernel reparents it to an ancestor (traditionally PID 1) rather than letting it exist parentless. Not inherently a problem, the opposite of a zombie. See L01, The Process Spotter.

overcommit, the kernel's default policy of letting the sum of all virtual memory allocations exceed physical RAM plus swap, on the bet that most processes never touch every page they allocate. The reason the OOM killer has to exist. See L06, The Memory Realist.

P.

page cache, disk data the kernel keeps cached in RAM for reuse, on the theory that re reading from RAM beats re reading from disk. The bulk of in free's output; reclaimed first, cheaply, under memory pressure. See L06, The Memory Realist.

page fault, the CPU trap that fires when a process touches a virtual address with no physical page mapped to it yet; the mechanism that turns virtual memory into real, resident memory. Comes in minor (cheap) and major (expensive, needs disk I/O) flavors. See L06, The Memory Realist.

parent / PPid (Parent PID), the PID of the process that created a given process via fork; visible as the PPid field in or the PPID column in ps. See L01, The Process Spotter.

PID (Process ID), the small, non negative integer uniquely identifying a running process, reused once a process exits and enough time or PID space pressure has passed. See L01, The Process Spotter.

PID 1, the first process a kernel starts at boot (traditionally init, commonly systemd), or the first process inside a container's own PID namespace. Carries kernel level responsibilities most application code never expects: it reaps zombies and gets relaxed default signal dispositions. See L07, The Graceful Operator.

pids.max, the cgroup file capping the number of tasks (processes and threads) a cgroup may fork, containing a fork bomb or thread leak to one cgroup instead of exhausting the whole host's PID space. See L08, The Container Warden.

process, an independent, running instance of a program: a PID, a memory space, a file descriptor table, and a state, all tracked by the kernel. See L01, The Process Spotter.

process state, what a process is doing at a given instant, shown by ps as a single letter: R (running/runnable), S (interruptible sleep), D (uninterruptible sleep), or Z (zombie). See L01, The Process Spotter.

process tree, the hierarchy formed by every process's parent/child relationships, rooted at PID 1; pstree draws it directly. See L01, The Process Spotter., a pseudo filesystem, generated live by the kernel on each read (nothing sits on disk), exposing process and system state as files. The source every inspection tool, ps, top, lsof, free, ultimately reads from. See L02, The Source Reader.

PSI (Pressure Stall Information), some/full percentages of time tasks spent stalled waiting on a resource (CPU, memory, or I/O), exposed system wide under and per cgroup as cpu.pressure/memory.pressure/io.pressure. Answers "how much time is being lost to this resource," not just "how much of it is in use." See L08, The Container Warden., the classic command for a full, one time snapshot of every process on the system: user, PID, resource usage, state, and command. See L01, The Process Spotter.

R.

R state (running / runnable), a process either actively executing on a CPU right now, or sitting in a run queue waiting its turn; ps shows both as the same letter. See L01, The Process Spotter.

readiness vs completion, two different I/O notification models. Readiness (what epoll provides) tells you an fd can be read or written now, and you still perform the I/O yourself; completion tells you an I/O operation already finished and hands you the result. See L05, The Multiplexer.

reparenting, when a process's parent exits before it does, the kernel assigns it a new parent, an ancestor, often PID 1 or a nearer subreaper, rather than letting it exist without one. See L01, The Process Spotter.

RLIMIT NOFILE, the specific kernel resource limit governing how many file descriptors a process may have open at once, expressed as a soft/hard pair. See L04, The Descriptor Accountant.

RSS (Resident Set Size) / VmRSS, the physical RAM a process is actually using right now, as opposed to VmSize/VSZ (its much larger, mostly promises virtual address space). The number that matters when reasoning about real memory pressure. See L02, The Source Reader and L06, The Memory Realist.

run queue, the set of runnable tasks a given CPU core is choosing among; CFS maintains one per core and periodically load balances tasks across them. See L03, The Load Decoder.

S.

S state (interruptible sleep), a process blocked waiting for something, input, a timer, a lock, in a way that can be woken early by a signal. The state a well behaved idle server sits in almost all the time. See L01, The Process Spotter.

signal, an asynchronous, kernel delivered notification to a process: a number, not a payload, that can interrupt running code to invoke a handler (if one is registered). See L07, The Graceful Operator.

signal handler, application code registered to run instead of a signal's default disposition when a catchable signal arrives. See L07, The Graceful Operator.

SIGHUP, signal 1; historically "the controlling terminal hung up," but by convention many daemons (nginx, sshd) instead treat it as "reload configuration without restarting." Catchable. See L07, The Graceful Operator.

SIGINT, signal 2; what a terminal sends on Ctrl+C. A polite, catchable interrupt request, typically used to cancel foreground work cleanly.

SIGKILL, signal 9; unconditional, uncatchable termination. The kernel does not give the target process any opportunity to run cleanup code, no handler can be registered for it, on any platform. See L01 and L07.

SIGSTOP, signal 19; an unconditional, uncatchable pause (not termination), sharing SIGKILL's uncatchable design. See L07, The Graceful Operator.

SIGTERM, signal 15, the default signal plain kill sends. A catchable, ignorable request to terminate, the standard first move of any orchestrator or service manager closing a process down, and the signal a graceful shutdown handler listens for. See L01 and L07.

soft limit, the currently enforced ceiling on a resource (such as open fds); a process can raise its own soft limit up to the hard limit without special privilege. See L04, The Descriptor Accountant.

ss, the socket statistics tool: connection states, queue depths, and TCP internals read straight from the kernel. Answers "what is the network stack's state, connections, backlogs, retransmits, TIME WAIT piles?" See tools.md.

stack, a snapshot of a process's kernel space call stack (often root only); hints at exactly where inside the kernel a D state process is parked. See L02, The Source Reader.

status, the human readable per process summary file: state, memory (VmRSS/VmSize), thread count, and voluntary/involuntary context switch counts. The one file overview most investigations start from. See L02, The Source Reader.

strace, a tracer intercepting and logging every syscall a process makes, with arguments and return values. A last resort tool, its overhead can slow a process by an order of magnitude, and it can make timing dependent bugs (heisenbugs) disappear. See tools.md.

swap, disk space the kernel uses as overflow for RAM, writing out pages that haven't been touched recently to make room for pages that have. Accessing swapped out memory costs disk read latency instead of RAM read latency, orders of magnitude slower. See L06, The Memory Realist.

SYN RECV, a TCP socket state meaning a connection's handshake has started but hasn't completed; a pile of these can indicate the listen backlog is overflowing or a SYN flood is in progress. See tools.md.

T.

thread, a separate flow of execution within a process, sharing that process's memory and file descriptors but keeping its own instruction pointer and its own stack. See L01, The Process Spotter.

throttling, what happens to a cgroup that exhausts its CPU quota mid period: the process is descheduled until the next accounting period begins, with no error, no log line, and no kill, just slow. The CPU controller's only failure mode. See L08, The Container Warden.

TIME WAIT, a TCP socket state a connection sits in briefly after closing, to catch stray late packets. A large, sustained wall of them usually means short lived connection churn, a client not reusing connections. See tools.md.

top / htop, the live, refreshing process census tools; top's header row (load average plus the CPU state line) is the first thing to read in almost any "the box is slow" investigation. htop adds per core CPU bars. See tools.md.

U.

ulimit n, the shell built in for reading or setting the fd limit of the current shell and its children; resets to a distro default on every fresh login and is very often not the number a production daemon actually runs under. See L04, The Descriptor Accountant.

USE method, the utilization/saturation/errors sweep used to triage an unfamiliar performance problem systematically instead of guessing: is the resource busy, is work queuing up because of it, and is it producing errors. See tools.md and debug.md.

V.

virtual memory / VmSize / VSZ, the address space a process believes it has, mostly promises the kernel hasn't necessarily backed with physical RAM yet, not an indication of actual memory pressure by itself. Contrast with RSS/VmRSS, the physical RAM actually in use. See L06, The Memory Realist.

VmSwap, the field in showing how many kilobytes of a specific process's memory have actually been swapped out to disk; non zero here means pressure has crossed from "cache getting squeezed" into "this process's own memory is being swapped." See L06, The Memory Realist.

vm.swappiness, the kernel tunable (0, 100) controlling how eagerly the kernel prefers swapping out anonymous memory versus reclaiming page cache first when the two compete for eviction. See L06, The Memory Realist.

vruntime, a per task accounting value under CFS that increases as a task consumes CPU time; the scheduler always prefers to run whichever runnable task currently has the lowest vruntime. See L03, The Load Decoder.

W.

wait / waitpid, the syscall a parent process calls to collect a child's exit status; calling it removes the child's zombie entry from the process table. See L01, The Process Spotter.

wchan, the name of the kernel function a sleeping process is currently blocked inside, readable per process to see exactly where in the kernel a D state process is parked. See L03, The Load Decoder.

worker processes / worker connections, nginx configuration directives: how many independent worker processes run (each with its own event loop and epoll instance), and how many connections each one may hold open at once. See L05, The Multiplexer.

Z.

zombie process (Z state), a process that has already exited but whose exit status hasn't yet been collected via wait by its parent; it holds almost no resources, just an entry in the process table. A handful transiently is normal; a growing pile means the parent isn't reaping its children. The opposite of an orphan. See L01, The Process Spotter and L07, The Graceful Operator.

Back to concepts.md for the ten rung ladder these terms belong to, tools.md for the instrument panel that reads them, debug.md for the method that puts them in sequence, or rubric.md to self place.
