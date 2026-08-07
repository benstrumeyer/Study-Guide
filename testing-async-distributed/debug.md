# Testing Async & Distributed Systems: Debugging at Staff Level

> The playbook for the bugs that only exist in the gaps between actors — how to triage a "cannot reproduce," cut the search space when the search space is an interleaving graph, corner the classic nightmares, and know when to stop root-causing and stabilize.

Debugging in this domain is different in kind, not just degree. In sequential code the bug is *in the code* and the same input reproduces it. Here the bug is in the *ordering* — of thread schedules, message deliveries, clock advances, or partition events — and the same input reproduces it only when the environment happens to pick the same bad ordering. The whole discipline is a set of techniques for making an ordering-dependent bug behave like an input-dependent one long enough to catch it.

## How this layer fails

The characteristic failure modes here are not "wrong logic." They are **correct logic that is only correct for most orderings.** Know the taxonomy cold, because naming the class is 80% of the fix:

- **Data race** — two actors touch the same memory unsynchronized, at least one writing. Tool-detectable (`-race`, TSan), and the *good* case: a detector confirms it and points at the line. If your bug is a data race, you're lucky.
- **Logic-only race condition (TOCTOU)** — check-then-act split across two synchronized steps with a window between them. Every individual access is properly locked, so the race detector reports *nothing*, yet two concurrent actors both pass the check before either acts. The overdraft. The most dangerous class precisely because the tool that should catch it says everything's fine.
- **Lost / duplicated / reordered message** — under at-least-once delivery a message arrives twice, or arrives before the message that logically precedes it. The consumer that assumed exactly-once or in-order silently corrupts state, often far downstream of the actual delivery.
- **Convergence failure / stale read** — an eventually-consistent read returns a value that's correct-but-old, or two replicas settle on *different* values after a conflicting write because last-write-wins compared two skewed wall clocks. Nothing crashes; the data is just quietly wrong.
- **Reconnection / resume gap** — a streaming client drops and reconnects, and either misses the messages sent during the gap or replays messages it already processed. Looks like data loss or duplication, is actually a cursor bug.
- **Backpressure collapse** — a slow consumer causes an upstream producer to buffer without bound (OOM) or silently shed data, instead of throttling. Manifests as a memory leak or mysterious gaps, not as an obvious "too slow" signal.
- **Split-brain / partition divergence** — a partition lets two sides each believe they're authoritative; both accept writes; state diverges and never reconciles. The nastiest, because each side looks perfectly healthy in isolation.
- **Heisenbug / probe effect** — the bug that vanishes when you attach a debugger, add a log line, or enable the detector, because the instrumentation perturbs the exact timing that triggers it. Not a separate bug — a *property* of all the above that makes them brutal to observe.

## The triage sequence

The first fifteen minutes decide whether you spend an hour or a week. The order below is deliberate: each step either localizes the fault or rules out an entire class, cheapest and most decisive moves first.

1. **Read the symptom for its *class* before its detail.** Is state *corrupted* (race/TOCTOU), *stale* (convergence), *diverged* (split-brain), *missing/doubled* (delivery/resume), or *unbounded* (backpressure)? The class dictates which instrument you reach for, and reaching for the wrong one burns your whole window. Corrupted balance → interleaving. Two replicas disagree → convergence or partition. Do this first because it's free and it steers everything after.
2. **Run under the race detector.** It's cheap, it's decisive one way, and it splits your world in two: a hit means data race — go fix the missing synchronization, you're nearly done. A *clean* result on corrupted state is the loud signal that you have a **logic-only race** the detector structurally cannot see — stop trusting it and pivot to interleaving reasoning. Either outcome is progress; that's why it's step two.
3. **Establish reproducibility, or admit you don't have it.** Can you make it fail *at all* on demand? Run the failing test under a stress loop (`-count`, `stress`). If it fails 3 in 1000, you have a foothold; if it never fails, your environment is picking only good schedules and you need to *provoke*, not wait. Do not start theorizing about the fix until you can make it fail — an un-reproduced concurrency bug is a rumor.
4. **Freeze the variables you can.** Pin the clock (virtual clock), pin the seed (if you have a deterministic substrate), pin `GOMAXPROCS`. Every source of nondeterminism you remove shrinks the space the bug can hide in. This is why day-one injectable I/O pays off *here* most of all.
5. **Form the ordering hypothesis and write it down as a sequence.** "A checks, B checks, B acts, A acts." If you cannot state the bad schedule as an ordered list of events across named actors, you don't yet understand the bug — and steps 6+ (injection, bisection) have nothing to aim at.

