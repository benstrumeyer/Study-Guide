# L03 — The Perimeter: TLS, Edge, and the First Gate

## Intuition

Think about how a concert venue actually works. There's a fence around the block, a ticket check at the gate, a bag search at the door, wristbands for backstage, and a locked case for the box office cash. The gate is the first thing every attacker sees, and it's the layer most people mistake for the *whole* security model — "we checked tickets, we're covered." But the gate guard doesn't know who's allowed backstage, doesn't know which VIP badges are forged, and can't see what happens once someone's inside. The gate's job is narrow: keep out the obviously unauthorized, slow down the obviously hostile, and make sure nobody can even talk to the venue without being seen doing it.

That's the perimeter in a web system: **TLS** so nobody can read or tamper with traffic in transit, a **WAF or rate limit** so obviously malicious or abusive traffic gets slowed or blocked before it reaches your application, and a **CDN/edge layer** so you have a globally distributed front door instead of one exposed origin server. It is real security work, not theater — but it is the *first* gate, and every serious attacker knows it. TLS proves the pipe is private; it says nothing about whether the request behind it is legitimate. A WAF rule catches known bad patterns; it says nothing about a well-formed request from an authenticated user asking for someone else's data. This lesson is about building that first gate correctly, and — just as important — writing down honestly what it does *not* stop, so nobody downstream assumes the gate did their job for them.

## What's actually happening

The perimeter sits at the first **trust boundary** your traffic crosses: the moment a request leaves "the entire hostile internet" and enters "infrastructure you operate." Three distinct mechanisms live at this boundary, and they solve three different problems — conflating them is the most common mistake at this layer.

**1. TLS termination — transport confidentiality and integrity.** TLS answers "can anyone read or modify this request in flight, and am I actually talking to the server I think I am." It does not answer "should this request be allowed to do what it's asking to do." A perfectly valid TLS handshake happens on every credential-stuffing attempt, every SQL injection probe, every legitimate user request. TLS is a precondition for trust, not evidence of trustworthiness.

**2. WAF / rate limiting — edge-layer request filtering.** A Web Application Firewall pattern-matches requests against known-bad signatures (SQLi tokens, XSS payloads, path traversal sequences) and blocks or challenges them before they reach your application. Rate limiting caps how many requests a given key (IP, API key, session) can make in a window, blunting brute force, scraping, and volumetric abuse. Both are **compensating controls**: they reduce the blast radius of a bug that already exists in your app rather than fixing the bug. A WAF rule blocking `' OR 1=1--` doesn't mean your query layer is safe from injection — it means one known payload shape gets caught before it reaches the vulnerable code, if the code is in fact vulnerable, and if the attacker didn't obfuscate the payload.

**3. CDN / edge — distribution, caching, and origin shielding.** A CDN puts points-of-presence between the user and your origin server, which does three things for security: it absorbs volumetric DDoS traffic across a globally distributed network before it ever reaches your infrastructure, it can hide your true origin IP so attackers can't bypass the WAF by hitting the origin directly, and it caches responses so a flood of identical requests never even reaches your application layer. None of that inspects *authorization* — a CDN will cheerfully cache and serve a response to ten thousand people whether or not each of them was supposed to see it, which is exactly the cache-poisoning failure mode covered below.

The concept these three mechanisms exist to serve is **no-single-point-of-trust**: no one of TLS, WAF, or CDN is sufficient alone, and none of the three is sufficient in combination either. TLS can terminate at the edge and then travel in plaintext to your origin over an internal network you assumed was safe. A WAF can be bypassed with encoding tricks, HTTP request smuggling, or simply an attack shape nobody's written a rule for yet. A CDN can be routed around if your origin IP leaks. The perimeter's job is not to be unbreakable — it's to be the *first* filter, cheap to run at scale, so that the layers behind it (L04's API boundary, L05's application logic, L06's data-at-rest encryption) are dealing with a smaller, slower, more filtered stream of malicious traffic instead of the raw internet.

This is also where **client-side-controls-are-ux-not-security** (L02) meets its first real backstop. The browser-side form validation and disabled buttons from L02 are advisory; the perimeter is the first point where something is actually enforced regardless of what the client sends — but "enforced" here still only means "matches a known bad pattern" or "exceeds a request count," not "is authorized." That distinction is the whole reason L04 through L06 have to exist.

