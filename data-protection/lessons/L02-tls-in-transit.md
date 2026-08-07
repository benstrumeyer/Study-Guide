# L02 — TLS and Encryption in Transit

## Intuition

Picture a sealed envelope handed through a relay of couriers between you and a warehouse. You seal it, courier #1 carries it to a sorting depot, opens it, reads the address, puts the contents in a *new* envelope, and hands it to courier #2, who does the same thing again before it reaches the warehouse loading dock — and from the loading dock to the shelf where the item actually lives, someone just walks it over unsealed because "it's inside the building, who's going to look."

That's TLS in a real system. "The connection is encrypted" is a claim about one leg of a relay, not a property of the whole journey. Every hop — browser to CDN, CDN to load balancer, load balancer to app server, app server to auth service, app server to database, app server to a third-party API, app server to the log shipper — is a separate decision about whether encryption exists on that specific wire, and whether the two ends are proving who they are or just scrambling bytes.

The two things people conflate constantly:
- **Confidentiality** (nobody can read the bytes on the wire) — this is what most people mean by "TLS."
- **Authentication** (the other end is who it claims to be, cryptographically, not just "it responded on the expected port") — this is what a *validated* certificate chain and mTLS actually buy you, and it's the part people skip when they wire up internal services in a hurry.

You can have encryption without authentication (a self-signed cert with validation disabled — scrambled bytes going to an attacker-in-the-middle who happily re-encrypts). You can have TLS on the edge and nothing behind it. The honest posture is to trace one real request hop by hop and write down, for each leg, "encrypted? authenticated? both directions?" — not to trust the padlock icon as a summary of the whole path.

## What's actually happening

**The TLS handshake.** Before any application data moves, client and server negotiate a shared secret and prove identity (usually just server identity; mTLS proves both). TLS 1.2 is a 2-round-trip handshake: `ClientHello` → `ServerHello, Certificate, ServerKeyExchange, ServerHelloDone` → `ClientKeyExchange, ChangeCipherSpec, Finished` → `ChangeCipherSpec, Finished`. TLS 1.3 collapses this to 1 round trip by having the client guess a key-exchange group in its first message (`ClientHello` with a `key_share`) so the server can usually respond with everything — cert, verification, and a derived key — in one flight. TLS 1.3 also removed static RSA key exchange entirely, so every TLS 1.3 handshake gets forward secrecy by construction (more on that below).

**Certificate chain of trust (PKI in miniature).** Your server holds a *leaf certificate* — a public key plus identity claims ("I am api.example.com"), signed by a Certificate Authority (CA). The CA doesn't sign directly with the key everyone trusts; it signs with an *intermediate* CA key, and that intermediate's certificate is itself signed by a *root* CA whose public key is baked into your OS/browser trust store. The server sends the leaf + intermediate(s) during the handshake (never the root — the client already has it). The client walks the chain: does the leaf's signature verify against the intermediate's public key, does the intermediate's signature verify against a root I already trust, is every cert in the chain within its validity window, does the leaf's SAN (Subject Alternative Name) list include the hostname I dialed? If all of that holds, the client trusts the leaf's public key belongs to that hostname — and the key exchange that follows proves the server actually *holds* the matching private key.

Public CAs today issue leaf certs with short lifetimes on purpose — Let's Encrypt certs are 90 days — specifically to force automation (ACME protocol, RFC 8555: your server proves control of the domain via an `http-01` or `dns-01` challenge, gets a cert, and a cron/systemd-timer renews it well before expiry). Certificate Transparency (CT) logs are mandatory for public trust since ~2018: every publicly trusted cert gets logged to append-only public logs, so mis-issuance is detectable.

