# Architecting the Whole Strategy
> Rate limiting stops being a filter you bolt on and becomes a policy the whole org reads from one place.

**Tier:** 10/10 - The Architect | **Lesson handle:** `architecting-the-strategy`

## Intuition

Every lesson before this one handed you one good tool: an algorithm, a key, a layer, a header contract, a quota model, a distributed counter, a fairness rule. Each was correct in isolation. The failure mode at this tier isn't picking a bad tool — it's picking nine good tools that don't agree with each other.

Picture the state six months after a team ships rate limiting "successfully." The edge CDN blocks by IP using a fixed window because that's what the CDN vendor shipped by default. The gateway enforces per-API-key limits with a token bucket because an engineer read about token buckets last spring. The billing service tracks monthly quota separately, in Postgres, updated by a nightly job. The checkout service has its own hand-rolled per-user limiter because someone got paged once. None of these five systems know about each other. A customer on the Enterprise plan gets blocked at the edge before their generous quota ever gets consulted. Support has no single place to look up "why was this request rejected." A new engineer adding a new endpoint has no idea which of the five patterns to copy, so they invent a sixth.

That's not a rate limiting system. That's five rate limiting systems in a trenchcoat.

The architect's job is to notice that algorithm, key, layer, header, quota, fairness, and observability are not independent decisions — they are seven facets of *one* decision, and that decision needs to live in a place a human or a script can read, diff, and review, not scattered across five codebases and someone's memory of a Slack thread from March.

## What's actually happening

Architecting the whole strategy means converting everything you learned in Lessons 2-9 into a **declared policy** rather than a set of implementation choices independently made by whoever touched that code last. Concretely, that means answering seven questions *together*, for every route or route class, and writing the answers down somewhere that isn't a source file buried in a service nobody else owns:

1. **Algorithm** — token bucket, leaky bucket, sliding window, or fixed window, chosen per traffic shape (Lesson 3).
2. **Key** — what identity the limit is counted against: IP, user, API key, tenant, or a composite (Lesson 4).
3. **Layer** — where it's enforced: edge, gateway, or app, and whether it's enforced redundantly at more than one (Lesson 5).
4. **Protocol** — what the client sees on rejection: status code, `Retry-After`, `RateLimit-*` headers (Lesson 6).
5. **Quota** — the plan-tier entitlement this route counts against, if any, and how usage gets metered (Lesson 7).
6. **Distribution** — whether the counter is shared (Redis) or node-local, and what accuracy the route can tolerate (Lesson 8).
7. **Fairness** — how one tenant's flood is isolated from another's traffic, and what "abuse" versus "legitimate burst" means for this specific route (Lesson 9).

The insight that makes this tier different from the previous nine: **these seven answers are not independent variables.** They constrain each other. If you pick per-tenant isolation (fairness), you've already half-answered the key question. If you pick edge enforcement for cheap abuse (layer), you've constrained yourself to identity signals available at the edge — which usually means IP, not user, because the edge often hasn't terminated auth yet. If a route sells quota by the month (quota), the algorithm question basically resolves itself — you don't token-bucket a monthly allowance, you meter it. Treating the seven questions as one design table, not seven separate tickets, is what prevents the five-systems-in-a-trenchcoat outcome.

The second insight: this table has to be **policy-as-config**, not policy-as-tribal-knowledge. "Policy-as-config" doesn't mandate a specific format — it means: the mapping from route (or route class) to {algorithm, key, layer, headers, quota, fairness rule} is expressed as data that lives in one reviewable place, that the enforcement code *reads* rather than *encodes*. A YAML file, a database table, a dedicated config service — the format matters less than the property: a new route is *configured*, not *coded*, and a PR that changes limiter behavior is a diff to that one place, reviewable by someone who isn't a rate-limiting specialist.

This matters because rate limiting decisions are made by people who aren't rate-limiting specialists. A product manager decides the Free tier gets 100 requests/day. A support engineer needs to explain to an angry customer why they got a 429. A new backend engineer adds a `/webhooks/retry` endpoint at 11pm before a deadline. None of these people should need to read five services' source code to find the answer, and the new endpoint shouldn't ship with whatever default the framework happened to pick. If the policy is config, the PM's decision is a one-line diff, the support engineer greps a table, and the new endpoint inherits a sane default from its route class instead of getting hand-rolled.

