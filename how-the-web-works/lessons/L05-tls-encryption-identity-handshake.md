# Lesson 5 — TLS: Encryption, Identity, and the Handshake

> **The pipe before the conversation**: TLS wraps the TCP connection in a layer that guarantees confidentiality, integrity, and authentication before a single byte of HTTP crosses the wire.

**Tier:** Intermediate  ·  **Lesson handle:** A CLI inspection of a live site's certificate chain and negotiated parameters, plus symptom-to-fix diagnoses of three classic TLS errors.

---

## Intuition

Picture a diplomatic courier carrying a sealed pouch between two embassies. The pouch itself is tamper-evident — any attempt to open it mid-journey leaves visible marks. The courier carries official government-issued credentials stamped by an authority both embassies already trust. Before the courier hands over anything, the receiving embassy checks: is the pouch intact? Do the credentials match the expected sender? Is the issuing authority on the approved registry?

That is TLS in one image. The sealed pouch is the encrypted payload — no one in the middle can read it. The tamper-evident seal is the integrity guarantee — any interference is detectable. The credentials checked against the trusted registry are the certificate chain — the server proves it is who it claims to be. The registry itself lives in your operating system and browser: a pre-installed list of trusted certificate authorities whose signatures you already believe.

What TLS does not hide is the identity of the post office the courier walks into. Any observer on the network can see the destination IP address — that is public, it has to be, for packets to be routed. Until Encrypted Client Hello becomes universal, they can also read the SNI field that names the target hostname. TLS secures the contents of the pouch. It does not make the pouch invisible.

---

## What's actually happening

### The three guarantees

TLS provides exactly three things, and understanding what each one means — and what it does not mean — is the foundation of everything else.

**Confidentiality** means the payload is encrypted. An attacker sitting on the same coffee-shop Wi-Fi, or operating a passive tap on a fiber trunk, sees ciphertext. Without the session keys they cannot recover the plaintext. Confidentiality protects the body of your HTTP requests and responses: the cookies, the form fields, the JSON payloads, the HTML.

**Integrity** means that if the ciphertext is modified in transit — even a single flipped bit — the receiving side will detect it and discard the record. The mechanism is an authenticated encryption scheme (in modern TLS, typically AES-GCM or ChaCha20-Poly1305) that computes a tag over each record. You cannot alter the ciphertext without invalidating the tag. This stops active tampering: the attacker who tries to inject content into a stream, or flip a byte hoping to alter a bank transfer amount, is caught.

**Authentication** means you have verified that the server you connected to actually controls the private key for the domain you typed. Without authentication, an attacker could intercept your TCP connection, present their own encryption, and relay your traffic to the real server — a man-in-the-middle attack. You would have confidentiality and integrity with the attacker, not with your bank. Authentication breaks this attack: the server must prove ownership of its private key, and that key must be bound to its domain name by a chain of signatures that terminates at a root you already trust.

Notice what is not on that list. TLS says nothing about whether the website behind the certificate is honest, legal, or safe. A phishing site can have a valid TLS certificate. The padlock in the browser bar means "your connection to this server is private and you are talking to the server that controls this domain." It does not mean "this server is trustworthy."

### What TLS does not hide

Two things remain visible to a network observer even with TLS in use.

The destination IP address must be in the IP packet header — that is how routing works. If you can infer the service from the IP (say, an IP that only serves one major site), you know where the traffic is going.

The SNI hostname is sent in the ClientHello message, which is the very first record the client sends — before any encryption is established. SNI (Server Name Indication) is how a single IP address can serve many different TLS sites: the client names the target hostname in the clear so the server knows which certificate to present. A network observer watching the handshake can read the SNI field and know which domain you are connecting to, even though they cannot read the subsequent HTTP traffic.

Encrypted Client Hello (ECH) is a more recent extension that encrypts the ClientHello (including SNI) using a public key the server has published in DNS. ECH closes this gap, but as of this writing it is not universally deployed or supported.

### The handshake step by step

After the TCP handshake completes (three-way SYN/SYN-ACK/ACK from rung 4), TLS begins. Think of it in four conceptual phases.

#### Phase 1 — Negotiation

The client sends a **ClientHello**. This message advertises the TLS versions the client supports, a list of cipher suites it knows (each suite specifies a key-exchange algorithm, a bulk encryption algorithm, and a MAC/AEAD algorithm), and the SNI hostname. It also includes a random nonce: a freshly generated random value that will feed into key derivation.

