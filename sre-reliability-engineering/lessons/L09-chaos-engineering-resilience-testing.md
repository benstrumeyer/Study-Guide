# Chaos Engineering & Resilience Testing

> You only *know* a system is resilient if you've made it fail on purpose. This lesson teaches the chaos method — hypothesis, steady-state metric, small injection, controlled blast radius, observe, fix — the failures worth injecting, the prerequisites you must have first (real observability and *tested* restores), and the honest founding-engineer version that doesn't require a chaos platform on day one.

**Tier:** Resilience
**Lesson handle:** chaos-engineering-resilience-testing

## Intuition

Every system has a folder of resilience features nobody has ever seen fire. The retry with backoff. The circuit breaker. The "if the cache is down, fall back to the database" branch. The read replica that's supposed to take over. You wrote them, the tests for the happy path pass, and you *believe* they work. That belief is the problem.

Belief is not knowledge. The retry has a bug where it retries a non-idempotent write and double-charges. The circuit breaker's threshold is set so high it never trips. The cache-fallback path was written eighteen months ago, the DB schema drifted, and the fallback now throws on a column that no longer exists. None of this shows up until the cache actually dies at 2am — which is the single worst moment to discover that your carefully engineered resilience is fiction.

Chaos engineering is the discipline of moving that discovery from 2am-in-production to 2pm-on-a-Tuesday-when-you're-watching. You **make the failure happen on purpose, in a controlled way, while you're staring at the dashboard**, so you find out whether your resilience is real *before* a customer does. It is the experimental, empirical wing of reliability: the rest of this guide is about engineering and measuring reliability ([reliability is a feature](./L01-reliability-is-a-feature.md), [SLOs and error budgets](./L02-slis-slos-error-budgets.md)); this lesson is about *proving* it instead of assuming it.

The reframe that matters in the interview: chaos engineering is not "randomly breaking things to see what happens." That's just sabotage with a fun name. It's a **controlled experiment with a hypothesis** — closer to a scientist injecting a single variable than to a vandal. If you describe it as the former, you sound senior. If you describe it as the latter, you sound dangerous.

## What's actually happening

Chaos engineering is a science experiment applied to a running system. It has five moving parts, and the rigor lives in all five.

### 1. The hypothesis

You start with a *claim about resilience*, stated so it can be proven false. Not "let's see what breaks" but: **"If the cache layer dies, the service degrades to reading from the database and stays available, with latency rising but error rate staying flat."** That's a real hypothesis — it names the failure, the expected coping mechanism, and the expected outcome. The whole point of the experiment is to find out whether reality agrees with you. A good hypothesis usually maps directly onto a resilience feature you built in [designing for failure](./L08-designing-for-failure.md) — you're testing that the graceful-degradation path you wrote actually executes.

### 2. The steady-state metric

Before you touch anything, you define **what "the system is fine" looks like as a number you're already collecting.** This is your steady state — the normal, healthy behavior you expect to *keep* even while the failure is happening. Usually it's one of the [Golden Signals](./L03-observability-metrics-logs-traces.md): "error rate stays under 0.5%," "checkout success rate stays above 99%," "p99 latency stays under 2s." You measure it *before* injecting (to know your baseline), *during* (to see if it holds), and *after* (to confirm recovery). Without a steady-state metric you have no scoreboard — you're back to "see what happens," which is not an experiment.

### 3. The injection — the smallest real failure

You introduce **one** failure, the smallest one that tests the hypothesis. This is the variable. The common injections, roughly from safest to scariest:

- **Kill an instance / pod.** Terminate one node and confirm traffic reroutes and the orchestrator replaces it. Tests redundancy and health checks. This is the classic starting move (the original "Chaos Monkey" did exactly this).

  A scoped kill against a single labeled pod, the shape a tool like Chaos Mesh expects:

  ```yaml
  apiVersion: chaos-mesh.org/v1alpha1
  kind: PodChaos
  metadata:
    name: kill-one-cache-pod
  spec:
    action: pod-kill
    mode: one
    selector:
      labelSelectors:
        app: redis-cache
  ```
- **Add latency.** Inject 200ms–2s of delay into calls to a dependency. Tests whether your timeouts, retries, and the user experience hold up when something gets *slow* rather than dead — and slow is more common and more insidious than dead.
- **Drop a dependency.** Block network access to the cache, a downstream service, or a third-party API. This is the direct test of "if X dies, we degrade to Y." The purest test of a fallback path.
- **Exhaust a resource.** Fill a disk, pin CPU, eat memory, drain a connection pool. Tests saturation behavior — does the service shed load gracefully or fall over and corrupt something?

