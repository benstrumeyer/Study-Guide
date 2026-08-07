# Rate Limits & Abuse Control
> An LLM endpoint is a metered, expensive resource wired directly to your bill and your compute — treat every caller as a potential attacker trying to spend your money or exhaust your capacity, not just a user who might click too fast.

**Tier:** 8/10 - Advanced | **Lesson handle:** `rate-limits-and-abuse-control`

## Intuition

Picture a normal API endpoint versus an LLM endpoint sitting next to it. The normal endpoint costs you a few milliseconds of CPU and a database round trip. The LLM endpoint costs you real money per call — sometimes fractions of a cent, sometimes tens of cents — and it costs you something classic APIs never had to worry about: a scarce, slow, GPU-bound resource that can't be scaled by just adding a cheap web server. A traditional rate limiter exists to stop someone from hammering your login form. An LLM rate limiter exists to stop someone from silently draining your bank account or starving every other user of the one resource everyone needs at once.

This is the shift that makes rung 8 its own topic instead of "just apply your normal rate limiter." The failure modes are new in kind, not just degree:

- **Denial-of-wallet**: an attacker (or a bug, or a legitimate user with a broken retry loop) sends enough traffic that your token bill spikes into serious money before anyone notices. There's no crash, no 500s, no alert from your uptime monitor — just an invoice.
- **Model DoS**: the LLM backend itself — whether it's a vendor API with concurrency limits or your own GPU fleet — has a hard capacity ceiling. Every request in flight is holding a slot. Enough concurrent requests and every other user, including your paying ones, gets queued or times out.
- **Abuse-pattern spend**: someone isn't trying to break in, they're trying to get free labor out of you — generating content at scale, running a proxy business through your chat endpoint, or brute-forcing a jailbreak by sending thousands of prompt variations.

The mental model to hold onto for this whole lesson: **every AI request has a cost basis (tokens in, tokens out, wall-clock time, GPU-seconds) and every caller has an identity you can attribute that cost to.** Rate limiting and abuse control is the discipline of never letting cost and identity separate. The moment you can't answer "who is spending this money and is it within their budget," you've lost control of the meter.

## What's actually happening

Traditional rate limiting counts *requests per window* — 100 requests per minute, say — because a request is a roughly fixed-cost unit of work. LLM rate limiting has to count at least three independent dimensions, because a "request" is not a fixed-cost unit anymore:

1. **Request rate** — the classic dimension, still needed to stop request floods and protect downstream connection pools.
2. **Token volume** — a single request can range from a 20-token classification call to a 100,000-token document summarization. Two callers making "1 request" can have wildly different cost, so counting requests alone under-constrains spend.
3. **Concurrency** — how many requests this caller has *in flight right now*. LLM calls are slow (seconds, sometimes tens of seconds), so a caller who fires 50 requests in parallel with a generous per-minute quota can still monopolize your GPU/vendor concurrency pool long before the rate-limit window resets.

Layer these per identity, and identity itself needs more granularity than "the API key that called the endpoint." You typically want limits at multiple levels simultaneously:

- **Per end-user** — stops one abusive or compromised account from burning the whole tenant's budget.
- **Per tenant/organization** — stops a whole customer (or a customer whose credentials leaked) from burning your total budget, and caps your blast radius per customer.
- **Global** — a hard ceiling on total spend/concurrency across the whole system, the backstop when the first two layers are misconfigured or bypassed.

Each of those layers needs its own **cap**, and the cap has two flavors that solve different problems:

- **Cost caps** — a dollar or token ceiling per hour/day/month. This is the answer to denial-of-wallet: even if every request is individually legitimate-looking, the aggregate is bounded. Cost caps are what actually protect the bill; they're the layer above request-rate limiting, not a substitute for it.
- **Concurrency caps** — a ceiling on requests in flight per identity. This is the answer to model DoS: it protects the shared, slow resource regardless of how much money any individual caller is "allowed" to spend, because the scarce thing being protected is GPU/vendor slots, not dollars.

You need both because they defend against different attacks. A caller sending one request every ten seconds forever can blow through a cost cap without ever tripping a concurrency cap. A caller opening 500 parallel requests in one burst can exhaust concurrency without coming close to a cost cap, if the cap window hasn't rolled over yet.

