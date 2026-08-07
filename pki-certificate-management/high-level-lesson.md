# PKI & Certificate Lifecycle Management — The Complete Mini-Course

This is a standalone, ten-level course on Public Key Infrastructure (PKI): how digital certificates work, how they're trusted, issued, validated, renewed, revoked, automated, used for machine identity, and how organizations run their own certificate authorities and respond when things go wrong. By the end of Level 10 you'll be able to: read and reason about any X.509 certificate field by field; explain and manually verify a chain of trust; understand exactly what a CA does and doesn't verify at each issuance tier; walk the TLS handshake's validation checklist and diagnose real failures from error codes; design expiry monitoring that prevents outages; pick and defend a revocation strategy; design unattended ACME automation; architect zero-trust service identity with mTLS; design or evaluate a private CA; and make architect-level build-vs-buy and incident-response judgment calls, including what to do the day a key leaks.

The levels build strictly on each other: L1-L2 establish what a certificate *is* and why it's trusted at all; L3-L4 cover how one is born and how a client checks it; L5-L6 cover its lifecycle (dying on schedule, dying early); L7-L8 cover automating issuance and flipping trust around for machine-to-machine identity; L9-L10 cover running the infrastructure yourself and the judgment calls that come with owning it.

## How to use this lesson

Read it top to bottom once for the full arc, then use it as a reference — ask to go deeper on any concept, request a worked example, or ask "what would break if X" for any mechanism described. Every command shown is real and runnable; try them against `example.com` or `badssl.com` test subdomains as you go if you want hands-on grounding.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Anatomy | Read any X.509 certificate field-by-field and explain what it constrains |
| 2 | Trust | Manually walk a signature chain to a trust-store root and explain why roots stay offline |
| 3 | Issuance | Generate a CSR and explain exactly what DV/OV/EV each does and doesn't verify |
| 4 | Validation | Annotate a real TLS handshake and name which check fails for each abort condition |
| 5 | Lifecycle | Design a renewal runbook with concrete alert thresholds and a named owner |
| 6 | Revocation | Pick and defend a revocation strategy against its own worst failure mode |
| 7 | Automation | Design unattended ACME renewal with the right challenge type and handled failure modes |
| 8 | Identity | Design workload cert issuance and short-lived rotation for a microservices system |
| 9 | Infrastructure | Design root/intermediate separation, HSM custody, and issuance policy for a private CA |
| 10 | Judgment | Make and defend a build-vs-buy call, run incident response, handle key compromise |

---

## Level 1 — X.509 Anatomy and Keypairs

**Capability:** Can identify root/intermediate/leaf roles and read basic fields (subject, issuer, validity) off a decoded cert.

**Cluster:** X.509 structure and fields; the public/private keypair; what "signed" concretely means; self-signed vs CA-signed; claim vs proof.

### Teaching

A certificate is a notarized business card: "this public key belongs to this name," signed by someone vouching for the binding. Everything else in PKI is machinery built to make that one sentence trustworthy at scale, automatically, for machines that can't phone a human to ask "is this really you?" The single most important reframe: **a certificate is an assertion, not a fact.** It becomes fact only after a relying party independently validates it.

Before any certificate exists there's a **keypair** — a mathematically linked public/private pair (RSA, ECDSA, or Ed25519). The asymmetry is the whole foundation: anything signed with the private key can be verified with the public key, but the private key can't be derived from the public key in any feasible time. The public key can be shouted from rooftops; the private key must never leave whoever generated it. The moment it does — committed to git, baked into a Docker image, exfiltrated by malware — the identity is compromised, full stop, regardless of what the certificate says.

Structurally, an X.509 v3 certificate (RFC 5280) contains: **version** (almost always 3, which enables extensions); **serial number** (unique per issuer, the primary key for revocation lookups); **signature algorithm** (appears twice — once declaring intent, once describing what was actually used — clients check these match to catch a downgrade-attack class); **issuer** (a Distinguished Name — a pointer, not a security boundary by itself); **validity** (`notBefore`/`notAfter` — outside this window the cert is invalid no matter what else is correct); **subject** (the DN this cert is about; the old Common Name field is deprecated for hostname matching); **Subject Public Key Info (SPKI)** (the actual public key); and the **v3 extensions**, which do the real work: **SAN** (the actual hostnames/IPs a cert is valid for — what clients check today, not CN), **Basic Constraints** (is this a CA that can sign other certs, or a leaf that can't?), **Key Usage/Extended Key Usage** (what the key may be used for), **Authority/Subject Key Identifier** (fingerprints for chain-building), and **CRL Distribution Points/Authority Information Access** (where to check revocation, where to fetch the issuer's cert). Finally the **signature** itself: the CA's signature over the entire TBSCertificate ("to-be-signed" — everything except the outer signature wrapper).

Concretely, "signed" means: the issuer hashes the TBSCertificate (e.g. SHA-256) and encrypts/signs that hash with their private key. Anyone holding the issuer's public key can re-hash the TBSCertificate, verify the signature, and compare — proving both **integrity** (nothing was altered after signing) and **authenticity** (only the private-key holder could have produced this signature). Crucially, this proves the CA *asserted* the subject's identity claims at issuance time using whatever validation process that CA follows — it doesn't prove those claims are true. That gap matters enormously the day a CA is compromised or careless (DigiNotar, Symantec).

A **self-signed certificate** has issuer == subject, signed with its own key. Cryptographically it's identical in strength to a CA-signed cert of the same algorithm — the missing ingredient isn't math, it's a pre-existing trust relationship. A browser trusts a CA-signed cert because a vendor (Microsoft, Apple, Mozilla, Google) audited that CA in advance and shipped its public key in a trust store. A self-signed cert has no such prior decision behind it — anyone can generate one for any name. Self-signed is fine for local dev, internal services where you manually distribute the cert, or mTLS between systems you fully control; it's not fine for public-facing services needing trust from strangers.

