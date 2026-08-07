---
title: "AWS CloudFront — CDN: Tools"
tags: [aws, cloudfront, cdn, study-guide, tools]
---

# AWS CloudFront — CDN: Tools

> The staff engineer's instrument panel for a CDN you cannot see: the edge is a black box in hundreds of cities, so your entire diagnostic surface is a handful of response headers, three log tiers, and a set of policies you must read like source code.

CloudFront is deceptive because the thing you are operating runs at edge locations you will never SSH into. You do not get a process to `top`, a disk to `df`, or a heap to profile. What you get instead is a small, precise set of instruments — mostly response headers and log streams — and the discipline to instrument the distribution *before* the incident, not during it. This page is about knowing which instrument answers which question, and knowing what each one is blind to.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| `X-Cache` + `Age` response headers | Did this specific request hit the edge cache, and how old is the copy? | First move on any hit-rate or staleness complaint — the cheapest signal you have |
| `curl -sv` / browser DevTools Network tab | What headers actually flowed, and what did the viewer really receive? | Reproducing a single request end-to-end; confirming a fix on the wire |
| CloudWatch metrics (`CacheHitRate`, `OriginLatency`, `5xxErrorRate`, `TotalErrorRate`) | Is this a trend, and when did it start? | Any "it got worse" report — you need a timeline, not a snapshot |
| Standard access logs (→ S3) | Over a window, what paths, cache-key diversity, and status mix did we serve? | Post-hoc analysis, cost attribution, hunt for the query string that shattered the cache |
| Real-time logs (→ Kinesis) | What is happening *right now*, request by request? | A live incident where per-second detail matters and sampled logs lag |
| The distribution config itself (behaviors, policies) | What are the *rules* — which behavior matched, which cache policy keyed this? | Whenever the wire disagrees with your mental model of routing/caching |
| Cache / origin-request / response-headers policies | What is in the cache key vs merely forwarded vs injected at egress? | Diagnosing hit-rate collapse or a missing/extra header |
| Invalidations | Flush specific paths so the next request refetches from origin | The escape hatch for stale content — not a deploy step |
| Edge-function test/logging (CloudWatch Logs) | Did my CloudFront Function / Lambda@Edge run, and what did it do to the request? | Any behavior change that only appears once a function is attached |
| `dig` / DNS resolution | Is the viewer even reaching CloudFront, or resolving somewhere else? | "The whole site is down" before you blame the CDN |

---

## Core tools, deeply

### The `X-Cache` and `Age` header pair

**What it is.** Two response headers CloudFront stamps on every response. `X-Cache` reads `Hit from cloudfront` or `Miss from cloudfront` (and variants like `RefreshHit`, `Error from cloudfront`); `Age` counts seconds since the cached copy was fetched from origin. Together they are the single most information-dense signal in the whole system — see [L03: the request flow and reading X-Cache](./lessons/L03-the-request-flow-and-x-cache.md).

**How a staff engineer actually uses it.** Not "is it a hit" — that's the tutorial. You read the *pair* across *repeated* requests. A `Miss` followed by a `Hit` with an `Age` that climbs monotonically means caching is healthy and you're chasing the wrong thing. A perpetual `Miss` on an asset that should cache tells you the cache key is exploding or a `Cache-Control: no-store` is leaking from the origin. An `Age` that *resets to near-zero* on every request while `X-Cache` claims `Hit` is the fingerprint of a shattered key — you're getting a fresh entry each time and one specific viewer happens to repeat. You also read `X-Cache` from *two different geographies*, because a hit at one POP says nothing about another.

**One power move.** Fire the same URL a few times in a tight loop and watch `Age` alone. If it monotonically increases, the edge is serving one cached object and your problem is elsewhere. If `Age` bounces around unpredictably, you are landing on different edge locations *or* different cache-key entries — and that single observation splits your entire search space in two.

**Blind spot.** These headers describe the *viewer-facing* edge only. They cannot tell you whether a `Miss` was satisfied by the regional edge cache or went all the way to your origin — both look identical from the outside. When origin load is your concern, `X-Cache` is not enough; you need origin-side metrics or logs to see what actually reached the source.

### `curl -sv` and the DevTools Network tab

**What it is.** The wire-level truth. `curl -sv` (or `-I` for headers only) shows you exactly what request left and what response came back; the browser Network tab shows the same plus what the *browser* did with it (cache, CORS, redirects).

**How a staff engineer actually uses it.** You stop trusting the console's summary and go to the wire. You send requests with and without specific headers (`-H 'Accept-Encoding: br'` to prove compression varies the cache; a specific cookie to prove it does or does not shatter the key) and you diff the responses. The move is *controlled variation*: change exactly one input, watch exactly one output. You also use `curl` to hit the origin *directly* (bypassing CloudFront) to prove whether a bug lives at the edge or at the source — if the origin misbehaves on direct hit, CloudFront is innocent.

