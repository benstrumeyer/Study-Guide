# Rate Limiting & Quotas — Rate Yourself 1-10

Find the highest level where every descriptor is honestly true of you. That is your rung. The descriptors are behavioral: "you can do X without looking it up," not "you have heard of X." Don't grade on vibes — grade on what you could ship or defend in a design review today.

## Level 1 — Why limit at all
- You can explain, in one sentence, why an unlimited API eventually falls over.
- You understand that a rate limit protects the system AND shapes the product, not just one of the two.
- You know that "too many requests" is a normal, expected condition — not a bug or an outage.

## Level 2 — The first counter
- You can describe the fixed-window counter: count requests per user per window, reject over N.
- You can name its famous flaw — two bursts hugging the window boundary can deliver 2N in an instant.
- You can implement a naive limiter in memory without copying an example.

## Level 3 — The algorithm family
- You can explain token bucket, leaky bucket, and sliding window qualitatively, without pseudo-code.
- You can say which one allows a controlled burst and which one smooths to a steady drip, and why.
- Given "we want bursts allowed but a hard average," you can pick the right algorithm and justify it.

## Level 4 — Choosing the key
- You can list the common limit keys — per-IP, per-user, per-API-key, per-tenant — and what each fails at.
- You know why per-IP alone punishes NAT'd offices and shared mobile carriers.
- You can choose a key deliberately for a given threat, and explain what a determined attacker does to dodge it.

## Level 5 — Where to enforce
- You can place enforcement at the edge/CDN, the gateway, and the application, and say what each layer is good at.
- You understand why cheap, obvious abuse should die as far from your database as possible.
- You can explain why one wall is fragile and layered limits are not redundant waste.

## Level 6 — Speaking the protocol
- You can produce a correct 429 response with Retry-After and RateLimit headers without looking up the spec.
- You know the difference between Retry-After (when to come back) and RateLimit-Remaining (how much is left now).
- You can explain why a good limiter is a conversation with the client, not a silent slammed door.

## Level 7 — Quotas as product
- You can articulate the difference between a rate limit (protect the second) and a quota (sell the month).
- You can map plan tiers to entitlements and explain how the limiter reads a customer's plan.
- You understand how quotas connect to metering and usage-based billing, and where over-quota behavior is a business decision, not an engineering default.

## Level 8 — Distributed enforcement
- You can explain why an in-memory counter breaks the moment you run more than one server.
- You can describe a shared-counter approach (e.g. Redis atomic increment) and its latency/accuracy cost.
- You can articulate the tradeoff between an accurate shared counter and a fast node-local approximation, and pick one for a stated requirement.

## Level 9 — Fairness, bursts, and abuse
- You can explain how a naive global limit punishes your biggest customer for a stranger's flood, and how tenant isolation fixes it.
- You can distinguish a legitimate burst from abuse using signals, not a single hard number.
- You can design graceful degradation — priority shedding, soft limits, a penalty box — instead of a binary allow/deny.

## Level 10 — Architecting the strategy
- You can design a whole rate-limiting strategy — algorithm, keys, layers, headers, quotas, fairness, observability — as one coherent system.
- You can defend the tradeoffs to both an SRE worried about the database and a PM worried about churn, in the same meeting.
- You treat limits as policy-as-config with dashboards, dry-run/shadow mode, and an exception path — a paved road the org can't ship around, not one engineer's clever function.
