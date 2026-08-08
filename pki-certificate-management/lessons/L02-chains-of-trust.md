# L02 — Chains of Trust: Root CAs, Intermediates, and Trust Stores

## Intuition

You already trust a notary you've never met, because you trust the state that licensed them. You don't independently verify the notary's credentials from scratch every time — you trust the *institution* that vouches for them, and that institution's seal is registered somewhere authoritative.

TLS certificates work the same way, except the "state" is a curated list of a few hundred organizations baked into your operating system, browser, or language runtime, and the "notary" is an intermediate CA whose certificate was signed by one of those roots. When your browser shows a green padlock, it isn't verifying that `github.com`'s certificate is magically trustworthy on its own merits — it's walking a chain of digital signatures, hop by hop, until it lands on a certificate it already decided to trust unconditionally. That last certificate — the **trust anchor** — isn't trusted because of cryptography. It's trusted because a vendor (Microsoft, Apple, Mozilla, Google) audited the organization behind it and put its public key in a list that ships with your OS or browser.

Strip away the UI chrome and PKI has exactly one job at this layer: turn "do I trust this random server?" into "can I walk a signature chain from this server's certificate back to something already on my curated list?" Lesson 1 taught you what a single certificate *is*. This lesson teaches you why a certificate is never trusted in isolation — and what actually happens, hop by hop, when a chain gets validated (or silently fails to).

## What's actually happening

A certificate chain is a sequence of signatures, not a sequence of documents. Every certificate except a root is a statement: "the entity in this Issuer field, using the private key that matches the public key in *their* certificate, cryptographically signed the contents of *this* certificate." Validating a chain means repeating one operation at every hop: take the parent's public key, use it to check the signature on the child's `TBSCertificate` (the "to-be-signed" DER-encoded body — subject, public key, validity dates, extensions), and confirm it matches. If it doesn't match, the chain is broken at that hop and nothing below it can be trusted, no matter how valid it looks on its own.

**The three roles in the hierarchy:**

| Property | Root CA | Intermediate CA | Leaf / end-entity |
|---|---|---|---|
| What it signs | Intermediate CA certs, its own CRL | Leaf certs (and occasionally sub-intermediates) | Nothing — no signing authority |
| Self-signed? | Yes (issuer == subject) | No — signed by root or another intermediate | No — signed by an intermediate |
| `basicConstraints` | `CA:TRUE`, no/loose path length | `CA:TRUE`, `pathlen` usually 0 | `CA:FALSE` |
| Private key location | Offline HSM, safe/vault, often air-gapped | Online HSM or hardened signing service | App server, load balancer, cloud KMS |
| Typical validity | 15–25 years | 3–10 years | 90 days – 1 year (shrinking, see L05) |
| Blast radius if key is stolen | Catastrophic — every cert ever issued under it becomes suspect; requires rebuilding trust from scratch | Contained — revoke this one intermediate, reissue leaves under a replacement | Contained to one host/service |
| Example | ISRG Root X1, DigiCert Global Root G2 | Let's Encrypt's R-series, "DigiCert TLS RSA SHA256 2020 CA1" | `github.com`'s current cert |

**Why the root sits offline.** A root CA's private key is the single point of failure for its entire hierarchy. If it leaks, an attacker can mint a certificate for literally any domain and every client on earth will trust it — there is no "revoke and move on" for a compromised root; browsers have to pull the root from their trust store entirely, which breaks every certificate issued under it, including ones that were never touched by the attacker. Because of that asymmetry, root keys are generated and used in **key ceremonies**: scripted, videotaped, audited events where multiple named individuals (multi-person / "m-of-n" control) bring physical key shards to an air-gapped HSM, the root signs a small batch of intermediate certificates or a CRL update, and the machine goes back in a safe. A root might come online a handful of times a year. This is also why root validity periods are so long (15–25 years) — you don't want to repeat this ceremony often, and you don't want the root's own expiry to become an operational fire drill.

**Why intermediates do the real work.** Intermediates exist specifically to absorb risk. Their keys live in HSMs that are online enough to sign leaf certificates continuously (thousands to millions per day, for a public CA), which means they're more exposed — but if one is compromised, the CA revokes *that specific intermediate* and reissues affected leaves under a fresh one. The root never has to be touched, and the blast radius is scoped to whatever that intermediate issued. This is the entire justification for the extra hop: root-to-leaf directly would mean every leaf signing operation touches your most catastrophic single point of failure. Root-to-intermediate-to-leaf means the thing doing daily work is expendable by design.