The discipline is **one variable at a time.** If you kill an instance *and* add latency *and* fill a disk simultaneously and something breaks, you've learned nothing about which one caused it. Inject one failure, observe, recover, then inject the next.

### 4. The blast radius

This is the safety mechanism that separates engineering from arson. The **blast radius is how much of the system the experiment can affect** — and you keep it as small as possible while still being meaningful. Smallest blast radius: one instance, one internal user, 1% of traffic, a single non-critical endpoint, a feature flag that scopes the failure to test accounts. You start tiny and *widen deliberately* only after the small version passes. And you always have an **abort switch** — a way to stop the experiment and restore normal operation in seconds the moment the steady-state metric breaks worse than you predicted. An experiment you can't instantly call off is not controlled.

### 5. Observe and fix

You run the experiment watching the steady-state metric, and one of two things happens. **The hypothesis holds** — the cache died, latency rose, error rate stayed flat, you have *evidence* (not faith) that the fallback works, and you write it down. Or **the hypothesis fails** — error rate spiked, the "fallback" threw, the retry storm took down the database. That's not a bad outcome; that's the entire value. You just found a real weakness in a controlled window instead of during a real outage. You fix what you learned, then re-run the experiment to confirm the fix. The output of a good chaos program is a steady stream of "we thought X was resilient, it wasn't, now it is."

### The non-negotiable prerequisites

You do **not** run chaos on a system you cannot see or cannot recover. Two hard prerequisites come before your first experiment:

1. **Real observability ([observability](./L03-observability-metrics-logs-traces.md)).** The entire experiment is "inject failure, watch the metric." If you can't watch the metric — if you don't have the Golden Signals dashboard, structured logs, and ideally tracing — you are injecting failure *blind*. You won't know if the steady state held, you won't be able to tell a successful degradation from a slow-motion disaster, and your abort trigger has nothing to fire on. Observability is the instrument panel. No panel, no flying.

2. **Tested restores ([backups and disaster recovery](../../processes/backups-and-disaster-recovery/_index.md)).** Chaos *will* eventually break something worse than you expected. Before you deliberately fail a stateful system, you must already know you can recover it. And here is the point that catches most people: **an untested backup is not a backup, it's a hope.** A backup job that "runs successfully" every night proves only that the job runs — not that the data is complete, not that it's uncorrupted, not that you can actually restore it within your recovery objective. The only thing that proves recoverability is *performing a restore* and verifying the result. Until you've done a real restore drill, you have no business injecting failure into anything that holds state. Tested restore first, chaos second.

## The workflow (copy this)

The founding-engineer playbook. Resist the urge to start with a platform.

1. **Confirm prerequisites.** Do you have a dashboard showing the metric you'd watch? Have you done a real restore of the relevant data store? If either is no, stop and fix that first — that work is more valuable than the chaos experiment anyway.
2. **Pick one resilience claim you're nervous about.** The fallback you've never seen fire, the retry you're not sure is bounded, the replica failover nobody's tested. Nervousness is a good signal — it's pointing at the gap.
3. **Write the hypothesis explicitly.** "If `<failure>`, then `<coping mechanism>` and `<steady-state metric>` holds." One sentence. If you can't write it, you don't understand the path well enough to test it yet.
4. **Define the steady-state metric and grab the baseline.** Look at the dashboard now, record the normal value. This is your scoreboard.
5. **Scope the smallest blast radius and rig the abort switch.** One instance, test accounts, off-peak. Know exactly how you'll stop and restore *before* you start.
6. **Run it in staging first.** Always. Staging is where you find the embarrassing failures cheaply. Inject, watch, recover.
7. **Fix what you learned, re-run to confirm.** A failed hypothesis is a found bug. Close it, then prove it's closed.
8. **Only then, consider a tiny scoped run in production** — and only because staging never perfectly mirrors prod (real traffic, real data volumes, real dependency behavior). Smallest possible blast radius, off-peak, abort switch armed, the infra owner in the loop. Production chaos is earned by clean staging runs and good observability, not assumed.

## Produce the artifact

