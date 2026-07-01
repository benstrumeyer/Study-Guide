# L09 — Private Content, HTTPS, and Compression

> **Production-grade CloudFront**: Gate content behind signed cookies, terminate TLS on your own domain, and let the edge compress everything — all three working together.

**Tier:** Expert  ·  **Lesson handle:** Serve a gated asset behind CloudFront signed cookies validated by a trusted key group, attach a custom-domain ACM certificate with a sane minimum TLS version, and enable Brotli/Gzip compression — verifying that only signed viewers get 200s, the cert serves your domain, and compressed responses are cached correctly.

---

## Intuition

Imagine a private cinema. The lobby is open to anyone — they can see the marquee and buy a ticket. But the screening room door only opens if the bouncer checks a stamp on your wrist. The stamp was applied by the box office using their official ink roller. Anyone who tries to forge the stamp fails, because the bouncer has a reference copy of the pattern locked in a safe.

That is the signed-cookie model in one sentence. CloudFront is the screening room bouncer. Your application server is the box office. The key group is the reference copy in the safe. The stamp on the wrist is three cookies: `CloudFront-Policy`, `CloudFront-Signature`, and `CloudFront-Key-Pair-Id`.

Now extend the analogy: the cinema also runs over a secure, encrypted tunnel (HTTPS), uses your cinema's brand name on the door rather than a generic AWS address (custom domain + ACM certificate), and shrinks all video assets before handing them through the tunnel so it's faster (Brotli/Gzip compression). This lesson wires all three together on one distribution.

---

## What's actually happening

### The two access-control models: signed URLs vs. signed cookies

**Signed URLs** protect a single object. The signature is embedded in the query string:
```
https://d1example.cloudfront.net/video.mp4?Policy=...&Signature=...&Key-Pair-Id=...
```
Every asset needs its own signed URL. That works for single-download scenarios (a report, an invoice) but falls apart the moment a page loads dozens of images or a video player needs a dozen HLS segment files — you'd need a signed URL per file, and every link in the HTML would have to be rewritten.

**Signed cookies** protect a path or a set of paths in one shot. Your application sets three `Set-Cookie` response headers. The browser then attaches those cookies automatically to every subsequent CloudFront request for matching paths. One handshake, many assets. This is the right model for gated courses, video libraries, or anything with more than one protected file.

**When to use which:**
- One object, short-lived link, share-by-URL needed → signed URL
- Many objects, session-scoped access, page loads dozens of assets → signed cookies
- Both are needed in the same distribution → you can mix them; behaviours are per path pattern

### The three cookies in detail

For a **custom policy** (the flexible variant; use this by default), CloudFront looks for:

| Cookie name | What it contains |
|---|---|
| `CloudFront-Policy` | Base64-encoded JSON policy statement (expiry, IP range, path) |
| `CloudFront-Signature` | RSA or ECDSA signature over that policy, base64-encoded |
| `CloudFront-Key-Pair-Id` | The public key ID CloudFront uses to look up the right key in the key group |

For a **canned policy** (simpler, URL-only), `CloudFront-Policy` is replaced by `CloudFront-Expires` (a plain Unix timestamp). Canned policies cannot restrict by IP or path wildcard, so custom policies are almost always the right choice in real production.

### Trusted key groups — why they replaced trusted signers

The legacy model required a **CloudFront key pair** created under the AWS root account. Root account involvement for routine key rotation is an operational risk and a security best practice violation.

The modern model — **trusted key groups** — decouples key management from the root account:

1. You generate a key pair locally (RSA 2048 or ECDSA P-256).
2. You upload only the **public key** to CloudFront (IAM-permissioned, no root required).
3. You create a **key group** that bundles one or more public keys.
4. You reference the key group on a cache behaviour's "Restrict viewer access" setting.
5. Your application signs cookies with the **private key** you keep in a secret store (AWS Secrets Manager or Parameter Store SecureString).

