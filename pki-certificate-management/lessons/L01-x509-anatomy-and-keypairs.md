# L01 — What a Certificate Actually Is: X.509 Anatomy and Keypairs

## Intuition

A certificate is a notarized business card. It says "this public key belongs to this name," and it's signed by someone whose job is to vouch for that binding. That's the entire concept. Everything else in PKI — CAs, trust stores, revocation, ACME, mTLS — is machinery built around getting that one sentence to be trustworthy at scale, automatically, for machines that can't phone a human to ask "is this really you?"

The trap most engineers fall into is treating a certificate like a password or a secret. It isn't. A certificate is public — you're supposed to hand it to every stranger who connects to you. The thing that makes the binding meaningful isn't the certificate file, it's the private key that never leaves your server, plus a chain of signatures that lets a stranger decide whether to believe the claim. If you remember one thing from this lesson: **a certificate is an assertion, not a fact.** It becomes a fact only after someone validates the signature chain up to something they already trust. Get comfortable reading one field by field, because every downstream lesson in this guide (chains, TLS handshakes, revocation, mTLS) is really just "what do you do when one of these fields is wrong, expired, or unverifiable."

## What's actually happening

### The two pieces: the keypair and the assertion

Before there's a certificate, there's a keypair — a mathematically linked pair of numbers (or elliptic curve points), one public, one private. The math (RSA, ECDSA, or increasingly Ed25519) guarantees a one-way relationship: anything encrypted with the public key can only be decrypted with the private key, and anything signed with the private key can be verified with the public key — but you cannot derive the private key from the public key in any feasible amount of time.

That asymmetry is the entire foundation. The public key can be shouted from rooftops. The private key must never leave the possession of whoever generated it. The moment it does — copied to a laptop, checked into a git repo, exfiltrated by malware — the identity it represents is compromised, full stop, regardless of what any certificate says.

A certificate's job is to take that public key and glue an identity to it in a way a third party can verify. Structurally it's an X.509 data structure (RFC 5280) containing:

1. **Version** — almost always `3` today. v1 (1988) and v2 are essentially extinct; v3 introduced the extensions field that everything modern (SAN, key usage, basic constraints) depends on.
2. **Serial number** — a unique integer the issuing CA assigns. Used as the primary key for revocation lookups (CRL entries and OCSP requests are keyed by issuer + serial).
3. **Signature algorithm** — how the issuer signed this cert (e.g., `sha256WithRSAEncryption`, `ecdsa-with-SHA256`). Appears twice in the cert — once in the TBS (to-be-signed) portion declaring intent, once outside it describing what was actually used — and browsers/clients check these match to catch a specific downgrade attack class.
4. **Issuer** — the Distinguished Name (DN) of whoever signed this certificate. This is a pointer, not a security boundary by itself.
5. **Validity** — `notBefore` / `notAfter` timestamps. Outside this window the cert is invalid, full stop, no matter how correct everything else is.
6. **Subject** — the DN of who this certificate is about. Historically the Common Name (CN) held the hostname; that's deprecated for TLS server certs (see below).
7. **Subject Public Key Info (SPKI)** — the actual public key, plus the algorithm it's for.
8. **Extensions (v3)** — the part that does the real work in modern PKI:
   - **Subject Alternative Name (SAN)** — the list of hostnames/IPs/emails this cert is actually valid for. This is what browsers check today, not CN.
   - **Basic Constraints** — is this a CA (`CA:TRUE`) that can sign other certificates, or a leaf (`CA:FALSE`) that can't?
   - **Key Usage / Extended Key Usage** — what the key is allowed to be used for (digital signature, key encipherment, TLS server auth, TLS client auth, code signing...).
   - **Authority Key Identifier / Subject Key Identifier** — fingerprints used to build chains when multiple certs share a subject name.
   - **CRL Distribution Points / Authority Information Access (AIA)** — where to fetch revocation info (CRL URL) and the issuer's certificate (OCSP responder URL, CA issuer URL).
9. **Signature** — the CA's signature over everything above (technically over the DER-encoded TBSCertificate), computed with the CA's *private* key.

### What "signed" concretely means

This is the part people wave their hands at. Concretely: the issuer takes the entire TBSCertificate structure (everything except the outer signature wrapper), hashes it (e.g., SHA-256), and encrypts that hash with their private key (or, for ECDSA, runs the signing algorithm over the hash). That encrypted/signed hash is appended as the certificate's signature field.

Anyone holding the issuer's *public* key can now: re-hash the TBSCertificate themselves, decrypt/verify the signature using the issuer's public key, and compare. If the hashes match, two things are proven simultaneously:

- **Integrity** — nothing in the certificate was altered after the CA signed it (changing even one byte changes the hash).
- **Authenticity** — whoever holds the issuer's private key (presumably the CA) actually produced this signature; nobody else could have, because only they hold that private key.

Note what this does *not* prove: it doesn't prove the subject named in the certificate actually controls the domain, or is a real company, or is trustworthy in any moral sense. It proves the CA *asserted* those things at issuance time, using whatever validation process that CA follows (domain control checks for DV, business docs for OV/EV — covered in L03). The signature is cryptographic proof of "the CA said so," not proof of "it's true." That distinction matters enormously the day a CA gets compromised or is careless (see the DigiNotar and Symantec distrust events — CAs really did sign certs for domains they never validated).

### Self-signed vs CA-signed — same math, different trust question

A self-signed certificate is signed with its own private key — the issuer and subject are the same entity. Structurally it's identical to a CA-issued cert; `openssl` can't tell the difference by looking at the fields alone (you infer it because Issuer == Subject and the signature verifies against the cert's own public key).

The cryptography in a self-signed cert is exactly as strong as in a CA-signed one — RSA-2048 is RSA-2048 either way. What's missing isn't math, it's a *pre-existing trust relationship*. When your browser sees a CA-signed cert, it checks the signature against a CA public key that shipped in the OS/browser trust store — a decision made in advance, out-of-band, based on the CA passing audits (WebTrust, CA/Browser Forum baseline requirements). When it sees a self-signed cert, there's no such prior decision to lean on. The signature still verifies (the math is fine) — there's just no reason for a stranger to care that it verifies, because anyone can generate a keypair and sign their own claim about themselves. "I certify that I am who I say I am" is not a statement that constrains an attacker at all.

This is why a self-signed cert is fine for: your local dev environment, an internal service where you manually distribute the cert as a trusted root, mutual-TLS between two systems you control end to end. It is not fine for: a public-facing service where strangers need to establish trust with zero prior relationship — that's what the CA hierarchy in L02 exists to solve.

### Claim vs proof — why validation is a separate step

Put it together: a certificate you receive over the wire is a *claim* — "here is a public key, and here is who it belongs to, signed by X." Before you can treat that claim as true, a relying party (browser, curl, another microservice) must independently:

1. Verify the signature chains up to something already trusted (L02).
2. Verify you're currently inside the validity window (L05).
3. Verify the hostname you intended to reach matches a SAN entry (L04).
4. Verify the cert hasn't been revoked (L06).

Skip any one of those checks and you've reduced "cryptographic proof of identity" back down to "a PDF someone handed you that says trust me." This is the single most common category of PKI vulnerability in real code: libraries or custom HTTP clients that disable certificate verification (`verify=False`, `rejectUnauthorized: false`, `-k` in curl) to "get past an error," which throws away every one of those four checks and reduces TLS to unauthenticated encryption — an attacker in the middle can hand you their own valid-looking cert and you'll accept it.

## The workflow

The concrete, hands-on version of "understand a certificate":

1. **Generate a keypair.** Modern practice: ECDSA P-256 or RSA-2048 minimum (RSA-3072 if you want more margin; avoid RSA-1024, it's broken-adjacent).
2. **Generate a self-signed certificate from that keypair**, filling in subject and SAN.
3. **Decode it** with `openssl x509 -text` and walk every field, matching it to what's above.
4. **Inspect the raw bytes/structure** with `openssl asn1parse` to see that X.509 is just ASN.1 DER underneath — there's no magic, it's a tagged binary tree.
5. **Articulate, in writing, what trust this specific certificate does and doesn't confer** — this is the artifact.

## Produce the artifact

### Step 1 — generate a keypair + self-signed cert in one shot

```bash
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
  -keyout lesson.key -out lesson.crt -days 30 -nodes \
  -subj "/CN=lesson.local" \
  -addext "subjectAltName=DNS:lesson.local,DNS:www.lesson.local"
```

What each flag actually did:
- `-newkey ec ... prime256v1` generated a fresh ECDSA keypair on the P-256 curve (this is the "public/private keypair mechanics" step — happens before any certificate exists).
- `-x509` tells openssl to skip the CSR step and directly wrap the public key in a self-signed certificate, signing the TBSCertificate with the private key we just generated.
- `-nodes` = "no DES," i.e., don't encrypt the private key file with a passphrase (fine for a lesson artifact, never fine for a production CA key).
- `-days 30` sets `notBefore`/`notAfter`.
- `-subj` sets the Subject DN's CN.
- `-addext subjectAltName` sets the SAN extension — the field that actually matters for hostname validation.

You now have two files: `lesson.key` (private key — never transmit this) and `lesson.crt` (the certificate — public, meant to be handed out).

### Step 2 — decode it field by field

```bash
openssl x509 -in lesson.crt -text -noout
```

Annotate the real output against the model above. A representative excerpt and what to write next to each line:

```
Certificate:
    Data:
        Version: 3 (0x2)                                  # v3 -> extensions available
        Serial Number:
            5e:3a:9c:11:...                                # unique per issuer, used in revocation lookups
        Signature Algorithm: ecdsa-with-SHA256              # how the TBS cert was hashed+signed
        Issuer: CN = lesson.local                           # == Subject -> this is self-signed
        Validity
            Not Before: Jul  1 00:00:00 2026 GMT
            Not After : Jul 31 00:00:00 2026 GMT             # 30-day validity window
        Subject: CN = lesson.local
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                pub:
                    04:7a:2f:...                              # the actual public key material
                ASN1 OID: prime256v1
        X509v3 extensions:
            X509v3 Subject Alternative Name:
                DNS:lesson.local, DNS:www.lesson.local        # what hostnames this cert actually covers
            X509v3 Basic Constraints: critical
                CA:FALSE                                      # this is a leaf, cannot sign other certs
            X509v3 Subject Key Identifier:
                B4:1D:...                                     # fingerprint of THIS cert's public key
            X509v3 Authority Key Identifier:
                keyid:B4:1D:...                               # points back to itself -> confirms self-signed
    Signature Algorithm: ecdsa-with-SHA256
    Signature Value:
        30:45:02:21:...                                       # the CA's (here: our own) signature over the TBS block
```

Your annotation deliverable should be exactly this: paste your real output and, for every field, write one sentence stating what it constrains and how a relying party would use it. Two fields deserve special callouts in your write-up:

- **Subject Key Identifier == Authority Key Identifier** is your proof, without even comparing Issuer/Subject strings, that this cert was signed by its own key — mechanically confirming "self-signed."
- **Basic Constraints: CA:FALSE** means even if you *wanted* to use this cert to sign other certificates, compliant validators will reject the resulting chain. This is the field that stops a compromised leaf cert from being used to mint arbitrary new certs.

### Step 3 — prove the private key never has to leave, and prove what the signature actually verifies

```bash
# Confirm the public key embedded in the cert matches the public half of your private key
openssl x509 -in lesson.crt -noout -pubkey > from_cert.pub
openssl ec -in lesson.key -pubout > from_key.pub
diff from_cert.pub from_key.pub   # should be identical — same keypair, no key ever left your machine to prove this

# Verify the self-signature cryptographically
openssl verify -CAfile lesson.crt lesson.crt
# -> lesson.crt: OK   (verifies because issuer's pubkey, embedded in the file itself, checks out against the signature)
```

That last command is worth sitting with: `openssl verify` is trusting `lesson.crt` *as a root* only because you explicitly told it to (`-CAfile lesson.crt`). This is the whole self-signed-vs-CA-signed distinction made literal at the command line — the verification succeeds mathematically, but only because you manually declared trust in this exact file. Nothing about the file itself earns that trust; a browser handed this same file with no `-CAfile` override would reject it as untrusted (or in modern Chrome, refuse to even offer a click-through for a self-signed leaf without the right extensions).

### Step 4 — write the trust statement

Close the artifact with 4-6 sentences answering directly: *What does `lesson.crt` prove, and to whom?* A strong answer looks like:

> This certificate cryptographically proves that whoever holds the private key matching the embedded SPKI controls that key, and that the SAN/CN fields were asserted by that same key-holder at generation time — because issuer and subject are identical, the "assertion" and the "verification" are performed by the same party. It proves nothing to a third party who has no prior reason to trust `CN=lesson.local` specifically, because anyone, including an attacker, can generate an identical-looking self-signed cert for any name they choose. It would only become meaningful to a stranger if (a) they'd previously pinned this exact public key out-of-band, or (b) a CA already in their trust store had signed it instead — at which point trust flows from the CA's audited issuance policy, not from the leaf certificate's own signature.

## Pitfalls

- **Confusing "CN" with "what the browser actually checks."** Since ~2017 (Chrome) and RFC 6125/9110 guidance, CN is ignored for hostname matching in TLS server certs — only SAN entries count. A cert with the right CN and no matching SAN will fail hostname validation in every modern client. Always set SAN, even for CN=only-looking single-host certs.
- **Treating "the cert file" as a secret.** The `.crt`/`.pem` cert file is meant to be public. Nearly every real incident is the `.key` file, not the `.crt` file, ending up somewhere it shouldn't (committed to git, baked into a public Docker image layer, left in a world-readable S3 bucket). Audit key material, not cert material.
- **Assuming "self-signed" and "invalid" are the same thing.** A self-signed cert is cryptographically valid (signature verifies) and semantically untrusted (no pre-existing trust relationship) — two different, independent properties. Confusing them is why engineers reach for `-k`/`verify=False` instead of properly trusting the specific cert or its issuer.
- **Disabling verification to "fix" a cert error.** `curl -k`, `NODE_TLS_REJECT_UNAUTHORIZED=0`, `requests.get(..., verify=False)`, `InsecureSkipVerify: true` in Go — every one of these silently drops chain, hostname, expiry, and revocation checking simultaneously. Use them at most as a temporary local-dev diagnostic, never left in code that talks to anything over an untrusted network.
- **Forgetting the signature covers a specific encoding, not "the fields."** X.509 is DER-encoded ASN.1. Re-serializing the same logical fields with a different encoder can produce different bytes and break the signature even though "nothing changed" conceptually. This is why you edit certificates by re-issuing them, never by hand-patching the file.
- **Weak or wrong key algorithm/size going unnoticed** because the cert "just works." A cert built on RSA-1024 or MD5-signed (both real, both once common) decodes and displays fine in `openssl x509 -text` — the tool doesn't grade your crypto choices for you. Check algorithm and key size explicitly during any audit; don't assume "it decoded" means "it's fine."
- **Serial number collisions/predictability** were a real historical CA weakness (insufficiently random serials made forgery/collision attacks easier against MD5-based chains, e.g., the 2008 rogue CA cert research). Modern baseline requirements mandate ≥64 bits of CSPRNG entropy in serial numbers for exactly this reason — a good thing to know if you're ever evaluating an internal CA's practices (L09).

## Terms used

- **X.509** — the ITU-T standard (profiled for the internet by RFC 5280) defining the certificate data structure covered above.
- **ASN.1 / DER** — Abstract Syntax Notation One, the schema language X.509 is defined in; DER (Distinguished Encoding Rules) is the specific binary serialization used on the wire. PEM is just DER, base64-encoded with `-----BEGIN/END-----` wrappers for text-safe handling.
- **Keypair** — a mathematically linked public/private key pair (RSA, ECDSA, or Ed25519) where operations with one key can only be reversed/verified by the other.
- **SPKI (Subject Public Key Info)** — the certificate field holding the actual public key and its algorithm.
- **DN (Distinguished Name)** — a structured name (CN, O, OU, C, etc.) used for both Issuer and Subject fields.
- **SAN (Subject Alternative Name)** — the v3 extension listing the actual hostnames/IPs/emails a cert is valid for; what modern clients check instead of CN.
- **Basic Constraints** — the extension declaring whether a cert can act as a CA (sign other certs) or is a leaf.
- **TBSCertificate** — "to-be-signed certificate," the inner structure (everything except the outer signature) that actually gets hashed and signed.
- **Self-signed certificate** — a certificate whose Issuer equals its Subject, signed with its own private key.
- **CA (Certificate Authority)** — an entity whose private key signs other entities' certificates, and whose public key/root cert is distributed in advance to relying parties' trust stores.
- **Relying party** — whoever is receiving and validating a certificate (browser, HTTP client, service mesh sidecar).
- **Chain of trust** — the sequence of signatures from a leaf cert up through intermediate(s) to a root already present in a trust store; the subject of L02.

## Going deeper

- **RFC 5280** — the canonical spec for X.509 v3 certificates and CRL profiles used on the internet. Dense but the ground truth for every field discussed above.
- `openssl asn1parse -in lesson.crt -inform PEM` — strip away openssl's friendly `-text` formatting and see the raw ASN.1 tag/length/value tree. Useful once, to permanently demystify "what even is a certificate file."
- **CA/Browser Forum Baseline Requirements** — the industry document (not a formal standard, but treated as one) that governs what publicly-trusted CAs are and aren't allowed to put in a cert, including the serial-number entropy rule mentioned in Pitfalls.
- Try regenerating the artifact with `-newkey rsa:2048` instead of EC, decode it, and diff the extensions output against your ECDSA version — the only meaningful differences should be in Signature Algorithm and Subject Public Key Info; everything else in the anatomy is identical regardless of key algorithm.
- Next lesson (L02, `./L02-chains-of-trust.md`) picks up exactly where "self-signed means no prior trust relationship" leaves off: how root CAs get into trust stores in the first place, what an intermediate CA buys you operationally, and how a relying party actually walks Issuer → Subject links to build a verifiable chain.