The third insight is the one people skip: **observability is not a nice-to-have bolted on after the policy works — it's the thing that tells you whether the policy is still correct.** A rate limit is a bet about traffic shape and business intent made at design time. Traffic shape drifts. A quota that made sense when the Pro tier had 200 customers making dashboard requests stops making sense when 5 of those customers start hitting it with an integration. Without per-route, per-key visibility into 429 rates, near-limit rates, and who's actually consuming quota, you find out the bet was wrong from a support ticket or a churned customer — not from a dashboard. The config *is* the policy; the observability is how you find out the policy is lying to you.

> **Common misconception:** "We have rate limiting" means the org has *a* rate limiting system. In practice, most orgs past a certain size have rate limiting *sprawl* — several independently-evolved implementations that happen to coexist. Architecting the strategy isn't building rate limiting from scratch; it's usually consolidating sprawl into one declared policy, which is a harder and more political problem than writing a token bucket.

```mermaid
flowchart TD
    A[New route or policy change] --> B{Route class already\nin policy config?}
    B -- yes --> C[Inherit algorithm, key,\nlayer, headers, fairness rule]
    B -- no --> D[Design review: fill the\nseven-question table]
    D --> E[Add route class to\npolicy-as-config]
    C --> F[Enforcement code reads\nconfig at each layer]
    E --> F
    F --> G[Edge / Gateway / App\nenforce per config]
    G --> H[Observability: 429 rate,\nnear-limit rate, quota burn\nper key + route]
    H --> I{Metrics show policy\nis wrong for this route?}
    I -- yes --> D
    I -- no --> F
```
**A route either inherits a reviewed policy or triggers one being written — and observability is what tells you when a settled policy has gone stale.**

## The workflow (copy this)

This is the process for taking an org from rate-limiting sprawl (or a green field) to a single architected policy. It's iterative — you don't design all seven facets perfectly before shipping anything.

1. **Inventory what exists.** List every place a limit or quota is currently enforced: CDN rules, gateway config, in-app middleware, billing-service quota checks, that one Redis script someone wrote during an incident. For each, note the algorithm, key, and layer, even if it's "nobody knows, check the code."

2. **Group routes into classes, not individual endpoints.** You don't design a policy per endpoint — you'd never finish. Group by traffic shape and business role: public read endpoints, authenticated write endpoints, webhook receivers, auth/login endpoints, billing-metered API endpoints, internal service-to-service calls. Most routes slot into an existing class; only a genuinely novel shape needs its own row.

3. **Fill the seven-question table per route class**, in this order, because each answer constrains the next:
   - **Fairness first**: does this class need per-tenant isolation, or is a global limit acceptable? (A public read endpoint might not need tenant isolation; a multi-tenant write endpoint almost always does.)
   - **Key**, informed by fairness: if tenants must be isolated, the key includes tenant ID; if it's about defending against anonymous abuse, IP.
   - **Layer**, informed by key: if the key requires authentication (user, tenant, API key), it can't be enforced purely at the edge before auth terminates — push a cheap IP-based backstop to the edge and the real limit to gateway or app.
   - **Algorithm**, informed by traffic shape: bursty-but-fine → token bucket; must-be-smooth → leaky bucket; need precise recent-window accuracy → sliding window; simple and the boundary flaw is tolerable → fixed window.
   - **Distribution**, informed by layer and accuracy needs: single node or node-local approximation is fine for a cheap edge backstop; a shared Redis counter is worth the latency for anything customer-facing where under- or over-counting has real cost.
   - **Quota**, only if this route class counts against a plan entitlement: define the metering unit and reset cadence, separate from the rate limit's rejection behavior.
   - **Protocol**, last, because it's the same regardless of the other six: every rejection returns 429, `Retry-After`, and `RateLimit-*` headers, using the actual values this class's algorithm and window produce.

4. **Write the table into policy-as-config.** Pick one home for it — a shared config file, a table in a database the gateway and app both read, whatever fits your stack — and make every enforcement point *read* from it instead of encoding its own copy. This is the step that turns "we discussed a policy" into "we have a policy."

