# TLS — Encryption, Identity, and the Handshake
> **Two strangers, one shared secret**: How TLS builds a private, authenticated channel from scratch — and what to do when it breaks.

**Tier:** Intermediate  ·  **Lesson handle:** Inspect a live site's certificate chain and negotiated parameters with a CLI tool, walk through each handshake step in plain English, and diagnose three classic TLS errors (expired, hostname mismatch, incomplete chain) from their symptoms to their fix.

---

## Intuition

Imagine you receive a letter from someone claiming to be your bank. The envelope is sealed with wax, and the wax bears a stamp you can verify against a list of trusted stamps published by a notary everyone agrees to trust. If the stamp checks out, you know three things:

1. **The letter hasn't been read or changed in transit** — the wax seal was intact.
2. **The sender is really your bank** — the stamp matches what the notary certified.
3. **Future letters will use a private code only you two know** — the letter included a way to agree on a secret without anyone overhearing.

That's TLS in one paragraph. Before a single byte of your HTTP request travels the wire, your browser and the server play out exactly that three-act drama:

- **Act 1 — Negotiate:** Agree on which cryptographic algorithms both sides support.
- **Act 2 — Authenticate:** The server presents its "stamp" (a certificate), and the browser verifies it against a trusted notary (a Certificate Authority).
- **Act 3 — Key exchange:** Agree on a secret key without ever sending it in the clear, then switch to fast symmetric encryption for everything that follows.

The entire handshake typically takes one to two round trips before data flows. That cost is why TLS has been carefully optimized over the years — but the conceptual structure above has stayed the same since TLS was standardized.

One thing TLS does **not** hide: who you're talking to at the network level. Your IP packets still carry the server's IP address, and the TLS handshake itself broadcasts the server's hostname in a field called SNI (Server Name Indication) — visible to anyone on the path. TLS gives you confidentiality of content, not anonymity of communication.

---

## What's Actually Happening

### The three properties TLS provides

**Confidentiality** means the payload is encrypted; an eavesdropper sees ciphertext. TLS achieves this with symmetric ciphers (like AES-GCM) after the handshake establishes a shared key.

**Integrity** means the payload cannot be tampered with undetected. Every TLS record includes a Message Authentication Code (MAC) computed over the ciphertext. Change a single bit and the MAC fails; the connection is torn down.

**Authentication** means you know which server you're talking to. This is the job of certificates and certificate authorities. Without authentication, confidentiality is worthless — you could have a perfectly encrypted channel to an attacker's server.

### Certificates and the chain of trust

A certificate is a signed data structure that says, roughly: "The public key inside this document belongs to the entity named `example.com`, and I, Intermediate CA Corp, vouch for that." The signature is made with the CA's own private key, so anyone who trusts Intermediate CA Corp can verify it.

But why trust Intermediate CA Corp? Because there's another certificate that says "Intermediate CA Corp's public key is vouched for by Root CA Inc." And Root CA Inc's certificate is **self-signed** — there's no higher authority. The chain bottoms out there, and your operating system or browser ships with a hardcoded list of root CAs it considers trustworthy. Those are called **trusted roots** or **trust anchors**.

This produces a three-link chain in the typical case:

```
[Root CA]  →  signs  →  [Intermediate CA]  →  signs  →  [Server Certificate]
```

When your browser receives a server's certificate, it walks that chain upward until it finds a root it already trusts. If it reaches the top without finding one, you get the dreaded "Your connection is not private" error.

Intermediate CAs exist for operational hygiene: root CA private keys are kept offline in hardware security modules inside physically secured facilities, rarely touched. Day-to-day signing happens with intermediate keys. If an intermediate is ever compromised, it can be revoked without touching the root.

### The handshake, step by step (TLS 1.3)

TLS 1.3 (the current standard) reduced the handshake to **one round trip** for new connections. Here is what happens:

**Step 1 — ClientHello**
The client sends a message containing:
- Which TLS version(s) it supports
- A list of cipher suites it can use (e.g., `TLS_AES_256_GCM_SHA384`)
- A random nonce (used later in key derivation)
- Key share data: the client's half of a Diffie-Hellman key exchange, sent speculatively for the cipher suites it expects the server to pick