**One power move.** Reproduce a reported cache miss by copying the *exact* headers from the complaining client (DevTools "Copy as cURL") and replaying them. Nine times out of ten a header you didn't know was in the cache key — a `Vary`-triggering `Accept-Encoding`, an unexpected cookie — is the culprit, and it shows up instantly when you strip headers one at a time.

**Blind spot.** `curl` sees one request from one place at one moment. It cannot tell you frequency, distribution across POPs, or whether the problem is 0.1% or 90% of traffic. It confirms mechanism, never scale.

### CloudWatch metrics

**What it is.** CloudFront's aggregate telemetry: `CacheHitRate`, `OriginLatency`, `4xxErrorRate`, `5xxErrorRate`, `TotalErrorRate`, request and byte counts — see [L10: observability, cost, and architecture](./lessons/L10-observability-cost-and-architecture.md).

**How a staff engineer actually uses it.** Metrics answer *when* and *how much*, which headers cannot. The first thing you do with a hit-rate complaint is pull `CacheHitRate` on a timeline and find the *edge* — the moment it stepped down. That timestamp is worth more than any single request, because it correlates against your deploy log: a hit-rate cliff at 14:32 that matches a deploy at 14:31 has already told you the root cause is in that changeset. You watch `OriginLatency` alongside — a hit-rate drop *and* rising origin latency is a feedback spiral (cache misses hammer a slowing origin), a different and more urgent problem than a clean hit-rate dip.

**One power move.** Overlay `CacheHitRate` with your deploy/config-change timeline on the same chart. Config changes to cache policies are the number-one cause of silent hit-rate regressions, and the visual correlation collapses hours of guessing into one glance.

**Blind spot.** Metrics are aggregates. They will tell you hit rate fell to 60% but never *which path* or *which cache-key element* caused it. They point you at the fire; the logs tell you what's burning.

### Standard access logs and real-time logs

**What it is.** Two log tiers with different tradeoffs. **Standard logs** are sampled and delivered to S3 with delay — rich fields, cheap, built for after-the-fact analysis and cost attribution. **Real-time logs** stream to Kinesis with near-zero latency and configurable sampling and fields — built for live incidents.

**How a staff engineer actually uses it.** You do not read logs line by line; you *aggregate* them. The killer query against standard logs is grouping by the parts of the request that form the cache key and counting distinct values — one path with ten thousand distinct query strings is a shattered cache staring back at you. During a live incident you switch to real-time logs because sampled standard logs may not have flushed yet, and you cannot debug a fire with a log that arrives an hour late. You choose the fields deliberately: cache result, edge location, the specific header/cookie/query components you suspect.

**One power move.** Configure real-time logs to emit the exact cache-key components (the headers, cookies, and query strings your cache policy includes) *before* you have an incident. When hit rate collapses, you group by those fields and the high-cardinality offender is the row with the explosive distinct count — root cause in one query instead of one afternoon.

**Blind spot.** Standard logs are *sampled and delayed* — never treat their absence as proof an event didn't happen, and never use them for real-time decisions. Real-time logs cost per line and can themselves be sampled, so a low sample rate can hide a rare-but-real pattern.

### The distribution config and the policy trio

**What it is.** The rules engine: ordered cache behaviors (path-pattern → origin + settings) and the modern **policy trio** — cache policy (defines the cache key + Min/Default/Max TTL), origin request policy (what's forwarded to origin without polluting the key), response headers policy (what's injected at egress). See [L07: cache, origin-request, and response-headers policies](./lessons/L07-policies-cache-origin-request-response-headers.md).

**How a staff engineer actually uses it.** You read the config the way you read source code during a bug hunt, because it *is* the program that routed the request. When the wire disagrees with your model, the config is lying to your memory, not to itself. You trace: which behavior's path pattern matched this URL (top-down, first match wins, `*` last)? Which cache policy did that behavior attach, and what exactly is in its key? The decisive insight the modern model gives you: "forwarded to origin" and "in the cache key" are *decoupled*, so a header can reach your origin's logic while staying out of the key — which is exactly how you keep hit rate high while still passing `Authorization` through.

**One power move.** When hit rate is low, read the cache policy's key definition out loud and ask of each element, "what is the cardinality of this?" A cookie or query string with per-user or per-request values is the tell. This is a 60-second read that beats an hour of log spelunking.

**Blind spot.** The config tells you the *intended* rules, not what a viewer actually experienced — an edge function attached to a trigger can rewrite the request *after* your mental model of routing runs. Config review must always be paired with a wire capture.

### Invalidations

**What it is.** A request to flush specific paths (or a wildcard like `/*`) from every edge cache so the next request refetches from origin — see [L06: TTLs, invalidation, and freshness](./lessons/L06-ttls-invalidation-and-freshness.md).

