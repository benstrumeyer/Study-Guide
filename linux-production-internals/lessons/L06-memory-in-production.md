# Memory in Production

> Linux hoards free RAM as cache on purpose — unused memory is wasted memory, and "available" is the only number that tells the truth.

**Tier:** Rung 6 — The Memory Realist
**Lesson handle:** *Linux hoards free RAM as cache on purpose — unused memory is wasted memory, and "available" is the only number that tells the truth.*

---

## Intuition

Picture a restaurant kitchen at the end of a busy lunch rush. The walk-in fridge is packed — not because the kitchen hoards food, but because prepped ingredients sitting in the fridge are cheaper to grab than driving to the supplier every time an order comes in. A line cook glancing at the fridge and yelling "we're almost empty, we have no room for tonight's delivery!" would be wrong twice over: the fridge isn't full of things nobody can touch, and clearing it out to make the shelves look emptier would only mean re-buying everything tomorrow at a worse price. The kitchen manager doesn't ask "how much empty shelf space is there right now" — she asks "how much of what's on those shelves can I evict in thirty seconds if a big order comes in." That second number is the only one that predicts whether tonight's rush causes a problem.

Linux runs the same kitchen. Every time your process reads a file, the kernel keeps a copy of those disk blocks in RAM — the **page cache** — on the theory that you, or the next process, will probably want them again soon, and RAM is a thousand times faster than disk. That cache isn't a leak, isn't "used" in any sense that should worry you, and isn't idle: it's food in the walk-in, ready to be evicted the instant something more important needs the shelf. A box that reports 400MB "free" and 13GB "buff/cache" is not a box on the edge of an outage. It's a box running exactly as designed — RAM that isn't holding your data is RAM the kernel considers wasted, so it fills the rest with whatever disk blocks were touched most recently.

The operator who panics at the `free` column and starts `sync; echo 3 > /proc/sys/vm/drop_caches` in production is the line cook clearing the walk-in to impress an inspector — and then tomorrow's rush is slower because everything has to be re-fetched from the supplier (disk) instead of grabbed off the shelf (cache). The operator who's earned this rung reads a different column, understands *why* it exists, and only starts worrying when that column — not the misleading one — gets small. And when memory genuinely runs out, this rung is also about knowing exactly what happens next: not a graceful error, not a polite retry, but a kernel process — the OOM killer — walking into the kitchen and picking someone to fire, on purpose, because the alternative (the whole restaurant seizing up) is worse.

## What's actually happening

### Virtual memory vs RSS: the map and the territory

Every process on Linux believes it has its own private, enormous address space — on a 64-bit system, conceptually up to 128TB of user-space addresses to play with. That's the map. It is almost entirely fiction. The map is a table of promises: "if you ever touch this address, I'll figure out where the real data lives." The actual physical RAM a process is using right now — the territory — is a much smaller number called the **Resident Set Size (RSS)**.

`/proc/<pid>/status` reports both, and the gap between them is normal, not alarming:

```
$ cat /proc/9142/status | grep -E "VmSize|VmRSS|VmSwap"
VmSize:  3145728 kB
VmRSS:     412896 kB
VmSwap:         0 kB
```

That's a process with a 3GB virtual address space (`VmSize`) but only 403MB actually resident in physical RAM (`VmRSS`). This is completely ordinary for a JVM or a Node process that memory-maps large files, reserves address space for a heap it hasn't fully touched yet, or links in shared libraries counted once per library but mapped into every process that uses them. A JVM reporting "30GB VIRT" in `top` is very often fine — it reserved that address space up front for heap flexibility and garbage-collector bookkeeping; it hasn't necessarily touched anywhere near 30GB of physical pages. The number that tells you what's actually costing you RAM is RSS, not VIRT — and even RSS double-counts shared library pages across every process mapping them, which is why summing RSS across `ps aux` and comparing it to `free`'s total will never quite add up.

### Page faults: how virtual becomes real

The mechanism that turns a virtual address into a physical page is the **page fault** — not a bug, a normal part of how memory works on every modern OS. When a process touches a virtual address for the first time, the CPU's memory management unit finds no physical page mapped there yet and traps into the kernel. The kernel then does one of two things:

- **Minor fault**: the kernel needs to map a physical page, but the data is already somewhere accessible — a copy-on-write page shared with the parent after `fork()`, or a page already sitting in the page cache from an earlier read. This is cheap: no disk I/O, just kernel bookkeeping to wire up the page table entry.
- **Major fault**: the data genuinely isn't in RAM anywhere and has to be pulled from disk — a fresh mmap'd file region nobody's touched, or (in the worst case) a page that got swapped out and now has to be swapped back in. This is expensive: it means an actual disk read sits between the process and the instruction it was trying to execute.

A process that's mostly taking minor faults is warming up normally or benefiting from copy-on-write. A process suddenly taking a burst of major faults is either reading cold data off disk for the first time at scale, or — far more ominously — thrashing against swap. `ps` and `/proc/<pid>/stat` both expose fault counters, and a rising major-fault rate on a process that used to be quiet is one of the clearest early-warning signs that memory pressure has turned into an active problem, before load average or `%wa` even move.

### The page cache and why `free` lies to you

This is the crux of the whole rung. Linux treats unused RAM as a missed opportunity. Every block read from disk gets cached; every block written gets buffered before it's flushed. Over time, on a box that's been up for more than a few minutes, nearly all "free" RAM migrates into this cache, because the kernel would rather have *something* useful sitting there than nothing.

```
$ free -h
              total        used        free      shared  buff/cache   available
Mem:           15Gi       2.1Gi       412Mi       128Mi        13Gi        12Gi
Swap:         2.0Gi          0B       2.0Gi
```

Five columns, and three different stories depending which one you read:

- **`used`** (2.1Gi) — RAM actually allocated to running processes' RSS. This is closer to "your workload's real footprint" than any other column here.
- **`free`** (412Mi) — RAM touched by *nothing at all*, not even cache. This is the number that panics people, and it is almost always the wrong number to look at. A healthy long-running box drives this toward zero on purpose, because the kernel is filling every spare page with cache.
- **`buff/cache`** (13Gi) — page cache (file data) plus buffers (block-device metadata). This is the walk-in fridge: reclaimable on demand, evicted first before anything painful happens.
- **`available`** (12Gi) — the kernel's own estimate of how much memory a *new* application could get without triggering swap, accounting for how much of `buff/cache` is realistically reclaimable right now. This is the column that answers the only question that actually matters: "if something asks for a gigabyte right now, does it get it instantly, or does something bad happen?"

Read this row honestly: `free` says 412Mi and looks like an emergency. `available` says 12Gi because nearly all of that 13Gi of buff/cache is reclaimable on demand — the kernel can drop clean cache pages instantly, no writeback needed, the moment a process asks for that RAM. The box is not in trouble. It's doing exactly what a well-tuned kernel does with spare capacity.

The corollary: the metric worth alerting on is `available`, trending toward zero, not `free`, which is *supposed* to be small. A dashboard that pages someone because "free memory" dropped below 10% on a box that's been up for a week is a dashboard measuring the wrong thing, and it will train your team to ignore pages — the worst outcome an alert can produce.

### `/proc/meminfo`: where `free` gets its numbers from

`free` is, like everything else in this guide's tradition, just a formatted read of `/proc`:

```
$ cat /proc/meminfo | head -12
MemTotal:       16394812 kB
MemFree:          421904 kB
MemAvailable:   12583212 kB
Buffers:          891204 kB
Cached:         12204416 kB
SwapCached:            0 kB
SwapTotal:        2097148 kB
SwapFree:         2097148 kB
Active:          8214880 kB
Inactive:        5340112 kB
Active(file):    6902104 kB
Inactive(file):  5124880 kB
```

`MemAvailable` is computed by the kernel itself, not derived by `free` after the fact — it's the kernel's own reclaim estimate, factoring in how much of `Cached` and reclaimable slab is actually free-able without stalling anything. `Active` vs `Inactive` split working-set pages the kernel thinks are in real use from pages that are candidates for reclaim soon — the kernel's own LRU-style aging of the cache, deciding what to evict first when the pressure does eventually arrive.

