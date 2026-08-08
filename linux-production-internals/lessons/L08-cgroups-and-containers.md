# cgroups v2 and How Containers Limit Resources

> A container isn't a smaller computer — it's the same computer with your process on a strict allowance, and the kernel is the accountant.

**Tier:** Rung 8 — The Container Warden
**Lesson handle:** *A container isn't a smaller computer — it's the same computer with your process on a strict allowance, and the kernel is the accountant.*

---

## Intuition

Picture a big shared house — one furnace, one electrical panel, one water main — that a landlord has divided into rooms and rented out separately. Each tenant gets a locked door (so they can't wander into someone else's room and rifle through their things) and a ration book from the building super: this many kilowatt-hours a month, this much hot water, this many amps before the breaker for your room trips. The house didn't get smaller when the landlord did this. The furnace is exactly as big as it ever was. What changed is that now there's a meter on your door and a set of rules for what happens when you exceed your ration.

Two completely different mechanisms are doing work in that picture, and conflating them is the single most common category error people make about containers. The locked door — the thing that stops you from *seeing* your neighbor's room, their name on the mailbox, their portion of the plumbing — is **isolation**. It's implemented by Linux **namespaces**: your process gets its own view of the process table, its own network interfaces, its own mount table, its own hostname. It *looks* like you have the house to yourself. But isolation alone doesn't stop you from running every appliance in your room at once and browning out the whole building. The ration book and the meter — the thing that actually caps how much furnace, how much amperage, how much water you're allowed to draw — is **resource limiting**, implemented by **cgroups** (control groups). A container, on Linux, is the combination of both: namespaces so it can't *see* the rest of the house, cgroups so it can't *take more than its ration* from the house. Docker, Kubernetes, containerd — none of them invented a new kind of virtual machine. They're all wiring together kernel features that were already there, and handing you a friendlier command line for it.

This rung is specifically about the ration book, not the locked door — about what happens when your process tries to draw more furnace than the meter allows. And the landlord here is not a forgiving one. Exceed your memory ration and the kernel doesn't ask nicely — it first tries to reclaim what it can (empty the fridge of things you weren't using), and if that's not enough, it walks into your room and evicts a tenant, on purpose, with a note left behind explaining exactly why. Exceed your CPU ration and nothing dies at all — the breaker doesn't trip, it just... slows you down, silently, every period, forever, until someone raises the ration or the workload shrinks. Two completely different failure modes, from two different controllers, and half of every "the container is acting weird" incident in production is someone confusing which one they're looking at. This rung is about reading the meter directly instead of guessing.

## What's actually happening

### cgroups v2: one tree, not a pile of separate hierarchies

The version of cgroups you'll find on any modern Linux distribution is **cgroups v2** — the "unified hierarchy." Earlier cgroups (v1) let each resource controller (cpu, memory, and so on) maintain its *own* independent tree, which meant a process could sit in a different group for CPU accounting than it sat in for memory accounting — powerful, but a genuine mess to reason about and administer. cgroups v2 collapsed that into a single tree: one hierarchy of directories under `/sys/fs/cgroup`, and every controller that's active applies to whatever group a process belongs to in *that* tree. A process belongs to exactly one cgroup at a time, full stop — no split-brain between "my memory cgroup" and "my CPU cgroup."

The tree is a real directory hierarchy, and cgroups v2 is literally implemented as a filesystem (`cgroupfs`) — every "setting" is a file you can read with `cat` and, with the right permissions, write to directly:

```
$ ls /sys/fs/cgroup/mygroup/
cgroup.controllers   cgroup.procs      cpu.max      cpu.stat
memory.current        memory.events    memory.max   memory.stat
io.max                io.stat          pids.current pids.max
cpu.pressure           memory.pressure  io.pressure
```

Two files are worth knowing before any of the controller-specific ones: `cgroup.controllers` lists which controllers are *available* to enable at this level of the tree, and `cgroup.procs` lists the actual PIDs currently living in this cgroup — the ground truth for "who is this ration book covering right now."

```
$ cat /sys/fs/cgroup/mygroup/cgroup.controllers
cpu io memory pids
$ cat /sys/fs/cgroup/mygroup/cgroup.procs
4821
4823
```

