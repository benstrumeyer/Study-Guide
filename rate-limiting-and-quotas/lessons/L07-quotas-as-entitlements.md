# Quotas as Plan Entitlements
> Rate limits protect the second, quotas sell the month — quotas turn allowance into a product decision, not just a defense mechanism.

**Tier:** 7/10 - Quotas as Product | **Lesson handle:** `quotas-as-entitlements`

## Intuition

Everything so far in this guide has been about defense. Fixed windows, token buckets, sliding windows, per-key selection, edge vs gateway vs app enforcement, 429s and headers — all of it exists to answer one question: *is this caller going too fast, right now?* That's a rate limit. It lives on the timescale of seconds.

Quotas ask a completely different question: *has this account used up what it's paid for, this month?* That's a business question wearing an engineering costume. A quota isn't there to protect your database from a thundering herd — a well-behaved customer hitting their monthly quota is, by definition, not attacking you. They're using the product. The quota exists because your pricing page drew a line, and someone has to enforce the line.

This distinction matters because it changes who owns the number. A rate limit's value (100 requests/second) is set by an engineer looking at what the database can survive. A quota's value (10,000 API calls/month on the Starter plan) is set by whoever wrote the pricing page, informed by unit economics and what a customer will pay. If you conflate the two — if your "rate limiter" is secretly also your billing enforcement — you'll find yourself paged at 2am because Sales changed a customer's plan and nobody told the code.

## What's actually happening

A rate limit and a quota are both "count events against a key and reject over some threshold," which is why it's tempting to build one mechanism and call it done. But look at what varies:

| Dimension | Rate limit | Quota |
|---|---|---|
| Question answered | Going too fast right now? | Used up this period's allowance? |
| Window | Seconds to minutes | Billing period (day/month) |
| Who sets the number | Engineering (capacity) | Product/pricing (plan tier) |
| Consequence of hit | 429, retry shortly | Upgrade prompt, hard/soft cutoff, or overage bill |
| Resets | Continuously (sliding/refilling) | On a billing boundary |
| Purpose | Protect the second | Monetize the month |
| Typical failure cost | A dropped request, retried | A support ticket or lost trust |

Both can share plumbing — a counter behind a key, incremented per request, checked against a threshold — but they are configured, owned, and reasoned about separately. A request can pass its rate limit (you're not bursting) and still fail its quota (you're over for the month). It can also do the reverse in some designs: some products let you burst past the instantaneous rate limit but still meter every request against quota. They are orthogonal checks, not the same check at two granularities.

The quota's real job is turning plan tiers into enforceable allowances. Your pricing page says "Free: 1,000 calls/month, Pro: 100,000 calls/month, Enterprise: custom." Somewhere in the system, that sentence has to become a number attached to an account, a metering process that increments as calls happen, and a decision about what happens at the boundary. That decision is where quotas stop being a counter and start being a product.

### Metering: the part that has to be right

A rate limiter can be approximate — if it's off by a few requests during a burst, nobody notices. A quota usually can't be, because it's the input to a bill or a contractual allowance. If you undercount, you give away free usage and erode margin. If you overcount, you cut off a paying customer early and generate a support ticket (or worse, a churn event) over an error that was entirely yours.

This asymmetry drives real design choices:

- **What counts as a billable unit?** Is it every HTTP request, or only successful ones? Does a request that gets rate-limited (429) still consume quota? (Usually not — you don't charge someone for a request you refused to serve.) Does a request that errors on your end (500) consume quota? (Usually not — that's your fault, not their usage.) This has to be defined precisely, because "roughly one call per request" is not a billing policy.
- **When is usage recorded?** At request-in time, or after a successful response? Recording at request-in is simpler and matches rate-limiting instincts, but it means a request you fail to serve still cost the customer quota unless you explicitly reconcile it.
- **Where does the count live?** It cannot live only in the same in-memory or per-node structure a rate limiter might tolerate being approximate. Quota counts are usually the same shared, durable counter problem covered in the next lesson (distributed rate limiting) — except here, "durable" often means it also has to survive restarts and reconcile with a billing system, not just be consistent across servers for a few seconds.
- **How often does it get reconciled against the source of truth?** Many systems separate a fast, slightly-approximate live counter (for the "you have 340 calls left" UI number and for cutting off obviously-over-limit callers immediately) from a slower, exact batch reconciliation (for the actual invoice). The live counter can be wrong by a little; the invoice can't be wrong at all.

