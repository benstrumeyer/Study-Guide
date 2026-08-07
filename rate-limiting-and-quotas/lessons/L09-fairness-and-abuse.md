# Fairness, Bursts, and Abuse
> One noisy tenant should never be able to make your best customer feel your system is down.

**Tier:** 9/10 - Fairness vs Abuse | **Lesson handle:** `fairness-and-abuse`

## Intuition

Picture an apartment building with one shared water tank. If one unit runs every faucet at once, the fair outcome is that unit's water pressure drops — not the whole building's. If the plumbing routes all pressure through a single shared pipe with no per-unit valve, one bad tenant flooding their bathroom means everyone else's shower goes cold too.

That's the difference between a rate limiter that merely *counts requests* and one that *isolates tenants*. Everything you've built through this ladder so far — algorithms, keys, enforcement points, headers, quotas, shared counters — answers "how do we count and reject?" This lesson answers a different question: "when the system is under pressure, who pays the price, and is that the right who?"

Two failure modes sit on either side of the target:
- **Punishing the innocent**: tenant A gets throttled or the whole service degrades because tenant B is flooding it. This is a fairness bug, not a security bug — but it costs you the customer who did nothing wrong.
- **Rewarding the guilty, or over-punishing the legitimate**: you can't tell a big customer's real traffic spike (a product launch, a batch job, a retry storm from *their own* bug) from an attacker's flood, so you either let abuse through or you throttle a paying customer's Black Friday.

Fairness, graceful degradation, and abuse detection are three tools aimed at the same goal: make the blast radius of any one actor's bad behavior equal to that actor's own allocation, nothing more.

## What's actually happening

### The noisy-neighbor problem

Every rate limiter you've studied so far enforces a limit *per key* (per-IP, per-user, per-tenant, per-API-key from Lesson 4). That's necessary but not sufficient for fairness. A per-key limit stops one tenant from exceeding *their own* budget — it does nothing to stop that tenant from exhausting a *shared resource* that other tenants also depend on, if the enforcement point and the resource aren't the same thing.

Concretely: imagine a shared connection pool to your database, sized for 100 concurrent connections. Tenant A is rate-limited to 1,000 requests/minute — a perfectly reasonable per-tenant quota. But if tenant A's 1,000 requests/minute all happen to be slow, connection-holding queries, they can occupy most of that pool of 100 connections. Tenant B, well under their own limit, now waits behind A's queries for a resource neither of them was ever told was shared. The per-tenant rate limit was respected. The system was not fair.

This is the noisy-neighbor problem, and it is why fairness is a *design property of the whole system*, not a side effect of having rate limits. You need isolation at the resource layer, not just the request-counting layer.

### Isolation strategies

There isn't one universal fix — the right isolation mechanism depends on what resource is shared:

- **Per-tenant queues or worker pools.** Instead of one shared queue feeding one shared pool, partition capacity: give each tenant (or tier) its own queue/pool slice, sized to their plan. A flood in tenant A's queue backs up only tenant A's requests.
- **Weighted fair queuing.** When you can't afford full partitioning (too many tenants, too little capacity to slice up), interleave service across tenants proportionally instead of first-come-first-served. If ten tenants are all sending requests, each gets roughly 1/10th of the processing slots per cycle instead of whichever tenant flooded fastest crowding out the rest.
- **Priority tiers tied to plan, not to request order.** A first-come-first-served queue is *not* fair in a paid-product sense — it's fair in a coin-flip sense. If you sell higher tiers, your queuing discipline should reflect that a paying enterprise customer's request shouldn't wait behind a free tier's burst.
- **Circuit breakers per downstream dependency, scoped by tenant where possible.** If tenant A's traffic pattern is degrading a downstream service, trip a breaker that sheds *A's* load first, not everyone's.

The common thread: **the isolation boundary should match the billing boundary.** If you sell per-tenant plans, tenants should be isolated from each other's failure modes, not just metered separately.

> **Common misconception:** "We have per-tenant rate limits, so we're already fair." A rate limit caps how much of *their own* budget a tenant can consume — it says nothing about whether tenant A's allowed traffic can still degrade tenant B's experience through a resource neither limit accounts for (a shared pool, a shared cache, a shared downstream API). Rate limiting and isolation are complementary, not the same control.

### Graceful degradation

Fairness under pressure isn't only about isolating tenants from each other — it's also about how the system behaves as a whole when it's genuinely near capacity. The alternative to "serve everyone fully or reject everyone with a 500" is graceful degradation: shed load in a controlled, prioritized way so that *something* useful keeps happening for *most* people, rather than nothing happening for anyone.