**Why trust stores are curated lists, not open registries.** Nobody's browser "discovers" that a root is trustworthy at connection time. Each major vendor runs a **root program** — Microsoft Trusted Root Program, Apple Root Program, Mozilla CA Certificate Program (used by Firefox and, historically, many Linux distros), and the newer Chrome Root Program (Chrome maintained its own independent store starting around 2022, no longer just inheriting the OS store on most platforms). To get a root into one of these programs, a CA operator has to pass recurring third-party audits (WebTrust for CAs, or ETSI equivalents in the EU), publish a **CP/CPS** (Certificate Policy / Certification Practice Statement — covered in depth in L09), and comply with the CA/Browser Forum's Baseline Requirements. The result is a short, independently-maintained list per vendor — typically low hundreds of root certificates — embedded directly in the OS, the browser binary, or a language runtime's cert bundle.

This independence is the detail that trips people up: **the trust stores aren't the same list.** A root trusted by Apple isn't automatically trusted by Java. A corporate root pushed to Windows machines via Group Policy is invisible to a Python script using the `certifi` package (which bundles Mozilla's list, not the OS store). This is why "it works in my browser" and "the API client can't validate the cert" are both true statements about the exact same server at the exact same moment — different clients are consulting different trust anchors.

**Where each layer actually keeps its list, concretely:**

| Layer | Where the trust store lives | Who curates it |
|---|---|---|
| Windows OS | Certificate Manager (`certmgr.msc`) / `Cert:\LocalMachine\Root`, updated via Windows Update | Microsoft Trusted Root Program |
| macOS / iOS | Keychain Access → System Roots | Apple Root Program |
| Firefox (any OS) | Its own bundled store, ignores the OS store entirely | Mozilla CA Certificate Program |
| Chrome / Chromium (recent versions) | Its own Chrome Root Store, ignores the OS store on most platforms | Chrome Root Program |
| Java | `$JAVA_HOME/lib/security/cacerts` | Oracle/OpenJDK, updated per JDK release — frequently stale |
| Python (`requests`, `pip`) | The `certifi` package's bundled PEM file | Mirrors Mozilla's list, pinned to whatever version is installed |
| Node.js | Bundled root list compiled into the binary (also mirrors Mozilla) | Node.js release process |
| Go | OS store on most platforms, but can be overridden via `SSL_CERT_FILE`/`GODEBUG` | Depends on build |

A service running on a five-year-old JDK can reject a certificate chain that every browser on the same machine accepts without complaint — not because the certificate is wrong, but because `cacerts` was never updated when the issuing root rotated.

```
[ISRG Root X1]  <-- self-signed, offline HSM, 20+ yr validity
   trust anchor shipped in OS/browser/runtime trust stores
       |
       | signs
       v
[R11 Intermediate CA]  <-- online HSM, signs leaves continuously
       |
       | signs
       v
[github.com leaf cert]  <-- CA:FALSE, short-lived, on the server
```

## The workflow

This is the repeatable mental process — the same one a TLS library runs internally, and the one you'll run by hand in the artifact below.

1. **Start at the leaf.** Read its `Subject` and `Issuer` fields. The issuer names the entity that should have signed it — but a name match alone proves nothing; it's just where to look next.
2. **Find the candidate parent.** Match the leaf's `Authority Key Identifier` (AKI) extension against the candidate CA cert's `Subject Key Identifier` (SKI) extension. This is more reliable than matching on the human-readable `Issuer`/`Subject` name strings, because CAs can reissue certs with identical subject names but different keys (key rollover). AKI/SKI matching is literally how path-building algorithms in TLS stacks find candidates before doing any crypto.
3. **Verify the signature at that hop.** Using the candidate parent's public key, cryptographically verify the signature on the child's `TBSCertificate`. This is the only step that's actually "trust" in a mathematical sense — everything else is bookkeeping.
4. **Check the hop's other constraints.** The parent must have `basicConstraints: CA:TRUE`. If it has a `pathlen` constraint, confirm the chain built so far doesn't exceed it. Confirm the parent's validity window covered the moment the child was issued (an expired intermediate breaks every leaf under it — see Pitfalls).
5. **Repeat** — the candidate parent becomes the new "child" and you look for *its* issuer — until you reach a certificate that is self-signed (`Issuer == Subject`) **and** whose exact public key/fingerprint already exists as a trust anchor in your trust store.
6. **Stop and declare success only when step 5's match is found.** A self-signed cert that *isn't* already in your trust store proves nothing — anyone can self-sign anything. Self-signature is a structural property; trust is a policy decision made ahead of time by whoever curated the store you're consulting.

Revocation checking (CRL/OCSP) is a separate concern layered on top of this — covered in L06. This workflow is purely "does the signature chain mathematically and structurally hold together back to something I already decided to trust."

**A subtlety: there can be more than one valid chain.** Path-building isn't always a single deterministic walk — a leaf's issuer can have *multiple* certificates in circulation (a CA rolls its intermediate to a new key, or the same intermediate is cross-signed by two different roots), and any client trying to validate has to pick among candidates until one resolves to a trusted anchor. Let's Encrypt deliberately publishes two valid chains for the same leaf certificate: a short one terminating directly at ISRG Root X1, and a longer one that also terminates at ISRG Root X1 but was, until 2024, cross-signed through the older DST Root CA X3 for legacy client compatibility. Both are cryptographically valid; which one a given client's path-builder settles on depends on what's already in that client's local trust store and cache. This is why "the chain" is really "a chain that happens to work for this client, right now" — worth internalizing before L06 introduces revocation, which adds yet another axis (a candidate parent might verify cryptographically but be the wrong one to trust because it was already revoked).

```mermaid
flowchart TD
    Root1["ISRG Root X1<br/>(trusted directly by modern clients)"] -->|signs| Int["R11 Intermediate CA"]
    Root2["DST Root CA X3<br/>(legacy cross-sign, expired Sept 2021)"] -->|signs| Int
    Int -->|signs| Leaf["example.com leaf cert"]
```
*Two independently valid chains for the same leaf, sharing one intermediate but terminating at different trusted roots — which one a client resolves depends on what's already in that client's own trust store.*

## Produce the artifact

Pick a real HTTPS site, pull its full chain, and validate every hop by hand instead of trusting one black-box command. Examples below use `example.com`; substitute any site you like — the CA names in your output will differ from any shown here, and that's expected (issuing CAs and intermediates rotate over time, so treat your own `openssl` output as ground truth, not anything printed in a lesson).

**1. Capture the chain the server actually sends.**

```bash
HOST=example.com
openssl s_client -connect "$HOST:443" -servername "$HOST" -showcerts </dev/null 2>/dev/null > chain_raw.txt
```

`s_client` prints certificates in the order the server sent them — leaf first, then whatever intermediates the server bothered to include. Split them into separate files:

```bash
awk '/-----BEGIN CERTIFICATE-----/{c++} {print > ("cert" c ".pem")}' chain_raw.txt
mv cert1.pem leaf.pem
mv cert2.pem intermediate.pem   # add cert3.pem etc. if more than one intermediate was sent
```

**2. Inspect every certificate you have so far.**

```bash
for f in leaf.pem intermediate.pem; do
  echo "== $f =="
  openssl x509 -in "$f" -noout -subject -issuer -dates -serial
  openssl x509 -in "$f" -noout -text | grep -A1 "Key Identifier"
done
```

Note the `Authority Key Identifier` on `leaf.pem` — that's the fingerprint of the public key you need next.

**3. Find the root — it's almost never sent by the server.** Clients are expected to already have it, so you have to go find it in your own trust store:

- **Linux:** `/etc/ssl/certs/ca-certificates.crt` is a bundle; grep it or split it into individual PEMs.
- **macOS:** `security find-certificate -a -p /System/Library/Keychains/SystemRootCertificates.keychain > roots.pem`
- **Windows:** `certutil -store Root` lists installed roots by thumbprint; `certutil -store Root <thumbprint> root.cer` exports one, then `openssl x509 -inform DER -in root.cer -out root.pem` converts it.

Match by Subject Key Identifier against the intermediate's Authority Key Identifier (step 2) — that's how you know you found the *correct* root, not just one with a similar-looking name.

**4. Validate each hop independently — don't let one command hide the individual signature checks:**

```bash
# Hop 1: does the root's public key verify the intermediate's signature?
openssl verify -CAfile root.pem intermediate.pem
# expect: intermediate.pem: OK

# Hop 2: does the intermediate's public key verify the leaf's signature?
openssl verify -CAfile intermediate.pem leaf.pem
# expect: leaf.pem: OK

# What a real client does in one shot (path-building + both signature checks + constraints):
openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem
# expect: leaf.pem: OK
```

Running hops 1 and 2 separately is the point — it proves you understand that "the chain verifies" is actually two independent cryptographic facts, not one opaque pass/fail.

If either hop fails, don't guess — read the specific `openssl verify` error code, they map to specific broken assumptions:

| `openssl verify` error | What actually broke |
|---|---|
| `unable to get local issuer certificate` | The chain is incomplete — you're missing the cert one level up from wherever this fired |
| `certificate has expired` | You're outside the cert's `notBefore`/`notAfter` window at that hop — check *which* cert in the chain, not just the leaf |
| `certificate signature failure` | The signature genuinely doesn't verify against the claimed issuer's key — either wrong parent picked, or the cert was tampered with |
| `unable to get issuer certificate` | You handed `openssl verify` a self-signed cert it can't find in `-CAfile`/`-CApath` |
| `path length constraint exceeded` | An intermediate's `pathlen` constraint was violated — someone chained through more intermediates than that CA is permitted to allow |

**5. (Optional, for the truly stubborn) verify a signature with no chain-building at all.** Each certificate's signature is computed over the DER bytes of its `TBSCertificate` only. You can carve that structure out with `openssl asn1parse -in leaf.pem` (it will show you the byte offset and length of the first inner `SEQUENCE` — that's the TBSCertificate — and the trailing `BIT STRING` — that's the signature), extract both with `dd`, pull the issuer's public key with `openssl x509 -in intermediate.pem -noout -pubkey`, and check the signature directly with `openssl dgst -sha256 -verify intermediate_pub.pem -signature leaf_sig.bin leaf_tbs.der`. This is exactly what `openssl verify` does internally, minus path-building and constraint checks — worth doing once so "signature verification" stops being an abstraction, but tedious enough that step 4 is the version you'll actually use day to day.

**6. Document every hop.** The deliverable is a table like this, filled in with your own real output:

| Hop | Subject | Issuer | Sig algorithm | Valid from → to | AKI matches parent SKI? | `openssl verify` result |
|---|---|---|---|---|---|---|
| Leaf | CN=example.com | CN=\<intermediate CN\> | sha256WithRSAEncryption | \<dates\> | yes | OK (verified against intermediate.pem) |
| Intermediate | CN=\<intermediate CN\> | CN=\<root CN\> | sha256WithRSAEncryption | \<dates\> | yes | OK (verified against root.pem) |
| Root | CN=\<root CN\> | CN=\<root CN\> (self) | sha256WithRSAEncryption | \<dates\> | n/a — trust anchor | Present in OS trust store: \<yes/no, and where you found it\> |

## Pitfalls

- **Incomplete chain from the server ("forgot the intermediate").** The single most common real-world TLS misconfiguration. If a server sends only the leaf, browsers often still work — because Chrome/Firefox will fetch the missing intermediate via the certificate's **Authority Information Access (AIA)** extension (`caIssuers` URL) and cache it. Many non-browser clients (older `curl` builds, some Java HTTP clients, mobile app TLS stacks, IoT firmware) do **not** do AIA chasing, so the exact same server fails for them while "working fine" when a human checks it in a browser. Never rely on AIA fetching in production — always configure the server to send the full chain (`fullchain.pem`, not `cert.pem`).
- **Root store divergence across platforms.** The 2021 Let's Encrypt incident is the canonical example: Let's Encrypt's own root, ISRG Root X1, was already trusted by modern clients, but it was also **cross-signed** by an older, widely-trusted root (DST Root CA X3) to bridge trust for legacy clients that didn't yet have ISRG Root X1 in their store. When DST Root CA X3 expired in September 2021, millions of older Android devices (pre-7.1.1, which never got ISRG Root X1 added directly) started failing TLS validation on sites that were, cryptographically, perfectly valid — because the specific cross-sign path those old devices depended on had expired. The lesson: which chain a client actually walks depends on that client's specific, possibly outdated, trust store — not on some universal notion of "the chain."
- **Confusing "self-signed" with "trusted root."** Any certificate can be self-signed — a dev laptop, a five-minute test cert, a piece of malware. Self-signature is a structural fact (issuer field equals subject field); trust is a separate policy decision made ahead of time by whoever curates the store you're checking against. `openssl verify` on a self-signed cert with no `-CAfile` will report it as self-signed, not as trusted.
- **Expired intermediate silently breaks a still-valid leaf.** Teams monitor leaf certificate expiry religiously (see L05) and forget that the *intermediate* has its own expiry, often years out. When it lapses, every leaf under it fails chain validation even though the leaf's own `notAfter` date is fine. Monitor the whole chain's validity windows, not just the one at the bottom.
- **Wrong concatenation order in a chain file.** Some `fullchain.pem` files get built by hand and end up ordered root-first-leaf-last, or with a stray root included that shouldn't be sent at all (sending the root doesn't help and can even push a client toward the wrong cross-signed path). OpenSSL-based stacks are usually lenient about order; some embedded/legacy TLS stacks (older IIS, some appliances) are not and will fail hard on out-of-order chains.
- **Misdiagnosing "unable to get local issuer certificate."** This `openssl verify` error almost always means the chain is incomplete or the wrong `-untrusted`/`-CAfile` was supplied — not that "the certificate is invalid." Engineers regularly waste hours suspecting the leaf cert itself when the actual gap is a missing intermediate.
- **A private/internal root added to one machine's trust store as a workaround.** Common on dev laptops testing against an internal CA (see L09) — someone imports the internal root into their local keychain to make errors go away, the fix never gets documented or propagated, and six months later a teammate or a CI runner hits "certificate not trusted" for what looks like the exact same setup.
- **Assuming there's exactly one valid chain and hardcoding it.** Pinning your HTTP client's trust check to one specific intermediate fingerprint (rather than the root, or rather than the OS trust store in general) breaks the moment that CA rotates its intermediate — which CAs do routinely and without warning to any individual customer. If you must pin, pin to the root or use a documented pinning mechanism (see L08 for the mTLS/service-identity version of this problem), not to whichever intermediate happened to be active when you wrote the code.