AWS explicitly recommends key groups over the legacy approach. ECDSA P-256 keys are supported and produce significantly smaller signatures and faster generation than RSA 2048 — worth using if your signing library supports it. Check current AWS docs for the exact list of supported algorithms, as this can change.

### The signing flow end to end

```
Browser                     App Server                  CloudFront
  |                              |                            |
  |-- POST /auth/login --------> |                            |
  |<-- Set-Cookie: session -----|                            |
  |                              |                            |
  |-- GET /api/signed-cookies -> |                            |
  |   (with session cookie)      |                            |
  |                              | [builds policy JSON]       |
  |                              | [signs with private key]   |
  |<-- Set-Cookie: CF-Policy ----|                            |
  |<-- Set-Cookie: CF-Signature -|                            |
  |<-- Set-Cookie: CF-Key-Pair --|                            |
  |                              |                            |
  |-- GET /protected/video.m3u8 -----------------------> |
  |   (cookies attached automatically)                    |
  |                              |          [validates sig]   |
  |<--------------------------------------------- 200 OK ----|
```

CloudFront validates the signature against the public key in the key group before ever touching the origin. If the signature is invalid or the policy has expired, CloudFront returns 403 — the origin never receives the request.

This stacks on top of OAC (from rung 2): the S3 bucket remains locked — direct S3 access returns 403, unauthenticated CloudFront access returns 403, only signed CloudFront requests return 200.

### HTTPS: ACM certificates and the region constraint

CloudFront is a **global service**, but ACM (AWS Certificate Manager) is **regional**. For CloudFront specifically, the certificate **must** be requested or imported in **us-east-1 (N. Virginia)**, regardless of where your origin or your users are. This is the single most common HTTPS setup mistake. If you request your cert in ap-southeast-1 and try to attach it to CloudFront, the console won't list it and the API will reject it.

**The certificate flow:**
1. Request a public cert in ACM **in us-east-1**.
2. Validate ownership — DNS validation (add a CNAME to Route 53) is far easier than email validation and is what AWS recommends.
3. Once issued (usually a few minutes with Route 53), attach it to the CloudFront distribution under "Custom SSL Certificate".
4. Add the domain as an Alternate Domain Name (CNAME) on the distribution.

**SNI vs. dedicated IP:**
- **SNI (Server Name Indication)** — free, works with all modern browsers and HTTP clients. The client sends the hostname in the TLS handshake so CloudFront knows which certificate to serve before the connection is established. Use SNI.
- **Dedicated IP** — a fixed IP per edge location; costs extra per month (check current AWS pricing for exact figures). Required only for genuinely old clients that don't support SNI (legacy embedded devices, some ancient Android versions). Almost never needed for new projects.

**Minimum TLS version:**
CloudFront lets you choose a security policy that bundles a minimum TLS version with an allowed cipher suite list. The options at time of writing range from TLS 1.0 (do not use) through TLS 1.3. The current recommended setting for most distributions is **TLSv1.2_2021** or **TLSv1.2_2019** — both drop TLS 1.0/1.1 and allow only strong ciphers. If your audience is entirely modern browsers, you can go further with a TLS 1.3-only policy. Check the current CloudFront documentation for the exact policy names and their cipher lists, as AWS adds new policies over time.

**Viewer vs. Origin Protocol Policy:**

| Setting | Meaning |
|---|---|
| Viewer Protocol Policy: `redirect-to-https` | CloudFront 301s HTTP requests to HTTPS. Clients that send HTTP still get served, just redirected. |
| Viewer Protocol Policy: `https-only` | CloudFront returns 403 for HTTP requests. Stricter. |
| Origin Protocol Policy: `https-only` | CloudFront talks to the origin over HTTPS regardless of what the viewer used. |
| Origin Protocol Policy: `match-viewer` | CloudFront mirrors whatever protocol the viewer used. Useful only if you've already forced HTTPS at the viewer layer. |

