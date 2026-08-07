
# L01 — The Three Guarantees

**One-line:** Confidentiality, integrity, and authenticity are separate properties — no single primitive gives you all three for free.

## Intuition

Picture a sealed envelope pushed through your mail slot. If the envelope is opaque, nobody walking by can read what's inside — that's confidentiality. If the envelope arrives torn open and taped shut, you know it was tampered with — that's integrity. If the envelope has no return address, no signature, no seal, and no postmark you can verify, you genuinely cannot say who sent it — that's the absence of authenticity.

Now here's the trap most engineers fall into: they seal the envelope (encrypt the data), see that it arrived, and mentally check the box for "secure." But an opaque envelope tells you nothing about who put it in your mailbox. Anyone with access to the mail slot could have dropped one in — including an attacker who intercepted a real envelope, swapped the contents, and re-sealed it in a different opaque wrapper. Encryption alone answers "can a bystander read this?" It does not answer "did this come from who I think it came from?" or "was this modified in transit?"

This is the single most common root cause of real-world cryptographic vulnerabilities: treating "encrypted" as a synonym for "secure," when encryption is one tool that solves exactly one of three independent problems.

## What's actually happening

There are three distinct guarantees a cryptographic system can provide, and you must reason about each one separately, every time, for every piece of data you touch:

**Confidentiality** — only authorized parties can read the data. The threat model is an eavesdropper: someone who can observe the ciphertext (on the wire, on disk, in a database dump) but should learn nothing about the plaintext from it. The primitive family that buys you this is **encryption** — symmetric (AES) or asymmetric (RSA, ECC). Encryption is reversible: someone with the right key can turn ciphertext back into plaintext. That reversibility is the whole point, and it's also why encryption alone says nothing about who holds the key or whether the ciphertext was altered.

**Integrity** — the data has not been modified, whether by an attacker or by corruption in transit. The threat model is a tamperer: someone who can intercept and modify the message (or the storage medium can suffer bit rot) and you need to detect it, even if they can't read the plaintext. The primitive families here are **hashes** (for detecting accidental corruption — checksums, file integrity) and **MACs** (for detecting deliberate, keyed tampering). A hash alone (like a bare SHA-256 digest published next to a file) protects against corruption but not against a deliberate attacker, because anyone can recompute a new hash for a new, tampered file. You need a *keyed* integrity check — a MAC — to make that attack computationally infeasible without knowing the secret.

**Authenticity** — the data actually came from who it claims to have come from, and (usually bundled with integrity) that it wasn't altered after they produced it. The threat model is an impersonator: someone who can inject their own message and have the receiver believe it originated from a trusted party. The primitive families are **MACs** (symmetric — proves "someone who shares this secret key produced this," good enough when both parties already trust each other and share a key) and **digital signatures** (asymmetric — proves "the holder of this specific private key produced this," verifiable by anyone with the public key, without needing to trust the verifier with any secret).

```mermaid
flowchart TD
    T[Threat model: what can the attacker do?] --> E[Eavesdropper: observes the data]
    T --> M[Tamperer: modifies the data]
    T --> I[Impersonator: injects fabricated data]

    E --> C[Confidentiality]
    M --> N[Integrity]
    I --> A[Authenticity]

    C --> CP["Encryption (AES, RSA, ECC) — reversible, keyed"]
    N --> NP["Hashes (accidental corruption) or MACs (deliberate tampering)"]
    A --> AP["MACs (shared-secret) or Digital signatures (asymmetric)"]
```

**Each guarantee answers a different attacker capability, and each is bought by a different primitive family — none of them substitute for each other.**

The critical insight that trips people up: **these three guarantees are orthogonal**. You can have any one without the others:

- Confidentiality without integrity/authenticity: raw AES-CBC or AES-CTR encryption with no MAC. An attacker who can't read the plaintext can still flip bits in the ciphertext and cause predictable, exploitable changes in the decrypted plaintext (this is exactly how padding-oracle and bit-flipping attacks work).
- Integrity without confidentiality: a plaintext message with a SHA-256 hash published alongside it. Anyone can read it, but tampering is detectable (against non-malicious corruption only — see above).
- Authenticity without confidentiality: a digitally signed press release. Everyone can read it — that's the point — but you can cryptographically prove it came from the claimed signer and wasn't altered.
- Integrity + authenticity without confidentiality: an HMAC over a plaintext API request. Anyone can read the payload, but the receiver knows it came from someone holding the shared key and wasn't tampered with in transit.

"It's encrypted" tells you nothing about the last two rows. This is why AEAD (L06) exists as a named category — it's specifically the primitive family built to stop engineers from reaching for encryption alone and silently dropping integrity and authenticity on the floor.

## The workflow

When you're deciding how to protect a piece of data, work through these questions in order — don't skip to "what algorithm should I use," start with "what am I actually defending against":

