# Rate Limiting & Quotas — The High-Level Lesson
> A standalone mini-course covering all ten rungs of the ladder — pull this into any chat and use it for voice Q&A, no other files required.

This is a self-contained walkthrough of rate limiting and quotas, end to end: why limits exist at all, the algorithms that enforce them, where and against what to enforce them, how to talk to a rejected client, how limits turn into a pricing lever, how counting survives multiple servers, how to stay fair under pressure, and how to stop treating all of this as nine separate decisions instead of one policy. Ten parts, each buildable on the ones before it. Read straight through for the full course, or jump to a part to refresh one rung.

---

## Part 1 — Why Rate Limit at All
**Handle:** A limiter is a bouncer and a menu — it keeps the club from burning down, and it tells you what your ticket buys.

### The mechanism

Picture a coffee shop with one espresso machine that pulls one shot every 20 seconds. Ten customers arriving at once doesn't collapse the shop — the line gets longer, and customer eleven hears "give me a minute." Nobody calls that a failure; it's how a shop with finite capacity survives a rush. An API with no rate limiting is a shop with no concept of a line: every customer gets shoved at the machine simultaneously, and if ten thousand show up — a retry bug, a scraping script, a deliberate attack — the machine doesn't serve them slowly. It seizes.

Rate limiting exists because two unrelated problems both show up wearing the same disguise: "a request arrived, decide whether to let it through."

**Problem one is protecting the system.** Every service has a ceiling — a database connection pool, a CPU budget, a downstream provider's own rate limit. Traffic isn't smooth; it spikes. A cron job fires on a thousand machines at once, a client library retries without backoff, a bug turns one user click into a thousand duplicate calls. Without a limiter, the system's only defense is its actual physical limits, and hitting those means dropped connections, timeouts, and cascading failure for every user, not just the one who caused the spike. A rate limiter is a circuit breaker installed before the fuse blows, run by a rule instead of a physics failure.

**Problem two is shaping the product.** This has nothing to do with servers falling over. A SaaS company sells Free, Pro, and Enterprise tiers. If Free can call the API as often as Enterprise, nobody has a reason to pay for Enterprise. The limit — or its cousin the quota — is a lever the business pulls to make the pricing page mean something, even for a service that could technically handle unlimited Free-tier traffic without breaking a sweat.

Most real systems run both jobs through the same mechanism at once, which is exactly why it's confusing: a single 429 might mean "our database is under load, back off" or "you've used your 1,000 free calls this month, upgrade." The client sees the same status code either way. Distinguishing those two purposes — and being honest about which one a given limit actually serves — is the thread running through this whole course.

There's a third, quieter effect underneath both: rate limiting converts an ambiguous failure into a nameable one. Without it, "too much traffic" manifests as random timeouts, connection resets, corrupted partial writes, or a server that's simply gone — nobody designed those outcomes. With a rate limiter, it manifests as a deliberate, structured response: a 429, ideally with a header telling the client exactly when to try again. Undefined failure becomes defined failure. That's the whole reframe: a 429 is not the same category of problem as a 500. A 500 means something broke. A 429 means the system looked at a request, looked at a rule, and said "not right now" — on purpose.

### Worked example

An endpoint `POST /api/v1/reports/generate` is slow and expensive — each call spins up a background job that hits the database hard. You're deciding whether it needs a limit. Walk the diagnostic: name the resource (the job queue and database connections, not raw HTTP throughput). Ask whether this is protection, product, or both (mostly protection — an unlimited Free-tier account could still make the queue back up for everyone). Name who could flood it (a legitimate customer's automation script that fires the report on every page load by mistake, or an attacker probing for a slow endpoint to tie up resources with). Decide what "too many" means in plain language ("no more than a few in-flight report jobs per account at once"). Decide what the rejected caller experiences (told to slow down and retry shortly — this is a protection concern, not a quota concern). That five-sentence answer is the entire "why" — the algorithm and the numbers come later.

### Self-quiz

1. Why is a 429 fundamentally different, in what it signals, from a 500?
2. A rate limiter rejects a growing customer's legitimate traffic because it now exceeds a threshold sized for last year's usage. Whose fault is that, and why can't the limiter alone tell the difference?
3. Why can't you pick a sensible numeric threshold before naming the specific resource being protected?

<details><summary>Answers</summary>

1. A 500 means something broke unexpectedly — an undefined failure. A 429 means the system evaluated a rule and deliberately declined the request — a defined, intended outcome the system was built to produce.
2. Nobody's "fault" in the sense of a bug — the limiter measures volume, not intent, so a growing legitimate customer and an attacker with the same volume look identical to it. The limiter has no way to see the difference; that gap is exactly what fairness and abuse-detection tooling (Part 9) exists to close.
3. Because the threshold only makes sense relative to what breaks first — a connection pool, a downstream API's own limit, a CPU budget. A round number picked without that context can't be defended or tuned later.

</details>

---

## Part 2 — The Fixed Window Counter
**Handle:** Count hits in a clock-aligned bucket — dead simple, until two bursts kiss across the boundary and double your limit.

### The mechanism

Imagine a bouncer with a clicker and a rule: "100 people per hour." At the top of every hour, the bouncer resets the clicker to zero. People walking in click it up; once it hits 100, the door closes until the next hour. That's the entire idea of a fixed window counter — no per-request timers, no sliding math, just a count and a clock.

The state needed is exactly three things per key: a count, a window boundary (usually derived from wall-clock time, like `floor(now / window_size)`), and a limit. On each request: compute which window bucket "now" falls into; if it's a new bucket, reset the count to zero; if the count is under the limit, increment and allow; otherwise reject. The window is *clock-aligned* — every window starts at a round instant like `:00` seconds of the minute, the same for every key — which is exactly what makes it cheap: the bucket ID is pure math on `now`, with no need to remember when a given key's window personally started.

