# Certificates & the Chain of Trust
> A certificate is a signed letter of introduction; validation is walking the signatures upward until you hit a root you already carry.

**Tier:** 7/10 - Who Do You Trust | **Lesson handle:** `certificates-chain-of-trust`

## Intuition

Rung 6 left one question dangling. TLS 1.3's Diffie-Hellman exchange gives you a channel nobody can eavesdrop on — but encrypted *to whom*? Ephemeral key agreement happily establishes a perfectly private channel with an attacker sitting in the middle. Encryption without authentication is a sealed envelope handed to a stranger.

The fix is old social technology: the letter of introduction. You show up at a bank in a foreign city carrying a letter — "the bearer is Ben Strumeyer, and he's good for it" — signed by someone the bank already knows. The bank doesn't trust *you*; it trusts the *signer*, and the signature transfers that trust to you.

A TLS certificate is exactly this. The server hands you a document saying "the holder of this public key is `example.com`," signed by a certificate authority (CA). You probably don't know that CA directly either — so the server also hands you the CA's own letter of introduction, signed by a bigger CA. You walk up the stack of letters until you reach a name you *do* know: one of the ~100-150 root certificates that shipped inside your operating system or browser. That pre-installed list — the **trust store** — is the bedrock. Everything else is signatures resting on signatures resting on that bedrock.

Two things follow from the metaphor and are worth holding onto for the whole lesson:

1. **A certificate asserts a binding, not goodness.** It says "this public key belongs to this name." It does not say the site is honest, safe, or well-run. A phishing site can have a perfectly valid certificate.
2. **Trust flows downhill from the roots.** If you can't trace an unbroken chain of valid signatures from the server's certificate up to a root in your local trust store, the connection fails — no matter how legitimate the server actually is. Most real-world certificate outages are exactly this: a legitimate server presenting a chain with a missing rung.

## What's actually happening

### What a certificate actually asserts

Concretely, an X.509 certificate (the format TLS uses, defined for the web in RFC 5280) is a data structure containing, among other fields:

- **Subject** — who this certificate is about. For web server certs, the names that matter live in the **Subject Alternative Name (SAN)** extension: a list of DNS names (and optionally IPs) the certificate is valid for, e.g. `example.com`, `*.example.com`. Modern browsers ignore the legacy Common Name field entirely and match against SAN only.
- **Subject's public key** — the key being vouched for.
- **Issuer** — the entity that signed this certificate.
- **Validity period** — `notBefore` and `notAfter` timestamps. Publicly-trusted web certificates are deliberately short-lived these days (roughly on the order of months, not years — the ecosystem has been ratcheting maximum lifetimes down over time), which is why automation like ACME/Let's Encrypt exists.
- **Extensions** — machine-readable constraints: `basicConstraints` (is this a CA certificate allowed to sign other certs, or a leaf that may not?), `keyUsage` / `extendedKeyUsage` (what the key may be used for, e.g. TLS server authentication), and pointers for revocation checking.
- **The issuer's signature** over all of the above.

Read that list again and notice what's *not* in it: nothing about the organization's trustworthiness, business legitimacy, or content. For the common **Domain Validation (DV)** certificate, the CA verified exactly one thing before signing: that the requester controls the domain (typically by answering an ACME challenge — serving a token over HTTP or publishing a DNS record). That's it. **OV** and **EV** certificates add vetting of the legal entity, but browsers no longer give them meaningful UI distinction, and the security model of the web rests on DV.

So the precise claim a certificate makes is:

> "The party holding the private key matching this public key controlled these DNS names at issuance time, and I, the issuer, attest to that binding until `notAfter`."

During the TLS 1.3 handshake (rung 6), the server proves it *is* that party via the `CertificateVerify` message — a fresh signature, made with the certificate's private key, over a transcript hash of the handshake so far. Certificate says "this key is example.com"; CertificateVerify says "and I hold that key, live, in this very handshake." You need both. A stolen certificate file alone is useless without the private key, which never leaves the server.

### The three-tier chain: leaf, intermediate, root

In practice the chain almost always has exactly three tiers:

```mermaid
graph TD
    R["Root CA certificate<br/>self-signed, in YOUR trust store<br/>private key offline in an HSM"] -->|signs| I["Intermediate CA certificate<br/>sent by the server<br/>does the day-to-day signing"]
    I -->|signs| L["Leaf (end-entity) certificate<br/>sent by the server<br/>SAN: example.com<br/>basicConstraints: CA=false"]
    L -->|CertificateVerify proves<br/>live possession of| K["Server's private key"]

    style R fill:#2d6a4f,color:#fff
    style I fill:#40916c,color:#fff
    style L fill:#74c69d,color:#000
```