**mTLS (mutual TLS).** Normal TLS only authenticates the server. mTLS adds a client certificate: the client also presents a cert during the handshake, and the server validates it the same way the client validated the server's. This is how service meshes (Istio, Linkerd) authenticate service-to-service calls without a shared secret or bearer token — each workload gets a short-lived certificate (often via SPIFFE/SPIRE identities, rotated every few hours) instead of a long-lived API key that can leak. It's also how B2B partner APIs and Zero Trust architectures (Google's BeyondCorp model) authenticate machines/devices as a first-class identity, separate from the human or service account acting through them.

**TLS termination points — where the encryption actually stops.** This is the crux of the "honest audit" this lesson is about. TLS is not one continuous tunnel from browser to database; it's terminated and (maybe) re-established at every hop that needs to *read* the traffic to do its job:

- A CDN/edge (Cloudflare, Fastly, CloudFront) terminates the client's TLS connection to do caching, WAF inspection, and routing — then either re-encrypts to your origin (recommended: "Full (Strict)" mode) or passes plaintext HTTP to origin (common default misconfiguration).
- A load balancer (ALB/NLB/nginx) terminates HTTPS on its listener to inspect headers, do path routing, or attach a WAF — then forwards to backend targets over HTTP unless you explicitly configure an HTTPS target group.
- The app server calls internal services — auth, billing, search — over the network. Inside a VPC, it is extremely common for these calls to be plain HTTP because "it's internal" was treated as a synonym for "safe."
- The app server talks to its database. Most DB client libraries default to either no TLS or TLS-without-verification unless you explicitly configure otherwise (see the `sslmode` table below for Postgres).
- Logging, metrics, and tracing agents (Fluentd, Vector, the Datadog agent, an in-house syslog forwarder) frequently ship structured logs — which often contain PII — to a collector over plain HTTP or unencrypted syslog, because nobody put it on the same checklist as "the API."

**Forward secrecy.** In TLS 1.2, some cipher suites did key exchange by having the client encrypt a premaster secret with the server's long-term RSA public key (`TLS_RSA_WITH_AES_...`). That means if the server's private key is ever compromised — breach, subpoena, insider — *every past session* recorded off the wire can be decrypted retroactively. This is the "harvest now, decrypt later" risk: an adversary passively records encrypted traffic today and waits. Forward secrecy closes this by using an ephemeral Diffie-Hellman exchange (ECDHE — Elliptic Curve Diffie-Hellman, Ephemeral) to derive a *session-specific* key that's discarded after the connection ends and was never transmitted anywhere in a form the static private key could unlock. TLS 1.3 made this mandatory by removing static RSA key exchange from the protocol entirely; in TLS 1.2 it's a cipher-suite choice you can get wrong.

## The workflow

This is a repeatable audit procedure, not a one-time exercise — treat it like a fire drill you rerun whenever the architecture changes.

1. **Pick one real, representative request.** Something that touches multiple systems and carries sensitive data — `POST /login` or `POST /checkout` are good choices because they touch auth, a database, and usually a third-party (payment processor, email/SMS provider).

2. **Enumerate every hop the request takes**, in order, including the boring ones people forget: DNS resolution, CDN/edge, load balancer, app server, service-to-service calls the app server makes to fulfill the request, the database, any cache (Redis/Memcached), any message queue it publishes to, any third-party API it calls, and the logging/tracing pipeline that captures the request for observability.

3. **For each hop, answer four questions and write the answer down:**
   - Is this leg TLS or plaintext?
   - If TLS, what version and cipher suite? (Legacy TLS 1.0/1.1 or CBC-mode ciphers still enabled?)
   - Is it terminated-and-re-encrypted at this hop, or passthrough?
   - Is it one-way (server-authenticated only) or mTLS (both sides authenticated)?

4. **Use the right tool per hop:**
   - Client → edge: browser DevTools Network tab (click the padlock → certificate viewer shows the chain, the negotiated TLS version, and the cipher).
   - Any live endpoint: `openssl s_client -connect host:443 -servername host` shows the full chain, protocol, and cipher negotiated. `curl -v https://host` shows the same handshake info more tersely.
   - Load balancer / CDN config: read the actual listener config, don't guess — an ALB listener on 443 forwarding to a target group on port 80 is plaintext behind the balancer even though the URL is `https://`.
   - Internal hops you control: `sudo tcpdump -i any port 5432 -A` for a few seconds on a box making a DB call is the fastest way to settle an argument — if you see readable SQL text in the capture, that hop is plaintext, full stop.
   - Database connection strings: check the actual `sslmode` (Postgres), `useSSL`/`sslmode` (MySQL), or driver TLS option in the deployed config, not the local dev config.
   - Message brokers: Kafka listeners are commonly configured with both a `PLAINTEXT` and an `SSL` listener side by side during migration — check which one producers/consumers actually point at.
   - Log/metrics shippers: check the agent's output config for `http://` vs `https://`, or `tls: {}` blocks left empty/disabled.

5. **Draw the diagram** (see below) and annotate every arrow.

6. **Flag the worst finding and write a remediation ticket** with a rough cost estimate (config change vs. requires a network redesign vs. requires vendor negotiation). Not everything needs fixing today — a plaintext hop between two services inside a locked-down, single-tenant VPC with no other workloads is a different risk than plaintext to a database in a shared-tenant environment — but every hop needs to be a *decision*, not an accident.

## Produce the artifact

The artifact is a hop-by-hop diagram of one real request, with every leg labeled encrypted / plaintext / mTLS. A worked example for a checkout request:

```mermaid
flowchart LR
    A[Browser] -->|"TLS 1.3, verified cert\n(one-way)"| B[CDN edge\nCloudflare]
    B -->|"TLS 1.2, re-encrypted\n(one-way, Full Strict)"| C[Load Balancer\nALB]
    C -->|"PLAINTEXT HTTP\ntarget group :80"| D[App Server]
    D -->|"mTLS, SPIFFE identity\n(service mesh sidecar)"| E[Auth Service]
    D -->|"TLS, sslmode=require\nNOT verified"| F[(Postgres primary)]
    D -->|"PLAINTEXT\nno TLS configured"| G[(Redis cache)]
    D -->|"TLS 1.2, verified cert\n(one-way)"| H[Stripe API]
    D -->|"PLAINTEXT HTTP\nsyslog forwarder"| I[Log Collector]

    style C fill:#fff,stroke:#333
    style D fill:#fff,stroke:#333
```

Annotation table underneath the diagram (this is where the actual audit value lives — the diagram is the map, this is the terrain report):

| Hop | Encrypted? | Auth direction | Notes / risk |
|---|---|---|---|
| Browser → CDN edge | Yes, TLS 1.3 | Server only | Fine. Verified chain, modern cipher (`TLS_AES_128_GCM_SHA256`). |
| CDN → Load Balancer | Yes, TLS 1.2 | Server only | Cloudflare "Full (Strict)" — origin cert validated. Fine. |
| Load Balancer → App Server | **No** | — | ALB listener terminates 443, forwards to target group on plain :80. Anyone with a foothold in the VPC subnet can read full request/response bodies, including login credentials. |
| App Server → Auth Service | Yes, mTLS | Both directions | Envoy sidecar issuing SPIFFE-based certs, 1-hour rotation. This is the gold standard on this diagram. |
| App Server → Postgres | Yes, but **not verified** (`sslmode=require`) | Server only, unverified | Encrypted against passive sniffing, but a network-level MITM presenting *any* cert (even self-signed) succeeds silently. Should be `verify-full`. |
| App Server → Redis | **No** | — | Redis TLS was never enabled; cache traffic (session tokens, in this app) is plaintext on the wire. |
| App Server → Stripe | Yes, TLS 1.2 | Server only | Standard outbound HTTPS to a public API. Fine. |
| App Server → Log Collector | **No** | — | Syslog forwarder ships structured JSON logs, including request bodies with names/emails, over plain UDP syslog to an on-prem collector. |

Three of eight hops on this "encrypted" checkout flow are plaintext or unverified once you actually trace it — that's the artifact doing its job. The point isn't that every org's diagram looks this bad; it's that you don't know your actual number until you trace one request end to end instead of trusting the aggregate claim "our traffic is encrypted."

## Pitfalls

- **Conflating infra-level link encryption with app-level TLS.** Cloud providers sometimes encrypt physical links between availability zones at the network layer. That is not the same as *your application's* TLS posture, and it does nothing for a compromised host inside the same AZ reading your app's plaintext traffic. Don't let "AWS encrypts it" in a vendor doc stand in for tracing the actual hop.
- **TLS termination at the edge creating a false sense of "it's all HTTPS."** The URL bar shows a padlock; the backend hop is HTTP. This is the single most common gap found in real audits — check the target group / upstream protocol, not just the public listener.
- **`sslmode=require` mistaken for full protection.** In Postgres this encrypts the connection but does **not** verify the server's certificate — a network attacker presenting a self-signed cert succeeds. The full table, worth memorizing:

  | `sslmode` | Encrypts? | Verifies CA chain? | Verifies hostname? |
  |---|---|---|---|
  | `disable` | No | — | — |
  | `allow` | Maybe (tries plaintext first) | No | No |
  | `prefer` (**driver default in some clients**) | Maybe (falls back to plaintext silently if TLS unavailable) | No | No |
  | `require` | Yes | No | No |
  | `verify-ca` | Yes | Yes | No |
  | `verify-full` | Yes | Yes | Yes |

  `prefer` is the quiet trap: it looks like you configured TLS, and it'll use it when available, but it downgrades to plaintext without error the moment TLS isn't offered — e.g., during a misconfigured failover to a replica that never got its cert set up.
- **Certificate validation disabled in application code**, usually added during local dev to work around a self-signed cert and never removed: `NODE_TLS_REJECT_UNAUTHORIZED=0`, Python `requests.get(url, verify=False)`, Go `tls.Config{InsecureSkipVerify: true}`. Traffic is still "TLS" — it'll show up green in most monitoring — but the chain-of-trust check that makes TLS mean anything is off, so it's fully MITM-able.
- **Allowing legacy protocol versions and cipher suites for compatibility.** TLS 1.0/1.1 and CBC-mode cipher suites (`TLS_RSA_WITH_AES_128_CBC_SHA`) carry known padding-oracle weaknesses (BEAST, POODLE, Lucky13) and, for the RSA key-exchange variants, no forward secrecy. Pin a minimum of TLS 1.2 with modern AEAD ciphers (GCM/ChaCha20-Poly1305) unless you have a named legacy client forcing your hand — and if you do, put an expiry date on that exception.
- **"It's inside our VPC so it's fine."** The plaintext-internal-hop blind spot. Network segmentation controls *who can route to* a service; it does nothing for someone who's already landed inside that segment (compromised container, malicious insider, misconfigured peering to another team's VPC, a multi-tenant shared subnet). Internal doesn't mean trusted; it means the next perimeter.
- **mTLS cert rotation as a manual, undocumented process.** When the person who set up the service mesh's cert issuance leaves, and nobody owns rotation, the failure mode is a hard outage when certs expire simultaneously across the fleet — not a quiet security gap. Automate rotation before you announce mTLS as "done."
- **Log/metrics/tracing pipelines shipping PII in plaintext.** This is the hop everyone forgets in the audit because "logging" doesn't feel like "the application." Trace it anyway — request bodies, auth headers, and user PII routinely flow through observability tooling with weaker scrutiny than the primary data path.
- **Treating "encryption in transit" as a checkbox satisfied by the client-facing hop alone.** The audit in this lesson exists specifically because that checkbox lies by omission.

