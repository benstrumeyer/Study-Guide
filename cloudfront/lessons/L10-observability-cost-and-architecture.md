# L10 — Observability, Cost, and Whole-System Architecture
> **Architect's ownership**: instrument, diagnose, cost-optimize, and defend every design decision in a production CloudFront distribution.

**Tier:** Master  ·  **Lesson handle:** Produce an architecture diagram + runbook for a real distribution: annotated behaviors/origins/policies/edge functions, a cache-hit-rate dashboard walkthrough, a step-by-step diagnosis procedure for a sudden hit-rate drop, and a qualitative cost-driver analysis with the top three levers to pull.

---

## Intuition

Imagine you are the operations lead for a newspaper's website. The CDN is your delivery fleet. When everything is working, readers don't think about delivery at all — the page just appears. But the moment something goes wrong — a breaking story hits and origin servers melt, or someone deploys a bad cache-control header and every reader gets stale news — you need to know three things immediately:

1. **What is the fleet doing right now?** (metrics and real-time logs)
2. **Why is it misbehaving?** (diagnosis runbook)
3. **What is the fleet costing us, and which lever do I pull first?** (cost model)

A CDN engineer who can only configure a distribution is like a pilot who can only take off. Ownership means you can also land the plane in a crosswind — read the instruments, diagnose the wobble, and explain afterward why the fuel burn was higher than planned. That is what this rung is about.

---

## What's actually happening

### The two logging pipelines

CloudFront exposes two distinct logging systems, each designed for a different job.

**Standard logs (v2)** — sometimes called access logs — record every request after it has been processed. They are delivered in batches to a destination you choose: an S3 bucket, CloudWatch Logs, or Amazon Data Firehose. The delay between a request arriving at the edge and its log record landing in the destination is typically several minutes. Standard logs include dozens of fields covering the request, the response, the edge location that served it, the cache result, TLS details, and more. Enabling standard logging itself is free; you pay only for the destination (S3 storage, CloudWatch ingestion, etc.). Because they are complete — every request, every field — they are the right tool for forensic analysis, billing reconciliation, and long-term trend queries.

**Real-time logs** — deliver records to a Kinesis Data Stream within seconds of the request being served. You configure a sampling rate (1–100 percent of requests) and a subset of fields. CloudFront charges per million log lines delivered (check the current pricing page for the exact rate, as it can change); on top of that you pay for Kinesis shard-hours and PUT record fees. Real-time logs are the right tool for live dashboards, anomaly detection, and any use case where "several minutes ago" is too stale.

The decision rule is simple: use real-time logs when you need to react in seconds (traffic spike, A/B test, active incident); use standard logs for everything else. Running both simultaneously is common in production.

### CloudWatch metrics: default versus advanced

Every CloudFront distribution emits a baseline set of metrics to CloudWatch automatically, in the `us-east-1` region (CloudFront is a global service; all its CloudWatch data lands there regardless of where requests originate):

- **Requests** — total request count
- **BytesDownloaded** / **BytesUploaded**
- **TotalErrorRate** — percentage of all requests that returned 4xx or 5xx
- **4xxErrorRate** / **5xxErrorRate**

These are free and always on. They are useful but incomplete: they do not tell you whether those requests hit the cache or fell through to the origin.

**Advanced metrics** must be explicitly enabled per distribution in the CloudFront console (Monitoring → select distribution → Enable additional metrics). Once on, they add up to eight more metrics and CloudWatch charges a fixed monthly rate per metric per distribution (check current CloudWatch pricing; the charge is low but non-zero). The critical advanced metrics are:

| Metric | What it tells you |
|---|---|
| `CacheHitRate` | Percentage of cacheable requests served from the edge cache, not the origin. The single most important health metric for a CDN. |
| `OriginLatency` | Time from when CloudFront forwards a request to the origin until it receives the first byte back. Isolates whether slowness is at the edge or at the origin. |
| `401ErrorRate`, `403ErrorRate`, `404ErrorRate` | Per-status breakdown of client errors. A 403 spike often means a signed URL or OAC policy broke. |
| `502ErrorRate`, `503ErrorRate`, `504ErrorRate` | Per-status breakdown of origin errors. 504s mean the origin is timing out; 502s often mean the origin is crashing or misconfigured. |

