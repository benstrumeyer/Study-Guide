# Dictionary: PKI & Certificate Lifecycle Management

**X.509** — The ITU-T standard that defines the structure of public-key certificates, specifying fields like issuer, subject, validity period, and public key. Nearly every TLS certificate in use today is an X.509 certificate.

**Certificate Authority (CA)** — An entity trusted to verify identity and sign certificates that bind a public key to that identity. Its own certificate, or a chain back to one, must already be trusted by the relying party.

**Root CA** — The top of a certificate hierarchy, self-signed and shipped in OS/browser trust stores. Root private keys are typically kept offline (air-gapped) because compromising one undermines every certificate it ever issued.

**Intermediate CA** — A CA whose certificate is signed by a root (or another intermediate) and that handles day-to-day certificate signing. This separation lets the root stay offline while intermediates can be revoked and replaced if compromised.

**Leaf / end-entity certificate** — The certificate actually presented by a server or client, e.g. for a website or service, signed by an intermediate CA and not itself permitted to sign other certificates.

**Certificate Signing Request (CSR)** — A message a requester sends to a CA containing a public key and identifying information, asking the CA to sign and issue a certificate for it. The corresponding private key is generated locally and never sent.

**Subject Alternative Name (SAN)** — An X.509 extension listing the hostnames (and/or IPs) a certificate is valid for. TLS clients match the connection hostname against the SAN list, not the deprecated Common Name (CN) field.

**Chain of trust** — The sequence of signatures — leaf signed by intermediate, intermediate signed by root — that a client verifies to establish that a certificate is trustworthy.

**Trust store** — The curated list of root CA certificates that an OS, browser, or language runtime ships and trusts by default, forming the anchor points for every chain-of-trust validation.

**Self-signed certificate** — A certificate signed by its own private key rather than by a CA. Useful for testing or internal trust bootstrapping, but it confers no third-party-verified trust on its own.

**Domain Validation (DV)** — The lowest tier of certificate issuance, verifying only that the requester controls the domain (via HTTP file, DNS TXT, or email challenge); no organizational identity is checked.

**Organization Validation (OV)** — A certificate tier that adds verification of the requesting organization's legal existence and details, beyond domain control alone.

**Extended Validation (EV)** — The highest historical vetting tier, involving thorough legal and operational verification of the organization; modern browsers no longer give EV certificates distinct visual treatment.

**Certificate Revocation List (CRL)** — A CA-published, periodically updated list of revoked certificate serial numbers that clients can download and check against. Scales poorly and can go stale between publications.

**OCSP (Online Certificate Status Protocol)** — A protocol letting a client query a CA (or its responder) in real time for a single certificate's revocation status, avoiding the need to download a full CRL.

**OCSP stapling** — A mechanism where the server periodically fetches its own signed OCSP response and "staples" it to the TLS handshake, so clients get revocation status without a separate round trip, improving both privacy and reliability.

**ACME (Automatic Certificate Management Environment)** — A protocol (RFC 8555) for automated certificate issuance and renewal, covering account registration, domain-control challenges, and finalization, without human interaction.

**Let's Encrypt** — A free, automated, public Certificate Authority operated by ISRG that uses the ACME protocol and issues short-validity certificates; credited with driving industry-wide TLS adoption.

**HTTP-01 / DNS-01 / TLS-ALPN-01 challenge** — The three standard ACME domain-control challenge types: proving control via an HTTP file, a DNS TXT record, or a TLS extension on port 443, respectively. Each suits different deployment constraints — DNS-01 is the only one that supports wildcard certificates.

**mTLS (mutual TLS)** — An extension of TLS where both the client and the server present and verify a certificate, giving each side cryptographic identity rather than just the server.

**SPIFFE / SPIRE** — An open standard (SPIFFE) and reference implementation (SPIRE) for issuing short-lived, verifiable workload identities, typically as X.509 SVIDs, used to automate certificate-based service identity at scale.

**HSM (Hardware Security Module)** — A dedicated hardware device that generates and stores private keys such that they can never be extracted, used to protect root and intermediate CA keys.

**Certificate Policy (CP) / Certification Practice Statement (CPS)** — Governance documents where the CP defines what a CA promises about how it issues certificates, and the CPS defines the concrete operational practices it follows to deliver on that promise.

**Certificate Transparency (CT)** — A public, append-only log system requiring CAs to publish every certificate they issue, allowing anyone to detect mis-issued or unexpected certificates for a domain.

**Key compromise** — The event where a private key (of a leaf cert, intermediate, or root) is exposed or stolen, requiring revocation and reissuance to limit the resulting blast radius.

**Certificate pinning** — A hardening technique where a client hardcodes (pins) the expected certificate or public key for a service, rejecting connections that present anything else, even if otherwise chain-valid.

**Short-lived certificate** — A certificate issued with a deliberately brief validity window (hours to a few days), reducing reliance on revocation entirely since an unrevoked-but-compromised cert expires quickly on its own.

**cert-manager** — A Kubernetes-native controller that automates certificate issuance and renewal from ACME CAs (like Let's Encrypt) or private CAs (like Vault PKI), continuously reconciling certificate resources.
