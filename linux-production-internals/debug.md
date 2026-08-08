# Linux Production Internals: Debugging at Staff Level

> How a live Linux box actually fails, the order you look at things in the first fifteen minutes and why that order, how to bisect the search space, the classic nightmare bugs of this layer and how to corner each — and the judgment to stop root-causing and stabilize.

The [concepts guide](./concepts.md) teaches you to read the box; the [tools guide](./tools.md) is the instrument panel. This is the third thing: the *method* — the muscle that turns "the box is slow" into a named cause under time pressure, at 3am, with a pager buzzing. The governing principle, straight from Rung 9: tools don't find problems, questions do. Every move below is a question with a predicted answer.

---

## How this layer fails

Production Linux doesn't fail like application code. It fails in a small, recognizable taxonomy — learn the shapes and you recognize half your incidents on sight:

- **Resource exhaustion by a thousand cuts.** Fd leaks (Rung 4), memory leaks, and connection leaks don't crash you when they start — they bankrupt you hours later when the last ticket is printed. The signature is a metric climbing linearly with uptime or request count, indifferent to load, ending in a wall: `EMFILE` ("too many open files"), an OOM kill, or a full accept queue. The failure time is disconnected from the cause time, which is exactly what makes it hard.
- **The silent throttle.** In a container, `cpu.max` quota exhaustion makes your service *slow, not dead* (Rung 8). No crash, no error, no log line — just latency creeping up while every host-level CPU graph looks calm because the host has plenty of CPU; it's your cgroup allowance that's spent. This is the most under-diagnosed failure in the whole domain because nothing *breaks*.
- **The OOM verdict.** Exit 137 (128+9, SIGKILL) is the kernel's death sentence under memory pressure (Rung 6). Either the host OOM killer picked your process as its victim, or your cgroup hit `memory.max` and the kernel killed something inside it. It looks like a random crash until you read `dmesg` and find the kernel already wrote down exactly who it killed and why.
- **The D-state wedge.** A process in uninterruptible sleep is stuck in the kernel waiting on I/O that isn't completing (Rung 3, Rung 7). It ignores *even SIGKILL* — the one thing everyone reaches for doesn't work. The box's load average climbs because D-state counts as load on Linux, while the CPU sits idle. "High load, zero CPU" is this failure wearing a mask.
- **The blocked event loop.** One CPU-bound operation or one accidentally-blocking call stalls *every* connection a single-threaded event loop is holding (Rung 5). Thousands of sockets go unanswered not because the network broke but because the one doorman stopped asking "who rang?" The accept queue overflows and the kernel starts refusing connections your app never sees.
- **The container illusion.** A runtime that autosized its heap and thread pool off the *host's* CPU and RAM gets itself throttled or OOM-killed inside a much smaller cgroup (Rung 8). The app is "correctly configured" for a machine it isn't running on.
- **The PID 1 problem.** As PID 1 in a container, default signal dispositions vanish and reaped children pile up as zombies (Rung 7). Graceful shutdown silently doesn't happen; SIGTERM is ignored not by choice but because nobody installed a handler and PID 1 has no default one.

Notice the through-line: most of these are *invisible in the obvious place*. The host looks fine, the app logs are clean, the CPU is idle — and the box is dying. Staff-level debugging here is largely about knowing where the truth hides when the obvious dashboards lie.

---

## The triage sequence

The first fifteen minutes decide whether you spend one hour or six. The order is not arbitrary — it goes cheapest-and-broadest to expensive-and-narrowest, and each step *selects the next one*:

1. **`top` header row — place yourself in one of three worlds.** Before the process list, read load average and the CPU-state line (`%us/%sy/%wa/%id`). This single glance forks your entire investigation: high `%us` = your code is hot (CPU world), high `%wa` = you're waiting on disk (I/O world), high load with high `%id` = D-state, not CPU (the wedge world). You look here first because it's free and it eliminates two-thirds of the possibility space in five seconds.
2. **`ps` — get the state of the suspect.** Once `top` names a process, confirm its state letter. **R** sends you toward CPU/profiling; **D** sends you toward I/O and the mount (and warns you SIGKILL won't help); **Z** means a parenting/reaping bug (Rung 7), not a resource one. You look at state second because it's a hard fork in the tree — the same symptom means different things in R vs D, and getting this wrong sends you down the wrong branch for an hour.
3. **The kernel's own logs — `dmesg` / journal.** *Before* you theorize about a death, read what the kernel already decided. OOM kills, cgroup kills, hardware errors, and throttle events are all recorded here with the kernel's reasoning (Rung 6, Rung 8). You check this third — early — because if the kernel already killed something, every theory you build without that fact is wasted. The confession is sitting right there.
4. **The right layer's specialist tool, chosen by steps 1–3.** *Now* you drop to `ss` (if the symptom is connections), `iostat` (if step 1 said I/O), `/proc/<pid>/fd` (if you suspect a leak), or the cgroup files (if it's containerized and the host looks innocent). You arrive here with a hypothesis, not a fishing rod.

