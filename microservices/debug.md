# Microservices: Debugging at Staff Level

> In a distributed system the bug is rarely *in* a service — it lives in the space *between* them: a timeout that never fired, an event that never arrived, a copy that went stale. Debug the boundaries, not the boxes.

The monolith debugging instinct — set a breakpoint, read the stack trace, watch the variable — mostly fails here, and understanding *why* is the whole game. When you split one process into many, you didn't just distribute the code; you distributed the *failure*. There is no single stack trace that spans a request's journey, no single clock all the machines agree on, no transaction that rolls the whole thing back. The [operational tax](./concepts.md) is paid most painfully at debug time. This playbook is about the moves a staff engineer makes when a distributed system misbehaves — and, just as important, when to *stop* debugging and stabilize.

## How this layer fails

Distributed systems don't fail like programs; they fail like *ecosystems*. The characteristic failure modes of this domain:

- **Partial failure.** The defining reality: at any instant some dependencies are down or slow while the rest are healthy. The system is never cleanly "up" or "down" — it's degraded in a specific place, and your job is to find *which* place before the degradation spreads.
- **"Slow, not down."** The most dangerous state, because it defeats your instincts. A dead dependency fails fast, trips breakers, and screams in your error rate. A *slow* one sails past health checks, holds every caller's thread hostage, and drains capacity upstream silently until queues fill and the *whole* system tips. You will chase the service that fell over when the real culprit is the one that got slow and took everyone's threads.
- **Cascading failure / retry storms.** One struggling dependency, plus aggressive retries with no budget, becomes a self-inflicted denial-of-service — every caller hammers the wounded service, guaranteeing it never recovers. The symptom is *everything* red at once, which hides the *one* thing that started it.
- **Eventual-consistency lag surfacing as "wrong data."** A user updates their address, the order still ships to the old one, and nothing errored anywhere. A [local replica fed by events](./lessons/L04-data-ownership-and-the-shared-database-trap.md) is stale, or an event is delayed, or the consumer is lagging. It reads like a data-corruption bug; it's a timing bug.
- **The dual-write divergence.** A service committed its state but the [event never fired](./lessons/L08-the-dual-write-problem-and-distributed-consistency.md) (or fired without the commit). Now two services disagree about reality and *both* think they're right — the order exists but inventory was never reserved, forever, with no error in any log.
- **Duplicate / out-of-order delivery.** At-least-once delivery means the payment got charged twice, or the "cancel" arrived before the "create." A non-idempotent consumer turns the broker's honest guarantee into a data bug.
- **Poison messages and stuck queues.** One malformed message a consumer can't process blocks the partition behind it or loops forever on redelivery, and a queue that should drain instead grows without bound — throughput quietly goes to zero while every service reports "healthy."
- **Topology drift.** An instance moved, DNS is stale, a registry entry points at a dead host — the "topology changes" fallacy made concrete, and calls fail or hang against ghosts.

## The triage sequence — the first fifteen minutes

Order matters, and the reasoning behind the order is the skill. You move from *is there a problem and where* down to *this exact request* down to *the local detail* — never the reverse.

1. **Metrics first, at p99, to establish scope.** Is error rate up, latency up, or both? One service or many? A single glance at RED dashboards tells you whether you're chasing an error (fast, obvious) or a latency problem (the tail is climbing but errors are flat — that's "slow, not down," and it's more urgent than it looks). This answers *how big and roughly where* in seconds, before you've formed a single theory. Resist every urge to open a log file yet.

2. **The dependency map, for blast radius and origin.** If many services are red, the map tells you which one went red *first* in call order — that's your source — and which are downstream bystanders reporting symptoms. This is the step that stops you from debugging the five innocent services and missing the one guilty one. If the map isn't lit by live telemetry, correlate the *start times* of the anomalies across services: the earliest one is usually the origin.

3. **A trace of one representative bad request.** Now, and only now, you go from aggregate to individual. Pull a slow or errored request and read the waterfall for the longest span or the error-tagged span. This converts "the system is slow" into "the call from order to inventory is spending 4 seconds, and it's retrying three times." You now have a *specific hop* to interrogate.

4. **Logs of the guilty service, joined by correlation ID.** Last, not first. The trace named the service and the request; now you read that service's structured logs *for that trace ID* to get the local why — the exception, the pool-exhausted message, the branch it took. You've spent your attention where the evidence pointed instead of grepping ten services blind.

