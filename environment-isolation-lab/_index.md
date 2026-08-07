# Environment Isolation Lab

This is a hands-on lab, not a concepts course. By the end you will have built two genuinely isolated Cloudflare Workers deployments — real staging and real production — and be able to prove, with commands and transcripts, that there is no mechanism by which staging can touch production. Every rung produces something concrete: a deployed URL, a written inventory, a failed crossing attempt, a checklist, a rehearsed rollback, a signed attestation. The standard throughout is "no mechanism," not "we're careful."

The theory that sits underneath this lab — what environments are for, what deploy processes are supposed to guarantee — lives in [../environments/_index.md](../environments/_index.md) and [../processes/_index.md](../processes/_index.md). Read those if you want the conceptual scaffolding; come here to actually build the thing and break it on purpose.

Cost, qualitatively: free-tier Cloudflare Workers is enough for the whole lab — no card required for the core exercises. Time is the real cost: the early rungs are 30-60 minutes each, the middle rungs (data flow, access chain, secrets) run half a day apiece once you're doing the proof steps properly, and the adversarial pass in Rung 9 deserves an unhurried afternoon. This is not a lab you rush through in one sitting.

## Start here

- [./rubric.md](./rubric.md) — how each rung gets graded as done
- [./concepts.md](./concepts.md) — the vocabulary and mental models this lab assumes
- [./high-level-lesson.md](./high-level-lesson.md) — the one-page version of the whole arc
- [./dictionary.md](./dictionary.md) — terms and Wrangler commands, defined once
- [./tools.md](./tools.md) — what you need installed and configured before Rung 1
- [./debug.md](./debug.md) — what to do when a rung won't cooperate
- [./checklists.md](./checklists.md) — the reusable artifact this lab produces: pre-deploy, deploy, post-deploy, and rollback checklists you'll actually use again

## The ladder

| Lesson | Tier | What you'll build or prove |
|---|---|---|
| [L01 — Deployment Is What Makes It Real](./lessons/L01-deployment-makes-it-real.md) | Beginner | A Worker on the internet, its URL written down, and a note on how its risk profile changed the moment it got one |
| [L02 — Two of Everything, and One of Them Is Production](./lessons/L02-two-of-everything.md) | Novice | A second Worker at a second URL, one declared production in writing, both proven to be physically separate objects |
| [L03 — What Isolation Actually Means — The Coupling Inventory](./lessons/L03-what-isolation-means.md) | Novice | A committed coupling inventory: every candidate wire between environments, marked cut / to-cut / accepted-with-reason |
| [L04 — Trace the Data Flow — Prove No Read or Write Crosses](./lessons/L04-trace-the-data-flow.md) | Intermediate | Separate KV/D1 per environment, a diagram, and a transcript of crossing attempts failing |
| [L05 — Trace the Access-Control Chain — Human to Production Change](./lessons/L05-trace-the-access-chain.md) | Intermediate | The full human-to-production-change sequence written down, plus a deliberately under-scoped token refused on tape |
| [L06 — Secret Custody — Write-Only by Design](./lessons/L06-secret-custody.md) | Intermediate | Distinct per-environment secrets, and a staging credential refused by a production dependency |
| [L07 — The Deploy Pipeline — Retiring the Laptop](./lessons/L07-the-deploy-pipeline.md) | Advanced | Both deploys running in CI with scoped tokens, a promoted immutable version, and the laptop's production access actually revoked |
| [L08 — Checklists, and Rollback as a Button](./lessons/L08-checklists-and-rollback.md) | Advanced | ./checklists.md filled in for real, plus a rehearsed rollback against production with a timed wall-clock result |
| [L09 — Prove It — The Adversarial Pass and the Attestation](./lessons/L09-prove-it.md) | Expert | Every coupling attacked on purpose, transcripted, and rolled into a dated, signed isolation attestation |
| [L10 — Scaling the Pattern — From Two Workers to a Real Estate](./lessons/L10-scaling-the-pattern.md) | Master | The topology reproduced as code, plus a written findings note from auditing a system you didn't build |

## Companion guides

- [../environments/_index.md](../environments/_index.md) — the concept of environments this lab makes concrete
- [../processes/_index.md](../processes/_index.md) — deploy-process theory this lab exercises hands-on
- [../production-access-discipline/_index.md](../production-access-discipline/_index.md) — the norms behind Rung 5's access-chain trace
- [../data-custody/_index.md](../data-custody/_index.md) — the broader discipline behind Rung 4's data-flow trace
- [../dev-tooling-hygiene/_index.md](../dev-tooling-hygiene/_index.md) — the Wrangler and CLI habits this lab depends on
- [../secrets-management/_index.md](../secrets-management/_index.md) — the theory behind Rung 6's write-only secret custody
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md) — the pipeline patterns Rung 7 builds toward
- [../release-management/_index.md](../release-management/_index.md) — versioning and promotion concepts behind Rung 7
- [../zero-downtime-operations/_index.md](../zero-downtime-operations/_index.md) — the operational discipline behind Rung 8's rollback
- [../serverless-architecture/_index.md](../serverless-architecture/_index.md) — the Workers platform model this whole lab runs on
