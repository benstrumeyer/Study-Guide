# What a CDN Is and the Distribution
> **The edge is just a cache with a global address book**: CloudFront sits between your viewers and your origin, serving stored copies from the nearest edge location so neither latency nor your origin bill climbs with audience size.

**Tier:** Beginner  ·  **Lesson handle:** Create a distribution in front of a public S3 static site, hit the `*.cloudfront.net` URL, and watch the `X-Cache` response header flip from `Miss from cloudfront` to `Hit from cloudfront` on the second request.

---

## Intuition

Imagine you run a library with one branch in Oregon. A reader in London wants a book. The only copy is in Oregon, so the librarian ships it across the Atlantic — slow, expensive. The reader in Tokyo wants the same book — another transatlantic leg. Now imagine you pre-position copies of popular books in 400 local branches worldwide. London pulls from a London shelf. Tokyo pulls from a Tokyo shelf. Oregon is only contacted when a local branch doesn't have the book yet.

That is a CDN. AWS CloudFront is that network of local branches. Each branch is called an **edge location** (or **point of presence**, POP). Your actual web server or S3 bucket is the **origin** — the Oregon headquarters that holds the authoritative copy. The **viewer** is whoever requested content: a browser, a mobile app, a curl command.

The first time a viewer in London requests `image.jpg`, the nearest edge location doesn't have it yet — a **cache miss**. It asks the origin, gets the file, stores a copy, and serves it. The second London viewer who asks for `image.jpg` gets the locally-stored copy in milliseconds — a **cache hit**. The origin was never contacted again.

Two things that mental model buys you immediately:

1. **Latency**: A cache hit from a nearby POP is dramatically faster than a round-trip to your origin, which might be in a different continent.
2. **Origin offload**: If 10,000 London viewers want the same image, the origin only receives the first request; the next 9,999 are served entirely by the edge. Your origin bill and your origin capacity requirements shrink.

Everything else in CloudFront — TTLs, cache behaviors, edge functions, signed URLs — is an elaboration on this one idea.

---

## What's actually happening

### The global edge network

