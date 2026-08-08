Rate Limiting And Quotas. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/high-level-lesson.md)
5. [Why Rate Limit](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/lessons/L01-why-rate-limit.md)
6. [Fixed Window Counter](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/lessons/L02-fixed-window-counter.md)
7. [Algorithm Family](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/lessons/L03-algorithm-family.md)
8. [Choosing The Key](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/lessons/L04-choosing-the-key.md)
9. [Where To Enforce](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/lessons/L05-where-to-enforce.md)
10. [The 429 Protocol](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/lessons/L06-the-429-protocol.md)
11. [Quotas As Entitlements](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/lessons/L07-quotas-as-entitlements.md)
12. [Distributed Rate Limiting](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/lessons/L08-distributed-rate-limiting.md)
13. [Fairness And Abuse](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/lessons/L09-fairness-and-abuse.md)
14. [Architecting The Strategy](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/lessons/L10-architecting-the-strategy.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/rate-limiting-and-quotas/dictionary.md)


Part 1. Index.

Rate Limiting & Quotas.
Protecting a system AND shaping a product.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Rate Limiting & Quotas, Rate Yourself 1 10.

Find the highest level where every descriptor is honestly true of you. That is your rung. The descriptors are behavioral: "you can do X without looking it up," not "you have heard of X." Don't grade on vibes, grade on what you could ship or defend in a design review today.

Level 1, Why limit at all.
You can explain, in one sentence, why an unlimited API eventually falls over.
You understand that a rate limit protects the system AND shapes the product, not just one of the two.
You know that "too many requests" is a normal, expected condition, not a bug or an outage.

Level 2, The first counter.
You can describe the fixed window counter: count requests per user per window, reject over N.
You can name its famous flaw, two bursts hugging the window boundary can deliver 2N in an instant.
You can implement a naive limiter in memory without copying an example.

Level 3, The algorithm family.
You can explain token bucket, leaky bucket, and sliding window qualitatively, without pseudo code.
You can say which one allows a controlled burst and which one smooths to a steady drip, and why.
Given "we want bursts allowed but a hard average," you can pick the right algorithm and justify it.

Level 4, Choosing the key.
You can list the common limit keys, per IP, per user, per API key, per tenant, and what each fails at.
You know why per IP alone punishes NAT'd offices and shared mobile carriers.
You can choose a key deliberately for a given threat, and explain what a determined attacker does to dodge it.

Level 5, Where to enforce.
You can place enforcement at the edge/CDN, the gateway, and the application, and say what each layer is good at.
You understand why cheap, obvious abuse should die as far from your database as possible.
You can explain why one wall is fragile and layered limits are not redundant waste.

Level 6, Speaking the protocol.
You can produce a correct 429 response with Retry After and RateLimit headers without looking up the spec.
You know the difference between Retry After (when to come back) and RateLimit Remaining (how much is left now).
You can explain why a good limiter is a conversation with the client, not a silent slammed door.

Level 7, Quotas as product.
You can articulate the difference between a rate limit (protect the second) and a quota (sell the month).
You can map plan tiers to entitlements and explain how the limiter reads a customer's plan.
You understand how quotas connect to metering and usage based billing, and where over quota behavior is a business decision, not an engineering default.

Level 8, Distributed enforcement.
You can explain why an in memory counter breaks the moment you run more than one server.
You can describe a shared counter approach (e.g. Redis atomic increment) and its latency/accuracy cost.
You can articulate the tradeoff between an accurate shared counter and a fast node local approximation, and pick one for a stated requirement.

Level 9, Fairness, bursts, and abuse.
You can explain how a naive global limit punishes your biggest customer for a stranger's flood, and how tenant isolation fixes it.
You can distinguish a legitimate burst from abuse using signals, not a single hard number.
You can design graceful degradation, priority shedding, soft limits, a penalty box, instead of a binary allow/deny.

Level 10, Architecting the strategy.
You can design a whole rate limiting strategy, algorithm, keys, layers, headers, quotas, fairness, observability, as one coherent system.
You can defend the tradeoffs to both an SRE worried about the database and a PM worried about churn, in the same meeting.
You treat limits as policy as config with dashboards, dry run/shadow mode, and an exception path, a paved road the org can't ship around, not one engineer's clever function.


Part 3. Concepts.

Rate Limiting & Quotas, The Route Up.

Ten rungs from "why would anyone cap requests" to "I own the org's rate limiting strategy." Each rung assumes only the ones below it. The Handle is the one line mental model to carry up the ladder.

Rung 1, The Why.

Covers: the dual purpose of limits, protecting a system from overload AND shaping a product; why unbounded access self destructs; framing "too many requests" as a normal condition, not a failure.
Handle: A limiter is a bouncer and a menu, it keeps the club from burning down, and it tells you what your ticket buys.
Lesson becomes./lessons/L01 why rate limit.md

Rung 2, First Counter.

Covers: the fixed window counter, the simplest possible limiter; counting per key per window; the boundary burst flaw where two windows leak 2N through the seam.
Handle: Count hits in a clock aligned bucket, dead simple, until two bursts kiss across the boundary and double your limit.
Lesson becomes./lessons/L02 fixed window counter.md

Rung 3, The Algorithm Family.

Covers: token bucket, leaky bucket, and sliding window (log and counter) qualitatively; burst tolerance vs steady smoothing; refill rate and bucket capacity as the two knobs that shape behavior.
Handle: Token bucket saves up for a burst, leaky bucket drips at a fixed rate, sliding window remembers the recent past.
Lesson becomes./lessons/L03 algorithm family.md

Rung 4, The Key.

Covers: what you count against, per IP, per user, per API key, per tenant; how each key fails (NAT sharing, credential rotation, free account farming); choosing a key for a specific threat.
Handle: A limit is only as good as the thing it counts against, pick IP, user, API key, or tenant on purpose.
Lesson becomes./lessons/L04 choosing the key.md

Rung 5, The Enforcement Point.

Covers: enforcing at the edge/CDN, the API gateway, and the application layer; killing cheap abuse far from the database; why layered limits are defense in depth, not wasteful redundancy.
Handle: Cheap junk dies at the edge, business rules live at the app, limit in layers, not behind one wall.
Lesson becomes./lessons/L05 where to enforce.md

Rung 6, The Protocol.

Covers: the 429 Too Many Requests status; Retry After; the RateLimit Limit / Remaining / Reset headers; client cooperation and backoff; making the limiter a conversation instead of a silent wall.
Handle: 429 says stop, Retry After says when, RateLimit headers say how much is left, a good limiter talks back.
Lesson becomes./lessons/L06 the 429 protocol.md

Rung 7, Quotas as Product.

Covers: quotas as plan entitlements; rate limit (protect the second) vs quota (sell the month); mapping plan tiers to allowances; metering, usage based billing, and over quota as a business decision.
Handle: A rate limit protects the second; a quota sells the month, quotas are the price tag written in code.
Lesson becomes./lessons/L07 quotas as entitlements.md

Rung 8, The Shared Counter.

Covers: why an in memory counter breaks across multiple servers; distributed rate limiting with a shared store (Redis atomic increment); accuracy vs latency; node local approximation and cell based designs.
Handle: Ten servers, one truth, either share a counter (accurate, slower) or approximate locally (fast, leaky).
Lesson becomes./lessons/L08 distributed rate limiting.md

Rung 9, Fairness vs Abuse.

Covers: why a global limit punishes big customers for a stranger's flood; tenant isolation, fair queuing, weighted limits; graceful degradation and priority shedding; telling a legitimate burst from abuse with signals, not one number.
Handle: A global limit punishes your best customer for a stranger's flood, isolate tenants, and tell a burst from an attack.
Lesson becomes./lessons/L09 fairness and abuse.md

Rung 10, The Architect.

Covers: designing the whole strategy, algorithm, keys, layers, headers, quotas, fairness, observability, as one system; defending tradeoffs to SRE and PM at once; policy as config, dry run/shadow mode, dashboards, and an exception path.
Handle: Stop tuning one number, design the policy, keys, layers, and observability as a system the org can't ship around.
Lesson becomes./lessons/L10 architecting the strategy.md


Part 4. High Level Lesson.

Rate Limiting & Quotas, The High Level Lesson.
A standalone mini course covering all ten rungs of the ladder, pull this into any chat and use it for voice Q&A, no other files required.

This is a self contained walkthrough of rate limiting and quotas, end to end: why limits exist at all, the algorithms that enforce them, where and against what to enforce them, how to talk to a rejected client, how limits turn into a pricing lever, how counting survives multiple servers, how to stay fair under pressure, and how to stop treating all of this as nine separate decisions instead of one policy. Ten parts, each buildable on the ones before it. Read straight through for the full course, or jump to a part to refresh one rung.

Part 1, Why Rate Limit at All.

Handle: A limiter is a bouncer and a menu, it keeps the club from burning down, and it tells you what your ticket buys.

The mechanism.

Picture a coffee shop with one espresso machine that pulls one shot every 20 seconds. Ten customers arriving at once doesn't collapse the shop, the line gets longer, and customer eleven hears "give me a minute." Nobody calls that a failure; it's how a shop with finite capacity survives a rush. An API with no rate limiting is a shop with no concept of a line: every customer gets shoved at the machine simultaneously, and if ten thousand show up, a retry bug, a scraping script, a deliberate attack, the machine doesn't serve them slowly. It seizes.

Rate limiting exists because two unrelated problems both show up wearing the same disguise: "a request arrived, decide whether to let it through."

Problem one is protecting the system. Every service has a ceiling, a database connection pool, a CPU budget, a downstream provider's own rate limit. Traffic isn't smooth; it spikes. A cron job fires on a thousand machines at once, a client library retries without backoff, a bug turns one user click into a thousand duplicate calls. Without a limiter, the system's only defense is its actual physical limits, and hitting those means dropped connections, timeouts, and cascading failure for every user, not just the one who caused the spike. A rate limiter is a circuit breaker installed before the fuse blows, run by a rule instead of a physics failure.

Problem two is shaping the product. This has nothing to do with servers falling over. A SaaS company sells Free, Pro, and Enterprise tiers. If Free can call the API as often as Enterprise, nobody has a reason to pay for Enterprise. The limit, or its cousin the quota, is a lever the business pulls to make the pricing page mean something, even for a service that could technically handle unlimited Free tier traffic without breaking a sweat.

Most real systems run both jobs through the same mechanism at once, which is exactly why it's confusing: a single 429 might mean "our database is under load, back off" or "you've used your 1,000 free calls this month, upgrade." The client sees the same status code either way. Distinguishing those two purposes, and being honest about which one a given limit actually serves, is the thread running through this whole course.

There's a third, quieter effect underneath both: rate limiting converts an ambiguous failure into a nameable one. Without it, "too much traffic" manifests as random timeouts, connection resets, corrupted partial writes, or a server that's simply gone, nobody designed those outcomes. With a rate limiter, it manifests as a deliberate, structured response: a 429, ideally with a header telling the client exactly when to try again. Undefined failure becomes defined failure. That's the whole reframe: a 429 is not the same category of problem as a 500. A 500 means something broke. A 429 means the system looked at a request, looked at a rule, and said "not right now", on purpose.

Worked example.

An endpoint is slow and expensive, each call spins up a background job that hits the database hard. You're deciding whether it needs a limit. Walk the diagnostic: name the resource (the job queue and database connections, not raw HTTP throughput). Ask whether this is protection, product, or both (mostly protection, an unlimited Free tier account could still make the queue back up for everyone). Name who could flood it (a legitimate customer's automation script that fires the report on every page load by mistake, or an attacker probing for a slow endpoint to tie up resources with). Decide what "too many" means in plain language ("no more than a few in flight report jobs per account at once"). Decide what the rejected caller experiences (told to slow down and retry shortly, this is a protection concern, not a quota concern). That five sentence answer is the entire "why", the algorithm and the numbers come later.

Self quiz.
Why is a 429 fundamentally different, in what it signals, from a 500?
A rate limiter rejects a growing customer's legitimate traffic because it now exceeds a threshold sized for last year's usage. Whose fault is that, and why can't the limiter alone tell the difference?
Why can't you pick a sensible numeric threshold before naming the specific resource being protected?

Answers
A 500 means something broke unexpectedly, an undefined failure. A 429 means the system evaluated a rule and deliberately declined the request, a defined, intended outcome the system was built to produce.
Nobody's "fault" in the sense of a bug, the limiter measures volume, not intent, so a growing legitimate customer and an attacker with the same volume look identical to it. The limiter has no way to see the difference; that gap is exactly what fairness and abuse detection tooling (Part 9) exists to close.
Because the threshold only makes sense relative to what breaks first, a connection pool, a downstream API's own limit, a CPU budget. A round number picked without that context can't be defended or tuned later.

Part 2, The Fixed Window Counter.

Handle: Count hits in a clock aligned bucket, dead simple, until two bursts kiss across the boundary and double your limit.

The mechanism.

Imagine a bouncer with a clicker and a rule: "100 people per hour." At the top of every hour, the bouncer resets the clicker to zero. People walking in click it up; once it hits 100, the door closes until the next hour. That's the entire idea of a fixed window counter, no per request timers, no sliding math, just a count and a clock.

The state needed is exactly three things per key: a count, a window boundary (usually derived from wall clock time, like ), and a limit. On each request: compute which window bucket "now" falls into; if it's a new bucket, reset the count to zero; if the count is under the limit, increment and allow; otherwise reject. The window is clock aligned, every window starts at a round instant like seconds of the minute, the same for every key, which is exactly what makes it cheap: the bucket ID is pure math on now, with no need to remember when a given key's window personally started.

That cheapness is also the source of the flaw. Say the limit is 100 requests/minute. At, a client sends 100 requests, all allowed, the window closes at exactly 100. At the window rolls over and the counter resets to zero. At, the same client sends another 100 requests, all allowed, fresh window. Net result: 200 requests in about 1.5 seconds, against a limit meant to mean "no more than 100 in any 60 second span." The client didn't cheat, the window's amnesia at the reset instant let two full allowances stack. This is shorthanded as leaking up to 2N across the seam: a limit of N per window can, worst case, let 2N through in a span centered on the boundary. It isn't a rare edge case, cron jobs, scheduled batch syncs, and retry with backoff logic all tend to cluster near round number time boundaries, so this happens by accident too, not just under attack.

Despite the flaw, teams reach for fixed window constantly, and understanding why matters: O(1) storage per key, no per request cleanup (the next request in a new bucket resets things for free), trivial to explain to a support engineer, and, critically, it maps almost one to one onto INCR + EXPIRE in Redis, a single atomic operation. That's why it's the "quick and dirty" first implementation nearly every team ships before investing in something smarter.

Worked example.

A service enforces "1000 requests/hour" with a fixed window. What's the theoretical maximum a client could get through in a 2 second span straddling the hour boundary? Answer: 2000, up to 1000 requests can land in the last instant of one hour window, and up to another 1000 in the first instant of the next, both within the same short real time span. Whether that's acceptable depends entirely on stakes: fine for a coarse edge backstop meant to catch obviously abusive traffic cheaply; not fine for a hard billing entitlement where "2x the paid quota" is a direct revenue leak.

Self quiz.
Why does deriving the bucket ID from rather than "time since this key's first request" matter for both correctness and cost?
What's wrong with the statement "a 100/minute fixed window guarantees no more than 100 requests in any 60 second period"?
Give one scenario where the boundary burst flaw is an acceptable tradeoff, and one where it isn't.

Answers
Wall clock derived buckets mean every request and every key agree on window boundaries without storing any state beyond the count itself, the reset is "free" (just a new bucket ID). Deriving it from first request time requires storing a per key start timestamp and makes the boundary instant unpredictable and client influenced.
It conflates "any 60 second period" with "any single clock aligned 60 second window." The guarantee only holds inside one aligned window, it doesn't hold for a 60 second span that straddles two windows, which is exactly the boundary burst case.
Acceptable: a coarse edge level rule catching obviously abusive traffic, where an occasional 2x burst for a couple seconds isn't a real threat. Not acceptable: a hard billing entitlement, where a client learning to double their allowance via boundary timing is a direct revenue leak.

Part 3, Token, Leaky, and Sliding.

Handle: Token bucket saves up for a burst, leaky bucket drips at a fixed rate, sliding window remembers the recent past.

The mechanism.

Three ways to run a nightclub with 100 person capacity: Token bucket, the bouncer hands out wristbands from a bucket that refills at a steady rate; if nobody's come by in a while, the bucket is full and a big group can walk in all at once, then people wait for the next wristband to drip in. Leaky bucket, people line up and the bouncer lets exactly one person in every few seconds no matter how the line built up; a flash mob outside doesn't matter, the club fills at a fixed, boring rate. Sliding window, no bucket at all; the bouncer just looks at everyone who entered in the last 60 seconds, continuously, and stops admitting once that rolling count hits 100.

All three answer "has this key used up its allowance," but define "right now" differently, that's the whole lesson. All three are correct; picking between them is a tuning decision, not a correctness decision.

Token bucket in detail: a bucket holds tokens capped at some capacity, refilling continuously at a refill rate per second. Every request tries to remove a token; if available, the request proceeds; if empty, reject. Because the bucket fills during idle periods, an idle client walks in with a full bucket and can burst up to capacity instantly before being throttled to the steady rate. It says "I care about your average rate over time, and I'll let you save up."

Leaky bucket in detail, conceptually inverted, and frequently confused with token bucket. Requests are placed into a queue; the bucket drains one request at a fixed rate regardless of arrival speed; a full queue drops or rejects new arrivals. The output rate is always constant; what varies is queue depth. There's no such thing as a burst executing faster than the drain rate, the whole point is smoothing bursts into a trickle, at the cost of added latency for the bursty caller. The critical distinction: token bucket controls admission ("you may enter now," then the request runs immediately with whatever burstiness the caller wants up to capacity); leaky bucket controls rate of execution (it queues and paces, so an accepted request may still sit and wait). Mixing these two up in a design doc is one of the most common rate limiting mistakes.

Sliding window has two flavors. Sliding window log: store a timestamp per request, count how many fall in the last window size seconds, evict old ones, perfectly accurate, memory cost scales with volume. Sliding window counter: keep two fixed window counters (current and previous) and compute a weighted estimate, much cheaper, and the version most real systems actually run because it fixes the fixed window boundary leak from Part 2 with a small, bounded approximation error instead of an unbounded one.

The choice collapses to two yes/no questions: can the protected resource tolerate a burst? (No becomes leaky bucket, enforces a hard ceiling on instantaneous rate.) Do legitimate clients burst on purpose, a mobile app syncing hourly, a webhook retrying in a batch? (Yes becomes token bucket, the most common choice for public APIs because it matches how real clients actually behave.) If neither strong opinion applies and you just want to patch a fixed window boundary bug cheaply, sliding window counter is the pragmatic default.

Token bucket's refill rate and leaky bucket's are the same underlying knob wearing two names, both define the sustained, steady state throughput. The difference is entirely in what happens to a burst faster than that rate: token bucket lets it through immediately up to capacity with no added latency; leaky bucket makes it wait in line.

Worked example.

A mobile app syncs once every few hours, then sends a quick burst of 30 requests on wake up. Which algorithm fits without adding latency? Token bucket, during idle hours the bucket refills to full, so the wake up burst is admitted immediately up to capacity, then the client throttles back to the steady refill rate. Leaky bucket would instead queue the burst and drain it at a fixed pace, adding latency the client doesn't need.

Self quiz.
What does leaky bucket guarantee that token bucket does not?
Why is "sliding window counter" described as an approximation rather than exact, and what does it trade away for its cheapness?
Your team says "we use leaky bucket," but describes "clients get a burst allowance that refills over time and requests execute immediately once admitted." Is that actually leaky bucket?

Answers
A hard, constant ceiling on the rate at which requests actually execute, regardless of arrival burstiness. Token bucket guarantees an average rate over time but allows short term execution spikes up to capacity; leaky bucket flattens execution to a fixed pace no matter what.
It estimates the rolling count as a weighted blend of the previous and current fixed window totals, assuming roughly uniform distribution within the previous window, an assumption that isn't always true, so the estimate can drift slightly. In exchange it avoids storing a per request timestamp log, keeping storage at two counters per key.
No, that's token bucket. The tell is "requests execute immediately once admitted" (no queueing) and "burst allowance that refills" (capacity + refill rate). Leaky bucket would describe requests queueing and draining at a fixed pace with added latency for bursty callers.

Part 4, Choosing What to Count Against.

Handle: A limit is only as good as the thing it counts against, pick IP, user, API key, or tenant on purpose.

The mechanism.

Every limiter answers two questions: "how many, in how long" (the algorithm, Parts 2 3) and "how many of what" (the key, this part). Think of a bouncer told "no more than 3 entries per identity per hour." If the bouncer checks shoe color as identity, one person walks in 40 times by changing shoes, while a family of five in matching sneakers gets turned away as "one person." The counting rule was fine, the identity was garbage. There's no universally correct key; per IP, per user, per API key, and per tenant are four different bets about what "a requester" is, and each fails against a different adversary.

The key determines two things at once: the granularity of fairness (how finely you slice "who gets their own budget") and the cost of evasion (how easy it is for an attacker to get a new key and start over with a fresh budget). A coarse key ("the whole internet is one bucket") is impossible to evade but protects nobody individually; a fine key is trivially evaded but perfectly fair when it works.

