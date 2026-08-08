# L07 — ACME and Automation: Let's Encrypt and Auto-Renewal Pipelines

## Intuition

Every PKI horror story from L05 has the same shape: a human was supposed to do something on a schedule, and didn't. Someone downloaded a `.pem`, uploaded it to a load balancer, and put "renew cert" on a calendar. Ninety days (or a year, or three years) later that reminder was buried under sprint planning, the person who set it left the company, or the ticket got triaged as "not urgent" one too many times. The outage that follows is never a hard technical problem — it's a scheduling problem that got treated like a one-time task.

ACME (Automated Certificate Management Environment, RFC 8555) exists to delete the human from that loop. It's not a smarter certificate — it's a protocol: a fixed, machine-executable sequence of HTTP requests that proves domain control and produces a signed certificate, with no forms, no email verification, no human clicking "approve" in a CA's web portal. Once issuance is a protocol instead of a workflow, renewal stops being a task someone owns and becomes a cron job that runs whether or not anyone remembers it exists.

The mental model: DV certificate issuance was always mechanical underneath — a CA checking "does this requester control the domain" and then signing a CSR. ACME just formalizes that mechanical check into an API a script can call every night. Let's Encrypt didn't just make certificates free; it made this protocol the default path, and in doing so made "my cert expired" an embarrassing, self-inflicted outage rather than an inevitable cost of doing business.

## What's actually happening