5. **Wire observability before calling it done.** Per route class and per key: count of requests allowed, count rejected (429s), count that landed in a "near limit" band (e.g., last 10% of quota or capacity), and for quota-bearing routes, burn rate against the entitlement. This is what lets you catch a policy going stale instead of finding out from churn.

6. **Review changes to the policy like code**, because they are. A PM decision to change a plan's quota, or an engineer's decision to add a new route class, is a diff to the shared config — reviewed by someone who understands the seven-question tradeoffs, not silently shipped inside an unrelated feature PR.

7. **Revisit, don't set-and-forget.** Traffic shape and business priorities drift. The observability from step 5 is the trigger: when 429 rates for a route class creep up, or a quota's near-limit band is being hit by customers who clearly aren't abusing it, that route class goes back through step 3.

## Produce the artifact

Build the seven-question policy table for a small real system: an API with three route classes. Don't just fill it in the abstract — for each class, write one sentence of *why* each answer follows from the one before it, so the table demonstrates the constraint-chain from Step 3 above, not just a checklist.

Route classes to design:

- **`GET /public/search`** — unauthenticated, high volume, cost is mostly bandwidth/compute, no plan entitlement.
- **`POST /api/v1/orders`** — authenticated, per-tenant SaaS write endpoint, counts against a plan's monthly quota.
- **`POST /auth/login`** — unauthenticated, low volume per legitimate user, high-value target for credential-stuffing abuse.

For each, produce a table with columns: Fairness, Key, Layer, Algorithm, Distribution, Quota, Protocol — and a one-line rationale under each row explaining the chain (e.g., "fairness=none because anonymous → key=IP → layer=edge because pre-auth → algorithm=sliding window because scrapers hit boundaries → distribution=node-local approximation acceptable, cost of over-blocking a scraper is low").

Then write the two or three observability metrics you'd wire for the `/api/v1/orders` class specifically, and name the one metric that would tell you fastest if the quota was set wrong for a real customer (versus set wrong for an abuser).

## Pitfalls

- **Designing algorithm and key before fairness.** If you pick the key first, you often paint yourself into isolating (or failing to isolate) tenants by accident. Fairness is a business decision — decide it first, let it drive the key.
- **Letting each layer invent its own policy.** Edge, gateway, and app enforcing the same route class with different algorithms or different keys isn't defense in depth — it's three sources of truth that will eventually disagree, and disagreement shows up to the customer as inconsistent 429s with contradictory `Retry-After` values.
- **Treating quota and rate limit as the same knob.** A monthly quota answers "how much can this tenant use this month"; a rate limit answers "how fast can this tenant hit us right now." A customer can be well within quota and still get a 429 for bursting too fast, and vice versa. Conflating them into one number produces a policy that can't express either correctly.
- **Config that only the platform team can read.** If policy-as-config uses internal jargon or lives in a repo only one team has access to, you've recreated tribal knowledge with extra steps. The measure of success is whether a PM or support engineer can find and understand the answer for a given route without pinging an engineer.
- **Shipping the policy with no observability, then trusting it forever.** A policy is a hypothesis about traffic and business intent at the moment it was written. Without metrics, you can't tell a stale hypothesis from a correct one — you just get support tickets and assume the ticket is the customer being unreasonable.
- **Reviewing config changes less rigorously than code changes.** A quota bump from a PM's Slack message, applied directly, skips the review that would have caught "this plan tier's quota is now higher than the tier above it."
- **Treating this as a one-time project.** The architecture is a living policy, not a shipped feature. Org growth, new route classes, and new abuse patterns mean the table from step 3 needs revisiting — that's what step 7 and the observability loop are for.

## Terms used

- **Policy-as-config** — expressing the algorithm/key/layer/header/quota/fairness decisions as reviewable data that enforcement code reads, rather than as logic independently written into each service.
- **Route class** — a group of endpoints sharing a traffic shape and business role, designed as a unit rather than per-endpoint, so the policy table stays tractable.
- **Rate limiting sprawl** — the common real-world state where multiple layers or services have each independently implemented their own limiter, none aware of the others.
- **Near-limit band** — the observability signal for requests approaching (not yet exceeding) a limit or quota, used to catch a policy going stale before customers start seeing 429s.
- **Defense in depth (for rate limiting)** — layering enforcement at edge, gateway, and app deliberately, with each layer's role explicit, as distinct from each layer accidentally reinventing its own rules.