For an S3 origin with OAC, protocol policy between CloudFront and S3 is always HTTPS — S3 only exposes HTTPS for OAC-signed requests. For custom origins (ALB, API Gateway), set both viewer and origin policies to HTTPS-only or redirect + HTTPS-only.

### Compression: Brotli, Gzip, and the cache key

CloudFront can compress responses at the edge. When enabled, it compresses objects that aren't already compressed, before caching and serving them. There are two important mechanics to understand:

**Normalization, not pass-through.** When compression is enabled in the cache policy (via `EnableAcceptEncodingBrotli` / `EnableAcceptEncodingGzip`), CloudFront does **not** pass the raw `Accept-Encoding` header from the viewer to the cache key. Instead it normalises it into a small set of canonical values: `br,gzip`, `gzip`, `br`, or empty. This means that browsers that send `Accept-Encoding: br, gzip, deflate, zstd` and browsers that send just `Accept-Encoding: br` get treated as the same cache bucket — so one compressed copy serves all Brotli-capable viewers.

**Edge compression vs. origin compression.** If your origin sends pre-compressed responses (with `Content-Encoding: gzip` or `Content-Encoding: br`), CloudFront caches that pre-compressed body and serves it as-is. If your origin sends uncompressed responses and you have edge compression enabled, CloudFront compresses at the edge before caching. Do not enable both: serving an already-Gzip-encoded body through a second Gzip pass breaks the response.

**The Accept-Encoding / origin request policy interaction.** If compression is enabled in the cache policy, do **not** also forward `Accept-Encoding` in the origin request policy. CloudFront adds the header to origin requests automatically when needed. Forwarding it manually via an origin request policy has no effect and can cause confusion.

**What gets compressed:** CloudFront compresses text-based content — HTML, CSS, JavaScript, JSON, SVG, plain text. Binary formats (JPEG, PNG, WebP, MP4, already-compressed archives) are not compressed by the edge because they don't benefit and the CPU cost is wasted. The minimum object size for edge compression is typically a few hundred bytes — very small objects aren't worth compressing. Check current AWS docs for the exact threshold.

**Brotli vs. Gzip:** Brotli generally achieves better compression ratios than Gzip (AWS has cited around 20-24% smaller for web content), but Brotli decompression is slightly more CPU-intensive on the client. All modern browsers support Brotli. Enable both so Brotli-capable viewers get the better encoding and legacy viewers fall back to Gzip.

---

## The workflow (copy this)

### Phase 1 — Generate a key pair and configure signing infrastructure

**Step 1.1 — Generate an ECDSA P-256 key pair locally**

```bash
# Generate private key
openssl ecparam -name prime256v1 -genkey -noout -out cf-private-key.pem

# Extract the public key
openssl ec -in cf-private-key.pem -pubout -out cf-public-key.pem
```

Keep `cf-private-key.pem` out of version control. Store it in AWS Secrets Manager or SSM Parameter Store as a SecureString immediately.

**Step 1.2 — Upload the public key to CloudFront**

AWS Console: CloudFront → Key management → Public keys → Create public key.
- Name: something memorable (e.g., `video-access-key-2026-01`)
- Key: paste the contents of `cf-public-key.pem`

Copy the **Key ID** — you'll need it when signing cookies and when creating the key group.

**Step 1.3 — Create a key group**

AWS Console: CloudFront → Key management → Key groups → Create key group.
- Name: e.g., `video-access-key-group`
- Public keys: select the key you just created

A key group can hold multiple keys — this enables zero-downtime key rotation (add the new key, update signing code, remove the old key).

**Step 1.4 — Enable "Restrict viewer access" on the protected cache behaviour**

In your distribution's cache behaviour for `/protected/*`:
- Restrict viewer access: Yes
- Trusted authorization type: Trusted key groups
- Trusted key groups: select `video-access-key-group`

### Phase 2 — Sign cookies in your application

