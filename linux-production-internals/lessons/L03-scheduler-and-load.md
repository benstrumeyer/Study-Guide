# The Scheduler and Load Average

> Load average is the checkout line, not the cashier's speed — and on Linux it counts people frozen mid-transaction too.

**Tier:** Rung 3 — The Load Decoder
**Lesson handle:** *Load average is the checkout line, not the cashier's speed — and on Linux it counts people frozen mid-transaction too.*

## Intuition

Picture a grocery store with four checkout lanes — that's your four-core box. The store manager doesn't post "the cashiers are working at 80% speed." They post a number that actually matters to a shopper deciding whether to walk in: **how many people are in line right now.** That's load average. It isn't a percentage, it isn't bounded at 100, and it has nothing to say about how fast any individual cashier is scanning items. A load average of 4.0 on a 4-core box means, on average, four "customers" — four things wanting to run — existed at once. If that number sits at 4.0, your four lanes are exactly full: no one's idle, no one's backed up. At 8.0 on the same box, you have twice as many people as lanes; half of them are standing in line doing nothing while a cashier works someone else's order.

Now the twist that trips up almost everyone who learned load average on another Unix and assumes Linux behaves the same way: Linux's line doesn't just count people who are *next in queue for the cashier*. It also counts people who are frozen mid-transaction — the customer whose card reader locked up, who is standing there unable to move forward *or* step aside, blocking nothing about the register but visibly still "in line" by any honest count. That's a process in **D state** — uninterruptible sleep, almost always waiting on I/O (disk, NFS, a device that isn't answering). Linux load average is defined as the number of processes that are either **runnable** (R — actively running or waiting their turn for a CPU) *or* **uninterruptible** (D — blocked on I/O and unwakeable by ordinary means). Both count as "in line," and load average makes no distinction between them in the raw number. This is the single fact that separates someone who can *read* `uptime` from someone who can only *recite* it: the number can be high because the CPUs are genuinely oversubscribed, or high because a disk somewhere fell over and a pile of processes are stuck waiting for blocks that aren't coming back — and those two situations call for completely different responses. One means "buy more compute or optimize the hot path." The other means "go stare at the storage layer, because your CPUs might be sitting there bored."

The three numbers you see — `load average: 8.12, 6.03, 2.41` — are not three independent snapshots. They're exponentially-weighted moving averages of that queue length, sampled continuously and decayed over three windows: 1 minute, 5 minutes, and 15 minutes. Read them like a car's dashboard, not like three separate speedometers: the 1-minute number is "right now," the 15-minute number is "the trend," and the *shape* across all three tells the story. Climbing (1min > 5min > 15min) means load is building. Falling (1min < 5min < 15min) means whatever spiked is subsiding. Flat and equal across all three means you're looking at a steady, sustained state — which itself is a fact worth knowing, because a permanently elevated load average with flat numbers means "this is normal for this box," not "something just broke."

## What's actually happening

### The CFS scheduler, qualitatively

Underneath every one of those numbers sits the kernel's task scheduler — on essentially every modern Linux system, the **Completely Fair Scheduler (CFS)**. You don't need the calculus to reason about production incidents, but you do need the mental model, because "why is my process not getting CPU time even though the box isn't at 100%" is a real question CFS answers.

CFS's organizing idea is **virtual runtime (vruntime)**: every runnable task accumulates a vruntime value that increases the longer it actually runs on a CPU. The scheduler's entire job, at every decision point, is embarrassingly simple to describe: *run whichever runnable task has the lowest vruntime.* That's it. A task that's been running a lot has a high vruntime and gets skipped in favor of a task that's been waiting and therefore has a low one. The tasks are kept in a red-black tree ordered by vruntime specifically so "find the lowest" is a cheap operation, but the mechanics of the tree aren't what you need — the fairness *policy* is: over any sufficiently long window, every runnable task gets an equal slice of CPU time, weighted by its priority.

