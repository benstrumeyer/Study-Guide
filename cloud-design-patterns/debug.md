# Cloud Design Patterns & Well-Architected: Debugging at Staff Level

> How cloud designs fail in production — and the ordered, evidence-first moves a staff engineer makes when a pattern that looked right on the whiteboard turns into the incident.

Debugging in this domain is rarely "find the bad line." The code in each service is usually fine in isolation; the failure lives in the *composition* — in how a timeout, a retry, a cache, and a queue interact across the network under load. The Fallacies of Distributed Computing (Rung 1) are not trivia here; they are the list of assumptions that just betrayed you. This playbook is about localizing a fault in a system where the cause and the symptom are often on different machines, owned by different teams, and separated by a queue. Pair it with the [tools guide](./tools.md) (your instrument panel) and [systematic-debugging](../debugging/_index.md) (the general discipline).

---

## How this layer fails

The characteristic failures of cloud pattern composition, named so you can recognize them fast:

- **The retry storm.** A dependency blips. Every caller retries. The retries multiply across layers (three services each retrying three times is nine times the load), and the extra load keeps the recovering dependency down. The pattern meant to ride out a blip (Rung 4) has amplified it into an outage. Backoff without jitter makes it worse — everyone retries in lockstep.

- **The cascading failure.** One sick dependency ties up threads/connections in its caller because the wait is unbounded or the pool is shared. That caller now can't serve *anything*, so its caller starves, and the failure walks up the stack. The missing bulkhead let one leak sink the ship.

- **The synchronous coupling under a spike.** A traffic burst that should have become a *line* (queue-based load leveling, Rung 6) instead hits the database synchronously, and the caller's spike becomes the datastore's crisis. Often this is an "async" path that is secretly synchronous at one hop.