Patterns that show up repeatedly:
- **Shed low-priority work first.** Background jobs, analytics writes, non-critical webhooks — deprioritize or delay these before you touch user-facing read paths.
- **Serve stale or cached data instead of a hard failure.** If your system can answer "here's the answer from 30 seconds ago" instead of "503," that's very often the better tradeoff for the caller.
- **Reduce feature richness instead of cutting access.** Turn off expensive recommendation/personalization computation and serve a simpler default response, rather than rejecting the request outright.
- **Load-shed at the edge before the failure cascades inward** (this connects back to Lesson 5 — the earlier you shed, the cheaper the rejection and the more of your capacity survives for requests that do get through).

Graceful degradation and rate limiting are two ends of the same lever. Rate limiting says "you, specifically, have used your budget — no." Graceful degradation says "the system as a whole is stressed — here's a reduced but real response for everyone, instead of a coin-flip of full service or none."

### Telling abuse from a legitimate burst

This is the hardest judgment call in the whole guide, because the traffic pattern of an enthusiastic real customer and a low-effort attacker can look identical at the level of "requests per second." A product launch, a customer's batch reprocessing job, a mobile app that just got a push notification and every client is polling at once — all of these produce a burst that trips the same thresholds as a scraper or a credential-stuffing script.

You cannot solve this with rate limiting alone. Rate limiting answers "how much," not "why." Distinguishing abuse from legitimate burst needs signals *alongside* the raw count:

| Signal | Points toward legitimate burst | Points toward abuse |
|---|---|---|
| Request diversity | Varied endpoints, realistic navigation pattern | Single endpoint hammered repeatedly |
| Identity | Authenticated, known account, established history | Anonymous, new/disposable accounts, rotating IPs |
| Timing shape | Sudden but tapering (matches a real event: launch, notification) | Sustained flat-rate flood, or precisely metronomic timing (bot-like) |
| Error rate | Requests succeed and look like normal usage | High rate of auth failures, invalid params, or scanning-like 404s |
| Communication | Customer told you in advance ("we're doing a bulk import Tuesday") | No warning, no account context |
| Cost profile | Traffic matches the plan they're paying for | Traffic wildly exceeds anything the account's plan or history would predict |

The practical answer is layered, not binary:
1. **Give legitimate bursts headroom the algorithm itself provides.** This is why Lesson 3's token bucket exists — it tolerates short bursts by design, so a customer's real spike doesn't need a human in the loop at all if it fits inside accumulated burst capacity.
2. **When a burst exceeds even generous burst allowance, degrade before you block.** Slow the tenant down (increase latency, shrink concurrency) rather than hard-rejecting, and see how they respond — a legitimate client backs off or paces itself; an abusive script usually doesn't.
3. **Escalate to a human/support decision for edge cases you can't resolve algorithmically**, especially for known accounts. A rate limiter's job is to buy time and protect the system, not to make irreversible business judgments about a customer relationship. "Contact support to request a temporary quota increase" is a legitimate, common design — not a cop-out.
4. **Reserve hard, no-recourse blocking for signals that are hard to fake by accident** — repeated auth failures, known bad IP reputation, clearly automated timing signatures — not for "this account used more than usual."

The asymmetry to hold onto: falsely blocking a real customer's burst costs you a relationship and revenue; falsely allowing a real attacker's burst costs you some resource for a short window that your other defenses (Lessons 5 and 8) can still contain. When genuinely uncertain, biasing slightly toward degrade-not-block is usually the safer commercial default — but this is a judgment call your business should make deliberately, not one to leave implicit in whatever the algorithm happens to do.

```mermaid
flowchart TD
    A[Traffic spike detected against a key] --> B{Within token-bucket<br/>burst allowance?}
    B -->|Yes| C[Serve normally —<br/>this is what burst tolerance is for]
    B -->|No| D{Signals: known account,<br/>varied requests, tapering shape?}
    D -->|Looks legitimate| E[Degrade gracefully:<br/>slow down, don't hard-block]
    D -->|Looks abusive: auth failures,<br/>flat flood, anonymous| F[Reject / hard rate-limit,<br/>isolate so other tenants unaffected]
    E --> G{Client backs off?}
    G -->|Yes| C
    G -->|No, keeps pushing| F
```
**Takeaway: burst tolerance handles most legitimate spikes automatically; everything past that allowance gets a graduated, evidence-based response instead of an instant block.**

### Why isolation and abuse-handling are policy, not an afterthought

