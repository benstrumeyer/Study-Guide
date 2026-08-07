# Garbage Collection: Debugging at Staff Level

> How memory and pause problems actually present in production, the ordered moves that route you to the right playbook in the first fifteen minutes, and the judgment to stabilize before you've finished root-causing.

Debugging a collector is unlike debugging your own code in one decisive way: **the collector is almost never the bug**. When a GC'd service leaks, the collector is behaving perfectly — it is faithfully keeping alive exactly the memory your code still points at. When a service stalls, the collector is doing precisely the work its configuration and your allocation rate demand. So GC debugging is rarely "fix the collector." It's "read the collector's behavior as a symptom, and trace it back to the application decision — a reference not broken, an allocation rate too high, a knob set against the workload — that made it behave that way." The whole discipline is refusing to blame the housekeeper for the mess the guests left.

This page assumes the mechanism from [./concepts.md](./concepts.md) and the diagnostic spine from [Rung 9](./lessons/L09-leak-diagnosis-and-tuning.md); it turns that spine into a first-responder's sequence.

## How this layer fails

GC problems present as a small, specific taxonomy — not the infinite variety of application bugs. Learn the shapes and you can name most incidents from the log alone.

- **The slow leak (live-set growth).** Post-full-GC heap occupancy climbs steadily across hours or days; each full collection reclaims a little less; pauses lengthen because mark time scales with the live set. Endgame is OOM or the death spiral. The collector is innocent: something root-reachable — a cache, a listener list, a global, a timer's closure — is accumulating entries that should have been removed. This is [Rung 2](./lessons/L02-reachability-and-roots.md) reachability doing exactly what it promised: reachable-but-useless is not garbage to the collector, only to you.
- **Allocation pressure (churn).** Heap is *flat* — the live set is stable and reasonable — but the collector runs constantly and eats real CPU, because you allocate garbage at a furious rate. Minor/scavenge collections dominate. This is not a leak and no snapshot will find it; the fix lives at the allocation sites, not in the object graph.
- **Mis-tuning / wrong collector.** Live set stable, allocation sane, yet pauses still blow the latency SLO — a heap so small the collector runs hot, so large that rare full collections are enormous, a throughput collector serving a latency-sensitive workload, or pause-target knobs set to values the collector can only answer by thrashing. The only failure mode where flags are the primary fix.
- **The promotion/tenuring surprise.** A subtler cousin of pressure: objects that *should* die young in the nursery are living just long enough to get promoted to the old generation ([Rung 5](./lessons/L05-generational-collection.md)), converting cheap scavenge garbage into expensive major-collection work. Symptom: minor pauses look fine, but old-gen occupancy and major-collection frequency creep up under load even without a true leak.
- **The barrier/finalizer tail.** Finalizers and cleanup hooks that resurrect objects or run arbitrary work during collection, stretching pauses unpredictably and sometimes keeping objects alive one extra cycle. Rare, but nightmarish because the retained memory has no clean retainer path — it's held by the finalization queue itself.
- **The container OOM-kill.** Not a collector event at all: the process is killed by the kernel because the heap was sized at or above the cgroup limit, and the GC logs look *perfectly calm* right up to the SIGKILL. The scariest because your primary instrument shows nothing wrong.
- **Floating garbage under concurrency.** A concurrent collector ([Rung 7](./lessons/L07-concurrent-collection.md)) legitimately keeps some already-dead objects alive for a cycle because they died after the marking wavefront passed them. Usually benign; occasionally mistaken for a leak by someone reading a single snapshot.

## The triage sequence

The first fifteen minutes are about *routing*, not fixing. You are trying to land in the correct playbook, and the moves are ordered because each one cheaply rules out an entire branch.

1. **Pull the GC log first — before any snapshot, before any code reading.** (If it wasn't enabled, that is your first postmortem action item, and you're already one incident behind — turn it on now.) The log is the collector narrating itself, and it answers the routing question faster than anything else. You open a snapshot *only after* the log has told you a leak is even plausible; snapshotting a churn problem looks healthy and burns an hour.
2. **Ask the one question that halves the world: is post-full-GC heap occupancy climbing over hours, or flat?** Climbing → live-set growth → the leak track. Flat → pressure or mis-tuning. This single distinction routes you to two playbooks that *do not overlap*, so getting it right first is worth more than any later cleverness. Trend the log; don't eyeball single lines.
3. **If flat, split pressure from mis-tuning by GC CPU share and frequency.** High GC CPU / high collection frequency with a flat heap → allocation pressure → go to the allocation profiler. Sane frequency and CPU but pauses still violating the SLO → mis-tuning / wrong collector → the tuning track. You look at CPU share *third* because it's only meaningful once step 2 has established the heap is flat — a climbing heap makes CPU share a red herring.

