# Rate Limiting & Quotas — Dictionary

**429 Too Many Requests** — the HTTP status code a server returns when a caller has exceeded a rate limit or quota. Should be paired with a `Retry-After` header telling the caller when it's safe to try again.

**abuse detection** — heuristics or models that try to tell malicious or runaway traffic (credential stuffing, scraping, retry storms) apart from normal usage, often by looking at patterns across many requests rather than a single request in isolation.

**allowlist** — a set of clients (IPs, API keys, accounts) explicitly exempted from normal rate limits, typically internal services, trusted partners, or monitoring probes.

**API gateway** — a dedicated layer in front of backend services that centralizes cross-cutting concerns like authentication, routing, and rate limiting, so individual services don't each reimplement it.

**application-layer enforcement** — rate limiting done inside the application/service code itself rather than at the edge, useful when the limit depends on business logic (e.g., "this user has 3 active exports running") that only the app knows.

**atomic increment** — a counter update (like Redis's `INCR`) that reads and increments a value as one indivisible operation, so concurrent requests don't race and undercount usage.

**backpressure** — a system signaling upstream callers or internal producers to slow down because it can't keep up, rather than silently queuing forever or falling over. Rate limiting is one mechanism for applying backpressure.

**bucket capacity** — the maximum number of tokens (or requests) a token bucket can hold at once; it caps how large a burst can be even when the bucket is full.

**burst** — a short spike of requests well above a client's steady-state rate, which may be legitimate (a user re-syncing a client) or a sign of abuse.

**burst allowance** — the amount of burst above the steady-state rate a policy explicitly permits, usually implemented via bucket capacity in a token bucket.

**cell-based rate limiting** — a distributed rate-limiting approach that partitions traffic and counters by shard/cell (e.g., by hash of the limit key) so no single node or store has to track every key, trading perfect global accuracy for horizontal scalability.

**CDN** — a content delivery network; a globally distributed edge layer that can absorb and rate-limit traffic before it ever reaches origin servers, often the cheapest place to block obvious abuse.

**client backoff** — the practice of a well-behaved client waiting before retrying after a 429 or error, instead of immediately hammering the server again.

**concurrency limit** — a cap on how many requests or operations a client can have in flight at the same time, as opposed to a cap on requests per time window; protects against long-running or resource-heavy operations piling up.

**denylist** — a set of clients explicitly blocked or subjected to stricter limits, typically added after abuse is detected.

**distributed rate limiting** — enforcing a single rate limit consistently across multiple servers or processes, which requires some form of shared state (like a shared counter) since no one node sees all the traffic.

**dry-run mode** — running a rate-limiting policy so it evaluates and logs what it would have done (allow/block) without actually enforcing it, used to validate a new policy before it affects real traffic.

**edge enforcement** — applying rate limits as early as possible in the request path (CDN, load balancer, gateway) rather than deep inside application code, so rejected requests never consume backend resources.

**eventual consistency** — a consistency model where distributed counters or state converge to the correct value over time rather than instantly, which distributed rate limiters sometimes accept as a tradeoff for speed and availability (see node-local approximation).

**exponential backoff** — a client retry strategy where the wait time between retries doubles (or grows exponentially) after each failure, reducing pressure on a struggling or rate-limiting server.

**fair queuing** — a scheduling approach that gives each client/flow a roughly equal share of capacity, preventing one heavy client from starving others.

**fixed window counter** — a rate-limiting algorithm that counts requests in fixed time buckets (e.g., "this minute") and resets to zero at each boundary; simple but allows a burst of up to 2x the limit right at a window edge (end of one window + start of next).

**GCRA** — Generic Cell Rate Algorithm; a rate-limiting algorithm (originally from ATM networking) that tracks a single "theoretical arrival time" value per key instead of a counter or log, giving smooth, leaky-bucket-like behavior with less memory than sliding window log. Used by libraries like Redis's `redis-cell`.

**graceful degradation** — responding to overload by shedding or downgrading non-essential work (lower-fidelity responses, disabled features) instead of failing completely or letting the whole system fall over.

**hard limit** — a quota ceiling that cannot be exceeded; requests beyond it are rejected outright.

**jitter** — small randomization added to backoff delays so that many clients retrying after the same failure don't all retry at exactly the same moment and cause a synchronized thundering herd.

**leaky bucket** — a rate-limiting algorithm that models requests as water poured into a bucket with a hole in the bottom draining at a fixed rate; requests are processed (or forwarded) at a constant output rate regardless of how bursty the input is, smoothing traffic rather than just capping it.

**legitimate burst** — a burst of traffic that has a normal, non-abusive explanation (a mobile app reconnecting after being offline, a batch job kicking off), which a well-tuned policy should tolerate rather than block.

**limit key** — the identifier a rate limiter groups requests by when counting usage — e.g., IP address, user ID, API key, or tenant ID. The choice of key determines who is being protected from whom.

**load shedding** — deliberately dropping or rejecting some requests during overload so the system can keep serving the rest, rather than degrading uniformly until everything times out.

**metering** — recording and aggregating how much of a resource (API calls, compute, storage) each customer actually consumes, the raw data usage-based billing and quota enforcement are built on.

**node-local approximation** — a distributed rate-limiting shortcut where each server enforces a limit using only its own local counter (roughly total limit divided by node count) instead of coordinating through shared state; cheap and fast but can let the aggregate limit be exceeded across nodes.

**noisy neighbor** — a single tenant or client whose heavy usage degrades performance or availability for other tenants sharing the same infrastructure, the core problem tenant isolation and per-tenant limiting exist to prevent.

**penalty box** — a temporary, harsher restriction (or full block) applied to a client after it's identified as abusive or repeatedly over its limit, until it cools down or is manually reviewed.

**per-API-key limiting** — rate limiting keyed on the API key presented with a request, common for programmatic/B2B access where one account may issue several keys for different integrations.

**per-IP limiting** — rate limiting keyed on the client's IP address; simple and doesn't require authentication, but fragile since many users can share one IP (NAT, corporate networks) and attackers can rotate IPs.

**per-tenant limiting** — rate limiting keyed on an entire customer organization (tenant) in a multi-tenant system, so one tenant's usage can't degrade service for others.

**per-user limiting** — rate limiting keyed on an authenticated user account, allowing limits to follow the person or account rather than their network location.

**plan entitlement** — the specific quota, rate limit, or feature access a customer's subscription plan grants them; the mechanism that turns pricing tiers into enforced technical limits.

**policy as config** — expressing rate-limiting and quota rules (limits, windows, keys, exceptions) as declarative configuration rather than hardcoded logic, so policies can be changed, reviewed, and rolled out without a code deploy.

**priority shedding** — load shedding that drops lower-priority requests first (e.g., background/batch traffic) while continuing to serve higher-priority traffic (e.g., interactive user requests) during overload.

**quota** — a cap on total usage over a longer period (e.g., per day, per billing cycle), as opposed to a rate limit's short-term requests-per-second cap; typically tied to a plan entitlement.

**RateLimit-Limit** — a response header communicating the maximum number of requests allowed in the current window, so well-behaved clients can self-throttle proactively instead of discovering the limit via a 429.

**RateLimit-Remaining** — a response header communicating how many requests the client has left in the current window.

**RateLimit-Reset** — a response header communicating when the current rate-limit window resets (as a timestamp or seconds remaining).

**Redis** — an in-memory key-value store commonly used to hold shared rate-limit counters across multiple servers, because its single-threaded command execution makes operations like atomic increments fast and race-free.

**refill rate** — in a token bucket, the steady rate at which new tokens are added back to the bucket over time; this is effectively the sustained (non-burst) rate limit.

**Retry-After** — an HTTP header (often sent with a 429 or 503) telling the client how many seconds to wait, or a specific timestamp, before retrying.

**shadow mode** — running a new or stricter rate-limiting policy alongside the live one, logging what it would have blocked, without actually blocking anything yet — a live-traffic version of dry-run mode used to validate before cutover.

**shared counter** — a counter value accessible to every server enforcing a rate limit, usually stored in a fast external store like Redis, so the limit is consistent no matter which node handles a given request.

**sliding window counter** — a rate-limiting algorithm that approximates a true sliding window by weighting the current and previous fixed-window counts proportionally to how far into the current window you are; smooths out the fixed window counter's edge-burst problem with much less memory than a sliding window log.

**sliding window log** — a rate-limiting algorithm that stores a timestamp for every request in the trailing window and counts how many fall within it; the most accurate approach but the most memory-intensive since it retains per-request data.

**soft limit** — a quota threshold that triggers a warning, throttling, or degraded behavior when crossed, but doesn't hard-block the client outright.

**spike arrest** — a policy that smooths or caps momentary traffic spikes over very short intervals (seconds, not minutes), distinct from an overall rate limit, aimed specifically at protecting backends from sudden bursts.

**tenant isolation** — architectural and policy measures (including per-tenant limiting) that ensure one tenant's load, failures, or misbehavior can't affect another tenant sharing the same system.

**throttling** — actively slowing down or delaying a client's requests (rather than outright rejecting them) once it approaches or exceeds its rate limit.

**token bucket** — a rate-limiting algorithm where a bucket holds tokens added at a steady refill rate up to a bucket capacity; each request consumes a token, and requests are rejected or delayed when the bucket is empty. Naturally supports bursting up to the bucket's capacity while enforcing a long-run average rate.

**usage-based billing** — a pricing model that charges customers according to metered consumption rather than (or in addition to) a flat subscription fee, directly linking quota/metering data to revenue.

**weighted fair queuing** — fair queuing where shares aren't equal but proportional to assigned weights (e.g., a customer's plan tier), so higher-tier customers get a larger guaranteed share of capacity without starving lower tiers entirely.
