---
title: "AWS CloudFront — CDN: Debugging at Staff Level"
tags: [aws, cloudfront, cdn, study-guide, debugging]
---

# AWS CloudFront — CDN: Debugging at Staff Level

> Debugging a CDN is debugging a system you cannot step through: the bug lives at an edge location in another country, the state that matters is a cache entry you can't inspect, and half your "bugs" are actually correct behavior applied to a config you misremember. Staff-level here means reasoning from a few external signals to a fault you'll never directly observe.

The hard truth of CloudFront debugging is that you are always one layer removed from the thing that's wrong. You can't attach a debugger to an edge location. You can't dump the cache. You infer everything from response headers, log aggregates, and metrics — and the discipline is knowing which inference is sound and which is a trap. This page is the playbook: how this layer fails, the order you look at things, how you cut the search space, the nightmare bugs, the false trails, and when to stop.

---

## How this layer fails

CloudFront failures cluster into a handful of characteristic shapes. Learn the shapes and half your triage is pattern-matching:

- **Cache-key shatter.** A high-cardinality element — a session cookie, a `?t=<timestamp>`, an unbounded query string — got included in the cache key, so every request produces a unique entry and hit rate craters toward zero. The commonest and most damaging CloudFront failure, and it's usually self-inflicted by a policy change. See [L05: the cache key model](./lessons/L05-the-cache-key-model.md).
- **Staleness / freshness inversion.** Content changed at the origin but viewers still get the old copy — a `Cache-Control` that's too permissive, a Max TTL that overrides a shorter origin directive, or a deploy that reused a filename instead of fingerprinting it. See [L06: TTLs, invalidation, and freshness](./lessons/L06-ttls-invalidation-and-freshness.md).
- **Behavior mis-routing.** A path matched the wrong cache behavior because precedence is top-down and someone put a broad pattern above a narrow one, so `/api/*` traffic is being cached as if it were static. See [L04: cache behaviors and path routing](./lessons/L04-cache-behaviors-and-path-routing.md).
- **Origin lockdown breakage.** OAC/OAI misconfiguration — the bucket policy doesn't grant the distribution, Object Ownership isn't "Bucket owner enforced," or a signed-URL/OAC interaction denies a request that should succeed. Manifests as 403s that only happen through CloudFront. See [L02: origins and securing S3 with OAC](./lessons/L02-origins-and-securing-s3-with-oac.md).
- **TLS / certificate / domain failures.** ACM cert not in `us-east-1`, minimum TLS version mismatch, SNI issue, or an alternate-domain-name (CNAME) that doesn't match the cert. Looks like a total outage but is a handshake problem. See [L09: private content, HTTPS, and compression](./lessons/L09-private-content-https-and-compression.md).
- **Edge-function faults.** A CloudFront Function or Lambda@Edge throws, times out, rewrites the request wrong, or reaches for a capability it doesn't have (a network call from a CloudFront Function). The bug appears *only* once the function is attached. See [L08: edge compute](./lessons/L08-edge-compute-functions-and-lambda-edge.md).
- **Compression / Vary confusion.** `Accept-Encoding` splits the cache into compressed and uncompressed variants; a viewer gets the wrong encoding or an unexpected miss because the variant they need isn't cached yet.
- **Cost blowups.** Not an error, a *bill* — data transfer out spiked, or invalidations/edge-function invocations ran away. Fails silently until finance notices. See [L10: observability, cost, and architecture](./lessons/L10-observability-cost-and-architecture.md).

---

## The triage sequence

The first fifteen minutes have an order, and the order exists to *cut the search space before you go deep*, not to fix anything yet.

1. **`X-Cache` and `Age` on a live request — first, always.** It's the cheapest signal and it bisects the whole problem: `Hit` vs `Miss` vs `RefreshHit` tells you instantly whether you're chasing a caching problem, an origin problem, or a routing problem. `Age` tells you whether caching is even happening. You do this before opening the console because it's five seconds and it aims everything that follows.
2. **CloudWatch for the timeline — second.** Now that you know the *shape*, find out *when* and *how much*. Pull the relevant metric (`CacheHitRate`, `5xxErrorRate`, `OriginLatency`) and find the edge — the moment it changed. A snapshot is a symptom; the timeline is a suspect, because it correlates against your deploy log. This is second because it turns "something's wrong" into "something changed at 14:32."
3. **Correlate the edge-time against changes — third.** Deploys, cache-policy edits, edge-function attachments, cert rotations. The overwhelming majority of CloudFront incidents are config-caused and self-inflicted; if the metric cliff lines up with a change, you've likely found the cause before touching the wire again. This is third because it's the highest-probability root cause and it's nearly free to check.
4. **Only now go deep** — read the config/policy or aggregate the logs, guided by the shape (step 1) and the suspect change (step 3).

