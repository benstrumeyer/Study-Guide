# L04 — The TLS Handshake: Where Certificate Validation Actually Happens

## Intuition

The padlock icon in a browser is not a single yes/no check. It's the visible summary of a bouncer's checklist. The bouncer (your TLS client — browser, curl, a service mesh sidecar) looks at an ID card (the certificate) and asks four separate questions before waving anyone through:

1. Is this ID still valid, or has it expired / not started yet?
2. Was this ID issued by an authority I actually recognize, through a chain I can verify link by link?
3. Does the photo on the ID match the face in front of me — does the name on the certificate match the hostname I tried to connect to?
4. Is the person holding the ID the same person it was issued to, or did they just find it on the ground?

Only after all four pass does the bouncer let the connection through. Critically, the bouncer never asks "is this person trustworthy?" A valid ID proves identity, not character. That distinction — TLS validates *who you're talking to*, not *whether you should trust them* — is the single most misunderstood fact in this entire subject, and it's why phishing sites have had valid padlocks for a decade.

This lesson is about making that checklist concrete: which protocol message carries the certificate, which client-side code runs the checks, and exactly which conditions cause a hard abort versus a silent pass.

## What's actually happening

**Where the certificate rides in the handshake.** The exact framing differs between TLS 1.2 and TLS 1.3, and the difference matters for what an eavesdropper can see.

TLS 1.2 (still common on older servers and embedded devices):

```
Client                                          Server
  ClientHello            -------->
                          <--------      ServerHello
                                          Certificate*
                                          ServerKeyExchange*
                                          ServerHelloDone
  ClientKeyExchange
  ChangeCipherSpec
  Finished                -------->
                          <--------      ChangeCipherSpec
                                          Finished
  Application Data        <------->      Application Data
```

The `Certificate` message is sent in the clear, right after `ServerHello`, before any encryption keys exist. Anyone sniffing the wire sees the full chain unencrypted.

TLS 1.3 (RFC 8446, now the default everywhere that matters):

```
Client                                          Server
  ClientHello
  + key_share             -------->
                          <--------      ServerHello
                                          + key_share
                                          {EncryptedExtensions}
                                          {Certificate}
                                          {CertificateVerify}
                                          {Finished}
  {Finished}               -------->
  Application Data         <------->      Application Data
```

