---
title: "Rubric — Developer Experience & Platform Engineering"
type: rubric
tags:
  - type/rubric
  - skill/dx
---

# Rubric — rate yourself 1–10

> Find the highest level *consistently* true of you when describing a real platform, internal tool, or golden path you've built for other engineers. Most product-strong engineers sit at **3–5**: they can make *their own* setup smooth, but they've never treated other engineers as *users*, never measured friction, and confuse a mandated gate with a paved road.

## The ladder

| Rung | Where you are |
|---|---|
| **1** | You feel the friction (slow setup, flaky deploys, copy-paste boilerplate) but treat it as normal cost, not a tax you could remove. |
| **2** | You script or document *your own* workflow, but any improvement is personal and doesn't spread to the team. |
| **3** | You build shared tooling, but it's a **mandated gate** — a cage everyone must pass through — not something people *choose* because it's the easiest path. |
| **4** | You reduce ticket-ops with some **self-service** (a script, a Terraform module) so people provision without waiting on you. |
| **5** | You ship **service templates / scaffolding** so a new service starts consistent and batteries-included, not from a blank repo. |
| **6** | You close the inner loop: reproducible **local-vs-prod parity** and fast feedback, so "works on my machine" stops being a phrase. |
| **7** | You treat **CI/CD as a product** — fast, trustworthy, self-serve pipelines engineers rely on rather than fight. |
| **8** | You make the golden path **discoverable**: golden-path docs and a **service catalog / internal developer portal** so people find the paved road without asking. |
| **9** | You **measure DX** — DORA metrics (deploy frequency, lead time, change-fail rate, MTTR) plus developer-satisfaction signals — and drive improvements from the numbers. |
| **10** | You run the platform **as a product**: engineers are your users, adoption is *earned not mandated*, you staff it with Team-Topologies judgment, and you know when a platform team is **premature** and refuse to build one. |

## Dimension self-check (1–10 each)

- **Mindset** — do I see friction as a removable, compounding tax on every engineer? → [L01](./lessons/L01-the-friction-tax.md)
- **Paved road** — is my path chosen because it's easiest, not because it's mandatory? → [L02](./lessons/L02-paved-road-not-cage.md)
- **Self-service** — can engineers provision and ship without a human in the loop? → [L03](./lessons/L03-self-service-not-tickets.md)
- **Scaffolding** — does a new service start consistent and complete in minutes? → [L04](./lessons/L04-service-templates-and-scaffolding.md)
- **Parity & feedback** — is the inner loop reproducible and fast? → [L05](./lessons/L05-local-prod-parity-fast-feedback.md)
- **Delivery** — is CI/CD fast, reliable, and self-serve — a product, not a bottleneck? → [L06](./lessons/L06-cicd-as-a-product.md)
- **Docs** — is the golden path documented and findable without asking? → [L07](./lessons/L07-golden-path-docs.md)
- **Portal** — is there one place to discover services, owners, templates, and docs? → [L08](./lessons/L08-internal-developer-portal.md)
- **Measurement** — do I track DORA + satisfaction and act on them? → [L09](./lessons/L09-measuring-dx-dora-satisfaction.md)
- **Product & org** — do I run the platform as a product and know when it's premature? → [L10](./lessons/L10-platform-as-a-product.md)

## How to score honestly

Pick one thing you've built *for other engineers* — a template, a pipeline, a script, a portal — and try to answer: Would people use it if it weren't required? How long does a new service take to reach production on it? What's your team's deploy frequency and lead time? When did an engineer last get stuck and *couldn't find* the paved path? The questions you can't answer name your gaps — and your rung.
