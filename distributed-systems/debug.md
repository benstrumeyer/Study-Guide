# Distributed Systems: Debugging at Staff Level

> Debugging a distributed system is not debugging — it's forensic reconstruction. There is no breakpoint, no single state, no clock you can trust; you are piecing together what already happened, across machines that each saw only a fragment, one of which may have been lying about being alive.

The reflex that makes you a good single-process debugger — reproduce it, step through it, watch the state — betrays you here. The bug you're chasing often can't be reproduced (it needed a partition that lasted eleven seconds three time zones away), can't be stepped through (it lived across six processes), and left no clean state to inspect (the node that held the truth crashed). What you have instead is [the three outcomes](./concepts.md), [partial failure](./concepts.md), and the domain's defining torment: *you frequently cannot tell a dead node from a slow one.* Staff-level debugging in this domain is mostly the discipline of not fooling yourself while reconstructing a timeline from unreliable witnesses.

## How this layer fails

The failure modes here are specific to the network being real, and they don't look like application bugs:

- **The lost response (the third outcome).** The request crossed the wire, the effect ran, the response evaporated on the way back. The client saw a timeout or error and *believes nothing happened*. This is the seed of duplicate charges, duplicate emails, and "I clicked once, it happened twice."
- **Dead-or-slow ambiguity.** A garbage-collecting, swapping, or network-congested node is indistinguishable from a crashed one. Health checks time out; failover triggers; the "dead" node wakes up mid-GC-pause and resumes as a second writer. Every failover mechanism is a guess about this ambiguity, and every wrong guess is an incident.
- **The retry storm / thundering herd.** A dependency wobbles, clients time out and retry *in sync*, the retries land as a coordinated wave that finishes off the wobbling dependency, whose recovery is now blocked by the very traffic meant to route around its failure. A small blip becomes a total outage, self-inflicted.
- **Split-brain.** A partition cuts the cluster in two; both sides accept writes because neither can tell it's the minority; they diverge; the merge on heal corrupts. The signature of trusting availability where you needed a majority quorum.
- **Silent reordering and duplication.** The wire delivers messages out of order or twice. A non-idempotent consumer processes the duplicate, or applies events in the wrong order, and the data is quietly wrong — no error, no crash, just a balance that doesn't add up days later.
- **Clock-skew corruption.** Last-write-wins picks the write with the later timestamp; two nodes' clocks disagree; a genuinely-later write loses to an earlier one, or an NTP correction jumps a clock backward. Data loss with no exception anywhere.
- **Cascading / metastable failure.** One slow dependency backs up its callers' thread pools; they slow; *their* callers back up; the saturation propagates upstream faster than any single component's failure would suggest. The system can even get *stuck* in the failed state — the load induced by everyone retrying keeps it from recovering even after the original trigger is gone.
- **The gray failure.** A node isn't down — it's *degraded*: serving 1% errors, or slow only on writes, or healthy to its health check but broken on the real path. It passes liveness and fails the users, and it's the hardest kind to catch because every binary "up/down" signal says up.

## The triage sequence — the first fifteen minutes

Order matters because each step either localizes the blast radius or hands off to the next with less search space. Resist the urge to jump to the component you *suspect*; suspicion is how you spend an hour proving the wrong theory.

1. **Blast radius first: is this systemic or a single request?** Open the metrics ([tools](./tools.md)) and read error rate and p99/p999 saturation. This is first because it changes *everything* about the response: a systemic spike is a stabilize-now situation (see below); a single affected user with clean graphs is a forensic hunt. Thirty seconds here saves you from running an outage playbook against a one-off, or vice versa.
2. **When did it start, and what changed then?** Line up the onset against the deploy log, config changes, feature-flag flips, and traffic shape. The overwhelming majority of "sudden" distributed failures are change-induced, and correlation with a deploy is the cheapest strong lead you will ever get. If a change lines up, your next move is likely rollback, not root-cause.
3. **Follow one real failing request end to end.** Grab a correlation ID and pull its trace and logs across every hop. This is where you localize *which hop* fails — and critically, where you resolve the third outcome: did the downstream effect actually run before the client saw the timeout? That single fact decides whether you're facing lost work or duplicate work, and they have opposite fixes.
4. **Check the usual distributed suspects, in order of base rate:** saturation (thread pools, connection pools, queue depth) before logic, because exhaustion masquerades as bugs; the retry/timeout ratio, because a self-inflicted herd is common and invisible unless you look; and dependency health, because your outage is often a downstream's outage wearing your logo.