Two PIDs, one cgroup, one shared ration — every controller listed applies to the combined usage of both.

### Finding your own cgroup from inside a container

A process doesn't have to guess which cgroup it's in — the kernel tells it directly, in `/proc/<pid>/cgroup`. Under the unified v2 hierarchy this is a single line, prefixed `0::`:

```
$ cat /proc/self/cgroup
0::/system.slice/docker-3fa1c9e2b8d4.scope
```

That path — `/system.slice/docker-3fa1c9e2b8d4.scope` — is a real subdirectory under `/sys/fs/cgroup`, and every controller file for this specific container lives at `/sys/fs/cgroup/system.slice/docker-3fa1c9e2b8d4.scope/memory.max`, `.../cpu.max`, and so on. (The exact prefix depends on how the container runtime wired itself into `systemd` versus managing cgroups directly — you may instead see something under `/sys/fs/cgroup/docker/<id>/` or, on Kubernetes, a path under `kubepods.slice`. The mechanism is identical either way; only the parking spot in the tree differs.) The rest of this lesson uses `mygroup` as a stand-in for whatever that real path resolves to on your box — substitute it and every command below is real, not illustrative.

### The `memory` controller: `memory.max`, reclaim, and the cgroup OOM kill

`memory.max` is the hard ceiling — the number of bytes this cgroup's combined processes may occupy before the kernel intervenes:

```
$ cat /sys/fs/cgroup/mygroup/memory.max
536870912
$ cat /sys/fs/cgroup/mygroup/memory.current
498073600
```

536870912 bytes is 512MB — a familiar Docker `-m 512m` or a Kubernetes `resources.limits.memory: 512Mi` landing in exactly this file. `memory.current` is the live reading: 498073600 bytes, about 475MB, comfortably under the ceiling right now but climbing toward it.

Rung 6 already taught you that Linux prefers to fill spare RAM with page cache rather than leave it idle, and that reclaiming clean cache pages is cheap and instant. Exactly the same logic applies *inside* a cgroup, scoped to just this group's ration — when `memory.current` approaches `memory.max`, the kernel first tries to reclaim what it can from *this cgroup's own* page cache before doing anything drastic. `memory.stat` breaks down what's actually occupying the ration, and it's the file you read to tell "mostly reclaimable cache" from "mostly the process's own working set":

```
$ cat /sys/fs/cgroup/mygroup/memory.stat | head -10
anon            412073984
file             71303168
kernel_stack        524288
slab              8912896
sock                 16384
pgfault             184213
pgmajfault             842
workingset_refault      0
inactive_file      9437184
active_file        61865984
```

`anon` — anonymous memory, the process's own heap and stack, not backed by a file and therefore *not* reclaimable without swap — is the dominant number here at ~393MB. `file` is page-cache-backed and reclaimable on demand. A cgroup mostly full of `file` has slack the kernel can squeeze; a cgroup mostly full of `anon`, like this one, has nowhere to go but up against the wall.

If reclaim can't free enough, the kernel does not let the group exceed its ration and does not silently degrade — it picks a victim *from inside that cgroup* and kills it. This is the **cgroup OOM kill**, and it's a scoped version of exactly the mechanism Rung 6 covered for the whole host, except the blast radius is one cgroup instead of the entire box. The event gets recorded right where you'd check it:

```
$ cat /sys/fs/cgroup/mygroup/memory.events
low 0
high 12
max 3
oom 1
oom_kill 1
```

Each counter here is a threshold crossing, not a mood: `low` and `high` are soft watermarks that trigger increasingly aggressive reclaim without killing anyone (`high` at 12 means this cgroup got throttled into direct reclaim a dozen times — a warning sign of sustained pressure even with zero kills). `max` counts how many times an allocation actually hit `memory.max` and had to be satisfied by the OOM path. `oom` counts OOM *invocations* in this cgroup, and `oom_kill` counts actual kills — here, one. That `oom_kill: 1` is the smoking gun the exit code alone never tells you.

