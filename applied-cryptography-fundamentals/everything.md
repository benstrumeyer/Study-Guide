Applied Cryptography Fundamentals. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/high-level-lesson.md)
5. [Three Guarantees](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/lessons/L01-three-guarantees.md)
6. [Hashing Vs Encryption Vs Signing](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/lessons/L02-hashing-vs-encryption-vs-signing.md)
7. [Symmetric Crypto And Cipher Modes](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/lessons/L03-symmetric-crypto-and-cipher-modes.md)
8. [Asymmetric Crypto And Key Exchange](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/lessons/L04-asymmetric-crypto-and-key-exchange.md)
9. [Macs And Hmac](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/lessons/L05-macs-and-hmac.md)
10. [Authenticated Encryption Aead](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/lessons/L06-authenticated-encryption-aead.md)
11. [Nonces And Iv Reuse](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/lessons/L07-nonces-and-iv-reuse.md)
12. [Kdfs And Password Hashing](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/lessons/L08-kdfs-and-password-hashing.md)
13. [Digital Signatures And Pki](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/lessons/L09-digital-signatures-and-pki.md)
14. [Choosing Primitives Not Rolling Your Own](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/lessons/L10-choosing-primitives-not-rolling-your-own.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/dictionary.md)
18. [Design](https://github.com/benstrumeyer/Study-Guide/blob/main/applied-cryptography-fundamentals/_design.md)


Part 1. Index.

Applied Cryptography Fundamentals.

A practical map through cryptography as engineers actually meet it: hashing vs encryption vs signing, symmetric vs asymmetric primitives, MACs/HMAC, KDFs and password hashing, nonces/IVs, and authenticated encryption (AEAD). The goal isn't cryptanalysis, it's picking the right primitive for a given guarantee and recognizing the misuse patterns that put teams in postmortems.

Map.
Rubric
Concepts
Dictionary

Lessons.
The Three Guarantees
Hashing vs Encryption vs Signing
Symmetric Crypto and Block Cipher Modes
Asymmetric Crypto and Key Exchange
MACs and HMAC
Authenticated Encryption (AEAD)
Nonces, IVs, and the Perils of Reuse
KDFs and Password Hashing
Digital Signatures and PKI Basics
Choosing What to Use, and Not Rolling Your Own


Part 2. Rubric.

Rubric.

Rate yourself 1 10 on each dimension. Anchors describe what each score band looks like in practice.


Part 3. Concepts.

Concepts: The Route Up.
The three guarantees. Confidentiality, integrity, and authenticity are separate properties, no single primitive buys you all three for free, so start by naming which one(s) a scenario actually needs.
Hashing vs encryption vs signing. Hashing is one way and produces a fixed size digest; encryption is reversible with a key; signing is an asymmetric proof of origin. Confusing these three is the most common crypto mistake.
Symmetric vs asymmetric cryptography. Symmetric crypto is fast but requires a shared secret; asymmetric crypto solves key distribution at the cost of speed, real systems combine both.
Block ciphers and modes of operation. AES is just the cipher; the mode (ECB/CBC/CTR/GCM) decides whether encrypting the same plaintext twice leaks structure, and why ECB is disqualified.
MACs and HMAC. A MAC proves a message wasn't tampered with and came from someone holding the shared key; HMAC is the standard, safe construction rather than naively hashing key+message.
Authenticated Encryption with Associated Data (AEAD). AEAD fuses confidentiality and integrity into a single primitive (AES GCM, ChaCha20 Poly1305), closing the gap where developers forget the integrity step.
Nonces and IVs. Every mode with a nonce or IV has a uniqueness (or unpredictability) contract, break it once and confidentiality or authenticity can collapse entirely.
Key Derivation Functions vs general purpose hashes. KDFs stretch low entropy secrets (like passwords) safely; general purpose hashes are built for speed, which is the opposite of what a password hash needs.
Password hashing (argon2/bcrypt/scrypt). Deliberately slow, salted, memory hard functions defeat brute force and rainbow table attacks, SHA 256(password) is a vulnerability, not a design.
Digital signatures and PKI. A signature proves origin and integrity, but "valid signature" only means as much as the certificate chain and trust anchor behind it.
Key management and envelope encryption. Real systems need rotation, KMS integration, and blast radius containment, key management is a design discipline, not an afterthought.
Common misuse anti patterns. Hardcoded keys, reused nonces, roll your own crypto, and padding oracles are the recurring ways teams end up in postmortems, recognizing them is the capstone skill.


Part 4. High Level Lesson.

Applied Cryptography Fundamentals.

Cryptography, as engineers actually meet it, is not cryptanalysis. Nobody expects you to invent a cipher or prove a security reduction. What you're actually graded on, in code review and in postmortems, is much narrower and much more learnable: can you name which guarantee(s) a piece of data needs, can you avoid confusing the handful of primitive families that provide those guarantees, and can you reach for a vetted library instead of composing your own? This lesson takes you from "confidentiality, integrity, and authenticity are different things" up to "here's a design doc for encrypting user data at rest with sane key rotation," in ten levels. By the end you'll be able to: match any real world scenario to the guarantees it needs; pick a safe block cipher mode and explain why the unsafe ones fail; use MACs, AEAD, KDFs, and signatures correctly, including the small implementation details (constant time comparison, nonce uniqueness, encrypt then MAC ordering) that are actually where breaches happen; trace a certificate chain instead of trusting a green padlock; and recognize the anti pattern catalog, hardcoded keys, reused nonces, roll your own crypto, padding oracles, that shows up in nearly every real crypto postmortem ever written.

How to use this lesson. Read it top to bottom once for the shape, then treat each level as something to actually do, every level ends with a "Prove it" line naming a concrete artifact (a decision matrix, a bitmap you encrypt three ways, a handshake diagram, a benchmark, a chain diagram, a design doc). The depth is front loaded on mechanism because that's where the bugs live; use the glossary at the end as a fast lookup during the voice Q&A that follows.

The 10 Level Map.

Level 1, The Three Guarantees.

Capability: Matches each scenario to the correct security property (confidentiality/integrity/authenticity) before picking a primitive.

Concepts in this level's cluster: confidentiality, integrity, authenticity, threat model, primitive, orthogonality of the three guarantees.

Teaching.

Picture a sealed envelope through your mail slot. Opaque envelope: nobody walking by can read the contents, that's confidentiality. It arrives torn and re taped: you know it was tampered with, that's integrity. No return address, no seal, no verifiable postmark: you genuinely can't say who sent it, that's the absence of authenticity.

The trap nearly every engineer falls into: seal the envelope (encrypt the data), see it arrive, and mentally check the box marked "secure." An opaque envelope tells you nothing about who dropped it in your mailbox, anyone with access to the mail slot could have, including an attacker who intercepted a real envelope, swapped the contents, and resealed it. Encryption alone answers "can a bystander read this?" It does not answer "did this come from who I think?" or "was this modified?" This is the single most common root cause of real crypto vulnerabilities: treating "encrypted" as a synonym for "secure," when it's one tool solving exactly one of three independent problems.

Work through each guarantee by its threat model, who can do what to the data:
Confidentiality, threat is an eavesdropper who can observe ciphertext but should learn nothing about plaintext. Bought by encryption, symmetric or asymmetric. Encryption is reversible by design, that reversibility is the whole point, and also why encryption alone says nothing about tampering or origin.
Integrity, threat is a tamperer (deliberate) or corruption (accidental). Bought by hashes (detect accidental corruption only, anyone can recompute a new hash for new, tampered data) or MACs (keyed, so tampering without the key is infeasible to hide).
Authenticity, threat is an impersonator injecting fabricated messages. Bought by MACs (symmetric, "someone who shares this key produced this") or digital signatures (asymmetric, "the holder of this specific private key produced this," verifiable by anyone).

The critical insight: these three are orthogonal, you can have any one without the others. Raw AES CBC/CTR with no MAC gives confidentiality but zero integrity (an attacker who can't read the plaintext can still flip ciphertext bits and cause predictable, exploitable plaintext changes, this is exactly how padding oracle and bit flipping attacks work). A bare SHA 256 digest published alongside a file gives integrity against corruption but not against a deliberate attacker who can just recompute it. A digitally signed press release gives authenticity with zero confidentiality, everyone can read it, that's the point. An HMAC over a plaintext API request gives integrity + authenticity with zero confidentiality.

The workflow: name the threat actor and what they can observe/control; ask, for each guarantee, whether it's actually needed or just assumed (a public release note needs authenticity, not confidentiality; a password needs a KDF, not a general hash); if you need all three together, reach for a combined primitive (AEAD) rather than hand composing three, hand rolled composition (encrypt and MAC, MAC then encrypt, mismatched keys) is a well documented vulnerability source; verify the guarantee is actually checked, not just computed (a MAC that's generated but never verified on receipt provides nothing); and name guarantees explicitly in review, "we encrypt session cookies" is not a complete sentence.

Common misreadings to flag: "It's HTTPS, so it's authenticated end to end" (TLS authenticates the connection, not payload flowing through multiple hops after termination); "we hash it, so it's tamper proof" (a bare hash defeats corruption, not an adversary); "encrypt and pray" (confidentiality with zero integrity is often worse than no encryption, false confidence); treating a MAC's key holder as the identity (if three services share one HMAC key you can't tell which sent a message); assuming signature verification implies the signer is trustworthy (that's a PKI question, Level 9); and conflating "encrypted at rest" with "protected from insiders" (if the app server holds both ciphertext and key, compromising it defeats confidentiality entirely, ask "confidentiality from whom?").

Prove it: Fill in a decision matrix across six real scenarios (storing a password, a signed software release, a session cookie, an encrypted email attachment, a public changelog, a webhook payload), mark which guarantee(s) are actually needed and the primitive family that provides it. The pattern that falls out: every scenario needs integrity and authenticity; confidentiality is the one that's actually optional.

Level 2, Hashing vs Encryption vs Signing.

Capability: Never conflates hashing, encryption, and signing in explanation or in code.

Concepts in this level's cluster: digest, one way function, reversibility, symmetric vs asymmetric direction, key direction for encryption vs signing, certificate/PKI (forward pointer).

Teaching.

Three mental objects: hashing is a paper shredder, feed something in, get confetti out, no way back, and no key needed (anyone can run the same shredder and compare confetti). Encryption is a locked box with a key, reversible by design, and only reversible by whoever holds the right key. Signing is a wax seal pressed with your signet ring, anyone can check the seal came from the ring holder and wasn't altered, but only the ring holder can press it. Signing doesn't hide anything; it proves origin and integrity.

The recurring bug: someone needed the shredder and reached for the locked box, or vice versa, because both "sound like" security. The direction of the mistake is usually catastrophic, not cosmetic.

Pin down the math: hashing is, one way, deterministic, fixed size, with the avalanche effect (any single bit change scrambles the output). No key, no decrypt. It buys integrity ("has this changed?") but not confidentiality on its own, anyone can compute H for any guess and compare, which is exactly the attack that sinks naive password hashing (Level 8).

Encryption is, reversible, specifically by whoever holds k. Symmetric (AES, ChaCha20): same key both ways, fast, but requires a pre shared secret (Level 3/4's problem). Asymmetric (RSA, ECC) in an encryption context: encrypt with the public key, decrypt with the private key, anyone can lock, only the keyholder opens.

Signing is the one people get backwards most: sign with the private key, verify with the public key, the exact opposite direction from asymmetric encryption. Why the flip? Encryption's job is "only the intended recipient can read this" (lock with something public, unlock with something only they have). Signing's job is "only the claimed sender could have produced this" (stamp with something only you have, let everyone check with something public). Same keypair mechanics, opposite direction, because the guarantee purchased is opposite: confidentiality toward one party versus authenticity from one party. Hashing has zero keys because it isn't restricting anyone. Encryption restricts reading. Signing restricts producing. If you remember one thing: signing opens the read/verify side to everyone and restricts the write side, precisely backwards from what intuition says "a secret key" should do.

The workflow: name the property needed in guarantee language, not primitive language; ask whether you ever need the original value back under any circumstance, if yes, hashing is disqualified outright (this single question kills the "encrypt a password" bug before it's written); ask whether the checking party is the same party who created it (a MAC/HMAC often suffices) or a third party needing proof of origin from a stranger (asymmetric signing plus a way to trust the public key, a certificate); draw the key direction arrows explicitly; never combine primitives ad hoc, reach for named, reviewed constructions.

Three real bug patterns worth internalizing exactly: (1) "encrypting" a password with AES ECB instead of hashing it with argon2, a single leaked key recovers every plaintext password instantly, plus ECB means identical passwords produce identical ciphertext, leaking who shares a password with whom; the fix has no key to leak at all, only a slow salted memory hard fingerprint. (2) Hashing a payment request with plain SHA 256 to "protect" it, anyone, including the attacker, can recompute and forge a new checksum; the fix is HMAC, which folds in a secret key, verified with timingSafeEqual/compare digest, never (a naive compare leaks timing information byte by byte). (3) "Verifying" a license by RSA decrypting a signature with a private key shipped inside a desktop client, this ships the private key to every install directory, decompilable in minutes, letting anyone forge licenses; the fix is a real Signature.verify call using only the public key client side, keeping the private key server only.

Prove it: Produce an annotated code review of three vulnerable vs fixed snippets (password "encryption," unkeyed request "authentication," and backwards signature verification), naming the wrong primitive, the right one, the root cause, and the blast radius if shipped.

Level 3, Symmetric Crypto and Block Cipher Modes.

Capability: Selects a safe block cipher mode and can explain why ECB is disqualified.

Concepts in this level's cluster: block cipher, mode of operation (ECB/CBC/CTR/GCM), IV, nonce, keystream, PKCSnumber 7 padding, bit flipping attack, padding oracle, GHASH/authentication tag, ECB penguin.

Teaching.

AES is a keyed shuffle scrambling exactly 16 bytes at a time, deterministic: same 16 bytes, same key, same output, every time. That's not a bug, it's the definition of a block cipher. Real data is never 16 bytes, so every practical use needs a mode of operation, a recipe for chaining many block cipher calls across arbitrary length data. The mode does at least as much security work as the cipher itself, and it's the part most tutorials gloss over.

ECB (Electronic Codebook) is the "no mode" mode: split into 16 byte blocks, encrypt each independently, concatenate. No chaining, no randomization, identical plaintext blocks always produce identical ciphertext blocks. In a bitmap, a solid color background is repeated identical 16 byte blocks; ECB maps every one to the identical ciphertext block, so the pixel pattern (edges, boundaries, repetition) survives even though pixel values are scrambled. That's the famous "ECB penguin", confidentiality of content, zero confidentiality of structure. It's not bitmap specific: database rows with a shared prefix, padded fields, whitespace heavy JSON all leak the same way. Treat ECB in a codebase as a bug report, not a design choice to review.

CBC (Cipher Block Chaining) XORs each plaintext block with the previous ciphertext block before encrypting. An IV seeds the first block so identical plaintext still yields different ciphertext across messages. Costs: sequential (can't parallelize encryption), error propagation (flipping a ciphertext bit garbles one block completely and precisely bit flips the next block in a predictable position, the basis of CBC bit flipping attacks), needs padding (PKCSnumber 7, opens padding oracle attacks if a padding validation failure is distinguishable from other failures), and no built in integrity, CBC alone answers confidentiality only.

CTR (Counter) turns a block cipher into a stream cipher: encrypt a counter, XOR that keystream against plaintext. Keystream for block N doesn't depend on prior blocks, full parallelism either direction, random access seek, no padding. But still no integrity, and catastrophic nonce reuse: if you ever encrypt two messages with the same key and nonce, the keystreams cancel and you've handed the attacker the XOR of both plaintexts, often fully recoverable with a known or guessed fragment ("crib") of either message. This is the classical two time pad break, requiring no cryptanalysis, just two ciphertexts and an XOR.

GCM (Galois/Counter Mode) is CTR mode encryption plus GHASH, a Galois field polynomial MAC computed over ciphertext and associated data, producing one authentication tag. On decrypt, the tag is recomputed and compared; mismatch means no plaintext is ever released, no partial output. That single property kills CBC and CTR style bit flipping in one move. GCM inherits CTR's parallelism and padding free streaming, plus authenticated associated data (AAD), plaintext visible metadata bound to the tag without being encrypted (full treatment in Level 6). GCM's sharpest edge: nonce reuse under GCM doesn't just break confidentiality like CTR, it can leak the authentication subkey and let an attacker forge valid tags for arbitrary messages (detailed math in Level 7). This is why the standard 96 bit GCM nonce is normally randomly generated per message with a birthday bound cap around 2 32 messages per key before rotation.

Mapping back to Level 1: ECB, CBC, and CTR are confidentiality only, none tell the receiver anything about tampering. GCM is the first mode here that bundles a second guarantee (integrity, and authenticity if the key is genuinely private) into one API call, that's the entire reason "just use GCM" is defensible rather than glib: it collapses two of Level 1's three guarantees into one call instead of leaving you to compose (and mis order) them yourself.

Workflow: rule out ECB immediately if you see it in any form; default to AEAD (GCM, or ChaCha20 Poly1305 on hardware without AES acceleration) rather than starting from CBC/CTR and bolting on a MAC by hand; generate a fresh nonce/IV per encryption, never per key, via a CSPRNG; match mode to workload (bulk at rest becomes AES GCM; streaming/unknown length becomes CTR family, still GCM for the tag; huge files needing random access reads becomes chunked GCM with a per chunk nonce and chunk index bound into AAD, since one GCM tag can't validate a mid file byte range); never hand roll the composition, call the language's single AEAD primitive, not cipher mode plus hmac glued by hand; verify before trusting, a tag/MAC failure on decrypt must reject the entire message, with no partial plaintext and no distinguishable error.

Pitfalls: ECB as a silent library default (older Java resolves to ECB on many providers, grep for bare strings); padding oracle attacks on CBC (distinguishable "bad padding" vs "bad data" errors let an attacker decrypt byte by byte, exactly how the 2010 ASP.NET padding oracle and 2014 POODLE worked); nonce/IV reuse as the single most common real world break; thinking "encrypted" implies "tamper proof" when using CBC/CTR without a MAC; rolling a custom AEAD via MAC then encrypt instead of encrypt then MAC (the "Lucky 13" family exploited exactly this); ECB in disguise at column granularity (encrypting DB fields with a fixed key and no per row IV still leaks equality across rows); assuming AES 256 fixes a mode problem (key size does nothing for a broken mode); and encrypting a multi gigabyte file as one GCM call (buffers the whole thing before releasing any verified byte, use chunking instead).

Prove it: Encrypt the same raw bitmap under ECB, CBC, and GCM; re render each ciphertext as an image of the same dimensions; write two paragraphs explaining what's leaking under ECB (structure survives because identical plaintext blocks map to identical ciphertext blocks) and why CBC/GCM don't (chaining/keystream destroy block to block correlation), naming which you'd actually ship and why.

Level 4, Asymmetric Crypto and Key Exchange.

Capability: Knows when asymmetric crypto is needed for key exchange versus when symmetric suffices.

Concepts in this level's cluster: public/private keypair, Diffie Hellman/ECDH, discrete logarithm problem, ephemeral keys, forward secrecy, hybrid encryption, RSA vs ECDH, man in the middle.

Teaching.

Symmetric crypto (Level 3) has one unsolved problem baked into its name: both sides need the same secret before they can talk securely. Fine if you can hand deliver a USB stick; impossible for two strangers establishing a secure channel over the open internet in the time it takes a page to load. Asymmetric crypto solves a narrower problem than people think: it does not replace symmetric encryption for bulk data (too slow, bloats ciphertext), it solves rendezvous without a shared secret.

Two genuinely distinct tools get lumped together as "asymmetric crypto": public key encryption (RSA), a real keypair, whatever's encrypted with the public key only the private key decrypts, one direction. And key agreement (Diffie Hellman/ECDH), not encryption at all. Two parties each generate a keypair, exchange public halves, and each combines their own private key with the other's public key to independently arrive at the same shared number, no ciphertext ever transmitted, the secret is computed, not sent.

The DH shape (skip the group theory, keep the asymmetry): Alice picks private a, computes public, sends it. Bob does the same with b/B. Alice computes; Bob computes; both land on, same number, neither transmitted. An eavesdropper who captured A and B faces the discrete logarithm problem, recovering a from is believed computationally infeasible for well chosen parameters. ECDH runs the identical protocol over elliptic curve point arithmetic (X25519, P 256): equivalent security to RSA at a fraction of the key size (256 bit ECC ≈ 3072 bit RSA), smaller keys, faster math, smaller handshakes, which is why virtually every modern protocol has standardized on it.

Ephemeral matters because of forward secrecy. Static DH/RSA reuses the same long term keypair across sessions, compromise the private key years later and every recorded past session decrypts. Ephemeral DH/ECDH (DHE/ECDHE) generates a fresh keypair per session and discards it, compromising today's key reveals nothing about yesterday's sessions, because the actual session key was derived from a value that no longer exists anywhere. This is why TLS 1.3 made (EC)DHE mandatory and removed static RSA key exchange outright.

Why hybrid, always: RSA 2048 decryption is roughly 1,000x slower than AES; RSA ciphertext expands to the modulus size (256 bytes for RSA 2048), so you can't RSA encrypt an arbitrary large payload without a chunking scheme of your own invention, exactly the roll your own trap Level 10 warns about. The universal pattern (TLS, Signal, age, SSH, WireGuard): asymmetric step produces raw shared key material becomes a KDF (HKDF) derives fixed length symmetric keys from that raw, non uniform material becomes the symmetric/AEAD step (Level 6) does the actual bulk encryption. RSA today mostly shows up for signatures (proving a certificate or JWT came from who it claims, Level 9), while key exchange in modern protocols is almost universally ECDH; seeing "RSA" in a TLS 1.3 cipher suite name usually means it's authenticating identity via the certificate, not doing the exchange.

The canonical hybrid handshake (TLS 1.3): client generates ephemeral ECDH keypair, sends public half in ClientHello; server does the same, sends its public half plus its certificate; client verifies the certificate chain (Level 9, this is what proves the agreed upon public key really belongs to the intended server, not a MITM); both sides independently compute the ECDH shared secret (never crosses the wire); both run it through HKDF with handshake transcript data to derive separate client becomes server and server becomes client keys; both discard the ephemeral private keys, this step buys forward secrecy; all subsequent traffic uses AES GCM/ChaCha20 Poly1305 with the derived keys. Signal's Double Ratchet does the same shape repeatedly per message, adding "future secrecy" (post compromise security) at message granularity.

The shared secret is computed independently on both sides, a KDF always sits between raw ECDH output and any usable key, and the asymmetric machinery disappears once the AEAD phase starts.

Prove it: Draw the sequence diagram, ephemeral ECDH exchange becomes HKDF derivation becomes discard for forward secrecy becomes AEAD payload, making visually obvious that the shared secret is computed independently on both sides, a KDF sits between raw ECDH output and any usable key, and the asymmetric machinery disappears entirely once the AEAD phase starts.

Pitfalls: using raw ECDH output directly as an AES key (it's not uniformly random or correctly sized, must pass through HKDF first); RSA encrypting bulk data directly because "asymmetric sounds more secure"; static (non ephemeral) key exchange in anything long lived (no forward secrecy); reusing an "ephemeral" keypair across sessions (silently turns ECDHE back into static DH); non standard/weak curve or group parameters (Logjam attacked common weak 512 bit DH groups, always use vetted parameters); confusing key agreement with authentication (ECDH alone proves nothing about who, a MITM can run ECDH separately with both sides and relay; authentication is a separate, layered mechanism); encrypting to a public key without verifying it's really theirs; and nonce/IV mistakes on the downstream AEAD phase undoing everything the handshake bought (Level 7).

Level 5, MACs and HMAC.

Capability: Explains HMAC's purpose and requires constant time comparison on verification.

Concepts in this level's cluster: MAC, HMAC, PRF, length extension attack, Merkle, Damgård construction, constant time comparison, key separation, encrypt then MAC, replay attack, canonicalization, algorithm confusion.

Teaching.

A hash is a fingerprint anyone can compute, proving only "this digest matches this data," nothing about who produced the message. If an attacker intercepts a message, changes it, and recomputes the hash, the new hash is perfectly valid for the forgery. A MAC is a fingerprint only someone holding a secret key can produce, answering the stronger question: did someone who knows the shared secret vouch for this exact data. A verifier's check, does the received tag match, proves both integrity (any bit flip changes the tag unpredictably) and authenticity (whoever produced a valid tag knew K). What a MAC does not give you: confidentiality, non repudiation (either party holding the key could have produced it, Level 9's job), or freshness/replay protection (a valid old tag is still valid).

Why HMAC wraps rather than concatenates. The naive move, looks fine and is broken for any Merkle, Damgård hash (MD5, SHA 1, SHA 256, SHA 512) via length extension attacks: these hashes process input block by block, carrying internal state forward, and the final digest is that state after the last block. An attacker who knows and the length of K can resume the computation from that leaked state, without knowing K, and compute for an attacker chosen suffix. That's a forged, valid MAC for a message the attacker constructed, with the key never touched. HMAC's actual construction is a nested hash. The inner hash's output is immediately re hashed under a second, independent keying, there's no exposed Merkle, Damgård state to resume from, so length extension is structurally defeated, not just made harder. HMAC also carries a formal security proof (Bellare Canetti Krawczyk 1996) that it's a secure PRF as long as the underlying compression function has much weaker properties than full collision resistance, which is why HMAC MD5/HMAC SHA1 are still structurally sound as MACs even though MD5/SHA 1 are broken as collision resistant hashes (still don't pick them for new designs, standards hygiene, not an active break).

Why comparison must be constant time. Verification computes and checks. A naive byte by byte compare short circuits at the first mismatch, so a tag correct in its first 3 bytes takes measurably longer to reject than one wrong at byte 0. An attacker measuring response timing (even over a network, with enough statistical samples, a real, exploited class of attack) recovers the tag one byte at a time: try 256 values for byte 0, keep the slowest, move on. What would require guessing a 256 bit tag all at once degrades to roughly 8,000 timed requests total. The fix: a comparison that always compares every byte and never branches on a mismatch, crypto.timingSafeEqual (Node), hmac.compare digest (Python), subtle.ConstantTimeCompare (Go), hash equals (PHP). Never write your own compare loop for secret material, and never let / touch a MAC tag, password hash, session token, or API key. Nate Lawson's 2009 analysis of Keyczar and the Flickr API both found exactly this bug in production.

Workflow for using HMAC correctly: generate/derive a dedicated MAC key via CSPRNG or HKDF, at least 128 bits, never reused as the encryption key too (key separation); default to HMAC SHA256, if you're already inside an AEAD cipher, its built in tag is a MAC, don't bolt on a redundant HMAC; decide exactly what bytes get MAC'd, including disambiguating context (version, recipient, timestamp), omitting context enables cut and paste replay across contexts; verify on the raw bytes received, not a re serialized/re parsed copy (re serializing before verifying is a subtle, common bug, JSON key ordering differences change the bytes); compare with a constant time function and reject before any parsing or business logic (validate then parse, not parse then validate); check freshness separately, a matching MAC only proves authentic and unmodified, never new, enforce a timestamp window or nonce/sequence check (Level 7); version and rotate the key with a key ID so verifiers know which key generated a given tag.

Pitfalls: non constant time comparison (the number 1 real world HMAC bug); a MAC key derived from or equal to user controlled data (attacker can then mint their own valid tags); rolling or by hand instead of HMAC; no key separation between encryption and MAC keys; MAC then encrypt instead of encrypt then MAC when hand assembling (the historically padding oracle prone order); missing freshness/replay protection; truncating the tag too aggressively (follow NIST SP 800 107, don't guess); confusing MAC with signature (a MAC's verifier and signer share the same key, no non repudiation; need a third party to verify authorship without a pre shared secret becomes signatures, Level 9); skipping verification on any error path (fail open disguised as graceful degradation); and algorithm confusion, the classic JWT alg attack, where a token signed with RS256 gets modified to claim, and a naively implemented verifier computes, since the RSA public key is by definition public, the attacker knows it and forges a valid HMAC tag. HMAC itself is uncompromised here; the bug is letting attacker controlled input pick the verification algorithm, the verifier must pin the expected algorithm and key type from server side config.

Prove it: Run the MAC/HMAC reviewer checklist, constant time compare, safe length check, key not user derived, key separation, verification on raw bytes, disambiguating context present, freshness enforced separately, fail closed on every error path, standard library implementation, SHA 256+, against any diff that computes or verifies a tag.

Level 6, Authenticated Encryption (AEAD).

Capability: Uses AEAD by default and understands exactly what problem it removes.

Concepts in this level's cluster: AEAD, AAD, authentication tag, encrypt then MAC vs MAC then encrypt, cryptographic doom principle, forgery, ciphertext malleability, key commitment, chunking/STREAM construction.

Teaching.

Encryption keeps a secret; a MAC proves a message wasn't tampered with. The old standard advice was "do both", correct advice, and advice a shocking number of engineers implemented wrong, because "do both" really means "in the right order, with independent keys, checking the MAC before touching decrypted bytes, in constant time, on every code path, with no shortcut." AEAD is the industry's answer: stop asking developers to compose two primitives correctly, ship one primitive that does both atomically. Call encrypt, get ciphertext plus tag; call decrypt, get plaintext or nothing, the API makes it structurally hard to obtain unauthenticated plaintext at all.

Only one composition order is safe. Encrypt and MAC (MAC over plaintext, alongside encryption), unsafe, can leak plaintext information via the MAC and invites mix and match forgeries. MAC then encrypt, unsafe, this is the SSL/TLS CBC padding oracle family (Vaudenay, Lucky 13, POODLE): the decryptor must decrypt before checking the MAC, so malformed ciphertext gets processed before authenticity is known, and any timing/error difference during that processing becomes an oracle. Encrypt then MAC, safe: the MAC is checked before any decryption touches untrusted input; a bad tag means the ciphertext is discarded, full stop. This ordering rule is Moxie Marlinspike's cryptographic doom principle: if you must perform any cryptographic operation before verifying the MAC, you have almost certainly introduced a vulnerability. AEAD removes essentially every remaining decision point (independent keys, what gets MAC'd, ordering, constant time comparison) by having the library author make them once, correctly, and audited.

Only encrypt then MAC is safe, it's the cryptographic doom principle: verify the MAC before any other operation touches the ciphertext.

Mechanically, AES GCM is AES CTR (confidentiality) combined with GHASH, a polynomial MAC over the ciphertext and AAD (integrity/authenticity), one key and nonce driving both. ChaCha20 Poly1305 combines the ChaCha20 stream cipher with the Poly1305 MAC in a similar internal Encrypt then MAC structure (RFC 8439).

AAD is authenticated but not encrypted, it travels in the clear, but the tag is computed as if it were part of the message; change one AAD byte and the tag no longer validates even though the AAD was never hidden. This is the mechanism for saying "this ciphertext is only valid for this context": a user/account ID (so ciphertext stolen from row A can't decrypt in row B's context), a record type (so a credit card field's ciphertext can't be replayed into an ssn field), a protocol version, a timestamp bucket. AAD is not a substitute for application layer authorization, it's a cryptographic guardrail that makes cross context replay unexploitable even if the app layer check has a hole.

A subtlety worth knowing at a senior level: AEAD isn't key committing by default. Standard AES GCM/ChaCha20 Poly1305 guarantee a ciphertext can't be forged for a given key, but don't guarantee it decrypts successfully under only one key, an attacker controlling both ciphertext and multiple candidate keys can sometimes craft a ciphertext that verifies under more than one ("invisible salamanders," demonstrated against Facebook Message Franking and password encrypted archive formats). This matters specifically when the decryption key is partially attacker influenced (password derived, content addressed). For the overwhelming majority of use cases (encrypting a field, a session, a file) it doesn't apply, named here so the boundary is precise.

For payloads too large for one AEAD call (a single call buffers the whole plaintext and can't release any byte until the whole tag verifies), the standard pattern is chunking: fixed size chunks, each its own AEAD message with a nonce guaranteed unique per chunk (typically a counter) and AAD including the chunk index plus a final chunk flag, this stops silent reordering or truncation, since swapping chunks changes what each chunk's AAD claims. Prefer a vetted construction (libsodium's, the "STREAM" construction) over rolling your own chunking, which is a common place to reintroduce nonce reuse or reordering bugs.

Workflow: pick the algorithm for your environment (AES 256 GCM on hardware with AES NI, virtually all cloud instances; ChaCha20 Poly1305 on mobile/embedded without AES acceleration; XChaCha20 Poly1305 for high volume random nonce systems, since its 192 bit nonce space makes collisions practically impossible); derive/generate a 32 byte key via a KDF, never by hashing a password directly, store it in a KMS not source; generate a fresh nonce per encryption call via CSPRNG or strict counter, never reused under the same key; decide what belongs in AAD (owner ID, field name, schema version); encrypt, passing key/nonce/plaintext/AAD; transmit nonce+AAD+ciphertext+tag together (none but the plaintext needs to be secret); decrypt with the same four inputs, any mismatch must throw, never hand back partial plaintext; fail closed everywhere downstream, never log pre verification output.

Pitfalls table: tag not checked (calling low level primitives directly and falling through on decrypt failure, silently treats tampered ciphertext as valid); tag truncation (a 32 bit tag is forgeable in 2 32 attempts against an unrate limited service); wrong or missing AAD (ciphertext copied between rows/users decrypts cleanly because nothing rejects the swap); nonce reuse under GCM specifically (can leak the authentication subkey, forging arbitrary future ciphertexts under that key, Joux's "forbidden attack," full math in Level 7); treating AAD as secret (it's sent/stored in the clear by design); rolling encrypt then MAC by hand "because AEAD wasn't available" (every mainstream language has one, this is a stop and swap signal, Level 10); and key/nonce reuse across an algorithm swap (rotating AES GCM and ChaCha20 Poly1305 while keeping the same key material is not automatically safe, treat a cipher change as a rotation event). Two incident classes worth naming concretely: padding oracles (Vaudenay 2002, POODLE 2014, Lucky 13 2013, all exploit MAC then encrypt ordering) and nonce reuse forgery (2016 "Nonce Disrespecting Adversaries" research found thousands of live TLS/IPsec endpoints reusing GCM nonces due to broken randomness or restart reset counters).

Prove it: A self contained script (Node's built in crypto, or Python's cryptography) that AES 256 GCM encrypts a message bound to a user ID via AAD, then deliberately flips one ciphertext bit and shows decryption reject it, then tries the wrong AAD and shows that reject too, with both failure cases throwing the same generic error (no differential signal for an attacker to exploit).

Level 7, Nonces, IVs, and the Perils of Reuse.

Capability: States and respects nonce/IV uniqueness (or unpredictability) requirements for the mode in use.

Concepts in this level's cluster: nonce vs IV contracts, two time pad, crib dragging, GHASH/hash subkey, forbidden attack, birthday bound, misuse resistant AEAD, extended nonce, predictable IV (BEAST class) attacks.

Teaching.

A nonce is not a secret, it's a promise: "this value will never be used again with this key." Everything downstream (CTR/GCM confidentiality, GCM authenticity) is built on that promise being kept. Break it once in a system that assumed it, and the cryptography doesn't degrade gracefully, it fails outright, often handing the attacker exactly the thing the scheme was protecting. The mental model is a one time pad: unbreakable iff used exactly once. Reuse it and you've leaked the XOR relationship between two plaintexts, WEP's 24 bit RC4 IV, Soviet VENONA pad reuse, and Sony's PS3 signing key extraction (a fixed ECDSA nonce reused across signatures) are the same bug wearing different clothes.

CTR family reuse, worked precisely. The keystream term is identical in both because it depends only on. XOR the ciphertexts, the attacker recovers the XOR of the two plaintexts at every block, with zero knowledge of K. Any known or guessable fragment of one plaintext (a crib, a header, a predictable field) immediately peels off the corresponding fragment of the other via crib dragging. Natural language and structured (JSON/HTTP/protobuf) plaintext fall to this quickly.

GCM nonce reuse is worse, confidentiality plus forgery. GCM's tag is, where is a hash subkey computed once per key. Reusing the nonce reuses the mask for both tags, so for two messages under the same, a single low degree polynomial in one unknown, H, built entirely from values the attacker already has. Solving it (efficient for a low degree polynomial over GF(2¹²⁸)) recovers H; a second reused nonce pair collapses the candidate set to a unique H. With H and the mask solved for, the attacker can compute a valid tag for any ciphertext and AAD they choose, without ever learning K, a full authenticity break, not just confidentiality. This is Antoine Joux's 2006 forbidden attack, and it's why GCM nonce reuse is treated as more severe than "just" a confidentiality bug.

CBC's IV carries a different contract: unpredictability, not just uniqueness. CBC's IV only touches the first block, no keystream to reuse, so CBC IV reuse doesn't hand a clean XOR relation the way CTR/GCM does, though it does leak whether two messages share a first block prefix. The sharper CBC failure is predictability: if an attacker can predict the next IV before use (TLS 1.0/1.1 used the previous ciphertext block, fully wire visible), they can test a guessed plaintext block by constructing a chosen block whose XOR with the predicted IV matches the guess and observing the resulting ciphertext, the mechanism behind BEAST (2011). The fix, mandated in TLS 1.1+: a fresh, unpredictable, explicit CSPRNG drawn IV per record.

Workflow: identify the mode's contract (CTR/GCM: strict per key uniqueness, forever; CBC: unpredictability, ideally also uniqueness; CCM: same as GCM with a smaller, more collision sensitive nonce space); identify how many independent writers encrypt under one key (a single instance service with durable state can maintain a monotonic counter safely; a fleet of stateless functions or client side devices can't coordinate one without a shared, consistently persisted sequence source); pick the matching strategy, deterministic persisted counter for a single coordinated writer; random 96 bit CSPRNG nonce for moderate multi writer volume; extended nonce AEAD (XChaCha20 Poly1305, 192 bit) for high volume or uncertain bounds; misuse resistant AEAD (AES GCM SIV, RFC 8452) when uniqueness can't be guaranteed at all, accidental reuse there only leaks "these two messages were identical," not keystream or forgery capability; fresh CSPRNG IV per message for legacy CBC. Verify the message volume ceiling against nonce size (NIST SP 800 38D caps 2 32 encryptions per key for a 96 bit random nonce); decide what happens on key rotation (rotating resets the nonce space cleanly, since the contract is scoped to the (key,nonce) pair, not the nonce alone, this is a legitimate way to buy back headroom).

Pitfalls: restarting a service resets an in memory counter to zero, guaranteeing collision with whatever was encrypted right before restart (fix: persist the counter durably before use); weak or duplicated RNG seeds from cloned VMs/forked processes producing identical "random" nonces (the 2008 Debian OpenSSL PRNG bug, 2013 Android SecureRandom Bitcoin wallet incidents); assuming random nonces are safe regardless of volume (there's a ceiling); confusing "must be unique" with "must be secret" (nonces are ordinarily sent in the clear, that's fine); confusing scope (nonce uniqueness is per key, not global, reuse across different keys is harmless); deriving CBC's IV from prior ciphertext or wire visible state (BEAST); conflating a nonce with a KDF salt (a repeated salt doesn't catastrophically break a KDF the way a repeated GCM nonce breaks GCM, different requirement, don't blur them); and reaching for AES GCM in a topology that structurally can't guarantee uniqueness instead of a misuse resistant mode (if the honest answer to "can we guarantee this nonce is never reused" is "we hope so," that's a design smell, default to AES GCM SIV/AES SIV in genuinely uncoordinated multi writer topologies).

Prove it: Given two AES GCM ciphertexts confirmed encrypted under the same key and nonce, derive exactly what an attacker recovers: (1) establish the shared keystream and state the XOR of plaintexts relationship recovered without the key; (2) apply a crib if available and document what it recovers; (3) derive the tag equation and state it's a polynomial in the single unknown H with attacker computable coefficients; (4) state the forgery consequence precisely, H and the mask recoverable, arbitrary forgery under that nonce, K itself never exposed; (5) write the incident response conclusion, what leaked, what didn't, the remediation (rotate the key, don't just fix the nonce generator).

Level 8, KDFs and Password Hashing.

Capability: Uses a memory hard KDF (argon2/bcrypt/scrypt) for password storage, never a fast general purpose hash.

Concepts in this level's cluster: KDF, salt, rainbow table, work/cost factor, memory hardness, pepper, rehashing on login, argon2/bcrypt/scrypt comparison.

Teaching.

Every other level in this guide has chased speed. Password hashing is the one place that instinct is exactly backwards: if you can check a password in one microsecond, so can an attacker who stole your database, except they're checking billions, with no rate limiter and no permission needed. The password itself is usually weak, so the only thing standing between an attacker and every account is how expensive you made each guess. For integrity hashing, speed is a feature; for password hashing, speed is the vulnerability itself, the job is to be as slow, memory hungry, and parallelism resistant as users will tolerate, and not one bit faster.

A general purpose hash (SHA 256, BLAKE2) is engineered to be fast for integrity checking over large volumes. If password storage is, an attacker who exfiltrates the table takes the hash offline and runs it against wordlists and keyspace on hardware they fully control, no rate limit, no logging, commodity GPU rigs run tens of billions of SHA 256 guesses per second.

A password KDF buys three things a general hash doesn't: deliberate slowness (many internal rounds, a 100,000x to 1,000,000x slowdown per guess vs SHA 256, tunable upward); salting (a random, unique per user value mixed in before hashing, stored alongside); and memory hardness in modern algorithms (each guess must hold a large, hard to shrink RAM block, specifically blunting GPU/ASIC parallelism).

Salt and rainbow tables, precisely. A rainbow table is a precomputed lookup built once, amortizing across every victim in every breach forever, without a salt, one table cracks Yahoo, LinkedIn, and your app alike. A salt breaks that amortization: under different random salts produces completely different digests even for the identical password, so the attacker's precomputed table is worthless, they must brute force each hash individually. Two things salting does not do: it doesn't slow down an individual guess against a known salt (that's the work factor's job), and it doesn't help against a targeted brute force of a specific weak password.

Memory hardness matters more than raw iteration count. CPU bound work factors (bcrypt, PBKDF2) are exactly what GPUs are built to crush, thousands of small cores each grinding through a CPU bound loop in parallel. Memory hard functions require each guess to allocate and repeatedly access a large RAM block (e.g., 64 MB); GPUs have very little fast memory per core, so forcing tens of megabytes per guess collapses parallelism from thousands of simultaneous guesses down to dozens, since RAM, not compute, becomes the bottleneck. A worked illustration: a 24 GB GPU can hold at most 375 concurrent 64 MB guesses, versus millions of concurrent SHA 256 lanes on the same hardware.

The stored hash is one self describing string encoding algorithm, all tuning parameters, salt, and digest (, bcrypt's older format follows the same idea), one opaque string, one DB column, nothing else to manage.

Workflow: on registration/password change, generate via the library's built in fresh random salt (never write your own), feed into the KDF, store the one opaque string, never log the raw password; on login, parse the stored string, recompute with the exact stored parameters, and compare via the library's constant time verify; tune the work factor to your own hardware, targeting roughly 250 500ms per hash, and re benchmark on new hardware (a factor tuned for 2015 silicon is far too cheap in 2026); rehash on login when stored parameters are stale, you can't re hash the whole table at once without plaintexts, so check parameters on every successful login and re hash with current settings if below target, migrating gradually with zero downtime; add a pepper (a secret, stored outside the DB, in an HSM/KMS/app config) only with a real threat model for it, it protects against "DB stolen but not app secrets," a narrower layer on top of salting, never a substitute.

Default choice: argon2id for new systems, combines argon2i's side channel resistance with argon2d's GPU resistance, independently tunable memory/time/parallelism, current OWASP/NIST recommendation. Fall back to bcrypt only when argon2 isn't available on the platform or compliance mandates it, still vastly better than a general hash, just weaker against GPU parallel attackers. Use scrypt only if already standardized on it, rarely a reason to choose it fresh over argon2id today.

Three real breaches make the abstract concrete: LinkedIn 2012, unsalted SHA 1, 6.5M hashes, cracked within days via existing rainbow tables (the textbook case for why salting is non negotiable regardless of hash choice). Adobe 2013, encrypted (not hashed) passwords with 3DES ECB and one shared key; ECB's pattern leakage let analysts visually cluster identical passwords and crack them via accompanying hints (the Level 2 hashing vs encryption distinction, ignored at scale). Ashley Madison 2015, bcrypt done right in the primary path, undone by a legacy fallback storing a weakly hashed (unsalted MD5 based) token from the same password for backward compatibility, cracked first and exposing millions of passwords anyway, audit every code path that touches the password, not just the one you remember writing.

Other pitfalls: SHA256/ with no salt/iteration (same day fix, not a backlog item); rolling your own salt scheme (a single static "secret" salt shared across all users is one rainbow table away from useless, salts must be per user and random); silently truncating bcrypt's 72 byte input (extremely long passphrases collide down to the same hash); choosing PBKDF2/bcrypt over argon2 without a compliance reason (both are CPU hard only, conceding ground to GPU/ASIC cracking); a work factor tuned once and never revisited; comparing hashes with instead of the library's constant time compare; treating a pepper stored in the same DB as the hashes as protection (zero value if that DB is what's stolen); no rate limiting at the API layer (KDFs slow individual guesses but an unthrottled login endpoint still permits large online guessing campaigns, a complementary control, not an alternative); and blocking the event loop with synchronous hashing under load in single threaded runtimes.

Prove it: Benchmark attacker throughput for versus on identical hardware, extrapolate to exhaustive search of an 8 character keyspace, and write the one paragraph conclusion, the order of magnitude slowdown, and why it's an even larger real world gap once GPUs (not just your benchmark CPU) enter the picture.

Level 9, Digital Signatures and PKI Basics.

Capability: Can trace and validate a certificate/trust chain, not just check "signature valid."

Concepts in this level's cluster: sign/verify direction, non repudiation, RSA vs ECDSA vs Ed25519, certificate (X.509), certificate authority, intermediate CA, root CA/trust anchor, trust store, chain of trust/path validation, CRL/OCSP/OCSP stapling, SAN, basicConstraints, Key Usage/EKU.

Teaching.

A notarized document is trustworthy not because the ink is hard to forge, but because you trust the notary, and the notary because a licensing board vouches for them, and the board because the state charters it, trust bottoms out in an institution accepted without further proof. Digital signatures work the same way, with an upgrade: the "seal" is mathematically bound to the exact bytes, change one bit and the signature no longer verifies, no exceptions. That's the integrity half. The authenticity half is separate: the signature proves someone holding a specific private key produced it. Whether that someone is who they claim is a completely different question, PKI's job.

This is the split that trips people up: cryptographic validity (did the math check out?) and trust validity (should I believe the identity claim?) are independent axes. A signature can be mathematically perfect and still worthless, self signed, expired, wrong purpose, or signed by a key stolen last week.

Both RSA and ECDSA follow the same shape: hash the message (never sign raw bytes, for size/speed, since signing operates on fixed size numbers, and for security against existential forgery, since textbook RSA's malleability is destroyed by hashing first with proper padding). Sign the hash with the private key; verify by recomputing the hash and checking the signature against it with the public key. The private key is the only thing that can produce a valid signature; the public key is the only thing needed to check one, the mirror image of asymmetric encryption (Level 4), where anyone encrypts with the public key and only the private key holder decrypts. Contrast with HMAC (Level 5): HMAC also proves integrity+authenticity, but the same key produces and checks the tag, so anyone who can verify can also forge. Signatures use different keys for the two operations, giving non repudiation, the signer can't credibly claim someone else produced it, since only they hold the private key.

RSA vs ECDSA: RSA's security rests on factoring difficulty; signatures are deterministic once padding is fixed (PKCSnumber 1 v1.5 or the safer PSS), large (2048 bit key becomes 256 byte signature). ECDSA works over elliptic curve points and requires a fresh random nonce for every signature, reuse that nonce across two signatures, or leak even a few bits, and the private key is recoverable through simple algebra (exactly the Level 7 nonce reuse failure generalized to signing math; this leaked Sony's PS3 signing key in 2010 via a fixed nonce). Ed25519 removes the nonce reuse footgun entirely by deriving the nonce deterministically from message and private key.

What a certificate actually is: a signed statement, "I, the issuer, assert that public key PK belongs to subject, signed with the issuer's private key", plus metadata (validity window, allowed uses, whether it can issue further certs). The recursive trick: the issuer's identity is itself proven by another certificate, signed by its issuer, up to a certificate that is self signed and trusted by fiat, the trust anchor (root CA), pre installed in an OS/browser trust store through an out of band audited process. Trust in a root is a policy decision, not a cryptographic proof.

A typical TLS connection presents leaf (signed by the intermediate's private key) becomes intermediate CA (signed by the root's private key) becomes root CA (self signed, held only as a trust store entry). Walking the chain leaf becomes root asks, at every hop, both a cryptographic check (does the parent's public key correctly verify the child's signature?) and policy checks (validity window, is the parent actually authorized to issue certs, does the parent's key usage permit cert signing, revocation status). The walk succeeds only when it reaches something already present, byte for byte, in the local trust store, a self signed cert not in the trust store is just an unverified claim, not an anchor.

Trust bottoms out where the chain reaches a byte identical copy already sitting in the local trust store, that's a policy decision, not a cryptographic proof.

Revocation is the weakest link in practice. CRLs don't scale (can run to megabytes, fetched lazily or not at all). Live OCSP leaks browsing history and adds latency, so many clients soft fail, treat an unreachable OCSP responder as "good" rather than blocking, which an on path attacker who blocks OCSP traffic can exploit to disable revocation checking entirely. OCSP stapling fixes both: the server periodically fetches a signed, timestamped "still good" response and attaches it to the handshake, no live third party call needed; must staple hard fails if no staple is present. The industry's longer term answer is short lived certificates (90 day or shorter), if a cert expires in days, revocation infrastructure matters far less because compromise windows close naturally. None of this shows up as "signature failed" when skipped, the chain still verifies, the padlock still shows green.

Prove it: Pull a real HTTPS site's chain via, extract Subject/Issuer/validity/basicConstraints/Key Usage/SAN for each certificate, and draw an annotated three tier diagram (leaf becomes intermediate becomes root) labeling exactly which check each arrow represents, signature verification, validity window, CA authorization, revocation status, hostname/SAN match, EKU purpose match, and the terminal "byte identical copy in trust store" check on the root, which is why it's trusted rather than a signature proof.

Pitfalls to run through before saying "the cert is fine": expired or not yet valid certs (math was valid when issued, expiry is a policy field checked separately); a self signed leaf presented as CA trusted (internally consistent signature, proves nothing about identity); wrong purpose/EKU mismatch (an email or code signing cert used to authenticate a TLS server, signature valid, cert simply never authorized for that use); revoked certs where the client soft failed or skipped the check; a missing intermediate causing inconsistent client behavior; hostname/SAN mismatch (a classic MITM enabler if checked against the deprecated CN instead of SAN); weak signature algorithms (the 2012 Flame malware forged a valid looking Microsoft code signing cert via an MD5 collision, the chain "verified"); a compromised private key whose cert isn't yet revoked (authenticity ≠ current trustworthiness); basicConstraints/pathlen abuse letting a non CA intermediate mint further certs if a client skips that check; algorithm confusion attacks structurally identical to Level 5's JWT alg bug; and stale certificate pinning breaking connectivity app wide on a legitimate rotation. The one sentence version: signature validity answers "was this exact bytes untouched and produced by this exact key" and nothing else, every other question (still trusted? authorized for this purpose? right name? still current?) is a separate check a lazy verifier can skip while still printing "valid."

Level 10, Choosing What to Use, Not Rolling Your Own.

Capability: Defaults to vetted libraries over hand rolled implementations, and designs key management appropriate to the threat model, the capstone that folds in envelope encryption/key rotation and the full misuse anti pattern catalog.

Concepts in this level's cluster: the guarantee becomes shape becomes primitive diagnostic procedure, vetted library criteria, envelope encryption, DEK/KEK, KMS, key rotation, blast radius, and the misuse anti pattern catalog (hardcoded keys, ECB by default, reused nonces, custom cipher constructions, padding oracle prone errors, general hash as password KDF, skipped verification).

Teaching.

Nobody in a hospital synthesizes their own antibiotics, pharmacology is too easy to get subtly wrong, and the failure mode is a dead patient. Instead there's a formulary: a short list of drugs studied by thousands of people over decades, dispensed against known contraindications. The doctor's skill is diagnosis and selection, not chemistry. Applied cryptography engineering works the same way. By this level you know what confidentiality, integrity, authenticity, AEAD, KDFs, and signatures are (Levels 1 9). The skill this level teaches is the one that actually shows up in review and postmortems: given a real feature, can you diagnose which guarantees it needs, and can you resist writing any cryptographic logic yourself? Nearly every famous crypto breach of the last 25 years, WEP, Adobe's password vault, POODLE, Juniper's backdoored RNG, Uber's leaked keys, was not a failure of math; it was a team that invented something instead of using the formulary, or used the formulary wrong.

Every cryptographic decision reduces to three questions in order: (1) what guarantee(s) does this data actually need (Level 1); (2) what's the trust/key distribution shape, do both parties already share a secret, or not (Level 4); (3) given (1) and (2), which primitive family solves this, and which single high level vetted library call implements it with safe defaults? "Vetted" has a specific meaning: public cryptographic review or paid audit, safe defaults rather than exposed footguns, active maintenance with a CVE track record, and wide enough deployment that mistakes get found by the community, not your customers, libsodium, Google Tink, BoringSSL, and platform/cloud KMS SDKs clear that bar; code you wrote last sprint has exactly one reviewer, and crypto bugs are famous for looking correct to their author.

The decision table to internalize: confidentiality+integrity of data at rest/in transit with a shared secret becomes AEAD (AES 256 GCM/ChaCha20 Poly1305). Integrity/authenticity of a message where both sides share a secret becomes HMAC SHA256. Authenticity+non repudiation with no shared secret becomes digital signature (Ed25519/ECDSA P 256). Key exchange with no prior secret becomes X25519/ECDH or sealed box public key encryption. Deriving a strong key from a password becomes argon2id. Deriving a key from an already high entropy secret becomes HKDF. Verifying a third party's identity becomes the TLS library's built in chain verifier, never hand written chain walking.

Key management is a design discipline, not an afterthought, the concept this level folds in explicitly. The standard pattern is envelope encryption: a per object Data Encryption Key (DEK) encrypts the actual payload; a Key Encryption Key (KEK) held in a KMS/HSM encrypts the DEK. This bounds blast radius, compromising one DEK exposes one object, not the whole corpus, and simplifies rotation, since rotating the KEK only requires re wrapping small DEKs, never re encrypting every object. A full design procedure: name the guarantees; locate the data (at rest, in transit, in use, each has a different default toolset); determine the key distribution shape; map guarantee+shape to a primitive via the table above; pick the highest level API available (a library's "just encrypt this" call over hand assembled cipher+mode+MAC); design key management (envelope encryption, KMS backed) before writing code; define the nonce/IV strategy explicitly in writing (Level 7); state what "verified" means end to end if signatures/certs are involved, trust anchor, chain depth, expiry, revocation, or an explicit decision to skip it and why; and state the threat model boundary explicitly, what this design does not protect against (e.g., "does not protect against a compromised app server with live KMS decrypt grants"). Nearly every postmortem includes a line like "we assumed encryption at rest protected against X, but X was never in scope", say it up front instead.

The misuse anti pattern catalog, the recurring, real postmortem list: Hardcoded or committed keys, pasted into source/config "just for now"; bots scan public GitHub for key patterns continuously, and leaked credentials are typically found and used within minutes. Fix: keys live in a secrets manager/KMS from day one, with secret scanning pre commit/pre push hooks. ECB used because it's the library default, Adobe's 2013 breach encrypted 150M passwords with ECB mode 3DES instead of hashing at all; ECB's pattern preservation let researchers cluster identical passwords from ciphertext alone. Fix: use AEAD, which removes "pick a mode" as a decision. Deterministic or reused nonces/IVs, WEP's 24 bit RC4 IV repeated within hours on a busy network, recoverable with tools like aircrack ng in minutes; the standard cautionary tale for "don't invent your own protocol, and don't get nonce uniqueness wrong." Custom cipher constructions and homebrew protocols, DVD's CSS used a proprietary, never reviewed cipher with a 40 bit effective keyspace, broken within days once anyone reverse engineered it ("nobody outside our team has seen this" is not the same as secure); Juniper's ScreenOS shipped Dual EC DRBG, a suspected backdoored RNG, plus unauthorized constant modifications letting an unknown party silently decrypt VPN traffic for years, not even "we wrote our own cipher," just "we trusted an unvetted randomness source." Padding oracle prone error messages, distinguishable errors or timing between "tag mismatch" and "padding malformed" let an attacker decrypt byte by byte without the key (exactly how POODLE and the ASP.NET MS10 070 vulnerability worked); the fix is structural, AEAD authenticates before ever unpadding, so bad ciphertext fails one check instead of exposing multiple distinguishable paths; where manual handling is unavoidable, return one generic error regardless of internal reason. Treating a general purpose hash as a password KDF, truncated

Prove it: Write a short design doc for a real feature, "encrypt user documents at rest, let users share links to specific documents with other users who share no prior secret with the owner." Name the guarantees needed; state the threat model boundary explicitly (in scope: object storage leak, link enumeration; out of scope: a compromised app server with live KMS grants, say so, don't discover it in a postmortem); fill in the primitive selection table (AES 256 GCM per document, envelope encrypted DEK/KEK via KMS, random 96 bit nonce per encryption, a random unguessable link token mapped server side to a time boxed grant rather than embedding key material in the URL); state the key rotation plan (KEK rotated automatically, DEKs generated fresh per document and discarded from memory after use); and list the anti patterns explicitly avoided (no hardcoded keys, no ECB, no reused nonces, no custom composition, no padding oracle shaped errors).

Glossary.

Confidentiality, the guarantee that only authorized parties can read data; provided by encryption.

Integrity, the guarantee that data hasn't been altered, accidentally or deliberately; provided by hashes (accidental) or MACs/signatures (deliberate).

Authenticity, the guarantee that data genuinely originated from the claimed source; provided by MACs (shared secret) or digital signatures (asymmetric).

Hashing, a one way function mapping input of any size to a fixed size digest; no key, not reversible.

Encryption, a reversible transformation of plaintext to ciphertext using a key.

Digital signature, an asymmetric construction where a private key signs data and the corresponding public key verifies it, proving origin and integrity without confidentiality.

Symmetric key, a single secret key used for both encryption/decryption or MAC generation/verification.

Asymmetric key (public/private pair), a mathematically linked keypair where operations with one can only be undone/verified with the other.

MAC (message authentication code), a short keyed tag proving both integrity and authenticity.

HMAC, the standard, well vetted MAC construction wrapping a hash function, resistant to length extension.

KDF (key derivation function), derives keys from a lower entropy input, often intentionally slow/memory hard.

Salt, random data mixed into a hash/KDF input per record, defeating precomputed rainbow table attacks.

Nonce, "number used once"; must never repeat under the same key for a given mode; reuse leaks plaintext or enables forgery depending on the mode.

IV (initialization vector), the CBC family input ensuring identical plaintexts produce different ciphertexts; requirements vary by mode (uniqueness vs. unpredictability).

AEAD (authenticated encryption with associated data), a construction (AES GCM, ChaCha20 Poly1305) providing confidentiality and integrity/authenticity in one call, plus authenticated (unencrypted) associated data.

Block cipher mode (ECB/CBC/CTR/GCM), the algorithm governing how a block cipher applies across data longer than one block; ECB leaks structure and is disqualified.

argon2, a modern memory hard password hashing function, Password Hashing Competition winner.

bcrypt, a widely deployed, adaptive, tunable password hashing function, older than argon2 but still acceptable at sufficient cost.

PKI (public key infrastructure), the system of CAs, certificates, and trust anchors letting a party verify a public key's claimed ownership.

Certificate chain, the sequence of certificates from a leaf up through intermediates to a trusted root, each link signed by the next.

Padding oracle attack, an attack exploiting distinguishable padding validity signals (error or timing) to decrypt ciphertext byte by byte without the key.

Envelope encryption, a data key (DEK) encrypts data; that DEK is itself wrapped by a master key (KEK), often KMS held, bounding exposure and simplifying rotation.

Forward secrecy, compromise of a long term key doesn't expose past session keys, because those were derived from discarded ephemeral values.

ChaCha20 Poly1305, an AEAD combining the ChaCha20 stream cipher with the Poly1305 MAC, a fast software friendly alternative to AES GCM.

Constant time comparison, a comparison routine taking the same time regardless of where/whether inputs differ, closing timing side channels.

Key rotation, periodically replacing keys to limit exposure and contain blast radius.

Rainbow table, a precomputed table mapping likely plaintexts to their hash outputs, defeated by salting.

Length extension attack, exploiting exposed Merkle, Damgård internal state to compute without knowing the secret; the reason naive MACs are broken and HMAC exists.

Cryptographic doom principle, Moxie Marlinspike's rule: performing any operation on a message before verifying its MAC leads to doom (the ordering argument behind encrypt then MAC and AEAD).

Ephemeral key, a keypair generated fresh per session/exchange and discarded, the mechanism behind forward secrecy (the "E" in DHE/ECDHE).

Discrete logarithm problem, the hardness assumption underlying Diffie Hellman/ECDH.

Non repudiation, the property (signatures have it, MACs lack it) that a third party can verify who specifically produced a piece of data.

Trust anchor / root CA, a self signed certificate trusted by policy (pre installed in a trust store), not by a signature check.

CRL / OCSP / OCSP stapling, mechanisms for checking whether a certificate has been revoked since issuance, ranging from a periodically published list to a live per certificate check to a server attached pre fetched proof.

Forbidden attack (Joux), the 2006 result that reusing a GCM nonce leaks the authentication subkey, enabling forgery of arbitrary future ciphertexts under that key.

Misuse resistant AEAD (MRAE), a construction (AES GCM SIV, AES SIV) engineered so accidental nonce reuse degrades gracefully instead of catastrophically.

DEK / KEK, Data Encryption Key (encrypts payload) / Key Encryption Key (encrypts the DEK, typically KMS held).


Part 5. Three Guarantees.

L01, The Three Guarantees.

One line: Confidentiality, integrity, and authenticity are separate properties, no single primitive gives you all three for free.

Intuition.

Picture a sealed envelope pushed through your mail slot. If the envelope is opaque, nobody walking by can read what's inside, that's confidentiality. If the envelope arrives torn open and taped shut, you know it was tampered with, that's integrity. If the envelope has no return address, no signature, no seal, and no postmark you can verify, you genuinely cannot say who sent it, that's the absence of authenticity.

Now here's the trap most engineers fall into: they seal the envelope (encrypt the data), see that it arrived, and mentally check the box for "secure." But an opaque envelope tells you nothing about who put it in your mailbox. Anyone with access to the mail slot could have dropped one in, including an attacker who intercepted a real envelope, swapped the contents, and re sealed it in a different opaque wrapper. Encryption alone answers "can a bystander read this?" It does not answer "did this come from who I think it came from?" or "was this modified in transit?"

This is the single most common root cause of real world cryptographic vulnerabilities: treating "encrypted" as a synonym for "secure," when encryption is one tool that solves exactly one of three independent problems.

What's actually happening.

There are three distinct guarantees a cryptographic system can provide, and you must reason about each one separately, every time, for every piece of data you touch:

Confidentiality, only authorized parties can read the data. The threat model is an eavesdropper: someone who can observe the ciphertext (on the wire, on disk, in a database dump) but should learn nothing about the plaintext from it. The primitive family that buys you this is encryption, symmetric (AES) or asymmetric (RSA, ECC). Encryption is reversible: someone with the right key can turn ciphertext back into plaintext. That reversibility is the whole point, and it's also why encryption alone says nothing about who holds the key or whether the ciphertext was altered.

Integrity, the data has not been modified, whether by an attacker or by corruption in transit. The threat model is a tamperer: someone who can intercept and modify the message (or the storage medium can suffer bit rot) and you need to detect it, even if they can't read the plaintext. The primitive families here are hashes (for detecting accidental corruption, checksums, file integrity) and MACs (for detecting deliberate, keyed tampering). A hash alone (like a bare SHA 256 digest published next to a file) protects against corruption but not against a deliberate attacker, because anyone can recompute a new hash for a new, tampered file. You need a keyed integrity check, a MAC, to make that attack computationally infeasible without knowing the secret.

Authenticity, the data actually came from who it claims to have come from, and (usually bundled with integrity) that it wasn't altered after they produced it. The threat model is an impersonator: someone who can inject their own message and have the receiver believe it originated from a trusted party. The primitive families are MACs (symmetric, proves "someone who shares this secret key produced this," good enough when both parties already trust each other and share a key) and digital signatures (asymmetric, proves "the holder of this specific private key produced this," verifiable by anyone with the public key, without needing to trust the verifier with any secret).

Each guarantee answers a different attacker capability, and each is bought by a different primitive family, none of them substitute for each other.

The critical insight that trips people up: these three guarantees are orthogonal. You can have any one without the others:
Confidentiality without integrity/authenticity: raw AES CBC or AES CTR encryption with no MAC. An attacker who can't read the plaintext can still flip bits in the ciphertext and cause predictable, exploitable changes in the decrypted plaintext (this is exactly how padding oracle and bit flipping attacks work).
Integrity without confidentiality: a plaintext message with a SHA 256 hash published alongside it. Anyone can read it, but tampering is detectable (against non malicious corruption only, see above).
Authenticity without confidentiality: a digitally signed press release. Everyone can read it, that's the point, but you can cryptographically prove it came from the claimed signer and wasn't altered.
Integrity + authenticity without confidentiality: an HMAC over a plaintext API request. Anyone can read the payload, but the receiver knows it came from someone holding the shared key and wasn't tampered with in transit.

"It's encrypted" tells you nothing about the last two rows. This is why AEAD (L06) exists as a named category, it's specifically the primitive family built to stop engineers from reaching for encryption alone and silently dropping integrity and authenticity on the floor.

The workflow.

When you're deciding how to protect a piece of data, work through these questions in order, don't skip to "what algorithm should I use," start with "what am I actually defending against":
Who is the threat actor, and what can they observe or control? Can they read the channel/storage (need confidentiality)? Can they write to it (need integrity)? Can they inject fabricated messages and try to pass them off as legitimate (need authenticity)?
For each guarantee you need, is it actually needed, or assumed? Don't default to "encrypt everything", a public release note doesn't need confidentiality, it needs authenticity. Don't default to "hash everything", a low entropy secret like a password needs a KDF (L08), not a general purpose hash.
Pick primitives per guarantee, then check for a combined primitive. If you need confidentiality AND integrity AND authenticity together (the common case for "encrypt this data"), don't compose three separate primitives by hand, use an AEAD cipher (AES GCM, ChaCha20 Poly1305) that bundles all three correctly. Hand rolled composition (encrypt and MAC, MAC then encrypt, encrypt then MAC with mismatched keys) is a well documented source of vulnerabilities, see L06.
Verify the guarantee is checked, not just computed. A MAC or signature that's generated but never verified on the receiving end provides nothing. This sounds too obvious to state, but "we compute a checksum" and "we reject the message if the checksum doesn't match" are different lines of code, and the second one is the one that matters.
Name the guarantees explicitly in code review and design docs. "We encrypt session cookies" is not a complete sentence. "We encrypt session cookies with AES 256 GCM, which gives us confidentiality (the user's session data isn't readable) and integrity/authenticity (the cookie can't be forged or tampered with client side)" is.

Skipping straight to "pick an algorithm" is the mistake, the workflow only works if each step gates the next.

Produce the artifact.

Fill in the decision matrix below: for each scenario, mark which guarantee(s) are actually needed (not "which would be nice to have") and name the primitive family that provides it. This is the artifact, do this exercise for real before reading the answer key that follows.

Answer key:

Notice the pattern: every single scenario needs integrity and authenticity. Confidentiality is the one that's actually optional and scenario dependent. This is the opposite of how most engineers instinctively rank the three, "encrypted" feels like the default virtuous state, when in practice, unauthenticated data is the far more common and far more exploitable gap.

Pitfalls.
"It's HTTPS, so it's authenticated end to end." TLS authenticates the connection to the server, not the content of a payload flowing through multiple hops (e.g., a webhook relayed through a queue, or a JWT passed between microservices after TLS terminates at a load balancer). Don't assume transport layer authenticity substitutes for payload layer authenticity once the data leaves the wire.
"We hash it, so it's tamper proof." A bare hash (MD5, SHA 256) with no key protects against accidental corruption only. An attacker who can modify the data can trivially recompute a matching hash. This is the difference between a checksum and a MAC, conflating them is one of the most common mistakes in the field. See L05.
Encrypting without authenticating ("encrypt and pray"). Raw AES CBC/CTR with no MAC lets an attacker who can't read the plaintext still manipulate it, bit flipping attacks against CTR mode, padding oracle attacks against CBC. Confidentiality with zero integrity is often worse than no encryption at all, because it creates false confidence. Always pair encryption with a MAC, or better, use AEAD outright (L06).
Treating a MAC's key holder as "the" authenticated identity. A MAC proves "someone who has this shared secret produced this", if three services share one HMAC key, you cannot distinguish which of the three sent a given message. If you need to know which party among many, you need per party keys or asymmetric signatures, not one shared MAC secret.
Assuming signature verification implies the signer is trustworthy. A valid signature only proves the message wasn't altered and came from the holder of that private key. It says nothing about whether that key should be trusted, that's a PKI / trust anchor question (L09), a separate layer on top of the cryptographic guarantee.
Conflating "encrypted at rest" with "protected from insiders." If the application server holds both the ciphertext and the key (common in naive at rest encryption), an attacker who compromises the app server gets both, confidentiality bought you nothing against that threat model. Ask "confidentiality from whom?", the answer changes the design (see envelope encryption, L11).

Terms used.
Confidentiality, the guarantee that only authorized parties can read data; provided by encryption.
Integrity, the guarantee that data has not been altered, accidentally or deliberately; provided by hashes (accidental) or MACs/signatures (deliberate, adversarial).
Authenticity, the guarantee that data genuinely originated from the claimed source; provided by MACs (shared secret, symmetric trust) or digital signatures (asymmetric, verifiable by anyone trust).
Primitive, a low level cryptographic building block (a hash function, a cipher, a MAC construction) that provides one specific guarantee when used correctly.
Encryption, a reversible transformation of plaintext to ciphertext using a key; provides confidentiality only, by itself.
MAC (Message Authentication Code), a keyed, fixed size tag computed over a message; provides integrity + authenticity to anyone holding the shared key.
Digital signature, an asymmetric construction where a private key produces a signature that anyone holding the corresponding public key can verify; provides integrity + authenticity without sharing a secret.
Threat model, an explicit statement of what an attacker can observe, control, or do, used to decide which guarantees actually matter for a given scenario.
AEAD (Authenticated Encryption with Associated Data), a primitive family that bundles confidentiality, integrity, and authenticity into a single, correctly composed construction (full treatment in L06).

Going deeper.
This lesson is the map; the rest of the guide is the territory. L02 sharpens the distinction between hashing, encryption, and signing as concrete mechanisms. L05 and L06 show how integrity/authenticity and confidentiality get combined correctly (and how they get combined incorrectly when engineers hand roll it).
Read the original Cryptographic Doom Principle (Moxie Marlinspike): if you must perform any cryptographic operation before verifying the MAC on a message, you have almost certainly introduced a vulnerability. It's the sharpest concrete illustration of why "authenticate first, then decrypt" ordering matters, a direct consequence of treating these three guarantees as separate, sequenced checks rather than one blob called "crypto."
Cross reference./owasp top 10/ index.md, several OWASP Top 10 categories (Cryptographic Failures, Broken Authentication) are, at root, failures to correctly separate or compose these three guarantees.
Cross reference./web auth/ index.md for how session tokens and cookies apply this matrix in practice (scenario 3 above).
Cross reference./secrets management/ index.md for how key custody changes who a given guarantee actually protects you from (the "confidentiality from whom?" pitfall above).
Next lesson./L02 hashing vs encryption vs signing.md, breaks down the three mechanism families named here into their concrete properties, reversibility, and correct use cases.


Part 6. Hashing Vs Encryption Vs Signing.

L02, Hashing vs Encryption vs Signing.

Intuition.

Three cryptographic primitives get reached for constantly, and they get swapped for each other constantly too, which is where most of the damage happens. Think of them as three different physical objects:
Hashing is a paper shredder. You feed something in, you get confetti out, and there's no way to feed the confetti back in and get the original document. The shredder is also deterministic and public, anyone can buy the same shredder and shred the same document to check the confetti matches. Nobody needs a key to operate it.
Encryption is a locked box with a key. Whatever you put in comes back out, unchanged, provided you have the right key. It's explicitly designed to be reversible, that's the entire point. Lose the key and the box is now indistinguishable from garbage; that's a feature, not a bug.
Signing is a wax seal pressed with your personal signet ring. Anyone in the world can look at the seal and confirm "yes, this came from the ring holder and nobody tampered with the wax after it was pressed", but they can't press that seal themselves, because only you hold the ring. Signing doesn't hide anything (the letter under the seal is still readable); it proves origin and integrity.

The bug pattern that recurs across every codebase you'll ever review: someone needed the shredder and reached for the locked box (or vice versa), because both "sound like" security. They're not interchangeable, and the direction of the mistake tends to be catastrophic rather than cosmetic, it's usually the difference between "attacker learns nothing" and "attacker owns every account."

What's actually happening.

Pin down what each primitive mathematically guarantees, because "it looks secure" is not a spec.

Hashing. One way, deterministic, fixed size output regardless of input size, and any single bit change in x should scramble y completely (the avalanche effect). There is no key. There is no "decrypt." Given y, recovering x should be computationally infeasible, not because of a locked door, but because the function genuinely throws information away (a 4 GB file hashes down to 32 bytes; that's lossy by construction). Hash functions buy you integrity: "has this data changed since I last saw it?" They do NOT buy you confidentiality on their own, because anyone can compute for any guess of x and compare, which is exactly the attack that sinks naive password hashing (more on that below, and fully in L08).

Encryption. Reversible, and reversible specifically by whoever holds k. This is where symmetric and asymmetric fork:
Symmetric (AES, ChaCha20): same key encrypts and decrypts. Fast, but both parties need the same secret, which creates a key distribution problem (L03, L04).
Asymmetric (RSA, ECC): two mathematically linked keys. In an encryption context, encrypt with the public key, decrypt with the private key, anyone can lock the box, only the keyholder can open it. That's confidentiality flowing toward the key owner.

Signing, this is the one people get backwards most often, because it inverts the asymmetric key roles. Signing is and. Here you sign with the private key and verify with the public key, the exact opposite direction from asymmetric encryption. Why the flip? Because encryption's job is "only the intended recipient can read this" (so you lock with something public, unlock with something only they have), while signing's job is "only the claimed sender could have produced this" (so you stamp with something only you have, and let everyone check it with something public). Same keypair mechanics, opposite direction of use, because the guarantee being purchased is opposite: confidentiality toward one party vs. authenticity from one party.

Encryption restricts the read side (only the private key holder decrypts); signing restricts the write side (only the private key holder signs), mirror images of each other.

A useful table, because this is the thing to internalize cold:

Note the pattern: hashing has zero keys because it isn't trying to restrict anyone, it's a public, repeatable check. Encryption restricts reading. Signing restricts producing. If you remember nothing else, remember that signing restricts the write side and opens the read/verify side to everyone, which is precisely backwards from what your intuition says "a secret key" should do, and precisely why this is the most commonly botched of the three in interviews and in real code.

The workflow.

A repeatable way to pick the right primitive when you're staring at a requirement:
Ask what property you actually need. Say it out loud in guarantee language, not primitive language: "nobody should be able to read this in transit" (confidentiality becomes encryption), "I need to detect if this file was tampered with" (integrity becomes hash or MAC), "I need to prove this message really came from Alice" (authenticity becomes signature or MAC).
Ask whether you ever need the original value back. If yes, under any circumstance, you must reverse it, hashing is disqualified outright. This single question kills the "encrypt with a hash" bug before it's written. Passwords: no, you never need the plaintext back, you only need to compare, hash (properly, see L08). Credit card numbers for a "last 4 digits" display feature where support needs full recovery for a legitimate business reason: yes, reversible, encrypt.
Ask whether the party checking is the same party who created it, or a third party who needs proof of origin. If it's "did I (or anyone with a shared secret) produce this," a MAC/HMAC is often sufficient and cheaper (L05). If it's "can an outside party who never talked to me before verify this came from me," you need asymmetric signing plus a way to trust the public key (a certificate, L09).
Ask who holds which key, and in which direction data needs to flow. Draw it: box arrow for encryption (lock with A, unlock with B), seal arrow for signing (stamp with A, check with B). If your diagram has the private key on the "everyone can do this" side, you've built it backwards.
Never combine primitives ad hoc. "I'll hash it then XOR it then base64 it" is not a threat model, it's superstition. Reach for a named, reviewed construction (AEAD for confidentiality+integrity together, HMAC for a keyed integrity/authenticity check, a standard signature scheme). This is the seed of L10.

Two questions, "get it back?" and "who's checking?", route you to hash, encryption, MAC, or signature; skipping either question is how the bug class in this lesson gets written.

Produce the artifact.

Below are three vulnerable vs fixed snippets, annotated. This is the artifact: an annotated code review identifying where a hash was used where encryption/MAC was needed, or vice versa, plus the concrete fix and why it's the fix (not just "use bcrypt").

Snippet 1, "Encrypting" a password instead of hashing it (and the inverse mistake, hashing something that needed to be reversible).

Why this is broken: two compounding mistakes. First, the design mistake, a password only ever needs to be compared, never retrieved. Reaching for encryption here means the plaintext of every user's password is recoverable by anyone who steals SECRET KEY, which sits in the same codebase/config as the ciphertexts. A single key leak (a, a misconfigured S3 bucket, a compromised CI runner) decrypts every password in the database instantly, no cracking required. Second mistake stacked on top: ECB mode with truncated/padded fixed length blocks means identical passwords produce identical ciphertext, so an attacker doesn't even need the key to see which users share a password.

Why this is the fix: Argon2 is a one way KDF (L08), there is no key to steal that unlocks every password at once, because there's no lock at all, only a slow, salted, memory hard fingerprint. A database leak forces attackers into per password brute force, and the "memory hard" cost makes that brute force expensive even on GPUs/ASICs. The salt (baked into the output string) also kills the "identical inputs, identical outputs" leak that ECB had.

Snippet 2, Hashing a message when authenticity, not just integrity, was required.

Why this is broken: the developer wanted "prove this request wasn't tampered with and really came from our client," but a plain hash proves neither. sha256 takes no key, so an attacker intercepting or forging a request just recomputes themselves and swaps in a new checksum that verifies perfectly. This is the classic "I used a hash where I needed authenticity" bug, the hash does detect accidental corruption (integrity against noise), but it does nothing against a deliberate adversary who can run the same public function you can.

Why this is the fix: HMAC (L05) folds a secret key into the hash construction, so producing a valid mac requires the key, an attacker who can read/modify the message in flight still can't forge a matching tag without SHARED SECRET. Note the second, smaller fix riding along: the comparison uses timingSafeEqual instead of, because a naive string comparison short circuits on the first mismatched byte and leaks timing information an attacker can use to guess the correct MAC byte by byte. That's a real, exploitable side channel, not theoretical paranoia, it's the same class of bug as the padding oracle attacks covered in L10.

Snippet 3, Verifying with the wrong key: signature verification built like decryption.

Why this is broken: this ships the private key inside the client application (a desktop license checker) so it can "decrypt" the signature, but that private key is now sitting in every user's install directory, extractable with a decompiler in minutes. Once it leaks, anyone can sign (not just verify) arbitrary license files, because signing and "RSA decrypt" are mechanically similar operations. The developer reused encryption's key direction (encrypt public/decrypt private) for a task that needed signing's key direction (sign private/verify public), and shipped the wrong half of the keypair to every user's machine. This is the "backwards from intuition" trap called out in the Intuition section, landing exactly where it does the most damage: server side secrets ending up in client side binaries.

Why this is the fix: verifyLicense now ships only serverPublicKey to clients, the thing that's safe to distribute, because possessing it only lets you check signatures, not create them. The private key stays server side in issueLicense, used exactly once per license grant, and is never bundled into anything an end user's machine can decompile. This restores the correct asymmetry: sign with private (restricted), verify with public (open to everyone), the opposite direction of "encrypt with public, decrypt with private," and the exact distinction this lesson exists to drill in.

Artifact summary table (what a reviewer should produce for each finding):

Pitfalls.
"Encrypting" a password, the single most common instance of this bug class; see Snippet 1. If you can imagine ever needing the plaintext back, you've disqualified hashing; if you can't imagine ever needing it back, you've disqualified encryption. There is no third option where you "sort of" need it back, pick one.
with no salt, no key stretching, a hash alone is not a password hash. It's fast by design (hashing needs to be fast for file integrity use cases), which is exactly wrong for password storage, where you want it slow to blunt brute force. This is L08's whole subject; flag it here as the pitfall, fix it there.
Using a plain hash to "sign" something, published alongside the message proves nothing about origin, because anyone can compute H on anything. This is only integrity against corruption, not authenticity against forgery. Needs a key: HMAC (symmetric, shared secret) or a real signature (asymmetric, keypair).
Verifying a signature by "decrypting" it with the public key using generic RSA decrypt, even when someone gets the direction right (public key on the verify side), reimplementing verification as raw RSA operations instead of using the language's Signature/Verify API skips padding and hash comparison steps that prevent forgery (Bleichenbacher style attacks). Always use the dedicated signature API, never hand roll RSA math for this.
Reusing an encryption keypair for signing, or vice versa, some algorithms (raw RSA) are flexible enough to let you do both, but mixing purposes on one keypair creates cross protocol attacks where a valid signature can sometimes be replayed as a valid decryption oracle input. Generate separate keypairs for separate purposes.
Comparing hashes/HMACs with or, as in Snippet 2, non constant time comparison of secret derived values leaks timing information. Always use a constant time comparison function for MACs, signatures, and any secret derived digest comparison.
Assuming "asymmetric" always means "encryption", asymmetric cryptography covers both encryption (RSA OAEP, ECIES) and signing (RSA PSS, ECDSA, Ed25519), and the key direction flips between the two. Don't let "it uses a public/private keypair" be the end of the analysis, ask which operation is happening.
Rolling a custom "encrypt then hash" scheme instead of using AEAD, piecing hashing and encryption together by hand is exactly the anti pattern L10 targets; it's easy to get the order wrong (hash then encrypt is not the same security property as encrypt then MAC) and easy to skip binding the associated data. Use a standard AEAD construction (L06) when you need confidentiality and integrity together.

Terms used.
Digest, the fixed size output of a hash function (e.g., 32 bytes for SHA 256), regardless of input size.
One way function, a function that's easy to compute forward and computationally infeasible to invert.
Ciphertext / plaintext, the encrypted output / the original readable input to an encryption function.
Symmetric key, a single shared secret used for both encrypting and decrypting (or both MAC generating and MAC verifying).
Keypair (public/private), a mathematically linked pair used in asymmetric cryptography; what each half is used for depends on whether you're doing encryption or signing (this lesson's core distinction).
MAC (Message Authentication Code), a keyed integrity+authenticity tag, typically built from a hash (HMAC) or a block cipher (CMAC); requires a shared secret to produce or verify.
Signature, an asymmetric proof of origin, produced with a private key and checkable by anyone with the corresponding public key.
Salt, random data mixed into a hash input (especially for password hashing) so identical inputs don't produce identical outputs, defeating precomputed lookup tables.
Key stretching, deliberately making a hash/KDF slow and memory intensive so brute forcing many guesses is expensive.
Constant time comparison, a comparison routine whose execution time doesn't depend on where the first differing byte is, closing timing side channels.
Certificate / PKI, the trust infrastructure that binds a public key to an identity, so "verify with this public key" can mean something to a stranger (full treatment in L09).

Going deeper.
Cross link forward: L05 (MACs and HMAC) formalizes Snippet 2's fix; L08 (KDFs and Password Hashing) formalizes Snippet 1's fix in depth, cost parameters, why Argon2id over Argon2i/d, migration strategies from legacy MD5/SHA1 password columns; L09 (Digital Signatures and PKI) formalizes Snippet 3's fix, certificate chains, trust anchors, and what a browser padlock actually attests to.
Cross link back: L01 (The Three Guarantees) is the vocabulary this lesson assumes, confidentiality, integrity, authenticity, go there first if those three words aren't already crisp.
Forward pointer: L04 (Asymmetric Crypto and Key Exchange) goes deeper on why the public/private roles flip between encryption and signing at the math level (trapdoor functions vs. the Fiat Shamir style transform behind most signature schemes), this lesson deliberately stayed at the "which key goes where" level; L04 explains the mechanism.
Related corpus guide, session tokens, JWTs, and password reset flows all lean on the hash/HMAC/signature distinction from this lesson; a forged JWT is almost always this lesson's Snippet 3 mistake wearing a different hat (an app that verifies a JWT's HS256 signature using a key an attacker can also read, or worse, accepts ).
Related corpus guide, Snippet 1 and Snippet 3 both trace back to where the key lives; primitive selection only holds if the key itself isn't sitting in a git repo or a client binary.
If you want the historical scar tissue: read up on the Adobe 2013 breach (encrypted, not hashed, passwords with a shared key, millions of plaintext recoverable passwords) and the LinkedIn 2012 breach (unsalted SHA 1 password hashes), both are Snippet 1 shaped mistakes at real world scale, and both are worth five minutes of reading before you touch a login form.


Part 7. Symmetric Crypto And Cipher Modes.

L03, Symmetric Crypto and Block Cipher Modes.

One line: AES is fast and shared key, but the mode of operation (ECB/CBC/CTR/GCM) decides whether it's actually safe.

Intuition.

AES is a block cipher: it's a keyed shuffle that scrambles exactly 16 bytes at a time. Give it the same 16 bytes and the same key twice, and it produces the same 16 scrambled bytes twice, every time, deterministically. That's not a bug in AES, it's the definition of a block cipher. AES 128, AES 192, AES 256 are all, by themselves, just very good permutations of a fixed size box.

Real data is never exactly 16 bytes. A JPEG is megabytes. A JSON payload is a few hundred bytes. A log stream never ends. So every practical use of AES needs a mode of operation: a recipe for chaining many block cipher calls together to cover arbitrary length data. The mode is doing at least as much security work as the cipher itself. This is the part almost every tutorial glosses over, and it's the part that actually breaks in production: is not a complete API call, mode, IV/nonce, and (for most modes) integrity are all separate decisions you're making whether you realize it or not, and the wrong combination of those decisions produces ciphertext that "looks encrypted" while leaking exactly the information you were trying to hide.

The canonical demonstration is a picture. Take the Linux mascot, Tux the penguin, or any bitmap with big flat colored regions, and encrypt it under AES ECB. Render the encrypted bytes back as pixels. You still see the penguin. Fuzzy, recolored, but unmistakably a penguin. That single image is the most effective crypto pedagogy artifact in existence, and it's the artifact for this lesson.

What's actually happening.

Why ECB leaks structure.

ECB (Electronic Codebook) is the "no mode" mode: split the plaintext into 16 byte blocks, encrypt each block independently with the same key, concatenate the results.

There's no chaining, no randomization, nothing that ties block N to block N 1. So identical plaintext blocks always produce identical ciphertext blocks. In a bitmap, a large region of solid background color is dozens of repeated 16 byte plaintext blocks in a row. ECB maps every one of those identical blocks to the identical ciphertext block. The pixel values are scrambled, you can't recover the original RGB, but the pixel pattern survives perfectly, because "same input block same output block" preserves edges, boundaries, and repetition structure. That's the ECB penguin: confidentiality of content, zero confidentiality of structure.

This isn't a bitmap specific quirk. Any structured data with repetition, database rows with a shared prefix, fixed format records, padded fields, whitespace heavy JSON, leaks the same way under ECB. It's why ECB is the one mode you should treat as a bug report if you find it in a codebase, not a design choice to review.

CBC: chaining fixes the pattern, at a cost.

CBC (Cipher Block Chaining) XORs each plaintext block with the previous ciphertext block before encrypting, so identical plaintext blocks produce different ciphertext as long as what precedes them differs:

The IV (initialization vector) seeds the first block so that encrypting the same plaintext twice with the same key still produces different ciphertext, provided the IV differs. Encrypt that same bitmap under CBC and the penguin disappears into uniform noise, that's the visual payoff of this lesson's lab.

CBC's costs:
Sequential by construction. Encryption of block N needs ciphertext N 1, so you can't parallelize encryption across blocks (decryption can be parallelized, since every ciphertext block is already available).
Error propagation. Flip a bit in ciphertext block Cn during transit or storage, and on decryption block Pn comes out completely garbled (because Cn feeds the block cipher), and Pn+1 gets exactly that same bit flipped in a predictable position (because Cn also gets XORed into Pn+1's decryption), one garbled block plus one precisely corrupted block. That precise, attacker controlled corruption is the basis of CBC bit flipping attacks against unauthenticated CBC.
Needs padding. Plaintext must be padded to a multiple of the block size (PKCSnumber 7 is standard), which opens the door to padding oracle attacks if a padding validation failure is distinguishable from other failures (see Pitfalls).
No integrity. CBC says nothing about whether the ciphertext was tampered with. An attacker can flip ciphertext bits and CBC will happily decrypt to different, attacker influenced plaintext with no error. CBC alone answers confidentiality only, never ship it without a separate MAC (see L05, L06).

CTR: turn a block cipher into a stream cipher.

CTR (Counter) mode doesn't encrypt the plaintext at all. It encrypts a counter (nonce concatenated with a block counter), and XORs that keystream against the plaintext:

Because the keystream for block N doesn't depend on block N 1's ciphertext or plaintext, every block's keystream can be computed independently, full parallelism, in either direction, and you can seek to and decrypt block 12,000 of a file without touching blocks 0 11,999. It also needs no padding, since it's a stream cipher: plaintext of any length just gets XORed with a keystream of the same length. This is exactly what you want for random access file encryption, disk encryption, and high throughput streaming.

Costs:
No integrity, same as CBC, CTR is confidentiality only. Flipping a ciphertext bit flips the corresponding plaintext bit predictably (worse than CBC's propagation in some ways, it's a clean, surgical single bit flip with no adjacent block corruption to reveal that tampering happened).
Catastrophic nonce reuse. If you ever encrypt two different messages with the same key and the same nonce/counter start, the two keystreams are identical, and XOR ing the two ciphertexts together cancels the keystream out entirely. That's classic two time pad breakage, and with enough reused nonce ciphertext pairs (or known plaintext) it's often fully recoverable. Nonce management for CTR is not optional bookkeeping, it's the whole security model (see L07).

GCM: CTR plus integrity, bundled.

GCM (Galois/Counter Mode) is CTR mode encryption plus a Galois field based MAC (GMAC) computed over the ciphertext and any associated data, producing a single authentication tag alongside the ciphertext. It's the standard AEAD (Authenticated Encryption with Associated Data) construction paired with AES, see L06 for the general AEAD concept.

On decrypt, the tag is recomputed and compared; if it doesn't match, GCM refuses to hand back any plaintext at all, no "decrypt now, validate later," no partial output. That single property closes off CBC bit flipping and CTR bit flipping in one move: tampered ciphertext simply fails, full stop.

GCM inherits CTR's parallelism (encryption and the tag computation are both parallelizable) and its no padding streaming friendliness, plus it adds authenticated associated data, plaintext visible metadata (like a header, a version byte, or a routing key) that gets covered by the integrity tag without being encrypted. That's the "AD" in AEAD, and it's exactly what you want for envelope structures where some fields must stay in the clear but still can't be tampered with.

GCM's one sharp edge, and it's sharper than CBC's or plain CTR's: nonce reuse under GCM doesn't just break confidentiality (like CTR), it can break authentication too, repeated nonce GCM ciphertexts can leak the authentication subkey and let an attacker forge valid tags for arbitrary messages. Because of this, the standard 96 bit (12 byte) GCM nonce is usually generated randomly per message and the birthday bound math means you should not encrypt more than roughly 2 32 messages under one key with random 96 bit nonces before rotating (see L07 for the counting).

Worked example: what nonce reuse actually hands an attacker.

This is worth doing with real bytes once, because "catastrophic" is an easy word to skim past. Suppose a service encrypts two different short messages under CTR (or GCM's CTR core) with the same key and, due to a bug, the same nonce:

An attacker who intercepts both C1 and C2 doesn't need the key at all:

The keystream cancels out completely. alone is often enough to recover both plaintexts if the attacker knows or can guess the format of one of them (here, the shared prefix cancels to zero, immediately confirming the structure and isolating the two numeric fields for a trivial guess and check). This is exactly the classical two time pad break, and it's the reason nonce management gets its own lesson (L07) instead of being a footnote here, the failure requires no cryptanalysis, only two ciphertexts and an XOR.

Mapping modes back to the three guarantees.

L01 draws the line between confidentiality, integrity, and authenticity as three separate guarantees you buy separately. Modes make that abstract point concrete: ECB, CBC, and CTR are confidentiality only primitives, full stop. None of them tell the receiver anything about whether the bytes they're decrypting are the bytes that were originally encrypted. GCM is the first mode in this lesson that buys you a second guarantee (integrity of the ciphertext, and authenticity if the key is genuinely known only to the legitimate sender) bundled into the same call. That's the entire reason "just use GCM" is defensible advice rather than a glib oversimplification: it's not that GCM is "more secure AES," it's that it collapses two of L01's three guarantees into one API call instead of leaving you to compose them (and get the composition order wrong) yourself.

Side by side.

The workflow.
Rule out ECB immediately. If you see (Java), MODE ECB (Python pycryptodome), or a "default" AES call with no mode specified in a language whose library defaults to ECB (some do), treat it as a defect, not a style choice.
Default to an AEAD mode (GCM, or ChaCha20 Poly1305 if you're avoiding AES for platform/performance reasons). Don't start from CBC or raw CTR and bolt on a MAC yourself unless you have a specific, understood reason (e.g., FIPS mode CBC HMAC pinned by a compliance requirement, or a hardware/library constraint that forces it). Rolling your own AEAD equivalent out of CBC + HMAC SHA256 (as TLS's old cipher suites did, and as some encrypted cookie/session libraries still do) is workable but strictly more places to get the composition order wrong, see L05 and L10 on Encrypt then MAC vs MAC then Encrypt.
Generate a fresh nonce/IV per encryption, never per key. For GCM: 96 bit random nonce via a CSPRNG (os.urandom, crypto.randomBytes), or a strictly monotonic counter if you can guarantee no restarts/replicas duplicate it. For CBC: 128 bit random IV via CSPRNG, every single call. Never derive it from a counter you don't fully control, never reuse across key rotations without also rotating the counter.
Decide what workload you're encrypting and let that pick CBC vs CTR/GCM vs neither.
Bulk file encryption, at rest, whole file available up front: AES GCM (or AES 256 GCM). You want the integrity tag, and you may want random access for large files later.
Streaming / unknown total length / low memory device: CTR family (GCM is CTR + tag, so still GCM), you can encrypt and emit blocks as they arrive without buffering the whole message, and you're not stuck computing padding at the end.
Very large files needing random access reads (like an encrypted disk image or a video file you seek into): CTR or GCM in chunked form (many real systems split into fixed size chunks, each independently GCM encrypted and tagged, because a single GCM tag can't validate a byte range read from the middle of a multi GB blob), see L06 for chunked AEAD framing.
Legacy interop or compliance pinned CBC HMAC: fine, but pair it with HMAC SHA 256 over the ciphertext (Encrypt then MAC), verify the MAC in constant time before touching the ciphertext, and never surface distinguishable errors for MAC failure vs padding failure.
Never hand roll the composition. Use your language's AEAD primitive as a single call (, Node's with, Go's cipher.NewGCM), not + hmac glued together by hand, unless you're the one team in the org whose job is exactly that composition.
Verify before trusting. On decrypt, treat tag/MAC verification failure as "reject the entire message," with no partial plaintext ever returned to the caller and no distinct error message that reveals why it failed.

Quick reference: calling the right API per language.

Produce the artifact.

Lab: encrypt the same bitmap under ECB and CBC/GCM, visually compare, explain what's leaking.

Minimal Python using cryptography (or swap in pycryptodome, same idea):

Steps:
Find (or make) a bitmap with large flat color regions, the classic ECB penguin, a simple logo, or even a screenshot with solid background. Must be an uncompressed/raw format (BMP or raw pixel buffer), a compressed format like PNG or JPEG already randomizes the byte layout before encryption even touches it, and the demo won't show anything.
Run all three encryptions over the raw pixel bytes, not the file including headers (or encrypt the whole file and just re view the ciphertext bytes as raw pixels of the same width/height afterward, either works for the visual).
Re render each ciphertext as an image of the same dimensions.
Look at the three outputs side by side: ECB output should still show the outline/silhouette of the original image in ciphertext colored blocks; CBC and GCM output should look like uniform static with zero recognizable structure.
Write two paragraphs:
Paragraph 1 (what's leaking and why): name the mechanism, ECB encrypts identical 16 byte plaintext blocks to identical ciphertext blocks with no chaining or randomization, so repeated structure in the plaintext (flat color regions) is preserved 1:1 in the ciphertext, even though the actual color values are unrecoverable without the key. State plainly: ECB provides confidentiality of values but not of structure, and structure alone is often enough to identify content (this is the same failure class as leaking that two database rows share a prefix, or that two API payloads are identical).
Paragraph 2 (why CBC/GCM don't leak it): explain that CBC's chaining (XOR with previous ciphertext block) and a random IV mean identical plaintext blocks produce different ciphertext depending on what precedes them and which IV was used, destroying the block to block correlation; GCM does the same via its keystream (nonce + counter, never repeating the same keystream block for two different messages) and additionally would catch any tampering with an authentication tag that ECB and raw CBC have no equivalent of. Name which one you'd actually ship (GCM) and why (integrity + no padding oracle + parallelism), tying back to the workload based mode choice from the workflow section.

Save the three output bitmaps plus the two paragraph writeup as the artifact.

Pitfalls.
ECB as a "temporary" default. Some libraries and legacy codebases silently default to ECB when a mode isn't specified (older Java resolves to on many providers). Always specify the mode explicitly and grep for bare cipher strings in review.
Padding oracle attacks on CBC. If a system decrypts CBC ciphertext and returns a different, distinguishable error for "padding was invalid" versus "padding was valid but the data was garbage" (different HTTP status, different timing, different error message), an attacker can use that oracle to decrypt the entire ciphertext byte by byte without the key, this is exactly how the 2010 ASP.NET padding oracle and 2014 POODLE (SSLv3 CBC padding) attacks worked. Fix: use an AEAD (padding oracle can't exist without padding) or, if stuck with CBC, verify the MAC before attempting to unpad, and return one generic error for any failure.
Nonce/IV reuse, the single most common real world break. Hardcoding an IV to all zeros "because it's just for testing" and shipping it; reusing a GCM nonce across key rotations because the counter got reset; deriving nonces from a timestamp with insufficient resolution under high throughput. Any of these silently destroys the security guarantee with no error at encrypt time, it only shows up when someone has two ciphertexts to compare. Covered in depth in L07; the short version is: random 96 bit nonces for GCM, and track a hard rotation limit.
CBC/CTR without a MAC, but the developer thinks "encrypted" implies "tamper proof." It doesn't. Confidentiality only modes give zero guarantee that the ciphertext you're decrypting is the ciphertext that was originally produced. This is the single most common conceptual gap between "I encrypted it" and "it's actually safe", see L01 for why confidentiality and integrity are separate guarantees you buy separately unless you explicitly choose an AEAD.
Rolling a custom AEAD by concatenating IV + ciphertext + a naive MAC over the plaintext instead of the ciphertext (MAC then Encrypt instead of Encrypt then MAC). This has repeatedly produced padding oracle adjacent vulnerabilities in the wild (the "Lucky 13" family of attacks against TLS's CBC HMAC construction). Prefer a vetted AEAD over composing your own; if you must compose, Encrypt then MAC over the full ciphertext (including IV) is the only composition order considered safe today.
ECB used "just for this one field" because full file semantics don't apply (e.g., encrypting individual database column values with a single fixed key and no IV per row). This is ECB in disguise: identical plaintext values (a common status flag, a repeated foreign key, a common name) still produce identical ciphertext, letting an attacker infer equality relationships across rows without decrypting anything. Same failure mode as the ECB penguin, just at row column granularity instead of pixel granularity.
Assuming AES 256 is "more secure" than AES 128 in a way that matters for these mode failures. Key size does nothing to fix a mode problem, a broken mode with a 256 bit key is still broken. Don't let key size theater substitute for mode correctness in a review.
Encrypting a multi gigabyte file as one single GCM operation. GCM's authentication tag covers the whole ciphertext as one unit, so decryption can't release any plaintext until the entire tag is verified, meaning the whole file has to be buffered and fully received before the first verified byte comes out. For large files or streams, use fixed size chunking with a per chunk nonce and tag (each chunk independently AEAD encrypted, with chunk index bound into the nonce or associated data to prevent chunk reordering/truncation) rather than one GCM call over the entire blob.

Terms used.
Block cipher, a keyed permutation over fixed size blocks (AES: 128 bit / 16 byte blocks), deterministic for a given key and input block.
Mode of operation, the algorithm for applying a block cipher across data longer than one block (ECB, CBC, CTR, GCM, and others like XTS for disk encryption).
IV (initialization vector), a per message value that seeds a mode like CBC so identical plaintexts don't produce identical ciphertexts; must be unpredictable/random and never reused with the same key in CBC.
Nonce, "number used once"; the CTR/GCM equivalent of an IV, combined with an internal counter to generate a unique keystream per message. Reuse is catastrophic (see L07).
Keystream, the pseudorandom byte sequence a stream cipher style mode (CTR, GCM's CTR core) generates from the key and nonce, XORed against plaintext to produce ciphertext.
PKCSnumber 7 padding, the standard scheme for padding plaintext to a multiple of the block size before block cipher modes like CBC that require full blocks.
AEAD (Authenticated Encryption with Associated Data), a mode family (GCM, ChaCha20 Poly1305) that produces ciphertext plus an authentication tag in one operation, covering both confidentiality and integrity, and optionally authenticating unencrypted metadata (associated data). Full treatment in L06.
GMAC / authentication tag, the Galois field MAC component GCM computes alongside CTR encryption; a fixed size (typically 128 bit) value appended to the ciphertext that decryption must verify before releasing any plaintext.
Bit flipping attack, tampering with ciphertext bits to produce a predictable, attacker chosen change in the decrypted plaintext, possible against any mode (CBC, CTR) that lacks integrity protection.
Padding oracle, a system that leaks (via error message, status code, or timing) whether decrypted CBC padding was valid, letting an attacker decrypt ciphertext without the key through repeated queries.
ECB penguin, shorthand name for the classic demonstration image showing that ECB encrypted bitmaps retain the visual structure of the plaintext.

Going deeper.
NIST SP 800 38A (modes of operation: ECB, CBC, CFB, OFB, CTR) and SP 800 38D (GCM), the normative specifications behind everything in this lesson.
The original ECB penguin image and writeups (search "ECB penguin Tux") are worth having pinned as the go to explainer when you need to justify a mode rejection in code review to someone non cryptographic.
Filippo Valsorda's and Matthew Green's blog posts on nonce reuse and AES GCM misuse are the sharpest treatments of why GCM's nonce discipline is stricter than people expect, and are worth reading before you design any high throughput GCM key rotation scheme., TLS's cipher suite negotiation is literally "which symmetric mode do both sides support," and TLS 1.3's removal of CBC cipher suites in favor of AEAD only is a direct, standards body level endorsement of everything argued in this lesson., where the key behind all of this actually lives, how it's rotated, and how a mode choice interacts with envelope encryption (L11 in this guide covers the crossover)., cryptographic failures (A02:2021) is the OWASP category this entire lesson maps to; worth cross referencing for how mode misuse shows up in real audit findings.
Next: L04, Asymmetric Crypto and Key Exchange  covers how the key that AES uses in this lesson gets safely exchanged between two parties who've never met. Also see L05, MACs and HMAC  for the integrity primitive CBC and raw CTR are missing, and L06, Authenticated Encryption (AEAD)  for the full formal treatment of what GCM is actually doing.


Part 8. Asymmetric Crypto And Key Exchange.

L04, Asymmetric Crypto and Key Exchange.

Intuition.

Symmetric crypto (L03) has one unsolved problem baked into its name: both sides need the same secret key before they can talk securely. That's fine if you can walk the key over on a USB stick. It falls apart the moment two strangers need to establish a secure channel over the open internet, your browser and a server you've never touched before, in the time it takes a page to load.

Asymmetric (public key) cryptography solves a narrower problem than people think it does. It does not replace symmetric encryption for bulk data, it's too slow, and it bloats ciphertext badly. What it actually solves is rendezvous without a shared secret: two parties who share nothing in advance can either (a) let anyone encrypt something only one specific party can read (RSA style public key encryption), or (b) jointly derive a shared secret over a channel an eavesdropper is fully watching, and the eavesdropper still can't compute it (Diffie Hellman / ECDH).

Every TLS connection, every SSH session, every Signal message starts with one of these two tricks to bootstrap a symmetric key, then hands off to AES or ChaCha20 for the actual work. Asymmetric crypto is the introduction, not the marriage.

What's actually happening.

Two different problems, two different tools.

There are actually two distinct things people lump together as "asymmetric crypto," and conflating them is a common source of confusion:
Public key encryption (RSA), a genuine key pair. Whatever is encrypted with the public key can only be decrypted with the private key. One direction only. Think of the public key as a padlock you hand out to anyone, and the private key as the only key that opens it. Anyone can snap the padlock shut (encrypt); only you can open it (decrypt).
Key agreement (Diffie Hellman / ECDH), not encryption at all. Two parties each generate their own key pair, exchange the public halves, and each combines their own private key with the other party's public key to independently arrive at the same shared number. No ciphertext is transmitted, the secret is computed, not sent. This is the workhorse behind TLS, SSH, Signal, and WireGuard.

RSA encrypt the session key was the original TLS approach (TLS 1.0, 1.2 supported it) and it's a legitimate use of public key encryption. But it has a fatal property: if the server's private key is ever compromised, even years later, every session ever recorded and encrypted to that key can be decrypted retroactively. Diffie Hellman variants don't have this problem when ephemeral keys are used, which is why modern TLS (1.3) requires (EC)DHE and dropped static RSA key exchange entirely.

The math intuition for Diffie Hellman (skip the group theory, keep the shape).

Classic DH works over modular exponentiation; ECC does the analogous thing over elliptic curve point multiplication. You don't need the number theory to reason about this at a staff level, you need the asymmetry property that makes it work:
There's a public "mixing" operation that's cheap to compute in one direction and computationally infeasible to reverse.
Alice picks a private number a, computes a public value (or on a curve), and sends A to Bob.
Bob does the same: private b, public, sends B to Alice.
Alice computes. Bob computes. Both land on, the same number, without either one ever transmitting a, b, or the final shared value.
An eavesdropper who captured A and B faces the discrete logarithm problem: recovering a from (or the elliptic curve analog, the elliptic curve discrete logarithm problem) is believed to be computationally infeasible for large enough parameters. That hardness assumption, not secrecy of any transmitted value, is the entire security foundation.

ECDH is the same protocol, replaced with elliptic curve point arithmetic (curve25519 / X25519, secp256r1 /, secp256k1). The payoff: equivalent security to RSA at a fraction of the key size. A 256 bit ECC key is roughly as hard to break as a 3072 bit RSA key, smaller keys, faster math, smaller handshakes. This is why virtually every modern protocol (TLS 1.3, SSH, Signal, WireGuard, Noise) has standardized on ECDH/X25519 over classic DH or RSA key transport.

Why ephemeral matters: forward secrecy.

There are two flavors of DH/ECDH in practice:

Forward secrecy is the property that makes "harvest now, decrypt later" attacks against recorded traffic much harder: an attacker who records encrypted traffic today and later steals your server's long term private key still can't decrypt yesterday's sessions, because the actual encryption key was derived from an ephemeral value that was never stored anywhere and no longer exists.

Why hybrid: asymmetric to bootstrap, symmetric to bulk encrypt.

Never encrypt a large payload directly with RSA or run every message through fresh ECDH. Three concrete reasons:
Speed. RSA 2048 decryption is on the order of 1,000x slower than AES. ECDH is faster than RSA but still orders of magnitude slower per byte than a stream cipher. Symmetric ciphers are built for throughput; asymmetric primitives are built for one time key establishment.
Ciphertext expansion. RSA encryption produces a ciphertext block the size of the RSA modulus (e.g., 256 bytes for RSA 2048), you can't RSA encrypt more than the modulus size minus padding overhead in one operation without a chaining scheme of your own invention, which is exactly the kind of roll your own mistake L10 warns against.
Wrong tool for the guarantee. Asymmetric encryption buys you key distribution without a shared secret. It doesn't inherently buy you the streaming AEAD guarantees (nonce management, associated data, high throughput authenticated encryption) that AES GCM or ChaCha20 Poly1305 are purpose built for. You want each primitive doing the job it's optimized for.

So the universal pattern, TLS, Signal, age (file encryption), SSH, WireGuard, is:

This is exactly why L04 sits between L03 (symmetric ciphers) and L06 (AEAD) in this ladder, asymmetric crypto's entire job in a real system is to hand a key to step 3.

RSA vs ECDH, when each shows up.

A subtlety worth flagging explicitly because it trips people up: RSA today mostly shows up for signatures (proving a certificate or a JWT came from who it claims, see L09), while key exchange in modern protocols is almost universally ECDH. Seeing "RSA" in a TLS 1.3 cipher suite name generally means RSA is authenticating the server's identity via its certificate, not doing the key exchange.

The workflow.

Walking through what actually happens when your laptop opens a TLS 1.3 connection (the canonical hybrid handshake):
Client generates an ephemeral ECDH key pair (e.g., on curve X25519) and sends the public half to the server as part of ClientHello.
Server generates its own ephemeral ECDH key pair, sends its public half back, along with its certificate (containing the server's long term RSA or ECDSA signing key, used to prove identity, not for the key exchange itself).
Client verifies the certificate chain (L09 territory), this is what proves the public key you just agreed on actually belongs to the server you meant to talk to, not an attacker doing a man in the middle swap.
Both sides independently compute the ECDH shared secret using their own private key and the other party's public key. This never crosses the wire.
Both sides run the shared secret through HKDF (a KDF, see L08) along with handshake transcript data, deriving separate symmetric keys for client becomes server and server becomes client traffic.
Both sides discard the ephemeral private keys. This is the step that buys forward secrecy, there is nothing left to steal that would reveal this session's key.
All subsequent traffic is encrypted with AES GCM or ChaCha20 Poly1305 using the derived keys, asymmetric crypto's job is already done after step 6.

Signal's "Double Ratchet" does the same shape repeatedly and incrementally: every message (roughly) triggers a fresh ECDH exchange, so compromising one message's key doesn't expose the next message either, forward secrecy and "future secrecy" (post compromise security) at message granularity, not just session granularity.

Produce the artifact.

Sequence diagram: hybrid encryption handshake (ECDH agreement becomes derived symmetric key becomes AES GCM payload)

If you're producing this as an actual diagram (Mermaid), the shape is:

The point of the artifact: it should make visually obvious that (1) the shared secret is computed independently on both sides, never sent as ciphertext, (2) a KDF sits between the raw ECDH output and any key actually used to encrypt, and (3) the asymmetric machinery disappears entirely once the AEAD phase starts.

Pitfalls.
Using the raw ECDH output directly as an AES key. The raw shared secret is not uniformly random and isn't the right length, it must go through a KDF (HKDF) before use as a symmetric key. Skipping this step is a subtle but real weakness.
RSA encrypting bulk data directly because "asymmetric sounds more secure." This is slow, size limited by the modulus, and throws away the whole point of hybrid design. If you find yourself chunking a large payload into RSA block sized pieces, stop, that's a sign you should be generating a random AES key, encrypting the payload with it, and RSA encrypting only the AES key.
Static (non ephemeral) DH/RSA key exchange in anything long lived. No forward secrecy means one future key compromise unlocks the entire archive of past traffic. This is precisely why TLS 1.3 removed static RSA key exchange from the protocol entirely rather than leaving it as a discouraged option.
Reusing an "ephemeral" key pair across sessions. If you generate one ECDH key pair and reuse it for every connection to save CPU, you've silently turned ECDHE back into static DH and thrown away forward secrecy while the cipher suite name still says "ephemeral."
Small or non standard curve/group parameters. Rolling a custom DH group or using deprecated curves (or the notorious case of reusing predictable/weak primes) has led to real breaks (Logjam attacked common weak 512 bit DH groups; hence the push toward vetted curves like X25519/P 256 and RFC standardized groups). Always use library provided, vetted curve parameters, never hand roll a group.
Confusing key agreement with authentication. ECDH alone proves nothing about who you just agreed a secret with, a man in the middle can run ECDH with both sides separately and relay. Authentication (the certificate signature check in step 3 above, or in SSH, the known hosts fingerprint) is a separate mechanism layered on top, see L09. "We did ECDH" is not "we know who we're talking to."
Encrypting with someone else's public key without verifying it's really theirs. RSA/ECC public key encryption is only as trustworthy as the binding between the key and the identity, the classic PGP failure mode of encrypting to a key you pulled off a keyserver without checking a fingerprint out of band.
Nonce/IV mistakes on the AEAD phase downstream. Getting the asymmetric handshake perfectly right and then reusing a nonce on the AES GCM traffic that follows destroys everything upstream bought you. See L07, this is the single most common way a well designed hybrid scheme is undone in practice.

Terms used.
Public/private key pair, mathematically linked pair of values; operations with one can only be reversed with the other. Public key is shareable; private key never leaves its owner.
Diffie Hellman (DH), key agreement protocol over modular exponentiation in a finite field; lets two parties compute a shared secret without transmitting it.
ECDH (Elliptic Curve Diffie Hellman), the same agreement protocol run over elliptic curve point arithmetic instead of modular exponentiation; smaller keys, faster, same security shape.
Discrete logarithm problem, the hardness assumption underlying DH: given g and, recovering a is computationally infeasible for well chosen parameters. ECDH relies on the analogous elliptic curve discrete logarithm problem.
Ephemeral key, a key pair generated fresh for one session/exchange and discarded afterward; the mechanism behind forward secrecy. Denoted by the trailing "E" in DHE / ECDHE.
Forward secrecy (a.k.a. perfect forward secrecy, PFS), property that compromise of a long term key doesn't expose past session keys, because those session keys were derived from ephemeral values that no longer exist anywhere.
X25519 / P 256 / secp256k1, specific, widely vetted elliptic curves used for ECDH (X25519, P 256) and signatures (P 256, secp256k1 in Bitcoin). Not interchangeable between use cases without checking the spec.
Key Derivation Function (KDF), specifically HKDF, used here to turn raw, non uniform ECDH output into properly formatted, independent symmetric keys. Full treatment in L08.
Hybrid encryption, the general pattern of using asymmetric crypto only to establish or wrap a key, then switching to symmetric crypto (typically AEAD, L06) for the actual data.
RSA key transport (legacy), the older TLS approach of RSA encrypting a randomly generated session key directly, rather than deriving one via DH. Lacks forward secrecy; removed in TLS 1.3.
Man in the middle (MITM), an attacker positioned between two parties who can run separate key agreements with each side, relaying and potentially altering traffic, undetectable by key agreement alone without authentication.
Shor's algorithm, the quantum algorithm that would efficiently solve both integer factorization (breaking RSA) and discrete logarithm problems (breaking DH/ECDH) given a sufficiently large fault tolerant quantum computer; motivates ongoing post quantum cryptography standardization (outside this lesson's scope, but worth knowing the term).

Going deeper.
Diffie Hellman's original 1976 paper ("New Directions in Cryptography") is short and surprisingly readable, worth skimming for the historical framing of the problem it solved.
RFC 7748 specifies Curve25519/X25519, the curve most modern protocols (TLS 1.3, Signal, WireGuard, SSH) default to, and a good example of a curve chosen specifically to avoid the implementation pitfalls (invalid curve attacks, timing side channels) that plagued earlier NIST curves.
The Logjam attack (2015) is the canonical case study for why "ephemeral" isn't automatically safe, it exploited widespread reuse of small, common DH groups. Reading the attack writeup is a fast way to internalize why parameter choice matters as much as the protocol shape.
Signal's Double Ratchet Algorithm specification is the best real world extension of this lesson's ideas, it shows what happens when you run ECDH repeatedly, per message, instead of once per session, and the additional guarantee (post compromise security) that buys you.
For the next rung in this ladder, see (integrity/authenticity without any key exchange problem, a useful contrast to everything in this lesson) and (exactly what the derived symmetric key gets used for). For the identity/trust question this lesson deliberately deferred, see.
Broader system context: for how this handshake fits into the full TLS stack, and for how the long term private keys in this lesson (server certificates, SSH host keys) get stored, rotated, and protected at rest.


Part 9. Macs And Hmac.

$(cat)


Part 10. Authenticated Encryption Aead.

L06, Authenticated Encryption (AEAD).

Intuition.

Encryption keeps a secret. A MAC proves a message wasn't tampered with. For twenty years, the standard advice to developers was "do both", encrypt the data, then compute a MAC over the ciphertext, then send both. That's correct advice. It's also advice that a shocking number of engineers implemented wrong, because "do both" is really "do both, in the right order, with independent keys, checking the MAC before you touch the decrypted bytes, in constant time, every single time, with no code path that skips it." That's a lot of ways to get 90% of the way there and still be exploitable.

AEAD (Authenticated Encryption with Associated Data) is the industry's answer: stop asking developers to compose two primitives correctly, and ship one primitive that does both atomically. You call encrypt, you get back ciphertext plus tag. You call decrypt, and you either get plaintext back or you get nothing, the API makes it structurally difficult to obtain unauthenticated plaintext at all. AES GCM and ChaCha20 Poly1305 are the two AEAD constructions you'll actually use in production. Every TLS 1.3 cipher suite is an AEAD. Every modern messaging protocol (Signal, WireGuard, Noise) is built on AEAD. If you're writing new code that encrypts data at rest or in transit in 2026, and you're not using an AEAD, you need a very good reason why.

The second half of AEAD's value, the part people skip past, is Associated Data (AAD). AAD lets you cryptographically bind ciphertext to context that never gets encrypted: a user ID, a record type, a protocol version, a table name. It doesn't add confidentiality (it's sent and stored in the clear), but it means an attacker can't take ciphertext that was valid for one context and successfully replay it in another. Without AAD, a perfectly well encrypted blob can still be moved somewhere it doesn't belong and decrypt just fine, the crypto was never wrong, the binding was missing.

What's actually happening.

Why manual encrypt then MAC is error prone. There are three ways to compose encryption and a MAC, and only one is safe:

This ordering rule is what Moxie Marlinspike named the cryptographic doom principle: if you have to perform any cryptographic operation before verifying the MAC on a message, it will somehow inevitably lead to doom. Padding oracle attacks, CBC bit flipping, chosen ciphertext forgeries, nearly all of them exploit systems that decrypt (or otherwise process) before authenticating.

The doom principle as a decision rule: any operation on ciphertext before the tag is checked is the one path that leads to doom, Encrypt then MAC closes it by rejecting before decrypting.

Encrypt then MAC is the right order, but "right order" is only step one. A developer implementing it manually also has to get right: using two independent keys (reusing the same key for encryption and MAC ing has broken real protocols), MAC ing the ciphertext plus the nonce/IV plus any AAD (miss one and you've reintroduced a malleability gap), comparing tags in constant time (a naive leaks timing information byte by byte), and doing all of this identically on every code path with no "trusted internal" shortcut. AEAD removes essentially all of these decision points. The library author made them once, correctly, and audited them. You just call one function.

What an AEAD cipher actually computes. AES GCM, for example, is AES in CTR mode (for confidentiality) combined with GHASH, a polynomial MAC computed over the ciphertext and the AAD (for integrity/authenticity), all driven by one key and one nonce. ChaCha20 Poly1305 is the ChaCha20 stream cipher combined with the Poly1305 MAC, using a similar Encrypt then MAC structure internally, standardized in RFC 8439. You don't need to reimplement either, the point is that the composition (which primitive encrypts, which one authenticates, in what order, over what data) has already been designed and vetted, so you inherit that correctness by calling the API rather than reconstructing it.

What AAD actually does. AAD is authenticated but not encrypted, it travels in the clear (you have to send it alongside the ciphertext for the receiver to reconstruct the same tag) but the authentication tag is computed as if it were part of the message. Change one byte of the AAD and the tag no longer validates, even though the AAD was never hidden. This is the mechanism you use to say "this ciphertext is only valid for this context." Typical AAD payloads:
A user ID or account ID (so ciphertext stolen from user A's row can't be pasted into user B's row and decrypt)
A record type / table name (so a ciphertext for a credit card field can't be replayed into a ssn field even with the same key)
A protocol version or message type byte (prevents downgrade/format confusion attacks)
A timestamp or sequence number bucket (limits replay windows when combined with other freshness checks)

AAD is not a substitute for authorization checks at the application layer, it's a cryptographic guardrail that makes an entire class of confused deputy and cross context replay bugs unexploitable even if the application layer check has a hole.

A worked comparison. Here's the shape of a manual "encrypt, then separately MAC" implementation next to what an AEAD call replaces it with. The manual version isn't hypothetical, this is roughly what pre AEAD codebases (and plenty of current ones reaching for or hand rolled OpenSSL bindings) actually look like:

The manual version has three places a reviewer has to catch a bug (key separation, what gets MAC'd, decrypt before verify ordering) and the AEAD version has zero, because the library's authors already fixed all three and you can't call the decrypt function in a way that skips the check.

A subtlety worth knowing at staff level: AEAD isn't key committing. Standard AES GCM and ChaCha20 Poly1305 guarantee that a ciphertext can't be forged or tampered with for a given key, but they don't guarantee that a ciphertext decrypts successfully under only one key. In principle an attacker who controls both the ciphertext and multiple candidate keys can sometimes craft a single ciphertext+tag that verifies successfully under more than one key ("invisible salamanders," demonstrated as a practical attack against Facebook Message Franking and against password encrypted archive formats). This matters specifically when the decryption key is derived from something the attacker partially influences, password based encrypted backups, content addressed storage, or any scheme where "which key was actually used" is itself a security relevant fact you're relying on the ciphertext to prove. If that's your situation, don't assume AEAD gives you key commitment for free, use a construction explicitly designed for it (e.g., AES GCM SIV variants built for commitment, or append a key committing hash of the key into the AAD/ciphertext per current best practice). For the overwhelming majority of use cases in this lesson (encrypting a field, a session, a file) this doesn't apply, it's called out here so the boundary of AEAD's guarantee is precise, not so every team needs to act on it.

AEAD and large payloads. A single AEAD call operates on one message with one nonce, it isn't designed to stream encrypt a 10 GB file in one shot (most implementations buffer the whole plaintext, and even where they don't, a single tag over gigabytes means you can't verify or start decrypting until the entire ciphertext has arrived). For large payloads, the standard pattern is chunking: split the plaintext into fixed size chunks (say 64 KB each), encrypt each chunk as its own AEAD message with a nonce that's guaranteed unique per chunk (typically a counter) and AAD that includes the chunk index plus a "final chunk" flag. The chunk index in AAD stops an attacker from silently reordering or dropping chunks, swapping chunk 3 and chunk 5 changes what each chunk's AAD says, so both fail to verify. Rolling your own chunking scheme is a common place to reintroduce nonce reuse or reordering bugs, so prefer a vetted construction: libsodium's API and the "STREAM" construction from Hoang, Reyhanitabar, Rogaway, and Vizár's 2015 paper are the two most commonly reused designs, and TLS itself chunks large records this way at the record layer level.

The workflow.
Pick the algorithm for your environment.
Derive or generate a key. 32 bytes for AES 256 GCM or ChaCha20 Poly1305. Never derive a key by hashing a password directly, use a KDF (L08). Store the key in a secrets manager / KMS, not in source (L10, ).
Generate a fresh nonce for every single encryption call, using a CSPRNG or a strict monotonic counter, never a timestamp, never a hardcoded value, never reused across two encryptions under the same key (L07 covers this failure mode in depth; for AEAD specifically, nonce reuse is catastrophic, not just weak, see Pitfalls).
Decide what belongs in AAD. Anything that gives the ciphertext meaning but doesn't need to be secret: the row's owner ID, the field name, a schema/version tag.
Encrypt: pass key, nonce, plaintext, AAD. The library returns ciphertext and a tag (some APIs concatenate them, some return them separately, know which your library does).
Transmit or store the nonce, the AAD (in the clear, since the receiver needs the literal bytes to reproduce the tag check), and the ciphertext+tag together. None of these three needs to be secret except the ciphertext's plaintext, the nonce and AAD are public by design.
Decrypt: pass the same key, the same nonce, the same AAD, and the ciphertext+tag. The library recomputes the tag internally and compares it to the one attached to the ciphertext. If it doesn't match, wrong key, tampered ciphertext, tampered AAD, wrong nonce, the call must throw/return an error and must not hand back partial or unauthenticated plaintext.
Fail closed everywhere downstream. Treat a decrypt failure as "this data does not exist," not as "let me log the raw bytes to see what went wrong", logging pre verification output defeats the entire point of authenticating before use.

Nonce and AAD travel in the clear alongside the ciphertext, but any mismatch on decrypt, wrong key, tampered bytes, or wrong context, fails closed with nothing handed back.

Produce the artifact.

Below is a self contained Node.js script using only the built in crypto module (AES 256 GCM), no dependencies required. It encrypts a message bound to a user ID via AAD, then deliberately flips one bit in the ciphertext and shows the decrypt call reject it. Run with.

Expected output:

Both failure cases throw the same generic Node error, which is itself a good sign, the API doesn't leak why verification failed (bad key vs. bad tag vs. bad AAD), so an attacker probing for an oracle gets no differential signal to exploit. That's a property AEAD APIs deliberately preserve; a homegrown implementation that returns different error messages for "MAC mismatch" vs. "padding invalid" is exactly the kind of oracle that broke early CBC based TLS.

Portability check, same exercise in Python. If your stack is Python rather than Node, the equivalent using the cryptography package (the de facto standard AEAD library for Python; not stdlib, but as close to it as Python gets) is a near line for line translation, which is itself worth noticing, this is how consistent the AEAD interface is across ecosystems:

Swapping AESGCM for ChaCha20Poly1305 (same module, same method signatures) is the entire code change required to switch algorithms, which is exactly the point: the interface is standardized by RFC 5116, so choosing AES GCM vs. ChaCha20 Poly1305 is a deployment environment decision (Workflow step 1), not an API redesign.

Pitfalls.

Two real world incident classes are worth naming so the abstract risk feels concrete. Padding oracles (Vaudenay 2002, generalized in POODLE against SSLv3 in 2014 and Lucky 13 against TLS's CBC suites in 2013) all exploited the MAC then encrypt ordering: an attacker sends crafted ciphertexts and infers plaintext bytes from whether the server's padding check step throws an error or takes a different amount of time, a channel that exists purely because decryption happened before authentication. Nonce reuse forgery was demonstrated at scale by the 2016 "Nonce Disrespecting Adversaries" research, which found thousands of live TLS and IPsec endpoints reusing GCM nonces due to broken randomness or restart reset counters, each one a live forbidden attack target. Both incident classes are why TLS 1.3 dropped CBC suites entirely and why nonce management gets its own lesson (L07) rather than being a footnote here.

Terms used.
AEAD (Authenticated Encryption with Associated Data), a cipher construction providing confidentiality, integrity, and authenticity in one API call, plus the ability to authenticate (but not encrypt) extra context data.
AAD (Associated Data), data that is authenticated by the tag but transmitted/stored unencrypted; binds ciphertext to a context.
Nonce, a value that must be unique per encryption under a given key (not necessarily secret or unpredictable, but unique); 96 bits for AES GCM/ChaCha20 Poly1305, 192 bits for XChaCha20 Poly1305.
Authentication tag, the fixed size value (typically 128 bits) produced alongside the ciphertext that the decryptor recomputes and compares to detect tampering.
Encrypt then MAC, the only safe manual composition order: encrypt first, then MAC the ciphertext; what AEAD does internally, automatically, correctly.
MAC then encrypt, the unsafe composition order that requires decrypting before you can verify, opening padding oracle style attacks.
Cryptographic doom principle, Moxie Marlinspike's rule: if you perform any operation on a message before verifying its MAC, you will eventually be doomed by it.
Forgery, successfully producing a ciphertext (or tag) that the verifier accepts as authentic without knowing the key; the property AEAD integrity guards against.
Ciphertext malleability, the property (present in non authenticated modes like plain CTR) that lets an attacker flip bits in ciphertext to produce predictable changes in plaintext without detection; AEAD eliminates this via the tag.
XChaCha20 Poly1305, an AEAD variant with an extended 192 bit nonce, used when nonces are generated randomly at high volume and the 96 bit collision risk of standard ChaCha20 Poly1305/AES GCM is unacceptable.
GHASH, the polynomial evaluation MAC that AES GCM uses internally to compute its authentication tag over the ciphertext and AAD.
Forbidden attack, Antoine Joux's 2006 result showing that reusing a GCM nonce under one key leaks the authentication subkey, enabling forgery of arbitrary future ciphertexts under that key, not just a break of the two colliding messages.
AES NI, the x86 hardware instruction set extension that accelerates AES operations; its presence (or absence) is the main practical reason to choose AES GCM vs. ChaCha20 Poly1305 for a given deployment target.
STREAM construction / chunking, the pattern of splitting a large plaintext into per chunk AEAD messages, each with a unique nonce and AAD that includes a chunk index, to authenticate data too large for a single AEAD call while still detecting reordering, truncation, or dropped chunks.

Going deeper.
RFC 5116, An Interface and Algorithms for Authenticated Encryption, the formal AEAD interface definition that AES GCM and ChaCha20 Poly1305 both implement.
RFC 8439, ChaCha20 and Poly1305 for IETF Protocols, the ChaCha20 Poly1305 spec, including the standardized construction and test vectors.
NIST SP 800 38D, the official GCM specification, including the nonce collision birthday bound analysis that justifies the "don't exceed 2 32 random nonce encryptions per key" guidance referenced in L07.
Moxie Marlinspike, "The Cryptographic Doom Principle", the essay that named the ordering failure mode this lesson opens with; still the clearest explanation of why encryption order bugs recur across unrelated protocols.
libsodium's API family, widely regarded as the best designed high level AEAD interface across languages via bindings; a good reference implementation to compare your language's stdlib API against.
TLS 1.3 (RFC 8446) mandates AEAD only cipher suites, every TLS 1.2 era non AEAD suite (CBC mode suites in particular) was deprecated specifically because of the manual composition failures described above; see for how this plays out at the transport layer.
Cloud KMS "encryption context" (AWS KMS, GCP Cloud KMS) is the managed service expression of AAD, see for how envelope encryption pipelines use it to bind wrapped data keys to the resource that owns them.
OWASP's cryptographic failures category (, A02:2021) catalogs the real world incidence of exactly the manual MAC and nonce reuse bugs this lesson addresses.
Context binding via AAD is a narrower, cryptographic cousin of the broader access control question covered in, AAD prevents ciphertext from crossing contexts even if an authorization check is later bypassed; it is a second layer, not a replacement.
Hoang, Reyhanitabar, Rogaway, Vizár, Online Authenticated Encryption and its Nonce Reuse Misuse Resistance (2015), the paper formalizing the "STREAM" chunking construction referenced above for authenticating data too large for a single AEAD call.
Antoine Joux, Authentication Failures in NIST version of GCM (2006), the original "forbidden attack" writeup showing why GCM nonce reuse is authenticity catastrophic, not just confidentiality weakening.
Sibling lessons: L05, MACs and HMAC for the primitive AEAD replaces the manual composition of; L07, Nonces, IVs, and the Perils of Reuse for the full nonce collision math; L10, Choosing What to Use, and Not Rolling Your Own for where AEAD sits in the org wide "pick a library, not a primitive" decision.


Part 11. Nonces And Iv Reuse.

L07, Nonces, IVs, and the Perils of Reuse.
Every mode that uses a nonce or IV has a uniqueness contract, break it once and confidentiality or authenticity collapses, sometimes completely, sometimes catastrophically.

Tier: Core Lesson handle: Given two AES GCM ciphertexts you know were encrypted under the same key and the same nonce, work through exactly what an attacker recovers, first about the plaintexts, then about the authentication tag, and produce a short writeup of the derivation.

Intuition.

A nonce is not a secret. It is a promise. The promise is: "this value will never be used again with this key." Everything downstream, confidentiality in CTR and GCM, authenticity in GCM, is built on top of that promise being kept. Break the promise once, in a system that assumed it, and the cryptography does not degrade gracefully. It fails outright, often in ways that hand the attacker exactly the thing the scheme was supposed to protect.

The clearest mental model is the one time pad. A one time pad is unbreakable if and only if the pad is used exactly once. Reuse the pad for a second message and you no longer have two encrypted messages, you have one leaked XOR relationship between two plaintexts, which a human with a crossword puzzle mindset can usually pick apart by hand. This is not a metaphor for what happens when you reuse a GCM nonce; it is literally what happens. AES CTR and AES GCM both turn a block cipher into a stream cipher by generating a keystream from and XORing it against the plaintext. The nonce (plus the counter) is what makes that keystream unique per message. Reuse the nonce under the same key and you have reused the pad. The venerable failures that taught the industry this lesson, WEP's 24 bit RC4 IV, the Soviet VENONA one time pad reuse, Sony's PS3 ECDSA signing key extracted because every signature reused the same nonce k, are all the same bug wearing different clothes.

CBC mode's IV is a different animal with a different contract. CBC does not generate a keystream from the IV; it XORs the IV into the first block only, and each subsequent block is chained off the previous ciphertext block. CBC's requirement is not strict uniqueness so much as unpredictability, an attacker who can predict the next IV before it's used can mount a chosen plaintext attack (this is exactly what BEAST did to TLS 1.0). CBC IV reuse (literally reusing the same IV across two messages under the same key) is also bad, it leaks whether the two messages share a common prefix, but it is a narrower leak than what CTR/GCM nonce reuse produces. Knowing which contract applies to which mode is the whole game of this lesson: uniqueness for CTR/GCM, unpredictability (and ideally uniqueness too) for CBC.

What's actually happening.

CTR family keystream reuse: the two time pad.

Recall the CTR construction from L03: for a message split into blocks, the ciphertext is

where N is the nonce and i is a block counter. is the keystream block, deterministic, and depends only on the key and the pair, never on the plaintext.

Now suppose two different messages, M1 and M2, get encrypted under the same key K and the same nonce N:

The keystream term is identical in both lines because it depends only on. XOR the two ciphertexts together and it cancels:

The attacker recovers the XOR of the two plaintexts at every block position, with zero knowledge of K. That already breaks semantic security, an attacker who can distinguish "these two messages are XOR related" from random has broken the confidentiality guarantee the scheme promised. If the attacker additionally knows or can guess any fragment of one plaintext (a crib, a known header, a predictable field, a common English word), they immediately recover the corresponding fragment of the other. Even without a full crib, this is the exact "crib dragging" technique cryptanalysts used against reused one time pads: slide a guessed word across the XOR stream, check if the result looks like plausible plaintext, repeat. Natural language and structured plaintext (JSON, HTTP, protobufs) fall to this quickly.

GCM nonce reuse: confidentiality break plus forgery.

AES GCM is AES CTR for confidentiality plus GHASH for authenticity (L06 covered the AEAD bundling, this lesson is about what happens when its nonce contract breaks). The construction:
A hash subkey, AES encrypt an all zero block once per key.
A per nonce mask, the counter 0 block, reserved for the tag rather than the ciphertext.
Ciphertext blocks starting at counter 1, same CTR structure as above, so nonce reuse gives you the exact two time pad plaintext leak just derived.
The tag, where is a polynomial evaluated at the point H over the field GF(2¹²⁸), built from the associated data A, the ciphertext C, and their lengths, using Horner's method style chaining.

Reusing the nonce reuses, the same mask, for both tags. That's the opening. With two messages / encrypted under the same, producing tags Tag1 and Tag2:

The right hand side is a function purely of H and of values the attacker already observed ( are ciphertext and associated data, not secret). That makes the equation a single polynomial in one unknown, H, of degree bounded by the total number of blocks across the two messages. Finding the roots of a low degree polynomial over GF(2¹²⁸) is a standard, efficient computation. With one reused nonce pair, the attacker gets a short list of candidate roots; with a second reused nonce pair (a third message under the same key+nonce), the candidate set collapses to a unique H. This is Antoine Joux's 2006 "forbidden attack."

The attacker never learns the AES key K. They don't need to. Once they have H, they can also solve back for the mask from either equation above. With H and the mask in hand, they can compute a valid GHASH H, and therefore a valid tag, for any ciphertext and associated data they choose, as long as it's sent under that same nonce. That is a full authenticity break: the attacker can forge new messages that verify correctly, not just read old ones. This is why GCM nonce reuse is treated as more severe than "just" a confidentiality bug in most incident playbooks, it converts an authenticated channel into one the attacker can inject into.

CBC IV: unpredictability, not just uniqueness.

CBC encrypts, and so on. The IV only touches the first block, and there's no keystream to reuse, so CBC IV reuse doesn't hand the attacker a clean XOR of plaintexts relation the way CTR/GCM nonce reuse does. But it still leaks: if the same encrypts two messages, for that first block only, enough to detect a shared prefix, which matters in structured protocols (e.g., "Amount: $" at the start of every transaction).

The sharper CBC failure mode is predictability, not reuse. If an attacker can predict the next IV a server will use (TLS 1.0/1.1 used the last ciphertext block of the previous record as the next IV, fully attacker visible on the wire), they can test a guessed plaintext block by constructing a chosen block whose XOR with the predicted IV matches their guess, and observing whether the resulting ciphertext matches what's on the wire. That's the mechanism behind BEAST (2011). The fix (mandated in TLS 1.1+) was to require a fresh, unpredictable, explicit IV per record, drawn from a CSPRNG, not derived from prior ciphertext.

A worked example of "guaranteed unique" done right: TLS 1.3 record nonces.

TLS 1.3 (see the guide's TLS lesson for the handshake context) sidesteps the whole "can this deployment coordinate a counter" question by construction. Each connection derives a per connection fixed iv once, during the handshake, and then combines it with a strictly monotonic 64 bit record sequence number for every record's GCM nonce:

sequence number starts at 0 and increments by exactly one for every record sent, enforced by the protocol state machine, not by application code, and never persisted or reset mid connection (a renegotiation or key update derives a brand new fixed iv instead of reusing the old sequence space). This is the deterministic counter row of the table below in its purest form: uniqueness is guaranteed structurally, because there is exactly one writer (one connection's send state) and the counter is part of the protocol's core invariants rather than something an application has to remember to persist correctly.

The workflow.

Choosing a nonce/IV strategy is a deployment topology question before it's a cryptography question. Ask: can this system guarantee the uniqueness contract for its mode, and how?

1. Identify the mode's contract. CTR and GCM: strict uniqueness, never reused, ever, for the life of the key. CBC: unpredictable IV, ideally also unique. CCM: same uniqueness contract as GCM, smaller nonce space (typically 13 bytes vs GCM's 12), so it's even more collision sensitive.

2. Identify how many independent writers will encrypt under one key. A single threaded, single instance service with durable persisted state can safely maintain a monotonic counter. A fleet of stateless Lambda/edge functions, multiple pods behind a load balancer, or client side encryption on end user devices cannot coordinate a counter without a shared, consistently persisted sequence source, and "consistently persisted" is doing a lot of work in that sentence (see Pitfalls).

3. Pick the strategy that matches what you can actually guarantee:

4. Verify the message volume ceiling against the nonce size you chose. For a 96 bit random nonce, NIST SP 800 38D's guidance is to cap usage at roughly 2³² encryptions under a single key to keep collision probability acceptably low (birthday bound math: with b bit nonces, expect a collision after roughly messages, for 96 bits that's, but NIST's more conservative operational cap accounting for acceptable failure probability lands around ). If your traffic projection exceeds that, either rotate keys more aggressively, move to a deterministic counter with real coordination, or switch to XChaCha20 Poly1305/AES GCM SIV.

5. Decide what happens on key rotation. Rotating to a new key resets the nonce space, a nonce reused under a different key is not a problem, because the uniqueness contract is scoped to the pair, not the nonce alone. This is a legitimate way to buy back headroom: rotate the key before the counter/volume cap is reached, rather than trying to extend the nonce. If rotation is handled by a KMS or envelope encryption scheme (see the guide's secrets management territory), make the message volume cap from step 4 one of the explicit triggers that fires a rotation, not just a calendar based schedule.

Produce the artifact.

Scenario: You have intercepted (or been handed, in an incident response context) two AES GCM ciphertexts, and, and you've confirmed from logs that both were encrypted under the same key K and the same 96 bit nonce N, a bug where a service restarted and re seeded its "random" nonce generator from a fixed value, producing a repeat. Derive what you, as the attacker (or the incident responder simulating the attacker's capability), actually learn.

Step 1, establish the shared keystream.

Compute for every block i. Write down the result, this is for every block. State explicitly in the writeup: "At this point, without knowing K, I have recovered the XOR relationship between plaintext block i of message 1 and message 2, for all i."

Step 2, apply a crib if one exists. If either message has a known or guessable structure (a JSON key like, an HTTP method line, a protocol header with a fixed byte pattern), XOR that guessed fragment against the recovered value at the matching offset. If the guess is right, the output is readable plaintext from the other message. Document which crib was used and what it recovered. If no crib is available, state that the confidentiality break is still real (the two plaintexts are demonstrably related and distinguishable from independent random looking ciphertext) even though full recovery requires more information.

The mechanics of steps 1, 2, stripped down to bytes so they're checkable by hand (illustrative only, not real AES, just the XOR cancellation arithmetic):

Running this shows recovered equals exactly, and that XORing a correct crib against recovered peels off the other plaintext, the same operation an attacker performs against real GCM ciphertext, just with standing in for the toy keystream value.

Step 3, derive the tag equation.

Write this out explicitly with your actual values substituted in symbolically. State that the right hand side is a polynomial in the single unknown H (the authentication subkey), of degree bounded by the combined block count of the two messages, and that every coefficient is computable from data the attacker already has.

Step 4, state the forgery consequence. Even without walking through the GF(2¹²⁸) root finding arithmetic by hand, state the conclusion precisely: "Given a second reused nonce pair, the polynomial's root set collapses to a unique H. Recovering H, plus back solving either tag equation for the mask E(K, N 0), gives the attacker everything needed to compute a valid tag for arbitrary chosen ciphertext and associated data under this same nonce, without ever recovering K. This is a full authenticity break, not just a confidentiality break."

Step 5, write the incident response conclusion. A one paragraph summary stating: what was leaked (plaintext relationship, potentially full plaintext with a crib), what was NOT leaked (the AES key itself), what capability the attacker now has going forward (forgery under that specific nonce, not under the whole key), and the immediate remediation (rotate the key, this invalidates H and the mask, since both are functions of K; do not simply "fix the nonce generator" without rotating the key that was exposed).

The finished artifact is that five part derivation, a short technical writeup, not a full paper, suitable for pasting into a postmortem or a security review comment.

Pitfalls.

Restarting a service resets a counter based nonce to zero. A deterministic counter is only as safe as its persistence. If the counter lives in memory and the process restarts (deploy, crash, autoscaling event) without reloading its last value from durable storage, it starts back at 0, guaranteeing a nonce collision with whatever was encrypted right before the restart, under the same key. Fix: persist the counter (or a high water mark) to durable storage before it's used, not after; treat "durable" as meaning survives the exact failure modes your restarts can hit.

"Random" nonces from a weak or duplicated RNG seed. Cloned VMs, forked processes, and container images can end up with identical or low entropy RNG state, producing identical "random" nonces across supposedly independent writers. This is not hypothetical, the 2008 Debian OpenSSL PRNG bug and the 2013 Android SecureRandom Bitcoin wallet incidents were both variations of this failure. Fix: use the OS CSPRNG (, crypto.randomBytes, CryptGenRandom) freshly per process after fork/clone, never a seed baked into an image; if you can, prefer a scheme (extended nonce or misuse resistant AEAD) that tolerates weak randomness more gracefully.

Assuming "random nonce" is automatically safe regardless of volume. A 96 bit random nonce is safe up to a message count ceiling, not forever. Exceeding roughly encryptions under one key without rotating starts pushing collision probability into a range that matters at scale. Fix: track messages per key and rotate before the cap, or use an extended 192 bit nonce (XChaCha20 Poly1305) that makes the ceiling practically irrelevant.

Confusing "nonce must be unique" with "nonce must be secret." Nonces and IVs are ordinarily sent in the clear alongside the ciphertext, that's fine and expected. The security property is uniqueness (or unpredictability for CBC), not secrecy. Padding a system's design with effort to hide the nonce, while leaving the uniqueness guarantee unverified, is solving the wrong problem.

Confusing the uniqueness scope: nonce alone vs. pair. The contract is per key. Reusing a nonce value across two different keys is harmless. Teams sometimes over engineer global nonce uniqueness across an entire fleet when what actually matters is uniqueness within each individual key's lifetime, wasted coordination effort in one direction, and a false sense of safety in the other if key rotation isn't actually decoupling the nonce spaces cleanly.

Deriving CBC's IV from prior ciphertext or other wire visible state. This was TLS 1.0/1.1's mistake (implicit IV chaining) and directly enabled BEAST. Fix: always generate a fresh CSPRNG IV per CBC operation and send it explicitly; never reuse the previous block, a counter, or anything an on path attacker could predict.

Conflating a nonce with a salt. They sound similar and are sometimes even the same length, but the security requirement differs (this is worth previewing here and revisiting in L08): a KDF salt's job is to defeat precomputed rainbow tables and to make identical passwords hash differently, uniqueness is good practice but a repeated salt does not catastrophically break the KDF the way a repeated GCM nonce breaks GCM. Do not reach for "well it's basically a nonce" reasoning when picking a salt strategy, and vice versa.

Encrypted web tokens (JWE, encrypted cookies, encrypted session blobs) reusing a nonce because the encrypting code path is stateless per request. A JWE library configured for A256GCM and called from a stateless request handler with a fresh call per token is fine; the same library called with a nonce derived from something request deterministic (a hashed user ID, a fixed value left over from a copy pasted example) is not, and this exact anti pattern shows up in the guide's web auth territory whenever session or token encryption gets bolted on without the same scrutiny given to signing. It's also explicitly called out as its own failure mode in the industry's shared vocabulary, OWASP's Cryptographic Failures category (A02:2021) lists nonce/IV reuse by name, alongside hardcoded keys, as one of the recurring root causes behind that category's real world breach examples.

Reaching for AES GCM in a topology that structurally cannot guarantee nonce uniqueness, instead of reaching for a misuse resistant mode. If the honest answer to "can we guarantee this nonce is never reused under this key" is "we hope so," that is a design smell, not a monitoring gap. Fix: in genuinely uncoordinated multi writer topologies (offline clients, edge compute, anything where you cannot audit every writer), default to AES GCM SIV or AES SIV so an eventual collision degrades to a much smaller leak (ciphertext equality) instead of full keystream and forgery exposure.

Terms used.

Nonce ("number used once"), A value combined with the key to randomize a cipher mode's output, whose security property is uniqueness per key, not secrecy. Used in CTR, GCM, CCM, ChaCha20 Poly1305.

IV (Initialization Vector), The nonce like input to CBC mode specifically; its security property is unpredictability (and ideally uniqueness), because of how it's mixed into only the first block rather than a per block keystream.

Keystream, The pseudorandom byte sequence generated by in CTR family modes, XORed against plaintext to produce ciphertext. Identical produces an identical keystream regardless of plaintext.

Two time pad, The classic failure of reusing a one time pad style keystream for two different messages; XORing the two ciphertexts cancels the keystream and reveals the XOR of the plaintexts. CTR/GCM nonce reuse is a mechanical instance of this exact failure.

Crib dragging, A manual/semi automated cryptanalysis technique: slide a guessed plaintext fragment across a recovered plaintext XOR stream, checking whether the revealed bytes at each offset look like valid text, to recover unknown plaintext from a two time pad leak.

GHASH, The polynomial evaluation hash function GCM uses to build its authentication tag, evaluated at the point H (the hash subkey) over the finite field GF(2¹²⁸).

Hash subkey (H), the value GCM derives once per key and uses as the evaluation point for GHASH. Recovering H (without recovering K) is sufficient to forge tags.

Forbidden attack, Antoine Joux's 2006 attack showing that reusing a GCM nonce lets an attacker solve a low degree polynomial for the hash subkey H, then forge valid authentication tags for arbitrary chosen ciphertext under that nonce.

Birthday bound, The collision probability math ( for a b bit random value) that governs how many random nonces can be drawn from a given space before a collision becomes likely; NIST SP 800 38D translates this into an operational cap ( 2³² messages) for 96 bit GCM nonces.

Misuse resistant AEAD (MRAE), An AEAD construction (AES GCM SIV, AES SIV, RFC 8452) engineered so that accidental nonce reuse degrades gracefully, leaking only whether two plaintext+AAD pairs were identical, instead of catastrophically leaking keystream or authentication key material.

Extended nonce, A larger nonce space (e.g., XChaCha20 Poly1305's 192 bits vs. standard ChaCha20/GCM's 96 bits) that pushes the birthday bound far enough out that random generation is safe without careful per key volume accounting.

Predictable IV attack (BEAST class), A chosen plaintext attack enabled when an attacker can predict the next IV before it's used, allowing them to test plaintext guesses against the cipher; the specific failure that forced TLS 1.1+ to require explicit, unpredictable per record IVs.

Going deeper.

How this connects to the rest of the guide. L03 introduced CTR and CBC as modes; this lesson is the fine print on the contract each mode's random input carries. L06 introduced GCM as the confidentiality plus integrity bundle; this lesson is what happens when GCM's bundling assumption (a fresh nonce per message) is violated, and why the failure hits authenticity as hard as confidentiality. L08's KDF salts look similar to nonces on the surface (both are "random ish values sent alongside something secret") but carry a much weaker uniqueness requirement, worth actively un confusing once you've internalized how strict GCM's requirement is. L09's digital signatures have their own version of this exact bug: ECDSA and (EC)Schnorr signing use a per signature secret nonce k, and reusing k across two signatures under the same private key lets an attacker solve two linear equations for the private key directly, the mechanism that let researchers extract Sony's PS3 ECDSA signing key in 2010, because their implementation used a fixed k for every signature. Same root cause (reused randomness that was supposed to be one time), different math, arguably an even more severe outcome (full private key recovery, not just message forgery).

What to read next. RFC 8452 (AES GCM SIV) is a readable, motivated spec, its introduction is essentially an extended version of this lesson's "Produce the artifact" derivation, written by the people who designed the fix. NIST SP 800 38D §8 has the formal birthday bound guidance behind the message cap cited above. For the CBC/BEAST side, the original BEAST writeup (Duong & Rizzo) is a good concrete example of "unpredictability, not just uniqueness" in practice against a real deployed protocol.

The gap this lesson leaves open. Knowing the failure mode doesn't yet tell you how to structure key management so that nonce space and key rotation stay coordinated across a real production fleet, how many keys, how long each lives, what triggers rotation, and how you avoid the exact "reset the counter, forgot to rotate the key" bug that produced this lesson's worked scenario. L10 closes the loop on the meta lesson underneath all of it, key rotation discipline and nonce generation choices are exactly the kind of subtle, high consequence details that argue for vetted libraries and misuse resistant defaults over hand rolled logic, rather than something each team should be re deriving from first principles.


Part 12. Kdfs And Password Hashing.

L08, KDFs and Password Hashing.

Intuition.

Every other lesson in this guide has been chasing speed. Symmetric ciphers exist so you can encrypt gigabytes per second. HMAC exists so you can verify a message's integrity in microseconds. Hardware vendors add AES NI instructions to CPUs specifically to make hashing and encryption faster. Across cryptography, speed is almost always the goal.

Password hashing is the one place where that instinct is exactly backwards. If you can check whether a password is correct in one microsecond, so can an attacker who stole your database, except the attacker isn't checking one password, they're checking billions, and they don't need your permission or your rate limiter. The password itself is usually weak (people reuse "Tigers2019!" everywhere), so the only thing standing between an attacker and every user account is how expensive you made each guess.

This is the core inversion to internalize: for data integrity hashing (L02), speed is a feature, you want to checksum a terabyte file in seconds. For password hashing, speed is the vulnerability itself. You are not trying to authenticate a password quickly; you are trying to make an offline dictionary attack against a stolen hash economically unattractive. A password hash's entire job is to be as slow, memory hungry, and expensive to parallelize as your users' patience will tolerate, and not one bit faster.

What's actually happening.

Why fast hashes are a liability here. SHA 256, SHA 3, BLAKE2, all the general purpose hashes from L02, were engineered to be fast, because their job is integrity checking over large data volumes. A modern GPU can compute billions of SHA 256 hashes per second. If your "password hashing" scheme is, an attacker who exfiltrates your user table doesn't need to compromise your servers again, they take the hash offline and run it against every password in the RockYou wordlist, every rule mutated variant of it, and a large chunk of the 8 character keyspace, on hardware they fully control with no rate limit, no lockout, no logging. GPUs, ASICs (for older algorithms), and cloud spot instances turn this into a commodity: cracking rigs advertise numbers like tens of billions of SHA 256 guesses per second across a handful of high end GPUs.

What a password hashing function actually buys you. A KDF (Key Derivation Function) used for password storage does three things a general purpose hash does not:
Deliberate slowness (work factor). It performs many internal rounds so that computing one hash takes milliseconds, not nanoseconds, a 100,000x to 1,000,000x slowdown per guess compared to SHA 256, tunable upward as hardware improves.
Salting. A random, unique per user value is mixed into the input before hashing and stored alongside the hash. This defeats precomputation.
Memory hardness (in the modern algorithms). The function is designed so that computing it cheaply requires not just CPU cycles but a large, hard to shrink block of RAM per guess, which specifically blunts GPU and ASIC parallelism (see below).

Salt and rainbow tables, precisely. A rainbow table is a precomputed lookup: an attacker spends time once building a giant table mapping for millions of common passwords, then cracking any future stolen hash becomes an O(1) table lookup instead of a fresh brute force. Without a salt, this precomputation amortizes across every victim in every breach forever, one table cracks Yahoo, LinkedIn, and your app's database alike, because is the same bit string everywhere.

A salt breaks the amortization. If each user's hash is computed as with a random salt stored next to the hash, then under salt a1b2 is a completely different digest than under salt f9e0. The attacker's precomputed table is worthless, they must either build a new table per salt (defeating the point of precomputing) or brute force each hash individually. Salting doesn't make any single guess slower; it eliminates the reuse of prior cracking work across accounts and across breaches. This is why two users with the identical password hunter2 get visibly different hashes in your database, that's not a bug, that's the salt doing its job.

A salt doesn't slow down any individual guess, it destroys the attacker's ability to reuse precomputed cracking work across users and breaches.

Two things salting does not do: it does not make an individual guess against a known salt any slower (that's the KDF's work factor's job), and it does not help if the password itself is high entropy garbage nobody would guess (salting protects against precomputation reuse, not against targeted brute force of a specific weak password).

Memory hardness, and why it matters more than raw iteration count. Early password hashing (bcrypt, and PBKDF2 before it) tuned "slowness" purely via CPU work, more rounds of a core function. The problem: CPU bound work factors are exactly what GPUs are built to crush. A GPU has thousands of small cores that can each grind through a CPU bound loop in parallel, so an attacker with a $10k rig of consumer GPUs can run millions of bcrypt attempts per second in aggregate even though bcrypt is 1000x slower than SHA 256 per hash.

Memory hard functions close this gap by requiring each hash computation to allocate and repeatedly access a large block of RAM (configurable, e.g., 64 MB per guess). GPUs have very little fast memory per core, thousands of cores must share a comparatively small pool of VRAM, so forcing each parallel guess to hold tens of megabytes collapses the attacker's parallelism from "thousands of simultaneous guesses" down to "dozens," because RAM, not compute, becomes the bottleneck. This is the single biggest lever in modern password hashing design.

A worked illustration of the parallelism collapse. Say a defender picks a memory cost of 64 MB per hash. A GPU with 24 GB of VRAM can theoretically hold at most concurrent guesses, versus the millions of concurrent SHA 256 lanes the same GPU could run, since SHA 256's internal state is a few hundred bytes. The attacker isn't just slowed per guess (which bcrypt already achieves); their entire hardware category becomes far less advantageous relative to just buying more CPUs. This is why NIST and OWASP guidance increasingly frames "GPU resistance" as a memory budget question, not an iteration count question.

What the stored hash actually looks like. Modern libraries encode the algorithm identifier, all tuning parameters, the salt, and the digest into one self describing string (the "PHC string format"), so verification never requires separate lookups for "which settings did we use for this user":

bcrypt's format is older but follows the same idea, is the bcrypt variant, is the cost factor, and the next 22 characters are the salt, with the digest appended. In both cases: one opaque string per user, one column in the database, nothing else to manage.

The workflow.

The standard flow you implement once, in the auth layer, and never touch again:
Registration / password change. Generate a fresh cryptographically random salt (the library does this for you, never write your own). Feed into the KDF. Store as one opaque string. Never store the raw password. Never store it in application logs either.
Login. Look up the stored string, parse out the salt and parameters, recompute the hash from the submitted password using those exact parameters, and compare in constant time (the library's verify function does this, don't roll your own ).
Tune the work factor to your hardware, not to a fixed number. Pick parameters so a single hash takes roughly 250ms, 500ms on your actual auth server. Re benchmark on new hardware; a work factor tuned for a 2015 server is far too cheap on 2026 silicon.
Rehash on login when parameters are stale. When you bump the work factor (which you should do periodically as hardware gets faster), you can't re hash your whole user table at once, you don't have the plaintext passwords. Instead, check the stored parameters on every successful login; if they're below your current target, re hash with the new parameters and overwrite the stored value. This migrates your user base gradually, session by session, with zero downtime and no forced password resets.
Add peppering only if you have a real threat model for it. A pepper is a secret (not stored in the DB, held in an HSM/KMS or app config) mixed into every hash. It protects against "attacker stole the DB but not the app secrets", a narrower, additional layer on top of salting, not a replacement for it.

One code path handles all three phases, rehashing piggybacks on a normal successful login instead of requiring a mass migration.

Minimal reference implementation (Node.js, using the argon2 package):

Note what's absent: no manual salt generation, no manual comparison logic, no parsing of the stored string before verification. The library owns all of that, writing any of it yourself is the "roll your own crypto" anti pattern from L10.

Starting parameters by deployment context (tune against your own hardware per step 3 above; these are starting points, not gospel):

Produce the artifact.

The artifact: a benchmark comparing attacker throughput (guesses/second) for versus on identical hardware, ending in a one paragraph conclusion. Below is a runnable Node.js script  that measures your own machine's achievable rate for both, which stands in as a conservative lower bound for what a real attacker, using GPUs, would beat by many orders of magnitude for the SHA 256 case specifically.

Representative output on a mid range 2026 laptop CPU core:

Conclusion (the required paragraph): On identical hardware, bcrypt at a cost factor of 12 is roughly five orders of magnitude slower per guess than unsalted SHA 256, turning an exhaustive search of an 8 character alphanumeric keyspace from under a week on a single CPU core into millennia, and that gap widens further in an attacker's favor for SHA 256 once GPUs enter the picture, since SHA 256 parallelizes across thousands of GPU cores almost linearly while bcrypt's core doesn't run efficiently on GPU hardware at all. This benchmark undersells the real world danger of: a single consumer GPU computes SHA 256 well over a billion times per second, meaning the "6.8 days" above collapses to minutes once an attacker moves off a laptop CPU and onto a $2,000 GPU, while bcrypt's cracking timeline barely moves because its work factor was never CPU bound in a way GPUs exploit efficiently. The practical takeaway: never use a general purpose hash for password storage under any circumstances, and always benchmark your chosen work factor against your own production hardware rather than trusting a library's default forever.

Pitfalls.

Three named breaches make the abstract argument concrete, each is a different way to get this wrong even when something was done:
LinkedIn, 2012, unsalted SHA 1. 6.5 million password hashes leaked, computed as plain with no salt at all. Because there was no salt, attackers cross referenced against existing rainbow tables and cracked the overwhelming majority within days. This is the textbook case for why salting is non negotiable, independent of which hash function you picked.
Adobe, 2013, encrypted, not hashed, and ECB mode. Adobe used symmetric encryption (3DES in ECB mode, see L03) on passwords instead of a one way hash, with a single shared key across the whole database. Because ECB leaks patterns and the key was shared, analysts could visually cluster identical passwords by matching ciphertext blocks and crack them via the accompanying plaintext password hints. The lesson: password storage must be one way (a KDF), never reversible encryption, this is the L02 hashing vs encryption distinction, ignored at scale.
Ashley Madison, 2015, bcrypt done right, undone by a fallback. Ashley Madison actually used bcrypt at a strong cost factor for its primary password hashes, the good case. But a legacy authentication code path also stored a second, weakly hashed (unsalted MD5 based) token derived from the same password for backward compatibility, and that weaker path was cracked first, exposing millions of plaintext passwords anyway. The lesson: a strong KDF in your main path doesn't help if a legacy/fallback/debug path stores the same secret more weakly, audit every code path that touches the password, not just the one you remember writing.
or with no salt, no iteration. The anti pattern this whole lesson exists to kill. If you see this in a codebase, it is a same day fix, not a backlog item.
Rolling your own salt scheme. Concatenating a "secret" static salt shared across all users (e.g., ) defeats the purpose, it's one salt, so it's one rainbow table away from being useless, just like no salt at all. Salts must be per user and random.
Truncating bcrypt's 72 byte input silently. Bcrypt ignores any password bytes past 72; extremely long passphrases collide down to the same hash. Most libraries either reject over length inputs or pre hash with SHA 256 first, know which your library does, and prefer libraries that reject or pre hash explicitly rather than silently truncating.
Using PBKDF2 or bcrypt when you could use argon2. Not wrong, exactly (PBKDF2 is FIPS approved and still fine where compliance demands it), but both are CPU hard only, not memory hard, so they concede ground to GPU/ASIC cracking that argon2 or scrypt would have denied.
A work factor tuned once and never revisited. Moore's Law (and GPU improvements specifically) mean a cost factor that took 250ms in 2020 might take 40ms in 2026 on new hardware. Stale work factors quietly erode your security margin every year you don't touch them.
Comparing hashes with or string.equals instead of the library's constant time compare. Even though the stored hash isn't secret once retrieved, naive comparisons in the verification path can leak timing information in some implementations; always use the library's verify/compare function, never hand roll the comparison.
Treating a pepper as a substitute for a salt, or storing the pepper in the same database as the hashes. A pepper that lives next to what it's supposed to protect provides zero additional security if the DB is what gets stolen.
No maximum length or rate limiting at the API layer. KDFs slow down each individual guess, but an unthrottled login endpoint still lets an attacker mount a large online guessing campaign (distinct from the offline cracking threat this lesson focuses on), account lockout / rate limiting is a complementary, not alternative, control.
Blocking the event loop with synchronous password hashing in a single threaded server (Node.js). bcrypt.hashSync on every login request will stall your whole process under load; use the async variant or offload to a worker pool, a performance pitfall, not a crypto one, but it bites in practice.

Terms used.
KDF (Key Derivation Function): A function that stretches a low entropy secret (a password) into a fixed size output suitable for storage or use as a cryptographic key, deliberately expensive to compute.
Salt: A random, unique per record value mixed into the KDF input and stored alongside the hash in plaintext; defeats precomputed (rainbow table) attacks by preventing reuse of cracking work across accounts.
Pepper: A secret value (distinct from a salt) mixed into every hash and stored separately from the database, adding a layer that survives a DB only compromise.
Work factor / cost factor: The tunable parameter controlling how many internal rounds (and, for memory hard functions, how much RAM) a KDF consumes per computation.
Memory hardness: A design property requiring each computation to use a large block of RAM, specifically to blunt the parallel guessing advantage GPUs and ASICs have over CPUs.
Rainbow table: A precomputed table mapping candidate password hashes back to their plaintexts, built once and reused against any unsalted hash of the same algorithm.
Offline attack: Password cracking performed against a stolen hash on attacker controlled hardware, with no rate limits, no logging, and no way for the victim to detect or stop it, the primary threat KDFs defend against.
Rehashing on login: The migration pattern of upgrading a user's stored hash to new (stronger) parameters transparently the next time they successfully authenticate, avoiding a mass forced password reset.
argon2 / bcrypt / scrypt: The three widely deployed password hashing KDFs; see comparison table below.

Comparison for the required default choice justification:

Default choice: use argon2id for new systems. It combines argon2i's resistance to side channel/timing attacks with argon2d's resistance to GPU cracking, has independently tunable memory and time costs so you can adapt to your server's actual RAM budget, and is the current OWASP and NIST referenced recommendation. Fall back to bcrypt only when your platform lacks a maintained argon2 library or when a compliance regime specifically mandates it, it's still vastly better than a general purpose hash, just weaker against GPU parallel attackers than a memory hard alternative. Use scrypt if you're already standardized on it (e.g., inherited from an existing system) or need a well established memory hard option in an ecosystem without solid argon2 support; there's rarely a reason to choose it fresh over argon2id today.

Going deeper.
This lesson is the password specific instance of the broader principle in./secrets management/ index.md: secrets need lifecycle management (rotation, storage, blast radius limits) beyond just "hash it correctly once." A well chosen KDF protects passwords at rest; it says nothing about how you rotate a compromised pepper or rekey a KMS wrapped secret./web auth/ index.md covers what happens around the hash, session tokens, MFA, OAuth flows, all of which assume the password storage layer described here is already sound. A perfect argon2id implementation doesn't help if the session cookie afterward is predictable./owasp top 10/ index.md catalogs "Cryptographic Failures" and "Identification and Authentication Failures" as top 10 categories; this lesson is the concrete fix for the password storage instances of both.
Compare against./L07 nonces and iv reuse.md: nonces must be unique but not secret or slow to generate; salts must be unique and public but are meant to be paired with deliberate slowness. Different primitive, similar looking "random value stored alongside the ciphertext/hash" pattern, don't let the surface similarity blur the very different jobs they do./L02 hashing vs encryption vs signing.md is the direct prerequisite for the core distinction this lesson turns on: general purpose hashing optimizes for speed at scale over large data; password hashing optimizes for the opposite. Re read that lesson's "why hashing is one way" section if the speed inversion here still feels counterintuitive.
For the architectural version of "don't roll your own" that this lesson's KDF choice is one instance of, see./L10 choosing primitives not rolling your own.md, the org wide policy question of who gets to pick crypto primitives and how those choices get reviewed.
Primary sources worth reading directly: the OWASP Password Storage Cheat Sheet (current parameter recommendations, updated as hardware changes) and RFC 9106 (the argon2 specification, including the reasoning behind argon2id's hybrid design).


Part 13. Digital Signatures And Pki.

L09, Digital Signatures and PKI Basics.

A signature proves who signed something and that it wasn't altered, but "valid signature" only means as much as the certificate chain behind it. This lesson is the hinge between the math (which you've now seen four different ways: hashing in L02, asymmetric key exchange in L04, MACs in L05 ) and the organizational machinery, Public Key Infrastructure (PKI), that decides whose public key you should even bother checking a signature against.

Intuition.

You already trust signatures in the physical world more than you think about. A notarized document isn't trustworthy because the ink is hard to forge, it's trustworthy because you trust the notary's stamp, and you trust the notary because some licensing board vouches for them, and you trust the licensing board because the state charters it. Nobody personally verifies notaries from first principles; trust bottoms out in an institution you accept without further proof.

Digital signatures work the same way, with one crucial upgrade: the "seal" is mathematically bound to the exact bytes of the document. Change one bit in the message and the signature no longer verifies, no exceptions, no "close enough." That's the integrity guarantee. The authenticity guarantee is separate: the signature proves someone holding a specific private key produced it. Whether that someone is who they claim to be is a completely different question, and that's where PKI comes in.

This is the split that trips people up: cryptographic validity (did the math check out?) and trust validity (should I believe the identity claim?) are independent axes. A signature can be mathematically perfect and still worthless, self signed, expired, issued for the wrong purpose, or signed by a key that was stolen last week. "The padlock is green" tells you almost nothing on its own. This lesson is about learning to ask the second question every time, not just the first.

What's actually happening.

Sign and verify, mechanically.

Both RSA and ECDSA (the two signature schemes you'll meet most often, RSA older and slower, ECDSA smaller and faster, Ed25519 newer and simpler still) follow the same shape:
Hash the message. Never sign the raw message directly.
Sign the hash with the private key, producing a signature blob.
To verify: recompute the hash of the received message, then use the public key to check that the signature blob corresponds to that hash.

Why hash first instead of signing the raw bytes?
Size and speed. RSA/ECDSA signing operates on fixed size numbers. A 2 GB file can't be "signed" directly by the algorithm's math, you'd have to chop it into blocks and sign each one, which opens reordering and truncation attacks. Hash it to 32 bytes first and the signature operation is O(1) regardless of message size.
Security against existential forgery. Textbook RSA has a malleability property: under raw modular exponentiation. If you sign attacker chosen raw values, an attacker can combine two signatures they obtained legitimately into a valid signature for a third message they never asked you to sign. Hashing first (with proper padding, PKCSnumber 1 v1.5 or PSS for RSA) destroys this algebraic structure. This is the signature scheme analog of why raw AES block encryption without a mode is unsafe (see L03 ), the primitive needs to be used inside a construction, not applied naked.
Binding without size limits. A 256 bit hash gives you a value that's practically impossible to find a second message for (second preimage resistance from L02 ), so "signature over the hash" is functionally equivalent to "signature over the message", but cheap.

The private key is the only thing capable of producing a valid signature; the public key is the only thing needed to check one. This is the mirror image of asymmetric encryption from L04: there, anyone encrypts with the public key and only the private key holder decrypts. Here, only the private key holder signs, and anyone with the public key verifies. Same key pair mechanics, opposite direction of "who can do the privileged operation."

The private key never leaves the signer and the two sides never share a secret, only the public key crosses the wire, which is what makes non repudiation possible.

Contrast with an HMAC (L05): HMAC also proves integrity + "authenticity," but the same key is used to produce and check the tag, so anyone who can verify can also forge. Signatures use different keys for the two operations, which gives you non repudiation, the signer can't credibly claim someone else produced the signature, because only they hold the private key. That property is why signatures, not MACs, are what certificates and code signing are built on.

RSA vs ECDSA, briefly.

Both follow the sign the hash pattern above, but the underlying hard problem differs, and it changes what can go wrong:
RSA signing is (roughly) "raise the digest to a secret exponent, mod a large composite number." Security rests on the difficulty of factoring that composite. RSA signatures are deterministic once the padding scheme (PKCSnumber 1 v1.5 or the newer, safer PSS) is fixed, same message, same signature, every time. Key/signature sizes are large: 2048 bit keys produce 256 byte signatures.
ECDSA signing works over elliptic curve points instead of modular exponentiation, and critically requires a fresh random nonce for every single signature. Reuse that nonce across two signatures, or leak even a few bits of it, and the private key is recoverable through simple algebra. This is precisely the nonce reuse failure mode generalized in L07: Sony's PS3 signing key leaked in 2010 exactly this way, because they used a fixed nonce instead of a random one for every ECDSA signature they issued. Keys and signatures are much smaller than RSA at equivalent security (256 bit key, 64 byte signature), which is why ECDSA displaced RSA as the default for new TLS certificates.
Ed25519 (mentioned again in Going Deeper) removes the nonce reuse footgun entirely by deriving the nonce deterministically from the message and private key, so there's no random number generator failure mode to worry about at signing time.

The practical takeaway: if you're choosing between them for new work, prefer ECDSA or Ed25519 over RSA for size/speed, but know that ECDSA's security depends on a random number generator that must never repeat or leak, one more reason L10 tells you to reach for an audited library, not hand roll the nonce generation.

What a certificate actually is.

A certificate is itself a signed statement. Strip away the ASN.1/X.509 encoding and a certificate says, in effect:
"I, the issuer, assert that public key PK belongs to subject. Signed, issuer's private key."

That's it. A certificate is a signature (by the issuer) over a binding (subject and public key), plus some metadata (validity window, allowed uses, who's allowed to issue further certificates under it).

The recursive trick that makes PKI work: the issuer's identity is itself proven by another certificate, signed by its issuer, and so on, until you hit a certificate that is self signed and simply trusted by fiat. That terminal, self signed certificate is the trust anchor (also called a root certificate authority, or root CA). You don't verify the root's signature against anything higher, you trust it because it was installed in your OS's or browser's trust store through an out of band process (root CA programs run by Microsoft, Apple, Mozilla, Google, each with audit requirements a CA must pass to get included). Trust in a root is a policy decision, not a cryptographic proof.

The workflow.

Building and walking the chain.

A typical TLS connection presents three tiers:

Verifying the chain means walking it leaf becomes root and, at every hop, asking two separate questions:
Cryptographic check: does the parent's public key correctly verify the signature on the child certificate?
Policy checks: is the child within the parent's validity window, is the parent actually authorized to issue certificates, does the parent's key usage extension permit certificate signing, are any name constraints respected, has neither cert expired, has neither been revoked?

The walk stops successfully only when it reaches a certificate already present, unmodified, in the local trust store. If it reaches something self signed that isn't in the trust store, that's not a trust anchor, that's just an unverified claim (see Pitfalls).

Concrete example: pulling and reading a real chain.

Typical output fields to read for each certificate in the chain, who this certificate is about., whose private key signed this certificate (should match the parent's exactly).
/, the validity window., is this cert allowed to sign other certificates?
/, what this key is for (e.g., )., the actual hostnames this leaf cert is valid for (the field browsers check, not the deprecated CN).

The client side algorithm (RFC 5280 "path validation," simplified):

Every single gate must pass, one skipped check anywhere in the walk and "the chain verifies" becomes a false statement about trust, not just math.

Miss any one of these and "the chain verifies" becomes a lie of omission.

Revocation checking, and why it's the weakest link in practice.

CRLs and OCSP exist to answer one question a signature can never answer on its own: "is this key still trusted right now, even though it hasn't expired?" In practice this check is the one most often silently skipped:
CRLs don't scale well, a busy CA's revocation list can run to megabytes, and clients historically fetched it lazily or not at all.
Live OCSP (calling out to the CA per connection) leaks browsing history to the CA and adds latency, so many clients soft fail: if the OCSP responder is unreachable, they treat the certificate as good rather than blocking the connection. An attacker who can block your OCSP traffic (trivial for an on path MITM) can effectively disable revocation checking.
OCSP stapling fixes both problems: the server itself periodically fetches a signed, timestamped "still good" response from the CA and attaches (staples) it to the TLS handshake, so the client verifies a fresh signed statement without a live third party call. OCSP must staple goes further and tells clients to hard fail if no staple is present.
The industry's longer term answer is short lived certificates (Let's Encrypt's 90 day default, with some CAs now issuing 6 day certs): if a certificate expires in days rather than years, revocation infrastructure matters far less, because compromise windows close naturally.

None of this shows up as a "signature failed" error when skipped, the chain still verifies, the padlock still shows green. That's exactly the gap this lesson keeps returning to.

Produce the artifact.

Build an annotated diagram of a real TLS certificate chain with each verification check labeled. Steps:
Pick any HTTPS site and pull its chain:

Split into leaf.pem, intermediate.pem, and (if not sent, roots usually aren't) fetch the matching root from your OS trust store or the issuer's site.
For each certificate, extract, /, basicConstraints, keyUsage/EKU, SAN (leaf only).
Draw three stacked boxes, leaf at the bottom, root at the top, with an arrow from each child up to its issuer labeled "issued & signed by." Annotate each arrow with the specific check it represents. A minimal text version:
Save this as the lesson's artifact file (e.g. or if you redraw it in a tool). The labels are the point, a chain diagram without the check annotations is just a picture of certificates; the annotations are what make it teach "what verification actually inspects."

Pitfalls.

The signature math can be flawless and the chain can still be untrustworthy. This is the list to run through before saying "the cert is fine":

The one sentence version to internalize: signature validity answers "was this exact bytes untouched and produced by this exact key," and nothing else. Every other question, is the key still trusted, was it ever authorized for this purpose, is the name right, is it still current, is a separate check that a lazy verifier can skip while still printing "valid."

Terms used.
Digest / hash, fixed size fingerprint of a message (see L02 ); what actually gets signed, not the raw message.
Sign / verify, asymmetric operations: private key signs, public key verifies (opposite direction from encrypt/decrypt in L04 ).
Non repudiation, the signer can't plausibly deny producing the signature, because only they hold the private key (a property MACs from L05 lack).
Certificate (X.509), a signed statement binding a public key to a subject identity, plus validity and usage metadata.
Certificate Authority (CA), an entity whose private key signs other certificates, vouching for the subject and key binding.
Intermediate CA, a CA certificate that is itself signed by another CA, used so the root's private key can stay offline.
Root CA / trust anchor, a self signed certificate trusted by policy (pre installed in an OS/browser trust store), not by a signature check.
Trust store, the local set of root certificates a system agrees to trust as anchors.
Chain of trust / path validation, the leaf to root walk of signature, validity, and policy checks (RFC 5280).
CSR (Certificate Signing Request), a subject's request, containing their public key, sent to a CA to be signed into a certificate.
SAN (Subject Alternative Name), the X.509 extension listing the actual hostnames a certificate is valid for (what clients should check, not the legacy CN field).
basicConstraints, extension marking whether a certificate is allowed to act as a CA  and how deep its own sub chain may go (pathlen).
Key Usage / Extended Key Usage (EKU), extensions restricting what a key is permitted to be used for (server auth, code signing, email, cert signing, etc.).
CRL (Certificate Revocation List), a signed, periodically published list of revoked certificate serial numbers.
OCSP (Online Certificate Status Protocol), a live, per certificate revocation check; OCSP stapling lets the server pre fetch and attach the response so clients don't have to call out separately.
Self signed certificate, a certificate whose issuer and subject are the same entity; only meaningful as a trust anchor if independently trusted.
PKI (Public Key Infrastructure), the whole system of CAs, certificates, revocation, and trust stores that lets strangers establish identity via signatures.

Going deeper.
RFC 5280 is the canonical spec for X.509 certificates and path validation, worth skimming the "certification path validation" section once to see the full algorithm this lesson simplified.
Certificate Transparency (CT) adds a fourth check beyond chain validation: modern browsers require a certificate to appear in public, append only CT logs before trusting it, specifically to catch CAs that mis issue certificates (malicious or accidental) even when the chain otherwise validates cleanly.
Ed25519 is increasingly preferred over RSA/ECDSA for new systems, smaller keys and signatures, no padding scheme footguns, and deterministic (no per signature randomness to get wrong, unlike ECDSA, see L07 on why nonce reuse in ECDSA signing directly leaks the private key).
Hierarchical PKI vs web of trust: X.509/TLS uses a hierarchical model (this lesson); PGP/GPG uses a decentralized web of trust where users vouch for each other's keys directly. Worth understanding both exist and why hierarchical won for the web (centralized revocation and audit) while web of trust persists in some developer/security communities.
HSM/KMS backed CA keys: real CAs (and any org running internal PKI) keep root and intermediate private keys in hardware security modules, offline for roots entirely, this is the operational half of what L10 means by not rolling your own key handling.
For the full handshake this lesson's chain gets used inside, see the sibling corpus guide. For where signatures show up in session/token schemes, see. For how compromised or rotated keys get contained blast radius wise, see. For "who's allowed to do what" once identity is established, see. For the broader list of crypto adjacent failure classes this connects to, see.
Next: L10 closes the ladder with the org wide question this lesson keeps gesturing at, given all ten of these primitives, how do you choose correctly and avoid rebuilding any of them yourself.


Part 14. Choosing Primitives Not Rolling Your Own.

L10, Choosing What to Use, and Not Rolling Your Own.

Intuition.

Think about how a hospital handles medication. Nobody on staff synthesizes their own antibiotics, pharmacology is too easy to get subtly wrong, and the failure mode is a dead patient. Instead, the hospital keeps a formulary: a short list of drugs whose dosage, interactions, and side effects have been studied by thousands of people over decades, dispensed by a pharmacist who checks the prescription against known contraindications. The doctor's actual skill isn't chemistry, it's correctly diagnosing the patient and picking the right drug off that list.

Applied cryptography engineering works the same way. By the time you reach this lesson you already know what confidentiality, integrity, authenticity, AEAD, KDFs, and signatures are (L01, L09). The skill this lesson teaches is the one that actually shows up in code review and in postmortems: given a real feature request, can you diagnose which guarantees it needs, and can you resist the urge to write any cryptographic logic yourself? Almost every famous crypto breach in the last 25 years, WEP, Adobe's password vault, POODLE, Juniper's backdoored RNG, Uber's leaked S3 keys, was not a failure of math. It was a team that either invented something instead of using the formulary, or used the formulary wrong. This lesson gives you the diagnostic procedure and the list of ways teams get it wrong, so you stop being the postmortem.

What's actually happening.

Every cryptographic decision in a real system reduces to three questions, in order:
What guarantee(s) does this data/message actually need? (confidentiality, integrity, authenticity, non repudiation, freshness, see L01)
What's the trust and key distribution shape? Do both parties already share a secret (symmetric, fast, but requires a solved key exchange problem), or do they not (asymmetric, slower, but the public half can be handed out freely, L04)?
Given (1) and (2), which primitive family solves this, and which single, high level, vetted library call implements that family with safe defaults baked in?

The reason "vetted library" is load bearing and not just a nice to have: cryptographic primitives are not Lego bricks that compose safely by intuition. Whether you encrypt then MAC or MAC then encrypt changes your security properties (only one order is provably safe, encrypt then MAC, which is why AEAD constructions do it for you). Whether a comparison is constant time changes whether a network attacker can extract your MAC one byte at a time via timing. Whether an IV is unique changes whether your ciphertext leaks the plaintext outright (L07). None of this is discoverable by "seems right" reasoning under a deadline, it was discovered by cryptographers over years, and it's now encoded once, correctly, in libraries like libsodium, Google Tink, BoringSSL, and your platform's native crypto module or KMS SDK. Your job is to be a good diagnostician and a disciplined consumer of that formulary, not a chemist.

"Vetted" has a specific meaning here, it's not just "popular." A library earns that label when it: has been through public cryptographic review (academic or a paid audit from a firm like NCC Group or Trail of Bits), defaults to safe choices instead of exposing footguns as the easy path, is actively maintained with a CVE response track record, and is widely enough deployed that mistakes get found by the community instead of by your customers. libsodium, Tink, and your cloud provider's KMS all clear that bar. A cipher implementation you wrote last sprint, no matter how good your reasoning, has none of that, it has exactly one reviewer (you), and cryptographic bugs are famous for looking correct to their author.

The workflow.

Run every new feature through this procedure, end to end, before writing code:

Step 1, Name the guarantee(s). Say it out loud in plain English: "an attacker who reads the database should not learn the document contents" (confidentiality) plus "the app should detect if the ciphertext was tampered with" (integrity) plus "we need to know the request really came from this user's key" (authenticity). Most real features need two or three guarantees at once, which is exactly why AEAD (L06) is almost always the answer for "encrypt this data" rather than a bare cipher.

Step 2, Locate the data. At rest (disk, database, object storage), in transit (network), or in use (in memory, on someone's screen)? Each has a different default toolset, TLS for transit (see corpus guide ), AEAD + KMS for at rest, and "in use" is mostly out of scope for application layer crypto (that's enclaves/confidential computing territory).

Step 3, Determine the key distribution shape. Is there already a shared secret between the two parties (e.g., your server and your own database, trivially yes), or do you need to hand a public key to a stranger (e.g., verifying a webhook from a third party, or a user sharing a document with another user who doesn't share a prior secret with them)? This determines symmetric vs. asymmetric, per L04.

Step 4, Map guarantee + shape to a primitive family, using this table:

Step 5, Pick the highest level API available, not the lowest. If your language/platform has a "just encrypt this, I don't want to think about modes" call (libsodium's crypto secretbox, Tink's Aead primitive, your cloud KMS Encrypt/Decrypt), prefer it over hand assembling AES + a mode + a MAC yourself. Every layer you assemble by hand is a layer you can get wrong.

Step 6, Design key management before writing code. Where does the key live? Who/what can request a decrypt? How does it rotate? This is usually envelope encryption: a per object Data Encryption Key (DEK) encrypts the actual payload, and a Key Encryption Key (KEK) held in a KMS/HSM encrypts the DEK. This bounds blast radius, compromising one DEK exposes one object, not the whole corpus, and rotating the KEK doesn't require re encrypting every object (only re wrapping the small DEKs). See for the storage side of this.

Step 7, Define the nonce/IV strategy explicitly (per L07): random 96 bit for GCM per key, or a counter that's guaranteed monotonic and never reused across a process restart with the same key. Write this down; "we'll figure it out" is how nonce reuse ships.

Step 8, State what "verified" means end to end, if signatures or certs are involved: which trust anchor, which chain depth, expiry check, revocation check (or explicit decision to skip revocation and why), per L09.

Step 9, State the threat model boundary. Explicitly write down what this design does not protect against, e.g., "this does not protect against a compromised application server with live KMS decrypt grants" or "this does not protect against a malicious admin with DB + KMS access." Nearly every production incident post mortem includes a line like "we assumed encryption at rest protected against X, but X was never in scope." Say it up front instead.

Every step is a diagnosis, not an implementation choice, code is the last step, not the first.

Produce the artifact.

The capstone artifact is a short design doc for a real feature. Below is a worked example for: "Encrypt user documents at rest, and let users share links to specific documents with other users."

Design doc: Document at rest encryption + cross user sharing links.

1. Requirements
Documents (arbitrary files, up to 50MB) are stored in object storage.
A document owner can generate a link that grants another user (who may not have any prior relationship with the owner) read access to one document.
Links must be revocable and expirable.

2. Guarantees needed
Confidentiality: object storage operator / a leaked bucket must not expose document contents.
Integrity: a corrupted or tampered ciphertext must be detected, not silently served as garbage or (worse) valid looking wrong plaintext.
Authenticity of the link, not the document itself: a link should only decrypt for someone holding the exact link token; guessing/enumerating link IDs must not work.

3. Threat model boundary (explicit, per Step 9)
In scope: attacker with read access to object storage only; attacker who intercepts network traffic (mitigated by TLS, out of scope for this doc); attacker who guesses/enumerates share link URLs.
Out of scope / not defended against: a compromised app server with live KMS decrypt permissions (it can read anything a legitimate request could); an owner who shares a valid link with someone they didn't intend to (link possession is intentionally the access control, that's the product requirement).

4. Primitive selection

The plaintext DEK never leaves the app server and never touches the link token, the link only grants a server mediated decrypt, not the key itself.

5. Key management / rotation plan
KEKs live in cloud KMS, one per tenant, rotated automatically every 90 days by the KMS's built in rotation (KMS keeps old key versions available so previously wrapped DEKs still unwrap).
DEKs are generated fresh per document at upload time via KMS GenerateDataKey, used once to encrypt, then the plaintext DEK is discarded from memory immediately; only the KMS wrapped DEK is persisted alongside the ciphertext.
No key, DEK or KEK, is ever written to application logs, environment variable dumps, or source control. (See.)

6. What this explicitly does NOT do
Does not protect against a malicious or compromised app server process that has a live, authorized request path to KMS, that process can decrypt anything it's authorized to decrypt, by design, because the app needs to serve documents to legitimate users.
Does not attempt client side end to end encryption (owner and recipient never do a key exchange with each other), this is a deliberate scope decision, not an oversight, and should be flagged if the product later needs "even we, the operator, cannot read it" guarantees, which is a different (harder) design.

7. Anti patterns explicitly avoided (cross reference Pitfalls below)
No hardcoded/committed keys, all keys live in KMS, referenced by ARN/resource ID only.
No ECB, AEAD mode only.
No deterministic/reused nonces, fresh random 96 bit IV per encryption.
No custom cipher construction, AES 256 GCM via the platform's vetted AEAD call, not hand assembled AES + custom MAC.
No padding oracle shaped error handling, decrypt failures return one generic "unable to decrypt" error regardless of why they failed (see Pitfalls).

A minimal code sketch backing decision number 4 (Node.js, illustrating the safe call, not a full implementation):

Pitfalls.

These are the recurring misuse patterns that show up in real postmortems. Each one is a shortcut around the workflow above.

Hardcoded or committed keys. A key gets pasted into source, a config file, or a that gets committed "just for now." Bots scan public GitHub for AWS key patterns (AKIA.) continuously, leaked credentials are typically found and used within minutes of a push. This is why Step 6 (key management design, before code) matters: if the key's home was never decided, "just hardcode it temporarily" becomes the path of least resistance. Fix: keys live in a secrets manager/KMS from day one; CI includes a secret scanning pre commit/pre push hook. See.

ECB mode used because it's the default. Many crypto libraries historically defaulted to ECB when you just asked for "AES" without specifying a mode, because it's the simplest to implement (each block encrypted independently, no chaining state). ECB doesn't hide structure, identical plaintext blocks produce identical ciphertext blocks, which is why an ECB encrypted bitmap still visibly shows the original image (the famous "ECB penguin"). Adobe's 2013 breach encrypted 150 million user passwords with ECB mode 3DES instead of hashing them at all; because ECB preserves equality, researchers could cluster accounts with identical passwords just from ciphertext patterns, and password hints stored alongside made many recoverable. Fix: never select ECB; use AEAD (L06), which makes "pick a mode" not even a decision you have to make.

Deterministic or reused nonces/IVs. With GCM specifically, reusing a nonce under the same key doesn't just weaken confidentiality, it leaks the authentication key outright and lets an attacker forge valid ciphertexts for anything (this is Joux's "forbidden attack"). The classic historical parallel is WEP (802.11's original Wi Fi encryption): it used RC4 with a 24 bit IV that was small enough to repeat within hours on a busy network, and combined with RC4's key related weaknesses, this let attackers recover the network key in minutes with tools like aircrack ng. WEP was formally deprecated by the Wi Fi Alliance in 2004 and is the standard cautionary tale for "don't invent your own protocol, and don't get nonce uniqueness wrong", it's cited in nearly every security curriculum for exactly this lesson. Fix: generate IVs from a CSPRNG per encryption (or a verified monotonic counter that survives restarts), per L07.

Custom cipher constructions and homebrew protocols. DVD's Content Scramble System (CSS) used a proprietary, never publicly reviewed stream cipher with a 40 bit effective keyspace; it was broken within days of anyone bothering to reverse engineer it (the 1999 "DeCSS" break), because "nobody outside our team has seen this" is not the same as "secure", it just means nobody outside your team has found the bug yet. A more recent and subtler variant: the 2015 discovery that Juniper Networks' ScreenOS had shipped with Dual EC DRBG, a random number generator with a suspected NSA inserted backdoor, plus an unauthorized modification of Juniper's own constants that let a different unknown party silently decrypt VPN traffic for years. That one wasn't even "we wrote our own cipher", it was "we trusted an unvetted, weakly reviewed randomness source," and it's why Step 5 says use the platform's CSPRNG and vetted primitive, never a bespoke or exotic one, even when it's a real NIST published algorithm. Fix: use only widely reviewed, widely deployed constructions; if a security team hasn't heard of the primitive, that's a signal, not a feature.

Padding oracle prone error messages. If your decryption code returns different, distinguishable errors (or takes measurably different time) for "MAC/tag didn't match" versus "padding was malformed" versus "success," an attacker can send crafted ciphertexts and use the pattern of error responses to decrypt data byte by byte without ever knowing the key. This is exactly how POODLE (2014) broke SSL 3.0's CBC mode padding, and how the earlier "Vaudenay padding oracle" broke numerous CBC implementations (including a well known ASP.NET vulnerability, MS10 070) before that. The fix isn't a smarter error message, it's structural: use AEAD, which authenticates before it ever unpads, so a bad ciphertext fails one check ("tag invalid") instead of exposing multiple distinguishable failure paths. Where you must handle errors manually, return one generic message ("unable to decrypt") regardless of the internal reason, as in the code sketch above, and avoid early return timing differences between the tag check and the padding check.

Treating a general purpose hash as a password KDF. Covered in depth in L08, but worth repeating in the anti pattern catalog because it's the single most common finding in real code review: (or worse, unsalted) is fast by design, which is exactly wrong for password storage, LinkedIn's 2012 breach exposed 6.5 million unsalted SHA 1 password hashes, the majority of which were cracked within days using off the shelf GPU hardware. Fix: argon2id, always, with a per user salt.

Not validating what "verified" means, or skipping it under time pressure. Apple's 2014 "goto fail" bug had a duplicated line in the TLS handshake code that caused certificate signature verification to be skipped entirely under certain conditions, the code looked like it was checking, but a control flow bug meant it accepted invalid certificates. The lesson isn't "don't write C", it's that certificate chain validation is exactly the kind of logic that must go through a library's tested verifier, never a hand written chain walk, because the failure mode is silent and the code path that's wrong is easy to eyeball approve in review (L09).

Terms used.
AEAD (Authenticated Encryption with Associated Data), a single primitive bundling confidentiality and integrity/authenticity; the default answer to "encrypt this" (L06).
ECB (Electronic Codebook), a block cipher mode that encrypts each block independently; leaks plaintext structure and should not be used.
Envelope encryption, encrypting data with a per object Data Encryption Key (DEK), then encrypting that DEK with a Key Encryption Key (KEK) held in a KMS/HSM; bounds blast radius and simplifies rotation.
DEK / KEK, Data Encryption Key (encrypts the payload) / Key Encryption Key (encrypts the DEK).
KMS (Key Management Service), a managed service (or HSM) that generates, stores, and uses keys without ever exposing raw key material to the calling application.
Padding oracle, a vulnerability where distinguishable error behavior (message or timing) during decryption lets an attacker recover plaintext without the key, one byte at a time.
Nonce / IV, a value used once per encryption under a given key; uniqueness is a hard requirement for most modes, not a suggestion (L07).
Constant time comparison, comparing secrets (MACs, tokens) in a way that takes the same time regardless of where the first mismatch occurs, preventing timing side channels.
Forbidden attack (Joux's attack), the specific catastrophic key recovery attack that follows from reusing a nonce under GCM.
Cert chain / trust anchor, the sequence of signatures from a leaf certificate up to a root the verifier already trusts; "verified" means this whole chain checked out, not just that a signature existed.
Backdoored RNG, a random number generator deliberately or negligently weakened so its output is predictable to an attacker who knows the backdoor (e.g., Dual EC DRBG).

Going deeper.
NIST SP 800 38 series, the formal specifications for block cipher modes (A through D covers ECB/CBC/CTR through GCM); useful when you need to justify a mode choice to an auditor.
OWASP Cryptographic Storage Cheat Sheet, a living, practical checklist that mirrors this lesson's decision table.
Latacora's "Cryptographic Right Answers" (and Colin Percival's earlier version of the same essay), the canonical short form "just use these" list this lesson's Step 4 table is modeled on.
libsodium docs and Google Tink docs, read the "getting started" page of each; notice how hard both make it to pick an unsafe mode by accident. That design philosophy, safe by default, unsafe choices require extra effort, is what "vetted library" should feel like.
Cross links in this guide.
Related corpus guides: (where keys live operationally), (transit layer application of these same choices), (A02:2021 Cryptographic Failures maps directly onto this lesson's pitfall catalog), (the sharing link example above leans on authorization, not crypto, for "who can access", worth reading to see where the boundary is).


Part 15. Debug.

Applied Cryptography: Debugging at Staff Level.
Debugging crypto is unlike debugging almost anything else, because the failure that matters is usually the one that doesn't crash. This is the playbook for cornering bugs whose defining feature is that everything looks fine, the decrypt "succeeds," the signature "verifies," the login "works", right up until an attacker proves it didn't.

Hold one idea in front of everything else on this page: in most domains a bug throws; in cryptography the dangerous bug returns success. A reused nonce doesn't error. A skipped certificate check returns true. A password stored with a fast hash logs in perfectly. The visible bugs (garbage plaintext, "unable to decrypt") are the friendly ones, they announce themselves. The bugs that put teams in postmortems are silent, which is why crypto debugging leans so hard on making invisible properties visible: test vectors, byte level inspection, and reasoning about contracts the code cannot check for you.

How this layer fails.

The characteristic failure modes of applied crypto cluster into a handful of families. Learn to recognize the family from the symptom, because the family tells you where to look.
Encoding and representation mismatches. By a wide margin the most common "the crypto is broken" report is not a crypto bug at all: the key is being read as a UTF 8 string on one side and raw bytes on the other; the ciphertext is base64 here and hex there; the IV is prepended by the encryptor and expected appended by the decryptor; the auth tag is concatenated in a different order. The math is fine; the plumbing around the math disagrees on byte layout.
Silent authentication bypass. Verification code that looks like it checks but doesn't: a certificate validator that returns success on an error path (Apple's "goto fail"), a signature check whose result is computed and then ignored, a MAC compared with a short circuiting that both leaks timing and, worse, was never actually branched on. The signature "verifies" because the verify step was effectively skipped.
Nonce/IV contract violations. The uniqueness (CTR/GCM) or unpredictability (CBC) contract from L07 gets broken by the deployment, not the code: a counter that resets to zero on restart, a "random" nonce from a duplicated RNG seed after a VM clone, a stateless function that can't coordinate a counter across writers. The cipher call is textbook correct; the topology violates its precondition.
Wrong primitive for the guarantee. Confidentiality shipped where integrity was needed (encryption without authentication, inviting a padding oracle); a general purpose hash used where a password KDF belonged (L08); ECB where structure hiding was required. Nothing is malfunctioning, the wrong tool is functioning perfectly.
Trust anchor and PKI failures. "Valid signature" that means less than assumed: an incomplete cert chain (missing intermediate), a validator trusting the wrong root, expiry or revocation not actually checked, a self signed cert accepted because a "disable verification for local dev" flag rode to production (L09).
Clock dependent failures. Certificate validity windows, signed token expiry (JWT exp/nbf), and TOTP all fail when clocks skew. These present as "works for some users / some hours" and are maddening precisely because the code is correct and the environment is off.
Randomness failures. Weak, duplicated, or predictable RNG state, at boot, after fork, in cloned images, in constrained environments, producing nonces or keys that collide or are guessable. The Debian OpenSSL PRNG bug and the Android SecureRandom Bitcoin thefts are the canonical examples (L07).
Cross language / cross library interop drift. Two correct implementations that disagree on a default, padding scheme, tag length, string encoding, curve point format, so encrypt in A / decrypt in B fails while each side passes its own tests.

The triage sequence.

The first fifteen minutes. The ordering is deliberate, each step is cheaper and more common than the next, so you spend effort in expected value order rather than diving at the scariest hypothesis first.

First: classify the symptom as loud or silent. Is the system telling you it's broken (garbage plaintext, "unable to decrypt," "signature invalid," handshake failure)? Or did you discover silently that something that should have been protected wasn't? This split routes everything. Loud failures are usually encoding, interop, or a mismatched key, annoying but tractable and safe ish. Silent failures (you found reused nonces in logs, a skipped check in review, a fast hash in the DB) are the dangerous class and jump you straight toward containment reasoning, not leisurely root causing.

Second (for loud failures): inspect the bytes at the boundary before suspecting the cipher. Dump the exact hex of the key, nonce/IV, ciphertext, and tag on both sides of the failing boundary and diff them. You are testing the single most likely hypothesis, encoding or representation mismatch, and it's a five minute check. A length difference, a base64 vs hex difference, or a byte order difference resolves the majority of these before "the crypto" is ever a suspect. Reach for the encoding inspectors in tools.md.

Third: pin down which side is wrong with a known answer test. If the bytes match at the boundary but the operation still fails or disagrees, run reference test vectors (NIST CAVP, Google Wycheproof) through each implementation independently. This is the pivotal move: it converts "A and B disagree, whose fault is it?" into "B disagrees with the reference, B is wrong." You stop debugging two systems against each other and start debugging one against ground truth.

Fourth: only now question the design. If the bytes are right and each side matches the reference vectors and it still isn't behaving, the bug is above the primitive: wrong mode for the guarantee, a nonce contract the topology can't hold, a trust anchor that doesn't mean what you assumed. This is the most expensive place to look, which is exactly why it's last, but it's also where the severe bugs live, so arriving here is a signal to slow down and reason about the concepts.md properties, not to keep poking at code.

The reason for this order: you move from cheap and common (encoding) through decisive and mechanical (test vectors) to expensive and conceptual (design). Reversing it, starting by re examining your GCM design when the real problem is a base64 mismatch, is how a fifteen minute bug becomes a two day one.

Localizing the fault.

Crypto pipelines are chains, key derivation becomes encrypt becomes encode becomes transport becomes decode becomes decrypt becomes verify, and the art is cutting the chain in half rather than staring at all of it. The bisection strategies that actually work here:
Bisect the pipeline with a round trip in isolation. Take the encrypt and decrypt halves out of the distributed system and run them back to back in one process, one language, with a hardcoded test key and nonce. If the round trip works in isolation, the bug is in the plumbing between the halves (encoding, transport, key/nonce delivery), not the crypto, which eliminates half the codebase instantly. If it fails even in isolation, the bug is in your use of the primitive itself.
Bisect encrypt vs. decrypt against a reference. When a round trip fails, you don't yet know which half is wrong. Encrypt a known plaintext with your code and decrypt it with an independent, trusted tool (or the library's own reference), then reverse it: encrypt with the trusted tool, decrypt with your code. Whichever direction fails localizes the bug to one side. This is the "which side is wrong" cut made concrete.
Bisect the layered blob. Real ciphertext is often a stack: base64( IV ‖ ciphertext ‖ tag ), maybe wrapped again in JWE or a protobuf. Peel one layer at a time with the encoding inspectors, verifying the structure at each level, rather than treating the whole opaque string as one unit. The failure is almost always at one specific layer boundary (the base64 padding, the IV split offset, the tag length), and peeling finds it.
Bisect across the fleet for nonce/RNG bugs. When you suspect nonce reuse or weak randomness, don't inspect one instance, collect nonces/IVs from many writers and many restarts and look for collisions or low entropy across that set. The bug is a property of the population, not the individual: a single instance looks perfectly random; the collision only appears when you compare instance A's post restart nonce with instance B's, or the same instance before and after a deploy.
Bisect the trust chain top down. For "valid signature that shouldn't be" or "invalid signature that should be valid," walk the chain from leaf to root explicitly (dump every cert, check each issuer/subject link, each validity window, each usage constraint). The break is one specific link, a missing intermediate, an expired cert, a wrong root, and walking it top down finds which, instead of re running the whole verifier and getting the same opaque boolean.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each.

The restart resets the counter nonce heisenbug. A deterministic nonce counter lives in memory and starts at zero again after a deploy, crash, or autoscaling event, guaranteeing a collision with whatever was encrypted just before the restart, under the same key (L07). It's a heisenbug because it never reproduces in a steady state test; it only appears across a restart boundary you weren't watching. Cornering it: stop trying to reproduce it live and instead harvest history, pull the stored nonces/IVs from persisted ciphertext across a known restart window and search for the repeat. The evidence is already written down in your data; you don't need to catch it in the act. The fix is structural (persist the counter durably before use, or switch to a random extended nonce / misuse resistant AEAD), not "add more logging."

The boot time / post fork RNG collision. "Random" nonces or keys that collide because the RNG had insufficient entropy at boot, or because a fork/clone duplicated its state (Debian OpenSSL, Android SecureRandom). Cornering it: this is a population bug, gather the supposedly random values across many process starts and clones and test them for collisions and for low entropy; a single sample is useless. The tell is that "randomness" correlates with an event (a deploy, a scale out, an image boot). Fix by drawing from the OS CSPRNG freshly after fork/clone, or by choosing a construction that tolerates weak randomness (extended nonce or misuse resistant AEAD from L07).

The key/encoding confusion bug that "works" until it doesn't. A 32 character key string used directly as bytes works fine, until someone passes a key with a non ASCII byte, or the other side finally interprets the string as UTF 8, or hex, or base64, and the effective key silently differs. It passes every test with ASCII test keys. Cornering it: diff the exact bytes of the key as each side sees it (length first, a 32 byte key that's 44 characters is base64; a 64 character one is hex), not the string. The bug hides in the gap between "the string looks the same" and "the bytes are the same."

The silent verification bypass. Signature or certificate validation that returns success without actually checking, a control flow bug (Apple's duplicated ), an ignored return value, a verify whose result is logged but never branched on, or a "skip verification in dev" flag that reached prod. It's the scariest bug because the code reads correct in review and the system behaves normally; only a forged input reveals it. Cornering it: you cannot find this by watching valid traffic, you must test the negative path. Feed the verifier a deliberately invalid signature / tampered cert / expired token and assert it rejects. A verification path without a test proving it rejects bad input is presumed broken until that test exists. This is where test driven rigor is not optional.

The timing side channel. A secret compared with a non constant time operation (a normal string, an early return byte loop) leaks, over many requests, where the first mismatch occurred, letting an attacker recover a MAC or token one byte at a time. It's invisible to functional tests (the comparison returns the right boolean) and only manifests as a statistical signal across thousands of timed requests. Cornering it: you find it by reading for the pattern, not by observing a failure, grep the codebase for equality comparisons of secrets (MACs, tokens, tag checks) and confirm each uses a constant time comparison. Static analysis (tools.md) catches the common shapes. The fix is always the same: constant time compare, and prefer AEAD so the tag check is inside the vetted library rather than your branch.

The clock skew prod only bug. Certs, tokens, and TOTP that fail for a subset of users or during a window because a clock drifted. It never reproduces in your correctly synced dev environment. Cornering it: correlate failures against the validity windows (notBefore/notAfter, nbf/exp) and the server vs client clock delta, not against the crypto. When "invalid signature" or "expired" clusters by time of day or by client, suspect the clock before the key. The fix is clock discipline (NTP) plus a defined, small skew tolerance window, not loosening the crypto.

False trails.

Symptoms in this domain that reliably point people at the wrong cause. Knowing these saves hours.
"The cipher must be broken." It almost never is. AES, GCM, HMAC, and Ed25519 are not where your bug is. When decryption produces garbage or verification fails, the cause is overwhelmingly encoding, a wrong/mismatched key, IV placement, or a topology violation, the plumbing, not the primitive. Suspecting the math first is the single most expensive misdirection in crypto debugging.
"It works on my machine, so the code is fine." For randomness and clock bugs this is actively misleading, those bugs are properties of the environment, so a correct on your machine result is exactly what you'd expect even when prod is broken. "Works locally" is evidence about your environment, not about the code.
Blaming a library upgrade. Tempting when a round trip starts failing after a dependency bump, and sometimes right (a changed default padding or tag length). But just as often the upgrade merely exposed a latent encoding or interop bug that was always there and happened to work by luck. Confirm with test vectors against both versions before you pin and forget; pinning a version to hide a latent bug ships the bug.
A spike in "unable to decrypt" reading as an attack. It's far more often a key rotation gone wrong, new key deployed to writers before readers, or old ciphertext that can't unwrap under the new key. Check your own rotation timeline before you reach for the incident response runbook. (Though a spike in signature verification failures deserves genuine suspicion, investigate, don't dismiss.)
"We hid the nonce/IV, so we're safe." Confusing uniqueness with secrecy (L07). Nonces are public by design; effort spent concealing them is effort not spent verifying the property that actually matters, uniqueness per key. A design that carefully hides its nonces while leaving reuse unverified is solving the wrong problem entirely.
"The signature verified, so the message is trustworthy." A valid signature means only as much as the trust anchor and chain behind it (L09). "Verified against some key" is not "verified against the right key." When trust seems misplaced despite valid signatures, question the anchor, not the signature math.

When to stop debugging.

There's a moment in a crypto incident where continuing to root cause is the wrong call, and a staff engineer recognizes it. The governing principle is unusual for this domain and worth stating plainly: for a suspected key or nonce compromise, containment does not wait for root cause. If a key may be exposed, you rotate it now, you do not first finish understanding exactly how it leaked. Every minute a possibly compromised key stays live is a minute an attacker can use it, and (as L10 notes) leaked credentials are exploited within minutes of exposure. Rotation is cheap and reversible in effect; a prolonged root cause investigation with the key still live is neither.

Concretely, stop root causing and stabilize first when:
A key or secret may be exposed. Rotate immediately, treat it as compromised until proven otherwise, and root cause the leak path afterward. The L07 worked example makes the sharp point: after a nonce reuse exposure you must rotate the key, not merely "fix the nonce generator", because the exposed material (the GCM hash subkey H and the mask) are functions of the key, so patching the RNG while keeping the key leaves the forgery capability intact.
You've confirmed an active exploit or a silent bypass in production. Mitigate the exposure (rotate, disable the vulnerable path, force re verification, invalidate sessions) before you chase the full mechanism. A verification bypass that's live is bleeding right now; the elegant root cause can wait an hour.
The blast radius is still growing. If every minute means more data encrypted under a broken nonce scheme, or more tokens issued through a bypassed check, stopping the bleed outranks understanding it.

How to preserve evidence while you stabilize, because rotating and mitigating can destroy the very data you'd root cause from, a staff engineer does both at once:
Snapshot before you rotate. Capture the affected ciphertext, the nonces/IVs, the relevant logs, and the current key identifiers (never the raw key material into a ticket) before rotation changes the live state. The reused nonce ciphertext pair is your evidence for L07 style analysis; if you rotate and garbage collect first, you've destroyed the proof.
Freeze, don't delete. Move affected artifacts to cold, access controlled storage rather than purging them, so the postmortem has ground truth.
Record the timeline as you go. The rotation timestamp, the deploy that preceded the spike, the window of exposure, write these down live, because reconstructing them later from memory is where postmortems go wrong.
Emit one generic failure signal, not a diagnostic one. When you add mitigations, resist the urge to log why each decrypt failed in a way an attacker can observe, that's the padding oracle shape (L10). Keep the rich diagnostics internal; expose only "unable to decrypt."

The judgment underneath all of this: crypto failures are high consequence and often silent, so the cost of staying broken while you investigate is asymmetrically worse than in most domains. Stabilize the guarantee first, preserve the evidence deliberately, and root cause from a position of safety. Root cause is a debt you can pay down tomorrow; an exposed key is a fire you put out today.

See also.
tools.md, the instruments referenced throughout this playbook (byte inspectors, test vectors, KMS, static analysis)
concepts.md, the route up through the primitives whose contracts these bugs violate
L07, Nonces, IVs, and the Perils of Reuse, the nonce/IV contract behind the domain's nastiest heisenbugs
L09, Digital Signatures and PKI Basics, the trust anchor and verification bypass failure modes
L10, Choosing What to Use, and Not Rolling Your Own, the misuse anti pattern catalog these failures instantiate
Related corpus guides./secrets management/ index.md (key rotation and leak response)./tcp tls quic/ index.md (certificate and handshake debugging)./owasp top 10/ index.md (A02:2021 Cryptographic Failures)


Part 16. Tools.

Applied Cryptography: Tools.
The staff engineer's instrument panel for crypto work, the concrete tools that turn "the encryption is broken" from a shrug into a measurement, and the ones you wire in before the incident so the incident isn't the first time you look.

Cryptography is unusual among engineering domains: the failure is almost always silent. A misused cipher does not throw. A reused nonce does not log a warning. A skipped certificate check returns true. The whole point of tooling here is to convert invisible correctness properties into visible signals, to make the thing that would have been silent say something out loud, in a test, in CI, on the wire, or in an audit. Everything below is in service of that.

A note on how to read this page: the primitives themselves (AES GCM, HMAC, argon2id, Ed25519) are covered in concepts.md and the lessons. This page is about the instruments you point at those primitives, to inspect them, to catch their misuse, and to prove they're doing what you think.

The toolbox at a glance.

Core tools, deeply.

openssl CLI, the crypto multimeter.

What it is. A command line front end over the OpenSSL library that lets you inspect and manipulate nearly every artifact in the field: certificates, private/public keys, CSRs, digests, ciphertext, and live TLS handshakes. It is ubiquitous, stable, and installed almost everywhere.

How a staff engineer actually uses it. Not for encrypting production data, you'd use a library for that. You reach for openssl to answer a question about bytes when something downstream is behaving oddly. The three moves that come up constantly: to read what a certificate actually asserts (subject, SAN, validity window, key usage, issuer) rather than trusting a dashboard's summary; to watch a real TLS handshake happen and see which cert chain and protocol version the server actually presents; and to crack open a DER/PEM blob when a key or signature "won't load" and you suspect a structural/encoding problem rather than a cryptographic one. It is the tool you use to settle arguments about what is really in a file, as opposed to what the code thinks is in it.

One power move. When a cert validation error is vague ("unable to get local issuer certificate"), use to dump the full chain the server sent, then read each cert's issuer and subject with. Nine times out of ten you'll find the server is omitting an intermediate cert, the leaf is fine, the chain is incomplete, and the client that "randomly" fails is simply one that doesn't happen to cache that intermediate. That's a five minute diagnosis that otherwise turns into a day of "works for me."

Its blind spot. openssl tells you what the bytes are, never whether the design is sound. It will happily encrypt with ECB, sign with a reused nonce, or show you a perfectly well formed certificate for a completely wrong trust model. It answers structural and protocol questions; it cannot tell you that your threat model is incoherent or that you picked the wrong primitive for the guarantee you needed (that's L10).

A vetted crypto library, the primary instrument.

What it is. A widely reviewed, actively maintained, safe by default library that implements the primitive families for you: libsodium, Google Tink, BoringSSL, or your platform's native crypto module and its KMS SDK. L10 defines "vetted" precisely, public review, safe defaults, CVE response track record, wide deployment.

How a staff engineer actually uses it. The tutorial usage is "call encrypt." The staff usage is to treat the library's API surface as a forcing function for good design: you deliberately pick the highest level call the library offers (libsodium's crypto secretbox, Tink's Aead primitive, a KMS Encrypt) precisely because the high level call removes decisions you could get wrong, it picks the mode, bundles the MAC, manages the tag. When you find yourself reaching past the high level API to hand assemble a cipher, a mode, and a MAC, you treat that as a design smell demanding justification, not as normal work. A staff engineer also reads the library's "getting started" page specifically to feel how hard it makes an unsafe choice, that difficulty is the safety.

One power move. Prefer a misuse resistant construction (XChaCha20 Poly1305's extended nonce, or AES GCM SIV) as the default in any topology where you cannot audit every writer that encrypts under a key, stateless functions, edge compute, offline clients. You're not choosing it because you expect to reuse a nonce; you're choosing it so that the day someone does (a bad restart, a cloned VM, a copy pasted example), the blast radius is "two identical messages are detectable" instead of full keystream recovery and tag forgery (see L07).

Its blind spot. A library guarantees the primitive is implemented correctly; it cannot guarantee you called it for the right reason. It will encrypt data that never needed encrypting, or leave un encrypted the field that did. It cannot see your key management, your nonce generation topology, or your trust anchors. The library is necessary and radically insufficient, it moves the risk from "the math is wrong" (rare) to "the design around the math is wrong" (common).

KMS / HSM, where keys become real.

What it is. A managed service or hardware module that generates, stores, and uses keys without ever exposing the raw key material to the calling application (AWS KMS, GCP KMS, HashiCorp Vault, a cloud HSM). You ask it to encrypt, decrypt, or wrap a key; it does the operation internally and hands back a result, never the key.

How a staff engineer actually uses it. The naïve view is "KMS is where we store the key." The staff view is that KMS is the tool that lets you separate possessing ciphertext from being able to decrypt it, and that this separation is your primary blast radius control. You implement envelope encryption (per object DEK, wrapped by a KEK that never leaves the KMS, see L10) so that a leaked database is a pile of ciphertext plus wrapped DEKs that are useless without a live, authorized KMS grant. You wire the KMS decrypt path through your normal authorization system so that "who can decrypt" becomes an auditable, revocable policy decision rather than "whoever has the file." Rotation stops being "re encrypt everything" and becomes "re wrap the small DEKs."

One power move. Make the message volume ceiling from L07 an explicit trigger for key rotation, not just a calendar. Wire an encryption counter (or a metric) so that approaching the per key nonce ceiling fires a rotation the same way a 90 day timer would. That closes the exact gap where "random nonce is safe" quietly stops being true at scale, without anyone noticing until a collision.

Its blind spot. KMS enforces that raw keys stay inside its boundary, it does not enforce that your application is trustworthy. A compromised app server with a live, authorized decrypt grant can decrypt everything it's authorized for, by design. KMS bounds the blast radius of a leaked datastore; it does nothing against a compromised, authorized caller. Say that boundary out loud in the design doc (this is exactly the threat model line L10 insists you write down).

Known answer test vectors, proving the implementation, not hoping.

What it is. Curated triples published by authorities: NIST's CAVP vectors for the standardized primitives, and Google's Wycheproof, which is specifically built to catch misuse and edge case bugs (wrong tag lengths, off by one nonces, malformed points, boundary conditions) rather than just the happy path.

How a staff engineer actually uses it. You reach for these the moment crypto crosses a boundary you can't fully see through, a custom construction, a cross language path (encrypt in Node, decrypt in Go), a new library version, or a "we had to implement it ourselves for interop." You run the reference vectors through your code and assert byte equality. The staff instinct is that Wycheproof's edge case vectors are the valuable part: your code will pass the happy path vector; the bug lives in how it handles a truncated tag or a boundary length input, which is exactly what Wycheproof probes.

One power move. When you have two implementations that must interoperate (the classic "works in service A, fails in service B"), don't debug them against each other, debug each independently against the shared test vectors. Whichever one disagrees with the reference is the broken one, and now you know which, instead of playing which side is wrong ping pong across a team boundary.

Its blind spot. Test vectors prove your primitive matches the reference. They say nothing about whether you generate nonces uniquely, store keys safely, or validate certs correctly at runtime. They validate a function in isolation; the dangerous bugs are usually in the system around the function.

Secret scanners and crypto static analysis, catching misuse before merge.

What they are. Two complementary CI instruments. Secret scanners (gitleaks, trufflehog) match key shaped patterns (AKIA., PEM blocks, high entropy strings) in diffs and in git history. Crypto static analysis (semgrep with crypto rulesets, CodeQL) matches code shapes that signal misuse: a hardcoded key, an ECB mode selection, a non constant time comparison of a secret, where a password KDF belongs.

How a staff engineer actually uses them. As gates, not reports. A report nobody reads catches nothing; a gate that fails the build catches everything of its class, forever, including from the teammate who's never read L10. The staff move is to also run the secret scanner over existing history once, on day one, because leaked credentials are found and exploited by scanning bots within minutes of a public push, and the key committed two years ago is still a live key today until it's rotated and the finding proves it was there to rotate.

One power move. Pair a secret scanner as a pre push hook (stops the leak before it ever reaches the remote) with the same scanner in CI (catches anything that bypassed local hooks). Local only misses CI only pushes; CI only lets the secret hit the remote before failing. Both together is the belt and suspenders that L10's "hardcoded keys" pitfall actually requires.

Their blind spot. Static tools catch known misuse shapes. They cannot reason about whether your envelope encryption design is sound, whether a nonce is unique across a distributed fleet, or whether "valid signature" means what you think it means. They raise the floor; they do not touch the ceiling, and they generate false positives that require a human who understands the primitive to triage.

Password crackers, measuring cost, honestly.

What they are. hashcat and John the Ripper: highly optimized, GPU accelerated tools that attackers use to reverse password hashes. In your hands, they are a measurement instrument for "how slow is our password hashing, really?"

How a staff engineer actually uses it. You do not trust "we use bcrypt" as a claim; you measure it. Point a cracker at a sample of your own hashes (with a representative work factor) and observe the guess rate. If a commodity GPU chews through your hashes at a rate that makes an offline attack cheap, your work factor is too low, regardless of which algorithm's name is in the config. This turns L08's "deliberately slow" from an adjective into a number you can defend in a review.

One power move. Use the cracker to calibrate the work factor to your actual hardware and latency budget: raise argon2/bcrypt/scrypt parameters until a login takes the maximum latency your UX tolerates, then confirm with the cracker that the attacker's cost rose correspondingly. You're buying the most attacker cost the user experience will pay for, measured rather than guessed.

Its blind spot. A cracker measures offline attack cost against stored hashes. It says nothing about your salting correctness, your rate limiting on the live login endpoint, or credential stuffing defenses, those are separate controls (see./web auth/ index.md). Fast hashing is one failure mode among several.

Packet and encoding inspectors, seeing the actual bytes.

What they are. Wireshark for what's on the wire, CyberChef for interactive byte surgery (base64/hex conversion, XOR, crib dragging), and ASN.1/CBOR/JOSE decoders for structured crypto containers. Together they answer "what bytes are really here, and in what encoding?"

How a staff engineer actually uses it. Reaches for these the instant a bug smells like encoding confusion rather than cryptography, which is most of the time (see debug.md). Is the key being interpreted as UTF 8 text when it should be raw bytes? Is the ciphertext base64 where the other side expects hex? Is the IV being prepended in one service and appended in the other? CyberChef lets you reproduce the two time pad XOR arithmetic from L07's worked artifact by hand, to confirm a suspected nonce reuse from captured ciphertext. Wireshark lets you confirm whether a nonce/IV is actually varying per message on the wire.

One power move. When two implementations disagree, capture both sides' exact byte representation of the key, nonce, and ciphertext at the boundary and diff them as hex. The bug reveals itself as a length difference, an encoding difference, or a byte order difference, long before you need to suspect the cipher itself.

Its blind spot. These tools show you what is, not what should be. They'll cheerfully display a perfectly encoded, cryptographically catastrophic message. And Wireshark cannot see inside correctly encrypted TLS, by design, that's the whole point of TLS, so it's an interop and metadata tool, not an "inspect the plaintext" tool against sound encryption.

Choosing under pressure.

The instinct to build first, measure never, is exactly backwards for crypto. Here's the first reach for the situations that actually recur:
"Encryption/decryption is failing or producing garbage between two services." Reach for encoding inspectors first (CyberChef, hex diff at the boundary), not the crypto code. The overwhelming majority of these are encoding, key representation, or IV placement mismatches, not cipher bugs. Only after the bytes match on both sides do you suspect the primitive, and then you settle it with test vectors.
"A TLS / certificate error is intermittent or client specific." Reach for to dump the actual chain the server presents, then read each cert. Incomplete intermediate chains and clock/expiry issues explain most "works for me" cert failures. Escalate to testssl.sh/sslyze if you suspect the negotiated suite or protocol version rather than the chain.
"We need to ship encryption for a new feature, now." Reach for the vetted library's highest level API and a KMS, and run the L10 diagnostic before writing a line. Under time pressure the temptation is to hand assemble; the staff move is that time pressure is exactly when you lean hardest on safe by default tooling, because pressure is when hand rolled mistakes ship.
"We think a key or secret may have leaked." Reach for a secret scanner over full history to confirm scope and locate every copy, and in parallel treat the key as already compromised, rotate via KMS immediately. Scanning tells you what to rotate; it does not buy you time to decide whether to rotate.

Setup that pays rent.

The staff move in this domain, more than any other, is that the incident is not the time to add the instrument. Silent crypto failures give you no organic warning; if you didn't wire the signal in advance, the first symptom is a breach disclosure. Configure these before you need them:
Secret scanning as a pre push hook and a CI gate, plus a one time full history sweep. Do this on day one of any repo that will ever hold a key. The leaked key window is minutes; there is no "we'll add it after launch" that survives contact with a public push.
Crypto static analysis rules in the CI gate (ECB selection, hardcoded keys, non constant time compares, general purpose hash used as a password KDF). These encode the L10 pitfall catalog as automation so the next engineer doesn't have to have read it.
KMS and envelope encryption from the first version, not retrofitted. Deciding where the key lives after code exists is how "hardcode it just for now" wins by default. If the key's home is designed first, the hardcoded key path never becomes the path of least resistance.
A per key encryption counter / metric wired to rotation, so the L07 nonce volume ceiling is an automatic trigger rather than a thing someone was supposed to remember.
Known answer tests in the test suite for any crypto that crosses a language or library boundary, pinned so a dependency upgrade that silently changes behavior fails the build instead of production.
Decrypt failure and signature verification failure metrics and alerts. A spike in "unable to decrypt" or "signature invalid" is frequently the first observable symptom of a key rotation gone wrong, a nonce collision, or a clock skew problem, but only if you emitted the metric before the spike. Emit one generic decrypt failure signal (never distinguishing why it failed, to avoid the padding oracle shape from L10) and alert on its rate, not its reason.
A written, current inventory of keys, their KMS locations, rotation state, and trust anchors. When you're mid incident deciding what to rotate and what "verified" depends on, this document is the difference between a scoped response and a blind one.

See also.
debug.md, the staff level debugging playbook for when the crypto is already misbehaving
concepts.md, the route up through the primitives these tools inspect
L07, Nonces, IVs, and the Perils of Reuse, the nonce uniqueness contract that half this instrument panel exists to protect
L10, Choosing What to Use, and Not Rolling Your Own, the diagnostic procedure and pitfall catalog these tools automate
Related corpus guides./secrets management/ index.md (where keys live operationally)./tcp tls quic/ index.md (the transit layer application)./owasp top 10/ index.md (A02:2021 Cryptographic Failures maps onto this domain's misuse catalog)


Part 17. Dictionary.

Dictionary.

hashing, A one way function that maps input of any size to a fixed size digest. Given the digest, you cannot (feasibly) recover the input, and any change to the input changes the digest unpredictably.

encryption, A reversible transformation of plaintext into ciphertext using a key, such that the same key (or its paired key) can recover the original plaintext. Unlike hashing, encryption is designed to be undone.

digital signature, An asymmetric crypto construction where a private key signs data (typically a hash of it) and the corresponding public key verifies that signature, proving both origin and integrity without proving confidentiality.

symmetric key, A single secret key used for both encryption and decryption (or both MAC generation and verification). Fast, but requires both parties to already share the secret.

asymmetric key (public/private key pair), A mathematically linked pair of keys where operations done with one can only be undone or verified with the other. Solves the problem of establishing a shared secret over an insecure channel.

MAC (message authentication code), A short tag computed over a message using a shared secret key, proving both that the message wasn't altered (integrity) and that it came from someone holding the key (authenticity).

HMAC, A specific, well vetted MAC construction that wraps a hash function (e.g. HMAC SHA256) in a way that resists the length extension and other attacks that naive hash(key + message) constructions are vulnerable to.

KDF (key derivation function), A function that derives one or more cryptographic keys from a lower entropy input (like a password or a shared secret), often intentionally slow or memory hard to resist brute force.

salt, Random data mixed into a password (or other input) before hashing/KDF processing, unique per record, so that identical inputs produce different outputs and precomputed attack tables (rainbow tables) become useless.

nonce, "Number used once", a value that must never repeat under the same key for a given cipher mode (e.g. AES GCM, CTR). Reuse can leak plaintext or allow forgery, depending on the mode.

IV (initialization vector), A starting value fed into certain cipher modes (e.g. CBC) to ensure that encrypting the same plaintext twice under the same key produces different ciphertext. Requirements differ by mode: some need only uniqueness, others need unpredictability.

AEAD (authenticated encryption with associated data), A cryptographic construction (e.g. AES GCM, ChaCha20 Poly1305) that provides confidentiality and integrity/authenticity in a single API call, and can additionally bind unencrypted "associated data" (like a user ID) to the ciphertext.

block cipher mode (ECB/CBC/CTR/GCM), The algorithm that governs how a block cipher (like AES) is applied across data longer than one block. ECB leaks structural patterns and is disqualified for general use; CBC, CTR, and GCM each make different tradeoffs on error propagation, parallelism, and built in integrity.

argon2, A modern, memory hard password hashing function (winner of the Password Hashing Competition) designed to resist both brute force CPU attacks and GPU/ASIC parallelization by requiring significant memory per attempt.

bcrypt, A widely deployed, adaptive password hashing function with a tunable work factor, older than argon2 but still considered acceptably secure when configured with a sufficient cost parameter.

PKI (public key infrastructure), The system of certificate authorities, certificates, and trust anchors that lets a party verify that a public key actually belongs to the entity it claims to represent.

certificate chain, The sequence of certificates from a leaf (end entity) certificate up through one or more intermediate certificate authorities to a trusted root, each link signed by the next, establishing a verifiable chain of trust.

padding oracle attack, An attack where an application leaks (via distinguishable error messages or timing) whether decrypted ciphertext had valid padding, letting an attacker decrypt data byte by byte without knowing the key.

envelope encryption, A key management pattern where data is encrypted with a data key, and that data key is itself encrypted ("wrapped") by a master key (often held in a KMS), limiting the master key's direct exposure and simplifying rotation.

forward secrecy, A property of a key exchange scheme where compromise of a long term key does not allow an attacker to decrypt past session traffic, because session keys were derived using ephemeral values that are discarded after use.

ChaCha20 Poly1305, An AEAD construction combining the ChaCha20 stream cipher with the Poly1305 MAC, widely used as a fast, side channel resistant alternative to AES GCM, especially on hardware without AES acceleration.

constant time comparison, A comparison routine that takes the same amount of time regardless of where or whether two values differ, preventing timing attacks that could otherwise leak information (e.g. a MAC value) one byte at a time.

key rotation, The practice of periodically replacing cryptographic keys with new ones, limiting the amount of data exposed if any single key is ever compromised and containing "blast radius."

rainbow table, A precomputed table mapping likely plaintexts (e.g. common passwords) to their hash outputs, used to reverse unsalted hashes quickly; salting defeats this attack by making precomputation infeasible.


Part 18. Design.

Design Notes.

Cluster: security
Scope: hashing vs encryption vs signing; symmetric vs asymmetric; MACs/HMAC; KDFs and password hashing (argon2/bcrypt); nonces/IVs; authenticated encryption (AEAD); when to use what; how engineers misuse crypto.

Ladder (concepts ladder).
The three guarantees: confidentiality, integrity, authenticity, and which primitive buys you which
Hashing (one way, fixed size digest) vs encryption (reversible with a key) vs signing (asymmetric proof of origin)
Symmetric vs asymmetric cryptography: shared secret speed vs public key key distribution
Block ciphers and modes of operation: why ECB leaks patterns and CBC/CTR/GCM exist
MACs and HMAC: integrity + authenticity without a key exchange problem
Authenticated Encryption with Associated Data (AEAD): bundling confidentiality and integrity into one primitive
Nonces and IVs: uniqueness requirements and what happens when they repeat
Key Derivation Functions vs general purpose hashes: stretching low entropy secrets safely
Password hashing (argon2/bcrypt/scrypt): why SHA 256(password) is a vulnerability, not a design
Digital signatures and PKI: certificate chains, trust anchors, and what 'verified' actually means
Key management and envelope encryption: rotation, KMS, and blast radius containment
Common misuse anti patterns: hardcoded keys, reused nonces, roll your own crypto, padding oracles

Lessons.

Rubric Dimensions.
Matches each scenario to the correct security property (confidentiality/integrity/authenticity) before picking a primitive
Never conflates hashing, encryption, and signing in explanation or in code
Selects a safe block cipher mode and can explain why ECB is disqualified
States and respects nonce/IV uniqueness requirements for the mode in use
Uses a memory hard KDF (argon2/bcrypt/scrypt) for password storage, never a fast general purpose hash
Explains HMAC's purpose and requires constant time comparison on verification
Knows when asymmetric crypto is needed for key exchange vs when symmetric suffices
Can trace and validate a certificate/trust chain, not just check 'signature valid'
Recognizes crypto misuse anti patterns during code review (hardcoded keys, reused nonces, custom constructions)
Defaults to vetted libraries (libsodium, platform crypto APIs) over hand rolled implementations
Designs a key management/rotation approach appropriate to the threat model and blast radius
Communicates crypto tradeoffs (performance, complexity, security margin) in plain language to non specialists

Crosslinks (existing guide crosslinks).
owasp top 10
web auth
secrets management
tls
authorization
