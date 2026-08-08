# L06 — Revocation: CRL, OCSP, OCSP Stapling, and Short-Lived Certs

## Intuition

Revocation is PKI's promise that if a private key leaks, or a domain changes hands, or a CA screws up an issuance, the world can be told "this certificate is no longer valid" before its natural expiry date. On paper it's a clean idea: a blocklist for certificates. In practice, revocation is the most quietly broken piece of the entire certificate lifecycle, and has been for over a decade.

The core tension is this: checking revocation status requires a *real-time* signal ("is this cert still good, right now?") layered on top of a system — the TLS handshake — that is designed to be fast, offline-friendly, and resilient to network flakiness. Every mechanism invented to deliver that real-time signal (CRLs, then OCSP, then OCSP stapling) has run into the same wall: making a client's connection depend on a live network call to a third party either makes browsing fragile (hard-fail) or makes revocation checking pointless (soft-fail). The industry's real answer, arrived at only in the last several years, is not a better checking protocol — it's to stop needing to check at all, by making certificates expire so fast that revocation is barely necessary. That's the short-lived-cert model, and it's why 47-day maximum TLS certificate lifetimes are coming by 2029 per the CA/Browser Forum's 2025 ballot.

If you remember one thing from this lesson: revocation checking, as classically designed, doesn't actually protect users today. Almost every major browser has quietly given up on hard revocation checking for the public web. Knowing *why* — and what replaced it — is a signal of real PKI depth, not textbook knowledge.

## What's actually happening

### CRL: the blocklist that doesn't scale

A Certificate Revocation List is exactly what it sounds like: a CA periodically publishes a signed file listing the serial numbers of every certificate it has revoked, along with a revocation reason and timestamp. The CRL's location is embedded in the leaf certificate itself, in the CRL Distribution Points (CDP) extension.

```
X509v3 CRL Distribution Points:
    Full Name:
      URI:http://crl.exampleca.com/exampleca-g2.crl
```

To check revocation via CRL, a client downloads that file and scans it for the certificate's serial number. This sounds simple. It breaks down in three specific ways:

1. **Size.** A CA the size of DigiCert or Sectigo issues millions of certificates. If even 1% get revoked in a given period (compromised keys, re-issued certs, decommissioned domains), the CRL for a busy intermediate can run into the hundreds of thousands of entries — multi-megabyte downloads, for every single TLS-consuming client, refreshed on every check.
2. **Staleness by design.** CRLs are not live. They carry a `thisUpdate` and `nextUpdate` field and are typically refreshed on the order of hours to days. A certificate can be revoked and still pass every CRL check made in that window — the *nextUpdate* window is a contractual staleness the client has agreed to tolerate.
3. **No differential updates in the base spec.** A client re-checking the same CA's CRL an hour later re-downloads the whole list (Delta CRLs, RFC 5280 §5.2.4, exist to patch this but are inconsistently supported and add their own complexity).

The upshot: CRLs are a batch-mode blocklist bolted onto a protocol (TLS) that wants an instant yes/no answer. Browsers stopped doing full CRL fetches per-connection for the public web well over a decade ago because it was too slow and too much bandwidth for something checked on every single HTTPS connection.

### OCSP: real-time status, and the soft-fail trap

The Online Certificate Status Protocol (RFC 6960) was built to fix CRL's staleness and size problem. Instead of downloading a giant list, the client asks a targeted question — "what's the status of *this one serial number*?" — to an OCSP responder run by (or on behalf of) the CA. The responder answers `good`, `revoked`, or `unknown`, cryptographically signed.

```
POST /ocsp HTTP/1.1
Host: ocsp.exampleca.com
Content-Type: application/ocsp-request

<DER-encoded OCSPRequest containing cert serial + issuer hash>

HTTP/1.1 200 OK
Content-Type: application/ocsp-response

<DER-encoded OCSPResponse: status=good, thisUpdate, nextUpdate, signature>
```

This is smaller and fresher than a CRL. It should have solved revocation. It didn't, for two structural reasons:

**The soft-fail problem.** What should a browser do if the OCSP responder is slow, down, or unreachable — which happens constantly, because OCSP responders are themselves a piece of internet infrastructure with outages, and because captive portals / corporate proxies / firewalls routinely block outbound OCSP traffic? There are exactly two choices:

- **Hard-fail**: if the OCSP check doesn't succeed, refuse the connection. This is "secure" but means a CA's infrastructure hiccup (or an attacker simply *blocking* the OCSP request, since it's unauthenticated at the network layer) takes down every site using that CA. This is an availability nightmare at browser scale, so no major browser does this by default for the general web.
- **Soft-fail**: if the OCSP check doesn't succeed, treat it as "the status is unknown, but proceed anyway." This is what every mainstream browser actually does. And it means an active man-in-the-middle attacker — who by definition already controls the network path — can simply drop the OCSP request/response and the browser will connect anyway, exactly as if the certificate were fine. **Soft-fail OCSP provides essentially zero protection against the on-path attacker it exists to defend against.** This is not a hypothetical; it's documented, well-known browser behavior, and it's the single most-cited reason revocation checking is "quietly broken."

**The caching wrinkle.** OCSP responses are commonly cached — by CDNs in front of the CA's responder, by the resolving proxy, sometimes by the client itself — for anywhere from minutes to the full `nextUpdate` window (RFC 6960 default responder behavior, refined by RFC 8954's Lightweight OCSP Profile which explicitly encourages caching to keep responder load manageable at CA scale). This is good for responder scalability but means the OCSP protocol's original anti-replay mechanism — a client-supplied `nonce` the responder is supposed to echo back to prove the response is fresh, not replayed — is routinely dropped in practice, because a cached response can't honor a nonce it was never asked for at generation time. Most large public CAs simply don't support nonces on their production responders for this reason. The practical result: even a "successful" OCSP check is often answering with a response that's minutes to hours old, not the instant a client might assume — one more reason to think of OCSP as "recently good," not "good right now."

**The privacy leak.** Every OCSP request tells the CA (or its responder operator, e.g. a CDN in front of it) exactly which site you're visiting and when, in plaintext HTTP, correlated with your IP address. For a protocol whose entire purpose is guaranteeing confidentiality and integrity of a connection, leaking browsing history to a third party on every single new TLS session is a real privacy defect — and it was a major driver in browsers de-prioritizing OCSP.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Responder as CA OCSP responder

    rect rgb(240,240,240)
    Note over Client,Responder: Client-queried OCSP
    Client->>Server: TLS handshake, Certificate message
    Client->>Responder: OCSP request for this serial
    Responder-->>Client: Signed status, good or revoked
    end

    rect rgb(230,245,230)
    Note over Server,Responder: OCSP stapling
    Server->>Responder: Periodic OCSP request, cached hourly
    Responder-->>Server: Signed OCSP response
    Client->>Server: TLS handshake, Certificate plus stapled response
    end
```
*Client-queried OCSP leaks every visited hostname to the CA and depends on a live third party at connection time; stapling moves that dependency onto the server, which the client already trusts.*

### OCSP Stapling: shift the check to the server

OCSP stapling (RFC 6066, the `status_request` TLS extension) fixes both problems by moving who does the OCSP lookup. Instead of the *client* calling the CA's OCSP responder on every connection, the *server* periodically calls it (say, every hour), caches the signed OCSP response, and "staples" that pre-fetched response directly onto the TLS handshake it sends to clients.

```
Client Hello
  -> extension: status_request (client says "please staple OCSP")
