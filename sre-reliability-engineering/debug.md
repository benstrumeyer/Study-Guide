---
title: "SRE — Debugging at Staff Level"
type: debug
tags:
  - type/debug
  - skill/sre
  - skill/reliability
---

# SRE — Debugging at Staff Level

> How a reliability engineer diagnoses a live, distributed system on fire — the failure taxonomy, the first-fifteen-minutes sequence, how to halve the search space, the nightmare bugs and how to corner each, the false trails that eat hours, and when to stop root-causing and just stabilize.

Debugging in reliability is a different sport from debugging code. You are usually working on a **system that is currently failing users**, that you **cannot pause**, whose state is **distributed across many machines**, and where the clock is a stakeholder. The instinct that separates staff from senior here is *sequencing*: knowing which question to ask first so you spend your scarcest resource — calm minutes during an outage — on the move most likely to cut the problem in half. This assumes the tooling from [tools](./tools.md) is already wired up; you cannot instrument your way out mid-incident.

## How this layer fails — a taxonomy

The failures here are rarely a clean crash. Distributed systems fail in *characteristic* shapes:

- **Gray failure / partial degradation.** The service is "up" — health checks pass, the process is running — but it's serving a slice of users errors or crawling latency. The most common and most disorienting mode, because every green light lies. A single bad replica, one poisoned shard, one slow availability zone.
- **Cascading failure.** A small perturbation triggers a feedback loop that amplifies it: a slow dependency backs up requests, which exhausts thread pools, which makes *this* service slow to *its* callers, which retry, which adds load. The system tears itself apart from a nudge.
- **Retry storms and thundering herds.** Well-intentioned retries (or a synchronized cache expiry, or everyone reconnecting at once after a blip) turn a brief hiccup into a self-sustaining overload. The cure the code applied *is* the disease.
- **Resource exhaustion, slow-motion.** Connection pools, file descriptors, memory, disk, thread pools — filling gradually until a cliff. Looks fine, fine, fine, then everything at once. Leaks and unbounded queues live here.
- **Saturation and the latency cliff.** Under a threshold, latency is flat; one notch over, it goes vertical. Capacity problems don't ramp gracefully — they're a wall you hit.
- **Dependency and blast-radius failures.** Something you rely on (a database, a third party, DNS, a certificate, a config push) degrades, and the question becomes "is it us or them, and how far does it reach?"
- **Config- and deploy-induced.** The change nobody counts as a change: a feature flag, a config value, a cert rotation, a dependency bump. Overwhelmingly the most common *trigger*, which is why the first triage question is always "what changed?"
- **Data-shaped failures.** One customer's pathological input, a hot key, a shard that's 100x the others — failure that correlates with *data*, not load, and hides in every aggregate.

## The triage sequence — the first fifteen minutes

Order is everything. Each step is chosen because it either **stops the bleeding** or **cuts the search space fastest**.

