# Applied Cryptography Fundamentals

Cryptography, as engineers actually meet it, is not cryptanalysis. Nobody expects you to invent a cipher or prove a security reduction. What you're actually graded on, in code review and in postmortems, is much narrower and much more learnable: can you name which guarantee(s) a piece of data needs, can you avoid confusing the handful of primitive families that provide those guarantees, and can you reach for a vetted library instead of composing your own? This lesson takes you from "confidentiality, integrity, and authenticity are different things" up to "here's a design doc for encrypting user data at rest with sane key rotation," in ten levels. By the end you'll be able to: match any real-world scenario to the guarantees it needs; pick a safe block-cipher mode and explain why the unsafe ones fail; use MACs, AEAD, KDFs, and signatures correctly, including the small implementation details (constant-time comparison, nonce uniqueness, encrypt-then-MAC ordering) that are actually where breaches happen; trace a certificate chain instead of trusting a green padlock; and recognize the anti-pattern catalog — hardcoded keys, reused nonces, roll-your-own crypto, padding oracles — that shows up in nearly every real crypto postmortem ever written.

**How to use this lesson.** Read it top to bottom once for the shape, then treat each level as something to actually *do* — every level ends with a "Prove it" line naming a concrete artifact (a decision matrix, a bitmap you encrypt three ways, a handshake diagram, a benchmark, a chain diagram, a design doc). The depth is front-loaded on mechanism because that's where the bugs live; use the glossary at the end as a fast lookup during the voice Q&A that follows.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Foundation | Separate confidentiality, integrity, and authenticity before picking any primitive |
| 2 | Foundation | Never conflate hashing, encryption, and signing — in explanation or in code |
| 3 | Core | Pick a safe block-cipher mode and explain why ECB is disqualified |
| 4 | Core | Use asymmetric crypto correctly to bootstrap a symmetric session key, with forward secrecy |
| 5 | Core | Build and verify a MAC with HMAC, using constant-time comparison |
| 6 | Core | Default to AEAD instead of hand-composing encryption and a MAC |
| 7 | Core | Respect the uniqueness/unpredictability contract every nonce or IV carries |
| 8 | Core | Use a memory-hard KDF for password storage, never a fast general-purpose hash |
| 9 | Advanced | Trace and validate a certificate chain, not just check "signature valid" |
| 10 | Capstone | Diagnose guarantee → primitive → vetted library, and recognize the misuse anti-pattern catalog (including key management/envelope encryption) |

---

## Level 1 — The Three Guarantees

**Capability:** Matches each scenario to the correct security property (confidentiality/integrity/authenticity) before picking a primitive.

**Concepts in this level's cluster:** confidentiality, integrity, authenticity, threat model, primitive, orthogonality of the three guarantees.

### Teaching

Picture a sealed envelope through your mail slot. Opaque envelope: nobody walking by can read the contents — that's **confidentiality**. It arrives torn and re-taped: you know it was tampered with — that's **integrity**. No return address, no seal, no verifiable postmark: you genuinely can't say who sent it — that's the absence of **authenticity**.

The trap nearly every engineer falls into: seal the envelope (encrypt the data), see it arrive, and mentally check the box marked "secure." An opaque envelope tells you nothing about who dropped it in your mailbox — anyone with access to the mail slot could have, including an attacker who intercepted a real envelope, swapped the contents, and resealed it. Encryption alone answers "can a bystander read this?" It does not answer "did this come from who I think?" or "was this modified?" This is the single most common root cause of real crypto vulnerabilities: treating "encrypted" as a synonym for "secure," when it's one tool solving exactly one of three independent problems.

Work through each guarantee by its threat model — who can do what to the data:

- **Confidentiality** — threat is an eavesdropper who can observe ciphertext but should learn nothing about plaintext. Bought by **encryption**, symmetric or asymmetric. Encryption is reversible by design — that reversibility is the whole point, and also why encryption alone says nothing about tampering or origin.
- **Integrity** — threat is a tamperer (deliberate) or corruption (accidental). Bought by **hashes** (detect accidental corruption only — anyone can recompute a new hash for new, tampered data) or **MACs** (keyed, so tampering without the key is infeasible to hide).
- **Authenticity** — threat is an impersonator injecting fabricated messages. Bought by **MACs** (symmetric — "someone who shares this key produced this") or **digital signatures** (asymmetric — "the holder of this specific private key produced this," verifiable by anyone).

The critical insight: **these three are orthogonal** — you can have any one without the others. Raw AES-CBC/CTR with no MAC gives confidentiality but zero integrity (an attacker who can't read the plaintext can still flip ciphertext bits and cause predictable, exploitable plaintext changes — this is exactly how padding-oracle and bit-flipping attacks work). A bare SHA-256 digest published alongside a file gives integrity against corruption but not against a deliberate attacker who can just recompute it. A digitally signed press release gives authenticity with zero confidentiality — everyone can read it, that's the point. An HMAC over a plaintext API request gives integrity + authenticity with zero confidentiality.

The workflow: name the threat actor and what they can observe/control; ask, for each guarantee, whether it's actually needed or just assumed (a public release note needs authenticity, not confidentiality; a password needs a KDF, not a general hash); if you need all three together, reach for a combined primitive (AEAD) rather than hand-composing three — hand-rolled composition (encrypt-and-MAC, MAC-then-encrypt, mismatched keys) is a well-documented vulnerability source; verify the guarantee is actually *checked*, not just computed (a MAC that's generated but never verified on receipt provides nothing); and name guarantees explicitly in review — "we encrypt session cookies" is not a complete sentence.