Putting it together: a certificate received over the wire is a *claim*. Before treating it as true, a relying party must independently (1) verify the signature chains to something already trusted, (2) verify the current time is inside the validity window, (3) verify the hostname matches a SAN entry, and (4) verify it hasn't been revoked. Skip any one and you've reduced "cryptographic proof of identity" to "a PDF someone handed you." This is exactly what happens when code disables verification (`curl -k`, `verify=False`, `rejectUnauthorized: false`) — it silently drops all four checks simultaneously, turning TLS into unauthenticated encryption.

**Prove it:** Generate a keypair + self-signed cert with `openssl req -x509 -newkey ec ...`, decode it with `openssl x509 -text -noout`, annotate every field with what it constrains and how a relying party uses it, confirm Subject Key Identifier == Authority Key Identifier (proof it's self-signed), and write 4-6 sentences stating exactly what the cert proves and to whom.

---

## Level 2 — Chains of Trust

**Capability:** Can manually walk a chain of signatures to a trust-store root and explain why roots stay offline.

**Cluster:** Root/intermediate/leaf roles; trust anchors and trust stores; root programs; cross-signing; AKI/SKI matching; path building vs path validation; key ceremonies.

### Teaching

No certificate is trusted in isolation — it's trusted because a chain of signatures connects it to a root your OS, browser, or runtime *already* decided to trust. A certificate chain is a sequence of signatures, not documents: validating it means, at every hop, taking the parent's public key and checking it against the signature on the child's TBSCertificate. Break one hop and nothing below it can be trusted, however valid it looks standalone.

The three roles: **Root CA** — self-signed, sits in curated trust stores, private key kept offline (often air-gapped). **Intermediate CA** — signed by the root (or another intermediate), does the day-to-day signing, `CA:TRUE` with a `pathlen` constraint. **Leaf/end-entity** — `CA:FALSE`, no signing authority, short-lived (and shrinking).

Why roots stay offline: a root's private key is the single point of failure for its entire hierarchy — if it leaks, an attacker can mint a cert for any domain and every client trusts it, and there's no clean "revoke and move on" (browsers would have to pull the root entirely, breaking every cert under it). So roots are generated and used only in **key ceremonies**: scripted, videotaped, audited events with multi-person ("M-of-N") control, where physical key shards unlock an air-gapped HSM to sign a small batch of intermediates, then it goes back in a safe. Intermediates absorb the risk instead: they're online enough to sign leaves continuously, so if one is compromised, the CA revokes *that* intermediate and reissues under a fresh one — the root is never touched.

Trust stores are curated lists, not open registries — each vendor runs a **root program** (Microsoft, Apple, Mozilla, Chrome) requiring recurring audits (WebTrust/ETSI) and CA/Browser Forum Baseline Requirements compliance. Critically, **these lists are not the same list**: Firefox ignores the OS store entirely; recent Chrome maintains its own store; Java's `cacerts` and Python's `certifi` are separately-updated bundles. This is why the same server can validate fine in a browser and fail in an old JDK client — different clients, different trust anchors.

**Path building** finds candidate parents by matching the child's Authority Key Identifier (AKI) against a candidate's Subject Key Identifier (SKI) — more reliable than name-matching since CAs can reissue certs with identical subject names but different keys. **Path validation** then checks signatures, `basicConstraints`, `pathlen`, and validity windows at every hop, terminating successfully only when a self-signed cert is found that is *also already present* in the trust store. There can be more than one valid chain simultaneously — Let's Encrypt historically published both a short chain direct to ISRG Root X1 and a longer cross-signed chain through DST Root CA X3 for legacy client compatibility; which one a client's path-builder settles on depends on that client's own store and cache.

**Prove it:** Pull a real site's full chain with `openssl s_client -showcerts`, split it into leaf/intermediate PEMs, find the root yourself from your OS/browser trust store (it's almost never sent by the server), validate each hop independently with `openssl verify -CAfile root.pem intermediate.pem` then `-CAfile intermediate.pem leaf.pem`, and document a table of every hop's subject/issuer/signature/verify result.

---

## Level 3 — CSRs and the DV/OV/EV Issuance Flow

**Capability:** Can generate a CSR with `openssl` and name the DV/OV/EV tiers.

**Cluster:** Keypair-before-CSR; CSR structure and proof of possession; why the private key never transits; DV vs OV vs EV as vetting tiers, not security tiers; the three domain-control challenge mechanics; CAA records.

### Teaching

The keypair always comes first and always comes from the requester — never the CA. A **Certificate Signing Request (CSR)** is a PKCS#10-formatted structure containing the public key plus identity claims (a Distinguished Name and, critically, the SAN list), signed with the requester's *own* private key before submission. That self-signature is **proof of possession**: it's how the CA confirms whoever is asking actually holds the private key matching the public key — verifiable locally by anyone (`openssl req -verify`) with no network call. Because the CSR only ever contains the public key, a compromised submission channel exposes zero private key material — worst case someone requests a fraudulent cert for the same public key, but can't decrypt traffic or complete a handshake without the private key they don't have.

**DV, OV, and EV are levels of identity vetting, not levels of cryptographic security** — a DV cert encrypts exactly as well as an EV cert. **Domain Validation** checks only that the requester controls the domain right now — fully automatable, and the tier securing the vast majority of the web via ACME. **Organization Validation** adds verification of the requesting organization's legal existence via business-registry lookup and an independently-sourced phone number — can't be fully automated, takes 1-3 business days. **Extended Validation** adds deeper, audited legal/operational/physical-presence checks — slowest and most expensive, and since ~2019 browsers no longer give it any distinct visual treatment, which crushed its commercial appeal. None of the three tiers ever check the actual security posture, content, or intent of what's deployed — a CA is a notary for "who controls this key," not a security auditor. A DV cert on `paypa1-secure.com` proves the attacker controls that domain, nothing more — which is exactly why phishing kits overwhelmingly run on valid, trusted DV certificates.

