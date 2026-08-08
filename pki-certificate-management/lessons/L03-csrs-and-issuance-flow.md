# L03 — CSRs and the Issuance Flow: DV, OV, and EV

## Intuition

L01 showed you what a certificate is once it exists. L02 showed you why a client trusts one. This lesson is about the fifteen minutes (or fifteen days) before either of those things is true — the moment where nothing exists yet except an idea ("I want a certificate for `example.com`") and you have to convince a Certificate Authority to sign a public key and vouch for it.

The mental model that gets people in trouble is treating certificate issuance like getting a driver's license — a bureaucrat checks your identity thoroughly and hands you a credential that says "this is really you." That's roughly what happens at the top tier (EV). It is almost the opposite of what happens at the bottom tier (DV), which is the tier that secures the overwhelming majority of the web's traffic today. A DV certificate proves exactly one thing: whoever requested it controlled the domain, for a few minutes, at some point. It says nothing about who they are, whether their business is real, or whether the site is safe to enter your credit card into. That gap — between "the padlock is green" and "this is a legitimate business" — is one of the most commonly misunderstood facts in web security, and it's the reason phishing kits overwhelmingly run on valid, trusted, DV-issued TLS certificates.

The other half of this lesson is mechanical and, once you've done it once, boring in a good way: generating a keypair and a Certificate Signing Request (CSR) locally, and understanding precisely why the private key half of that pair never has to leave your machine for any of this to work. That property — the CA can vouch for a public key it never had to see the matching private key for — is the load-bearing trick that makes the whole system tractable. Get comfortable with the openssl commands here; every automated pipeline you'll see in L07 (ACME) is doing exactly this under the hood, just without a human typing it.

## What's actually happening

**The keypair comes first, and it comes from you, not the CA.** Before any request goes anywhere, you generate an asymmetric keypair locally — traditionally RSA, increasingly ECDSA for its smaller key sizes and faster handshakes. Nobody else ever needs to generate this. Not the CA, not a load balancer, not a colleague. The private key is the one artifact in this entire lesson that must never be transmitted, emailed, pasted into a ticket, or checked into git.

**The CSR is a signed statement, not a plain request.** A Certificate Signing Request (CSR) is a PKCS#10-formatted structure containing your public key and a set of identity claims — a Distinguished Name (Common Name, Organization, Country, etc.) and, critically in the modern web, a list of Subject Alternative Names (SANs: the hostnames the cert should be valid for). The whole CSR is then signed with your *private* key before it's sent anywhere. That signature is called **proof of possession** — it's how the CA confirms that whoever is asking for a certificate on this public key actually holds the matching private key, and isn't just submitting a public key they found or generated for someone else's benefit. Anyone can verify that signature using the public key embedded right there in the CSR, without contacting you — `openssl req -verify` does exactly this locally, no network call.

**Why the private key never transits.** This is worth stating explicitly because it's the property that makes the whole issuance model sound. The CA's job is to bind a *public* key to an identity — it never needs the private key to do that, and if it ever asked for it, that would be a five-alarm red flag (a legitimate CA has no reason to ever see it). The CSR only contains the public key. This means: a compromised CA, a MITM'd submission channel, or a leaked support ticket containing a CSR exposes *zero* private key material — worst case, someone could request a fraudulent certificate for the same public key, but they still couldn't decrypt your traffic or forge a valid TLS handshake without your private key, because they don't have it and never will. Contrast this with the discipline in `secrets-management` around API keys and passwords, which *do* have to be transmitted and stored somewhere — CSR-based issuance is deliberately architected to avoid that whole class of exposure.

**DV, OV, and EV are not "levels of security" — they're levels of identity vetting.** All three tiers produce a cryptographically identical *class* of certificate as far as TLS is concerned; a DV cert and an EV cert encrypt a connection exactly as well as each other. What differs is how much the CA checked before issuing:

- **Domain Validation (DV)** checks exactly one thing: does the requester control the domain (or a specific subdomain/hostname) in the CSR's SAN list, right now. Nothing about the organization behind it is verified. This is fully automatable, which is why it's the default for ACME/Let's Encrypt (L07) and the tier securing the vast majority of HTTPS sites.
- **Organization Validation (OV)** does everything DV does, plus verifies the legal existence of the requesting organization — business registry lookup, an independently-sourced phone number (not one the applicant supplies), and confirmation that the person requesting the cert is authorized to do so on the org's behalf. This cannot be fully automated and typically takes 1-3 business days.
- **Extended Validation (EV)** does everything OV does, at a stricter, audited standard defined by the CA/Browser Forum's EV Guidelines — deeper legal-existence checks, verification of physical operational presence, exclusive right to the domain, and a documented chain of authorization back to a named, verified individual. It's the slowest and most expensive tier (days, sometimes weeks) and is subject to third-party CA audits specific to EV issuance. Note: as of recent years, major browsers (Chrome since 2019, others following) no longer give EV certificates any distinct visual UI treatment (the old "green bar with company name" is gone) — the vetting is still real and still audited, but it no longer buys you a different browser chrome, which has significantly reduced EV's commercial appeal.

**What none of the three tiers ever check** is the actual security posture, content, or intent of what you're deploying. No tier performs a vulnerability scan of your server, checks whether your site hosts a phishing kit, verifies your TLS configuration is sound, or re-checks anything about you between issuance and renewal. A CA is a notary for "who controls this key and, optionally, who this organization legally is" — it is explicitly not a security auditor, a content moderator, or a trustworthiness score. This is exactly why the memo you produce in this lesson has a "does not verify" column, and why it matters as much as the "does verify" column.

## The workflow

The issuance flow, from a standing start, looks like this regardless of which CA you use:

1. **Generate a keypair locally.** Never let a CA or a web form generate this for you — if a "CA" ever offers to generate your private key and hand it to you, that key has already been transmitted once (to you), which defeats the entire point.
2. **Build the CSR** with the correct Common Name and, just as importantly, the complete SAN list — every hostname the certificate needs to cover, including the bare domain and any `www.` variant you serve.
3. **Sign the CSR with the private key** (this happens automatically as part of `openssl req -new`) — this is the proof-of-possession step.
4. **Submit the CSR to the CA**, either by pasting the PEM text into a portal, uploading it, or (for ACME) sending it as part of the protocol's `finalize` step (L07 covers this path in detail).
5. **The CA determines the validation path** based on what product/tier was purchased or requested. For DV, this triggers one of the domain-control challenges below, fully automated. For OV/EV, this triggers a manual vetting workflow — a human at the CA cross-references business registries, may place a phone call, and reviews submitted documentation.
6. **Domain-control challenge is satisfied** (DV path) or **organizational vetting completes** (OV/EV path).
7. **The CA signs the public key plus the validated subject information**, producing the leaf certificate, and returns it along with the intermediate chain needed to build a path to a trusted root (L02).
8. **Install the certificate and the private key together** on the server. Notice the private key was never part of steps 4-7 at all — it did its one job (signing the CSR in step 3) and then sat still on disk the entire time the CA was doing its work.

```mermaid
sequenceDiagram
    participant Req as Requester
    participant CA
    participant Host as Domain host

    Req->>Req: Generate keypair locally
    Req->>Req: Build and sign CSR
    Req->>CA: Submit CSR
    CA-->>Req: Domain-control challenge
    Req->>Host: Publish challenge response
    Req->>CA: Notify challenge ready
    CA->>Host: Fetch challenge response independently
    Host-->>CA: Challenge value
    CA-->>Req: Leaf cert plus intermediate chain
```
*The private key never appears in this exchange — it signed the CSR once, locally, and the CA verifies domain control from its own vantage point rather than trusting the requester's word.*

**The three DV challenge mechanics**, so you can recognize them when a CA (or ACME client) asks for one:

| Challenge type | What you do | What it proves | Limitation |
|---|---|---|---|
| **HTTP file** | CA gives you a token; you place a file containing it at a well-known path (e.g. `/.well-known/pki-validation/<file>.txt`, or for ACME `/.well-known/acme-challenge/<token>`); CA fetches it over port 80/443 | You control the web server answering for that hostname | Doesn't work for wildcard certs; fails if the domain has no reachable HTTP server (e.g. an internal-only host) |
| **DNS TXT record** | CA gives you a token; you publish it as a `TXT` record at `_acme-challenge.example.com` (or CA-specific name); CA queries DNS | You control the DNS zone for the domain | Only method that supports wildcard certs (`*.example.com`); requires DNS API access, which means credentials to protect (see `secrets-management`) |
| **Email** | CA sends a confirmation link/code to a small, fixed set of addresses at the domain — `admin@`, `administrator@`, `hostmaster@`, `postmaster@`, `webmaster@` (per CA/Browser Forum Baseline Requirements), or to the WHOIS-listed registrant/admin/tech contact | You control one of a handful of standardized mailboxes tied to the domain | Weakest of the three in practice — depends on stale WHOIS data or generic mailboxes nobody actively monitors; increasingly deprecated by major CAs |

OV and EV run the same DV domain-control check underneath — an organization can't get a cert for a domain it doesn't control just because it's a real company — but layer the identity vetting on top, and that layer is what takes days instead of minutes.

## Produce the artifact

Pick a domain you actually control (a personal domain, or a subdomain you can add a DNS/HTTP record to). We're generating a real CSR — you don't have to submit it to a live CA to complete this exercise, but the CSR itself needs to be genuinely valid and inspectable.

**Step 1 — generate the private key.** ECDSA (P-256) is the modern default: smaller, faster, equally strong at this curve size as a 3072-bit RSA key.

```bash
openssl ecparam -genkey -name prime256v1 -noout -out example.com.key
chmod 600 example.com.key
```

(If you need RSA for compatibility with older systems: `openssl genrsa -out example.com.key 2048`.)

**Step 2 — build the CSR with a proper SAN list.** Modern CAs will reject or silently downgrade a CSR that only has a Common Name and no `subjectAltName` extension — browsers have ignored bare CN matching since 2017, so the SAN list is not optional.

```bash
openssl req -new -key example.com.key -out example.com.csr \
  -subj "/C=US/ST=California/L=San Francisco/O=Acme Corp/CN=example.com" \
  -addext "subjectAltName=DNS:example.com,DNS:www.example.com"
```

For an OV/EV-bound request, the `-subj` fields matter — `O` (legal organization name) and `C`/`ST`/`L` need to match what the CA will look up in a business registry, or the vetting step will bounce back asking you to correct it.

**Step 3 — verify the CSR is well-formed and self-consistent** before you send it anywhere.

```bash
openssl req -verify -in example.com.csr -noout
# -> verify OK   (confirms the signature matches the embedded public key — proof of possession, checked locally)

openssl req -text -noout -in example.com.csr
```

The decoded output should show, among other fields:

```
Certificate Request:
    Data:
        Version: 1 (0x0)
        Subject: C=US, ST=California, L=San Francisco, O=Acme Corp, CN=example.com
        Subject Public Key Info:
            Public Key Algorithm: id-ecPublicKey
                Public-Key: (256 bit)
                ...
        Attributes:
        Requested Extensions:
            X509v3 Subject Alternative Name:
                DNS:example.com, DNS:www.example.com
    Signature Algorithm: ecdsa-with-SHA256
```

Confirm two things by eye before moving on: the SAN list contains *every* hostname you need (not just the CN), and the key algorithm/size is what you intended. A CSR generated with the wrong SAN list is the single most common reason people have to regenerate and resubmit.

**Step 4 — write the one-page memo.** This is the actual deliverable. Structure it as a short internal memo — the kind you'd hand a teammate who's about to request a production cert and needs to understand what they're actually getting. Use this as your outline:

```
MEMO: What a DV certificate for example.com actually verifies
Author: <you>   Date: <today>

CSR SUBMITTED: CN=example.com, SAN=[example.com, www.example.com]
CHALLENGE METHOD: DNS-01 (TXT record at _acme-challenge.example.com)

WHAT THE CA CHECKED:
- That the TXT record _acme-challenge.example.com contained the exact
  token the CA issued, retrievable from a public DNS resolver, within
  the challenge's validity window.
- That the CSR's signature is valid against its embedded public key
  (proof of possession — confirms the requester holds the private key).
- That example.com and www.example.com are not on the CA's or a
  public blocklist of previously-revoked/abusive domains.
- That no CAA (Certification Authority Authorization) DNS record on
  the domain restricts issuance to a different CA.

WHAT THE CA DID NOT CHECK (and DV never checks):
- Who owns or operates example.com as a legal entity.
- Whether the content served at example.com is legitimate, malicious,
  or a phishing clone of another brand.
- The security configuration of the server (TLS version support,
  cipher suites, HTTP security headers, patch level).
- Whether the same operator will still control the domain a year from
  now, or even a day after issuance — validation is a point-in-time
  check, not a standing guarantee.
- Anything about the requester's identity, employment, or authority
  beyond "controlled the domain for the duration of the challenge."

TAKEAWAY: this certificate proves domain control at issuance time and
nothing else. Treat "HTTPS" as a transport-security signal, not an
identity or trust signal, for any DV-issued site.
```

Adapt the specifics to whichever challenge method you actually used, and keep it to one page — the point of the exercise is forcing yourself to write down the boundary between "verified" and "not verified" precisely enough that you'd trust it in an incident review.

## Pitfalls

**Reusing one private key across multiple certificates or renewals.** Generating a fresh keypair per certificate limits blast radius — if one key is ever compromised, only the certificates issued against it are affected. Reuse is convenient and extremely common, but it means a single leaked key can implicate every certificate ever issued against it, past and present.

**Relying on Common Name instead of SAN.** Chrome stopped trusting bare-CN matching in 2017; every modern client validates against the SAN list. A CSR built without `subjectAltName` — or with an incomplete SAN list missing a hostname you actually serve — will issue a certificate that silently fails hostname validation (L04) for the hostnames you forgot, often not caught until that specific subdomain is hit in production.

**Treating DV as an identity guarantee.** This is the pitfall the artifact memo exists to inoculate against. DV certificates are trivially available to anyone who can win a DNS or HTTP challenge for thirty seconds, which includes attackers who've registered a plausible-looking typosquat domain. A valid, trusted, green-padlock DV certificate on `paypa1-secure.com` proves the attacker controls that domain — nothing more. Security teams that equate "has HTTPS" with "is safe" get this exactly backwards.

**Forgetting a CAA record blocks issuance entirely — for every CA, including the right one.** A `CAA` DNS record restricts which CAs are authorized to issue for a domain. If someone (security-conscious, usually) sets `example.com CAA 0 issue "letsencrypt.org"` and you then try to get a cert from a different CA, that CA is required by the CA/Browser Forum Baseline Requirements to refuse issuance — no override, no appeal at the technical layer. This is a real, recurring cause of "why is my renewal failing" tickets, especially after a team switches CAs and forgets the old CAA record is still there.

**Weak or wrong key parameters.** A CSR generated against a 1024-bit RSA key, or without specifying curve/bit-length at all and getting a client default you didn't check, can get silently accepted by some CAs and rejected by stricter ones — worse, it can get *issued* and quietly ship a certificate weaker than your organization's actual policy. Pin the algorithm and size explicitly in whatever script or pipeline generates CSRs; don't rely on tool defaults.

**Losing the private key after CSR generation.** The private key is generated once, locally, and there is no "recover it from the CA" option — the CA never had it. If it's lost (laptop wiped, key never backed up before the CSR was submitted), the only path forward is generating a new keypair, a new CSR, and going through issuance again. This is a feature of the security model, not a bug, but it surprises people who expect a "forgot my key" recovery flow the way they'd expect a password reset.