Common misreadings to flag: "It's HTTPS, so it's authenticated end-to-end" (TLS authenticates the *connection*, not payload flowing through multiple hops after termination); "we hash it, so it's tamper-proof" (a bare hash defeats corruption, not an adversary); "encrypt and pray" (confidentiality with zero integrity is often *worse* than no encryption — false confidence); treating a MAC's key-holder as *the* identity (if three services share one HMAC key you can't tell which sent a message); assuming signature verification implies the signer is trustworthy (that's a PKI question, Level 9); and conflating "encrypted at rest" with "protected from insiders" (if the app server holds both ciphertext and key, compromising it defeats confidentiality entirely — ask "confidentiality *from whom*?").

**Prove it:** Fill in a decision matrix across six real scenarios (storing a password, a signed software release, a session cookie, an encrypted email attachment, a public changelog, a webhook payload) — mark which guarantee(s) are actually needed and the primitive family that provides it. The pattern that falls out: *every* scenario needs integrity and authenticity; confidentiality is the one that's actually optional.

---

## Level 2 — Hashing vs Encryption vs Signing

**Capability:** Never conflates hashing, encryption, and signing in explanation or in code.

**Concepts in this level's cluster:** digest, one-way function, reversibility, symmetric vs asymmetric direction, key direction for encryption vs signing, certificate/PKI (forward pointer).

### Teaching

Three mental objects: **hashing** is a paper shredder — feed something in, get confetti out, no way back, and no key needed (anyone can run the same shredder and compare confetti). **Encryption** is a locked box with a key — reversible by design, and only reversible by whoever holds the right key. **Signing** is a wax seal pressed with your signet ring — anyone can check the seal came from the ring-holder and wasn't altered, but only the ring-holder can press it. Signing doesn't hide anything; it proves origin and integrity.

The recurring bug: someone needed the shredder and reached for the locked box, or vice versa, because both "sound like" security. The direction of the mistake is usually catastrophic, not cosmetic.

Pin down the math: hashing is `H(x)=y`, one-way, deterministic, fixed-size, with the avalanche effect (any single-bit change scrambles the output). No key, no decrypt. It buys integrity ("has this changed?") but not confidentiality on its own — anyone can compute `H` for any guess and compare, which is exactly the attack that sinks naive password hashing (Level 8).

Encryption is `E(k,m)=c`, `D(k,c)=m` — reversible, specifically by whoever holds `k`. Symmetric (AES, ChaCha20): same key both ways, fast, but requires a pre-shared secret (Level 3/4's problem). Asymmetric (RSA, ECC) in an *encryption* context: encrypt with the public key, decrypt with the private key — anyone can lock, only the keyholder opens.

Signing is the one people get backwards most: **sign with the private key, verify with the public key** — the exact opposite direction from asymmetric encryption. Why the flip? Encryption's job is "only the intended recipient can read this" (lock with something public, unlock with something only they have). Signing's job is "only the claimed sender could have produced this" (stamp with something only you have, let everyone check with something public). Same keypair mechanics, opposite direction, because the guarantee purchased is opposite: confidentiality-toward-one-party versus authenticity-from-one-party. Hashing has zero keys because it isn't restricting anyone. Encryption restricts *reading*. Signing restricts *producing*. If you remember one thing: signing opens the read/verify side to everyone and restricts the write side — precisely backwards from what intuition says "a secret key" should do.

The workflow: name the property needed in guarantee-language, not primitive-language; ask whether you ever need the original value back under any circumstance — if yes, hashing is disqualified outright (this single question kills the "encrypt a password" bug before it's written); ask whether the checking party is the same party who created it (a MAC/HMAC often suffices) or a third party needing proof of origin from a stranger (asymmetric signing plus a way to trust the public key — a certificate); draw the key-direction arrows explicitly; never combine primitives ad hoc — reach for named, reviewed constructions.

Three real bug patterns worth internalizing exactly: (1) "encrypting" a password with AES-ECB instead of hashing it with argon2 — a single leaked key recovers every plaintext password instantly, plus ECB means identical passwords produce identical ciphertext, leaking who shares a password with whom; the fix has no key to leak at all, only a slow salted memory-hard fingerprint. (2) Hashing a payment request with plain SHA-256 to "protect" it — anyone, including the attacker, can recompute `sha256(newMessage)` and forge a new checksum; the fix is HMAC, which folds in a secret key, verified with `timingSafeEqual`/`compare_digest`, never `==` (a naive compare leaks timing information byte-by-byte). (3) "Verifying" a license by RSA-decrypting a signature with a private key shipped inside a desktop client — this ships the private key to every install directory, decompilable in minutes, letting anyone forge licenses; the fix is a real `Signature.verify` call using only the public key client-side, keeping the private key server-only.

**Prove it:** Produce an annotated code review of three vulnerable-vs-fixed snippets (password "encryption," unkeyed request "authentication," and backwards signature verification), naming the wrong primitive, the right one, the root cause, and the blast radius if shipped.

---

## Level 3 — Symmetric Crypto and Block Cipher Modes

**Capability:** Selects a safe block cipher mode and can explain why ECB is disqualified.

**Concepts in this level's cluster:** block cipher, mode of operation (ECB/CBC/CTR/GCM), IV, nonce, keystream, PKCS#7 padding, bit-flipping attack, padding oracle, GHASH/authentication tag, ECB penguin.

### Teaching

AES is a keyed shuffle scrambling exactly 16 bytes at a time — deterministic: same 16 bytes, same key, same output, every time. That's not a bug, it's the definition of a block cipher. Real data is never 16 bytes, so every practical use needs a *mode of operation* — a recipe for chaining many block-cipher calls across arbitrary-length data. The mode does at least as much security work as the cipher itself, and it's the part most tutorials gloss over.

**ECB** (Electronic Codebook) is the "no mode" mode: split into 16-byte blocks, encrypt each independently, concatenate. No chaining, no randomization — identical plaintext blocks always produce identical ciphertext blocks. In a bitmap, a solid-color background is repeated identical 16-byte blocks; ECB maps every one to the identical ciphertext block, so the pixel *pattern* (edges, boundaries, repetition) survives even though pixel *values* are scrambled. That's the famous "ECB penguin" — confidentiality of content, zero confidentiality of structure. It's not bitmap-specific: database rows with a shared prefix, padded fields, whitespace-heavy JSON all leak the same way. Treat ECB in a codebase as a bug report, not a design choice to review.

**CBC** (Cipher Block Chaining) XORs each plaintext block with the *previous ciphertext block* before encrypting: `C1=E(K,P1⊕IV)`, `C2=E(K,P2⊕C1)`... An IV seeds the first block so identical plaintext still yields different ciphertext across messages. Costs: sequential (can't parallelize encryption), error propagation (flipping a ciphertext bit garbles one block completely and precisely bit-flips the next block in a predictable position — the basis of CBC bit-flipping attacks), needs padding (PKCS#7 — opens padding-oracle attacks if a padding-validation failure is distinguishable from other failures), and **no built-in integrity** — CBC alone answers confidentiality only.

**CTR** (Counter) turns a block cipher into a stream cipher: encrypt a counter (`nonce||counter_i`), XOR that keystream against plaintext. Keystream for block N doesn't depend on prior blocks — full parallelism either direction, random-access seek, no padding. But still no integrity, and **catastrophic nonce reuse**: if you ever encrypt two messages with the same key and nonce, `C1⊕C2 = P1⊕P2` — the keystreams cancel and you've handed the attacker the XOR of both plaintexts, often fully recoverable with a known or guessed fragment ("crib") of either message. This is the classical two-time-pad break, requiring no cryptanalysis — just two ciphertexts and an XOR.

**GCM** (Galois/Counter Mode) is CTR-mode encryption plus GHASH, a Galois-field polynomial MAC computed over ciphertext and associated data, producing one authentication tag. On decrypt, the tag is recomputed and compared; mismatch means **no plaintext is ever released** — no partial output. That single property kills CBC- and CTR-style bit-flipping in one move. GCM inherits CTR's parallelism and padding-free streaming, plus authenticated *associated data* (AAD) — plaintext-visible metadata bound to the tag without being encrypted (full treatment in Level 6). GCM's sharpest edge: **nonce reuse under GCM doesn't just break confidentiality like CTR — it can leak the authentication subkey and let an attacker forge valid tags for arbitrary messages** (detailed math in Level 7). This is why the standard 96-bit GCM nonce is normally randomly generated per message with a birthday-bound cap around 2^32 messages per key before rotation.

Mapping back to Level 1: ECB, CBC, and CTR are confidentiality-only — none tell the receiver anything about tampering. GCM is the first mode here that bundles a second guarantee (integrity, and authenticity if the key is genuinely private) into one API call — that's the entire reason "just use GCM" is defensible rather than glib: it collapses two of Level 1's three guarantees into one call instead of leaving you to compose (and mis-order) them yourself.

Workflow: rule out ECB immediately if you see it in any form; default to AEAD (GCM, or ChaCha20-Poly1305 on hardware without AES acceleration) rather than starting from CBC/CTR and bolting on a MAC by hand; generate a fresh nonce/IV per encryption, never per key, via a CSPRNG; match mode to workload (bulk at-rest → AES-GCM; streaming/unknown length → CTR-family, still GCM for the tag; huge files needing random-access reads → chunked GCM with a per-chunk nonce and chunk index bound into AAD, since one GCM tag can't validate a mid-file byte range); never hand-roll the composition — call the language's single AEAD primitive, not cipher-mode-plus-hmac glued by hand; verify before trusting — a tag/MAC failure on decrypt must reject the entire message, with no partial plaintext and no distinguishable error.

Pitfalls: ECB as a silent library default (older Java `Cipher.getInstance("AES")` resolves to ECB on many providers — grep for bare `"AES"` strings); padding oracle attacks on CBC (distinguishable "bad padding" vs "bad data" errors let an attacker decrypt byte-by-byte — exactly how the 2010 ASP.NET padding oracle and 2014 POODLE worked); nonce/IV reuse as the single most common real-world break; thinking "encrypted" implies "tamper-proof" when using CBC/CTR without a MAC; rolling a custom AEAD via MAC-then-encrypt instead of encrypt-then-MAC (the "Lucky 13" family exploited exactly this); ECB-in-disguise at column granularity (encrypting DB fields with a fixed key and no per-row IV still leaks equality across rows); assuming AES-256 fixes a mode problem (key size does nothing for a broken mode); and encrypting a multi-gigabyte file as one GCM call (buffers the whole thing before releasing any verified byte — use chunking instead).

**Prove it:** Encrypt the same raw bitmap under ECB, CBC, and GCM; re-render each ciphertext as an image of the same dimensions; write two paragraphs explaining what's leaking under ECB (structure survives because identical plaintext blocks map to identical ciphertext blocks) and why CBC/GCM don't (chaining/keystream destroy block-to-block correlation), naming which you'd actually ship and why.

---

## Level 4 — Asymmetric Crypto and Key Exchange

**Capability:** Knows when asymmetric crypto is needed for key exchange versus when symmetric suffices.

**Concepts in this level's cluster:** public/private keypair, Diffie-Hellman/ECDH, discrete logarithm problem, ephemeral keys, forward secrecy, hybrid encryption, RSA vs ECDH, man-in-the-middle.

### Teaching

Symmetric crypto (Level 3) has one unsolved problem baked into its name: both sides need the *same* secret before they can talk securely. Fine if you can hand-deliver a USB stick; impossible for two strangers establishing a secure channel over the open internet in the time it takes a page to load. Asymmetric crypto solves a narrower problem than people think: it does **not** replace symmetric encryption for bulk data (too slow, bloats ciphertext) — it solves *rendezvous without a shared secret*.

Two genuinely distinct tools get lumped together as "asymmetric crypto": **public-key encryption (RSA)** — a real keypair, whatever's encrypted with the public key only the private key decrypts, one direction. And **key agreement (Diffie-Hellman/ECDH)** — not encryption at all. Two parties each generate a keypair, exchange public halves, and each combines their own private key with the other's public key to independently arrive at the *same* shared number — no ciphertext ever transmitted, the secret is computed, not sent.

The DH shape (skip the group theory, keep the asymmetry): Alice picks private `a`, computes public `A=g^a mod p`, sends it. Bob does the same with `b`/`B`. Alice computes `B^a mod p`; Bob computes `A^b mod p`; both land on `g^(ab) mod p` — same number, neither transmitted. An eavesdropper who captured `A` and `B` faces the **discrete logarithm problem** — recovering `a` from `g^a mod p` is believed computationally infeasible for well-chosen parameters. ECDH runs the identical protocol over elliptic-curve point arithmetic (X25519, P-256): equivalent security to RSA at a fraction of the key size (256-bit ECC ≈ 3072-bit RSA) — smaller keys, faster math, smaller handshakes, which is why virtually every modern protocol has standardized on it.

**Ephemeral matters because of forward secrecy.** Static DH/RSA reuses the same long-term keypair across sessions — compromise the private key years later and every recorded past session decrypts. Ephemeral DH/ECDH (DHE/ECDHE) generates a fresh keypair per session and discards it — compromising today's key reveals nothing about yesterday's sessions, because the actual session key was derived from a value that no longer exists anywhere. This is why TLS 1.3 made (EC)DHE mandatory and removed static RSA key exchange outright.

**Why hybrid, always:** RSA-2048 decryption is roughly 1,000x slower than AES; RSA ciphertext expands to the modulus size (256 bytes for RSA-2048), so you can't RSA-encrypt an arbitrary large payload without a chunking scheme of your own invention — exactly the roll-your-own trap Level 10 warns about. The universal pattern (TLS, Signal, age, SSH, WireGuard): asymmetric step produces raw shared key material → a KDF (HKDF) derives fixed-length symmetric keys from that raw, non-uniform material → the symmetric/AEAD step (Level 6) does the actual bulk encryption. RSA today mostly shows up for **signatures** (proving a certificate or JWT came from who it claims — Level 9), while key exchange in modern protocols is almost universally ECDH; seeing "RSA" in a TLS 1.3 cipher suite name usually means it's authenticating identity via the certificate, not doing the exchange.

The canonical hybrid handshake (TLS 1.3): client generates ephemeral ECDH keypair, sends public half in `ClientHello`; server does the same, sends its public half plus its certificate; client verifies the certificate chain (Level 9 — this is what proves the agreed-upon public key really belongs to the intended server, not a MITM); both sides independently compute the ECDH shared secret (never crosses the wire); both run it through HKDF with handshake transcript data to derive separate client→server and server→client keys; both discard the ephemeral private keys — this step buys forward secrecy; all subsequent traffic uses AES-GCM/ChaCha20-Poly1305 with the derived keys. Signal's Double Ratchet does the same shape repeatedly per-message, adding "future secrecy" (post-compromise security) at message granularity.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello + ephemeral ECDH public key
    S->>C: ServerHello + ephemeral ECDH public key + certificate
    Note over C,S: Each side independently computes the same ECDH shared secret (never sent on the wire)
    Note over C,S: HKDF derives client→server and server→client keys from shared secret + transcript
    Note over C,S: Ephemeral private keys discarded — this step buys forward secrecy
    C->>S: AEAD-encrypted traffic (AES-GCM / ChaCha20-Poly1305)
    S->>C: AEAD-encrypted traffic
```

**The shared secret is computed independently on both sides, a KDF always sits between raw ECDH output and any usable key, and the asymmetric machinery disappears once the AEAD phase starts.**

**Prove it:** Draw the sequence diagram — ephemeral ECDH exchange → HKDF derivation → discard-for-forward-secrecy → AEAD payload — making visually obvious that the shared secret is computed independently on both sides, a KDF sits between raw ECDH output and any usable key, and the asymmetric machinery disappears entirely once the AEAD phase starts.

Pitfalls: using raw ECDH output directly as an AES key (it's not uniformly random or correctly sized — must pass through HKDF first); RSA-encrypting bulk data directly because "asymmetric sounds more secure"; static (non-ephemeral) key exchange in anything long-lived (no forward secrecy); reusing an "ephemeral" keypair across sessions (silently turns ECDHE back into static DH); non-standard/weak curve or group parameters (Logjam attacked common weak 512-bit DH groups — always use vetted parameters); confusing key agreement with authentication (ECDH alone proves nothing about *who* — a MITM can run ECDH separately with both sides and relay; authentication is a separate, layered mechanism); encrypting to a public key without verifying it's really theirs; and nonce/IV mistakes on the downstream AEAD phase undoing everything the handshake bought (Level 7).

---

## Level 5 — MACs and HMAC

**Capability:** Explains HMAC's purpose and requires constant-time comparison on verification.

**Concepts in this level's cluster:** MAC, HMAC, PRF, length-extension attack, Merkle–Damgård construction, constant-time comparison, key separation, encrypt-then-MAC, replay attack, canonicalization, algorithm confusion.

### Teaching

A hash is a fingerprint anyone can compute — proving only "this digest matches this data," nothing about *who* produced the message. If an attacker intercepts a message, changes it, and recomputes the hash, the new hash is perfectly valid for the forgery. A **MAC** is a fingerprint only someone holding a secret key can produce, answering the stronger question: did someone who knows the shared secret vouch for this exact data. A verifier's check — does the received tag match `MAC_K(received message)` — proves both **integrity** (any bit flip changes the tag unpredictably) and **authenticity** (whoever produced a valid tag knew `K`). What a MAC does *not* give you: confidentiality, non-repudiation (either party holding the key could have produced it — Level 9's job), or freshness/replay protection (a valid old tag is still valid).

**Why HMAC wraps rather than concatenates.** The naive move, `H(K||M)`, looks fine and is broken for any Merkle–Damgård hash (MD5, SHA-1, SHA-256, SHA-512) via **length-extension attacks**: these hashes process input block-by-block, carrying internal state forward, and the final digest *is* that state after the last block. An attacker who knows `H(K||M)` and the length of `K` can resume the computation from that leaked state — without knowing `K` — and compute `H(K||M||pad||M')` for an attacker-chosen suffix. That's a forged, valid MAC for a message the attacker constructed, with the key never touched. HMAC's actual construction is a **nested hash**: `HMAC(K,M) = H((K'⊕opad) || H((K'⊕ipad) || M))`. The inner hash's output is immediately re-hashed under a second, independent keying — there's no exposed Merkle–Damgård state to resume from, so length-extension is structurally defeated, not just made harder. HMAC also carries a formal security proof (Bellare-Canetti-Krawczyk 1996) that it's a secure PRF as long as the underlying compression function has much weaker properties than full collision-resistance — which is why HMAC-MD5/HMAC-SHA1 are still structurally sound as MACs even though MD5/SHA-1 are broken as collision-resistant hashes (still don't pick them for new designs — standards hygiene, not an active break).

**Why comparison must be constant-time.** Verification computes `expected = HMAC(K, received)` and checks `expected == received_tag`. A naive byte-by-byte compare short-circuits at the first mismatch, so a tag correct in its first 3 bytes takes measurably longer to reject than one wrong at byte 0. An attacker measuring response timing (even over a network, with enough statistical samples — a real, exploited class of attack) recovers the tag one byte at a time: try 256 values for byte 0, keep the slowest, move on. What would require guessing a 256-bit tag all at once degrades to roughly 8,000 timed requests total. The fix: a comparison that always compares every byte and never branches on a mismatch — `crypto.timingSafeEqual` (Node), `hmac.compare_digest` (Python), `subtle.ConstantTimeCompare` (Go), `hash_equals` (PHP). Never write your own compare loop for secret material, and never let `==`/`.equals()` touch a MAC tag, password hash, session token, or API key. Nate Lawson's 2009 analysis of Keyczar and the Flickr API both found exactly this bug in production.

Workflow for using HMAC correctly: generate/derive a dedicated MAC key via CSPRNG or HKDF, at least 128 bits, never reused as the encryption key too (**key separation**); default to HMAC-SHA256 — if you're already inside an AEAD cipher, its built-in tag *is* a MAC, don't bolt on a redundant HMAC; decide exactly what bytes get MAC'd, including disambiguating context (version, recipient, timestamp) — omitting context enables cut-and-paste replay across contexts; verify on the *raw bytes received*, not a re-serialized/re-parsed copy (re-serializing before verifying is a subtle, common bug — JSON key ordering differences change the bytes); compare with a constant-time function and reject *before* any parsing or business logic (validate-then-parse, not parse-then-validate); check freshness separately — a matching MAC only proves authentic-and-unmodified, never new — enforce a timestamp window or nonce/sequence check (Level 7); version and rotate the key with a key ID so verifiers know which key generated a given tag.

Pitfalls: non-constant-time comparison (the #1 real-world HMAC bug); a MAC key derived from or equal to user-controlled data (attacker can then mint their own valid tags); rolling `H(K||M)` or `H(M||K)` by hand instead of HMAC; no key separation between encryption and MAC keys; MAC-then-encrypt instead of encrypt-then-MAC when hand-assembling (the historically padding-oracle-prone order); missing freshness/replay protection; truncating the tag too aggressively (follow NIST SP 800-107, don't guess); confusing MAC with signature (a MAC's verifier and signer share the same key — no non-repudiation; need a third party to verify authorship without a pre-shared secret → signatures, Level 9); skipping verification on any error path (fail-open disguised as graceful degradation); and **algorithm confusion** — the classic JWT `alg` attack, where a token signed with RS256 gets modified to claim `alg: HS256`, and a naively-implemented verifier computes `HMAC(server's_public_key, token)` — since the RSA public key is by definition public, the attacker knows it and forges a valid HMAC tag. HMAC itself is uncompromised here; the bug is letting attacker-controlled input pick the verification algorithm — the verifier must pin the expected algorithm and key type from server-side config.

**Prove it:** Run the MAC/HMAC reviewer checklist — constant-time compare, safe length check, key not user-derived, key separation, verification on raw bytes, disambiguating context present, freshness enforced separately, fail-closed on every error path, standard library implementation, SHA-256+ — against any diff that computes or verifies a tag.

---

## Level 6 — Authenticated Encryption (AEAD)

**Capability:** Uses AEAD by default and understands exactly what problem it removes.

**Concepts in this level's cluster:** AEAD, AAD, authentication tag, encrypt-then-MAC vs MAC-then-encrypt, cryptographic doom principle, forgery, ciphertext malleability, key-commitment, chunking/STREAM construction.

### Teaching

Encryption keeps a secret; a MAC proves a message wasn't tampered with. The old standard advice was "do both" — correct advice, and advice a shocking number of engineers implemented wrong, because "do both" really means "in the right order, with independent keys, checking the MAC before touching decrypted bytes, in constant time, on every code path, with no shortcut." AEAD is the industry's answer: stop asking developers to compose two primitives correctly, ship one primitive that does both atomically. Call `encrypt()`, get ciphertext-plus-tag; call `decrypt()`, get plaintext or nothing — the API makes it structurally hard to obtain unauthenticated plaintext at all.

Only one composition order is safe. **Encrypt-and-MAC** (MAC over plaintext, alongside encryption) — unsafe, can leak plaintext information via the MAC and invites mix-and-match forgeries. **MAC-then-encrypt** (`Encrypt(plaintext‖MAC(plaintext))`) — unsafe, this is the SSL/TLS CBC padding-oracle family (Vaudenay, Lucky 13, POODLE): the decryptor must decrypt *before* checking the MAC, so malformed ciphertext gets processed before authenticity is known, and any timing/error difference during that processing becomes an oracle. **Encrypt-then-MAC** (`Tag = MAC(Encrypt(plaintext))`) — safe: the MAC is checked before any decryption touches untrusted input; a bad tag means the ciphertext is discarded, full stop. This ordering rule is Moxie Marlinspike's **cryptographic doom principle**: if you must perform any cryptographic operation before verifying the MAC, you have almost certainly introduced a vulnerability. AEAD removes essentially every remaining decision point (independent keys, what gets MAC'd, ordering, constant-time comparison) by having the library author make them once, correctly, and audited.

```mermaid
flowchart TD
    A[Plaintext] --> B{Composition order}
    B -->|Encrypt-and-MAC| C["MAC over plaintext,\nalongside encryption"]
    C --> D["UNSAFE — can leak plaintext info via the MAC,\ninvites mix-and-match forgeries"]
    B -->|MAC-then-encrypt| E["MAC over plaintext,\nthen encrypt plaintext+MAC"]
    E --> F["UNSAFE — decryptor must decrypt before checking the MAC,\npadding-oracle family (Vaudenay, Lucky 13, POODLE)"]
    B -->|Encrypt-then-MAC| G["Encrypt plaintext,\nthen MAC the ciphertext"]
    G --> H["SAFE — MAC checked before any decryption\ntouches untrusted input"]
```

**Only encrypt-then-MAC is safe — it's the cryptographic doom principle: verify the MAC before any other operation touches the ciphertext.**

Mechanically, AES-GCM is AES-CTR (confidentiality) combined with GHASH, a polynomial MAC over the ciphertext and AAD (integrity/authenticity), one key and nonce driving both. ChaCha20-Poly1305 combines the ChaCha20 stream cipher with the Poly1305 MAC in a similar internal Encrypt-then-MAC structure (RFC 8439).

**AAD** is authenticated but not encrypted — it travels in the clear, but the tag is computed as if it were part of the message; change one AAD byte and the tag no longer validates even though the AAD was never hidden. This is the mechanism for saying "this ciphertext is only valid *for this context*": a user/account ID (so ciphertext stolen from row A can't decrypt in row B's context), a record type (so a `credit_card` field's ciphertext can't be replayed into an `ssn` field), a protocol version, a timestamp bucket. AAD is not a substitute for application-layer authorization — it's a cryptographic guardrail that makes cross-context replay unexploitable even if the app-layer check has a hole.

A subtlety worth knowing at a senior level: **AEAD isn't key-committing** by default. Standard AES-GCM/ChaCha20-Poly1305 guarantee a ciphertext can't be forged for a *given* key, but don't guarantee it decrypts successfully under only *one* key — an attacker controlling both ciphertext and multiple candidate keys can sometimes craft a ciphertext that verifies under more than one ("invisible salamanders," demonstrated against Facebook Message Franking and password-encrypted archive formats). This matters specifically when the decryption key is partially attacker-influenced (password-derived, content-addressed). For the overwhelming majority of use cases (encrypting a field, a session, a file) it doesn't apply — named here so the boundary is precise.

For payloads too large for one AEAD call (a single call buffers the whole plaintext and can't release any byte until the whole tag verifies), the standard pattern is **chunking**: fixed-size chunks, each its own AEAD message with a nonce guaranteed unique per chunk (typically a counter) and AAD including the chunk index plus a final-chunk flag — this stops silent reordering or truncation, since swapping chunks changes what each chunk's AAD claims. Prefer a vetted construction (libsodium's `crypto_secretstream_*`, the "STREAM" construction) over rolling your own chunking, which is a common place to reintroduce nonce-reuse or reordering bugs.

Workflow: pick the algorithm for your environment (AES-256-GCM on hardware with AES-NI — virtually all cloud instances; ChaCha20-Poly1305 on mobile/embedded without AES acceleration; XChaCha20-Poly1305 for high-volume random-nonce systems, since its 192-bit nonce space makes collisions practically impossible); derive/generate a 32-byte key via a KDF, never by hashing a password directly, store it in a KMS not source; generate a fresh nonce per encryption call via CSPRNG or strict counter, never reused under the same key; decide what belongs in AAD (owner ID, field name, schema version); encrypt, passing key/nonce/plaintext/AAD; transmit nonce+AAD+ciphertext+tag together (none but the plaintext needs to be secret); decrypt with the same four inputs — any mismatch must throw, never hand back partial plaintext; fail closed everywhere downstream, never log pre-verification output.

Pitfalls table: tag not checked (calling low-level primitives directly and falling through on decrypt failure — silently treats tampered ciphertext as valid); tag truncation (a 32-bit tag is forgeable in ~2^32 attempts against an unrate-limited service); wrong or missing AAD (ciphertext copied between rows/users decrypts cleanly because nothing rejects the swap); nonce reuse under GCM specifically (can leak the authentication subkey, forging *arbitrary future* ciphertexts under that key — Joux's "forbidden attack," full math in Level 7); treating AAD as secret (it's sent/stored in the clear by design); rolling encrypt-then-MAC by hand "because AEAD wasn't available" (every mainstream language has one — this is a stop-and-swap signal, Level 10); and key/nonce reuse across an algorithm swap (rotating AES-GCM ↔ ChaCha20-Poly1305 while keeping the same key material is not automatically safe — treat a cipher change as a rotation event). Two incident classes worth naming concretely: padding oracles (Vaudenay 2002, POODLE 2014, Lucky 13 2013 — all exploit MAC-then-encrypt ordering) and nonce-reuse forgery (2016 "Nonce-Disrespecting Adversaries" research found thousands of live TLS/IPsec endpoints reusing GCM nonces due to broken randomness or restart-reset counters).

**Prove it:** A self-contained script (Node's built-in `crypto`, or Python's `cryptography`) that AES-256-GCM-encrypts a message bound to a user ID via AAD, then deliberately flips one ciphertext bit and shows decryption reject it, then tries the wrong AAD and shows that reject too — with both failure cases throwing the same generic error (no differential signal for an attacker to exploit).

---

## Level 7 — Nonces, IVs, and the Perils of Reuse

**Capability:** States and respects nonce/IV uniqueness (or unpredictability) requirements for the mode in use.

**Concepts in this level's cluster:** nonce vs IV contracts, two-time pad, crib-dragging, GHASH/hash subkey, forbidden attack, birthday bound, misuse-resistant AEAD, extended nonce, predictable-IV (BEAST-class) attacks.

### Teaching

A nonce is not a secret — it's a promise: "this value will never be used again with this key." Everything downstream (CTR/GCM confidentiality, GCM authenticity) is built on that promise being kept. Break it once in a system that assumed it, and the cryptography doesn't degrade gracefully — it fails outright, often handing the attacker exactly the thing the scheme was protecting. The mental model is a one-time pad: unbreakable *iff* used exactly once. Reuse it and you've leaked the XOR relationship between two plaintexts — WEP's 24-bit RC4 IV, Soviet VENONA pad reuse, and Sony's PS3 signing-key extraction (a fixed ECDSA nonce reused across signatures) are the same bug wearing different clothes.

**CTR-family reuse, worked precisely:** `C1_i = P1_i ⊕ E(K,N||i)`, `C2_i = P2_i ⊕ E(K,N||i)`. The keystream term is identical in both because it depends only on `(K,N,i)`. XOR the ciphertexts: `C1_i⊕C2_i = P1_i⊕P2_i` — the attacker recovers the XOR of the two plaintexts at every block, with zero knowledge of `K`. Any known or guessable fragment of one plaintext (a crib — a header, a predictable field) immediately peels off the corresponding fragment of the other via crib-dragging. Natural-language and structured (JSON/HTTP/protobuf) plaintext fall to this quickly.

**GCM nonce reuse is worse — confidentiality plus forgery.** GCM's tag is `Tag = GHASH_H(A,C) ⊕ E(K,N||0)`, where `H = E(K,0^128)` is a hash subkey computed once per key. Reusing the nonce reuses the mask `E(K,N||0)` for both tags, so for two messages under the same `(K,N)`: `Tag1 ⊕ Tag2 = GHASH_H(A1,C1) ⊕ GHASH_H(A2,C2)` — a **single low-degree polynomial in one unknown, H**, built entirely from values the attacker already has. Solving it (efficient for a low-degree polynomial over GF(2¹²⁸)) recovers `H`; a second reused-nonce pair collapses the candidate set to a unique `H`. With `H` and the mask solved for, the attacker can compute a valid tag for **any ciphertext and AAD they choose**, without ever learning `K` — a full authenticity break, not just confidentiality. This is Antoine Joux's 2006 **forbidden attack**, and it's why GCM nonce reuse is treated as more severe than "just" a confidentiality bug.

**CBC's IV carries a different contract: unpredictability, not just uniqueness.** CBC's IV only touches the first block — no keystream to reuse — so CBC IV reuse doesn't hand a clean XOR relation the way CTR/GCM does, though it does leak whether two messages share a first-block prefix. The sharper CBC failure is *predictability*: if an attacker can predict the *next* IV before use (TLS 1.0/1.1 used the previous ciphertext block, fully wire-visible), they can test a guessed plaintext block by constructing a chosen block whose XOR with the predicted IV matches the guess and observing the resulting ciphertext — the mechanism behind BEAST (2011). The fix, mandated in TLS 1.1+: a fresh, unpredictable, explicit CSPRNG-drawn IV per record.

Workflow: identify the mode's contract (CTR/GCM: strict per-key uniqueness, forever; CBC: unpredictability, ideally also uniqueness; CCM: same as GCM with a smaller, more collision-sensitive nonce space); identify how many independent writers encrypt under one key (a single-instance service with durable state can maintain a monotonic counter safely; a fleet of stateless functions or client-side devices can't coordinate one without a shared, consistently-persisted sequence source); pick the matching strategy — deterministic persisted counter for a single coordinated writer; random 96-bit CSPRNG nonce for moderate multi-writer volume; extended-nonce AEAD (XChaCha20-Poly1305, 192-bit) for high volume or uncertain bounds; misuse-resistant AEAD (AES-GCM-SIV, RFC 8452) when uniqueness can't be guaranteed at all — accidental reuse there only leaks "these two messages were identical," not keystream or forgery capability; fresh CSPRNG IV per message for legacy CBC. Verify the message-volume ceiling against nonce size (NIST SP 800-38D caps ~2^32 encryptions per key for a 96-bit random nonce); decide what happens on key rotation (rotating resets the nonce space cleanly, since the contract is scoped to the (key,nonce) pair, not the nonce alone — this is a legitimate way to buy back headroom).

Pitfalls: restarting a service resets an in-memory counter to zero, guaranteeing collision with whatever was encrypted right before restart (fix: persist the counter durably *before* use); weak or duplicated RNG seeds from cloned VMs/forked processes producing identical "random" nonces (the 2008 Debian OpenSSL PRNG bug, 2013 Android `SecureRandom` Bitcoin-wallet incidents); assuming random nonces are safe regardless of volume (there's a ceiling); confusing "must be unique" with "must be secret" (nonces are ordinarily sent in the clear — that's fine); confusing scope (nonce uniqueness is per-*key*, not global — reuse across different keys is harmless); deriving CBC's IV from prior ciphertext or wire-visible state (BEAST); conflating a nonce with a KDF salt (a repeated salt doesn't catastrophically break a KDF the way a repeated GCM nonce breaks GCM — different requirement, don't blur them); and reaching for AES-GCM in a topology that structurally can't guarantee uniqueness instead of a misuse-resistant mode (if the honest answer to "can we guarantee this nonce is never reused" is "we hope so," that's a design smell — default to AES-GCM-SIV/AES-SIV in genuinely uncoordinated multi-writer topologies).

**Prove it:** Given two AES-GCM ciphertexts confirmed encrypted under the same key and nonce, derive exactly what an attacker recovers: (1) establish the shared keystream and state the XOR-of-plaintexts relationship recovered without the key; (2) apply a crib if available and document what it recovers; (3) derive the tag equation and state it's a polynomial in the single unknown H with attacker-computable coefficients; (4) state the forgery consequence precisely — H and the mask recoverable, arbitrary forgery under that nonce, K itself never exposed; (5) write the incident-response conclusion — what leaked, what didn't, the remediation (rotate the key, don't just fix the nonce generator).

---

## Level 8 — KDFs and Password Hashing

**Capability:** Uses a memory-hard KDF (argon2/bcrypt/scrypt) for password storage, never a fast general-purpose hash.

**Concepts in this level's cluster:** KDF, salt, rainbow table, work/cost factor, memory-hardness, pepper, rehashing on login, argon2/bcrypt/scrypt comparison.

### Teaching

Every other level in this guide has chased speed. Password hashing is the one place that instinct is exactly backwards: if you can check a password in one microsecond, so can an attacker who stole your database — except they're checking billions, with no rate limiter and no permission needed. The password itself is usually weak, so the only thing standing between an attacker and every account is how *expensive* you made each guess. For integrity hashing, speed is a feature; for password hashing, speed is the vulnerability itself — the job is to be as slow, memory-hungry, and parallelism-resistant as users will tolerate, and not one bit faster.

A general-purpose hash (SHA-256, BLAKE2) is engineered to be fast for integrity-checking over large volumes. If password storage is `SHA256(password)`, an attacker who exfiltrates the table takes the hash offline and runs it against wordlists and keyspace on hardware they fully control, no rate limit, no logging — commodity GPU rigs run tens of billions of SHA-256 guesses per second.

A password KDF buys three things a general hash doesn't: **deliberate slowness** (many internal rounds — a 100,000x to 1,000,000x slowdown per guess vs SHA-256, tunable upward); **salting** (a random, unique-per-user value mixed in before hashing, stored alongside); and **memory-hardness** in modern algorithms (each guess must hold a large, hard-to-shrink RAM block, specifically blunting GPU/ASIC parallelism).

**Salt and rainbow tables, precisely.** A rainbow table is a precomputed `hash(candidate) → candidate` lookup built once, amortizing across every victim in every breach forever — without a salt, one table cracks Yahoo, LinkedIn, and your app alike. A salt breaks that amortization: `hash(salt||password)` under different random salts produces completely different digests even for the identical password, so the attacker's precomputed table is worthless — they must brute-force each hash individually. Two things salting does *not* do: it doesn't slow down an individual guess against a *known* salt (that's the work factor's job), and it doesn't help against a targeted brute force of a specific weak password.

**Memory-hardness matters more than raw iteration count.** CPU-bound work factors (bcrypt, PBKDF2) are exactly what GPUs are built to crush — thousands of small cores each grinding through a CPU-bound loop in parallel. Memory-hard functions require each guess to allocate and repeatedly access a large RAM block (e.g., 64 MB); GPUs have very little fast memory per core, so forcing tens of megabytes per guess collapses parallelism from thousands of simultaneous guesses down to dozens, since RAM — not compute — becomes the bottleneck. A worked illustration: a 24 GB GPU can hold at most ~375 concurrent 64 MB guesses, versus millions of concurrent SHA-256 lanes on the same hardware.

The stored hash is one self-describing string encoding algorithm, all tuning parameters, salt, and digest (`$argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>` — bcrypt's older format follows the same idea) — one opaque string, one DB column, nothing else to manage.

Workflow: on registration/password change, generate via the library's built-in fresh random salt (never write your own), feed `(password, salt, params)` into the KDF, store the one opaque string, never log the raw password; on login, parse the stored string, recompute with the exact stored parameters, and compare via the library's constant-time `verify()`; tune the work factor to your own hardware, targeting roughly 250-500ms per hash, and re-benchmark on new hardware (a factor tuned for 2015 silicon is far too cheap in 2026); rehash-on-login when stored parameters are stale — you can't re-hash the whole table at once without plaintexts, so check parameters on every successful login and re-hash with current settings if below target, migrating gradually with zero downtime; add a **pepper** (a secret, stored outside the DB, in an HSM/KMS/app config) only with a real threat model for it — it protects against "DB stolen but not app secrets," a narrower layer on top of salting, never a substitute.

Default choice: **argon2id** for new systems — combines argon2i's side-channel resistance with argon2d's GPU resistance, independently tunable memory/time/parallelism, current OWASP/NIST recommendation. Fall back to **bcrypt** only when argon2 isn't available on the platform or compliance mandates it — still vastly better than a general hash, just weaker against GPU-parallel attackers. Use **scrypt** only if already standardized on it — rarely a reason to choose it fresh over argon2id today.

Three real breaches make the abstract concrete: **LinkedIn 2012** — unsalted SHA-1, ~6.5M hashes, cracked within days via existing rainbow tables (the textbook case for why salting is non-negotiable regardless of hash choice). **Adobe 2013** — encrypted (not hashed) passwords with 3DES-ECB and one shared key; ECB's pattern-leakage let analysts visually cluster identical passwords and crack them via accompanying hints (the Level 2 hashing-vs-encryption distinction, ignored at scale). **Ashley Madison 2015** — bcrypt done right in the primary path, undone by a legacy fallback storing a weakly-hashed (unsalted MD5-based) token from the same password for backward compatibility, cracked first and exposing millions of passwords anyway — audit *every* code path that touches the password, not just the one you remember writing.

Other pitfalls: `SHA256`/`MD5(password)` with no salt/iteration (same-day fix, not a backlog item); rolling your own salt scheme (a single static "secret" salt shared across all users is one rainbow table away from useless — salts must be per-user and random); silently truncating bcrypt's 72-byte input (extremely long passphrases collide down to the same hash); choosing PBKDF2/bcrypt over argon2 without a compliance reason (both are CPU-hard only, conceding ground to GPU/ASIC cracking); a work factor tuned once and never revisited; comparing hashes with `==` instead of the library's constant-time compare; treating a pepper stored in the same DB as the hashes as protection (zero value if that DB is what's stolen); no rate limiting at the API layer (KDFs slow individual guesses but an unthrottled login endpoint still permits large online guessing campaigns — a complementary control, not an alternative); and blocking the event loop with synchronous hashing under load in single-threaded runtimes.

**Prove it:** Benchmark attacker throughput for `SHA-256(password)` versus `bcrypt(password, 12)` on identical hardware, extrapolate to exhaustive search of an 8-character keyspace, and write the one-paragraph conclusion — the order-of-magnitude slowdown, and why it's an even larger real-world gap once GPUs (not just your benchmark CPU) enter the picture.

---

## Level 9 — Digital Signatures and PKI Basics

**Capability:** Can trace and validate a certificate/trust chain, not just check "signature valid."

**Concepts in this level's cluster:** sign/verify direction, non-repudiation, RSA vs ECDSA vs Ed25519, certificate (X.509), certificate authority, intermediate CA, root CA/trust anchor, trust store, chain of trust/path validation, CRL/OCSP/OCSP stapling, SAN, basicConstraints, Key Usage/EKU.

### Teaching

A notarized document is trustworthy not because the ink is hard to forge, but because you trust the notary, and the notary because a licensing board vouches for them, and the board because the state charters it — trust bottoms out in an institution accepted without further proof. Digital signatures work the same way, with an upgrade: the "seal" is mathematically bound to the exact bytes — change one bit and the signature no longer verifies, no exceptions. That's the integrity half. The authenticity half is separate: the signature proves *someone holding a specific private key* produced it. Whether that someone is who they claim is a completely different question — PKI's job.

This is the split that trips people up: **cryptographic validity** (did the math check out?) and **trust validity** (should I believe the identity claim?) are independent axes. A signature can be mathematically perfect and still worthless — self-signed, expired, wrong purpose, or signed by a key stolen last week.

Both RSA and ECDSA follow the same shape: hash the message (never sign raw bytes — for size/speed, since signing operates on fixed-size numbers, and for security against existential forgery, since textbook RSA's `sign(m1)*sign(m2)=sign(m1*m2)` malleability is destroyed by hashing first with proper padding). Sign the hash with the private key; verify by recomputing the hash and checking the signature against it with the public key. The private key is the only thing that can produce a valid signature; the public key is the only thing needed to check one — the mirror image of asymmetric *encryption* (Level 4), where anyone encrypts with the public key and only the private key holder decrypts. Contrast with HMAC (Level 5): HMAC also proves integrity+authenticity, but the same key produces and checks the tag, so anyone who can verify can also forge. Signatures use different keys for the two operations, giving **non-repudiation** — the signer can't credibly claim someone else produced it, since only they hold the private key.

RSA vs ECDSA: RSA's security rests on factoring difficulty; signatures are deterministic once padding is fixed (PKCS#1 v1.5 or the safer PSS), large (2048-bit key → 256-byte signature). ECDSA works over elliptic curve points and **requires a fresh random nonce for every signature** — reuse that nonce across two signatures, or leak even a few bits, and the private key is recoverable through simple algebra (exactly the Level 7 nonce-reuse failure generalized to signing math; this leaked Sony's PS3 signing key in 2010 via a fixed nonce). Ed25519 removes the nonce-reuse footgun entirely by deriving the nonce deterministically from message and private key.

**What a certificate actually is:** a signed statement — "I, the issuer, assert that public key PK belongs to subject, signed with the issuer's private key" — plus metadata (validity window, allowed uses, whether it can issue further certs). The recursive trick: the issuer's identity is itself proven by another certificate, signed by *its* issuer, up to a certificate that is **self-signed** and trusted by fiat — the **trust anchor** (root CA), pre-installed in an OS/browser trust store through an out-of-band audited process. Trust in a root is a *policy decision*, not a cryptographic proof.

A typical TLS connection presents leaf (signed by the intermediate's private key) → intermediate CA (signed by the root's private key) → root CA (self-signed, held only as a trust-store entry). Walking the chain leaf→root asks, at every hop, both a **cryptographic check** (does the parent's public key correctly verify the child's signature?) and **policy checks** (validity window, is the parent actually authorized to issue certs — `basicConstraints: CA:TRUE` — does the parent's key usage permit cert signing, revocation status). The walk succeeds only when it reaches something already present, byte-for-byte, in the local trust store — a self-signed cert *not* in the trust store is just an unverified claim, not an anchor.

```mermaid
graph TD
    Root["Root CA<br/>self-signed — the trust anchor"] -->|signs| Intermediate["Intermediate CA cert"]
    Intermediate -->|signs| Leaf["Leaf certificate<br/>(server's public key)"]
    Root -.->|"byte-identical copy already present"| Store["Local trust store"]
```

**Trust bottoms out where the chain reaches a byte-identical copy already sitting in the local trust store — that's a policy decision, not a cryptographic proof.**

**Revocation is the weakest link in practice.** CRLs don't scale (can run to megabytes, fetched lazily or not at all). Live OCSP leaks browsing history and adds latency, so many clients **soft-fail** — treat an unreachable OCSP responder as "good" rather than blocking, which an on-path attacker who blocks OCSP traffic can exploit to disable revocation checking entirely. **OCSP stapling** fixes both: the server periodically fetches a signed, timestamped "still good" response and attaches it to the handshake — no live third-party call needed; **must-staple** hard-fails if no staple is present. The industry's longer-term answer is short-lived certificates (90-day or shorter) — if a cert expires in days, revocation infrastructure matters far less because compromise windows close naturally. None of this shows up as "signature failed" when skipped — the chain still verifies, the padlock still shows green.

**Prove it:** Pull a real HTTPS site's chain via `openssl s_client -showcerts`, extract Subject/Issuer/validity/basicConstraints/Key Usage/SAN for each certificate, and draw an annotated three-tier diagram (leaf → intermediate → root) labeling exactly which check each arrow represents — signature verification, validity window, CA authorization, revocation status, hostname/SAN match, EKU purpose match, and the terminal "byte-identical copy in trust store" check on the root, which is *why* it's trusted rather than a signature proof.

Pitfalls to run through before saying "the cert is fine": expired or not-yet-valid certs (math was valid when issued — expiry is a policy field checked separately); a self-signed leaf presented as CA-trusted (internally consistent signature, proves nothing about identity); wrong purpose/EKU mismatch (an email or code-signing cert used to authenticate a TLS server — signature valid, cert simply never authorized for that use); revoked certs where the client soft-failed or skipped the check; a missing intermediate causing inconsistent client behavior; hostname/SAN mismatch (a classic MITM enabler if checked against the deprecated CN instead of SAN); weak signature algorithms (the 2012 Flame malware forged a valid-looking Microsoft code-signing cert via an MD5 collision — the chain "verified"); a compromised private key whose cert isn't yet revoked (authenticity ≠ current trustworthiness); basicConstraints/pathlen abuse letting a non-CA intermediate mint further certs if a client skips that check; algorithm-confusion attacks structurally identical to Level 5's JWT `alg` bug; and stale certificate pinning breaking connectivity app-wide on a legitimate rotation. The one-sentence version: signature validity answers "was this exact bytes untouched and produced by this exact key" and nothing else — every other question (still trusted? authorized for this purpose? right name? still current?) is a separate check a lazy verifier can skip while still printing "valid."

---

## Level 10 — Choosing What to Use, Not Rolling Your Own

**Capability:** Defaults to vetted libraries over hand-rolled implementations, and designs key management appropriate to the threat model — the capstone that folds in envelope encryption/key rotation and the full misuse anti-pattern catalog.

**Concepts in this level's cluster:** the guarantee→shape→primitive diagnostic procedure, vetted-library criteria, envelope encryption, DEK/KEK, KMS, key rotation, blast radius, and the misuse anti-pattern catalog (hardcoded keys, ECB-by-default, reused nonces, custom cipher constructions, padding-oracle-prone errors, general hash as password KDF, skipped verification).

### Teaching

Nobody in a hospital synthesizes their own antibiotics — pharmacology is too easy to get subtly wrong, and the failure mode is a dead patient. Instead there's a formulary: a short list of drugs studied by thousands of people over decades, dispensed against known contraindications. The doctor's skill is diagnosis and selection, not chemistry. Applied cryptography engineering works the same way. By this level you know what confidentiality, integrity, authenticity, AEAD, KDFs, and signatures are (Levels 1-9). The skill this level teaches is the one that actually shows up in review and postmortems: given a real feature, can you diagnose which guarantees it needs, and can you resist writing any cryptographic logic yourself? Nearly every famous crypto breach of the last 25 years — WEP, Adobe's password vault, POODLE, Juniper's backdoored RNG, Uber's leaked keys — was not a failure of math; it was a team that invented something instead of using the formulary, or used the formulary wrong.

Every cryptographic decision reduces to three questions in order: **(1)** what guarantee(s) does this data actually need (Level 1); **(2)** what's the trust/key-distribution shape — do both parties already share a secret, or not (Level 4); **(3)** given (1) and (2), which primitive family solves this, and which single high-level vetted library call implements it with safe defaults? "Vetted" has a specific meaning: public cryptographic review or paid audit, safe defaults rather than exposed footguns, active maintenance with a CVE track record, and wide enough deployment that mistakes get found by the community, not your customers — libsodium, Google Tink, BoringSSL, and platform/cloud KMS SDKs clear that bar; code you wrote last sprint has exactly one reviewer, and crypto bugs are famous for looking correct to their author.

The decision table to internalize: confidentiality+integrity of data at rest/in transit with a shared secret → AEAD (AES-256-GCM/ChaCha20-Poly1305). Integrity/authenticity of a message where both sides share a secret → HMAC-SHA256. Authenticity+non-repudiation with no shared secret → digital signature (Ed25519/ECDSA P-256). Key exchange with no prior secret → X25519/ECDH or sealed-box public-key encryption. Deriving a strong key from a password → argon2id. Deriving a key from an already-high-entropy secret → HKDF. Verifying a third party's identity → the TLS library's built-in chain verifier, never hand-written chain walking.

**Key management is a design discipline, not an afterthought — the concept this level folds in explicitly.** The standard pattern is **envelope encryption**: a per-object Data Encryption Key (DEK) encrypts the actual payload; a Key Encryption Key (KEK) held in a KMS/HSM encrypts the DEK. This bounds blast radius — compromising one DEK exposes one object, not the whole corpus — and simplifies rotation, since rotating the KEK only requires re-wrapping small DEKs, never re-encrypting every object. A full design procedure: name the guarantees; locate the data (at rest, in transit, in use — each has a different default toolset); determine the key-distribution shape; map guarantee+shape to a primitive via the table above; pick the highest-level API available (a library's "just encrypt this" call over hand-assembled cipher+mode+MAC); design key management (envelope encryption, KMS-backed) *before* writing code; define the nonce/IV strategy explicitly in writing (Level 7); state what "verified" means end to end if signatures/certs are involved — trust anchor, chain depth, expiry, revocation, or an explicit decision to skip it and why; and state the threat-model boundary explicitly — what this design does *not* protect against (e.g., "does not protect against a compromised app server with live KMS decrypt grants"). Nearly every postmortem includes a line like "we assumed encryption at rest protected against X, but X was never in scope" — say it up front instead.

**The misuse anti-pattern catalog — the recurring, real-postmortem list:** **Hardcoded or committed keys** — pasted into source/config "just for now"; bots scan public GitHub for key patterns continuously, and leaked credentials are typically found and used within minutes. Fix: keys live in a secrets manager/KMS from day one, with secret-scanning pre-commit/pre-push hooks. **ECB used because it's the library default** — Adobe's 2013 breach encrypted ~150M passwords with ECB-mode 3DES instead of hashing at all; ECB's pattern preservation let researchers cluster identical passwords from ciphertext alone. Fix: use AEAD, which removes "pick a mode" as a decision. **Deterministic or reused nonces/IVs** — WEP's 24-bit RC4 IV repeated within hours on a busy network, recoverable with tools like aircrack-ng in minutes; the standard cautionary tale for "don't invent your own protocol, and don't get nonce-uniqueness wrong." **Custom cipher constructions and homebrew protocols** — DVD's CSS used a proprietary, never-reviewed cipher with a 40-bit effective keyspace, broken within days once anyone reverse-engineered it ("nobody outside our team has seen this" is not the same as secure); Juniper's ScreenOS shipped `Dual_EC_DRBG`, a suspected-backdoored RNG, plus unauthorized constant modifications letting an unknown party silently decrypt VPN traffic for years — not even "we wrote our own cipher," just "we trusted an unvetted randomness source." **Padding-oracle-prone error messages** — distinguishable errors or timing between "tag mismatch" and "padding malformed" let an attacker decrypt byte-by-byte without the key (exactly how POODLE and the ASP.NET MS10-070 vulnerability worked); the fix is structural — AEAD authenticates before ever unpadding, so bad ciphertext fails one check instead of exposing multiple distinguishable paths; where manual handling is unavoidable, return one generic error regardless of internal reason. **Treating a general-purpose hash as a password KDF** — [truncated]

**Prove it:** Write a short design doc for a real feature — "encrypt user documents at rest, let users share links to specific documents with other users who share no prior secret with the owner." Name the guarantees needed; state the threat-model boundary explicitly (in scope: object-storage leak, link enumeration; out of scope: a compromised app server with live KMS grants — say so, don't discover it in a postmortem); fill in the primitive-selection table (AES-256-GCM per document, envelope-encrypted DEK/KEK via KMS, random 96-bit nonce per encryption, a random unguessable link token mapped server-side to a time-boxed grant rather than embedding key material in the URL); state the key rotation plan (KEK rotated automatically, DEKs generated fresh per document and discarded from memory after use); and list the anti-patterns explicitly avoided (no hardcoded keys, no ECB, no reused nonces, no custom composition, no padding-oracle-shaped errors).

---

## Glossary

**Confidentiality** — the guarantee that only authorized parties can read data; provided by encryption.

**Integrity** — the guarantee that data hasn't been altered, accidentally or deliberately; provided by hashes (accidental) or MACs/signatures (deliberate).

**Authenticity** — the guarantee that data genuinely originated from the claimed source; provided by MACs (shared-secret) or digital signatures (asymmetric).

**Hashing** — a one-way function mapping input of any size to a fixed-size digest; no key, not reversible.

**Encryption** — a reversible transformation of plaintext to ciphertext using a key.

**Digital signature** — an asymmetric construction where a private key signs data and the corresponding public key verifies it, proving origin and integrity without confidentiality.

**Symmetric key** — a single secret key used for both encryption/decryption or MAC generation/verification.

**Asymmetric key (public/private pair)** — a mathematically linked keypair where operations with one can only be undone/verified with the other.

**MAC (message authentication code)** — a short keyed tag proving both integrity and authenticity.

**HMAC** — the standard, well-vetted MAC construction wrapping a hash function, resistant to length-extension.

**KDF (key derivation function)** — derives keys from a lower-entropy input, often intentionally slow/memory-hard.

**Salt** — random data mixed into a hash/KDF input per record, defeating precomputed rainbow-table attacks.

**Nonce** — "number used once"; must never repeat under the same key for a given mode; reuse leaks plaintext or enables forgery depending on the mode.

**IV (initialization vector)** — the CBC-family input ensuring identical plaintexts produce different ciphertexts; requirements vary by mode (uniqueness vs. unpredictability).

**AEAD (authenticated encryption with associated data)** — a construction (AES-GCM, ChaCha20-Poly1305) providing confidentiality and integrity/authenticity in one call, plus authenticated (unencrypted) associated data.

**Block cipher mode (ECB/CBC/CTR/GCM)** — the algorithm governing how a block cipher applies across data longer than one block; ECB leaks structure and is disqualified.

**argon2** — a modern memory-hard password-hashing function, Password Hashing Competition winner.

**bcrypt** — a widely deployed, adaptive, tunable password-hashing function, older than argon2 but still acceptable at sufficient cost.

**PKI (public key infrastructure)** — the system of CAs, certificates, and trust anchors letting a party verify a public key's claimed ownership.

**Certificate chain** — the sequence of certificates from a leaf up through intermediates to a trusted root, each link signed by the next.

**Padding oracle attack** — an attack exploiting distinguishable padding-validity signals (error or timing) to decrypt ciphertext byte-by-byte without the key.

**Envelope encryption** — a data key (DEK) encrypts data; that DEK is itself wrapped by a master key (KEK), often KMS-held, bounding exposure and simplifying rotation.

**Forward secrecy** — compromise of a long-term key doesn't expose past session keys, because those were derived from discarded ephemeral values.

**ChaCha20-Poly1305** — an AEAD combining the ChaCha20 stream cipher with the Poly1305 MAC, a fast software-friendly alternative to AES-GCM.

**Constant-time comparison** — a comparison routine taking the same time regardless of where/whether inputs differ, closing timing side-channels.

**Key rotation** — periodically replacing keys to limit exposure and contain blast radius.

**Rainbow table** — a precomputed table mapping likely plaintexts to their hash outputs, defeated by salting.

**Length-extension attack** — exploiting exposed Merkle–Damgård internal state to compute `H(secret‖M‖extension)` without knowing the secret; the reason naive `H(K||M)` MACs are broken and HMAC exists.

**Cryptographic doom principle** — Moxie Marlinspike's rule: performing any operation on a message before verifying its MAC leads to doom (the ordering argument behind encrypt-then-MAC and AEAD).

**Ephemeral key** — a keypair generated fresh per session/exchange and discarded, the mechanism behind forward secrecy (the "E" in DHE/ECDHE).

**Discrete logarithm problem** — the hardness assumption underlying Diffie-Hellman/ECDH.

**Non-repudiation** — the property (signatures have it, MACs lack it) that a third party can verify who specifically produced a piece of data.

**Trust anchor / root CA** — a self-signed certificate trusted by policy (pre-installed in a trust store), not by a signature check.

**CRL / OCSP / OCSP stapling** — mechanisms for checking whether a certificate has been revoked since issuance, ranging from a periodically published list to a live per-certificate check to a server-attached pre-fetched proof.

**Forbidden attack (Joux)** — the 2006 result that reusing a GCM nonce leaks the authentication subkey, enabling forgery of arbitrary future ciphertexts under that key.

**Misuse-resistant AEAD (MRAE)** — a construction (AES-GCM-SIV, AES-SIV) engineered so accidental nonce reuse degrades gracefully instead of catastrophically.

**DEK / KEK** — Data Encryption Key (encrypts payload) / Key Encryption Key (encrypts the DEK, typically KMS-held).

