---
title: Applied Cryptography Fundamentals — Dictionary
type: dictionary
tags: [security, cryptography, study-guide]
---

# Dictionary

**hashing** — A one-way function that maps input of any size to a fixed-size digest. Given the digest, you cannot (feasibly) recover the input, and any change to the input changes the digest unpredictably.

**encryption** — A reversible transformation of plaintext into ciphertext using a key, such that the same key (or its paired key) can recover the original plaintext. Unlike hashing, encryption is designed to be undone.

**digital signature** — An asymmetric-crypto construction where a private key signs data (typically a hash of it) and the corresponding public key verifies that signature, proving both origin and integrity without proving confidentiality.

**symmetric key** — A single secret key used for both encryption and decryption (or both MAC generation and verification). Fast, but requires both parties to already share the secret.

**asymmetric key (public/private key pair)** — A mathematically linked pair of keys where operations done with one can only be undone or verified with the other. Solves the problem of establishing a shared secret over an insecure channel.

**MAC (message authentication code)** — A short tag computed over a message using a shared secret key, proving both that the message wasn't altered (integrity) and that it came from someone holding the key (authenticity).

**HMAC** — A specific, well-vetted MAC construction that wraps a hash function (e.g. HMAC-SHA256) in a way that resists the length-extension and other attacks that naive hash(key + message) constructions are vulnerable to.

**KDF (key derivation function)** — A function that derives one or more cryptographic keys from a lower-entropy input (like a password or a shared secret), often intentionally slow or memory-hard to resist brute-force.

**salt** — Random data mixed into a password (or other input) before hashing/KDF processing, unique per record, so that identical inputs produce different outputs and precomputed attack tables (rainbow tables) become useless.

**nonce** — "Number used once" — a value that must never repeat under the same key for a given cipher mode (e.g. AES-GCM, CTR). Reuse can leak plaintext or allow forgery, depending on the mode.

**IV (initialization vector)** — A starting value fed into certain cipher modes (e.g. CBC) to ensure that encrypting the same plaintext twice under the same key produces different ciphertext. Requirements differ by mode: some need only uniqueness, others need unpredictability.

**AEAD (authenticated encryption with associated data)** — A cryptographic construction (e.g. AES-GCM, ChaCha20-Poly1305) that provides confidentiality and integrity/authenticity in a single API call, and can additionally bind unencrypted "associated data" (like a user ID) to the ciphertext.

**block cipher mode (ECB/CBC/CTR/GCM)** — The algorithm that governs how a block cipher (like AES) is applied across data longer than one block. ECB leaks structural patterns and is disqualified for general use; CBC, CTR, and GCM each make different tradeoffs on error propagation, parallelism, and built-in integrity.

**argon2** — A modern, memory-hard password-hashing function (winner of the Password Hashing Competition) designed to resist both brute-force CPU attacks and GPU/ASIC parallelization by requiring significant memory per attempt.

**bcrypt** — A widely deployed, adaptive password-hashing function with a tunable work factor, older than argon2 but still considered acceptably secure when configured with a sufficient cost parameter.

**PKI (public key infrastructure)** — The system of certificate authorities, certificates, and trust anchors that lets a party verify that a public key actually belongs to the entity it claims to represent.

**certificate chain** — The sequence of certificates from a leaf (end-entity) certificate up through one or more intermediate certificate authorities to a trusted root, each link signed by the next, establishing a verifiable chain of trust.

**padding oracle attack** — An attack where an application leaks (via distinguishable error messages or timing) whether decrypted ciphertext had valid padding, letting an attacker decrypt data byte-by-byte without knowing the key.

**envelope encryption** — A key-management pattern where data is encrypted with a data key, and that data key is itself encrypted ("wrapped") by a master key (often held in a KMS), limiting the master key's direct exposure and simplifying rotation.

**forward secrecy** — A property of a key-exchange scheme where compromise of a long-term key does not allow an attacker to decrypt past session traffic, because session keys were derived using ephemeral values that are discarded after use.

**ChaCha20-Poly1305** — An AEAD construction combining the ChaCha20 stream cipher with the Poly1305 MAC, widely used as a fast, side-channel-resistant alternative to AES-GCM, especially on hardware without AES acceleration.

**constant-time comparison** — A comparison routine that takes the same amount of time regardless of where or whether two values differ, preventing timing attacks that could otherwise leak information (e.g. a MAC value) one byte at a time.

**key rotation** — The practice of periodically replacing cryptographic keys with new ones, limiting the amount of data exposed if any single key is ever compromised and containing "blast radius."

**rainbow table** — A precomputed table mapping likely plaintexts (e.g. common passwords) to their hash outputs, used to reverse unsalted hashes quickly; salting defeats this attack by making precomputation infeasible.