It's tempting to treat this lesson's concerns as operational firefighting — something you handle reactively when a customer complains. But notice that every mechanism here (per-tenant isolation, weighted queuing, graceful degradation tiers, burst-vs-abuse signal collection) has to be *designed into* the system before the incident happens. You cannot retrofit tenant isolation during an active flood. This is why the final lesson in this ladder treats fairness as one of the pillars of the overall rate-limiting policy, alongside algorithm choice, keys, and quotas — it's architecture, not incident response.

## The workflow (copy this)

A repeatable checklist for auditing (or designing) fairness into a rate-limited system:

1. **Map every shared resource behind your enforcement points.** Connection pools, caches, downstream API quotas, worker queues, database replicas. For each one, ask: "if one tenant maxes out their *own* rate limit, can they still degrade another tenant through this shared resource?"
2. **For each shared resource that fails step 1, choose an isolation mechanism**: partitioned pools/queues, weighted fair queuing, or per-tenant circuit breakers. Match the isolation boundary to your billing boundary.
3. **Define your degradation ladder before you need it.** List what gets shed first, second, third as load increases (background jobs → non-critical features → cache-only responses → hard reject). Write this down as policy, not left to whichever service happens to fall over first.
4. **Enumerate the signals you'll use to distinguish burst from abuse** for your specific system (see the table above) and decide which ones are cheap enough to check on the hot path versus which require async/offline analysis.
5. **Design the graduated response**, not a binary one: burst allowance (algorithmic) → soft degrade (slow down) → hard block (reject), with clear criteria for moving between stages.
6. **Give customers a legitimate channel to request headroom** ("expecting a spike, let us know") so you're not forcing every real burst through the abuse-detection path at all.
7. **Test it by simulating a noisy neighbor**, not just an attacker: run a synthetic tenant at 10x their normal traffic, entirely within their own rate limit, and confirm other tenants' latency/error rates don't move.

## Produce the artifact

Write a one-page **Fairness & Degradation Policy** for a system you know (real or hypothetical — a multi-tenant SaaS API is a good default). Include:

1. A short list (3-5) of shared resources behind your rate limiter, and for each, the isolation mechanism you'd use.
2. A three-stage degradation ladder (what gets shed first/second/third under load).
3. A short table of signals you'd use to distinguish a legitimate burst from abuse in *your* system specifically (not the generic table above — tailored to your actual traffic patterns).
4. One sentence stating your organization's deliberate bias when uncertain: degrade-and-wait vs. block-and-ask-support vs. something else, and why that's the right call for your business.

This artifact is short on purpose — the exercise is forcing the *decisions* into writing, not producing exhaustive documentation.

## Pitfalls

- **Treating "we rate limit per tenant" as equivalent to "tenants are isolated."** As shown above, a respected per-tenant limit can still let one tenant degrade a shared resource that other tenants depend on. Rate limiting and isolation solve different problems.
- **First-come-first-served queuing dressed up as "fair."** Processing order by arrival time systematically favors whoever floods fastest — the opposite of what most businesses actually want when they have paying tiers.
- **No degradation ladder, so the first failure is total failure.** Without a designed-in-advance shedding order, systems under load tend to fail in whatever order components happen to break, which is rarely the order you'd have chosen.
- **Binary block/allow with no graduated middle.** Jumping straight from "fully served" to "429 rejected" throws away the option to slow a client down and observe whether they self-correct — which is often the cheapest way to tell burst from abuse.
- **Building abuse detection into the rate limiter's hot path when it needs slower, richer signals.** Some signals (account history, cross-request pattern analysis) are too expensive to check per-request; route those to an async pipeline that adjusts limits or flags accounts, rather than trying to make every request wait on a full risk score.
- **No customer-facing channel for "I'm expecting a spike."** If the only way to avoid being throttled is to guess your abuse heuristics correctly, you will lose customers who did nothing wrong except grow.
- **Assuming abuse detection is a security problem only.** Misconfigured client retry loops, runaway internal batch jobs, and a customer's own bug are common causes of "abuse-shaped" traffic from entirely legitimate, well-meaning accounts. The response (degrade, contact, investigate) should account for that.

## Terms used