That cheapness is also the source of the flaw. Say the limit is 100 requests/minute. At `12:00:59`, a client sends 100 requests — all allowed, the window closes at exactly 100. At `12:01:00` the window rolls over and the counter resets to zero. At `12:01:00.5`, the same client sends another 100 requests — all allowed, fresh window. Net result: 200 requests in about 1.5 seconds, against a limit meant to mean "no more than 100 in any 60-second span." The client didn't cheat — the window's amnesia at the reset instant let two full allowances stack. This is shorthanded as leaking up to 2N across the seam: a limit of N per window can, worst case, let 2N through in a span centered on the boundary. It isn't a rare edge case — cron jobs, scheduled batch syncs, and retry-with-backoff logic all tend to cluster near round-number time boundaries, so this happens by accident too, not just under attack.

Despite the flaw, teams reach for fixed window constantly, and understanding why matters: O(1) storage per key, no per-request cleanup (the next request in a new bucket resets things for free), trivial to explain to a support engineer, and — critically — it maps almost one-to-one onto `INCR` + `EXPIRE` in Redis, a single atomic operation. That's why it's the "quick and dirty" first implementation nearly every team ships before investing in something smarter.

### Worked example

A service enforces "1000 requests/hour" with a fixed window. What's the theoretical maximum a client could get through in a 2-second span straddling the hour boundary? Answer: 2000 — up to 1000 requests can land in the last instant of one hour-window, and up to another 1000 in the first instant of the next, both within the same short real-time span. Whether that's acceptable depends entirely on stakes: fine for a coarse edge backstop meant to catch obviously abusive traffic cheaply; not fine for a hard billing entitlement where "2x the paid quota" is a direct revenue leak.

### Self-quiz

1. Why does deriving the bucket ID from `floor(now / window_size)` rather than "time since this key's first request" matter for both correctness and cost?
2. What's wrong with the statement "a 100/minute fixed window guarantees no more than 100 requests in any 60-second period"?
3. Give one scenario where the boundary-burst flaw is an acceptable tradeoff, and one where it isn't.

<details><summary>Answers</summary>

1. Wall-clock-derived buckets mean every request and every key agree on window boundaries without storing any state beyond the count itself — the reset is "free" (just a new bucket ID). Deriving it from first-request time requires storing a per-key start timestamp and makes the boundary instant unpredictable and client-influenced.
2. It conflates "any 60-second period" with "any single clock-aligned 60-second window." The guarantee only holds inside one aligned window — it doesn't hold for a 60-second span that straddles two windows, which is exactly the boundary-burst case.
3. Acceptable: a coarse edge-level rule catching obviously abusive traffic, where an occasional 2x burst for a couple seconds isn't a real threat. Not acceptable: a hard billing entitlement, where a client learning to double their allowance via boundary timing is a direct revenue leak.

</details>

---

## Part 3 — Token, Leaky, and Sliding
**Handle:** Token bucket saves up for a burst, leaky bucket drips at a fixed rate, sliding window remembers the recent past.

### The mechanism

Three ways to run a nightclub with 100-person capacity: **Token bucket** — the bouncer hands out wristbands from a bucket that refills at a steady rate; if nobody's come by in a while, the bucket is full and a big group can walk in all at once, then people wait for the next wristband to drip in. **Leaky bucket** — people line up and the bouncer lets exactly one person in every few seconds no matter how the line built up; a flash mob outside doesn't matter, the club fills at a fixed, boring rate. **Sliding window** — no bucket at all; the bouncer just looks at everyone who entered in the *last* 60 seconds, continuously, and stops admitting once that rolling count hits 100.

All three answer "has this key used up its allowance," but define "right now" differently — that's the whole lesson. All three are correct; picking between them is a tuning decision, not a correctness decision.

**Token bucket** in detail: a bucket holds tokens capped at some capacity, refilling continuously at a refill rate per second. Every request tries to remove a token; if available, the request proceeds; if empty, reject. Because the bucket fills during idle periods, an idle client walks in with a full bucket and can burst up to capacity instantly before being throttled to the steady rate. It says "I care about your average rate over time, and I'll let you save up."

**Leaky bucket** in detail — conceptually inverted, and frequently confused with token bucket. Requests are placed into a queue; the bucket drains one request at a fixed rate regardless of arrival speed; a full queue drops or rejects new arrivals. The output rate is always constant; what varies is queue depth. There's no such thing as a burst executing faster than the drain rate — the whole point is smoothing bursts into a trickle, at the cost of added latency for the bursty caller. The critical distinction: token bucket controls *admission* ("you may enter now," then the request runs immediately with whatever burstiness the caller wants up to capacity); leaky bucket controls *rate of execution* (it queues and paces, so an accepted request may still sit and wait). Mixing these two up in a design doc is one of the most common rate-limiting mistakes.

**Sliding window** has two flavors. *Sliding window log*: store a timestamp per request, count how many fall in the last `window_size` seconds, evict old ones — perfectly accurate, memory cost scales with volume. *Sliding window counter*: keep two fixed-window counters (current and previous) and compute a weighted estimate — `previous_count * overlap_fraction + current_count` — much cheaper, and the version most real systems actually run because it fixes the fixed-window boundary leak from Part 2 with a small, bounded approximation error instead of an unbounded one.

The choice collapses to two yes/no questions: can the protected resource tolerate a burst? (No → leaky bucket, enforces a hard ceiling on instantaneous rate.) Do legitimate clients burst on purpose — a mobile app syncing hourly, a webhook retrying in a batch? (Yes → token bucket, the most common choice for public APIs because it matches how real clients actually behave.) If neither strong opinion applies and you just want to patch a fixed-window boundary bug cheaply, sliding window counter is the pragmatic default.

