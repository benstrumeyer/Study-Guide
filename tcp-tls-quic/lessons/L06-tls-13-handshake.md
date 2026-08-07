# The TLS 1.3 Handshake

> How two strangers agree on a secret in one round trip, in full view of everyone, and why TLS 1.3 threw out half of what TLS 1.2 carried.

**Tier:** 6/10 - Locking the Channel | **Lesson handle:** `tls-13-handshake`

## Intuition

Rungs 2-5 got you a working TCP connection: bytes flow reliably, in order, at a rate the network can bear. But every one of those bytes crosses the wire in the clear. Any router, WiFi access point, ISP middlebox, or coffee-shop neighbor on the path can read them, and — worse — modify them or impersonate the server entirely.

TLS (Transport Layer Security) fixes that by giving you three guarantees on top of the raw byte stream:

1. **Confidentiality** — eavesdroppers see ciphertext, not your data.
2. **Integrity** — any tampering with the bytes in flight is detected and the connection dies rather than delivering corrupted-on-purpose data.
3. **Authentication** — you know you're talking to the server you intended (and optionally, the server knows who you are).

The magic trick at the center is this: two parties who have never met, communicating over a channel that an attacker can fully observe, end up sharing a secret the attacker cannot compute. That sounds impossible until you meet Diffie-Hellman key exchange, which is the engine of the whole handshake.

The handle for this rung: **TLS 1.3 is a one-round-trip key agreement in public that eavesdroppers can watch but never solve.**

Here's the mental model for Diffie-Hellman, in its classic paint-mixing form. Alice and Bob agree publicly on a common base color. Each picks a secret color and mixes it with the base. They swap the mixtures — in public, attacker watching. Each then mixes their own secret color into the mixture they received. Both now hold the same final color (base + Alice's secret + Bob's secret), but the attacker, who saw only the base and the two intermediate mixtures, can't produce it — because *unmixing* paint is hard. In the real protocol, "mixing" is a mathematical operation (elliptic-curve scalar multiplication in the common case) that's cheap to do and computationally infeasible to reverse.

TLS 1.3, standardized in RFC 8446 (2018), is the current version, and it's a dramatic simplification of TLS 1.2. The design pressure was twofold: **speed** (1.2 needed two round trips before application data could flow; 1.3 needs one) and **safety** (1.2 accumulated twenty years of optional features, legacy ciphers, and negotiation flexibility, and nearly every famous TLS attack — from BEAST to POODLE to FREAK to Logjam — exploited exactly that flexibility). TLS 1.3's answer was to delete almost everything optional and make the secure path the only path.

## What's actually happening

### The cast of guarantees, precisely

Before the message flow, be precise about what each guarantee means mechanically:

- **Confidentiality** comes from symmetric encryption (AES-GCM or ChaCha20-Poly1305 in TLS 1.3) using keys derived from the handshake. Symmetric crypto is fast; the expensive asymmetric math happens only during the handshake, to *agree on* those symmetric keys.
- **Integrity** comes from the fact that TLS 1.3's ciphers are all **AEAD** ciphers — Authenticated Encryption with Associated Data. Every encrypted record carries an authentication tag; flip one bit in transit and decryption fails loudly.
- **Authentication** comes from the server proving two things: that it holds the private key matching a certificate (via a signature made during the handshake), and that the certificate ties that key to the name you asked for (that second part — chains, CAs, trust stores — is Rung 7's whole lesson; here we treat "validate the certificate" as a black box).

### The message flow

TLS 1.3 completes the cryptographic handshake in **one round trip** (1-RTT). Here is the full flow for a fresh connection:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C: Picks DH key pair(s),<br/>guesses the group
    C->>S: ClientHello<br/>(supported versions, cipher suites,<br/>key_share, SNI, ALPN, random)
    Note over S: Picks cipher suite + key share,<br/>computes shared secret,<br/>derives handshake keys
    S->>C: ServerHello (chosen suite, key_share, random)
    S->>C: [encrypted] EncryptedExtensions
    S->>C: [encrypted] Certificate
    S->>C: [encrypted] CertificateVerify (signature over transcript)
    S->>C: [encrypted] Finished (MAC over transcript)
    Note over C: Computes same shared secret,<br/>validates cert, verifies signature<br/>and Finished
    C->>S: [encrypted] Finished
    C->>S: [encrypted] Application data
    S->>C: [encrypted] Application data
```

**One round trip: the client's first flight carries its key share, so the server can encrypt everything after ServerHello — application data flows after just 1 RTT of handshake.**

Walk each message:

**ClientHello.** The client's opening move, and the only fully-plaintext message of consequence. It carries:

- The list of **cipher suites** the client supports. In TLS 1.3 this list is tiny — the RFC defines five suites, and in practice you'll see three: `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`. Note what a 1.3 cipher suite names: an AEAD cipher and a hash for key derivation. That's it. (Contrast with 1.2, below.)
- The **key_share extension** — this is the heart of the 1-RTT trick. The client doesn't wait to find out which Diffie-Hellman group the server prefers; it *guesses* (almost always x25519, an elliptic curve), generates an ephemeral key pair, and includes the public half right here in the first message. If the server supports the group, the key exchange is already half done at time zero.
- **supported_versions** — how 1.3 actually negotiates its version. For middlebox-compatibility reasons the legacy version field in the ClientHello still says "TLS 1.2"; real version selection moved into this extension.
- **SNI** (Server Name Indication) — the hostname the client wants, so a server hosting many sites can pick the right certificate.
- **ALPN** — the application protocol the client wants to speak over TLS (e.g. HTTP/2 vs HTTP/1.1), negotiated here so no extra round trip is spent on it. (SNI and ALPN get fuller treatment in Rung 7.)
- A 32-byte **random** value, mixed into the key derivation so every handshake is unique.

**ServerHello.** The server picks one cipher suite from the client's list and — critically — sends back its own **key_share** for the group the client offered. At this instant, both sides can compute the ephemeral Diffie-Hellman shared secret. The server does so immediately, derives the **handshake traffic keys**, and *everything after ServerHello is encrypted*. This is one of 1.3's quiet wins: in TLS 1.2, the server's certificate crossed the wire in plaintext; in 1.3, a passive observer never sees it.

(If the client guessed a group the server doesn't support, the server sends a **HelloRetryRequest** naming a group it does support, and the client retries — costing one extra round trip. In practice x25519 is near-universally supported, so this path is rare.)

**EncryptedExtensions.** Server responses to extensions that don't affect the crypto itself (the ALPN choice lands here, for instance). Encrypted, hence the name — 1.2 sent this kind of thing in the clear.

**Certificate.** The server's certificate chain — its leaf certificate plus the intermediates needed to link it to a root the client trusts. The client validates this chain (Rung 7's subject).

**CertificateVerify.** The message that makes the certificate mean something *for this connection*. The server signs a hash of the **entire handshake transcript so far** with the private key corresponding to its certificate. This proves, live, that whoever is on the other end actually possesses the private key — a stolen certificate file without the key is useless — and binds that proof to this specific handshake, key shares and all, so it can't be cut-and-pasted into a different connection.

This is also a real change from 1.2's most common mode: in 1.2 with RSA key exchange, the server never made a signature during the handshake at all — it proved key possession implicitly by being able to decrypt a secret the client had encrypted to its public key. 1.3 requires an explicit digital signature every time.

**Finished (server, then client).** Each side sends a MAC (message authentication code) computed over the whole handshake transcript using keys derived from the shared secret. If any message was altered in flight — say, an attacker tried to strip a strong cipher from the ClientHello list to force a weak one — the transcripts won't match, the Finished MACs won't verify, and the handshake aborts. This is the handshake's tamper-evident seal, and it's what makes downgrade-by-modification attacks fail.

After the server's Finished, the server *may* immediately send application data (the client's authentication of the server isn't complete until the client checks everything, but the server has nothing to wait for). After the client's Finished, both directions are fully established, running on the **application traffic keys** — a separate set of keys derived alongside but independent of the handshake keys.

### Ephemeral Diffie-Hellman and forward secrecy

The "E" matters enormously. Both key shares in the handshake are **ephemeral**: generated fresh for this connection and destroyed afterward. The consequence is **forward secrecy** — and the cleanest way to feel it is to compare against what TLS 1.2 commonly did.

TLS 1.2 supported (and much deployment used) **RSA key exchange**: the client generated the session secret, encrypted it with the *long-lived* public key in the server's certificate, and sent it over. Fine — until the day the server's private key leaks (breach, subpoena, disgruntled admin, Heartbleed). Then every recorded past conversation becomes decryptable: an adversary who taped years of your ciphertext can now unwrap every session key at leisure. This isn't hypothetical paranoia; "record now, decrypt later" is a standard capability of well-resourced adversaries.

TLS 1.3 removed static RSA key exchange entirely. The session secret is *never transmitted*, even encrypted — it's *computed independently* at both ends from ephemeral key pairs that no longer exist an hour later. The certificate's long-lived key is used only for the CertificateVerify *signature*, which authenticates but doesn't encrypt anything. Steal the server's private key today and you can impersonate the server *going forward* (bad, but detectable and revocable) — you cannot decrypt a single byte of *past* traffic. Each connection's secret died with its ephemeral keys.

```mermaid
flowchart TD
    A[Server private key compromised] --> B{Key exchange used}
    B -->|TLS 1.2 static RSA| C[All recorded past sessions decryptable<br/>session keys were encrypted to this key]
    B -->|TLS 1.3 ephemeral DH| D[Past sessions stay sealed<br/>ephemeral secrets are gone]
    D --> E[Attacker can only impersonate<br/>future connections until cert revoked]
```

**Forward secrecy in one picture: with ephemeral DH, a leaked server key compromises the future, never the past.**

One more derivation detail worth knowing by name: TLS 1.3 feeds the DH shared secret through **HKDF**, a key-derivation function, in a structured **key schedule** that outputs separate keys for each purpose and direction — client handshake key, server handshake key, client application key, server application key. You don't need the schedule's internals at this rung; you need the principle: *one shared secret, many single-purpose keys, and compromise of one doesn't hand over the others.*

### What 1.3 removed from 1.2, and why

TLS 1.3's biggest feature is a deletion list. The pattern behind almost every removal: **optionality was the attack surface.** If a weak mode exists and negotiation can be influenced, attackers find a way to steer victims into the weak mode.

| Removed in TLS 1.3 | What it was | Why it died |
|---|---|---|
| Static RSA key exchange | Client encrypts session secret to the cert's key | No forward secrecy; decades of padding-oracle attacks against RSA encryption (Bleichenbacher and descendants) |
| Non-ephemeral (static) DH | Reused DH keys across connections | Same forward-secrecy failure |
| CBC-mode cipher suites | Block cipher + separate MAC | Padding-oracle and timing attacks (BEAST, Lucky13, POODLE's SSLv3 cousin); AEAD-only now |
| RC4 | Stream cipher | Statistical biases made plaintext recovery practical |
| Compression | Compress-then-encrypt | Compression ratio leaks plaintext content (CRIME attack) |
| Renegotiation | Redo the handshake mid-connection | Injection attacks at the renegotiation seam; replaced by narrow post-handshake messages |
| Custom/weak DH and export ciphers | Negotiable parameters, deliberately weakened 1990s "export" modes | FREAK and Logjam downgraded victims to 512-bit crypto that was breakable in hours; 1.3 allows only a short vetted list of named groups |
| MD5, SHA-1 in signatures | Legacy hashes | Practical collisions |

**The 1.2-to-1.3 diet: every row is a class of real-world attacks that became structurally impossible rather than "disabled by best-practice configuration."**

The deeper lesson for a systems designer: TLS 1.2 could be configured securely, and experts published long guides on how. TLS 1.3 *cannot easily be configured insecurely*. When you design a protocol or an API, "the safe way is the only way" beats "the safe way is documented" every time.

And the round-trip win falls out of the same simplification: 1.2 needed a first round trip to *negotiate* parameters before key exchange could even start. 1.3 shrank the parameter space enough that the client can open with a key share for the group everyone uses — negotiation and key exchange collapsed into the same flight. Recall Rung 5: for short transfers, round trips *are* the cost. Cutting the TLS handshake from 2 RTT to 1 RTT (on top of TCP's 1 RTT) is a direct, universal latency win on every fresh HTTPS connection.

> **Common misconception:** "TLS encrypts my data with the server's certificate / public key." It does not — and in TLS 1.3, *nothing* is encrypted with the certificate's key, ever. Bulk data is encrypted with symmetric AEAD keys; those keys are derived from an ephemeral Diffie-Hellman exchange; the certificate's key is used exactly once, to *sign* the handshake transcript in CertificateVerify. The certificate answers "who am I talking to?", never "how is this encrypted?" Confusing these two roles is the single most common TLS misunderstanding, and it makes forward secrecy impossible to reason about.

> **Common misconception:** "TLS means nobody can see anything about my connection." A passive observer still sees plenty: the server's IP address, the SNI hostname in the ClientHello (plaintext in standard TLS 1.3 — Encrypted Client Hello is an extension designed to close this, still in deployment), packet sizes, and timing. TLS protects *content*, not *metadata*.

## The workflow (copy this)

When you need to reason about a TLS connection — debugging, interviewing, or designing — walk it in this order:

1. **Establish what's underneath.** TLS 1.3 assumes an ordered reliable byte stream (TCP, from Rungs 2-3). Total cost of a fresh HTTPS connection = TCP handshake (1 RTT) + TLS handshake (1 RTT) before the first request can even be sent.
2. **Inspect the ClientHello.** It's plaintext, so any packet capture shows it. Check: offered versions (in supported_versions), cipher suites, key_share groups, SNI, ALPN. Nine out of ten "TLS won't connect" problems are visible right here as a mismatch between what the client offers and what the server accepts.
3. **Find the ServerHello and confirm the selection.** Which suite and group did the server pick? Did a HelloRetryRequest appear (client guessed the wrong group — an extra RTT you can eliminate)?
4. **Check the authentication step conceptually.** Certificate chain valid for the SNI name? CertificateVerify signature good? (Tools do this for you; Rung 7 teaches you to do it yourself.)
5. **Confirm Finished completes both ways.** A handshake that dies between ServerHello and Finished usually means certificate rejection (client side) or a transcript/MAC problem (rare, smells like a broken middlebox).
6. **Then and only then think about record-layer issues.** Once Finished exchanges, crypto problems are essentially over; remaining issues are application-level.

The practical inspection commands:

```bash
# Watch a full handshake, print negotiated version/suite/chain
openssl s_client -connect example.com:443 -tls1_3

# Same, offering a specific ALPN protocol
openssl s_client -connect example.com:443 -alpn h2

# curl's view: timing split showing TCP connect vs TLS done
curl -w 'tcp: %{time_connect}  tls: %{time_appconnect}\n' -o /dev/null -s https://example.com/
```

In `curl`'s output, `time_appconnect - time_connect` is roughly your TLS handshake cost — on a fresh 1.3 connection it should be close to one RTT (plus crypto compute, which is small on modern hardware).

In Wireshark, filter `tls.handshake.type == 1` for ClientHellos; remember that with 1.3 you'll see ClientHello and ServerHello and then mostly opaque "Application Data" records, because everything after ServerHello is encrypted — that's the protocol working, not Wireshark failing.

## Produce the artifact

Do this now, from memory first, then verify:

1. **Draw the 1-RTT TLS 1.3 handshake** on paper: both parties, every message in order (ClientHello with key_share; ServerHello with key_share; then encrypted EncryptedExtensions, Certificate, CertificateVerify, Finished; then client Finished). Mark with a bracket **exactly where encryption begins** in each direction. Annotate ClientHello with the three things it must carry for 1-RTT to work (key_share, cipher suites, supported_versions).
2. **Write the forward-secrecy argument in four sentences**, as if to a junior engineer: what the ephemeral keys are, what the certificate key actually does, what an attacker who records everything sees, and what happens when the server key later leaks — under 1.2-RSA vs 1.3.
3. **Run the verification:** `openssl s_client -connect example.com:443 -tls1_3` against a real site. In the output, identify the negotiated protocol version, the cipher suite, and the certificate chain, and match each to the message in your diagram that carried it.
4. Optional but excellent: capture your own handshake with Wireshark or `tcpdump` while loading an HTTPS page, and confirm the shape — two Hello messages visible, everything else opaque.

If your diagram from memory missed CertificateVerify — the most commonly forgotten message — note *why* it exists (live proof of private-key possession, bound to this transcript) and redraw.

## Pitfalls

- **Believing the certificate encrypts traffic.** Covered above; it signs, it never encrypts, and bulk data uses symmetric AEAD keys from ephemeral DH.
- **Forgetting TLS sits on top of TCP's round trip.** "TLS 1.3 is 1-RTT" describes the TLS layer alone. A cold HTTPS connection still pays TCP's handshake first: 2 RTTs total before the HTTP request leaves. (QUIC, Rung 9, exists substantially to fuse these.)
- **Reading the legacy version field and panicking.** Packet captures of TLS 1.3 show "TLS 1.2" in the record and hello version fields — deliberate camouflage for ossified middleboxes (a theme that returns with force in Rung 9). The real version lives in the supported_versions extension.
- **Assuming SNI is private.** The hostname is plaintext in the ClientHello. Anyone on-path knows *which site* you visited, just not what you did there.
- **Treating "TLS 1.2 with good config" as equivalent to 1.3.** A well-configured 1.2 deployment (ephemeral-DH suites only, AEAD only) gets close on crypto, but still pays 2 RTT, still exposes the certificate in plaintext, and still carries negotiation surface that must be actively kept safe.
- **Expecting to see Certificate messages in a 1.3 capture.** Encrypted after ServerHello. If your tooling shows the chain, it's because the tool is an endpoint (like `openssl s_client`), not an observer.
- **Confusing integrity-of-data with integrity-of-handshake.** AEAD tags protect each record; the Finished MACs protect the *negotiation itself* against tampering. You need both, and they're different mechanisms.

## Terms used

- **TLS** — Transport Layer Security; the protocol providing confidentiality, integrity, and authentication over a reliable byte stream.
- **RFC 8446** — the TLS 1.3 specification (2018).
- **Cipher suite** — the named bundle of algorithms for a connection; in 1.3, just an AEAD cipher + hash function.
- **AEAD** — Authenticated Encryption with Associated Data; encryption that also detects tampering (AES-GCM, ChaCha20-Poly1305).
- **(Ephemeral) Diffie-Hellman (DHE/ECDHE)** — key agreement where both parties derive a shared secret from exchanged public values; *ephemeral* means fresh keys per connection.
- **x25519** — the elliptic-curve DH group most commonly used for TLS 1.3 key shares.
- **key_share** — the ClientHello/ServerHello extension carrying DH public values; what makes 1-RTT possible.
- **Forward secrecy** — property that compromise of long-term keys does not compromise past session traffic.
- **HKDF / key schedule** — the derivation pipeline turning the DH secret into separate single-purpose traffic keys.
- **CertificateVerify** — the server's signature over the handshake transcript, proving live possession of the certificate's private key.
- **Finished** — MAC over the transcript from each side; the tamper-evident seal on the negotiation.
- **HelloRetryRequest** — server's "wrong group, try again" message; costs an extra RTT.
- **SNI** — Server Name Indication; plaintext hostname in the ClientHello.
- **ALPN** — Application-Layer Protocol Negotiation; picks e.g. HTTP/2 vs 1.1 during the handshake.
- **Transcript** — the exact sequence of handshake messages both sides hash, sign (CertificateVerify), and MAC (Finished).

## Going deeper

- **RFC 8446**, sections 2 (protocol overview — genuinely readable) and 4.1 (the hello messages). Reading section 2 top to bottom is the single highest-value hour at this rung.
- **Ilya Grigorik, *High Performance Browser Networking***, ch. 4 (TLS) — the performance framing: handshake cost, why round trips dominate.
- **The Illustrated TLS 1.3 Connection** (tls13.xargs.org) — every byte of a real handshake, annotated; the best companion to your Produce-the-artifact diagram.
- **Cloudflare's TLS 1.3 engineering posts** — deployment-side view of what 1.3 changed and what middleboxes broke.
- Next rungs: Rung 7 opens the black box this lesson skipped (how the client decides the certificate is trustworthy); Rung 8 covers the handshake we *didn't* draw — resumption and 0-RTT, where returning clients skip even the one round trip.

## Check yourself

1. TLS 1.3 completes its handshake in one round trip where TLS 1.2 needed two. What specific change in the ClientHello makes that possible, and what does the client have to gamble on for it to work?
2. Everything after ServerHello is encrypted. What secret are those messages encrypted under, and at what exact moment does each side become able to compute it?
3. Explain forward secrecy via the failure case: a server's private key leaks in 2026, and an adversary has recorded all its traffic since 2020. What can the adversary decrypt if the server ran TLS 1.2 with RSA key exchange, versus TLS 1.3 — and why?
4. What does CertificateVerify prove that the Certificate message alone cannot, and why must the signature cover the whole handshake transcript rather than some fixed challenge string?
5. Name three things TLS 1.3 removed from 1.2 and state the one-sentence design principle that explains all three removals.

<details><summary>Answers</summary>

1. The **key_share extension**: the client generates an ephemeral DH key pair and sends the public half in its very first message, instead of waiting for negotiation. The gamble is the **group choice** — the client guesses which DH group the server supports (nearly always x25519). Wrong guess → HelloRetryRequest → one extra round trip.
2. They're encrypted under **handshake traffic keys** derived (via the HKDF key schedule) from the **ephemeral DH shared secret**. The server can compute it the moment it has the client's key_share and has generated its own (i.e., when constructing ServerHello); the client can compute it the moment it receives the server's key_share in ServerHello.
3. Under 1.2 static-RSA, each session's secret was **encrypted to the server's long-term key and sent on the wire** — so the leaked key retroactively unwraps every recorded session: six years of traffic decrypted. Under 1.3, session secrets were **computed from ephemeral key pairs that were destroyed** after each connection; the long-term key only ever made signatures. Nothing recorded can be decrypted; the leak only enables impersonation going forward until the certificate is revoked.
4. It proves **live possession of the private key** — a certificate is a public document anyone could replay, but only the true key holder can produce a fresh signature. Signing the **transcript** binds the proof to *this* handshake (these key shares, these randoms, this cipher choice), so the signature can't be lifted into another connection, and it doubles as tamper-evidence over everything said so far. A fixed challenge string would be replayable and would bind nothing.
5. Any three of: static RSA key exchange, static DH, CBC cipher suites, RC4, compression, renegotiation, export/custom weak DH parameters, MD5/SHA-1 signatures. The principle: **remove negotiable optionality — every optional weak mode was an attack surface for downgrade and oracle attacks, so 1.3 made the secure path the only path** (and forward secrecy mandatory).

</details>

## TL;DR

- TLS gives three guarantees over TCP's byte stream: **confidentiality** (AEAD symmetric encryption), **integrity** (authentication tags + Finished MACs), **authentication** (certificate + CertificateVerify signature).
- The core trick is **ephemeral Diffie-Hellman**: both sides compute the same secret from publicly exchanged values; observers can watch but can't solve.
- **1-RTT flow:** ClientHello (with key_share guess) → ServerHello (with key_share) → then *encrypted* EncryptedExtensions, Certificate, CertificateVerify, Finished → client Finished → data. Encryption starts immediately after ServerHello.
- **CertificateVerify** = live signature over the transcript, proving private-key possession; **Finished** = MAC over the transcript, sealing the negotiation against tampering and downgrade.
- **Forward secrecy:** session secrets are computed from ephemeral keys and never transmitted; a later server-key leak exposes zero past traffic. TLS 1.2's static RSA had exactly this failure, which is why 1.3 killed it.
- The certificate's key **signs, never encrypts** — the most common TLS misconception.
- TLS 1.3 removed static RSA/DH, CBC suites, RC4, compression, renegotiation, and weak/export parameters: **optionality was the attack surface; the safe way became the only way**.
- 1.3 cipher suites are just AEAD + hash; real version negotiation lives in supported_versions (the legacy field says "1.2" as middlebox camouflage).
- TLS still leaks metadata: IP, plaintext SNI hostname, sizes, timing.
- Total cold-connection cost remains TCP 1 RTT + TLS 1 RTT — the seam QUIC (Rung 9) fuses, and resumption/0-RTT (Rung 8) shortcuts.