Per IP is free, needs no auth, and stops unauthenticated single machine abuse. It fails because NAT and CGNAT put thousands of real users behind one public IP (rate limit the IP, you've rate limited the whole building); residential proxies and botnets rotate IPs cheaply; IPv6 makes "one IP" ambiguous (is it the /64, the /56?); and is attacker controlled unless stripped and re set at a trusted edge. Per IP is a floor, not a strategy.

Per user is keyed on authenticated identity, stronger because it survived a login check. It stops one logged in account hammering the API regardless of IP or device. It fails because it only exists after login (login, signup, and password reset endpoints have no identity yet and need a different key underneath, usually IP), and because account creation, if unprotected, is cheap for an attacker to mint fresh identities with.

Per API key is common in B2B/platform APIs, every integration gets an issued key, counted separately from user or IP. It stops one integration's buggy retry loop, and it lets you tie the limit itself to something you control the issuance of (which sets up quotas, Part 7). It fails because a leaked key (in a public repo, a decompiled mobile binary) turns "one client" into "everyone who found the key," and because one key can front thousands of end users if a downstream SaaS builds on your API with a single backend key, rate limit too tightly and you throttle their whole customer base.

Per tenant is the identity in multi tenant B2B SaaS that actually matters, a customer org with 200 employees across dozens of IPs, sessions, and keys is logically "one customer." It stops what per user and per API key both miss: one customer's aggregate load starving every other customer on shared backend. It fails because tenant resolution from a request is nontrivial (org, sub team, project, which level is "the tenant"?), and because a large tenant's normal traffic can look identical in absolute terms to a small tenant's abuse, the key alone can't distinguish legitimate scale from abuse (that's Part 9).

None of these four is "the answer", production systems layer them, because each closes a gap the others leave open. A login endpoint gets per IP limiting (no user yet); once authenticated, the same request also gets checked per user; if it flows through an API integration, also per API key; if the system is multi tenant, also per tenant, so one customer's spike can't starve another even if every individual user and key within it behaves reasonably. These aren't redundant, they're independent controls against independent threats, evaluated in the same request path.

Worked example.

A B2B customer complains their whole 300 person team gets rate limited together even though only a handful of employees are heavy users. What key is likely in play, and what fixes it? This is the opposite of the classic per user failure, it describes a per tenant limit with too low a ceiling for a large customer. The fix is either a per tenant limit sized to the customer's seat count/plan tier, or dropping to per user keying so individual heavy users get isolated instead of the whole tenant absorbing one person's load.

Self quiz.
Why can't a login endpoint be protected primarily with a per user rate limit?
What makes an API key a stronger identity than an IP address, and what specific failure weakens that strength?
Why would a system deliberately apply two different keys to the same request instead of picking one "best" key?

Answers
There's no authenticated user identity yet at the point a login request arrives, "per user" requires a user to already be known, which is exactly what login is trying to establish. Pre auth traffic needs a key available before authentication, typically per IP.
An API key is an explicitly issued credential with an owner, much harder to obtain a fresh copy of than an incidental network artifact like an IP. That strength weakens the moment the key leaks, checked into a public repo, embedded in a distributable client, at which point anyone with the string inherits the "one identity" the limiter trusted.
Because a single request can carry multiple independent identities that fail differently, a spoofable IP alongside a verified API key and a verified tenant. Layering keys means each control catches what the others miss, without any one having to do all the work alone.

Part 5, Where to Enforce: Edge, Gateway, App.

Handle: Cheap junk dies at the edge, business rules live at the app, limit in layers, not behind one wall.

The mechanism.

Imagine a nightclub handling a flood of arrivals. You don't handle that flood at the bar, you handle it at the front door, where a bouncer can turn people away before they touch the coat check, the seating host, or the bartender. Each layer inside the club does more refined, more expensive work, but only for people who already deserve to be there. Rate limiting works the same way: a rejected request still costs something, CPU, a network round trip, a log line. "Where do I enforce?" is really "how cheaply can I reject this, and how much do I need to know about the requester to reject it correctly?" The earlier you reject, the cheaper it is, but earlier layers know the least about who's asking.

A request typically passes through three layers before reaching business logic. The edge/CDN, the outermost, often geographically distributed layer that terminates the connection closest to the client. Here you typically know only IP, maybe a TLS fingerprint, maybe coarse geography, not who the user is, since auth hasn't happened. Edge limiting is necessarily blunt: "this IP is sending 500 req/sec, that's not a human, block it." Built for volumetric abuse, scrapers, botnets, L7 DDoS, not for "this customer's plan allows 1,000 requests a day." It's also often shared infrastructure, so it's approximate by nature; its job is triage, not precision.

The API gateway sits closer to home, usually post authentication, so you can key on identity: per user, per API key, per tenant. This is the natural home for quota enforcement, because the gateway is a single chokepoint every request for your API passes through, giving you one consistent view of usage. More expensive than the edge (real auth and lookup work) but far cheaper than letting the request reach application code and touch a database connection pool.

The application is the most expensive, most informed layer. Only here do you know business specific facts: this endpoint costs 50x a simple GET; this action is capped at 3/day regardless of general quota; this request, even with quota remaining, would push a shared resource over capacity right now. Application level limiting enforces rules impossible to express generically, and it's your last line of defense if the edge and gateway have holes.

The idea tying this together: route and reject cheaply first, refine expensively only for what survives. You don't want every layer redundantly enforcing the same thing, you want each layer catching a different class of problem, sized to what it can see and afford. It's fine, good, even, for the gateway to also apply a coarse per IP ceiling as a deliberate backstop even though the edge already filters volumetrically, in case the edge is bypassed. It's not fine to reimplement the identical quota check in five different services.

Worked example.

Why can't a per tenant quota check live at the edge? The edge generally has no notion of tenant, it doesn't see authenticated identity, only network level signals like IP. A limit meant to be "per tenant" enforced via IP as a proxy misbehaves both ways: multiple tenants behind a shared corporate NAT get lumped together, while a single tenant using multiple IPs evades the intended limit entirely. The check belongs at the gateway or app, where tenant identity actually exists.

Self quiz.
Why is edge layer limiting typically keyed on IP rather than user or tenant?
Give an example of a rule that can only correctly live at the application layer, and explain why the gateway can't enforce it.
Why is it reasonable for the gateway to enforce a coarse per IP cap even though the edge already does volumetric filtering?

Answers
Because the edge terminates the connection before, or without cheaply doing, authentication, it usually has no validated user or tenant identity, only network level signals. It's built for triage against high volume, low context abuse.
"Max 3 password reset attempts per account per hour," independent of the caller's general API quota. The gateway typically enforces a generic per plan allowance and doesn't know this specific action carries its own narrower business rule distinct from general usage.
Because it's a deliberate backstop, not accidental duplication, if the edge is bypassed, misconfigured, or (with a third party CDN) simply lacks precise enough controls, the gateway's coarse check catches what leaked through, still far cheaper than letting a flood reach the database.

Part 6, 429, Retry After, and Rate Limit Headers.

Handle: 429 says stop, Retry After says when, RateLimit headers say how much is left, a good limiter talks back.

The mechanism.

Imagine a bouncer who only ever says "no", no explanation, no "try again in ten minutes." Every rejected guest either storms off or walks straight back and asks again immediately, adding load right where you're trying to shed it. Now imagine a bouncer who says: "We're full, come back in ten minutes, tonight's cap is 200, we're at 200." That sentence changes everything: the guest knows it isn't personal, knows exactly when to retry, and doesn't hammer the door. A well designed rejection is a wall with a sign on it.

HTTP already has the status code: 429 Too Many Requests (RFC 6585). It's in the 4xx family, the client needs to change behavior, but unlike a 400 (malformed) or 404 (wrong URL), 429 says nothing is wrong with the request itself; it would have succeeded at a different time. That distinction matters enormously to how a client should react: retrying a 400 forever is pointless, but retrying a 429 later is exactly correct.

A bare 429 satisfies the protocol but is the silent bouncer. Two header families fix that., older, simpler, inherited from 503, tells the client a number of seconds to wait or an absolute date. It answers exactly one question: when can I come back? Nothing about why or how much room there is. The family (, plus legacy variants) is richer: what's my ceiling, how much do I have left right now, when does the window reset? Critically, these belong on every response, not just 429s, a well behaved client watches tick down on successful 200s and slows itself proactively, before it ever gets rejected. That's the real prize: a 429 is damage control; headers on 200s are prevention.

is a promise, not a guarantee, the server's best estimate of when the window resets, computed from whatever algorithm is enforcing the limit. Fixed window: trivial, seconds until the boundary. Token bucket: seconds until at least one token refills. Leaky bucket: queue drain time. It has to be actually computed, not hardcoded, or clients calibrate to a number that's wrong and either hammer too early or wait needlessly long.

One more distinction worth holding onto: quota exhaustion errors ("you've used your monthly allotment," Part 7 territory) are a business rules rejection, not a traffic shaping one, even though they sometimes share the 429 status. Don't attach (30 days) to a quota message and call it the same pattern as a traffic shaping 429, say so explicitly in the body instead.

Worked example.

Under a token bucket limiter with limit 100/60s, this key has 0 tokens remaining, refilling 1 token every 0.6s, next token in 12 seconds:

And a successful request leaving 17 of 100 tokens, full reset 34 seconds away:

Notice is absent on the 200, meaningful only on rejection. appears on both, since it's informational at all times.

Self quiz.
Why is 429 the correct status code instead of 503, even though both mean "you didn't get what you asked for right now"?
Why should headers appear on successful (200) responses, not just on 429s?
Why should a client add jitter on top of the value instead of retrying at exactly that many seconds?

Answers
503 signals the server itself is unhealthy, which can trigger failovers or paging, none of which fix a per key rate limit. 429 correctly scopes the problem to this caller's request rate, leaving server health untouched.
Because headers on a 429 are purely reactive, the client only learns it's near the edge after being rejected. Headers on 200s let it watch Remaining trend downward and slow itself proactively.
Without jitter, every client throttled at the same moment computes the same wait and retries at the same instant, recreating a load spike right at the reset boundary, a self inflicted thundering herd. Jitter spreads retries out.

Part 7, Quotas as Plan Entitlements.

Handle: A rate limit protects the second; a quota sells the month, quotas are the price tag written in code.

The mechanism.

Everything in Parts 2 6 was defense: is this caller going too fast, right now? That's a rate limit, living on the timescale of seconds. Quotas ask a completely different question: has this account used up what it's paid for, this month? That's a business question wearing an engineering costume. A well behaved customer hitting their monthly quota is, by definition, not attacking you, they're using the product. The quota exists because your pricing page drew a line, and someone has to enforce it.

This distinction changes who owns the number. A rate limit's value (100 req/sec) is set by an engineer looking at what the database can survive. A quota's value (10,000 calls/month on Starter) is set by whoever wrote the pricing page. Conflate the two, let your rate limiter secretly also be your billing enforcement, and you get paged at 2am because Sales changed a customer's plan and nobody told the code.

Both are "count events against a key, reject over a threshold," which is why it's tempting to build one mechanism. But look at what varies: window (seconds to minutes vs. a billing period), who sets the number (engineering capacity vs. product/pricing), consequence (429 retry shortly vs. upgrade prompt or overage bill), and typical failure cost (a dropped, retried request vs. a support ticket or lost trust). They're orthogonal checks, a request can pass its rate limit and still fail its quota, or vice versa in some designs.

Metering is the part that has to be right. A rate limiter can be approximate, off by a few requests during a burst, nobody notices. A quota usually can't be, because it's the input to a bill. Undercounting gives away free usage and erodes margin; overcounting cuts off a paying customer early and generates a support ticket or churn over an error that was entirely yours. Real design questions follow: what counts as a billable unit (does a 429'd or 500'd request consume quota?, usually not, you don't charge someone for a request you refused to serve or broke yourself); when is usage recorded (request in vs. after a successful response); and how do you reconcile a fast, slightly approximate live counter (for the "you have 340 calls left" UI number) against a slower, exact batch reconciliation (for the actual invoice, which can't be wrong at all)?

Over quota is a business decision, not a status code. When a rate limit trips, the answer is uniform: 429, wait, retry. When a quota trips, "reject everything" is one option among several, often the wrong one: hard cutoff (simple, predictable, but can turn a good customer's viral month into a churn event); soft cap/throttle (requests still succeed but degrade, keeping the product running while making overage uncomfortable enough to prompt an upgrade); overage billing (requests succeed and get billed per unit, friendliest and most lucrative, but requires metering accurate enough to bill on); grace buffer (a small overage, 5 10%, silently absorbed to avoid punishing one noisy day). None is "more correct", they're different bets about the relationship you want with an over quota customer, and the mistake is picking one globally in code instead of per plan tier, configurable by whoever owns pricing.

Worked example.

A request passes its rate limit check but fails its quota check. What outcome, and how does the communication differ from a rate limit rejection? Still a rejection, commonly still a 4xx, though not necessarily 429 semantics; some APIs use a distinct code or a body level error. But the reason is "quota exceeded for this billing period," not "slow down," and the remedy is different: upgrade the plan or wait for the period to reset, not retry in a few seconds.

Self quiz.
Why shouldn't a 429 rejected request usually count against quota, even though it did technically hit your server?
Name two reasons a quota counter needs to be more precise than a rate limit counter typically does.
Give one product reason a company might choose overage billing over a hard cutoff, and one reason a different company might choose the opposite.

Answers
The customer didn't get a successful response, charging for a request you refused to serve bills them for your enforcement, not their usage, which is unfair and generates disputes.
It feeds a bill or contractual allowance, so being wrong has direct financial/trust consequences unlike a briefly imprecise rate limit; and it has to survive restarts and reconcile against a durable, auditable record over a much longer window (a month) rather than staying roughly consistent across servers for a few seconds.
Overage billing fits a usage based infrastructure product where unpredictable scaling is expected and capturing that revenue matters. A hard cutoff fits a seat based SaaS tool where API access is a bundled convenience, not the core sale, the company would rather upsell a plan than manage variable billing for a non core feature.

Part 8, Distributed Rate Limiting.

Handle: Ten servers, one truth, either share a counter (accurate, slower) or approximate locally (fast, leaky).

The mechanism.

Picture a nightclub with one bouncer and one clipboard, a tally mark per entrant, turned away at capacity. Simple: one bouncer, one clipboard, one truth. Now the club becomes a chain: five identical clubs across the city, sharing a "200 max" policy, but each with its own bouncer and clipboard. A customer turned away at Club A just walks to Club B, where the tally reads zero. The chain's real headcount could be 1,000 while every individual clipboard insists it's under quota. This is exactly what happens scaling a rate limiter horizontally without changing its counting strategy: an in memory counter is a clipboard at one doorway, and N instances behind a load balancer are N clipboards enforcing what was supposed to be one rule.

Every algorithm from Part 3 needs mutable state, a counter, a bucket level, a timestamp log. In a single process, that's a variable, always consistent because there's only one copy. Horizontal scaling breaks that assumption: if each instance keeps its own in memory counter, a key's true count is the sum across however many instances happened to receive traffic for it, but no single instance knows that sum. The failure mode is quota inflation scaling with fleet size, a client capped at 100 req/min against a naive 4 instance in memory limiter can get roughly 400/min through, just by landing on all four instances, which a random or round robin load balancer will happily do.

Two broad fixes trade accuracy for latency in opposite directions. A shared counter moves state out of process memory into something every instance reads and writes, almost always Redis, chosen for speed and atomic increment/expire primitives. Every instance makes a network call on every request to check and increment. This restores correctness (modulo race conditions) at the cost of a round trip on the hot path of every request, and it makes Redis a shared dependency, if it's slow or unreachable, every check everywhere is slow or unreachable. Node local approximation keeps counting locally for speed but stops treating each instance's count as final: static allocation gives each of N instances 1/N of the global limit up front, no network calls, but rigid, since skewed traffic (sticky sessions, geographic routing) leaves one instance rejecting while others sit under quota; periodic sync/gossip has each instance push its local count to a shared store or peers every 1 3 seconds and adjust, smooths skew better but reintroduces a staleness window during which a burst can slip through before the fleet wide numbers catch up.

There's a second problem hiding inside the shared counter fix: even one Redis instance isn't automatically safe under concurrency. If two requests for the same key arrive nearly simultaneously and each does read check write as three separate steps, both can read the same pre increment value, both conclude they're under limit, and both proceed, a classic check then act race condition. The fix is making read check write a single atomic operation: Redis's INCR (atomic increment, returns the new value in one round trip) combined with EXPIRE, or a Lua script for anything more elaborate than a single counter. Atomicity is what makes a shared counter actually shared, not just "a counter many people are racing to update."

The right choice depends on what the limit is for: an abuse protection limit (login attempts) wants exactness and fast reaction, a shared counter, or a very short sync interval, is worth the cost. A limit keeping a monthly quota roughly honest can tolerate a much looser, cheaper node local approximation, because being off by a few percent over a month matters far less than being off by 4x over one abusive minute.

Worked example.

Deciding between a shared counter and node local periodic sync for two limits: (a) failed login attempts per account, (b) monthly API call quota per customer. (a) is an abuse protection limit where overshoot is costly (brute force risk) with low tolerance for staleness, a shared counter fits. (b) can tolerate an eventually consistent view since being briefly off by a small percentage over a month is low stakes, node local periodic sync, or even coarser reconciliation, is an acceptable, cheaper fit.

Self quiz.
Why does a rate limiter that works correctly on one server systematically under enforce once you add more servers behind a load balancer, with no code changes to the limiting logic?
What specifically makes a shared Redis counter safe from race conditions, and what mistake would silently remove that safety?
What does it mean for a rate limiter to "fail open" versus "fail closed," and why might the choice differ by endpoint?

Answers
Each server keeps its own independent local count; the true global count is the sum across instances, but no single instance can see that sum, each rejects only once its own slice hits the limit, letting aggregate traffic exceed the intended global limit by roughly a factor of the instance count.
Atomicity, INCR or a Lua script performs read and update as one indivisible step, so no other request can read a stale pre update value in between. A naive separate GET followed by a separate SET/increment in application code reopens the race window.
Fail open lets requests through unchecked if the shared store becomes unreachable, safer when the limiter's own outage would otherwise take down a whole product. Fail closed blocks requests instead, safer when the limit protects against something actively dangerous, like brute force login, where briefly over blocking beats briefly under protecting. The right choice is per endpoint, based on which failure mode is worse for that traffic.

Part 9, Fairness, Bursts, and Abuse.

Handle: A global limit punishes your best customer for a stranger's flood, isolate tenants, and tell a burst from an attack.

The mechanism.

Picture an apartment building with one shared water tank. If one unit runs every faucet at once, the fair outcome is that unit's own water pressure drops, not the whole building's. If the plumbing routes all pressure through a single shared pipe with no per unit valve, one bad tenant flooding a bathroom means everyone else's shower goes cold too. That's the difference between a rate limiter that merely counts requests and one that isolates tenants.

The noisy neighbor problem: a per key limit stops one tenant from exceeding their own budget, it does nothing to stop that tenant from exhausting a shared resource other tenants also depend on, if the enforcement point and the resource aren't the same thing. Imagine a shared database connection pool sized for 100 concurrent connections. Tenant A is rate limited to 1,000 requests/minute, perfectly reasonable. But if A's 1,000 requests/minute are all slow, connection holding queries, they can occupy most of that pool. Tenant B, well under their own limit, now waits behind A's queries for a resource neither was ever told was shared. The per tenant rate limit was respected; the system was not fair. Fairness is a design property of the whole system, not a side effect of having rate limits, it needs isolation at the resource layer, not just counting.

Isolation strategies vary by what's shared: per tenant queues or worker pools (partition capacity so a flood in tenant A's queue only backs up A's requests); weighted fair queuing (when full partitioning isn't affordable, interleave service across tenants proportionally instead of first come first served, which rewards whoever floods fastest, not whoever pays most); priority tiers tied to plan, not request order; circuit breakers scoped by tenant where possible, so a breaker trips A's traffic first, not everyone's. The common thread: the isolation boundary should match the billing boundary.

Graceful degradation handles the case where the whole system, not just one tenant, is near capacity. The alternative to "serve everyone fully or reject everyone with a 500" is shedding load in a controlled, prioritized way: shed low priority work first (background jobs, analytics writes); serve stale or cached data instead of a hard failure; reduce feature richness (turn off expensive personalization, serve a simpler default) instead of cutting access outright; load shed at the edge before the failure cascades inward. Rate limiting says "you, specifically, have used your budget, no." Graceful degradation says "the system as a whole is stressed, here's a reduced but real response for everyone."

Telling abuse from a legitimate burst is the hardest judgment call in this course, because an enthusiastic real customer and a low effort attacker can look identical at the level of "requests per second." A product launch, a customer's batch reprocessing job, or a mobile app polling right after a push notification can all trip the same thresholds as a scraper or credential stuffing script. Rate limiting alone answers "how much," not "why", you need signals alongside the raw count: request diversity (varied endpoints vs. single endpoint hammered), identity (authenticated with history vs. anonymous/disposable), timing shape (sudden but tapering, matching a real event, vs. sustained flat flood or metronomic bot like timing), error rate (normal usage vs. auth failures and scanning like 404s), advance communication ("we're doing a bulk import Tuesday" vs. no warning), and cost profile (matches the plan they pay for vs. wildly exceeds it). The practical answer is layered, not binary: let generous burst allowance (token bucket) absorb most legitimate spikes automatically; when a burst exceeds even that, degrade before you block, slow the tenant down and see how they respond, since a legitimate client backs off and an abusive script usually doesn't; escalate to a human/support decision for ambiguous known accounts; reserve hard, no recourse blocking for signals hard to fake by accident, like repeated auth failures or known bad IP reputation.

The asymmetry worth internalizing: falsely blocking a real customer's burst costs a relationship and revenue; falsely allowing a real attacker's burst costs some resource for a short window your other defenses can still contain. When genuinely uncertain, biasing slightly toward degrade not block is usually the safer commercial default, but that's a deliberate business call, not something to leave implicit in whatever the algorithm happens to do.

Worked example.

A tenant is well within their per tenant rate limit, but other tenants experience slow responses whenever that tenant is active. What's the likely cause and fix? The tenant is respecting their own limit but is a noisy neighbor consuming a shared resource, a connection pool, cache, or downstream dependency, that other tenants also depend on. The fix is isolation: partition or fair queue that shared resource so no single tenant's allowed traffic can starve others, independent of the rate limit itself.

Self quiz.
Why is first come first served queuing not actually "fair" in a multi tier paid product?
Name three signals, besides raw request rate, you'd use to tell a legitimate traffic burst from abuse.
Why should hard, no recourse blocking be reserved for a narrower set of signals than "soft" degradation?

Answers
FCFS rewards whoever sends requests fastest or first, regardless of plan tier, a free tier flood can crowd out a paying enterprise customer's request simply by arriving sooner. Fair in a business sense means service order should reflect what customers actually pay for.
Any three of: request diversity across endpoints, authenticated identity/account history, timing shape (tapering vs. sustained flat/metronomic), error rate (especially auth failures or scanning like patterns), advance customer communication, or whether volume matches the account's plan/history.
Soft degradation is reversible and low cost if the assessment turns out wrong, a legitimate customer just sees some latency. Hard blocking has real cost if wrong, a real customer locked out, so it should be reserved for signals hard to produce by accident, not "this account used more than usual," which real bursts trigger too.

Part 10, Architecting the Whole Strategy.

Handle: Stop tuning one number, design the policy, keys, layers, and observability as a system the org can't ship around.

The mechanism.

Every part before this handed you one good tool: an algorithm, a key, a layer, a header contract, a quota model, a distributed counter, a fairness rule. Each was correct in isolation. The failure mode at this level isn't picking a bad tool, it's picking nine good tools that don't agree with each other.

Picture the state six months after a team ships rate limiting "successfully." The edge CDN blocks by IP using a fixed window because that's the vendor default. The gateway enforces per API key limits with a token bucket because an engineer read about token buckets last spring. The billing service tracks monthly quota separately in Postgres, updated by a nightly job. The checkout service has its own hand rolled per user limiter because someone got paged once. None of these five systems know about each other. An Enterprise customer gets blocked at the edge before their generous quota ever gets consulted. Support has no single place to look up "why was this request rejected." A new engineer adding an endpoint has no idea which of five patterns to copy, so they invent a sixth. That's not a rate limiting system, that's five rate limiting systems in a trenchcoat.

Architecting the whole strategy means converting everything from Parts 2 9 into a declared policy instead of independent choices made by whoever touched the code last, answering seven questions together, for every route or route class, written somewhere that isn't a source file buried in a service nobody else owns:
Algorithm, token bucket, leaky bucket, sliding window, or fixed window, chosen per traffic shape (Part 3).
Key, IP, user, API key, tenant, or a composite (Part 4).
Layer, edge, gateway, or app, and whether enforced redundantly at more than one (Part 5).
Protocol, status code, headers (Part 6).
Quota, the plan tier entitlement this route counts against, if any (Part 7).
Distribution, shared (Redis) or node local, and what accuracy the route can tolerate (Part 8).
Fairness, how one tenant's flood is isolated from another's, and what "abuse" vs. "legitimate burst" means for this route (Part 9).

These seven answers are not independent variables, they constrain each other. Pick per tenant isolation (fairness) and you've already half answered the key question. Pick edge enforcement for cheap abuse (layer) and you've constrained yourself to identity signals available pre auth, usually IP, not user. If a route sells quota by the month, the algorithm question basically resolves itself, you don't token bucket a monthly allowance, you meter it. Treating the seven questions as one design table, not seven separate tickets, is what prevents the five systems in a trenchcoat outcome. In practice, design them in a specific order because each constrains the next: fairness first (does this route class need per tenant isolation?), then key (informed by fairness, if tenants must be isolated, the key includes tenant ID), then layer (informed by key, if the key needs authentication, it can't be purely edge enforced), then algorithm (informed by traffic shape), then distribution (informed by layer and accuracy needs), then quota (if applicable), then protocol last, because it's the same regardless of the other six.

The second insight: this table has to be policy as config, not policy as tribal knowledge. The mapping from route (or route class) to algorithm, key, layer, headers, quota, fairness is expressed as data living in one reviewable place, a YAML file, a database table, a config service, the format matters less than the property: a new route is configured, not coded, and a change to limiter behavior is a diff to one place, reviewable by someone who isn't a rate limiting specialist. This matters because the people making these decisions often aren't specialists: a PM decides Free gets 100 requests/day, a support engineer explains a 429 to an angry customer, a backend engineer adds at 11pm before a deadline. None of them should need to read five services' source code to find the answer.

The third insight, the one people skip: observability is not a nice to have bolted on after the policy works, it's the thing that tells you whether the policy is still correct. A rate limit is a bet about traffic shape and business intent made at design time. Traffic drifts. A quota that made sense at 200 Pro customers making dashboard requests stops making sense when 5 of them start hitting it with an integration. Without per route, per key visibility into 429 rates, near limit rates, and quota burn, you find out the bet was wrong from a support ticket or a churned customer, not a dashboard. The config is the policy; observability is how you learn the policy is lying to you.

Worked example.

A team has edge, gateway, and app each independently enforcing a rate limit on the same route, with three different calculations. Is this defense in depth or a symptom of a problem? It's a symptom of a problem, not defense in depth. Legitimate defense in depth means each layer has a distinct, deliberate role, edge blocks cheap IP floods, app enforces the precise per user business limit. Three layers independently computing different values for the same route means none of them are reading from a shared policy, the client gets contradictory signals, and there's no single source of truth for the actual limit.

Self quiz.
Why does designing fairness first, rather than key or algorithm first, reduce the chance of accidentally punishing a large tenant for a stranger's traffic?
What's the difference between a quota and a rate limit, and why can a request be rejected by one while comfortably within the other?
A PM changes a plan tier's monthly quota via a direct database edit instead of a config PR. What two things does policy as config gain that this bypasses?

Answers
Fairness is fundamentally about whose traffic can affect whose experience, a business decision about isolation. Pick the key first without deciding fairness and you might end up with a key that accidentally pools multiple tenants behind one NAT'd IP, or fails to isolate a noisy tenant at all. Deciding fairness first forces the key to include tenant identity, the actual mechanism of isolation.
A rate limit constrains the rate over a short window (protects the system, shapes real time behavior); a quota constrains the total volume over a longer period like a month (sells and meters an entitlement). A request can be rejected by the rate limit while nowhere near monthly quota, or pass the rate limit comfortably while having exhausted quota and getting rejected on quota grounds instead.
Review (a second set of eyes catches mistakes, like a quota inverted relative to the tier above it) and traceability (a diff to a shared, versioned config is auditable, who changed it, when, why, whereas a direct database edit leaves no reviewable trail).

Closing the loop.

Ten rungs, one throughline: a rate limiter is never just an algorithm. It's a decision about why you're saying no (Part 1), how you count time (Parts 2 3), who you're counting (Part 4), where the rejection happens (Part 5), how it talks back to the client (Part 6), whether it's protecting a second or selling a month (Part 7), whether the count is even true across a fleet (Part 8), whether it's fair to the customers who did nothing wrong (Part 9), and whether all of the above adds up to one policy a non specialist can read, or five systems in a trenchcoat (Part 10). Every algorithm in this course is "correct." The skill this course actually teaches is knowing which correct answer your specific resource, your specific customer, and your specific business actually needs.


Part 5. Why Rate Limit.

Why Rate Limit at All.
Limits protect a system from overload and shape a product at the same time; "too many requests" is a normal condition, not a failure.

Tier: 1/10 The Why Lesson handle:

Intuition.

Picture a coffee shop with one espresso machine. One barista can pull a shot every 20 seconds. If ten customers order at once, the shop doesn't collapse, the line gets a little longer, and the eleventh customer is told "give me a minute." Nobody calls that a failure. It's how a shop with finite capacity survives a rush without burning out the machine or the barista.

An API without rate limiting is a shop with no concept of a line. Every customer who walks in gets shoved straight at the espresso machine simultaneously. If ten arrive, ten demands land on hardware built for one. If ten thousand arrive, because a client has a retry bug, a script is scraping every page in a loop, or someone is deliberately trying to knock you over, the machine doesn't serve them slowly. It seizes.

Rate limiting is the shop introducing a line, a "one drink per visit until the rush passes" rule, and a sign that says "back in five." It's not a punishment. It's the mechanism that lets the shop keep serving anyone at all.

That reframe is the whole lesson: a 429 response is not an error in the same category as a 500. A 500 means something broke. A 429 means the system is working exactly as designed, it looked at a request, looked at a rule, and said "not right now." Once you see rejection as a designed outcome rather than a malfunction, the rest of this guide, algorithms, keys, headers, quotas, is just filling in how the system decides when to say it.

What's actually happening.

Rate limiting exists because two different problems both show up wearing the same disguise: "a request came in and something needs to decide whether to let it through."

Problem one: protecting the system. Every service has a ceiling, a database connection pool, a CPU budget, a rate the downstream provider will tolerate before it starts throttling you. Traffic is not a smooth, well behaved curve. It arrives in spikes: a cron job fires on a thousand machines at once, a client library has a retry loop with no backoff, a bug turns one legitimate user action into a thousand duplicate requests, or someone is running a credential stuffing attack against your login endpoint. Without a limiter, the system's only defenses are its actual physical limits, and hitting those means dropped connections, timeouts, and cascading failure for every user, not just the one who caused the spike. A rate limiter is a circuit breaker installed before the fuse blows, run by a rule instead of a physics failure.

Problem two: shaping the product. This one has nothing to do with servers falling over. A SaaS company sells three tiers: Free, Pro, and Enterprise. If Free tier accounts can call the API as often as Enterprise accounts, there is no reason for anyone to pay for Enterprise. The rate limit, or its cousin, the quota, is a lever the business pulls to make the pricing page mean something. This is true even for a service that could technically handle unlimited Free tier traffic without breaking a sweat. The limit isn't there because the system would fall over without it; it's there because the business model would fall over without it.

Most real systems are running both jobs through the same mechanism at once, which is exactly why it gets confusing. A single 429 response might mean "our database is under load, back off" or it might mean "you've used your 1,000 free calls this month, upgrade." The client sees the same status code either way. Distinguishing those two purposes, and being honest with yourself about which one a given limit is actually serving, is the thread that runs through this entire guide. (Quotas as a distinct, business facing tool get their own full lesson later; for now, just notice that they're a different reason to say no wearing the same enforcement machinery.)

There's a third, quieter thing happening underneath both: rate limiting turns an ambiguous, murky failure mode into an explicit, nameable one. Without it, "too much traffic" manifests as random timeouts, connection resets, corrupted partial writes, or a server that's simply gone. Nobody designed those outcomes; they're just what happens when a system exceeds its limits with no plan. With a rate limiter, "too much traffic" manifests as a deliberate, structured response: a 429 status code, ideally with a header telling the client exactly when to try again. You've converted an undefined failure into a defined one. That's a massive win in systems design terms, independent of whether the underlying reason was protection or product.

Takeaway: both reasons for saying no route through the same "over limit 429" mechanism, but they mean different things and expect different client behavior.
Common misconception: "A well built system shouldn't need rate limiting, if it's fast enough, it can just handle the traffic." This confuses capacity with fairness and intent. Even a system with enormous headroom needs limits, because raw capacity says nothing about whether the load hitting it right now is legitimate, whether one client is starving out every other client, or whether the pricing model requires a ceiling. A limitless database connection pool doesn't stop a Free tier user from writing a retry loop that hammers your login endpoint 500 times a second. Rate limiting is not a bandage for slow systems; it's a control plane that fast systems need too.

The workflow (copy this).

This is less a step by step build (that starts in Lesson 2) and more a diagnostic checklist you run whenever you're deciding whether and why a given endpoint needs a limit. Walk through it before you touch an algorithm.
Name the resource you're actually protecting. Is it CPU, a database connection pool, a downstream third party API's rate limit, disk I/O, or something non technical like "the number of emails this account can send before it looks like spam"? You can't design a sensible limit until you know what breaks first under load.
Ask: is this a protection problem, a product problem, or both? Write down the answer. If it's protection, the limit should be tuned to the resource's actual breaking point, and it should apply to everyone roughly equally (a bad actor doesn't care what plan they're on). If it's product, the limit should be tuned to what a tier is worth, and it's fine, expected, even, for it to vary wildly between an Enterprise customer and a Free tier signup.
Identify who or what could realistically flood this endpoint. A single misbehaving script? A retry storm from your own client SDK? A deliberate attacker? A legitimate customer whose usage grew past what you expected? Each of these argues for a different enforcement key and threshold, which you'll pick in Lesson 4, but you can't choose a key without first naming the threat.
Decide what "too many" looks like in plain language before picking a number. "No more than a few requests per second from one IP" or "no more than the plan's monthly call allowance", describe it in a sentence a non engineer on the team could read and agree with. The exact algorithm and numeric thresholds come later; the sentence is the spec.
Decide what the rejected caller experiences. Do they get told to slow down and try again shortly (protection), or do they get told they've used their allowance and should upgrade or wait for the period to reset (product)? This determines the response you send, covered in full in Lesson 6, but the intent has to be decided here, at the "why" stage, not bolted on afterward.
Write down the assumption you're making about legitimate traffic. Every limit implicitly assumes a shape for normal usage, "no real user needs more than 10 requests/second," for instance. State that assumption out loud. It's usually wrong at the edges, and that's exactly the seam Lesson 9 (fairness vs. abuse) comes back to fix.

Produce the artifact.

Take one real (or realistic) API endpoint you're familiar with, your own project, your employer's product, or a public API you use, and write a short Rate Limit Rationale for it, following the workflow above. It should be a half page, in your own words, containing:
The endpoint and the resource it's actually protecting.
Whether the limit (real or proposed) is serving protection, product, or both, and if both, which one dominates.
Who could realistically flood it, and why.
One sentence defining "too many," in plain language, no numbers required yet.
What the caller should experience when rejected, and why that's the right experience given the reason above.

This artifact isn't throwaway, you'll extend it at the end of nearly every remaining lesson in this guide (adding the algorithm in Lesson 3, the key in Lesson 4, the headers in Lesson 6, the quota shape in Lesson 7, and so on) until it becomes the full policy document from Lesson 10. Keep it somewhere you'll return to.

Pitfalls.
Treating every 429 as a bug to eliminate. Some engineers see rate limit rejections in logs and reflexively want the number "go to zero." If it's protection, an occasional 429 during a real spike means the limiter is doing its job, the alternative was an outage. If it's product, a 429 from a Free tier user who hit their quota is the system working as designed, not a defect.
Designing the limit before naming the resource. Picking "100 requests per minute" because it sounds reasonable, without first identifying what breaks at 101, produces a number nobody can defend or tune later. Always start from the resource, not the round number.
Conflating "attacker" with "over the limit." A legitimate customer whose business is growing can blow past a threshold that was sized for last year's traffic. Rate limiting flags volume, not intent. Confusing the two leads to angry, paying customers getting treated like abusers, this tension is the entire subject of Lesson 9.
Assuming rate limiting is purely a backend concern. Because quotas shape what customers can and will pay for, product and business stakeholders need a seat at the "why" conversation, not just engineering. A limit picked in isolation by an engineer optimizing for server health can accidentally gut a pricing tier, or vice versa.
Skipping the "why" and jumping straight to the algorithm. It's tempting to reach for token bucket or sliding window immediately because that's the fun, technical part. But the algorithm is a means to an end you haven't defined yet. Two systems can use the identical algorithm and produce opposite outcomes if one is protecting a database and the other is selling a subscription tier.

Terms used.
Rate limiting, restricting how frequently a given caller can make requests, usually to protect system resources from overload.
Quota, a cap on total usage over a longer period (day, month, billing cycle), typically tied to a pricing plan rather than a burst protection need. (Full lesson: number 7.)
429 Too Many Requests, the HTTP status code conventionally used to tell a client its request was rejected because a rate limit or quota was exceeded. (Full lesson: number 6.)
Overload, the state where incoming demand exceeds a system's capacity to serve it correctly and promptly, typically producing timeouts, dropped connections, or crashes.
Enforcement key, the identifier (IP address, user ID, API key, tenant) a limiter counts requests against. (Full lesson: number 4.)
Retry storm, a feedback loop where clients retrying failed requests generate enough additional load to cause more failures, which cause more retries.
Graceful degradation, a system's ability to shed or slow load in a controlled, partial way rather than failing completely under stress. (Touched on again in Lesson 9.)

Going deeper.
Read your own team's (or a product you use daily's) API documentation page on rate limits, if one exists. Notice whether the stated limits read as protection motivated ("to ensure service stability") or product motivated ("upgrade for higher limits"), most real docs blend both without saying so explicitly.
Look up the HTTP status code registry entry for (RFC 6585) to see how deliberately this was carved out as its own semantic category, distinct from.
Think of a personal example of a retry storm or thundering herd problem you've witnessed or caused (a cron job, a broken client, a script in a loop), grounding the abstract idea in something you've actually seen makes the later lessons on algorithms and keys click faster.

Check yourself.
Why is a 429 response fundamentally different, in what it signals, from a 500 response?
Name the two distinct reasons a system might enforce a rate limit, and explain why the same limiter mechanism often serves both.
Why can't you design a sensible numeric threshold before naming the specific resource being protected?
Give an example of a legitimate customer being mistaken for an attacker by a rate limiter, and explain why the limiter alone can't tell the difference.
What does it mean to say rate limiting "converts an undefined failure into a defined one"?

Answers
A 500 means something broke unexpectedly, an undefined failure. A 429 means the system evaluated a rule and deliberately declined the request, a defined, intended outcome. One is a malfunction; the other is the system working correctly.
Protection (keeping the system from overload, protecting shared resources like databases or CPU) and product (enforcing pricing tier entitlements so paying more actually buys more). They share the same mechanism, count requests, compare to a threshold, reject if over, because both boil down to "should this request through right now," even though the reasoning and the right response differ.
Because the threshold only makes sense relative to what breaks first, a database connection pool, a downstream API's own limit, a CPU budget. A round number picked without that context can't be tuned, defended, or adjusted later, and may be wildly wrong in either direction.
A growing business whose legitimate traffic volume increases past a threshold sized for last year's usage will get rate limited exactly like an attacker would. The limiter only measures volume against a key; it has no way to evaluate intent, so it treats "customer succeeding" and "attacker flooding" identically unless something else (fairness logic, per tenant isolation) is added.
Without a limiter, excess load manifests as random, unplanned failures, timeouts, dropped connections, crashes, with no consistent shape. With a limiter, excess load manifests as a specific, designed response (a 429, often with a Retry After header) that both the system and the client can reason about. The failure mode goes from chaotic to structured.

TL;DR.
A rate limit rejection (429) is a normal, designed outcome, not the same category of problem as a server error (500).
Rate limiting serves two distinct purposes through one mechanism: protecting the system from overload, and shaping the product by enforcing what a pricing tier is worth.
Always name the actual resource being protected (CPU, connection pool, downstream API, spam risk) before picking any threshold or algorithm.
Volume and intent are not the same thing, a limiter sees only volume, so growing legitimate customers and attackers can look identical to it (this tension returns in full in Lesson 9).
Deciding "why" a limit exists should happen before choosing "how" (algorithm), the same algorithm can serve opposite business goals depending on the reason behind it.
A rate limiter's real value is converting an undefined, chaotic failure mode (timeouts, crashes) into a defined, structured one (a 429 with a reason and, ideally, guidance on when to retry).
This lesson's artifact, a short Rate Limit Rationale for one real endpoint, is the seed you'll extend across the rest of the guide.


Part 6. Fixed Window Counter.

The Fixed Window Counter.
The simplest limiter, count requests per key per clock aligned window, and its boundary burst flaw that leaks 2N across the seam.

Tier: 2/10 First Counter Lesson handle:

Intuition.

Imagine a bouncer at a club door holding a clicker. The rule is "100 people per hour." At the top of every hour, the bouncer resets the clicker to zero. As people walk in, they click it up. Once it hits 100, the door closes until the clock ticks over to the next hour, at which point the clicker resets and the door reopens.

That's the entire idea of a fixed window counter. No timers to track per request, no sliding math, no token math, just a count and a clock. It is the limiter a team reaches for on day one, because it can be described in one sentence and implemented in a few lines.

The lesson from the previous rung was that "too many requests" is a normal, expected condition your system should be designed to say out loud rather than crumble under. The fixed window counter is the crudest possible tool for saying it. It works, it is cheap, and it is wrong at the edges in a specific, predictable way that every engineer eventually discovers the hard way: right at the boundary between one window and the next, the bouncer's clicker resets to zero even though a crowd just walked through seconds ago, and a second crowd of the same size can walk through immediately after. The "100 people per hour" promise quietly becomes "up to 200 people in about 2 seconds, twice an hour, if you time it right."

What's actually happening.

A fixed window counter needs exactly three pieces of state per key:
A count, how many requests have been seen so far in the current window.
A window start timestamp (or just knowledge of the window boundary, e.g. "the current calendar minute").
A limit, the max allowed count before requests get rejected.

The algorithm on each incoming request:
Compute which window "bucket" the current time falls into (e.g. ).
If this bucket is different from the stored bucket, reset the count to 0 and store the new bucket.
If: increment count, allow the request.
Else: reject the request.

That's it. No background job, no sweeping, no decay function. The window is aligned to the clock, e.g. every window starts at seconds of each minute, not "60 seconds after the first request I happened to see." That clock alignment is what makes it "fixed": every key sharing the same window size resets at the same wall clock instant, which is exactly why it's cheap (you can derive the bucket ID from now with pure math, no per key window start bookkeeping), and exactly why it has a flaw.

The boundary burst flaw.

Here is the failure mode in concrete terms. Say the limit is 100 requests/minute, and the window is aligned to the clock minute.
At (one second before the window resets), a client sends 100 requests. All allowed, the window's count reaches 100, right at the wire.
At, the window rolls over. The counter resets to 0.
At (half a second later), the same client sends another 100 requests. All allowed, this is the window, and it starts fresh.

Net result: 200 requests landed inside a roughly 1.5 second span, against a limit that was supposed to mean "no more than 100 requests in any 60 second span." The client didn't cheat or exploit a bug, they just happened to send traffic near a boundary, and the fixed window's amnesia at the reset instant let two full allowances stack on top of each other. This is often shorthanded as "leaking 2N across the seam": a limit of N per window can, in the worst case, let up to 2N through in a window's worth of time centered on the boundary.

This isn't a rare edge case you can wave away, it is trivially reproducible by any client (or attacker) that notices the periodicity and works with it, and it happens by accident for organic traffic too: cron jobs, scheduled batch syncs, and retry with backoff logic all tend to cluster near round number time boundaries.

The reset at the window boundary has no memory of the previous window, so two full allowances can land back to back.
Common misconception: "If the limit is 100/minute, then over any 60 second span, at most 100 requests get through." That's true for a sliding window (rung 3), but false for a fixed window. A fixed window only guarantees the limit holds within each clock aligned bucket, it says nothing about arbitrary 60 second spans that straddle two buckets.

Why teams still reach for it.

Despite the flaw, fixed window counters are extremely common as a first line of defense, and understanding why matters as much as understanding the flaw:
O(1) storage per key, one integer and (implicitly) one bucket ID.
No per request cleanup, you never need to expire old timestamps or decay a value on a schedule; the next request that lands in a new bucket does the reset for free, lazily.
Trivial to reason about and debug, "you get 100 in this minute" is easy to explain to a support engineer or a customer.
Cheap in a distributed setting, because the bucket ID is derived purely from wall clock time (not from "when did this key's window start"), many keys can share window alignment, and the state itself is just with a TTL, a single atomic operation that maps directly onto a Redis command.

That last point matters: the fixed window counter isn't just conceptually simple, it maps almost one to one onto INCR + EXPIRE in a key value store, which is why it shows up so often as the "quick and dirty" first implementation before a team invests in something smarter.

The workflow (copy this).

This is the mental checklist for implementing (or recognizing) a fixed window counter correctly:
Pick a window size, e.g. 1 second, 1 minute, 1 hour. Smaller windows mean the boundary burst problem happens more often but each leak is smaller in absolute terms; larger windows mean rarer but bigger leaks.
Derive the bucket ID from wall clock time, not from "time of first request in this window". This is what makes all clients/keys align to the same reset instants and keeps the implementation stateless about when a window started.
Store. In Redis this is typically a key like.
On each request: INCR the counter for; if this is the first increment for that bucket, set a TTL roughly equal to the window size so old buckets clean themselves up automatically.
Compare the returned count to the limit. If it exceeds the limit, reject (see rung 6 for how to reject well, status code and headers). If not, allow.
Decide, explicitly, whether the boundary burst flaw is acceptable for this use case. For a rough abuse backstop at the edge (rung 5), it usually is, you're not trying to be precise, you're trying to be cheap and fast. For a hard product entitlement (rung 7) where "2x the paid quota" is a revenue problem, it usually is not, and you should look at rung 3's alternatives instead.

Produce the artifact.

Below is a minimal, self contained reference implementation showing the algorithm plus a script that demonstrates the boundary burst flaw by simulating requests clustered around a window edge. This is meant to be read, not treated as production code, no distributed locking, no clock skew handling.

Running this prints, twice the nominal per minute limit, inside a window smaller than two seconds. That's the artifact: not a diagram, but a reproducible demonstration that the flaw is real and mechanical, not theoretical.

Pitfalls.
Deriving the bucket from "time since first request" instead of wall clock time. This turns your fixed window into a per key sliding start window, which sounds like an improvement but actually just moves the boundary problem to an unpredictable, client controlled instant, and loses the nice property that all buckets for a key align to round clock boundaries (which is what makes TTL based cleanup and cross node bucket agreement easy).
Forgetting to set a TTL / expiry on old buckets. Without cleanup, your key value store accumulates one entry per pair forever. This isn't a correctness bug in the algorithm, but it is an operational one.
Assuming the limit is a hard ceiling over any rolling span. As shown above, it is only a hard ceiling within a single aligned window. Communicate this distinction to anyone consuming the limit's guarantees (support, docs, other engineers), "100/minute" phrased without qualification invites the wrong mental model.
Choosing a window size that's too coarse for the traffic pattern. A 1 hour window means a boundary burst can smuggle through a full extra hour's allowance in seconds, once per hour, a much bigger absolute leak than the same relative leak on a 1 second window.
Treating the flaw as automatically disqualifying. For coarse, cheap, first line abuse protection, letting an attacker occasionally get 2x through for a few seconds is often an acceptable tradeoff against the simplicity and cost of the fixed window. The mistake is not choosing this algorithm, it's choosing it without knowing about the tradeoff, or using it where the tradeoff is unacceptable (see the algorithm family in the next rung).

Terms used.
Window, a fixed span of time (e.g. 1 minute) during which requests are counted against a limit.
Clock aligned / clock anchored window, a window whose boundaries fall at round wall clock instants (e.g. every minute starts at ), computed the same way for every key, rather than starting whenever the first request for that key happens to arrive.
Bucket, the specific window instance a request falls into, usually identified by an integer derived from dividing the current time by the window size.
Boundary burst / boundary leak, the flaw where clustering requests around a window's reset instant lets close to double the nominal limit through in a short span straddling two windows.
TTL (time to live), an expiry set on a stored counter so it's automatically cleaned up once its window is long past, common in key value stores like Redis via EXPIRE.

Going deeper.
The next rung (Token, Leaky, and Sliding) directly answers "how do you fix the boundary burst flaw", sliding window approaches (either a true sliding log, or a weighted approximation blending the previous and current fixed windows) close this gap at some added cost in memory or computation.
Worth sitting with the intuition that the fixed window's cheapness comes from the same property that causes the flaw: because bucket IDs are pure functions of wall clock time, there's no need to track a per key window start, which is also exactly why the algorithm has no memory of "how many requests just happened in the previous window."
If you want to see this in a real system, INCR/EXPIRE against Redis is the textbook implementation, it's worth tracing through what happens to that key's value across a window boundary to build intuition before moving to more complex algorithms.

Check yourself.
Why does deriving the bucket ID from rather than "time since first request in this window" matter for correctness and simplicity?
A service enforces "1000 requests/hour" with a fixed window. What is the theoretical maximum number of requests a client could get through in a 2 second span straddling an hour boundary?
Why is a fixed window counter such a natural fit for INCR + EXPIRE in Redis, compared to the algorithms coming in the next rung?
Give one scenario where the boundary burst flaw is an acceptable tradeoff, and one where it isn't.
What's wrong with the statement "a 100/minute fixed window guarantees no more than 100 requests in any 60 second period"?

Answers
Wall clock derived buckets mean every request (and every key) agrees on when a window starts and ends without any stored state beyond the count itself, the bucket ID is computed the same way everywhere, which is what makes the storage O(1) per key and the reset "free" (just a new bucket ID, no explicit reset logic needed). Deriving it from first request time requires storing and checking a per key start timestamp, and makes the boundary instant unpredictable and client influenced.
2000, up to 1000 requests can land in the last instant of one hour window, and up to another 1000 in the first instant of the next, both within the same short real time span.
Because the state per key window is a single counter that only ever increments and expires, exactly what INCR (atomic increment) plus EXPIRE (TTL) does natively. Token bucket and sliding window approaches need to track more than a bare count (a timestamp/refill state, or a log of individual request times), which doesn't map onto a single atomic primitive as cleanly.
Acceptable: a coarse edge/CDN level rule meant to catch obviously abusive traffic cheaply, where an occasional 2x burst for a couple seconds isn't a real threat. Not acceptable: a hard billing entitlement (e.g. "1000 API calls included in your plan this hour") where a client learning to double their allowance via boundary timing is a direct revenue leak.
It conflates "any 60 second period" with "any single clock aligned 60 second window." The guarantee only holds within one aligned window; it does not hold for a 60 second span that straddles two windows, which is precisely the boundary burst case.

TL;DR.
Fixed window counter: count requests per key within a window aligned to wall clock time; reset to 0 when the clock crosses into a new window.
Needs only, computed via, maps cleanly onto Redis INCR + EXPIRE.
Cheap, stateless per request, easy to explain, a common first implementation and still a reasonable choice for coarse abuse protection.
Flaw: no memory across the reset boundary, so up to 2x the nominal limit (2N) can pass in a short span straddling two windows.
The flaw is deterministic and exploitable by anyone who notices the periodicity, and happens by accident with scheduled/batch traffic too.
The limit only guarantees "N per aligned window," not "N per any rolling span of that length", don't communicate it as the latter.
Whether the boundary burst flaw is acceptable depends on the stakes: fine for a cheap edge backstop, risky for a hard billing entitlement.
The next rung's sliding/token based algorithms exist specifically to close this gap at some added cost.


Part 7. Algorithm Family.

Token, Leaky, and Sliding.
Three ways to answer "is this request allowed right now", each trading burst tolerance for smoothness differently.

Tier: 3/10 The Algorithm Family Lesson handle:

Intuition.

The fixed window counter from the last lesson has one job: count requests in a box, reset the box, repeat. That simplicity is also its whole problem, the box has hard edges, and hard edges leak.

Think about three different ways to run a nightclub with a 100 person capacity:
Token bucket: The bouncer hands out wristbands from a bucket that refills at a steady rate. If nobody's come by in a while, the bucket is full and a big group can walk in all at once. Once it's empty, people wait for the next wristband to drip in.
Leaky bucket: People line up, and the bouncer lets exactly one person in every few seconds, no matter how the line built up. A flash mob outside doesn't matter, the club fills at a fixed, boring, constant rate.
Sliding window: The bouncer doesn't use a bucket at all. They just look at everyone who walked in during the last 60 seconds, continuously, and stop admitting once that rolling count hits 100.

All three are answering the same question, "has this key used up its allowance?", but they define "right now" differently, and that difference is the entire lesson. Fixed window asks "how many so far in this box?" These three algorithms ask a better question, each in its own way, and picking between them is a tuning decision, not a correctness decision, all three are correct. They just shape traffic differently.

What's actually happening.

Each algorithm can be described as: how do you track usage, and what happens when a request arrives?

Token bucket. A bucket holds tokens, capped at some capacity. Tokens refill continuously (or in small steps) at refill rate tokens per second. Every incoming request tries to remove one token (or N tokens, for a weighted request). If a token is available, the request proceeds and the token is spent. If the bucket is empty, the request is rejected. Because the bucket can fill up during idle periods, a client that hasn't made a request in a while walks in with a full bucket and can burst up to capacity requests instantly before being throttled down to the steady refill rate. This is the algorithm that says "I don't care about your instantaneous rate, I care about your average rate over time, and I'll let you save up."

Leaky bucket. Conceptually inverted from token bucket, though the two get confused constantly. Requests arrive and are placed into a queue (the "bucket"). The bucket drains, processes one request, at a fixed rate, regardless of how fast requests are arriving. If the queue is full when a new request arrives, that request is dropped (or rejected). The output rate is always constant; what varies is the queue depth and whether requests get dropped for arriving too fast. There is no such thing as a burst getting through faster than the drain rate, the whole point of leaky bucket is to smooth bursts into a steady trickle, at the cost of added latency (waiting in the queue) for the bursty caller.

Sliding window. Instead of resetting a counter at a clock boundary, track requests with a rolling lookback. Two common implementations:
Sliding window log: store a timestamp for every request in the window, count how many fall within the last window size seconds, evict older ones. Perfectly accurate, but memory cost scales with request volume.
Sliding window counter (approximation): keep two fixed window counters (current and previous) and compute a weighted estimate, e.g. Much cheaper than the log, and it's the version most real systems actually run, because it fixes the fixed window boundary burst problem from Lesson 2 (up to 2N at the seam) with a small, bounded approximation error instead of an unbounded one, no log to store, no per request timestamp bookkeeping.

Here's the qualitative axis all three sit on:

Takeaway: token bucket buys burst tolerance, leaky bucket buys a flat output rate, and sliding window buys accuracy at the fixed window boundary, pick the axis that matches the failure you're actually defending against.

The decision that actually matters in practice is usually "do I want to allow bursts or not?", because that's a product and infrastructure question, not an implementation detail:
If a downstream system (a database, a third party API you pay per call, a legacy service that falls over under spikes) genuinely cannot tolerate a burst, you want leaky bucket, it enforces a hard ceiling on instantaneous rate by construction.
If your system can absorb a burst just fine and you'd rather let users who've been idle "spend" some saved up capacity, a mobile app that syncs once an hour, a CI pipeline that fires a batch of requests, you want token bucket. This is by far the most common choice for public APIs, because it matches how real clients actually behave: idle, then bursty.
If you mainly care about closing the fixed window boundary leak exactly and don't have a strong opinion about bursts either way, sliding window counter is the pragmatic default, cheap, accurate enough, and it's what you get "for free" if you're evolving a fixed window counter into something better without rearchitecting.
Common misconception: token bucket and leaky bucket are not two names for the same idea viewed from different angles. Token bucket controls admission, it says "you may enter now" and then gets out of the way, so the request executes immediately with whatever burstiness the caller wants (up to capacity). Leaky bucket controls rate of execution, it queues and paces requests through, so even an accepted request may sit and wait; the caller can be admitted but not run yet. If you need a queue with a max depth and a strict egress rate, that's leaky bucket. If you need an allowance that replenishes and lets saved up capacity be spent all at once, that's token bucket. Mixing them up in a design doc is one of the most common rate limiting mistakes.

Tuning knobs, so you can reason about a live system instead of just naming the algorithm:

Note the family resemblance: token bucket's refill rate and leaky bucket's are the same knob wearing two names, both define the long run sustained rate. The difference is entirely in what happens to a burst that arrives faster than that rate: token bucket lets it through immediately (up to capacity) with no added latency, leaky bucket makes it wait in line.

The workflow (copy this).

A repeatable way to pick and reason about the right algorithm for a given limiter, before you write a line of enforcement code:
Name the failure you're preventing. "A single client hammering the login endpoint" is different from "the database falls over above 500 writes/sec regardless of who's asking." The first is about a key being abusive; the second is about total system capacity. Write it down in one sentence.
Ask: can the protected resource tolerate a burst? If a burst would legitimately break something downstream (rate limited third party API, a fragile batch job, connection pool exhaustion), lean leaky bucket. If the resource is fine with spikes as long as the average stays sane (typical stateless HTTP handlers, read heavy caches), lean token bucket.
Ask: do legitimate clients burst on purpose? Mobile apps syncing after being backgrounded, webhooks retrying in a batch, dashboards refreshing multiple widgets at once, these are real, benign burst patterns. Punishing them with leaky bucket's flat pacing adds latency for no safety benefit. Token bucket is usually the better fit here.
Ask: do I already have fixed window counters and just want to patch the boundary bug? If so, sliding window counter is the least invasive upgrade, same storage shape (two integers per key instead of one), same cost, closes the 2N leak.
Pick refill/drain rate first, capacity/queue size second. The rate should match your actual sustainable throughput (an infrastructure number, not a guess). Capacity/queue size is the burst allowance, start conservative (e.g., a few seconds' worth of the sustained rate) and widen only if legitimate traffic gets throttled.
State the tradeoff you're accepting out loud. Every choice here rejects something: token bucket accepts short bursts above your "true" sustained rate; leaky bucket accepts added latency for bursty legitimate clients; sliding window counter accepts a small approximation error at the boundary instead of eliminating it entirely (only the sliding window log eliminates it, at higher cost). Naming the accepted tradeoff in a comment or design note saves the next engineer from re litigating it.

Takeaway: the choice collapses to two yes/no questions about the resource and the client, not a preference for one algorithm's elegance.

Produce the artifact.

Write a one paragraph algorithm decision note for one real endpoint you own or are designing against. Fill in this template with actual specifics, not placeholders:

Keep every quantitative field honest, if you don't actually know your sustained throughput number yet, write "TBD, pending load test" rather than inventing one. The point of the artifact is the reasoning chain, not decorative precision.

Pitfalls.
Treating token bucket and leaky bucket as interchangeable. They produce different latency and burst behavior. Swapping one for the other in an existing system without re reading this distinction is a common silent regression, requests that used to return immediately (token bucket, capacity available) start queueing (leaky bucket), and nobody notices until p99 latency creeps up.
Setting bucket capacity to match the refill rate exactly. A bucket (e.g., 10 tokens, refills 10/sec) allows almost no real burst, it behaves close to a smoothed limiter anyway, defeating the reason you picked token bucket in the first place. Burst allowance should usually be a meaningful multiple of the per second rate if the point is to tolerate idle then burst clients.
Choosing sliding window log at scale without accounting for memory. Storing a timestamp per request per key is fine at low volume and expensive fast at high volume, that's exactly why the sliding window counter approximation exists. Don't reach for the log version by default; reach for it only when you specifically need exactness (e.g., a security sensitive limiter where the approximation error itself is a risk).
Forgetting that "sliding window counter" is an approximation, not exact. It assumes uniform request distribution within the previous window to compute the weighted estimate. Under adversarial or very bursty traffic this assumption breaks down and the real count can drift from the estimate, usually in the safe direction (slightly under counting near the very start of a window), but it's worth knowing it's an estimate, not ground truth, when debugging "why did this get through."
Picking an algorithm before naming the failure. Reaching for token bucket because it's the most commonly cited algorithm, without asking whether the downstream resource can actually take the burst it allows, is how "we added rate limiting" and "the database still falls over" coexist.

Terms used.
Token bucket, admission control algorithm: tokens refill at a steady rate into a capped bucket; a request consumes a token to proceed; empty bucket means rejection; allows bursts up to bucket capacity.
Leaky bucket, pacing algorithm: requests queue and drain at a fixed rate regardless of arrival pattern; enforces a hard ceiling on execution rate; adds latency for bursty callers rather than rejecting them outright (variants can also reject on queue overflow).
Sliding window log, exact rate limiting via a stored timestamp per request, counting how many fall within a rolling lookback window; accurate but memory heavy at scale.
Sliding window counter, approximate rolling window limiting using two fixed window buckets and a weighted blend based on how far into the current window the request arrived; cheap and closes the fixed window boundary burst gap.
Refill rate / drain rate, the sustained, steady state throughput a limiter allows; the same underlying concept named differently by token bucket (refill) and leaky bucket (drain).
Capacity / queue size, the burst allowance: how much a client can "save up" (token bucket) or how deep the wait line can get (leaky bucket) before rejection.
Boundary burst leak, the fixed window flaw (from Lesson 2) where up to 2N requests can slip through across a window seam; sliding window approaches exist specifically to close this gap.

Going deeper.
Read your infrastructure or API gateway's actual rate limiting documentation (many gateways and CDNs implement one of these algorithms internally, often token bucket) to see which one it uses by default, this tells you what behavior you're already getting without configuring anything.
If you're evaluating a Redis backed limiter, look at how the token bucket or sliding window counter logic is implemented atomically (commonly via a Lua script or MULTI/EXEC), that concurrency detail becomes central once you get to distributed rate limiting later in this guide.
Try sketching the queueing theory framing of leaky bucket (arrival rate vs. service rate, queue depth over time) if you want the deeper "why does this add latency" intuition, it's the same shape as any bounded queue system.

Check yourself.

Q1. A mobile app syncs once every few hours, then sends a quick burst of 30 requests when it wakes up. Which algorithm naturally accommodates this pattern without added latency, and why?

Token bucket. During the idle hours, the bucket refills to full capacity, so the burst of 30 requests on wake up can be admitted immediately (up to capacity) without queueing, then the client is throttled back to the steady refill rate. Leaky bucket would instead queue the burst and drain it at a fixed rate, adding latency the client doesn't need to incur.

Q2. What specifically does leaky bucket guarantee that token bucket does not?

A hard, constant ceiling on the rate at which requests actually execute/exit the system, regardless of how bursty the arrivals are. Token bucket guarantees an average rate over time but allows short term execution spikes up to bucket capacity; leaky bucket flattens execution to a fixed pace no matter what.

Q3. Why is the sliding window counter described as an approximation rather than exact, and what does it trade away to get its efficiency?

It estimates the current rolling count as a weighted blend of the previous window's total and the current window's total (weighted by how far into the current window you are), assuming requests were roughly uniformly distributed within the previous window. That assumption isn't always true, so the estimate can drift slightly from the true rolling count. In exchange, it avoids storing a per request timestamp log, keeping storage at two counters per key instead of scaling with request volume.

Q4. Your team says "we're using leaky bucket" but the described behavior is "clients get a burst allowance that refills over time and requests execute immediately once admitted." Is that actually leaky bucket?

No, that's token bucket. The tell is "requests execute immediately once admitted" (no queueing/pacing) and "burst allowance that refills" (a capacity + refill rate). Leaky bucket would instead describe requests queueing and draining at a fixed pace, with added latency for bursty callers.

Q5. If you're patching an existing fixed window counter purely to fix the boundary burst leak, with no strong opinion about burst tolerance either way, which algorithm is the pragmatic default, and why?

Sliding window counter. It's the least invasive upgrade from fixed window, same storage shape (a small fixed number of counters per key instead of one), similarly cheap, and it directly closes the up to 2N boundary leak without requiring a full redesign around burst allowance semantics like token bucket or a queue like leaky bucket.

TL;DR.
Fixed window (Lesson 2) leaks up to 2N requests at window boundaries; token bucket, leaky bucket, and sliding window are three different fixes with different tradeoffs, not competing "better" versions of the same idea.
Token bucket: refills at a steady rate into a capped bucket; admits bursts up to capacity immediately, no queueing; best when idle then burst clients are legitimate and the resource can absorb spikes.
Leaky bucket: queues requests and drains them at a fixed rate; flattens output regardless of arrival pattern; best when the downstream resource genuinely cannot tolerate a burst, at the cost of added latency for bursty callers.
Sliding window log: exact rolling count via stored timestamps; accurate but memory heavy at scale.
Sliding window counter: cheap approximation blending two fixed window counters; the pragmatic default when you're mainly closing the boundary leak bug.
Token bucket's refill rate and leaky bucket's are the same underlying "sustained throughput" knob wearing two names; capacity/ is the separate "how much burst" knob.
Decision shortcut: can the resource tolerate a burst? Do legitimate clients burst on purpose? Those two yes/no answers point you to an algorithm.
Every choice trades something away, name the tradeoff explicitly so the next engineer doesn't re litigate it blind.


Part 8. Choosing The Key.

Choosing What to Count Against.
A rate limit is only as good as the key it counts, pick the wrong one and the limiter enforces nothing you actually care about.

Tier: 4/10 The Key Lesson handle:

Intuition.

Every rate limiter answers two questions: "how many, in how long" and "how many of what." Lessons 2 and 3 covered the first, windows, buckets, refill rates. This lesson is entirely about the second, and it's the one teams skip past because it feels like a footnote. It isn't. The counting key is the identity the whole system organizes around, and if that identity is wrong, the algorithm underneath it doesn't matter.

Think of it like a bouncer at a club who's told "no more than 3 entries per identity per hour." If the bouncer checks shoe color as the identity, one person can walk in 40 times by changing shoes, while a family of five in matching sneakers gets turned away as "one person." The counting rule (3 per hour) was fine. The identity was garbage. Rate limiting keys are exactly this: you're choosing what counts as "one requester," and that choice determines who you actually protect against and who you accidentally punish.

There is no universally correct key. Per IP, per user, per API key, and per tenant are four different bets about what a "requester" is, and each bet fails against a different kind of adversary. The skill isn't memorizing the four, it's mapping threat to key deliberately, the same way a security engineer picks a control based on what it actually stops.

What's actually happening.

A rate limiter needs to bucket incoming requests into groups, then apply the algorithm (fixed window, token bucket, whatever) per group. The key is the function that computes group membership from a request. Formally, and every request with the same key shares one counter.

That means the key determines two things at once:
The granularity of fairness, how finely you're slicing "who gets their own budget."
The cost of evasion, how easy it is for an attacker to get a new key and start over with a fresh budget.

Those two things are usually in tension. A coarse key (say, "the whole internet is one bucket") is impossible to evade but protects nobody individually. A fine key (say, "per unique request body hash") is trivially evaded but perfectly fair when it works. Real systems live in the middle, and the four common keys sit at different points on that spectrum.

Per IP.

The oldest and crudest key. Every request carries a source IP (or the header if you're behind a proxy), so it's free to compute and requires no authentication.

What it stops: unauthenticated, single machine abuse, a script kiddie hammering a login endpoint from one laptop, a misconfigured cron job retrying too fast.

How it fails:
NAT and shared IPs punish innocents. A university, a corporate office, or a mobile carrier's CGNAT can put thousands of real users behind one public IP. Rate limit that IP and you've rate limited the whole building.
Residential proxies and botnets defeat it trivially. An attacker with a few dollars can rotate through thousands of IPs, making per IP limits nearly free to evade at scale.
IPv6 makes "one IP" ambiguous. A single device can have a huge block of IPv6 addresses; do you key on the /64, the /56, or the full address? Get it wrong and you've built a limiter with a null effect.
is attacker controlled unless you strip and re set it at a trusted edge. If your app trusts a client supplied IP header, an attacker just sends a different one on every request.

Per IP is a floor, not a strategy. It's cheap insurance against the least sophisticated abuse and nothing more.

Per user.

Keyed on an authenticated identity, a session token or user ID after login. This is a meaningfully stronger identity than an IP because it survived an authentication check.

What it stops: one logged in account hammering the API, regardless of how many IPs or devices it's coming from.

How it fails:
It only exists after login. Anything pre auth, the login endpoint itself, signup, password reset, has no user identity yet, so per user limiting can't protect the exact endpoints attackers hit first. You need a different key (usually per IP) layered underneath for those.
Account creation is cheap for the attacker. If signup isn't itself protected, an attacker just mints new accounts to get new per user budgets, the identity is only as strong as the barrier to obtaining it.
Compromised or shared credentials blur the identity. A stolen API session used by a botnet still looks like "one user" to the limiter, so per user limiting doesn't distinguish the legitimate owner's traffic from the attacker's.

Per user is the right key once you're inside an authenticated boundary and want to stop one account from monopolizing shared resources, but it does nothing for the unauthenticated surface of your system.

Per API key.

Common in B2B and platform APIs: every integration gets an issued key, and the limiter counts against that key rather than the underlying user or IP.

What it stops: one integration or client application from overwhelming the API, and, critically, it lets you tie the limit itself to something you control the issuance of (see Lesson 7 on quotas).

How it fails:
Key leakage turns "one client" into "everyone who found the key." If a key ends up in a public GitHub repo or a mobile app's decompiled binary, every downstream copy shares one budget, and a leaked key is now a denial of service vector against its rightful owner.
One key can front thousands of end users. If a SaaS company builds on top of your API with a single backend key, that key represents an entire customer base making requests through one server. Rate limit the key too tightly and you throttle every one of their users; too loosely and a bug in their code can blow through what you thought was a safe ceiling.
Key rotation resets the counter, if rotation isn't handled deliberately, an attacker (or a legitimate client automating rotation) can get a clean budget on demand.

Per API key is a business identity as much as a technical one, it maps cleanly onto "this is one paying integration," which is exactly why it pairs so naturally with quotas and plan tiers later in this ladder.

Per tenant.

In multi tenant systems (most B2B SaaS), the tenant, the customer organization, is often the identity that actually matters, distinct from any individual user, IP, or key underneath it. A tenant might have 200 employees, using dozens of IPs, dozens of sessions, and several API keys, all logically "one customer."

What it stops: the thing per user and per API key both miss in a multi tenant system, one customer's aggregate load (across all their users, keys, and integrations) from starving every other customer on a shared backend. This is the key that makes fairness between customers possible at all.

How it fails:
Requires a tenant to be resolvable from the request, which is nontrivial when a single request could plausibly belong to multiple scoping levels (org, sub team, project). Get the resolution wrong and requests get mis attributed.
A large tenant's normal traffic can look identical to a small tenant's abuse. A 5,000 seat enterprise customer's Tuesday morning traffic spike may be larger in absolute terms than a malicious actor's attack against a small tenant, the key alone doesn't distinguish legitimate scale from abuse (that's Lesson 9).
Internal fan out multiplies invisibly. One tenant request can trigger many downstream service calls; if those downstream calls also get keyed per tenant, a single user click can consume a disproportionate slice of that tenant's own budget without them realizing why.

Per tenant is the key that exists to protect customers from each other, not to protect the system from a single bad actor, that distinction is why Lesson 9 (Fairness, Bursts, and Abuse) leans on it so heavily.

They compose, they don't compete.

None of these four keys is "the answer." Production systems layer them, because each one closes a gap the others leave open.

A single request is usually checked against more than one key at once, each key closes a gap the others leave open.

A login endpoint gets per IP limiting because there's no user yet. Once authenticated, the same request also gets checked per user. If that user's request goes through an API integration, it's also checked per API key. And if the whole system is multi tenant, it's also checked per tenant, so one customer's spike can't starve another customer even if every individual user and key within it is behaving reasonably. These aren't redundant, they're independent controls against independent threats, evaluated in the same request path.
Common misconception: "We rate limit per user, so we're covered." Per user limiting protects nothing before authentication succeeds, and protects nothing between one tenant and another. It's one layer, not the whole strategy, the login endpoint that per user limiting can't touch is usually the first thing attackers hit.

The workflow (copy this).

Use this each time you're deciding what to key a new limiter on. It's a threat first process, not a menu.
Name the specific threat you're defending against. Not "abuse" in general, something concrete: "credential stuffing against login," "one noisy customer starving shared infra," "a leaked API key being resold." Vague threats produce vague keys.
Ask: at the point this request hits the limiter, what identity is actually known? Pre auth, you only have network level facts (IP, TLS fingerprint, maybe a device cookie). Post auth, you have user/session. If it's a platform API, you have the API key. If it's multi tenant, you (should) have a tenant ID resolvable from the auth context.
Match the threat to the identity that the attacker cannot cheaply obtain more of. This is the real test. Can the attacker get a new IP for less effort than a new account? A new account for less effort than a new API key? Choose the key that costs the attacker the most to rotate, within what's actually available at that point in the request.
Check what the key does to a legitimate large actor. Would a real enterprise customer, a real NAT'd office, or a real high volume integration get unfairly throttled by this key? If yes, either the key is wrong or it needs a per tenant/per key ceiling above the raw count (previewed here, detailed in Lesson 9).
Decide if you need more than one key on this endpoint. Endpoints that transition from unauthenticated to authenticated (login, signup, password reset, OAuth callbacks) almost always need at least two: one for the pre auth network identity, one for the resulting account.
Write down the key choice and the threat it answers, next to the limiter config. This is the artifact below, it's cheap to write and it's the thing that stops the next engineer from "simplifying" your layered limits into one they don't understand the purpose of.

Produce the artifact.

Write a short key selection table for one real endpoint in a system you know (or a hypothetical one, if this is purely a learning exercise). This is the artifact you'd actually hand to a teammate or leave in a design doc.

Fill in a row (or three) for your own system. If you can't name the threat in column two, you don't yet know why the key in column three is correct, go back to step 1.

Pitfalls.
Trusting client supplied identity headers. If, a tenant ID, or any other key input can be set by the caller and isn't verified against something signed (a session, a validated API key), the key is trivially spoofable and the limiter enforces nothing.
Keying pre auth traffic per user. There is no user yet on the login or signup path, this is the single most common gap that lets credential stuffing and account creation abuse through untouched.
One key for endpoints with wildly different cost profiles. A cheap read and an expensive report generation call shouldn't necessarily share a bucket just because they share a key, the key answers "who," not "how expensive," and conflating them lets a user exhaust a shared budget on cheap calls and then get blocked from something unrelated (or vice versa).
Forgetting that a key can be too coarse or too fine. Per tenant is too coarse if you actually need to stop one abusive employee within an otherwise fine tenant; per user is too fine if the real threat is coordinated abuse spread across many accounts controlled by one actor. Match granularity to the threat, not to whatever identity happens to be handy.
Assuming IPv6 behaves like IPv4 for keying purposes. A raw per address key on IPv6 is nearly useless against an attacker with an allocated block; you generally need to key on a subnet prefix, and picking that prefix size is a judgment call, not a default.
Not revisiting the key when the threat model changes. A key chosen for "stop scrapers" doesn't automatically also stop "stop one enterprise tenant's runaway automation", new threats often need a new or additional key, not a tighter number on the old one.

Terms used.
Key, the function (and its output) that maps an incoming request to the identity a rate limit counter is tracked against.
NAT (Network Address Translation), a mechanism that lets many devices share one public IP address, which is why per IP keys can lump unrelated users together.
CGNAT (Carrier Grade NAT), NAT operated by an ISP across many customers at once, producing especially large shared IP populations., an HTTP header used by proxies to record the original client IP; attacker controlled unless stripped and re set by a trusted edge.
Tenant, in a multi tenant system, the customer organization a request logically belongs to, as distinct from the individual user or API key making it.
Credential stuffing, automated attempts to log in using large lists of previously leaked username/password pairs, typically distributed across many IPs to evade per IP limits.
Key rotation, replacing an issued API key with a new one, which resets whatever counters were tracked against the old key unless handled deliberately.

Going deeper.
Read your own edge/CDN and API gateway provider's documentation on what identity signals they expose to a rate limiter by default (raw IP, verified client IP, TLS fingerprint, custom headers), the available signal set differs by provider and by whether you're behind a proxy.
Look at how your authentication layer resolves tenant ID from a request today, and confirm it's derived from a verified source (a validated JWT claim, a server side session lookup) rather than a client supplied field.
If your system has any multi tenant surface, find one endpoint today that's keyed per user but not per tenant, and ask whether a single tenant's aggregate traffic (summed across its users) could currently starve a different tenant.

Check yourself.
Why can't a login endpoint be protected with a per user rate limit as its primary defense?
A B2B customer complains that their whole 300 person team gets rate limited together even though only a handful of employees are heavy users. What key is most likely being used, and what would fix it?
What makes an API key a stronger identity than an IP address, and what specific failure mode weakens that strength?
Why would a system deliberately apply two different keys to the same request instead of picking the single "best" one?
Name one situation where per tenant keying could unfairly throttle a legitimate customer, and explain why it's a key problem rather than an algorithm problem.

Answers
There is no authenticated user identity available yet at the point a login request arrives, "per user" requires a user to already be known, which is exactly what login is trying to establish. Pre auth traffic has to be keyed on something available before authentication, typically per IP (often paired with per account lockout after the fact).
Most likely per user (or per session) keying, where each of the 300 employees gets an individual small budget instead of a shared team level ceiling, but this is backwards from the complaint. The complaint describes the opposite failure: if they're being throttled "together," the system is probably keying per tenant with too low a ceiling for a large customer. The fix is either a per tenant limit sized to the customer's seat count/plan tier, or dropping to per user keying so individual heavy users are isolated instead of the whole tenant absorbing one person's load.
An API key is stronger than an IP because it's an explicitly issued credential with an owner, not an incidental network artifact shared by whoever happens to be behind the same router, it's much harder to obtain a new one cheaply. That strength weakens the moment the key leaks (checked into a public repo, embedded in a distributable client), at that point anyone with the leaked string inherits the "one identity" the limiter trusted.
Because a single request can carry multiple independent identities that fail differently, a request might have a spoofable IP but a verified API key and a verified tenant. Applying only one key means picking one failure mode to accept; layering keys means each control catches what the others miss (pre auth network abuse, single account abuse, single tenant abuse) without any one of them having to do all the work.
A large, legitimate enterprise tenant with thousands of real users can generate traffic volume that looks, in absolute numbers, like the traffic a malicious actor would generate against a smaller tenant, if every tenant shares the same flat per tenant ceiling, the big legitimate customer gets throttled purely for being large. This is a key/ceiling sizing problem, not an algorithm problem, because the token bucket or window logic underneath is working exactly as designed, it's counting correctly against the right identity, it's just been given a budget that doesn't match that identity's real scale.

TL;DR.
The key is who the limiter thinks "one requester" is, get it wrong and the algorithm underneath doesn't matter.
Per IP: free, works pre auth, but shared by NAT'd users and cheaply evaded by IP rotation.
Per user: strong once authenticated, but blind to everything pre login and to multiple accounts controlled by one actor.
Per API key: a business identity as much as a technical one, but a single key can front thousands of end users and leaks are catastrophic.
Per tenant: the fairness unit in multi tenant systems, protects customers from each other, but a flat ceiling punishes legitimately large customers.
Real systems layer multiple keys on the same request rather than picking one "best" key.
Always start from the specific threat, not the available identity, the threat tells you which key an attacker can't cheaply rotate past.
A key that's too coarse hides individual abuse inside a group; a key that's too fine misses coordinated abuse spread across many identities.
Document the key choice next to the limiter config, it's the artifact that keeps the next engineer from "simplifying" away a layer they don't understand.


Part 9. Where To Enforce.

Where to Enforce: Edge, Gateway, App.
Cheap abuse should die as far from the database as possible, layer limits across the edge, the gateway, and the application instead of picking one spot.

Tier: 5/10 The Enforcement Point Lesson handle:

Intuition.

Imagine a nightclub with a flood of people trying to get in at once. You don't handle that flood at the bar. You handle it at the front door, with a bouncer who can turn people away before they ever touch the coat check, the seating host, or the bartender. Each layer inside the club exists to do more refined, more expensive work, but only for people who already deserve to be there.

Rate limiting works the same way. A request that gets rejected costs the system something to reject, CPU cycles, a network round trip, a line in a log. The question "where do I enforce the limit?" is really the question "how cheaply can I reject this, and how much do I need to know about the requester before I can reject it correctly?" The earlier you can turn a request away, the less it costs you, but the earlier layers also know the least about who's asking and why. That tension is the whole lesson.

What's actually happening.

By Lesson 4 you already know what to key a limit on, IP, user, API key, tenant. This lesson is about where in the request's journey you check that key against its limit. A single HTTP request to a modern API typically passes through several distinct pieces of infrastructure before it reaches the code that actually does the work:
The edge / CDN, the outermost layer, often geographically distributed, that terminates the connection closest to the client.
The API gateway, a layer that sits in front of your application services, usually inside your own infrastructure (or a managed service you control), responsible for routing, auth, and cross cutting policy.
The application, your actual service code, which knows business logic, has access to the database, and understands what a given request means.

Each of these layers can enforce a rate limit, and each one trades cheapness for context in a different way.

The edge is the cheapest place to reject a request and the dumbest place to make a decision. At the edge you typically only know the client's IP address, maybe a TLS fingerprint, maybe some coarse geographic data, and the raw request rate. You do not reliably know who the user is, auth hasn't happened yet, or the edge doesn't want to pay the cost of validating a token for every packet. So edge limiting is necessarily blunt: "this IP is sending 500 requests per second, that's not a human, block it." It's built for volumetric abuse, scrapers, botnets, L7 DDoS, not for enforcing "this customer's plan allows 1,000 requests per day." The edge is also often shared infrastructure (a CDN provider's global network), so the limiter here is usually approximate by nature, it doesn't have a single global view of every counter, and it doesn't need one. Its job is triage, not precision.

The gateway sits closer to home. This is where you've usually already authenticated the request, or at least parsed an API key, so you can enforce limits keyed on identity rather than just IP: per user, per API key, per tenant. This is also the natural home for quota enforcement, "this plan gets 10,000 calls a month", because the gateway is a single chokepoint that every request for your API passes through, making it easy to maintain one consistent view of usage. The gateway is more expensive to run than the edge (it's doing real auth and lookup work) but far cheaper than letting the request reach application code, spin up a request handler, and touch a database connection pool.