**How a staff engineer actually uses it.** Sparingly, and as an *escape hatch*, not a workflow. The staff instinct is to reach for content-addressed filenames (`main.a3f2b1.js`) so you almost never invalidate at all. When you do invalidate, you scope it as narrowly as the incident allows and you know it is *asynchronous* — it takes time to propagate across all POPs, so "I invalidated" is not "it's fixed" until you confirm a `Miss` on the next request.

**One power move.** During a bad-content incident, invalidate the specific stale path immediately to stop the bleeding, *then* root-cause why stale content shipped — mitigation and investigation in that order.

**Blind spot.** Invalidation does not tell you *why* content was stale, and leaning on it hides freshness bugs (a wrong `Cache-Control` at the origin) that will recur on the next deploy.

### Edge-function logging (CloudFront Functions & Lambda@Edge)

**What it is.** The observability surface for code you attached to a trigger. Lambda@Edge writes to CloudWatch Logs (in the region nearest the executing edge, which complicates finding them); CloudFront Functions have a test/compute-utilization surface and their own logging. See [L08: edge compute](./lessons/L08-edge-compute-functions-and-lambda-edge.md).

**How a staff engineer actually uses it.** The instant a bug appears *only after* a function was attached, you suspect the function. You confirm it *ran* (invocation metrics/logs) before you debug what it *did*, because "silently not triggering" and "triggering and misbehaving" are opposite diagnoses. For Lambda@Edge you remember logs land in the region of the edge that served the request, so you look near the *viewer's* geography, not `us-east-1` where you deployed.

**One power move.** Before attaching any edge function to production, prove it in isolation on the viewer-request trigger with logging on, then diff `X-Cache`/`Age` before and after attachment — the function's effect on cacheability is invisible until you measure it.

**Blind spot.** CloudFront Functions cannot make network calls or see the request body, so their logs cannot explain a decision that depended on data they never had access to — if the logic needs that, the tool is Lambda@Edge and you're debugging in the wrong place.

---

## Choosing under pressure

- **"Cache hit rate dropped."** CloudWatch first (find *when* it dropped and correlate with deploys) → then the cache policy config (read the key, hunt high-cardinality elements) → then logs grouped by cache-key components to name the exact offender. Metrics for the timeline, config for the hypothesis, logs for the proof.
- **"A specific user sees stale / wrong content."** `X-Cache` + `Age` on *their* request first (is it even cached, and how old?) → replay their exact request with `curl` (which header/cookie put them on a bad entry?) → invalidate the path only if you must stop the bleeding now.
- **"5xx errors spiking."** CloudWatch to see `5xxErrorRate` vs `OriginLatency` (is the edge failing or is the origin?) → `curl` the origin *directly* to isolate edge-vs-origin → check origin-request policy and edge functions on the origin triggers if the origin looks healthy on direct hit.
- **"The whole site is unreachable."** `dig` first — confirm DNS resolves to CloudFront at all before you touch anything CDN-shaped; a DNS or certificate problem masquerades as a CDN outage constantly. See [../dns/_index.md](../dns/_index.md).

---

## Setup that pays rent

The incident is not the time to add logging. Configure these *before* you need them, because every one of them is either impossible or too slow to add mid-incident:

- **Real-time logs emitting your cache-key components.** The single highest-leverage pre-instrumentation. When hit rate collapses, you want to group by the exact headers/cookies/query strings in your key and see the cardinality explosion immediately. You cannot retro-fit this onto traffic that already happened.
- **CloudWatch dashboard with the four vital signs pre-built** — `CacheHitRate`, `OriginLatency`, `5xxErrorRate`, `TotalErrorRate` — and additional metrics enabled where they carry cost. During an incident you want to *read* a dashboard, not build one.
- **A deploy/config-change timeline you can overlay on metrics.** Cache-policy edits are the top cause of silent hit-rate regressions; if you can't line up "hit rate fell" against "someone changed the policy," you're guessing.
- **Standard logs landing in S3 from day one.** They're cheap and they're your only record for cost attribution and week-scale analysis. You cannot generate last Tuesday's logs on demand.
- **Content-addressed asset filenames in the build pipeline.** This is *preventive* instrumentation: fingerprinted assets mean you almost never need invalidation, which means one entire class of freshness incident simply stops happening.
- **Alarms on `CacheHitRate` dropping and `5xxErrorRate` rising.** The point of instrumentation is to be told before the user tells you.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook that drives these instruments
- [Concepts ladder](./concepts.md) — the terminology and rung structure these tools serve
- [../caching/_index.md](../caching/_index.md) — the caching theory underneath the cache key and TTLs
- [../web-performance/_index.md](../web-performance/_index.md) — where CDN wins show up in real user latency
- [../incident-response/_index.md](../incident-response/_index.md) — mitigate-first discipline for the bad days