The three domain-control challenges: **HTTP file** — place a CA-issued token at a well-known path; proves you control the web server, but doesn't support wildcards. **DNS TXT record** — publish the token at `_acme-challenge.<domain>`; the *only* method supporting wildcard certs, requires DNS API access. **Email** — send a code to `admin@`/`hostmaster@`/etc. or WHOIS contacts; weakest in practice, increasingly deprecated. A **CAA DNS record** restricts which CAs may issue for a domain at all — if set and your requested CA isn't listed, the CA/Browser Forum Baseline Requirements mandate refusal, no override, for every CA including the "right" one — a real, recurring cause of mystifying renewal failures after a CA switch.

**Prove it:** Generate an ECDSA keypair, build a CSR with a full SAN list, verify it locally with `openssl req -verify`, and write a one-page memo listing exactly what a DV cert for your domain proves (domain control at issuance time, via a specific challenge) versus what it explicitly does not (organizational identity, content safety, ongoing control, security posture).

---

## Level 4 — TLS Handshake Certificate Validation

**Capability:** Can name hostname/SAN matching and validity-window checks as handshake steps.

**Cluster:** Where the certificate rides in the handshake (TLS 1.2 vs 1.3); proof of possession as a separate protocol-level step; the four policy checks in order; session resumption skipping validation; what validation does and doesn't guarantee.

### Teaching

The padlock is the output of a bouncer's checklist, run during the handshake, not a single yes/no fact. In TLS 1.2 the `Certificate` message rides in the clear right after `ServerHello`; in TLS 1.3 (RFC 8446, now default) `Certificate`, `CertificateVerify`, and `Finished` are all encrypted once both sides derive handshake keys — buying privacy from passive eavesdroppers, but encryption and authentication are separate properties: an active MITM without the private key still can't complete the handshake.

**Presenting a certificate proves nothing by itself** — certs are public, anyone can copy one off the wire. The protocol forces proof of key possession separately: in TLS 1.3, `CertificateVerify` is a signature over the handshake transcript made with the leaf's private key; the client verifies it against the public key it just received. No valid signature, no connection. So "certificate validation" is really two independent things: a cryptographic proof of key possession (always enforced, or the handshake fails outright) and a policy decision about whether to trust that key's identity (client-side logic that a misconfigured client can skip while getting the crypto proof right).

The four policy checks, run in order by a conforming client: **(1) Chain building and path validation** — build a path from leaf to a trusted root, checking signatures, `basicConstraints`, `pathLenConstraint`, and key usage at each hop; clients may fall back to the AIA extension's `caIssuers` URL for a missing intermediate, but many non-browser clients don't, so servers must always send the full chain. **(2) Validity window, on every certificate in the chain** — one expired intermediate breaks the whole chain even with a fresh leaf; bad system clocks bite here too. **(3) Hostname verification against SAN** — the client compares the intended hostname (from SNI/URL) against `dNSName` entries; wildcards match exactly one label deep; CN is fully deprecated since Chrome 58 (2017) with zero fallback. **(4) Revocation status** — CRL, OCSP, or stapled OCSP (mechanics in L6).

Validation only runs on a *full* handshake — session resumption (TLS 1.2 tickets, TLS 1.3 PSK/0-RTT) skips it entirely for reconnects, trusting the earlier full handshake by reference. This means a cert revoked *between* the original handshake and a resumed session may go unnoticed, and 0-RTT application data is sent before any validation of the *current* connection completes. A successful validation guarantees only: *this entity controls the private key for a cert a trusted CA issued for this hostname, within its validity window* — for the DV certs securing most of the web, that's genuinely all it means, which is why "padlock = safe" is a dangerously wrong heuristic that anti-phishing training built on for years.

**Prove it:** Capture a real handshake with `openssl s_client -showcerts -servername <host>`, annotate leaf vs intermediate vs root (root came from your local store, not the wire), identify the exact SAN entry matched, confirm the validity window, then repeat against `expired.badssl.com`, `wrong.host.badssl.com`, and `self-signed.badssl.com`, naming which of the four checks fails each time and what alert/error results.

---

## Level 5 — Expiry, Renewal Timing, and Certificates as an Outage Class

**Capability:** Can design a renewal runbook with concrete alert thresholds and a named owner.

**Cluster:** notBefore/notAfter as a hard boundary; why lifetimes keep shrinking; the renewal-timing tradeoff (too late vs too early); fixed-fraction renewal triggers; expiry monitoring as first-class SRE discipline; the eight-step operational workflow.

### Teaching

A certificate is a promise with a deadline stapled to it. What makes expiry uniquely dangerous is that it's completely predictable and completely silent until it isn't — a dying cert looks identical to a healthy one right up until `notAfter`, then every client on earth independently and simultaneously decides your service is untrustworthy, a step function with no ramp. Real incidents prove the pattern is universal: Ericsson's cert expiry cut mobile data for ~32 million people in 2018; Equifax's TLS-inspection cert silently expired nearly a year before the 2017 breach, blinding the monitoring that should have caught the exfiltration; Microsoft Teams and Spotify both had global outages from expired signing/service certs. None were sophisticated attacks — all were calendar problems nobody was watching. **Expiry is an operations event, not a security event**, and deserves the same discipline as disk space or connection pools.

Public cert lifetimes have been ratcheted down repeatedly by the CA/Browser Forum: from up to 60 months pre-2015, to 39 months, to 825 days, to 398 days (current), with Let's Encrypt/ACME already offering 90-day (and experimental 6-day) certs, and a 2025 ballot phasing the industry maximum toward roughly 47 days by 2029. **Every reduction assumes renewal is automated** — a 47-day cert is only survivable if no human has to remember to rotate it; the industry is deliberately shrinking lifetimes to force automation into existence.

