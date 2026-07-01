---
title: "SRE — Reliability Engineering as a Discipline"
type: index
tags:
  - type/index
  - skill/sre
  - skill/reliability
---

# SRE — Reliability Engineering as a Discipline

> The umbrella over everything that keeps a system *running*, not just *working*. Most teams have the parts — monitoring, alerts, deploys — scattered with no philosophy connecting them. This guide is the front door: it names the discipline (the Google-SRE model), ties the pillars together, and gives you the **vocabulary to talk like someone who owns reliability**, not someone who knows its pieces. A 10-rung ladder from "I notice when it's down" to "I run reliability as an engineering function with budgets and policy."

## The route up

- [rubric](./rubric.md) — rate yourself 1–10; find your rung.
- [concepts](./concepts.md) — the through-line and why the rungs are ordered this way.
- [dictionary](./dictionary.md) — every term.

## The 10 rungs

| # | Lesson | The one-line skill |
|---|---|---|
| 1 | [Reliability is a feature](./lessons/L01-reliability-is-a-feature.md) | The SRE premise: reliability is the most important feature, measured from the user's experience of failure. |
| 2 | [SLIs, SLOs & error budgets](./lessons/L02-slis-slos-error-budgets.md) | The core contract: measure the right signal, set a target, spend the budget deliberately. |
| 3 | [Observability — metrics, logs, traces](./lessons/L03-observability-metrics-logs-traces.md) | Be able to ask *new* questions of a live system without shipping new code. |
| 4 | [Alerting that doesn't lie](./lessons/L04-alerting-that-doesnt-lie.md) | Alert on symptoms users feel, page rarely, and protect on-call from fatigue. |
| 5 | [Incident response & blameless postmortems](./lessons/L05-incident-response-and-postmortems.md) | Mitigate first, communicate steadily, learn without blame. |
| 6 | [Eliminating toil & automation](./lessons/L06-eliminating-toil-and-automation.md) | Cap manual operational work and convert it into systems. |
| 7 | [Capacity planning & load](./lessons/L07-capacity-planning-and-load.md) | Know your headroom before traffic finds it for you; load-test on purpose. |
| 8 | [Designing for failure](./lessons/L08-designing-for-failure.md) | Timeouts, retries, circuit breakers, bulkheads, graceful degradation — assume everything fails. |
| 9 | [Chaos engineering & resilience testing](./lessons/L09-chaos-engineering-resilience-testing.md) | Prove resilience by injecting failure deliberately, not by hoping. |
| 10 | [Reliability vs. velocity](./lessons/L10-reliability-vs-velocity.md) | Run reliability as a policy and a tradeoff — especially as the only/first engineer. |

## How this relates to the deep-dive guides

This is the **map**; several rungs have a dedicated full guide that goes deeper. Use this to understand the discipline, then drill the specifics:

- SLOs/alerting → [SLOs, Error Budgets & Alerting](../slos-and-alerting/_index.md)
- Observability → [OpenTelemetry & the Observability Discipline](../opentelemetry/_index.md) · [New Relic](../new-relic/_index.md)
- Incidents → [Incident Response & Blameless Postmortems](../incident-response/_index.md)
- Safe deploys → [Release Management — Feature Flags & Safe Deploys](../release-management/_index.md) · [Environments](../environments/_index.md)
- Infra → [Kubernetes](../kubernetes/_index.md) · [Terraform](../terraform/_index.md)
- Reliability of changes & integrations → the [Processes — How to Not Blow Everything Up](../processes/_index.md) collection
- Performance under load → [Backend & Application Performance](../backend-performance/_index.md)

## How to use it

Find your rung on the [rubric](./rubric.md), read the lesson one above it, and — because this is an *operating* discipline — practice by describing your own current/past systems in these terms (what's your SLO? where's your toil? what would you chaos-test first?). Reliability fluency is mostly the ability to narrate a system's failure behavior calmly and specifically.
