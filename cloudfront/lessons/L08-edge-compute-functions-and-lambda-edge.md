# Edge Compute: CloudFront Functions and Lambda@Edge
> **The request flow becomes programmable**: Two very different tools, a hard capability split, and the judgment to know which one belongs where.

**Tier:** Advanced  ·  **Lesson handle:** Ship a CloudFront Function on viewer-request (URL rewrite / header normalization), then implement an origin-request Lambda@Edge that makes a network call — and articulate why each lives where it does.

---

## Intuition

Imagine a highway toll booth. Every single car that enters the highway passes through a toll booth — there are thousands of cars a minute, the interaction lasts about one second, and the booth agent can only do one thing: glance at the plate, stamp the ticket, wave you through. There is no time to make a phone call, look something up in a database, or inspect what's in the trunk. Speed is the only thing that matters.

Now imagine a weigh station a few miles down the road. Only trucks that are flagged stop there. The inspector has a real office with a computer, a phone, and time. She can call the DMV, check manifests, walk around the vehicle. It takes a few minutes. That's fine — it doesn't happen to every vehicle, and the extra capability is worth the cost.

**CloudFront Functions is the toll booth.** It runs on *every single viewer request or response* at the edge location closest to the viewer. Its job is the lightest possible manipulation — rewrite a URL, add a header, redirect a path — and it must finish in under a millisecond. It has no phone (no network access), no trunk (no request body), and no filing cabinet (no filesystem). It has just enough room to look at the headers and URL and make a decision.

**Lambda@Edge is the weigh station.** It runs at one of the four trigger points — and for origin-facing triggers it only fires on a cache miss, so it is not hammered by every request. It has a real Lambda runtime: you can make HTTP calls to external APIs, read environment configuration, inspect request bodies, write to DynamoDB. It costs more and takes longer, but it can do things the toll booth physically cannot.

The whole skill of edge compute is knowing which tool goes in which lane — and never letting the weigh station sit in the toll-booth lane.

---

## What's actually happening

### The four trigger points (revisited from rung 3)

CloudFront's request lifecycle has four hooks where you can intercept and modify traffic:

```
Viewer → [1. Viewer Request] → CloudFront Cache → [2. Origin Request] → Origin
                                                                          ↓
Viewer ← [4. Viewer Response] ← CloudFront Cache ← [3. Origin Response] ←
```

| Trigger | Fires | Runs on cache hit? |
|---|---|---|
| **Viewer Request** | After CloudFront receives the request, before checking the cache | Yes — every request |
| **Origin Request** | Before CloudFront forwards to the origin, only on a cache miss | No — misses only |
| **Origin Response** | After CloudFront receives the origin response, only on a cache miss | No — misses only |
| **Viewer Response** | Before CloudFront returns the response to the viewer | Yes — every request |

This table is the most important thing to internalize. Viewer-facing triggers run on **every request** — including cache hits. Origin-facing triggers run only on **cache misses**. That asymmetry is why the capability limits are different: you physically cannot afford heavy compute on every viewer request at global scale.

---

### CloudFront Functions — the toll booth in detail

CloudFront Functions run inside CloudFront itself, not inside a Lambda execution environment. AWS built a purpose-built, ultra-lightweight JavaScript runtime that lives directly in the edge PoP.

**What it can do:**
- Read and write request/response headers
- Read and rewrite the URL (path and query string)
- Return a synthetic response (redirect, 403, etc.) without hitting the cache or origin
- Read viewer geo-metadata (country, region) injected by CloudFront

**What it cannot do:**
- Make outbound network calls (no `fetch`, no SDK calls)
- Access the request or response body
- Access the filesystem
- Use Node.js built-in modules or any npm packages
- Run for more than a sub-millisecond wall-clock time