Design **one small chaos experiment for a real system you work on** (a side project counts). Write down exactly four things — if you can't fill all four, the experiment isn't ready to run:

| Field | Your answer |
|---|---|
| **Hypothesis** | e.g. "If Redis is unreachable, the API falls back to Postgres and the read endpoint stays up, error rate < 1%." |
| **Steady-state metric** | e.g. "Read-endpoint error rate, baseline ~0.1%, measured on the existing dashboard." |
| **Injection** | e.g. "Block the app's network access to Redis (firewall rule / kill the local container) — one failure, nothing else." |
| **Blast radius + abort** | e.g. "Staging only, single instance; abort = restore the firewall rule / restart the container, recovery in seconds." |

The senior tell is the honest follow-up: write one sentence on **what you'd watch for that would make you abort early**, and one on **what a failed hypothesis would teach you**. That's the difference between someone who's run a controlled experiment and someone who's just heard the term.

## Pitfalls

- **Chaos without observability = a self-inflicted outage you can't even diagnose.** If you can't see the steady-state metric, you're not experimenting, you're vandalizing in the dark. Instrument first.
- **Chaos without blast-radius control = a real outage you caused.** No scope limit and no abort switch turns "experiment" into "incident." The control *is* the discipline.
- **Chaos before tested restores on stateful systems.** Injecting failure into data you've never proven you can recover is how a learning exercise becomes a data-loss event. Untested backup = hope, not safety.
- **Multiple variables at once.** Inject one failure. If three things change and something breaks, you've learned nothing actionable.
- **Treating a failed hypothesis as a failed experiment.** Finding the broken fallback *is the win*. The experiment that "passes" by surfacing a real weakness did its job.
- **Jumping straight to a chaos platform.** You don't need Gremlin or a Chaos Monkey fleet to start. Day one, you need a hypothesis, a metric, and the nerve to `docker stop` your own cache in staging while watching the dashboard.
- **Running it secretly.** Surprising your team with self-inflicted failure erodes trust and risks colliding with a real incident. Announce the experiment, name the window, name the abort plan. Controlled means *everyone knows*.

## The honest founding-engineer version

You will not run a chaos engineering *platform* on day one of a founding role, and you shouldn't pretend you have. What you should do — and what reads as genuinely senior — is the manual version of the same discipline:

> "We have graceful-degradation paths I designed but have never seen actually fire. Before I trust them, I want to manually kill those dependencies in staging — stop the cache, block the third-party API — with the dashboard up, and verify the fallbacks from our designing-for-failure work really execute. If they don't, better I find out on a Tuesday than a customer finds out at 2am."

That's the whole method in plain language: a hypothesis, a controlled injection, observation, a fix. No platform required — just the willingness to break your own system on purpose and watch. Manually killing your own dependencies in staging and confirming the [designing-for-failure](./L08-designing-for-failure.md) paths hold is the on-ramp; an automated chaos program is what you graduate to once the manual habit and the observability are solid. The judgment they're hiring for is the *instinct to prove resilience rather than assume it* — and that instinct costs nothing to demonstrate.

## Terms used

See the [dictionary](../dictionary.md) for full definitions: chaos engineering, hypothesis, steady state / steady-state metric, blast radius, abort switch, fault injection, latency injection, Chaos Monkey, graceful degradation, fallback, circuit breaker, redundancy, resilience, tested restore, recovery objective (RTO/RPO).

## Going deeper

- [Designing for Failure](./L08-designing-for-failure.md) — the resilience patterns (fallbacks, retries, circuit breakers, redundancy) that chaos experiments exist to *verify*. Read these two as a pair: L08 builds it, L09 proves it.
- [Observability — Metrics, Logs, Traces](./L03-observability-metrics-logs-traces.md) — the instrument panel chaos requires; you cannot run an experiment you can't watch.
- [Backups and Disaster Recovery](../../processes/backups-and-disaster-recovery/_index.md) — the tested-restore prerequisite; never inject failure into state you haven't proven you can recover.
- [Safe Change](../../processes/safe-change/_index.md) — the sibling discipline of shipping change without causing the very outages chaos is meant to find.
- Sibling rungs: [Incident Response and Postmortems](./L05-incident-response-and-postmortems.md) (what you do when failure isn't on purpose) and [Reliability vs. Velocity](./L10-reliability-vs-velocity.md) (how much of this investment is worth it, and when).