## Going deeper

- Read your own org's (or a hypothetical target company's) API gateway and CDN configuration, if accessible, and try to reconstruct the seven-question table from what's actually enforced today — this is usually far more revealing than designing from scratch, because it surfaces exactly where sprawl already exists.
- Study how mature API platforms document their rate limits publicly (their developer docs' rate-limit page). The clarity or confusion of that public page is a direct readout of whether their internal policy is architected or sprawled — a platform that can state one clean sentence per tier probably has one policy; a platform with a dozen caveats probably has five.
- Think through what "policy-as-config" would look like for a system you maintain: could you point at one file or table today and say "this is the whole rate limiting policy"? If not, sketch what the smallest version of that consolidation would look like.

## Check yourself

1. Why does designing fairness first (rather than key or algorithm first) reduce the chance of accidentally punishing a large tenant for a stranger's traffic?
2. A team has edge, gateway, and app each independently enforcing a rate limit on the same route, with three different `Retry-After` calculations. Is this good defense in depth or a symptom of a problem? Why?
3. What's the difference between a quota and a rate limit, and why can a request be rejected by one while comfortably within the other?
4. Why is observability described as telling you whether the *policy* is still correct, rather than just telling you whether the *system* is up?
5. A PM changes a plan tier's monthly quota via a direct database edit instead of a config PR. What two things does policy-as-config gain you that this bypasses?

<details><summary>Answers</summary>

1. Fairness is fundamentally about whose traffic can affect whose experience — a business decision about isolation. If you pick the key first (say, per-IP) without deciding fairness, you might end up with a key that accidentally pools multiple tenants behind one NAT'd IP, or fails to isolate a noisy tenant at all. Deciding fairness first ("this route class must isolate tenants") forces the key to include tenant identity, which is the actual mechanism of isolation.

2. It's a symptom of a problem, not defense in depth. Legitimate defense in depth means each layer has a distinct, deliberate role (e.g., edge blocks cheap IP-based floods, app enforces the precise per-user business limit). Three layers independently computing different `Retry-After` values for the same route means none of them are reading from a shared policy — the client gets contradictory signals, and there's no single source of truth for what the actual limit is.

3. A rate limit constrains the *rate* of requests over a short window (protects the system, shapes real-time behavior); a quota constrains the *total volume* over a longer period like a month (sells and meters an entitlement). A request can be rejected by the rate limit (bursting too fast) while the tenant is nowhere near their monthly quota, or a tenant can be well within any reasonable rate limit but have exhausted their monthly quota and get rejected on quota grounds instead.

4. The system being "up" just means requests are being served or rejected without crashing — that's true whether the limits are well-tuned or badly wrong. Observability (429 rates, near-limit bands, quota burn per route/key) is what tells you whether the *numbers chosen* still match reality — whether legitimate customers are getting blocked, or abusers are getting through, which is a statement about the policy's correctness, not the system's uptime.

5. Review (a second set of eyes catches mistakes like a quota that's inverted relative to the tier above it) and traceability (a diff to a shared, versioned config is auditable — who changed it, when, why — whereas a direct database edit leaves no reviewable trail and doesn't update whatever documentation or enforcement code was meant to read from the same source).

</details>

## TL;DR

- The seven facets — algorithm, key, layer, protocol, quota, distribution, fairness — are not independent; each constrains the next, so design them together, in order (fairness → key → layer → algorithm → distribution → quota → protocol), not as separate tickets.
- "We have rate limiting" usually means rate limiting *sprawl* — several independently-evolved implementations. Architecting the strategy is consolidation, and consolidation is the harder, more political half of the work.
- Group by route class, not per-endpoint, or the design table never finishes.
- Policy-as-config means one reviewable place a non-specialist can read the answer, that enforcement code reads from rather than each layer encoding its own copy.
- A quota (volume over a period, sells the plan) and a rate limit (speed over a short window, protects the system) are different knobs — a request can fail one while comfortably within the other.
- Observability isn't decoration — it's how you learn a settled policy has gone stale before a support ticket or churn tells you.
- Treat changes to the policy config with the same review rigor as code changes; a quota bump from a Slack message bypasses exactly the review that would have caught the mistake.
- This is a living architecture, not a shipped feature — traffic drift means route classes cycle back through the design table over time.