## Terms used

- **X.509** — the standard format certificates are encoded in (RFC 5280).
- **Root CA** — a self-signed CA certificate serving as a trust anchor; its private key is kept offline.
- **Intermediate (subordinate) CA** — a CA certificate signed by a root (or another intermediate) that does the day-to-day work of signing leaf certificates.
- **Leaf / end-entity certificate** — the certificate actually presented by a server or client; has no signing authority (`CA:FALSE`).
- **Trust anchor** — a certificate a validator trusts unconditionally, without needing a signature to vouch for it, because it's present in a curated trust store.
- **Trust store** — the curated list of trust anchors shipped by an OS, browser, or language runtime; these lists are maintained independently of each other.
- **Root program** — a vendor's (Microsoft, Apple, Mozilla, Google/Chrome) audited process for admitting a root CA into its trust store.
- **Cross-signing** — one CA signing another CA's certificate to extend trust to clients that don't yet trust the second CA's own root directly.
- **AKI / SKI (Authority/Subject Key Identifier)** — extensions used to match a certificate to its issuer's exact key, more reliably than name matching.
- **AIA (Authority Information Access)** — an extension carrying a URL where a client can fetch a missing intermediate certificate.
- **TBSCertificate** — the "to-be-signed" portion of a certificate (subject, key, validity, extensions) that the issuer's signature actually covers.
- **Key ceremony** — an audited, multi-person, scripted event where an offline root key is brought online briefly to sign new intermediates or CRLs.
- **CA/Browser Forum Baseline Requirements** — the industry-wide minimum standards CAs must follow to stay in browser root programs.
- **WebTrust / ETSI audit** — recurring third-party audits CAs must pass to remain trusted.
- **Path building** — the process of assembling a candidate chain of certificates from leaf to a trust anchor (may find multiple candidates).
- **Path validation** — the process of checking that an assembled chain is cryptographically and structurally valid (signatures, constraints, validity windows).
- **PKI (Public Key Infrastructure)** — the overall system of CAs, certificates, trust stores, and policies that makes chain-of-trust validation possible.

