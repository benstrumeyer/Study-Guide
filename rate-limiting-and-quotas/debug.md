# Rate Limiting & Quotas: Debugging at Staff Level

> When a limit misbehaves, the bug is rarely the algorithm — it's which layer counted, what key it used, and whether the count was even true.

Rate-limiting bugs are uniquely nasty for one reason: the whole point of a limiter is to *reject traffic*, so a broken limiter and a correctly-working one produce the same surface symptom — someone got a 429. The customer can't tell "you're being throttled correctly" from "our limiter is inflating your count 4x," and neither can you, from the outside. Debugging here is almost entirely the work of localizing *which* of several stacked, distributed, clock-sensitive counters produced a given decision, and whether that counter was telling the truth. This playbook is how a staff engineer does that fast.

## How this layer fails

The characteristic failure modes of rate limiting, specific to this domain:

- **Quota inflation across a fleet.** A limiter that's correct on one box under-enforces by roughly the instance count once it's horizontally scaled with node-local counters — the true global count is the unseen sum across instances ([Lesson 8](./lessons/L08-distributed-rate-limiting.md)). Symptom: a client capped at N gets ~N×(instances) through, and every individual instance's logs insist it's under limit.
- **Boundary-burst leakage.** The fixed-window flaw from [Lesson 2](./lessons/L02-fixed-window-counter.md): two bursts straddling a window seam push 2N through in a rolling window even though each clock-aligned bucket stayed legal. Symptom: intermittent overload right at round-number timestamps, invisible to a limiter that only ever checks its own bucket.
- **Wrong-key collisions.** The limit counts against the wrong identity ([Lesson 4](./lessons/L04-choosing-the-key.md)) — many users behind one NAT egress IP sharing a per-IP limit, or a tenant-ID mapping bug collapsing several customers onto one key. Symptom: unrelated customers throttle each other; a limit that "works" until a big customer's office all logs in at once.
- **The check-then-act race.** Concurrent requests each read a stale count, each conclude they're under limit, each proceed — the counter update wasn't atomic ([Lesson 8](./lessons/L08-distributed-rate-limiting.md)). Symptom: the limit leaks slightly-over under high concurrency and is impossible to reproduce at low load.
- **Retry-storm self-inflation.** Clients that ignore `Retry-After` ([Lesson 6](./lessons/L06-the-429-protocol.md)) hammer on a fixed interval, and their own retries keep the counter pinned at the limit — the limiter is now generating the traffic that sustains the block. Symptom: a 429 that never clears even after the original burst is long gone.
- **The counter store as a new failure surface.** The shared Redis that fixed quota inflation is now a latency tax on every request and, if not made HA, a single point of failure. Symptom: a Redis blip becomes a full outage (fail-closed) or a wide-open limiter (fail-open) — depending on a choice someone may never have made deliberately.
- **Silent policy drift.** A limit tightened, loosened, or shadowed in the wrong environment; a gateway policy that never deployed; two overlapping policies where the stricter silently wins. Symptom: production behaves nothing like the config in the repo.
- **Quota vs rate-limit confusion.** A monthly quota ([Lesson 7](./lessons/L07-quotas-as-entitlements.md)) and a per-second rate limit are both counters, but conflating their staleness tolerance means either a quota that's wrong for hours or a rate limit that's far too slow to react.

## The triage sequence — the first 15 minutes

Order matters here because each step *localizes* before the next one *diagnoses*. Don't skip ahead.

1. **Read the reject rate against baseline, broken down by layer and policy.** Before touching anything, look at the shape. A **step change** points at a config/deploy (something shipped). A **ramp** points at an attack or a client spinning up. A **spike-and-recover** points at a boundary burst. This one glance rules out entire categories and tells you whether you're stopping something good or something bad. *Why first: it's read-only, instant, and it picks which of the branches below you even walk down.*
2. **Read the actual rejected response — the wire, from the client's side.** The 429's headers localize the enforcing layer for free: RateLimit-* headers present means *your application limiter* answered; their absence means an edge/WAF/LB rejected it before your app ever saw it. *Why second: knowing which layer fired eliminates every tool for every other layer. You can't debug the gateway if the edge is doing the rejecting.*
3. **Read the disputed key directly in the counter store — value and TTL.** Now that you know the layer, go to the actual number. Higher than the client's traffic explains → key collision or self-inflating retries. Right, but rejected anyway → the *decision*, not the count. Absent → you're limiting somewhere else; go back to step 2. *Why third: it splits "the count is wrong" from "the count is right and the rule is wrong," which are completely different investigations.*
4. **Confirm the effective policy on the exact route.** Read the running config, not the one you remember, and diff it against the repo. Drift, a non-deployed change, or an unintended route match resolves a large fraction of incidents right here. *Why fourth: only now do you know the layer and the key, so you know which policy to even look at.*