Server Hello, Certificate, CertificateStatus (stapled OCSP response), ...
```

This solves both prior defects cleanly:

- **Privacy**: the CA/OCSP responder now only ever talks to the server operator, never to individual visitors. No per-visitor browsing history leaks to the CA.
- **Reliability**: the client doesn't make a live network call to a third party during the handshake at all — it just verifies a signature the server already fetched and cached. No dependency on the OCSP responder being reachable from the *client's* network at connection time (though the server still needs to reach it periodically to refresh).
- **Performance**: one fewer round-trip in the critical path of every connection, since the status is bundled into the handshake the client is already receiving.

Stapling doesn't eliminate the soft-fail problem outright — a client still has to decide what to do if no staple is present or the staple is stale/expired — but it removes the two worst defects (privacy leak, live per-connection dependency on the CA). **OCSP Must-Staple** (a certificate extension, RFC 7633) is the attempt to close the remaining gap: it tells the client "this certificate is contractually required to always present a valid staple; if it doesn't, hard-fail." Must-Staple is real and deployable, but adoption is thin — it requires the CA to embed the extension at issuance time and every downstream server operator to reliably keep stapling working, or every visitor gets locked out. Most sites don't turn it on because the operational risk (one missed OCSP refresh = site goes dark for everyone) outweighs the security benefit, given how rarely revocation actually matters day to day.

### What browsers actually do instead: proprietary push mechanisms

Given that both CRL and client-side OCSP are effectively unusable at browser scale, the major browser vendors quietly built their own out-of-band replacements — this is the part of the story most engineers never hear, and it's worth knowing because it shows the industry already agreed CRL/OCSP had failed years before short-lived certs became the headline answer.

- **Chrome's CRLSet**: Google curates a compact, centrally-pushed list of the *most important* revoked certificates (mainly ones revoked for CA-level trust reasons or clear key compromise) and ships it to every Chrome install as a browser update artifact. It is deliberately not comprehensive — it's a curated subset, not "the CRL" — because completeness was never the goal; catching the highest-severity revocations was.
- **Mozilla's CRLite / OneCRL**: Firefox's OneCRL is a similar curated intermediate list; CRLite goes further, compressing essentially *all* known revocations across the web into a compact filter data structure pushed to every Firefox client, letting it check revocation status **entirely locally, offline, with no per-connection network call at all.**
- **Apple's approach**: Safari/macOS similarly ships a periodically updated local revocation list rather than performing live OCSP/CRL lookups for most connections.

The pattern across all three: **stop trusting the network for the real-time answer, and instead pre-distribute a compact, curated revocation dataset as part of the browser's own update channel.** This sidesteps the soft-fail problem entirely (no live query to defeat) and the privacy leak entirely (no per-visitor request to any CA). The tradeoff is coverage — these lists are curated for the highest-impact revocations, not exhaustive, so a narrowly-scoped revocation (a single leaf cert revoked for a customer-specific reason, not a CA-wide incident) may not make it into CRLSet or OneCRL at all. This is why "does browser X actually enforce my revocation" is a genuinely different question from "did I correctly publish a CRL/OCSP entry" — and it's a fair thing to flag if a stakeholder assumes standards-compliant revocation publishing guarantees browser enforcement.

**Checking stapling from the command line.** Before trusting that a server has stapling correctly configured, verify it directly rather than taking a config file's word for it:

```
openssl s_client -connect example.com:443 -status -servername example.com </dev/null 2>/dev/null | grep -A 17 "OCSP response"
```

A correctly stapled connection shows `OCSP Response Status: successful` with a recent `thisUpdate`/`nextUpdate` window; a server that claims stapling is enabled but isn't actually serving a fresh staple will show `OCSP response: no response sent` — a surprisingly common gap between "we turned on `ssl_stapling on;`" and "it's actually working," usually because the resolver directive is missing or the upstream OCSP fetch is silently failing. This is worth putting directly in a deploy checklist, not just a one-time verification.

### Short-lived certificates: making the question moot

The mechanism that actually works in 2026 is not a better revocation *check* — it's shrinking the *validity window* so far that revocation is rarely needed, because the certificate expires on its own before the damage window matters.

The logic: revocation exists to answer "should this certificate, which is still within its stated validity period, actually be trusted right now?" If the validity period itself is measured in days instead of years, the blast radius of *not* being able to revoke promptly shrinks to match. A leaked key on a cert valid for 90 days is a real problem for up to 90 days. A leaked key on a cert valid for 6 days (Let's Encrypt's newer short-lived profile) or a few hours (some internal/service-mesh CAs) is a much smaller window, and it closes itself without anyone having to publish anything.

This is why the CA/Browser Forum's 2025 ballot (SC-081) phases public TLS certificate maximum validity down on a schedule: 200 days from March 2026, 100 days from March 2027, and 47 days from March 2029 — explicitly citing revocation's unreliability as a rationale alongside general crypto-agility. Let's Encrypt already offers 6-day short-lived certificates as an option specifically so operators can lean on expiry instead of revocation. Internally, many organizations running service-mesh mTLS (SPIFFE/SPIRE, Istio, Vault PKI) issue certificates with lifetimes measured in **hours**, reissued automatically, precisely so a compromised workload identity self-heals on its own schedule without anyone needing to revoke anything. See [[../kubernetes/_index.md]] for how this plays out in mesh sidecars, and L08 in this guide for the mTLS identity model this depends on.

Short-lived certs are not a silver bullet — they only work if issuance and renewal are fully automated (see L07, ACME), because no human is renewing a 6-hour certificate by hand — and they don't help with certificates already deployed to hardware that can't be touched frequently (some embedded/IoT and long-lived code-signing use cases still need real revocation). But for the mainstream web and service-to-service traffic, "make it expire before it matters" has beaten "tell everyone it's revoked" as the pragmatic answer.

### A named failure: Heartbleed and the 2014 revocation collapse

The clearest real-world proof that revocation doesn't scale happened in April 2014. The Heartbleed bug (CVE-2014-0160) let attackers read arbitrary server memory over OpenSSL, including private keys, from potentially any of the hundreds of thousands of sites using the vulnerable OpenSSL versions. The correct response, by the book, was universal: every affected site should revoke its existing certificate and reissue.

What actually happened: CAs got hit with a revocation request volume they had never designed for, some taking days to process bulk revocation requests. CRLs for the largest CAs ballooned overnight — one widely cited measurement showed a major CA's CRL grow from roughly 22KB to over 4.5MB in the weeks after Heartbleed, an over 200x size increase, downloaded (in theory) by every client checking that CA's revocations. OCSP responder load spiked correspondingly. And independent research published shortly after (Netcraft, and later academic measurement studies) found that a meaningful fraction of sites that *did* revoke their Heartbleed-exposed certificates were still being served by browsers as if nothing had happened, because soft-fail OCSP simply didn't stop the connection when checks were slow or dropped.

This is the event that made "revocation doesn't really work at scale" undeniable rather than theoretical, and it's a big part of why Chrome had already begun disabling most live revocation checking by default in the years before Heartbleed (Google's own engineering team had concluded soft-fail OCSP provided negligible real protection), and why the industry's subsequent investment went into CRLSet/CRLite-style pre-distributed lists and, later, short-lived certificates — rather than trying to make classical CRL/OCSP scale better. If you need one concrete story to justify "why doesn't the industry just fix OCSP," this is it.

### Reason codes and the revocation request itself

Revoking a certificate isn't a bare on/off flag — RFC 5280 defines a `reasonCode` extension carried in both CRL entries and OCSP responses, and the reason matters operationally:

| Reason code | Meaning | Typical response |
|---|---|---|
| `keyCompromise` | Private key is known or suspected leaked | Immediate revoke + reissue with a new key, treat as an incident |
| `cACompromise` | The *issuing CA's* key is compromised | Catastrophic — every cert under that CA/intermediate is suspect, not just one leaf |
| `affiliationChanged` | Org details changed (e.g. company renamed) | Routine, low urgency |
| `superseded` | Replaced by a newer certificate (e.g. routine renewal) | Routine, often not even worth revoking the old one if it's about to expire anyway |
| `cessationOfOperation` | Domain/service permanently decommissioned | Routine |
| `certificateHold` | Temporary suspension — reversible, unlike the others | Useful when investigating a suspected-but-unconfirmed compromise |

The decoded shape of the OCSP response carrying that reason code (fields per RFC 6960, not the raw DER on the wire):

```yaml
responseStatus: successful
certID:
  hashAlgorithm: sha256
  issuerNameHash: 3f2a9c11e6b8...
  issuerKeyHash: 8b1e77a04dc2...
  serialNumber: 5e3a9c11