In 1.3, both sides derive handshake traffic keys immediately after the key-share exchange, so `Certificate`, `CertificateVerify`, and `Finished` are all *encrypted* — wrapped in `{ }` above. This buys certificate privacy from passive eavesdroppers (your ISP can't see which cert a server presented just by watching the handshake) but it does **not** mean the peer is authenticated yet. Encryption and authentication are separate properties. A passive attacker can't read the cert; an active MITM without the private key still can't complete the handshake, because of the next point.

**Proof of possession is a separate step from "the cert was sent."** Presenting a certificate proves nothing by itself — certificates are public documents, anyone can copy one off the wire. The protocol has to force the server to prove it holds the *private key* matching the certificate's public key:

- TLS 1.3: the `CertificateVerify` message is a signature, made with the leaf certificate's private key, over a running hash of the entire handshake transcript so far. The client verifies that signature against the public key it just received in `Certificate`. No valid signature, no connection.
- TLS 1.2 with ephemeral (EC)DHE ciphers: `ServerKeyExchange` carries a signature over the DH/ECDH parameters, signed the same way.
- TLS 1.2 with static RSA key exchange (obsolete, disabled almost everywhere now): there's no explicit signature — the client encrypts the pre-master secret *to* the certificate's public key, and only the real private-key holder can decrypt it and derive matching session keys. Possession is proven implicitly, by the handshake simply working.

So "certificate validation" is really two independent things happening at once: a **cryptographic proof of key possession** (protocol-level, always enforced or the handshake fails outright) and a **policy decision about whether to trust that key's identity** (client-side logic, described next). A misconfigured client can get the crypto proof right and still connect to an attacker if it skips the policy checks — this is exactly the class of bug that CVE databases are full of ("app disables cert validation for testing, ships to prod").

**The four policy checks, in the order a conforming client runs them:**

1. **Chain building and path validation (RFC 5280).** The client takes the leaf certificate plus whatever intermediates the server sent in the `Certificate` message, and tries to build a path from the leaf up to a root that already lives in its local trust store (OS keychain, browser store, or a custom CA bundle). If the server didn't send a needed intermediate, some clients will fetch it via the **Authority Information Access (AIA)** extension's `caIssuers` URL — but this is a fallback, not something to rely on; it adds latency and not every client implements it (notably, most non-browser TLS stacks and mobile apps don't). For every certificate in the chain, the client checks: is the issuer's signature on this cert valid, does the issuing cert have `basicConstraints: CA:TRUE` (a leaf can't sign other certs), is any `pathLenConstraint` respected, and does `keyUsage`/`extendedKeyUsage` permit this role (e.g., `keyCertSign` on the intermediate, `serverAuth` EKU on the leaf).

2. **Validity window, on every certificate in the chain, not just the leaf.** Each cert carries `notBefore` and `notAfter` timestamps. The client's local clock must fall inside that window for *each* cert — leaf, every intermediate, and (for some validators) the root. One expired intermediate breaks the whole chain even if the leaf is fresh. This is also where bad system clocks bite: a device with clock drift or a dead CMOS battery can reject perfectly valid certificates because its notion of "now" falls outside `notBefore`/`notAfter`.

3. **Hostname verification against the Subject Alternative Name (SAN).** The client compares the hostname it *intended to connect to* (what it put in the TLS SNI extension and/or the URL) against the `dNSName` entries in the leaf certificate's SAN extension. Wildcard entries like `*.example.com` match exactly one label (`api.example.com`, yes; `a.b.example.com`, no; `example.com` itself, no — the wildcard doesn't cover the base domain). The **Common Name (CN) field is deprecated for this purpose.** RFC 2818 (2000) originally allowed falling back to CN if no SAN was present; RFC 6125 (2011) deprecated that fallback; Chrome 58 (2017) and subsequent releases of every major browser stopped honoring CN entirely — a certificate with a CN but no matching SAN now fails hostname verification outright, full stop, no fallback. If you still see CN-based validation working, you're looking at a legacy internal client library, not a browser.

4. **Revocation status.** The client should also confirm the leaf hasn't been revoked, via CRL, OCSP, or (increasingly) an OCSP-stapled response attached to the handshake. This lesson only flags where it sits in the sequence — the mechanics, why OCSP soft-fail is a known weak point, and the industry's shift toward short-lived certificates as a replacement, are covered in [L06](./L06-revocation-crl-ocsp-stapling.md).

**Validation only runs on a full handshake — resumed connections skip it.** Both TLS 1.2 session resumption (session IDs / session tickets) and TLS 1.3's PSK-based resumption (including 0-RTT) exist specifically to avoid repeating the expensive parts of a full handshake, and the `Certificate`/`CertificateVerify` exchange is the most expensive part. When a client reconnects to a server it already validated, it can present a session ticket instead of re-running the entire checklist; the server's identity is trusted by reference to the earlier full handshake, not re-verified. This is a deliberate performance tradeoff, not a bug, but it has two real consequences worth knowing: first, if a certificate is revoked *between* the original handshake and a resumed session, the resumed session may not notice, because revocation checking (step 7) doesn't re-run either — this is one of the reasons short session-ticket lifetimes matter operationally. Second, 0-RTT data (application data sent in the client's very first flight, before the server has even responded) is sent before *any* validation of the current connection has happened; it rides entirely on trust established in a prior handshake, plus replay-risk caveats that are out of scope here but worth knowing exist.

**What passing all four actually guarantees — and what it doesn't.** A successful validation means: *the entity you're talking to controls the private key for a certificate that a CA you trust issued for this specific hostname, within its validity window.* That's it. For a Domain Validated (DV) certificate — the overwhelming majority of certs on the internet, free and automated via Let's Encrypt — that's *all* it means. It says nothing about who registered the domain, what the business behind it does, or whether the content is safe. Phishing operators buy lookalike domains (`paypa1-secure.com`) and get valid DV certs in minutes; the padlock shows up right next to the scam. Organization Validated (OV) and Extended Validation (EV) certs add identity vetting of the *operator*, but browsers stopped surfacing EV's extra vetting in the UI (Chrome removed the green company-name bar around 2019) precisely because users treated "has a padlock" and "is legitimate" as the same thing, and that conflation was actively dangerous. TLS validation is a statement about cryptographic identity of an endpoint, not a character reference.

## The workflow

This is the sequence a conforming TLS client actually executes at connect time, with the abort condition for each step:

1. **TCP connect**, then send `ClientHello` including the target hostname in the SNI extension. (Without SNI, a server hosting multiple sites on one IP can't know which certificate to present — this is why bare IP connections to multi-tenant hosts often serve the wrong cert.)
2. **Receive `ServerHello` + `Certificate` message.** Extract the leaf certificate and any intermediates sent.
3. **Build a path to a trusted root.** Try the certs the server sent first; if incomplete, optionally chase AIA `caIssuers` URLs. *Abort: `unknown_ca` alert if no trusted root can be reached.*
4. **Validate the chain per RFC 5280** — signatures, basic constraints, key usage, path length. *Abort: `bad_certificate` or `unknown_ca`.*
5. **Check validity window on every cert in the chain.** *Abort: `certificate_expired` if `notAfter` has passed, or effectively the same failure if `notBefore` is in the future.*
6. **Match hostname against leaf SAN entries**, applying wildcard rules, ignoring CN. *Abort: `certificate_unknown` / hostname mismatch error (browser-surfaced as `ERR_CERT_COMMON_NAME_INVALID` in Chrome, ironically named after the field it no longer uses).*
7. **Check revocation status** (CRL / OCSP / stapled OCSP). *Abort or soft-fail depending on client policy — see L06.*
8. **Verify proof of possession** — validate `CertificateVerify`'s signature (TLS 1.3) or the key-exchange signature (TLS 1.2 ephemeral). *Abort: `decrypt_error` or handshake simply fails to complete.*
9. **All checks pass →** derive session keys, send `Finished`, begin exchanging encrypted application data. Only now does the padlock render.

Any single failure in steps 3–8 is fatal by default in every major browser and standard TLS library — there is no partial trust. The only place operators get to make a policy choice is revocation soft-fail (step 7), which is why that step gets its own lesson.

Mapping each failure to what you'll actually see when debugging one:

| Check that failed | TLS alert sent | Chrome error | curl / OpenSSL error | Root cause you're usually chasing |
|---|---|---|---|---|
| Chain doesn't reach a trusted root | `unknown_ca` (48) | `NET::ERR_CERT_AUTHORITY_INVALID` | `unable to get local issuer certificate` | Server omitted an intermediate, or client trust store is missing/outdated a root |
| Chain signature or constraint invalid | `bad_certificate` (42) | `NET::ERR_CERT_INVALID` | `certificate signature failure` | Corrupted chain, wrong intermediate paired with leaf, or a CA cert used past its role (e.g., leaf used to sign another cert) |
| Validity window failed | `certificate_expired` (45) | `NET::ERR_CERT_DATE_INVALID` | `certificate has expired` / `certificate is not yet valid` | Renewal missed, or client clock is wrong |
| Hostname/SAN mismatch | `certificate_unknown` (46) | `NET::ERR_CERT_COMMON_NAME_INVALID` | `hostname does not match` | Wrong cert bound to this SNI/vhost, or wildcard doesn't cover this subdomain depth |
| Revoked (hard-fail policy) | `certificate_revoked` (44) | `NET::ERR_CERT_REVOKED` | `certificate revoked` | Compromised key rotated out — see L06 |
| Proof-of-possession failed | `decrypt_error` (51) | connection simply fails/resets | `bad signature` | Server misconfigured (private key doesn't match presented cert) — not something an operator hits in normal use, mostly a sign of broken cert/key deployment automation |

## Produce the artifact

Capture one real handshake and annotate it against the checklist above. Two ways to do it — pick whichever tool you have handy.

**Option A — `openssl s_client` (fastest, text output you can annotate directly):**

```bash
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null 2>/dev/null
```

You'll get output shaped like this — annotate each section:

```
CONNECTED(00000003)
depth=2 C = US, O = Internet Security Research Group, CN = ISRG Root X1
verify return:1
depth=1 C = US, O = Let's Encrypt, CN = R3
verify return:1
depth=0 CN = example.com
verify return:1
---
Certificate chain
 0 s:CN = example.com                                   <- ANNOTATE: leaf, index 0
   i:C = US, O = Let's Encrypt, CN = R3                  <- ANNOTATE: issuer = intermediate below
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----
 1 s:C = US, O = Let's Encrypt, CN = R3                  <- ANNOTATE: intermediate, index 1
   i:C = US, O = Internet Security Research Group, CN = ISRG Root X1  <- ANNOTATE: chains to root
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----
---
Server certificate
subject=CN = example.com
issuer=C = US, O = Let's Encrypt, CN = R3
---
No client certificate CA names sent
---
SSL handshake has read 3247 bytes and written 372 bytes
Verification: OK                                          <- ANNOTATE: overall verdict
---
```

Then pull the SAN list and validity window from the leaf directly:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | \
  openssl x509 -noout -text | grep -A2 "Subject Alternative Name\|Validity" -A3
```

Annotate:
- Which line is the **leaf** (`depth=0`) versus **intermediate** (`depth=1`) versus **root** (`depth=2`, not sent by the server — it came from your local trust store, which is why `openssl s_client` only shows it in the `depth=` verify chain, not in `Certificate chain`).
- The exact **SAN dNSName entry** that matched `example.com`, and confirm there's no reliance on CN.
- The `notBefore` / `notAfter` values and whether today's date sits inside that window.
- What `Verification: OK` (or the specific error string, e.g. `unable to get local issuer certificate`) tells you about which of the four checks failed, if any.

**Option B — Wireshark (see the actual bytes on the wire):**

1. Capture with a filter on the target host/port, or capture all and filter the view with `tls.handshake.type == 11` (Certificate) and `tls.handshake.type == 1` (Client Hello, to see SNI).
2. Open the Client Hello, expand `Extension: server_name`, and note the hostname sent — this is what gets matched against SAN.
3. Open the Certificate message, expand the certificate list, and identify leaf vs intermediate by subject/issuer DN, same as above.
4. If you're on TLS 1.3, note that `Certificate` is inside `Application Data` framing (encrypted) — Wireshark will show it as `Handshake Protocol: Certificate` only if you've supplied the session keys (`SSLKEYLOGFILE`) to decrypt; otherwise you'll just see opaque encrypted records after `Server Hello`. That opacity is itself worth annotating: it's the TLS 1.3 privacy improvement described above.

Save your annotated output (plain text with your `<- ANNOTATE:` notes, or a Wireshark screenshot with callouts) as the lesson artifact. The point is to be able to point at the exact byte range where the cert arrives, the exact field the hostname check reads, and name which alert would fire if you deliberately broke each condition (try it: connect to `expired.badssl.com`, `wrong.host.badssl.com`, and `self-signed.badssl.com` with the same `openssl s_client` command and compare the `Verification:` line each time).

## Pitfalls

- **Trusting CN because "it still works in my test."** Some non-browser HTTP clients and older language runtimes (old Python `ssl` without `check_hostname`, certain embedded/IoT TLS stacks) still fall back to CN or skip hostname checking by default. Code that passes locally against such a client will fail hard the moment it's exercised by a real browser or a modern stack. Always test hostname matching against a client that enforces SAN-only, RFC 6125-compliant checking.
- **Server sends only the leaf, no intermediate.** Very common misconfiguration: the server operator installs the leaf cert but forgets the intermediate bundle. Browsers often paper over this because they cache intermediates seen on other sites or chase AIA; curl, mobile apps, and many backend HTTP clients do not, and the connection fails with something like `unable to get local issuer certificate` — a confusing error that looks like a trust-store problem but is actually a server-side chain-completeness problem. Fix: `openssl s_client -showcerts` against your own server, confirm every intermediate the client will need is actually delivered in the `Certificate` message.
- **Clock skew masquerading as a cert bug.** A device with wrong system time will reject valid certificates (`notBefore` in the "future," or `notAfter` already "past" from its skewed perspective) and the error message rarely says "check your clock." This is a disproportionately common cause of mysterious TLS failures on newly provisioned VMs, containers with no NTP, and embedded devices with dead RTC batteries.
- **Wildcard SAN over-trust.** `*.example.com` does not cover `example.com` itself, and does not cover a second-level subdomain like `api.staging.example.com`. Teams sometimes provision one wildcard and are surprised when a nested subdomain still throws a mismatch.
- **SNI/vhost mismatch on shared infrastructure.** On a load balancer or reverse proxy fronting multiple hostnames, a missing or misconfigured SNI routing rule can serve the *wrong* certificate for a given `Host` header — TLS-layer SNI selects the cert, but that's a separate mechanism from the HTTP-layer `Host` header the application later reads. A request can pass TLS validation against the wrong backend if SNI and `Host` disagree and the wildcard/SAN happens to cover both.
- **Equating "valid TLS" with "safe to trust."** This is the conceptual pitfall, not a technical one, but it's the one that causes real damage: security training that tells users "check for the padlock" is teaching a check that stopped correlating with safety once DV certificates became free and automated. Phishing kits routinely deploy behind valid Let's Encrypt certs. Anything downstream of "the padlock is green, therefore this is legitimate" — anti-phishing training, fraud heuristics, automated trust scoring — is building on a guarantee TLS never made.
- **Assuming every connection re-validates the certificate.** Load-testing or incident-response reasoning that assumes "the client just re-checked the cert" on every request is often wrong — session resumption means a client can be happily sending traffic on a resumed session hours after the certificate it originally validated was revoked, with no re-check in between. If you're reasoning about how fast a revocation or key-compromise response actually takes effect, you have to account for outstanding resumed sessions, not just new full handshakes.
- **Disabling validation "temporarily" for local dev or self-signed testing.** `curl -k`, `NODE_TLS_REJECT_UNAUTHORIZED=0`, `verify=False` in `requests` — these disable *all four checks*, not just the one that's inconvenient (usually chain trust for a self-signed cert). The far more common outcome than "someone forgets to remove it" is that the flag gets copied into a shared HTTP client wrapper used everywhere, silently disabling hostname and validity checks in production paths that never intended to skip them.

## Terms used

- **X.509 certificate** — the document format carrying a public key bound to an identity; see [L01](./L01-x509-anatomy-and-keypairs.md) for full anatomy.
- **Leaf / end-entity certificate** — the certificate identifying the actual server (depth 0).
- **Intermediate CA certificate** — a certificate that signs leaf certs, itself signed by a root; exists so the root's private key can stay offline. See [L02](./L02-chains-of-trust.md).
- **Root certificate / trust store** — the self-signed anchor a client already trusts, held in the OS or browser trust store, never sent by the server.
- **SAN (Subject Alternative Name)** — the X.509 extension listing the hostnames (and other identifiers) a certificate is valid for; the field hostname verification actually reads.
- **CN (Common Name)** — a legacy subject field once used as a hostname-matching fallback; deprecated by RFC 6125 and no longer honored by modern clients.
- **notBefore / notAfter** — the certificate's validity window; checked against the client's local clock for every cert in the chain.
- **Chain building / path validation** — the RFC 5280 process of linking leaf → intermediate(s) → trusted root and verifying signatures, constraints, and key usage at each step.
- **AIA (Authority Information Access)** — an extension pointing to where a missing intermediate certificate can be fetched (`caIssuers`) or where to check revocation (`OCSP`).
- **SNI (Server Name Indication)** — a `ClientHello` extension that tells the server which hostname the client intends to reach, before the server picks which certificate to present.
- **CertificateVerify** — the TLS 1.3 handshake message where the server signs the transcript with the leaf's private key, proving possession.
- **DV / OV / EV** — Domain / Organization / Extended Validation issuance tiers; see [L03](./L03-csrs-and-issuance-flow.md) for what each actually vets.

## Going deeper

- Backward: [L03 — CSRs and the Issuance Flow: DV, OV, and EV](./L03-csrs-and-issuance-flow.md) — how the certificate being validated here came to exist, and why DV's weak vetting is exactly what makes step 3 of this lesson's checklist insufficient as a trust signal on its own.
- Forward: [L05 — Expiry and Rotation: Why Certificates Are a Top Outage Class](./L05-expiry-and-rotation.md) — what happens operationally when the validity-window check in this lesson starts failing in production at 3am.
- Forward: [L06 — Revocation: CRL, OCSP, OCSP Stapling, and Short-Lived Certs](./L06-revocation-crl-ocsp-stapling.md) — the full mechanics of step 7, which this lesson only places in sequence.
- Related: [L08 — mTLS: Mutual TLS and Certificate-Based Service Identity](./L08-mtls-service-identity.md) — the same four-check validation logic, run in both directions, used for service identity instead of browser trust.
- Cross-corpus: `../networking/_index.md` for the TCP/TLS layering this handshake sits on top of; `../web-auth/_index.md` for how session establishment after the handshake relates to (and is often confused with) certificate-based identity; `../threat-modeling/_index.md` for reasoning explicitly about what an attacker gains or doesn't gain from a valid-but-attacker-controlled certificate (the DV-phishing scenario from this lesson).
- Primary sources worth reading directly: RFC 8446 (TLS 1.3) §4.4 for the exact `CertificateVerify` construction; RFC 5280 §6 for the formal path validation algorithm; RFC 6125 for the hostname-matching rules that superseded CN.