**Abuse-pattern detection** is the layer above raw counters. Rate limits assume abuse looks like *volume*. Real abuse often looks like *pattern* — a caller who stays just under every threshold you set, but who is clearly doing something a normal user wouldn't: probing the same prompt with hundreds of small variations (jailbreak brute-forcing), fanning identical requests across many freshly created accounts (Sybil abuse to dodge per-user limits), or issuing a steady drip precisely tuned to sit under your window. Detecting this needs signal beyond "count > threshold": request diversity, inter-request similarity, account-age and account-creation-velocity correlation, and time-of-day/geographic anomalies. This lesson doesn't ask you to build a full anomaly-detection pipeline — it asks you to know that pure threshold-based limiting is necessary but not sufficient, and to have *some* pattern signal feeding back into your limiter, even if it's simple heuristics at first.

The last piece is the fail-safe direction. When your rate limiter itself breaks — the counter store is down, the cache is unreachable, the abuse-detection service times out — what happens to the request? **Fail safe, not fail open.** A rate limiter that fails open under load is a rate limiter that stops working exactly when an attacker is generating the load that would break it. This mirrors the "fail closed" principle from output validation (rung 4) and the tool-use gating from rung 7: the default when a guardrail can't make a decision is to deny or degrade, never to silently let everything through.

```mermaid
flowchart TD
    A[Request arrives] --> B{Concurrency cap<br/>for this identity OK?}
    B -- No --> R1[Reject: 429<br/>too many in flight]
    B -- Yes --> C{Cost/token cap<br/>for this identity OK?}
    C -- No --> R2[Reject: 429<br/>budget exhausted]
    C -- Yes --> D{Abuse-pattern signal<br/>flags this caller?}
    D -- Yes --> R3[Throttle / step-up<br/>verification / block]
    D -- No --> E{Limiter infra<br/>reachable?}
    E -- No / timeout --> R4[Fail SAFE: reject or<br/>degrade, never fail open]
    E -- Yes --> F[Allow: dispatch to model,<br/>meter actual usage]
```
**Every request passes four independent gates — concurrency, cost, pattern, and infra health — and any gate failing (including the gate itself being unreachable) means deny, not allow.**

> **Common misconception:** "We already have an API gateway rate limiter, so we're covered." A request-count limiter at the gateway stops floods of *requests*, but says nothing about token volume per request, nothing about concurrency held open by slow-completing calls, and nothing about dollars spent. A caller can stay comfortably under a 60-requests-per-minute cap while sending maximum-context-window requests that cost 1000x a typical call — the gateway sees "fine," the invoice does not.

## The workflow (copy this)

1. **Identify your cost basis.** For each AI endpoint, know: cost/latency per token (input and output separately — output tokens are usually pricier), typical request size, and worst-case request size (max context window, max output tokens). If you don't know this, you cannot set a cap that means anything.
2. **Pick your identity layers.** Decide what you're limiting on: per-end-user, per-tenant, and global at minimum. Note which identities are cheap to mint (a free-tier signup) — those need tighter, faster-triggering limits than paid/verified tenants, because Sybil abuse targets exactly the cheap-to-create layer.
3. **Set concurrency caps first.** This is your model-DoS defense and it's cheap to get approximately right: cap in-flight requests per identity and a global in-flight ceiling tied to your actual GPU/vendor concurrency limit, with headroom. Reject with a clear retryable error (429 + Retry-After) when exceeded.
4. **Set token/cost caps second.** Per-identity budgets over a rolling window (hourly is common for abuse response time; daily/monthly for billing-cycle alignment). Track *actual* tokens consumed, not estimated — meter after the call completes, and pre-authorize a conservative estimate before the call starts so a single huge request can't blow past the cap before it's measured.
5. **Add a global backstop.** Independent of per-identity caps, cap total system-wide spend/concurrency. This is what saves you when per-identity limits are misconfigured, when an internal service account is compromised, or when a bug fans out requests without attribution.
6. **Instrument for pattern detection, not just thresholds.** At minimum: track request diversity per identity (are these near-duplicate prompts?), account-creation-to-first-heavy-use latency (Sybil signal), and flag-don't-silently-block on first detection so you can tune false-positive rate before it costs real users access.
7. **Decide and test the fail-safe path.** When the rate-limit store, the abuse-detection service, or any dependency in the decision path is unreachable or slow, the default must be deny/degrade. Write this down explicitly and test it — simulate the limiter backend being down and confirm requests are rejected, not waved through.
8. **Make limit responses actionable and cheap to produce.** A 429 should tell the caller (or your own retry logic) how long to wait, and generating the 429 itself must be near-free — don't run an LLM call to *decide* you're rejecting an LLM call.
9. **Log every limiting decision** (allow and deny, with the identity, the layer that decided, and the counters at decision time) — this feeds rung 9's audit trail and is what lets you actually investigate an abuse incident after the fact instead of guessing.