### Overcommit and why the OOM killer exists

Here's the design decision that makes all of this necessary. When a process calls `malloc()` or a JVM reserves heap, the kernel — by default — does *not* guarantee that physical RAM backs every byte of that allocation. It hands back a virtual address range and a promise, on the reasonable bet that most processes never touch every page they allocate (a JVM reserving 30GB of virtual heap and touching 4GB is the norm, not the exception). This is **overcommit**: the kernel lets the sum of all allocations across all processes exceed physical RAM plus swap, because in practice it almost never has to make good on all of them at once.

But sometimes it does. Enough processes touch enough of what they allocated, page cache can only be squeezed so far, and swap — if it exists — fills too. At that point the kernel has made a promise it cannot keep to *someone*, and it has exactly one honest move left: kill a process to free its memory immediately, rather than let every process on the box grind to a halt fighting over the last few pages. That's the **OOM killer** — not a bug, not a crash, a deliberate last-resort mechanism that exists *because* overcommit exists. Overcommit without an OOM killer would mean the kernel occasionally lies with no recovery plan; the OOM killer is the recovery plan.

### `oom_score` and who dies

The OOM killer doesn't pick a victim at random. Every process has an `oom_score` — the kernel's live-computed badness rating, weighted heavily by how much RAM the process is actually using (RSS-driven, roughly proportional to the process's share of total memory), with root and privileged processes given some protection. You can read it directly:

```
$ cat /proc/9142/oom_score
127
```

And you can bias it, per process, without changing how much memory it's allowed to use — via `oom_score_adj`, a range from -1000 (never kill this, effectively immune) to +1000 (kill this first, always):

```
$ cat /proc/9142/oom_score_adj
0
$ echo -500 > /proc/9142/oom_score_adj
```

This is the deliberate, calm-Tuesday-afternoon decision the tools guide points at: decide *in advance* which processes must survive memory pressure — usually the process actually serving traffic, or a small critical daemon — and which are safe to sacrifice, rather than discovering the kernel's priorities for the first time during an incident. A database connection pooler you can restart cleanly is a fine sacrifice; the primary app process holding thousands of live connections is not.

### Reading the verdict

When the OOM killer fires, it doesn't fail silently — it writes its reasoning straight into the kernel log, because this is the single most consequential decision the kernel makes about your workload, and it wants a record:

```
$ dmesg | grep -i "killed process"
[123456.789] Out of memory: Killed process 4821 (node) total-vm:2048000kB, anon-rss:1523200kB, oom_score_adj:0
```

`total-vm` and `anon-rss` here are exactly the VmSize/VmRSS pair from `/proc/<pid>/status`, captured at the moment of death — read them the same way: `total-vm` is the map, `anon-rss` is the anonymous (non-file-backed) memory actually resident, which is the number that mattered to the kill decision. `oom_score_adj:0` tells you this process had no special protection — the default. If your critical process shows up here with `oom_score_adj:0`, that's the fix, not a mystery: it should have been biased negative before the incident, not after.

Persist this log off-box before the crash, not after. A container that gets OOM-killed and then restarted or rescheduled takes its `dmesg` buffer to the grave with it — the only surviving evidence of *why* something died is whatever you shipped out before it happened.

### Swap and swappiness: the honest tradeoff

Swap is disk space the kernel can use as an overflow for RAM — pages that haven't been touched recently get written out to make room for pages that have. The production debate about swap isn't "on or off," it's "what do you want to happen under pressure, and how fast." Swap present and used heavily means requests that touch swapped-out memory now pay disk-read latency instead of RAM-read latency — often two to three orders of magnitude slower per access, and if it's happening across a large working set, indistinguishable from the box being nearly dead: high load average, terrible p99 latency, low CPU utilization because everything's blocked on I/O. No swap at all means the only release valve when memory runs out is the OOM killer — a hard, sudden, but *fast and bounded* failure instead of a slow, mysterious, unbounded one.

`vm.swappiness` (0–100) tunes how aggressively the kernel prefers reclaiming page cache versus swapping out anonymous memory when the two compete for eviction; a low value tells the kernel to hang onto anonymous pages and reclaim cache first, favoring latency over cache hit rate. There's a real, defensible production position — many latency-sensitive services run with swap disabled entirely, on the reasoning that a fast, visible OOM kill and restart is a better failure mode than a slow, silent swap death that pages an on-call engineer with "everything is fine except nothing responds." Others keep a small swap file specifically as a buffer against a transient spike, accepting occasional latency blips in exchange for avoiding a kill. Both are legitimate; what's not legitimate at this rung is having no position at all and discovering the tradeoff live during an incident.

### The full picture, end to end

```mermaid
flowchart TD
    A["Process calls malloc/mmap"] --> B["Kernel grants virtual address range<br/>(overcommit — no RAM reserved yet)"]
    B --> C["Process touches the memory"]
    C --> D{"Page already resident?"}
    D -->|"yes, shared or cached"| E["Minor fault<br/>(cheap: wire up page table)"]
    D -->|"no, must come from disk"| F["Major fault<br/>(expensive: real disk I/O)"]
    E --> G["Physical page mapped, RSS grows"]
    F --> G
    G --> H{"System memory pressure?"}
    H -->|"low"| I["Page cache keeps growing<br/>(unused RAM becomes cache)"]
    H -->|"rising"| J["Kernel reclaims clean cache pages first<br/>(instant, no writeback needed)"]
    J --> K{"Reclaim enough?"}
    K -->|"yes"| I
    K -->|"no, and swap exists"| L["Swap out cold anonymous pages<br/>(slow: disk-speed access on next touch)"]
    K -->|"no, and swap exhausted or absent"| M["OOM killer selects victim by oom_score"]
    M --> N["SIGKILL victim, verdict logged in dmesg"]
```

*Overcommit is the promise; page faults are how the promise gets paid; reclaim and swap are the stalling tactics; the OOM killer is what happens when the kernel runs out of stalling tactics.*

The order in that diagram is the whole rung condensed into one shape: cache is evicted before swap is touched, and swap is exhausted before anyone dies. If you understand why the kernel insists on that order — cheap and reversible first, expensive and slow second, irreversible last — you understand why panicking at a small "free" number skips five steps of a process that's actually working exactly as intended.

## The workflow (copy this)

This is the sequence a staff-level operator actually runs, top to bottom, when memory is the suspected problem — each step answers a specific question before moving to the next.

**1. Is this box actually under memory pressure, or does it just look that way?**

```
$ free -h
              total        used        free      shared  buff/cache   available
Mem:           15Gi       9.8Gi       210Mi        64Mi        5.0Gi       4.2Gi
Swap:         2.0Gi        1.1Gi       0.9Gi
```

Read `available`, not `free`. Here `available` is 4.2Gi on a 15Gi box — tighter than the earlier example, but not yet an emergency. The swap line matters too: `1.1Gi` used out of `2.0Gi` means the kernel has already reached for swap once, which is a real signal worth investigating even if nothing has died yet.

**2. Confirm at the source, not the summary.**

```
$ cat /proc/meminfo | grep -E "MemAvailable|SwapFree|Active\(file\)|Inactive\(file\)"
MemAvailable:    4402816 kB
SwapFree:          921600 kB
Active(file):    2841200 kB
Inactive(file):  2158896 kB
```

If `free` and `/proc/meminfo` disagree, or `free` isn't installed on a stripped container image, this is ground truth — read it directly.

**3. Who's actually holding the memory?**

```
$ ps aux --sort=-rss | head -6
USER   PID  %CPU %MEM    VSZ   RSS TTY STAT START TIME COMMAND
app   4821   3.2 61.4 2048000 1523200 ?  Sl   09:12 4:21 node server.js
app   3390   0.4  8.1 1155000 202400 ?   Sl   09:12 0:44 node worker.js
root   512   0.0  0.3   45200   9800 ?   Ss   Aug06 0:02 systemd-journald
```

RSS in kB, sorted descending — this is the fastest way to name the process actually driving the pressure before you go any deeper on it specifically.

**4. Confirm on the specific process: virtual vs resident, and whether swap has touched it.**

```
$ cat /proc/4821/status | grep -E "VmSize|VmRSS|VmSwap"
VmSize:  2048000 kB
VmRSS:   1523200 kB
VmSwap:    18432 kB
```

`VmSwap` non-zero on your top process is the confirmation that pressure has already crossed from "cache getting squeezed" into "your workload's own memory is being swapped out" — a strictly worse place to be than step 1 suggested on its own.

**5. Is this a leak in progress, or a stable high-water mark?** Sample the same file again a minute later and diff it.

```
$ cat /proc/4821/status | grep VmRSS; sleep 60; cat /proc/4821/status | grep VmRSS
VmRSS:   1523200 kB
VmRSS:   1601408 kB
```

RSS climbing steadily across samples with no corresponding traffic increase is a leak in progress, not a stable working set — different problem, different fix (a redeploy buys time; a leak needs a root cause).

**6. Has the kernel already made a decision about this?** Always check before theorizing further — the kernel may have already told you what happened.

```
$ dmesg -T | grep -i -E "killed process|invoked oom-killer"
[Thu Aug  7 08:41:02 2026] node invoked oom-killer: gfp_mask=0x140cca(GFP_HIGHUSER_MOVABLE), order=0, oom_score_adj=0
[Thu Aug  7 08:41:02 2026] Out of memory: Killed process 4790 (node) total-vm:2048000kB, anon-rss:1498000kB, oom_score_adj:0
```

If a kill already happened, you're not diagnosing a live risk anymore — you're doing forensics on a completed one, and the PID in this log (4790, not today's 4821) tells you this has happened before and the replacement process is heading the same direction.

**7. Decide: reclaim will handle it, swap is the concern, or the OOM killer is imminent — and act accordingly.** If step 1's `available` is comfortable and step 4's `VmSwap` is zero, there's no action beyond monitoring the trend from step 5. If swap is actively growing, the workflow's job is done — the fix is capacity (more RAM), a leak fix, or a deliberate `oom_score_adj` decision for which process should die first, not another round of tool-hopping.

## Produce the artifact

The artifact for this rung is a short, honest incident note — the kind a staff engineer writes *while* triaging, not after, because it forces the discipline of reading the right column before reacting. Fill in real numbers from your own box (or the transcripts above if you're practicing) in this shape:

```
MEMORY TRIAGE — <hostname> — <timestamp>

1. free -h available column: ___Gi  (the only number that gates action)
2. Swap used:                ___Gi  (zero and steady = fine; rising = escalate)
3. Top RSS process:          <name>, ___MB RSS, VmSwap ___KB
4. RSS trend over 60s:       stable / climbing (+___MB)
5. dmesg OOM verdicts (last 1h): none / <PID> <name> at <time>
6. oom_score_adj on the process that MUST survive: ___ (should be negative if not default)
7. Verdict: cache pressure only (no action) /
            approaching swap (watch) /
            actively swapping (capacity or leak fix needed) /
            already OOM-killed (root-cause the RSS growth, not the kill itself)
```

Fill that out on a real or example box and you have produced the artifact: a document that proves you read `available` instead of `free`, checked the source file when the summary was ambiguous, distinguished a stable high-water mark from a leak, and consulted the kernel's own verdict before theorizing past it. That's the rung, on paper.

## Pitfalls

**Panicking at `free` instead of reading `available`.** This is the pitfall the entire rung exists to correct. `free` column near zero on a box that's been up more than a few minutes is the *expected* steady state, not a symptom. Running `drop_caches` in production to make the `free` number look better doesn't free anything meaningful — it evicts a working cache and makes the next round of reads slower, trading a cosmetic dashboard fix for a real performance regression.

**Confusing VIRT/VmSize with actual memory pressure.** A process reporting tens of gigabytes of virtual size is not automatically a process in trouble. JVMs, Go runtimes, and Node all reserve address space liberally. RSS is the number that costs you physical RAM; VmSize is closer to a reservation than a bill.

**Treating a major-fault burst or a `VmSwap` uptick as noise.** These are the earliest honest signals of real pressure, showing up before load average or `%wa` move meaningfully. Waiting for the OOM killer to confirm the problem means you've already lost the window where a calm fix (scale up, restart the leaking process, adjust `oom_score_adj`) was still an option.

**Discovering `oom_score_adj` defaults during the incident.** Every process starts at `oom_score_adj: 0` unless someone deliberately set it otherwise. If the process that must survive a memory crunch has never been biased, the OOM killer will judge it purely by RSS share like everything else — which very often means it's the largest, most important process on the box that gets picked first, precisely because it's doing the most work.

**Not persisting `dmesg` off-box.** A container that gets OOM-killed and rescheduled takes its kernel log with it. Without shipping logs somewhere durable before the crash, "why did this die" becomes an unanswerable question the moment the container is gone — you're left inferring cause from symptoms instead of reading the kernel's own stated reasoning.

**Treating "no swap configured" and "swap thrashing" as the same failure mode.** They are opposite problems with opposite fixes. A box with no swap fails fast and loud (OOM kill, clear log entry, clear restart). A box thrashing on swap fails slow and quiet (rising latency, high load, low CPU, no crash, no obvious log line) — often mistaken for "the database is slow" or "the network is flaky" for far longer than it should be, because nothing actually died to point the finger at memory.

**Assuming a runtime inside a container sees the container's memory, not the host's.** This is this rung's preview of Rung 8: a JVM or Node process that autosizes its heap off `/proc/meminfo` may be reading the *host's* total RAM, not the cgroup's `memory.max`, and will happily configure itself to use far more than it's actually allowed — setting up its own OOM kill before the workload even gets busy. The full mechanism is Rung 8's territory; the memory-realist habit to carry forward is simply: never trust a runtime's self-reported memory config without checking what ceiling it's actually running under.

## Terms used

- **Virtual memory / VmSize** — the address space a process believes it has; mostly promises, not physical RAM.
- **RSS (Resident Set Size) / VmRSS** — the physical RAM a process is actually using right now; the number that matters for pressure, not VmSize.
- **Page fault** — the trap that occurs when a process touches a virtual address with no physical page mapped yet.
- **Minor fault** — a page fault resolved cheaply, without disk I/O (shared page, already-cached data).
- **Major fault** — a page fault that requires an actual disk read; expensive, and a rising rate is an early pressure signal.
- **Page cache** — disk data the kernel keeps in RAM for reuse; the majority of `buff/cache` in `free`'s output; reclaimed first under pressure.
- **`available`** — `free`'s honest column: how much memory a new allocation could get right now without triggering swap, accounting for reclaimable cache.
- **Overcommit** — the kernel's default policy of allowing total virtual allocations to exceed physical RAM plus swap, on the bet most allocations are never fully touched.
- **OOM killer** — the kernel mechanism that kills a process to reclaim memory when reclaim and swap can no longer satisfy demand; a deliberate last resort, not a crash.
- **`oom_score` / `oom_score_adj`** — the kernel's live badness rating driving OOM victim selection, and the per-process bias (-1000 to +1000) an operator can set in advance.
- **Swap** — disk space used as RAM overflow; a real production tradeoff between slow-but-alive and fast-but-dead under pressure.
- **`vm.swappiness`** — the kernel tunable (0–100) controlling how eagerly anonymous memory is swapped out versus page cache being reclaimed first.
- **`/proc/meminfo`, `/proc/<pid>/status`** — the source-of-truth files this rung's tools read from, per Rung 2's whole thesis.

## Going deeper

- [../concepts.md](../concepts.md) — the full ten-rung ladder this lesson belongs to; Rung 8 (cgroups and containers) extends this exact page-cache-and-OOM story into the containerized case, where the limit that matters is `memory.max`, not the host's total RAM.
- [../rubric.md](../rubric.md) — self-place before and after this lesson; Level 6 is the honest bar this lesson is written to clear.
- [../tools.md](../tools.md) — the instrument-panel treatment of `free`, `/proc/<pid>/`, and `dmesg`, framed as "what question does this answer" rather than "what does this command print."
- [../debug.md](../debug.md) — the debugging playbook that sequences these tools (and this rung's workflow) into a live incident response.