The application is the most expensive and most informed layer. Only here do you actually know business specific facts: this endpoint is a heavy report generation call that costs 50x a simple GET; this specific action is only allowed 3 times per day regardless of the caller's general quota; this request, even though the caller has quota left, would push a shared resource over capacity right now. Application level limiting is where you enforce rules that are impossible to express generically, they require knowing what the code does, not just who's calling it. It's also your last line of defense: if the edge and gateway have holes (a bug, a misconfigured key, a bypass), the application layer is what stands between an abusive request and your database.

The core idea that ties this together: route and reject cheaply first, refine expensively only for what survives. You don't want every layer enforcing the same limit redundantly, that's wasted design effort and confusing to reason about. You want each layer catching a different class of problem, sized to what that layer can see and afford.

Takeaway: each layer rejects what it's cheaply able to recognize, so only requests that pass every cheap check ever reach the expensive one.
Common misconception: "We have a rate limiter at the gateway, so we don't need one in the app." Gateway limiting protects your infrastructure and enforces plan level quotas, but it can't know that this specific endpoint is disproportionately expensive, or that this specific action has a business rule independent of the caller's general quota (e.g., "max 3 password resets per account per hour" applies even to an admin key with huge general quota). Skipping the app layer means those rules simply don't exist.

The workflow (copy this).