**The root lives on your machine and never travels; the server sends the leaf plus intermediates; validation is walking the signatures from leaf back up to your local root.**

Why the middle tier at all? Because root private keys are catastrophically valuable — compromise one and you can impersonate any site on the internet for every client trusting it. So roots are kept *offline*, in hardware security modules, sometimes literally in safes, and used only rarely: to sign intermediate certificates. The intermediates hold the keys that do the daily work of issuing leaf certificates. If an intermediate is compromised, it can be revoked and replaced without the near-impossible task of rotating a root out of billions of devices. It's the same reason a bank's vault key doesn't sit in the teller's drawer — tellers get cash drawers with limited float.

Two structural facts that trip people up:

- **Roots are self-signed.** At the top there is nobody left to vouch for you, so a root signs itself. Its authority comes not from the signature but from *presence in the trust store* — your OS or browser vendor decided, through root-program audits and policy, to ship it. Trust bottoms out in a list, not in math. (This also means a self-signed certificate isn't inherently broken — it's simply a root nobody agreed to install.)
- **The server sends the chain, minus the root.** TLS servers are supposed to send the leaf followed by every intermediate needed to reach a root. Clients ignore any root the server sends (they use their own copy). The single most common misconfiguration in the wild is a server sending *only* the leaf — see Pitfalls.

### Chain validation, step by step

When your client receives the certificate chain, it must answer: *does an unbroken line of valid signatures connect this leaf to a root I trust, and is the leaf actually for the host I dialed?* Conceptually:

```mermaid
flowchart TD
    A[Receive leaf + intermediates from server] --> B{Does the hostname I requested<br/>match a SAN entry on the leaf?}
    B -- no --> X1[FAIL: hostname mismatch]
    B -- yes --> C{Is current time within<br/>notBefore..notAfter for every cert?}
    C -- no --> X2[FAIL: expired or not yet valid]
    C -- yes --> D{Can I build a path: each cert's signature<br/>verifies under its issuer's public key,<br/>terminating at a root in my trust store?}
    D -- no --> X3[FAIL: unknown issuer / incomplete chain / untrusted root]
    D -- yes --> E{Constraints OK? Intermediates have CA=true,<br/>leaf is CA=false, key usage permits TLS server auth,<br/>path length limits respected}
    E -- no --> X4[FAIL: constraint violation]
    E -- yes --> F{Revocation check passes<br/>or is soft-failed?}
    F -- revoked --> X5[FAIL: certificate revoked]
    F -- ok --> G[Chain valid — proceed to verify<br/>CertificateVerify over the handshake transcript]
```

**Every arrow is a separate way for a perfectly encrypted connection to be correctly refused — hostname, time, path, constraints, and revocation are independent checks.**

A few of these deserve emphasis:

**Hostname matching is part of validation, not an afterthought.** A valid chain for `other-site.com` presented on a connection to `example.com` must fail. Attackers with *some* legitimate certificate would otherwise impersonate anyone. Wildcards match exactly one label: `*.example.com` covers `api.example.com` but neither `example.com` itself nor `a.b.example.com`.

