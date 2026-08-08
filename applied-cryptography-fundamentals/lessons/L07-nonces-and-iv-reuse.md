# L07 — Nonces, IVs, and the Perils of Reuse

> **Every mode that uses a nonce or IV has a uniqueness contract** — break it once and confidentiality or authenticity collapses, sometimes completely, sometimes catastrophically.

**Tier:** Core  ·  **Lesson handle:** Given two AES-GCM ciphertexts you know were encrypted under the same key and the same nonce, work through exactly what an attacker recovers — first about the plaintexts, then about the authentication tag — and produce a short writeup of the derivation.

---

## Intuition

A nonce is not a secret. It is a promise. The promise is: "this value will never be used again with this key." Everything downstream — confidentiality in CTR and GCM, authenticity in GCM — is built on top of that promise being kept. Break the promise once, in a system that assumed it, and the cryptography does not degrade gracefully. It fails outright, often in ways that hand the attacker exactly the thing the scheme was supposed to protect.

The clearest mental model is the one-time pad. A one-time pad is unbreakable *if and only if* the pad is used exactly once. Reuse the pad for a second message and you no longer have two encrypted messages — you have one leaked XOR relationship between two plaintexts, which a human with a crossword-puzzle mindset can usually pick apart by hand. This is not a metaphor for what happens when you reuse a GCM nonce; it is *literally* what happens. AES-CTR and AES-GCM both turn a block cipher into a stream cipher by generating a **keystream** from `E(key, nonce || counter)` and XORing it against the plaintext. The nonce (plus the counter) is what makes that keystream unique per message. Reuse the nonce under the same key and you have reused the pad. The venerable failures that taught the industry this lesson — WEP's 24-bit RC4 IV, the Soviet VENONA one-time-pad reuse, Sony's PS3 ECDSA signing key extracted because every signature reused the same nonce `k` — are all the same bug wearing different clothes.

CBC mode's IV is a different animal with a different contract. CBC does not generate a keystream from the IV; it XORs the IV into the *first block only*, and each subsequent block is chained off the previous ciphertext block. CBC's requirement is not strict uniqueness so much as **unpredictability** — an attacker who can predict the *next* IV before it's used can mount a chosen-plaintext attack (this is exactly what BEAST did to TLS 1.0). CBC IV reuse (literally reusing the same IV across two messages under the same key) is also bad — it leaks whether the two messages share a common prefix — but it is a narrower leak than what CTR/GCM nonce reuse produces. Knowing which contract applies to which mode is the whole game of this lesson: **uniqueness** for CTR/GCM, **unpredictability** (and ideally uniqueness too) for CBC.

---

## What's actually happening

### CTR-family keystream reuse: the two-time pad

Recall the CTR construction from L03: for a message split into blocks `P_1, P_2, ..., P_n`, the ciphertext is

```
C_i = P_i XOR E(K, N || i)
```

where `N` is the nonce and `i` is a block counter. `E(K, N || i)` is the keystream block — deterministic, and depends only on the key and the `(nonce, counter)` pair, never on the plaintext.

Now suppose two different messages, `M1` and `M2`, get encrypted under the *same* key `K` and the *same* nonce `N`:

```
C1_i = P1_i XOR E(K, N || i)
C2_i = P2_i XOR E(K, N || i)
```

The keystream term is identical in both lines because it depends only on `(K, N, i)`. XOR the two ciphertexts together and it cancels:

```
C1_i XOR C2_i = (P1_i XOR E(K,N||i)) XOR (P2_i XOR E(K,N||i))
              = P1_i XOR P2_i
```

The attacker recovers the XOR of the two plaintexts at every block position, with zero knowledge of `K`. That already breaks semantic security — an attacker who can distinguish "these two messages are XOR-related" from random has broken the confidentiality guarantee the scheme promised. If the attacker additionally knows or can guess *any* fragment of one plaintext (a crib — a known header, a predictable field, a common English word), they immediately recover the corresponding fragment of the other: `P2_i = (C1_i XOR C2_i) XOR P1_i`. Even without a full crib, this is the exact "crib-dragging" technique cryptanalysts used against reused one-time pads: slide a guessed word across the XOR stream, check if the result looks like plausible plaintext, repeat. Natural-language and structured plaintext (JSON, HTTP, protobufs) fall to this quickly.

### GCM nonce reuse: confidentiality break plus forgery

