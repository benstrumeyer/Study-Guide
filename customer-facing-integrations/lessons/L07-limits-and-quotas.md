# Limits & Quotas
> One noisy integrator should never be able to degrade the API for everyone else — limits are how you sell reliability, not just access.

**Tier:** 7/10 - Limits & Quotas | **Lesson handle:** `limits-and-quotas`

## Intuition

Picture your public API as a single kitchen serving many restaurants. Each restaurant (integrator) sends in orders (requests) through the same door. If one restaurant starts sending a thousand orders a minute because their code has a retry bug, and you have no system for managing the flow, every other restaurant's food comes out late or not at all. The kitchen didn't get slower for everyone on purpose — it just has no notion of "your turn is up" for any single customer.

Rate limits and quotas are that notion. They are the mechanism by which a shared, finite resource (your servers, your database, your third-party API costs) gets divided fairly among unrelated parties who don't know or trust each other and can't coordinate among themselves. You, the platform operator, are the only party positioned to enforce fairness, because you're the only one who can see all the orders at once.

This is a different problem than everything before it in this guide. Public Contract (#2) was about designing a surface strangers can use. API Keys (#3) and OAuth (#5) were about proving who's asking. Scopes (#6) were about what they're allowed to touch. Limits and quotas are about *how much*, *how fast* — protecting the shared resource itself, independent of who's asking or what they're asking for.

## What's actually happening

Two related but distinct mechanisms usually get bundled under "limits," and conflating them causes real confusion for both API designers and integrators:

**Rate limits** are about *velocity* — how many requests in how much time. They protect your infrastructure from being overwhelmed in a burst. A rate limit resets continuously (or on a short rolling window): if you're rate-limited at 2:00:05pm, you might not be by 2:00:10pm.

**Quotas** are about *volume over a billing or plan period* — how many requests, records, or units of some resource (emails sent, images processed, seats used) an account gets before the meter runs out. A quota resets on a long, predictable cadence — daily, monthly — and running out usually means "come back tomorrow" or "upgrade your plan," not "wait ten seconds."

Both exist because "unlimited" is a promise you can't actually keep once your API has more than one customer. Every plan tier you sell is, underneath, a limits configuration: free tier gets 100 requests/day and 1 req/sec; paid tier gets 100,000/day and 20 req/sec; enterprise gets a negotiated number and a dedicated pool. The pricing page and the rate limiter are the same document viewed from different angles.

The failure mode that makes this tier necessary is the "noisy neighbor" problem. Without per-app or per-key isolation, one integrator's bug, traffic spike, or intentional abuse consumes capacity that other integrators paid for or were promised. A single shared budget with no partitioning is not a limits system — it's a system waiting for one bad actor to take everyone else down. The core engineering decision in this lesson is: **limits must be scoped to the smallest unit you can attribute traffic to** — per API key, or per OAuth app, not just per account and never globally.

There's a second, quieter failure mode: dishonest or unhelpful 429 responses. Returning a bare "429 Too Many Requests" with no other information forces every integrator to guess at your limits by trial and error, which produces more retries, more jitter, more load — the opposite of what the limit was protecting against. A limits system that doesn't tell the caller *when they can try again* and *what limit they hit* isn't actually solving the noisy-neighbor problem; it's just moving the chaos from your servers into your integrators' retry loops.

```mermaid
flowchart TD
    A[Request arrives with API key / OAuth token] --> B{Which bucket does this identity map to?}
    B --> C[Per-key rate limit bucket]
    B --> D[Per-app quota bucket]
    C --> E{Under rate limit?}
    D --> F{Under quota?}
    E -- No --> G[429 + Retry-After + limit headers]
    F -- No --> H[429 + quota-exceeded reason + reset time]
    E -- Yes --> F
    F -- Yes --> I[Process request, decrement/consume budget]
    I --> J[Response includes remaining-limit headers]
```
**Every request is checked against two independently-scoped budgets — a fast-resetting rate limit and a slow-resetting quota — and a rejection always explains which one and when it clears.**

> **Common misconception:** "Rate limit" and "quota" are the same thing with different numbers. They're not — a rate limit protects against *bursts* (too fast), a quota protects against *totals* (too much). An integrator can be well within their monthly quota and still get rate-limited for sending 500 requests in one second; conversely they can be trickling requests slowly and still hit a quota because the calendar month is nearly over. Good API docs describe both, separately, with separate headers.

## The workflow (copy this)

1. **Decide the attribution unit.** Limits must key off something the caller controls and you can distinguish — almost always the API key or OAuth app/token, sometimes layered with account-level ceilings above that. Never limit only at the account level if a single account can issue multiple keys or authorize multiple OAuth apps — that reintroduces the noisy-neighbor problem one level up.

2. **Pick your algorithm, and pick it deliberately.** Common choices:
   - **Fixed window** (e.g., "100 requests per calendar minute") — simplest to implement and explain, but allows bursts at window boundaries (200 requests across the boundary of two adjacent windows).
   - **Sliding window** — smooths out the boundary-burst problem, moderate implementation cost.
   - **Token bucket / leaky bucket** — allows short bursts up to a bucket size while enforcing a steady average rate; this is what most production API gateways use because it matches how real traffic behaves (bursty, not uniform).
   You don't need to invent this yourself — this is exactly what API gateway products and rate-limiting middleware exist for. The decision that matters is which *shape* of traffic you want to allow, not the implementation.

3. **Map limits to plans, not to code paths.** The rate limit and quota numbers should live in your billing/plan configuration, not hardcoded per endpoint. "Free tier: 60 req/min, 10k req/day. Growth tier: 300 req/min, 250k req/day." This makes the limits legible to sales, support, and the integrator reading your pricing page — and keeps engineering from having to redeploy code to change a number.

4. **Choose per-endpoint weighting if your endpoints have wildly different costs.** A `GET /users/:id` and a `POST /reports/generate` that kicks off a ten-second job should not cost the same "1 request" against the budget. Either give expensive endpoints their own separate, smaller budget, or use a weighted cost system (this request costs 5 units, that one costs 1). Don't over-engineer this on day one — a flat per-request limit is a fine start; introduce weighting only once you observe a specific endpoint being disproportionately expensive.

5. **Return honest, structured 429s.** At minimum:
   - HTTP `429 Too Many Requests` (or `403`/plan-specific code if it's a hard quota cutover, not a transient limit — be consistent about which)
   - A `Retry-After` header (seconds or HTTP-date) telling the caller exactly when to retry
   - Rate-limit headers on *every* response, not just 429s, so well-behaved clients can self-throttle before they ever get rejected — commonly `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (naming varies by API; pick names and document them, don't invent silently)
   - A response body explaining *which* budget was exceeded (rate vs. quota) and, for quota, when it resets and how to get more (upgrade link, contact sales)

6. **Expose remaining budget proactively.** Sending `X-RateLimit-Remaining` on successful responses lets good clients back off before they're ever rejected. This is the single highest-leverage thing you can do to reduce the number of 429s your support team has to explain — it turns the limit from a wall integrators hit blind into a gauge they can watch.

7. **Decide what happens at quota exhaustion versus rate-limit rejection**, and make the two feel different to the caller. A rate limit is "slow down, try again in a few seconds" — transient, self-correcting, no human action needed. A quota exhaustion is "you're done until [date] unless you upgrade" — it should point at a concrete next step (upgrade page, contact link), because the integrator's own retry loop cannot fix it.

8. **Log and alert on limit-adjacent behavior**, not just outright rejections. An integrator who is consistently at 95% of quota by day 20 of the month is a support conversation and an upsell opportunity waiting to happen — not a fire. Track this as a business signal, not only an ops one.

## Produce the artifact

Write a short **Limits & Quotas policy doc** (one page) that an integrator-facing engineer or support person could use without escalating. Include:

- **Attribution unit**: what identity limits are scoped to (API key? OAuth app? account?) — state it explicitly, don't leave it implied.
- **A table mapping plan tier -> rate limit -> quota.** Example shape (fill with your own real numbers, don't fabricate):

| Plan | Rate limit | Daily quota | Overage behavior |
|---|---|---|---|
| Free | X req/min | Y req/day | Hard stop, resets at midnight UTC |
| Growth | X req/min | Y req/day | Hard stop + upgrade prompt |
| Enterprise | Negotiated | Negotiated | Soft cap + account manager alert |

- **The exact 429 response shape** — headers and JSON body, with a real example payload.
- **What is *not* rate-limited** (health check endpoints, webhook delivery receipts, etc. — if anything is exempt, say so explicitly, because integrators will ask).
- **Escalation path**: who an integrator emails when they believe their limit is wrong or need a temporary bump, and who internally owns raising limits case-by-case.

This artifact does two jobs at once: it's the spec your engineers build the limiter against, and — lightly reformatted — it's the docs page integrators read when they're debugging a 429 at 2am. If you can't produce a straight answer for every row above, the limiter isn't ready to ship.

## Pitfalls

- **Limiting only at the account level.** If one account can spin up multiple API keys or authorize multiple OAuth apps, account-level-only limits just move the noisy-neighbor problem inside the account instead of solving it. Always have a per-key or per-app floor.
- **Silent 429s with no explanation.** A bare 429 forces guess-and-check behavior from every integrator, which multiplies your load instead of reducing it. Always include `Retry-After` and a reason.
- **Different limits for the same tier on different endpoints, undocumented.** If `/search` is limited more aggressively than `/users` because it's expensive, that's fine — but it has to be documented per-endpoint, or integrators will build against the loosest endpoint they tested and get blindsided in production by a stricter one.
- **Treating rate limits and quotas as the same knob.** Conflating them in your docs or your error responses means integrators can't tell "back off for a few seconds" from "you're done for the month" — and they'll write retry logic that hammers a quota wall thinking it's a transient rate limit.
- **No visibility into remaining budget until you're already rejected.** Forces integrators to build their own shadow-tracking of your limits from observed 429 patterns, which is slower and less accurate than you just telling them via headers.
- **Changing limits without warning.** Tightening a limit on a live plan tier is a breaking change to anyone running close to it — treat it with the same care as an API version change (see Versioning, #10): announce it, ideally grandfather existing high-usage integrators, and give notice.
- **Sizing limits off guesses instead of real capacity testing.** A limit that's actually higher than your infrastructure can sustain isn't a limit, it's a false promise that fails during your worst traffic moment — the exact time you can least afford it. Load-test the number before you publish it.
- **No path for legitimate high-volume integrators.** If your only lever is "upgrade to the next public tier," you'll lose integrators whose legitimate use case sits between two tiers. Enterprise/negotiated limits with a real human escalation path aren't a nice-to-have at scale — they're how you keep your best integrators instead of pushing them to a competitor with a more flexible API.

## Terms used

- **Rate limit** — a cap on request velocity over a short, continuously-resetting window (e.g., requests per second/minute).
- **Quota** — a cap on total volume over a longer, fixed-cadence period (e.g., requests per day/month), tied to a plan.
- **Attribution unit** — the identity a limit is scoped to: typically the API key or OAuth app, sometimes the account.
- **Fixed window / sliding window / token bucket** — algorithms for enforcing a rate limit, differing in how they handle bursts at window boundaries.
- **Noisy neighbor** — a single integrator whose traffic degrades service for others sharing the same unpartitioned resource.
- **429 Too Many Requests** — the HTTP status code conventionally used to signal a rate-limit or quota rejection.
- **`Retry-After`** — an HTTP header telling the caller how long to wait before retrying a rejected or throttled request.
- **Overage** — usage beyond a plan's included quota; handled by hard-stopping, soft-capping with alerts, or billing extra, depending on your plan design.

## Going deeper

- Read your API gateway or infrastructure provider's documentation on rate-limiting algorithms (token bucket vs. sliding window) before building a limiter from scratch — this is a well-trodden problem and most platforms (cloud load balancers, API gateway products, reverse proxies) have a battle-tested implementation you can configure rather than write.
- Cross-reference **Webhooks Out (#8)** — webhook delivery has its own retry and rate behavior distinct from inbound API limits; don't assume the same limiter design applies to both directions.
- Cross-reference **The OAuth App Model (#5)** — if limits are scoped per OAuth app rather than per end-user, decide explicitly whether many end-users behind one app share that app's single budget (usually yes, and integrators need to know this so they can request higher limits before they build a consumer-facing product on top of your API).
- Cross-reference **Versioning & the Long Game (#10)** — changing published limits is a compatibility-affecting change and deserves the same notice period as a breaking API change.

## Check yourself

<details><summary>Questions</summary>

1. What's the functional difference between a rate limit and a quota, and why does conflating them in your docs or error messages hurt integrators?
2. Why is limiting only at the account level insufficient once an account can create multiple API keys or authorize multiple OAuth apps?
3. Name at least three pieces of information an honest 429 response should include, beyond the bare status code.
4. Why should you expose remaining-budget headers on *successful* responses, not just on 429s?
5. Give one concrete reason a fixed-window rate limiter can let more traffic through than its stated limit implies.

</summary></details>

<details><summary>Answers</summary>

1. A rate limit governs *velocity* (requests per short window, resets continuously) and protects against bursts overwhelming infrastructure. A quota governs *volume over a billing period* (resets daily/monthly) and protects against total resource consumption tied to a plan. Conflating them means integrators can't tell a transient "slow down" from a hard "you're done until next month," so they build retry logic that's wrong for one of the two cases.
2. Because the account is no longer the smallest unit traffic can be attributed to — a single account with five API keys or five authorized OAuth apps can still let one misbehaving key or app starve the others, just now inside the account instead of across accounts. Limits need to be scoped to the smallest attributable identity.
3. Any three of: the HTTP status/Retry-After header, which budget was exceeded (rate vs. quota), when it resets, and — for quota — how to get more (upgrade path or contact link).
4. Because it lets well-behaved clients self-throttle *before* being rejected, turning the limit into a gauge integrators can watch rather than a wall they hit blind — this reduces the number of 429s and support tickets overall.
5. A fixed window resets at a hard boundary (e.g., top of each minute), so a client can send the full limit right before the boundary and the full limit again right after, achieving nearly double the intended rate across the two-second span straddling the boundary — a sliding window or token bucket avoids this.

</details>

## TL;DR

- Rate limits cap *velocity* (short, resetting window); quotas cap *volume* (long, plan-tied period) — they are different mechanisms and need different docs, different headers, different error framing.
- Scope limits to the smallest attributable identity — API key or OAuth app — never account-only, or one bad key/app inside a good account can still starve the rest.
- Plan tiers and limits configuration are the same document viewed two ways: your pricing page should be derivable from your limiter's config, and vice versa.
- Every rejection must be honest: status code, `Retry-After`, which budget was exceeded, and how to get more.
- Expose remaining-budget headers on *successful* responses too, so integrators self-throttle instead of guessing.
- Weight expensive endpoints differently from cheap ones once you see real cost skew — don't pre-optimize this on day one.
- Load-test your published limits against real infrastructure capacity before publishing them — a limit your servers can't actually sustain is a false promise.
- Changing published limits is a compatibility-affecting change; give notice the way you would for an API version change.
- Have a real, human-staffed escalation path for legitimate high-volume integrators who don't fit your public tiers.
