# Production Debugging: The Systematic Method
> **A method beats a genius**: at 3am your intuition is a random number generator with good PR, and the only thing that reliably converges on the cause is a procedure you wrote down while you were calm.

**Tier:** Master  ·  **Lesson handle:** Take one real incident of your own and reconstruct it as a written timeline — what you observed, what you ruled out and with which command, what you changed, what measurement proved it — then name the systemic fix you skipped.

---

## Intuition

A patient comes through the doors of an emergency room. Nobody diagnoses them. The first person to touch them runs a fixed sweep: airway, breathing, circulation. Every time, in that order, for every patient, whether they came in with a headache or a chainsaw injury. The sweep does not care what the patient says is wrong. It is not curious. It is a checklist. And the order is not by likelihood — it is by time-to-kill. A blocked airway kills in four minutes, a bleed in forty, a fracture never. So you check in the order the failure modes will kill you, not in the order your curiosity finds interesting. This is the idea worth stealing. When your box misbehaves, your instinct is to check the thing you were most recently working on, because that is where your attention already is. That is ordering by recency, and recency is not a hazard model.

Now the part that separates a good ER from a bad one. A patient is bleeding out. Do you stop the bleed or order the scan? You stop the bleed — obviously. But the good doctor draws blood *before* pushing fluids, because thirty seconds after the drip goes in, every lab value that could have explained what happened is diluted into meaninglessness. The treatment destroys the evidence. Nobody argues about whether to treat. They argue about the five seconds it costs to preserve the evidence first, and the good ones always spend the five seconds.

Triage nurses are not smarter than the attending physician. They are more systematic, and under time pressure that beats being smarter. The attending's intuition is trained on the last twenty cases they personally saw — a small, biased, recency-weighted sample. At 3am, with a pager ringing and adrenaline degrading your working memory, you have the pattern-matching of a tired person and the confidence of a rested one. That gap is where incidents get made worse.

Which brings us to the anti-pattern to name and kill: **"change something and see if it helps."** Restart it. Bump the replicas. Roll it back. Clear the cache. This feels like action, and it is the equivalent of pushing a drug to see what the patient does. It destroys the evidence that would have told you the cause, so the incident recurs next Tuesday and you start from zero. It confounds your own experiment: change two things, watch it recover, and you have learned nothing about which mattered. And about one time in five the change *is* the second incident — the rollback that hits a migration that only rolls forward, the restart that stampedes a cold cache into a downstream that was fine until you asked it for everything at once.

The method here is not clever. It is the checklist, boring on purpose. [L01](./L01-the-unix-model-and-the-kernel-boundary.md) through [L09](./L09-namespaces-and-cgroups.md) were equipment; this is the procedure that says which piece to pick up and when. And because your boxes are containers, the sweep has a container-shaped preamble the classic material predates — the box you are standing on may be lying to you about how many CPUs it has, and that lie causes one of the most common production mysteries there is.

---

## What's actually happening

### The first decision is always stabilise vs diagnose

Before any command, make one conscious, spoken choice. **Stabilise** — roll back, restart, shift traffic, shed load, fail over: the user's pain stops and your evidence dies with it. **Diagnose** — leave it broken and learn: you keep the evidence and the pain continues while you work. The default is **mitigate first**. Users first, curiosity second. Nobody has been thanked for a beautiful root cause found during a two-hour outage they could have ended in ten minutes. But mitigation is an **evidence-destroying operation**, so the honest version is *snapshot, then mitigate*. A restart frees the memory you would have dumped, clears the socket state you would have read, closes the fds you would have listed, resets the counters you would have diffed, and rotates away the process that held the answer. Thirty seconds of capture buys the difference between "we fixed it" and "we understand it" — and only the second one stops it recurring. The snapshot is a script that should already be on the box:

```bash
# snapshot.sh — run BEFORE you restart anything. Costs ~10s.
ts=$(date -u +%Y%m%dT%H%M%SZ); d=/tmp/snap-$ts; mkdir -p "$d"; cd "$d"
date -u > date-utc.txt; uptime > uptime.txt; free -m > free.txt
dmesg -T | tail -100 > dmesg.txt         # OOM kills, resets, link flaps
ps auxwwf > ps.txt; top -b -n1 -H > top-threads.txt   # D-state, threads
ss -tanp > ss.txt                        # accept queues, TIME_WAIT
cat /proc/pressure/* > psi.txt           # the saturation signal
df -h > df.txt; df -i > dfi.txt          # bytes AND inodes
for p in $(pgrep -d' ' -f myapp); do     # per-process kernel state
  cat /proc/$p/{status,stack,limits,wchan} > proc-$p.txt 2>&1
  ls -l /proc/$p/fd | head -50 >> proc-$p.txt 2>&1
done
cat /sys/fs/cgroup/{cpu.stat,cpu.max,memory.max,memory.events} > cgroup.txt 2>&1
tar czf /tmp/snap-$ts.tgz -C /tmp "snap-$ts"; echo "/tmp/snap-$ts.tgz"
```

For a managed runtime add the artifact that cannot be reconstructed later: `dotnet-dump collect -p <pid>`, a Node heap snapshot, `jcmd GC.heap_dump`. Copy it **off the box** — the box may be what the mitigation replaces. If the orchestrator will reap the pod anyway, `kubectl cp` it out or `kubectl debug` a copy so the original can die while a clone keeps the state.

### USE — the resource sweep

Brendan Gregg's **USE method**: for every resource, check **Utilisation** (average time the resource was busy servicing work, as a percentage over an interval), **Saturation** (the degree to which it has extra work it cannot service, usually queued), and **Errors** (the count of error events).

The process is **errors first** — scalar, cheap, unambiguous — then saturation, then utilisation. Gregg's own claim for it is deliberately modest: it finds roughly 80% of server issues, and it is a sweep for *resource bottlenecks*, not a universal debugger. It will not find your O(n²) loop or your bad cache key. It will find, fast and without guessing, whether the box is the problem — the question you need answered before you go read code. Its most important caveat is its whole point, and Gregg states it on the page: **low averaged utilisation can hide saturation caused by brief spikes.** A CPU 100% busy for 100ms of every second is "10% utilised" on your dashboard and is destroying your p99.

### RED — the service sweep

USE looks at the box from underneath. **RED** looks at your service from above: **Rate** (requests/sec), **Errors** (failures/sec), **Duration** (the latency distribution). It is Tom Wilkie's formulation, popularised via Weaveworks and Grafana, and it is a deliberate simplification of Google's **four golden signals** from the SRE book — latency, traffic, errors, saturation — with saturation dropped on the theory that USE covers it from the resource side.

