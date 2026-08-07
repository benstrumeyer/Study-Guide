# Feature Flags & Entitlements

> Three things people conflate.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What a Flag Is](./lessons/L01-what-a-flag-is.md) | A feature flag is a runtime conditional that changes behavior without a new deploy. |
| 2 | [Deploy vs Release](./lessons/L02-deploy-vs-release.md) | Deploying puts code in production dormant; releasing lets users see it, and a flag separates the two. |
| 3 | [The Three Lookalikes](./lessons/L03-three-lookalikes.md) | Flags, entitlements, and experiments look identical in code but differ in lifetime and owner. |
| 4 | [The Flag Taxonomy](./lessons/L04-flag-taxonomy.md) | Release, ops, permission, and experiment toggles sit on two axes: how long-lived and how dynamic. |
| 5 | [Targeting & Segments](./lessons/L05-targeting-and-segments.md) | A flag is not on or off but a function of the evaluation context: user, plan, region, attributes. |
| 6 | [Rollout & Kill Switch](./lessons/L06-rollout-and-kill-switch.md) | Progressive percentage rollouts ramp a feature up safely while a kill switch shuts it off instantly with no deploy. |
| 7 | [Entitlements & Packaging](./lessons/L07-entitlements-and-packaging.md) | Entitlements are permanent business rules from what the customer pays for, and they live in the billing/plan system, not the flag tool. |
| 8 | [Experiments & Measurement](./lessons/L08-experiments-and-measurement.md) | An A/B test is more than a flag: it needs random assignment, exposure logging, and a measured metric. |
| 9 | [Flag Debt & Cleanup](./lessons/L09-flag-debt-and-cleanup.md) | Stale flags are dead branches and false safety; every short-lived flag needs an owner, an expiry, and disciplined removal. |
| 10 | [System Architecture](./lessons/L10-system-architecture.md) | Architect judgment about where each switch belongs (flag service vs billing vs experiment platform), governance, and safe defaults. |