And the exit code you'll actually see from `docker inspect`, `kubectl describe pod`, or a plain shell `$?` is **137** — always 137, every time, for this failure mode:

```
$ docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}}' my-container
137 true
```

137 is not a mysterious application crash code. It's `128 + 9` — 128 signaling "died from a signal" plus signal number 9, `SIGKILL`, the same uncatchable signal from Rung 7's ladder, just delivered by the cgroup OOM path instead of an operator's `kill -9`. Any time you see exit 137, the question isn't "what bug crashed my app" — it's "who hit the ration and who got picked."

### The `cpu` controller: `cpu.max`, quota, and throttling — the other failure mode entirely

`cpu.max` is where the CPU ration lives, and its format is two numbers, not one:

```
$ cat /sys/fs/cgroup/mygroup/cpu.max
50000 100000
```

Read it as *quota microseconds per period microseconds*. The second number, 100000, is the period — 100ms, the accounting window the kernel resets every cycle. The first number, 50000, is the quota — how many CPU-microseconds this cgroup's processes are allowed to *consume, summed across all cores*, within each period. 50000 of 100000 is exactly half a core's worth of CPU time per period — a `--cpus 0.5` in Docker or a Kubernetes `resources.limits.cpu: 500m` lands here. Note that this is a *time budget*, not a core count: a cgroup can burn its whole 50ms quota in the first 10ms of the period by running flat-out across two cores for 25ms each, and then it's out of budget for the remaining 90ms of that window, no matter how idle the rest of the machine is.

That "out of budget" state is **throttling**, and it is the CPU controller's entire failure mode — there is no CPU-side OOM kill. Nothing dies. The process simply gets scheduled off the CPU for the remainder of every period once it exhausts quota, and put back on at the start of the next one. From inside the process this looks exactly like the machine got slower, with no error, no log line, no exit code — which is precisely why it's so often misdiagnosed as "the code got slow" instead of "the ration ran out." `cpu.stat` is where the truth actually lives:

```
$ cat /sys/fs/cgroup/mygroup/cpu.stat
usage_usec 84213902
user_usec  71044821
system_usec 13169081
nr_periods 40122
nr_throttled 6841
throttled_usec 218430000
```

`nr_periods` is how many 100ms accounting windows have elapsed since the cgroup started — 40122 here. `nr_throttled` is how many of those periods this cgroup actually ran out of quota and got cut off early — 6841, or about 17% of all periods. `throttled_usec` is the cumulative time spent sitting throttled, off-CPU, waiting for the next period to start — 218430000 microseconds, over 3.5 minutes of wall-clock time this process spent artificially stalled, not because it had nothing to do but because it had used up its allowance. A service throttled 17% of periods is not "occasionally a little slow" — it is *routinely* being paused mid-request, and no amount of profiling the application code will explain that latency, because the code isn't the bottleneck; the ration is.

### The `pids` and `io` controllers, briefly

Two more controllers round out the panel, each guarding a different resource with the same shape — a `.max` ceiling and a `.current` (or `.stat`) reading.

`pids.max` caps the number of tasks (processes and threads) a cgroup may fork, which exists specifically to contain a fork bomb or a runaway thread leak to *one* container instead of exhausting the host's entire PID space and taking every other tenant down with it:

```
$ cat /sys/fs/cgroup/mygroup/pids.max
512
$ cat /sys/fs/cgroup/mygroup/pids.current
187
```

`io.max` rations block-device throughput and IOPS per device, in a similar two-number style keyed by device major:minor:

```
$ cat /sys/fs/cgroup/mygroup/io.max
259:0 rbps=52428800 wbps=52428800 riops=max wiops=max
```

That reads as a 50MB/s read and write throughput cap on device `259:0`, with IOPS left unlimited — the disk-side equivalent of `cpu.max`'s throttling story, and diagnosed the same way: check the controller file before blaming the application for slow disk access inside a container.

### PSI: pressure, not just usage

Every controller file above answers "how much are you using against your ceiling" — a usage question. **PSI** (Pressure Stall Information) answers a different and often more urgent question: "how much time is actually being *lost* waiting because of this resource, right now." A cgroup can be sitting comfortably under `memory.max` in raw bytes and still be in genuine pain if reclaim is constantly kicking in and stalling every allocation — usage alone won't show you that; PSI will. It's exposed both system-wide, in `/proc/pressure/`, and per-cgroup, right alongside the controller files you've already been reading:

