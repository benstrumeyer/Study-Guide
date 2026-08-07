# Rate Limiting & Quotas — The Route Up

Ten rungs from "why would anyone cap requests" to "I own the org's rate-limiting strategy." Each rung assumes only the ones below it. The **Handle** is the one-line mental model to carry up the ladder.

---

### Rung 1 — The Why
**Covers:** the dual purpose of limits — protecting a system from overload AND shaping a product; why unbounded access self-destructs; framing "too many requests" as a normal condition, not a failure.
**Handle:** A limiter is a bouncer and a menu — it keeps the club from burning down, and it tells you what your ticket buys.
[Lesson → ./lessons/L01-why-rate-limit.md](./lessons/L01-why-rate-limit.md)

### Rung 2 — First Counter
**Covers:** the fixed-window counter — the simplest possible limiter; counting per key per window; the boundary-burst flaw where two windows leak 2N through the seam.
**Handle:** Count hits in a clock-aligned bucket — dead simple, until two bursts kiss across the boundary and double your limit.
[Lesson → ./lessons/L02-fixed-window-counter.md](./lessons/L02-fixed-window-counter.md)

### Rung 3 — The Algorithm Family
**Covers:** token bucket, leaky bucket, and sliding window (log and counter) qualitatively; burst tolerance vs steady smoothing; refill rate and bucket capacity as the two knobs that shape behavior.
**Handle:** Token bucket saves up for a burst, leaky bucket drips at a fixed rate, sliding window remembers the recent past.
[Lesson → ./lessons/L03-algorithm-family.md](./lessons/L03-algorithm-family.md)

### Rung 4 — The Key
**Covers:** what you count against — per-IP, per-user, per-API-key, per-tenant; how each key fails (NAT sharing, credential rotation, free-account farming); choosing a key for a specific threat.
**Handle:** A limit is only as good as the thing it counts against — pick IP, user, API key, or tenant on purpose.
[Lesson → ./lessons/L04-choosing-the-key.md](./lessons/L04-choosing-the-key.md)

### Rung 5 — The Enforcement Point
**Covers:** enforcing at the edge/CDN, the API gateway, and the application layer; killing cheap abuse far from the database; why layered limits are defense-in-depth, not wasteful redundancy.
**Handle:** Cheap junk dies at the edge, business rules live at the app — limit in layers, not behind one wall.
[Lesson → ./lessons/L05-where-to-enforce.md](./lessons/L05-where-to-enforce.md)

### Rung 6 — The Protocol
**Covers:** the 429 Too Many Requests status; Retry-After; the RateLimit-Limit / Remaining / Reset headers; client cooperation and backoff; making the limiter a conversation instead of a silent wall.
**Handle:** 429 says stop, Retry-After says when, RateLimit headers say how much is left — a good limiter talks back.
[Lesson → ./lessons/L06-the-429-protocol.md](./lessons/L06-the-429-protocol.md)

### Rung 7 — Quotas as Product
**Covers:** quotas as plan entitlements; rate limit (protect the second) vs quota (sell the month); mapping plan tiers to allowances; metering, usage-based billing, and over-quota as a business decision.
**Handle:** A rate limit protects the second; a quota sells the month — quotas are the price tag written in code.
[Lesson → ./lessons/L07-quotas-as-entitlements.md](./lessons/L07-quotas-as-entitlements.md)

### Rung 8 — The Shared Counter
**Covers:** why an in-memory counter breaks across multiple servers; distributed rate limiting with a shared store (Redis atomic increment); accuracy vs latency; node-local approximation and cell-based designs.
**Handle:** Ten servers, one truth — either share a counter (accurate, slower) or approximate locally (fast, leaky).
[Lesson → ./lessons/L08-distributed-rate-limiting.md](./lessons/L08-distributed-rate-limiting.md)

### Rung 9 — Fairness vs Abuse
**Covers:** why a global limit punishes big customers for a stranger's flood; tenant isolation, fair queuing, weighted limits; graceful degradation and priority shedding; telling a legitimate burst from abuse with signals, not one number.
**Handle:** A global limit punishes your best customer for a stranger's flood — isolate tenants, and tell a burst from an attack.
[Lesson → ./lessons/L09-fairness-and-abuse.md](./lessons/L09-fairness-and-abuse.md)

### Rung 10 — The Architect
**Covers:** designing the whole strategy — algorithm, keys, layers, headers, quotas, fairness, observability — as one system; defending tradeoffs to SRE and PM at once; policy-as-config, dry-run/shadow mode, dashboards, and an exception path.
**Handle:** Stop tuning one number — design the policy, keys, layers, and observability as a system the org can't ship around.
[Lesson → ./lessons/L10-architecting-the-strategy.md](./lessons/L10-architecting-the-strategy.md)