The reason this order is non-negotiable: in a distributed system the aggregate view is the only thing that tells you *where to point the expensive tools*. Start with logs and you're reading a diary from a random machine hoping it's the right one. Start with metrics and the system tells you where to look.

## Localizing the fault

Distributed debugging is a search-space bisection problem, and the domain gives you specific cuts:

- **Cut the call chain in half with a trace.** A fan-out across six services is six places the time could go. The trace waterfall collapses that instantly — the one long span *is* the bisection. Don't reason about the chain; read it.
- **Caller-side vs callee-side: split at the wire.** The single sharpest cut in this domain. Compare the caller's *outbound* latency for a dependency against that dependency's *inbound* latency for the same call. If they match, the problem is *inside* the callee — go deeper there. If the caller sees 4 seconds and the callee sees 40ms, the problem is *between* them: the network, the connection pool, the queue, the mesh sidecar. This one comparison eliminates half the system in a single look, and it's the check most people skip.
- **Edge vs internal.** Is the failure on north-south traffic (client → gateway → system) or east-west (service → service)? Reproduce against the internal service directly, bypassing the gateway. If it's fine internally, your bug is in the [gateway or its cross-cutting concerns](./lessons/L06-discovery-gateways-and-the-edge.md) — auth, rate limiting, routing — not the service.
- **Sync vs async: split at the broker.** For a "data is wrong / action didn't happen" bug, determine whether the *event was published* and whether it was *consumed*. Check the producer's outbox/publish log and the consumer's offset/lag. This cuts the problem cleanly into "the message was never sent" (a producer/dual-write bug) versus "the message was sent but not processed" (a consumer/lag/poison bug) — two completely different investigations you must not conflate.
- **One instance or all of them?** Pin the failing requests to instances. If one pod is bad and its siblings are fine, you have a local problem — a bad host, a memory leak, a stuck event loop — and the fix is to drain that instance, not debug the code. If *all* instances are equally bad, it's the code, the config, or a shared downstream.

## The hard bugs

These are the nightmares that define the domain. Each needs a specific cornering technique.

**The stale-replica ghost (eventual-consistency heisenbug).** Data is "wrong" but nothing errored, and it *fixes itself* if you look a few seconds later — which is exactly what makes it maddening and what makes people call it flaky. A [local replica](./lessons/L04-data-ownership-and-the-shared-database-trap.md) is lagging behind the events that feed it. *Cornering it:* stop treating it as corruption. Measure consumer lag on the feeding event stream and compare the replica's last-applied event timestamp to the source's latest. If the lag spikes match the "wrong data" reports, you've found it — the bug is the lag, and the fix is either reducing it, reading through to the source for that field, or designing the UX to not lie about freshness. Trying to "fix the data" is chasing a symptom that heals on its own.

**The dual-write divergence.** Two services permanently disagree — an order exists that inventory never reserved — with no error anywhere, because the crash happened *between* the local commit and the event publish. *Cornering it:* you can't find this in real time; you find it with a *reconciliation query* that compares the two services' views and surfaces the mismatches. Then you trace one mismatched entity back and find the gap — a commit with no corresponding outbox row, or an outbox row that never relayed. The permanent fix is the [transactional outbox](./lessons/L08-the-dual-write-problem-and-distributed-consistency.md); the immediate move is reconciliation to quantify the damage and repair the diverged records.

**The retry storm / cascading collapse.** Everything goes red within seconds and it's impossible to tell what started it because the symptom is total. *Cornering it:* find the *first* thing to turn red — the earliest anomaly timestamp on the dependency map or in the metrics — because everything after it is amplification, not cause. Look at retry counts climbing across many callers against one dependency; that pattern *is* the storm. The insidious part is that the originating dependency may have recovered already and the storm is now self-sustaining on retries alone. Cornering it in the moment usually means *shedding load* — shorten timeouts, pull the retry budget, shed traffic — to let the wounded service breathe, then root-cause the original trigger afterward.