That weighting is where **nice values** come in. Every process has a nice value from -20 (highest priority, "least nice" to everyone else) to +19 (lowest priority, "most nice," steps out of the way). Nice values don't grant a hard priority tier the way real-time scheduling does — they change the *rate* at which a task's vruntime accumulates. A process at nice -10 accrues vruntime more slowly for the same amount of real CPU time, so it keeps winning the "lowest vruntime" comparison and gets scheduled more often. A process at nice +10 accrues it faster and gets pushed to the back of the line more readily. The practical read: nice values bias *how much* of the fair share each task gets, without ever fully starving the low-priority task the way a strict priority scheduler would.

One more structural fact that matters for multi-core reasoning: CFS doesn't run one global queue for the whole box. Each CPU core has **its own run queue**, and the scheduler periodically load-balances tasks across cores to keep them roughly even. This is why you can have a load average that looks moderate on paper but a single core pegged at 100% while three sit idle — a single-threaded hot loop lives on one core's run queue, and no amount of "other cores are free" rebalances CPU-bound work that literally cannot be split, because it's one thread. `htop`'s per-core bars exist precisely to catch this the moment `top`'s aggregate number would hide it.

### Context switches: voluntary vs involuntary

Every time CFS swaps which task occupies a core, that's a **context switch** — the kernel saves one task's registers and state, loads another's, and hands the core over. These come in two flavors that tell opposite stories:

- **Voluntary** context switches happen when a task gives up the CPU on its own — it calls a blocking syscall (waiting on a socket, a lock, a disk read) and has nothing to do until that completes, so it steps aside politely.
- **Involuntary** context switches happen when the scheduler yanks a task off the CPU mid-run because its time slice expired or a higher-priority task became runnable — the task wanted to keep running and didn't get to.

A process with mostly voluntary switches is behaving like a well-mannered I/O-bound service: it does a little work, waits, does a little more. A process racking up *involuntary* switches is CPU-hungry and getting preempted constantly — a sign of real contention for cores, not a design choice. You saw exactly these two counters in Rung 2's look at `/proc/<pid>/status`:

```
$ cat /proc/4821/status | grep ctxt_switches
voluntary_ctxt_switches:     1042
nonvoluntary_ctxt_switches:     3
```