The server responds with a **ServerHello** (in TLS 1.3, this is merged with the key exchange). The server picks one TLS version from the client's list and one cipher suite. It sends back its own random nonce. Both sides now agree on the algorithm set.

```text
ClientHello (simplified)
  supported_versions: [TLS 1.3, TLS 1.2]
  cipher_suites:      [TLS_AES_256_GCM_SHA384, TLS_CHACHA20_POLY1305_SHA256]
  server_name:        "shop.example.com"   // SNI, sent in plaintext
  key_share:          <client's ephemeral ECDHE public key>
  random:             <32-byte nonce>
```

#### Phase 2 — Certificate and authentication

The server sends its **certificate chain**: the leaf certificate (the one with your domain name on it), any intermediate certificates, but not the root (the client already has the roots in its trust store). The client must verify every signature in the chain, walking from leaf up to a root it trusts. If any signature is invalid, any certificate is expired, or the chain does not terminate at a trusted root, the connection is aborted with an error.

The leaf certificate contains a Subject Alternative Name (SAN) extension listing the hostnames this certificate is valid for — for example `example.com` and `*.example.com`. The client checks that the hostname it connected to appears in the SAN list. If not, it aborts: this is the name mismatch error.

#### Phase 3 — Key exchange and forward secrecy

The client and server perform a **key exchange** to agree on a shared secret without transmitting that secret over the wire. Modern TLS uses an ephemeral Diffie-Hellman variant (ECDHE — Elliptic Curve Diffie-Hellman Ephemeral). Each side generates a fresh key pair for this session. They exchange public keys. Each side can compute the same shared secret from their own private key and the other side's public key, but an eavesdropper who only sees the public keys cannot compute the shared secret.

The "ephemeral" part is crucial. The Diffie-Hellman keys are generated fresh for each session and discarded afterward. This means **forward secrecy**: if an attacker records the entire TLS handshake and traffic today, and later somehow obtains the server's long-term private key (the one in the certificate), they still cannot decrypt the recorded session. The session keys were derived from ephemeral DH keys that no longer exist. Past sessions are safe even if the future is compromised.

#### Phase 4 — Symmetric bulk encryption begins

Once both sides have derived the shared secret, they use it to derive the actual **session keys** for bulk encryption. From this point on, every record is encrypted and authenticated with a fast symmetric algorithm. This is why TLS uses asymmetric cryptography only during the handshake: asymmetric operations (RSA, elliptic-curve DH) are computationally expensive and only practical for small amounts of data. Symmetric algorithms (AES-GCM, ChaCha20-Poly1305) are orders of magnitude faster and scale to gigabytes of bulk traffic. The handshake uses expensive asymmetric operations to agree on a secret; then it switches to cheap symmetric operations for everything else.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: ClientHello, versions, cipher suites, SNI, key share
    Server-->>Client: ServerHello, chosen version and cipher, key share
    Server-->>Client: Certificate, CertificateVerify, Finished
    Client->>Server: Finished
    Note over Client,Server: Symmetric session keys derived, bulk encryption begins
```
*TLS 1.3 collapses negotiation, certificate exchange, and key confirmation into a single round trip before application data flows.*

### Session resumption

Opening a fresh TLS connection costs at least one round trip (in TLS 1.3; TLS 1.2 costs two). For warm page loads — a user revisiting a site, or a page making many sub-resource requests to the same origin — that round-trip cost adds up. TLS provides session resumption to amortize it.

In **TLS 1.3 session resumption**, after a completed handshake the server sends a **session ticket**: an encrypted blob containing the session state, keyed with a server-side secret. On a subsequent connection, the client sends this ticket back in its ClientHello as a pre-shared key. The server can derive the session keys from the ticket without a full key exchange, and in some configurations data can even be sent in the first flight (0-RTT). 0-RTT has a specific replay-risk tradeoff (non-idempotent requests should not be sent in 0-RTT), but the latency gain on warm loads is real.

### The certificate chain of trust

Zoom in on the chain the server sends during phase 2.

The **leaf certificate** binds a public key to one or more domain names (via the SAN extension). It is signed by an **intermediate certificate authority** (CA). The leaf's signature can only be verified if you have the intermediate's public key — so the server sends the intermediate too.

The intermediate certificate is itself signed by a **root CA** — but root certificates are not sent over the wire. They are pre-installed in the **trust store**: a curated set of root certificates shipped with your operating system or browser. Browser vendors and OS vendors vet and audit root CAs before including them. This is the social contract underlying the entire system: you trust your OS vendor's judgment about which CAs to include, those CAs agree to audit the organizations they issue certificates to, and so the chain of trust holds.

Why intermediates at all? Root CA private keys are extremely sensitive. If a root key were compromised, every certificate on the internet would need to be reconsidered. Root CAs therefore keep their private keys offline, only using them to sign intermediate certificates. Day-to-day issuance is done by intermediates. If an intermediate is compromised, the root CA can revoke it; the blast radius is smaller than a root compromise.

A typical chain looks like this:

```
[Your domain leaf cert]
    signed by →