1. **Who is the threat actor, and what can they observe or control?** Can they read the channel/storage (need confidentiality)? Can they write to it (need integrity)? Can they inject fabricated messages and try to pass them off as legitimate (need authenticity)?
2. **For each guarantee you need, is it actually needed, or assumed?** Don't default to "encrypt everything" — a public release note doesn't need confidentiality, it needs authenticity. Don't default to "hash everything" — a low-entropy secret like a password needs a KDF (L08), not a general-purpose hash.
3. **Pick primitives per guarantee, then check for a combined primitive.** If you need confidentiality AND integrity AND authenticity together (the common case for "encrypt this data"), don't compose three separate primitives by hand — use an AEAD cipher (AES-GCM, ChaCha20-Poly1305) that bundles all three correctly. Hand-rolled composition (encrypt-and-MAC, MAC-then-encrypt, encrypt-then-MAC with mismatched keys) is a well-documented source of vulnerabilities — see L06.
4. **Verify the guarantee is checked, not just computed.** A MAC or signature that's generated but never verified on the receiving end provides nothing. This sounds too obvious to state, but "we compute a checksum" and "we reject the message if the checksum doesn't match" are different lines of code, and the second one is the one that matters.
5. **Name the guarantees explicitly in code review and design docs.** "We encrypt session cookies" is not a complete sentence. "We encrypt session cookies with AES-256-GCM, which gives us confidentiality (the user's session data isn't readable) and integrity/authenticity (the cookie can't be forged or tampered with client-side)" is.

```mermaid
flowchart TD
    Q1[1. What can the threat actor observe or control?] --> Q2[2. Which guarantees are actually needed, not assumed?]
    Q2 --> Q3{Need all three: confidentiality + integrity + authenticity?}
    Q3 -->|Yes| AEAD["Use an AEAD cipher (AES-GCM, ChaCha20-Poly1305) — don't hand-roll composition"]
    Q3 -->|No, only some| Solo["Pick the specific primitive per guarantee needed"]
    AEAD --> Q4[4. Verify the guarantee is checked, not just computed]
    Solo --> Q4
    Q4 --> Q5[5. Name the guarantees explicitly in code review and design docs]
```

**Skipping straight to "pick an algorithm" is the mistake — the workflow only works if each step gates the next.**

## Produce the artifact

Fill in the decision matrix below: for each scenario, mark which guarantee(s) are actually needed (not "which would be nice to have") and name the primitive family that provides it. This is the artifact — do this exercise for real before reading the answer key that follows.

| # | Scenario | Confidentiality? | Integrity? | Authenticity? | Primitive family |
|---|---|---|---|---|---|
| 1 | Store a user's password in your database | | | | |
| 2 | Send a signed software release to the public | | | | |
| 3 | Protect a session cookie's contents from the browser | | | | |
| 4 | Send an encrypted file to a colleague over email | | | | |
| 5 | Publish a public API's changelog / release notes | | | | |
| 6 | Validate a webhook payload from a third-party service (e.g., Stripe) | | | | |

**Answer key:**

