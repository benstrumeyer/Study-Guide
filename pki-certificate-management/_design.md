# Design: PKI & Certificate Lifecycle Management

- **Slug:** `pki-certificate-management`
- **Cluster:** security
- **Scope:** X.509 certificates, chains of trust, certificate authorities, CSRs, issuance/renewal/revocation (CRL/OCSP), rotation, mTLS, ACME/Let's Encrypt, private CA operation, and certificate expiry as an outage class.

## Concepts Ladder

1. X.509 certificate anatomy and the public/private keypair it binds
2. Chains of trust: root CA, intermediate CA, leaf certificate, and OS/browser trust stores
3. CSR generation and the DV/OV/EV issuance flow
4. TLS handshake certificate validation: hostname/SAN matching, validity window, chain building
5. Certificate lifetimes, renewal timing, and expiry as a recurring outage class
6. Revocation mechanics: CRL, OCSP, OCSP stapling, and the shift toward short-lived certs
7. ACME protocol and automated issuance (Let's Encrypt, challenge types)
8. mTLS and certificate-based service identity for zero-trust networking
9. Private CA architecture: root/intermediate separation, HSMs, CP/CPS governance
10. Architect-level judgment: build-vs-buy, incident response, and key-compromise handling

## Lessons

| # | Filename | Title | One-liner |
|---|---|---|---|
| L01 | `lessons/L01-x509-anatomy-and-keypairs.md` | What a Certificate Actually Is: X.509 Anatomy and Keypairs | A certificate is a signed statement binding a public key to an identity — decode one field by field to see what it actually asserts. |
| L02 | `lessons/L02-chains-of-trust.md` | Chains of Trust: Root CAs, Intermediates, and Trust Stores | No certificate is trusted alone — it's trusted because a chain of signatures walks back to a root your OS or browser already trusts. |
| L03 | `lessons/L03-csrs-and-issuance-flow.md` | CSRs and the Issuance Flow: DV, OV, and EV | Getting a certificate starts with proving you control something — a domain, an organization, or both — before a CA will sign your public key. |
| L04 | `lessons/L04-tls-handshake-validation.md` | The TLS Handshake: Where Certificate Validation Actually Happens | A green padlock means a client ran a specific validation checklist during the handshake — walk through every step it performs. |
| L05 | `lessons/L05-expiry-and-rotation.md` | Expiry and Rotation: Why Certificates Are a Top Outage Class | Every certificate has a deadline, and "it worked yesterday" is not a monitoring strategy — build the renewal and alerting discipline before an expiry takes down production. |
| L06 | `lessons/L06-revocation-crl-ocsp-stapling.md` | Revocation: CRL, OCSP, OCSP Stapling, and Short-Lived Certs | Revocation is the part of PKI that looks solved on paper and is quietly broken in practice — know why, and know the modern workaround. |
| L07 | `lessons/L07-acme-and-automation.md` | ACME and Automation: Let's Encrypt and Auto-Renewal Pipelines | Manual certificate issuance doesn't survive contact with a fleet of services — ACME turns issuance and renewal into a protocol a machine can run unattended. |
| L08 | `lessons/L08-mtls-service-identity.md` | mTLS: Mutual TLS and Certificate-Based Service Identity | Flip TLS around and the server can authenticate the client too — mTLS turns a certificate into a service's identity card for zero-trust networking. |
| L09 | `lessons/L09-private-ca-hsms.md` | Running a Private CA: Root/Intermediate Separation and HSMs | Internal PKI is real infrastructure with a real security perimeter — design the root offline, the intermediates online, and the policy that governs who gets a certificate. |
| L10 | `lessons/L10-build-vs-buy-incident-response.md` | PKI Architecture Judgment: Build vs Buy, Incident Response, Key Compromise | At the top of the ladder, PKI is a standing risk-management decision — know when to buy trust, when to build it, and exactly what you do the day a key leaks. |

## Rubric Dimensions

1. X.509 and chain-of-trust literacy (root/intermediate/leaf, trust stores)
2. CSR generation and DV/OV/EV issuance judgment
3. TLS handshake certificate validation (SAN matching, validity window, chain building)
4. Expiry management and renewal-timing discipline
5. Revocation strategy fluency (CRL vs OCSP vs stapling vs short-lived certs)
6. ACME automation design (challenge types, unattended renewal, failure handling)
7. mTLS and certificate-based service identity
8. Private CA architecture (root/intermediate separation, HSMs, CP/CPS)
9. Cert-related incident response and containment under pressure
10. Key-compromise response: mass revocation and rotation at scale
11. Build-vs-buy PKI judgment against compliance, scale, and control criteria
12. Forward-looking awareness of ecosystem shifts (shrinking lifetimes, CT, post-quantum)

## Crosslinks to Existing Guides

- [web-auth](../web-auth/_index.md)
- [secrets-management](../secrets-management/_index.md)
- [security-headers](../security-headers/_index.md)
- [authorization](../authorization/_index.md)
- [owasp-top-10](../owasp-top-10/_index.md)
- [supply-chain-security](../supply-chain-security/_index.md)
- [networking](../networking/_index.md)
- [threat-modeling](../threat-modeling/_index.md)
- [incident-response](../incident-response/_index.md)
- [kubernetes](../kubernetes/_index.md)