**Step 2.1 — Build the policy document**

```json
{
  "Statement": [{
    "Resource": "https://d1example.cloudfront.net/protected/*",
    "Condition": {
      "DateLessThan": {
        "AWS:EpochTime": 1800000000
      }
    }
  }]
}
```

For a custom policy you can also add `DateGreaterThan` (not-before) and `IpAddress` conditions. The `Resource` can be an exact URL or a wildcard path — using a wildcard here is exactly what makes signed cookies powerful: one signature covers the whole `/protected/*` path.

**Step 2.2 — Sign and base64-encode**

The signature is computed over the policy JSON (minified, no extra whitespace) using ECDSA P-256 with SHA-256. CloudFront requires a specific base64 variant: `+` → `-`, `/` → `~`, `=` → `_`. This is not standard URL-safe base64 — apply those three character substitutions explicitly.

Node.js example:
```js
const crypto = require('crypto');

function cloudfrontBase64(buf) {
  return buf.toString('base64')
    .replace(/\+/g, '-')
    .replace(/\//g, '~')
    .replace(/=/g, '_');
}

function signPolicy(policyJson, privateKeyPem) {
  const sign = crypto.createSign('SHA256');
  sign.update(policyJson);
  sign.end();
  const sig = sign.sign(privateKeyPem);
  return cloudfrontBase64(sig);
}

const policy = JSON.stringify({ Statement: [{ /* ... */ }] });
const policyEncoded = cloudfrontBase64(Buffer.from(policy));
const signature = signPolicy(policy, privateKeyPem);
const keyPairId = 'APKAEIBAERJR2EXAMPLE'; // your Key ID from Step 1.2
```

**Step 2.3 — Set the cookies in your response**

```js
res.setHeader('Set-Cookie', [
  `CloudFront-Policy=${policyEncoded}; Path=/protected; Secure; HttpOnly; SameSite=None`,
  `CloudFront-Signature=${signature}; Path=/protected; Secure; HttpOnly; SameSite=None`,
  `CloudFront-Key-Pair-Id=${keyPairId}; Path=/protected; Secure; HttpOnly; SameSite=None`,
]);
```

Set `Path=/protected` to match the protected path. `Secure` is required because the distribution will be HTTPS-only. `SameSite=None` is needed if the cookie is set on a different domain from the one the browser navigates — common if the signing endpoint is on `api.example.com` and the assets are on `cdn.example.com`.

### Phase 3 — ACM certificate and custom domain

**Step 3.1 — Request a certificate in us-east-1**

Switch your console region to **US East (N. Virginia)** before this step. This is not optional.

ACM → Request certificate → Public certificate.
- Fully qualified domain name: `cdn.example.com` (your desired CDN hostname)
- Validation method: DNS validation
- Add the CNAME record to Route 53 (or your DNS provider)

Wait for status to change to "Issued" — typically a few minutes with Route 53.

**Step 3.2 — Attach the certificate to the distribution**

Distribution → Settings → Edit:
- Alternate domain names (CNAMEs): add `cdn.example.com`
- Custom SSL certificate: select your newly issued cert (it will appear in the dropdown only after status is "Issued" and you are looking at the distribution from any region — the cert is global once issued)
- SSL/TLS certificate: Custom SSL Certificate
- Security policy: `TLSv1.2_2021` (recommended; check current docs for the latest)
- Supported HTTP versions: HTTP/2 and HTTP/3 if available (check current console options)

**Step 3.3 — Create the DNS alias**

In Route 53 (or your DNS provider):
- Record type: CNAME (or Alias if using Route 53)
- Name: `cdn.example.com`
- Value: your distribution's `d1example.cloudfront.net` domain

**Step 3.4 — Set Viewer Protocol Policy**

On every cache behaviour:
- Viewer Protocol Policy: `Redirect HTTP to HTTPS`

This ensures HTTP visitors are redirected rather than refused outright, which is friendlier for first visits.