Why this order and not "just run strace"? Because `strace` and `perf` are expensive — they can tip a struggling process over or make timing bugs vanish — and they answer *narrow* questions. Spending them before you've narrowed the world with the free tools is how you burn twenty minutes and a false trail. Cheap-and-broad first, expensive-and-narrow last, every time.

```mermaid
flowchart TD
    A["top header row:<br/>load average + %us/%sy/%wa/%id"] -->|"high %us"| B["CPU world:<br/>go profile"]
    A -->|"high %wa"| C["I/O world:<br/>go to iostat"]
    A -->|"high load, high %id"| D["ps: check state letter"]
    D -->|"D state"| E["stuck in kernel on I/O,<br/>SIGKILL won't help"]
    D -->|"R state, doing nothing useful"| F["strace earns its overhead"]
    D -->|"Z state"| G["parenting/reaping bug,<br/>not a resource one"]
    A --> H["dmesg / journal:<br/>did the kernel already kill something?"]
    H --> I["specialist tool chosen by 1-3:<br/>ss, iostat, /proc/pid/fd, cgroup files"]
```

*Each step is free and eliminates half the remaining tree before you spend anything expensive.*

---

## Localizing the fault

Bisection is the whole game — every move should try to halve the remaining search space. In this domain the productive cuts are:

- **Cut by layer (app / kernel / cgroup / disk).** The fastest bisection is deciding *which layer* owns the problem. `%wa` high? The disk half of the tree. Host metrics fine but the container is suffering? The cgroup half — check `memory.events` and `cpu.stat` throttling (Rung 8) and you've eliminated the entire host. A flame-graph plateau inside the kernel vs inside your code (Rung 10) cuts "my function is slow" from "my syscall pattern is wrong" in one read. Naming the layer discards everything in the other layers.
- **Cut by state.** The process state letter is a free bisection. D-state eliminates every CPU theory and every "my code is slow" theory at once — it's blocked in the kernel, full stop, so you go straight to what it's waiting on. R-state eliminates the I/O theories. One letter, half the tree gone.
- **Cut by time correlation.** Line the symptom's onset up against a change: a deploy, a traffic spike, a cron job, a log rotation, a certificate rollover. If latency started climbing at the exact minute of a deploy, you've bisected to "the new code/config" without reading a line of it. If it climbs linearly with *uptime* rather than any event, you've bisected to a leak (Rung 4/6) — the cause is accumulation, not any single trigger.
- **Cut by "does it reproduce off the box."** Can you trigger it on a second identical instance, or only this one? Reproduces everywhere → it's the code/config/version. Only here → it's *state* on this box: a leak in progress, a full disk, a wedged mount, an fd table near its ceiling. This cut decides whether you debug the artifact or the specific machine.
- **Cut with `/proc` sampling.** Read the same `/proc/<pid>` file twice, seconds apart, and diff (Rung 2). Fd count rising → leak, confirmed. Context-switch count exploding → scheduler thrash. This turns a static box into a rate and localizes "is it accumulating or steady" without any heavyweight tool.

The staff instinct: before each command, say out loud which half of the tree it will eliminate. If a command can't eliminate anything — if you'd learn nothing from either result — don't run it. That's tool-hopping, and it's how juniors burn the first hour.

---

## The hard bugs

Every domain has its nightmares. Here are this layer's, and how a staff engineer corners each:

- **The heisenbug that dies under observation.** A timing-dependent bug (a race, a tight loop, a latency-sensitive path) *disappears the moment you `strace` it*, because `strace` stops the process on every syscall and warps its timing (Rung 9). You corner it by refusing to change the timing: reach for sampling and counters (`perf`, `/proc` reads) that observe *without* stopping the process, rather than tracing that does. When the bug is timing, your instrument must be timing-neutral, or you're studying a different system than the one that's failing.
- **The uptime-linked leak.** Fd or memory climbing linearly with uptime, crashing hours after any cause (Rung 4, Rung 6). The trap is that by the time it crashes, the triggering request is long gone from the logs. You corner it by *watching the rate, not the crash*: diff `/proc/<pid>/fd` counts or RSS over time to catch it mid-climb, then correlate the climb rate against request types to find which code path leaks. You debug the slope, not the wall.
- **The silent cgroup throttle.** Latency creeping up with every host graph calm, because `cpu.max` quota is exhausting and throttling your service — slow, not dead (Rung 8). It's a nightmare because nothing errors and the host-level monitoring exonerates itself. You corner it by going *below the host*, straight to `cpu.stat`'s throttle counters and PSI inside the cgroup. If throttled-time is climbing, that *is* the bug — the host was never the place to look.
- **The D-state mystery.** Load average climbing, CPU idle, a process frozen and immune to SIGKILL (Rung 3, Rung 7). Terrifying the first time because your reflexes (kill it, restart it) all fail. You corner it by accepting it's stuck in the kernel on I/O and going to the *I/O*: `iostat` for a saturated or stalled device, the mount for a hung network filesystem. The process isn't the patient; the storage it's waiting on is. Sometimes the only cure is fixing or force-detaching the underlying device.
- **The prod-only ghost.** Reproduces in production, never in staging. The cause is almost always *state that only exists in prod*: real traffic volume hitting the accept-queue/backlog limit (Rung 5), an fd table near a ceiling staging never approaches, a page-cache/memory-pressure regime that only real load produces (Rung 6), or a cgroup limit staging doesn't enforce. You corner it by hunting the *difference in state*, not the difference in code — the code is identical; what's different is scale, limits, and accumulated state, and one of those three is your bug.