Enable advanced metrics in production. The cost is small; the diagnostic value is large.

### The four lifecycle hooks (recap from L3 and L8)

Every request passes through four potential hook points, and at the Master level you must reason about where a problem originates:

```
Viewer Request → [CloudFront Functions / Lambda@Edge]
      ↓
   Edge Cache  ←── HIT returns here; MISS continues
      ↓
Origin Request → [Lambda@Edge only]
      ↓
    Origin
      ↓
Origin Response → [Lambda@Edge only]
      ↓
Viewer Response → [CloudFront Functions / Lambda@Edge]
```

A cache hit never touches the bottom half of this diagram. A cache miss traverses the whole chain. Your logs and metrics reflect this: `x-edge-result-type` in the log (or `X-Cache` in the response header) tells you which branch was taken.

### Reading x-edge-result-type in logs

Standard logs include a field called `x-edge-result-type`. Its values are the authoritative source of truth for cache behavior:

| Value | Meaning |
|---|---|
| `Hit` | Served from edge cache |
| `RefreshHit` | Object was in cache but stale; CloudFront revalidated with origin and it was still valid (304 from origin), served from cache |
| `Miss` | Not in cache; fetched from origin |
| `LimitExceeded` | Response body too large to cache |
| `CapacityExceeded` | Edge location temporarily full |
| `Error` | CloudFront returned an error response |
| `Redirect` | CloudFront redirected the request (e.g., HTTP→HTTPS) |

A distribution with a healthy hit rate shows `Hit` as the overwhelming majority. If you see `Miss` dominating, the diagnosis starts here.

### The cache key (recap from L5, now operationalized)

The cache key is the fingerprint CloudFront uses to look up a cached copy. Two requests with identical cache keys share the same cached response. Every element you add to the cache key — a cookie, a query string parameter, a header — creates a new dimension of variation. If you include a session token, every logged-in user gets their own cache slot: hit rate approaches zero, and the distribution becomes an expensive proxy.

At the Master level, you choose cache key elements deliberately:
- Include only what genuinely changes the response content.
- Forward additional data to the origin (via origin request policies) without including it in the cache key.
- Normalize query strings and headers before they reach the cache key to prevent spurious misses.

### Origin groups and failover

An origin group pairs a primary origin with one or more secondary (failover) origins and a list of HTTP status codes that trigger failover (e.g., 500, 502, 503, 504). When the primary returns one of those codes, CloudFront retries the request against the secondary automatically — within the same viewer request, with no DNS change required.

Origin failover is **request-scoped**: it reacts to a failed individual request, not to a regional health signal. This makes it complementary to, not a replacement for, Route 53 health-check-based DNS failover. The recommended pattern is to use both: Route 53 handles the regional verdict (all traffic shifts away from a failed region), and the origin group catches in-flight requests during the transition window.

**When to use an origin group vs. multiple behaviors:**
- Origin group = same content, redundant sources (primary + hot spare).
- Multiple behaviors = different content types or different origins by path (e.g., `/api/*` → ALB, `/static/*` → S3).

The shape of an origin group, expressed the way `DistributionConfig` carries it:

```json
{
  "OriginGroups": {
    "Quantity": 1,
    "Items": [{
      "Id": "primary-with-failover",
      "FailoverCriteria": {
        "StatusCodes": { "Quantity": 4, "Items": [500, 502, 503, 504] }
      },
      "Members": {
        "Quantity": 2,
        "Items": [{ "OriginId": "alb-primary" }, { "OriginId": "alb-secondary" }]
      }
    }]
  }
}
```

### Cost model: the five dials

CloudFront charges break into five categories. Check the official pricing page for exact current rates; the relative magnitudes below are the stable insight.

1. **Data transfer out to the internet (egress).** The dominant cost for most distributions. Priced per GB, varying significantly by destination region — South America and Australia cost materially more per GB than US East. This is the first dial to pull.