AES-GCM is AES-CTR for confidentiality plus **GHASH** for authenticity (L06 covered the AEAD bundling — this lesson is about what happens when its nonce contract breaks). The construction:

- A hash subkey `H = E(K, 0^128)` — AES-encrypt an all-zero block once per key.
- A per-nonce mask `E(K, N||0)` — the counter-0 block, reserved for the tag rather than the ciphertext.
- Ciphertext blocks starting at counter 1: `C_i = P_i XOR E(K, N||i+1)` — same CTR structure as above, so nonce reuse gives you the exact two-time-pad plaintext leak just derived.
- The tag: `Tag = GHASH_H(A, C) XOR E(K, N||0)`, where `GHASH_H(A, C)` is a polynomial evaluated at the point `H` over the field GF(2¹²⁸), built from the associated data `A`, the ciphertext `C`, and their lengths, using Horner's-method-style chaining.

Reusing the nonce reuses `E(K, N||0)` — the same mask — for both tags. That's the opening. With two messages `(A1, C1)` / `(A2, C2)` encrypted under the same `(K, N)`, producing tags `Tag1` and `Tag2`:

```
Tag1 XOR E(K,N||0) = GHASH_H(A1, C1)
Tag2 XOR E(K,N||0) = GHASH_H(A2, C2)

Tag1 XOR Tag2 = GHASH_H(A1, C1) XOR GHASH_H(A2, C2)
```

The right-hand side is a function purely of `H` and of values the attacker already observed (`A1, C1, A2, C2` are ciphertext and associated data — not secret). That makes the equation a **single polynomial in one unknown, `H`**, of degree bounded by the total number of blocks across the two messages. Finding the roots of a low-degree polynomial over GF(2¹²⁸) is a standard, efficient computation. With one reused-nonce pair, the attacker gets a short list of candidate roots; with a second reused-nonce pair (a third message under the same key+nonce), the candidate set collapses to a unique `H`. This is Antoine Joux's 2006 **"forbidden attack."**

The attacker never learns the AES key `K`. They don't need to. Once they have `H`, they can also solve back for the mask `E(K, N||0)` from either equation above. With `H` and the mask in hand, they can compute a valid `GHASH_H` — and therefore a valid tag — for **any ciphertext and associated data they choose**, as long as it's sent under that same nonce. That is a full authenticity break: the attacker can forge new messages that verify correctly, not just read old ones. This is why GCM nonce reuse is treated as more severe than "just" a confidentiality bug in most incident playbooks — it converts an authenticated channel into one the attacker can inject into.

### CBC IV: unpredictability, not just uniqueness

CBC encrypts `C_1 = E(K, P_1 XOR IV)`, `C_2 = E(K, P_2 XOR C_1)`, and so on. The IV only touches the first block, and there's no keystream to reuse — so CBC IV reuse doesn't hand the attacker a clean XOR-of-plaintexts relation the way CTR/GCM nonce reuse does. But it still leaks: if the same `(K, IV)` encrypts two messages, `C1_1 XOR C2_1 = P1_1 XOR P2_1` for that first block only — enough to detect a shared prefix, which matters in structured protocols (e.g., "Amount: $" at the start of every transaction).

The sharper CBC failure mode is **predictability**, not reuse. If an attacker can predict the *next* IV a server will use (TLS 1.0/1.1 used the last ciphertext block of the previous record as the next IV — fully attacker-visible on the wire), they can test a guessed plaintext block by constructing a chosen block whose XOR with the predicted IV matches their guess, and observing whether the resulting ciphertext matches what's on the wire. That's the mechanism behind BEAST (2011). The fix (mandated in TLS 1.1+) was to require a fresh, unpredictable, explicit IV per record — drawn from a CSPRNG, not derived from prior ciphertext.

### A worked example of "guaranteed unique" done right: TLS 1.3 record nonces