Why this order and not "just take a snapshot"? Because the snapshot is the most expensive and most specific instrument — it forces a full collection, it can page a hot node, and it only answers the leak question. Spending it before the log has confirmed a leak is the single most common way people waste the first hour. Cheap-and-general (the log) before expensive-and-specific (the snapshot), every time.

## Localizing the fault

Once routed, the game is bisection — cutting the search space in half with each move rather than reading the whole heap.

**Bisect the *leak* in time, then in the graph.** In time: the log's occupancy slope is a clock. Correlate the growth's start with a deploy, a traffic change, or a specific job kicking off — a leak that began exactly at a release cuts your suspect code to one diff. In the graph: the three-snapshot filter (steady state → operate + release → snapshot → operate → snapshot; keep objects allocated in window 1→2 that survive to 3) discards the entire healthy live set in one move, leaving only accumulation. Then sort survivors by **retained size** — the dominator-tree subtree weight — which hands you the shortest possible list of "objects whose death frees the most memory." Then walk the **retainer path from the root end** and stop at the first structure you recognize as your own long-lived state. Each of those three cuts (time, three-snapshot filter, retained-size sort) halves or better the space; naive object-list scrolling halves nothing.

**Bisect *pressure* by allocation site, then by path.** The allocation profiler organizes garbage by the stack that created it. Sort by bytes, and the top handful of sites usually accounts for most of the churn. To confirm which is *harmful* rather than merely large, bisect by disabling or short-circuiting one hot endpoint under load and watching whether GC CPU drops — a large allocation site whose bytes all die young in the nursery is nearly free and is a false lead; a moderate one whose objects keep getting *promoted* is the expensive one.

**Bisect *mis-tuning* one lever at a time.** The cardinal rule: change one knob, hold a load test constant, compare pause *percentiles* (never averages — GC pain is tail pain). Two knobs at once and you can attribute nothing. The knob's *response* is itself the bisection: halve `GOGC` and if pause frequency doubles exactly as theory predicts, you've confirmed pacing works and the real problem is allocation volume, not the flag.

## The hard bugs

**The leak with no clean retainer — finalizers and cleanup queues.** An object shows up in the growing set but its "path to GC root" runs through the runtime's finalization machinery, not your code. It's held because it has a finalizer and is waiting its turn to run one, or because a finalizer resurrected it. A staff engineer corners this by looking for finalizer/cleaner registration on the leaking type and, per [Rung 10](./lessons/L10-architect-judgment.md)'s warning about finalizer hazards, replacing finalization with explicit, deterministic cleanup (try-with-resources / defer / disposal patterns) so lifetime stops depending on when the collector feels like running.

**The intermittent tail pause — the p99.9 heisenbug.** Average pauses look healthy; a 5 ms mean hides a 2-second p99.9, and it only bites under a load pattern you can't reproduce at your desk. Cornering it means refusing to debug from averages: you capture the pause *distribution* and the GC log lines around the worst pauses, correlate the tail with a specific collection type or cause (a rare full collection? a promotion spike? a concurrent cycle losing the race against allocation and falling back to a stop-the-world?), and reproduce with a load test shaped like the real tail, not the real mean.

**The heap that's flat in the log but grows in RSS.** Someone swears there's a leak; the post-full-GC occupancy is dead flat. The trap is that RSS includes collector-held free space the runtime hasn't returned to the OS, fragmentation, native/off-heap buffers, and thread stacks — none of it a heap leak. A staff engineer corners this by *never diagnosing a leak from RSS*: only trended post-full-GC heap occupancy diagnoses one. If that's flat, the growth is off-heap (native library, direct buffers, mmap) and the GC tools are the wrong tools entirely — you've just saved a day of snapshotting the wrong space.

**The container OOM-kill with calm logs.** The process dies by SIGKILL, the GC log shows nothing alarming, and there's no OutOfMemory stack trace to read. Cornered by structure, not by live debugging: confirm the runtime actually sees the cgroup limit, and size the heap to *limit minus real headroom* for stacks, native memory, and buffers. The absence of GC drama is the tell — the kernel killed the process before the collector ever got to struggle.

**The promotion cliff under load.** Everything is fine until throughput crosses a threshold, then old-gen occupancy and major collections climb even though there's no true leak — objects are surviving the nursery just long enough to get tenured because the young generation is too small for the live-at-any-instant working set, or because request latency lengthened object lifetimes past the promotion threshold. Cornered by reading promotion rate from the log alongside the allocation profile: the fix is usually a larger nursery (so the young die young, [Rung 5](./lessons/L05-generational-collection.md)) or shortening object lifetimes, *not* a bigger old generation.

## False trails