Only after step 5 do you build the forced reproduction. The temptation is to jump straight to a fix at step 1; every one of these steps exists to stop you fixing a bug you haven't actually located.

## Localizing the fault

The search space here isn't lines of code — it's the **interleaving graph**, and the whole art is cutting *that* in half. The bisections that work:

- **Bisect the interleaving, not the code.** With an injection harness you can force "A before B" or "B before A" at a chosen seam. Each forced schedule that *doesn't* reproduce eliminates a whole region of the ordering space. Binary-search the seams: put the barrier halfway through the suspected critical section; if forcing the pause there reproduces the bug, the window is before that point; if not, after.
- **Bisect the actors.** Does the bug need three nodes, or does it reproduce with two? One producer and one consumer, or does it require concurrent producers? Reducing actor count is the fastest way to shrink the graph — most "distributed" bugs reproduce with the minimum two actors, and a two-actor reproduction is an order of magnitude easier to reason about.
- **Bisect by fault type.** Under a proxy or seeded injector, turn faults on one at a time: latency only, then drops only, then partition only. The single fault class that reproduces the bug tells you which resilience path is broken. A bug that needs *latency + drop together* is a different (and rarer) animal than one that needs only a drop.
- **Bisect the seed.** In a deterministic simulation, a failing seed *is* the reproduction. Bisect the *code* against that fixed seed with git-bisect: because the schedule is frozen, any behavior change is attributable to the code delta, not to a different random ordering — the one place in this domain where ordinary bisection Just Works.
- **Bisect the timeline with a history recorder.** Record every operation with call/return timestamps, then find the earliest operation whose observed result is impossible given what came before. The consistency checker does this for you and hands you the specific unreconcilable operations — the tightest possible localization.

The unifying idea: you cannot step through an interleaving in a debugger without changing it (probe effect), so you localize by *elimination under forced conditions* instead of by observation.

## The hard bugs

**The TOCTOU that passes `-race` clean.** Corrupted state, detector says fine, and every reviewer swears the code is locked correctly — because it *is*, just not across the whole check-act span. A staff engineer corners it by refusing to trust the clean detector output on corrupted state, writing the bad schedule as an explicit sequence, and forcing it with an injection harness until it fails 10-of-10. The tell: two lock acquisitions where there should be one; a check and its dependent mutation in separate critical sections. The fix proof isn't "the test passes now" — it's asserting the second actor is *mechanically blocked on the lock* while the first holds it, so the window can no longer be forced open.

**The Heisenbug that dies when observed.** Reproduces in prod, vanishes the moment you add a log line or attach a debugger, because your observation perturbed the timing. Cornering it means moving observation *out of band*: record a history to be analyzed *after* the run rather than stepping live, use a deterministic substrate where the seed reproduces it with instrumentation fully present, or lean on the race detector's shadow memory (which flags the *possibility* of a race from happens-before analysis, independent of whether the bad timing actually landed this run). You stop trying to *watch* it happen and start *replaying* it.

**The split-brain that reconciles the wrong way.** A partition heals and the cluster picks a survivor — the wrong one, or worse, silently merges divergent state. It never reproduces in normal testing because your test network never actually partitions. Corner it with an *asymmetric* partition (proxy black-holing one direction) plus an operation-history recording, then a consistency checker to prove whether the post-heal state is admissible. The staff move is testing the *heal*, not just the *split* — most split-brain bugs are in the reconciliation logic, which only runs when the partition ends.

**The clock-skew conflict resolution.** Two replicas take conflicting writes; last-write-wins keeps the one with the higher timestamp; the "loser" was actually causally later but ran on a node whose wall clock lagged. Data quietly wrong, no error anywhere, and *invisible to a virtual clock* because a single authoritative fake clock has no skew. Corner it only with seeded fault injection that models *divergent* clocks across nodes, or by asserting on the conflict-resolution rule directly with hand-set timestamps that encode the skew. The tell in production: "the update I made stuck, then un-stuck."

**The backpressure leak.** Memory climbs under load, no error, until OOM — because a fast producer is buffering into a slow consumer without bound. Hard because it only appears under sustained realistic load, not in a unit test, and looks like a generic memory leak. Corner it by injecting a *deliberately slow* consumer (a proxy adding latency, or a test consumer that sleeps) and asserting the producer *throttles or sheds* rather than buffering — assert on bounded memory or an explicit backpressure signal, not on throughput. The bug is the *absence* of a signal, so you have to test for the signal's presence.

