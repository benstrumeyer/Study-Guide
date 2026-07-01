---
title: "Concepts — the route up"
type: concepts
tags:
  - type/concepts
  - skill/sre
---

# Concepts — the route up

> The single idea that organizes the discipline, and why the rungs climb in this order.

## The one idea: reliability is an engineered property, not a hope

Most teams treat reliability as a *mood* — "it's usually fine" — and discover its limits only during an outage. SRE's founding move is to treat reliability as a **measurable, budgeted, engineered property** of the system, exactly like latency or correctness. You decide *how* reliable it needs to be (from the user's perspective), you *measure* whether you're hitting that, and you *spend* the gap between perfect and target as a budget that buys you the freedom to ship. Everything in this guide is downstream of that one reframe.

This matters for interviews because it's the difference between sounding like someone who *fights fires* and someone who *runs a fire department*. The first reacts; the second has SLOs, budgets, runbooks, and a policy. Hiring managers for any ops-adjacent or founding role are listening for the second.

## Why this order

**Rungs 1–2 — the contract.** First the premise (L01): reliability is the most important feature, and it's defined by the user's *experience of failure*, not by server uptime. Then the core instrument (L02): SLIs, SLOs, and error budgets — the contract that turns "be reliable" into a number you can manage and trade against.

**Rungs 3–5 — operate the live system.** You can't manage what you can't see (L03 observability), you can't respond to what you don't get told about correctly (L04 alerting that pages on real symptoms, not noise), and when it breaks you need a calm, blameless lifecycle (L05 incident response + postmortems). These three are the daily reality of keeping something running.

**Rungs 6–7 — scale the operation.** Reliability work that requires endless manual effort doesn't scale, so you cap and automate **toil** (L06). And you get ahead of demand instead of being surprised by it through **capacity planning and load testing** (L07).

**Rungs 8–9 — earn resilience.** You stop assuming dependencies behave: you **design for failure** (L08 — timeouts, retries, circuit breakers, bulkheads, graceful degradation), then you **prove** it by deliberately injecting failure (L09 — chaos engineering, load tests, tested restores) instead of hoping.

**Rung 10 — the policy and the org.** Finally, reliability becomes a *tradeoff you manage on purpose*: an error-budget policy, healthy on-call, and the velocity-vs-reliability balance — including how you stand all of this up from zero as the first/only engineer.

## How this guide relates to its siblings

This is the **umbrella**, deliberately. Several rungs have a dedicated deep-dive guide (SLOs, observability/OpenTelemetry, incident response, release management, the Processes collection). The job of this guide is to give you the *whole shape* and the vocabulary, so those deep dives slot into a coherent picture instead of being ten unrelated topics. When a lesson here has a deeper home, it links there rather than duplicating it.

## The honest framing for interviews

You do not need to have run a planet-scale SRE org to speak this language credibly. What earns trust is **calm specificity about failure**: being able to say "here's the SLI I'd pick, here's where this degrades gracefully, here's what would page me, here's what I'd load-test first." If you're light on a pillar (say, you've never owned full observability end-to-end), the discipline gives you the *honest* version: name it, then say which boring proven tool you'd reach for and who you'd pull in — which is itself a senior-reliability instinct. The goal is fluency and judgment, not a résumé of outages survived.

## How to climb

Reliability is an operating discipline, so practice operationally: take one real system you've built and narrate it through each rung — its SLO, its observability, its toil, its failure modes, what you'd chaos-test. Use the [rubric](./rubric.md) to find your level, climb one rung at a time, and follow the deep-dive links when a rung is live for your role. Terms are in the [dictionary](./dictionary.md).