- **The lying health check.** Readiness is too shallow (process up, but can't reach its database) so the load balancer sends traffic to a dead instance — or too deep (checks a non-critical downstream) so one minor dependency's hiccup fails the whole fleet's readiness at once (Rung 3).

- **The stale-cache incident.** Cache-aside serves data that's wrong, or a key expires under load and a thundering herd of misses all stampede the origin at once (Rung 5). The latency win has become a correctness bug or a self-inflicted origin overload.

- **The circuit breaker that made it worse.** Threshold too eager: the breaker trips on normal variance and fails requests that would have succeeded. Threshold too lax: it never trips and provides no protection. Or it flaps — open, half-open, closed, open — turning a degraded dependency into an oscillating one.

- **The partial saga.** A cross-service business transaction (Rung 9) completes step three, fails at step four, and the compensations don't fully unwind — leaving an order paid-for-but-unshipped, a half-real state that no single service can see is broken.

- **The eventual-consistency surprise.** A read hits the read model (CQRS) or a replica before the write has propagated, and a user sees their own action vanish. The consistency window you chose on purpose (Rung 9) is now a bug report.

Notice the through-line: almost every one of these is a *correct pattern with a wrong parameter or a missing companion* — not a bug in anyone's business logic.

---

## The triage sequence — the first 15 minutes

Order matters because in a distributed system the loudest symptom is usually the furthest from the cause. Work from signal to cause, not from panic to guess.

**First: establish blast radius and blame direction.** Look at the golden signals across tiers. Is this one service, one tier, one availability zone, or everything? Is error rate up, latency up, or both? A latency spike with flat errors smells like saturation or a slow dependency; an error spike with flat latency smells like a fast-failing dependency or a tripped breaker. This first read tells you *which way to walk* — up the call chain toward users or down toward dependencies — before you've opened a single log.

**Second: pull a failing trace, not a healthy one.** Take one bad request and read its waterfall end to end. This is the single highest-value move in the domain: it converts "the system is slow" into "the fourth hop is spending 4 seconds and retrying." The trace tells you *which hop* owns the problem. Resist opening the dashboard of the service you *assume* is guilty — let the trace name it, because the blamed service is usually innocent.

**Third: check what changed.** Deploys, config flips, feature-flag toggles, dependency incidents, traffic shape. The overwhelming majority of incidents are *change-induced*, and the timeline of "when did it start" versus "what shipped at that minute" is often the whole investigation. A pattern that worked for a year rarely spontaneously breaks; something moved.

**Why this order.** Blast radius keeps you from tunnelling on a symptom that's actually a downstream echo. The failing trace localizes before you theorize, which is the cardinal discipline here — theorizing about a ten-service system without a trace is how you spend an hour fixing the wrong service. And "what changed" is checked third only because the first two tell you *where* to look for the change; checked first, it's a haystack.

---

## Localizing the fault

The core skill is cutting a distributed search space in half. The techniques that actually do that here:

- **Bisect the call chain with the trace.** The waterfall *is* a bisection: the hop where cumulative time or the error first appears splits "upstream is fine" from "downstream is suspect." Follow the trace to the first span that's slow or failed and you've halved the problem in one read.

- **Bisect in time against the change log.** "It started at 14:32" intersected with the deploy/flag/config timeline usually collapses the suspect set to one change. If nothing shipped, widen to dependency status pages and traffic shape — an upstream *provider's* incident is a change you didn't make.

- **Bisect the fleet.** Is it every instance or some? If some, what do the bad ones share — an availability zone, a node pool, a deploy generation, a hot shard? "Half the fleet, all in one AZ" points at infrastructure; "the instances that took the migration traffic" points at state.

- **Bisect by disabling the pattern.** If you suspect the cache, the retry, or the breaker *is* the problem, and you can safely toggle it, do so on a slice of traffic and compare. A retry storm that vanishes when retries are disabled just confessed. This is the fault-injection instinct applied in reverse — you remove the suspect rather than add a fault.

- **Bisect producer vs consumer at the queue.** For async paths, queue depth is the fulcrum. Depth climbing and not draining means consumers are the bottleneck (too few, too slow, or dying); depth flat but latency high means the producer or the enqueue path. The queue metric cleanly splits the two halves of an async pipeline.

---

## The hard bugs

The classics that eat days — and how a staff engineer corners each.

**The retry storm (a self-amplifying feedback loop).** Nightmarish because the system *looks* like it's under external attack when it's attacking itself, and adding capacity often feeds the storm. Corner it by looking at the *fan-out ratio* in traces: one inbound request producing many downstream calls is the tell. The fix is architectural, not tactical — jitter on backoff, retry budgets that cap the multiplier, and idempotency so retries are safe. Confirm by reproducing under fault injection: kill the dependency and watch whether load multiplies or stays bounded.

**The heisenbug of eventual consistency.** Reproduces only under the exact timing where a read races a not-yet-propagated write, so it vanishes the moment you add a log or slow things down to look. Corner it by *stopping the hunt for a race in the code* and reframing: this is the consistency window (Rung 9) behaving as designed but surfacing where the product can't tolerate it. The fix is usually a read-your-writes guarantee on that specific path, not a lock. Reproduce deterministically by injecting replication/propagation delay rather than praying for the timing.

**The prod-only failure that no test reproduces.** It only happens at production scale, production data skew, or production traffic correlation — a hot shard, a cache key with a pathological hit pattern, a spike that coincides with a deploy. Corner it by chasing what production has that staging doesn't: data distribution, concurrency, and correlated events. Capture the production trace and the production data shape; then reproduce *that shape* in a load test rather than hoping average load surfaces it.

**The cache-stampede / thundering herd.** A popular key expires, a thousand concurrent misses all hit the origin at once, the origin buckles, and now *everything* is slow — including the fallback path. Corner it by correlating an origin-load spike with a cache expiry/eviction event; the timing alignment is the signature. The fixes are known (single-flight so one miss populates for all waiters, jittered TTLs, serving stale-while-revalidate) — the [caching](../caching/_index.md) guide teaches them. The debugging skill is *recognizing* the herd instead of blaming the origin's capacity.

**The partial-failure ghost in a saga.** A business transaction left the world in a half-state, and because no single service owns the whole transaction, no single dashboard shows it's broken — you find out from a customer. Corner it by reconstructing the saga timeline from the trace or the event log: which local commits succeeded, which compensation didn't fire, where the chain broke. The bug is almost always a missing, non-idempotent, or itself-failing compensating action. The staff move is building the *reconciliation view* that surfaces half-states proactively, so the next one is an alert, not a support ticket.

---

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"The database is slow, so the database is the problem."** Very often the database is slow *because* it's being hammered by a retry storm or a cache stampede originating three services away. Treating the symptom (scale the DB) feeds the real cause. Always ask *why* the load arrived, not just that it did.

- **"Errors spiked, so something is broken."** A circuit breaker doing its job produces a burst of fast failures on purpose — that's the pattern *working*, shedding load from a sick dependency. Distinguish "failing because broken" from "failing because protecting." The breaker's state metric, not the error count, tells the truth.

- **"The slow service is the guilty service."** In a call chain, the service showing high latency is frequently just *waiting* on a slow downstream. The trace, not the per-service dashboard, assigns blame correctly. Optimizing the waiter does nothing.

- **"It's a code bug"** when it's a parameter. Unbounded waits, missing jitter, a too-shallow readiness check, a too-eager breaker threshold — these look like config trivia and cause outages. The instinct to read business logic wastes the first hour; the fault is usually in the *resilience parameters*, not the domain code.

- **"Adding capacity will fix it."** For feedback-loop failures (retry storms, stampedes) more capacity often *extends* the outage by giving the loop more to consume. Break the loop first; scale second.

- **"It's intermittent, so it's random."** Intermittent in a distributed system usually means *correlated* — a specific AZ, a specific shard, a specific race window, a specific deploy generation. "Random" is the label you give a pattern you haven't found the axis for yet.

---

## When to stop debugging

The staff-level judgment is knowing that **root cause is a luxury and user impact is the emergency.** During an active incident, your job is to *stabilize first, understand second* — and to do it without destroying the evidence you'll need for the real fix.

**Mitigate-first triggers.** Reach for the stabilizing action, not the root cause, when: users are actively impacted and a known mitigation exists; the blast radius is growing; or you're more than a few minutes in with no localized hop. The mitigations in this domain are usually fast and reversible — roll back the change that correlates with onset, disable the misbehaving pattern (flip the cache to bypass, widen or open the flapping breaker, drain and pause the poisoned queue), fail over the sick AZ, or shed load with throttling to protect the core. A strangler-fig migration gives you a specific gift here: roll back *one slice* to the legacy path without touching the rest (Rung 8).

**Rollback-first is the default when a change correlates with onset.** If something shipped at the minute it broke, revert it *now* and diagnose the reverted artifact at leisure. Rolling back is almost always cheaper and faster than root-causing forward, and a good rollback loses you nothing — the broken version is still in history to study.

**Preserve evidence while you stabilize.** This is the part juniors skip and regret. Before you flush the queue, snapshot its depth and a sample of the poison messages. Before you clear the cache, capture the hit-rate and the offending keys. Before you fail over, grab a failing trace and the metric graphs across the incident window. Note the exact timestamps and what you changed, in order, in the incident channel — that log is both your post-incident timeline and your proof of what actually moved the needle. Mitigation that destroys the evidence turns one incident into two: the outage, and the outage you can never explain.

**The honest close.** You stop root-causing in the moment when the bleeding is stopped and the evidence is captured — and you *resume* it in the calm of a blameless post-incident review, where you turn "we rolled back" into "here's the parameter we'll change so this class of failure can't recur." Stabilize, preserve, then understand. See [incident-response](../incident-response/_index.md) for the full discipline.

---

## See also

- [Tools](./tools.md) — the instrument panel these investigations run on.
- [The route up (concepts)](./concepts.md) — the ten rungs and the patterns whose failures this playbook diagnoses.
- [resilience-failure-handling](../resilience-failure-handling/_index.md) — the deep dive on retries, breakers, and bulkheads (the quartet behind half these bugs).
- [caching](../caching/_index.md) — invalidation, stampedes, and coherence, for the cache-related failures.
- [sre-reliability-engineering](../sre-reliability-engineering/_index.md) — SLOs, error budgets, and the operational frame for stabilize-first judgment.