[Intermediate CA cert]
    signed by →
[Root CA cert]  ← already in your trust store; not sent over the wire
```

The client verifies each link and checks that the final link terminates at a root in its trust store.

### SNI and virtual hosting

One public IP address might host thousands of different HTTPS sites. Before TLS encryption begins, the server needs to know which certificate to present — it cannot wait until HTTP starts because the certificate is sent during the TLS handshake, before any HTTP.

SNI (Server Name Indication) is the TLS extension that solves this. The client includes the target hostname in plaintext in the ClientHello. The server reads the SNI field, selects the matching certificate, and proceeds. Without SNI, each HTTPS site would require its own dedicated IP address, which is impractical at scale. SNI is why your CDN can serve a million domains from a shared IP pool.

### The five classic failure modes

**1. Expired certificate.** Every certificate has a `notBefore` and `notAfter` field. If the current time is outside that range, the browser shows an error. The usual cause is a missed renewal — certificate management is operationally tedious. One subtle variant: the current time on the *server* or *client* is wrong. A client whose clock is years in the future will see valid certificates as expired. Check system time before blaming the certificate.

**2. Name mismatch.** The hostname you connected to is not listed in the certificate's SAN extension. You connected to `api.example.com` but the certificate only covers `www.example.com`. Or you connected over an IP address and the certificate only covers a hostname. The fix is to issue a certificate that covers the actual hostnames you need — wildcard certificates (`*.example.com`) cover one level of subdomain.

**3. Incomplete chain.** The server sent only its leaf certificate without the intermediate. The client cannot walk from the leaf up to a root it trusts because the intermediate is missing. This works on some clients (especially browsers that cache intermediates from previous visits) but fails on others (fresh mobile apps, automated clients, older systems that do not cache intermediates). The fix is server-side: configure your web server to send the full chain including all intermediates. This is one of the most common deployment mistakes, and it is invisible until someone hits it from a cold client.

**4. Untrusted root.** The chain is complete and all signatures are valid, but the root CA is not in the client's trust store. Most commonly seen with self-signed certificates (a certificate that signs itself, with no chain at all) and with private internal CAs that issue certificates for internal services. The fix for self-signed is to install the root in the client's trust store, or better, use a public CA even for internal services (Let's Encrypt issues certificates for free). For development and testing, `curl -k` / `openssl s_client` with `-verify 0` can bypass verification, but never in production.

**5. Version or cipher mismatch.** The client offers a set of TLS versions and cipher suites; the server's configuration intersects with neither. Old servers still configured to only support TLS 1.0 fail when the client requires a minimum of TLS 1.2. Old clients without support for modern cipher suites fail to connect to servers that have removed legacy suites for security reasons. The fix is on the server side: configure a TLS version range and cipher suite list that covers your target client population.

### TLS termination at the edge

When traffic passes through a CDN, a load balancer, or a TLS-terminating proxy, the TLS connection **ends at that edge device**, not at your origin server. The edge decrypts the traffic, inspects and potentially caches the HTTP, then establishes a separate connection to your origin. That second connection may itself be TLS — "TLS re-encryption" — or it may be plain HTTP over a private network, depending on your configuration.

This has several implications for debugging. If you see a TLS error, it may be a problem with the CDN's certificate (facing the client) or with the origin's certificate (facing the CDN), and these are different certs, different renewal schedules, and different failure modes. When checking a live certificate with `openssl s_client`, you will see the CDN's certificate, not the origin's. To inspect the origin certificate directly you would need to connect to the origin IP on port 443, possibly bypassing DNS, and supply the correct SNI manually.

It also means the CDN has full plaintext visibility into your traffic. You are trusting the CDN operator. The TLS guarantee is point-to-point, not end-to-end across multiple hops.

---

## The workflow (copy this)

Use this sequence every time you need to inspect a site's TLS posture or diagnose a TLS error.

**Step 1 — Basic certificate inspection with openssl s_client**

```bash
openssl s_client -connect example.com:443 -servername example.com
```

The `-servername` flag sends the SNI header; without it some servers present the wrong certificate. Read the output top to bottom:

- The first block shows the certificate chain the server sent, numbered from 0 (leaf) upward.
- `Verify return code: 0 (ok)` means the chain validated cleanly against your local trust store.
- Any non-zero return code names the failure (e.g., `10 (certificate has expired)`, `21 (unable to verify the first certificate)` for a missing intermediate, `18 (self signed certificate)`).

**Step 2 — Read the leaf certificate details**

```bash
openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -text
```

Look for:
- `Not Before` / `Not After` — validity window
- `Subject Alternative Name` — the exact hostnames covered
- `Issuer` — which CA signed this leaf
- `Subject` — the cert's own identity

**Step 3 — Check the negotiated protocol and cipher suite**

```bash
openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | grep -E "Protocol|Cipher"
```

You want `Protocol: TLSv1.3` (or at minimum TLSv1.2) and a modern cipher suite like `TLS_AES_256_GCM_SHA384` or `ECDHE-RSA-AES256-GCM-SHA384`.

**Step 4 — Verbose curl to see the handshake summary**

```bash
curl -v https://example.com 2>&1 | head -60
```

`curl -v` prints the TLS negotiation summary, certificate subject and expiry, and the HTTP exchange. For TLS errors it prints a human-readable error before bailing out. Faster than `openssl s_client` for quick checks.

**Step 5 — Test a specific TLS version**

```bash
# Force TLS 1.2 to check compatibility
openssl s_client -connect example.com:443 -servername example.com -tls1_2