## The workflow

Building the perimeter is the same shape whether you're on AWS, Cloudflare, or a bare nginx box: terminate TLS, add a filtering/rate-limiting rule, put a distribution/edge layer in front, and lock the origin down so it can't be reached any other way.

**Step 1 — Get a certificate and decide where TLS terminates.**
Use a managed certificate authority (ACM, Let's Encrypt via cert-manager) rather than hand-rolled certs — expiry and rotation are the #1 perimeter failure mode (see Pitfalls). Decide explicitly: does TLS terminate at the CDN edge, at a load balancer, or at the application server itself? Each hop after termination that isn't re-encrypted is plaintext, so know exactly where the "TLS ends" line is and whether anything crosses a network you don't fully trust after that line.

**Step 2 — Put a WAF or rate-limit rule in front of the origin.**
Start with managed rule sets (OWASP Core Rule Set on AWS WAF/Cloudflare/ModSecurity) for known attack signatures, then add at least one rate-based rule scoped to your actual risk — login endpoints and password reset endpoints get tighter limits than a public marketing page.

**Step 3 — Put a CDN/edge layer in front of the WAF+origin, and lock the origin down.**
Configure the CDN to be the *only* path to your origin: origin access control/signing, security-group rules that only allow the CDN's IP ranges, or a shared secret header the origin rejects requests without. If the origin is reachable directly, the WAF and CDN are decorative.

**Step 4 — Verify the chain end to end**, not just that each piece is "on": prove TLS actually terminates where you think, prove the WAF rule actually fires on a test payload, prove the origin actually refuses direct traffic.

## Produce the artifact

Below is a minimal but real perimeter config — TLS termination, one WAF rate-based rule, and one CDN/edge rule — expressed as Terraform against an AWS-shaped stack (CloudFront + WAF + ALB + ACM). The pattern maps directly onto Cloudflare (Page Rules/WAF custom rules) or nginx + cert-manager + a rate-limit zone if that's your stack.

```hcl
# --- 1. TLS termination: ACM cert + HTTPS listener on the ALB ---
resource "aws_acm_certificate" "app" {
  domain_name       = "api.example.com"
  validation_method = "DNS"
}

resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.app.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"  # no TLS 1.0/1.1
  certificate_arn   = aws_acm_certificate.app.arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}

# Redirect all plaintext traffic — never silently accept HTTP
resource "aws_lb_listener" "http_redirect" {
  load_balancer_arn = aws_lb.app.arn
  port              = 80
  protocol          = "HTTP"
  default_action {
    type = "redirect"
    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}

# --- 2. WAF: one rate-based rule on the auth endpoint ---
resource "aws_wafv2_web_acl" "edge" {
  name  = "app-edge-waf"
  scope = "CLOUDFRONT"

  default_action { allow {} }

  rule {
    name     = "rate-limit-login"
    priority = 1
    action { block {} }

    statement {
      rate_based_statement {
        limit              = 100          # requests per 5-min window per IP
        aggregate_key_type = "IP"
        scope_down_statement {
          byte_match_statement {
            search_string         = "/api/auth/login"
            positional_constraint = "STARTS_WITH"
            field_to_match { uri_path {} }
            text_transformation {
              priority = 0
              type     = "NONE"
            }
          }
        }
      }
    }

    visibility_config {
      cloudwatch_metrics_enabled = true
      metric_name                = "rate-limit-login"
      sampled_requests_enabled   = true
    }
  }

  visibility_config {
    cloudwatch_metrics_enabled = true
    metric_name                = "app-edge-waf"
    sampled_requests_enabled   = true
  }
}

# --- 3. CDN/edge: CloudFront distribution, origin locked to CDN only ---
resource "aws_cloudfront_distribution" "edge" {
  enabled             = true
  web_acl_id          = aws_wafv2_web_acl.edge.arn
  default_root_object = "index.html"

  origin {
    domain_name = aws_lb.app.dns_name
    origin_id    = "app-origin"

    custom_header {
      # Origin only accepts traffic carrying this secret — direct hits
      # to the ALB without it get rejected at the app layer.
      name  = "X-Origin-Verify"
      value = var.origin_shared_secret
    }
    custom_origin_config {
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]
    }
  }

  default_cache_behavior {
    target_origin_id       = "app-origin"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods          = ["GET", "HEAD"]
    forwarded_values {
      query_string = true
      headers      = ["Authorization"]  # don't cache across auth identities
      cookies { forward = "all" }
    }
  }

  restrictions {
    geo_restriction { restriction_type = "none" }
  }

  viewer_certificate {
    acm_certificate_arn      = aws_acm_certificate.app.arn
    ssl_support_method       = "sni-only"
    minimum_protocol_version = "TLSv1.2_2021"
  }
}
```

**The written note (the artifact's second half).** This is the part teams skip, and it's the point of the lesson: write down, next to the config, exactly what a request still has to survive after clearing this gate.

> A request that passes TLS, the WAF rate rule, and the CDN still arrives at the load balancer with **zero authorization applied**. It still has to:
> 1. Present a valid session/token that the API layer verifies on *every* call, not just the first (L04 — the API boundary re-checks identity at each hop, including internal service-to-service calls the edge never sees).
> 2. Pass an authorization check for the *specific* resource it's requesting — the WAF has no concept of "is this user allowed to see order #4471"; only application code does (L05).
> 3. Pass schema/business-rule validation inside the handler — the WAF blocks *known* injection shapes, not *logically* invalid requests, e.g. a legitimately-formatted request to refund an order twice.
> 4. Hit a database where even a successful authz bypass is bounded by least-privilege credentials and encryption at rest (L06) — so a compromised app server doesn't hand over the whole database.
> 5. Be visible: any of the above failing silently should generate a signal an on-call human can see (L09), because the perimeter's logs alone ("WAF allowed it, TLS was valid") will look completely clean for an attack that succeeded three layers deeper.
>
> In short: this layer proves the request is encrypted, isn't an obviously-known attack pattern, and isn't part of an obvious flood. It proves nothing about *who* is asking or *whether they're allowed to ask for this*.

```mermaid
sequenceDiagram
    participant Client
    participant CDN as CDN/Edge
    participant WAF
    participant Origin as Origin (ALB)
    participant API as API Boundary

    Client->>CDN: HTTPS request, TLS terminates here
    CDN->>WAF: forward request
    WAF->>WAF: pattern match against rule set
    WAF->>Origin: forward, origin locked to CDN-only traffic
    Origin->>API: forward to first internal service
    API->>API: re-check authn, authz, schema, L04
    Note over API: clearing the perimeter proved encryption<br/>and no known-bad pattern, nothing about who is asking
```

*A request that clears TLS, the WAF, and the CDN still arrives at the API boundary with zero authorization applied.*

## Pitfalls

| Failure mode | What it looks like | Why it happens |
|---|---|---|
| **The Silent Cert Expiry** | Site goes down with a browser TLS warning at 3am, on-call scrambling | Cert renewal wasn't automated, or automation had no alert on failure — nobody watches an expiry date that's 90 days out until it's zero |
| **TLS Termination ≠ End-to-End Encryption** | Edge shows all-green TLS dashboards while traffic between LB and app servers, or app and DB, is plaintext on the internal network | Teams treat "TLS is on" as one fact instead of asking "TLS *where*, and what happens after it ends" |
| **The Origin Backdoor** | WAF blocks the attack at the CDN, but the same attack succeeds by hitting the origin's IP or hostname directly | Origin wasn't locked to CDN-only traffic (no security-group restriction, no shared-secret header, no mTLS) — the front door is guarded, the back door is wide open |
| **The Distributed Bypass** | Rate limit is set per-IP and holds fine in testing, then a credential-stuffing botnet spreads the same attack across thousands of IPs and stays under the per-IP threshold the whole time | Rate limiting keyed on a single dimension (IP) is trivially defeated by anyone with more IPs than you have limit headroom; needs layering with account-level and behavioral signals |
| **Cache Poisoning via Unkeyed Header** | User A requests a page, CDN caches the response, User B — with a different auth cookie — gets served User A's cached, personalized response | Cache key doesn't include a header/cookie the response actually varies on (classic: caching by URL only when the response differs by `Authorization` or `Host`) |
| **The WAF Rule Nobody Owns** | A rule blocks a legitimate customer integration, someone disables the whole WAF "temporarily" to unblock them, and it stays off for 8 months | WAF rules shipped without an owner, a tuning process, or false-positive triage — the fastest fix under pressure is "turn it off," and turning it back on requires effort nobody schedules |
| **"We Have a WAF, We're Covered"** | A SQL injection vulnerable query ships to production because "the WAF will catch it" | Perimeter treated as a substitute for parameterized queries/input validation instead of a second, independent layer — this is exactly the **no-single-point-of-trust** violation this lesson exists to prevent |
| **TLS Downgrade Left Enabled** | `ssl_policy`/config still permits TLS 1.0/1.1 or weak ciphers for "legacy client compatibility" that nobody's confirmed still exists | Default configs are permissive by default; nobody revisits the policy once it's set at launch |
| **Rate Limit Too Coarse to Matter** | Global rate limit of 10,000 req/min per IP "stops abuse" but a credential-stuffing attack only needs 50 attempts against one high-value account | Rate limits sized for infra protection (don't fall over) instead of abuse protection (don't let 50 password guesses through) — these need different thresholds on different endpoints |

## Terms used

- **trust-boundary** — the exact point where a request crosses from one zone of trust to another and must be re-checked. The perimeter is the *first* trust boundary (public internet → your infrastructure), not the only one; L04 covers the trust boundaries *inside* your infrastructure.
- **perimeter-controls-edge-and-transport** — TLS, WAF, CDN, and rate limiting operating at the network/transport edge, before a request reaches application code. Cheap to run at scale, blind to authorization and business logic.
- **no-single-point-of-trust** — every layer must assume every other layer can fail or be bypassed. Concretely here: assume the WAF misses something, assume the CDN gets bypassed, assume TLS terminates somewhere you didn't expect — and build the next layer as if the perimeter wasn't there.
- **structural-vs-compensating-controls** — a WAF rule is compensating (it limits damage from a bug that still exists); TLS with a locked-down origin is closer to structural (it removes an entire attack path — unencrypted MITM, direct-origin access — by construction). Knowing which kind each perimeter control is tells you what it actually buys you.
- **client-side-controls-are-ux-not-security** — carried over from L02: nothing enforced in the browser is trustworthy. The perimeter is the first point of *real* enforcement the client can't opt out of, but "real enforcement" here still tops out at pattern-matching and rate counting, not authorization.
- **boundary-enforcement-at-every-hop** (previewed, fully covered in L04) — the principle that the perimeter's trust boundary is not the *last* one; every internal service call is its own boundary and needs its own re-check, because the perimeter never sees internal traffic at all.

## Going deeper

- **Sibling lessons**: [L01 — One Control, One Breach](./L01-one-control-one-breach.md) for why no single layer, including this one, is ever enough on its own. [L02 — Never Trust the Client](./L02-never-trust-the-client.md) for the layer this one sits directly behind. [L04 — The API Boundary](./L04-the-api-boundary.md) for what happens the instant a request clears the perimeter and hits your actual services — read this one next, it's the direct continuation of the written note above. [L06 — Data at Rest](./L06-data-at-rest-last-line.md) and [L07 — Infra and the Network](./L07-infra-network-blast-radius.md) for how the "origin lockdown" idea in this lesson (CDN-only access, security groups) generalizes into full network segmentation.
- **Corpus guides**: `../security-headers/_index.md` for the response-header controls (HSTS, CSP) that pair with TLS termination and belong at this same layer. `../cloudfront/_index.md` and `../aws/_index.md` for the concrete CDN/edge mechanics behind the Terraform above. `../networking/_index.md` for the transport-layer fundamentals TLS sits on top of. `../terraform/_index.md` for treating perimeter config as versioned infrastructure rather than a console click nobody remembers making. `../owasp-top-10/_index.md`, specifically A05 (Security Misconfiguration) and the injection categories the WAF's managed rule sets target.