2. **HTTP requests.** Priced per ten-thousand requests, separately for HTTP and HTTPS (HTTPS costs slightly more). For API-heavy workloads or HLS video with short segments, request costs can rival egress costs. The lever here is aggressive caching: every cache hit eliminates the origin request charge and reduces the marginal cost.

3. **Invalidation paths.** A monthly allowance of 1,000 paths is included free; above that, there is a per-path charge (check current docs). A wildcard like `/*` counts as one path. The lever: use versioned/fingerprinted filenames so invalidation is rarely needed.

4. **Edge function invocations.** CloudFront Functions are priced per invocation (very cheap per call, but every request at a Viewer trigger is an invocation). Lambda@Edge is priced per invocation and per GB-second of execution. If a function runs on every request, volume dominates cost. The lever: attach functions only to behaviors that need them, not the default behavior if most traffic doesn't require the logic.

5. **Real-time log lines.** Per million lines delivered. At high traffic volumes this adds up. The lever: use sampling (e.g., 10% for steady-state dashboards) rather than 100% sampling except during incidents.

**Origin Shield** (an optional additional caching layer) has its own per-request charge for cache misses that pass through it, but it reduces origin egress and request costs, often net-positive for geographically distributed traffic.

---

## The workflow (copy this)

### Phase 1 — Instrument the distribution

**Step 1: Enable advanced CloudWatch metrics.**
In the CloudFront console, go to Monitoring, select your distribution, and enable additional metrics. Add a CloudWatch alarm on `CacheHitRate` with threshold below your baseline (establish the baseline first — a healthy static-asset CDN might sit at 85–95%; a mixed API/static CDN might sit at 50–70% depending on design).

**Step 2: Configure standard logging (v2).**
In the distribution's General settings, enable standard logging. Choose a destination — an S3 bucket with a prefix like `cloudfront-logs/` is the most common choice for long-term retention and Athena queries. Enable all fields, or at minimum ensure `x-edge-result-type`, `cs-uri-stem`, `x-host-header`, `time-taken`, `sc-status`, and `cs(User-Agent)` are included.

**Step 3: Configure real-time logging for the default behavior.**
Create a Kinesis Data Stream (start with 1–2 shards). Create a real-time log configuration with a 5–10% sampling rate and attach it to the default cache behavior. Fields to include at minimum: `timestamp`, `c-ip`, `cs-uri-stem`, `sc-status`, `x-edge-result-type`, `cs(Referer)`, `time-taken`, `x-edge-location`.

**Step 4: Build a CloudWatch dashboard.**
In the CloudWatch console, create a dashboard with the following widgets:
- Line graph: `CacheHitRate` (advanced metric, 1-minute period)
- Line graph: `TotalErrorRate` with stacked `5xxErrorRate`
- Line graph: `OriginLatency` (p50 and p99)
- Number: `Requests` (sum, 5-minute window)
- Number: `BytesDownloaded` (sum, 5-minute window)

This is your at-a-glance health panel. Annotate the dashboard with your baseline ranges so on-call engineers know what "normal" looks like.

**Step 5: Create Athena tables over standard logs.**
In Athena, create an external table pointing to your S3 log bucket. The partition scheme should include year/month/day/hour. This enables ad-hoc forensic queries without loading data into a database. AWS provides a CloudFormation template and sample DDL — see the current documentation for the exact column list, as it changes with the v2 log format.

```sql
CREATE EXTERNAL TABLE cloudfront_logs (
  date STRING,
  time STRING,
  x_edge_location STRING,
  sc_bytes BIGINT,
  c_ip STRING,
  cs_uri_stem STRING,
  sc_status INT,
  x_edge_result_type STRING,
  time_taken FLOAT
)
PARTITIONED BY (year STRING, month STRING, day STRING, hour STRING)
ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t'
LOCATION 's3://my-cf-logs-bucket/cloudfront-logs/';
```

### Phase 2 — Diagnose a sudden hit-rate drop