Token bucket's `refill_rate` and leaky bucket's `drain rate` are the same underlying knob wearing two names — both define the sustained, steady-state throughput. The difference is entirely in what happens to a burst faster than that rate: token bucket lets it through immediately up to capacity with no added latency; leaky bucket makes it wait in line.

### Worked example

A mobile app syncs once every few hours, then sends a quick burst of 30 requests on wake-up. Which algorithm fits without adding latency? Token bucket — during idle hours the bucket refills to full, so the wake-up burst is admitted immediately up to capacity, then the client throttles back to the steady refill rate. Leaky bucket would instead queue the burst and drain it at a fixed pace, adding latency the client doesn't need.

### Self-quiz

1. What does leaky bucket guarantee that token bucket does not?
2. Why is "sliding window counter" described as an approximation rather than exact, and what does it trade away for its cheapness?
3. Your team says "we use leaky bucket," but describes "clients get a burst allowance that refills over time and requests execute immediately once admitted." Is that actually leaky bucket?

<details><summary>Answers</summary>

1. A hard, constant ceiling on the rate at which requests actually execute, regardless of arrival burstiness. Token bucket guarantees an average rate over time but allows short-term execution spikes up to capacity; leaky bucket flattens execution to a fixed pace no matter what.
2. It estimates the rolling count as a weighted blend of the previous and current fixed-window totals, assuming roughly uniform distribution within the previous window — an assumption that isn't always true, so the estimate can drift slightly. In exchange it avoids storing a per-request timestamp log, keeping storage at two counters per key.
3. No — that's token bucket. The tell is "requests execute immediately once admitted" (no queueing) and "burst allowance that refills" (capacity + refill rate). Leaky bucket would describe requests queueing and draining at a fixed pace with added latency for bursty callers.

</details>

---

## Part 4 — Choosing What to Count Against
**Handle:** A limit is only as good as the thing it counts against — pick IP, user, API key, or tenant on purpose.

### The mechanism

Every limiter answers two questions: "how many, in how long" (the algorithm, Parts 2-3) and "how many of *what*" (the key — this part). Think of a bouncer told "no more than 3 entries per identity per hour." If the bouncer checks *shoe color* as identity, one person walks in 40 times by changing shoes, while a family of five in matching sneakers gets turned away as "one person." The counting rule was fine — the identity was garbage. There's no universally correct key; per-IP, per-user, per-API-key, and per-tenant are four different bets about what "a requester" is, and each fails against a different adversary.

The key determines two things at once: the granularity of fairness (how finely you slice "who gets their own budget") and the cost of evasion (how easy it is for an attacker to get a *new* key and start over with a fresh budget). A coarse key ("the whole internet is one bucket") is impossible to evade but protects nobody individually; a fine key is trivially evaded but perfectly fair when it works.