```
$ cat /sys/fs/cgroup/mygroup/memory.pressure
some avg10=2.31 avg60=1.84 avg300=0.92 total=194821038
full avg10=0.15 avg60=0.09 avg300=0.04 total=8213044
```

Two lines, two different claims. `some` means *at least one* task in this cgroup was stalled waiting on memory during that window — a partial hit, other tasks kept making progress. `full` means *every* runnable task in the cgroup was stalled simultaneously — nothing at all was making forward progress, the worst case. The `avg10/avg60/avg300` numbers are rolling percentages of wall-clock time spent in that stall state over the last 10, 60, and 300 seconds; `total` is a lifetime microsecond counter. An `avg10` of `2.31` under `some` means roughly 2.3% of the last ten seconds had at least one task in this cgroup blocked on memory — worth watching, not yet an emergency. If `full`'s `avg10` started climbing instead, that's the difference between "one thread is having a rough time" and "this whole container has stopped functioning," and it's visible in PSI well before it shows up as a symptom anywhere else — usage graphs tell you a container is *near* its limit; PSI tells you it's *actively stalling because of it*.

### Why a container is not a smaller computer

Put the controller files together and the mental model should now be concrete instead of metaphorical: a container's "4GB of RAM" or "2 CPUs" is not a smaller machine assembled just for it — it's the *same host*, with a directory of accounting files enforcing a ceiling on one process group's slice of it. The kernel underneath is completely unaware that the concept "container" exists at all; it only knows cgroups, namespaces, and the processes living in them. Nothing about the hardware changed. `/proc/cpuinfo` inside a container still lists every core the physical host has, because `/proc/cpuinfo` is a namespace-independent, host-wide view — cgroups don't hide it, they only meter what you're allowed to *do* with what it shows you. That gap between "what the container can see" and "what the container is actually rationed" is where the next failure mode lives.

### The runtime misreading trap: heap and thread-pool sizing gone wrong

Language runtimes that auto-tune themselves — sizing a thread pool, a garbage-collector heap target, a worker count — need *some* number to size against, and the number that's easiest to read is the host's raw CPU count and RAM total, not the cgroup ration. Historically, and still today in older runtime versions or misconfigured newer ones, that's exactly what happens: a runtime calls the standard interfaces for "how many CPUs do I have" or reads `/proc/meminfo`'s `MemTotal`, gets the *host's* full 32 cores and 128GB, and confidently sizes itself for a machine it was never actually given.

The consequence is directly downstream of everything above in this lesson. A garbage-collected runtime that targets a heap percentage of *host* RAM inside a cgroup capped at 512MB by `memory.max` will happily grow its heap toward a target the cgroup can never actually satisfy — it isn't being reckless, it's using an honestly wrong input, and the result is the cgroup OOM kill from earlier in this lesson, self-inflicted by a runtime that never checked its own ration before setting its ambitions. A thread pool sized off the host's 32 logical cores, running inside a cgroup throttled to `cpu.max` of `50000 100000` (half a core), will spin up dozens of threads that all *contend* for that same half-core of quota — more threads competing for a fixed ration doesn't get more work done, it just means more context-switch overhead and worse throttling, because the CPU quota didn't grow to match the thread count; the runtime just made a resource collision worse by assuming abundance that wasn't there.

Many modern runtime versions have gotten more cgroup-aware over time — reading `cpu.max` and `memory.max` directly rather than trusting host-wide interfaces — but "many" is not "all," and "newer version" is not "the version actually running in your base image." The staff-level habit this rung asks for is not memorizing which runtime version fixed this on which date; it's never assuming the fix is in place. Check what your specific runtime actually saw at startup — many log their detected CPU count and heap target on boot — against what `cpu.max` and `memory.max` actually say, and pin the sizing explicitly at deploy time if there's any doubt. That's a calm, once-per-deploy decision instead of a 3am discovery made while a container is mid-OOM-kill.

