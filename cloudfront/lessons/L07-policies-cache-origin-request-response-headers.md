# Cache, Origin Request, and Response Headers Policies
> **The policy trio**: Decouple what goes in the cache key from what the origin receives — the move that lets you pass request-specific data to origins without destroying hit rate.

**Tier:** Advanced  ·  **Lesson handle:** Migrate a distribution off the legacy forwarded-values model to attach a custom cache policy, an origin request policy that forwards an Authorization header without keying on it, and a response headers policy that adds security headers — verifying headers reach the origin while hit rate stays high.

---

## Intuition

Imagine a busy hotel concierge who takes messages for every guest and relays them to different departments. In the old system, the concierge kept a copy of every note — including your room number, your loyalty card tier, your dietary preferences, and whatever random question you happened to ask — and filed those copies under a combined label. Two guests staying in different rooms but asking identical questions about the pool hours got separate files, because the filing label included the room number. The cabinet filled up fast, and identical answers got duplicated hundreds of times.

The new system separates two concerns that were always logically distinct:

1. **What do we file under?** (the cache key) — only the pool question itself, stripped of room number and loyalty tier, so two guests asking the same question share one cached answer.
2. **What do we actually tell the kitchen / spa / pool desk?** (the origin request) — we still relay the room number and loyalty tier to the relevant department so they can give a personalised answer, but that information never pollutes the filing system.
3. **What do we stamp on the reply envelope before handing it back?** (response headers) — the hotel's legal-compliance team adds a required notice to every outgoing envelope regardless of what the department wrote inside.

That is the three-policy architecture in one paragraph. The cache policy governs the filing label. The origin request policy governs what the backend hears. The response headers policy governs what the viewer receives in addition to (or instead of) what the backend sent.

Before this architecture existed, CloudFront used a single catch-all called **forwarded values** (also called **legacy cache settings**) which conflated all three concerns. Anything you forwarded to the origin was automatically part of the cache key. You could not send the `Authorization` header to your backend without fragmenting your cache along every distinct token — which typically meant a cache-hit rate near zero for authenticated endpoints. The policy model ends that trade-off.

---

## What's actually happening

### The legacy model and its flaw

In the legacy model, a cache behavior carried `ForwardedValues` inline: a list of headers, cookies, and query strings to forward. Every item on that list was also implicitly an axis of the cache key. The API made this impossible to separate: forwarding `Authorization` meant keying on `Authorization`, and keying on a per-user token means a unique cached object per user per URL — effectively no caching at all.

### The three-policy model

CloudFront replaced the inline settings with three independent, reusable, named objects that you attach to a cache behavior:

#### 1. Cache Policy

The cache policy defines two things:

- **The cache key dimensions** — which headers, cookies, and query strings CloudFront uses to distinguish cached objects from one another. Everything on this list is automatically forwarded to the origin (CloudFront must forward it because the origin may need it to produce the correct variant). Keep this list as short as the origin actually needs for content differentiation.
- **TTL bounds** — the minimum TTL, default TTL, and maximum TTL that CloudFront applies when reconciling with the origin's `Cache-Control` header (covered in depth in rung 6). The cache policy TTL is the envelope; the origin's header is the intent.

A cache policy does not let you forward extra information to the origin without also keying on it. If you need to send something without polluting the key, that is the origin request policy's job.

Key structure fields in the policy:

- `HeadersConfig` — `none`, `whitelist` (specific headers), or (rarely) all headers
- `CookiesConfig` — `none`, `whitelist`, or `all`
- `QueryStringsConfig` — `none`, `whitelist`, or `all`
- TTL settings: `MinTTL`, `DefaultTTL`, `MaxTTL`

#### 2. Origin Request Policy

The origin request policy declares additional headers, cookies, and query strings to include in the request CloudFront sends to the origin, **beyond what is already in the cache key**. Items listed here are forwarded to the origin but are NOT part of the cache key — that is the point. This is where you put:

- `Authorization` — pass the token to your API without fragmenting the cache
- `User-Agent` — let the origin log or personalise, without varying cached content per browser
- Device-type headers (`CloudFront-Is-Mobile-Viewer`, etc.)
- Any header your origin needs operationally but that does not change the cacheable response

**Important nuance about Authorization specifically:** Due to its sensitivity, `Authorization` cannot be explicitly listed by name in the `HeadersConfig.Headers` list of a custom origin request policy. The routes to forward it are:

- Use the managed `AllViewer` or `AllViewerExceptHostHeader` origin request policy, which forward all viewer headers (including `Authorization`) without adding them to the cache key — provided you are using a separate cache policy that does NOT include `Authorization` in its key dimensions.
- Include `Authorization` in the cache policy's header list instead, which causes CloudFront to both forward it AND key on it. This is appropriate only when every distinct token should get its own cached response (essentially disabling caching for that resource).
- For endpoints that must receive `Authorization` but must not be cached at all, attach `CachingDisabled` as the cache policy — then you can use `AllViewerExceptHostHeader` as the origin request policy freely.

The decoupling only works cleanly for headers that are safe to key on OR safe to forward blindly. `Authorization` sits in an awkward middle: you almost certainly want to forward it (your origin needs to authenticate the request) but not key on it (the response is not truly per-user cacheable — or caching is simply disabled). Know your use case before choosing.

```mermaid
flowchart TD
    R["Viewer request, path /dashboard, header Authorization Bearer xyz"] --> CP["Cache Policy: key dimensions = path only"]
    R --> ORP["Origin Request Policy: forward Authorization header"]
    CP --> Key["Cache key = /dashboard"]
    ORP --> Fwd["Origin receives Authorization header"]
    Key --> Origin["Origin request assembled"]
    Fwd --> Origin
    Origin --> S["Response cached under /dashboard; Authorization never enters the lookup"]
```
*The same header takes two different paths: the cache policy decides what identifies a cached copy, the origin request policy decides what the backend hears, and only one of those affects hit rate.*

#### 3. Response Headers Policy

The response headers policy operates at the other end of the round trip. After CloudFront receives a response from the origin (or serves from cache), it applies this policy to the response before returning it to the viewer. You can:

- **Add or override** specific headers — inject security headers regardless of what the origin sends
- **Remove** headers the origin sent that you do not want viewers to see
- Configure **CORS headers** (`Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, etc.)
- Add **custom headers** with arbitrary name/value pairs

The response headers policy supports six security header categories: `StrictTransportSecurity` (HSTS), `ContentSecurityPolicy`, `ContentTypeOptions` (`X-Content-Type-Options: nosniff`), `FrameOptions` (`X-Frame-Options`), `ReferrerPolicy`, and `XSSProtection` (`X-XSS-Protection`). These are configured in dedicated sub-objects inside the policy, not as raw strings, so CloudFront validates the values.

Crucially, the response headers policy does not affect the cache key or what reaches the origin. It is purely an edge transformation on outbound responses.

### AWS managed policies

AWS ships a set of managed policies for all three types. You cannot edit managed policies, but you can use them as-is or copy them as a starting point.

**Managed cache policies (selection):**

| Policy name | Intent |
|---|---|
| `CachingOptimized` | Maximise hit rate — no headers/cookies in key, only `Accept-Encoding` normalised. Ideal for S3 static assets. |
| `CachingDisabled` | Min TTL = Max TTL = 0. Use for API endpoints or anything that must always reach the origin. |
| `CachingOptimizedForUncompressedObjects` | Like `CachingOptimized` but without Gzip/Brotli normalisation. |
| `UseOriginCacheControlHeaders` | Defers entirely to the origin's `Cache-Control`. |
| `UseOriginCacheControlHeaders-QueryStrings` | Same but also normalises common query strings. |

Check the current docs for the full list, as AWS adds new managed cache policies periodically.

**Managed origin request policies (selection):**

| Policy name | What it forwards |
|---|---|
| `AllViewer` | All viewer headers, cookies, and query strings |
| `AllViewerExceptHostHeader` | Everything from `AllViewer` except `Host` (safe for most ALB/API origins) |
| `CORS-S3Origin` | `Origin`, `Access-Control-Request-Method`, `Access-Control-Request-Headers` — the minimum needed for S3 CORS |
| `CORS-CustomOrigin` | Same plus additional CORS preflight headers for non-S3 origins |
| `UserAgentRefererHeaders` | `User-Agent` and `Referer` only |
| `ElementalMediaTailor` | Specialised for AWS MediaTailor |

**Managed response headers policies (selection):**

| Policy name | Content |
|---|---|
| `SecurityHeadersPolicy` | Standard security headers: HSTS, `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `X-XSS-Protection`, `Referrer-Policy` |
| `SimpleCORS` | `Access-Control-Allow-Origin: *` — simple cross-origin, no credentials |
| `CORS-and-SecurityHeadersPolicy` | Combination of both above |
| `CORS-with-preflight` | Adds preflight headers (`Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, `Access-Control-Max-Age`) |
| `CORS-with-preflight-and-SecurityHeadersPolicy` | Full CORS + security headers |

Check the current docs for exact header values and any new additions.

---

## The workflow (copy this)

This workflow migrates an existing distribution from legacy forwarded-values to the three-policy model, then verifies that the origin still receives the `Authorization` header while the cache-hit rate does not collapse.

**Prerequisites:** An existing CloudFront distribution with a cache behavior using "Use legacy cache settings". An origin (S3, ALB, or API Gateway) that reads `Authorization` from incoming requests.

---

**Step 1 — Baseline your current hit rate**

Open the CloudFront console. Navigate to **Monitoring** for your distribution and note the current **Cache hit rate** percentage. Alternatively, send a burst of identical requests and read the `X-Cache` header in responses — `Hit from cloudfront` means cached, `Miss from cloudfront` or `RefreshHit` means it reached the origin. Record the hit rate; you will compare it after migration.

---

**Step 2 — Create a custom cache policy**

In the CloudFront console, go to **Policies** → **Cache** → **Create cache policy**.

Give it a descriptive name: `MyApp-StaticAssets` or `MyApp-API-NoCache`.

For a cacheable endpoint (for example, a product listing that does not vary per user):

- **Minimum TTL:** `0`
- **Maximum TTL:** `31536000`
- **Default TTL:** `86400`
- **Headers:** `None` (or whitelist `Accept-Language` if you serve localised content)
- **Cookies:** `None`
- **Query strings:** Whitelist only the specific strings that change the response (e.g., `?category=`, `?page=`)

For a truly dynamic endpoint that must never cache:

- Use the managed `CachingDisabled` policy directly — do not create a custom one.

Click **Create**.

---

**Step 3 — Create a custom origin request policy (forwarding Authorization)**

Go to **Policies** → **Origin request** → **Create origin request policy**.

Name it `MyApp-ForwardAuth`.

- **Headers:** Choose **All viewer headers** (this is the equivalent of `AllViewer` and will include `Authorization` from the viewer request).

  Alternatively, if you want a narrower policy: choose **Include the following headers** and add your custom headers — but remember you cannot add `Authorization` by name here. To explicitly forward only `Authorization` without using a broad "all headers" approach, you must either use `AllViewerExceptHostHeader` or include it in the cache key (cache policy). For this walkthrough, choose **All viewer headers except Host**.

- **Cookies:** `None` (unless your origin needs them)
- **Query strings:** `None` (the cache policy already handles query string forwarding for cached items)

Click **Create**.

---

**Step 4 — Create a response headers policy**

Go to **Policies** → **Response headers** → **Create response headers policy**.

Name it `MyApp-SecurityHeaders`.

Under **Security headers**, enable:

- **Strict Transport Security** — enable, set `Max age` to `31536000` (one year), enable **Include subdomains**, set **Preload** per your deployment readiness. Check current docs for preload requirements.
- **Content Type Options** — enable (`nosniff`)
- **Frame Options** — enable, set to `SAMEORIGIN`
- **XSS Protection** — enable, set mode to `block`
- **Referrer Policy** — enable, set to `strict-origin-when-cross-origin`
- **Content Security Policy** — enable only if you have a well-defined CSP for your application; a broken CSP will break your app. Leave disabled for now if uncertain.

Under **Custom headers**, add any application-specific headers (for example, `X-Environment: production`).

Click **Create**.

---

**Step 5 — Attach policies to the cache behavior**

In your distribution, go to **Behaviors** → select the behavior to migrate → **Edit**.

Scroll to the **Cache and origin request settings** section. You will see a toggle: **Use a cache policy and origin request policy** (the new model) or **Use legacy cache settings**. Select the new model.

- **Cache policy:** Select your `MyApp-StaticAssets` policy (or `CachingDisabled` for dynamic endpoints)
- **Origin request policy:** Select your `MyApp-ForwardAuth` policy
- **Response headers policy:** Select your `MyApp-SecurityHeaders` policy

Save the behavior. CloudFront will propagate the change to all edge locations. This typically completes within a few minutes but check the distribution status until it shows **Deployed**.

---

**Step 6 — Verify headers reach the origin**

Send a test request with an `Authorization` header:

```bash
curl -sI https://your-distribution.cloudfront.net/api/data \
  -H "Authorization: Bearer test-token-abc123"
```

On the first request you will get `X-Cache: Miss from cloudfront` — the request went to the origin. Check your origin's access logs (ALB access logs, API Gateway logs, or your application logs) and confirm that `Authorization: Bearer test-token-abc123` arrived at the origin intact.

Send the same request again immediately. If the endpoint is using `CachingDisabled`, you will continue to see misses (correct — the origin must always be consulted for authenticated dynamic content). If the endpoint is using your custom cache policy with no `Authorization` in the key, a second identical request from the same edge location may or may not be a cache hit depending on whether your origin returned `Cache-Control: no-store` (which would prevent caching regardless).

For a fully cacheable endpoint (e.g., a public product listing) the second identical request should return `X-Cache: Hit from cloudfront`, proving the cache key does not include `Authorization` even though `Authorization` was forwarded.

---

**Step 7 — Verify response headers**

Inspect the response headers:

```bash
curl -sI https://your-distribution.cloudfront.net/some-page
```

Look for:

```
strict-transport-security: max-age=31536000; includeSubDomains
x-content-type-options: nosniff
x-frame-options: SAMEORIGIN
x-xss-protection: 1; mode=block
referrer-policy: strict-origin-when-cross-origin
```

If you see these headers, the response headers policy is being applied at the edge.

---

**Step 8 — Compare hit rates**

Return to CloudFront Monitoring and compare the cache-hit rate to your Step 1 baseline. If your cache policy has a lean key (no `Authorization`, no noisy cookies), the hit rate should hold steady or improve. If it dropped, something in the cache policy is still unnecessarily broad — inspect which headers/cookies you included.

---

## Produce the artifact

Below is an AWS CLI skeleton for all three policies. Replace values in `<angle brackets>` with your own. Run these commands in order: cache policy first (its ID is needed for the behavior update), then origin request policy, then response headers policy, then the behavior update.

```bash
# 1. Create the cache policy
aws cloudfront create-cache-policy \
  --cache-policy-config '{
    "Name": "MyApp-StaticAssets",
    "Comment": "Lean key: no headers, no cookies, selected query strings only",
    "DefaultTTL": 86400,
    "MaxTTL": 31536000,
    "MinTTL": 0,
    "ParametersInCacheKeyAndForwardedToOrigin": {
      "EnableAcceptEncodingGzip": true,
      "EnableAcceptEncodingBrotli": true,
      "HeadersConfig": {
        "HeaderBehavior": "none"
      },
      "CookiesConfig": {
        "CookieBehavior": "none"
      },
      "QueryStringsConfig": {
        "QueryStringBehavior": "whitelist",
        "QueryStrings": {
          "Quantity": 2,
          "Items": ["category", "page"]
        }
      }
    }
  }'
# Note the CachePolicyId in the response.

# 2. Create the origin request policy (AllViewerExceptHostHeader is a managed policy;
#    use its ID directly rather than creating a custom one)
#    Managed AllViewerExceptHostHeader ID: b689b0a8-53d0-40ab-baf2-68738e2966ac
#    Confirm the ID in current docs — managed policy IDs are stable but verify.

# For a CUSTOM origin request policy (forwarding specific non-auth headers):
aws cloudfront create-origin-request-policy \
  --origin-request-policy-config '{
    "Name": "MyApp-ForwardCustomHeaders",
    "Comment": "Forwards Accept-Language and CloudFront device headers without keying",
    "HeadersConfig": {
      "HeaderBehavior": "whitelist",
      "Headers": {
        "Quantity": 3,
        "Items": [
          "Accept-Language",
          "CloudFront-Is-Mobile-Viewer",
          "CloudFront-Is-Desktop-Viewer"
        ]
      }
    },
    "CookiesConfig": {
      "CookieBehavior": "none"
    },
    "QueryStringsConfig": {
      "QueryStringBehavior": "none"
    }
  }'