The *why* of this order: each step is cheaper than the next and each one narrows what the next has to search. Header → shape. Metrics → timeline. Change-correlation → suspect. You earn the right to expensive log spelunking by first proving you actually need it.

---

## Localizing the fault

Every good CloudFront bisection cuts the system at a *boundary you can observe from outside*. Your job is to pick the cut that halves the search space with one observation:

- **Edge vs origin: hit CloudFront, then hit the origin directly.** The most powerful single cut. `curl` the `*.cloudfront.net` URL and `curl` the origin directly (bypassing the CDN). If the origin misbehaves on direct hit, CloudFront is innocent and you've eliminated the entire CDN in one request. If the origin is clean but CloudFront is wrong, the fault is at the edge — a behavior, policy, or function.
- **Which behavior matched: test the path boundary.** Request a URL that clearly falls in one behavior and one that clearly falls in another. If mis-routing is the bug, the two responses diverge in a way that names the offending precedence rule. You're bisecting the ordered behavior list.
- **Which cache-key element shattered: strip inputs one at a time.** Replay the request removing one header/cookie/query-string per attempt. The removal that makes a persistent `Miss` become a `Hit` names the poisoned key component. This is binary search over the cache key.
- **Which POP / geography: vary your vantage point.** A bug at one edge location and not another points at replication lag (Lambda@Edge, cert, or config not fully propagated) rather than a logic error. Requesting from two geographies is a cut along the *distribution* axis.
- **With vs without the edge function.** Detach the function (or route to a behavior without it) and re-test. If the bug vanishes, you've cut the fault into the function's code. Attach-and-diff is the cleanest cut when a function is in play.
- **Compressed vs uncompressed: toggle `Accept-Encoding`.** Request with and without `Accept-Encoding: br`/`gzip`. If only one variant misbehaves, you've localized to the compression/Vary interaction.

---

## The hard bugs

These are the ones that eat afternoons. Each has a signature and a way to corner it.

**1. The intermittent hit/miss that depends on which POP you land on.** You see `Hit` from home and the user swears it's always `Miss`. This is the CDN heisenbug: cache state is *per-edge-location*, so a warm entry in your city says nothing about a cold entry in theirs, and the regional edge cache adds a second layer that makes a "miss" at the edge still a "hit" upstream. **How you corner it:** stop reasoning from single requests. Move to aggregate hit rate in CloudWatch and real-time logs grouped by edge location — the truth is statistical, not anecdotal. Any conclusion drawn from one `curl` about a global cache is a mistake.

**2. The cache-key shatter that only a fraction of traffic triggers.** Overall hit rate looks *fine* (say 88%), but a specific segment — logged-in users, one campaign's UTM-tagged links — gets 0% because their requests carry a high-cardinality element the cache key includes. The aggregate hides it. **How you corner it:** don't trust the aggregate. Group logs by the cache-key components *and* by the suspect segment; the shattered slice is the row whose distinct-key count equals its request count. This is why you pre-instrument real-time logs with the key components — retro-fitting is impossible.

**3. Stale content that survives your invalidation.** You invalidated, you still see the old copy, and you conclude invalidation is broken. It usually isn't — invalidation is *asynchronous* and propagates across POPs over time, and meanwhile a browser cache or an intermediate cache may be holding the old copy independently. **How you corner it:** confirm a genuine origin `Miss` from a clean client (no browser cache, e.g. fresh `curl`) *after* allowing propagation time, and check the `Cache-Control` the origin is actually sending — the recurring root cause is a too-permissive origin directive that re-stales the content on the very next fetch.

**4. The clock/TTL interaction that serves content "too long."** Content that should expire keeps serving because Max TTL is capping *above* the origin's intended `max-age`, or the origin went silent and Default TTL filled in a longer life than anyone expected. The bug is that CloudFront's three-value override system *won*, not your origin header. **How you corner it:** read Min/Default/Max TTL and the origin `Cache-Control` side by side and simulate the precedence by hand — Min floors, Max caps, Default fills the silence. The mismatch between what you *think* the origin dictates and what CloudFront *actually enforces* is the bug.