ACME is a state machine driven over HTTPS with JSON messages, each signed with the client's account key using JWS (JSON Web Signature) so the CA can verify every request came from the account holder. Every ACME client starts the same way: fetch the CA's **directory** — a single well-known JSON document (e.g. `https://acme-v02.api.letsencrypt.org/directory`) that maps abstract resource names (`newAccount`, `newOrder`, `newNonce`, `revokeCert`, and a `meta` block with the CA's terms-of-service URL) to the concrete endpoint URLs for that CA. This is why the same client code works against Let's Encrypt, ZeroSSL, Google Trust Services, or a self-hosted `step-ca` — the directory is the level of indirection that keeps the protocol CA-agnostic. Nothing about ACME is Let's-Encrypt-specific; Let's Encrypt is just the CA that made it the default.

The five resources that matter:

**1. Account.** The client generates a key pair (this key represents the *account*, not the certificate) and registers it with the CA via `newAccount`. No email/password — possession of the private key *is* the authentication.

**2. Order.** The client tells the CA "I want a certificate for these domains" via `newOrder`, listing one or more `identifiers` (domain names, including wildcards like `*.example.com`). The CA responds with an order object in `pending` state and a list of authorization URLs — one per domain.

**3. Authorization.** For each domain in the order, the client fetches an authorization object. It lists one or more acceptable **challenges** — different ways to prove control of that specific domain. The client picks one, completes it, and tells the CA to check.

**4. Challenge.** This is the actual proof-of-control step (detailed below). The CA polls or is notified, fetches evidence from the domain, and marks the authorization `valid` or `invalid`.

**5. Finalize.** Once every authorization on the order is `valid`, the client submits a CSR (the same DV request you built by hand in L03, just POSTed instead of pasted into a portal) to the order's `finalize` URL. The CA signs it and the order moves to `valid`, exposing a `certificate` URL the client downloads.

```mermaid
sequenceDiagram
    participant Client
    participant CA
    participant Target as Domain host

    Client->>CA: newAccount, register account key
    Client->>CA: newOrder, list of domain identifiers
    CA-->>Client: Order pending, authorization URLs
    Client->>CA: Fetch authorization, get challenge options
    Client->>Target: Publish challenge response
    Client->>CA: Notify challenge ready
    CA->>Target: Fetch challenge response independently
    Target-->>CA: Challenge value
    CA-->>Client: Authorization valid
    Client->>CA: Finalize with CSR
    CA-->>Client: Certificate URL
    Client->>CA: Download certificate
```
*The CA always fetches the challenge from its own vantage point on the public internet — it never takes the client's word that the proof was published.*

Concretely, a slice of the exchange looks like this (simplified, headers omitted):

```
POST /acme/new-order  (signed with account key)
{
  "identifiers": [
    { "type": "dns", "value": "app.example.com" },
    { "type": "dns", "value": "api.example.com" }
  ]
}

201 Created
{
  "status": "pending",
  "authorizations": [
    "https://acme.example-ca.org/authz/9f8a...",
    "https://acme.example-ca.org/authz/2b71..."
  ],
  "finalize": "https://acme.example-ca.org/order/f00d.../finalize"
}
```

Fetching an authorization returns the menu of challenges for that one domain:

```
GET /authz/9f8a...
{
  "identifier": { "type": "dns", "value": "app.example.com" },
  "status": "pending",
  "challenges": [
    { "type": "http-01", "url": ".../chall/aa11", "token": "LoqXcYV8..." },
    { "type": "dns-01",  "url": ".../chall/bb22", "token": "LoqXcYV8..." }
  ]
}
```

The client computes a **key authorization** — `token + "." + base64url(SHA-256(account public key))` — and publishes it wherever the chosen challenge requires. It then POSTs to the challenge's `url` telling the CA "go check." The CA's validation server makes an outbound request (or DNS lookup) from the *public internet*, independent of the client, which is the actual security property: the CA is verifying control from its own vantage point, not trusting the client's say-so.

Every request is wrapped in a JWS signed by the account key and includes a fresh **nonce** (fetched from the CA's `newNonce` endpoint or a prior response header) to prevent replay. This is why ACME client libraries exist instead of everyone hand-rolling curl scripts — the state machine and signing are fiddly to get right, even though the concepts are simple.

After validation, the client polls the order until it leaves `pending`:

```
GET /order/f00d...
{ "status": "ready" }        # all authorizations valid, waiting for finalize

POST /order/f00d.../finalize
{ "csr": "MIICljCCAX4CAQAwFjEUMBIGA1UEAww..." }   # base64url DER CSR

GET /order/f00d...
{ "status": "valid", "certificate": "https://acme.example-ca.org/cert/8899..." }

GET /cert/8899...
-----BEGIN CERTIFICATE-----
...leaf cert, then the intermediate chain, concatenated...
-----END CERTIFICATE-----
```

If any authorization fails, the order status becomes `invalid` and the whole order is dead — there's no partial success across a multi-domain order. This is the practical reason multi-SAN orders across unrelated failure domains (say, a wildcard on one DNS provider and a plain domain proxied through a different CDN) are riskier to bundle: one flaky challenge blocks renewal of names that had no problem at all. Splitting unrelated domains into separate orders trades a little orchestration complexity for blast-radius isolation.

## The workflow

**Step 1 — Choose the challenge type per domain.** This is the one decision that shapes the rest of the pipeline, so it deserves a table:

| Challenge | Proves control by | Requires | Wildcard support | Typical fit |
|---|---|---|---|---|
| **HTTP-01** | Serving a file at `http://<domain>/.well-known/acme-challenge/<token>` | Port 80 reachable from the public internet, on the exact host | No | Single public web servers, simple fleets behind a shared LB with challenge-forwarding |
| **DNS-01** | Publishing a `TXT` record at `_acme-challenge.<domain>` | API access to the authoritative DNS zone | Yes — only method that supports wildcards | Wildcard certs, internal/non-web services, hosts with no inbound HTTP, multi-CDN setups |
| **TLS-ALPN-01** | Responding to a TLS handshake on port 443 with a special self-signed cert containing the challenge in an extension | Port 443 reachable, control over what the TLS layer (not the app) responds with | No | Single reverse proxy terminating TLS where you can't touch port 80, non-web TLS services (e.g., raw TLS/SMTP) |

Rule of thumb: if any domain in the request is a wildcard, you're doing DNS-01 for that domain — it's the only option. If your renewal automation runs somewhere with no public HTTP exposure (internal service, air-gapped-from-inbound host), DNS-01 or TLS-ALPN-01 are your only choices since HTTP-01 needs a live public listener at issuance time. If you already have infrastructure-as-code control over your DNS provider's API (Route53, Cloudflare, etc.), DNS-01 is usually the better *default* even for non-wildcard domains, because it doesn't require your renewal box to also be a reachable web server.

**Step 2 — Account setup.** One-time: generate an account key, register it with the CA. Most clients (certbot, acme.sh) do this transparently on first run and cache the key locally (e.g., `/etc/letsencrypt/accounts/`).

**Step 3 — Order and authorize.** The client requests an order for the domain set, gets back one authorization per domain, and for each one, publishes the proof (HTTP file, DNS TXT record, or ALPN response) and notifies the CA to validate.

**Step 4 — Finalize and download.** Once all authorizations are `valid`, submit the CSR, poll until the order is `valid`, download the leaf cert plus the intermediate chain (see L02).

**Step 5 — Install and reload.** Copy/symlink the new cert+key where the service reads them, then trigger a **reload**, not a restart (detailed in Pitfalls).

**Step 6 — Automate the schedule.** This is where certbot / acme.sh / cert-manager differ:

| Tool | Trigger model | Runtime dependency | Natural fit |
|---|---|---|---|
| certbot | systemd timer / cron running `certbot renew` | Python + package manager | Traditional Linux VMs, single-box web servers, teams already on Debian/RHEL package tooling |
| acme.sh | cron running the script directly | None — POSIX shell | Minimal/embedded hosts, containers where adding a Python runtime is unwelcome, fleets managed by config-management (Ansible/Salt) pushing a single script |
| cert-manager | Kubernetes controller reconciliation loop | Runs *inside* the cluster it serves | Any k8s-native deployment — the moment you're on k8s, fighting the reconciliation model with an external cron job is working against the platform |

None of the three talk to each other or share state — picking one per environment (not per team preference) avoids the worst failure mode in this space: two different tools independently trying to manage the same certificate on the same host, each unaware of the other's renewal attempts and hooks.

- **certbot** (Python, EFF-maintained): installs a systemd timer (`certbot.timer`, usually twice daily) that runs `certbot renew`, which checks every managed cert and only actually renews ones within its renewal window (default: 30 days before expiry). Supports plugin-based challenge completion (`--nginx`, `--dns-route53`, `--dns-cloudflare`, `--manual` with hooks).
  ```
  certbot certonly \
    --dns-cloudflare \
    --dns-cloudflare-credentials /etc/letsencrypt/cloudflare.ini \
    -d 'app.example.com' -d 'api.example.com' -d '*.internal.example.com' \
    --deploy-hook "systemctl reload nginx"
  ```
- **acme.sh** (pure shell, no runtime dependency): similar model, cron-driven, with `--issue --dns dns_cf` style flags and a `--reloadcmd` for the post-issuance hook. Popular where you don't want a Python dependency on minimal hosts.
  ```
  acme.sh --issue --dns dns_cf -d app.example.com -d api.example.com \
    --reloadcmd "systemctl reload nginx"
  ```
- **cert-manager** (Kubernetes controller): instead of a cron job, you declare desired state as a CRD, and a controller reconciles it continuously, re-issuing automatically as expiry approaches and injecting the result into a `Secret` that pods mount.
  ```yaml
  apiVersion: cert-manager.io/v1
  kind: Certificate
  metadata:
    name: app-example-com
    namespace: web
  spec:
    secretName: app-example-com-tls
    dnsNames:
      - app.example.com
      - "*.internal.example.com"
    issuerRef:
      name: letsencrypt-prod
      kind: ClusterIssuer
    renewBefore: 720h   # renew when 30 days remain (cert is 90d)
  ```
  cert-manager's model maps cleanly onto k8s's declarative, reconciliation-loop philosophy: you never imperatively "renew," you just describe the certificate you want and the controller keeps it true, restarting the ACME dance automatically when the `renewBefore` window is crossed.

**Step 7 — Renewal cadence.** Let's Encrypt certs are valid 90 days. Every mainstream tool defaults to attempting renewal around **30 days before expiry** (i.e., at the two-thirds-life mark), not at day 89. That buffer isn't arbitrary — it's runway to retry across multiple failures (rate limits, transient DNS issues, a broken deploy hook) before the old cert actually expires. Running the renewal *check* daily (or twice daily) costs nothing since the client no-ops if nothing is due; the value is in catching a stuck renewal early enough to fix it by hand.

Newer clients also support **ARI (ACME Renewal Info)**, an extension where the CA itself tells the client the recommended renewal window in the order response, instead of the client guessing a fixed offset. This matters more as CAs experiment with shorter-lived certs (Let's Encrypt has piloted 6-day certificate profiles) — a hardcoded "30 days before expiry" rule breaks outright against a 6-day cert, while ARI-aware clients adapt automatically. Don't build a renewal pipeline that hardcodes the 90-day assumption anywhere it doesn't have to.

## Produce the artifact

**Scenario:** A service exposed as `app.example.com`, `api.example.com`, and per-customer subdomains under `*.tenants.example.com`, running on a small fleet of VMs behind an internal load balancer (not Kubernetes). DNS is hosted on Cloudflare with API access.

**Chosen challenge type: DNS-01, uniformly across all names.**
Rationale: the wildcard (`*.tenants.example.com`) forces DNS-01 for that name regardless — HTTP-01 can't do wildcards, full stop. Rather than run two challenge mechanisms (HTTP-01 for the two apex-style names, DNS-01 for the wildcard), standardize on DNS-01 everywhere. That means the renewal box needs zero public HTTP exposure, order/authorization/challenge all happen over an outbound API call to Cloudflare, and adding a new subdomain later never requires opening a new inbound port. The one dependency this creates — Cloudflare API availability during renewal — is acceptable since Cloudflare is already load-bearing for DNS resolution of these names.

**Automation tool: acme.sh**, run from a single dedicated "cert authority" VM (not one of the app servers), with the `dns_cf` DNS API hook and Cloudflare API token (scoped to DNS-edit-only on the `example.com` zone, stored per L(secrets-management)) in an env file with `0400` permissions.

```
acme.sh --issue --dns dns_cf \
  -d app.example.com -d api.example.com -d '*.tenants.example.com' \
  --renew-hook "/usr/local/bin/deploy-and-reload.sh"
```

`deploy-and-reload.sh` rsyncs the renewed fullchain+key to each app VM over an internal-only channel and runs `nginx -s reload` (or `systemctl reload nginx`) remotely — never `restart`.

**Renewal cadence:** acme.sh's cron entry runs daily at 03:00 local; the tool's internal logic only actually attempts a renewal once the cert is within 30 days of its 90-day expiry, so most days it's a fast no-op. This gives ~30 days of retry runway per cert.

**Failure-and-alert path — two consecutive failures:**

| Attempt | Outcome | Action |
|---|---|---|
| Daily cron, day N | Renewal fails (any reason) | Log to a monitored file; increment a per-domain failure counter in a small state file (`/var/lib/acme-state/<domain>.fails`) |
| Day N+1 | Renewal fails again for the *same domain* (2nd consecutive failure) | Fire a page (not just a Slack message) to on-call via the existing alerting pipeline (see L(incident-response)); include the domain, days-until-expiry, and last error from the ACME client log |
| Day N+1 onward | Any success | Reset the failure counter to zero; no alert |
| Days-to-expiry < 14 with an active failure streak | — | Escalate severity — this is now an imminent-outage page, not a "look into it during business hours" one |

The two-strikes threshold exists specifically to avoid alert fatigue from single transient blips (a five-minute Cloudflare API hiccup shouldn't page anyone at 3am), while still giving ~28 days of margin before the *third* week of silence would actually risk expiry. A daily dashboard also tracks days-to-expiry for every managed cert, independent of the pass/fail counter, as a backstop against the automation itself silently dying (cron daemon down, VM decommissioned and nobody moved the job) — because "the retry logic works great" is no defense against "the retry logic never runs."

## Pitfalls

- **CAA records blocking issuance.** If the zone has a `CAA` record restricting which CAs may issue for it (e.g., `CAA 0 issue "digicert.com"`), and Let's Encrypt (`letsencrypt.org`) isn't listed, every ACME order fails validation with a CAA-denial error that looks nothing like a challenge problem. Check `dig CAA example.com` before debugging challenge mechanics.
- **DNS-01 propagation race.** The client publishes the TXT record, then immediately tells the CA to validate — but if the authoritative nameserver hasn't propagated yet (or a low-TTL cached negative lookup is still in a resolver), validation fails. Good clients (acme.sh, cert-manager) wait/poll for the record to be resolvable before triggering validation; naive manual scripts that don't add this wait are a classic source of flaky renewals.
- **HTTP-01 behind a load balancer without shared challenge storage.** If challenge requests to `/.well-known/acme-challenge/*` can land on any of N backend servers round-robin, but only the one server that requested the challenge has the token file, validation fails intermittently depending on which backend the CA's request hits. Fix: route that path to a shared store (shared filesystem, or a small central "challenge responder" service) or just move to DNS-01.
- **Staging vs. production rate limits.** Let's Encrypt's production API enforces limits like 50 certificates per registered domain per week and a failed-validation limit per account/hostname per hour. Iterating on a new automation script against production quickly burns through those limits and locks you out for a week. Always develop and test against the **staging environment** (`acme-staging-v02.api.letsencrypt.org`), which issues untrusted-but-functionally-identical certs with much higher limits, and only point at production once the pipeline is proven.
- **Reload-not-restart.** A full service restart drops in-flight connections and re-reads config from scratch — expensive and disruptive for something that should be invisible. `nginx -s reload`, `systemctl reload haproxy`, or an equivalent SIGHUP-style hot reload swaps the TLS context without dropping the listener. Deploy hooks that call `restart` "because it's simpler" turn a zero-downtime renewal into a self-inflicted, recurring mini-outage every 60-ish days.
- **Single point of failure in the renewal box.** If exactly one VM runs the ACME client and it gets decommissioned, replaced, or has disk fill up, certs silently stop renewing with no immediate symptom — until 90 days later. Treat the renewal automation itself as a monitored service, not a "set it and forget it" cron job (see the dashboard in Produce the Artifact).
- **Certificate Transparency surprises.** Every publicly-trusted cert Let's Encrypt issues is logged to public CT logs (see L(revocation-crl-ocsp-stapling) for the trust mechanics) — including for subdomains you didn't intend to advertise, like `internal-admin.example.com`. If that name shouldn't be discoverable, don't request a publicly-trusted cert for it; use an internal CA (L09) instead.
- **Wildcard scope confusion.** `*.example.com` covers `foo.example.com` but *not* the bare apex `example.com`, and not `foo.bar.example.com`. Teams frequently assume the wildcard is broader than it is and get a hostname-mismatch failure (L04) on the apex domain until they add it as a second SAN explicitly.
- **Clock skew.** ACME validation and JWS signing both involve time-sensitive checks (nonce freshness, cert `notBefore`). A renewal box with a badly drifted clock produces confusing signature/nonce errors that have nothing to do with certificates — check NTP health first if errors look like protocol-level rejections rather than validation failures.
- **World-readable private keys post-renewal.** Deploy hooks that `cp` the renewed key into place sometimes don't preserve the restrictive permissions (`0600`) the original had, especially when scripted with a generic file-sync tool. Always verify permissions in the deploy hook itself, not just at initial setup.

## Terms used

- **ACME (Automated Certificate Management Environment)** — RFC 8555 protocol for automated domain-validated certificate issuance and renewal.
- **Account key** — the key pair identifying the ACME client to the CA; separate from the certificate's own key pair.
- **Order** — an ACME request for a certificate covering one or more domain identifiers.
- **Authorization** — the CA's per-domain record of "here's how you can prove you control this name," resolved by completing a challenge.
- **Challenge** — the specific proof-of-control mechanism (HTTP-01, DNS-01, TLS-ALPN-01).
- **Key authorization** — the token + account-key-thumbprint string the client publishes to satisfy a challenge.
- **JWS (JSON Web Signature)** — the signature format wrapping every ACME request, proving it came from the account key holder.
- **Nonce** — a single-use value included in each signed request to prevent replay attacks.
- **CAA (Certification Authority Authorization)** — a DNS record type restricting which CAs may legally issue certs for a domain.
- **Rate limit (Let's Encrypt)** — per-domain and per-account caps (e.g., certs/week, failed validations/hour) that make hammering the production API during development a self-inflicted lockout.
- **Staging environment** — a parallel Let's Encrypt API issuing untrusted test certs with much higher rate limits, for pipeline development.
- **Reload vs. restart** — reload hot-swaps config/certs without dropping the listening socket; restart tears down and rebuilds it, dropping in-flight connections.
- **ARI (ACME Renewal Info)** — a newer ACME extension letting the CA suggest an optimal renewal window to the client, instead of the client guessing a fixed days-before-expiry threshold.

## Going deeper

- L05 (`./L05-expiry-and-rotation.md`) is the "why this matters" companion — read it first if the outage framing here needs more grounding.
- L06 (`./L06-revocation-crl-ocsp-stapling.md`) explains why short validity windows (which ACME automation makes tolerable) are displacing revocation as the primary remediation path.
- L08 (`./L08-mtls-service-identity.md`) covers automating *internal* cert issuance for service identity — same automation instincts, private CA instead of a public ACME CA.
- L09 (`./L09-private-ca-hsms.md`) is where you land when public ACME (Let's Encrypt) isn't the right trust anchor — e.g., internal-only names, or you need OV/EV assurance ACME's DV model doesn't provide.
- L10 (`./L10-build-vs-buy-incident-response.md`) frames the org-wide version of this decision: which teams run their own ACME clients vs. a centralized cert-issuance service, and what the incident runbook looks like when renewal automation itself is the thing that broke.
- `../supply-chain-security/_index.md` — the ACME account key and any DNS API tokens used for DNS-01 are themselves supply-chain-critical secrets; treat their storage and rotation with the same rigor as build credentials.
- `../secrets-management/_index.md` — where the Cloudflare/Route53 API tokens and ACME account keys used in this pipeline should actually live (not in a shell script's plaintext env file, despite the simplified examples above).
- `../kubernetes/_index.md` — for the cert-manager path, the full picture of `Issuer`/`ClusterIssuer`, `Certificate` CRDs, and how the resulting `Secret` gets consumed by Ingress resources.
- `../incident-response/_index.md` — the alerting/on-call mechanics referenced in the failure-and-alert path above.
- Worth reading directly from the source: RFC 8555 (the ACME spec itself is unusually readable for an RFC) and Let's Encrypt's published rate limit and integration guide pages, since both evolve — currently Let's Encrypt is expanding short-lived (6-day) certificate profiles, which will push renewal cadence even tighter than the 90-day default described here.
