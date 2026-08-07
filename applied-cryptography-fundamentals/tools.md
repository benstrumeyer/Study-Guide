---
title: Applied Cryptography Fundamentals — Tools
type: tools
tags: [security, cryptography, study-guide]
---

# Applied Cryptography: Tools

> The staff engineer's instrument panel for crypto work — the concrete tools that turn "the encryption is broken" from a shrug into a measurement, and the ones you wire in *before* the incident so the incident isn't the first time you look.

Cryptography is unusual among engineering domains: the failure is almost always **silent**. A misused cipher does not throw. A reused nonce does not log a warning. A skipped certificate check returns `true`. The whole point of tooling here is to convert invisible correctness properties into visible signals — to make the thing that *would* have been silent say something out loud, in a test, in CI, on the wire, or in an audit. Everything below is in service of that.

A note on how to read this page: the primitives themselves (AES-GCM, HMAC, argon2id, Ed25519) are covered in [concepts.md](./concepts.md) and the lessons. This page is about the *instruments you point at those primitives* — to inspect them, to catch their misuse, and to prove they're doing what you think.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **`openssl` CLI** | "What is actually in this cert / key / ciphertext, in bytes?" | Inspecting certs, keys, and handshakes by hand; the universal crypto multimeter |
| **`testssl.sh` / `sslyze`** | "Is this TLS endpoint negotiating something weak or misconfigured?" | Auditing a live TLS deployment's cipher suites, protocol versions, cert chain |
| **A vetted crypto library** (libsodium, Google Tink, platform `crypto`, BoringSSL) | "What is the safe-by-default way to do this?" | Every time you write encryption code — this is the primary tool, not a fallback |
| **KMS / HSM** (AWS KMS, GCP KMS, HashiCorp Vault) | "Where does the key live and who can use it?" | Any system with real keys; the difference between a key and a leaked key |
| **Known-answer test vectors** (NIST CAVP, Google Wycheproof) | "Does my implementation agree with the reference, including on edge cases?" | Validating any custom or cross-language crypto path before trusting it |
| **Secret scanners** (gitleaks, trufflehog) | "Did a key just get committed / is one already in history?" | Pre-commit, in CI, and as a one-time sweep of existing repos |
| **Static analysis with crypto rules** (semgrep, CodeQL) | "Is anyone reaching for ECB, a hardcoded key, or a non-constant-time compare?" | CI gate on every PR that touches crypto or auth code |
| **Password crackers** (hashcat, John the Ripper) | "How fast can an attacker reverse our stored password hashes?" | Validating that a password-hashing choice is actually slow enough |
| **Packet + encoding inspectors** (Wireshark, CyberChef, ASN.1/CBOR decoders) | "What bytes are really on the wire / in this blob, and in what encoding?" | Debugging interop, encoding confusion, and nonce/IV visibility |

---

## Core tools, deeply

### `openssl` CLI — the crypto multimeter

**What it is.** A command-line front end over the OpenSSL library that lets you inspect and manipulate nearly every artifact in the field: certificates, private/public keys, CSRs, digests, ciphertext, and live TLS handshakes. It is ubiquitous, stable, and installed almost everywhere.

**How a staff engineer actually uses it.** Not for encrypting production data — you'd use a library for that. You reach for `openssl` to *answer a question about bytes* when something downstream is behaving oddly. The three moves that come up constantly: `openssl x509 -in cert.pem -text -noout` to read what a certificate actually asserts (subject, SAN, validity window, key usage, issuer) rather than trusting a dashboard's summary; `openssl s_client -connect host:443` to watch a real TLS handshake happen and see which cert chain and protocol version the server actually presents; and `openssl asn1parse` to crack open a DER/PEM blob when a key or signature "won't load" and you suspect a structural/encoding problem rather than a cryptographic one. It is the tool you use to settle arguments about what is *really* in a file, as opposed to what the code thinks is in it.