### The two failure modes, side by side

```mermaid
flowchart TD
    A["Process allocates memory<br/>inside cgroup"] --> B{"memory.current under<br/>memory.max?"}
    B -->|yes| A
    B -->|no| C["Kernel reclaims this cgroup's<br/>reclaimable page cache first"]
    C --> D{"Reclaim freed enough?"}
    D -->|yes| A
    D -->|no| E["Cgroup OOM kill<br/>SIGKILL a process in this group"]
    E --> F["Exit 137 recorded<br/>memory.events: oom_kill +1"]
```

*Memory pressure escalates through stages — cheap reclaim first, the kill only as a last resort — but once it kills, the process is simply gone, exit 137, no graceful path back.*

```mermaid
flowchart TD
    G["Process runs on CPU<br/>inside cgroup"] --> H{"Quota remaining<br/>in this 100ms period?"}
    H -->|yes| G
    H -->|no, quota exhausted| I["Throttled: descheduled<br/>until next period starts"]
    I --> J["cpu.stat: nr_throttled +1<br/>throttled_usec accumulates"]
    J --> K["Next period begins,<br/>quota resets"]
    K --> G
```

*CPU pressure never kills anything — it just repeatedly pauses the process for the rest of every period it overspends, which reads as latency, not failure, and is invisible unless you check `cpu.stat`.*

Put those two diagrams next to each other and the whole rung is legible at a glance: one controller's failure mode is sudden and terminal (a kill, an exit code, a log entry); the other's is silent and recurring (a stall, no error, no code — just slow). The symptom pair — "container got OOMKilled" versus "container is alive but slow" — maps directly onto which of these two diagrams you're actually inside, and `memory.events` versus `cpu.stat` is how you tell them apart instead of guessing from the outside.

## The workflow (copy this)

This is the sequence for "the container is misbehaving" — a staff-level operator runs it top to bottom, and each step either confirms or rules out a specific controller before moving to the next.

**1. Confirm you're diagnosing the right symptom category first: dead, or alive-but-slow?**

```
$ docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Status}}' my-container
137 true exited
```

`OOMKilled: true` with exit 137 sends you straight to the memory controller (step 3). A container that's still running but reporting high latency sends you to the CPU controller (step 4) instead. Don't run both investigations blind — the exit state already told you which half of this rung applies.

**2. Locate the cgroup for this container.**

```
$ cat /proc/<pid>/cgroup
0::/system.slice/docker-3fa1c9e2b8d4.scope
```

Every command below substitutes that path for `mygroup`.

**3. If OOMKilled: confirm at the cgroup, not just the exit code.**

```
$ cat /sys/fs/cgroup/mygroup/memory.events
low 4
high 31
max 9
oom 1
oom_kill 1
$ cat /sys/fs/cgroup/mygroup/memory.max
536870912
```

`oom_kill: 1` against a `memory.max` of 512MB confirms the container hit its own ration, not the host's. If the host itself is also under memory pressure (Rung 6's territory), check `dmesg` too — a host-level OOM can also claim a containerized process, and the fix in that case is host capacity, not the container's own limit.

**4. If alive-but-slow: check `cpu.stat` before touching application code.**

```
$ cat /sys/fs/cgroup/mygroup/cpu.stat
usage_usec 191840221
nr_periods 88104
nr_throttled 39822
throttled_usec 2841902000
```

`nr_throttled` at roughly 45% of `nr_periods` here is a container spending nearly half its accounting windows out of quota. That number alone reframes the entire investigation: this is not a profiling problem, it's a provisioning problem, and no flame graph (Rung 10) will show a hot function, because the CPU quota, not the code, is the bottleneck.

**5. Check PSI to see if the pressure is still building or has already stabilized.**

```
$ cat /sys/fs/cgroup/mygroup/memory.pressure
some avg10=0.00 avg60=0.02 avg300=0.11 total=942018
$ cat /sys/fs/cgroup/mygroup/cpu.pressure
some avg10=41.20 avg60=38.90 avg300=35.40 total=812093442
```