This is the core runbook. Drill it until it is automatic.

**Step 1: Confirm the drop is real and scope it.**
Look at `CacheHitRate` in CloudWatch. Is it dropping for all behaviors or one? Check the breakdown: if the `Requests` metric is also spiking, a new traffic pattern may be the cause. If requests are flat and hit rate dropped, the caching configuration changed or the origin started sending different cache-control headers.

**Step 2: Check `x-edge-result-type` distribution in logs.**
Run an Athena query over the last 30 minutes of standard logs:

```sql
SELECT x_edge_result_type, COUNT(*) AS cnt
FROM cloudfront_logs
WHERE date = '2026-06-13'
  AND hour >= '14'
GROUP BY x_edge_result_type
ORDER BY cnt DESC;
```

If `Miss` has jumped sharply, the cache is being bypassed. If `Error` has jumped, the origin is failing (cross-reference with `5xxErrorRate`).

**Step 3: Find the URIs with the worst miss rates.**
```sql
SELECT cs_uri_stem,
       SUM(CASE WHEN x_edge_result_type = 'Miss' THEN 1 ELSE 0 END) AS misses,
       COUNT(*) AS total,
       ROUND(100.0 * SUM(CASE WHEN x_edge_result_type = 'Hit' THEN 1 ELSE 0 END) / COUNT(*), 1) AS hit_pct
FROM cloudfront_logs
WHERE date = '2026-06-13'
GROUP BY cs_uri_stem
HAVING COUNT(*) > 100
ORDER BY misses DESC
LIMIT 20;
```

This surfaces which paths are the worst offenders. Often a single API endpoint or a new route was added without caching configuration.

**Step 4: Inspect the cache key for the misbehaving behavior.**
In the CloudFront console, find the cache behavior that matches the path. Check:
- Which cache policy is attached? Does it include volatile cookies or query strings?
- Which origin request policy? (Forwarding ≠ caching, but confirm the cache policy is not accidentally forwarding everything)
- Did a recent deploy change the origin's `Cache-Control` headers? (Check `OriginLatency` — if it rose alongside the hit rate drop, the origin is being hit more often, consistent with more misses)

**Step 5: Check the origin's `Cache-Control` headers directly.**
Use curl to hit the origin URL directly (bypassing CloudFront) and inspect the response headers:

```bash
curl -I https://origin.example.com/path/to/asset
```

Look for `Cache-Control: no-cache`, `no-store`, `private`, or a `max-age=0`. Any of these will cause CloudFront to treat the response as uncacheable regardless of the distribution's TTL settings — *unless* the distribution's minimum TTL is set above zero, which overrides a `no-cache` directive. (See L6 for the precedence rules.) If the origin recently started sending `no-store`, CloudFront cannot override it, and you need to fix the origin.

**Step 6: Check for a cache key explosion.**
If the path looks correct and headers look fine, the problem may be a new query string parameter or cookie that is now included in the cache key. Query the logs for the number of distinct cache keys for a sample URI:

```sql
SELECT COUNT(DISTINCT cs_uri_query) AS distinct_query_strings
FROM cloudfront_logs
WHERE date = '2026-06-13'
  AND cs_uri_stem = '/api/feed'
LIMIT 1;
```

If this number is large (thousands of distinct query strings for a single path), the cache key is fragmented. The fix is to update the cache policy to exclude the volatile parameters, or normalize them in a CloudFront Function at the Viewer Request trigger.

**Step 7: Correlate with recent deployments.**
Check your deployment log. A cache-control header regression, a new Lambda@Edge function, a behavior reorder, or a new query string added to an API call are the four most common root causes of a sudden hit-rate drop.

**Step 8: Validate the fix.**
After making the change, watch `CacheHitRate` in CloudWatch on a 1-minute period. It should recover within a few minutes as new requests start hitting the warmed cache. If the fix involved a cache policy change, note that existing cached objects are not immediately evicted — the old behavior persists until those objects' TTLs expire or you issue an invalidation.

### Phase 3 — Produce the architecture artifact

