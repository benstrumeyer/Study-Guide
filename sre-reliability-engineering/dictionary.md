---
title: "Dictionary — every term"
type: dictionary
tags:
  - type/dictionary
  - skill/sre
---

# Dictionary — every term used in this guide

**SRE (Site Reliability Engineering)** — treating operations as a software-engineering problem: reliability is measured, budgeted, and engineered rather than hoped for.

**Reliability** — whether the system does what users need *when they need it*, measured from the user's experience, not server-side uptime alone.

**SLI (Service Level Indicator)** — a measured signal of user-visible health, expressed as a ratio of good events to total (e.g. fraction of requests served < 300ms, fraction of requests non-5xx).

**SLO (Service Level Objective)** — the target for an SLI over a window (e.g. 99.9% of requests succeed over 28 days). The internal goal you manage to.

**SLA (Service Level Agreement)** — a *contractual* promise to a customer with consequences if missed. Usually looser than your internal SLO.

**Error budget** — the allowed amount of unreliability (1 − SLO). At 99.9% you may "spend" 0.1% on failures, risky deploys, and experiments. When it's exhausted, you slow down and fix reliability; when it's healthy, you ship freely.

**Error-budget policy** — the agreed rule for what happens when the budget runs out (e.g. feature freeze until reliability recovers). Turns reliability-vs-velocity into a pre-negotiated decision, not an argument.

**Observability** — the property that you can ask *new* questions about a system's internal state from its outputs, without shipping new code. Enabled by the three pillars.

**The three pillars** — **metrics** (cheap aggregate numbers over time), **logs** (discrete events with detail), **traces** (the path of one request across services). Together they answer what / why / where.

**Cardinality** — the number of distinct label/tag combinations on a metric. High cardinality is powerful for slicing but expensive; a common observability cost trap.

**Golden signals** — latency, traffic, errors, saturation: the four metrics that characterize most services' health.

**Alerting** — automated notification when a signal crosses a threshold. Good alerts page on **symptoms** users feel; bad alerts page on **causes** that may not matter.

**Symptom-based vs. cause-based alerting** — alert on "users see errors" (symptom) rather than "CPU is 90%" (cause), because the symptom is what matters and causes are many.

**Alert fatigue** — desensitization from too many/noisy alerts; the most common reason real incidents get missed. Reducing it is a reliability activity.

**Toil** — manual, repetitive, automatable operational work that scales with the system and produces no lasting value. SRE caps it (classically ~50%) and automates it down.

**On-call** — the rotation responsible for responding to pages. On-call *health* (sustainable load, fair rotation, good runbooks) is itself a reliability metric.

**Runbook** — a documented procedure for handling a specific alert or operation, so response doesn't depend on one person's memory.

**Incident** — an unplanned disruption or degradation requiring response. Has a lifecycle: detect → triage → mitigate → resolve → learn.

**Mitigate-first** — restore service before diagnosing root cause; users care about being back up, not about your investigation.

**MTTR / MTTD** — mean time to recover / to detect. Lowering these is often higher-leverage than preventing every incident.

**Blameless postmortem** — a write-up that examines *systems and contributing factors*, not individual fault, so people surface the truth and the system actually improves.

**Capacity planning** — forecasting demand and provisioning headroom ahead of it, so you scale before traffic forces the issue.

**Load testing** — deliberately driving synthetic traffic to find limits and validate headroom before real users do.

**Headroom** — the gap between current usage and capacity; your buffer against spikes.

**Designing for failure** — assuming every dependency will fail and building so the system degrades rather than collapses.

**Timeout** — a cap on how long you wait for a dependency, so one slow call doesn't hang everything.

**Retry (with backoff + jitter)** — re-attempting a failed call, spacing attempts out and randomizing, to recover from transient faults without causing a stampede.

**Circuit breaker** — stopping calls to a failing dependency for a cooldown so it can recover and you fail fast instead of piling on.

**Bulkhead** — isolating resources (pools, threads) so one overloaded component can't sink the whole system.

**Graceful degradation** — serving a reduced-but-useful experience when a dependency is down (e.g. cached data, read-only mode) instead of a hard error.

**Idempotency** — designing operations so repeating them is safe, which makes retries and recovery sound.

**Chaos engineering** — deliberately injecting failure (killing instances, adding latency, cutting dependencies) in a controlled way to prove resilience and find weaknesses before they find you.

**Disaster recovery (DR)** — the plan and capability to restore after major loss; measured by **RPO** (how much data you can afford to lose) and **RTO** (how fast you must be back).

**Tested restore** — actually restoring from a backup on a schedule, because an untested backup is a hope, not a backup.

**Velocity-vs-reliability tradeoff** — the central tension SRE manages: shipping fast vs. staying up. The error budget is the tool that makes it a number instead of a fight.