**Overloading one certificate with too many SANs (a "UCC" — unified communications certificate).** Cramming twenty unrelated hostnames onto one certificate to save on issuance overhead means every one of those hostnames shares a fate: one compromised key revokes coverage for all twenty at once, and adding or removing a single hostname requires reissuing the entire certificate. Scope SAN lists to genuinely related hostnames (a domain and its `www.` alias, not unrelated services bundled for convenience).

**Assuming OV/EV vetting says anything about the site's technical security.** OV and EV confirm legal and operational identity of the *organization*, verified by people who are not evaluating the applicant's server configuration, code, or infrastructure at all. A fully EV-vetted company can still ship a site with a broken TLS config, an XSS vulnerability, or a leaked API key — the vetting and the technical security posture are entirely separate axes, and conflating them is exactly the mistake EV's marketing invited for years.

## Terms used

- **Keypair** — the public/private key pair generated locally before any CSR exists; the private key never leaves the machine that generated it.
- **CSR (Certificate Signing Request)** — a PKCS#10-formatted, self-signed message containing a public key and identity claims (DN, SANs), submitted to a CA to request a certificate.
- **Proof of possession** — the property, established by the CSR's own signature, that the requester holds the private key matching the public key being submitted — verifiable locally without contacting anyone.
- **Distinguished Name (DN)** — the identity fields in a CSR/certificate subject: Common Name (CN), Organization (O), Organizational Unit (OU), Country (C), State (ST), Locality (L).
- **Subject Alternative Name (SAN)** — the X.509 extension listing every hostname (and/or IP) a certificate is valid for; the field TLS clients actually match against, not CN.
- **Domain Validation (DV)** — issuance tier that verifies only domain control, fully automatable via HTTP, DNS, or email challenge.
- **Organization Validation (OV)** — issuance tier that adds verification of the requesting organization's legal existence and an independently-sourced point of contact.
- **Extended Validation (EV)** — the strictest, audited issuance tier, verifying legal, physical, and operational existence plus documented requester authority; no longer given distinct browser UI treatment.
- **CAA (Certification Authority Authorization) record** — a DNS record restricting which CAs are permitted to issue certificates for a domain; CAs are required to honor it and refuse issuance if they're not listed.
- **HTTP-01 / DNS-01 / email challenge** — the three domain-control challenge mechanics used to satisfy DV (and the domain-control portion of OV/EV); DNS-01 is the only one supporting wildcard certificates.

## Going deeper

- Sibling lessons: [L01 — What a Certificate Actually Is](./L01-x509-anatomy-and-keypairs.md) for the fields (DN, SAN, validity window) this lesson's CSR ends up populating; [L02 — Chains of Trust](./L02-chains-of-trust.md) for what happens after issuance — how the returned leaf and intermediate chain get trusted by a client; [L04 — The TLS Handshake](./L04-tls-handshake-validation.md) for exactly how a client validates the SAN list this lesson teaches you to build correctly; [L07 — ACME and Automation](./L07-acme-and-automation.md) for the same DV challenge mechanics (HTTP-01/DNS-01/TLS-ALPN-01) run entirely unattended by machines instead of by hand.
- Existing corpus: `secrets-management` for the discipline around protecting the private key this lesson insists must never transit the network; `supply-chain-security` for the broader trust question of relying on third-party CAs as a dependency; `networking` for DNS record types (TXT, CAA) referenced in the challenge mechanics; `threat-modeling` for reasoning systematically about what a DV certificate does and doesn't protect against, the exact question this lesson's memo answers for one domain.
- External: the CA/Browser Forum's Baseline Requirements document (defines exactly what DV/OV/EV issuance must verify, and is the source of the fixed email-challenge address list); RFC 2986 (PKCS#10, the CSR format itself); the CA/Browser Forum's EV Guidelines for the stricter audited requirements specific to EV issuance.
