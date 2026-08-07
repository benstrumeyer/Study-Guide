---
title: Applied Cryptography Fundamentals — Concepts
type: concepts
tags: [security, cryptography, study-guide]
---

# Concepts: The Route Up

1. **The three guarantees.** Confidentiality, integrity, and authenticity are separate properties — no single primitive buys you all three for free, so start by naming which one(s) a scenario actually needs.
2. **Hashing vs encryption vs signing.** Hashing is one-way and produces a fixed-size digest; encryption is reversible with a key; signing is an asymmetric proof of origin. Confusing these three is the most common crypto mistake.
3. **Symmetric vs asymmetric cryptography.** Symmetric crypto is fast but requires a shared secret; asymmetric crypto solves key distribution at the cost of speed — real systems combine both.
4. **Block ciphers and modes of operation.** AES is just the cipher; the mode (ECB/CBC/CTR/GCM) decides whether encrypting the same plaintext twice leaks structure, and why ECB is disqualified.
5. **MACs and HMAC.** A MAC proves a message wasn't tampered with and came from someone holding the shared key; HMAC is the standard, safe construction rather than naively hashing key+message.
6. **Authenticated Encryption with Associated Data (AEAD).** AEAD fuses confidentiality and integrity into a single primitive (AES-GCM, ChaCha20-Poly1305), closing the gap where developers forget the integrity step.
7. **Nonces and IVs.** Every mode with a nonce or IV has a uniqueness (or unpredictability) contract — break it once and confidentiality or authenticity can collapse entirely.
8. **Key Derivation Functions vs general-purpose hashes.** KDFs stretch low-entropy secrets (like passwords) safely; general-purpose hashes are built for speed, which is the opposite of what a password hash needs.
9. **Password hashing (argon2/bcrypt/scrypt).** Deliberately slow, salted, memory-hard functions defeat brute-force and rainbow-table attacks — SHA-256(password) is a vulnerability, not a design.
10. **Digital signatures and PKI.** A signature proves origin and integrity, but "valid signature" only means as much as the certificate chain and trust anchor behind it.
11. **Key management and envelope encryption.** Real systems need rotation, KMS integration, and blast-radius containment — key management is a design discipline, not an afterthought.
12. **Common misuse anti-patterns.** Hardcoded keys, reused nonces, roll-your-own crypto, and padding oracles are the recurring ways teams end up in postmortems — recognizing them is the capstone skill.