**Hard limits (verify current numbers in AWS docs — these figures reflect the docs as of mid-2026):**
- Function code package: **10 KB** maximum (compressed)
- Memory: **2 MB**
- Execution time: **sub-millisecond** (AWS targets ~1 ms; the quota is expressed as a compute utilization limit, not a wall-clock timeout you set)
- Triggers: **viewer-request and viewer-response only**
- Runtime: **JavaScript (ES 5.1 strict mode plus a limited ES 6+ subset)**; no Node.js APIs

The 10 KB package limit is the one engineers most often collide with. A function that tries to embed a lookup table or any real logic quickly exceeds it. The right mental model: a CloudFront Function is a routing decision, not a computation.

**Pricing:** CloudFront Functions are priced per invocation at a rate significantly lower than Lambda@Edge — check the current CloudFront pricing page for exact figures, but the order-of-magnitude difference at high request volumes (hundreds of millions per month) is roughly 10× cheaper than Lambda@Edge for equivalent invocations.

---

### Lambda@Edge — the weigh station in detail

Lambda@Edge functions are normal AWS Lambda functions, authored in **us-east-1** (N. Virginia), and replicated by CloudFront to regional edge caches across the world. They run in a real Lambda execution environment — Node.js (currently up to Node 22) or Python (currently up to Python 3.13); check current docs for the latest supported runtimes.

**What it can do that CloudFront Functions cannot:**
- Make outbound network calls (call DynamoDB, a REST API, a signing service, anything)
- Access the request body (on origin-request and origin-response; viewer triggers have a body size limit — check current docs)
- Use Node.js built-in modules and npm packages (within the deployment package size limit)
- Access environment variables
- Run for seconds, not microseconds
- Generate or modify response bodies

**Hard limits by trigger type (verify in current AWS docs — figures reflect mid-2026 documentation):**

| | Viewer Request / Response | Origin Request / Response |
|---|---|---|
| Memory | 128 MB | Up to ~3 GB |
| Timeout | 5 seconds | 30 seconds |
| Package size (compressed) | 1 MB | 50 MB |
| Response size (headers + body) | 40 KB | 1 MB |

The asymmetry between viewer and origin triggers is intentional and mirrors the traffic asymmetry: viewer triggers fire on every request, so they're constrained. Origin triggers fire only on cache misses, so AWS can afford to give them full Lambda resources.

**Deployment constraint:** Lambda@Edge functions must be deployed in **us-east-1** and associated with a CloudFront distribution. CloudFront then replicates the function to the regional edge caches it needs. You cannot deploy Lambda@Edge to an arbitrary region. This is a common first-hour gotcha.

**Execution environment persistence:** Lambda@Edge reuses execution environments across invocations (the standard Lambda warm-start model). You can use the module-level initialization zone for one-time setup — but you cannot assume the environment persists across all invocations, and you must not store mutable per-request state there.

**Pricing:** Lambda@Edge charges both per-invocation and per GB-second of compute duration (similar to standard Lambda but at a different rate). Check the current Lambda@Edge pricing page — at very high traffic volumes the cost difference versus CloudFront Functions is substantial, which is one reason to default to CloudFront Functions whenever the capability fits.

---

### The decision rule

```
Does the operation need to happen on cache hits AND misses?
  ├── Yes → must be a viewer trigger
  │         Does it need network access, body access, or >10 KB of code?
  │           ├── Yes → Lambda@Edge (viewer-request or viewer-response)
  │           └── No  → CloudFront Function (cheaper, faster)
  └── No → can be an origin trigger (only fires on misses)
            Does it need network access, body access, or complex logic?
              ├── Yes → Lambda@Edge origin-request or origin-response
              └── No  → CloudFront Function cannot reach origin triggers;
                         use Lambda@Edge anyway, or reconsider the design
```

The most common patterns:

| Use case | Right tool | Trigger |
|---|---|---|
| URL normalization (trailing slash, lowercase path) | CloudFront Function | viewer-request |
| Security header injection (HSTS, CSP, X-Frame-Options) | CloudFront Function | viewer-response |
| Simple redirect rules | CloudFront Function | viewer-request |
| A/B routing via cookie read | CloudFront Function | viewer-request |
| JWT/token validation against a signing key you embed | CloudFront Function | viewer-request |
| JWT validation that requires a live network fetch of JWKS | Lambda@Edge | viewer-request |
| Dynamic origin selection (multi-tenant routing) | Lambda@Edge | origin-request |
| Signed URL generation for S3 | Lambda@Edge | origin-request |
| Response body rewriting / ESI-style substitution | Lambda@Edge | origin-response |
| Personalization using DynamoDB lookup on cache miss | Lambda@Edge | origin-request |

---

## The workflow (copy this)

### Part A — CloudFront Function: viewer-request URL rewrite

**Goal:** Any request for `/blog/<slug>` rewrites to `/blog/index.html?slug=<slug>` before the cache key is evaluated, so a single-page app serves all blog routes without a redirect round-trip.

**Step 1 — Open the CloudFront console and navigate to Functions.**
In the left nav: Functions → Create function. Name it `blog-url-rewrite`. Runtime will be `cloudfront-js-2.0` (the current runtime; check the console for the latest available option).

**Step 2 — Write the function code.**
Paste the code shown in the "Produce the artifact" section below into the editor.

**Step 3 — Save and test.**
Use the "Test" tab. Set Event type to `Viewer Request`. Construct a test event with URI `/blog/my-great-post`. Verify the output shows URI rewritten to `/blog/index.html` and the query string contains `slug=my-great-post`.

**Step 4 — Publish the function.**
Click "Publish function". Functions are not live until published; a draft version exists for testing only.

**Step 5 — Associate with a distribution.**
In the function's "Associated distributions" tab → Add association → select your distribution → Cache behavior: `Default (*)` → Event type: `Viewer Request` → Save.

**Step 6 — Verify in the browser.**
Request `https://your-distribution.cloudfront.net/blog/test-post`. Check the response — the app should serve the SPA, and the underlying cache key should show the rewritten URL. Inspect `X-Cache` to confirm the behavior is active.

---

### Part B — Lambda@Edge: origin-request with a network call

**Goal:** On every origin-request (cache miss), fetch a feature-flag value from an external configuration API and inject it as a custom header (`X-Feature-Flags`) so the origin can read it without the viewer ever knowing the call happened.

**Step 1 — Create the Lambda function in us-east-1.**
Open the Lambda console, ensure your region selector says `us-east-1`. Create function → Author from scratch → Runtime: Node.js (latest available) → Architecture: x86_64 (Lambda@Edge does not support arm64 at time of writing — verify in current docs).

**Step 2 — Write the handler (see "Produce the artifact").**

**Step 3 — Deploy a version.**
Lambda@Edge requires a published version (not `$LATEST`). Actions → Publish new version.

**Step 4 — Add the CloudFront trigger.**
In the function's configuration → Triggers → Add trigger → CloudFront → Deploy to Lambda@Edge → Select your distribution → Cache behavior → Event type: Origin Request → Confirm. AWS will replicate the function.