A practical process for deciding what goes where, applied to a new API or a new endpoint:
List your threat/purpose categories first, not your layers. For each one, ask: is this about protecting infrastructure from volume, enforcing a business entitlement, or enforcing a domain specific rule? Volumetric abuse becomes edge. Plan entitlements becomes gateway. Domain rules becomes application.
Push each category to the cheapest layer that has enough information to enforce it correctly. If a layer doesn't have the identity or context to make the check meaningful, it doesn't belong there, a "per user" limit can't live at the edge if the edge never sees a user.
Accept redundancy at the boundaries, not everywhere. It's fine, good, even, for the gateway to also apply a coarse per IP ceiling as a backstop even though the edge already does volumetric filtering, in case the edge is bypassed or misconfigured. It's not fine to reimplement the same quota check in five different services.
Make sure a rejection at any layer looks the same to the client. Regardless of which layer said no, the client should get a consistent 429 with the headers your protocol design calls for (covered in Lesson 6), the caller shouldn't need to know your internal topology to understand "I got rate limited."
Decide what state each layer needs, and whether it can be local or must be shared. Edge nodes are usually fine with local, approximate counters (the whole point is they're distributed and don't want a central bottleneck). Gateway level quota enforcement usually needs a shared view (Redis or similar) because you need one true count across however many gateway instances are running, this is a preview of Lesson 8's shared counter problem, and it's the direct consequence of the enforcement point decision you make here.
Log and expose rejections per layer. You want to be able to tell, later, "60% of our rejected traffic never got past the edge, 30% failed quota at the gateway, 10% hit an app level business rule", that breakdown tells you whether your layering is doing its job.

