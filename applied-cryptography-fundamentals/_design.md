---
title: Applied Cryptography Fundamentals — Design
type: design
tags: [security, cryptography, study-guide]
---

# Design Notes

**Cluster:** security
**Scope:** hashing vs encryption vs signing; symmetric vs asymmetric; MACs/HMAC; KDFs and password hashing (argon2/bcrypt); nonces/IVs; authenticated encryption (AEAD); when to use what; how engineers misuse crypto.

## Ladder (concepts_ladder)

1. The three guarantees: confidentiality, integrity, authenticity — and which primitive buys you which
2. Hashing (one-way, fixed-size digest) vs encryption (reversible with a key) vs signing (asymmetric proof of origin)
3. Symmetric vs asymmetric cryptography: shared-secret speed vs public-key key-distribution
4. Block ciphers and modes of operation: why ECB leaks patterns and CBC/CTR/GCM exist
5. MACs and HMAC: integrity + authenticity without a key-exchange problem
6. Authenticated Encryption with Associated Data (AEAD): bundling confidentiality and integrity into one primitive
7. Nonces and IVs: uniqueness requirements and what happens when they repeat
8. Key Derivation Functions vs general-purpose hashes: stretching low-entropy secrets safely
9. Password hashing (argon2/bcrypt/scrypt): why SHA-256(password) is a vulnerability, not a design
10. Digital signatures and PKI: certificate chains, trust anchors, and what 'verified' actually means
11. Key management and envelope encryption: rotation, KMS, and blast-radius containment
12. Common misuse anti-patterns: hardcoded keys, reused nonces, roll-your-own crypto, padding oracles

## Lessons

| # | Title | One-line | Artifact |
|---|---|---|---|
| L01 | The Three Guarantees | Confidentiality, integrity, and authenticity are separate properties — no single primitive gives you all three for free. | Filled-in decision matrix mapping 6 real scenarios to the guarantee(s) needed |
| L02 | Hashing vs Encryption vs Signing | Three primitives get conflated constantly — one is one-way, one is reversible with a key, one proves origin with a keypair. | Annotated code review of 3 vulnerable-vs-fixed snippets |
| L03 | Symmetric Crypto and Block Cipher Modes | AES is fast and shared-key, but the mode of operation decides whether it's actually safe. | Lab: encrypt the same bitmap under ECB and CBC/GCM, compare visually, explain the leak |
| L04 | Asymmetric Crypto and Key Exchange | RSA/ECC key pairs solve the problem symmetric keys can't: agreeing on a secret over an insecure channel. | Sequence diagram of a hybrid encryption handshake (ECDH → symmetric key → AES-GCM) |
| L05 | MACs and HMAC | A MAC proves a message wasn't tampered with and came from someone holding the shared key — HMAC is the standard construction. | Reviewer checklist for constant-time MAC comparison and key sourcing |
| L06 | Authenticated Encryption (AEAD) | AES-GCM and ChaCha20-Poly1305 fuse encryption and a MAC into one call, closing the integrity gap. | Working AEAD encrypt/decrypt exercise that tampers with ciphertext and shows rejection |
| L07 | Nonces, IVs, and the Perils of Reuse | Every mode with a nonce or IV has a uniqueness contract — break it once and guarantees collapse. | Worked failure-mode writeup: two GCM ciphertexts under the same key+nonce |
| L08 | KDFs and Password Hashing | Passwords need argon2/bcrypt/scrypt — deliberately slow, salted, memory-hard functions. | Benchmark script: crack-attempt cost of SHA-256(password) vs bcrypt |
| L09 | Digital Signatures and PKI Basics | A signature proves who signed something — but 'valid signature' only means as much as the certificate chain behind it. | Annotated diagram of a real TLS certificate chain (leaf → intermediate → root) |
| L10 | Choosing What to Use — and Not Rolling Your Own | Given a scenario, pick the right primitive from a decision framework, and recognize the anti-patterns. | Capstone design doc: encrypt user documents at rest, share links between users |

## Rubric Dimensions

- Matches each scenario to the correct security property (confidentiality/integrity/authenticity) before picking a primitive
- Never conflates hashing, encryption, and signing in explanation or in code
- Selects a safe block cipher mode and can explain why ECB is disqualified
- States and respects nonce/IV uniqueness requirements for the mode in use
- Uses a memory-hard KDF (argon2/bcrypt/scrypt) for password storage, never a fast general-purpose hash
- Explains HMAC's purpose and requires constant-time comparison on verification
- Knows when asymmetric crypto is needed for key exchange vs when symmetric suffices
- Can trace and validate a certificate/trust chain, not just check 'signature valid'
- Recognizes crypto misuse anti-patterns during code review (hardcoded keys, reused nonces, custom constructions)
- Defaults to vetted libraries (libsodium, platform crypto APIs) over hand-rolled implementations
- Designs a key management/rotation approach appropriate to the threat model and blast radius
- Communicates crypto tradeoffs (performance, complexity, security margin) in plain language to non-specialists

## Crosslinks (existing_guide_crosslinks)

- [owasp-top-10](../owasp-top-10/_index.md)
- [web-auth](../web-auth/_index.md)
- [secrets-management](../secrets-management/_index.md)
- [tls](../tcp-tls-quic/_index.md)
- [authorization](../authorization/_index.md)