See "Produce the artifact" section below.

---

## Produce the artifact

### 3a — Distribution architecture diagram (annotate this template)

```
┌─────────────────────────────────────────────────────────────┐
│                     DISTRIBUTION                            │
│                                                             │
│  Behaviors (ordered, first match wins):                     │
│                                                             │
│  1. /api/*                                                  │
│     Cache Policy:    CachingDisabled (or custom, TTL=0)     │
│     Origin Req:      AllViewerAndQueryStrings               │
│     Response Hdr:    CORS-With-Preflight                    │
│     Edge Compute:    Lambda@Edge (Origin Request) ← auth    │
│     Origin:          ALB (primary) → failover: ALB-2        │
│                                                             │
│  2. /static/*                                               │
│     Cache Policy:    CachingOptimized (TTL 86400s)          │
│     Origin Req:      CORS-S3Origin                          │
│     Response Hdr:    SecurityHeadersPolicy                  │
│     Edge Compute:    CF Function (Viewer Request) ← rewrite │
│     Origin:          S3 + OAC                               │
│                                                             │
│  3. /media/*                                                │
│     Cache Policy:    Custom (TTL 3600s, vary on Accept)     │
│     Origin Req:      AllViewer                              │
│     Response Hdr:    SecurityHeadersPolicy                  │
│     Edge Compute:    None                                   │
│     Origin Group:    S3-primary → S3-replica (failover)     │
│                                                             │
│  4. /* (default)                                            │
│     Cache Policy:    CachingOptimized                       │
│     Origin Req:      UserAgentAndReferer                    │
│     Response Hdr:    SecurityHeadersPolicy                  │
│     Edge Compute:    CF Function (Viewer Request) ← SPA 404 │
│     Origin:          S3 + OAC                               │
│                                                             │
│  Certificate:   ACM (us-east-1), custom domain              │
│  Price Class:   PriceClass_100 (US, Canada, Europe) or All  │
│  Origin Shield: Enabled on high-traffic origins             │
│  WAF:           WebACL attached (rate limiting, geo-block)  │
└─────────────────────────────────────────────────────────────┘
```

For each behavior, document the *why* — not just the configuration value, but the reasoning that chose it. Example annotation for behavior 1:

> `/api/*` uses CachingDisabled because API responses are user-specific and change per request. However we still route through CloudFront (not directly to ALB) because: (a) we get TLS termination and the ACM certificate, (b) WAF protection, (c) origin failover between two ALBs, and (d) a Lambda@Edge function at Origin Request validates JWTs before the request reaches the origin — a clean zero-latency auth gate.

### 3b — Cache-hit-rate dashboard: annotated screenshot template

Build this in CloudWatch Dashboards. Annotate each widget with interpretation notes:

```
┌─────────────────────────────────────────────┐
│  CacheHitRate (1m)           baseline: 82%  │
│                                             │
│  ████████████████░░░░░░      ← deploy event │
│  ^ 85%            ^ 61%       at 14:32      │
│                                             │
│  ANNOTATION: Hit rate dropped 24pp at 14:32 │
│  coincident with v2.4.1 deploy. Root cause: │
│  new UTM query params included in cache key.│
│  Fix: cache policy updated to exclude utm_* │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│  OriginLatency p50 / p99 (5m)               │
│                                             │
│  p50: ─────────────────────── ~180ms        │
│  p99: ════════════════════════ ~820ms        │
│                                             │
│  ANNOTATION: p99 spike above 2s = alarm.   │
│  Correlate with 5xxErrorRate for origin    │
│  overload vs. network latency diagnosis.   │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│  5xxErrorRate (1m)                          │
│                                             │
│  ─────────────┬──────────────── 0.04%      │
│               │                             │
│  ANNOTATION: Spike here while CacheHitRate │
│  is stable = origin problem. Spike while   │
│  CacheHitRate also drops = cache miss →    │
│  overloaded origin cascade.                │
└─────────────────────────────────────────────┘
```

**Dashboard interpretation guide:**