**One power move.** When a cert-validation error is vague ("unable to get local issuer certificate"), use `openssl s_client -connect host:443 -showcerts` to dump the *full chain the server sent*, then read each cert's issuer and subject with `openssl x509 -text`. Nine times out of ten you'll find the server is omitting an intermediate cert — the leaf is fine, the chain is incomplete, and the client that "randomly" fails is simply one that doesn't happen to cache that intermediate. That's a five-minute diagnosis that otherwise turns into a day of "works for me."

**Its blind spot.** `openssl` tells you what the bytes *are*, never whether the *design* is sound. It will happily encrypt with ECB, sign with a reused nonce, or show you a perfectly well-formed certificate for a completely wrong trust model. It answers structural and protocol questions; it cannot tell you that your threat model is incoherent or that you picked the wrong primitive for the guarantee you needed (that's [L10](./lessons/L10-choosing-primitives-not-rolling-your-own.md)).

### A vetted crypto library — the primary instrument

**What it is.** A widely-reviewed, actively-maintained, safe-by-default library that implements the primitive families for you: libsodium, Google Tink, BoringSSL, or your platform's native `crypto` module and its KMS SDK. [L10](./lessons/L10-choosing-primitives-not-rolling-your-own.md) defines "vetted" precisely — public review, safe defaults, CVE-response track record, wide deployment.

**How a staff engineer actually uses it.** The tutorial usage is "call `encrypt()`." The staff usage is to treat the library's API surface as a *forcing function for good design*: you deliberately pick the **highest-level** call the library offers (libsodium's `crypto_secretbox`, Tink's `Aead` primitive, a KMS `Encrypt`) precisely because the high-level call removes decisions you could get wrong — it picks the mode, bundles the MAC, manages the tag. When you find yourself reaching past the high-level API to hand-assemble a cipher, a mode, and a MAC, you treat that as a design smell demanding justification, not as normal work. A staff engineer also reads the library's "getting started" page specifically to feel how hard it makes an *unsafe* choice — that difficulty is the safety.

**One power move.** Prefer a **misuse-resistant** construction (XChaCha20-Poly1305's extended nonce, or AES-GCM-SIV) as the default in any topology where you cannot *audit every writer* that encrypts under a key — stateless functions, edge compute, offline clients. You're not choosing it because you expect to reuse a nonce; you're choosing it so that the day someone does (a bad restart, a cloned VM, a copy-pasted example), the blast radius is "two identical messages are detectable" instead of full keystream recovery and tag forgery (see [L07](./lessons/L07-nonces-and-iv-reuse.md)).

**Its blind spot.** A library guarantees the primitive is implemented correctly; it cannot guarantee *you called it for the right reason*. It will encrypt data that never needed encrypting, or leave un-encrypted the field that did. It cannot see your key management, your nonce-generation topology, or your trust anchors. The library is necessary and radically insufficient — it moves the risk from "the math is wrong" (rare) to "the design around the math is wrong" (common).

### KMS / HSM — where keys become real

**What it is.** A managed service or hardware module that generates, stores, and *uses* keys without ever exposing the raw key material to the calling application (AWS KMS, GCP KMS, HashiCorp Vault, a cloud HSM). You ask it to encrypt, decrypt, or wrap a key; it does the operation internally and hands back a result, never the key.

**How a staff engineer actually uses it.** The naïve view is "KMS is where we store the key." The staff view is that KMS is the tool that lets you separate *possessing ciphertext* from *being able to decrypt it*, and that this separation is your primary blast-radius control. You implement **envelope encryption** (per-object DEK, wrapped by a KEK that never leaves the KMS — see [L10](./lessons/L10-choosing-primitives-not-rolling-your-own.md)) so that a leaked database is a pile of ciphertext plus wrapped DEKs that are useless without a live, authorized KMS grant. You wire the KMS decrypt path through your normal authorization system so that "who can decrypt" becomes an auditable, revocable policy decision rather than "whoever has the file." Rotation stops being "re-encrypt everything" and becomes "re-wrap the small DEKs."

**One power move.** Make the message-volume ceiling from [L07](./lessons/L07-nonces-and-iv-reuse.md) an *explicit trigger* for key rotation, not just a calendar. Wire an encryption counter (or a metric) so that approaching the per-key nonce ceiling fires a rotation the same way a 90-day timer would. That closes the exact gap where "random nonce is safe" quietly stops being true at scale, without anyone noticing until a collision.

**Its blind spot.** KMS enforces that raw keys stay inside its boundary — it does not enforce that your *application* is trustworthy. A compromised app server with a live, authorized decrypt grant can decrypt everything it's authorized for, by design. KMS bounds the blast radius of a *leaked datastore*; it does nothing against a *compromised, authorized caller*. Say that boundary out loud in the design doc (this is exactly the threat-model line [L10](./lessons/L10-choosing-primitives-not-rolling-your-own.md) insists you write down).

### Known-answer test vectors — proving the implementation, not hoping

**What it is.** Curated `(input, key, expected output)` triples published by authorities: NIST's CAVP vectors for the standardized primitives, and Google's **Wycheproof**, which is specifically built to catch *misuse and edge-case* bugs (wrong tag lengths, off-by-one nonces, malformed points, boundary conditions) rather than just the happy path.

**How a staff engineer actually uses it.** You reach for these the moment crypto crosses a boundary you can't fully see through — a custom construction, a cross-language path (encrypt in Node, decrypt in Go), a new library version, or a "we had to implement it ourselves for interop." You run the reference vectors through *your* code and assert byte-equality. The staff instinct is that Wycheproof's *edge-case* vectors are the valuable part: your code will pass the happy-path vector; the bug lives in how it handles a truncated tag or a boundary-length input, which is exactly what Wycheproof probes.

**One power move.** When you have two implementations that must interoperate (the classic "works in service A, fails in service B"), don't debug them against *each other* — debug each independently against the shared test vectors. Whichever one disagrees with the reference is the broken one, and now you know which, instead of playing which-side-is-wrong ping-pong across a team boundary.

**Its blind spot.** Test vectors prove your *primitive* matches the reference. They say nothing about whether you generate nonces uniquely, store keys safely, or validate certs correctly at runtime. They validate a function in isolation; the dangerous bugs are usually in the *system around* the function.

### Secret scanners and crypto static-analysis — catching misuse before merge

**What they are.** Two complementary CI instruments. **Secret scanners** (gitleaks, trufflehog) match key-shaped patterns (`AKIA...`, PEM blocks, high-entropy strings) in diffs and in git history. **Crypto static analysis** (semgrep with crypto rulesets, CodeQL) matches *code shapes* that signal misuse: a hardcoded key, an ECB-mode selection, a non-constant-time comparison of a secret, `SHA-256` where a password KDF belongs.

**How a staff engineer actually uses them.** As **gates, not reports**. A report nobody reads catches nothing; a gate that fails the build catches everything of its class, forever, including from the teammate who's never read [L10](./lessons/L10-choosing-primitives-not-rolling-your-own.md). The staff move is to also run the secret scanner over *existing history* once, on day one — because leaked credentials are found and exploited by scanning bots within minutes of a public push, and the key committed two years ago is still a live key today until it's rotated *and* the finding proves it was there to rotate.

**One power move.** Pair a secret scanner as a **pre-push hook** (stops the leak before it ever reaches the remote) with the same scanner in CI (catches anything that bypassed local hooks). Local-only misses CI-only pushes; CI-only lets the secret hit the remote before failing. Both together is the belt-and-suspenders that [L10](./lessons/L10-choosing-primitives-not-rolling-your-own.md)'s "hardcoded keys" pitfall actually requires.

**Their blind spot.** Static tools catch *known misuse shapes*. They cannot reason about whether your envelope-encryption design is sound, whether a nonce is unique across a distributed fleet, or whether "valid signature" means what you think it means. They raise the floor; they do not touch the ceiling, and they generate false positives that require a human who understands the primitive to triage.

### Password crackers — measuring cost, honestly

**What they are.** hashcat and John the Ripper: highly optimized, GPU-accelerated tools that attackers use to reverse password hashes. In your hands, they are a *measurement instrument* for "how slow is our password hashing, really?"

**How a staff engineer actually uses it.** You do not trust "we use bcrypt" as a claim; you *measure* it. Point a cracker at a sample of your own hashes (with a representative work factor) and observe the guess rate. If a commodity GPU chews through your hashes at a rate that makes an offline attack cheap, your work factor is too low — regardless of which algorithm's name is in the config. This turns [L08](./lessons/L08-kdfs-and-password-hashing.md)'s "deliberately slow" from an adjective into a number you can defend in a review.

**One power move.** Use the cracker to *calibrate the work factor* to your actual hardware and latency budget: raise argon2/bcrypt/scrypt parameters until a login takes the maximum latency your UX tolerates, then confirm with the cracker that the attacker's cost rose correspondingly. You're buying the most attacker-cost the user experience will pay for, measured rather than guessed.

**Its blind spot.** A cracker measures *offline* attack cost against stored hashes. It says nothing about your salting correctness, your rate-limiting on the live login endpoint, or credential-stuffing defenses — those are separate controls (see [../web-auth/_index.md](../web-auth/_index.md)). Fast hashing is one failure mode among several.

### Packet and encoding inspectors — seeing the actual bytes

**What they are.** Wireshark for what's on the wire, CyberChef for interactive byte-surgery (base64/hex conversion, XOR, crib-dragging), and ASN.1/CBOR/JOSE decoders for structured crypto containers. Together they answer "what bytes are *really* here, and in what encoding?"

**How a staff engineer actually uses it.** Reaches for these the instant a bug smells like **encoding confusion** rather than cryptography — which is most of the time (see [debug.md](./debug.md)). Is the key being interpreted as UTF-8 text when it should be raw bytes? Is the ciphertext base64 where the other side expects hex? Is the IV being prepended in one service and appended in the other? CyberChef lets you reproduce the two-time-pad XOR arithmetic from [L07](./lessons/L07-nonces-and-iv-reuse.md)'s worked artifact by hand, to *confirm* a suspected nonce reuse from captured ciphertext. Wireshark lets you confirm whether a nonce/IV is actually varying per message on the wire.

**One power move.** When two implementations disagree, capture *both* sides' exact byte representation of the key, nonce, and ciphertext at the boundary and diff them as hex. The bug reveals itself as a length difference, an encoding difference, or a byte-order difference — long before you need to suspect the cipher itself.

**Its blind spot.** These tools show you *what is*, not *what should be*. They'll cheerfully display a perfectly-encoded, cryptographically-catastrophic message. And Wireshark cannot see inside correctly-encrypted TLS — by design, that's the whole point of TLS — so it's an interop and metadata tool, not an "inspect the plaintext" tool against sound encryption.

---

## Choosing under pressure

The instinct to build first, measure never, is exactly backwards for crypto. Here's the first reach for the situations that actually recur:

- **"Encryption/decryption is failing or producing garbage between two services."** Reach for **encoding inspectors first** (CyberChef, hex diff at the boundary), not the crypto code. The overwhelming majority of these are encoding, key-representation, or IV-placement mismatches, not cipher bugs. Only after the bytes match on both sides do you suspect the primitive — and then you settle it with **test vectors**.

- **"A TLS / certificate error is intermittent or client-specific."** Reach for **`openssl s_client -showcerts`** to dump the actual chain the server presents, then read each cert. Incomplete intermediate chains and clock/expiry issues explain most "works for me" cert failures. Escalate to **`testssl.sh`/`sslyze`** if you suspect the negotiated suite or protocol version rather than the chain.

- **"We need to ship encryption for a new feature, now."** Reach for **the vetted library's highest-level API** and a **KMS**, and run the [L10](./lessons/L10-choosing-primitives-not-rolling-your-own.md) diagnostic before writing a line. Under time pressure the temptation is to hand-assemble; the staff move is that time pressure is *exactly* when you lean hardest on safe-by-default tooling, because pressure is when hand-rolled mistakes ship.

- **"We think a key or secret may have leaked."** Reach for a **secret scanner over full history** to confirm scope and locate every copy, and in parallel treat the key as already compromised — **rotate via KMS** immediately. Scanning tells you what to rotate; it does not buy you time to decide *whether* to rotate.

---

## Setup that pays rent

The staff move in this domain, more than any other, is that **the incident is not the time to add the instrument**. Silent crypto failures give you no organic warning; if you didn't wire the signal in advance, the first symptom is a breach disclosure. Configure these before you need them:

- **Secret scanning as a pre-push hook *and* a CI gate, plus a one-time full-history sweep.** Do this on day one of any repo that will ever hold a key. The leaked-key window is minutes; there is no "we'll add it after launch" that survives contact with a public push.

- **Crypto static-analysis rules in the CI gate** (ECB selection, hardcoded keys, non-constant-time compares, general-purpose hash used as a password KDF). These encode the [L10](./lessons/L10-choosing-primitives-not-rolling-your-own.md) pitfall catalog as automation so the next engineer doesn't have to have read it.

- **KMS and envelope encryption from the first version**, not retrofitted. Deciding where the key lives *after* code exists is how "hardcode it just for now" wins by default. If the key's home is designed first, the hardcoded-key path never becomes the path of least resistance.

- **A per-key encryption counter / metric wired to rotation**, so the [L07](./lessons/L07-nonces-and-iv-reuse.md) nonce-volume ceiling is an automatic trigger rather than a thing someone was supposed to remember.

- **Known-answer tests in the test suite** for any crypto that crosses a language or library boundary, pinned so a dependency upgrade that silently changes behavior fails the build instead of production.

- **Decrypt-failure and signature-verification-failure metrics and alerts.** A spike in "unable to decrypt" or "signature invalid" is frequently the *first observable symptom* of a key rotation gone wrong, a nonce collision, or a clock-skew problem — but only if you emitted the metric before the spike. Emit one generic decrypt-failure signal (never distinguishing *why* it failed, to avoid the padding-oracle shape from [L10](./lessons/L10-choosing-primitives-not-rolling-your-own.md)) and alert on its rate, not its reason.

- **A written, current inventory of keys, their KMS locations, rotation state, and trust anchors.** When you're mid-incident deciding what to rotate and what "verified" depends on, this document is the difference between a scoped response and a blind one.

---

## See also

- [debug.md](./debug.md) — the staff-level debugging playbook for when the crypto is already misbehaving
- [concepts.md](./concepts.md) — the route up through the primitives these tools inspect
- [L07 — Nonces, IVs, and the Perils of Reuse](./lessons/L07-nonces-and-iv-reuse.md) — the nonce-uniqueness contract that half this instrument panel exists to protect
- [L10 — Choosing What to Use, and Not Rolling Your Own](./lessons/L10-choosing-primitives-not-rolling-your-own.md) — the diagnostic procedure and pitfall catalog these tools automate
- Related corpus guides: [../secrets-management/_index.md](../secrets-management/_index.md) (where keys live operationally), [../tcp-tls-quic/_index.md](../tcp-tls-quic/_index.md) (the transit-layer application), [../owasp-top-10/_index.md](../owasp-top-10/_index.md) (A02:2021 Cryptographic Failures maps onto this domain's misuse catalog)