Falling `avg10` relative to `avg300` on the relevant controller means the pressure episode is easing; rising `avg10` means it's actively getting worse right now, not a historical blip you're reading after the fact.

**6. Rule out the runtime-misreading trap before concluding the ration itself is wrong.**

Check what the runtime detected at startup (many log a CPU count or heap target on boot) against what `cpu.max`/`memory.max` actually allow. A thread pool or heap sized for the host, not the cgroup, can manufacture throttling or OOM pressure that a *correctly* sized runtime under the same ration would never have produced. Fix the sizing before concluding you need a bigger ration.

**7. Decide: raise the limit, fix the runtime's sizing assumption, or fix the workload — and say which.** A `memory.max` that's genuinely too small for a correctly-sized workload needs raising. A `cpu.max` throttling a workload that's correctly sized but simply has more work than half a core can do needs either more quota or fewer, larger batches of work. A runtime that autosized off the host needs pinning, not a bigger ration to paper over the mis-sizing. Naming which of the three you're in is the actual deliverable of this workflow.

## Produce the artifact

The artifact for this rung is a short triage note filled out from the real controller files, not a paragraph of prose about them — the discipline is reading the ration book directly instead of inferring from symptoms alone.

```
CONTAINER RESOURCE TRIAGE — <container/cgroup path> — <timestamp>

Symptom:                    OOMKilled (exit 137) / alive-but-slow / both
Cgroup path:                <from /proc/<pid>/cgroup>

MEMORY
  memory.max:                ___ bytes
  memory.current at capture:  ___ bytes
  memory.events oom_kill:     ___  (0 = no cgroup OOM kill has occurred)
  memory.pressure full avg10: ___%

CPU
  cpu.max (quota period):     ___ ___
  cpu.stat nr_periods:        ___
  cpu.stat nr_throttled:      ___  (___% of periods)
  cpu.pressure some avg10:    ___%

RUNTIME SIZING CHECK
  Runtime's self-reported CPU count / heap target at boot: ___
  Matches cgroup's actual cpu.max / memory.max?             yes / no

Verdict: comfortable (no action) /
         approaching ceiling (watch memory.events / cpu.stat trend) /
         confirmed OOM kill — raise memory.max or fix workload's RSS growth /
         confirmed throttling — raise cpu.max or reduce/batch the work /
         runtime mis-sized for its own cgroup — pin sizing, re-test before touching limits
```

Fill that from a real container under investigation, or from the transcripts above while practicing, and you've produced the artifact: proof you distinguished the two failure modes at the exit code, confirmed the correct controller's own accounting file rather than guessing from CPU graphs or logs, checked pressure trend rather than a single snapshot, and ruled out the runtime-sizing trap before asking anyone to change the actual limit.

## Pitfalls

**Treating exit 137 as an application bug.** It is a signal number, not a stack trace. The application didn't throw an exception or hit a code path that crashed it — it was killed from outside, uncatchably, by the cgroup OOM path. Time spent reading application logs for a root cause of a 137 is time not spent reading `memory.events`, where the actual answer already lives.

**Diagnosing throttling as a code regression.** A service that got slower after a deploy is not automatically a code problem. Check `cpu.stat`'s `nr_throttled` before profiling — if the throttle count jumped, the fix is quota or workload shape, and profiling the unchanged application code will burn hours finding nothing, because there's nothing to find there.

**Reading `memory.current` alone and skipping `memory.stat`.** Current usage near the ceiling looks identical whether it's mostly reclaimable page cache (no real danger) or mostly anonymous memory (genuine pressure with nowhere to go). `memory.stat`'s `anon` versus `file` split is what tells those two very different situations apart — `memory.current` by itself cannot.

**Assuming `/proc/cpuinfo` or `nproc` inside a container reflects the cgroup's actual CPU allowance.** These are host-wide, namespace-independent views — they will report every core the physical machine has, regardless of what `cpu.max` actually rations. Any code, config, or runtime flag that sizes itself off these interfaces is sizing itself off the wrong number, and the container's own limit files are the only honest source.