# Note the OriginRequestPolicyId.

# 3. Create the response headers policy
aws cloudfront create-response-headers-policy \
  --response-headers-policy-config '{
    "Name": "MyApp-SecurityHeaders",
    "Comment": "Security headers for production",
    "SecurityHeadersConfig": {
      "StrictTransportSecurity": {
        "Override": true,
        "IncludeSubdomains": true,
        "Preload": false,
        "AccessControlMaxAgeSec": 31536000
      },
      "ContentTypeOptions": {
        "Override": true
      },
      "FrameOptions": {
        "FrameOption": "SAMEORIGIN",
        "Override": true
      },
      "XSSProtection": {
        "Protection": true,
        "ModeBlock": true,
        "Override": true
      },
      "ReferrerPolicy": {
        "ReferrerPolicy": "strict-origin-when-cross-origin",
        "Override": true
      }
    },
    "CustomHeadersConfig": {
      "Quantity": 1,
      "Items": [
        {
          "Header": "X-Environment",
          "Value": "production",
          "Override": false
        }
      ]
    }
  }'
# Note the ResponseHeadersPolicyId.

# 4. Attach policies to the cache behavior via update-distribution
#    (fetch current config with get-distribution-config first to get the ETag)
aws cloudfront get-distribution-config --id <DISTRIBUTION_ID> \
  | jq '.DistributionConfig' > dist-config.json