If those four don't crack it, you're into a hard bug, below.

## Localizing the fault — cutting the search space in half

The stacked, distributed nature of this domain gives you clean bisections:

- **Bisect the layers.** Edge → gateway → app is a pipeline. The RateLimit-* header presence (triage step 2) tells you which half rejected. If the app annotated it, the edge and gateway are innocent; if it's bare, the app never saw the request. One observation halves the stack.
- **Bisect fleet-wide vs local.** Read the same key from two instances at once. **Agree** → the count is centralized and truthful; the bug is in the policy or the key. **Disagree** → you've proven node-local drift, and the entire investigation collapses onto the distributed-counting axis. This single test is the fastest way to confirm or kill a quota-inflation theory.
- **Bisect count vs decision.** Does the counter value *justify* the rejection? Yes → hunt upstream for *why the count is that high* (who's sharing the key, is it retries). No → the count is fine and the *comparison* is broken (wrong threshold, wrong plan lookup, stale entitlement from [Lesson 7](./lessons/L07-quotas-as-entitlements.md)). These never overlap; pick the right one and you've halved the work.
- **Bisect load-dependent vs load-independent.** Reproduce at low concurrency. If it only breaks under concurrent load, you're looking at a race or a boundary burst; if it breaks at one request per second, it's a policy, key, or config bug. Load is the axis that separates the timing bugs from the logic bugs.
- **Bisect in time against the deploy log.** A reject-rate step change lines up against deploys, flag flips, and plan-config changes. If the step is at 14:03 and a gateway deploy landed at 14:02, you're nearly done — correlation in time is the cheapest localizer you have.

## The hard bugs

**The race that only shows under concurrency (check-then-act).** Two requests read the same pre-increment count, both pass, both write N+1. It vanishes the moment you add a log line or step through it — a true heisenberg, because logging changes the timing that causes it. *How a staff engineer corners it:* don't try to catch it live. Reproduce it deterministically with a traffic generator firing a tight concurrent burst at one key, and prove it by watching the counter exceed the limit. The fix is structural, not investigative — make the read-check-write atomic (`INCR`, or a Lua script executed inside the store) so the interleave is impossible, then re-run the same burst to confirm the leak is gone.

**The boundary burst that's legal in every bucket.** The limiter is correct by its own accounting and the origin still tanks, because the damage happens *across* the window seam, not inside any one window. It's a heisenbug of *framing*: look only at fixed windows and there is no bug. *How a staff engineer corners it:* stop looking at clock-aligned buckets and measure the true rolling rate over any sliding N-second span around round-number timestamps. Once you see 2N in a rolling window, the fix is the sliding-window or token-bucket approach from [Lesson 3](./lessons/L03-algorithm-family.md) — the counting model was the bug, not the threshold.

**The prod-only quota leak.** Everything passes in staging and the limit inflates in production — because staging runs one instance and prod runs twelve, so node-local counting only leaks at fleet scale ([Lesson 8](./lessons/L08-distributed-rate-limiting.md)). *How a staff engineer corners it:* recognize the environment shape mismatch immediately (single-instance test, multi-instance prod is *the* tell), then run the two-instance key-read bisection above to confirm drift, rather than trying to reproduce twelve-way inflation locally.

**The clock-skew sync bug.** Node-local periodic sync reconciles counts by timestamp, and meaningful NTP drift between servers makes the reconciliation quietly wrong — counts that should merge don't, or merge into the wrong window. *How a staff engineer corners it:* treat NTP sync as a verified precondition, not an assumption. Check drift across the fleet first; a limiter that "works except sometimes" on a fleet with a drifting clock is the clock until proven otherwise. This is why clock-aligned windows and timestamp-based reconciliation deserve extra suspicion.

**The self-sustaining retry storm.** A 429 that refuses to clear long after the original spike, because misbehaving clients ignoring `Retry-After` are refilling the counter with their own retries. It looks like an ongoing attack; it's an echo. *How a staff engineer corners it:* look at the *inter-arrival pattern* of the offending key. Retries that arrive on a suspiciously fixed interval (not the jittered backoff a well-behaved client would use) are the fingerprint. The fix is client-side cooperation ([Lesson 6](./lessons/L06-the-429-protocol.md)) — and on the server side, resisting the urge to raise the limit, which just feeds the storm.

## False trails

Symptoms in this domain that reliably point at the wrong cause:

- **"We use Redis, so the count must be right."** The most expensive false comfort here. A non-atomic get-then-set against Redis reintroduces the exact race Redis was supposed to fix, one network hop later. "Shared store" does not mean "safe" — only atomicity does. Don't let the presence of Redis end the count-correctness question.
- **A 429 spike looks like an attack.** It's just as often a limit you accidentally *tightened*, a plan-config change that lowered an allowance, or a retry storm echoing an old spike. Read the reject-rate *shape* and correlate with deploys before you reach for DDoS mitigation — you may be attacking your own launch.
- **"The customer is over their limit"** when the real cause is key collision — many identities counted as one ([Lesson 4](./lessons/L04-choosing-the-key.md)). The count is genuinely high; the conclusion that *this customer* caused it is wrong. Always confirm *who* is in the key before blaming the caller.
- **Blaming the algorithm.** Token bucket vs sliding window is almost never the bug. The bug is the key, the layer, the atomicity, or the config. Rewriting the algorithm is the tempting, satisfying, and usually wrong move.
- **"Staging is fine, so the code is fine."** Staging's single instance hides every distributed-counting bug in the domain. A clean staging run is *evidence of nothing* for quota-inflation and race classes — it's the wrong environment shape to expose them.
- **Latency regression blamed on the app.** When p99 creeps up after a limiter change, the app code looks innocent because it is — the added shared-counter round-trip is the cost. "Redis is fast" is true in the median and still the reason your tail doubled. Trace the check latency specifically.

## When to stop debugging

A staff engineer knows the limiter exists to protect the system, so a *misbehaving* limiter is often best neutralized before it's understood. Stop root-causing and stabilize when:

- **The limiter itself is causing an outage.** If a fail-closed counter store went unreachable and is now blocking all traffic, you flip to fail-open (or bypass that limit) *first* and diagnose Redis second. The limiter's job is to protect the service, not become the incident.
- **Legitimate customers are being wrongly rejected at scale.** A too-tight or misconfigured limit hurting real users is a rollback-first situation — revert the policy change or widen the limit to restore service, then investigate why it was wrong on your own time.
- **A volumetric flood is threatening the origin.** Mitigate at the edge immediately ([Lesson 5](./lessons/L05-where-to-enforce.md)) — tighten the front door and watch origin load drop — long before you've identified *who* is attacking. Root cause does not save the origin; shedding does.

**Preserving evidence while you stabilize** is the part juniors skip. Before you roll back a policy, capture the effective running config so you can diff what actually changed. Before you flip the counter store to fail-open, snapshot the disputed key's value and TTL and grab the reject-rate graph — the moment you widen the limit, the symptom vanishes and so does your ability to prove what it was. Note the timestamp of every mitigation you apply, because your reject-rate timeline is now *your* changes layered on top of the bug, and untangling them later requires knowing which step was yours. Mitigate fast, but never mitigate *blind* — a screenshot and a config snapshot cost ten seconds and save the post-incident review.

## See also

- [./tools.md](./tools.md) — the instrument panel these moves operate.
- [./concepts.md](./concepts.md) — the ten-rung route up, for the concepts each bug maps to.
- [../incident-response/_index.md](../incident-response/_index.md) — running the incident, communicating, and the post-mortem.
- [../resilience-failure-handling/_index.md](../resilience-failure-handling/_index.md) — fail-open/fail-closed and degrading gracefully under a bad dependency.
- [../distributed-systems/_index.md](../distributed-systems/_index.md) — the consistency-vs-availability tension behind the shared-counter tradeoff.