TLS 1.3 (see the guide's [TLS lesson](../../tcp-tls-quic/_index.md) for the handshake context) sidesteps the whole "can this deployment coordinate a counter" question by construction. Each connection derives a per-connection `fixed_iv` once, during the handshake, and then combines it with a strictly monotonic 64-bit record sequence number for every record's GCM nonce:

```
per_record_nonce = fixed_iv XOR pad_to_nonce_length(sequence_number)
```

`sequence_number` starts at 0 and increments by exactly one for every record sent — enforced by the protocol state machine, not by application code, and never persisted or reset mid-connection (a renegotiation or key update derives a brand-new `fixed_iv` instead of reusing the old sequence space). This is the deterministic-counter row of the table below in its purest form: uniqueness is guaranteed structurally, because there is exactly one writer (one connection's send state) and the counter is part of the protocol's core invariants rather than something an application has to remember to persist correctly.

---

## The workflow

Choosing a nonce/IV strategy is a deployment-topology question before it's a cryptography question. Ask: **can this system guarantee the uniqueness contract for its mode, and how?**

**1. Identify the mode's contract.** CTR and GCM: strict `(key, nonce)` uniqueness — never reused, ever, for the life of the key. CBC: unpredictable IV, ideally also unique. CCM: same uniqueness contract as GCM, smaller nonce space (typically 13 bytes vs GCM's 12), so it's even more collision-sensitive.

**2. Identify how many independent writers will encrypt under one key.** A single-threaded, single-instance service with durable persisted state can safely maintain a monotonic counter. A fleet of stateless Lambda/edge functions, multiple pods behind a load balancer, or client-side encryption on end-user devices cannot coordinate a counter without a shared, consistently-persisted sequence source — and "consistently persisted" is doing a lot of work in that sentence (see Pitfalls).

**3. Pick the strategy that matches what you can actually guarantee:**

| Deployment reality | Recommended nonce/IV strategy | Why |
|---|---|---|
| Single writer, durable synchronized counter (e.g., TLS record layer, a protocol with strict sequence numbers) | Deterministic counter, incremented and persisted before use | Mathematically guaranteed unique as long as the counter never resets or rolls back |
| Multiple independent writers, no shared coordination, moderate volume per key | Random 96-bit nonce (GCM standard size) from a CSPRNG | Birthday-bound collision risk is negligible below NIST SP 800-38D's recommended cap (~2³² encryptions per key) |
| Multiple independent writers, high volume, or you can't confidently bound messages-per-key | Extended-nonce AEAD — XChaCha20-Poly1305 (192-bit nonce) | Nonce space is so large that random collision is not a practical concern even without careful accounting |
| Can't guarantee uniqueness at all — untrusted clients, ephemeral compute, RNG quality uncertain (VM cloning, container image reuse) | Misuse-resistant AEAD — AES-GCM-SIV (RFC 8452) or AES-SIV | Nonce is derived synthetically from key+plaintext; accidental reuse only leaks "these two messages are identical," not keystream or forgery capability |
| CBC (legacy interop only — prefer AEAD for anything new) | Fresh CSPRNG-drawn IV per message, sent explicitly (not derived from prior ciphertext) | Removes predictability; never derive IV from a counter or from wire-visible state |

**4. Verify the message-volume ceiling against the nonce size you chose.** For a 96-bit random nonce, NIST SP 800-38D's guidance is to cap usage at roughly 2³² encryptions under a single key to keep collision probability acceptably low (birthday-bound math: with `b`-bit nonces, expect a collision after roughly `2^(b/2)` messages — for 96 bits that's `2^48`, but NIST's more conservative operational cap accounting for acceptable failure probability lands around `2^32`). If your traffic projection exceeds that, either rotate keys more aggressively, move to a deterministic counter with real coordination, or switch to XChaCha20-Poly1305/AES-GCM-SIV.

**5. Decide what happens on key rotation.** Rotating to a new key resets the nonce space — a nonce reused under a *different* key is not a problem, because the uniqueness contract is scoped to the `(key, nonce)` pair, not the nonce alone. This is a legitimate way to buy back headroom: rotate the key before the counter/volume cap is reached, rather than trying to extend the nonce. If rotation is handled by a KMS or envelope-encryption scheme (see the guide's [secrets-management](../../secrets-management/_index.md) territory), make the message-volume cap from step 4 one of the explicit triggers that fires a rotation, not just a calendar-based schedule.

---

## Produce the artifact

**Scenario:** You have intercepted (or been handed, in an incident-response context) two AES-GCM ciphertexts, `(A1, C1, Tag1)` and `(A2, C2, Tag2)`, and you've confirmed from logs that both were encrypted under the same key `K` and the same 96-bit nonce `N` — a bug where a service restarted and re-seeded its "random" nonce generator from a fixed value, producing a repeat. Derive what you, as the attacker (or the incident responder simulating the attacker's capability), actually learn.

**Step 1 — establish the shared keystream.**

```
C1_i = P1_i XOR E(K, N||i+1)
C2_i = P2_i XOR E(K, N||i+1)
```

Compute `C1_i XOR C2_i` for every block `i`. Write down the result — this is `P1_i XOR P2_i` for every block. State explicitly in the writeup: *"At this point, without knowing K, I have recovered the XOR relationship between plaintext block i of message 1 and message 2, for all i."*

**Step 2 — apply a crib if one exists.** If either message has a known or guessable structure (a JSON key like `"amount":`, an HTTP method line, a protocol header with a fixed byte pattern), XOR that guessed fragment against the recovered `P1_i XOR P2_i` value at the matching offset. If the guess is right, the output is readable plaintext from the *other* message. Document which crib was used and what it recovered. If no crib is available, state that the confidentiality break is still real (the two plaintexts are demonstrably related and distinguishable from independent random-looking ciphertext) even though full recovery requires more information.

The mechanics of steps 1–2, stripped down to bytes so they're checkable by hand (illustrative only — not real AES, just the XOR-cancellation arithmetic):

```python
# toy stand-in for a keystream block that would normally be E(K, N||i+1)
keystream = bytes([0x9F, 0x2A, 0xC1, 0x08])

p1 = b"\x24AMT"      # pretend plaintext 1, block i
p2 = b"$100"          # pretend plaintext 2, block i

c1 = bytes(a ^ b for a, b in zip(p1, keystream))
c2 = bytes(a ^ b for a, b in zip(p2, keystream))

recovered = bytes(a ^ b for a, b in zip(c1, c2))
# recovered == bytes(a ^ b for a, b in zip(p1, p2))  -- keystream cancels out
# attacker has this without ever seeing `keystream` or the key
crib = b"$100"
guess_for_p1 = bytes(a ^ b for a, b in zip(recovered, crib))
```

Running this shows `recovered` equals `p1 XOR p2` exactly, and that XORing a correct crib against `recovered` peels off the other plaintext — the same operation an attacker performs against real GCM ciphertext, just with `E(K, N||i+1)` standing in for the toy `keystream` value.

**Step 3 — derive the tag equation.**

```
Tag1 XOR Tag2 = GHASH_H(A1, C1) XOR GHASH_H(A2, C2)
```

Write this out explicitly with your actual `A1, C1, A2, C2` values substituted in symbolically. State that the right-hand side is a polynomial in the single unknown `H` (the authentication subkey), of degree bounded by the combined block count of the two messages, and that every coefficient is computable from data the attacker already has.

**Step 4 — state the forgery consequence.** Even without walking through the GF(2¹²⁸) root-finding arithmetic by hand, state the conclusion precisely: *"Given a second reused-nonce pair, the polynomial's root set collapses to a unique H. Recovering H, plus back-solving either tag equation for the mask E(K, N||0), gives the attacker everything needed to compute a valid tag for arbitrary chosen ciphertext and associated data under this same nonce — without ever recovering K. This is a full authenticity break, not just a confidentiality break."*

**Step 5 — write the incident-response conclusion.** A one-paragraph summary stating: what was leaked (plaintext relationship, potentially full plaintext with a crib), what was NOT leaked (the AES key itself), what capability the attacker now has going forward (forgery under that specific nonce, not under the whole key), and the immediate remediation (rotate the key — this invalidates `H` and the mask, since both are functions of `K`; do not simply "fix the nonce generator" without rotating the key that was exposed).

The finished artifact is that five-part derivation — a short technical writeup, not a full paper — suitable for pasting into a postmortem or a security review comment.

---

## Pitfalls

**Restarting a service resets a counter-based nonce to zero.** A deterministic counter is only as safe as its persistence. If the counter lives in memory and the process restarts (deploy, crash, autoscaling event) without reloading its last value from durable storage, it starts back at 0 — guaranteeing a nonce collision with whatever was encrypted right before the restart, under the same key. **Fix:** persist the counter (or a high-water mark) to durable storage *before* it's used, not after; treat "durable" as meaning survives the exact failure modes your restarts can hit.

**"Random" nonces from a weak or duplicated RNG seed.** Cloned VMs, forked processes, and container images can end up with identical or low-entropy RNG state, producing identical "random" nonces across supposedly independent writers. This is not hypothetical — the 2008 Debian OpenSSL PRNG bug and the 2013 Android `SecureRandom` Bitcoin-wallet incidents were both variations of this failure. **Fix:** use the OS CSPRNG (`/dev/urandom`, `crypto.randomBytes`, `CryptGenRandom`) freshly per-process after fork/clone, never a seed baked into an image; if you can, prefer a scheme (extended-nonce or misuse-resistant AEAD) that tolerates weak randomness more gracefully.

**Assuming "random nonce" is automatically safe regardless of volume.** A 96-bit random nonce is safe *up to a message-count ceiling*, not forever. Exceeding roughly `2^32` encryptions under one key without rotating starts pushing collision probability into a range that matters at scale. **Fix:** track messages-per-key and rotate before the cap, or use an extended 192-bit nonce (XChaCha20-Poly1305) that makes the ceiling practically irrelevant.

**Confusing "nonce must be unique" with "nonce must be secret."** Nonces and IVs are ordinarily sent in the clear alongside the ciphertext — that's fine and expected. The security property is uniqueness (or unpredictability for CBC), not secrecy. Padding a system's design with effort to hide the nonce, while leaving the uniqueness guarantee unverified, is solving the wrong problem.

**Confusing the uniqueness scope: nonce alone vs. `(key, nonce)` pair.** The contract is per-key. Reusing a nonce value across two *different* keys is harmless. Teams sometimes over-engineer global nonce uniqueness across an entire fleet when what actually matters is uniqueness within each individual key's lifetime — wasted coordination effort in one direction, and a false sense of safety in the other if key rotation isn't actually decoupling the nonce spaces cleanly.

**Deriving CBC's IV from prior ciphertext or other wire-visible state.** This was TLS 1.0/1.1's mistake (implicit IV chaining) and directly enabled BEAST. **Fix:** always generate a fresh CSPRNG IV per CBC operation and send it explicitly; never reuse the previous block, a counter, or anything an on-path attacker could predict.

**Conflating a nonce with a salt.** They sound similar and are sometimes even the same length, but the security requirement differs (this is worth previewing here and revisiting in L08): a KDF salt's job is to defeat precomputed rainbow tables and to make identical passwords hash differently — uniqueness is good practice but a *repeated* salt does not catastrophically break the KDF the way a repeated GCM nonce breaks GCM. Do not reach for "well it's basically a nonce" reasoning when picking a salt strategy, and vice versa.

**Encrypted web tokens (JWE, encrypted cookies, encrypted session blobs) reusing a nonce because the encrypting code path is stateless per-request.** A JWE library configured for `A256GCM` and called from a stateless request handler with a fresh `crypto.randomBytes(12)` call per token is fine; the same library called with a nonce derived from something request-deterministic (a hashed user ID, a fixed value left over from a copy-pasted example) is not, and this exact anti-pattern shows up in the guide's [web-auth](../../web-auth/_index.md) territory whenever session or token encryption gets bolted on without the same scrutiny given to signing. It's also explicitly called out as its own failure mode in the industry's shared vocabulary — OWASP's [Cryptographic Failures](../../owasp-top-10/_index.md) category (A02:2021) lists nonce/IV reuse by name, alongside hardcoded keys, as one of the recurring root causes behind that category's real-world breach examples.

**Reaching for AES-GCM in a topology that structurally cannot guarantee nonce uniqueness, instead of reaching for a misuse-resistant mode.** If the honest answer to "can we guarantee this nonce is never reused under this key" is "we hope so," that is a design smell, not a monitoring gap. **Fix:** in genuinely uncoordinated multi-writer topologies (offline clients, edge compute, anything where you cannot audit every writer), default to AES-GCM-SIV or AES-SIV so an eventual collision degrades to a much smaller leak (ciphertext equality) instead of full keystream and forgery exposure.

---

## Terms used

**Nonce** ("number used once") — A value combined with the key to randomize a cipher mode's output, whose security property is *uniqueness* per key, not secrecy. Used in CTR, GCM, CCM, ChaCha20-Poly1305.

**IV (Initialization Vector)** — The nonce-like input to CBC mode specifically; its security property is *unpredictability* (and ideally uniqueness), because of how it's mixed into only the first block rather than a per-block keystream.

**Keystream** — The pseudorandom byte sequence generated by `E(K, N || counter)` in CTR-family modes, XORed against plaintext to produce ciphertext. Identical `(K, N)` produces an identical keystream regardless of plaintext.

**Two-time pad** — The classic failure of reusing a one-time-pad-style keystream for two different messages; XORing the two ciphertexts cancels the keystream and reveals the XOR of the plaintexts. CTR/GCM nonce reuse is a mechanical instance of this exact failure.

**Crib-dragging** — A manual/semi-automated cryptanalysis technique: slide a guessed plaintext fragment across a recovered plaintext-XOR stream, checking whether the revealed bytes at each offset look like valid text, to recover unknown plaintext from a two-time-pad leak.

**GHASH** — The polynomial-evaluation hash function GCM uses to build its authentication tag, evaluated at the point `H` (the hash subkey) over the finite field GF(2¹²⁸).

**Hash subkey (H)** — `E(K, 0^128)`, the value GCM derives once per key and uses as the evaluation point for GHASH. Recovering `H` (without recovering `K`) is sufficient to forge tags.

**Forbidden attack** — Antoine Joux's 2006 attack showing that reusing a GCM nonce lets an attacker solve a low-degree polynomial for the hash subkey `H`, then forge valid authentication tags for arbitrary chosen ciphertext under that nonce.

**Birthday bound** — The collision-probability math (`~2^(b/2)` for a `b`-bit random value) that governs how many random nonces can be drawn from a given space before a collision becomes likely; NIST SP 800-38D translates this into an operational cap (~2³² messages) for 96-bit GCM nonces.

**Misuse-resistant AEAD (MRAE)** — An AEAD construction (AES-GCM-SIV, AES-SIV, RFC 8452) engineered so that accidental nonce reuse degrades gracefully — leaking only whether two plaintext+AAD pairs were identical — instead of catastrophically leaking keystream or authentication key material.

**Extended nonce** — A larger nonce space (e.g., XChaCha20-Poly1305's 192 bits vs. standard ChaCha20/GCM's 96 bits) that pushes the birthday bound far enough out that random generation is safe without careful per-key volume accounting.

**Predictable IV attack (BEAST-class)** — A chosen-plaintext attack enabled when an attacker can predict the next IV before it's used, allowing them to test plaintext guesses against the cipher; the specific failure that forced TLS 1.1+ to require explicit, unpredictable per-record IVs.

---

## Going deeper

**How this connects to the rest of the guide.** L03 introduced CTR and CBC as modes; this lesson is the fine print on the contract each mode's random input carries. L06 introduced GCM as the confidentiality-plus-integrity bundle; this lesson is what happens when GCM's bundling assumption (a fresh nonce per message) is violated — and why the failure hits authenticity as hard as confidentiality. L08's KDF salts look similar to nonces on the surface (both are "random-ish values sent alongside something secret") but carry a much weaker uniqueness requirement — worth actively un-confusing once you've internalized how strict GCM's requirement is. L09's digital signatures have their own version of this exact bug: ECDSA and (EC)Schnorr signing use a per-signature secret nonce `k`, and reusing `k` across two signatures under the same private key lets an attacker solve two linear equations for the private key directly — the mechanism that let researchers extract Sony's PS3 ECDSA signing key in 2010, because their implementation used a fixed `k` for every signature. Same root cause (reused randomness that was supposed to be one-time), different math, arguably an even more severe outcome (full private key recovery, not just message forgery).

**What to read next.** RFC 8452 (AES-GCM-SIV) is a readable, motivated spec — its introduction is essentially an extended version of this lesson's "Produce the artifact" derivation, written by the people who designed the fix. NIST SP 800-38D §8 has the formal birthday-bound guidance behind the `2^32` message cap cited above. For the CBC/BEAST side, the original BEAST writeup (Duong & Rizzo) is a good concrete example of "unpredictability, not just uniqueness" in practice against a real deployed protocol.

**The gap this lesson leaves open.** Knowing the failure mode doesn't yet tell you how to structure key management so that nonce space and key rotation stay coordinated across a real production fleet — how many keys, how long each lives, what triggers rotation, and how you avoid the exact "reset the counter, forgot to rotate the key" bug that produced this lesson's worked scenario. L10 closes the loop on the meta-lesson underneath all of it — key rotation discipline and nonce-generation choices are exactly the kind of subtle, high-consequence details that argue for vetted libraries and misuse-resistant defaults over hand-rolled logic, rather than something each team should be re-deriving from first principles.
