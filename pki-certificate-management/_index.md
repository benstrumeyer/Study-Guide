---
title: "PKI & Certificate Lifecycle Management"
type: index
tags: [security, pki, certificates, tls, x509]
---

# PKI & Certificate Lifecycle Management

X.509 certificates and the machinery that issues, validates, renews, and revokes them — chains of trust, CSRs and DV/OV/EV issuance, the TLS handshake's validation checklist, ACME automation, mTLS service identity, and running a private CA. Certificate expiry is one of the most common and most avoidable outage classes in production, and this guide builds the judgment to prevent it, not just the mechanics to renew a cert.

## Map

- [Rubric](./rubric.md) — rate PKI fluency across 12 dimensions, 1-10
- [Concepts](./concepts.md) — the ten-rung route from certificate anatomy to architect-level judgment
- [Dictionary](./dictionary.md) — every PKI term used across this guide, defined

## Lessons

1. [What a Certificate Actually Is: X.509 Anatomy and Keypairs](./lessons/L01-x509-anatomy-and-keypairs.md)
2. [Chains of Trust: Root CAs, Intermediates, and Trust Stores](./lessons/L02-chains-of-trust.md)
3. [CSRs and the Issuance Flow: DV, OV, and EV](./lessons/L03-csrs-and-issuance-flow.md)
4. [The TLS Handshake: Where Certificate Validation Actually Happens](./lessons/L04-tls-handshake-validation.md)
5. [Expiry and Rotation: Why Certificates Are a Top Outage Class](./lessons/L05-expiry-and-rotation.md)
6. [Revocation: CRL, OCSP, OCSP Stapling, and Short-Lived Certs](./lessons/L06-revocation-crl-ocsp-stapling.md)
7. [ACME and Automation: Let's Encrypt and Auto-Renewal Pipelines](./lessons/L07-acme-and-automation.md)
8. [mTLS: Mutual TLS and Certificate-Based Service Identity](./lessons/L08-mtls-service-identity.md)
9. [Running a Private CA: Root/Intermediate Separation and HSMs](./lessons/L09-private-ca-hsms.md)
10. [PKI Architecture Judgment: Build vs Buy, Incident Response, Key Compromise](./lessons/L10-build-vs-buy-incident-response.md)