# Edit dist-config.json: in the target CacheBehavior (or DefaultCacheBehavior),
# set:
#   "CachePolicyId": "<CACHE_POLICY_ID>",
#   "OriginRequestPolicyId": "<ORIGIN_REQUEST_POLICY_ID>",
#   "ResponseHeadersPolicyId": "<RESPONSE_HEADERS_POLICY_ID>",
#   "ForwardedValues": <remove this block entirely>

aws cloudfront update-distribution \
  --id <DISTRIBUTION_ID> \
  --distribution-config file://dist-config.json \
  --if-match <ETAG_FROM_GET>
```

> **Console path note:** CloudFront Console → Distributions → your distribution → Behaviors tab → Edit behavior → scroll to "Cache and origin request settings" → toggle to "Use a cache policy and origin request policy" → use the dropdowns to attach each policy.

---

## Pitfalls

### Pitfall 1: Leaving `ForwardedValues` and the new policies both present

The console prevents this — switching to the policy model removes the legacy block. But in the API or CloudFormation/Terraform, you can accidentally leave a partially-migrated state where `ForwardedValues` is still populated. CloudFront will reject the update with a validation error. Fix: remove the `ForwardedValues` block entirely when you add a `CachePolicyId`.

---

### Pitfall 2: Assuming "forwarded to origin" means "in the cache key"

In the legacy model this was true. In the new model it is explicitly not. An origin request policy that forwards `User-Agent` does NOT cause CloudFront to key the cache per user-agent — the cache key comes only from the cache policy. Confusion here leads to over-broad cache policies ("I'll just add everything to the key to be safe") which recreates the legacy problem. Fix: keep the cache key minimal; use the origin request policy for operational data.

---

### Pitfall 3: Trying to explicitly list `Authorization` in a custom origin request policy

As noted above, this is not permitted by the API and will return a validation error. The fix depends on your requirement:

- If the response genuinely varies per token and you want CloudFront to cache per-user: add `Authorization` to the cache policy header list. Understand that your hit rate will be low (one cached object per user per URL).
- If the endpoint must never be cached (e.g., an auth-gated API): use `CachingDisabled` + `AllViewerExceptHostHeader`. CloudFront will forward `Authorization` and never cache the response.
- If the response is shared across users but your origin still needs the token for audit/logging: reconsider your architecture. CloudFront is not a great fit for per-request auth forwarding on cached content — use Lambda@Edge or CloudFront Functions to strip/replace auth before caching (covered in rung 8).

---

### Pitfall 4: Response headers policy silently overriding origin headers

The `Override: true` flag in a security header config means CloudFront's value wins over whatever the origin sent. If your origin already sets `X-Frame-Options: DENY` but the response headers policy sets `SAMEORIGIN` with `Override: true`, viewers will see `SAMEORIGIN`. This can loosen security unintentionally. Fix: audit your origin's outgoing headers first. Set `Override: false` when you only want to add a header if the origin did not send one.

---

### Pitfall 5: Broad origin request policies hurting origin capacity

Using `AllViewer` or `AllViewerExceptHostHeader` is convenient, but it forwards every header the viewer sends — including headers that balloon request size or trigger origin-side logic you do not intend. On high-traffic distributions this can increase origin load and data transfer costs. Fix: prefer a narrow custom origin request policy that whitelists only the headers your origin actually uses. Audit origin logs after switching.

---

### Pitfall 6: Cache policy query-string whitelist out of sync with origin routing

If your origin routes on `?region=eu` but your cache policy only whitelists `category` and `page`, CloudFront will strip `region` from the cache key — meaning all regional variants collapse into one cached copy. The wrong region's content is then served to all users. Fix: whenever the origin uses a query string for content differentiation, that string must be in the cache policy whitelist.

---

### Pitfall 7: Forgetting that managed policy IDs are region-independent but version-specific

Managed policies have stable IDs (GUIDs) published in the docs. If you reference a managed policy by ID in Terraform or CloudFormation, pin to the documented ID and verify it against current docs before deploying to a new account or region. AWS rarely changes these IDs but does add new managed policies over time; check current docs for the canonical list.

---

## Terms used

**Cache policy** — A named CloudFront resource that defines (a) which dimensions of a viewer request form the cache key and (b) the TTL bounds applied to cached objects. Replaces the inline `ForwardedValues` field in the legacy model.

**Origin request policy** — A named CloudFront resource that declares additional headers, cookies, and query strings to include in the request CloudFront sends to the origin, beyond what is already in the cache key. These additions do not affect the cache key.

**Response headers policy** — A named CloudFront resource applied to outbound responses, injecting or overriding HTTP headers before they reach the viewer. Has no effect on the cache key or origin requests.

**Forwarded values (legacy cache settings)** — The old inline configuration on a cache behavior that conflated forwarding with cache-key inclusion. Still functional but considered legacy; AWS recommends migrating to the three-policy model.

**Cache key** — The set of request attributes CloudFront uses to determine whether a cached object can serve an incoming request. Defined entirely by the cache policy.

**Cache policy TTL bounds** — The minimum, default, and maximum TTL values in a cache policy. These constrain (but do not override) the origin's `Cache-Control` header — the actual TTL is clamped within [MinTTL, MaxTTL], defaulting to DefaultTTL when the origin sends no caching directive.

**Override flag** — A boolean in each response headers policy security-header config that determines whether CloudFront's value replaces the origin's value (`true`) or only fills in when the origin did not send the header (`false`).

**AllViewerExceptHostHeader** — A managed origin request policy that forwards all viewer headers, cookies, and query strings except the `Host` header (which must be the distribution domain or the origin host, not the viewer's value). The standard choice when you need broad header forwarding without rewriting the Host.

**CachingDisabled** — A managed cache policy with MinTTL = DefaultTTL = MaxTTL = 0. Effectively turns off caching for that behavior; every request goes to the origin. Check current docs for exact TTL values.

**SecurityHeadersPolicy** — A managed response headers policy that adds a standard set of browser security headers (HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`, `Referrer-Policy`) with sensible defaults.