**Step 5 — Verify.**
Make a request that will miss the cache (invalidate the path or use a cache-busting query string that's included in the cache key). Check origin logs for the `X-Feature-Flags` header arriving. The header should not be visible in the viewer response unless you explicitly forward it.

---

## Produce the artifact

### CloudFront Function: blog URL rewrite

```javascript
// Runtime: cloudfront-js-2.0
// Trigger: viewer-request
// Purpose: Rewrite /blog/<slug> → /blog/index.html?slug=<slug>
//          so the SPA handles routing without a network redirect.

function handler(event) {
    var request = event.request;
    var uri = request.uri;

    // Match /blog/<anything> but not /blog/index.html itself
    var blogPattern = /^\/blog\/(?!index\.html)([^?#]+)/;
    var match = uri.match(blogPattern);

    if (match) {
        var slug = match[1].replace(/\/$/, ''); // strip trailing slash
        request.uri = '/blog/index.html';
        // Merge slug into the querystring, preserving existing params
        var qs = request.querystring;
        qs['slug'] = { value: slug };
        request.querystring = qs;
    }

    return request;
}
```

Key points:
- No `require`, no `fetch`, no `console.log` in production (logs are captured but cost compute time).
- The `event.request.querystring` object in `cloudfront-js-2.0` is a structured object, not a raw string. Each key maps to `{ value: '...' }` or `{ multiValue: [...] }`. Do not treat it as a query string literal — this is the single most common CloudFront Functions authoring mistake.
- The function returns the (modified) `request` object to continue normal processing, or can return a `response` object to short-circuit with a synthetic response.

---

### Lambda@Edge: origin-request feature-flag injection

```javascript
// Runtime: Node.js 22.x (verify latest supported in AWS docs)
// Trigger: origin-request
// Region: must be deployed in us-east-1
// Purpose: Fetch feature flags from an external API on cache miss,
//          inject as X-Feature-Flags header before the request reaches origin.

const https = require('https');

// Module-level cache: reused across warm invocations.
// Do not treat this as reliable persistent storage — it can be cleared at any time.
let cachedFlags = null;
let cacheExpiry = 0;
const CACHE_TTL_MS = 30_000; // refresh flags at most every 30 s per container

function fetchFlags() {
    return new Promise((resolve, reject) => {
        const options = {
            hostname: 'config.example.com',
            path: '/flags',
            method: 'GET',
            headers: { 'Accept': 'application/json' }
        };
        const req = https.request(options, (res) => {
            let data = '';
            res.on('data', chunk => data += chunk);
            res.on('end', () => {
                try { resolve(JSON.parse(data)); }
                catch (e) { reject(e); }
            });
        });
        req.on('error', reject);
        req.setTimeout(3000, () => { req.destroy(new Error('timeout')); });
        req.end();
    });
}

exports.handler = async function(event) {
    const request = event.Records[0].cf.request;

    try {
        const now = Date.now();
        if (!cachedFlags || now > cacheExpiry) {
            cachedFlags = await fetchFlags();
            cacheExpiry = now + CACHE_TTL_MS;
        }

        // Inject as a single custom header; origin must whitelist it in
        // the origin request policy to receive it.
        request.headers['x-feature-flags'] = [{
            key: 'X-Feature-Flags',
            value: JSON.stringify(cachedFlags)
        }];
    } catch (err) {
        // Non-fatal: proceed without flags rather than failing the request
        console.error('Flag fetch failed:', err.message);
    }

    return request;
};
```

Key points:
- The event structure is `event.Records[0].cf.request` — not `event.request` like CloudFront Functions. The `cf` wrapper is specific to Lambda@Edge.
- Headers in Lambda@Edge are arrays of `{ key, value }` objects (to support multiple values for the same header name). A single-value header is still an array of length 1.
- The module-level `cachedFlags` variable shows the warm-start pattern: the first invocation on a cold container pays the network cost; subsequent invocations in the same container reuse the cached value for up to 30 seconds. This is not reliable across all edge locations simultaneously — each regional container has its own cache.
- You must add `X-Feature-Flags` to your **origin request policy** (from rung 7) so CloudFront actually forwards it to the origin. Headers added by edge functions that are not in the policy may be stripped.
- The function must be **published as a versioned ARN** and the trigger must reference that ARN, not `$LATEST`.

---

### Why this placement is correct

**CloudFront Function on viewer-request:** The URL rewrite must happen before the cache key is evaluated — otherwise, `/blog/my-post` and `/blog/index.html?slug=my-post` would be treated as two different cache entries and you'd get a miss on every SPA route. It also must happen on cache hits (so the rewrite applies even when CloudFront is serving from cache and never calls the origin). The operation is pure string manipulation with no network access needed. CloudFront Function is the only tool that hits all three constraints: pre-cache-key, on every request, no network needed.

**Lambda@Edge on origin-request:** The feature-flag fetch requires a live outbound HTTPS call. CloudFront Functions cannot make network calls — full stop. The origin-request trigger fires only on cache misses, which is appropriate: flags are fetched fresh when a new response needs to be generated, and the response (including the injected header's effect) is then cached according to normal TTL rules. Putting this on viewer-request would fire it on cache hits too, wasting the network round-trip on every single viewer request — exactly the wrong behavior for an expensive external call.

---

## Pitfalls

**Pitfall 1: Treating `event.request.querystring` as a raw string in CloudFront Functions (`cloudfront-js-2.0`).**
The `cloudfront-js-2.0` runtime uses a structured querystring object. Writing `request.querystring = 'foo=bar'` will break. Use the structured form: `request.querystring = { foo: { value: 'bar' } }`. Always test with the built-in test harness before publishing. The older `cloudfront-js-1.0` runtime used raw strings — if you find old examples online they may use the wrong format.

**Pitfall 2: Deploying a Lambda@Edge function outside us-east-1.**
The Lambda console will let you create functions in any region, but CloudFront will only let you associate a function with a distribution if it was created in us-east-1 and published as a numbered version. If you try to add a trigger for a function in eu-west-1, you'll get an opaque permission error. Always create Lambda@Edge functions in us-east-1 from the start.

**Pitfall 3: Referencing `$LATEST` as the Lambda@Edge trigger.**
CloudFront requires a **published version ARN** (e.g., `arn:aws:lambda:us-east-1:123456789012:function:my-function:3`). Using `$LATEST` is not supported and will be rejected. Every time you update the function you must publish a new version and update the CloudFront trigger to point to it. This is a deployment workflow change from regular Lambda where `$LATEST` is often acceptable.

**Pitfall 4: Making network calls in a viewer-request Lambda@Edge and wondering why costs are high.**
Lambda@Edge on viewer-request fires on every viewer request, including cache hits. If your function makes a network call, that call happens on every single request your distribution serves — not just on misses. At meaningful traffic volumes this is both expensive and slow. Reserve network calls for origin-request or origin-response triggers where they only fire on misses, or use the module-level caching pattern shown above to amortize the cost across warm invocations.

**Pitfall 5: Forgetting to add custom headers to the origin request policy.**
A Lambda@Edge origin-request function that adds `X-My-Header` to the request will have that header stripped by CloudFront unless `X-My-Header` is listed in the origin request policy attached to the cache behavior. The same rule applies to CloudFront Functions. Headers not in the policy never reach the origin. This is covered in rung 7 — if you haven't done that rung, the short version is: custom headers forwarded by edge functions must be explicitly allowed in the policy.

**Pitfall 6: Exceeding the CloudFront Function 10 KB package limit.**
The limit is small enough that embedding a lookup table, a JWT signing key, or any non-trivial logic will exceed it quickly. If you find yourself hitting this limit, the right response is usually to move to Lambda@Edge — not to try to squeeze the code down. The 10 KB limit is a design signal, not a packaging challenge.

**Pitfall 7: Assuming Lambda@Edge execution environments are consistent across edge locations.**
Lambda@Edge replicates your function to multiple regional edge caches. Each regional deployment has its own pool of Lambda execution environments. Module-level state (like the `cachedFlags` variable above) is not shared across regions or even across containers within the same region. Do not use module-level state for anything that requires global consistency — use DynamoDB global tables, ElastiCache Global Datastore, or accept eventual consistency.

**Pitfall 8: Using Lambda@Edge arm64 architecture.**
As of mid-2026, Lambda@Edge supports x86_64 only. If you create a Lambda function with arm64 architecture (Graviton) and try to associate it with a CloudFront trigger, the association will fail. Always check current docs — this is the kind of limit that changes over time.

---

## Terms used

**CloudFront Function** — A lightweight, sub-millisecond JavaScript function that runs directly inside CloudFront edge locations. Supports viewer-request and viewer-response triggers only. Cannot make network calls or access request bodies. Priced per invocation at a lower rate than Lambda@Edge.

**Lambda@Edge** — A standard AWS Lambda function deployed in us-east-1 and replicated by CloudFront to regional edge caches. Supports all four trigger points. Can make network calls, access request bodies (with size limits), and use any Lambda-supported runtime. Charged per invocation and per GB-second of execution.

**Viewer trigger** — A hook point (viewer-request or viewer-response) that fires on every viewer interaction with CloudFront, including cache hits. Runs inside the edge PoP closest to the viewer.

**Origin trigger** — A hook point (origin-request or origin-response) that fires only on cache misses, when CloudFront needs to contact the origin. Runs at the regional edge cache, not the viewer PoP.

**`cloudfront-js-2.0`** — The current CloudFront Functions runtime. Uses a structured querystring and headers object model rather than raw strings. Always verify which runtime version is current in the AWS console.

**Structured querystring object** — The format CloudFront Functions use to represent query parameters: `{ paramName: { value: 'string' } }` for single-value params, or `{ paramName: { multiValue: ['a', 'b'] } }` for multi-value. Not a raw query string.

**`event.Records[0].cf.request`** — The path to the CloudFront request object inside a Lambda@Edge handler event. Different from the `event.request` path used in CloudFront Functions — a common source of copy-paste bugs between the two environments.

**Published version (Lambda@Edge)** — A numbered, immutable snapshot of a Lambda function (e.g., version `3`). Lambda@Edge requires a published version ARN in the CloudFront trigger; `$LATEST` is not accepted.

**Module-level cache** — Variables initialized outside the Lambda handler function. They persist across warm invocations within the same execution environment but are not shared across containers, regions, or cold starts. Useful for amortizing expensive one-time setup (like network fetches or SDK client initialization) across multiple invocations.

**Warm start** — A Lambda invocation that reuses an existing execution environment, avoiding the initialization overhead of a cold start. Module-level code does not re-run on warm starts.

---

## Going deeper

**What to study next:**

1. **CloudFront Functions `cloudfront-js-2.0` runtime reference** — Read the structured request/response object documentation in full. The header and querystring models have edge cases (multi-value headers, URI encoding) that matter in production. The AWS Developer Guide has a complete event structure reference.

2. **Lambda@Edge advanced patterns** — Study the dynamic origin selection pattern (origin-request modifies `request.origin` to route to different backends per tenant) and the response generation pattern (returning a synthetic response from origin-request to serve from a data store without an HTTP origin at all).

3. **IAM execution roles for Lambda@Edge** — Lambda@Edge functions need a trust policy that allows both `lambda.amazonaws.com` and `edgelambda.amazonaws.com` to assume the role. Standard Lambda roles omit the `edgelambda` principal and the association step fails. Keep a template role ready.

4. **CloudWatch Logs for Lambda@Edge** — Logs are written to the CloudWatch log group in the region where the function executed (the regional edge cache region), not us-east-1. This surprises nearly everyone the first time they try to debug. You may need to check multiple regional log groups.

5. **Cost modeling** — At scale, the viewer-request trigger volume is the dominant cost driver. Work through a concrete calculation: if you have 100 million viewer requests per day and are deciding between CloudFront Functions and Lambda@Edge viewer-request, what does each cost? Use current pricing pages.

**Bridge to rung 9:** Rung 9 covers signed URLs, signed cookies, and key groups — the access-control layer for private content. CloudFront Functions and Lambda@Edge are relevant there too: a common pattern is to validate a signed token at the edge (in a viewer-request function) rather than forwarding the token to the origin. You now have the tools to implement that pattern. Rung 9 will show you what the token itself looks like and how CloudFront's native signing mechanism works alongside (or instead of) custom edge logic.