### Phase 4 — Enable compression

**Step 4.1 — Create or update your cache policy**

If you're using the AWS-managed `CachingOptimized` policy, it already has both Gzip and Brotli compression enabled. If you're using a custom cache policy:

Console: CloudFront → Policies → Cache → Create cache policy (or edit existing):
- Compress objects automatically: enabled
- Accept-Encoding: check both Gzip and Brotli

**Step 4.2 — Attach the cache policy to your static-assets behaviour**

In the cache behaviour for `/static/*` or `*`:
- Cache policy: your compression-enabled policy (or `CachingOptimized`)

**Step 4.3 — Do not forward Accept-Encoding in the origin request policy**

If you have a custom origin request policy, verify that `Accept-Encoding` is **not** listed there. CloudFront manages this header automatically when compression is enabled.

### Phase 5 — Verify

**Verify 1: Signed cookie enforcement**

```bash
# Without cookies — should return 403
curl -I https://cdn.example.com/protected/video.mp4

# With cookies (after your app sets them)
curl -I https://cdn.example.com/protected/video.mp4 \
  --cookie "CloudFront-Policy=...; CloudFront-Signature=...; CloudFront-Key-Pair-Id=..."
# Should return 200, X-Cache: Miss from cloudfront (first request)
# Second identical request: X-Cache: Hit from cloudfront
```

**Verify 2: HTTPS and certificate**

```bash
curl -vI https://cdn.example.com/protected/video.mp4 2>&1 | grep -E "subject:|issuer:|SSL"
# Should show your domain in subject, Amazon in issuer
```

Or use `openssl s_client`:
```bash
echo | openssl s_client -connect cdn.example.com:443 -servername cdn.example.com 2>&1 | grep -E "subject|issuer|Protocol"
```

**Verify 3: Compression**

```bash
# Request with Brotli support
curl -H "Accept-Encoding: br,gzip" -I https://cdn.example.com/static/app.js
# Look for: Content-Encoding: br

# Request with Gzip only
curl -H "Accept-Encoding: gzip" -I https://cdn.example.com/static/app.js
# Look for: Content-Encoding: gzip

# Verify caching works with compression
curl -H "Accept-Encoding: br,gzip" -I https://cdn.example.com/static/app.js
# Second request: X-Cache: Hit from cloudfront (compressed copy was cached)
```

**Verify 4: Direct S3 access still blocked (OAC lockdown from rung 2)**

```bash
curl -I https://your-bucket.s3.amazonaws.com/protected/video.mp4
# Should return 403 AccessDenied
```

---

## Produce the artifact

Below is the complete Terraform skeleton for the gated, TLS-correct, compressed distribution. Fill in the bracketed placeholders.