CloudFront operates over **750 edge locations** across more than 100 cities in 50+ countries (check the [CloudFront features page](https://aws.amazon.com/cloudfront/features/) for the current count — it grows regularly). Beyond edge locations, there are also **regional edge caches (RECs)**: roughly 15 larger intermediate caches that sit between edge locations and your origin. A request that misses the edge location may still hit the regional edge cache before touching the origin. Rung 3 covers this two-tier hierarchy in depth; for now it is enough to know the hierarchy exists.

DNS does the routing. When a viewer resolves your CloudFront domain name, AWS's Anycast-based DNS infrastructure returns the IP address of the edge location that can best serve the request — usually the one with the lowest latency to the viewer. The viewer never knows which physical location it reached; it just gets a fast response.

### The distribution

The top-level resource in CloudFront is the **distribution**. A distribution captures:

- Which **origin** (or origins) hold the authoritative content
- Rules about what gets cached, for how long, and how the cache key is constructed
- The assigned `*.cloudfront.net` domain name CloudFront generates for you
- Optional custom domain names and TLS certificates (covered in a later rung)

When you create a distribution, CloudFront assigns it a domain like `d1abc2defghi34.cloudfront.net`. This is a stable DNS name — your viewers can use it immediately. Behind that name, every edge location in the world is ready to serve content for your distribution.

### The request lifecycle (simplified)

```
Viewer  ──GET /image.jpg──►  Edge Location
                                │
                         Cache check
                        /            \
                   HIT               MISS
                    │                  │
            Serve from cache    Ask Regional Edge Cache
                                       │
                               Cache check (REC)
                              /              \
                          HIT                MISS
                           │                  │
                   Serve from REC       Ask Origin
                                           │
                                   Return + store at
                                   edge + REC + serve
```

The response headers that come back to the viewer tell you exactly which branch of this tree fired.

### The X-Cache header

CloudFront adds an `X-Cache` response header to every response. Its value tells you where the content came from:

| Value | Meaning |
|---|---|
| `Miss from cloudfront` | The edge had no cached copy; the origin was contacted. |
| `Hit from cloudfront` | Served from the edge location's local cache. |
| `RefreshHit from cloudfront` | The cached copy was stale; CloudFront revalidated with the origin (got a 304 Not Modified) and served the stored body. |

You will also see an `Age` header on hits, which reports how many seconds ago the object was fetched and stored. `Age: 0` on a hit means the edge just freshly fetched it. `Age: 847` means it has been sitting in the edge cache for 847 seconds.

### Why the first request is always a Miss

Edge caches are cold when a distribution is first deployed. They warm up lazily — an edge location only fetches content the first time a viewer in its region asks for it. This is by design: CloudFront doesn't pre-warm edges for every possible URL. As traffic grows geographically, more edges fill up. For this lesson, you just need one miss followed by one hit from the same edge, which you can demonstrate with two back-to-back requests from the same machine.

---

## The workflow (copy this)

This workflow uses the AWS Console and a publicly accessible S3 bucket configured as a static website. If you already have a public HTTP server, you can use it as the origin instead — the distribution setup steps are the same.

### Step 1 — Create and configure the S3 static website origin

1. Open the [S3 console](https://s3.console.aws.amazon.com/s3/).
2. Create a new bucket. **Uncheck "Block all public access"** (you need the bucket to be publicly readable for this lesson; rung 2 shows you how to make it private again using OAC).
3. After the bucket is created, go to **Properties** → scroll to **Static website hosting** → click **Edit** → enable it → set `index.html` as the index document → save.
4. Go to the **Objects** tab and upload a small HTML file named `index.html`. Minimal content is fine:

   ```html
   <!DOCTYPE html>
   <html>
     <body><h1>Hello from the origin</h1></body>
   </html>
   ```

5. Go to **Permissions** → **Bucket policy** → paste the following, replacing `YOUR-BUCKET-NAME`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadGetObject",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
       }
     ]
   }
   ```

6. From the **Properties** → **Static website hosting** section, note the **Bucket website endpoint** — it looks like `http://YOUR-BUCKET-NAME.s3-website-us-east-1.amazonaws.com`. Open it in a browser and confirm your page loads. This is your origin URL.

> **Important**: Use the S3 *website endpoint* (ending in `.s3-website-REGION.amazonaws.com`) as the CloudFront origin, not the S3 REST API endpoint (ending in `.s3.amazonaws.com`). The website endpoint serves index documents and error pages correctly; the REST endpoint behaves differently.

### Step 2 — Create the CloudFront distribution