Be honest about what each buys. RED tells you *that* users hurt and *which endpoint*. USE tells you *which resource* is the constraint. Neither tells you why. You need both because they fail in opposite directions: RED alone gives "the API is slow" with no mechanism; USE alone gives "disk is busy" with no idea whether any user cares. **Start at RED to establish and scope the problem, drop to USE to find the resource, then drop to the ladder to find the mechanism.**

### The resource ladder

Sweep resources in this order — by time-to-diagnose and frequency, not glamour. It is also the order of cheapness: everything in 1-4 is a file read; only 5 costs you a tracer on a hot path.

1. **CPU** — utilisation per core, run queue, steal time. [L02](./L02-processes-fork-exec-and-signals.md), [L09](./L09-namespaces-and-cgroups.md).
2. **Memory** — available, page cache, swap, reclaim, OOM kills. [L06](./L06-memory-page-cache-and-the-oom-killer.md).
3. **Disk** — IOPS, throughput, await, queue depth, capacity, *inodes*. [L04](./L04-the-filesystem-inodes-links-and-mounts.md).
4. **Network** — throughput, drops, retransmits, accept-queue overflows, DNS. [L07](./L07-networking-sockets-ports-and-dns.md).
5. **Locks and application** — mutex contention, thread pools, connection pools, GC. [L08](./L08-observability-proc-strace-and-tracing.md).

### Saturation shows up as latency long before utilisation looks bad

This is the killer point, so it gets its own heading. Utilisation is an average over a window. Latency is what a queue does. Not the same physics. Queueing theory says wait time climbs non-linearly as you approach full utilisation — at 70% of a single server you already wait more than twice as long as at 0%, and past 80% the curve goes vertical. By the time the dashboard's CPU average looks "concerning" at 85%, your p99 has been on fire for an hour. And if demand is bursty — every real workload is bursty — the *average* never gets there at all. You get 4-second p99s at 30% mean CPU and a dashboard that swears everything is fine.

Utilisation averages are therefore a **lagging, lossy, actively misleading** signal for the thing you care about. What you want is a direct measurement of "was work waiting?" That is **PSI — Pressure Stall Information**, in the kernel since 4.20: `/proc/pressure/{cpu,memory,io}`, and per-cgroup under cgroup v2 as `cpu.pressure`, `memory.pressure`, `io.pressure`.

```
$ cat /proc/pressure/cpu
some avg10=28.44 avg60=24.10 avg300=19.87 total=98234561
$ cat /proc/pressure/io
some avg10=0.12 avg60=0.08 avg300=0.11 total=1204993
full avg10=0.00 avg60=0.00 avg300=0.02 total=88213    # io reports both lines
```

**`some`** is the share of time at least one task was stalled on that resource — your latency signal. **`full`** is the share of time *every* non-idle task was stalled at once: wasted machine, and on memory the fingerprint of thrashing. (`full` is not reported for system-wide CPU: if everything stalled on CPU, nothing would be running to report it.) **`avg10/60/300`** are percentages over 10, 60, and 300-second windows; **`total`** is cumulative stall time in **microseconds**, which you diff when you need the spikes the averages smoothed away.

So `some avg10=28` on CPU means: for 28% of the last ten seconds, something ready to run sat in a queue instead. That is true whether utilisation reads 30% or 90%, and it is the number that correlates with your p99. Read PSI before you read `top`.

### Differential diagnosis: what changed

