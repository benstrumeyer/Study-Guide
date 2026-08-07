---
title: "Concepts — the route up"
type: concepts
tags:
  - type/concepts
  - skill/dx
---

# Concepts — the route up

> The single idea that organizes the discipline, then each rung's concept cluster with a one-line **Handle** and its lesson link.

## The one idea: your users are engineers, and friction is a tax they all pay

Every day an engineer waits on a ticket, fights a flaky deploy, copies boilerplate, or debugs a "works on my machine" gap, they pay a **friction tax** — and it's charged to *every* engineer, on *every* task, forever. Platform engineering is the discipline of removing that tax by building the **golden path**: the easiest, safest, best-supported way to build and ship, offered as a **product** to your fellow engineers. The founding reframe is that you are not building infrastructure for its own sake — you are building a product whose users happen to be developers, and its success is measured the way any product is: adoption, satisfaction, and the outcomes it unlocks (Team Topologies; DORA).

This is the difference between a **paved road** and a **cage**. A cage is a mandated gate people resent and route around. A paved road is so good that people *choose* it — and that voluntary adoption is the entire test of whether you've built a platform or just imposed a bottleneck.

## Why this order

The rungs climb from *mindset* → *building the road* → *making it findable and measured* → *running it as a product with org judgment*. You cannot run a platform as a product (rung 10) before you can measure it (9), and you can't measure adoption of a road nobody can find (8). Each rung assumes only the ones below it.

---

## Rung 1 — The friction tax

**Cluster:** DX as leverage; friction compounds across every engineer and every task; cognitive load (Team Topologies) as the thing you're really fighting; why smoothing your *own* workflow isn't yet platform work.

**Handle:** *Friction is a tax charged to every engineer on every task — remove it once, everyone stops paying.*

→ [L01 — The friction tax](./lessons/L01-the-friction-tax.md)

## Rung 2 — Paved road, not cage

**Cluster:** The golden-path mindset; paved road (optional, best-default, well-supported) vs cage (mandated gate people route around); guardrails over gates; adoption earned by being the easiest path.

**Handle:** *A paved road is chosen because it's easiest; a cage is obeyed because it's mandatory — build the first.*

→ [L02 — Paved road, not cage](./lessons/L02-paved-road-not-cage.md)

## Rung 3 — Self-service, not tickets

**Cluster:** Removing the human-in-the-loop for provisioning; ticket-ops as an anti-pattern; self-service infrastructure, IaC modules, guardrailed automation; reducing cognitive load by hiding undifferentiated heavy lifting.

**Handle:** *If shipping requires waiting on you, you're the bottleneck — turn requests into a self-serve button.*

→ [L03 — Self-service, not tickets](./lessons/L03-self-service-not-tickets.md)

## Rung 4 — Service templates & scaffolding

**Cluster:** Standardized service templates; scaffolding a new service to production-ready in minutes; batteries-included defaults (logging, health checks, CI wiring, observability); consistency-by-default so every service starts on the paved road.

**Handle:** *A new service should start complete and consistent — not as a blank repo everyone rebuilds by hand.*

→ [L04 — Service templates & scaffolding](./lessons/L04-service-templates-and-scaffolding.md)

## Rung 5 — Local/prod parity & fast feedback

**Cluster:** Closing the inner loop; local-vs-prod parity (Twelve-Factor dev/prod parity, dev containers, ephemeral environments); reproducibility; killing "works on my machine"; fast feedback as the highest-leverage DX lever.

**Handle:** *The faster and truer the inner loop, the more real engineering fits in a day.*

→ [L05 — Local/prod parity & fast feedback](./lessons/L05-local-prod-parity-fast-feedback.md)

## Rung 6 — CI/CD as a product

**Cluster:** Treating the pipeline as a product engineers depend on; fast, reliable, trustworthy delivery; self-serve deploys and rollbacks; flaky-pipeline erosion of trust; the outer loop as a first-class DX surface.

**Handle:** *A pipeline engineers trust and self-serve is a product; one they fight and wait on is a bottleneck.*

→ [L06 — CI/CD as a product](./lessons/L06-cicd-as-a-product.md)

## Rung 7 — Golden-path docs

**Cluster:** Docs-as-product; the golden path needs a map; discoverability of the right way to do a thing; runnable/copy-paste-correct docs; docs that live next to the code and templates they describe (TechDocs-style).

**Handle:** *A paved road nobody can find is still a wilderness — the docs are the road signs.*

→ [L07 — Golden-path docs](./lessons/L07-golden-path-docs.md)

## Rung 8 — The internal developer portal

**Cluster:** The Backstage-shaped portal; the service catalog (what exists, who owns it, its health); one front door aggregating catalog + software templates + docs; discoverability and ownership at scale.

**Handle:** *One front door where every service, owner, template, and doc is discoverable — the platform's UI.*

→ [L08 — The internal developer portal](./lessons/L08-internal-developer-portal.md)

## Rung 9 — Measuring DX (DORA + satisfaction)

**Cluster:** You can't improve what you don't measure; DORA's four keys (deployment frequency, lead time for changes, change failure rate, MTTR); qualitative signals (developer-satisfaction surveys, SPACE); measuring the platform's *outcomes*, not its output.

**Handle:** *Measure the road's traffic and the drivers' satisfaction — DORA for flow, surveys for how it feels.*

→ [L09 — Measuring DX (DORA + satisfaction)](./lessons/L09-measuring-dx-dora-satisfaction.md)

## Rung 10 — Platform as a product

**Cluster:** Platform-as-a-product (engineers are your users; adoption is earned, not mandated); the Thinnest Viable Platform; Team-Topologies staffing (platform team enabling stream-aligned teams); and the senior judgment to know when a platform team is **premature** and refuse to build one.

**Handle:** *Run it like a product with users you must win — and know when the honest answer is "not yet."*

→ [L10 — Platform as a product](./lessons/L10-platform-as-a-product.md)

---

## How this guide relates to its siblings

This is the **umbrella** for the developer-facing platform. Several rungs have dedicated deep-dive guides: [cicd-pipelines](../cicd-pipelines/_index.md) and [github-actions](../github-actions/_index.md) for rung 6, [environments](../environments/_index.md) and [docker](../docker/_index.md) for rung 5, [terraform](../terraform/_index.md) for rung 3, [sre-reliability-engineering](../sre-reliability-engineering/_index.md) for the operability side, and [staff-level-thinking](../staff-level-thinking/_index.md) for the org judgment in rung 10. This guide's job is the *whole shape and the mindset* — where those slot in and why. When a rung has a deeper home, it links there rather than duplicating it.

## How to climb

Platform work is judged by adoption, so practice by picking one real thing you've built for other engineers and narrating it up the ladder: is it a road or a cage, is it self-serve, does a new service start on it, can people find it, do you know its DORA numbers? Use the [rubric](./rubric.md) to find your level, climb one rung at a time, and follow the deep-dive links when a rung is live for your role. Terms are in the [dictionary](./dictionary.md).