> **Common misconception:** "The rate limiter already counts requests, so quotas are basically free — just count for longer." The window length is the least important difference. The real differences are *ownership* (who's allowed to change the number), *precision requirements* (approximate vs must-reconcile-to-a-bill), and *consequence* (retry vs upgrade-or-pay). Treating a quota as "a rate limit with a bigger window" is how you end up with a billing system that has no audit trail and a pricing page that lies.

### Over-quota is a business decision, not a status code

When a caller trips a rate limit, the answer is uniform: 429, wait, retry. When a caller trips a quota, "reject everything" is one option among several, and often the wrong one. What actually happens over quota is a product decision that should be made by whoever owns pricing, not defaulted to by whoever wrote the metering code:

- **Hard cutoff.** Every request over quota gets rejected until the period resets or the plan is upgraded. Simple, predictable, but can turn a good customer's bad month into a churn event — imagine a customer's product goes viral and your API starts returning errors to *their* users right when things are going well for them.
- **Soft cap / throttle.** Requests still succeed, but are rate-limited harder (or served with degraded priority) once quota is exceeded. Keeps the customer's product running while making the overage uncomfortable enough that they notice and upgrade.
- **Overage billing.** Requests over quota succeed and simply get billed at a per-unit overage rate. This is the friendliest option for the customer and the most lucrative for you, but it requires metering to be accurate enough to bill on, which is a much higher bar than "accurate enough to rate limit on."
- **Grace buffer.** A small overage (say, 5-10%) is silently absorbed before any of the above kicks in, to avoid punishing a customer for one noisy day. This trades a small amount of margin for a lot of goodwill and fewer "why did you cut me off, I was only 3 requests over" tickets.

None of these is "more correct" than the others — they're different bets about what kind of relationship you want with an over-quota customer. A usage-based infrastructure API (think: something billed like cloud compute) usually wants overage billing, because the business model already expects usage to scale unpredictably and wants to capture that revenue. A seat-based SaaS tool bundling in some API calls as a convenience usually wants a hard cutoff with an upsell prompt, because the API access was never the product being sold. The engineering mistake is picking one of these once, in code, without a mechanism for it to differ by plan tier or be changed by whoever owns pricing without a deploy.

```mermaid
flowchart TD
    A[Request arrives with API key] --> B{Rate limit check<br/>seconds/minutes}
    B -- over --> C[429 Too Many Requests<br/>Retry-After]
    B -- under --> D{Quota check<br/>this billing period}
    D -- under quota --> E[Serve request<br/>meter the usage]
    D -- over quota --> F{Plan's over-quota policy}
    F -- hard cutoff --> G[Reject: upgrade or wait for reset]
    F -- soft throttle --> H[Serve, but rate-limited harder]
    F -- overage billing --> I[Serve, meter as billable overage]
    F -- grace buffer --> J{Within grace %?}
    J -- yes --> E
    J -- no --> G
```
**Rate limits and quotas are two separate gates on the same request — passing one says nothing about the other.**

## The workflow (copy this)

A practical sequence for adding quota enforcement to a system that already has rate limiting:

1. **Get the entitlement model from product, not from engineering guesswork.** For each plan tier, what's the allowance, what's the period (daily? monthly? does it roll over?), and what's the over-quota policy? Write this down as data, not as a mental model — it needs to live somewhere product can see and change it.
2. **Decide the billable unit precisely.** One API call = one unit? Do failed/rejected requests count? Are some endpoints weighted differently (a bulk-export endpoint costing more "units" than a single-record read)? Get this in writing before you write a counter, because changing it later is a customer-facing, possibly-refund-triggering event.
3. **Attach the entitlement to the account/tenant, not to a request.** The quota's key is almost always the billing entity (account, org, tenant) — see the "Choosing What to Count Against" lesson — because that's who's being billed, even if individual API keys or users within that account make the calls.
4. **Build (or reuse) a durable, shared counter for the period.** This is the distributed rate limiting problem, but with a longer window and a harder correctness requirement. Many teams reuse the same Redis-backed shared-counter infrastructure as their rate limiter, just keyed and windowed differently.
5. **Separate the fast check from the exact record.** The request path needs a cheap, fast "are they roughly under quota" check to decide whether to serve. The billing path needs an exact, reconciled record of what was actually served. These can be the same system if it's fast and exact, but many systems accept eventual consistency on the live counter and reconcile nightly/hourly against an append-only usage log.
6. **Implement the over-quota policy as configuration per plan, not as a code branch.** "Free tier hard-cuts, Pro tier soft-throttles, Enterprise tier overage-bills" should be three rows of config, not three special cases wired into the request handler.
7. **Expose remaining quota to the customer before they hit it.** A response header or a dashboard number ("you have 340 calls left this month") turns a surprise cutoff into an expected event. This is the quota equivalent of RateLimit headers from the previous lesson, and it does more to prevent support tickets than any amount of clever throttling logic.
8. **Instrument who's near their limit, and tell your sales/success team, not just the customer.** A customer approaching quota is a signal — either an upsell opportunity or a churn risk, depending on whether they're happy. This is the one place where a rate-limiting concept (a threshold) becomes a genuinely commercial signal.

## Produce the artifact

Write a one-page **quota policy table** for a hypothetical product with three plan tiers (Free, Pro, Enterprise). For each tier, specify:

- The allowance and period (e.g., "10,000 calls/month")
- The billable unit definition (what counts, what doesn't)
- The over-quota policy (hard cutoff / soft throttle / overage billing / grace buffer) and why that policy fits that tier's customer relationship
- What the customer sees when they're near or over quota (header, email, dashboard banner)

Then write two or three sentences justifying why the Free tier's policy differs from the Enterprise tier's policy — this is the part that proves you understand quotas as a business lever, not just a bigger rate limit.

## Pitfalls

- **Letting the rate limiter's window double as the quota window.** A 100 req/sec rate limit and a 10,000/month quota are unrelated numbers set by unrelated people for unrelated reasons. Wiring them into the same config value means a capacity-driven change accidentally becomes a pricing change.
- **Metering requests that never should have counted.** Charging quota for requests you rejected with a 429, or for requests that 500'd because of your outage, is the fastest way to generate "why was I billed for your downtime" tickets.
- **No grace buffer, ever.** A customer who's 2% over on the last day of the month, right before their auto-renewal resets the counter anyway, does not need to see a hard cutoff. Absolute precision at the exact threshold usually isn't worth the goodwill it costs.
- **Hard-coding the over-quota policy in the request-handling code path.** When product wants to change Enterprise from hard-cutoff to overage-billing, that should be a config change or a database row update, not a pull request.
- **Treating the live "remaining quota" counter as if it must be exactly correct in real time.** Chasing perfect real-time accuracy on the live counter (at the cost of adding synchronous cross-region calls to every request) is usually the wrong tradeoff — approximate live, exact reconciled is almost always the better split.
- **Forgetting quota resets need to be observable too.** If a quota silently resets on a billing boundary with no signal to the customer or to your own metrics, a sudden traffic spike from a customer who was previously quota-suppressed can look like an attack to your rate limiter, when it's actually pent-up legitimate demand released all at once.
- **Assuming quota key = rate limit key.** They're often the same (account/tenant), but not always — an Enterprise account might have one quota shared across many API keys used by different teams, while each of those API keys still has its own, separate rate limit to keep one team's burst from starving another's request-per-second budget.

## Terms used

- **Entitlement** — what an account is allowed to do or consume, as defined by its plan; the quota is entitlement made enforceable.
- **Billable unit** — the precisely-defined thing being counted against quota (a request, a record processed, a token, a GB transferred).
- **Metering** — the process of recording usage as it happens, feeding both the live quota check and the eventual billing record.
- **Over-quota policy** — what happens once an account exceeds its allowance: hard cutoff, soft throttle, overage billing, or grace buffer.
- **Overage** — usage beyond the plan's included allowance, often billed at a separate per-unit rate.
- **Reconciliation** — the process of correcting a fast/approximate live counter against an exact, durable record of what actually happened, usually run on a schedule rather than per-request.
- **Grace buffer** — a small amount of overage silently absorbed before any over-quota policy takes effect.
- **Billing period** — the window a quota resets on (daily, monthly, annual), distinct from a rate limit's window.

## Going deeper

- Compare how usage-based infrastructure products (billed like utilities: pay for exactly what you use, overage is the default expectation) differ in quota philosophy from seat-based SaaS products (API access is a bundled convenience, not the core sale) — the difference explains almost every over-quota policy choice you'll encounter.
- Look at how "soft launch"/beta quota policies (generous, rarely enforced, mostly for visibility) differ from GA quota policies (enforced, tied to billing) in products you use — many products deliberately don't enforce quotas hard during a beta to avoid punishing early adopters for helping test the product.
- Consider how quota design changes for asynchronous or batch workloads (a single "job" that fans out into thousands of underlying calls) versus synchronous request/response APIs — the billable unit question gets much harder when one customer action doesn't map 1:1 to one server request.

## Check yourself

1. A request passes its rate limit check but fails its quota check. What HTTP-level outcome would you expect, and how is the reason communicated differently than a rate-limit rejection?
2. Why shouldn't a 429-rejected request usually count against quota, even though it did technically hit your server?
3. Name two reasons a quota counter needs to be more precise than a rate limit counter typically does.
4. Give one product reason a company might choose overage billing over a hard cutoff, and one reason a different company might choose the opposite.
5. Why is "attach quota to the same key as the rate limit" not always correct?

<details><summary>Answers</summary>

1. Still a rejection (commonly still surfaced with a 4xx, though not necessarily the exact 429 semantics — some APIs use a distinct code or a body-level error), but the reason is "quota exceeded for this billing period," not "slow down" — and the remedy is different: upgrade plan or wait for period reset, not retry-after-a-few-seconds.
2. Because the customer didn't get a successful response — charging for a request you refused to serve bills them for your enforcement, not their usage, which is unfair and generates disputes.
3. (a) It feeds a bill or contractual allowance, so being wrong has direct financial/trust consequences, unlike a rate limit being briefly imprecise during a burst. (b) It has to survive restarts and reconcile against a durable, auditable record over a much longer window (a month) rather than just staying roughly consistent across servers for a few seconds.
4. Overage billing fits a usage-based infrastructure product where unpredictable scaling is the expected business model and capturing that revenue matters more than a hard boundary. A hard cutoff fits a seat-based SaaS product where API access is a bundled convenience, not the core sale, and the company would rather upsell a plan than manage variable billing for a feature that isn't the product's main value.
5. Quota is usually tied to the billing entity (account/tenant), while rate limits are often tied to a narrower key (a specific API key or user) to prevent one team or integration within a larger account from starving others of throughput — the two keys serve different purposes even when they're nested under the same account.

</details>

## TL;DR

- Rate limits protect the second (is this caller going too fast right now); quotas sell the month (has this account used its allowance) — same-shaped mechanism, different owner, different purpose.
- A request can pass its rate limit and still fail its quota, and vice versa in some designs — they're orthogonal checks.
- Quota's value is set by product/pricing, not engineering capacity; keep it in config, not code.
- Define the billable unit precisely: what counts, what doesn't (rejected and errored requests usually shouldn't).
- Metering needs a durable, shared counter, plus a slower exact reconciliation against the live approximate check.
- Over-quota is a business decision with real options: hard cutoff, soft throttle, overage billing, grace buffer — pick per plan tier, not once globally.
- Expose remaining quota before the customer hits it; a surprise cutoff is a support ticket and a trust hit.
- Quota key (often the billing account) and rate-limit key (often a narrower API key/user) can and often should differ.