certStatus: revoked
revocationTime: 2026-06-14T09:12:00Z
revocationReason: keyCompromise
thisUpdate: 2026-08-06T00:00:00Z
nextUpdate: 2026-08-07T00:00:00Z
```

The reason code matters because `keyCompromise` and `cACompromise` are the two categories most likely to actually get curated into a browser's pushed revocation list (CRLSet, OneCRL) given their limited capacity — a `superseded` or `affiliationChanged` revocation is far less likely to be prioritized. When writing an incident response runbook (see L10 and [[../incident-response/_index.md]]), get the reason code right, not just the revocation call itself — it affects both audit trail accuracy and the odds of broader propagation.

### Putting the four side by side

| Mechanism | Freshness | Privacy | Availability if check fails | Client compute/bandwidth | Operational burden |
|---|---|---|---|---|---|
| CRL | Hours–days stale | Fine (bulk file, no per-visitor query) | Skipped/cached by most clients today | High for large CRLs | Low — CA-side only |
| OCSP (client-queried) | Near real-time | Leaks browsing history to CA | Soft-fail = no real protection; hard-fail = fragile | One extra round-trip per handshake | Low for site operator |
| OCSP stapling | Near real-time (bounded by staple refresh interval) | Fixed — CA only sees server, not visitors | Better, still degrades to "no staple" case unless Must-Staple | Free to client, small refresh job for server | Medium — server must refresh + serve staple reliably |
| Browser-pushed lists (CRLSet/CRLite/OneCRL) | Bounded by browser update cadence (hours–a day) | No per-visitor query at all | No per-connection dependency; fully offline | Small local filter/list check | None for site operator — entirely vendor-run |
| Short-lived certs | N/A — expiry replaces revocation | No query at all | N/A — nothing to check | None | High — requires full ACME automation (L07) |

Note that only the site operator controls three of these five rows (CRL publishing, OCSP responder/stapling, cert lifetime); the browser-pushed list row is entirely out of your hands — you can't opt a specific certificate into CRLSet coverage, you can only revoke correctly with your CA and hope it's severe enough to get curated in.

## The workflow

Reasoning through revocation for a real system, in order:

1. **Ask what actually needs protecting.** Is the threat model "a leaked private key for a public web server" (short-lived certs + automation is the modern answer), "an internal service identity in a mesh" (short-lived, hours-scale, automated — see L08), or "a code-signing / document-signing cert that must remain individually trustworthy for years" (here you genuinely need real revocation, because you can't just let a 3-year-old signed binary's trust "expire")? A quick sanity table for this branch:

   | System type | Client you're protecting against | Primary lever |
   |---|---|---|
   | Public web server (TLS) | Arbitrary browsers/SDKs you don't control | Short-lived certs + stapling as hygiene |
   | Internal mTLS / service mesh | Sidecars/clients you fully control | Short-lived certs + hard-fail, real revocation optional |
   | Code signing / document signing | Verifiers checking trust years later | Real CRL/OCSP still required — nothing "expires" a signature's validity retroactively |
   | IoT / embedded / air-gapped | Devices that may not phone home reliably | Neither classical mechanism works well; lean on device-management-driven reissuance where possible |

2. **Check what your clients will actually honor.** Browsers soft-fail OCSP and largely ignore CRLs for the public web — so if your threat model assumes clients will hard-block a revoked cert, verify that assumption against real browser behavior, not the spec. For internal systems where you control the client (an API gateway, a service mesh sidecar, an mTLS validator), you can enforce hard-fail because you own both ends.
3. **If you need any classical mechanism, stack toward stapling.** Bare client-side OCSP is strictly worse than stapling on privacy and reliability with no upside — there's rarely a reason to prefer it. If you serve TLS, enable OCSP stapling at the web server/load balancer layer as a baseline regardless of what else you do.
4. **Decide if Must-Staple is worth the operational risk.** Only take this on if a missed staple refresh causing a site-wide outage is an acceptable failure mode for your team's on-call maturity — it's an availability bet, not just a security upgrade.
5. **Push validity lifetime down wherever automation allows.** Shorter certs plus reliable auto-renewal (ACME, L07) is the highest-leverage change you can make — it reduces exposure window unconditionally, doesn't depend on any third party's uptime, and gets ahead of the CA/Browser Forum's mandated shrink to 47 days by 2029.
6. **Keep CRLs around only where legacy clients require them.** Some enterprise/government validation paths and older embedded clients still walk CRLs; don't rip out CDP extensions from certs unless you've confirmed nothing downstream depends on them.
7. **Actually revoke through your CA even if you're not relying on it as your primary control.** If a key does leak, call your CA and revoke the certificate anyway — even soft-fail OCSP, stapling, and browser-pushed lists (CRLSet/CRLite) all have *some* chance of catching it for *some* fraction of clients, and a severe enough incident can get pulled into the curated browser lists. "We don't rely on revocation" should mean "we don't rely on it as our *primary* control," not "we skip it."
8. **Write down the failure mode you're accepting.** Every choice here trades one weakness for another — soft-fail OCSP trades security for availability, hard-fail trades availability for security, short-lived certs trade automation dependency for both. Name it explicitly (see artifact below) so it's a decision, not an accident.

## Produce the artifact

**The task:** write a one-page decision memo for a specific system, comparing CRL / OCSP / OCSP stapling / short-lived certificates, picking one primary strategy, and explicitly defending the choice against its own worst failure mode — don't just list pros and cons, name the scenario where your chosen approach fails and say why that's acceptable.

**Worked example** — system: a public-facing API gateway (e.g., `api.example.com`) serving external customers over HTTPS, fronted by an NGINX/Envoy load balancer the team fully controls, certificates issued by a public CA via ACME.

---

> **Decision memo: revocation strategy for api.example.com**
>
> **System:** Public API gateway, NGINX ingress, externally-facing HTTPS, ~40M requests/day, certs currently 90-day DV via Let's Encrypt with `certbot` cron renewal.
>
> **Options considered:**
>
> - *CRL*: rejected outright. Our clients are arbitrary customer HTTP clients (curl, mobile SDKs, browsers) — we don't control their revocation-checking behavior, and most won't walk a CRL at all for a leaf cert. Not a meaningful control here.
> - *Client-side OCSP*: rejected. Same reasoning — we don't control the caller, and per RFC 6960 in practice, most callers soft-fail. Provides negligible protection and adds a privacy leak (customer traffic patterns visible to Let's Encrypt's OCSP responder) we don't want to be responsible for.
> - *OCSP stapling*: adopt as baseline hygiene. Cost is near zero (NGINX `ssl_stapling on;` + a resolver directive), and it removes the privacy leak entirely since we're the ones refreshing the staple, not our customers. We will NOT enable Must-Staple — our on-call rotation isn't mature enough yet that a missed staple refresh taking the whole gateway offline is an acceptable trade; revisit in 6 months once alerting on staple freshness is in place.
> - *Short-lived certs*: **primary strategy.** Move from 90-day to 7-day certificate lifetime via Let's Encrypt's short-lived profile, renewed via `certbot` cron every 3 days (well inside the 7-day window, giving 2 retry cycles before expiry risk). This is the mechanism actually doing the work of limiting exposure if a private key is ever exfiltrated from the load balancer.
>
> **Chosen approach:** OCSP stapling (defense-in-depth, near-zero cost) + 7-day certificate lifetime as the primary control, both fully automated via existing ACME tooling.
>
> **Failure mode we're explicitly accepting:** if the load balancer's private key is compromised at hour 0 of a 7-day cert, an attacker can impersonate `api.example.com` for up to 7 days before the cert naturally expires — we are *not* relying on revocation to shut this down faster than that. This is acceptable because (a) our threat model's realistic detection time for a key compromise, given current logging, is measured in hours not days, so we'd rotate manually well inside the 7-day window anyway, and (b) shrinking further than 7 days right now would require sub-daily renewal automation we haven't built and don't want to rush. We will revisit at 24-hour lifetimes once ACME renewal is proven reliable at higher frequency (tracked in L07 follow-up work).
>
> **Explicit rejection of the alternative failure mode:** we considered leaning on OCSP Must-Staple + hard-fail instead of short lifetimes, which would in theory close the compromise window to the OCSP refresh interval (minutes) rather than 7 days. We rejected this because it inverts the risk: a stapling outage (misconfigured resolver, CA responder downtime) would take the entire gateway offline for all customers, and we judge "attacker has up to 7 days of a fully-detectable compromise window" as a smaller expected-cost risk than "a routine ops mistake takes down 100% of API traffic."

---

**A second, contrasting system** — worth sketching briefly to show the decision genuinely changes with the threat model: an internal service mesh (Istio + SPIRE) where the team controls both the workload issuing the request and the sidecar validating it.

> **System:** Internal service mesh, mTLS between ~200 microservices, SPIRE issuing workload identities, both client and server sidecars fully controlled by the platform team.
>
> **Chosen approach:** 1-hour certificate lifetime, automatic reissuance via SPIRE Agent, **hard-fail** on any validation error (expired, malformed, or — in the rare case a manual revocation is pushed — explicitly blocklisted SPIFFE ID). No OCSP or CRL infrastructure at all; not needed, because SPIRE's own control plane is the source of truth both sides trust directly, and it's already the party that would push a manual override.
>
> **Failure mode accepted:** if SPIRE's control plane itself is unreachable, workloads cannot obtain fresh 1-hour identities and will eventually fail closed — this is treated as *correct* behavior (a compromised or degraded identity control plane should not silently keep issuing trust), unlike the public API gateway case where an equivalent hard-fail was rejected as too availability-risky. The difference is entirely about who controls the client: here, we do.

The contrast is the point: the *same four mechanisms*, evaluated against a different "who controls the client" answer, produce an opposite hard-fail-vs-soft-fail decision. A good decision memo makes that branch explicit rather than applying one house style to every system.

That memo — a real system, a real choice among the four, and an explicit statement of the failure mode being accepted — is the artifact. The discipline is naming the *scenario where your own choice fails* in writing, not just picking the mechanism with the best reputation.

## Pitfalls

- **Confusing "we check OCSP" with "revocation actually protects us."** If your client-side check soft-fails (the default in every major browser), an active attacker defeats it trivially by dropping the request. Don't put "OCSP checking" in a security control list as if it stops a MITM — for the public web, it mostly doesn't.
- **Assuming Must-Staple is a free upgrade.** It converts a soft-fail into a hard-fail dependency on your own stapling infrastructure staying healthy. Enable it only once you have monitoring on staple freshness — otherwise you've built a new, self-inflicted outage class.
- **Treating short-lived certs as "set it once."** They only work if renewal automation is bulletproof (retries, alerting on renewal failure, clock skew tolerance). A 6-day cert with flaky renewal automation is *worse* than a 1-year cert with a human reminder — see L05 for expiry-as-outage-class, which gets more dangerous, not less, as lifetimes shrink.
- **Forgetting CRLs still matter for non-browser validation paths.** Some enterprise software, VPN clients, code-signing verifiers, and government PKI paths still walk CRLs seriously. Don't strip CDP extensions from certs used in those ecosystems just because browsers ignore them.
- **Believing OCSP privacy issues are theoretical.** Client-side OCSP genuinely sends "I am about to visit `internal-tool.competitor.com`" to a third-party responder in plaintext, correlated to the requester's IP, on every fresh connection. For sensitive internal tools or anything where visiting-pattern confidentiality matters, this is a real leak, not a hypothetical one — stapling is the direct fix.
- **Over-rotating an internal mTLS mesh to short-lived certs without solving clock sync first.** Sub-hour certificate lifetimes make clients extremely sensitive to clock skew between issuer and validator; NTP drift that was cosmetic at a 1-year lifetime becomes an outage at a 1-hour lifetime.
- **Picking a revocation strategy without naming who controls the client.** The single biggest branch in the decision tree is "do I control both ends of this connection?" (internal mTLS: yes, enforce hard-fail) versus "is the client an arbitrary customer's browser or SDK?" (public web: no, lean on short lifetimes). Skipping this question is how teams end up deploying Must-Staple on a public-facing site and taking themselves offline.
- **Assuming CRLSet/CRLite/OneCRL coverage as a compliance control.** These curated, vendor-pushed lists are not exhaustive and you cannot verify or guarantee your specific revoked certificate is in them. Don't cite "modern browsers handle revocation via CRLSet" in an audit or incident report as if it's a control you own — it's a backstop you benefit from, not a lever you can pull.
- **Skipping the actual CA revocation call because "we're not relying on it."** Choosing short-lived certs as your primary control doesn't mean revocation is worthless — a genuinely compromised key should still be revoked with the CA immediately. It's a secondary layer, not a discarded one; see workflow step 7.

## Terms used

- **CRL (Certificate Revocation List)** — a CA-signed, periodically published list of revoked certificate serial numbers; referenced from a leaf cert's CRL Distribution Points (CDP) extension.
- **OCSP (Online Certificate Status Protocol)** — a request/response protocol (RFC 6960) for asking a CA's responder about a single certificate's status in near real time.
- **Soft-fail** — client behavior of proceeding with the connection when a revocation check can't be completed (timeout, network block, responder down); the default in mainstream browsers and the reason client-side OCSP provides little real protection against an active attacker.
- **Hard-fail** — client behavior of refusing the connection when a revocation check can't be completed; more secure but couples site availability to third-party responder uptime.
- **OCSP stapling** — the server, not the client, periodically queries the OCSP responder and attaches ("staples") the signed response to the TLS handshake via the `status_request` extension (RFC 6066), removing the client's need to contact the CA directly.
- **OCSP Must-Staple** — a certificate extension (RFC 7633) that instructs clients to hard-fail if no valid staple is present, closing the soft-fail gap at the cost of coupling availability to the server's own stapling reliability.
- **Short-lived certificate** — a certificate issued with a deliberately short validity window (days or hours instead of months/years) so that natural expiry, not active revocation, bounds the exposure from a compromised key.
- **CA/Browser Forum SC-081** — the 2025 ballot mandating a phased reduction of maximum public TLS certificate validity to 200 days (2026), 100 days (2027), and 47 days (2029).
- **Delta CRL** — an extension to base CRLs (RFC 5280 §5.2.4) that publishes only changes since the last full CRL, intended to reduce the bandwidth cost of frequent CRL refresh; inconsistently supported.
- **CDP (CRL Distribution Points)** — the X.509 certificate extension carrying the URL(s) where a client can fetch the issuing CA's CRL.
- **CRLSet** — Google Chrome's centrally-curated, browser-update-distributed list of high-severity revoked certificates; not exhaustive, but avoids both the soft-fail and privacy problems by never making a live per-connection query.
- **CRLite / OneCRL** — Mozilla Firefox's local, offline revocation-checking mechanisms; OneCRL is a curated intermediate-focused list, CRLite is a compressed filter covering a much broader revocation set, both pushed to clients ahead of time rather than queried live.
- **Delegated OCSP responder** — an OCSP responder authorized by the CA (via a specially-flagged certificate) to sign status responses on the CA's behalf, common at high-volume CAs so the root/issuing key itself isn't handling live traffic.

## Going deeper

- RFC 6960 — the OCSP specification itself; worth reading the "unknown" response case, which is subtler than `good`/`revoked` and matters for delegated responders.
- RFC 6066 §8 — the `status_request` TLS extension that defines OCSP stapling at the protocol level.
- RFC 7633 — OCSP Must-Staple, and the operational tradeoffs section is a good gut-check before enabling it in production.
- Let's Encrypt's public documentation and blog posts on short-lived certificate profiles — a concrete, currently-deployed implementation of the "expiry over revocation" strategy discussed here, and the practical partner to L07's ACME automation content.
- CA/Browser Forum Baseline Requirements, SC-081 ballot text — the actual mandated timeline for maximum certificate validity shrinking to 47 days by 2029, and the stated rationale (revocation infrastructure limitations are cited explicitly).
- [[../incident-response/_index.md]] — for what actually happens operationally when a key compromise is discovered and revocation (or emergency reissuance) has to happen under pressure; this lesson's L10 sibling covers the architect-level version of that playbook.
- [[../secrets-management/_index.md]] — private key handling practices that determine how fast you can even detect a compromise worth revoking for in the first place.
- Cross-reference L05 (expiry as an outage class) — short-lived certs deliberately trade "revocation risk" for "expiry-automation risk," so read that lesson's pitfalls before leaning hard on short lifetimes.
- Mozilla's public engineering write-ups on CRLite and the Firefox OneCRL system — good primary source for how a browser vendor actually solved the "make revocation checking free and offline" problem at scale, and a useful contrast to the CA-side mechanisms (CRL/OCSP) covered above.
- Chrome's documentation/blog posts on CRLSet — shorter read, useful for understanding why "curated, not comprehensive" was a deliberate design tradeoff rather than a limitation someone missed.