- `CacheHitRate` drops + `OriginLatency` rises + `5xxErrorRate` rises: classic cache-miss cascade. Origin is being hit directly and struggling. Fix: restore hit rate (find the cache key regression) and consider throttling with WAF while diagnosing.
- `CacheHitRate` stable + `OriginLatency` stable + `5xxErrorRate` spikes: errors are coming from the cache (CloudFront returning cached error responses). Check `ErrorCachingMinTTL` — if it is set too high, a brief origin blip can result in cached 5xx responses being served for minutes.
- `CacheHitRate` drops + `OriginLatency` stable + `5xxErrorRate` stable: pure cache configuration regression. Origin is healthy but the cache is being bypassed. Start the runbook at Step 4.
- `CacheHitRate` drops + `Requests` spikes: new traffic burst with a cold cache. Normal after a deploy or a traffic event; should self-resolve as the cache warms. If it doesn't recover within 10–15 minutes, the content may be uncacheable.

```mermaid
flowchart TD
    A["CacheHitRate drops"] --> B{"OriginLatency rising?"}
    B -- Yes --> C{"5xxErrorRate rising?"}
    C -- Yes --> D["Cache-miss cascade: restore hit rate, consider WAF throttle"]
    C -- No --> E["Origin fetch slower but healthy: check origin performance"]
    B -- No --> F{"5xxErrorRate spiking?"}
    F -- Yes --> G["Cached error responses: check ErrorCachingMinTTL"]
    F -- No --> H{"Requests also spiking?"}
    H -- Yes --> I["Cold cache from new traffic burst: should self-warm"]
    H -- No --> J["Pure cache configuration regression: start runbook Step 4"]
```
*The interpretation guide above as a decision path: which metric combination points to which root cause.*

### 3c — Cost-driver analysis: the top three levers

**Before pulling any lever, establish a cost baseline.** In the AWS Cost Explorer, filter by service = CloudFront and break down by usage type. You will see line items like `DataTransfer-Out-Bytes` per region, `Requests-Tier1`, `Requests-Tier2`, and `Lambda-Edge-Request`. Identify which line item dominates — this tells you which lever matters.

**Lever 1: Cache hit rate (the highest-leverage single dial)**

Every percentage point of hit rate you recover eliminates that fraction of origin requests and their associated data transfer. If your distribution serves 10 TB/day and your hit rate is 60%, 4 TB is being fetched from the origin. Raising hit rate to 80% cuts origin fetch to 2 TB — halving the origin data transfer cost and reducing origin request counts by a third. The compounding effect: better hit rate also reduces origin compute cost (EC2, Lambda, RDS reads), which is not even on your CloudFront bill.