## Terms used

- **TLS (Transport Layer Security)** — the protocol that negotiates a shared key and encrypts/authenticates a connection; successor to SSL (don't use SSL terminology for new work, but you'll still see `sslmode` and `SSL_CERT` env vars as legacy naming).
- **PKI (Public Key Infrastructure)** — the system of CAs, certificates, and trust stores that lets a client verify a server's identity without having met it before.
- **CA (Certificate Authority)** — an entity trusted (via its root cert being in OS/browser trust stores) to vouch for the identity behind a public key by signing a certificate.
- **Root / intermediate / leaf certificate** — the chain: root is self-signed and pre-trusted, intermediate is signed by root (or another intermediate), leaf is your server's cert, signed by an intermediate and containing your domain(s).
- **mTLS (mutual TLS)** — both client and server present and validate certificates, authenticating both ends of the connection instead of just the server.
- **Cipher suite** — the specific combination of key exchange, authentication, bulk encryption, and MAC algorithms negotiated for a session, e.g. `TLS_AES_128_GCM_SHA256`.
- **Forward secrecy (PFS — Perfect Forward Secrecy)** — property that a compromise of long-term keys doesn't let an attacker decrypt previously recorded sessions, achieved via ephemeral key exchange.
- **ECDHE (Elliptic Curve Diffie-Hellman, Ephemeral)** — the key exchange algorithm that provides forward secrecy by generating a fresh key pair per session.
- **TLS termination** — the point in the network where an encrypted connection is decrypted back to plaintext (or re-encrypted as a new TLS session onward).
- **Passthrough** — a proxy/load balancer forwards encrypted bytes without decrypting them, leaving TLS termination to the actual backend (TCP/SNI-based routing, e.g. an NLB in TCP passthrough mode).
- **SNI (Server Name Indication)** — the hostname the client sends *in the clear* during the handshake so a server hosting multiple certs on one IP knows which cert to present.
- **ALPN (Application-Layer Protocol Negotiation)** — handshake extension that negotiates the application protocol (e.g., HTTP/2 vs HTTP/1.1) alongside TLS.
- **HSTS (HTTP Strict Transport Security)** — a response header telling browsers to never attempt plain HTTP to this host again for a given period, closing the initial-request-over-HTTP downgrade window.
- **ACME (Automatic Certificate Management Environment)** — the protocol (RFC 8555) behind Let's Encrypt and similar CAs that lets servers prove domain control and obtain/renew certs without a human.
- **sslmode** — the Postgres (and similarly named in other DB clients) connection parameter controlling whether/how strictly TLS is enforced and verified; see the pitfalls table.