**5. The Lambda@Edge replication / region-of-logs trap.** Your function works in the test console and in `us-east-1`, but misbehaves for real viewers, and you can't find the logs. Lambda@Edge replicates globally and *logs to the region of the edge that ran it* — so you're staring at empty `us-east-1` logs while the errors pile up in the region nearest your users. New versions also take time to replicate, so you may be testing old code at some POPs. **How you corner it:** look for logs in the region nearest the *affected viewers*, not where you deployed, and confirm the version actually propagated before concluding the code is wrong.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The CDN is down" → it's DNS or the certificate.** A resolution failure or a TLS handshake error (wrong cert region, CNAME/cert mismatch, min-TLS too high for the client) presents as a total CDN outage. `dig` and a raw TLS check clear CloudFront before you spend an hour in the distribution config. See [../dns/_index.md](../dns/_index.md) and [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md).
- **"Invalidation is broken" → it's the origin `Cache-Control`.** The invalidation worked; the very next fetch re-cached stale content because the origin is still sending a permissive directive. Chasing the invalidation mechanism wastes the afternoon the origin header would have saved.
- **"Hit rate is fine, so caching is fine" → the aggregate is masking a shattered segment.** A healthy overall number can hide a 0%-hit slice that's driving all your origin load and cost. Never let the aggregate close the investigation.
- **"The origin is slow" → the origin is fine and the cache is missing.** Rising `OriginLatency` is often a *symptom* of a hit-rate collapse (every miss hammers the origin), not a cause. Fix the cache and the latency evaporates; "optimize the origin" is treating the wound, not the injury.
- **"It's a code bug in my edge function" → the function never ran.** A silent non-trigger (wrong trigger point, wrong behavior, unpropagated version) looks identical to buggy logic from the outside. Confirm *invocation* before you debug *behavior*.
- **"403 means my content is missing" → it's the OAC/bucket-policy lockdown.** A 403 *through* CloudFront on content that exists is almost always an origin-access misconfiguration, not a missing object. The tell: the object is present in S3 but the distribution isn't authorized to read it.
- **"It works for me" → you're a warm POP with a warm browser cache.** Your local success is the least informative data point in the entire investigation.

---

## When to stop debugging

Staff-level judgment is knowing that *root cause is not the goal during an incident — stability is.* You stop root-causing and stabilize when:

- **Users are being harmed and a mitigation exists.** If content is wrong or the site is erroring and you have a lever — invalidate the bad path, revert the cache policy to its last-known-good, detach the misbehaving edge function, roll the distribution config back to the previous version — you pull the lever *first* and investigate *after*. A cache-policy revert that restores hit rate stops the origin from melting; understanding exactly which key element shattered can wait for the postmortem.
- **The cost of continued investigation exceeds the cost of the blast radius.** Runaway data-transfer or invalidation spend, or an origin about to fall over from miss-driven load, means you stabilize (raise cache coverage, cut the offending traffic) before you finish the forensics.
- **You're past your confident search space.** If two or three bisections haven't cornered it, rolling back the most recent change is both a mitigation *and* a diagnostic — if the symptom clears, you've localized the fault to that change without ever fully understanding it live.

**Preserve evidence while you stabilize.** The trap is that mitigation destroys the crime scene. Before you revert or invalidate: capture the current `X-Cache`/`Age`/full headers from an affected request, note the exact CloudWatch timestamps and metric values, snapshot or export the relevant log window, and record the *current* config/policy state (versions are your friend — CloudFront config changes are versioned, so note which version you're rolling *from*). You want a rollback you can *reverse* and a set of artifacts that let you finish root-causing in the calm of a postmortem. The staff move is to stabilize in a way that keeps both the users safe *and* the evidence intact — mitigate-first does not mean investigate-never. See [../incident-response/_index.md](../incident-response/_index.md).

---

## See also

- [Tools](./tools.md) — the instrument panel these moves operate
- [Concepts ladder](./concepts.md) — the terminology and rung structure behind every failure mode here
- [../caching/_index.md](../caching/_index.md) — the caching fundamentals under key-shatter and staleness bugs
- [../incident-response/_index.md](../incident-response/_index.md) — mitigate-first, evidence-preserving discipline
- [../dns/_index.md](../dns/_index.md) — the "CDN is down" false trail almost always starts here