The *why* of this order: you move from cheap-and-broad (a dashboard glance that halves the problem) to expensive-and-narrow (reading one request's guts), and you check change and saturation before application logic because they're both more common and faster to confirm than any code theory.

## Localizing the fault — cutting the search space

The whole game is bisection when there is no single line to bisect. The cuts that work in this domain:

- **Bisect the call graph, not the code.** A trace turns "somewhere in twelve services" into "the time/failure enters at this exact hop." That one span is worth more than an hour of reading code, because it collapses the search space from the whole system to one edge. Always localize *where* before you theorize *why*.
- **Cut on the client/server boundary of the failing hop.** Once you have the bad hop, the decisive question is which side. Connection inspection ([tools](./tools.md)) settles it: did the request leave the caller's box? If not, the fault is client-side (pool exhaustion, DNS, connection state). If it left and no response came, it's server-side or the return path. This split — "did the message even leave" — is the most powerful single cut in the domain because it maps directly onto the third outcome.
- **Bisect by time against the change timeline.** If it started at 14:03 and a deploy landed at 14:02, you've bisected history to one change. Roll it back and the system either recovers (confirmed) or doesn't (eliminated) — either way the search space halves.
- **Bisect the population.** Is it one tenant, one region, one shard, one node, one API version? "Only tenant 12" points at data; "only region eu-west" points at a regional dependency or partition; "only the newly-deployed nodes" points at the release. Slicing the affected set by dimension is often faster than any trace.
- **Bisect by consistency vs. availability symptom.** "Reads are stale but everything's up" is a different failure family (replication lag, quorum, cache coherence) than "requests are hanging" (saturation, timeouts). Naming which family you're in eliminates half the toolbox immediately.

## The hard bugs

These are the ones that eat days. Each has a way a staff engineer corners it.

**The duplicate-effect bug (the third outcome, weaponized).** A user is charged twice, or gets two emails, and the logs show one client action. It's a heisenbug of *belief*: the client believed its first attempt failed and retried, but the first attempt's effect had already committed; only its acknowledgment was lost. **How to corner it:** stop trusting the client's view and trace by the *business key* — you'll see two requests, both with a downstream effect span, and a retry in between with reason=timeout. The fix is never "retry less"; it's an idempotency key (Rung 4) whose check-and-act is genuinely atomic, and the confirmation is reproducing the double-effect under injected duplicate delivery and watching the dedup fire.

**The split-brain writer.** Data diverges after a network event; two sources of truth existed briefly. The nightmare is that it's silent until the merge, so you're debugging corruption long after the partition healed. **How to corner it:** reconstruct the partition window from connection logs and leader-election events, then look for writes accepted on *both* sides during that window. The root cause is almost always a minority that kept accepting writes instead of refusing (Rung 9). You corner it by proving, under an injected partition in a harness, whether the minority side correctly stops writing — and if it doesn't, you've found the bug without waiting for the next real partition.

**The clock-skew data loss.** A write that should have won is gone; there's no error, no crash, just a value that's older than it should be. It's the cruelest bug because *the evidence is the thing that got overwritten* — it no longer exists. **How to corner it:** you rarely catch it in the act; you catch it by hypothesis. If the system uses last-write-wins, pull the clock-offset history for the window and ask whether two writes fell inside the skew. Confirming it means correlating the lost write's origin node's clock against the winner's. The real fix is upstream — stop ordering cross-machine writes by wall clock (Rung 6) — because you cannot debug your way to a reliable physical clock.

**The metastable cascade.** The system fell over, you removed the trigger, and it *stayed* down — recovery won't take because the retry load induced by the outage is now self-sustaining. This is the bug that makes people restart everything in a panic. **How to corner it:** on the metrics, look for load that *exceeds* the original demand and is composed of retries — the system is doing more work failing than it ever did succeeding. You corner it not by finding a code bug but by recognizing the dynamic: you must break the loop (shed load, open breakers, drain and cold-start) before it can recover. The fix is prevention — retry budgets and circuit breakers (Rung 3) sized so the herd can never form.

**The gray/degraded node.** Everything reports healthy; a slice of users is miserable. The node passes its liveness check and fails the real path. **How to corner it:** stop trusting binary health signals and bisect the population by node — route a probe down the *actual* user path per node, or slice error rate by instance until one lights up. The tell is that the trace for affected users always crosses the same instance while the dashboard's node-level "up" says nothing is wrong. Health checks that exercise the real dependency path, not a shallow ping, are how you keep this from recurring.

## False trails

The symptoms in this domain that reliably send people at the wrong cause:

- **"The client got an error, so the operation failed."** The single most expensive false belief in the field. An error/timeout means *you didn't hear back* — the effect may have fully committed. Chasing "why didn't it happen" when it *did* happen (twice) burns hours and misses the real risk.
- **"The node is unresponsive, so it's dead — fail over."** It may be mid-GC-pause or behind a congested link and about to resume. Treating slow as dead is how you *create* split-brain. Dead-or-slow is unknowable from the outside; act on quorum, not on a single missed heartbeat.
- **"Latency spiked, so the slow service is the culprit."** Saturation propagates *upstream*: the service that looks slow is often the victim of a slow dependency two hops down backing up its pool. The loudest symptom is usually downstream of the cause. Follow the trace to where the waiting *begins*, not where it's most visible.
- **"The later timestamp is the newer write."** Only on one machine. Across machines, skew and NTP jumps make timestamps lie. Trusting them to order events is how the data got corrupted in the first place — don't also trust them to debug it.
- **"It's the network."** Sometimes true, usually a way to stop thinking. Before blaming the wire, confirm at the connection layer that packets are actually dropping or retransmitting. More often "the network" is an exhausted connection pool or a half-open socket — an application-adjacent problem wearing the network's coat.
- **"It reproduces cleanly in staging, so I've found it."** Partition- and timing-bugs are load- and timing-dependent; a clean staging repro often reproduces a *different, simpler* bug and lulls you into shipping a fix that doesn't touch the production failure. Reproduce the *specific* insult (reorder, duplicate, partition), not a convenient approximation.

## When to stop debugging

The staff judgment that separates a two-hour incident from a two-day one: **root-causing and stabilizing are different jobs, and during a live systemic outage, stabilizing wins.** You stop hunting for the cause and start stabilizing when the blast radius is systemic and growing, when the change timeline offers a rollback, or when you recognize a metastable cascade that will only get worse while you investigate. The instinct to "understand it first" is the right instinct for a single-request forensic bug and exactly the wrong one when users are down and the fix is a button.

The moves, in rough priority: **roll back the correlated change** if onset lines up with a deploy or flag — it's the highest-confidence, fastest-reversible action, and understanding *why* the change broke things can wait until users are served. **Shed load / open breakers / drain** to break a herd or cascade, because a metastable system cannot recover under its own induced load no matter how well you diagnose it. **Fail over or isolate** the degraded node once you accept you may never know live whether it's dead or slow.

The discipline that keeps this from being reckless is **preserving evidence while you stabilize**, because the distributed failure is transient and un-rewindable — mitigate wrong and the proof is gone forever. Before you roll back or restart, capture the correlation IDs of the failing requests, snapshot the traces and the metric window, save the connection/queue state of the suspect node, and record the exact timeline (onset, actions, effects). Rolling back destroys the running state that would have explained the bug; a thirty-second snapshot first is the difference between "mitigated and understood" and "mitigated and it'll happen again next week." Stabilize first, root-cause second — but never stabilize *empty-handed*.

The through-line with the rest of this guide: you can only debug the network's hostility if you [instrumented for it before the incident](./tools.md), and you can only reason about the failures if you internalized [the ten rungs](./concepts.md) that name them. The network was always this unreliable. Staff-level debugging is simply refusing to pretend otherwise, even at 3 a.m. with the pager going off.

## See also
- [Tools](./tools.md) — the instrument panel every move above depends on
- [Concepts ladder](./concepts.md) — the ten rungs that name each failure mode
- [Consensus & replication](../consensus-replication/_index.md) — the deep dive on quorums, split-brain, and leader election
- [Resilience & failure handling](../resilience-failure-handling/_index.md) — designing the timeouts, budgets, and breakers referenced throughout
- [Incident response](../incident-response/_index.md) — the human process around the stabilize-first judgment