```hcl
# -----------------------------------------------------------------------------
# ACM certificate — MUST be in us-east-1
# -----------------------------------------------------------------------------
provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
}

resource "aws_acm_certificate" "cdn" {
  provider          = aws.us_east_1
  domain_name       = "cdn.example.com"       # <your CDN domain>
  validation_method = "DNS"

  lifecycle {
    create_before_destroy = true
  }
}

# Add the DNS validation record to Route 53 (abbreviated)
resource "aws_route53_record" "cert_validation" {
  for_each = {
    for dvo in aws_acm_certificate.cdn.domain_validation_options : dvo.domain_name => dvo
  }
  zone_id = var.route53_zone_id
  name    = each.value.resource_record_name
  type    = each.value.resource_record_type
  ttl     = 60
  records = [each.value.resource_record_value]
}

resource "aws_acm_certificate_validation" "cdn" {
  provider                = aws.us_east_1
  certificate_arn         = aws_acm_certificate.cdn.arn
  validation_record_fqdns = [for r in aws_route53_record.cert_validation : r.fqdn]
}

# -----------------------------------------------------------------------------
# CloudFront public key and key group
# -----------------------------------------------------------------------------
resource "aws_cloudfront_public_key" "signing" {
  name        = "video-access-key-2026"
  encoded_key = file("cf-public-key.pem")   # never commit the private key
  comment     = "Managed by Terraform — rotate annually"
}

resource "aws_cloudfront_key_group" "signing" {
  name    = "video-access-key-group"
  items   = [aws_cloudfront_public_key.signing.id]
  comment = "Key group for signed cookies on /protected/*"
}

# -----------------------------------------------------------------------------
# Cache policy with compression enabled
# -----------------------------------------------------------------------------
resource "aws_cloudfront_cache_policy" "compressed_static" {
  name        = "compressed-static"
  min_ttl     = 0
  default_ttl = 86400
  max_ttl     = 31536000

  parameters_in_cache_key_and_forwarded_to_origin {
    enable_accept_encoding_brotli = true
    enable_accept_encoding_gzip   = true

    cookies_config { cookie_behavior = "none" }
    headers_config  { header_behavior = "none" }
    query_strings_config { query_string_behavior = "none" }
  }
}

# -----------------------------------------------------------------------------
# S3 origin with OAC (origin access control from rung 2)
# -----------------------------------------------------------------------------
resource "aws_cloudfront_origin_access_control" "s3" {
  name                              = "s3-oac"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

# -----------------------------------------------------------------------------
# Distribution
# -----------------------------------------------------------------------------
resource "aws_cloudfront_distribution" "main" {
  enabled             = true
  aliases             = ["cdn.example.com"]   # <your CDN domain>
  default_root_object = "index.html"

  origin {
    domain_name              = aws_s3_bucket.assets.bucket_regional_domain_name
    origin_id                = "s3-assets"
    origin_access_control_id = aws_cloudfront_origin_access_control.s3.id
  }

  # --- Public static assets: compressed, cacheable ---
  default_cache_behavior {
    target_origin_id       = "s3-assets"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    cache_policy_id        = aws_cloudfront_cache_policy.compressed_static.id
    compress               = true
  }

  # --- Protected path: signed cookies required ---
  ordered_cache_behavior {
    path_pattern           = "/protected/*"
    target_origin_id       = "s3-assets"
    viewer_protocol_policy = "https-only"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    cache_policy_id        = aws_cloudfront_cache_policy.compressed_static.id
    compress               = true

    trusted_key_groups = [aws_cloudfront_key_group.signing.id]
  }

  viewer_certificate {
    acm_certificate_arn      = aws_acm_certificate_validation.cdn.certificate_arn
    ssl_support_method       = "sni-only"            # free; use dedicated-ip only for legacy clients
    minimum_protocol_version = "TLSv1.2_2021"        # check current docs for newest policy options
  }

  restrictions {
    geo_restriction { restriction_type = "none" }
  }
}

# -----------------------------------------------------------------------------
# DNS alias in Route 53
# -----------------------------------------------------------------------------
resource "aws_route53_record" "cdn" {
  zone_id = var.route53_zone_id
  name    = "cdn.example.com"
  type    = "A"

  alias {
    name                   = aws_cloudfront_distribution.main.domain_name
    zone_id                = aws_cloudfront_distribution.main.hosted_zone_id
    evaluate_target_health = false
  }
}
```

---

## Pitfalls

### 1. Certificate in the wrong region
**Symptom:** The ACM certificate dropdown in the CloudFront console is empty, or the Terraform `aws_cloudfront_distribution` plan errors with "certificate not found."
**Fix:** The certificate must be in `us-east-1`. If you already created it in another region, you cannot move it — request a new one in `us-east-1`. In Terraform, use a provider alias with `region = "us-east-1"` specifically for the `aws_acm_certificate` resource.

### 2. CloudFront-specific base64 encoding for signatures
**Symptom:** CloudFront returns 403 for all signed requests even though your logic looks correct.
**Fix:** CloudFront uses a non-standard base64 variant. After standard base64 encoding, replace `+` with `-`, `/` with `~`, and `=` with `_`. Missing any one of these substitutions produces an invalid signature.