Produce the artifact.

Take a real (or realistic) API you're familiar with, pick 3 4 of its endpoints, including at least one cheap read and one expensive write/report style endpoint. For each endpoint, fill out a table like this:

Then write two or three sentences for each row explaining why that check belongs at that layer, specifically, what information that layer has that makes the check meaningful there, and what would break if you moved the check one layer up (too coarse) or one layer down (too expensive/too late). If you can't justify a row with "this layer is the cheapest place that has enough context to make this decision correctly," redo it.

Pitfalls.
Treating the gateway as the only layer. It's tempting to put all rate limiting in one place because it's the one component that's obviously "supposed to" do policy. But a gateway only design means every DDoS style flood still costs you a full auth lookup before rejection, and it means expensive endpoint specific rules either get crammed awkwardly into the gateway's generic config or don't exist.
Treating the application as the only layer. The inverse mistake: "we'll just check limits in code, it's simpler." This means every abusive request pays the full cost of reaching your application servers and touching your database connection pool before being told no, exactly the cost you were trying to avoid.
Duplicating identical limits at every layer "to be safe." This doesn't add safety, it adds maintenance burden and a debugging nightmare when the three layers disagree about what the limit even is. Redundancy should be deliberate (a backstop) not accidental (nobody decided who owns this rule).
Forgetting that layers may not agree on identity. The edge might only know an IP; the gateway knows a user; the app might additionally know an account that the user belongs to. A limit meant to apply "per tenant" enforced accidentally at the wrong layer using the wrong identity concept will silently do something different than intended, e.g., limiting per individual user when the business rule was meant to be shared across a whole team.
Assuming the edge is "your" infrastructure. If you're using a third party CDN, its rate limiting knobs are whatever it exposes, you may not get a shared, precise counter, and you may not get fine grained keys. Design edge layer rules to fit what the platform actually offers, not what you'd build if you owned it.
No visibility into which layer is rejecting. If you can't tell whether your 429s are coming from the edge, gateway, or app, you can't tell whether your layering is actually working or whether one layer is silently doing all the work while the others sit idle.

Terms used.
Edge / CDN, the outermost network layer, often globally distributed, that terminates client connections closest to the requester; typically only sees IP level and connection level signals.
API gateway, an internal chokepoint in front of your application services responsible for routing, authentication, and cross cutting policies like quota enforcement.
Volumetric abuse, high volume traffic (scraping, botnets, floods) aimed at overwhelming infrastructure rather than exploiting a specific business rule.
Chokepoint, a single point every relevant request must pass through, making it a natural place to maintain one consistent view of state (like a quota counter).
Backstop, a deliberately redundant check at a later layer, meant to catch what an earlier layer missed or had bypassed, not to duplicate work needlessly.

Going deeper.
Compare this lesson's layering against Lesson 4's keys: notice that "what you key on" and "where you enforce" are two separate axes, an edge layer can't key on user identity even if you wanted it to, which is itself a reason certain keys belong at certain layers.
Look at how your own infrastructure (or a platform you use) documents its rate limiting knobs at the CDN/edge level versus what a typical API gateway product (open source or managed) exposes, compare the granularity of keys and rules each one actually supports.
Read ahead to Lesson 8 (Distributed Rate Limiting) with this lesson's "local vs shared state" point in mind, the enforcement point decision you make here is what determines whether you even need a shared counter at all.

Check yourself.
Why is edge layer rate limiting typically "blunt", keyed on IP rather than user or tenant?

Answers

Because the edge terminates the connection before, or without cheaply doing, authentication, it usually doesn't have a validated user or tenant identity to key on, only network level signals like IP. It's built for triage against high volume, low context abuse, not fine grained business rules.
Give an example of a rule that can only correctly live at the application layer, and explain why the gateway can't enforce it.

Answers

Example: "max 3 password reset attempts per account per hour," enforced independent of the caller's general API quota. The gateway typically enforces quota based on API key or user identity against a generic per plan allowance; it doesn't know this specific action has its own narrower, business specific rule distinct from general usage. Only application code that understands "this is a password reset, and password resets have their own limit regardless of remaining quota" can enforce it correctly.
Why is it reasonable for the gateway to enforce a coarse per IP cap even though the edge already does volumetric filtering?

Answers

Because it's a deliberate backstop, not accidental duplication, if the edge is bypassed, misconfigured, or (in the case of a third party CDN) simply doesn't offer precise enough controls, the gateway's coarse check catches what leaked through, at a cost that's still far cheaper than letting a flood reach application code and the database.
What breaks if you push a per tenant quota check down to the edge layer?

Answers

The edge generally doesn't have a notion of "tenant", it doesn't see authenticated identity, only network level signals like IP. A limit meant to be "per tenant" enforced using IP as a proxy will behave incorrectly: multiple tenants behind the same IP (e.g., a shared NAT or corporate network) get lumped together, and a single tenant using multiple IPs evades the intended limit entirely.
What's the practical benefit of logging which layer rejected a request, separate from just logging the rejection itself?

Answers

It tells you whether your layering strategy is actually doing its job, e.g., seeing that most rejections happen at the edge confirms volumetric abuse is being caught cheaply, while a spike in application layer rejections might mean a business rule is misconfigured or that abuse is slipping past earlier layers undetected. Without per layer visibility you can't tell whether one layer is silently doing all the work while others sit idle.

TL;DR.
Each layer trades cheapness for context: the edge is cheap to reject at but knows almost nothing about identity; the application knows everything but is the most expensive place to reject.
Route requests so the earliest layer that has enough information to decide correctly handles that category of check, volumetric abuse at the edge, plan entitlements/quota at the gateway, business specific rules at the application.
The edge typically only sees IP/network signals, it can't key on user or tenant identity because auth hasn't happened yet (or is deliberately skipped there for cost reasons).
The gateway is the natural chokepoint for quota enforcement because every request for your API passes through it, giving you one consistent place to track usage.
The application is your last line of defense and the only layer that can enforce rules requiring business context, but it's also the most expensive place to reject a bad request.
Redundancy across layers is fine when it's a deliberate backstop (e.g., a coarse gateway level IP cap behind edge filtering), it's a problem when it's accidental duplication nobody owns.
Rejections should look consistent to the client regardless of which layer produced them.
Local, approximate counters suit distributed edge nodes; shared, precise counters (e.g., Redis) suit gateway level quota enforcement, this choice is a direct consequence of where you enforce, and sets up Lesson 8.
Track which layer is producing your 429s, it's the feedback signal that tells you whether your layering is actually working.


Part 10. The 429 Protocol.

429, Retry After, and Rate Limit Headers.
Turning a rejection into a conversation, 429, Retry After, and RateLimit headers that tell a client when to come back and how much is left.

Tier: 6/10 The Protocol Lesson handle:

Intuition.

Imagine a bouncer at a club who only ever says "no." No explanation, no "try again in ten minutes," no "we're full but you're near the front." Every rejected guest either storms off or, worse, walks straight back to the door and asks again immediately, over and over, adding load to the exact person trying to manage the line.

Now imagine a bouncer who says: "We're full. Come back in ten minutes, and by the way, tonight's cap is 200 people, we're currently at 200." That single sentence changes everything. The guest knows it isn't personal, knows exactly when to retry, and knows the rules of the room. They wait. They don't hammer the door.

That second bouncer is what a well designed 429 response is. Rate limiting isn't just a wall, it's a wall with a sign on it. The algorithms from Lesson 3 (token bucket, leaky bucket, sliding window) decide whether to reject a request. This lesson is about how you communicate that rejection so the client can behave well instead of badly. Get this wrong and your rate limiter, which exists to protect you from load, becomes a generator of load: clients that don't know when to retry just retry immediately, in a tight loop, forever.

What's actually happening.

A rate limit rejection is an HTTP response like any other, and HTTP already has a status code for it: 429 Too Many Requests (defined in RFC 6585). It sits in the 4xx family, it's the client's "fault" in the narrow HTTP sense that they need to change their behavior, but unlike a 400 (malformed request) or a 404 (wrong URL), a 429 says nothing is wrong with the request itself. It would have succeeded at a different time. That distinction matters enormously to how a client should react: retrying a 400 forever is pointless, but retrying a 429 later is exactly correct.

A bare 429 with no body and no headers technically satisfies the protocol, but it's the silent bouncer. It tells the client to stop, but not for how long, and it gives the client no way to avoid getting rejected next time. Two header families fix that:

is the older, simpler one, inherited from the 503 Service Unavailable use case. It tells the client either a number of seconds to wait, or an absolute HTTP date after which it's safe to retry. It answers exactly one question: when can I come back? It says nothing about why or how much room there is.

The RateLimit header family (, and vendor variants like ) is richer. It answers: what's my ceiling, how much do I have left right now, and when does the window reset? Critically, these headers are useful on every response, not just 429s, a well behaved client watches tick down on successful 200s and slows itself down proactively, before it ever gets a 429. That's the real prize: a 429 is damage control; headers on 200s are prevention.

You'll see two header namings in the wild. (with the prefix) is the de facto convention plenty of major APIs still use, dating from before there was a standard. (no prefix) comes from an IETF draft standard aiming to formalize this space. As of this writing, treat the IETF form as the direction things are heading and the form as legacy but common, check the specific API or gateway you're integrating with rather than assuming either one, since adoption is uneven and this is exactly the kind of detail that changes over time.

There's a second, distinct signal worth naming here too: quota exhaustion errors (Lesson 7 territory, "you've used your monthly allotment") are sometimes surfaced as 429 and sometimes as 402 or a custom 4xx, because they're a business rules rejection, not a traffic shaping one. This lesson is about the traffic shaping 429, "you're going too fast right now", not "you've spent your plan's budget for the month." The headers below are for the former; don't reuse to mean "upgrade your plan."

Headers on a 200 are prevention; headers on a 429 are damage control, a good client uses both.

The other thing "actually happening" is a negotiation between the server telling the truth and the client choosing to believe it. is a promise, not a guarantee: the server is telling the client its best estimate of when the window resets, based on whatever algorithm is enforcing the limit. If it's a fixed window, that's trivial, seconds until the window boundary. If it's a token bucket, it's "seconds until at least one token refills," which is a slightly fuzzier calculation. If it's a leaky bucket, similarly, it's queue drain time. The server has to actually compute this correctly, not hardcode a value, or clients calibrate to a number that's wrong and either hammer too early or wait needlessly long.
Common misconception: "429 means the server is overloaded, like a 503." No, 429 means this specific caller has exceeded their allowance. The server itself may be perfectly healthy and serving every other client normally. Conflating the two leads people to build fallback logic (like failing over to a backup region) that doesn't fix anything, because the problem isn't server health, it's this client's request rate against this key.

The workflow (copy this).