# Force TLS 1.3
openssl s_client -connect example.com:443 -servername example.com -tls1_3
```

If the server rejects the version you force, the connection fails with a handshake error.

**Step 6 — Connect directly to an origin behind a CDN**

If you suspect the CDN is masking an origin TLS problem:

```bash
openssl s_client -connect <origin-ip>:443 -servername example.com
```

Replace `<origin-ip>` with the actual origin server IP. The `-servername` flag still sends the correct SNI so the origin selects the right certificate.

---

## Produce the artifact

Below is your chain-inspection artifact and three diagnostic diagnoses. Fill in the bracketed placeholders for a real site.

```
=== TLS CHAIN INSPECTION: [example.com] ===

Date of inspection: [YYYY-MM-DD]
Tool: openssl s_client -connect [example.com]:443 -servername [example.com]

--- Chain ---
Depth 0 (leaf):
  Subject: CN=[example.com]
  Issuer:  CN=[Intermediate CA Name], O=[CA Organization]
  SAN:     DNS:[example.com], DNS:[*.example.com]
  Valid:   [Not Before] → [Not After]

Depth 1 (intermediate):
  Subject: CN=[Intermediate CA Name], O=[CA Organization]
  Issuer:  CN=[Root CA Name], O=[Root CA Organization]
  Valid:   [Not Before] → [Not After]

Root (not transmitted; found in trust store):
  CN=[Root CA Name], O=[Root CA Organization]

--- Negotiated Parameters ---
Protocol:    [TLSv1.3 / TLSv1.2]
Cipher:      [e.g., TLS_AES_256_GCM_SHA384]
Key exchange: [e.g., ECDH P-256 (ephemeral — forward secrecy: YES)]

--- Verification ---
Verify return code: 0 (ok)   ← or paste actual code + message

=== THREE DIAGNOSES ===

Diagnosis A — EXPIRED CERTIFICATE
  Symptom: curl output shows "certificate has expired" or
           openssl returns "Verify return code: 10"
  Root cause: [Not After] is in the past, OR client clock is far in the future.
  Check: openssl x509 -noout -dates on the cert; cross-check with `date` on the server.
  Fix: Renew the certificate and deploy it. If auto-renewal (e.g., certbot) was supposed
       to handle this, investigate why the renewal cron failed. If the clock is wrong on
       the client machine, sync via NTP.

Diagnosis B — INCOMPLETE CHAIN (missing intermediate)
  Symptom: Works in Chrome (which caches intermediates) but fails in curl, mobile apps,
           or fresh clients with "unable to verify the first certificate" (code 21).
  Root cause: Server is sending only the leaf certificate, not the intermediate(s).
  Check: openssl s_client output — the chain should show depth 0 AND depth 1.
         If you only see depth 0, the intermediate is missing.
  Fix: Configure the web server (nginx: ssl_certificate should point to a full-chain
       PEM that includes both leaf and intermediate; Apache: SSLCertificateChainFile or
       use a combined chain file). Re-run openssl s_client to verify depth 1 appears.