## Produce the artifact

Write a **rate-limit and abuse-control policy table** for one real (or realistic) AI endpoint you know. Columns:

| Layer | Limit type | Threshold | Window | Identity | On breach | Fail-safe behavior |
|---|---|---|---|---|---|---|
| Concurrency (per-user) | in-flight requests | e.g. 3 | instantaneous | end-user ID | reject 429 | deny if store unreachable |
| Concurrency (global) | in-flight requests | tied to vendor/GPU ceiling | instantaneous | system-wide | queue or reject | deny if store unreachable |
| Cost cap (per-user) | tokens or $ | e.g. free-tier daily budget | rolling 24h | end-user ID | reject / degrade to smaller model | deny if meter unreachable |
| Cost cap (per-tenant) | tokens or $ | contracted budget | billing cycle | tenant/org ID | alert + soft cap, then hard cap | deny if meter unreachable |
| Global backstop | $ | total system ceiling | rolling 24h | system-wide | page on-call, hard stop | deny — always fail closed here |
| Abuse pattern | similarity / velocity | heuristic-defined | rolling window | end-user + tenant | flag → throttle → block | log-only until validated |

Fill in real or realistic numbers for at least one endpoint. For each row, write one sentence on *why that threshold, not a different one* (tie it back to step 1's cost basis). This artifact is what you'd actually bring to a design review — a table of guesses with no rationale isn't a policy, it's decoration.

## Pitfalls

- **Counting requests, not tokens.** A per-minute request cap alone lets through arbitrarily expensive individual calls. You need a token- or cost-based cap layered on top, not instead of.
- **Only limiting per-user, never global.** Per-user limits don't protect you from a compromised service account, a misconfigured internal caller, or simple Sybil abuse via cheap account creation. Always have a global backstop independent of identity.
- **Failing open when the limiter breaks.** If your counter store, cache, or abuse-detection dependency goes down and requests get waved through by default, you've built a limiter that disables itself under the exact conditions an attacker creates. Fail safe.
- **Pre-authorizing on estimated cost only, never reconciling actuals.** If you only check "does this look small enough" before the call and never meter what was actually consumed, drift and edge cases (a model that ignores a max-tokens hint, a retry storm) slip past unnoticed.
- **Setting cheap-to-mint identities and hard-to-mint identities at the same limit.** Free-tier/anonymous callers need tighter, faster-responding limits than paid, verified tenants — treating them identically either starves legitimate free users or leaves an open door for Sybil abuse.
- **Blocking on first pattern-detection hit with no tuning period.** Abuse-pattern heuristics have false positives. Flag and log first, validate the signal against real traffic, then promote to auto-block — jumping straight to hard blocks burns legitimate users and erodes trust in the whole system.
- **Treating rate limiting as purely an infra/ops concern separate from the AI safety program.** It sits in this guide because denial-of-wallet and model-DoS are guardrail failures with the same shape as prompt injection or PII leakage: an attacker exploiting a channel you didn't bound. It belongs in the same threat model as the rest of this ladder, not bolted on afterward by a different team.
- **No Retry-After / actionable signal on 429s.** If a rejected caller (human or automated retry logic) doesn't know how long to back off, you get a retry storm that makes the load problem worse, not better.

## Terms used

- **Denial-of-wallet** — an attack or failure mode where legitimate-looking traffic drives real financial cost up rather than causing an outage; the "DoS" is against your budget, not your uptime.
- **Model DoS** — exhausting the shared, capacity-bound LLM backend (vendor concurrency limits, GPU fleet) so legitimate requests queue or time out, distinct from a classic network-layer DoS.
- **Concurrency cap** — a limit on how many requests a given identity may have in flight simultaneously, independent of how many requests they've made over time.
- **Cost/token cap** — a budget ceiling on tokens consumed or dollars spent by an identity over a rolling window.
- **Sybil abuse** — creating many cheap/fake identities (accounts, keys) to spread abusive traffic thinly enough that no single identity trips per-identity limits.
- **Fail safe (vs. fail open)** — the principle that when a control's own infrastructure is unavailable or uncertain, the default outcome is deny/degrade, not allow.
- **Rolling window** — a time window (e.g. "last 24 hours") that slides continuously, as opposed to a fixed window that resets at a clock boundary and can be gamed at the reset edge.

## Going deeper

- OWASP Top 10 for LLM Applications (OWASP Foundation) covers unbounded consumption / resource exhaustion as one of its named risk categories — worth reading directly for the fuller threat catalog this lesson's abuse-control section maps onto (see rung 2 of this guide for the full map).
- Look at how your specific LLM vendor exposes usage/cost metering (per-key usage dashboards, webhook/usage-event APIs) — the workflow above assumes you can get *actual* post-call token counts, and the exact mechanism is vendor-specific.
- If you operate your own inference (self-hosted models), the concurrency-cap numbers in step 3 should come from real load testing of your serving stack, not a guess — GPU batch scheduling behavior varies a lot by serving framework.
- Standard distributed rate-limiting patterns (token bucket, sliding window log/counter, leaky bucket) all still apply as the *mechanism* under whichever policy you design — this lesson is about what to limit and why, not how to implement a limiter data structure, which is well-covered generic distributed-systems material.

## Check yourself

1. Why isn't a request-per-minute limit sufficient to prevent denial-of-wallet, even at a strict setting?
2. Give one concrete scenario where a caller could exhaust your concurrency cap without ever approaching a cost cap, and one where the reverse happens.
3. Why does this lesson insist on a global backstop layer in addition to per-user and per-tenant limits?
4. What should your rate limiter do when its own counter store is unreachable, and why?
5. Why should abuse-pattern detections be flagged-and-logged before being wired to auto-block?

<details><summary>Answers</summary>

1. Requests vary enormously in cost — a single request can carry a huge context window or max-length output, so a caller can stay under a request-count cap while still spending far more than intended per request. Cost has to be bounded directly (tokens/dollars), not inferred from request count.
2. Concurrency exhaustion without cost exhaustion: opening many parallel requests in a short burst before any cost-window has accumulated meaningfully. Cost exhaustion without concurrency exhaustion: sending one request at a time, sequentially, at a slow-but-steady drip over hours — never more than one in flight, but the cumulative token spend is large.
3. Per-identity limits only protect against a single identity misbehaving. A global backstop protects against failure modes that per-identity limits can't see: compromised service accounts, misconfigured per-identity limits, Sybil abuse spread across many identities, or bugs that fan out requests without proper attribution.
4. It should fail safe — deny or degrade the request rather than allowing it through. If it fails open, the limiter disables itself at exactly the moment (its own infra under strain, often from an attack) when it's needed most.
5. Abuse-pattern heuristics are probabilistic and prone to false positives on real traffic. Auto-blocking on first hit risks locking out legitimate users before the signal is validated; flagging and logging first lets you tune the detector against real traffic before it has the power to deny service.

</details>

## TL;DR

- LLM endpoints have a real, per-call cost basis and a scarce shared backend — normal request-count rate limiting doesn't bound either.
- Layer limits across three dimensions: request rate, token/cost volume, and concurrency — each defends against a different attack.
- Layer identity across at least: per-user, per-tenant, and a global backstop independent of both.
- Cost caps defend against denial-of-wallet; concurrency caps defend against model DoS. You need both.
- Abuse-pattern detection catches callers who stay under every threshold but behave abnormally (Sybil accounts, jailbreak brute-forcing) — flag and validate before auto-blocking.
- When the limiter's own infrastructure is unreachable, fail safe (deny/degrade), never fail open.
- Meter actual post-call usage, not just pre-call estimates, and reconcile the two.
- Log every allow/deny decision with identity and counters — it's the input to rung 9's audit trail.
- Cheap-to-mint identities (free tier, anonymous) need tighter, faster limits than verified/paid ones.
- This is a guardrail problem, not just an ops problem — it belongs in the same threat model as prompt injection and PII leakage.