1. **Confirm it's real, and scope it — from the user's side.** Golden-signals dashboard first. Is it errors or latency? All users or some? One region, one endpoint, one tenant? You do this *first* because scope reframes the entire hunt: "all users, all endpoints" and "one customer, one endpoint" are different investigations, and guessing wrong wastes the whole fifteen minutes.
2. **Ask "what changed?"** In the same breath, pull the deploy/config/flag timeline and line it up against *when the graph turned*. The overwhelming majority of incidents are triggered by a change, and a tight correlation between "graph broke at 14:02" and "flag flipped at 14:01" is often the entire diagnosis. Cheap, fast, highest prior — so it goes near the top.
3. **Decide: mitigate now or diagnose more?** If users are actively hurting and step 2 gave you a plausible recent change, **roll it back / flip the flag off first and root-cause after.** This is the staff fork and it is counterintuitive to engineers who want to *understand*. Understanding is a luxury; stopping the bleeding is the job. (More in [when to stop](#when-to-stop-debugging).)
4. **Is it us or them?** Read your boundary metrics: are *your* dependencies slow/erroring? If the database or a third party is the source, the whole downstream investigation changes to "shield ourselves and escalate to them," not "find our bug."
5. **Localize.** Only now, with scope and blast radius known, do you go deep — traces to find the guilty hop, logs (with the correlation ID) for the exact failure. You've earned the right to zoom in because the previous steps told you *where*.

The through-line: **stabilize and scope before you understand.** Juniors invert steps 3 and 5 — they dive into logs to satisfy curiosity while users burn.

## Localizing the fault — bisection here

The generic instinct is right — halve the search space — but the *axes* you bisect on are specific to this domain:

- **Bisect in time.** "It was fine at 14:00, broken at 14:05, what crossed that line?" The deploy/config/flag timeline turns a vague "it's broken" into a short list of suspects. This is your highest-yield cut and why "what changed?" is triage step 2.
- **Bisect the topology.** Is it one host, one replica, one availability zone, one shard — or all of them? "Only replica 3 is throwing" instantly collapses a system-wide mystery to a single-node problem (bad disk, bad deploy target, corrupt local cache). Pull the sick node from rotation and confirm the errors leave *with* it.
- **Bisect the request path.** Traces cut the call graph: the latency is *before* the DB span or *inside* it. Each hop you clear removes a whole subsystem from suspicion.
- **Bisect by cohort.** Split the traffic: is it one endpoint, one client version, one tenant, one region? A failure that correlates with a *dimension* names its own cause — "only mobile clients on the new app version" is nearly a diagnosis.
- **Bisect us-vs-them at the boundary.** Every dependency call you've instrumented is a cut point: their latency high, our self-time low → not our bug. This single question routes the entire rest of the incident.

The meta-skill: reach for the axis that, *given what the graphs already show*, most evenly splits the remaining possibilities. Don't bisect the request path if the scope already screams "one region."

## The hard bugs — and how to corner each

- **The cascading / retry storm.** Nightmare because it's a feedback loop with no single culprit — by the time you look, everything is red and the original trigger is buried. **Corner it** by looking for the *first* thing to move (the earliest anomaly on the timeline, before the pile-on) and by breaking the loop rather than fixing the root: shed load, disable retries, open the circuit breaker, let the system drain. You stop the amplifier first and autopsy the seed later.
- **The heisenbug under load.** Reproduces only at production concurrency and vanishes the instant you attach a debugger or drop to a test rig — a race, a lock, a pool exhaustion that needs *real* contention. **Corner it** by refusing to reproduce it locally at all; instead reason from production evidence (traces showing the wait, metrics showing the saturating resource) and, when safe, provoke it deliberately with a load test that recreates the concurrency. The bug lives in the load, so you must debug it *in* load.
- **The slow leak.** Connections, memory, descriptors, queue depth creeping over hours or days until a cliff. Invisible in any instantaneous view because every snapshot looks healthy. **Corner it** by watching the *derivative over time* — a resource whose baseline ratchets up and never recovers between deploys — and by correlating the cliff's period with a deploy or a traffic pattern. The tell is the trend line, never the value.
- **The clock / time bug.** Certificate expiry, token TTLs, a cron that fires at a boundary, NTP skew making nodes disagree on "now," daylight-saving math. Nightmare because it's *time*-triggered, not load-triggered, so it ignores all your traffic-based intuition and strikes a quiet system. **Corner it** by treating "it broke at a suspiciously round time" or "it broke with no traffic change" as a signature, and checking expiries and scheduled jobs early.
- **The poison data / hot key.** One tenant, one key, one malformed record that's 100x the norm — melting a single shard while every aggregate looks fine. **Corner it** by breaking out per-tenant / per-key / per-shard instead of trusting the average, and hunting the outlier. Aggregates are where this bug hides; disaggregation is where it dies.

## False trails — symptoms that point at the wrong cause

- **High CPU / high memory on a box.** Tempting to blame, usually a *symptom*, not the cause — the node is busy *because* of the retry storm or the slow dependency upstream. Chase the utilization and you treat the fever, not the infection.
- **A dramatic error in the logs.** The scariest stack trace is often a routine, always-present warning you only *noticed* because you went looking. Before you anchor on it, check whether it was there *before* the incident. Log lines have no sense of "normal"; you supply it.
- **The most recent deploy — when it's actually a slow-burn.** "It started right after the deploy" is usually gold (see triage), but occasionally the deploy merely *coincided* with a leak or a data threshold finally tipping over. If a rollback doesn't fix it fast, stop forcing the deploy narrative.
- **The dependency everyone loves to blame.** "It's always the database / the network / DNS." Sometimes true, but a lazy default. Verify with boundary metrics before you escalate to another team — being wrong here burns trust and an hour.
- **Correlation from a shared cause.** Two services degrade together and it looks like one broke the other, when both are victims of a third thing (a saturated node they share, a common dependency). Don't infer causation from co-timing; find the earliest mover.
- **The average that looks fine.** p50 flat, "looks healthy," while p99 is a disaster and a subset of users are in agony. An average is the single most reliable way to *miss* a real incident. Always read the tail.

## When to stop debugging

The hardest judgment in the discipline, and the clearest staff/senior tell: **root-causing and mitigating are different activities, and during user pain, mitigation wins.**

- **Mitigate first when users are actively hurting and you have any lever.** Roll back the recent change, flip the flag, shed load, fail over, drain the bad node, serve degraded. You do *not* need to understand the bug to stop it. The error budget ([SLIs, SLOs & error budgets](./lessons/L02-slis-slos-error-budgets.md)) is being spent every minute you spend "understanding" — the postmortem is where understanding belongs.
- **The default under uncertainty is rollback.** If a recent change is even *plausibly* implicated, reverting is nearly always faster and safer than diagnosing forward. A rollback that turns out unnecessary costs minutes; a diagnosis-first approach that's wrong costs the whole incident. Bias to the reversible action.
- **Keep root-causing only when** mitigation isn't obvious, the bleeding is slow (budget allows), or acting blind risks making it worse (e.g., a failover that could split-brain your data). Then you diagnose *deliberately*, not frantically.
- **Preserve evidence while you stabilize** — this is what makes a staff engineer's rollback not cost you the postmortem. *Before* you roll back and erase the crime scene: screenshot the dashboards, note timestamps, grab a few example trace IDs, capture a heap/thread dump if a process is the suspect, snapshot the bad node instead of just killing it, and copy the log queries. Then mitigate freely. You've bought the outage's end *and* kept the ability to learn from it — the whole point of a blameless [incident response & postmortem](./lessons/L05-incident-response-and-postmortems.md) practice.

The mantra: **stop the bleeding, then find the wound.** Understanding is owed to the postmortem, not the incident.

## See also

- [Tools — the Instrument Panel](./tools.md) — the instruments this playbook drives.
- [Concepts — the route up](./concepts.md) — why reliability is a measured, budgeted property.
- [Incident response & blameless postmortems](./lessons/L05-incident-response-and-postmortems.md) · [Designing for failure](./lessons/L08-designing-for-failure.md) — the sibling rungs this leans on.
- [Incident Response & Blameless Postmortems](../incident-response/_index.md) · [Backend & Application Performance](../backend-performance/_index.md) — deep-dive guides.