## Going deeper

- **RFC 5280** — the core X.509/PKI certificate and CRL profile; defines `basicConstraints`, AKI/SKI, and every extension referenced above.
- **CA/Browser Forum Baseline Requirements** — the actual rulebook public CAs operate under (issuance, validity limits, key ceremony expectations).
- **Chrome Root Program policy** and **Mozilla CA Certificate Policy** — read both back to back; they diverge in interesting, consequential ways (this is *why* trust stores aren't one universal list).
- **L01** (`./L01-x509-anatomy-and-keypairs.md`) — what's actually inside the certificates you just chained together.
- **L03** (`./L03-csrs-and-issuance-flow.md`) — how a leaf certificate gets born in the first place, and how an intermediate decides to sign it.
- **L06** (`./L06-revocation-crl-ocsp-stapling.md`) — this lesson deliberately skipped "is the intermediate revoked?"; that's next.
- **L09** (`./L09-private-ca-hsms.md`) — running your own root/intermediate hierarchy instead of relying on a public CA's.
- Cross-cutting: `../supply-chain-security/_index.md` (code-signing uses the exact same chain-of-trust model against a different trust store), `../kubernetes/_index.md` (cluster CAs and `cert-manager` build private chains using this same hierarchy), `../incident-response/_index.md` (what "revoke and rotate" actually means when a hop in a chain is compromised).