The levers within hit rate:
- Tighten the cache key (remove volatile parameters the origin ignores)
- Set appropriate TTLs (content that doesn't change should have TTLs measured in days or weeks)
- Use versioned filenames for static assets (infinite TTL, zero invalidation)
- Enable Origin Shield for globally distributed audiences

**Lever 2: Price class and regional traffic routing**

CloudFront's price class lets you restrict which edge locations serve your distribution. `PriceClass_100` covers US, Canada, and Europe — the cheapest regions. `PriceClass_200` adds Asia Pacific and Middle East. `PriceClass_All` includes South America and Australia, which have the highest per-GB rates.

If your analytics show that South America contributes 3% of your traffic but 15% of your egress cost (because those requests are large), restricting to `PriceClass_100` routes those users to the nearest included edge instead (likely US East or Europe), slightly increasing their latency but potentially cutting your bill. For media streaming with large payloads this can be significant. Check the current pricing page for the exact regional rate differentials — they shift occasionally.

**Lever 3: Right-size edge compute**

Lambda@Edge is priced per invocation and per GB-second of execution. If you have a Lambda@Edge function attached to the Viewer Request trigger of a high-traffic behavior, it runs on every single request — including cache hits. This is expensive. Strategies to reduce edge compute cost:

- Move logic that doesn't need origin data to CloudFront Functions (much cheaper per invocation, check current pricing for the differential).
- Move Viewer Request functions to Origin Request if the logic only needs to run on cache misses.
- Scope functions to specific behaviors rather than the default catch-all behavior.
- Eliminate functions that duplicate logic already handled by managed policies (e.g., a function that manually adds CORS headers when the CORS managed response policy would suffice).

---

## Pitfalls

**Pitfall 1: Forgetting that CloudWatch CloudFront metrics land in `us-east-1`.**

CloudFront is a global service, and all CloudWatch metrics for it are published to the `us-east-1` region. If you open the CloudWatch console in `ap-southeast-1` and search for your distribution's metrics, you will find nothing. Always switch to `us-east-1` when looking at CloudFront metrics. This catches engineers out constantly.

*Fix:* Set a bookmark for CloudWatch in `us-east-1` specifically for CloudFront work. In CloudFormation or Terraform, specify `us-east-1` as the provider region for any CloudWatch alarms targeting CloudFront metrics.

**Pitfall 2: Treating `CacheHitRate` as a global number.**

The `CacheHitRate` metric is an aggregate across all behaviors. A 70% aggregate hit rate could mean `/static/*` is at 97% and `/api/*` is at 0% — which is correct for the design — or it could mean `/static/*` inexplicably dropped to 40%. The aggregate tells you *something changed*; the per-URI Athena query tells you *what*.

*Fix:* Always drill into logs when the aggregate metric moves. Never act on the aggregate alone.

**Pitfall 3: Setting `ErrorCachingMinTTL` too high.**

CloudFront caches error responses for a configurable minimum TTL. If your origin returns a 503 during a brief overload event and your `ErrorCachingMinTTL` is 300 seconds (the default), CloudFront will serve that cached 503 to every user for the next five minutes — even after the origin has recovered. This turns a 30-second origin blip into a 5-minute outage.

*Fix:* For dynamic content, set `ErrorCachingMinTTL` to 0 or a small value (5–10 seconds) on the relevant behaviors. For static assets where a brief error cache is acceptable, leave the default.

**Pitfall 4: Invalidating `/*` on every deploy.**

Some teams add `/*` to their CI/CD pipeline as a "just in case" cache flush after every deployment. This works but has two costs: the invalidation itself (counts against the free monthly allowance, then billed per path — check current pricing), and the cache cold start that follows, during which every request is a miss and origin load spikes.

*Fix:* Use versioned filenames (content-hashed assets) for static content — no invalidation needed ever, because old URLs and new URLs coexist safely. Reserve invalidation for true emergencies: a security-sensitive file that must be pulled, or a content error that reached production.

**Pitfall 5: Running Lambda@Edge at the Viewer Request trigger for high-traffic behaviors.**

Lambda@Edge at Viewer Request runs on every viewer request, including cache hits. On a distribution serving millions of requests per minute, this adds up to enormous invocation counts. Lambda@Edge is billed at a higher rate than CloudFront Functions, so this is often a significant and avoidable cost.

*Fix:* Audit which trigger each Lambda@Edge function is attached to. If the function only needs to run when the cache misses (e.g., it fetches data from a service to construct the origin request), move it to Origin Request. If it's doing simple header manipulation that doesn't require the Node.js runtime, rewrite it as a CloudFront Function.

**Pitfall 6: Reading `X-Cache: Hit from cloudfront` and assuming a high hit rate.**

A single curl request showing `X-Cache: Hit` means that one request hit the cache at that edge location. It says nothing about the distribution-wide hit rate. The edge location may have warmed the cache for that path, but hundreds of other paths may be missing constantly.

*Fix:* Use `CacheHitRate` in CloudWatch and the Athena query breakdown for the authoritative hit rate picture. Use `X-Cache` headers only for debugging individual requests.

**Pitfall 7: Neglecting to set up Origin Shield for global distributions.**

Without Origin Shield, each of CloudFront's edge locations can independently miss the cache and forward a request to the origin. For a distribution with 20+ active edge locations and a long-tail URL space, the origin can see many more requests than the aggregate miss rate suggests — because the same URL might miss at edge location A and edge location B independently before either has cached it.

*Fix:* Enable Origin Shield in the region closest to your origin. Origin Shield adds a centralized caching tier between edge locations and the origin, collapsing redundant misses into a single origin fetch. Check current pricing — Origin Shield has a per-request charge for misses that pass through it, but for most global workloads this is net-positive.

---

## Terms used

**Standard logs (v2):** CloudFront's access log system that records every request in batches delivered to S3, CloudWatch Logs, or Firehose. Free to enable; destinations have their own costs.

**Real-time logs:** CloudFront's streaming log system that delivers sampled request records to Kinesis within seconds. Billed per million log lines plus destination costs.

**Advanced metrics:** The optional set of additional CloudWatch metrics (CacheHitRate, OriginLatency, per-status error rates) that must be explicitly enabled per distribution. Small fixed monthly cost.

**`x-edge-result-type`:** Log field and the authoritative record of how CloudFront resolved a request: Hit, Miss, RefreshHit, Error, etc.

**CacheHitRate:** The CloudWatch metric (and the conceptual measure) of what percentage of cacheable requests were served from the edge cache rather than the origin. The primary health indicator for a CDN.

**OriginLatency:** CloudWatch advanced metric measuring the time from CloudFront forwarding a request to the origin until receiving the first byte back. Isolates whether latency is origin-side or edge-side.

**Origin group:** A CloudFront construct pairing a primary origin with one or more failover origins and a set of HTTP status codes that trigger the switch. Request-scoped failover, not DNS failover.

**ErrorCachingMinTTL:** Per-behavior setting controlling how long CloudFront caches error responses (4xx/5xx) from the origin. Default 300 seconds.

**Price class:** A distribution-level setting that restricts which CloudFront edge location regions serve the distribution, allowing a cost/latency tradeoff by excluding the most expensive regions.

**Origin Shield:** An optional additional caching layer between CloudFront edge locations and the origin, reducing redundant cache misses from different edge locations hitting the origin independently.

**Cache key explosion:** The condition where too many elements in the cache key create so many distinct cache slots for a single URL that the cache hit rate approaches zero. The central antipattern in cache key design.

**`RefreshHit`:** A cache result type where the object was in the cache but stale; CloudFront revalidated with the origin (which returned 304 Not Modified), and served the cached copy. Counts as a hit for cost purposes but required an origin round-trip.

**Athena table over logs:** An AWS Glue/Athena external table pointed at the S3 bucket containing standard CloudFront logs, enabling SQL queries over raw log data without loading it into a database.

---

## Going deeper

You have completed the full CloudFront curriculum. The synthesis move from here is to apply this system in a real incident. Pick a production distribution (or a staging environment you can deliberately break) and run the full cycle: enable advanced metrics, configure both logging pipelines, create the CloudWatch dashboard, intentionally break the cache (add a volatile cookie to the cache policy), diagnose the drop using the runbook, and restore it. Document the timeline and root-cause explanation as you would write an incident post-mortem.

From here, the adjacent subjects that deepen this competency are:

- **AWS WAF + CloudFront integration** — rate limiting, geographic restrictions, managed rule groups, and how WAF decisions interact with caching (a WAF block does not cache).
- **CloudFront continuous deployment (traffic splitting)** — CloudFront's native mechanism for canary deployments: split a percentage of traffic to a staging distribution configuration without DNS changes.
- **AWS Shield Advanced** — DDoS protection layered on CloudFront, with its own cost model and integrated CloudWatch metrics for attack detection.
- **Savings Plans and CloudFront Security Savings Bundle** — commitment-based pricing for distributions with predictable traffic, often yielding meaningful discounts over pay-as-you-go.

The bridge to infrastructure-as-code: once you can reason about a distribution's architecture and defend every configuration choice, the next skill is encoding that reasoning in CloudFormation or Terraform so the distribution is reproducible, reviewable, and changeable via pull request rather than console clicks. Everything you learned in this curriculum maps directly to CloudFormation resource properties — the concepts transfer; only the syntax changes.