**Step 2 — ServerHello + Certificate + CertificateVerify + Finished**
The server responds with everything in one flight:
- Which cipher suite and TLS version it chose
- Its own random nonce
- Its half of the Diffie-Hellman key share
- Its certificate (and the intermediate CA certificates needed to chain up to a root)
- A digital signature over the handshake transcript, proving the server holds the private key matching the certificate's public key
- A "Finished" message — an integrity check over the entire handshake so far

By the end of this step, both sides can independently compute the same session key from the two Diffie-Hellman halves and the nonces. Neither half alone is useful; the combined computation produces a shared secret that was never transmitted.

**Step 3 — Client Finished**
The client verifies the certificate chain, verifies the server's signature, verifies the Finished MAC, then sends its own Finished. From this point on, all records are encrypted with the negotiated symmetric key.

**Application data**
The very next flight can carry the HTTP request — no additional round trips. This one-RTT property (versus TLS 1.2's two RTTs) was a primary design goal of TLS 1.3.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: ClientHello (versions, cipher suites, key share)
    Server->>Client: ServerHello (chosen cipher, key share)
    Server->>Client: Certificate + CertificateVerify
    Server->>Client: Finished
    Client->>Server: Finished
    Client->>Server: Application data (e.g. HTTP request)
```
*TLS 1.3 reaches an encrypted, authenticated channel in one round trip — the server bundles ServerHello through Finished into a single flight.*

### Diffie-Hellman key exchange (the "how do you agree on a secret out loud?" trick)

The math is beautiful but the intuition is enough: both sides agree on public parameters. Each generates a private random number. Each computes a "public share" from that private number and the public parameters, and sends it to the other. Each then combines the other's public share with its own private number. The result on both sides is the same value — and it cannot be derived from the public shares alone without solving a problem that is computationally infeasible.

In TLS 1.3 this is almost always done with **elliptic-curve Diffie-Hellman (ECDH)**, typically on the X25519 curve, which provides strong security with short key sizes.

### SNI — Server Name Indication

A single IP address can host hundreds of HTTPS sites. The server needs to know which certificate to present before the handshake completes. It can't peek at the HTTP Host header because that's inside the encrypted payload — which doesn't exist yet.

SNI solves this by having the client include the target hostname in the **ClientHello**, in plaintext. This is why SNI is visible to network observers: it leaks which domain you're connecting to even though the rest of the connection is encrypted. An extension called **Encrypted Client Hello (ECH)** is being standardized to address this, but browser and server support is still rolling out as of this writing — verify current deployment status before depending on it.

### Certificate validity and revocation

Every certificate has a `Not Before` and `Not After` timestamp. After the `Not After` date it is expired; any compliant client will reject it.

Certificates can also be revoked before they expire if the private key is compromised or the certificate was mis-issued. Two mechanisms exist:

- **CRL (Certificate Revocation List):** The CA publishes a list of revoked serial numbers. Clients download and check it. Slow and bandwidth-heavy for large CAs.
- **OCSP (Online Certificate Status Protocol):** Clients query the CA's OCSP responder for the status of a specific certificate. Faster, but adds latency and raises privacy concerns (the CA can see who's visiting what).
- **OCSP Stapling:** The server queries OCSP itself and attaches a signed, time-stamped response to the handshake. The client gets revocation status without making a separate request. This is the preferred approach today.

---

## The Workflow (Copy This)

Use `openssl s_client` to inspect any live TLS connection from the command line. This is available on macOS, Linux, and Windows (via WSL or Git Bash with OpenSSL).

**1. Connect and dump the certificate chain**

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null
```

The `-servername` flag sends the SNI header. Without it, some servers won't pick the right certificate.

You'll see a block starting with `CONNECTED` and then several sections. Focus on these:

**2. Read the certificate chain**

Look for the `Certificate chain` section:

```
Certificate chain
 0 s:CN = example.com
   i:CN = DigiCert TLS RSA SHA256 2020 CA1, O = DigiCert Inc, C = US
 1 s:CN = DigiCert TLS RSA SHA256 2020 CA1, O = DigiCert Inc, C = US
   i:CN = DigiCert Global Root CA, OU = www.digicert.com, O = DigiCert Inc, C = US
```

- **s:** = subject (who this certificate is for)
- **i:** = issuer (who signed it)
- Index 0 is the server's own certificate; each subsequent index is the next CA in the chain toward the root.

Ask yourself: Does the issuer of cert 0 match the subject of cert 1? Does the chain terminate in something my system would trust?

**3. Read the negotiated parameters**

Scroll to the end of the output for the SSL session summary:

```
Protocol  : TLSv1.3
Cipher    : TLS_AES_256_GCM_SHA384
```

Note the protocol version and cipher. If you see TLSv1 or TLSv1.1, that server is misconfigured — those versions are deprecated and disabled in modern clients.

**4. Inspect a certificate's fields in detail**

Grab just the leaf certificate and decode it:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -text
```

Key fields to find:

```
Subject: CN = example.com
Issuer:  CN = Some Intermediate CA
Validity
    Not Before: Jan  1 00:00:00 2025 GMT
    Not After : Jan  1 00:00:00 2026 GMT
Subject Alternative Name:
    DNS:example.com, DNS:www.example.com
```

The **Subject Alternative Name (SAN)** extension is what browsers actually check for hostname matching — the `CN` field is legacy and ignored by modern clients. If the hostname you're connecting to isn't listed in SAN, you'll get a name mismatch error regardless of what CN says.

**5. Check expiry at a glance**

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -dates
```

Output:

```
notBefore=Jan  1 00:00:00 2025 GMT
notAfter=Jan  1 00:00:00 2026 GMT
```

**6. Simulate what a browser sees (verify the chain)**

```bash
openssl s_client -connect example.com:443 -servername example.com \
  -verify_return_error </dev/null
```

If verification fails, the error message tells you exactly which link in the chain broke and why.

---

## Produce the Artifact

Run the workflow against a real site, then fill in this inspection report:

```
TLS Inspection Report
=====================
Target:         ___________________________   (e.g., github.com:443)
Date:           ___________________________

--- Negotiated Parameters ---
Protocol:       ___________________________   (e.g., TLSv1.3)
Cipher suite:   ___________________________   (e.g., TLS_AES_256_GCM_SHA384)

--- Certificate Chain ---
Depth 0 (Leaf)
  Subject CN:   ___________________________
  Issuer CN:    ___________________________
  Not Before:   ___________________________
  Not After:    ___________________________
  SANs:         ___________________________

Depth 1 (Intermediate)
  Subject CN:   ___________________________
  Issuer CN:    ___________________________

Depth 2+ (Root or higher intermediate)
  Subject CN:   ___________________________
  Self-signed?  [ ] yes  [ ] no

--- Chain Verification ---
openssl verify result:  ___________________________   (OK / error message)

--- Spot Checks ---
Is the protocol TLS 1.2 or 1.3?          [ ] yes  [ ] no
Is the cipher using AEAD (GCM or CHACHA)? [ ] yes  [ ] no
Are all SANs relevant to the domain?      [ ] yes  [ ] no
Days until expiry:                        ___________________________
```

Try at least two different sites — one well-maintained (github.com, cloudflare.com) and one you control or suspect might have issues.

---

## Pitfalls

### 1. Expired certificate

**Symptom:** Browser shows `NET::ERR_CERT_DATE_INVALID` or `SSL_ERROR_EXPIRED_CERT_ERROR`. The `openssl` verify output says `certificate has expired`.

**Root cause:** The `Not After` date is in the past.

**Fix:** Renew the certificate. If you're using Let's Encrypt, check that your auto-renewal cron job or systemd timer is running (`certbot renew --dry-run`). If you're buying from a commercial CA, initiate renewal well before expiry — many CAs let you renew 30-60 days early and the new validity period starts from the old expiry, so you don't lose time.

**Prevention:** Set a monitoring alert (many uptime services include TLS expiry checks) that fires 30 days before expiry. Don't rely on remembering.

---

### 2. Hostname mismatch

**Symptom:** Browser shows `NET::ERR_CERT_COMMON_NAME_INVALID`. The `openssl` verify output says `hostname does not match`.

**Root cause:** The domain name you connected to is not listed in the certificate's Subject Alternative Names. Common causes:

- You connected to `www.example.com` but the cert only covers `example.com` (or vice versa).
- You connected to an IP address directly, but the cert has no IP SAN entry.
- A wildcard cert (`*.example.com`) doesn't cover the apex domain (`example.com`) or a two-level subdomain (`api.v2.example.com`).
- The server served the wrong certificate — happens on misconfigured virtual hosts.

**Fix:** Either:
- Reissue the certificate with the correct SAN entries. Most CAs and tools let you add multiple SANs; cover both `example.com` and `www.example.com` in one cert.
- Fix the virtual host configuration to serve the correct cert for the requested hostname.

**Wildcard gotchas:** `*.example.com` matches `foo.example.com` and `bar.example.com` but not `foo.bar.example.com` and not `example.com` itself. If you need the apex, list it explicitly as an additional SAN.

---

### 3. Incomplete or missing intermediate certificate

**Symptom:** Browser shows `NET::ERR_CERT_AUTHORITY_INVALID`. Mobile devices are often more sensitive to this than desktop browsers. The `openssl s_client` verify output says something like `unable to get local issuer certificate` or `certificate verify failed`.

**Root cause:** The server is sending only the leaf certificate, not the intermediates needed to build the chain up to a trusted root. Browsers maintain their own intermediate CA stores and can sometimes fill in the gap automatically (called AIA chasing, after the Authority Information Access extension), but this behavior is inconsistent across clients and unreliable on mobile.

**Fix:** Configure your server to send the **full chain**: the leaf certificate plus every intermediate, in order from leaf to root (but typically not the root itself, since clients have roots pre-installed). In nginx this is the `ssl_certificate` directive pointing to a file that contains leaf + intermediates concatenated. In Apache it is the `SSLCertificateChainFile` directive (older versions) or concatenated into `SSLCertificateFile`. Let's Encrypt's `fullchain.pem` file does this correctly by default.

**How to verify the chain is complete:**

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | grep -E "^( [0-9] s:|   i:)"
```

You should see at least two depths. If you see only depth 0, the server is not sending intermediates.

---

### 4. Protocol version mismatch

**Symptom:** `openssl s_client` returns `alert protocol version` or `no protocols available`. Modern browsers may show a generic connection error.

**Root cause:** The server only supports old protocol versions (TLS 1.0 or 1.1) that the client has disabled, or the server is configured to require a version the client doesn't support.

**Fix:** Update the server's TLS configuration to support TLS 1.2 and TLS 1.3. Disable TLS 1.0 and 1.1 — they have known vulnerabilities (BEAST, POODLE) and all major browsers have dropped support. A minimal safe nginx config:

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers 'TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256:ECDHE-RSA-AES256-GCM-SHA384';
ssl_prefer_server_ciphers off;
```

`ssl_prefer_server_ciphers off` lets TLS 1.3 clients pick the cipher they prefer; TLS 1.3 cipher negotiation is much simpler and all standardized options are strong.

---

### 5. Self-signed certificate in production

**Symptom:** Browser shows `NET::ERR_CERT_AUTHORITY_INVALID`. The `openssl` output shows the issuer and subject are the same entity.

**Root cause:** The certificate was signed by itself rather than by a CA in any browser's trust store. Self-signed certs are fine for internal tooling where you control the client and can install the cert as a trusted root, but they are never appropriate for public-facing HTTPS.

**Fix:** Get a certificate from a trusted CA. Let's Encrypt provides free, automatically renewable certificates for publicly accessible domains. If your service is internal and not publicly reachable, you can run an internal CA and distribute its root to client machines via your MDM or group policy.

---

### 6. Pinning mismatch (less common, but confusing)

**Symptom:** A specific app (often mobile) refuses a connection even though the browser accepts it fine.

**Root cause:** The app has **certificate pinning** — it hardcoded which certificate or public key it will accept and refuses anything else, even a legitimately issued replacement. This is often found in banking apps and high-security services. After a cert rotation, old pinned versions break.

**Fix:** If you control the app, update the pin alongside the certificate. If you control the server and someone else's app is pinning to you, communicate cert rotations in advance with lead time equal to the app's update cycle.

---

## Terms Used

**TLS (Transport Layer Security)**
The protocol that provides confidentiality, integrity, and authentication on top of TCP. The successor to SSL (Secure Sockets Layer), though the terms are often used interchangeably in casual speech. Never use SSL to mean TLS in professional writing — it's imprecise and SSL is cryptographically broken.

**Cipher suite**
A named combination of algorithms: one for key exchange, one for symmetric encryption, and one for message authentication. In TLS 1.3 the format simplified significantly; a suite like `TLS_AES_256_GCM_SHA384` describes only the symmetric and hash algorithms, because key exchange is always (EC)DHE.

**Certificate**
A signed data structure binding a public key to an identity (typically a domain name), with a validity period and a digital signature from a CA.

**Certificate Authority (CA)**
An organization whose job is to verify identities and sign certificates. Root CAs are trusted directly by operating systems and browsers. Intermediate CAs are signed by root CAs and do the day-to-day signing work.

**Chain of trust**
The path from a server's certificate, through one or more intermediate CAs, up to a trusted root CA. A client verifies a certificate by walking this chain.

**Root certificate / Trust anchor**
A self-signed certificate whose trust is established by being pre-installed in a client's trust store (operating system or browser). Everything else in PKI derives trust from these roots.

**SNI (Server Name Indication)**
A TLS extension that lets the client include the target hostname in the ClientHello, enabling one IP address to host multiple TLS sites. Transmitted in plaintext, so visible to network observers.

**Diffie-Hellman (DH) key exchange**
A mathematical protocol by which two parties each contribute one half of a computation and derive the same shared secret, without ever transmitting the secret or either party's private input. In TLS 1.3, ephemeral elliptic-curve DH (ECDHE) is standard.

**Forward secrecy (Perfect Forward Secrecy, PFS)**
The property that compromise of a server's long-term private key does not allow decryption of past sessions. Achieved when the session key is derived from ephemeral DH parameters (discarded after the session) rather than from the static private key directly.

**AEAD (Authenticated Encryption with Associated Data)**
A class of symmetric cipher modes (AES-GCM, ChaCha20-Poly1305) that provide both encryption and integrity in one operation. All TLS 1.3 cipher suites use AEAD, eliminating the class of attack (BEAST, POODLE, LUCKY13) that exploited older MAC-then-encrypt designs.

**SAN (Subject Alternative Name)**
An X.509 certificate extension listing the hostnames (and optionally IP addresses) the certificate is valid for. The authoritative field for hostname verification; the CN (Common Name) in the Subject is ignored for this purpose by modern clients.

**OCSP (Online Certificate Status Protocol)**
A protocol for querying whether a specific certificate has been revoked, without downloading a full CRL.

**OCSP Stapling**
An optimization where the server pre-fetches a signed OCSP response from the CA and includes it in the TLS handshake, eliminating the client's need to contact the CA.

**ClientHello / ServerHello**
The opening messages of the TLS handshake. ClientHello advertises client capabilities; ServerHello selects from them. In TLS 1.3 the server bundles its entire first-flight response into ServerHello + a set of handshake messages sent together.

**Certificate pinning**
A practice where a client hardcodes the expected certificate or public key for a server, refusing connections that present a different credential even if it is otherwise validly signed by a trusted CA.

---

## Going Deeper

**Immediate next steps**

- Read RFC 8446 (TLS 1.3). The introduction and Section 2 (overview) are approachable and give you the authoritative picture in about ten pages.
- Study how Let's Encrypt works end-to-end: the ACME protocol, the `http-01` and `dns-01` challenge types, and how auto-renewal is structured. This is the practical certificate lifecycle every backend engineer should internalize.
- Run `openssl s_client` against a few sites you care about: your own services, a CDN edge, a cloud provider's API endpoint. Note the differences in chain depth and cipher suite choices.
- Explore `curl -vI https://example.com` — curl's verbose TLS output is slightly friendlier than `openssl s_client` for quick checks.

**Concepts worth pursuing**

- **mTLS (mutual TLS):** The client also presents a certificate to the server, enabling machine-to-machine authentication without API keys. Common in service meshes (Istio, Linkerd) and internal zero-trust architectures.
- **Certificate Transparency (CT):** All publicly trusted CAs are required to log certificates to public append-only ledgers. Browsers check that a cert appears in a CT log before trusting it. This catches misissued certificates quickly.
- **ECH (Encrypted Client Hello):** The emerging extension that encrypts the SNI and other early handshake fields, closing the privacy gap TLS 1.3 left open.
- **HSTS (HTTP Strict Transport Security):** A response header that tells browsers to always use HTTPS for a domain, even if the user types `http://`. HSTS preload lists bake this into browsers for the most critical domains.

**Bridge to Rung 6**

You now understand how a single TLS connection is secured. Rung 6 zooms out to the application protocol layered on top: how HTTP/1.1, HTTP/2, and HTTP/3 differ in how they multiplex requests over that connection — and why the choice of HTTP version can dwarf TLS overhead as a source of page-load latency.