- **"RSS went up, so we're leaking."** The single most reliable wrong turn. Resident memory is a high-water mark polluted by collector-held free space and native memory; it is not a live-set measurement. Only post-full-GC heap occupancy, trended, diagnoses a leak. Chasing RSS sends you snapshotting a heap that's actually flat.
- **"Memory grew, add more heap / tune the GC."** If it's a real leak, a bigger heap only delays the crash and *lengthens* the eventual full-heap pauses — it schedules a bigger funeral. And no flag can fix reachability; the collector is correctly keeping what your code points at. Snapshot first, flags later.
- **"The biggest object list is huge — those strings are the leak."** The million tiny strings are the *cargo*, not the *holder*. Sorting by count or shallow size points at the innocent entries; only retained size on the dominator view finds the map/listener/cache actually holding them.
- **"Average pause is 5 ms, we're fine."** GC pain lives entirely in the tail. An average hides the p99.9 that's timing out real users. Percentiles or it didn't happen.
- **"The snapshot shows dead objects, the collector is broken."** Under a concurrent collector, floating garbage — objects that died after the marking wavefront passed — legitimately survives one cycle. It's not a collector bug and it's not your leak; it's the documented cost of collecting without stopping the world ([Rung 7](./lessons/L07-concurrent-collection.md)).
- **"GC CPU is high, we have a leak."** Flat heap plus high GC CPU is *pressure*, not a leak — you're allocating fast, not accumulating. Sending this to the snapshot workflow finds nothing and wastes the incident. The heap-slope question (climbing vs. flat) must come first.
- **"The weak reference will fix the cache."** Weak maps fix "lifetime should track the key" cases only; they do nothing for an unbounded cache whose keys are themselves root-reachable, and they add non-determinism. Reaching for weakness as a reflex hides the real need for an eviction policy.

## When to stop debugging

Root cause is a luxury of a stable system. The moment the service is user-visibly degrading — pauses timing out requests, the death spiral collapsing throughput, minutes from OOM — a staff engineer's job flips from *diagnose* to *stabilize*, and the discipline is doing that **without destroying the evidence you'll need to actually fix it later.**

**Stabilize when:** post-full-GC occupancy is climbing toward the ceiling and you're minutes from OOM; the death spiral has started (back-to-back collections reclaiming slivers, GC CPU dominating, throughput falling *before* any OOM error); or pauses are actively breaching the SLO and users are feeling it. In all three, mitigation buys the hours that calm root-causing requires. A leak that takes six hours to manifest cannot be diagnosed faster by staring harder while the current instance dies.

**Preserve evidence while you stabilize.** This is the part juniors skip and regret. *Before* you restart the affected instance:
- **Capture a heap dump from the dying node** if you can afford the pause, or confirm your automatic heap-dump-on-OOM path is armed so the kernel/runtime grabs one at death. A restart that reclaims the memory also erases the only crime scene where the leak was fully grown.
- **Snapshot the GC log window** around the incident — the occupancy slope, the pause percentiles, the dominant collection type — so the trend survives the restart even if the process doesn't.
- **Record the exact time, deploy version, and traffic shape** at onset, so you can correlate the growth's start with a diff later.

**Then mitigate, cheapest reversible lever first:** roll back the suspect deploy if the leak's onset correlates with a release (the fastest real fix — a leak that started at 14:03 alongside a deploy is that deploy until proven otherwise); or roll the affected instances on a schedule to stay ahead of the growth curve while you diagnose the captured dump offline; or, if it's pressure rather than a leak, shed or throttle load to drop the allocation rate below the collector's pace. Enlarging the heap is a *scheduling* decision to buy time, explicitly not a fix — and never the move on a confirmed leak, where it only makes the eventual pauses bigger.

The staff move is holding both truths at once: the incident is not the time to find root cause, *and* the restart that ends the incident must not be the thing that makes root cause impossible. Stabilize the service, preserve the dump, root-cause on the canary. Then prove the fix the only way a GC fix can be proven — a before/after three-snapshot diff showing the survivors are gone. A leak fix without that diff is a guess wearing a commit message.

## See also

- [./tools.md](./tools.md) — the instrument panel: the log, snapshot, dominator tree, allocation profiler, and tuning knobs this playbook drives.
- [./concepts.md](./concepts.md) — the ten-rung mechanism ladder every symptom here traces back to.
- [./lessons/L09-leak-diagnosis-and-tuning.md](./lessons/L09-leak-diagnosis-and-tuning.md) — the full production-practice rung: three-snapshot technique, retainer paths, the three pause diagnoses, and the tuning-lever trade table.
- [../debugging/_index.md](../debugging/_index.md) — the general systematic-debugging discipline this specializes.
- [../profiling-benchmarking/_index.md](../profiling-benchmarking/_index.md) — allocation profiling and percentile-driven measurement in depth.
- [../memory-hierarchy-cpu-caches/_index.md](../memory-hierarchy-cpu-caches/_index.md) — why allocation rate and object layout matter below the collector, at the hardware line.