That nginx worker is voluntarily yielding constantly (waiting on sockets, as you'd expect from an event-driven server) and almost never getting forcibly preempted — a healthy signature. A process where those numbers flip — thousands of involuntary switches, few voluntary ones — is a CPU-bound task fighting for a scarce resource.

### Load average, decoded precisely

Now put the two pieces together. The load average sampler asks, at regular intervals: how many tasks are currently in state **R** (running or runnable — sitting in some core's CFS run queue waiting their turn) plus how many are in state **D** (uninterruptible sleep — blocked on I/O, most commonly disk, network filesystems, or certain device drivers, and *not interruptible by signals*, which is why D-state processes ignore even `Ctrl-C`). That sum, decayed across the 1/5/15 minute windows, is the number `uptime` prints.

This is the mechanical reason a Linux load average can be high while every CPU sits idle: if forty processes are all parked in D state waiting on a slow or hung disk, none of them are consuming CPU — `%id` can read 95% — and load average will still report 40-something, because D-state processes count toward the queue length regardless of whether a CPU is involved at all. This is *not* a bug or a quirk to work around; it's the defining feature that makes Linux load average a genuinely useful "how much is this box straining" number rather than a narrower "how busy is the CPU" number — provided you know to ask which kind of straining you're looking at.

**The universal first move: normalize by core count.** A load average of 8.0 means something completely different on a 2-core box (4x oversubscribed — you are in real trouble) than on a 32-core box (25% utilized — plenty of headroom). Always divide the number you see by `nproc`. Nothing about the raw number is interpretable without that division.

```
$ uptime
 14:32:07 up 41 days,  6:12,  2 users,  load average: 8.12, 6.03, 2.41
$ nproc
4
```

8.12 / 4 = 2.03 — this box, on a 4-core machine, currently has roughly twice as many things wanting to run as it has cores to run them on. That's genuinely loaded, and the fact that the 15-minute figure (2.41 / 4 ≈ 0.6) is much lower than the 1-minute figure tells you this is a recent, sharp spike — not a slow, sustained climb. Something changed in roughly the last few minutes.

### Reading `%us / %sy / %wa / %id`

`load average` tells you *how many* are queued. It never tells you *why*. The CPU-state breakdown in `top`'s header row is where "why" starts to answer itself, because it splits time spent on-CPU into buckets:

```
%Cpu(s): 72.3 us,  4.1 sy,  0.2 ni, 21.1 id,  2.1 wa,  0.0 hi,  0.2 si,  0.0 st
```

- **`us`** (user) — time spent running your application's own code. High `us` with a high load average means the CPU-bound story: your code, or code you called, is the bottleneck. The next tool is a profiler (Rung 10), not a disk check.
- **`sy`** (system) — time spent inside the kernel on behalf of processes: syscalls, context switching, memory management. A spike here often means a chatty syscall loop, a context-switch storm from too many small tasks fighting for cores, or a fork bomb.
- **`wa`** (iowait) — a CPU sitting idle specifically because the task it *would* run next is blocked waiting on I/O to complete. This is the number that, paired with a high load average and D-state processes, confirms "this box is I/O-bound, not CPU-bound" without a shadow of a doubt.
- **`id`** (idle) — genuinely nothing to do. High `id` alongside a high load average is the tell for "the queue is full of D-state waiters, not runnable work" — the checkout-line customers are frozen, not backed up behind a slow cashier.

Put the load average and the CPU-state line side by side and you can form a real hypothesis before touching anything sharper:

| Load average (normalized) | `%us` | `%wa` | `%id` | Hypothesis |
|---|---|---|---|---|
| High | High | Low | Low | CPU-bound — code or contention is the bottleneck |
| High | Low | High | Low/Mid | I/O-bound — disk or network storage can't keep up |
| High | Low | Low | High | D-state pileup unrelated to disk throughput (NFS hang, device wedge) or a burst that already passed |
| Normal | anything | anything | anything | Not currently overloaded — look elsewhere for the reported symptom |

## The workflow (copy this)

This is the exact sequence to run, in order, the moment someone says "the box feels slow" and you haven't yet decided what "slow" means:

```
$ uptime
 14:32:07 up 41 days,  6:12,  2 users,  load average: 8.12, 6.03, 2.41

$ nproc
4
# 8.12 / 4 ≈ 2.0 — meaningfully oversubscribed, and rising sharply (1min >> 15min)

$ top -bn1 | head -5
top - 14:32:11 up 41 days,  6:12,  2 users,  load average: 8.12, 6.03, 2.41
Tasks: 214 total,   3 running, 190 sleeping,   0 stopped,  12 zombie
%Cpu(s):  3.8 us,  1.2 sy,  0.0 ni, 12.5 id, 82.1 wa,  0.0 hi,  0.4 si,  0.0 st
MiB Mem :  16034.0 total,    412.3 free,   2108.7 used,  13513.0 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.  12046.3 avail Mem

# 82.1% wa, only 3.8% us — this is not a CPU problem. Confirms I/O-bound hypothesis.

$ ps -eo pid,ppid,stat,cmd | awk '$3 ~ /D/'
  4821     1 D    node server.js
  5102  4821 D    node server.js
  5104  4821 D    node server.js
# Three worker processes parked in uninterruptible sleep — these are the "customers frozen mid-transaction"

$ cat /proc/5102/stack 2>/dev/null || cat /proc/5102/wchan
xfs_ilock+0x... [or on some kernels, just a wchan symbol name]
# wchan/stack hints at where inside the kernel the D-state process is parked —
# here, waiting on a filesystem inode lock, consistent with a stuck disk

$ iostat -x 1 3
Device            r/s     w/s   rkB/s   wkB/s  await  %util
nvme0n1          12.00  340.00  480.0  8200.0  184.30  99.80
# await of 184ms and %util near 100% — the disk is genuinely saturated,
# not just busy. This confirms the load spike, doesn't just correlate with it.
```

The workflow's logic, spelled out: **`uptime` finds the queue, `nproc` scales it, `top`'s header decides CPU-bound vs I/O-bound vs idle-pileup, `ps` for D-state names the specific frozen processes, and `iostat` confirms or exonerates the disk as the actual cause.** Each step either narrows the hypothesis or kills it — you never run a step whose answer you can't predict in advance (the meta-rule from Rung 9, which this rung is training you toward).

```mermaid
flowchart TD
    A["uptime: normalize load average by nproc"] --> B{"Meaningfully above 1.0 per core?"}
    B -->|no| Z["Not currently overloaded<br/>look elsewhere for the symptom"]
    B -->|yes| C["top header: read us / sy / wa / id"]
    C --> D{"High wa, low us?"}
    D -->|yes| E["I/O-bound hypothesis"]
    D -->|no| F{"High us, low wa?"}
    F -->|yes| G["CPU-bound hypothesis<br/>go profile (Rung 10)"]
    F -->|no| H["High id despite high load<br/>queue is D-state, not runnable work"]
    E --> I["ps -eo pid,stat,cmd, filter state D"]
    H --> I
    I --> J["iostat -x: check await and percent util"]
    J --> K{"await rising, util near 100?"}
    K -->|yes| L["Disk saturation confirmed<br/>fix is I/O capacity or fewer/larger requests"]
    K -->|no| M["Disk exonerated<br/>check NFS mount, device driver, or lock contention"]
```

*Every arrow in this tree is a prediction you make before you type the next command — that's what separates the workflow from tool-hopping.*

## Produce the artifact

The artifact for this rung isn't a file you generate — it's a **written diagnosis**, because the whole point of Rung 3 is producing a defensible sentence, not a screenshot. Here's what a real one looks like, built from the transcript above:

> **Diagnosis:** Load average of 8.12/6.03/2.41 on a 4-core box (normalized ≈2.0, sharply rising over the last minute vs. the 15-minute baseline). `top`'s header shows 82.1% `wa` against only 3.8% `us` — CPU is almost entirely idle-waiting, not computing. Three `node server.js` workers (PIDs 4821, 5102, 5104) are in D state, parked on a filesystem inode lock per `/proc/<pid>/wchan`. `iostat -x` confirms the underlying disk (`nvme0n1`) at 99.8% utilization with 184ms average wait — genuine saturation, not a false alarm from a merely-busy-but-fast device. **Conclusion: this is an I/O-bound incident, not a CPU or application-logic problem.** No amount of Node code optimization will move this number. The fix is disk capacity, request batching, or finding what's driving 8.2MB/s of writes against a device that can't currently keep up with it — not touching the application.

That paragraph is the deliverable. It has four load-bearing pieces every real diagnosis needs: the *normalized* number (not the raw one), the *category* the CPU-state line put you in, the *named processes* actually stuck, and *independent confirmation* from a second tool (`iostat`) rather than resting on inference alone. Skip any one of those four and you have a guess dressed up as a diagnosis.

## Pitfalls

- **Reading the raw load average without dividing by core count.** "Load average is 8, that's really high!" means nothing on its own — on a 32-core box it's a rounding error. Always normalize first; it's the single most common way people over- or under-react to this number.
- **Treating load average as a CPU percentage.** It has no ceiling at 100 and no ceiling at all — it's a count, not a fraction. A load average of 40 on a 4-core box is a real, sane number during a bad incident; it isn't a display bug.
- **Assuming high load always means "buy more CPU."** On Linux specifically, a high load average with high `%id` and processes stuck in D state means the opposite: the CPUs are bored, and the bottleneck is a disk, an NFS mount, or a device — throwing more cores at that changes nothing.
- **Forgetting that D-state processes ignore `kill -9`.** A process blocked in an uninterruptible kernel wait can't respond to *any* signal, including SIGKILL, until the underlying I/O either completes or times out (this comes back with teeth in Rung 7). Trying to kill your way out of a D-state pileup is a wasted step — you have to fix or wait out the underlying I/O stall.
- **Confusing nice value with a hard priority guarantee.** A nice +19 process still gets *some* CPU time under CFS — it isn't starved to zero the way it would be under a strict priority scheduler. If you need a task to categorically never compete with others, nice value isn't the right knob; that's a different scheduling class entirely.
- **Reading only the 1-minute number.** A 1-minute spike with a low 15-minute average is a passing burst; the same 1-minute number with an equally high 15-minute average is a sustained, structural problem. The shape across all three windows is the actual signal — a single number from `uptime` in isolation tells you less than half the story.
- **Mistaking "one core pegged, others idle" for "the box has capacity."** Aggregate load average and aggregate `%us` can look moderate while a single-threaded hot loop maxes out one CFS run queue. Per-core visibility (`htop`'s per-core bars, or `mpstat -P ALL`) catches what the aggregate number hides.
- **Chasing `%sy` spikes as if they were application bugs without checking for a switching storm.** High system time can mean your code is making a syscall in a tight loop, but it can also mean something external — a fork bomb, a container with an absurdly low CPU quota causing throttling-induced thrashing (Rung 8) — is forcing pathological amounts of context switching that has nothing to do with the process you're staring at.

## Terms used

- **CFS (Completely Fair Scheduler)** — the default Linux task scheduler; picks the runnable task with the lowest vruntime to run next, aiming for equal CPU share over time, weighted by nice value.
- **vruntime** — a per-task accounting value that increases as a task consumes CPU time; CFS always prefers to run the task with the lowest vruntime among those runnable.
- **nice value** — a per-process priority hint from -20 (highest) to +19 (lowest) that changes the rate a task's vruntime accrues, biasing how much CPU share it gets without hard-starving it.
- **run queue** — the set of runnable tasks a given CPU core is choosing among; CFS maintains one per core and load-balances across them.
- **context switch** — the kernel swapping which task occupies a CPU core; **voluntary** when the task yields itself (blocking on I/O, a lock), **involuntary** when the scheduler preempts it mid-run.
- **process state R** — runnable: either currently executing on a CPU or waiting in a run queue for its turn.
- **process state D** — uninterruptible sleep: blocked on I/O (commonly disk or network filesystem) and unable to respond to signals, including SIGKILL, until the wait resolves.
- **load average** — an exponentially-decayed moving average, over 1/5/15-minute windows, of the count of processes in state R plus state D; a queue-length metric, not a CPU-percentage metric.
- **`%us` / `%sy` / `%wa` / `%id`** — the CPU-state breakdown in `top`'s header: user-space execution time, kernel/system time, time idle-waiting on I/O, and genuinely idle time, respectively.
- **iowait** — CPU time counted as idle specifically because the next runnable work is blocked on I/O rather than because there's truly nothing to do.
- **`await`** (from `iostat`) — the average time an I/O request spends waiting to be serviced by a device; the number that separates "disk is busy" from "disk is saturated."
- **`wchan`** — the kernel function name a sleeping process is currently blocked inside, readable per-process to see *where* in the kernel a D-state process is parked.

## Going deeper

- [../concepts.md](../concepts.md) — the full ten-rung ladder this lesson belongs to; Rung 2 (`/proc as an API`) is the prerequisite for reading `/proc/<pid>/status`'s context-switch counters directly, and Rung 9 (`The 3am Tool Belt`) turns this rung's workflow into the broader USE-method sweep across every subsystem, not just CPU and I/O.
- [../rubric.md](../rubric.md) — self-check against the Level 3 descriptors before moving to Rung 4.
- [../tools.md](../tools.md) — the `top`/`htop` and `iostat` entries there go deeper on power moves (sorting by hypothesis, correlating `await` with app-level p99 latency) than this lesson has room for.
- [../../operating-systems/_index.md](../../operating-systems/_index.md) — the theory-side guide for anyone who wants the actual scheduling algorithms and complexity guarantees behind CFS, rather than the applied "what do I do at 3am" version taught here.