---

## Going deeper

The three-policy architecture solves the "what reaches the origin" problem at the forwarding layer. The next rung introduces a different kind of origin-layer power: programmable compute that runs before the cache is consulted or after the origin responds.

**What to study next:**

- **Lambda@Edge and CloudFront Functions (rung 8)** — Once you can declaratively forward headers with policies, you will eventually hit a wall: what if the forwarding logic is conditional, or you need to rewrite the URI, or you need to make a sub-request? That is where edge compute enters. Rung 8 maps the request lifecycle from rung 3 onto two compute models, teaches you which trigger points each can attach to, and makes the four lifecycle phases programmable.

- **AWS documentation: Understanding how origin request policies and cache policies work together** — The "how they interact" page in the CloudFront Developer Guide has a precise table of which request fields come from where (viewer request, cache policy, origin request policy, static origin config). Worth reading once in full.

- **CloudFront cache key and origin request policy API reference** — For Terraform and CloudFormation users: understand `CachePolicyConfig` and `OriginRequestPolicyConfig` shapes, the `ParametersInCacheKeyAndForwardedToOrigin` nesting, and how TTL fields map to the console fields.

- **Your own distribution's cache-hit metrics** — After completing this lesson's workflow, monitor the hit rate for 24–48 hours. A policy migration done correctly should maintain or improve the rate. A rate that drops is diagnostic: something in the new cache policy is broader than intended, or the origin started returning `Cache-Control: no-store` for reasons worth investigating.

The bridge sentence: once you can declaratively control what the cache key contains and what the origin hears, the natural next step is to make that logic conditional and dynamic — which is exactly what CloudFront Functions and Lambda@Edge provide.