**The duplicate-processing bug (at-least-once bites).** A charge happened twice, or a side effect fired twice, intermittently and unreproducibly. *Cornering it:* this is almost always a non-idempotent consumer meeting a redelivery. Look for the same message ID or business key processed more than once in the consumer's logs. The fix isn't "make delivery exactly-once" (you can't) — it's a dedup key so the second processing is a no-op. Reproduce it deliberately by redelivering a message in a test and watching whether the second delivery double-acts.

**The poison message / stuck partition.** Throughput on one queue silently drops to zero while every service reports healthy, and a backlog grows. *Cornering it:* one message the consumer can't handle is either looping on redelivery or blocking everything behind it in an ordered partition. Find the consumer's oldest un-acked message and inspect *it* — the poison is at the head of the line. The fix is a dead-letter path so the bad message steps aside; the lesson is that "all services healthy" and "the system is working" are different claims, and only queue depth / consumer lag distinguishes them.

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The service that fell over is the problem."** Usually it's the *victim*, not the culprit. The service that crashed often did so because an *upstream* slow dependency held its threads until it collapsed. Debug the one that got *slow first*, not the one that died loudest.
- **"Errors are flat, so we're fine."** The "slow, not down" trap. Rising p99 with flat error rate is a system *about to cascade*, and an error-rate-only dashboard will show green until the moment queues fill and everything fails at once. Latency is the leading indicator; errors are the lagging one.
- **"The data is corrupted."** Far more often it's eventual-consistency lag or a stale replica — a *timing* problem that heals itself — not corruption. Reaching for a data-repair script treats a symptom that would have resolved on its own and masks the real lag.
- **"The callee is slow" — when the callee's own metrics say it's fast.** If the caller sees seconds and the callee sees milliseconds, the callee is innocent; the time is on the wire, in the pool, or in the queue. People burn hours profiling a service that was never slow.
- **"It's a network problem."** Sometimes. But "network" is where investigations go to die because it's unfalsifiable hand-waving. Force it to be specific with the caller-vs-callee latency split: prove the time is *between* the services before you blame the network, or you'll escalate to the platform team and be sent right back.
- **"Retries will fix the flakiness."** Retries *cause* the next outage as often as they mask the last one. A retry without a budget and a backoff-with-jitter is a storm generator, and adding retries to paper over an intermittent failure is how a hiccup becomes a self-inflicted DoS.

## When to stop debugging

The senior judgment that separates a staff engineer from a very good debugger: **root cause is not the goal during an incident — recovery is.** You stop root-causing and start stabilizing when the failure is *ongoing and user-facing* and you have a mitigation in hand, because every minute spent understanding *why* is a minute users stay broken.

The triggers to switch from investigate to mitigate:
- The blast radius is growing (a cascade in progress) — **shed load and shorten timeouts now**, understand later.
- A recent deploy correlates with the onset — **roll back first, diagnose the rolled-back build in calm.** The [expand-contract and feature-flag discipline from Rung 10](./lessons/L10-strangler-fig-migration-and-the-whole-case.md) exists precisely so this rollback is safe and boring.
- You have a mitigation (fail over, disable the feature flag, drain the bad instance, open the breaker manually) that stops the bleeding without needing to understand the cause — **take it.**

But mitigation is not amnesia, and the staff move is **preserving evidence while you stabilize.** Before you roll back or restart the wedged instance, capture what dies with it: pull the traces of failing requests, snapshot the current metrics window, grab the logs and any thread/heap dump from the instance you're about to kill, note the queue depths and consumer lag, and screenshot the dependency map at peak. A restart that clears the wedged process also clears the *only copy* of the evidence — the classic loss is killing the pod that would have told you why, and never being able to reproduce it. Restart the *second* instance for recovery; freeze the *first* for forensics if you possibly can. Then stabilize, and root-cause from the evidence in the blameless review, where the goal shifts back from *recover* to *understand and prevent*.

The whole discipline in one line: find *where* fast (metrics → map → trace → logs), decide *mitigate or continue* honestly, and never let a restart destroy the evidence that explains the next incident.

## See also

- [./tools.md](./tools.md) — the instrument panel these moves depend on: tracing, RED metrics, dependency maps, mesh telemetry
- [./concepts.md](./concepts.md) — the ladder these failures map back to: partial failure, dual-write, eventual consistency, the operational tax
- [../distributed-systems/_index.md](../distributed-systems/_index.md) — the deeper theory beneath these failure modes
- [../resilience-failure-handling/_index.md](../resilience-failure-handling/_index.md) — the patterns (timeouts, breakers, bulkheads) that prevent what this playbook debugs
- [../incident-response/_index.md](../incident-response/_index.md) — the mitigate-first, preserve-evidence discipline as a practice in its own right