### 3. Cookie Path doesn't match the protected path pattern
**Symptom:** Browser sends the cookies for the root path but not for `/protected/assets/...`.
**Fix:** Set `Path=/protected` (or the path prefix your distribution behaviour covers) when issuing the cookies. A cookie with `Path=/` works but is overly broad — it sends your signing cookies with every request to the domain, including public paths.

### 4. `SameSite=None; Secure` required for cross-origin cookie scenarios
**Symptom:** Browser sends the signing cookies when the app and CDN are on the same domain, but not when they're on different subdomains or different domains entirely.
**Fix:** Add `SameSite=None` and `Secure` to the `Set-Cookie` headers. `SameSite=None` requires `Secure` (HTTPS). If your signing endpoint is on `api.example.com` and your CDN is on `cdn.example.com`, the cookies are cross-site and won't be sent without this.

### 5. Compressing already-compressed binary content
**Symptom:** Images or videos served through CloudFront are corrupted or return garbled bytes.
**Fix:** CloudFront skips compression for content types that are already compressed (JPEG, PNG, MP4, etc.) — so this usually doesn't happen with the default configuration. But if your origin is sending pre-compressed Gzip responses with `Content-Encoding: gzip` **and** you've also enabled CloudFront edge compression, verify that CloudFront isn't double-compressing. Check the `Content-Encoding` header on the origin response vs. what CloudFront returns. If the origin pre-compresses, you can rely on that and still have edge compression enabled — CloudFront won't re-compress objects that already have a `Content-Encoding` header.

### 6. Forwarding Accept-Encoding in the origin request policy alongside edge compression
**Symptom:** Cache hit rate doesn't improve even after enabling compression in the cache policy; some viewers get wrong content encoding.
**Fix:** Remove `Accept-Encoding` from any origin request policy attached to the same cache behaviour. CloudFront's compression normalization handles this header automatically. Including it in an origin request policy is redundant and can produce unexpected behaviour.

### 7. Signed cookie expiry timezone confusion
**Symptom:** Cookies expire at the wrong time — users are locked out early or late.
**Fix:** CloudFront's `DateLessThan` field is a **Unix timestamp** (seconds since epoch, UTC). Use UTC time math when building the policy. A common mistake is constructing the expiry timestamp in local time and off by the server's UTC offset.

### 8. Minimum TLS version too permissive
**Symptom:** Security scanners flag your distribution for supporting TLS 1.0 or 1.1.
**Fix:** Set the security policy to `TLSv1.2_2021` or stricter. The default when you first create a distribution may be more permissive than you want. Check current CloudFront documentation for the exact policy name and the cipher suites it permits — AWS updates these periodically.

### 9. Key group has no keys after rotation
**Symptom:** All signed requests suddenly return 403 after a key rotation.
**Fix:** Key rotation must be additive then subtractive. First add the new key to the key group. Deploy and verify your signing code works with the new private key. Only then remove the old key from the key group. Removing the old key before deploying new signing code leaves a window where requests are signed with a key CloudFront doesn't trust.

### 10. ACM certificate not covering the www subdomain or vice versa
**Symptom:** HTTPS works for `cdn.example.com` but not `www.cdn.example.com` (or the reverse).
**Fix:** Request the certificate with a Subject Alternative Name (SAN) covering both, or use a wildcard `*.example.com`. Add all hostnames to the distribution's Alternate Domain Names list as well.

---

## Terms used

**Signed URL** — A CloudFront URL with an embedded policy and signature in the query string, granting access to a single specific object.

**Signed cookie** — A set of three cookies (`CloudFront-Policy`, `CloudFront-Signature`, `CloudFront-Key-Pair-Id`) that together grant access to one or more objects matching a path pattern.