## False trails

The symptoms below reliably point people at the wrong cause. Knowing them saves days:

- **"It's flaky, so the test is bad."** Sometimes. But an async/distributed test is **flaky by nature** — it samples an interleaving space — and its flakiness may be faithfully reporting a real, rare bug. Deleting or `@Ignore`-ing it because it's "flaky" throws away your only detector for a production-critical race. Distinguish flaky-*by-bug* (fix it) from flaky-*by-nature* (gate and seed-replay it) before you touch it.
- **"Adding a sleep fixed it."** It did not fix it. It widened the window so the good schedule is now overwhelmingly likely — the bug is 100% still there, now hidden under a timing guess that will flake again under production load or a faster machine. A sleep that "fixes" a race is the strongest possible evidence the race is real and unaddressed.
- **"The race detector is clean, so there's no race."** Only true for data races on the path that ran. Clean output on corrupted state is a *pointer toward* a logic-only race, not exoneration. Reading clean `-race` as "no concurrency bug" is the single most common wrong turn in the domain.
- **"It only fails in CI, so it's a CI infrastructure problem."** Usually the opposite: CI runs on different core counts, under different load, with different `GOMAXPROCS`, so it samples *different interleavings* than your laptop. "Only in CI" is often CI faithfully hitting a schedule your dev box never does — a signal about your code, not about CI.
- **"The timeout fired, so the dependency is slow."** Maybe the dependency is fine and your timeout is mistuned, or your retry storm is *causing* the load it's timing out against. A timeout is a symptom of a boundary being crossed; it doesn't tell you which side of the boundary is wrong.
- **"Both replicas are healthy, so consistency is fine."** Each side of a split-brain is perfectly healthy *in isolation* — that's what makes it split-brain. Health checks pass on both; the bug is only visible when you compare *across* them. Per-node health is exactly the wrong place to look for divergence.

## When to stop debugging

Root-causing an ordering bug can take days, and the system may be actively hurting users while you do it. The staff judgment is knowing when to **stop root-causing and stabilize** — and doing it without destroying the evidence you'll need later.

**Mitigate/rollback first when:** the bug is corrupting or losing *durable* data (every minute of debugging is more damage), the blast radius is growing, or the failure is a known-bad deploy you can simply revert. Ordering bugs are especially good rollback candidates because they're often *load- or timing-triggered* — reverting to a version with a narrower window, or shedding load to change the timing, frequently stops the bleeding even before you understand the mechanism. You are not conceding; you're separating "stop the harm" (minutes) from "understand the cause" (days), which are different jobs on different clocks.

**Keep root-causing live when:** the bug is contained and non-corrupting, reproduction is *cheap* (you already have a failing seed or a forced test), or a blind rollback risks a worse failure than the one you have. A reproducible, contained race is a gift — you rarely get a cleaner shot at it than right now, with the context loaded.

**Preserve evidence while you stabilize** — this is the part juniors skip and regret. Before you roll back or restart the corrupted process: capture the operation histories (they're the input to any post-hoc consistency check), snapshot the divergent state from *each* replica *before* they reconcile (post-heal, the evidence of *how* they diverged is gone), record the seed if you have a deterministic substrate (the seed *is* the reproduction — losing it means losing the bug), and grab logs with timestamps precise enough to reconstruct ordering. A restart that clears the state is a valid mitigation and an evidence catastrophe if you didn't snapshot first. The staff sequence is: **snapshot, then stabilize, then root-cause from the snapshot** — never stabilize in a way that erases the only copy of the failure.

## See also

- [Tools](./tools.md) — the instruments this playbook reaches for, described in depth
- [Concepts](./concepts.md) — the route up, rung by rung
- [Dictionary](./dictionary.md) — every term above, defined
- [L03 — Provoking Races on Purpose](./lessons/L03-provoking-races.md) — the injection technique behind cornering TOCTOU bugs
- [L08 — Deterministic Simulation Testing](./lessons/L08-deterministic-simulation-testing.md) — seed-as-reproduction for the hardest bugs
- [L09 — Linearizability Verification](./lessons/L09-linearizability-verification.md) — checking recorded histories against the guarantee
- Sibling guides: [Concurrency](../concurrency/_index.md) · [Distributed Systems](../distributed-systems/_index.md) · [Debugging](../debugging/_index.md)
