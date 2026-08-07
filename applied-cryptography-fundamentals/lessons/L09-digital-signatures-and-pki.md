# L09 — Digital Signatures and PKI Basics

A signature proves who signed something and that it wasn't altered — but "valid signature" only means as much as the certificate chain behind it. This lesson is the hinge between the math (which you've now seen four different ways: hashing in [[L02]], asymmetric key exchange in [[L04]], MACs in [[L05]]) and the organizational machinery — Public Key Infrastructure (PKI) — that decides whose public key you should even bother checking a signature against.

## Intuition

You already trust signatures in the physical world more than you think about. A notarized document isn't trustworthy because the ink is hard to forge — it's trustworthy because you trust the notary's stamp, and you trust the notary because some licensing board vouches for them, and you trust the licensing board because the state charters it. Nobody personally verifies notaries from first principles; trust bottoms out in an institution you accept without further proof.

Digital signatures work the same way, with one crucial upgrade: the "seal" is mathematically bound to the exact bytes of the document. Change one bit in the message and the signature no longer verifies — no exceptions, no "close enough." That's the integrity guarantee. The authenticity guarantee is separate: the signature proves *someone holding a specific private key* produced it. Whether that someone is who they claim to be is a completely different question, and that's where PKI comes in.

This is the split that trips people up: **cryptographic validity** (did the math check out?) and **trust validity** (should I believe the identity claim?) are independent axes. A signature can be mathematically perfect and still worthless — self-signed, expired, issued for the wrong purpose, or signed by a key that was stolen last week. "The padlock is green" tells you almost nothing on its own. This lesson is about learning to ask the second question every time, not just the first.

## What's actually happening

### Sign and verify, mechanically