A healthy system that became unhealthy did so because something changed, and the search space is smaller than it feels. Run the list out loud: a **deploy** (yours, a dependency's, a base-image rebuild)? a **config or flag flip** (a deploy that skips your deploy dashboard, which is why they are over-represented in incidents)? **traffic** (volume, shape, a new client, a retry storm amplifying a blip)? a **neighbour** (same host, NAT gateway, database, AZ)? a **certificate or token** (expires at a fixed instant, no warning, no correlation to traffic)? a **cron or batch job** (backups, rotation, index rebuilds)? something **filling linearly** (disk, inodes, fds, a pool, a queue — these have a predictable time of death, so you can compute when it started)?

Two questions cut the space fastest. **Is it this box or all boxes?** One box means hardware, a noisy neighbour, a bad disk, a stuck process, an unlucky shard. All boxes means a deploy, a config, a dependency, or traffic. Answer this before anything else; it eliminates half the ladder. **Did it start at a round-numbered time?** `:00`, midnight UTC, exactly on the hour, exactly 90 days after a deploy — that is a cron, a cert, a token, or a rotation. Human-caused problems start at ragged times; clock-caused problems start at clean ones. This one heuristic has saved more hours than any tool here.

Then **bisect the request path**: client → DNS → LB → your process → thread pool → downstream → DB. Do not walk it end to end; halve it. Time the same request at the LB and at your app. If the LB says 4s and your app says 40ms, the missing 3.96s is in front of you — queue, TLS, accept backlog. One measurement, half the system gone.

### The container-specific first questions

Containers break the assumptions every classic performance text was written under. Ask these *before* the ladder: they are cheap, and they are the answer surprisingly often.

**Was it OOMKilled?** Exit code **137** is `128 + 9` = SIGKILL, and in a container that almost always means the cgroup memory limit. Confirm rather than assume: `cat /sys/fs/cgroup/memory.events` (the `oom_kill` counter), `dmesg -T | grep -i 'killed process'`, or the orchestrator's view (`kubectl get pod X -o jsonpath='{...lastState.terminated.reason}'`, `docker inspect X --format '{{.State.OOMKilled}}'`). The cruelty of a cgroup OOM kill is that SIGKILL cannot be caught, so your app writes no shutdown log, no stack, nothing. **Absence of logs is not absence of cause** — it is the signature. See [L06](./L06-memory-page-cache-and-the-oom-killer.md).

**Is it being throttled?** Read `cpu.stat` and diff it — `nr_throttled / nr_periods` is your throttled-period share, and anything above a few percent is shaping your tail. Throttling is invisible to utilisation: a throttled process is *not running*, so it does not look busy. It looks idle and slow.

**Is `/proc` lying to me?** Yes, and this outranks the others. `/proc/cpuinfo`, `nproc`, `/proc/meminfo`, `top`, and `free` are namespaced *by mount*, not by cgroup — the container sees the **host's** CPU count and memory, because those files come from the host's procfs while the cgroup limit is a separate mechanism entirely. Your 2-CPU container on a 64-core host reports 64 to `nproc`, and every runtime that sizes a thread pool from `nproc` is wrong by 32×. Truth lives in the cgroup files, not in `/proc`: `cat /sys/fs/cgroup/cpu.max` gives `200000 100000` (quota/period — 2.0 CPUs; `max 100000` means unlimited) and `cat /sys/fs/cgroup/memory.max` gives bytes or `max`. Read those, not `nproc` and `free`.

(`lxcfs` fixes this with a FUSE cgroup-aware `/proc`, and modern .NET, the JVM, and Go-with-`automaxprocs` read the cgroup directly. Do not assume any of that is true on the box in front of you. Check.)

**Is the host or the container the constrained thing?** Opposite fixes. Your cgroup at its own limit: raise the limit or use less. A saturated host with your cgroup nowhere near its limit: you are a victim — move, or evict the neighbour. Steal time in `vmstat`'s `st` column is a third thing: the hypervisor taking CPU from the whole VM. See [L09](./L09-namespaces-and-cgroups.md).

### The decision tree

```
THE BOX IS MISBEHAVING
  │
  ├─ STABILISE or DIAGNOSE?  Users in pain → snapshot.sh, THEN mitigate.
  │                          Else: keep it broken and learn.
  ▼
RED: rate / errors / duration ──── all flat ──► not an incident. Fix the alert.
  │ duration or errors up
  ▼
SCOPE IT: one box or all? round-numbered start time? what deployed/flipped/ramped?
  ▼
CONTAINER PREAMBLE ──── exit 137 / memory.events ──► OOM kill. → L06
  │ cpu.max vs nproc? host-limited or cgroup-limited?
  ▼
ERRORS FIRST: dmesg -T | tail        (the kernel already knows)
  ▼
SATURATION: cat /proc/pressure/*     which resource is actually stalling work?
  │
  ├─ cpu ────► 1. CPU      mpstat -P ALL 1 · steal? one hot core? cpu.stat?
  │              └─ throttled → cgroup limit + pool sized from nproc  → L09
  ├─ memory ─► 2. MEMORY   free -m · reclaim? swap? pgscan?
  │              └─ OOM / thrash                                      → L06
  ├─ io ─────► 3. DISK     iostat -xz 1 · await? %util? capacity? inodes?
  │              └─ high await → D-state                              → L04
  ├─ none, but                4. NETWORK  ss -tanp · sar -n TCP,ETCP 1
  │  requests fail ─────────►   └─ retrans / drops / accept queue full → L07
  ▼  all four clean
5. LOCKS / APPLICATION   top -H · /proc/<pid>/stack · GC · pools · mutex
   Tracers here — and only here, because they cost.                    → L08
  ▼
HYPOTHESIS → predicted observation → TEST
   One change. Measure. Did the number move?
   No → hypothesis dead, back up a fork.
```

### Evidence hygiene

Everything you do not write down, you will misremember in a direction that flatters you. **Timestamps in UTC, always** (`date -u`) — your box, your laptop, your aggregator, and your colleague in another timezone must agree, and the incident spanning a DST boundary teaches this expensively. **Save raw output, not summaries**: "CPU looked fine" is worthless in the retro, while `mpstat -P ALL 1 5 > mpstat.txt` is re-readable by someone with a hypothesis you have not had yet. **Write down what you ruled OUT and how** — the highest-value and most-skipped artifact; "not disk — `iostat -xz 1` shows await 0.4ms, %util 3" lets the next person skip a branch and stops *you* re-checking disk at hour three because you forgot. **One change at a time, and measure between**, because two changes give an uninterpretable result even when it works and you will ship both forever. And **keep the log as you go, not after** — `14:02Z p99 4.1s, cpu 31%` / `14:09Z ruled out DB, downstream p99 flat 12ms`. Reconstructing later produces a tidy story rather than a true one.

### Correlation vs causation, and the plausible story

The most dangerous moment in an incident is not confusion. It is the moment a story arrives that explains everything. It is coherent, mechanistically plausible, your colleague nods, everyone relaxes. This is the failure mode, because *a story that fits the evidence you happen to have collected* is much weaker than it feels. You collected that evidence while already half-believing it. There are usually three stories that fit; you generated one, and it was the one nearest your recent memory. The discipline is one sentence: **a hypothesis you have not tried to kill is not a diagnosis, it is a guess with a narrative.** Make it pay rent by stating it as a *prediction of an observation you have not yet made*: "if it is cgroup throttling, `nr_throttled` is climbing right now, p99 correlates with throttled periods, and a box without the limit shows no spike at the same traffic." Then go look. If the prediction fails, the story dies and you back up a fork — a good day. If it holds, you have a diagnosis. And beware the correlate that arrived *with* the cause rather than causing it: your deploy at 14:00 and the spike at 14:00 might both be downstream of the traffic ramp at 14:00 that triggered the deploy's autoscale. The tell is that reverting does not fix it — and you will not know that unless you predicted it in advance.

### Knowing when to stop

Escalate on a **trigger you set in advance**, not on a feeling — feelings degrade exactly when you need them. Good triggers: the sweep is clean and you have no hypothesis; two hypotheses died and you are out of ideas; 30 minutes in with impact ongoing; the answer is in a system you do not own; you have been awake too long to be trusted with a keyboard. That last one is real, and it is the one people ignore. And a good handoff is not "it's broken, help." It is: **impact, quantified** (what, since when in UTC, how many users, worsening or not); **what you know** (the RED and USE numbers, raw output attached); **what you ruled out and with which command** — the part that saves the next person an hour; **live hypotheses, ranked**, each with the observation that would confirm or kill it; **what you changed**, every single thing with timestamps, including what you reverted, especially those; and **current state** — mitigated or not, is the snapshot preserved, where.

---

## The workflow (copy this)

1. **Decide stabilise vs diagnose, out loud, and snapshot first.** If users are hurting: run `snapshot.sh`, copy it off the box, *then* mitigate. Log the UTC time of the mitigation — it is a boundary in every graph you read for the next hour.

2. **Run the 60-second checklist.** Gregg and the Netflix performance team's opener: a USE sweep compressed into ten commands. Its value is not what it finds, it is what it *rules out* in one minute.

   ```bash
   uptime            # load 1/5/15 trend. Linux load counts D-state, so high load +
                     #   idle CPU means IO, not CPU. Reframes the investigation.
   dmesg -T | tail   # OOM kills, TCP drops, disk resets. Rules out "the kernel told
                     #   me already and I did not read it."
   vmstat 1          # r = run queue (CPU saturation); si/so = swapping (L06);
                     #   st = steal (a noisy neighbour, not you); us/sy split.
   mpstat -P ALL 1   # per-core. Rules out one hot core — a single-threaded
                     #   bottleneck averaged into invisibility across 64 cores.
   pidstat 1         # per-process CPU, rolling. Rules out "which process".
   iostat -xz 1      # await, %util, queue depth. High await + high util = the disk;
                     #   low both = not the disk. Rules disk in or out.
   free -m           # available, not free (L06). buff/cache is not "used".
   sar -n DEV 1      # NIC throughput vs the ceiling. Rules out "out of bandwidth".
   sar -n TCP,ETCP 1 # retransmits/resets climbing = the network or the far end,
                     #   not your code (L07).
   top               # the human check: anything absurd, anything in D, RSS wrong.
   ```

   Add the eleventh line the 2015 checklist predates, and read it *first*: `cat /proc/pressure/*`. On a container, add the preamble: `cat /sys/fs/cgroup/{cpu.max,cpu.stat,memory.max,memory.events}`.

3. **Scope it.** One box or all boxes? Started at a round-numbered UTC time? What deployed, flipped, expired, or ramped in the hour before? Write the answers down. Sixty seconds, and it routinely eliminates half the tree.

4. **Errors first, then saturation, then utilisation** — per resource, down the ladder: CPU → memory → disk → network → locks/application. Do not skip a rung because you have a hunch about rung five. The hunch is recency bias in a nice suit.

5. **Form exactly one hypothesis and write down the observation that would kill it.** Not "I think it's the DB" but "I think it's the DB; if so, downstream p99 is up and our time-in-call tracks it; if downstream p99 is flat, this is dead." Then go make that observation.

6. **Change one thing. Measure. Wait a full interval.** If the number did not move, revert it — an ineffective change left in place is a confound in every subsequent experiment, and there will be subsequent experiments.

7. **Confirm with the mechanism, not the vibe.** "It recovered" is not a diagnosis; things recover on their own, traffic ebbs, caches warm. You are done when you can state the causal chain and point at the counter proving each link.

8. **Write the postmortem while it is fresh, and find the systemic fix.** The one-line patch is not the fix. The fix is the limit, the alert, the default, or the guardrail that makes the class of failure impossible or at least loud.

---

## Produce the artifact

**Incident.** 14:02 UTC. Pager: `api-orders p99 > 2s`. Dashboards show CPU 31%, memory 40%, no errors, no deploy in six hours. Everything looks fine and everything is slow — the exact shape of incident the averages are worst at.

**Step 0 — stabilise vs diagnose.** Errors are zero, requests complete, it is slow rather than down. Impact real but bounded. Logged decision: **diagnose, do not restart.** A restart here would have cleared the evidence and fixed it for about eleven minutes.

**Step 1 — RED.**

```
$ curl -s localhost:9090/metrics | grep -E 'requests_total|request_duration'
http_requests_total{route="/orders",code="200"} 41022311   # rate ~900/s, normal
http_requests_total{route="/orders",code="5xx"} 12         # flat since yesterday
http_request_duration_seconds{quantile="0.5"}  0.031
http_request_duration_seconds{quantile="0.99"} 4.088
```

Rate normal, errors flat, **duration up** — and p50 fine at 31ms. That detail is the loudest thing on the page: *most requests are fast, some are catastrophically slow.* That is a queue, not a slow code path. Slow code moves p50 too.

**Step 2 — scope.** All eight pods, not one. Started 13:47 UTC — a ragged time, so not a cron or a cert. No deploy for six hours. So: not one bad box, not the clock, not a code change. Traffic ramped 600/s → 900/s at 13:45, two minutes before onset.

**Step 3 — container preamble.** `cpu.max` reads `200000 100000` (quota 200ms per 100ms period = 2.0 CPUs); `nproc` reads `64`, the host's core count. Discrepancy flagged in the log, not yet used. **Step 4 — errors first.** `dmesg -T | tail` shows one line: a veth rename from five days ago. The kernel is not complaining, so OOM, disk, and NIC are ruled out — worth exactly the four seconds it cost.

**Step 5 — saturation, before utilisation.**

```
$ cat /proc/pressure/cpu
some avg10=41.83 avg60=38.20 avg300=22.06 total=884203991
$ cat /proc/pressure/io
some avg10=0.04 avg60=0.03 avg300=0.05 total=2201933      # noise
```

There it is. For 41% of the last ten seconds something ready to run was waiting for CPU — on a box the dashboard calls 31% utilised. IO pressure is noise. **The constraint is CPU, and utilisation was never going to tell me.** avg300=22 against avg10=42 also dates the onset: worsening for about five minutes.

**Step 6 — the wrong hypothesis.** The traffic ramp pushed us into a slow downstream, the orders DB. It fits: timing lines up, 900/s is a lot, and "the database" is the answer to most incidents I have personally seen — which is exactly the recency bias I should distrust. Prediction, written before looking: *if the DB is the cause, our time-in-call is up and the DB's own p99 is up.*

```
$ curl -s localhost:9090/metrics | grep db_query_duration
db_query_duration_seconds{quantile="0.99"} 0.014      # 14ms, flat all week
$ ss -tanp | grep :5432 | awk '{print $1}' | sort | uniq -c
     18 ESTAB                                          # pool max 20, not exhausted
```

Prediction failed. Downstream p99 is 14ms and flat, the pool is not exhausted, and 14ms cannot produce a 4s p99 however many times you call it. **Hypothesis dead at 14:09Z**, logged with the command. This was the most useful 90 seconds of the incident: it removed the answer everybody in the channel was already confident about.

**Step 7 — back up a fork.** CPU pressure high, utilisation low. What makes a process wait for CPU without appearing busy? A process that is *not allowed to run*. Read the throttle counters twice, ten seconds apart, because the absolute number means nothing.

```
$ cat /sys/fs/cgroup/cpu.stat; sleep 10; cat /sys/fs/cgroup/cpu.stat
usage_usec 184002391 / nr_periods 21044 / nr_throttled 8817 / throttled_usec 41203994
---
usage_usec 185981204 / nr_periods 21144 / nr_throttled 8901 / throttled_usec 42897112
#                         +100 periods      +84 throttled      +1.69s frozen in 10s
```

**84 of 100 periods throttled.** A 100ms period frozen for its last 60ms adds 60ms to every request in flight, and with the pool oversubscribed some requests eat several periods in a row. That is the 4s tail, and it is invisible to utilisation because **a throttled process is not running, so it does not look busy. It looks idle and slow.**

**Step 8 — why burn the quota at 31% average CPU?** Because of the `nproc` discrepancy from step 3.

```
$ cat /proc/1/environ | tr '\0' '\n' | grep -i thread
DOTNET_ThreadPool_MinThreads=64      # sized from the HOST's nproc at image build
$ top -b -n1 -H -p 1 | grep -c 'TP Worker'
64                                   # 64 workers, all runnable, on 2.0 CPUs of quota
```

The chain, end to end: the pool was sized from `nproc`, which reports the host's 64 cores because `/proc/cpuinfo` is not cgroup-aware ([L09](./L09-namespaces-and-cgroups.md)); 64 runnable workers contend for 2.0 CPUs of quota; they burn the 200ms quota in the first ~40ms of each 100ms period; the cgroup freezes for the remaining 60ms; every in-flight request eats the stall; averaged over the period, utilisation reads ~31% and the box looks idle. The traffic ramp did not cause this — it *revealed* it. The misconfiguration shipped six hours ago and waited for enough concurrency to matter.

**The fix**, two changes, deliberately sequenced. First the real one — size the pool from the cgroup, not from `/proc`: `DOTNET_ThreadPool_MinThreads=2`, `DOTNET_ThreadPool_MaxThreads=8`, and `DOTNET_PROCESSOR_COUNT=2` (.NET honours `cpu.max`, but the env var was overriding it). Only then the mitigation: `cpu.max` → `400000 100000`, giving the burst the headroom it actually needs.

**The measurement that proves it**, 15 minutes after change 1 *alone*, at the same 900/s:

```
$ cat /sys/fs/cgroup/cpu.stat; sleep 10; cat /sys/fs/cgroup/cpu.stat
nr_periods 24401 / nr_throttled 8955
nr_periods 24501 / nr_throttled 8957   # 2 throttled per 100, down from 84
$ cat /proc/pressure/cpu
some avg10=3.12 avg60=8.44 avg300=19.90   # avg300 still carries the incident
$ curl -s localhost:9090/metrics | grep 'quantile="0.99"'
http_request_duration_seconds{quantile="0.99"} 0.084     # 4.088s -> 84ms
```

Throttled periods 84% → 2%. CPU pressure avg10 41.8 → 3.1. p99 4.088s → 84ms. Note that CPU *utilisation* barely moved: 31% → 34%. The signal that diagnosed this incident and the signal that proved the fix are the same one, and it is not the one on the dashboard.

### Step-by-step trace

| Fork | What I saw | Reasoning | Where it went |
|---|---|---|---|
| Stabilise or diagnose | Slow, not down; no errors | Impact bounded, so evidence beats 10 minutes of pain. A restart would have "fixed" it until the next ramp | **Diagnose.** Logged the choice |
| RED | p50 31ms, p99 4.1s, errors flat | p50 flat while p99 explodes = a queue, not slow code. Slow code moves p50 | Queue somewhere. Find the resource |
| Scope | All 8 pods, 13:47Z, no deploy | Not one bad box. Ragged time, so not cron/cert. No deploy = not code | A *condition*, not a change |
| Preamble + errors | `cpu.max` 2.0 CPUs vs `nproc` 64; `dmesg` clean | Discrepancy noted but not yet evidence — plenty of containers run fine like this. Kernel silent = no OOM, no disk reset, no NIC drop | Parked (it became the answer at step 8). Three rungs eliminated in 4 seconds |
| Saturation | CPU PSI some avg10=41.8, IO ~0 | 41% of wall time something queued for CPU, at "31% CPU". The averages lie; PSI does not | **CPU is the constraint.** Disk/IO dead |
| Hypothesis 1 | "It's the DB, the ramp pushed it over" | Plausible, and what the channel believed. Prediction written first: DB p99 up, time-in-call up | **KILLED.** DB p99 14ms flat, pool 18/20. 14ms cannot make 4s |
| Back up | Pressure high, utilisation low; then 84/100 periods throttled | What waits for CPU without looking busy? Something not *allowed* to run — that is throttling, by definition. Frozen 60ms of every 100ms explains the shape *and* the magnitude of the tail | Read `cpu.stat`, diffed over 10s. Cause found — now why burn quota so fast? |
| Root cause | 64 TP workers on 2.0 CPUs | Pool sized from host `nproc` (L09). The ramp revealed a six-hour-old misconfiguration; it did not cause it | Fix pool sizing, then quota |
| Proof | Throttled 84%→2%, p99 4.1s→84ms | One change, measured over a full interval. Utilisation moved 31%→34% and proved nothing | Diagnosis, not a story |

The fork that mattered was hypothesis 1 dying. It was the plausible one, it was the popular one, and it was wrong — and the only reason it died in 90 seconds instead of surviving to the retro is that it was stated as a *prediction* before the evidence was collected. That is the whole method in one move.

**The systemic fix is none of the above.** The one-line patch is `DOTNET_PROCESSOR_COUNT=2`. The fixes that matter: an admission check rejecting any pod whose thread-pool sizing exceeds its CPU limit; an alert on `nr_throttled/nr_periods > 5%` fleet-wide, which would have paged us at 13:00 when the misconfiguration shipped rather than at 14:02 when users found it; and a base image that reads the cgroup instead of `/proc`. We shipped all three. The env line prevents this incident. The alert prevents the next thirty.

---

## Pitfalls

**1. Restarting before snapshotting.**
**Symptom:** It recovered. Nobody knows why. It happens again Thursday and you start from zero.
**What happens:** The restart freed the heap, reset the counters, closed the fds, dropped the sockets, and killed the process holding the answer. You did not fix anything; you moved the incident into the future and paid for it twice.
**Fix:** `snapshot.sh` before every mitigation, copied off the box. Ten seconds. Make it a file in the image, not something you improvise at 3am. If the orchestrator will reap the pod, `kubectl debug` a copy first.

---

**2. Changing two things at once.**
**Symptom:** It works now. In the retro nobody can say which change did it, so both ship permanently.
**What happens:** You ran an experiment with two independent variables and one observation, which yields zero bits. You now carry a cargo-culted config line forever, and it will confound the *next* incident too.
**Fix:** One change, one full measurement interval, then the next. If the pressure to do both is real, do both — but write down that you did, and bisect afterwards when it is cheap.

---

**3. Trusting the dashboard's averages.**
**Symptom:** "CPU is at 31%, it can't be CPU." Four hours later, it was CPU.
**What happens:** Utilisation is a mean over a window and your workload is bursty. A cgroup frozen for 60ms of every 100ms averages to something comfortable. Gregg says this on the USE page itself: low averaged utilisation hides saturation from short spikes.
**Fix:** Read `/proc/pressure/*` before `top`. Read `cpu.stat` before believing any container's CPU number. Percentiles for latency, never means — a mean latency is a number about no user who has ever existed.

---

**4. The plausible-but-untested story.**
**Symptom:** A story explaining everything arrives in the first ten minutes, everyone relaxes, and it is wrong.
**What happens:** You generated one hypothesis, not three, and it was the one nearest your recent memory. Then you collected evidence while believing it — which is how confirmation bias actually operates: not by ignoring contrary evidence, but by never going to look for it.
**Fix:** Every hypothesis must predict an observation you have not yet made, written down *before* you look. "If it is the DB, downstream p99 is up." Then go look, and mean it.

---

**5. Reaching for `strace` on the hot path.**
**Symptom:** You attach `strace` to the struggling production process. It gets dramatically worse. Now you have two incidents.
**What happens:** `strace` uses `ptrace`, stopping the tracee twice per syscall and round-tripping through your tracer — a 10-100× slowdown on a syscall-heavy process. On something already at its limit, that is an outage you caused. Same for an unfiltered `tcpdump` onto a full disk. See [L08](./L08-observability-proc-strace-and-tracing.md).
**Fix:** Exhaust the free signals first — they are files. `/proc/<pid>/stack`, `wchan`, `status`, `ss`, PSI, and cgroup counters cost nothing. When you truly need dynamic tracing use eBPF (`bpftrace`, `bcc`), which runs in the kernel at a fraction of the cost. If it must be `strace`: filter hard, bound it, one process.

---

**6. Fixing the symptom and leaving the systemic cause.**
**Symptom:** The same incident, different service name, in six weeks.
**What happens:** You raised the memory limit. You did not ask why the limit was wrong, why nothing alerted before users did, or why the default lets anyone ship this. You fixed one instance of a class.
**Fix:** Every postmortem answers three questions beyond the patch: what *class* of failure is this; what alert would have caught it before a user did; what default or guardrail makes it impossible. The alert is usually worth more than the patch.

---

**7. Ignoring `dmesg`.**
**Symptom:** An hour profiling an app that the kernel OOM-killed, and said so, in a ring buffer, the whole time.
**What happens:** OOM kills, disk resets, accept-queue overflows, and link flaps are announced by the kernel to a buffer nobody reads because it is not in Grafana. Container-side it is worse: the kill has no application log at all, because SIGKILL cannot be caught, so the *absence* of a shutdown log is itself the signature.
**Fix:** `dmesg -T | tail` is line two of the checklist for a reason — errors before saturation before utilisation. Use `-T` or the timestamps are seconds-since-boot and useless for correlation. In a container you may need the host's `dmesg`, `kubectl get events`, or `memory.events`.

---

**8. Assuming it is your code when the host or a neighbour is the problem.**
**Symptom:** Two hours deep in a profiler. It was steal time. Or a co-tenant saturating the same NAT gateway.
**What happens:** Your mental model has a boundary at your process, so every explanation you generate lives inside it. But your container shares a kernel, a NIC, a disk, and a hypervisor with strangers ([L09](./L09-namespaces-and-cgroups.md)), and none of that appears in your flame graph.
**Fix:** "One box or all boxes" as step two, always. Check `st` in `vmstat` for hypervisor steal. Compare your cgroup's usage to its limit *and* to the host's totals — cgroup-limited and host-saturated are different diseases with opposite cures.

---

## Symptom → cause playbook

| Symptom | Likely cause | First command | Lesson |
|---|---|---|---|
| High load average, low CPU | Processes in **D-state** (uninterruptible IO sleep). Linux counts them in load, unlike other Unixes | `ps -eo state,pid,comm,wchan \| awk '$1~/D/'` then `cat /proc/<pid>/stack` | [L04](./L04-the-filesystem-inodes-links-and-mounts.md), [L02](./L02-processes-fork-exec-and-signals.md) |
| Container gone, exit 137, no logs | cgroup OOM kill. SIGKILL is uncatchable, so there is no shutdown log — the silence *is* the evidence | `cat /sys/fs/cgroup/memory.events`; `dmesg -T \| grep -i 'killed process'` | [L06](./L06-memory-page-cache-and-the-oom-killer.md) |
| p99 spikes, average CPU ~30% | **cgroup CPU throttling.** Frozen part of every period; a throttled process is not running, so it never looks busy | `cat /sys/fs/cgroup/cpu.stat` twice, 10s apart — diff `nr_throttled/nr_periods` | [L09](./L09-namespaces-and-cgroups.md) |
| Thread pool huge, quota tiny | Runtime sized its pool from `nproc`, which reports the **host's** cores — `/proc/cpuinfo` is not cgroup-aware | `nproc; cat /sys/fs/cgroup/cpu.max` — disagreeing by 10× is your bug | [L09](./L09-namespaces-and-cgroups.md) |
| `df` says full, `du` shows nothing | **Deleted-but-open** file. Link count 0, but an fd still pins the blocks — classic post-`logrotate` | `lsof +L1`, or `ls -l /proc/*/fd \| grep deleted` — restart the holder, do not chase the path | [L04](./L04-the-filesystem-inodes-links-and-mounts.md), [L03](./L03-file-descriptors-pipes-and-redirection.md) |
| `df` has space, writes fail `ENOSPC` | **Inodes** exhausted, not bytes. Millions of tiny files, usually a cache or session dir | `df -i` | [L04](./L04-the-filesystem-inodes-links-and-mounts.md) |
| Latency cliff at a round connection count | `RLIMIT_NOFILE` / `EMFILE` — out of fds, so `accept()` fails | `cat /proc/<pid>/limits`; `ls /proc/<pid>/fd \| wc -l` | [L03](./L03-file-descriptors-pipes-and-redirection.md) |
| Connection timeouts under load, app idle | **Accept queue overflow.** The app never accepted; the kernel dropped the SYN or the completed connection | `ss -ltn` (Recv-Q vs Send-Q on LISTEN); `nstat -az TcpExtListenOverflows` | [L07](./L07-networking-sockets-ports-and-dns.md) |
| Logs stop, but the process lives | stdio **fully buffered** when stdout is a pipe (not line-buffered as on a tty); or journald rate-limit; or the disk is full | `df -h` first, then `journalctl --disk-usage`, then `stdbuf -oL` or flush explicitly | [L03](./L03-file-descriptors-pipes-and-redirection.md) |
| Process will not die, even `kill -9` | **D-state.** SIGKILL is only delivered on return to userspace, and it never returns — stuck NFS, dead disk, kernel bug | `cat /proc/<pid>/stack`; `cat /proc/<pid>/wchan` — fix the IO, not the process | [L02](./L02-processes-fork-exec-and-signals.md) |
| Works locally, "not found" on a binary that exists | **musl vs glibc** (Alpine). The dynamic loader is missing, and the error names the *file*, not the loader | `ldd ./app` or `file ./app` — mismatch means rebuild for the target libc | [L01](./L01-the-unix-model-and-the-kernel-boundary.md) |
| Works locally, unreachable in the container | App bound to **127.0.0.1**, which in a network namespace is the container's own loopback and nobody else's | `ss -ltnp` — bind `0.0.0.0`, not localhost | [L07](./L07-networking-sockets-ports-and-dns.md), [L09](./L09-namespaces-and-cgroups.md) |
| Works locally, `EACCES` in the container | **uid mismatch** between the image user and a mounted volume's owner; or a dropped capability | `id; ls -ln /mount; capsh --print` | [L05](./L05-users-groups-and-capabilities.md) |
| Intermittent slow requests, network clean | **DNS.** Default 5s resolver timeout; `ndots:5` in Kubernetes turns one lookup into five | `cat /etc/resolv.conf`, time a lookup, `dig +trace` | [L07](./L07-networking-sockets-ports-and-dns.md) |
| Memory "leak" that is page cache | `free` shows little free, but **`available` is the number that matters** — cache is reclaimable and is not "used" | `free -m` (read `available`); `cat /proc/meminfo` | [L06](./L06-memory-page-cache-and-the-oom-killer.md) |
| Whole VM slow, cgroups clean | Hypervisor **steal** — a neighbour is taking your CPU. Not yours to fix, but yours to identify | `vmstat 1`, read the `st` column | [L09](./L09-namespaces-and-cgroups.md) |
| Starts at a round-numbered time, no deploy | Clock-caused, not human-caused. A **cron** (backup, rotation, index rebuild) if periodic; a **certificate or token expiry** if it is a one-way cliff | `systemctl list-timers`; `crontab -l`; `openssl s_client -connect host:443 \| openssl x509 -noout -dates` | [L02](./L02-processes-fork-exec-and-signals.md), [L07](./L07-networking-sockets-ports-and-dns.md) |

---

## Coming from Windows

Start with what is not different, because the honest answer is: almost nothing. The method is identical. Errors before saturation before utilisation. Stabilise vs diagnose. One change at a time. Predict before you look. You have been doing this in Visual Studio and PerfView already, and nothing about the kernel underneath changes the epistemology of debugging. The tools map cleanly, and knowing the map is most of the transfer:

| Windows | Linux |
|---|---|
| Perfmon counters / Task Manager | `/proc`, `vmstat`, `sar`, `pidstat`, `top`, `htop` |
| Process Explorer (handles, threads) | `lsof`, `ls /proc/<pid>/fd`, `top -H` |
| Process Monitor | `strace`, `bpftrace`, `fatrace` |
| Resource Monitor disk tab | `iostat -xz 1`, `iotop`, `biolatency` |
| `netstat` / TCPView | `ss -tanp`, `nstat` |
| WPA / ETW, PerfView | `perf record` + FlameGraph, eBPF |
| Event Viewer | `dmesg`, `journalctl` — but see below |
| WinDbg + a full dump | `gdb` + a core, `dotnet-dump`, `jcmd` |

Four differences worth naming, because they change behaviour rather than vocabulary.

**You often get one shot.** On Windows the deep habit is: it crashed, grab the dump, restart the service, debug at leisure with a real debugger and full symbols. The dump makes restarting cheap, so restarting first is *correct* there. On a Linux box — especially a container — you frequently have no dump, no debugger, no symbols, and an orchestrator that will delete the pod in thirty seconds. The evidence is a set of text files that exist only while the process does. That is why "snapshot before you restart" matters far more here. The Windows instinct is not wrong; it just carries an assumption (the dump will be there) that does not hold.

**There is no Event Viewer to fall back on.** On Windows, when you have no idea, you open Event Viewer and something usually confesses. The nearest equivalents here are `dmesg` and `journalctl`, and they are much narrower — `dmesg` is the *kernel's* ring buffer only, and your app's logs are wherever you sent them. Nothing correlates them for you. This cuts both ways: less is handed to you, but `/proc` exposes far more of the kernel's actual state than Windows ever will, in files you can `cat`. The information is there; you must know its name.

**In a container you may not even have a shell.** A distroless or scratch image has no `bash`, no `ps`, no `ss`, no `cat`. `kubectl exec` fails and you feel blind. The state still exists — it is in the kernel, and the kernel is shared. Reach it from the host, or with `kubectl debug` / `docker run --pid=container:X` to attach a debug container into the same namespaces, or by reading `/proc/<pid>/*` from the host where the pid differs but the process is the same one ([L09](./L09-namespaces-and-cgroups.md)). The absence of a shell is an inconvenience, not a wall — but only if you know the state was never in the shell to begin with.

**Root is not Administrator, and `/proc` may be lying.** Two habits to unlearn together. Root is a *set of capabilities* you can hold subsets of ([L05](./L05-users-groups-and-capabilities.md)), so "run it as root" is neither the fix nor the same question. And the box's self-report is untrustworthy in a way Windows never trained you for: `nproc` and `free` in a container answer about the host. On Windows, Task Manager tells you about the machine you are on. Here, the machine you are on is a story the mount table is telling you.

---

## Terms used

- **USE method** — Gregg's resource sweep: for every resource check **U**tilisation, **S**aturation, **E**rrors, errors first. Finds ~80% of server issues; finds resource bottlenecks, not logic bugs.
- **RED method** — the service sweep: **R**ate, **E**rrors, **D**uration, per endpoint. Wilkie's simplification of the four golden signals (latency, traffic, errors, saturation — Google SRE), minus saturation, on the theory USE covers it.
- **Utilisation** — average fraction of an interval a resource was busy. A mean, therefore blind to bursts. The most over-trusted number in production. **Saturation** — work that exists but cannot be serviced, and queues. The thing that becomes latency, and it leads utilisation as an indicator, sometimes by hours.
- **PSI (Pressure Stall Information)** — `/proc/pressure/{cpu,memory,io}`, kernel 4.20+, plus per-cgroup `cpu.pressure` etc. under cgroup v2. `some` = at least one task stalled; `full` = all non-idle tasks stalled. `avg10/60/300` percentages, `total` in microseconds. Direct saturation measurement.
- **60-second checklist** — Gregg and the Netflix perf team's opening sweep: `uptime`, `dmesg -T | tail`, `vmstat 1`, `mpstat -P ALL 1`, `pidstat 1`, `iostat -xz 1`, `free -m`, `sar -n DEV 1`, `sar -n TCP,ETCP 1`, `top`. Its value is what it rules out.
- **Load average** — on Linux, runnable **plus uninterruptible (D-state)** tasks, 1/5/15-minute EWMAs. The D-state inclusion is why high load with idle CPU means IO, not CPU.
- **D-state (uninterruptible sleep)** — blocked in the kernel on IO, cannot be signalled, `kill -9` does nothing. Counts toward load. `/proc/<pid>/stack` says where. **Steal time (`st`)** — a different beast: CPU the hypervisor gave to someone else, a neighbour problem rather than a you problem, invisible from inside your cgroup.
- **cgroup throttling** — CFS bandwidth control: burn your `cpu.max` quota within a period and you are frozen until the next one. Counted in `cpu.stat` as `nr_periods`, `nr_throttled`, `throttled_usec`. Invisible to utilisation.
- **Exit 137** — `128 + 9` = SIGKILL. In a container, almost always the cgroup OOM killer. Uncatchable, so no shutdown log — the silence is the signature. **Evidence-destroying operation** — any mitigation (restart, rollback, failover, scale-out) that removes the state explaining the fault. Snapshot first.
- **Differential diagnosis** — enumerating what changed (deploy, config, traffic, neighbour, cert, cron, something filling linearly) rather than reasoning forward from symptoms.
- **Blameless postmortem** — a write-up treating the failure as systemic rather than personal, on the grounds that fear suppresses the reporting you need to improve. Google SRE, Ch. 15.

---

## Going deeper

### Immediately relevant
- Write `snapshot.sh`, put it in your base image, and *rehearse it* — run it against a healthy container today and read every file it produces. What you cannot interpret while calm you will not interpret at 3am.
- Reproduce the worked incident on purpose: `docker run --cpus=2` a service whose thread pool reads `nproc` on a many-core host, load it, and watch `nr_throttled` climb while `top` reports a comfortable number. Seeing the dashboard lie to you once beats reading this section.
- Take your last real incident and write the ruled-out list you did not write at the time. Notice how many rungs you skipped, and on the strength of what.
- Diff `/proc/pressure/cpu`'s `total` across a 10-second window during your worst traffic hour, and compare it to your CPU utilisation graph for the same window. Decide which one you will alert on.

### Variations worth building
- An alert on `nr_throttled/nr_periods > 5%` fleet-wide. The single highest-value alert most container shops do not have: it pages you at misconfiguration time instead of user-pain time.
- A PSI-based saturation alert per cgroup, *replacing* a CPU-utilisation alert. Run both for a month and count how often utilisation was right and pressure was wrong.
- A `bpftrace` one-liner answering the question your last incident could not — off-CPU time by stack, or syscall latency by process. Build it while calm; it is useless as something you learn mid-outage.
- A "what changed" endpoint joining deploys, flag flips, cert expiries, and cron schedules on one timeline. Step 3 of the workflow is manual for most teams and should not be.

### Further reading
- [The USE Method — Brendan Gregg](https://www.brendangregg.com/usemethod.html) — the source. Read the Linux checklist specifically; the caveat about averaged utilisation hiding spikes is the sentence this lesson is built on.
- [Linux Performance Analysis in 60,000 Milliseconds — Netflix Tech Blog](https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55) — the ten commands with the reasoning for each. Written in 2015, still correct; add PSI and the cgroup files yourself.
- [PSI — Pressure Stall Information (kernel docs)](https://docs.kernel.org/accounting/psi.html) — authoritative on `some` vs `full` and the field semantics. Short, and it will change what you alert on.
- [Google SRE Book, Ch. 12: Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/) — the hypothesis-and-test loop and the explicit naming of the mitigate-first tradeoff. The closest thing to a canonical text on the method.
- [Google SRE Book, Ch. 6: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) — the four golden signals, from which RED descends; Ch. 15, [Postmortem Culture](https://sre.google/sre-book/postmortem-culture/), is why blameless is an engineering decision about information flow rather than a kindness.
- [Unthrottled: Fixing CPU Limits in the Cloud — Indeed Engineering](https://engineering.indeedblog.com/blog/2019/12/unthrottled-fixing-cpu-limits-in-the-cloud/) — the throttling incident from the worked example at fleet scale, including the kernel bug they found and fixed.
- [Control Group v2 (kernel docs)](https://docs.kernel.org/admin-guide/cgroup-v2.html) — the authority on `cpu.max`, `cpu.stat`, `memory.max`, `memory.events`. Read it once and stop guessing at field units.
- [Linux Performance — Brendan Gregg](https://www.brendangregg.com/linuxperf.html) — the index of tools diagrams and checklists; the [eBPF tools map](https://www.brendangregg.com/ebpf.html) and [bpftrace](https://github.com/bpftrace/bpftrace) are where you go when the free signals run out (kernel 5.4+ with BTF, which any current distro gives you).

### Where this ladder leaves you

Ten lessons in, you have a real mental model. You know the kernel boundary and that a syscall is the only door through it. You know a process, a file descriptor, an inode, a page, a socket, a namespace, and a cgroup are each a specific object with specific rules — and you know which of them your container is lying to you about. And you now have a method that turns all of it into an ordered sweep instead of a memory test. That is more than most people carry, and it is enough to make you useful in an incident channel rather than a spectator in one.

Be clear-eyed about what it is not. This guide gives you the model and the procedure. It does not give you the reps. What separates someone who has read this from someone who has carried a pager for three years is not knowledge — it is having been wrong, at 3am, in front of people, and having watched a confident hypothesis die against a counter that did not care how sure you were. That builds a calibration prose cannot, which is why the worked example includes a failed hypothesis: that part is the job, you cannot skip to the end of it, and you should not claim to have. If someone asks how much production Linux you have run, the honest answer is the honest answer — understanding the model and having operated systems for years are different things, and the gap is exactly what the question is probing. The good news is that this model makes your reps count for much more when you get them: you will read the evidence instead of pattern-matching against three anecdotes, and you will learn from an incident rather than merely survive it. That compounds faster than the alternative.

For the next layer up, go where your boxes actually live: [`../../docker/_index.md`](../../docker/_index.md) for what an image, a layer, and a build cache really are on top of [L04](./L04-the-filesystem-inodes-links-and-mounts.md) and [L09](./L09-namespaces-and-cgroups.md); [`../../kubernetes/_index.md`](../../kubernetes/_index.md) for the scheduler, limits, probes, and the eviction machinery that turns L06 and L09 into pager duty. The rest of the guides are indexed at [`../../_index.md`](../lessons/../_index.md), and [`./_index.md`](../_index.md) has the full lesson list if you want to pull on a thread — L06 and L09 repay a second reading most, because they sit under nearly every row of that playbook table.