This is the response contract to implement whenever your rate limiter rejects a request. Apply it at whatever enforcement point (Lesson 5) is doing the rejecting.
Set the status code to 429, never 503 or 403. 503 implies the server is down; 403 implies a permissions problem. Neither is what happened.
Always include on the 429 response, in seconds (simplest, avoids clock skew issues with HTTP dates). Compute it from your actual limiter state, time until the fixed window rolls over, time until the next token, time until the leaky bucket has room, don't hardcode a flat number across all algorithms.
Include the triad on every response, success or reject: (the ceiling for this key in this window), (what's left right now), (seconds until the count resets). Putting these on 200s too is what lets clients self throttle before they ever hit a 429.
Put a short, structured reason in the response body, not just the headers, some HTTP clients and proxies strip or don't expose headers to application code, so the body is the fallback channel. A small JSON object with an error code and human readable message is enough; don't invent an elaborate schema.
Key the headers to the same key you rate limited on (Lesson 4), if you limited per API key, the remaining count is that key's remaining count, not a global one. Reporting the wrong scope's numbers is worse than reporting none, because it actively misleads the client's backoff math.
Document the header contract wherever your API is documented, and keep it stable, clients write backoff code against these exact header names, and renaming them is a breaking change even though it "just" touches headers.
Never let the 429 path be more expensive than the request it's rejecting. Computing and attaching these headers should be cheap (a counter read), not a fresh trip to a slow store, Lesson 8 covers where that counter actually lives.

The 200 path teaches the client to slow down before it ever needs the 429 path to stop it.

Produce the artifact.

Write out the exact HTTP response your service should send for a rejected request under a token bucket limiter, given: limit = 100 requests per 60s window, this key has 0 tokens remaining, and the bucket refills 1 token every 0.6s (so the next token arrives in 12 seconds because 8 tokens' worth of time has already partially elapsed, pick any consistent number and show your math).

Your artifact should look like this:

Now do the same for a successful request that leaves 17 of 100 tokens remaining, with the next full reset (bucket back to 100) 34 seconds away:

Notice is absent on the 200, it's only meaningful on a rejection. is present on both, because it's informational at all times, not just when you're blocked.

Pitfalls.
Sending a 429 with no at all. The client has no signal and typically falls back to either immediate retry (bad, adds load right when you're trying to shed it) or an arbitrary fixed backoff baked into the client library (better, but uncoordinated with your actual window).
Hardcoding to a constant regardless of which algorithm or window state produced the rejection. If your fixed window resets in 3 seconds but you always say "60," clients wait far longer than necessary; if you undershoot, they hammer you again before the window's actually open.
Using 503 instead of 429. This is the single most common mislabeling. 503 tells load balancers, monitoring, and client retry logic "the server is unhealthy", which can trigger circuit breakers, failovers, or alerting for a condition that isn't actually a server health problem.
Reporting global numbers when the limit is per key (or vice versa). If reflects some aggregate the client doesn't have, its self throttling math is calibrated to the wrong thing.
Forgetting the headers on success responses. A 429 only header strategy means the client only learns it's near the limit at the exact moment it's already been rejected, reactive, not preventive.
Not exposing headers through a CORS enabled browser client. If your API is called from a browser, and headers must be listed in, or JavaScript fetch code literally cannot read them even though they're on the wire. This is a very common silent failure.
Treating as authoritative down to the millisecond. It's a hint computed against server side state that keeps moving. Clients should add jitter (a small random delay on top) rather than retrying at the exact instant elapses, otherwise every throttled client retries in the same instant and you get a synchronized thundering herd right at the reset boundary.
Confusing this 429 with a quota exhaustion rejection. "You're going too fast" (seconds scale, retry soon) and "you're out of monthly quota" (month scale, retry never helps, only paying/upgrading does) are different failure modes and deserve different bodies, even if they share the 429 status code. Don't attach a (30 days) to a quota message and call it the same pattern, say so explicitly in the body instead.

Terms used.
429 Too Many Requests, the HTTP status code (RFC 6585) reserved for rate limit rejections; distinct from 503 (server unavailable) and 403 (forbidden)., an HTTP header (also used by 503 responses) giving a delay in seconds or an absolute date after which the client may retry.
/ /, the header family (IETF draft standard; also seen with an legacy prefix) reporting the ceiling, remaining allowance, and time to reset for the current window, present on both allowed and rejected responses.
Jitter, random variation added to a client's computed retry delay so that many simultaneously throttled clients don't all retry at the exact same instant.
Thundering herd, a load spike caused by many clients retrying in synchronized lockstep, often self inflicted by a naive shared backoff formula., the CORS response header a server must set to let browser JavaScript read non default response headers like.

Going deeper.
Read RFC 6585 (the section defining 429) to see the original, narrow intent of the status code, it's short.
Read the IETF "RateLimit header fields for HTTP" draft to see the reasoning behind standardizing over the older convention, and check its current status (drafts evolve).
Look at how a couple of major public APIs you already use document their rate limit headers, compare naming, units (seconds vs. epoch timestamps for Reset), and whether they expose headers on success responses too. The variation across real APIs is itself instructive.
Look up exponential backoff with jitter as a client side pattern, it's the natural complement to server side, for the case where a client library wants sane defaults even without header guidance.

Check yourself.

Questions
Why is 429 the correct status code instead of 503, even though both mean "you didn't get what you asked for right now"?
What does tell the client that does not, and vice versa?
Why should headers appear on successful (200) responses, not just on 429s?
A browser based client says it can't read your header even though you can see it in the raw HTTP response with curl. What's the likely cause?
Why should a client add jitter on top of the value instead of retrying at exactly that many seconds?

Answers
503 signals the server itself is unhealthy or unavailable, which can trigger failovers, circuit breakers, or paging, none of which fix a per key rate limit. 429 correctly scopes the problem to this caller's request rate, leaving the server's health status untouched.
answers "when can I try again" (a delay or timestamp); it says nothing about capacity. answers "how much room is left right now" but doesn't tell you when that number will change. They're complementary, one is temporal, one is quantitative.
Because headers on a 429 are purely reactive, the client only learns it's near the edge after being rejected. Headers on 200s let a client watch Remaining trend downward and slow itself proactively, avoiding the 429 entirely.
CORS: the server needs to list (and any other custom headers) in. Without it, browsers hide those headers from JavaScript even though they're present on the wire.
Without jitter, every client throttled at the same moment computes the same wait and retries in the same instant, recreating a load spike right at the reset boundary, a self inflicted thundering herd. Jitter spreads retries out.

TL;DR.
A rate limit rejection should be 429 Too Many Requests, never 503 (server health) or 403 (permissions).
tells the client when to come back (seconds or an HTTP date); compute it from real limiter state, don't hardcode it.
The / / header family reports ceiling, remaining, and reset time, put it on every response, not just 429s, so clients can self throttle before they're rejected.
is the common legacy prefix; (no prefix) is the IETF draft direction, check what the specific system you're integrating with actually uses.
Headers must be readable: for browser clients, list them in or JavaScript can't see them.
Key the reported numbers to the same key you rate limited on (per IP, per user, per tenant), mismatched scope misleads client backoff math.
Clients should add jitter on top of to avoid synchronized thundering herd retries.
Traffic shaping 429s ("too fast") and quota exhaustion rejections ("out of monthly allowance," Lesson 7) are different failure modes, don't reuse the same semantics for both.
A body level error message is a necessary fallback since some clients/proxies don't surface headers to application code.


Part 11. Quotas As Entitlements.

Quotas as Plan Entitlements.
Rate limits protect the second, quotas sell the month, quotas turn allowance into a product decision, not just a defense mechanism.

Tier: 7/10 Quotas as Product Lesson handle:

Intuition.

Everything so far in this guide has been about defense. Fixed windows, token buckets, sliding windows, per key selection, edge vs gateway vs app enforcement, 429s and headers, all of it exists to answer one question: is this caller going too fast, right now? That's a rate limit. It lives on the timescale of seconds.

Quotas ask a completely different question: has this account used up what it's paid for, this month? That's a business question wearing an engineering costume. A quota isn't there to protect your database from a thundering herd, a well behaved customer hitting their monthly quota is, by definition, not attacking you. They're using the product. The quota exists because your pricing page drew a line, and someone has to enforce the line.

This distinction matters because it changes who owns the number. A rate limit's value (100 requests/second) is set by an engineer looking at what the database can survive. A quota's value (10,000 API calls/month on the Starter plan) is set by whoever wrote the pricing page, informed by unit economics and what a customer will pay. If you conflate the two, if your "rate limiter" is secretly also your billing enforcement, you'll find yourself paged at 2am because Sales changed a customer's plan and nobody told the code.

What's actually happening.

A rate limit and a quota are both "count events against a key and reject over some threshold," which is why it's tempting to build one mechanism and call it done. But look at what varies:

Both can share plumbing, a counter behind a key, incremented per request, checked against a threshold, but they are configured, owned, and reasoned about separately. A request can pass its rate limit (you're not bursting) and still fail its quota (you're over for the month). It can also do the reverse in some designs: some products let you burst past the instantaneous rate limit but still meter every request against quota. They are orthogonal checks, not the same check at two granularities.

The quota's real job is turning plan tiers into enforceable allowances. Your pricing page says "Free: 1,000 calls/month, Pro: 100,000 calls/month, Enterprise: custom." Somewhere in the system, that sentence has to become a number attached to an account, a metering process that increments as calls happen, and a decision about what happens at the boundary. That decision is where quotas stop being a counter and start being a product.

Metering: the part that has to be right.

A rate limiter can be approximate, if it's off by a few requests during a burst, nobody notices. A quota usually can't be, because it's the input to a bill or a contractual allowance. If you undercount, you give away free usage and erode margin. If you overcount, you cut off a paying customer early and generate a support ticket (or worse, a churn event) over an error that was entirely yours.

This asymmetry drives real design choices:
What counts as a billable unit? Is it every HTTP request, or only successful ones? Does a request that gets rate limited (429) still consume quota? (Usually not, you don't charge someone for a request you refused to serve.) Does a request that errors on your end (500) consume quota? (Usually not, that's your fault, not their usage.) This has to be defined precisely, because "roughly one call per request" is not a billing policy.
When is usage recorded? At request in time, or after a successful response? Recording at request in is simpler and matches rate limiting instincts, but it means a request you fail to serve still cost the customer quota unless you explicitly reconcile it.
Where does the count live? It cannot live only in the same in memory or per node structure a rate limiter might tolerate being approximate. Quota counts are usually the same shared, durable counter problem covered in the next lesson (distributed rate limiting), except here, "durable" often means it also has to survive restarts and reconcile with a billing system, not just be consistent across servers for a few seconds.
How often does it get reconciled against the source of truth? Many systems separate a fast, slightly approximate live counter (for the "you have 340 calls left" UI number and for cutting off obviously over limit callers immediately) from a slower, exact batch reconciliation (for the actual invoice). The live counter can be wrong by a little; the invoice can't be wrong at all.
Common misconception: "The rate limiter already counts requests, so quotas are basically free, just count for longer." The window length is the least important difference. The real differences are ownership (who's allowed to change the number), precision requirements (approximate vs must reconcile to a bill), and consequence (retry vs upgrade or pay). Treating a quota as "a rate limit with a bigger window" is how you end up with a billing system that has no audit trail and a pricing page that lies.

Over quota is a business decision, not a status code.

When a caller trips a rate limit, the answer is uniform: 429, wait, retry. When a caller trips a quota, "reject everything" is one option among several, and often the wrong one. What actually happens over quota is a product decision that should be made by whoever owns pricing, not defaulted to by whoever wrote the metering code:
Hard cutoff. Every request over quota gets rejected until the period resets or the plan is upgraded. Simple, predictable, but can turn a good customer's bad month into a churn event, imagine a customer's product goes viral and your API starts returning errors to their users right when things are going well for them.
Soft cap / throttle. Requests still succeed, but are rate limited harder (or served with degraded priority) once quota is exceeded. Keeps the customer's product running while making the overage uncomfortable enough that they notice and upgrade.
Overage billing. Requests over quota succeed and simply get billed at a per unit overage rate. This is the friendliest option for the customer and the most lucrative for you, but it requires metering to be accurate enough to bill on, which is a much higher bar than "accurate enough to rate limit on."
Grace buffer. A small overage (say, 5 10%) is silently absorbed before any of the above kicks in, to avoid punishing a customer for one noisy day. This trades a small amount of margin for a lot of goodwill and fewer "why did you cut me off, I was only 3 requests over" tickets.

None of these is "more correct" than the others, they're different bets about what kind of relationship you want with an over quota customer. A usage based infrastructure API (think: something billed like cloud compute) usually wants overage billing, because the business model already expects usage to scale unpredictably and wants to capture that revenue. A seat based SaaS tool bundling in some API calls as a convenience usually wants a hard cutoff with an upsell prompt, because the API access was never the product being sold. The engineering mistake is picking one of these once, in code, without a mechanism for it to differ by plan tier or be changed by whoever owns pricing without a deploy.

Rate limits and quotas are two separate gates on the same request, passing one says nothing about the other.

The workflow (copy this).

A practical sequence for adding quota enforcement to a system that already has rate limiting:
Get the entitlement model from product, not from engineering guesswork. For each plan tier, what's the allowance, what's the period (daily? monthly? does it roll over?), and what's the over quota policy? Write this down as data, not as a mental model, it needs to live somewhere product can see and change it.
Decide the billable unit precisely. One API call = one unit? Do failed/rejected requests count? Are some endpoints weighted differently (a bulk export endpoint costing more "units" than a single record read)? Get this in writing before you write a counter, because changing it later is a customer facing, possibly refund triggering event.
Attach the entitlement to the account/tenant, not to a request. The quota's key is almost always the billing entity (account, org, tenant), see the "Choosing What to Count Against" lesson, because that's who's being billed, even if individual API keys or users within that account make the calls.
Build (or reuse) a durable, shared counter for the period. This is the distributed rate limiting problem, but with a longer window and a harder correctness requirement. Many teams reuse the same Redis backed shared counter infrastructure as their rate limiter, just keyed and windowed differently.
Separate the fast check from the exact record. The request path needs a cheap, fast "are they roughly under quota" check to decide whether to serve. The billing path needs an exact, reconciled record of what was actually served. These can be the same system if it's fast and exact, but many systems accept eventual consistency on the live counter and reconcile nightly/hourly against an append only usage log.
Implement the over quota policy as configuration per plan, not as a code branch. "Free tier hard cuts, Pro tier soft throttles, Enterprise tier overage bills" should be three rows of config, not three special cases wired into the request handler.
Expose remaining quota to the customer before they hit it. A response header or a dashboard number ("you have 340 calls left this month") turns a surprise cutoff into an expected event. This is the quota equivalent of RateLimit headers from the previous lesson, and it does more to prevent support tickets than any amount of clever throttling logic.
Instrument who's near their limit, and tell your sales/success team, not just the customer. A customer approaching quota is a signal, either an upsell opportunity or a churn risk, depending on whether they're happy. This is the one place where a rate limiting concept (a threshold) becomes a genuinely commercial signal.

Produce the artifact.

Write a one page quota policy table for a hypothetical product with three plan tiers (Free, Pro, Enterprise). For each tier, specify:
The allowance and period (e.g., "10,000 calls/month")
The billable unit definition (what counts, what doesn't)
The over quota policy (hard cutoff / soft throttle / overage billing / grace buffer) and why that policy fits that tier's customer relationship
What the customer sees when they're near or over quota (header, email, dashboard banner)

Then write two or three sentences justifying why the Free tier's policy differs from the Enterprise tier's policy, this is the part that proves you understand quotas as a business lever, not just a bigger rate limit.

Pitfalls.
Letting the rate limiter's window double as the quota window. A 100 req/sec rate limit and a 10,000/month quota are unrelated numbers set by unrelated people for unrelated reasons. Wiring them into the same config value means a capacity driven change accidentally becomes a pricing change.
Metering requests that never should have counted. Charging quota for requests you rejected with a 429, or for requests that 500'd because of your outage, is the fastest way to generate "why was I billed for your downtime" tickets.
No grace buffer, ever. A customer who's 2% over on the last day of the month, right before their auto renewal resets the counter anyway, does not need to see a hard cutoff. Absolute precision at the exact threshold usually isn't worth the goodwill it costs.
Hard coding the over quota policy in the request handling code path. When product wants to change Enterprise from hard cutoff to overage billing, that should be a config change or a database row update, not a pull request.
Treating the live "remaining quota" counter as if it must be exactly correct in real time. Chasing perfect real time accuracy on the live counter (at the cost of adding synchronous cross region calls to every request) is usually the wrong tradeoff, approximate live, exact reconciled is almost always the better split.
Forgetting quota resets need to be observable too. If a quota silently resets on a billing boundary with no signal to the customer or to your own metrics, a sudden traffic spike from a customer who was previously quota suppressed can look like an attack to your rate limiter, when it's actually pent up legitimate demand released all at once.
Assuming quota key = rate limit key. They're often the same (account/tenant), but not always, an Enterprise account might have one quota shared across many API keys used by different teams, while each of those API keys still has its own, separate rate limit to keep one team's burst from starving another's request per second budget.

Terms used.
Entitlement, what an account is allowed to do or consume, as defined by its plan; the quota is entitlement made enforceable.
Billable unit, the precisely defined thing being counted against quota (a request, a record processed, a token, a GB transferred).
Metering, the process of recording usage as it happens, feeding both the live quota check and the eventual billing record.
Over quota policy, what happens once an account exceeds its allowance: hard cutoff, soft throttle, overage billing, or grace buffer.
Overage, usage beyond the plan's included allowance, often billed at a separate per unit rate.
Reconciliation, the process of correcting a fast/approximate live counter against an exact, durable record of what actually happened, usually run on a schedule rather than per request.
Grace buffer, a small amount of overage silently absorbed before any over quota policy takes effect.
Billing period, the window a quota resets on (daily, monthly, annual), distinct from a rate limit's window.

Going deeper.
Compare how usage based infrastructure products (billed like utilities: pay for exactly what you use, overage is the default expectation) differ in quota philosophy from seat based SaaS products (API access is a bundled convenience, not the core sale), the difference explains almost every over quota policy choice you'll encounter.
Look at how "soft launch"/beta quota policies (generous, rarely enforced, mostly for visibility) differ from GA quota policies (enforced, tied to billing) in products you use, many products deliberately don't enforce quotas hard during a beta to avoid punishing early adopters for helping test the product.
Consider how quota design changes for asynchronous or batch workloads (a single "job" that fans out into thousands of underlying calls) versus synchronous request/response APIs, the billable unit question gets much harder when one customer action doesn't map 1:1 to one server request.

Check yourself.
A request passes its rate limit check but fails its quota check. What HTTP level outcome would you expect, and how is the reason communicated differently than a rate limit rejection?
Why shouldn't a 429 rejected request usually count against quota, even though it did technically hit your server?
Name two reasons a quota counter needs to be more precise than a rate limit counter typically does.
Give one product reason a company might choose overage billing over a hard cutoff, and one reason a different company might choose the opposite.
Why is "attach quota to the same key as the rate limit" not always correct?

Answers
Still a rejection (commonly still surfaced with a 4xx, though not necessarily the exact 429 semantics, some APIs use a distinct code or a body level error), but the reason is "quota exceeded for this billing period," not "slow down", and the remedy is different: upgrade plan or wait for period reset, not retry after a few seconds.
Because the customer didn't get a successful response, charging for a request you refused to serve bills them for your enforcement, not their usage, which is unfair and generates disputes.
(a) It feeds a bill or contractual allowance, so being wrong has direct financial/trust consequences, unlike a rate limit being briefly imprecise during a burst. (b) It has to survive restarts and reconcile against a durable, auditable record over a much longer window (a month) rather than just staying roughly consistent across servers for a few seconds.
Overage billing fits a usage based infrastructure product where unpredictable scaling is the expected business model and capturing that revenue matters more than a hard boundary. A hard cutoff fits a seat based SaaS product where API access is a bundled convenience, not the core sale, and the company would rather upsell a plan than manage variable billing for a feature that isn't the product's main value.
Quota is usually tied to the billing entity (account/tenant), while rate limits are often tied to a narrower key (a specific API key or user) to prevent one team or integration within a larger account from starving others of throughput, the two keys serve different purposes even when they're nested under the same account.

TL;DR.
Rate limits protect the second (is this caller going too fast right now); quotas sell the month (has this account used its allowance), same shaped mechanism, different owner, different purpose.
A request can pass its rate limit and still fail its quota, and vice versa in some designs, they're orthogonal checks.
Quota's value is set by product/pricing, not engineering capacity; keep it in config, not code.
Define the billable unit precisely: what counts, what doesn't (rejected and errored requests usually shouldn't).
Metering needs a durable, shared counter, plus a slower exact reconciliation against the live approximate check.
Over quota is a business decision with real options: hard cutoff, soft throttle, overage billing, grace buffer, pick per plan tier, not once globally.
Expose remaining quota before the customer hits it; a surprise cutoff is a support ticket and a trust hit.
Quota key (often the billing account) and rate limit key (often a narrower API key/user) can and often should differ.


Part 12. Distributed Rate Limiting.

Distributed Rate Limiting.
Once you have more than one server, "count requests per key" stops being a local variable problem and becomes a distributed systems problem.

Tier: 8/10 The Shared Counter Lesson handle:

Intuition.

Picture a nightclub with one bouncer and one clipboard. The bouncer writes a tally mark every time someone walks in, and turns people away once the tally hits capacity. Simple, one bouncer, one clipboard, one source of truth.

Now the club becomes a chain. Five identical clubs open across the city, all sharing the same brand and the same "200 people max" policy, but each has its own bouncer and its own clipboard. A customer who gets turned away at Club A can simply walk to Club B, where the tally reads zero. The chain's real headcount could be 1,000 people while every individual clipboard insists it's under quota. The limit was real at each doorway and completely fictional for the business as a whole.

This is exactly what happens when you scale a rate limiter horizontally without changing its counting strategy. A counter that lives in one process's memory is a clipboard at one doorway. The moment you run N instances of your service behind a load balancer, you have N clipboards enforcing what was supposed to be one global rule. Fixing this is not about a smarter algorithm, the algorithms from Lesson 3 (token bucket, sliding window, leaky bucket) all still apply. It's about where the count lives and what you're willing to pay to keep it truthful.

What's actually happening.

Every rate limiting algorithm needs mutable state: a counter, a bucket fill level, a timestamped log of recent hits. In a single process app, that state is just a variable or a hash map sitting in the process's memory, reads and writes are effectively instantaneous and always consistent, because there is only one copy.

Horizontal scaling breaks the "only one copy" assumption. A load balancer spreads requests from the same client across multiple app instances (round robin, least connections, sometimes session sticky), and each instance is a separate process with its own memory. If each instance keeps its own in memory counter for a given key, that key's true request count is the sum across however many instances happened to receive traffic for it, but no single instance knows that sum. Each instance only knows its own slice.

The failure mode is quota inflation, and it scales with fleet size: a client capped at 100 requests/minute against a naive 4 instance in memory limiter can get roughly 400 requests/minute through, simply by having its requests happen to land on all four instances (which, with a random or round robin load balancer, they will). The limit isn't wrong, it's just being independently and honestly enforced four times instead of once.

There are two broad ways to fix this, and they trade accuracy for latency in opposite directions:

1. A shared counter (centralize the state). Move the counter out of process memory and into something every instance can read and write, almost always Redis, chosen for its speed and its atomic increment/expire primitives. Every instance, on every request, makes a network call to Redis to check and increment the count for that key. Now there is exactly one clipboard again, and every bouncer writes to it. This restores correctness (modulo race conditions, discussed below) at the cost of a network round trip on the hot path of every single request. That round trip also becomes a shared dependency: if Redis is slow or unreachable, every rate limit check everywhere is slow or unreachable.

2. Node local approximation (decentralize, then reconcile). Keep counting in local memory for speed, but stop treating each instance's count as final. Two common strategies:
Static allocation: give each of N instances 1/N of the global limit up front (100 req/min limit, 4 instances each gets 25/min locally). No network calls at all, but it's rigid, if traffic for one key skews to one instance (common with sticky sessions or geographic routing), that instance rejects requests while others sit under quota, even though the global count is well within budget.
Periodic sync / gossip: each instance counts locally and periodically pushes its count to a shared store or its peers (e.g. every 1 3 seconds), then adjusts its local view. This smooths out skew better than static allocation but reintroduces a staleness window, for that sync interval, the global count each instance believes is true is out of date, so a burst can still slip through before the fleet wide numbers catch up.

Neither local approach eliminates network calls entirely if you want them to stay accurate over time, they just move the network cost off the hot path (every request) and onto a background path (periodic sync), which is the whole point: you're trading some accuracy for a lot less latency and a lot less load on the shared store.

There's a second problem hiding inside the "shared counter" fix: even one Redis instance isn't automatically safe under concurrency. If two requests for the same key arrive at nearly the same instant and each does a plain "read count, check if under limit, write count+1" as three separate steps, both can read the same pre increment value, both conclude they're under limit, and both proceed, a classic race condition called check then act. The fix is to make the read check write a single atomic operation, which Redis supports via INCR (atomic increment, returns the new value in one round trip) combined with EXPIRE for windowing, or via a small Lua script executed atomically inside Redis for anything more elaborate than a single counter (e.g. implementing token bucket or sliding window log logic server side). The atomicity is what makes "shared counter" actually shared and not just "counter that many people are racing to update."

Takeaway: there is no free option, you choose exact and slower, cheap and skewed, or cheap and stale.

The right choice depends on what the limit is for. A limit protecting against a targeted abuse spike (someone hammering a login endpoint) needs to be closer to exact and low latency in its reaction, a shared counter, or a very short sync interval, is worth the cost. A limit that exists mainly to keep a plan tier quota roughly honest over a billing month can tolerate a much looser, cheaper node local approximation, because being off by a few percent over a month matters far less than being off by 4x over one abusive minute.
Common misconception: "Just use Redis and the problem is solved." Redis solves the multiple clipboards problem, but only if every increment is atomic, a naive get then set from your app code recreates the race condition inside Redis itself, just one network hop later. And Redis being shared means it is now a single point of latency (every request pays a round trip) and, if not made highly available, a single point of failure for every rate limited endpoint in your system.

The workflow (copy this).

A repeatable way to decide how to distribute a rate limiter's state, once you already know the algorithm (Lesson 3), the key (Lesson 4), and the enforcement layer (Lesson 5):
Ask whether this limit is single instance to begin with. If the enforcement point is a single edge/CDN layer or a single gateway instance, you don't have this problem yet, skip to Lesson 6. This lesson only applies once the enforcing layer is horizontally scaled.
Classify what the limit protects. Abuse/security limits (login attempts, expensive endpoint hammering) want low tolerance for overshoot. Product/UX limits (general API rate limits, soft nudges) can tolerate more slack in exchange for speed.
Pick a default: shared counter. Start with a Redis backed atomic counter (INCR/EXPIRE, or a Lua script for token bucket/sliding window logic) unless you have a specific reason not to. It's the correct baseline because it's actually correct.
Identify whether the shared counter's added latency or added dependency is a problem. Ask: does this endpoint's normal latency budget have room for one more fast network round trip (Redis calls are typically sub millisecond to a few ms if co located)? Is a Redis outage acceptable to fail open (let traffic through) or must it fail closed (block traffic), and which is worse for this endpoint?
If the shared counter is too costly, degrade to node local, deliberately. Choose static split for simplicity and zero network cost if traffic is well distributed across instances; choose periodic sync if traffic can skew and you need the fleet to self correct. Name the staleness window or skew tolerance you're accepting out loud, in a comment or a design doc, an implicit tradeoff nobody chose on purpose is how a 4x overshoot becomes a surprise.
Decide the Redis failure behavior explicitly. "If Redis is unreachable, what happens to every request during that outage?" is a question every shared counter design must answer before shipping, not discover during an incident.
Instrument it. Emit the count of rejected requests, the observed skew between instances (if node local), and Redis call latency/error rate (if shared). You cannot tell these two failure modes apart from the outside without visibility into which one is happening.

Produce the artifact.

Write a one page Distributed Counting Decision for one rate limit in a system you know (real or hypothetical, a login endpoint, a public API tier, a webhook receiver). Answer, in your own words:
The limit: what key, what threshold, what window (from Lessons 3 4).
The fleet: roughly how many instances enforce this limit, and how traffic is routed to them (round robin? sticky? geographic?).
Classification: is this primarily an abuse protection limit or a product quota limit? Justify in one sentence.
Chosen strategy: shared counter, static split, or periodic sync, and why, given (2) and (3).
The tradeoff you accepted, named explicitly: e.g. "up to a 3 second staleness window, meaning a burst of up to (limit x instances / 3 second interval share) could pass before the fleet self corrects" or "one Redis round trip added to p99 latency; Redis outage fails open because blocking login for everyone is worse than a temporary limit bypass."
What you'd monitor to know if the tradeoff is biting you in production.

This is the artifact a staff engineer would actually want to see before approving a rate limiting design, not the algorithm, which is usually the easy part, but a clear eyed statement of which inaccuracy you chose and why.

Pitfalls.
Treating "we use Redis" as automatically correct. Non atomic get then increment sequences against Redis reintroduce the exact race condition Redis was supposed to fix. Always use INCR, a Lua script, or another atomic primitive, never separate GET and SET calls for the check and update.
Forgetting Redis is now a dependency with its own failure modes. A rate limiter that fails closed (blocks everything) when its shared store is unreachable can turn a Redis blip into a full outage of the service it was meant to protect. Decide fail open vs fail closed per endpoint, deliberately, login/abuse sensitive endpoints often want fail closed (safer to briefly annoy users than get hammered); general product traffic often wants fail open (safer to briefly under enforce than take the whole API down).
Ignoring clock skew in periodic sync designs. If instances reconcile counts based on timestamps, meaningful clock drift between servers can make the "periodic" sync inconsistent in ways that are hard to debug. NTP synced infrastructure is a baseline assumption you should verify, not assume.
Static splitting a limit across instances that don't get even traffic. If your load balancer is sticky by session or geography, a static N way split will systematically starve some instances and under use others. Static splitting only works cleanly with genuinely uniform load distribution.
Not distinguishing "distributed rate limiting" from "distributed quota tracking." A rate limit (Lesson 3 ish, per second/minute) and a monthly quota (Lesson 7) are both counters that need to be correct across a fleet, but their staleness tolerance is wildly different, a monthly quota can usually tolerate an eventually consistent counter that's exact within an hour; a per second rate limit usually cannot.
Adding a shared counter's latency to every request without measuring it. "Redis is fast" is true in the median and can still be the reason your p99 endpoint latency doubled. Measure the actual added latency in your infrastructure before assuming it's negligible.

Terms used.
Race condition, a bug where the correctness of an operation depends on the relative timing of two or more concurrent operations; here, two requests both reading a stale count before either writes back.
Atomic operation, an operation (like Redis's INCR) that completes as a single indivisible step from every other client's point of view, so no other operation can interleave and read a half updated state.
Check then act, the general race condition pattern of reading a value, deciding based on it, and writing back a new value as separate, non atomic steps.
Fail open / fail closed, what a system does when a dependency it relies on (like a shared counter store) becomes unavailable: fail open lets traffic through unchecked; fail closed blocks it.
Staleness window, the period during which a node local view of a distributed value (like a global request count) may not reflect the true current value, because it hasn't synced yet.
Sticky routing, a load balancing strategy that consistently sends a given client's (or session's) requests to the same backend instance, as opposed to spreading them randomly.
Lua script (in Redis), a small script that Redis executes atomically server side, letting you bundle multiple read/write steps (e.g. a full token bucket check) into one indivisible operation instead of several round trips that could race.

Going deeper.
Read Redis's own documentation on using it for rate limiting (search "Redis rate limiting patterns") to see the actual INCR/EXPIRE and Lua script patterns in concrete syntax, this lesson deliberately stayed algorithm agnostic and qualitative; the implementation details are worth seeing once.
Look up the CAP theorem at a conceptual level if it's unfamiliar, the shared counter vs node local tradeoff in this lesson is a small, concrete instance of the same consistency vs availability tension that shows up throughout distributed systems.
If you use a managed API gateway or CDN (Lesson 5) for enforcement, check its documentation for how it solves this problem internally, most mature edge/gateway products already ship a distributed counting strategy so you don't have to build one, and it's worth knowing which tradeoff they made on your behalf.

Check yourself.
Why does a rate limiter that works correctly on one server systematically under enforce once you add more servers behind a load balancer, even with no code changes to the limiting logic itself?
What specifically makes a shared Redis counter safe from race conditions, and what mistake would silently remove that safety?
Name one situation where a static per instance quota split would badly misbehave, and explain why.
You're deciding between a shared counter and node local periodic sync for two different limits: (a) failed login attempts per account, (b) monthly API call quota per customer. Which approach fits each better, and why?
What does it mean for a rate limiter to "fail open" versus "fail closed," and why might you choose differently for different endpoints?

Answers
Because each server keeps its own independent count in local memory; the true global count is the sum across instances, but no single instance can see that sum, so each one only rejects requests once its own slice hits the limit, letting the aggregate traffic exceed the intended global limit by roughly a factor of the instance count.
Atomicity, INCR (or a Lua script) performs the read and update as one indivisible step, so no other request can read a stale pre update value in between. The mistake that removes this safety is doing a separate GET followed by a separate SET/increment in application code, which reopens a window for two concurrent requests to both read the same starting value.
Sticky or geographically skewed routing: if one instance receives disproportionately more traffic for a given key than its even 1/N share assumes, it will reject legitimate requests while other instances sit well under their local quota, even though the true global count is fine.
(a) Failed login attempts are an abuse protection limit where overshoot is costly (brute force risk) and low latency tolerance for staleness, a shared counter fits better. (b) Monthly API quota can tolerate an eventually consistent view since being briefly off by a small percentage over a month is low stakes, node local periodic sync (or even a coarser reconciliation) is an acceptable, cheaper fit.
Fail open means letting requests through unchecked if the shared rate limiting store becomes unreachable, safer when the limiter's own outage would otherwise take down an entire product. Fail closed means blocking requests instead, safer when the limit is protecting against something actively dangerous (like brute force login) and briefly over blocking is preferable to briefly under protecting. The choice should be made per endpoint based on which failure mode is worse for that specific traffic.

TL;DR.
A rate limiter's counter is only correct if there's exactly one copy of it; horizontal scaling without changing the counting strategy creates one independent copy per instance, and the true global count becomes their unseen sum.
The classic symptom: a client capped at X req/min gets roughly X times the instance count through, because each instance independently and honestly enforces its own local view.
Shared counter (typically Redis, using atomic INCR/EXPIRE or a Lua script): exact, but adds a network round trip to every request and makes the shared store a new dependency and possible bottleneck.
Node local approximation: fast, no per request network cost, but either rigid (static per instance split, breaks under skewed routing) or stale (periodic sync, lets short bursts through during the sync interval).
A naive get then set against Redis reintroduces the same race condition it was meant to fix, atomicity is what actually makes a shared counter safe.
Decide fail open vs fail closed for the shared store's outage case explicitly, per endpoint, don't let it be an accident.
Match the strategy to what the limit protects: abuse/security limits want exactness and speed to react; product/quota limits can tolerate cheaper approximation.
Always name the specific tradeoff (added latency vs staleness window vs skew risk) out loud rather than letting it be discovered during an incident.


Part 13. Fairness And Abuse.

Fairness, Bursts, and Abuse.
One noisy tenant should never be able to make your best customer feel your system is down.

Tier: 9/10 Fairness vs Abuse Lesson handle:

Intuition.

Picture an apartment building with one shared water tank. If one unit runs every faucet at once, the fair outcome is that unit's water pressure drops, not the whole building's. If the plumbing routes all pressure through a single shared pipe with no per unit valve, one bad tenant flooding their bathroom means everyone else's shower goes cold too.

That's the difference between a rate limiter that merely counts requests and one that isolates tenants. Everything you've built through this ladder so far, algorithms, keys, enforcement points, headers, quotas, shared counters, answers "how do we count and reject?" This lesson answers a different question: "when the system is under pressure, who pays the price, and is that the right who?"

Two failure modes sit on either side of the target:
Punishing the innocent: tenant A gets throttled or the whole service degrades because tenant B is flooding it. This is a fairness bug, not a security bug, but it costs you the customer who did nothing wrong.
Rewarding the guilty, or over punishing the legitimate: you can't tell a big customer's real traffic spike (a product launch, a batch job, a retry storm from their own bug) from an attacker's flood, so you either let abuse through or you throttle a paying customer's Black Friday.

Fairness, graceful degradation, and abuse detection are three tools aimed at the same goal: make the blast radius of any one actor's bad behavior equal to that actor's own allocation, nothing more.

What's actually happening.

The noisy neighbor problem.

Every rate limiter you've studied so far enforces a limit per key (per IP, per user, per tenant, per API key from Lesson 4). That's necessary but not sufficient for fairness. A per key limit stops one tenant from exceeding their own budget, it does nothing to stop that tenant from exhausting a shared resource that other tenants also depend on, if the enforcement point and the resource aren't the same thing.

Concretely: imagine a shared connection pool to your database, sized for 100 concurrent connections. Tenant A is rate limited to 1,000 requests/minute, a perfectly reasonable per tenant quota. But if tenant A's 1,000 requests/minute all happen to be slow, connection holding queries, they can occupy most of that pool of 100 connections. Tenant B, well under their own limit, now waits behind A's queries for a resource neither of them was ever told was shared. The per tenant rate limit was respected. The system was not fair.

This is the noisy neighbor problem, and it is why fairness is a design property of the whole system, not a side effect of having rate limits. You need isolation at the resource layer, not just the request counting layer.

Isolation strategies.

There isn't one universal fix, the right isolation mechanism depends on what resource is shared:
Per tenant queues or worker pools. Instead of one shared queue feeding one shared pool, partition capacity: give each tenant (or tier) its own queue/pool slice, sized to their plan. A flood in tenant A's queue backs up only tenant A's requests.
Weighted fair queuing. When you can't afford full partitioning (too many tenants, too little capacity to slice up), interleave service across tenants proportionally instead of first come first served. If ten tenants are all sending requests, each gets roughly 1/10th of the processing slots per cycle instead of whichever tenant flooded fastest crowding out the rest.
Priority tiers tied to plan, not to request order. A first come first served queue is not fair in a paid product sense, it's fair in a coin flip sense. If you sell higher tiers, your queuing discipline should reflect that a paying enterprise customer's request shouldn't wait behind a free tier's burst.
Circuit breakers per downstream dependency, scoped by tenant where possible. If tenant A's traffic pattern is degrading a downstream service, trip a breaker that sheds A's load first, not everyone's.

The common thread: the isolation boundary should match the billing boundary. If you sell per tenant plans, tenants should be isolated from each other's failure modes, not just metered separately.
Common misconception: "We have per tenant rate limits, so we're already fair." A rate limit caps how much of their own budget a tenant can consume, it says nothing about whether tenant A's allowed traffic can still degrade tenant B's experience through a resource neither limit accounts for (a shared pool, a shared cache, a shared downstream API). Rate limiting and isolation are complementary, not the same control.

Graceful degradation.

Fairness under pressure isn't only about isolating tenants from each other, it's also about how the system behaves as a whole when it's genuinely near capacity. The alternative to "serve everyone fully or reject everyone with a 500" is graceful degradation: shed load in a controlled, prioritized way so that something useful keeps happening for most people, rather than nothing happening for anyone.

Patterns that show up repeatedly:
Shed low priority work first. Background jobs, analytics writes, non critical webhooks, deprioritize or delay these before you touch user facing read paths.
Serve stale or cached data instead of a hard failure. If your system can answer "here's the answer from 30 seconds ago" instead of "503," that's very often the better tradeoff for the caller.
Reduce feature richness instead of cutting access. Turn off expensive recommendation/personalization computation and serve a simpler default response, rather than rejecting the request outright.
Load shed at the edge before the failure cascades inward (this connects back to Lesson 5, the earlier you shed, the cheaper the rejection and the more of your capacity survives for requests that do get through).

Graceful degradation and rate limiting are two ends of the same lever. Rate limiting says "you, specifically, have used your budget, no." Graceful degradation says "the system as a whole is stressed, here's a reduced but real response for everyone, instead of a coin flip of full service or none."

Telling abuse from a legitimate burst.

This is the hardest judgment call in the whole guide, because the traffic pattern of an enthusiastic real customer and a low effort attacker can look identical at the level of "requests per second." A product launch, a customer's batch reprocessing job, a mobile app that just got a push notification and every client is polling at once, all of these produce a burst that trips the same thresholds as a scraper or a credential stuffing script.

You cannot solve this with rate limiting alone. Rate limiting answers "how much," not "why." Distinguishing abuse from legitimate burst needs signals alongside the raw count:

The practical answer is layered, not binary:
Give legitimate bursts headroom the algorithm itself provides. This is why Lesson 3's token bucket exists, it tolerates short bursts by design, so a customer's real spike doesn't need a human in the loop at all if it fits inside accumulated burst capacity.
When a burst exceeds even generous burst allowance, degrade before you block. Slow the tenant down (increase latency, shrink concurrency) rather than hard rejecting, and see how they respond, a legitimate client backs off or paces itself; an abusive script usually doesn't.
Escalate to a human/support decision for edge cases you can't resolve algorithmically, especially for known accounts. A rate limiter's job is to buy time and protect the system, not to make irreversible business judgments about a customer relationship. "Contact support to request a temporary quota increase" is a legitimate, common design, not a cop out.
Reserve hard, no recourse blocking for signals that are hard to fake by accident, repeated auth failures, known bad IP reputation, clearly automated timing signatures, not for "this account used more than usual."

The asymmetry to hold onto: falsely blocking a real customer's burst costs you a relationship and revenue; falsely allowing a real attacker's burst costs you some resource for a short window that your other defenses (Lessons 5 and 8) can still contain. When genuinely uncertain, biasing slightly toward degrade not block is usually the safer commercial default, but this is a judgment call your business should make deliberately, not one to leave implicit in whatever the algorithm happens to do.

Takeaway: burst tolerance handles most legitimate spikes automatically; everything past that allowance gets a graduated, evidence based response instead of an instant block.

Why isolation and abuse handling are policy, not an afterthought.

It's tempting to treat this lesson's concerns as operational firefighting, something you handle reactively when a customer complains. But notice that every mechanism here (per tenant isolation, weighted queuing, graceful degradation tiers, burst vs abuse signal collection) has to be designed into the system before the incident happens. You cannot retrofit tenant isolation during an active flood. This is why the final lesson in this ladder treats fairness as one of the pillars of the overall rate limiting policy, alongside algorithm choice, keys, and quotas, it's architecture, not incident response.

The workflow (copy this).

A repeatable checklist for auditing (or designing) fairness into a rate limited system:
Map every shared resource behind your enforcement points. Connection pools, caches, downstream API quotas, worker queues, database replicas. For each one, ask: "if one tenant maxes out their own rate limit, can they still degrade another tenant through this shared resource?"
For each shared resource that fails step 1, choose an isolation mechanism: partitioned pools/queues, weighted fair queuing, or per tenant circuit breakers. Match the isolation boundary to your billing boundary.
Define your degradation ladder before you need it. List what gets shed first, second, third as load increases (background jobs becomes non critical features becomes cache only responses becomes hard reject). Write this down as policy, not left to whichever service happens to fall over first.
Enumerate the signals you'll use to distinguish burst from abuse for your specific system (see the table above) and decide which ones are cheap enough to check on the hot path versus which require async/offline analysis.
Design the graduated response, not a binary one: burst allowance (algorithmic) becomes soft degrade (slow down) becomes hard block (reject), with clear criteria for moving between stages.
Give customers a legitimate channel to request headroom ("expecting a spike, let us know") so you're not forcing every real burst through the abuse detection path at all.
Test it by simulating a noisy neighbor, not just an attacker: run a synthetic tenant at 10x their normal traffic, entirely within their own rate limit, and confirm other tenants' latency/error rates don't move.

Produce the artifact.

Write a one page Fairness & Degradation Policy for a system you know (real or hypothetical, a multi tenant SaaS API is a good default). Include:
A short list (3 5) of shared resources behind your rate limiter, and for each, the isolation mechanism you'd use.
A three stage degradation ladder (what gets shed first/second/third under load).
A short table of signals you'd use to distinguish a legitimate burst from abuse in your system specifically (not the generic table above, tailored to your actual traffic patterns).
One sentence stating your organization's deliberate bias when uncertain: degrade and wait vs. block and ask support vs. something else, and why that's the right call for your business.

This artifact is short on purpose, the exercise is forcing the decisions into writing, not producing exhaustive documentation.

Pitfalls.
Treating "we rate limit per tenant" as equivalent to "tenants are isolated." As shown above, a respected per tenant limit can still let one tenant degrade a shared resource that other tenants depend on. Rate limiting and isolation solve different problems.
First come first served queuing dressed up as "fair." Processing order by arrival time systematically favors whoever floods fastest, the opposite of what most businesses actually want when they have paying tiers.
No degradation ladder, so the first failure is total failure. Without a designed in advance shedding order, systems under load tend to fail in whatever order components happen to break, which is rarely the order you'd have chosen.
Binary block/allow with no graduated middle. Jumping straight from "fully served" to "429 rejected" throws away the option to slow a client down and observe whether they self correct, which is often the cheapest way to tell burst from abuse.
Building abuse detection into the rate limiter's hot path when it needs slower, richer signals. Some signals (account history, cross request pattern analysis) are too expensive to check per request; route those to an async pipeline that adjusts limits or flags accounts, rather than trying to make every request wait on a full risk score.
No customer facing channel for "I'm expecting a spike." If the only way to avoid being throttled is to guess your abuse heuristics correctly, you will lose customers who did nothing wrong except grow.
Assuming abuse detection is a security problem only. Misconfigured client retry loops, runaway internal batch jobs, and a customer's own bug are common causes of "abuse shaped" traffic from entirely legitimate, well meaning accounts. The response (degrade, contact, investigate) should account for that.

Terms used.
Noisy neighbor, a tenant whose traffic, even within its own allotted limits, degrades shared infrastructure that other tenants depend on.
Isolation, architectural separation of resources (pools, queues, breakers) so one tenant's load cannot affect another's, independent of rate limiting.
Weighted fair queuing, a scheduling discipline that services multiple sources proportionally (by weight/priority) rather than strictly by arrival order.
Graceful degradation, reducing service richness or freshness under load instead of failing outright, to preserve partial availability for as many callers as possible.
Circuit breaker, a control that stops sending traffic to a failing or overloaded dependency for a cooldown period, to prevent cascading failure.
Burst allowance, the amount of traffic above the steady state rate that an algorithm (e.g., token bucket) will tolerate before rejecting, built in specifically to accommodate legitimate spikes.
Load shedding, deliberately dropping or deferring lower priority work so higher priority work can still be served under resource pressure.

Going deeper.
Revisit Lesson 3 (Token, Leaky, and Sliding), burst tolerance is where algorithm choice and fairness intersect; a well tuned token bucket handles much of the "legitimate spike" problem before any fairness logic needs to run.
Revisit Lesson 5 (Where to Enforce), the earlier a flood is shed, the less it can ever become a noisy neighbor problem for resources deeper in the stack.
Revisit Lesson 8 (Distributed Rate Limiting), accurate cross node counting matters more, not less, once you're making fairness judgments; an inaccurate shared counter can misattribute a flood or under detect one tenant's true load.
Look ahead to Lesson 10 (Architecting the Whole Strategy), fairness and degradation policy is one of the pillars that gets assembled into the single policy as config system, alongside algorithm, keys, layers, headers, and quotas.
Outside this ladder: general reading on weighted fair queuing (originally a networking/scheduling concept) and bulkhead pattern (from resilience engineering, partitioning resources so a failure in one partition can't sink the whole ship) both generalize the isolation ideas in this lesson beyond rate limiting specifically.

Check yourself.
A tenant is well within their per tenant rate limit, but other tenants are experiencing slow responses whenever that tenant is active. What's the likely cause, and what's the fix?
Why is first come first served queuing not actually "fair" in a multi tier paid product?
Give one example of graceful degradation that isn't simply "reject the request."
Name three signals (besides raw request rate) you'd use to tell a legitimate traffic burst from abuse.
Why should hard, no recourse blocking be reserved for a narrower set of signals than "soft" degradation?

Answers
The tenant is respecting their own rate limit but is a "noisy neighbor" consuming a shared resource (connection pool, cache, downstream dependency) that other tenants also depend on. The fix is isolation, partition or fair queue that shared resource so no single tenant's allowed traffic can starve others, independent of the rate limit.
FCFS rewards whoever sends requests fastest/first, regardless of plan tier, a free tier flood can crowd out a paying enterprise customer's request just by arriving sooner. Fair in a business sense means service order/priority should reflect what customers are actually paying for.
Any of: serving cached/stale data instead of a fresh computation, disabling expensive optional features (personalization, recommendations) while keeping core functionality, deferring/deprioritizing background jobs to protect user facing paths.
Any three of: request diversity across endpoints, authenticated identity/account history, timing shape (tapering vs. sustained flat/metronomic), error rate (especially auth failures or scanning like patterns), advance customer communication, or whether the traffic volume matches the account's plan/history.
Because soft degradation (slowing down, not blocking) is reversible and low cost if the assessment turns out wrong, a legitimate customer just experiences some latency. Hard blocking has real cost if wrong (a real customer locked out), so it should be reserved for signals that are hard to produce by accident (auth failures, known bad reputation, clearly automated timing) rather than "this account used more than usual," which real bursts trigger too.

TL;DR.
A rate limit caps what one key can consume of its own budget; it does not automatically stop that key from degrading a shared resource other tenants depend on, that's the noisy neighbor problem, and it needs isolation, not just counting.
Match your isolation boundary to your billing boundary: partitioned pools/queues, weighted fair queuing, or per tenant circuit breakers, sized by plan tier.
First come first served queuing is not fair in a paid tier product, it rewards flooding, not paying.
Graceful degradation (shed low priority work, serve stale data, reduce feature richness) beats a binary full service or 503 outcome under real pressure.
Legitimate bursts and abuse can look identical on raw request count alone, use identity, request diversity, timing shape, error rate, and advance communication as additional signals.
Prefer a graduated response, burst allowance, then soft degrade (slow down and observe), then hard block, over jumping straight from full service to rejection.
Reserve irreversible hard blocking for signals that are hard to trigger by accident; use soft degradation for the ambiguous, more common case.
Design fairness and degradation policy in advance, as architecture, you cannot retrofit tenant isolation during an active incident.


Part 14. Architecting The Strategy.

Architecting the Whole Strategy.
Rate limiting stops being a filter you bolt on and becomes a policy the whole org reads from one place.

Tier: 10/10 The Architect Lesson handle:

Intuition.

Every lesson before this one handed you one good tool: an algorithm, a key, a layer, a header contract, a quota model, a distributed counter, a fairness rule. Each was correct in isolation. The failure mode at this tier isn't picking a bad tool, it's picking nine good tools that don't agree with each other.

Picture the state six months after a team ships rate limiting "successfully." The edge CDN blocks by IP using a fixed window because that's what the CDN vendor shipped by default. The gateway enforces per API key limits with a token bucket because an engineer read about token buckets last spring. The billing service tracks monthly quota separately, in Postgres, updated by a nightly job. The checkout service has its own hand rolled per user limiter because someone got paged once. None of these five systems know about each other. A customer on the Enterprise plan gets blocked at the edge before their generous quota ever gets consulted. Support has no single place to look up "why was this request rejected." A new engineer adding a new endpoint has no idea which of the five patterns to copy, so they invent a sixth.

That's not a rate limiting system. That's five rate limiting systems in a trenchcoat.

The architect's job is to notice that algorithm, key, layer, header, quota, fairness, and observability are not independent decisions, they are seven facets of one decision, and that decision needs to live in a place a human or a script can read, diff, and review, not scattered across five codebases and someone's memory of a Slack thread from March.

What's actually happening.

Architecting the whole strategy means converting everything you learned in Lessons 2 9 into a declared policy rather than a set of implementation choices independently made by whoever touched that code last. Concretely, that means answering seven questions together, for every route or route class, and writing the answers down somewhere that isn't a source file buried in a service nobody else owns:
Algorithm, token bucket, leaky bucket, sliding window, or fixed window, chosen per traffic shape (Lesson 3).
Key, what identity the limit is counted against: IP, user, API key, tenant, or a composite (Lesson 4).
Layer, where it's enforced: edge, gateway, or app, and whether it's enforced redundantly at more than one (Lesson 5).
Protocol, what the client sees on rejection: status code, headers (Lesson 6).
Quota, the plan tier entitlement this route counts against, if any, and how usage gets metered (Lesson 7).
Distribution, whether the counter is shared (Redis) or node local, and what accuracy the route can tolerate (Lesson 8).
Fairness, how one tenant's flood is isolated from another's traffic, and what "abuse" versus "legitimate burst" means for this specific route (Lesson 9).

The insight that makes this tier different from the previous nine: these seven answers are not independent variables. They constrain each other. If you pick per tenant isolation (fairness), you've already half answered the key question. If you pick edge enforcement for cheap abuse (layer), you've constrained yourself to identity signals available at the edge, which usually means IP, not user, because the edge often hasn't terminated auth yet. If a route sells quota by the month (quota), the algorithm question basically resolves itself, you don't token bucket a monthly allowance, you meter it. Treating the seven questions as one design table, not seven separate tickets, is what prevents the five systems in a trenchcoat outcome.

The second insight: this table has to be policy as config, not policy as tribal knowledge. "Policy as config" doesn't mandate a specific format, it means: the mapping from route (or route class) to algorithm, key, layer, headers, quota, fairness rule is expressed as data that lives in one reviewable place, that the enforcement code reads rather than encodes. A YAML file, a database table, a dedicated config service, the format matters less than the property: a new route is configured, not coded, and a PR that changes limiter behavior is a diff to that one place, reviewable by someone who isn't a rate limiting specialist.

This matters because rate limiting decisions are made by people who aren't rate limiting specialists. A product manager decides the Free tier gets 100 requests/day. A support engineer needs to explain to an angry customer why they got a 429. A new backend engineer adds a endpoint at 11pm before a deadline. None of these people should need to read five services' source code to find the answer, and the new endpoint shouldn't ship with whatever default the framework happened to pick. If the policy is config, the PM's decision is a one line diff, the support engineer greps a table, and the new endpoint inherits a sane default from its route class instead of getting hand rolled.

The third insight is the one people skip: observability is not a nice to have bolted on after the policy works, it's the thing that tells you whether the policy is still correct. A rate limit is a bet about traffic shape and business intent made at design time. Traffic shape drifts. A quota that made sense when the Pro tier had 200 customers making dashboard requests stops making sense when 5 of those customers start hitting it with an integration. Without per route, per key visibility into 429 rates, near limit rates, and who's actually consuming quota, you find out the bet was wrong from a support ticket or a churned customer, not from a dashboard. The config is the policy; the observability is how you find out the policy is lying to you.
Common misconception: "We have rate limiting" means the org has a rate limiting system. In practice, most orgs past a certain size have rate limiting sprawl, several independently evolved implementations that happen to coexist. Architecting the strategy isn't building rate limiting from scratch; it's usually consolidating sprawl into one declared policy, which is a harder and more political problem than writing a token bucket.

A route either inherits a reviewed policy or triggers one being written, and observability is what tells you when a settled policy has gone stale.

The workflow (copy this).

This is the process for taking an org from rate limiting sprawl (or a green field) to a single architected policy. It's iterative, you don't design all seven facets perfectly before shipping anything.
Inventory what exists. List every place a limit or quota is currently enforced: CDN rules, gateway config, in app middleware, billing service quota checks, that one Redis script someone wrote during an incident. For each, note the algorithm, key, and layer, even if it's "nobody knows, check the code."
Group routes into classes, not individual endpoints. You don't design a policy per endpoint, you'd never finish. Group by traffic shape and business role: public read endpoints, authenticated write endpoints, webhook receivers, auth/login endpoints, billing metered API endpoints, internal service to service calls. Most routes slot into an existing class; only a genuinely novel shape needs its own row.
Fill the seven question table per route class, in this order, because each answer constrains the next:
Fairness first: does this class need per tenant isolation, or is a global limit acceptable? (A public read endpoint might not need tenant isolation; a multi tenant write endpoint almost always does.)
Key, informed by fairness: if tenants must be isolated, the key includes tenant ID; if it's about defending against anonymous abuse, IP.
Layer, informed by key: if the key requires authentication (user, tenant, API key), it can't be enforced purely at the edge before auth terminates, push a cheap IP based backstop to the edge and the real limit to gateway or app.
Algorithm, informed by traffic shape: bursty but fine becomes token bucket; must be smooth becomes leaky bucket; need precise recent window accuracy becomes sliding window; simple and the boundary flaw is tolerable becomes fixed window.
Distribution, informed by layer and accuracy needs: single node or node local approximation is fine for a cheap edge backstop; a shared Redis counter is worth the latency for anything customer facing where under or over counting has real cost.
Quota, only if this route class counts against a plan entitlement: define the metering unit and reset cadence, separate from the rate limit's rejection behavior.
Protocol, last, because it's the same regardless of the other six: every rejection returns 429, and headers, using the actual values this class's algorithm and window produce.
Write the table into policy as config. Pick one home for it, a shared config file, a table in a database the gateway and app both read, whatever fits your stack, and make every enforcement point read from it instead of encoding its own copy. This is the step that turns "we discussed a policy" into "we have a policy."
Wire observability before calling it done. Per route class and per key: count of requests allowed, count rejected (429s), count that landed in a "near limit" band (e.g., last 10% of quota or capacity), and for quota bearing routes, burn rate against the entitlement. This is what lets you catch a policy going stale instead of finding out from churn.
Review changes to the policy like code, because they are. A PM decision to change a plan's quota, or an engineer's decision to add a new route class, is a diff to the shared config, reviewed by someone who understands the seven question tradeoffs, not silently shipped inside an unrelated feature PR.
Revisit, don't set and forget. Traffic shape and business priorities drift. The observability from step 5 is the trigger: when 429 rates for a route class creep up, or a quota's near limit band is being hit by customers who clearly aren't abusing it, that route class goes back through step 3.

Produce the artifact.

Build the seven question policy table for a small real system: an API with three route classes. Don't just fill it in the abstract, for each class, write one sentence of why each answer follows from the one before it, so the table demonstrates the constraint chain from Step 3 above, not just a checklist.

Route classes to design, unauthenticated, high volume, cost is mostly bandwidth/compute, no plan entitlement., authenticated, per tenant SaaS write endpoint, counts against a plan's monthly quota., unauthenticated, low volume per legitimate user, high value target for credential stuffing abuse.

For each, produce a table with columns: Fairness, Key, Layer, Algorithm, Distribution, Quota, Protocol, and a one line rationale under each row explaining the chain (e.g., "fairness=none because anonymous becomes key=IP becomes layer=edge because pre auth becomes algorithm=sliding window because scrapers hit boundaries becomes distribution=node local approximation acceptable, cost of over blocking a scraper is low").

Then write the two or three observability metrics you'd wire for the class specifically, and name the one metric that would tell you fastest if the quota was set wrong for a real customer (versus set wrong for an abuser).

Pitfalls.
Designing algorithm and key before fairness. If you pick the key first, you often paint yourself into isolating (or failing to isolate) tenants by accident. Fairness is a business decision, decide it first, let it drive the key.
Letting each layer invent its own policy. Edge, gateway, and app enforcing the same route class with different algorithms or different keys isn't defense in depth, it's three sources of truth that will eventually disagree, and disagreement shows up to the customer as inconsistent 429s with contradictory values.
Treating quota and rate limit as the same knob. A monthly quota answers "how much can this tenant use this month"; a rate limit answers "how fast can this tenant hit us right now." A customer can be well within quota and still get a 429 for bursting too fast, and vice versa. Conflating them into one number produces a policy that can't express either correctly.
Config that only the platform team can read. If policy as config uses internal jargon or lives in a repo only one team has access to, you've recreated tribal knowledge with extra steps. The measure of success is whether a PM or support engineer can find and understand the answer for a given route without pinging an engineer.
Shipping the policy with no observability, then trusting it forever. A policy is a hypothesis about traffic and business intent at the moment it was written. Without metrics, you can't tell a stale hypothesis from a correct one, you just get support tickets and assume the ticket is the customer being unreasonable.
Reviewing config changes less rigorously than code changes. A quota bump from a PM's Slack message, applied directly, skips the review that would have caught "this plan tier's quota is now higher than the tier above it."
Treating this as a one time project. The architecture is a living policy, not a shipped feature. Org growth, new route classes, and new abuse patterns mean the table from step 3 needs revisiting, that's what step 7 and the observability loop are for.

Terms used.
Policy as config, expressing the algorithm/key/layer/header/quota/fairness decisions as reviewable data that enforcement code reads, rather than as logic independently written into each service.
Route class, a group of endpoints sharing a traffic shape and business role, designed as a unit rather than per endpoint, so the policy table stays tractable.
Rate limiting sprawl, the common real world state where multiple layers or services have each independently implemented their own limiter, none aware of the others.
Near limit band, the observability signal for requests approaching (not yet exceeding) a limit or quota, used to catch a policy going stale before customers start seeing 429s.
Defense in depth (for rate limiting), layering enforcement at edge, gateway, and app deliberately, with each layer's role explicit, as distinct from each layer accidentally reinventing its own rules.

Going deeper.
Read your own org's (or a hypothetical target company's) API gateway and CDN configuration, if accessible, and try to reconstruct the seven question table from what's actually enforced today, this is usually far more revealing than designing from scratch, because it surfaces exactly where sprawl already exists.
Study how mature API platforms document their rate limits publicly (their developer docs' rate limit page). The clarity or confusion of that public page is a direct readout of whether their internal policy is architected or sprawled, a platform that can state one clean sentence per tier probably has one policy; a platform with a dozen caveats probably has five.
Think through what "policy as config" would look like for a system you maintain: could you point at one file or table today and say "this is the whole rate limiting policy"? If not, sketch what the smallest version of that consolidation would look like.

Check yourself.
Why does designing fairness first (rather than key or algorithm first) reduce the chance of accidentally punishing a large tenant for a stranger's traffic?
A team has edge, gateway, and app each independently enforcing a rate limit on the same route, with three different calculations. Is this good defense in depth or a symptom of a problem? Why?
What's the difference between a quota and a rate limit, and why can a request be rejected by one while comfortably within the other?
Why is observability described as telling you whether the policy is still correct, rather than just telling you whether the system is up?
A PM changes a plan tier's monthly quota via a direct database edit instead of a config PR. What two things does policy as config gain you that this bypasses?

Answers
Fairness is fundamentally about whose traffic can affect whose experience, a business decision about isolation. If you pick the key first (say, per IP) without deciding fairness, you might end up with a key that accidentally pools multiple tenants behind one NAT'd IP, or fails to isolate a noisy tenant at all. Deciding fairness first ("this route class must isolate tenants") forces the key to include tenant identity, which is the actual mechanism of isolation.
It's a symptom of a problem, not defense in depth. Legitimate defense in depth means each layer has a distinct, deliberate role (e.g., edge blocks cheap IP based floods, app enforces the precise per user business limit). Three layers independently computing different values for the same route means none of them are reading from a shared policy, the client gets contradictory signals, and there's no single source of truth for what the actual limit is.
A rate limit constrains the rate of requests over a short window (protects the system, shapes real time behavior); a quota constrains the total volume over a longer period like a month (sells and meters an entitlement). A request can be rejected by the rate limit (bursting too fast) while the tenant is nowhere near their monthly quota, or a tenant can be well within any reasonable rate limit but have exhausted their monthly quota and get rejected on quota grounds instead.
The system being "up" just means requests are being served or rejected without crashing, that's true whether the limits are well tuned or badly wrong. Observability (429 rates, near limit bands, quota burn per route/key) is what tells you whether the numbers chosen still match reality, whether legitimate customers are getting blocked, or abusers are getting through, which is a statement about the policy's correctness, not the system's uptime.
Review (a second set of eyes catches mistakes like a quota that's inverted relative to the tier above it) and traceability (a diff to a shared, versioned config is auditable, who changed it, when, why, whereas a direct database edit leaves no reviewable trail and doesn't update whatever documentation or enforcement code was meant to read from the same source).

TL;DR.
The seven facets, algorithm, key, layer, protocol, quota, distribution, fairness, are not independent; each constrains the next, so design them together, in order (fairness becomes key becomes layer becomes algorithm becomes distribution becomes quota becomes protocol), not as separate tickets.
"We have rate limiting" usually means rate limiting sprawl, several independently evolved implementations. Architecting the strategy is consolidation, and consolidation is the harder, more political half of the work.
Group by route class, not per endpoint, or the design table never finishes.
Policy as config means one reviewable place a non specialist can read the answer, that enforcement code reads from rather than each layer encoding its own copy.
A quota (volume over a period, sells the plan) and a rate limit (speed over a short window, protects the system) are different knobs, a request can fail one while comfortably within the other.
Observability isn't decoration, it's how you learn a settled policy has gone stale before a support ticket or churn tells you.
Treat changes to the policy config with the same review rigor as code changes; a quota bump from a Slack message bypasses exactly the review that would have caught the mistake.
This is a living architecture, not a shipped feature, traffic drift means route classes cycle back through the design table over time.


Part 15. Debug.

Rate Limiting & Quotas: Debugging at Staff Level.
When a limit misbehaves, the bug is rarely the algorithm, it's which layer counted, what key it used, and whether the count was even true.

Rate limiting bugs are uniquely nasty for one reason: the whole point of a limiter is to reject traffic, so a broken limiter and a correctly working one produce the same surface symptom, someone got a 429. The customer can't tell "you're being throttled correctly" from "our limiter is inflating your count 4x," and neither can you, from the outside. Debugging here is almost entirely the work of localizing which of several stacked, distributed, clock sensitive counters produced a given decision, and whether that counter was telling the truth. This playbook is how a staff engineer does that fast.

How this layer fails.

The characteristic failure modes of rate limiting, specific to this domain:
Quota inflation across a fleet. A limiter that's correct on one box under enforces by roughly the instance count once it's horizontally scaled with node local counters, the true global count is the unseen sum across instances (Lesson 8). Symptom: a client capped at N gets N no (instances) through, and every individual instance's logs insist it's under limit.
Boundary burst leakage. The fixed window flaw from Lesson 2: two bursts straddling a window seam push 2N through in a rolling window even though each clock aligned bucket stayed legal. Symptom: intermittent overload right at round number timestamps, invisible to a limiter that only ever checks its own bucket.
Wrong key collisions. The limit counts against the wrong identity (Lesson 4), many users behind one NAT egress IP sharing a per IP limit, or a tenant ID mapping bug collapsing several customers onto one key. Symptom: unrelated customers throttle each other; a limit that "works" until a big customer's office all logs in at once.
The check then act race. Concurrent requests each read a stale count, each conclude they're under limit, each proceed, the counter update wasn't atomic (Lesson 8). Symptom: the limit leaks slightly over under high concurrency and is impossible to reproduce at low load.
Retry storm self inflation. Clients that ignore (Lesson 6) hammer on a fixed interval, and their own retries keep the counter pinned at the limit, the limiter is now generating the traffic that sustains the block. Symptom: a 429 that never clears even after the original burst is long gone.
The counter store as a new failure surface. The shared Redis that fixed quota inflation is now a latency tax on every request and, if not made HA, a single point of failure. Symptom: a Redis blip becomes a full outage (fail closed) or a wide open limiter (fail open), depending on a choice someone may never have made deliberately.
Silent policy drift. A limit tightened, loosened, or shadowed in the wrong environment; a gateway policy that never deployed; two overlapping policies where the stricter silently wins. Symptom: production behaves nothing like the config in the repo.
Quota vs rate limit confusion. A monthly quota (Lesson 7) and a per second rate limit are both counters, but conflating their staleness tolerance means either a quota that's wrong for hours or a rate limit that's far too slow to react.

The triage sequence, the first 15 minutes.

Order matters here because each step localizes before the next one diagnoses. Don't skip ahead.
Read the reject rate against baseline, broken down by layer and policy. Before touching anything, look at the shape. A step change points at a config/deploy (something shipped). A ramp points at an attack or a client spinning up. A spike and recover points at a boundary burst. This one glance rules out entire categories and tells you whether you're stopping something good or something bad. Why first: it's read only, instant, and it picks which of the branches below you even walk down.
Read the actual rejected response, the wire, from the client's side. The 429's headers localize the enforcing layer for free: RateLimit headers present means your application limiter answered; their absence means an edge/WAF/LB rejected it before your app ever saw it. Why second: knowing which layer fired eliminates every tool for every other layer. You can't debug the gateway if the edge is doing the rejecting.
Read the disputed key directly in the counter store, value and TTL. Now that you know the layer, go to the actual number. Higher than the client's traffic explains becomes key collision or self inflating retries. Right, but rejected anyway becomes the decision, not the count. Absent becomes you're limiting somewhere else; go back to step 2. Why third: it splits "the count is wrong" from "the count is right and the rule is wrong," which are completely different investigations.
Confirm the effective policy on the exact route. Read the running config, not the one you remember, and diff it against the repo. Drift, a non deployed change, or an unintended route match resolves a large fraction of incidents right here. Why fourth: only now do you know the layer and the key, so you know which policy to even look at.

If those four don't crack it, you're into a hard bug, below.

Localizing the fault, cutting the search space in half.

The stacked, distributed nature of this domain gives you clean bisections:
Bisect the layers. Edge becomes gateway becomes app is a pipeline. The RateLimit header presence (triage step 2) tells you which half rejected. If the app annotated it, the edge and gateway are innocent; if it's bare, the app never saw the request. One observation halves the stack.
Bisect fleet wide vs local. Read the same key from two instances at once. Agree becomes the count is centralized and truthful; the bug is in the policy or the key. Disagree becomes you've proven node local drift, and the entire investigation collapses onto the distributed counting axis. This single test is the fastest way to confirm or kill a quota inflation theory.
Bisect count vs decision. Does the counter value justify the rejection? Yes becomes hunt upstream for why the count is that high (who's sharing the key, is it retries). No becomes the count is fine and the comparison is broken (wrong threshold, wrong plan lookup, stale entitlement from Lesson 7). These never overlap; pick the right one and you've halved the work.
Bisect load dependent vs load independent. Reproduce at low concurrency. If it only breaks under concurrent load, you're looking at a race or a boundary burst; if it breaks at one request per second, it's a policy, key, or config bug. Load is the axis that separates the timing bugs from the logic bugs.
Bisect in time against the deploy log. A reject rate step change lines up against deploys, flag flips, and plan config changes. If the step is at 14:03 and a gateway deploy landed at 14:02, you're nearly done, correlation in time is the cheapest localizer you have.

The hard bugs.

The race that only shows under concurrency (check then act). Two requests read the same pre increment count, both pass, both write N+1. It vanishes the moment you add a log line or step through it, a true heisenberg, because logging changes the timing that causes it. How a staff engineer corners it: don't try to catch it live. Reproduce it deterministically with a traffic generator firing a tight concurrent burst at one key, and prove it by watching the counter exceed the limit. The fix is structural, not investigative, make the read check write atomic (INCR, or a Lua script executed inside the store) so the interleave is impossible, then re run the same burst to confirm the leak is gone.

The boundary burst that's legal in every bucket. The limiter is correct by its own accounting and the origin still tanks, because the damage happens across the window seam, not inside any one window. It's a heisenbug of framing: look only at fixed windows and there is no bug. How a staff engineer corners it: stop looking at clock aligned buckets and measure the true rolling rate over any sliding N second span around round number timestamps. Once you see 2N in a rolling window, the fix is the sliding window or token bucket approach from Lesson 3, the counting model was the bug, not the threshold.

The prod only quota leak. Everything passes in staging and the limit inflates in production, because staging runs one instance and prod runs twelve, so node local counting only leaks at fleet scale (Lesson 8). How a staff engineer corners it: recognize the environment shape mismatch immediately (single instance test, multi instance prod is the tell), then run the two instance key read bisection above to confirm drift, rather than trying to reproduce twelve way inflation locally.

The clock skew sync bug. Node local periodic sync reconciles counts by timestamp, and meaningful NTP drift between servers makes the reconciliation quietly wrong, counts that should merge don't, or merge into the wrong window. How a staff engineer corners it: treat NTP sync as a verified precondition, not an assumption. Check drift across the fleet first; a limiter that "works except sometimes" on a fleet with a drifting clock is the clock until proven otherwise. This is why clock aligned windows and timestamp based reconciliation deserve extra suspicion.

The self sustaining retry storm. A 429 that refuses to clear long after the original spike, because misbehaving clients ignoring are refilling the counter with their own retries. It looks like an ongoing attack; it's an echo. How a staff engineer corners it: look at the inter arrival pattern of the offending key. Retries that arrive on a suspiciously fixed interval (not the jittered backoff a well behaved client would use) are the fingerprint. The fix is client side cooperation (Lesson 6), and on the server side, resisting the urge to raise the limit, which just feeds the storm.

False trails.

Symptoms in this domain that reliably point at the wrong cause:
"We use Redis, so the count must be right." The most expensive false comfort here. A non atomic get then set against Redis reintroduces the exact race Redis was supposed to fix, one network hop later. "Shared store" does not mean "safe", only atomicity does. Don't let the presence of Redis end the count correctness question.
A 429 spike looks like an attack. It's just as often a limit you accidentally tightened, a plan config change that lowered an allowance, or a retry storm echoing an old spike. Read the reject rate shape and correlate with deploys before you reach for DDoS mitigation, you may be attacking your own launch.
"The customer is over their limit" when the real cause is key collision, many identities counted as one (Lesson 4). The count is genuinely high; the conclusion that this customer caused it is wrong. Always confirm who is in the key before blaming the caller.
Blaming the algorithm. Token bucket vs sliding window is almost never the bug. The bug is the key, the layer, the atomicity, or the config. Rewriting the algorithm is the tempting, satisfying, and usually wrong move.
"Staging is fine, so the code is fine." Staging's single instance hides every distributed counting bug in the domain. A clean staging run is evidence of nothing for quota inflation and race classes, it's the wrong environment shape to expose them.
Latency regression blamed on the app. When p99 creeps up after a limiter change, the app code looks innocent because it is, the added shared counter round trip is the cost. "Redis is fast" is true in the median and still the reason your tail doubled. Trace the check latency specifically.

When to stop debugging.

A staff engineer knows the limiter exists to protect the system, so a misbehaving limiter is often best neutralized before it's understood. Stop root causing and stabilize when:
The limiter itself is causing an outage. If a fail closed counter store went unreachable and is now blocking all traffic, you flip to fail open (or bypass that limit) first and diagnose Redis second. The limiter's job is to protect the service, not become the incident.
Legitimate customers are being wrongly rejected at scale. A too tight or misconfigured limit hurting real users is a rollback first situation, revert the policy change or widen the limit to restore service, then investigate why it was wrong on your own time.
A volumetric flood is threatening the origin. Mitigate at the edge immediately (Lesson 5), tighten the front door and watch origin load drop, long before you've identified who is attacking. Root cause does not save the origin; shedding does.

Preserving evidence while you stabilize is the part juniors skip. Before you roll back a policy, capture the effective running config so you can diff what actually changed. Before you flip the counter store to fail open, snapshot the disputed key's value and TTL and grab the reject rate graph, the moment you widen the limit, the symptom vanishes and so does your ability to prove what it was. Note the timestamp of every mitigation you apply, because your reject rate timeline is now your changes layered on top of the bug, and untangling them later requires knowing which step was yours. Mitigate fast, but never mitigate blind, a screenshot and a config snapshot cost ten seconds and save the post incident review.

See also./tools.md, the instrument panel these moves operate./concepts.md, the ten rung route up, for the concepts each bug maps to./incident response/ index.md, running the incident, communicating, and the post mortem./resilience failure handling/ index.md, fail open/fail closed and degrading gracefully under a bad dependency./distributed systems/ index.md, the consistency vs availability tension behind the shared counter tradeoff.


Part 16. Tools.

Rate Limiting & Quotas: Tools.
The staff engineer's instrument panel, what you reach for when a limit is misbehaving, and what you wire up before it does.

A rate limiter is not one tool. It is a counter living somewhere, an enforcement point that consults it, a protocol that reports back to clients, and a set of dashboards that tell you whether any of it is doing what you think. When something goes wrong, a customer swears they're being throttled at half their limit, or a flood is getting through, the hard part is almost never the algorithm from Lesson 3. It's figuring out which layer is counting, what key it's counting against, and whether the count is even true across your fleet. This page is the panel of instruments that answers those questions.

The toolbox at a glance.

Core tools, deeply.

The counter store (usually Redis).

What it is. The one place the count lives once you've outgrown a single process, the shared clipboard from Lesson 8. Every enforcement point does an atomic INCR/EXPIRE (or runs a Lua script for token bucket or sliding window logic) against it on the hot path.

How a staff engineer actually uses it. Not to "check Redis is up." You go straight to the specific key in dispute. When a customer says they're throttled at half their limit, you read that key's current value and TTL directly and compare it to what the customer's plan should allow. Three answers fall out immediately: the count is higher than their traffic explains (something else shares this key, a NAT gateway, a misassigned tenant ID, see Lesson 4); the count looks right but they're still rejected (the bug is in the decision, not the count); or the key doesn't exist at all (they're being limited somewhere else entirely, probably the edge). You also watch the TTL, because a window that never expires is a counter that only ever climbs.

Power move. Sample the same key from two different app instances at the same instant. If they disagree, you are not running a shared counter, you're running node local approximation that someone believes is centralized, and you've just found your quota inflation bug in one shot.

Blind spot. The counter store knows the number; it does not know why the number is what it is. It cannot tell you that three tenants are colliding on one key, that a retry storm is self inflating the count, or that the client is a runaway cron job. It shows you the symptom's value, never the cause upstream of it.

Response headers, the 429 protocol on the wire.

What it is. The limiter's own testimony: the status, and the / / family from Lesson 6. This is the limiter narrating its decision in a form both you and the client can read.

How a staff engineer actually uses it. You capture the actual rejected response, from the client's vantage point, not a reconstruction, and read it as a statement of fact. with a Reset far in the future means the limiter genuinely thinks this key is spent; the argument moves to why the count is that high. But a 429 with no RateLimit headers at all is the tell that a different layer rejected it, an edge WAF or a load balancer's own connection cap, not your application limiter, which would have annotated its answer. The presence or absence of the headers localizes the enforcement point before you open a single dashboard.

Power move. When clients complain of "random" throttling, look at whether they're honoring. A client that ignores it and hammers on a fixed interval turns one 429 into a self sustaining retry storm that keeps the count pinned at the limit forever. The header is telling them the answer; the fix is client side, and the wire proves it.

Blind spot. Headers describe the decision, not the policy that produced it. They tell you this request was rejected and when to come back; they don't tell you which of your layered limits fired, what key it used, or whether that policy is even the one you intended to ship.

The edge / CDN dashboard.

What it is. The front door counter, the cheapest, highest volume enforcement layer from Lesson 5, where volumetric junk is supposed to die far from your database.

How a staff engineer actually uses it. You use it to answer one subtraction: front door traffic minus origin traffic = what the edge absorbed. When origin load spikes but the edge shows the flood was let through, your edge policy has a gap, a path or method it isn't covering. When the edge shows it's shedding hard but customers report being blocked, your edge limit is too blunt and is catching legitimate bursts. The edge is where you reason about volume and blast radius, never about per user business rules.

Power move. During a volumetric event, tighten at the edge first and watch origin load fall in real time, you buy the origin breathing room in seconds, long before you've root caused who is attacking. Mitigation at the cheapest layer is almost always the fastest lever you have.

Blind spot. The edge sees IPs and raw request shapes, not identities. It cannot distinguish your best enterprise customer behind a corporate NAT from an attacker sharing that same egress IP. Everything that requires knowing who the caller is has to happen deeper in.

The API gateway (config + metrics).

What it is. The layer where declared policy lives, the route by route statement of which limit, which key, and which threshold applies, sitting between the edge and your app.

How a staff engineer actually uses it. The gateway is where "the config doesn't match reality" bugs get solved. You read the effective policy on the exact route in question, not the policy you remember writing, the one actually loaded, and confirm the key and threshold. A huge share of "why is this limited weirdly" incidents are a policy that never deployed, a route pattern that matches more (or less) than intended, or two overlapping policies where the stricter one silently wins. You treat the gateway config as a claim to be verified against its own metrics, never as ground truth.

Power move. Diff the effective policy against version control. The gateway's running config and the repo's intended config drifting apart, a hotfix someone applied live during a past incident and never backported, is a classic root cause that only surfaces when you compare the two directly instead of trusting either alone.

Blind spot. The gateway knows its own policies; it's blind to what the edge already shed above it and what the app enforces below it. A request the gateway never rejected may still be getting limited one layer down, and the gateway will swear everything is fine.

Metrics, tracing, and the traffic generator.

Metrics (reject rate, allow rate, limiter check latency, counter store error rate) are your first glance in any incident, the shape of the reject rate curve against baseline tells you instantly whether you're looking at a step change (a policy just shipped), a ramp (an attack spinning up), or a spike and recover (a boundary burst). Distributed tracing answers where in the path a specific request died and how long the counter round trip cost, which is how you catch a limiter whose Redis call quietly became your p99 latency. The traffic generator is how you make failures happen on purpose: you reproduce a boundary burst across a window seam, or a check then act race, by generating the exact concurrent pattern off hours instead of waiting for production to do it to you at 2am.

Shared blind spot of all three: they show you behavior, not intent. Metrics show the reject rate doubled; they can't tell you whether that's an attack you're successfully stopping or a legitimate launch you're wrongly strangling. That judgment is always yours.

Choosing under pressure.
"A specific customer says they're throttled below their limit." Counter store first, read their key's current value and TTL. The count either explains the rejections (find who's sharing the key) or it doesn't (the decision logic is wrong). Don't touch the gateway until you know whether the number is the problem.
"A flood is getting through to the origin." Edge/CDN dashboard first, and tighten there to stop the bleeding. Volume is an edge problem; you shed it at the cheapest layer immediately, then move inward to find the gap that let it past.
"Random 429s, no clear source." Response headers first, the presence or absence of RateLimit headers localizes which layer rejected before you go dashboard diving. Then trace one rejected request end to end.
"We're about to ship or tighten a limit." Shadow/dry run mode first, against real traffic, see what it would have rejected over a representative window before it rejects anyone for real. The traffic generator confirms the boundary behavior; shadow mode confirms the blast radius.

Setup that pays rent.

The incident is not the time to add logging. Everything below is cheap to wire up cold and priceless at 2am:
Emit the reject reason and the enforcing layer on every 429. The single highest leverage thing you can instrument. When a rejection can name which policy and which key stopped it, "random 429s" stops being a mystery and becomes a lookup. Without it, every throttling incident starts with a blind hunt for the enforcement point.
Log the key alongside every limit decision (hashed if sensitive). You cannot debug a per key problem without knowing which key was counted. This is what lets you tell tenant collision from a genuine over limit in seconds instead of hours.
Dashboard reject rate broken down by layer and by policy, against baseline. Aggregate reject rate hides everything. Per layer, per policy is what turns "something's throttling" into "the gateway login policy stepped up at 14:03, right when the deploy went out."
Alert on the counter store's latency and error rate, not just its uptime. A shared counter that's slow degrades every rate limited endpoint before it's ever down. Watch the round trip, and decide fail open vs fail closed per endpoint now (Lesson 8), an outage is a terrible time to discover you never chose.
Ship shadow/dry run mode as a first class feature of your limiter, not an afterthought. If the only way to test a policy is to inflict it on real users, you will tune limits by breaking things. A limiter that can log without blocking lets you validate every change against production traffic safely.
Instrument inter instance skew if you run node local approximation. The whole failure mode of local counting is silent drift between instances. If you can't see the skew, you can't tell a healthy approximation from a 4x quota leak, they look identical from the outside.

See also./concepts.md, the ten rung route up this page instruments./debug.md, the debugging playbook that puts these tools in sequence./slos and alerting/ index.md, turning limiter metrics into alerts that fire on the right thing./redis/ index.md, the counter store in depth: atomic primitives, TTLs, and Lua./incident response/ index.md, running the incident these tools are for.


Part 17. Dictionary.

Rate Limiting & Quotas, Dictionary.

429 Too Many Requests, the HTTP status code a server returns when a caller has exceeded a rate limit or quota. Should be paired with a header telling the caller when it's safe to try again.

abuse detection, heuristics or models that try to tell malicious or runaway traffic (credential stuffing, scraping, retry storms) apart from normal usage, often by looking at patterns across many requests rather than a single request in isolation.

allowlist, a set of clients (IPs, API keys, accounts) explicitly exempted from normal rate limits, typically internal services, trusted partners, or monitoring probes.

API gateway, a dedicated layer in front of backend services that centralizes cross cutting concerns like authentication, routing, and rate limiting, so individual services don't each reimplement it.

application layer enforcement, rate limiting done inside the application/service code itself rather than at the edge, useful when the limit depends on business logic (e.g., "this user has 3 active exports running") that only the app knows.

atomic increment, a counter update (like Redis's INCR) that reads and increments a value as one indivisible operation, so concurrent requests don't race and undercount usage.

backpressure, a system signaling upstream callers or internal producers to slow down because it can't keep up, rather than silently queuing forever or falling over. Rate limiting is one mechanism for applying backpressure.

bucket capacity, the maximum number of tokens (or requests) a token bucket can hold at once; it caps how large a burst can be even when the bucket is full.

burst, a short spike of requests well above a client's steady state rate, which may be legitimate (a user re syncing a client) or a sign of abuse.

burst allowance, the amount of burst above the steady state rate a policy explicitly permits, usually implemented via bucket capacity in a token bucket.

cell based rate limiting, a distributed rate limiting approach that partitions traffic and counters by shard/cell (e.g., by hash of the limit key) so no single node or store has to track every key, trading perfect global accuracy for horizontal scalability.

CDN, a content delivery network; a globally distributed edge layer that can absorb and rate limit traffic before it ever reaches origin servers, often the cheapest place to block obvious abuse.

client backoff, the practice of a well behaved client waiting before retrying after a 429 or error, instead of immediately hammering the server again.

concurrency limit, a cap on how many requests or operations a client can have in flight at the same time, as opposed to a cap on requests per time window; protects against long running or resource heavy operations piling up.

denylist, a set of clients explicitly blocked or subjected to stricter limits, typically added after abuse is detected.

distributed rate limiting, enforcing a single rate limit consistently across multiple servers or processes, which requires some form of shared state (like a shared counter) since no one node sees all the traffic.

dry run mode, running a rate limiting policy so it evaluates and logs what it would have done (allow/block) without actually enforcing it, used to validate a new policy before it affects real traffic.

edge enforcement, applying rate limits as early as possible in the request path (CDN, load balancer, gateway) rather than deep inside application code, so rejected requests never consume backend resources.

eventual consistency, a consistency model where distributed counters or state converge to the correct value over time rather than instantly, which distributed rate limiters sometimes accept as a tradeoff for speed and availability (see node local approximation).

exponential backoff, a client retry strategy where the wait time between retries doubles (or grows exponentially) after each failure, reducing pressure on a struggling or rate limiting server.

fair queuing, a scheduling approach that gives each client/flow a roughly equal share of capacity, preventing one heavy client from starving others.

fixed window counter, a rate limiting algorithm that counts requests in fixed time buckets (e.g., "this minute") and resets to zero at each boundary; simple but allows a burst of up to 2x the limit right at a window edge (end of one window + start of next).

GCRA, Generic Cell Rate Algorithm; a rate limiting algorithm (originally from ATM networking) that tracks a single "theoretical arrival time" value per key instead of a counter or log, giving smooth, leaky bucket like behavior with less memory than sliding window log. Used by libraries like Redis's.

graceful degradation, responding to overload by shedding or downgrading non essential work (lower fidelity responses, disabled features) instead of failing completely or letting the whole system fall over.

hard limit, a quota ceiling that cannot be exceeded; requests beyond it are rejected outright.

jitter, small randomization added to backoff delays so that many clients retrying after the same failure don't all retry at exactly the same moment and cause a synchronized thundering herd.

leaky bucket, a rate limiting algorithm that models requests as water poured into a bucket with a hole in the bottom draining at a fixed rate; requests are processed (or forwarded) at a constant output rate regardless of how bursty the input is, smoothing traffic rather than just capping it.

legitimate burst, a burst of traffic that has a normal, non abusive explanation (a mobile app reconnecting after being offline, a batch job kicking off), which a well tuned policy should tolerate rather than block.

limit key, the identifier a rate limiter groups requests by when counting usage, e.g., IP address, user ID, API key, or tenant ID. The choice of key determines who is being protected from whom.

load shedding, deliberately dropping or rejecting some requests during overload so the system can keep serving the rest, rather than degrading uniformly until everything times out.

metering, recording and aggregating how much of a resource (API calls, compute, storage) each customer actually consumes, the raw data usage based billing and quota enforcement are built on.

node local approximation, a distributed rate limiting shortcut where each server enforces a limit using only its own local counter (roughly total limit divided by node count) instead of coordinating through shared state; cheap and fast but can let the aggregate limit be exceeded across nodes.

noisy neighbor, a single tenant or client whose heavy usage degrades performance or availability for other tenants sharing the same infrastructure, the core problem tenant isolation and per tenant limiting exist to prevent.

penalty box, a temporary, harsher restriction (or full block) applied to a client after it's identified as abusive or repeatedly over its limit, until it cools down or is manually reviewed.

per API key limiting, rate limiting keyed on the API key presented with a request, common for programmatic/B2B access where one account may issue several keys for different integrations.

per IP limiting, rate limiting keyed on the client's IP address; simple and doesn't require authentication, but fragile since many users can share one IP (NAT, corporate networks) and attackers can rotate IPs.

per tenant limiting, rate limiting keyed on an entire customer organization (tenant) in a multi tenant system, so one tenant's usage can't degrade service for others.

per user limiting, rate limiting keyed on an authenticated user account, allowing limits to follow the person or account rather than their network location.

plan entitlement, the specific quota, rate limit, or feature access a customer's subscription plan grants them; the mechanism that turns pricing tiers into enforced technical limits.

policy as config, expressing rate limiting and quota rules (limits, windows, keys, exceptions) as declarative configuration rather than hardcoded logic, so policies can be changed, reviewed, and rolled out without a code deploy.

priority shedding, load shedding that drops lower priority requests first (e.g., background/batch traffic) while continuing to serve higher priority traffic (e.g., interactive user requests) during overload.

quota, a cap on total usage over a longer period (e.g., per day, per billing cycle), as opposed to a rate limit's short term requests per second cap; typically tied to a plan entitlement.

RateLimit Limit, a response header communicating the maximum number of requests allowed in the current window, so well behaved clients can self throttle proactively instead of discovering the limit via a 429.

RateLimit Remaining, a response header communicating how many requests the client has left in the current window.

RateLimit Reset, a response header communicating when the current rate limit window resets (as a timestamp or seconds remaining).

Redis, an in memory key value store commonly used to hold shared rate limit counters across multiple servers, because its single threaded command execution makes operations like atomic increments fast and race free.

refill rate, in a token bucket, the steady rate at which new tokens are added back to the bucket over time; this is effectively the sustained (non burst) rate limit.

Retry After, an HTTP header (often sent with a 429 or 503) telling the client how many seconds to wait, or a specific timestamp, before retrying.

shadow mode, running a new or stricter rate limiting policy alongside the live one, logging what it would have blocked, without actually blocking anything yet, a live traffic version of dry run mode used to validate before cutover.

shared counter, a counter value accessible to every server enforcing a rate limit, usually stored in a fast external store like Redis, so the limit is consistent no matter which node handles a given request.

sliding window counter, a rate limiting algorithm that approximates a true sliding window by weighting the current and previous fixed window counts proportionally to how far into the current window you are; smooths out the fixed window counter's edge burst problem with much less memory than a sliding window log.

sliding window log, a rate limiting algorithm that stores a timestamp for every request in the trailing window and counts how many fall within it; the most accurate approach but the most memory intensive since it retains per request data.

soft limit, a quota threshold that triggers a warning, throttling, or degraded behavior when crossed, but doesn't hard block the client outright.

spike arrest, a policy that smooths or caps momentary traffic spikes over very short intervals (seconds, not minutes), distinct from an overall rate limit, aimed specifically at protecting backends from sudden bursts.

tenant isolation, architectural and policy measures (including per tenant limiting) that ensure one tenant's load, failures, or misbehavior can't affect another tenant sharing the same system.

throttling, actively slowing down or delaying a client's requests (rather than outright rejecting them) once it approaches or exceeds its rate limit.

token bucket, a rate limiting algorithm where a bucket holds tokens added at a steady refill rate up to a bucket capacity; each request consumes a token, and requests are rejected or delayed when the bucket is empty. Naturally supports bursting up to the bucket's capacity while enforcing a long run average rate.

usage based billing, a pricing model that charges customers according to metered consumption rather than (or in addition to) a flat subscription fee, directly linking quota/metering data to revenue.

weighted fair queuing, fair queuing where shares aren't equal but proportional to assigned weights (e.g., a customer's plan tier), so higher tier customers get a larger guaranteed share of capacity without starving lower tiers entirely.