1. Open the [CloudFront console](https://console.aws.amazon.com/cloudfront/) and click **Create distribution**.
2. In **Origin domain**, paste your S3 website endpoint URL (drop the `http://` prefix — paste just the hostname, e.g., `YOUR-BUCKET-NAME.s3-website-us-east-1.amazonaws.com`).
3. Under **Origin protocol**, select **HTTP only** (S3 website endpoints don't support HTTPS directly).
4. Under **Viewer protocol policy**, choose **Redirect HTTP to HTTPS** — CloudFront can enforce HTTPS between viewers and the edge even if the origin only speaks HTTP.
5. Under **Cache policy**, leave the default (`CachingOptimized`) for now.
6. In **Settings** → **Default root object**, type `index.html`.
7. Leave everything else at defaults.
8. Click **Create distribution**.

CloudFront will show your new distribution with status **Deploying**. It typically takes a few minutes to propagate the configuration to all edge locations globally. Wait until the status shows **Enabled** / the **Last modified** timestamp appears.

9. Copy the **Distribution domain name** — it looks like `d1abc2defghi34.cloudfront.net`. This is your CDN URL.

### Step 3 — Observe the cache Miss, then the Hit

Open a terminal and run two consecutive requests, inspecting only the relevant headers:

```bash
# First request — expect a Miss
curl -sI https://d1abc2defghi34.cloudfront.net/index.html \
  | grep -i "x-cache\|age\|date"

# Second request — expect a Hit
curl -sI https://d1abc2defghi34.cloudfront.net/index.html \
  | grep -i "x-cache\|age\|date"
```

Replace `d1abc2defghi34.cloudfront.net` with your actual distribution domain.

Expected output, first request:
```
x-cache: Miss from cloudfront
date: Sat, 14 Jun 2026 09:12:00 GMT
```

Expected output, second request:
```
x-cache: Hit from cloudfront
age: 3
date: Sat, 14 Jun 2026 09:12:00 GMT
```

The `age: 3` means the edge cached the object 3 seconds ago (when the first request fetched it from the origin). Every subsequent request from any viewer routed to the same edge location will be a hit, with the `age` counter incrementing, until the TTL expires.

### Step 4 — Optional: simulate two geographies

If you have access to a VPS or cloud shell in a different region (AWS CloudShell in another region works well), run the same two-request sequence from there. The first request from the new region will be another `Miss` — that edge location has never seen this content. The second will be a `Hit`. This demonstrates that caches are **per-edge**: a hit in London tells you nothing about the state of the Tokyo edge.

```bash
# Run this in AWS CloudShell (switch to a region on a different continent)
curl -sI https://d1abc2defghi34.cloudfront.net/index.html \
  | grep -i "x-cache\|age"
# → Miss from cloudfront

curl -sI https://d1abc2defghi34.cloudfront.net/index.html \
  | grep -i "x-cache\|age"
# → Hit from cloudfront
```

---

## Produce the artifact

After completing the workflow, you should be able to produce the following checklist from memory. Fill it in:

```
Distribution checklist — L01
─────────────────────────────────────────────────────
Distribution domain name : ______________________________
Origin endpoint used     : ______________________________
Origin protocol          : ______________________________
Viewer protocol policy   : ______________________________
Default root object      : ______________________________

Evidence of caching
────────────────────
Request 1 X-Cache value  : ______________________________
Request 2 X-Cache value  : ______________________________
Request 2 Age header     : ______________________________

Vocabulary check (fill in one sentence each)
─────────────────────────────────────────────
Viewer  : ______________________________
Edge    : ______________________________
Origin  : ______________________________
```

If you can fill in every row from memory — especially the vocabulary check — you have the foundation every later rung builds on.

---

## Pitfalls

### Pitfall 1 — Using the S3 REST endpoint instead of the website endpoint

**Symptom**: CloudFront returns an XML `NoSuchKey` error or fails to serve `index.html` when you request the root path.

**Cause**: The S3 REST endpoint (`bucket.s3.amazonaws.com`) does not serve index documents. Only the website endpoint does.

**Fix**: In the CloudFront origin settings, use the website endpoint hostname (`bucket.s3-website-REGION.amazonaws.com`), not the REST API hostname.

---

### Pitfall 2 — The distribution is still "Deploying" when you test

**Symptom**: `curl` times out, or you get a CloudFront error page, or X-Cache never appears.

**Cause**: Configuration changes propagate to all edge locations worldwide, which takes several minutes. Testing before propagation is complete produces unreliable results.

**Fix**: Wait until the console shows the distribution as **Enabled** with a **Last modified** timestamp before testing.

---

### Pitfall 3 — Always seeing "Miss from cloudfront"

**Symptom**: Every request returns `Miss from cloudfront`, even after dozens of requests.

**Common causes**:
- Your origin is returning a `Cache-Control: no-store` or `Cache-Control: no-cache` header. CloudFront respects these headers and will not cache the response.
- You are using a cache policy that sets a minimum TTL of 0, and the origin's headers instruct no caching.
- Your requests include a `Pragma: no-cache` header — some browser developer tools inject this when "Disable cache" is checked. Test with `curl`, not a browser with dev tools open.

**Fix**: Check what your origin actually returns by fetching it directly with `curl -sI <origin-url>` and inspecting the `Cache-Control` header. For S3 static website content with no explicit metadata set, S3 typically returns no `Cache-Control` header, which lets CloudFront apply its default TTL. If you do see `Cache-Control: no-cache`, update the object's metadata in S3.

---

### Pitfall 4 — Expecting the edge to be warm globally after one hit

**Symptom**: A viewer in Australia still gets a `Miss` after you confirmed a `Hit` from your US machine.

**Cause**: Edge caches are independent per location. A hit at the US-East edge tells you nothing about the AU-Southeast edge — it has never seen the request.

**Fix**: This is expected behavior, not a bug. Caches warm lazily per-edge as real traffic arrives. If you need to pre-warm content proactively, you would need to generate requests from each target region or use a warming strategy (out of scope for this rung).

---

### Pitfall 5 — Confusing the distribution domain with the origin domain

**Symptom**: You test the origin URL directly, confirm the file loads, then test the CloudFront URL and see different or stale content — or vice versa.

**Cause**: The CloudFront domain and the origin domain are completely separate. CloudFront may be caching a previous version of a file while the origin has been updated.

**Fix**: Always test via the CloudFront domain when debugging CDN behavior. Direct origin access is useful only to confirm the origin is healthy. In production (rung 2), you will lock down the origin so it can only be reached through CloudFront.

---

## Terms used

**CDN (Content Delivery Network)**
A geographically distributed network of cache servers designed to serve content to viewers from a location physically close to them, reducing latency and reducing load on the origin.

**Edge location (Point of Presence, POP)**
A single physical data center in the CloudFront network where content is cached and served to nearby viewers. CloudFront has 750+ globally. DNS routes each viewer to the edge location best positioned to serve them.

**Regional edge cache (REC)**
A larger intermediate cache tier that sits between edge locations and the origin. Roughly 15 exist globally. Content evicted from a smaller edge location may still be found at the REC before the origin is contacted. Covered in depth in rung 3.

**Origin**
The authoritative source of content for a CloudFront distribution. This can be an S3 bucket, an S3 static website endpoint, an Application Load Balancer, an API Gateway endpoint, or any publicly reachable HTTP server. CloudFront fetches content from the origin on a cache miss.

**Viewer**
Any HTTP client that sends requests to the CloudFront distribution domain — browsers, mobile apps, CLI tools, other services.

**Distribution**
The top-level CloudFront resource. It maps a CloudFront-assigned domain name to one or more origins, and carries all the configuration for how requests are handled, cached, and routed.

**`*.cloudfront.net` domain**
The stable domain name AWS assigns to each distribution (e.g., `d1abc2defghi34.cloudfront.net`). All edge locations answer for this domain. You can later alias a custom domain to it via Route 53 and a certificate.

**Cache miss**
A request for which the edge location has no valid cached copy. The request is forwarded upstream (to the REC or origin) to fetch the content.

**Cache hit**
A request for which the edge location has a valid cached copy. The content is served locally without contacting the origin.

**`X-Cache` header**
A response header that CloudFront appends to every response, indicating where the content was served from: `Miss from cloudfront`, `Hit from cloudfront`, or `RefreshHit from cloudfront`.

**`Age` header**
A standard HTTP response header that reports how many seconds ago the cached response was stored at the serving cache layer. Absent on a miss (or 0); increases with time on subsequent hits.

**Cache key**
The identifier CloudFront uses to look up whether a cached copy of a response exists. By default it is the full URL path. Rung 5 explains how the cache key model is the single most important performance lever in CloudFront.

---

## Going deeper

You now know the viewer → edge → origin flow and can prove caching is happening by reading `X-Cache`. The one gap in this picture: in this lesson, both the CloudFront distribution and the S3 bucket are public. Anyone who discovers the origin URL bypasses CloudFront entirely — they get uncached responses, and they can hit your origin directly even if you want to restrict it.

**Rung 2 — Origins and Securing S3 with OAC** closes that gap. You will make the S3 bucket completely private, configure an **Origin Access Control (OAC)** policy so only CloudFront can read from it, and verify the lockdown by confirming that a direct request to the S3 URL is rejected with `403 Forbidden` while the CloudFront URL still works. This is the first configuration step every production distribution needs.

---

*Sources consulted while writing this lesson:*
- [How CloudFront delivers content — Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
- [CloudFront Points of Presence — AWS CloudFront Features](https://aws.amazon.com/cloudfront/features/)
- [Troubleshoot X-Cache: Miss from CloudFront — AWS re:Post](https://repost.aws/knowledge-center/cloudfront-x-cachemiss-error)
- [Use CloudFront to serve a static website hosted on Amazon S3 — AWS re:Post](https://repost.aws/knowledge-center/cloudfront-serve-static-website)