**Per-IP** is free, needs no auth, and stops unauthenticated single-machine abuse. It fails because NAT and CGNAT put thousands of real users behind one public IP (rate-limit the IP, you've rate-limited the whole building); residential proxies and botnets rotate IPs cheaply; IPv6 makes "one IP" ambiguous (is it the /64, the /56?); and `X-Forwarded-For` is attacker-controlled unless stripped and re-set at a trusted edge. Per-IP is a floor, not a strategy.

**Per-user** is keyed on authenticated identity — stronger because it survived a login check. It stops one logged-in account hammering the API regardless of IP or device. It fails because it only exists after login (login, signup, and password-reset endpoints have no identity yet and need a different key underneath — usually IP), and because account creation, if unprotected, is cheap for an attacker to mint fresh identities with.

**Per-API-key** is common in B2B/platform APIs — every integration gets an issued key, counted separately from user or IP. It stops one integration's buggy retry loop, and it lets you tie the limit itself to something you control the issuance of (which sets up quotas, Part 7). It fails because a leaked key (in a public repo, a decompiled mobile binary) turns "one client" into "everyone who found the key," and because one key can front thousands of end-users if a downstream SaaS builds on your API with a single backend key — rate limit too tightly and you throttle their whole customer base.

**Per-tenant** is the identity in multi-tenant B2B SaaS that actually matters — a customer org with 200 employees across dozens of IPs, sessions, and keys is logically "one customer." It stops what per-user and per-API-key both miss: one customer's *aggregate* load starving every other customer on shared backend. It fails because tenant resolution from a request is nontrivial (org, sub-team, project — which level is "the tenant"?), and because a large tenant's normal traffic can look identical in absolute terms to a small tenant's abuse — the key alone can't distinguish legitimate scale from abuse (that's Part 9).

None of these four is "the answer" — production systems layer them, because each closes a gap the others leave open. A login endpoint gets per-IP limiting (no user yet); once authenticated, the same request also gets checked per-user; if it flows through an API integration, also per-API-key; if the system is multi-tenant, also per-tenant, so one customer's spike can't starve another even if every individual user and key within it behaves reasonably. These aren't redundant — they're independent controls against independent threats, evaluated in the same request path.

### Worked example

A B2B customer complains their whole 300-person team gets rate-limited together even though only a handful of employees are heavy users. What key is likely in play, and what fixes it? This is the opposite of the classic per-user failure — it describes a per-tenant limit with too low a ceiling for a large customer. The fix is either a per-tenant limit sized to the customer's seat count/plan tier, or dropping to per-user keying so individual heavy users get isolated instead of the whole tenant absorbing one person's load.

### Self-quiz

1. Why can't a login endpoint be protected primarily with a per-user rate limit?
2. What makes an API key a stronger identity than an IP address, and what specific failure weakens that strength?
3. Why would a system deliberately apply two different keys to the same request instead of picking one "best" key?

<details><summary>Answers</summary>

1. There's no authenticated user identity yet at the point a login request arrives — "per-user" requires a user to already be known, which is exactly what login is trying to establish. Pre-auth traffic needs a key available before authentication, typically per-IP.
2. An API key is an explicitly issued credential with an owner, much harder to obtain a fresh copy of than an incidental network artifact like an IP. That strength weakens the moment the key leaks — checked into a public repo, embedded in a distributable client — at which point anyone with the string inherits the "one identity" the limiter trusted.
3. Because a single request can carry multiple independent identities that fail differently — a spoofable IP alongside a verified API key and a verified tenant. Layering keys means each control catches what the others miss, without any one having to do all the work alone.

</details>

---

## Part 5 — Where to Enforce: Edge, Gateway, App
**Handle:** Cheap junk dies at the edge, business rules live at the app — limit in layers, not behind one wall.

### The mechanism

Imagine a nightclub handling a flood of arrivals. You don't handle that flood at the bar — you handle it at the front door, where a bouncer can turn people away before they touch the coat check, the seating host, or the bartender. Each layer inside the club does more refined, more expensive work, but only for people who already deserve to be there. Rate limiting works the same way: a rejected request still costs something — CPU, a network round trip, a log line. "Where do I enforce?" is really "how cheaply can I reject this, and how much do I need to know about the requester to reject it correctly?" The earlier you reject, the cheaper it is — but earlier layers know the least about who's asking.

A request typically passes through three layers before reaching business logic. **The edge/CDN** — the outermost, often geographically distributed layer that terminates the connection closest to the client. Here you typically know only IP, maybe a TLS fingerprint, maybe coarse geography — not who the user is, since auth hasn't happened. Edge limiting is necessarily blunt: "this IP is sending 500 req/sec, that's not a human, block it." Built for volumetric abuse — scrapers, botnets, L7 DDoS — not for "this customer's plan allows 1,000 requests a day." It's also often shared infrastructure, so it's approximate by nature; its job is triage, not precision.

**The API gateway** sits closer to home — usually post-authentication, so you can key on identity: per-user, per-API-key, per-tenant. This is the natural home for quota enforcement, because the gateway is a single chokepoint every request for your API passes through, giving you one consistent view of usage. More expensive than the edge (real auth and lookup work) but far cheaper than letting the request reach application code and touch a database connection pool.

**The application** is the most expensive, most informed layer. Only here do you know business-specific facts: this endpoint costs 50x a simple GET; this action is capped at 3/day regardless of general quota; this request, even with quota remaining, would push a shared resource over capacity right now. Application-level limiting enforces rules impossible to express generically, and it's your last line of defense if the edge and gateway have holes.

The idea tying this together: route-and-reject cheaply first, refine expensively only for what survives. You don't want every layer redundantly enforcing the same thing — you want each layer catching a different *class* of problem, sized to what it can see and afford. It's fine — good, even — for the gateway to also apply a coarse per-IP ceiling as a deliberate backstop even though the edge already filters volumetrically, in case the edge is bypassed. It's not fine to reimplement the identical quota check in five different services.

### Worked example

Why can't a per-tenant quota check live at the edge? The edge generally has no notion of tenant — it doesn't see authenticated identity, only network-level signals like IP. A limit meant to be "per tenant" enforced via IP as a proxy misbehaves both ways: multiple tenants behind a shared corporate NAT get lumped together, while a single tenant using multiple IPs evades the intended limit entirely. The check belongs at the gateway or app, where tenant identity actually exists.

### Self-quiz

1. Why is edge-layer limiting typically keyed on IP rather than user or tenant?
2. Give an example of a rule that can only correctly live at the application layer, and explain why the gateway can't enforce it.
3. Why is it reasonable for the gateway to enforce a coarse per-IP cap even though the edge already does volumetric filtering?

<details><summary>Answers</summary>

1. Because the edge terminates the connection before, or without cheaply doing, authentication — it usually has no validated user or tenant identity, only network-level signals. It's built for triage against high-volume, low-context abuse.
2. "Max 3 password-reset attempts per account per hour," independent of the caller's general API quota. The gateway typically enforces a generic per-plan allowance and doesn't know this specific action carries its own narrower business rule distinct from general usage.
3. Because it's a deliberate backstop, not accidental duplication — if the edge is bypassed, misconfigured, or (with a third-party CDN) simply lacks precise enough controls, the gateway's coarse check catches what leaked through, still far cheaper than letting a flood reach the database.

</details>

---

## Part 6 — 429, Retry-After, and Rate-Limit Headers
**Handle:** 429 says stop, Retry-After says when, RateLimit headers say how much is left — a good limiter talks back.

### The mechanism

Imagine a bouncer who only ever says "no" — no explanation, no "try again in ten minutes." Every rejected guest either storms off or walks straight back and asks again immediately, adding load right where you're trying to shed it. Now imagine a bouncer who says: "We're full, come back in ten minutes — tonight's cap is 200, we're at 200." That sentence changes everything: the guest knows it isn't personal, knows exactly when to retry, and doesn't hammer the door. A well-designed rejection is a wall with a sign on it.

HTTP already has the status code: **429 Too Many Requests** (RFC 6585). It's in the 4xx family — the client needs to change behavior — but unlike a 400 (malformed) or 404 (wrong URL), 429 says nothing is wrong with the request itself; it would have succeeded at a different time. That distinction matters enormously to how a client should react: retrying a 400 forever is pointless, but retrying a 429 later is exactly correct.

A bare 429 satisfies the protocol but is the silent bouncer. Two header families fix that. **`Retry-After`** — older, simpler, inherited from 503 — tells the client a number of seconds to wait or an absolute date. It answers exactly one question: when can I come back? Nothing about why or how much room there is. **The `RateLimit-*` family** (`RateLimit-Limit`, `-Remaining`, `-Reset`, plus legacy `X-RateLimit-*` variants) is richer: what's my ceiling, how much do I have left right now, when does the window reset? Critically, these belong on *every* response, not just 429s — a well-behaved client watches `RateLimit-Remaining` tick down on successful 200s and slows itself proactively, before it ever gets rejected. That's the real prize: a 429 is damage control; headers on 200s are prevention.

`Retry-After` is a promise, not a guarantee — the server's best estimate of when the window resets, computed from whatever algorithm is enforcing the limit. Fixed window: trivial, seconds until the boundary. Token bucket: seconds until at least one token refills. Leaky bucket: queue-drain time. It has to be actually computed, not hardcoded, or clients calibrate to a number that's wrong and either hammer too early or wait needlessly long.

One more distinction worth holding onto: quota-exhaustion errors ("you've used your monthly allotment," Part 7 territory) are a business-rules rejection, not a traffic-shaping one, even though they sometimes share the 429 status. Don't attach `Retry-After: 2592000` (30 days) to a quota message and call it the same pattern as a traffic-shaping 429 — say so explicitly in the body instead.

### Worked example

Under a token-bucket limiter with limit 100/60s, this key has 0 tokens remaining, refilling 1 token every 0.6s, next token in 12 seconds:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 12
RateLimit-Limit: 100
RateLimit-Remaining: 0
RateLimit-Reset: 12

{ "error": "rate_limited", "message": "Retry after 12 seconds.", "retry_after_seconds": 12 }
```

And a successful request leaving 17 of 100 tokens, full reset 34 seconds away:

```
HTTP/1.1 200 OK
RateLimit-Limit: 100
RateLimit-Remaining: 17
RateLimit-Reset: 34
```

Notice `Retry-After` is absent on the 200 — meaningful only on rejection. `RateLimit-Reset` appears on both, since it's informational at all times.

### Self-quiz

1. Why is 429 the correct status code instead of 503, even though both mean "you didn't get what you asked for right now"?
2. Why should `RateLimit-*` headers appear on successful (200) responses, not just on 429s?
3. Why should a client add jitter on top of the `Retry-After` value instead of retrying at exactly that many seconds?

<details><summary>Answers</summary>

1. 503 signals the server itself is unhealthy, which can trigger failovers or paging — none of which fix a per-key rate limit. 429 correctly scopes the problem to this caller's request rate, leaving server health untouched.
2. Because headers on a 429 are purely reactive — the client only learns it's near the edge after being rejected. Headers on 200s let it watch `Remaining` trend downward and slow itself proactively.
3. Without jitter, every client throttled at the same moment computes the same wait and retries at the same instant, recreating a load spike right at the reset boundary — a self-inflicted thundering herd. Jitter spreads retries out.

</details>

---

## Part 7 — Quotas as Plan Entitlements
**Handle:** A rate limit protects the second; a quota sells the month — quotas are the price tag written in code.

### The mechanism

Everything in Parts 2-6 was defense: is this caller going too fast, right now? That's a rate limit, living on the timescale of seconds. Quotas ask a completely different question: has this account used up what it's paid for, this month? That's a business question wearing an engineering costume. A well-behaved customer hitting their monthly quota is, by definition, not attacking you — they're using the product. The quota exists because your pricing page drew a line, and someone has to enforce it.

This distinction changes who owns the number. A rate limit's value (100 req/sec) is set by an engineer looking at what the database can survive. A quota's value (10,000 calls/month on Starter) is set by whoever wrote the pricing page. Conflate the two — let your rate limiter secretly also be your billing enforcement — and you get paged at 2am because Sales changed a customer's plan and nobody told the code.

Both are "count events against a key, reject over a threshold," which is why it's tempting to build one mechanism. But look at what varies: window (seconds-to-minutes vs. a billing period), who sets the number (engineering capacity vs. product/pricing), consequence (429-retry-shortly vs. upgrade-prompt-or-overage-bill), and typical failure cost (a dropped, retried request vs. a support ticket or lost trust). They're orthogonal checks — a request can pass its rate limit and still fail its quota, or vice versa in some designs.

Metering is the part that has to be right. A rate limiter can be approximate — off by a few requests during a burst, nobody notices. A quota usually can't be, because it's the input to a bill. Undercounting gives away free usage and erodes margin; overcounting cuts off a paying customer early and generates a support ticket or churn over an error that was entirely yours. Real design questions follow: what counts as a billable unit (does a 429'd or 500'd request consume quota? — usually not, you don't charge someone for a request you refused to serve or broke yourself); when is usage recorded (request-in vs. after a successful response); and how do you reconcile a fast, slightly-approximate live counter (for the "you have 340 calls left" UI number) against a slower, exact batch reconciliation (for the actual invoice, which can't be wrong at all)?

Over-quota is a business decision, not a status code. When a rate limit trips, the answer is uniform: 429, wait, retry. When a quota trips, "reject everything" is one option among several, often the wrong one: **hard cutoff** (simple, predictable, but can turn a good customer's viral month into a churn event); **soft cap/throttle** (requests still succeed but degrade, keeping the product running while making overage uncomfortable enough to prompt an upgrade); **overage billing** (requests succeed and get billed per-unit — friendliest and most lucrative, but requires metering accurate enough to bill on); **grace buffer** (a small overage, 5-10%, silently absorbed to avoid punishing one noisy day). None is "more correct" — they're different bets about the relationship you want with an over-quota customer, and the mistake is picking one globally in code instead of per plan tier, configurable by whoever owns pricing.

### Worked example

A request passes its rate-limit check but fails its quota check. What outcome, and how does the communication differ from a rate-limit rejection? Still a rejection — commonly still a 4xx, though not necessarily 429 semantics; some APIs use a distinct code or a body-level error. But the reason is "quota exceeded for this billing period," not "slow down," and the remedy is different: upgrade the plan or wait for the period to reset, not retry in a few seconds.

### Self-quiz

1. Why shouldn't a 429-rejected request usually count against quota, even though it did technically hit your server?
2. Name two reasons a quota counter needs to be more precise than a rate-limit counter typically does.
3. Give one product reason a company might choose overage billing over a hard cutoff, and one reason a different company might choose the opposite.

<details><summary>Answers</summary>

1. The customer didn't get a successful response — charging for a request you refused to serve bills them for your enforcement, not their usage, which is unfair and generates disputes.
2. It feeds a bill or contractual allowance, so being wrong has direct financial/trust consequences unlike a briefly-imprecise rate limit; and it has to survive restarts and reconcile against a durable, auditable record over a much longer window (a month) rather than staying roughly consistent across servers for a few seconds.
3. Overage billing fits a usage-based infrastructure product where unpredictable scaling is expected and capturing that revenue matters. A hard cutoff fits a seat-based SaaS tool where API access is a bundled convenience, not the core sale — the company would rather upsell a plan than manage variable billing for a non-core feature.

</details>

---

## Part 8 — Distributed Rate Limiting
**Handle:** Ten servers, one truth — either share a counter (accurate, slower) or approximate locally (fast, leaky).

### The mechanism

Picture a nightclub with one bouncer and one clipboard — a tally mark per entrant, turned away at capacity. Simple: one bouncer, one clipboard, one truth. Now the club becomes a chain: five identical clubs across the city, sharing a "200 max" policy, but each with its own bouncer and clipboard. A customer turned away at Club A just walks to Club B, where the tally reads zero. The chain's real headcount could be 1,000 while every individual clipboard insists it's under quota. This is exactly what happens scaling a rate limiter horizontally without changing its counting strategy: an in-memory counter is a clipboard at one doorway, and N instances behind a load balancer are N clipboards enforcing what was supposed to be one rule.

Every algorithm from Part 3 needs mutable state — a counter, a bucket level, a timestamp log. In a single process, that's a variable, always consistent because there's only one copy. Horizontal scaling breaks that assumption: if each instance keeps its own in-memory counter, a key's true count is the *sum* across however many instances happened to receive traffic for it, but no single instance knows that sum. The failure mode is quota inflation scaling with fleet size — a client capped at 100 req/min against a naive 4-instance in-memory limiter can get roughly 400/min through, just by landing on all four instances, which a random or round-robin load balancer will happily do.

Two broad fixes trade accuracy for latency in opposite directions. **A shared counter** moves state out of process memory into something every instance reads and writes — almost always Redis, chosen for speed and atomic increment/expire primitives. Every instance makes a network call on every request to check-and-increment. This restores correctness (modulo race conditions) at the cost of a round trip on the hot path of every request, and it makes Redis a shared dependency — if it's slow or unreachable, every check everywhere is slow or unreachable. **Node-local approximation** keeps counting locally for speed but stops treating each instance's count as final: *static allocation* gives each of N instances 1/N of the global limit up front — no network calls, but rigid, since skewed traffic (sticky sessions, geographic routing) leaves one instance rejecting while others sit under quota; *periodic sync/gossip* has each instance push its local count to a shared store or peers every 1-3 seconds and adjust — smooths skew better but reintroduces a staleness window during which a burst can slip through before the fleet-wide numbers catch up.

There's a second problem hiding inside the shared-counter fix: even one Redis instance isn't automatically safe under concurrency. If two requests for the same key arrive nearly simultaneously and each does read-check-write as three separate steps, both can read the same pre-increment value, both conclude they're under limit, and both proceed — a classic **check-then-act** race condition. The fix is making read-check-write a single atomic operation: Redis's `INCR` (atomic increment, returns the new value in one round trip) combined with `EXPIRE`, or a Lua script for anything more elaborate than a single counter. Atomicity is what makes a shared counter actually shared, not just "a counter many people are racing to update."

The right choice depends on what the limit is *for*: an abuse-protection limit (login attempts) wants exactness and fast reaction — a shared counter, or a very short sync interval, is worth the cost. A limit keeping a monthly quota roughly honest can tolerate a much looser, cheaper node-local approximation, because being off by a few percent over a month matters far less than being off by 4x over one abusive minute.

### Worked example

Deciding between a shared counter and node-local periodic sync for two limits: (a) failed login attempts per account, (b) monthly API call quota per customer. (a) is an abuse-protection limit where overshoot is costly (brute-force risk) with low tolerance for staleness — a shared counter fits. (b) can tolerate an eventually-consistent view since being briefly off by a small percentage over a month is low-stakes — node-local periodic sync, or even coarser reconciliation, is an acceptable, cheaper fit.

### Self-quiz

1. Why does a rate limiter that works correctly on one server systematically under-enforce once you add more servers behind a load balancer, with no code changes to the limiting logic?
2. What specifically makes a shared Redis counter safe from race conditions, and what mistake would silently remove that safety?
3. What does it mean for a rate limiter to "fail open" versus "fail closed," and why might the choice differ by endpoint?

<details><summary>Answers</summary>

1. Each server keeps its own independent local count; the true global count is the sum across instances, but no single instance can see that sum — each rejects only once its own slice hits the limit, letting aggregate traffic exceed the intended global limit by roughly a factor of the instance count.
2. Atomicity — `INCR` or a Lua script performs read-and-update as one indivisible step, so no other request can read a stale pre-update value in between. A naive separate GET followed by a separate SET/increment in application code reopens the race window.
3. Fail open lets requests through unchecked if the shared store becomes unreachable — safer when the limiter's own outage would otherwise take down a whole product. Fail closed blocks requests instead — safer when the limit protects against something actively dangerous, like brute-force login, where briefly over-blocking beats briefly under-protecting. The right choice is per-endpoint, based on which failure mode is worse for that traffic.

</details>

---

## Part 9 — Fairness, Bursts, and Abuse
**Handle:** A global limit punishes your best customer for a stranger's flood — isolate tenants, and tell a burst from an attack.

### The mechanism

Picture an apartment building with one shared water tank. If one unit runs every faucet at once, the fair outcome is that unit's own water pressure drops — not the whole building's. If the plumbing routes all pressure through a single shared pipe with no per-unit valve, one bad tenant flooding a bathroom means everyone else's shower goes cold too. That's the difference between a rate limiter that merely counts requests and one that isolates tenants.

**The noisy-neighbor problem:** a per-key limit stops one tenant from exceeding *their own* budget — it does nothing to stop that tenant from exhausting a *shared* resource other tenants also depend on, if the enforcement point and the resource aren't the same thing. Imagine a shared database connection pool sized for 100 concurrent connections. Tenant A is rate-limited to 1,000 requests/minute — perfectly reasonable. But if A's 1,000 requests/minute are all slow, connection-holding queries, they can occupy most of that pool. Tenant B, well under their own limit, now waits behind A's queries for a resource neither was ever told was shared. The per-tenant rate limit was respected; the system was not fair. Fairness is a design property of the whole system, not a side effect of having rate limits — it needs isolation at the resource layer, not just counting.

Isolation strategies vary by what's shared: **per-tenant queues or worker pools** (partition capacity so a flood in tenant A's queue only backs up A's requests); **weighted fair queuing** (when full partitioning isn't affordable, interleave service across tenants proportionally instead of first-come-first-served, which rewards whoever floods fastest, not whoever pays most); **priority tiers tied to plan, not request order**; **circuit breakers scoped by tenant** where possible, so a breaker trips A's traffic first, not everyone's. The common thread: the isolation boundary should match the billing boundary.

**Graceful degradation** handles the case where the whole system, not just one tenant, is near capacity. The alternative to "serve everyone fully or reject everyone with a 500" is shedding load in a controlled, prioritized way: shed low-priority work first (background jobs, analytics writes); serve stale or cached data instead of a hard failure; reduce feature richness (turn off expensive personalization, serve a simpler default) instead of cutting access outright; load-shed at the edge before the failure cascades inward. Rate limiting says "you, specifically, have used your budget — no." Graceful degradation says "the system as a whole is stressed — here's a reduced but real response for everyone."

**Telling abuse from a legitimate burst** is the hardest judgment call in this course, because an enthusiastic real customer and a low-effort attacker can look identical at the level of "requests per second." A product launch, a customer's batch reprocessing job, or a mobile app polling right after a push notification can all trip the same thresholds as a scraper or credential-stuffing script. Rate limiting alone answers "how much," not "why" — you need signals alongside the raw count: request diversity (varied endpoints vs. single endpoint hammered), identity (authenticated with history vs. anonymous/disposable), timing shape (sudden-but-tapering, matching a real event, vs. sustained flat flood or metronomic bot-like timing), error rate (normal usage vs. auth failures and scanning-like 404s), advance communication ("we're doing a bulk import Tuesday" vs. no warning), and cost profile (matches the plan they pay for vs. wildly exceeds it). The practical answer is layered, not binary: let generous burst allowance (token bucket) absorb most legitimate spikes automatically; when a burst exceeds even that, degrade before you block — slow the tenant down and see how they respond, since a legitimate client backs off and an abusive script usually doesn't; escalate to a human/support decision for ambiguous known accounts; reserve hard, no-recourse blocking for signals hard to fake by accident, like repeated auth failures or known-bad IP reputation.

The asymmetry worth internalizing: falsely blocking a real customer's burst costs a relationship and revenue; falsely allowing a real attacker's burst costs some resource for a short window your other defenses can still contain. When genuinely uncertain, biasing slightly toward degrade-not-block is usually the safer commercial default — but that's a deliberate business call, not something to leave implicit in whatever the algorithm happens to do.

### Worked example

A tenant is well within their per-tenant rate limit, but other tenants experience slow responses whenever that tenant is active. What's the likely cause and fix? The tenant is respecting their own limit but is a noisy neighbor consuming a shared resource — a connection pool, cache, or downstream dependency — that other tenants also depend on. The fix is isolation: partition or fair-queue that shared resource so no single tenant's *allowed* traffic can starve others, independent of the rate limit itself.

### Self-quiz

1. Why is first-come-first-served queuing not actually "fair" in a multi-tier paid product?
2. Name three signals, besides raw request rate, you'd use to tell a legitimate traffic burst from abuse.
3. Why should hard, no-recourse blocking be reserved for a narrower set of signals than "soft" degradation?

<details><summary>Answers</summary>

1. FCFS rewards whoever sends requests fastest or first, regardless of plan tier — a free-tier flood can crowd out a paying enterprise customer's request simply by arriving sooner. Fair-in-a-business-sense means service order should reflect what customers actually pay for.
2. Any three of: request diversity across endpoints, authenticated identity/account history, timing shape (tapering vs. sustained flat/metronomic), error rate (especially auth failures or scanning-like patterns), advance customer communication, or whether volume matches the account's plan/history.
3. Soft degradation is reversible and low-cost if the assessment turns out wrong — a legitimate customer just sees some latency. Hard blocking has real cost if wrong — a real customer locked out — so it should be reserved for signals hard to produce by accident, not "this account used more than usual," which real bursts trigger too.

</details>

---

## Part 10 — Architecting the Whole Strategy
**Handle:** Stop tuning one number — design the policy, keys, layers, and observability as a system the org can't ship around.

### The mechanism

Every part before this handed you one good tool: an algorithm, a key, a layer, a header contract, a quota model, a distributed counter, a fairness rule. Each was correct in isolation. The failure mode at this level isn't picking a bad tool — it's picking nine good tools that don't agree with each other.

Picture the state six months after a team ships rate limiting "successfully." The edge CDN blocks by IP using a fixed window because that's the vendor default. The gateway enforces per-API-key limits with a token bucket because an engineer read about token buckets last spring. The billing service tracks monthly quota separately in Postgres, updated by a nightly job. The checkout service has its own hand-rolled per-user limiter because someone got paged once. None of these five systems know about each other. An Enterprise customer gets blocked at the edge before their generous quota ever gets consulted. Support has no single place to look up "why was this request rejected." A new engineer adding an endpoint has no idea which of five patterns to copy, so they invent a sixth. That's not a rate limiting system — that's five rate limiting systems in a trenchcoat.

Architecting the whole strategy means converting everything from Parts 2-9 into a **declared policy** instead of independent choices made by whoever touched the code last — answering seven questions *together*, for every route or route class, written somewhere that isn't a source file buried in a service nobody else owns:

1. **Algorithm** — token bucket, leaky bucket, sliding window, or fixed window, chosen per traffic shape (Part 3).
2. **Key** — IP, user, API key, tenant, or a composite (Part 4).
3. **Layer** — edge, gateway, or app, and whether enforced redundantly at more than one (Part 5).
4. **Protocol** — status code, `Retry-After`, `RateLimit-*` headers (Part 6).
5. **Quota** — the plan-tier entitlement this route counts against, if any (Part 7).
6. **Distribution** — shared (Redis) or node-local, and what accuracy the route can tolerate (Part 8).
7. **Fairness** — how one tenant's flood is isolated from another's, and what "abuse" vs. "legitimate burst" means for this route (Part 9).

These seven answers are not independent variables — they constrain each other. Pick per-tenant isolation (fairness) and you've already half-answered the key question. Pick edge enforcement for cheap abuse (layer) and you've constrained yourself to identity signals available pre-auth — usually IP, not user. If a route sells quota by the month, the algorithm question basically resolves itself — you don't token-bucket a monthly allowance, you meter it. Treating the seven questions as one design table, not seven separate tickets, is what prevents the five-systems-in-a-trenchcoat outcome. In practice, design them in a specific order because each constrains the next: **fairness first** (does this route class need per-tenant isolation?), then **key** (informed by fairness — if tenants must be isolated, the key includes tenant ID), then **layer** (informed by key — if the key needs authentication, it can't be purely edge-enforced), then **algorithm** (informed by traffic shape), then **distribution** (informed by layer and accuracy needs), then **quota** (if applicable), then **protocol** last, because it's the same regardless of the other six.

The second insight: this table has to be **policy-as-config**, not policy-as-tribal-knowledge. The mapping from route (or route class) to {algorithm, key, layer, headers, quota, fairness} is expressed as data living in one reviewable place — a YAML file, a database table, a config service, the format matters less than the property: a new route is *configured*, not *coded*, and a change to limiter behavior is a diff to one place, reviewable by someone who isn't a rate-limiting specialist. This matters because the people making these decisions often aren't specialists: a PM decides Free gets 100 requests/day, a support engineer explains a 429 to an angry customer, a backend engineer adds `/webhooks/retry` at 11pm before a deadline. None of them should need to read five services' source code to find the answer.

The third insight, the one people skip: **observability is not a nice-to-have bolted on after the policy works — it's the thing that tells you whether the policy is still correct.** A rate limit is a bet about traffic shape and business intent made at design time. Traffic drifts. A quota that made sense at 200 Pro customers making dashboard requests stops making sense when 5 of them start hitting it with an integration. Without per-route, per-key visibility into 429 rates, near-limit rates, and quota burn, you find out the bet was wrong from a support ticket or a churned customer — not a dashboard. The config *is* the policy; observability is how you learn the policy is lying to you.

### Worked example

A team has edge, gateway, and app each independently enforcing a rate limit on the same route, with three different `Retry-After` calculations. Is this defense in depth or a symptom of a problem? It's a symptom of a problem, not defense in depth. Legitimate defense in depth means each layer has a distinct, deliberate role — edge blocks cheap IP floods, app enforces the precise per-user business limit. Three layers independently computing different `Retry-After` values for the same route means none of them are reading from a shared policy — the client gets contradictory signals, and there's no single source of truth for the actual limit.

### Self-quiz

1. Why does designing fairness first, rather than key or algorithm first, reduce the chance of accidentally punishing a large tenant for a stranger's traffic?
2. What's the difference between a quota and a rate limit, and why can a request be rejected by one while comfortably within the other?
3. A PM changes a plan tier's monthly quota via a direct database edit instead of a config PR. What two things does policy-as-config gain that this bypasses?

<details><summary>Answers</summary>

1. Fairness is fundamentally about whose traffic can affect whose experience — a business decision about isolation. Pick the key first without deciding fairness and you might end up with a key that accidentally pools multiple tenants behind one NAT'd IP, or fails to isolate a noisy tenant at all. Deciding fairness first forces the key to include tenant identity, the actual mechanism of isolation.
2. A rate limit constrains the *rate* over a short window (protects the system, shapes real-time behavior); a quota constrains the *total volume* over a longer period like a month (sells and meters an entitlement). A request can be rejected by the rate limit while nowhere near monthly quota, or pass the rate limit comfortably while having exhausted quota and getting rejected on quota grounds instead.
3. Review (a second set of eyes catches mistakes, like a quota inverted relative to the tier above it) and traceability (a diff to a shared, versioned config is auditable — who changed it, when, why — whereas a direct database edit leaves no reviewable trail).

</details>

---

## Closing the loop

Ten rungs, one throughline: a rate limiter is never just an algorithm. It's a decision about *why* you're saying no (Part 1), *how* you count time (Parts 2-3), *who* you're counting (Part 4), *where* the rejection happens (Part 5), *how it talks back* to the client (Part 6), whether it's protecting a second or selling a month (Part 7), whether the count is even true across a fleet (Part 8), whether it's fair to the customers who did nothing wrong (Part 9), and whether all of the above adds up to one policy a non-specialist can read — or five systems in a trenchcoat (Part 10). Every algorithm in this course is "correct." The skill this course actually teaches is knowing which correct answer your specific resource, your specific customer, and your specific business actually needs.