## Going deeper

- **HSTS preloading** — submitting a domain to browsers' built-in preload lists so even the very first request, before any HSTS header could be seen, is forced to HTTPS.
- **OCSP stapling** — server periodically fetches its own revocation status from the CA and "staples" it to the handshake, so clients don't have to make a separate (slow, privacy-leaking) revocation check per connection.
- **Certificate Transparency (CT) logs** — public, append-only logs of every publicly trusted cert issued; lets domain owners detect mis-issuance (a CA issuing a cert for your domain that you didn't request).
- **Encrypted Client Hello (ECH)** — an emerging TLS extension that encrypts the SNI field itself, closing the last plaintext metadata leak in the handshake (today, SNI reveals which hostname you're connecting to even over TLS).
- **SPIFFE/SPIRE** — a standard for workload identity (not human identity) used to automate mTLS certificate issuance in service meshes, giving each service a verifiable identity independent of network location.
- **TLS 1.3 0-RTT resumption** — trades a round trip for replay risk on the very first request of a resumed session; fine for idempotent GETs, a real footgun if naively applied to state-changing requests.
- Cross-links in this guide: [[L01-rest-transit-and-use]] for the threat-model frame this lesson assumes; [[L06-secrets-vs-keys]] for how a TLS private key and an mTLS client cert fit the "key" vs. "secret" distinction; [[L07-key-rotation-and-lifecycle]] for cert rotation as a special case of key lifecycle management.
- Related corpus guides: `../secrets-management/_index.md` (how TLS/mTLS private keys get stored, issued, and rotated in practice), `../networking/_index.md` (the broader hop topology this lesson traces one path through), `../security-headers/_index.md` (HSTS and related response headers in depth), `../web-auth/_index.md` (how session tokens depend on the transport being what it claims to be), `../threat-modeling/_index.md` (naming the attacker who's on-path vs. on-endpoint changes which of these controls actually matter).