---

## False trails

These symptoms reliably point people at the wrong cause. Knowing them cold is a staff superpower, because they're where hours vanish:

- **"Free memory is almost zero — we're out of RAM!"** Almost always wrong. Linux deliberately uses free RAM as page cache; unused memory is wasted memory (Rung 6). The `free` column is a lie of omission — **available** is the truth column, because the kernel reclaims cache under pressure. Panicking about low "free" sends you tuning memory that was never scarce.
- **"Load average is 40 — the CPU is melting!"** Not on Linux. Load counts runnable *plus* uninterruptible (D-state) tasks (Rung 3). A load of 40 with an idle CPU means forty things stuck waiting on I/O, not forty things computing. Chasing CPU capacity here fixes nothing; the bottleneck is disk or a wedged mount.
- **"Disk utilization is 100% — the disk is saturated!"** Maybe not. Utilization only means a request was in flight most of the time; a fast SSD can read "100%" and be bored (tools guide). The real saturation signal is **await** rising, not utilization pinned. Acting on util alone provisions storage you didn't need.
- **"The app crashed randomly."** The kernel rarely does anything random. Exit 137 is a SIGKILL, and the OOM killer or cgroup wrote its reasoning to `dmesg` (Rung 6, Rung 8). "Random" almost always means "I didn't read the kernel log yet." The determinism is there; you haven't looked where it's recorded.
- **"The network is dropping our connections."** Often it's *your app* not accepting them. A full accept queue means the event loop is blocked or the worker pool is starved (Rung 5) — the kernel is refusing connections because your code isn't calling accept, and `ss` shows the overflowing queue. Blaming the network sends you to tcpdump and the load balancer when the bug is a blocking call in your own hot path.
- **"It's slow, so the code must be slow."** Not if it's slow because it's *waiting*. Off-CPU time — blocked on locks, I/O, or a peer — shows up as *nothing* in a standard on-CPU flame graph (Rung 10). An empty-looking profile isn't "no problem found"; it's a signpost that your latency is off-CPU and you're profiling the wrong axis.

The pattern behind all six: the obvious number is the wrong number. Low "free," high load, pinned utilization, "random" crashes, "the network" — each has a truer column one layer over. Staff-level is knowing which column actually tells the truth.

---

## When to stop debugging

Root-causing is a luxury an active incident may not afford. The staff judgment is knowing when to stop understanding and start stabilizing — and doing it *without destroying the evidence*.

**Mitigate first when the bleeding is worse than the mystery.** If users are down and you have a known lever — roll back the deploy that correlates with onset, restart the process holding the leaked fds or the deleted-but-open file (tools guide), raise the throttled cgroup's limit, drain traffic off the wedged box — pull it *now*. You do not owe the incident a root cause while it's actively costing you. Rollback-first is correct precisely when the cause is still fuzzy but a change-correlation is sharp: you don't need to know *why* the deploy broke things to know that reverting it stops the bleeding.

**But stabilizing blind destroys the crime scene.** A restart clears the exact `/proc` state, the fd table, the memory map, and often the `dmesg` ring buffer that would have named the cause — and in a container, the replaced instance takes its logs to the grave (tools guide, "setup that pays rent"). So the staff move is to *snapshot before you stabilize*, and it takes sixty seconds:

- Capture the kernel log (`dmesg` / journal) off the box *before* the restart — the OOM verdict and throttle records live there and won't survive.
- Snapshot the suspect's `/proc/<pid>/` state you care about (fd count, status, limits, maps) and the relevant `ss` / cgroup counters — a couple of quick reads freeze the evidence.
- Note the exact timestamps and the correlating change, so you can reconstruct the timeline after the fire's out.

Then mitigate. You've bought the users their fix *and* kept enough forensic state to root-cause calmly afterward, which is the whole point — the fix stops the incident, the snapshot lets you make sure it never happens again. The engineer who only restarts is doomed to the same page next week; the one who snapshots-then-restarts closes the loop.

**The line itself:** stop root-causing and stabilize when (a) the impact is severe and ongoing, (b) you have a mitigation you're confident in even without full understanding, and (c) continued investigation on the live system risks making it worse. Meeting all three, a staff engineer stabilizes without guilt — and preserves the evidence on the way out so the real fix lands in daylight, not at 3am.

---

## See also

- [tools.md](./tools.md) — the instrument panel these moves reach for.
- [concepts.md](./concepts.md) — the ten-rung ladder every failure mode here maps to.
- [Incident Response](../incident-response/_index.md) — the broader on-call framing around mitigate-vs-root-cause.
- [SRE & Reliability Engineering](../sre-reliability-engineering/_index.md) — SLOs, error budgets, and the reliability practice this feeds.
- [Backend Performance](../backend-performance/_index.md) — when the bottleneck turns out to be design or capacity, not the box.