Diagnosis C — NAME MISMATCH
  Symptom: Browser shows "Your connection is not private" with ERR_CERT_COMMON_NAME_INVALID.
           openssl returns "Verify return code: 62 (hostname mismatch)"
  Root cause: The hostname you connected to is not covered by any name in the SAN list.
  Check: openssl x509 -noout -text | grep -A5 "Subject Alternative Name"
         Compare listed names against the hostname you used.
  Fix: Issue a new certificate that includes the missing hostname in its SAN list.
       If using a wildcard, confirm that wildcards only cover one level (*.example.com
       covers api.example.com but NOT staging.api.example.com).
```

---

## Pitfalls

**Pitfall 1: Blaming the browser for a missing intermediate**
The tell: Your site works fine in Chrome on your laptop but throws a certificate error for a teammate on a fresh machine, or in your mobile app, or in an automated script. Chrome aggressively caches intermediates it has seen before and will silently fill in a missing intermediate from its cache. A fresh client has no such cache. You conclude "it works" and ship it.
Fix: Always verify the chain from a client that has never seen your certificate before. `openssl s_client` from a fresh shell is the cleanest tool for this; it does not use a certificate cache.

**Pitfall 2: Assuming HTTPS hides which site you visit**
The tell: You tell a user "your traffic is encrypted" and they assume that means a network observer cannot tell they visited your site.
Fix: Remember the two leaks: the destination IP is always visible, and the SNI hostname is sent in plaintext in the ClientHello (unless ECH is deployed). HTTPS hides the content of the conversation. It does not hide the address on the envelope.

**Pitfall 3: Ignoring clock skew as a cause of "expired" errors**
The tell: A certificate inspector shows the cert is valid for another six months, but a specific machine (an EC2 instance, a CI runner, a Docker container) sees it as expired.
Fix: Check the system clock on the machine reporting the error — `date` on Linux/macOS. Virtual machines and containers that were suspended and resumed often have drifted clocks. Sync with NTP (`ntpdate` or `timedatectl` depending on the OS).

**Pitfall 4: Treating the padlock as a trustworthiness indicator**
The tell: You reassure a user that a site is safe because it has HTTPS. The site is a convincing phishing replica.
Fix: The padlock means the channel is private and authentic — you are definitely talking to the server that controls the certificate's domain. It says nothing about what that server will do with your data, whether the domain name is legitimate, or whether the organization behind it is honest. Certificate issuance is automated and cheap; any organization can get a certificate for any domain they register. Trust the channel, not necessarily the destination.

**Pitfall 5: Forgetting TLS termination point when debugging origin issues**
The tell: You inspect the TLS certificate from your laptop using `openssl s_client example.com:443` and everything looks clean — valid chain, not expired, right hostname. But your origin server is serving an expired self-signed cert, causing errors for the CDN health check but not visible in your test.
Fix: When your traffic passes through a CDN or load balancer, `openssl s_client` against the public hostname shows the edge's certificate, not the origin's. To inspect the origin certificate, connect directly to the origin IP with the correct SNI: `openssl s_client -connect <origin-ip>:443 -servername example.com`.

**Pitfall 6: Confusing authentication with authorization**
The tell: You explain that TLS authenticates the user to the server, or that HTTPS means the server knows who you are.
Fix: TLS in its standard configuration provides server authentication only — the client verifies the server's identity. Client authentication (mutual TLS / mTLS) exists and is used in some contexts (internal services, API clients), but it is not the default. Standard HTTPS proves you are talking to the right server; it does not prove to the server who you are. User identity comes from application-layer mechanisms (cookies, tokens, passwords) — those live in HTTP, the topic of rung 6.

---

## Terms used

- **TLS (Transport Layer Security)** — The protocol that wraps a TCP connection in encryption, integrity checking, and authentication. Current versions are 1.2 and 1.3.

- **SSL (Secure Sockets Layer)** — The predecessor to TLS, now deprecated. The name lingers colloquially (people say "SSL certificate"), but all modern deployments use TLS.

- **Confidentiality** — The guarantee that encrypted data cannot be read by anyone without the session keys. An eavesdropper sees ciphertext only.

- **Integrity** — The guarantee that ciphertext cannot be modified in transit without detection. Each TLS record includes an authentication tag; a tampered record is discarded.

- **Authentication** — The guarantee that the server you connected to actually controls the private key bound to its domain name by the certificate chain. Prevents man-in-the-middle attacks.

- **Cipher suite** — A named combination of algorithms: a key-exchange algorithm, a bulk encryption algorithm, and a message authentication algorithm. Negotiated during the handshake.

- **Symmetric encryption** — Encryption where the same key is used to encrypt and decrypt. Fast enough for bulk data. Examples: AES-GCM, ChaCha20-Poly1305.

- **Asymmetric encryption** — Encryption using a key pair: a public key (shareable) and a private key (secret). Computationally expensive; used only during the handshake for key exchange and signatures.

- **Key exchange** — The process by which client and server agree on a shared secret over a public channel without transmitting that secret. TLS 1.3 uses ephemeral Diffie-Hellman variants.

- **Forward secrecy** — The property that compromise of the server's long-term private key cannot decrypt past recorded sessions, because those sessions used ephemeral keys that are no longer available.

- **Certificate** — A signed data structure binding a public key to an identity (domain name, organization). Signed by a certificate authority using asymmetric cryptography.

- **Leaf certificate** — The certificate at the bottom of the chain: the one that directly names your domain. Signed by an intermediate CA.

- **Intermediate certificate** — A certificate in the middle of the chain, issued by a root CA and used to sign leaf certificates. Allows root CA private keys to remain offline.

- **Root CA** — A certificate authority whose root certificate is directly trusted by the OS or browser trust store. The anchor of the entire chain of trust.

- **Certificate authority (CA)** — An organization authorized to issue certificates after verifying the applicant controls the named domain (or organization, for higher-validation levels).

- **Certificate chain** — The sequence of certificates from leaf to root that establishes a trust path. The server sends leaf and intermediates; the client supplies the root from its trust store.

- **Trust store** — The pre-installed set of trusted root CA certificates shipped with an operating system or browser. Curated by the OS/browser vendor.

- **SAN (Subject Alternative Name)** — A certificate extension listing the hostnames (and optionally IP addresses) the certificate covers. The authoritative field for name matching; the older CN field is ignored for this purpose in modern clients.

- **SNI (Server Name Indication)** — A TLS extension in the ClientHello that names the target hostname in plaintext, allowing one IP to serve many TLS sites. Visible to network observers.

- **Encrypted Client Hello (ECH)** — A newer TLS extension that encrypts the ClientHello (including SNI) so the target hostname is not visible to observers. Requires a server-published public key in DNS.

- **Session resumption** — A mechanism for subsequent connections to skip parts of the handshake by reusing state from a prior session (via session tickets in TLS 1.3), reducing round-trip cost.

- **TLS termination** — The point at which a TLS connection is decrypted. At a CDN or load balancer, TLS terminates at the edge device; a separate connection carries traffic to the origin.

---

## Going deeper

**Read:**
- RFC 8446 (TLS 1.3) — the actual specification. Section 2 is a readable overview of the protocol design goals; the appendices on prior versions explain what changed and why.
- "Bulletproof TLS and PKI" by Ivan Ristić — the most practical deep-dive on the certificate ecosystem, the CA/Browser Forum rules, and operational pitfalls.
- The SSL Labs grading criteria (Qualys SSL Labs) — a useful rubric for understanding what "good TLS configuration" means in practice: supported versions, cipher suite ordering, HSTS, certificate chain completeness.

**Practice:**
- Run the full artifact workflow on three different sites: a major CDN-backed site, a smaller site likely running its own nginx, and an API endpoint you work with. Compare negotiated cipher suites and chain depths. Note any differences in how quickly you spot the termination point.
- Deliberately generate the three error conditions in a local environment: use `openssl req -x509 -newkey rsa:2048 -nodes` to create a self-signed cert, serve it locally, and watch `openssl s_client` report the untrusted-root error. Then backdate or forward-date your system clock and watch the expired error appear. This burns in the error messages so you recognize them instantly in production.
- Use `curl -v --tlsv1.2 --tls-max 1.2 https://example.com` to force TLS 1.2 on a site you control and verify it accepts both versions.

**Bridge to rung 6:**
The TLS handshake is complete. Client and server have a shared set of session keys; everything from here on is encrypted. What happens next? The client sends the first HTTP request — a method, a path, headers, possibly a body. The server sends back a status code and a response. Rung 6 is exactly that: the HTTP contract. Methods, idempotency, status code families, headers, cookies, and how stateless requests layer a stateful session on top of a stateless protocol. All of that happens inside the secure pipe you just built.