The renewal-timing problem cuts both ways: renewing too late risks downtime if anything goes sideways with no margin left; renewing too early multiplies exposure to renewal-pipeline failures for no real safety gain and adds cost/noise. The answer is a **fixed fraction of the validity window**, not a fixed day count — most ACME clients trigger renewal at roughly one-third of remaining lifetime (day 60 of 90), scaling correctly regardless of cert length.

Expiry monitoring must be independent of the renewal automation's own claims of success, because that automation *will* fail sometimes, silently. The operational discipline: (1) **inventory** every cert that matters, including forgotten internal services, appliances, and third-party integrations, tagged with owner and criticality; (2) pick a **renewal trigger** matched to each cert's lifetime; (3) set **graduated alert thresholds** — the de facto industry pattern is 30 days (informational), 14 days (requires acknowledgment), 3 days (pages on-call as an active incident); (4) monitor the **renewal job's own health** separately from the expiry countdown — a silently-failing job for 45 days looks identical to a healthy one that hasn't run yet, until day 3; (5) **test the full renewal path** periodically as a drill, not just issuance, since deployment/reload/chain-validation across every node is where failures cluster; (6) **never delete the old cert** until the new one is confirmed working; (7) assign a **named owner** per cert or cert class that survives personnel turnover; (8) run a **blameless postmortem** on every expiry incident and track the fix to completion.

**Prove it:** Write a full renewal runbook for a named hypothetical service (issuer, lifetime, renewal trigger expressed as a cert-manager `renewBefore`, graduated alert thresholds with owners and required actions at each, and an explicit rollback plan that never deletes the old cert prematurely).

---

## Level 6 — Revocation: CRL, OCSP, Stapling, and Short-Lived Certs

**Capability:** Can name CRL and OCSP and that "something checks if a cert is revoked."

**Cluster:** CRLs and their scaling failure; OCSP and the soft-fail trap; OCSP stapling and Must-Staple; browser-proprietary push mechanisms (CRLSet, CRLite/OneCRL); short-lived certs as the real answer; the Heartbleed collapse; reason codes.

### Teaching

Revocation is PKI's promise that a leaked key, a changed-hands domain, or a bad issuance can be flagged invalid before natural expiry. In practice it's the most quietly broken piece of the lifecycle. **A Certificate Revocation List (CRL)** is a CA-signed, periodically published list of revoked serial numbers, referenced from a cert's CRL Distribution Points extension. It breaks down on size (a busy CA's CRL can run into the hundreds of thousands of entries — multi-megabyte downloads for every checking client), staleness (refreshed on the order of hours to days, so a revoked cert can pass a CRL check made inside that window), and lack of differential updates in the base spec.