**Path building can be genuinely hard.** Real-world CAs cross-sign each other (one CA's intermediate is signed by *two* different parents, so clients with older trust stores can still find a path), and there may be multiple valid paths of different lengths. Robust clients treat it as a graph search, not a linked-list walk. This is why the same server can validate fine in Chrome but fail with an old embedded device's TLS library: different trust stores, different path-building smarts.

**Constraints prevent privilege escalation.** Without `basicConstraints: CA=false` enforcement, anyone with a leaf certificate for their own website could use its key to sign a certificate for `google.com`, and the signatures would all check out. Historically, failures to enforce exactly this check produced serious vulnerabilities in TLS implementations — the constraint check is load-bearing, not bureaucratic.

**Time is checked on *your* clock.** A client with a badly skewed clock will reject valid certificates ("not yet valid") or accept expired ones. Embedded devices with dead RTC batteries fail TLS in exactly this way.

### Revocation: the weak leg

What if a private key leaks *before* the certificate expires? The certificate is now a valid-looking letter of introduction in a thief's hands. Revocation is the mechanism for un-saying a signature, and it is the least satisfying part of the whole system.

- **CRL (Certificate Revocation List):** the CA periodically publishes a signed list of revoked serial numbers; clients download and consult it. Simple, but lists grow large and staleness windows exist between publications.
- **OCSP (Online Certificate Status Protocol):** the client asks the CA's OCSP responder in real time, "is serial number N still good?" Fresher — but now every TLS connection leaks your browsing target to the CA (privacy), adds latency, and raises a hard question: what if the responder is down?

That question is the crux. If clients **hard-fail** (no OCSP answer → refuse the connection), then every CA outage becomes a partial internet outage, and an attacker who can block your OCSP traffic can block your browsing. So mainstream browsers historically chose to **soft-fail**: no answer → proceed anyway. Which means a man-in-the-middle who holds a stolen key can usually also block your revocation check and sail through. Adam Langley's famous framing: a soft-fail revocation check is a seatbelt that snaps in a crash — it only works when you're not under attack.

Mitigations the ecosystem actually leans on:

- **OCSP stapling:** the *server* fetches a short-lived, signed OCSP response and staples it into the TLS handshake. Fixes privacy and latency; the client gets freshness without calling the CA.
- **Short-lived certificates:** if certs expire in weeks-to-months instead of years, the revocation window shrinks toward irrelevance. This is the quiet strategic direction of the whole ecosystem — make expiry do revocation's job.
- **Pushed revocation sets:** browsers ship curated, compressed lists of high-value revocations (e.g. Chrome's CRLSets, Firefox's CRLite) out-of-band, so the most dangerous revocations don't depend on a live check at handshake time.
- **Certificate Transparency (CT):** adjacent but worth knowing — CAs must log every issued certificate to public, append-only logs, and browsers require proof of logging. CT doesn't prevent mis-issuance; it makes it *detectable*, so a rogue or compromised CA issuing a fake `example.com` cert gets caught by monitors watching the logs.

### SNI and ALPN: the two hints in the ClientHello

Two TLS extensions ride in the ClientHello and belong in this rung because both shape which certificate you get and what runs over the connection:

**SNI (Server Name Indication)** solves a chicken-and-egg problem. One IP address hosts hundreds of sites (every CDN edge, every shared host). The server must present the right certificate — but the certificate is sent *during* the handshake, before any HTTP `Host:` header exists. So the client states the hostname it wants inside the ClientHello itself, and the server uses it to select the certificate. Without SNI, virtual hosting behind one IP with distinct certificates would be impossible. The privacy wrinkle: in standard TLS 1.3, the ClientHello is sent in the clear, so SNI leaks which site you're visiting to any on-path observer even though everything after the key exchange is encrypted — this is precisely what network-level domain blocking keys on, and what the Encrypted Client Hello (ECH) effort aims to close.

**ALPN (Application-Layer Protocol Negotiation)** answers a different question in the same round trip: once this channel is up, *what protocol speaks over it?* The client lists what it can do (`h2`, `http/1.1`); the server picks one and echoes the choice in its handshake response. This is how HTTP/2 gets negotiated without spending an extra round trip — which matters after rung 5 taught you that round trips are the currency. ALPN is also the hinge into rung 9: `h3` rides a different discovery path, but the "negotiate the application protocol during the security handshake" idea carries straight into QUIC, where ALPN is mandatory.

Handy way to keep them straight: **SNI selects the certificate; ALPN selects the protocol.** Both are stated up front so zero extra round trips are spent on either question.

### Worked example: reading a real chain

Here's the shape of what you'll see when you pull a real chain (do it yourself in the workflow below). Connecting to a typical Let's Encrypt-secured site:

- **Depth 0 (leaf):** subject SAN `example-site.com`, `www.example-site.com`; issuer `R11` (a Let's Encrypt intermediate); validity ~90 days; `CA:FALSE`; extendedKeyUsage includes TLS server auth.
- **Depth 1 (intermediate):** subject `R11`; issuer `ISRG Root X1`; `CA:TRUE, pathlen:0` (may sign leaves, may not sign further CAs); validity measured in years.
- **Depth 2:** `ISRG Root X1` — *not* actually sent in a well-configured chain; your client finds it in its own trust store, self-signed, valid for decades.

The story the chain tells: ISRG's root key (offline, ceremony-guarded) signed R11 once; R11's key (online, automated) signs millions of 90-day leaves via ACME; your OS vendor put ISRG Root X1 in the trust store after auditing ISRG's root program compliance. Three signatures, three very different custody regimes, one unbroken line from a web server's key to a decision your OS vendor made on your behalf.

> **Common misconception:** "The padlock means the site is safe / legitimate." No. The padlock means (a) the channel is encrypted and (b) you're talking to a party that controlled that DNS name when a CA checked, recently. `paypal-account-verify.example` can hold a flawless DV certificate. Certificates authenticate *identity of a name-holder*, never *intent or trustworthiness*. Phishing sites overwhelmingly serve valid TLS precisely because users were trained to equate the padlock with safety.

> **Common misconception:** "Expired certificate = the crypto stopped working." The math works identically one second after `notAfter`. Expiry is a *policy* boundary: it bounds how long a stolen key stays useful, forces re-verification of domain control, and (given weak revocation) is the ecosystem's most reliable kill switch. That's also why "just make certs valid for 10 years" is the wrong fix for expiry outages — automation is the fix.

## The workflow (copy this)

Goal: given any HTTPS endpoint, inspect and validate its chain by hand, and diagnose the standard failure modes. All commands use `openssl` (preinstalled on macOS/Linux; on Windows use Git Bash — it ships one).

**Step 1 — Pull the chain the server actually sends.**

```bash
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null
```

`-servername` sets SNI — omit it against a CDN and you'll often get a default/mismatched certificate, which is itself an instructive failure. `-showcerts` prints every certificate the server sent (leaf first). Note the `Certificate chain` section: `s:` lines are subjects, `i:` lines are issuers. Verify the linkage by eye: depth-0's issuer should equal depth-1's subject.

**Step 2 — Decode the leaf.**

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -text
```

Find and read: `Subject Alternative Name` (the names that actually count), `Validity` (how long?), `Issuer`, `Basic Constraints` (should be `CA:FALSE`), `Authority Information Access` (OCSP URL and issuer-cert URL), and the CT `SCT` list if present.

**Step 3 — Check the verdict and the ALPN result.**

In the `s_client` output, look for `Verify return code: 0 (ok)` — anything else names the failure (`unable to get local issuer certificate` = incomplete chain or unknown root; `certificate has expired`; etc.). Add `-alpn h2,http/1.1` to the command and find the `ALPN protocol: h2` line to watch protocol negotiation happen inside the handshake.

**Step 4 — Reproduce the classic failures deliberately.** The internet keeps a set of intentionally broken endpoints for exactly this (badssl.com hosts expired, wrong-host, self-signed, untrusted-root, and incomplete-chain test pages). Run Step 1 against each and match the error to the flowchart above. Ten minutes here builds more diagnostic instinct than a month of reading.

**Step 5 — Verify a chain offline.** Save the leaf and intermediate from Step 1's `-showcerts` output into `leaf.pem` and `int.pem`, then:

```bash
openssl verify -untrusted int.pem leaf.pem
```

`-untrusted` means "here are candidate intermediates, trust them only if the path reaches my real trust store." Delete `-untrusted int.pem` and watch verification fail with `unable to get local issuer certificate` — you have just reproduced, on your desk, the number-one production TLS outage.

**Step 6 — When diagnosing a real incident**, run this decision order: (1) expired? check `Validity` on every cert in the chain, intermediates expire too; (2) hostname? compare SAN list against the exact name dialed; (3) chain complete? count certificates in `-showcerts`, one is almost always a bug; (4) trust store? does the *client that's failing* (old Android, embedded device, corporate machine with a TLS-intercepting proxy) carry the needed root; (5) clock? check the failing client's system time.

## Produce the artifact

Build a one-page **chain audit** of three real sites and one broken one. Concretely:

1. Pick three HTTPS sites you use (ideally: one big-tech site, one Let's Encrypt-backed small site, one site behind a CDN).
2. For each, using the workflow above, record: number of certs sent, subject/issuer at each depth, leaf SAN list, leaf validity window length, issuing CA, ALPN protocol negotiated, and the verify return code.
3. Run the same capture against `expired.badssl.com` and `incomplete-chain.badssl.com`, and record the exact error text each produces.
4. Finish with three written sentences: (a) which root in *your* trust store each chain terminates at, (b) which failure mode each broken endpoint exhibited and which flowchart box caught it, (c) one number that surprised you (chain length, validity period, SAN count — something concrete).

Done means: you can hand the page to someone and they could tell, for each site, exactly who vouched for it and how the vouching would break.

## Pitfalls

- **Serving the leaf without intermediates.** The top production TLS failure. Browsers often mask it (they cache intermediates from prior visits or fetch them via the AIA URL), so "works in Chrome, fails in curl / Python / the mobile app / the payment webhook" is the classic signature. Always configure the *full chain* file (`fullchain.pem`, not `cert.pem`) and verify with a cold client.
- **Letting intermediates or roots expire out from under you.** You renew the leaf religiously; meanwhile the intermediate you baked into a config years ago, or a root that old clients depend on, ages out. Chain expiry failures on devices that can't update their trust store are a recurring ecosystem-wide event — old Android versions and IoT fleets are the perennial victims.
- **Testing without SNI.** `openssl s_client -connect ip:443` without `-servername` gets you whatever default certificate the far end serves. You conclude "cert is wrong!" when your test was. Same trap in reverse: monitoring probes that dial by IP without SNI produce false alarms.
- **Trusting the padlock as a phishing defense**, or shipping a product whose security story is "it's HTTPS so it's fine." HTTPS authenticates the name, encrypts the channel — full stop. Authorization, content integrity of your *application*, and counterparty legitimacy are your job.
- **Assuming revocation will save you after a key compromise.** Given soft-fail clients, treat revocation as best-effort damage limitation. The real responses are: rotate the key, reissue, revoke anyway (it helps clients with pushed revocation lists), and keep lifetimes short so exposure windows stay small.
- **Wildcard overreach.** One `*.example.com` key on forty servers means one compromised box impersonates every subdomain. Prefer per-service certificates (automation makes this cheap) or at least keep wildcards off low-trust hosts.
- **Fighting corporate TLS interception.** On managed corporate machines, a proxy often terminates TLS and re-signs traffic with an enterprise root pushed into the trust store. Your app seeing "wrong issuer: SomeCorp Proxy CA" isn't an attack or your bug — it's the deployment environment. Pinning certificates inside apps collides with exactly this, which is why pinning is now generally discouraged outside tightly controlled ecosystems.

## Terms used

- **X.509** — the standard certificate format; RFC 5280 profiles it for the internet.
- **Leaf / end-entity certificate** — the server's own certificate; may not sign others.
- **Intermediate CA** — online CA that signs leaves; itself signed by a root.
- **Root CA** — self-signed anchor whose authority comes from trust-store membership; key kept offline.
- **Trust store** — the OS/browser's shipped list of trusted root certificates.
- **SAN (Subject Alternative Name)** — the extension listing DNS names a cert is valid for; the only name field modern clients match.
- **DV / OV / EV** — domain- / organization- / extended-validation issuance levels; DV (proof of domain control only) is the web's baseline.
- **basicConstraints / keyUsage** — extensions constraining whether a cert may act as a CA and what its key may do.
- **CertificateVerify** — TLS 1.3 handshake message proving live possession of the certificate's private key (rung 6).
- **CRL / OCSP / OCSP stapling** — revocation via published lists, live status queries, or server-attached fresh status proofs.
- **Soft-fail vs hard-fail** — proceeding vs refusing when a revocation check can't complete.
- **Certificate Transparency (CT)** — mandatory public logs of issued certificates; makes mis-issuance detectable.
- **Cross-signing** — one intermediate signed by multiple parents so older trust stores can still build a path.
- **SNI** — ClientHello extension naming the desired host so the server picks the right certificate.
- **ALPN** — ClientHello extension negotiating the application protocol (e.g. `h2`) during the handshake.
- **ACME** — the automated issuance protocol (Let's Encrypt et al.) that makes short-lived certs operationally sane.

## Going deeper

- RFC 5280 (X.509 PKI profile) §4 for certificate fields and §6 for the path-validation algorithm — the flowchart above, in normative form.
- RFC 8446 §4.4.2-4.4.3 (Certificate, CertificateVerify) for how the chain plugs into the TLS 1.3 handshake you learned in rung 6.
- RFC 6066 (SNI) and RFC 7301 (ALPN) — both short and readable.
- Grigorik, *High Performance Browser Networking*, ch. 4 — TLS including chain size and OCSP stapling as *performance* concerns, a useful second angle.
- Adam Langley's blog posts on revocation ("no, don't enable revocation checking") for the canonical soft-fail argument; Certificate Transparency's site (certificate.transparency.dev) for the detection-over-prevention design.
- Look up the Encrypted Client Hello (ECH) draft to see how the SNI privacy leak is being closed — it reuses machinery you'll meet again in QUIC.
- This rung feeds rung 8 directly: resumption tickets let you skip re-sending and re-validating this entire chain — which is exactly why they're worth their own lesson.

## Check yourself

1. State precisely what a DV certificate asserts, and name two things people commonly believe it asserts that it does not.
2. Your API works in every browser but a partner's Python script fails with `unable to get local issuer certificate`. What is the most likely cause, why do browsers hide it, and how do you confirm it with openssl?
3. Why are root CA keys kept offline while intermediates sign millions of certificates — what failure does the middle tier make survivable?
4. Explain why browsers soft-fail OCSP, why that makes live revocation checks nearly useless against an active man-in-the-middle, and name two mechanisms the ecosystem uses instead.
5. One IP serves 200 different sites over HTTPS, and the client speaks HTTP/2 from the first application byte with no extra round trip. Which two ClientHello extensions make each of those facts possible, and what does each one carry?

<details><summary>Answers</summary>

1. It asserts that the holder of the certificate's private key demonstrated *control of the listed DNS names* to the issuing CA at issuance time, binding name to public key until expiry. It does **not** assert the site is safe, legitimate, or trustworthy (phishing sites hold valid certs), and it does **not** assert anything about the organization behind the domain (that's OV/EV vetting, which DV skips entirely).
2. The server is sending only the leaf certificate without the intermediate (incomplete chain). Browsers hide it because they cache intermediates from earlier visits or fetch them via the certificate's AIA URL; strict cold clients do neither. Confirm with `openssl s_client -showcerts -servername host -connect host:443` and count the certificates sent — one instead of two-plus. Fix by serving the full chain (e.g. `fullchain.pem`).
3. A compromised root cannot realistically be revoked — it lives in billions of trust stores that update slowly or never, so its compromise breaks trust in everything beneath it, potentially for years. Keeping the root offline (used only to sign intermediates in rare ceremonies) minimizes its exposure. If an *intermediate* is compromised, the root revokes and re-signs a replacement, and the ecosystem recovers without touching client trust stores.
4. Hard-fail would turn every OCSP responder outage into a mass connectivity outage and would let any attacker who can block a small amount of traffic block all TLS. So browsers proceed when no answer arrives — but an active MITM who stole a key can also block the OCSP query, so the check fails exactly when it's needed (Langley's snapping seatbelt). Instead the ecosystem uses OCSP stapling (server attaches a fresh signed status), short certificate lifetimes (expiry bounds the damage window), browser-pushed revocation sets (CRLSets/CRLite), and Certificate Transparency to detect mis-issuance.
5. **SNI** carries the target hostname in the ClientHello, letting the server choose the matching certificate among its 200 before the certificate must be sent. **ALPN** carries the client's ordered list of application protocols (`h2, http/1.1`); the server's choice comes back inside the handshake, so HTTP/2 is agreed with zero additional round trips.

</details>

## TL;DR

- A certificate binds a **public key to DNS names**, signed by a CA; it asserts control of a name, never trustworthiness — the padlock is not a safety rating.
- Trust is a three-tier chain: **leaf → intermediate → root**, where the root lives in your local **trust store** and its key lives offline; validation walks signatures upward to that anchor.
- Validation = hostname-vs-SAN match + validity window + signature path to a trusted root + constraint checks (`CA:false` on leaves is load-bearing) + best-effort revocation.
- `CertificateVerify` (rung 6) proves *live possession* of the key; the certificate alone proves nothing about who you're currently talking to.
- The #1 real-world failure is an **incomplete chain** (leaf without intermediate): works in browsers, fails in strict clients. #2 is expiry — including *intermediate* expiry on devices with frozen trust stores.
- **Revocation is the weak leg**: soft-fail OCSP collapses under an active attacker; the ecosystem compensates with stapling, short-lived certs, pushed revocation lists, and Certificate Transparency (detection, not prevention).
- **SNI** picks the certificate; **ALPN** picks the application protocol — both stated in the ClientHello, costing zero extra round trips.
- Expiry is policy, not broken math: short lifetimes are the ecosystem's substitute for reliable revocation, and automation (ACME) is the fix for expiry outages.
- Diagnostic order for cert incidents: expiry → hostname/SAN → chain completeness → client trust store → client clock.