**Canned policy** — The simpler signing policy; specifies only a URL and an expiry time. Uses `CloudFront-Expires` instead of `CloudFront-Policy`. Less flexible than a custom policy.

**Custom policy** — The full signing policy; can restrict by path wildcard, not-before time, expiry time, and IP address range. Uses `CloudFront-Policy` (base64-encoded JSON).

**Trusted key group** — A CloudFront resource that bundles one or more public keys. When a cache behaviour has a trusted key group, CloudFront validates incoming signed requests against those public keys.

**Public key (CloudFront)** — An RSA 2048 or ECDSA P-256 public key uploaded to CloudFront's key management system, referenced by a key group.

**Key rotation** — The practice of replacing an old key pair with a new one. In CloudFront, this is done additively: add the new key to the key group, update signing code, then remove the old key.

**ACM (AWS Certificate Manager)** — AWS's managed TLS certificate service. Issues and auto-renews public certificates for use with CloudFront and other AWS services. For CloudFront, must be provisioned in `us-east-1`.

**SNI (Server Name Indication)** — A TLS extension that allows the client to specify the hostname it's connecting to during the TLS handshake, enabling one IP address to serve certificates for multiple domains. Free on CloudFront; the default choice.

**Dedicated IP** — A legacy CloudFront option that assigns a dedicated IP per edge location for TLS termination, required only for clients that don't support SNI. Carries an extra cost; check current AWS pricing.

**Viewer Protocol Policy** — The per-behaviour CloudFront setting that controls whether viewers must use HTTPS (`https-only`), are redirected from HTTP (`redirect-to-https`), or can use either (`allow-all`).

**Origin Protocol Policy** — The per-behaviour CloudFront setting that controls what protocol CloudFront uses to talk to the origin (HTTP only, HTTPS only, or match viewer).

**Security policy (TLS)** — A named CloudFront configuration that sets the minimum TLS protocol version and the permitted cipher suites for viewer-facing connections.

**Edge compression** — CloudFront's ability to compress response bodies at the edge before caching and delivering them, when the origin sends uncompressed content.

**Brotli** — A lossless compression algorithm with typically better ratios than Gzip for text content. Supported by all modern browsers. CloudFront supports Brotli compression (either from origin or applied at the edge).

**Accept-Encoding normalization** — The process by which CloudFront collapses the viewer's `Accept-Encoding` header into a small canonical set of values for the cache key, preventing cache fragmentation from minor variations in the header.

**CloudFront-specific base64** — The character encoding CloudFront requires for signatures: standard base64 with `+` → `-`, `/` → `~`, `=` → `_`.

---

## Going deeper

This rung closes the gap between "it works" and "it's production-safe." To go further:

- **Key automation**: look at managing CloudFront key pairs via AWS Secrets Manager with automatic rotation lambdas — the signing code fetches the private key at runtime, and rotation is transparent.
- **HSTS and security headers**: CloudFront Functions (from rung 8) can inject `Strict-Transport-Security`, `Content-Security-Policy`, and other security headers on every response, hardening your HTTPS setup beyond what the distribution settings alone provide.
- **Token-based access patterns**: for short-lived, high-volume signed URL generation (think: video streaming with per-user URL), evaluate signing at the Lambda@Edge level so your origin servers don't bear that CPU load.
- **Certificate monitoring**: ACM auto-renews, but distribution-level misconfigurations can block renewal. Set a CloudWatch alarm on `aws_acm_certificate` days-to-expiry (available via ACM's own metrics) so expiry is never a surprise.

**Bridge to rung 10:** You now have a gated, TLS-correct, compressed distribution — a complete production artefact. The final rung asks: how do you *know* it's working well? Rung 10 brings in CloudFront's observability stack — standard metrics, access logs, real-time logs, and Cache Statistics — and synthesizes every prior rung into a defensible architecture and a debugging runbook. It's the difference between having built a good distribution and being able to operate, diagnose, and own one.