| # | Scenario | Confidentiality? | Integrity? | Authenticity? | Primitive family |
|---|---|---|---|---|---|
| 1 | Store a password | No (you should never be able to recover the plaintext, even you) | Yes, implicitly (a corrupted hash just fails login) | Yes — the hash must have come from *this* password, not an attacker-supplied one | **KDF / password hash** (argon2, bcrypt, scrypt) — not encryption, not a general-purpose hash (L08) |
| 2 | Signed software release | No — the binary is public | Yes | Yes — users must trust it came from the real vendor, not a mirror-poisoning attacker | **Digital signature** (L09) — e.g., code-signing cert, PKI chain |
| 3 | Session cookie | Yes, if it holds sensitive claims (user ID, roles, PII) | Yes — a client must not be able to flip a bit and become admin | Yes — the server must only trust cookies it issued | **AEAD** (encrypt the payload, e.g., AES-GCM) or **signed/encrypted token** (e.g., JWT with proper alg, or a MAC'd opaque token) (L06) |
| 4 | Encrypted file over email | Yes — only the recipient should read it | Yes — must detect tampering in transit | Yes — recipient should know it's from you, not an attacker with mail access | **Asymmetric encryption + signature** (e.g., PGP: encrypt-then-sign or sign-then-encrypt) (L04, L09) |
| 5 | Public changelog | No — it's meant to be read by everyone | Yes — readers shouldn't see a tampered version | Yes — readers need to trust it's the real vendor's changelog, not injected by a MITM | **Digital signature** or **integrity via TLS + authenticity via domain/cert trust** — content itself often relies on TLS transport rather than a standalone signature (L09) |
| 6 | Webhook payload validation | No — payload isn't secret to your own server | Yes — must detect tampering | Yes — must prove it came from the real third party (e.g., Stripe), not an attacker POSTing to your endpoint | **HMAC** (shared-secret signature header, e.g., `Stripe-Signature`) (L05) |

Notice the pattern: **every single scenario needs integrity and authenticity.** Confidentiality is the one that's actually optional and scenario-dependent. This is the opposite of how most engineers instinctively rank the three — "encrypted" feels like the default virtuous state, when in practice, unauthenticated data is the far more common and far more exploitable gap.

## Pitfalls

- **"It's HTTPS, so it's authenticated end-to-end."** TLS authenticates the *connection* to the *server*, not the *content* of a payload flowing through multiple hops (e.g., a webhook relayed through a queue, or a JWT passed between microservices after TLS terminates at a load balancer). Don't assume transport-layer authenticity substitutes for payload-layer authenticity once the data leaves the wire.
- **"We hash it, so it's tamper-proof."** A bare hash (MD5, SHA-256) with no key protects against *accidental* corruption only. An attacker who can modify the data can trivially recompute a matching hash. This is the difference between a checksum and a MAC — conflating them is one of the most common mistakes in the field. See L05.
- **Encrypting without authenticating ("encrypt and pray").** Raw AES-CBC/CTR with no MAC lets an attacker who can't read the plaintext still manipulate it — bit-flipping attacks against CTR mode, padding-oracle attacks against CBC. Confidentiality with zero integrity is often *worse* than no encryption at all, because it creates false confidence. Always pair encryption with a MAC, or better, use AEAD outright (L06).
- **Treating a MAC's key-holder as "the" authenticated identity.** A MAC proves "someone who has this shared secret produced this" — if three services share one HMAC key, you cannot distinguish which of the three sent a given message. If you need to know *which* party among many, you need per-party keys or asymmetric signatures, not one shared MAC secret.
- **Assuming signature verification implies the signer is trustworthy.** A valid signature only proves the message wasn't altered and came from the holder of that private key. It says nothing about whether that key *should* be trusted — that's a PKI / trust-anchor question (L09), a separate layer on top of the cryptographic guarantee.
- **Conflating "encrypted at rest" with "protected from insiders."** If the application server holds both the ciphertext and the key (common in naive at-rest encryption), an attacker who compromises the app server gets both — confidentiality bought you nothing against that threat model. Ask "confidentiality from whom?" — the answer changes the design (see envelope encryption, L11).

## Terms used

- **Confidentiality** — the guarantee that only authorized parties can read data; provided by encryption.
- **Integrity** — the guarantee that data has not been altered, accidentally or deliberately; provided by hashes (accidental) or MACs/signatures (deliberate, adversarial).
- **Authenticity** — the guarantee that data genuinely originated from the claimed source; provided by MACs (shared-secret, symmetric trust) or digital signatures (asymmetric, verifiable-by-anyone trust).
- **Primitive** — a low-level cryptographic building block (a hash function, a cipher, a MAC construction) that provides one specific guarantee when used correctly.
- **Encryption** — a reversible transformation of plaintext to ciphertext using a key; provides confidentiality only, by itself.
- **MAC (Message Authentication Code)** — a keyed, fixed-size tag computed over a message; provides integrity + authenticity to anyone holding the shared key.
- **Digital signature** — an asymmetric construction where a private key produces a signature that anyone holding the corresponding public key can verify; provides integrity + authenticity without sharing a secret.
- **Threat model** — an explicit statement of what an attacker can observe, control, or do, used to decide which guarantees actually matter for a given scenario.
- **AEAD (Authenticated Encryption with Associated Data)** — a primitive family that bundles confidentiality, integrity, and authenticity into a single, correctly-composed construction (full treatment in L06).

## Going deeper

- This lesson is the map; the rest of the guide is the territory. L02 sharpens the distinction between hashing, encryption, and signing as concrete mechanisms. L05 and L06 show how integrity/authenticity and confidentiality get combined correctly (and how they get combined incorrectly when engineers hand-roll it).
- Read the original **Cryptographic Doom Principle** (Moxie Marlinspike): if you must perform any cryptographic operation before verifying the MAC on a message, you have almost certainly introduced a vulnerability. It's the sharpest concrete illustration of why "authenticate first, then decrypt" ordering matters — a direct consequence of treating these three guarantees as separate, sequenced checks rather than one blob called "crypto."
- Cross-reference [[../owasp-top-10/_index.md]] — several OWASP Top 10 categories (Cryptographic Failures, Broken Authentication) are, at root, failures to correctly separate or compose these three guarantees.
- Cross-reference [[../web-auth/_index.md]] for how session tokens and cookies apply this matrix in practice (scenario 3 above).
- Cross-reference [[../secrets-management/_index.md]] for how key custody changes who a given guarantee actually protects you *from* (the "confidentiality from whom?" pitfall above).
- Next lesson: [[./L02-hashing-vs-encryption-vs-signing.md]] — breaks down the three mechanism families named here into their concrete properties, reversibility, and correct use cases.