- **Noisy neighbor** — a tenant whose traffic, even within its own allotted limits, degrades shared infrastructure that other tenants depend on.
- **Isolation** — architectural separation of resources (pools, queues, breakers) so one tenant's load cannot affect another's, independent of rate limiting.
- **Weighted fair queuing** — a scheduling discipline that services multiple sources proportionally (by weight/priority) rather than strictly by arrival order.
- **Graceful degradation** — reducing service richness or freshness under load instead of failing outright, to preserve partial availability for as many callers as possible.
- **Circuit breaker** — a control that stops sending traffic to a failing or overloaded dependency for a cooldown period, to prevent cascading failure.
- **Burst allowance** — the amount of traffic above the steady-state rate that an algorithm (e.g., token bucket) will tolerate before rejecting, built in specifically to accommodate legitimate spikes.
- **Load shedding** — deliberately dropping or deferring lower-priority work so higher-priority work can still be served under resource pressure.

## Going deeper

- Revisit **Lesson 3 (Token, Leaky, and Sliding)** — burst tolerance is where algorithm choice and fairness intersect; a well-tuned token bucket handles much of the "legitimate spike" problem before any fairness logic needs to run.
- Revisit **Lesson 5 (Where to Enforce)** — the earlier a flood is shed, the less it can ever become a noisy-neighbor problem for resources deeper in the stack.
- Revisit **Lesson 8 (Distributed Rate Limiting)** — accurate cross-node counting matters more, not less, once you're making fairness judgments; an inaccurate shared counter can misattribute a flood or under-detect one tenant's true load.
- Look ahead to **Lesson 10 (Architecting the Whole Strategy)** — fairness and degradation policy is one of the pillars that gets assembled into the single policy-as-config system, alongside algorithm, keys, layers, headers, and quotas.
- Outside this ladder: general reading on **weighted fair queuing** (originally a networking/scheduling concept) and **bulkhead pattern** (from resilience engineering — partitioning resources so a failure in one partition can't sink the whole ship) both generalize the isolation ideas in this lesson beyond rate limiting specifically.

## Check yourself

1. A tenant is well within their per-tenant rate limit, but other tenants are experiencing slow responses whenever that tenant is active. What's the likely cause, and what's the fix?
2. Why is first-come-first-served queuing not actually "fair" in a multi-tier paid product?
3. Give one example of graceful degradation that isn't simply "reject the request."
4. Name three signals (besides raw request rate) you'd use to tell a legitimate traffic burst from abuse.
5. Why should hard, no-recourse blocking be reserved for a narrower set of signals than "soft" degradation?

<details><summary>Answers</summary>

1. The tenant is respecting their own rate limit but is a "noisy neighbor" consuming a shared resource (connection pool, cache, downstream dependency) that other tenants also depend on. The fix is isolation — partition or fair-queue that shared resource so no single tenant's allowed traffic can starve others, independent of the rate limit.
2. FCFS rewards whoever sends requests fastest/first, regardless of plan tier — a free-tier flood can crowd out a paying enterprise customer's request just by arriving sooner. Fair-in-a-business-sense means service order/priority should reflect what customers are actually paying for.
3. Any of: serving cached/stale data instead of a fresh computation, disabling expensive optional features (personalization, recommendations) while keeping core functionality, deferring/deprioritizing background jobs to protect user-facing paths.
4. Any three of: request diversity across endpoints, authenticated identity/account history, timing shape (tapering vs. sustained flat/metronomic), error rate (especially auth failures or scanning-like patterns), advance customer communication, or whether the traffic volume matches the account's plan/history.
5. Because soft degradation (slowing down, not blocking) is reversible and low-cost if the assessment turns out wrong — a legitimate customer just experiences some latency. Hard blocking has real cost if wrong (a real customer locked out), so it should be reserved for signals that are hard to produce by accident (auth failures, known-bad reputation, clearly automated timing) rather than "this account used more than usual," which real bursts trigger too.

</details>

## TL;DR

- A rate limit caps what one key can consume of *its own* budget; it does not automatically stop that key from degrading a *shared* resource other tenants depend on — that's the noisy-neighbor problem, and it needs isolation, not just counting.
- Match your isolation boundary to your billing boundary: partitioned pools/queues, weighted fair queuing, or per-tenant circuit breakers, sized by plan tier.
- First-come-first-served queuing is not fair in a paid-tier product — it rewards flooding, not paying.
- Graceful degradation (shed low-priority work, serve stale data, reduce feature richness) beats a binary full-service-or-503 outcome under real pressure.
- Legitimate bursts and abuse can look identical on raw request count alone — use identity, request diversity, timing shape, error rate, and advance communication as additional signals.
- Prefer a graduated response — burst allowance, then soft degrade (slow down and observe), then hard block — over jumping straight from full service to rejection.
- Reserve irreversible hard blocking for signals that are hard to trigger by accident; use soft degradation for the ambiguous, more common case.
- Design fairness and degradation policy in advance, as architecture — you cannot retrofit tenant isolation during an active incident.