Both RSA and ECDSA (the two signature schemes you'll meet most often — RSA older and slower, ECDSA smaller and faster, Ed25519 newer and simpler still) follow the same shape:

1. **Hash the message.** Never sign the raw message directly.
2. **Sign the hash** with the private key, producing a signature blob.
3. To verify: **recompute the hash** of the received message, then use the **public key** to check that the signature blob corresponds to that hash.

Why hash first instead of signing the raw bytes?

- **Size and speed.** RSA/ECDSA signing operates on fixed-size numbers. A 2 GB file can't be "signed" directly by the algorithm's math — you'd have to chop it into blocks and sign each one, which opens reordering and truncation attacks. Hash it to 32 bytes first and the signature operation is O(1) regardless of message size.
- **Security against existential forgery.** Textbook RSA has a malleability property: `sign(m1) * sign(m2) = sign(m1 * m2)` under raw modular exponentiation. If you sign attacker-chosen raw values, an attacker can combine two signatures they obtained legitimately into a valid signature for a third message they never asked you to sign. Hashing first (with proper padding — PKCS#1 v1.5 or PSS for RSA) destroys this algebraic structure. This is the signature-scheme analog of why raw AES block encryption without a mode is unsafe (see [[L03]]) — the primitive needs to be used inside a construction, not applied naked.
- **Binding without size limits.** A 256-bit hash gives you a value that's practically impossible to find a second message for (second-preimage resistance from [[L02]]), so "signature over the hash" is functionally equivalent to "signature over the message" — but cheap.

The private key is the only thing capable of producing a valid signature; the public key is the only thing needed to check one. This is the mirror image of asymmetric *encryption* from [[L04]]: there, anyone encrypts with the public key and only the private key holder decrypts. Here, only the private key holder signs, and anyone with the public key verifies. Same key pair mechanics, opposite direction of "who can do the privileged operation."

```
SIGN (private key holder):
  digest = SHA-256(message)
  signature = RSA_Sign(private_key, digest)   // or ECDSA_Sign
  send(message, signature)

VERIFY (anyone with the public key):
  digest = SHA-256(received_message)
  ok = RSA_Verify(public_key, digest, signature)   // or ECDSA_Verify
  if not ok: reject — message was altered OR signer doesn't hold the private key
```

```mermaid
sequenceDiagram
    participant Signer as Signer (holds private key)
    participant Verifier as Verifier (holds public key)
    Signer->>Signer: digest = SHA-256(message)
    Signer->>Signer: signature = Sign(private_key, digest)
    Signer->>Verifier: message + signature
    Verifier->>Verifier: digest' = SHA-256(message)
    Verifier->>Verifier: ok = Verify(public_key, digest', signature)
    alt ok
        Verifier-->>Verifier: accept — integrity + authenticity confirmed
    else not ok
        Verifier-->>Verifier: reject — altered OR wrong key
    end
```

**The private key never leaves the signer and the two sides never share a secret — only the public key crosses the wire, which is what makes non-repudiation possible.**

Contrast with an HMAC (L05): HMAC also proves integrity + "authenticity," but the same key is used to produce and check the tag, so *anyone who can verify can also forge*. Signatures use different keys for the two operations, which gives you **non-repudiation** — the signer can't credibly claim someone else produced the signature, because only they hold the private key. That property is why signatures, not MACs, are what certificates and code-signing are built on.

### RSA vs ECDSA, briefly

Both follow the sign-the-hash pattern above, but the underlying hard problem differs, and it changes what can go wrong:

- **RSA** signing is (roughly) "raise the digest to a secret exponent, mod a large composite number." Security rests on the difficulty of factoring that composite. RSA signatures are deterministic once the padding scheme (PKCS#1 v1.5 or the newer, safer PSS) is fixed — same message, same signature, every time. Key/signature sizes are large: 2048-bit keys produce 256-byte signatures.
- **ECDSA** signing works over elliptic curve points instead of modular exponentiation, and critically requires a fresh random **nonce** for every single signature. Reuse that nonce across two signatures — or leak even a few bits of it — and the private key is recoverable through simple algebra. This is precisely the nonce-reuse failure mode generalized in [[L07]]: Sony's PS3 signing key leaked in 2010 exactly this way, because they used a fixed nonce instead of a random one for every ECDSA signature they issued. Keys and signatures are much smaller than RSA at equivalent security (256-bit key, ~64-byte signature), which is why ECDSA displaced RSA as the default for new TLS certificates.
- **Ed25519** (mentioned again in Going Deeper) removes the nonce-reuse footgun entirely by deriving the nonce deterministically from the message and private key, so there's no random-number-generator failure mode to worry about at signing time.

The practical takeaway: if you're choosing between them for new work, prefer ECDSA or Ed25519 over RSA for size/speed, but know that ECDSA's security depends on a random-number generator that must never repeat or leak — one more reason [[L10]] tells you to reach for an audited library, not hand-roll the nonce generation.

### What a certificate actually is

A certificate is itself a signed statement. Strip away the ASN.1/X.509 encoding and a certificate says, in effect:

> "I, the issuer, assert that public key `PK` belongs to `subject`. Signed, issuer's private key."

That's it. A certificate is a signature (by the issuer) over a binding (subject ↔ public key), plus some metadata (validity window, allowed uses, who's allowed to issue further certificates under it).

The recursive trick that makes PKI work: **the issuer's identity is itself proven by another certificate**, signed by *its* issuer, and so on — until you hit a certificate that is **self-signed** and simply trusted by fiat. That terminal, self-signed certificate is the **trust anchor** (also called a root certificate authority, or root CA). You don't verify the root's signature against anything higher — you trust it because it was installed in your OS's or browser's trust store through an out-of-band process (root CA programs run by Microsoft, Apple, Mozilla, Google, each with audit requirements a CA must pass to get included). Trust in a root is a *policy decision*, not a cryptographic proof.

## The workflow

### Building and walking the chain

A typical TLS connection presents three tiers:

| Tier | Who it is | Signed by | Held by |
|---|---|---|---|
| **Leaf (end-entity) certificate** | `example.com`'s public key | Intermediate CA's private key | The web server |
| **Intermediate CA certificate** | The intermediate's public key | Root CA's private key | Sent alongside the leaf (or cached) |
| **Root CA certificate** | The root's own public key | Itself (self-signed) | Pre-installed in your OS/browser trust store — the trust anchor |

Verifying the chain means walking it leaf → root and, at every hop, asking two separate questions:

1. **Cryptographic check:** does the parent's public key correctly verify the signature on the child certificate?
2. **Policy checks:** is the child within the parent's validity window, is the parent actually authorized to issue certificates (`basicConstraints: CA:TRUE`), does the parent's key usage extension permit certificate signing, are any name constraints respected, has neither cert expired, has neither been revoked?

The walk stops successfully only when it reaches a certificate already present, unmodified, in the local trust store. If it reaches something self-signed that *isn't* in the trust store, that's not a trust anchor — that's just an unverified claim (see Pitfalls).

### Concrete example: pulling and reading a real chain

```bash
# Fetch the full chain a server presents
openssl s_client -connect example.com:443 -showcerts </dev/null 2>/dev/null

# Inspect one certificate's key fields
openssl x509 -in leaf.pem -noout -subject -issuer -dates -ext basicConstraints,keyUsage,extendedKeyUsage,subjectAltName

# Verify a chain against the system trust store
openssl verify -CAfile root.pem -untrusted intermediate.pem leaf.pem
```

Typical output fields to read for each certificate in the chain:

- `Subject:` — who this certificate is *about*.
- `Issuer:` — whose private key signed this certificate (should match the parent's `Subject:` exactly).
- `Not Before` / `Not After` — the validity window.
- `X509v3 Basic Constraints: CA:TRUE/FALSE` — is this cert allowed to sign other certificates?
- `X509v3 Key Usage` / `Extended Key Usage` — what this key is *for* (e.g., `TLS Web Server Authentication`, `Code Signing`, `Email Protection`).
- `X509v3 Subject Alternative Name` — the actual hostnames this leaf cert is valid for (the field browsers check, not the deprecated `CN`).

The client-side algorithm (RFC 5280 "path validation," simplified):

```
chain = [leaf, intermediate, ...]   // as presented by the server, order matters
for i in 0..chain.length-1:
    child, parent = chain[i], chain[i+1]
    assert child.issuer == parent.subject
    assert verify_signature(parent.public_key, child)     // math check
    assert now within child.validity_window                // time check
    assert parent.basicConstraints.CA == true               // authority check
    assert parent.keyUsage includes "keyCertSign"           // purpose check
    assert not revoked(child)                                // via CRL or OCSP
last = chain[last]
assert last is present, byte-for-byte, in local trust store  // anchor check
assert leaf.subjectAltName matches requested hostname          // binding check
```

```mermaid
flowchart TD
    A[More cert pairs left in chain?] -->|yes| B{child.issuer == parent.subject?}
    B -->|no| R[REJECT]
    B -->|yes| C{signature verifies under\nparent's public key?}
    C -->|no| R
    C -->|yes| D{now within child's\nvalidity window?}
    D -->|no| R
    D -->|yes| E{parent authorized to sign\nCA:TRUE + keyCertSign?}
    E -->|no| R
    E -->|yes| F{child not revoked\nCRL/OCSP?}
    F -->|no| R
    F -->|yes| A
    A -->|no more pairs| G{last cert byte-identical\nin local trust store?}
    G -->|no| R
    G -->|yes| H{leaf SAN matches\nrequested hostname?}
    H -->|no| R
    H -->|yes| S[ACCEPT]
```

**Every single gate must pass — one skipped check anywhere in the walk and "the chain verifies" becomes a false statement about trust, not just math.**

Miss any one of these and "the chain verifies" becomes a lie of omission.

### Revocation checking, and why it's the weakest link in practice

CRLs and OCSP exist to answer one question a signature can never answer on its own: "is this key still trusted *right now*, even though it hasn't expired?" In practice this check is the one most often silently skipped:

- **CRLs** don't scale well — a busy CA's revocation list can run to megabytes, and clients historically fetched it lazily or not at all.
- **Live OCSP** (calling out to the CA per connection) leaks browsing history to the CA and adds latency, so many clients **soft-fail**: if the OCSP responder is unreachable, they treat the certificate as good rather than blocking the connection. An attacker who can block your OCSP traffic (trivial for an on-path MITM) can effectively disable revocation checking.
- **OCSP stapling** fixes both problems: the server itself periodically fetches a signed, timestamped "still good" response from the CA and attaches (staples) it to the TLS handshake, so the client verifies a fresh signed statement without a live third-party call. **OCSP must-staple** goes further and tells clients to hard-fail if no staple is present.
- The industry's longer-term answer is **short-lived certificates** (Let's Encrypt's 90-day default, with some CAs now issuing 6-day certs): if a certificate expires in days rather than years, revocation infrastructure matters far less, because compromise windows close naturally.

None of this shows up as a "signature failed" error when skipped — the chain still verifies, the padlock still shows green. That's exactly the gap this lesson keeps returning to.

## Produce the artifact

Build an annotated diagram of a real TLS certificate chain with each verification check labeled. Steps:

1. Pick any HTTPS site and pull its chain:
   ```bash
   openssl s_client -connect <site>:443 -showcerts </dev/null 2>/dev/null > chain_raw.txt
   ```
   Split into `leaf.pem`, `intermediate.pem`, and (if not sent — roots usually aren't) fetch the matching root from your OS trust store or the issuer's site.

2. For each certificate, extract: `Subject CN`, `Issuer CN`, `Not Before`/`Not After`, `Signature Algorithm`, `Public Key type/size`, `basicConstraints`, `keyUsage`/`EKU`, `SAN` (leaf only).

3. Draw three stacked boxes, leaf at the bottom, root at the top, with an arrow from each child up to its issuer labeled "issued & signed by." Annotate each arrow with the specific check it represents. A minimal text version:

```
┌─────────────────────────────────────────────────────────────┐
│ ROOT CA — trust anchor                                       │
│ Subject: CN=ISRG Root X1, O=Internet Security Research Group │
│ Issuer:  CN=ISRG Root X1  (self-signed)                      │
│ Valid:   2015-06-04 → 2035-06-04                              │
│ basicConstraints: CA:TRUE, pathlen: unset                    │
│ keyUsage: keyCertSign, cRLSign                                │
│ ✔ CHECK: byte-identical copy present in local trust store    │
│           → this is *why* it's trusted, not a signature proof │
└─────────────────────────▲──────────────────────────────────┘
                           │ signs
                           │ ✔ CHECK #1: intermediate.signature verifies
                           │   under root's public key
                           │ ✔ CHECK #2: now ∈ [intermediate.notBefore, notAfter]
                           │ ✔ CHECK #3: root.basicConstraints.CA == true
┌─────────────────────────┴──────────────────────────────────┐
│ INTERMEDIATE CA                                               │
│ Subject: CN=R11, O=Let's Encrypt                              │
│ Issuer:  CN=ISRG Root X1                                       │
│ Valid:   2024-03-13 → 2027-03-12                                │
│ basicConstraints: CA:TRUE, pathlen:0                            │
│ keyUsage: keyCertSign, cRLSign, digitalSignature                │
│ ✔ CHECK: not on root's CRL / OCSP-good                         │
└─────────────────────────▲──────────────────────────────────┘
                           │ signs
                           │ ✔ CHECK #1: leaf.signature verifies under
                           │   intermediate's public key
                           │ ✔ CHECK #2: now ∈ [leaf.notBefore, notAfter]
                           │ ✔ CHECK #3: intermediate.EKU permits
                           │   "TLS Web Server Authentication"
┌─────────────────────────┴──────────────────────────────────┐
│ LEAF (end-entity) certificate                                   │
│ Subject: CN=example.com                                          │
│ Issuer:  CN=R11                                                    │
│ Valid:   2025-05-01 → 2025-07-30  (90-day, typical for Let's Encrypt)│
│ basicConstraints: CA:FALSE                                          │
│ SAN: DNS:example.com, DNS:www.example.com                            │
│ ✔ CHECK: SAN contains the hostname the client actually requested    │
│ ✔ CHECK: not on leaf's CRL / OCSP-good (ideally OCSP-stapled)       │
│ ✔ CHECK: EKU == serverAuth, not codeSigning/emailProtection/other   │
└───────────────────────────────────────────────────────────────┘
```

4. Save this as the lesson's artifact file (e.g. `L09-artifact-chain-diagram.md` or `.png` if you redraw it in a tool). The labels are the point — a chain diagram without the check annotations is just a picture of certificates; the annotations are what make it teach "what verification actually inspects."

## Pitfalls

The signature math can be flawless and the chain can still be untrustworthy. This is the list to run through before saying "the cert is fine":

| Failure mode | What's actually wrong | Why the math still "passes" |
|---|---|---|
| **Expired certificate** | `notAfter` has passed | Signature was valid *when issued*; expiry is a policy field, not part of the signature itself |
| **Not yet valid** | `notBefore` is in the future (clock skew, backdated attacker cert) | Same — time window is checked separately from the signature |
| **Self-signed leaf presented as CA-trusted** | No chain to an actual trust anchor exists | The signature over the cert is internally consistent (signed by its own key) but proves nothing about identity |
| **Wrong purpose (EKU mismatch)** | e.g. an S/MIME email cert or a code-signing cert used to authenticate a TLS server | Signature is valid; the cert was simply never authorized for that use |
| **Revoked certificate** | Private key known compromised, but client skipped CRL/OCSP or "soft-failed" when the revocation check timed out | Revocation is an out-of-band statement, not encoded in the signature |
| **Missing intermediate** | Server forgot to send the intermediate cert | Some clients cache intermediates and connect fine; others fail — inconsistent behavior masks a real config bug |
| **Hostname/SAN mismatch** | Cert is valid and chains cleanly, but for `other-domain.com`, not the one requested | Classic MITM enabler if the hostname check is skipped or done against the deprecated CN instead of SAN |
| **Weak signature algorithm** | MD5- or SHA-1-signed certs | The 2012 Flame malware forged a valid-looking Microsoft code-signing cert via an MD5 collision — the chain "verified" |
| **Compromised private key, cert not yet revoked** | Signature is genuinely valid — it really was produced by that key — but the key is now in an attacker's hands | Authenticity ≠ current trustworthiness; this is exactly why key rotation and revocation infrastructure (see [[L05]] on key compromise blast radius) matter |
| **basicConstraints / pathlen abuse** | An intermediate without `CA:TRUE` (or with a `pathlen` violated) is used to sign further certs | If a client skips this check, any leaf cert becomes a mini-CA capable of minting more certs |
| **alg confusion (JWT-style)** | A verifier accepts `"alg": "none"` or is tricked into using a public key as an HMAC secret | Not X.509-specific, but the same "math checks out because the check itself was wrong" family of bug — see [[L10]] on why you don't hand-roll verification logic |
| **Stale certificate pinning** | An app hard-pins to an old leaf/intermediate key; a legitimate rotation breaks connectivity app-wide | Not an attack, but the most common self-inflicted PKI outage — pin to a CA or a backup key, not a single leaf |

The one-sentence version to internalize: **signature validity answers "was this exact bytes untouched and produced by this exact key," and nothing else.** Every other question — is the key still trusted, was it ever authorized for this purpose, is the name right, is it still current — is a separate check that a lazy verifier can skip while still printing "valid."

## Terms used

- **Digest / hash** — fixed-size fingerprint of a message (see [[L02]]); what actually gets signed, not the raw message.
- **Sign / verify** — asymmetric operations: private key signs, public key verifies (opposite direction from encrypt/decrypt in [[L04]]).
- **Non-repudiation** — the signer can't plausibly deny producing the signature, because only they hold the private key (a property MACs from [[L05]] lack).
- **Certificate (X.509)** — a signed statement binding a public key to a subject identity, plus validity and usage metadata.
- **Certificate Authority (CA)** — an entity whose private key signs other certificates, vouching for the subject↔key binding.
- **Intermediate CA** — a CA certificate that is itself signed by another CA, used so the root's private key can stay offline.
- **Root CA / trust anchor** — a self-signed certificate trusted by policy (pre-installed in an OS/browser trust store), not by a signature check.
- **Trust store** — the local set of root certificates a system agrees to trust as anchors.
- **Chain of trust / path validation** — the leaf-to-root walk of signature, validity, and policy checks (RFC 5280).
- **CSR (Certificate Signing Request)** — a subject's request, containing their public key, sent to a CA to be signed into a certificate.
- **SAN (Subject Alternative Name)** — the X.509 extension listing the actual hostnames a certificate is valid for (what clients should check, not the legacy CN field).
- **basicConstraints** — extension marking whether a certificate is allowed to act as a CA (`CA:TRUE`) and how deep its own sub-chain may go (`pathlen`).
- **Key Usage / Extended Key Usage (EKU)** — extensions restricting what a key is permitted to be used for (server auth, code signing, email, cert signing, etc.).
- **CRL (Certificate Revocation List)** — a signed, periodically published list of revoked certificate serial numbers.
- **OCSP (Online Certificate Status Protocol)** — a live, per-certificate revocation check; **OCSP stapling** lets the server pre-fetch and attach the response so clients don't have to call out separately.
- **Self-signed certificate** — a certificate whose issuer and subject are the same entity; only meaningful as a trust anchor if independently trusted.
- **PKI (Public Key Infrastructure)** — the whole system of CAs, certificates, revocation, and trust stores that lets strangers establish identity via signatures.

## Going deeper

- **RFC 5280** is the canonical spec for X.509 certificates and path validation — worth skimming the "certification path validation" section once to see the full algorithm this lesson simplified.
- **Certificate Transparency (CT)** adds a fourth check beyond chain validation: modern browsers require a certificate to appear in public, append-only CT logs before trusting it, specifically to catch CAs that mis-issue certificates (malicious or accidental) even when the chain otherwise validates cleanly.
- **Ed25519** is increasingly preferred over RSA/ECDSA for new systems — smaller keys and signatures, no padding-scheme footguns, and deterministic (no per-signature randomness to get wrong, unlike ECDSA — see [[L07]] on why nonce reuse in ECDSA signing directly leaks the private key).
- **Hierarchical PKI vs web-of-trust**: X.509/TLS uses a hierarchical model (this lesson); PGP/GPG uses a decentralized web-of-trust where users vouch for each other's keys directly. Worth understanding both exist and why hierarchical won for the web (centralized revocation and audit) while web-of-trust persists in some developer/security communities.
- **HSM/KMS-backed CA keys**: real CAs (and any org running internal PKI) keep root and intermediate private keys in hardware security modules, offline for roots entirely — this is the operational half of what [[L10]] means by not rolling your own key handling.
- For the full handshake this lesson's chain gets used inside, see the sibling corpus guide `../tls/_index.md`. For where signatures show up in session/token schemes, see `../web-auth/_index.md`. For how compromised or rotated keys get contained blast-radius-wise, see `../secrets-management/_index.md`. For "who's allowed to do what" once identity is established, see `../authorization/_index.md`. For the broader list of crypto-adjacent failure classes this connects to, see `../owasp-top-10/_index.md`.
- Next: [[L10]] closes the ladder with the org-wide question this lesson keeps gesturing at — given all ten of these primitives, how do you choose correctly and avoid rebuilding any of them yourself.
