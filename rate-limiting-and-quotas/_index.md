# Rate Limiting & Quotas

> Protecting a system AND shaping a product.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Why Rate Limit at All](./lessons/L01-why-rate-limit.md) | Limits protect a system from overload and shape a product at the same time; 'too many requests' is a normal condition, not a failure. |
| 2 | [The Fixed Window Counter](./lessons/L02-fixed-window-counter.md) | The simplest limiter — count requests per key per clock-aligned window — and its boundary-burst flaw that leaks 2N across the seam. |
| 3 | [Token, Leaky, and Sliding](./lessons/L03-algorithm-family.md) | Token bucket, leaky bucket, and sliding window compared qualitatively — burst tolerance vs steady smoothing, tuned by refill rate and capacity. |
| 4 | [Choosing What to Count Against](./lessons/L04-choosing-the-key.md) | Per-IP, per-user, per-API-key, and per-tenant keys — how each one fails and how to choose one deliberately for a specific threat. |
| 5 | [Where to Enforce: Edge, Gateway, App](./lessons/L05-where-to-enforce.md) | Layering limits across the edge/CDN, the API gateway, and the application so cheap abuse dies far from the database. |
| 6 | [429, Retry-After, and Rate-Limit Headers](./lessons/L06-the-429-protocol.md) | Turning a rejection into a conversation — 429, Retry-After, and RateLimit headers that tell a client when to come back and how much is left. |
| 7 | [Quotas as Plan Entitlements](./lessons/L07-quotas-as-entitlements.md) | Rate limits protect the second, quotas sell the month — mapping plan tiers to allowances, metering, and over-quota as a business decision. |
| 8 | [Distributed Rate Limiting](./lessons/L08-distributed-rate-limiting.md) | Why in-memory counters break across servers, and the accuracy-vs-latency tradeoff between a shared Redis counter and node-local approximation. |
| 9 | [Fairness, Bursts, and Abuse](./lessons/L09-fairness-and-abuse.md) | Isolating tenants so big customers are not punished for a stranger's flood, degrading gracefully, and telling a legitimate burst from abuse. |
| 10 | [Architecting the Whole Strategy](./lessons/L10-architecting-the-strategy.md) | Designing algorithm, keys, layers, headers, quotas, fairness, and observability as one policy-as-config system the org can't ship around. |