**Confusing cgroups v1's split hierarchy with v2's unified one.** Older documentation, older base images, and some legacy tooling still assume separate per-controller trees under paths like `/sys/fs/cgroup/memory/` and `/sys/fs/cgroup/cpu/`. On a v2 host those paths won't exist the same way — everything lives under one unified tree per cgroup. Confirm which version you're on (`cat /sys/fs/cgroup/cgroup.controllers` existing at all is a v2 tell) before copying commands from an older runbook.

**Watching usage graphs and ignoring PSI.** A cgroup can sit comfortably under both `memory.max` and its CPU quota in raw usage terms and still be actively stalling tasks if reclaim or scheduling contention is constant. Usage tells you how full the ration book is; PSI tells you whether that fullness is actually costing anyone time right now. Alerting on usage alone will miss the exact incidents PSI was built to catch.

**Believing the runtime's default sizing is cgroup-aware without checking.** "Newer versions handle this" is not the same as "the version in this base image handles this." The safe default is to verify what the runtime detected at boot against the actual `cpu.max`/`memory.max` files, every time, rather than trusting a changelog you haven't personally confirmed applies to your image.

## Terms used

- **cgroups (control groups)** — the kernel mechanism that meters and caps resource usage (CPU, memory, I/O, PIDs) for a group of processes; the ration book.
- **cgroups v2 / unified hierarchy** — the current cgroups model, one single tree under `/sys/fs/cgroup` instead of per-controller separate trees.
- **Namespace** — the separate kernel mechanism providing isolation (a process's own view of PIDs, network, mounts, and so on); the locked door, distinct from and complementary to cgroups.
- **Controller** — a specific resource domain cgroups can meter: `cpu`, `memory`, `io`, `pids` are the ones this rung covers.
- **`memory.max`** — the hard byte ceiling for a cgroup's memory usage.
- **`memory.current`** — the cgroup's live memory usage reading.
- **`memory.stat`** — the breakdown of what's occupying a cgroup's memory (anonymous vs file-backed vs kernel structures), the key to telling reclaimable pressure from real pressure.
- **`memory.events`** — the counters recording threshold crossings, including `oom_kill`, the cgroup-scoped OOM kill count.
- **Cgroup OOM kill** — the scoped version of the host OOM killer (Rung 6), acting only within one cgroup when reclaim can't free enough to stay under `memory.max`; always exit 137.
- **`cpu.max`** — the CPU quota, expressed as `<quota-microseconds> <period-microseconds>` per accounting window.
- **Throttling** — what happens when a cgroup exhausts its CPU quota mid-period: the process is descheduled until the next period, with no error and no kill — slow, not dead.
- **`cpu.stat`** — the CPU controller's accounting file, including `nr_periods`, `nr_throttled`, and `throttled_usec`.
- **`pids.max`** — the cap on the number of tasks a cgroup may fork; fork-bomb and thread-leak containment.
- **`io.max`** — per-device throughput and IOPS caps for a cgroup.
- **PSI (Pressure Stall Information)** — `some`/`full` percentages of time tasks in a cgroup (or the whole host) spent stalled waiting on a resource, exposed both system-wide (`/proc/pressure/`) and per-cgroup (`memory.pressure`, `cpu.pressure`, `io.pressure`); the difference between "near the limit" and "actively stalling because of it."
- **Runtime misreading / thread-pool and heap-sizing trap** — a language runtime auto-sizing itself off host-wide CPU/RAM numbers instead of the cgroup's actual `cpu.max`/`memory.max`, producing self-inflicted throttling or OOM kills.

## Going deeper

- [../concepts.md](../concepts.md) — the full ten-rung ladder this lesson belongs to; Rung 6 (the memory realist) is the host-wide version of the reclaim-then-OOM story this rung scopes down to one cgroup, and Rung 7's SIGKILL is the exact signal the cgroup OOM path delivers.
- [../rubric.md](../rubric.md) — self-place before and after this lesson; Level 8 is the honest bar this lesson is written to clear.
- [../tools.md](../tools.md) — the instrument-panel treatment of cgroup files and PSI, framed as "is the *container's* allowance the constraint, not the host?"
- [../debug.md](../debug.md) — the debugging playbook that sequences this rung's workflow into a live incident response alongside the other rungs.
