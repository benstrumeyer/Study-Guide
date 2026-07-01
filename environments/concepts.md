# Environments — Local, Staging & Production Done Right — Concepts (the route up)

> Ten rungs explain why software needs a ladder of environments, how each rung sets up the next, and what falls apart when you skip one.

---

## L01 — Why Environments Exist

Every bug has a cheapest moment to catch it: the earlier in the delivery pipeline, the lower the blast radius and the lower the cost to fix. Environments are that delivery pipeline made concrete — each one is a controlled arena where a different class of problem surfaces before it can reach real users. Without this framing, "we need a staging server" sounds like overhead; with it, every environment has a job description and a reason to exist.

This rung grounds the entire ladder in economics and risk, not tradition. Once you accept that environments are bug filters, you can reason about how many filters you need, how fine-grained each one should be, and what it costs to skip one. Everything that follows is an elaboration of that single idea.

---

## L02 — The Environment Ladder: Local → Dev → Staging → Prod

With the "why" in place, L02 maps the standard topology: your laptop (local), a shared integration environment (dev/CI), a production-mirror (staging/pre-prod), and production itself — plus ephemeral preview environments at the top for per-branch isolation. Each rung has a distinct owner, lifetime, data policy, and failure tolerance.

```
  [you]  →  [team]  →  [mirror]  →  [users]
  local  →   dev   →   staging  →    prod
                             ↑
                      ephemeral/preview
                      (per PR, short-lived)
```

Understanding the ladder before diving into any individual rung lets you see the whole shape: code moves left-to-right, confidence accumulates, and each transition is a gate. L02 establishes the vocabulary every subsequent lesson uses.

---

## L03 — Environment Parity (dev/prod drift and why it bites)

Knowing the ladder exists is one thing; keeping the rungs similar enough to be useful is another. Parity is the discipline of minimizing the differences between environments so that a bug caught in staging is actually a bug that would appear in prod — and vice versa. Classic drift culprits: different OS versions, different database engines (SQLite in local, Postgres in prod), different timezone configs, stale seed data, and skipped background workers.

L03 follows L02 because you can't evaluate any environment until you know what it's supposed to resemble. It sets up the rest of the Core tier: once you care about parity, you immediately need to ask "what legitimately *should* differ between environments?" — which is exactly the question L04 answers.

---

## L04 — Configuration & Secrets Per Environment

The one thing that *must* differ between environments is configuration: database URLs, API keys, feature flags, log levels, third-party credentials. The 12-factor rule is crisp — store config in the environment, not in the build. This means your artifact (Docker image, compiled binary, JAR) is identical across every rung; only the environment-level variables change.

L04 is the load-bearing lesson for promotion. You cannot safely promote one immutable artifact up the ladder (L07) until config is externalized — otherwise you'd have to rebuild for each environment, which defeats the whole point of testing a specific artifact. This lesson cross-references the secrets-management guide for the vault/rotation mechanics; here the focus is on the *strategy*: what varies, how to inject it, and how to prevent leaking prod secrets into lower environments.

---

## L05 — Local Development Environments

With parity goals (L03) and config strategy (L04) established, L05 gets concrete about the developer's laptop. A good local env is fast to set up, reproducible across the team, and as prod-like as practicable without requiring a VPN or a cloud account. Tools: Docker Compose for dependent services, `.env` files (never committed) for local config overrides, and dev-specific seed data scripts.

The dependency on L03 and L04 is direct: you can't build a good local env without knowing what prod looks like (parity) and how to inject local credentials without hardcoding them (config). L05 also previews the data challenge — you need *some* data locally, but you can't use prod data — which L08 resolves fully.

---

## L06 — Staging That Actually Catches Bugs

Staging is the environment most teams have and most teams underinvest in. L06 diagnoses why staging fails (wrong data, skipped services, wrong traffic patterns, rarely exercised) and what it takes to make it genuinely useful: production-equivalent infrastructure, realistic (anonymized or synthetic) data, the same deployment pipeline that prod uses, and smoke + integration tests that run automatically on every deploy.

The lesson depends on L03 (staging must have parity or it's a false gate), L04 (staging gets its own real-but-non-prod credentials), and anticipates L08 (realistic data is the single biggest factor in staging quality). It also cross-references the cicd-pipelines guide for the test-automation layer that makes staging gates automatic rather than manual.

---

## L07 — Promoting Code Across Environments

Promotion is the formal act of moving an artifact from one rung to the next. The key insight: you promote the *same artifact* (same image SHA, same build output) — you never rebuild. Each promotion is gated: automated tests must pass, a health check must succeed, sometimes a human must approve. Rollback is the reverse promotion.

L07 sits here because it can only work if L04 is done — if the artifact still embeds environment-specific config, you can't promote it unchanged. It also relies on L06 having a real staging gate so "passed staging" means something. This lesson cross-references the release-management guide (feature flags, canary deploys) and the cicd-pipelines guide for the pipeline mechanics; here the focus is the promotion *contract*: what counts as "ready to move up."

---

## L08 — Data Across Environments

Data is the hardest part of environment management and the most commonly botched. Prod data can't go into lower environments (PII, compliance). But environments with no realistic data catch no realistic bugs. L08 covers the three strategies: anonymization/masking of prod snapshots, synthetic data generation, and subset sampling — plus migration testing (running your schema migrations against staging before running them on prod).

The placement after L06 and L07 is intentional: you only feel the data problem acutely once you're trying to make staging useful (L06) and promoting real artifacts (L07). Data also feeds back into parity (L03) — a staging environment with toy data has low parity even if the infrastructure is identical.

---

## L09 — Environment Isolation & Access Control

By this rung you have a working, parity-conscious ladder with clean config, good data, and a promotion pipeline. The next failure mode is *blast radius from human error*: a developer runs a destructive migration against prod instead of staging, or a leaked CI token has prod write access. L09 covers network isolation (VPCs, private subnets), IAM boundaries (prod credentials are never available in dev pipelines), audit logging, and break-glass access patterns.

This is Advanced because it builds on everything before it — you need to know your full environment topology (L02), your config/secrets strategy (L04), and your promotion pipeline (L07) before you can draw sensible isolation boundaries around them. It cross-references the secrets-management guide for credential scoping and the terraform/IaC guide for encoding isolation as code.

---

## L10 — Designing the Whole Environment Strategy

The capstone synthesizes the ladder into an intentional, documented strategy: how many environments does *your* team actually need, what are the gates between them, who owns each one, what is the SLA for each environment's availability, and how do ephemeral/preview environments fit in? It introduces the tradeoffs — more rungs mean more confidence but more maintenance burden — and the decision criteria for when to add or collapse a rung.

L10 is the Architect tier because it requires fluency in every preceding concept. It draws on parity (L03), config (L04), staging design (L06), promotion (L07), data (L08), and isolation (L09) to produce a single coherent picture. The output is a documented environment strategy that new engineers can read to understand why the ladder is shaped the way it is — not just how to use it.