**OCSP** fixes size and freshness by letting a client ask "what's the status of *this one serial number*?" in near real time. It failed for structural reasons anyway: the **soft-fail problem** — if the OCSP responder is slow, down, or blocked (which happens constantly, and which an on-path attacker can simply cause by dropping the request), browsers must choose hard-fail (secure but couples every site's availability to CA infrastructure uptime, so nobody does this) or soft-fail (proceed anyway — what every mainstream browser actually does, meaning **an active MITM defeats OCSP checking trivially by dropping the request, providing essentially zero protection against the attacker it exists to defend against**). There's also a **privacy leak**: every OCSP request tells the CA exactly which site you're visiting, correlated to your IP, on every fresh connection.

**OCSP stapling** fixes both by moving *who* does the lookup: the server periodically queries the OCSP responder itself and staples the signed response directly onto the handshake. This removes the client's live dependency on a third party and stops the per-visitor privacy leak. **OCSP Must-Staple** closes the remaining gap by making stapling contractually required (hard-fail if absent) — real but thinly adopted, since a stapling outage then takes the whole site offline for everyone.

Given both classical mechanisms are effectively unusable at browser scale, vendors quietly built their own replacements: **Chrome's CRLSet** (a compact, centrally-curated list of the most severe revocations, pushed as a browser update), **Firefox's CRLite/OneCRL** (CRLite compresses essentially all known revocations into a local filter checked entirely offline, no per-connection query at all), and **Apple's** similar local list approach. The pattern: stop trusting the network for a real-time answer; pre-distribute a compact, curated dataset instead. Tradeoff: coverage is curated for high-impact revocations, not exhaustive — you cannot verify your own narrowly-scoped revocation made it into any of these lists.

The mechanism that actually works today isn't a better check — it's **shrinking the validity window** so revocation is rarely needed, because the cert expires before the damage window matters. This is why the CA/Browser Forum's 2025 ballot phases maximum public cert validity down toward 47 days by 2029, explicitly citing revocation's unreliability. Internal service meshes already issue certs with lifetimes measured in hours for exactly this reason. Short-lived certs only work if issuance/renewal is fully automated (L7) — a 6-day cert with flaky automation is *worse* than a 1-year cert with a human reminder.

The clearest proof revocation doesn't scale: **Heartbleed (2014)**. CAs got hit with unprecedented bulk-revocation volume; one major CA's CRL ballooned from ~22KB to over 4.5MB; and independent research found many sites that *did* revoke their exposed certs were still served by browsers as if nothing happened, because soft-fail OCSP simply didn't stop the connection when checks were slow or dropped. This is the concrete story behind "why doesn't the industry just fix OCSP."

Revocation carries a `reasonCode` (`keyCompromise`, `cACompromise`, `affiliationChanged`, `superseded`, `cessationOfOperation`, `certificateHold`) — `keyCompromise` and `cACompromise` are the categories most likely to actually get curated into a pushed browser list. The single biggest branch when picking a strategy: **do you control the client?** Internal mTLS (you control both ends) can enforce hard-fail; a public API serving arbitrary browsers/SDKs cannot — lean on short lifetimes and stapling as hygiene instead.

**Prove it:** Write a one-page decision memo for a real system, comparing CRL/OCSP/stapling/short-lived certs, picking a primary strategy, and explicitly naming the scenario where your chosen approach fails and why that's an acceptable tradeoff — not just listing pros and cons.

---

## Level 7 — ACME and Automation

**Capability:** Knows Let's Encrypt/ACME exists and that certbot automates renewal.

**Cluster:** ACME as a protocol, not a smarter certificate; the five resources (account, order, authorization, challenge, finalize); challenge-type selection (HTTP-01/DNS-01/TLS-ALPN-01); certbot/acme.sh/cert-manager tool choice; renewal cadence and ARI; reload-not-restart.

### Teaching

Every PKI horror story from L5 has the same shape: a human was supposed to renew something on a schedule and didn't. **ACME (RFC 8555)** deletes the human from the loop — it's a fixed, machine-executable sequence of HTTPS/JSON requests, each signed with the client's account key via JWS, that proves domain control and produces a signed certificate with zero forms or human clicks. Once issuance is a protocol instead of a workflow, renewal becomes a cron job that runs whether or not anyone remembers it exists.

Every client starts by fetching the CA's **directory** — a single JSON document mapping abstract resource names to concrete URLs — which is the indirection that keeps ACME CA-agnostic (the same client code works against Let's Encrypt, ZeroSSL, or a self-hosted `step-ca`). The five resources: **Account** (a keypair registered via `newAccount`; possession of the key *is* the authentication, no email/password); **Order** (`newOrder` lists the domains wanted, returns authorization URLs per domain); **Authorization** (per-domain, lists acceptable challenges); **Challenge** (the actual proof-of-control step — the client computes a key authorization from the token plus its account-key thumbprint, publishes it, and tells the CA to check; the CA's validation server makes an outbound request from the public internet independent of the client, which is the real security property); **Finalize** (once every authorization is valid, submit a CSR — the same DV request from L3, just POSTed — and download the signed leaf plus chain). If any authorization in a multi-domain order fails, the whole order dies — no partial success, which is why bundling unrelated domains/DNS-providers into one order trades convenience for fragility.

Challenge-type selection is the one decision shaping the rest of the pipeline: **HTTP-01** serves a file at a well-known path — simple, but no wildcard support and requires a live public port-80 listener. **DNS-01** publishes a TXT record — the *only* method supporting wildcards, requires DNS API credentials, and works even with zero inbound HTTP exposure. **TLS-ALPN-01** responds on port 443 at the TLS layer — useful for non-web TLS services or reverse proxies that can't touch port 80. Rule of thumb: any wildcard in the order forces DNS-01 for that name; if the automation host has no public HTTP exposure, DNS-01 or TLS-ALPN-01 are the only options.

Tool choice tracks environment, not preference: **certbot** (Python, systemd timer, plugin-based challenges) fits traditional Linux VMs; **acme.sh** (pure POSIX shell, no runtime dependency) fits minimal/embedded hosts; **cert-manager** (a Kubernetes controller reconciling a declared `Certificate` resource) fits any k8s-native deployment, replacing imperative "renew" with continuous reconciliation toward a `renewBefore` window. Never run two tools managing the same host's cert unaware of each other.

Renewal cadence defaults to roughly 30 days before expiry for a 90-day cert (the two-thirds-life mark), giving retry runway across multiple failures before the cert actually expires — running the check daily costs nothing since it no-ops when nothing's due. Newer clients support **ARI (ACME Renewal Info)**, letting the CA itself recommend the renewal window instead of the client hardcoding a fixed offset — essential as CAs experiment with much shorter lifetimes where a hardcoded "30 days before" rule breaks outright.

**Prove it:** Design a full renewal pipeline for a named scenario — challenge type chosen and justified, tool chosen and justified, exact renewal cadence, and a two-strikes failure-and-alert path (transient blips don't page; a second consecutive failure does, escalating further as days-to-expiry shrinks).

---

## Level 8 — mTLS and Certificate-Based Service Identity

**Capability:** Can explain that mTLS makes the server verify the client's cert too.

**Cluster:** Extending the handshake with CertificateRequest/CertificateVerify; certificate identity vs bearer-token identity; workload attestation; rotation without downtime; SPIFFE/SPIRE; service-mesh sidecar vs application-level mTLS; authorization layered on authentication.

### Teaching

Ordinary TLS is a one-way ID check. Service-to-service traffic needs both directions verified: **mTLS** inserts a `CertificateRequest` (server asks the client to authenticate too), a client `Certificate` message, and a client `CertificateVerify` (the client signs the handshake transcript, proving possession, not just presentation) into the flow. If the client can't produce a valid cert or the signature doesn't check out, the server aborts *before any application data moves* — authentication failure happens at the transport layer, so a compromised or careless app never even gets a malformed request to defensively reject; there's no session at all.

Certificates and bearer tokens (API keys, JWTs) are both valid identity mechanisms trading off differently: a certificate is bound to the TLS session via `CertificateVerify` and can't be replayed on a different connection, is designed to be short-lived and cheaply auto-rotated, and mostly sidesteps revocation by simply not renewing (L6) — but carries claims weakly (a URI SAN, not a rich payload). A bearer token is replayable by whoever holds the string, often long-lived because reissuance is a human/app flow, but carries rich claims (scopes, roles, tenant IDs) naturally. Mature systems use both: mTLS establishes *which workload* is on the wire; an authorization layer decides *what it's allowed to do*.

Workload issuance can't tolerate a human clicking a CSR form — an autoscaling event might need certs for 300 new pods with no human involved. **Attestation** does the real work of proving *what* is asking, not just trusting what it claims: Kubernetes-native attestation might use the pod's service account token or namespace+label selectors; node attestation might use a cloud instance-identity document or TPM measurement. Rotation without downtime requires short TTLs (commonly an hour, sometimes minutes) paired with a background process that hot-swaps the in-memory cert (an atomic pointer swap, e.g. Go's `GetCertificate` callback) without tearing down already-established connections, which don't need re-proving mid-stream.

**SPIFFE** defines the identity format — a URI like `spiffe://prod.internal/ns/payments/sa/payments-service`, scoped to a **trust domain**. An **SVID** is that ID embedded in a credential, usually an X.509 leaf's URI SAN. **SPIRE** is the reference implementation: a server acts as CA + policy registry; an agent on every node attests workloads locally and exposes identities over a local Workload API — the workload never sees a shared secret, it just asks "who am I" and gets a freshly minted, auto-renewed SVID.

mTLS can live in a **service-mesh sidecar** (a proxy like Envoy terminates TLS transparently, uniform across every language, one codebase to audit) or at the **application level** (the app integrates a client library itself — no extra hop, but every team owns its own TLS correctness, easy to drift). Most Kubernetes-heavy orgs default to sidecar-terminated mTLS specifically to remove TLS correctness from every app team's plate, though the *architecture* decisions (trust domains, attestation, rotation policy) still have to be designed explicitly.

The critical pitfall this level exists to name: **mTLS without authorization is just authenticated open access** — if every workload's cert chains to the same trust bundle and nothing checks the peer's specific SAN/SPIFFE ID against an allowlist, a compromised workload can call any other workload. Pair mTLS (`PeerAuthentication: STRICT`) with an explicit authz policy (`AuthorizationPolicy` naming exact principals and paths/methods) — that's the real containment boundary in normal operation, before any revocation action is even needed.

**Prove it:** Design workload cert issuance and rotation for a named 3-service system: how each workload gets a cert (attestation mechanism, trust hierarchy diagram), the rotation TTL and overlap-window handling for long-lived connections, and a written containment plan for a compromised workload identity (registration-entry deletion, pod termination, and — as a last resort — full trust-bundle rotation, each with an explicit target SLA).

---

## Level 9 — Private CA Architecture: Root/Intermediate, HSMs, CP/CPS

**Capability:** Knows a private CA needs a root and intermediates and that keys should be protected.

**Cluster:** Why run a private CA at all; the two/three-tier hierarchy; what "offline" and "air-gapped" concretely mean; key ceremonies and M-of-N quorum; HSMs and non-exportability; CP vs CPS; trust distribution; automation that never touches the root.

### Teaching

Every earlier lesson treated the CA as a black box trusted because it shipped in a trust store. Running a private CA means becoming that black box — a real security perimeter, not a config file. The root key becomes, cryptographically, "the ability to impersonate anything in your trust domain, forever, undetectably." The entire discipline reduces to one repeated design move: **never let the thing with maximum blast radius touch anything online, automated, or frequently used.**

Reasons to run a private CA instead of relying on a public one: **Certificate Transparency leaks topology** — every publicly-trusted cert is logged, so a cert for `payments-db-primary.internal.acmecorp.com` in a public CT log hands an attacker your architecture map. **Volume and TTL don't fit the public model** — a mesh issuing 15-minute certs to every pod restart means tens of thousands of issuances a day, which public CAs rate-limit. **You need non-domain names** (`.internal`, `.svc.cluster.local`) no public CA will validate. **You need issuance tied to your own identity system** (a valid Kubernetes ServiceAccount token) rather than domain control. None of this makes public CAs obsolete for internet-facing traffic — a private CA is additive, a second parallel trust domain.

The near-universal pattern is a **two-tier hierarchy**: an offline root (10-20 year validity, self-signed, whose only job is signing intermediates — a handful of events, ever) above an online, HSM-backed **issuing intermediate** (3-5 year validity, does every real issuance, the higher-exposure component precisely because it's the one automation touches). Larger orgs sometimes insert a middle **policy CA** tier for cryptographic separation between environments (prod vs staging).

"Offline" done properly means the private key is generated *inside* an HSM (or a machine with no network hardware, ever) and never exists in plaintext outside that boundary, stored disconnected physically — not just logically — from any network, powered on only during a **key ceremony**: scripted, witnessed, often video-recorded, requiring **M-of-N quorum** (e.g., 3-of-5 named custodians physically present) so no single person can unilaterally invoke the root. A root key "encrypted on a laptop that occasionally connects to Wi-Fi" is not offline — it's just encrypted-at-rest online storage; the test is physical: could this key be exfiltrated by someone with network access alone and zero physical access?

An **HSM** is tamper-resistant hardware that generates/holds keys such that they're architecturally non-exportable — there's no API call, privileged or not, that returns the raw key; you can only ask it to perform an operation using a key it holds internally. Compromising the host gets an attacker signature-requesting ability for as long as their access lasts — serious, but fundamentally smaller than "owns the key forever, undetectably." CA-grade HSMs typically target FIPS 140-2/3 Level 3. Root and intermediate HSMs are used with opposite operational postures: the root's stays powered off between ceremonies; the intermediate's (or a Vault-backed equivalent) stays online continuously to service real-time issuance.

**Certificate Policy (CP)** answers *what and why* — what a cert issued under this CA promises to a relying party. **Certification Practice Statement (CPS)** answers *how* — the operational mechanics (ceremony procedure, custodians, validation logic, revocation SLAs) that fulfill that promise. Public CAs must publish both (RFC 3647); private CAs should keep the *thinking* even if it collapses into one lightweight internal doc, because skipping it is how governance quietly rots — a doc that says validation requires a ServiceAccount token, silently bypassed six months later by an undocumented "break-glass" role, is worse than no doc at all.

Trust distribution is now your job, not a vendor's: push the root into OS trust stores via MDM/config management, override language-runtime bundles (`CA_BUNDLE`/`SSL_CERT_FILE`), and use tools like `trust-manager` to sync a `ConfigMap` cluster-wide in Kubernetes. Get this wrong and every workload that missed the update starts failing chain validation the moment you rotate an intermediate — a self-inflicted, fleet-wide version of L5's expiry outage.

The architectural test for automation done right: **if the host running your CA automation is fully compromised, can the attacker mint certs?** Yes — bounded by whatever scoped role permits, which is expected. **Can they extract the intermediate's private key and mint certs forever, undetected, even after access is revoked?** With Vault/HSM-backed keys, no. With a raw key file in a Kubernetes Secret, yes — and that's the line between a contained incident and one forcing a full intermediate (or root) rotation. HashiCorp Vault's PKI secrets engine and Kubernetes `cert-manager` (pointed at a `vault`-type Issuer, never a bare `ca`-type Issuer holding the key directly) are the two dominant patterns for this.

**Prove it:** Simulate a root ceremony and intermediate signing with `openssl`, wire a Vault PKI intermediate and a scoped issuance role, then write a four-section design doc: hierarchy (tiers and validity), key storage (where each tier's key physically/logically lives), issuance policy (roles, max TTLs, required attestation), and automation path (exactly what touches the intermediate, and confirmation nothing ever touches the root after the initial ceremony).

---

## Level 10 — Architect-Level Judgment: Build vs Buy, Incident Response, Key Compromise

**Capability:** Treats "get a cert" as a single undifferentiated choice, or: has made and defended a real build-vs-buy PKI decision at architect level.

**Cluster:** Three build-vs-buy tiers and real criteria; the "cert expired unexpectedly" incident runbook; key-compromise detection, containment, mass revocation, and rotation at scale; root compromise as a categorically different event; post-quantum and CT as forward-looking ecosystem checks.

### Teaching

Everything through L9 was mechanism. L10 is judgment: given all that mechanism, who runs it, and what do you personally do the day it breaks? Think of PKI like a municipal water system — you don't finish it and walk away, you own leak detection and a plan for contamination day. The mindset shift: stop asking "is our PKI secure?" (yes/no) and start asking "when — not if — an outage or compromise happens, how long until we detect it, contain it, and who's authorized to act at 3am without a meeting?"

Build-vs-buy is really **three** options, not two, and conflating them causes bad decisions: **(1) Public CA + ACME** (Let's Encrypt et al.) — no CA infrastructure of your own, the only option for anything a browser must trust. **(2) Managed private PKI** (Venafi, AWS Private CA, Vault Cloud) — you get a private hierarchy for internal names/custom lifetimes without owning HSM custody or CP/CPS overhead yourself. **(3) Self-hosted private CA** (`step-ca`, EJBCA, your own Vault) — you own root/intermediate custody, HSM procurement, ceremonies, and CP/CPS authorship (L9). Nearly every real org runs at least two simultaneously — public CA for the marketing site, private CA for internal mTLS — so score the decision **per use case**, not once org-wide. Public-facing web traffic essentially always means public CA + ACME (you'd be re-solving trust-store distribution, already solved). Internal service identity essentially always means a private CA (public CAs structurally won't issue for internal names or SPIFFE URIs, and rate limits don't fit mesh-scale volume). Regulated environments needing a documented CP/CPS and FIPS-validated HSM custody usually need managed or self-hosted. A small team with no dedicated platform/security engineering should **not** self-host a CA at all — an unowned root key becomes the org's biggest unmanaged risk; the cost of self-hosting is never the software, it's the surrounding governance, forever, as long as anything trusts it.

**Incident response — "production cert expired unexpectedly"** is one of the most common Sev1s and almost always avoidable in hindsight. It happens despite automation because the renewal job failed silently weeks ago (a rotated credential nobody updated everywhere), the ACME challenge broke (a moved path, a DNS migration), rate limits were hit during a burst and the retry gave up, or — the classic misdirection — the *intermediate* expired while every leaf-expiry dashboard stayed green. Fast diagnosis (first five minutes): confirm it's actually a cert problem (not DNS/LB); check the *whole chain*, not just the leaf; determine scope (one node vs global); pull renewal automation logs immediately, since the failure happened days ago and the outage is a lagging indicator. Emergency reissuance must be **pre-scripted, not improvised** — a documented fallback challenge path independent of whatever broke, a known-good account key accessible without the down system, and the explicit goal of a short-validity bridge certificate deployed fast, buying hours to fix the automation properly without outage-pressure distorting judgment. The postmortem must answer one specific question: why didn't an alert fire at T-minus-14-days?

**Key-compromise response** is a different animal — expiry is a known clock you failed to beat; compromise is an unknown adversary possibly already acting, on their clock. Detection needs multiple sources because none catches everything: secret-scanning tools (the single most common real leak path — key material committed to git), SIEM/host IDS on key-file or HSM-API access, and **Certificate Transparency log monitoring**, which is frequently the *first* signal, sometimes arriving before any internal system notices. Containment happens *before* full root-cause analysis: isolate the affected host or revoke its credentials immediately; classify scope honestly (leaf compromise = local incident; intermediate compromise = everything it ever signed is suspect; root compromise = existential for the entire hierarchy). Mass revocation is published via CRL/OCSP but with eyes open — soft-fail means **revocation alone does not stop an active MITM using a stolen key**, it's a record of intent, not a guaranteed enforcement mechanism; if scope can't be cleanly enumerated, revoke the intermediate wholesale rather than under-scoping. **Rotation is what actually stops the bleeding**: generate entirely new keypairs (never re-wrap burned key material), issue and deploy new certs, cut over, then explicitly decommission the old ones — tracked, not left to passively expire. Automation is the difference between a rotation taking hours versus weeks; if your normal renewal pipeline can push a routine renewal, it can push an emergency one on the same mechanism — which is why rotation should be rehearsed as a **game day** in staging on a regular cadence, calmly, before it's ever needed under fire.

**Root key compromise** deserves separate treatment because cleanup is different in *kind*: distributing a brand-new root to every trust store that trusted the old one takes weeks to months for a public root (outside your control) or days to weeks for an internal one (inside your control but still slow at scale) — which is precisely why the practical response plan for root compromise is mostly about *preventing it from being usable in the first place* (offline storage, ceremony logs, physical security per L9) rather than cleaning up after, since cleanup at that level can be existential.

Two forward-looking forces worth tracking without necessarily acting today: **post-quantum migration** — NIST finalized ML-KEM/ML-DSA in 2024; the near-term risk is "harvest now, decrypt later" against long-confidentiality data, which bites PKI specifically in long-lived key material (don't mint a new 15-year root today without thinking about this); hybrid certificates carrying both classical and post-quantum signatures are already being piloted. **Certificate Transparency as an ecosystem-wide check** — since Chrome's 2018 enforcement, every publicly-trusted cert must be logged, making mis-issuance detectable by *anyone*, not just the compromised CA. Standing CT monitoring for every domain you own is a non-negotiable standing control, routinely the earliest available signal of both compromise and CA-side failure.

**Prove it:** Write a full architect-level PKI strategy memo covering all three required sections: a build-vs-buy table scored per use case with named justifications and a revisit trigger; a "cert expired unexpectedly" incident runbook with named owners and time targets at each stage; and a key-compromise response plan with detection sources, containment steps, mass-revocation approach (with its soft-fail limitation named explicitly), rotation-at-scale procedure, and a distinct escalation path for root/intermediate compromise.

---

## Glossary

**X.509** — The ITU-T standard (profiled for the internet by RFC 5280) defining the certificate data structure: issuer, subject, validity, public key, extensions.

**Certificate Authority (CA)** — An entity trusted to verify identity and sign certificates binding a public key to that identity; its own cert (or a chain to one) must already be trusted by the relying party.

**Root CA** — The self-signed top of a hierarchy, shipped in trust stores, private key kept offline because compromising it undermines every certificate it ever issued.

**Intermediate CA** — Signed by a root (or another intermediate), does day-to-day signing; lets the root stay offline while intermediates can be revoked and replaced individually.

**Leaf / end-entity certificate** — The certificate actually presented by a server or client; `CA:FALSE`, cannot sign other certificates.

**Certificate Signing Request (CSR)** — A PKCS#10 message containing a public key and identity claims, signed with the corresponding private key (proof of possession), submitted to a CA for issuance.

**Subject Alternative Name (SAN)** — The extension listing hostnames/IPs a cert is valid for; what TLS clients actually match, not the deprecated Common Name.

**Chain of trust** — The sequence of signatures (leaf → intermediate → root) a client verifies to establish trust.

**Trust store** — The curated list of root CA certificates an OS, browser, or runtime ships and trusts by default; these lists are maintained independently across vendors.

**Self-signed certificate** — A certificate whose issuer equals its subject, signed with its own key; cryptographically valid but confers no third-party-verified trust on its own.

**Domain Validation (DV)** — Verifies only domain control; no organizational identity checked; fully automatable.

**Organization Validation (OV)** — Adds legal-existence verification of the requesting org beyond domain control.

**Extended Validation (EV)** — The strictest, audited vetting tier; no longer given distinct browser UI treatment.

**Certificate Revocation List (CRL)** — A CA-published, periodically updated list of revoked serial numbers; scales poorly, can go stale between publications.

**OCSP (Online Certificate Status Protocol)** — Real-time single-certificate revocation status query to a CA responder; commonly soft-fails, providing weak protection against an active attacker.

**OCSP stapling** — The server periodically fetches and staples its own signed OCSP response into the handshake, removing the client's live dependency and the per-visitor privacy leak.

**ACME (Automatic Certificate Management Environment)** — RFC 8555 protocol for fully automated issuance and renewal via domain-control challenges.

**Let's Encrypt** — A free, automated public CA (ISRG) using ACME, issuing short-validity certificates; drove industry-wide TLS adoption.

**HTTP-01 / DNS-01 / TLS-ALPN-01 challenge** — The three ACME domain-control challenge types; DNS-01 is the only one supporting wildcard certificates.

**mTLS (mutual TLS)** — TLS extended so both client and server present and verify certificates, giving each side cryptographic identity.

**SPIFFE / SPIRE** — An open standard and reference implementation for issuing short-lived, verifiable workload identities (X.509 SVIDs) at scale.

**HSM (Hardware Security Module)** — Tamper-resistant hardware that generates/stores private keys such that they can never be extracted; used to protect root and intermediate CA keys.

**Certificate Policy (CP) / Certification Practice Statement (CPS)** — Governance documents: the CP defines what a CA promises about issuance; the CPS defines the concrete operational practices delivering on that promise.

**Certificate Transparency (CT)** — A public, append-only log system requiring CAs to publish every certificate issued, enabling detection of mis-issued or unexpected certificates.

**Key compromise** — A private key (leaf, intermediate, or root) is exposed or stolen, requiring revocation and reissuance to limit blast radius.

**Certificate pinning** — A client hardcodes an expected certificate or public key for a service, rejecting anything else even if otherwise chain-valid.

**Short-lived certificate** — A certificate with a deliberately brief validity window (hours to days), reducing reliance on revocation since a compromised-but-unrevoked cert expires quickly on its own.

**cert-manager** — A Kubernetes-native controller automating certificate issuance/renewal from ACME or private CAs, continuously reconciling `Certificate` resources.
