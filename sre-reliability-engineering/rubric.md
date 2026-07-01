---
title: "Rubric — SRE / Reliability Engineering"
type: rubric
tags:
  - type/rubric
  - skill/sre
---

# Rubric — rate yourself 1–10

> Find the highest level *consistently* true of you when describing a real system you've run. Most product-strong engineers sit at **3–5**: they ship and can debug, but can't state an SLO, don't think in error budgets, and treat reliability as firefighting rather than a discipline.

## The ladder

| Rung | Where you are |
|---|---|
| **1** | You notice the system is down when someone tells you. Reliability = reacting to breakage. |
| **2** | You have some monitoring dashboards but watch them only after an incident. |
| **3** | You add logging and alerts ad hoc; alerts are noisy and often ignored. |
| **4** | You can debug a live incident competently, but there's no target for "how reliable should this be." |
| **5** | You measure uptime/latency, but as vanity metrics — not tied to user experience or a budget. |
| **6** | You can define an **SLI/SLO** for a service and alert on symptoms users actually feel. |
| **7** | You run **error budgets**: reliability work vs. feature work is a deliberate, defensible tradeoff. |
| **8** | You **design for failure** by default — timeouts, retries, circuit breakers, graceful degradation — and you measure toil and automate it down. |
| **9** | You **prove** resilience (load tests, chaos/failure injection, tested restores) instead of assuming it, and run blameless postmortems that change the system. |
| **10** | You run reliability as a **function and a policy** — capacity planned, on-call healthy, error-budget policy agreed with stakeholders — and can stand it up from zero as the first engineer. |

## Dimension self-check (1–10 each)

- **Measurement** — can I define an SLI/SLO and an error budget for a real service? → [L02](./lessons/L02-slis-slos-error-budgets.md)
- **Observability** — can I answer a *new* question about a live system without new code? → [L03](./lessons/L03-observability-metrics-logs-traces.md)
- **Alerting health** — do my alerts page on user-felt symptoms, rarely, without fatigue? → [L04](./lessons/L04-alerting-that-doesnt-lie.md)
- **Incident discipline** — mitigate-first, calm comms, blameless learning? → [L05](./lessons/L05-incident-response-and-postmortems.md)
- **Toil control** — do I cap and automate manual ops work? → [L06](./lessons/L06-eliminating-toil-and-automation.md)
- **Capacity** — do I know my headroom and load-test before traffic does? → [L07](./lessons/L07-capacity-planning-and-load.md)
- **Resilience design** — do I assume dependencies fail and degrade gracefully? → [L08](./lessons/L08-designing-for-failure.md)
- **Proof** — do I inject failure and test restores, not just hope? → [L09](./lessons/L09-chaos-engineering-resilience-testing.md)
- **Policy** — is reliability-vs-velocity an explicit, agreed tradeoff? → [L10](./lessons/L10-reliability-vs-velocity.md)

## How to score honestly

Pick one system you've run and try to state: its SLI and SLO, its current error budget status, the last alert that paged you and whether it was real, the biggest source of toil, and what you'd chaos-test first. The questions you *can't* answer name your gaps — and your rung.
