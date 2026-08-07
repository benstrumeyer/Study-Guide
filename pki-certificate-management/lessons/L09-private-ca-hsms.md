# L09 — Running a Private CA: Root/Intermediate Separation and HSMs

## Intuition

Every earlier lesson in this guide treated the CA as a black box you trust because your OS or browser shipped with its root pre-installed. This lesson is what's inside that box, because at some point you'll be the one running it. Almost every mid-size-and-up engineering org ends up standing up an internal CA — for service-to-service mTLS (L08), for internal-only hostnames that would leak your infrastructure topology if you put them in a public Certificate Transparency log, for issuing thousands of short-lived certs a day at a volume and cost a public CA was never built for.

The moment you do that, you've become the thing every earlier lesson told you to trust blindly. That's a real security perimeter now, not a config file. The root private key of your internal CA is, cryptographically, equivalent to "the ability to impersonate any service inside your trust domain, forever, undetectably, to any client that trusts your root." If it leaks, you don't get to rotate a password — you have to revoke and rebuild the trust of every machine that ever installed your root certificate.

The entire discipline of running a private CA well comes down to one design move, repeated at every layer: **never let the thing with maximum blast radius touch anything that's online, automated, or frequently used.** The root signs almost nothing and is almost never connected to a network. The intermediate does the daily work and can be burned down and reissued without anyone losing trust in the root. Automation talks only to the intermediate, and only through an API that performs signing operations on request — never by holding the private key itself. Everything in this lesson — HSMs, ceremonies, CP/CPS, Vault PKI, cert-manager — is machinery in service of that one sentence.

## What's actually happening

### Why run a private CA at all instead of using a public one

Public CAs (Let's Encrypt and friends, covered in L07) are excellent at one thing: proving domain control to strangers on the public internet. Internally, that's the wrong tool for several concrete reasons:

- **Certificate Transparency leaks topology.** Every publicly-trusted cert gets logged to public CT logs (mandatory since ~2018 for major browsers to accept it). A cert for `payments-db-primary.internal.acmecorp.com` in a public CT log tells an attacker your internal architecture before they've compromised anything.
- **Volume and TTL don't fit the public model.** A service mesh issuing 15-minute-lived certs to every pod on every restart can mean tens of thousands of issuances a day. Public CAs rate-limit exactly this pattern.
- **You need names that aren't real domains.** `.internal`, `.svc.cluster.local`, per-environment suffixes — no public CA will issue for names it can't validate as domains you control on the public internet.
- **You need issuance tied to your own identity system**, not domain control — "this workload has a valid Kubernetes ServiceAccount token" or "this host has a valid instance-identity document," not "this DNS TXT record exists."

None of this makes public CAs obsolete — you still need one for anything internet-facing (L03, L07). A private CA is additive: a second, parallel trust domain for everything that only ever talks to itself.

### The two-tier (sometimes three-tier) hierarchy

The pattern that essentially every serious private PKI converges on:

```
                  Root CA (offline, air-gapped)
                          |
                          | signs (rare — a handful of times over its lifetime)
                          v
              Issuing / Intermediate CA (online, HSM-backed)
                          |
                          | signs (constantly — the automation workload)
                          v
                    Leaf certificates
              (services, workloads, humans)
```

- **Root CA.** Self-signed, at the top of everyone's trust store. Extremely long validity (commonly 10–20 years). Its *only* job in its entire operational life is to sign intermediate CA certificates — a handful of events, ever. It is kept offline: no network interface, no always-on power in some designs, brought online only for a scripted, witnessed key ceremony.
- **Issuing/Intermediate CA.** Signed once by the root. Shorter validity than the root (commonly 3–5 years, always nested inside the root's remaining validity — more on that in Pitfalls). This is the CA that's actually online, integrated with your CA software, and does every real issuance. Because it's the one exposed to automation and network access, it's also the one with the higher chance of eventual compromise or misuse — which is exactly why it isn't the root. If an intermediate is compromised, you revoke that one intermediate and everything it issued, generate a new one from the still-safe root, and you're back in business without re-earning trust from scratch.
- **(Optional) Policy CA layer.** Large orgs sometimes insert a middle tier — root → policy CA → per-business-unit or per-environment issuing CA — so that, say, `prod` and `staging` have cryptographically separate issuing chains under one root. Worth knowing this pattern exists; most orgs below a few thousand engineers don't need the extra tier and it just adds ceremony overhead.

The separation isn't bureaucratic theater — it's blast-radius containment, the same principle that shows up as "root vs intermediate" in L02 but now it's *you* deciding the boundary instead of inheriting one from a public CA/Browser Forum audit requirement.

### What "offline" and "air-gapped" concretely mean

"Offline" is frequently done badly — a root key sitting AES-encrypted on a laptop that occasionally connects to Wi-Fi is not offline, it's just encrypted-at-rest online storage. The real pattern:

- The root private key is generated **inside** an HSM (or on a machine with no network hardware present, ever) and never exists in plaintext outside that boundary.
- That HSM/machine is stored disconnected — physically, not just logically — from any network, typically in a safe, often requiring two-person physical access.
- It's powered on and connected only during a **key ceremony**: a scripted, recorded, witnessed procedure (multiple named participants with defined roles, a written script, often video-recorded, always logged) whose sole output is a signed artifact — an intermediate CA certificate, or a CRL, or occasionally a root renewal.
- Access to actually *use* the root key at all requires a quorum — an **M-of-N** control scheme (e.g., 3 of 5 designated key custodians must be physically present with their individual credentials/smart cards) so no single person, including whoever built the system, can unilaterally invoke the root.

A minimal but real ceremony script looks like:

```
1. Two witnesses + M-of-N custodians assemble in the secure room; sign the physical access log.
2. Root HSM is powered on; custodians authenticate with their individual credentials
   (smart cards / key shares) to reach quorum.
3. Operator reads the intermediate CSR fingerprint aloud; witnesses confirm it matches
   the pre-distributed CSR hash (prevents signing a swapped/tampered CSR).
4. HSM performs the signing operation internally; root private key material is never
   displayed, exported, or copied at any point.
5. Signed intermediate certificate is written to removable media, hash recorded.
6. Root HSM is powered off, disconnected, and returned to physical storage.
7. All participants sign a ceremony report: who was present, what was signed,
   resulting cert fingerprint, timestamp.
```

If a step in that list feels excessive for your org's size, the ceremony can be lighter-weight (a documented, less formal version of the same steps) — but the invariant that must survive at any scale is steps 2, 4, and 6: quorum to invoke, key never leaves the HSM boundary, and it goes back offline immediately after.

### HSMs: what they are and why the key can't just live on disk

A **Hardware Security Module (HSM)** is tamper-resistant hardware purpose-built to generate, store, and use private keys without ever exposing the key material in a form that can be extracted. The key distinction versus "an encrypted file on a server":

- With a file (even one encrypted with a strong passphrase), the *ciphertext* can be exfiltrated. An attacker who steals it can brute-force it offline at their leisure, with unlimited time and unlimited compute, disconnected from any rate limiting or detection.
- With an HSM, the key is generated inside the device and, in a properly configured CA HSM, is architecturally *non-exportable* — there is no API call, privileged or not, that returns the raw key. You can only ask the device to *perform an operation* (sign this hash, decrypt this ciphertext) using a key it holds internally. Compromising the host the HSM is attached to gets an attacker the ability to request signatures for as long as they have that access — a serious problem, but a fundamentally smaller and more detectable one than "attacker now owns the key forever, undetectably, offline."

HSMs used for CA work are typically certified to **FIPS 140-2/3 Level 3** or higher, which mandates physical tamper-evidence/tamper-response (some models zero their key material if the case is opened) in addition to the logical non-export guarantee.

Options, roughly cheapest/simplest to most enterprise-heavy:

| Option | Where the key lives | Fits |
|---|---|---|
| SoftHSM2 (software) | A file, wrapped, on disk — mimics an HSM's API only | Dev/lab exercises, CI pipelines simulating the flow. Never production CA keys. |
| YubiHSM 2 | Small USB-attached hardware device | Small teams, single-office root ceremonies, low cost (~$1-2k) |
| Cloud HSM (AWS CloudHSM, Azure Dedicated HSM, GCP Cloud HSM) | Dedicated single-tenant hardware in the cloud provider's datacenter | Teams already cloud-native who want FIPS 140-2/3 Level 3 without owning hardware |
| Cloud KMS (AWS KMS, GCP Cloud KMS) | Shared HSM-backed key management service | Fine for the *intermediate* in some designs; usually not sufficient alone for root-level assurance/audit requirements — check your compliance bar |
| On-prem HSM appliance (Thales Luna, Entrust nShield) | Owned hardware, on-prem | Large enterprises, regulated industries, orgs that need physical custody of the root under their own roof |

Root and intermediate typically use HSMs differently: the **root's HSM stays powered off/disconnected** between ceremonies. The **intermediate's HSM (or an HSM-backed secrets manager like Vault, using its Transit engine or an HSM-backed auto-unseal) stays online and continuously connected** to the CA software so it can service real-time issuance requests. Same category of device, opposite operational posture — that asymmetry *is* the root/intermediate separation, expressed physically.

### Certificate Policy (CP) and Certification Practice Statement (CPS)

Public CAs are legally required (CA/Browser Forum baseline requirements) to publish these; private CAs aren't, but skipping the *thinking* behind them — not necessarily the formal document — is how internal PKI governance quietly rots. The framework (RFC 3647) splits into two documents that answer two different questions:

- **Certificate Policy (CP)** — the *what and why*. What does a certificate issued under this CA actually promise to whoever trusts it? Example: "A cert issued under OID 1.2.3.4.1 (`internal-service`) asserts that the requester proved control of a valid, unexpired Kubernetes ServiceAccount token in the `prod` cluster at issuance time, and that the private key was generated on the requesting workload and never transmitted." This is the business/security promise — the thing a relying-party service can reason about when deciding "should I trust a peer just because it holds a cert from this CA."
- **Certification Practice Statement (CPS)** — the *how*. The operational document describing exactly how the CA fulfills that promise mechanically: the key ceremony procedure, who the custodians are, what validation the issuing API actually runs before signing, revocation SLAs, audit log retention, personnel background-check requirements, incident response contacts.

For an internal CA at most companies, this collapses into one lightweight internal doc rather than two separate legal instruments — but keep the *conceptual* split even when the document is one file, because it maps directly onto the artifact for this lesson: the CP is your "issuance policy for internal services" section, the CPS is your "key storage" and "how automation requests certs" sections. Public CAs embed a **Certificate Policies extension** with an OID pointing back to the published CP so an automated relying party can, in principle, distinguish "this cert underwent full validation" from "this cert underwent lightweight validation" without a human reading anything. Internal CAs rarely bother with this mechanism, but it's worth knowing it's the standard's intended answer to "how would software ever know what a cert's issuance actually proved."

### Trust distribution — the problem is now yours to solve

L02 covered how relying parties trust preinstalled public roots. Running a private CA flips you onto the other side of that same problem: nothing trusts your root by default, and getting it trusted is entirely your job.

- **Host/OS level:** push the root cert via MDM (Jamf, Intune) or configuration management (Ansible, Puppet) into each machine's OS trust store.
- **Application level:** many runtimes (Java's `cacerts`, Node's default bundle, Python's `certifi`) ship their *own* trust store independent of the OS. You need a `CA_BUNDLE`/`SSL_CERT_FILE` override or an explicit trust-store injection step in your base container images.
- **Kubernetes:** `cert-manager`'s companion project **trust-manager** distributes a CA bundle as a `ConfigMap` synced cluster-wide, so every pod that mounts it has a consistent, centrally-updated view of your private root + intermediate.

Get this wrong and the failure mode isn't subtle: every workload that hasn't received the updated bundle starts throwing chain-validation failures the moment you rotate an intermediate — a fleet-wide version of the expiry outages in L05, except self-inflicted by *you* forgetting to redistribute trust, not by a cert quietly expiring.

### Automation without ever touching the root

This is the part that makes a private CA actually usable day to day, and the part most likely to be architected wrong under time pressure. The invariant: **automation is only ever handed the ability to request a signature from the intermediate via an API — never the intermediate's private key file, and never anything from the root at all.**

Two dominant patterns:

- **HashiCorp Vault's PKI secrets engine.** Vault holds the intermediate's private key (ideally itself protected by Vault's auto-unseal via a cloud KMS/HSM, or generated such that Vault never even sees raw key material via its own HSM-backed Transit engine). Services call Vault's HTTP API (`vault write pki_int/issue/<role> common_name=... ttl=1h`) authenticated via their own workload identity (Kubernetes service account, AWS IAM role, etc.), and get back a freshly signed short-lived leaf cert. Vault never exposes the signing key itself over that API — only the *result* of a signing operation, scoped and rate-limited by a **role** you define (allowed domains, max TTL, allowed key types).
- **cert-manager on Kubernetes.** A `ClusterIssuer`/`Issuer` resource represents "where to get certs from." For a private CA, the right shape is a `vault`-type Issuer pointing at your Vault PKI mount (not a bare `ca`-type Issuer holding the intermediate key directly in a Kubernetes `Secret`, which reintroduces exactly the exposure you built the HSM/Vault layer to avoid). Application teams then just create a `Certificate` resource; cert-manager handles the CSR generation, the Vault API call, renewal timing (tying back to L05), and writing the resulting cert+key into a `Secret` the pod mounts.

The architectural test for "did we do this right": **if the machine running your CA automation is fully compromised, can the attacker mint certificates?** Yes, for whatever the intermediate's role permits (that's expected and bounded — hence tightly scoped roles/TTLs). **Can they extract the intermediate's private key and mint certs forever, undetected, after you've revoked their access?** With Vault/HSM-backed keys, no. With a raw key file sitting in a Kubernetes `Secret` or on the CA host's disk, yes — and that's the difference between an incident you contain and one that forces a full intermediate (or worse, root) rotation.

### Choosing CA software

| Software | Fit |
|---|---|
| **step-ca** (Smallstep) | Open-source, ACME-native, lightweight — good default if you want internal services to reuse the exact ACME tooling from L07 pointed at your own CA instead of Let's Encrypt |
| **Vault PKI secrets engine** | Best fit if you already run Vault for secrets management (see the corpus's secrets-management guide) — one system of record, one auth model |
| **EJBCA / Microsoft ADCS** | Heavier, enterprise-grade — reach for these when you need deep Windows/AD GPO integration, complex multi-tier policy hierarchies, or vendor support contracts a regulator wants to see |

## The workflow

1. **Design the hierarchy on paper first** — how many tiers, validity periods per tier, who owns the CP/CPS, which team operates the root ceremony. → verify: a named human owns each of "root custodian," "intermediate operator," "policy owner."
2. **Perform the root key ceremony**: generate the root key inside an HSM (or air-gapped machine), self-sign the root certificate, return the HSM to offline storage. → verify: root private key has never touched a network-connected disk; ceremony report is signed by all participants.
3. **Generate and sign the intermediate**: create the intermediate keypair (in its own HSM/Vault), produce a CSR, sign it with the offline root in a single ceremony transaction. → verify: `openssl verify -CAfile root-ca.crt intermediate-ca.crt` succeeds.
4. **Stand up the online issuing service**: load the intermediate key into Vault/step-ca/your chosen CA software, backed by an HSM or Vault auto-unseal — never a bare file on the CA host. → verify: the CA host's own compromise doesn't yield exportable key material.
5. **Write the CP/CPS** (or the merged lightweight internal version): what each cert type promises, and how the CA mechanically fulfills that promise. → verify: a reviewer outside the PKI team can read it and know what trusting a cert from this CA actually means.
6. **Wire automation to the intermediate only**: Vault PKI roles with scoped `allowed_domains`/`max_ttl`, or a cert-manager `vault` Issuer. → verify: no automation credential, if leaked, can request a cert for a domain/TTL outside its role's scope.
7. **Distribute the trust bundle** (root + intermediate) to every consumer — OS trust stores, language runtime bundles, `trust-manager` ConfigMaps. → verify: a client trusting *only* the distributed bundle (nothing preinstalled) can validate a freshly issued leaf.
8. **Test end to end**: request a cert through automation, validate it on a client that trusts nothing but your distributed bundle, revoke it, confirm the revocation is honored (ties to L06).

## Produce the artifact

Build a small, real hierarchy locally to ground the design doc in something you actually ran, then write the doc.

### Step 1 — simulate the root ceremony

```bash
openssl ecparam -name prime256v1 -genkey -noout -out root-ca.key

openssl req -x509 -new -key root-ca.key -sha256 -days 3650 \
  -subj "/CN=Acme Internal Root CA" \
  -addext "basicConstraints=critical,CA:TRUE,pathlen:1" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" \
  -out root-ca.crt
```

In production, `root-ca.key` is generated *inside* the HSM and this command never runs on a general-purpose machine at all — this simulation is standing in for that boundary so you can see the resulting certificate shape. `pathlen:1` caps how many intermediate tiers can exist below this root — a real constraint the root cert itself enforces, not just a policy document.

### Step 2 — generate and sign the intermediate

```bash
openssl ecparam -name prime256v1 -genkey -noout -out intermediate-ca.key
openssl req -new -key intermediate-ca.key \
  -subj "/CN=Acme Internal Issuing CA 01" \
  -out intermediate-ca.csr

cat > intermediate-ext.cnf <<'EOF'
basicConstraints=critical,CA:TRUE,pathlen:0
keyUsage=critical,keyCertSign,cRLSign
authorityKeyIdentifier=keyid:always
subjectKeyIdentifier=hash
EOF

openssl x509 -req -in intermediate-ca.csr \
  -CA root-ca.crt -CAkey root-ca.key -CAcreateserial \
  -days 1825 -sha256 -extfile intermediate-ext.cnf \
  -out intermediate-ca.crt

openssl verify -CAfile root-ca.crt intermediate-ca.crt
# -> intermediate-ca.crt: OK
```

`pathlen:0` on the intermediate means it can sign leaf certs but no further CAs beneath it — the hierarchy stops here. This is the exact transaction a root ceremony produces; everything after this point never needs the root again.

### Step 3 — point real automation at the intermediate (Vault PKI)

```bash
vault secrets enable -path=pki_int pki
vault secrets tune -max-lease-ttl=43800h pki_int   # 5 years, matches intermediate validity

vault write -format=json pki_int/intermediate/generate/internal \
  common_name="Acme Internal Issuing CA 01" \
  key_type=ec key_bits=256 \
  | jq -r '.data.csr' > vault-intermediate.csr

# Root ceremony signs Vault's CSR exactly as in Step 2 — the root key still never touches Vault:
openssl x509 -req -in vault-intermediate.csr \
  -CA root-ca.crt -CAkey root-ca.key -CAcreateserial \
  -days 1825 -sha256 -extfile intermediate-ext.cnf \
  -out vault-intermediate-signed.crt

vault write pki_int/intermediate/set-signed certificate=@vault-intermediate-signed.crt

vault write pki_int/roles/internal-services \
  allowed_domains="svc.internal,internal.acmecorp.com" \
  allow_subdomains=true \
  max_ttl="72h" \
  key_type="ec" key_bits="256"
```

Note what never happens anywhere in this sequence: `root-ca.key` is never written to Vault, never sent over the network, never referenced by any automation credential. Vault only ever holds the *intermediate* key, generated so its private half never leaves Vault's own storage boundary (production: Vault auto-unseal via cloud KMS/HSM).

### Step 4 — let cert-manager request certs through Vault, never through the root

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: internal-ca-vault
spec:
  vault:
    server: https://vault.internal.acmecorp.com:8200
    path: pki_int/sign/internal-services
    auth:
      kubernetes:
        role: cert-manager
        mountPath: /v1/auth/kubernetes
        secretRef:
          name: cert-manager-vault-token
          key: token
```

An application team's `Certificate` resource referencing this `ClusterIssuer` triggers: cert-manager generates a keypair + CSR locally in the cluster → sends the CSR to Vault's `pki_int/sign/internal-services` endpoint, authenticated via the cluster's Kubernetes auth → Vault signs it with the intermediate key it holds → cert-manager writes the signed leaf into a `Secret`. Nobody and nothing in this chain — not the application, not cert-manager, not the Vault client credential — ever held or could extract the intermediate's private key, let alone the root's.

### Step 5 — write the design doc

Write it as four required sections, matching the artifact spec. A worked skeleton:

> **1. Hierarchy.** Two-tier: offline root (`Acme Internal Root CA`, 10-year validity, ECDSA P-256), one issuing intermediate per environment (`Acme Internal Issuing CA — prod`, `— staging`, each 5-year validity, `pathlen:0`). Separate intermediates per environment so a `staging` compromise cannot mint certs trusted in `prod`.
>
> **2. Key storage.** Root: generated and held in a YubiHSM 2, kept powered off in the security safe, connected only during a witnessed ceremony (3-of-5 custodian quorum) for intermediate signing or annual CRL issuance. Intermediates: held in HashiCorp Vault's PKI secrets engine, Vault auto-unsealed via cloud KMS — private key material never rendered in plaintext outside Vault's storage boundary at any point.
>
> **3. Issuance policy.** `internal-services` role: `allowed_domains=svc.internal`, `max_ttl=72h`, requester must present a valid Kubernetes ServiceAccount token via Vault's Kubernetes auth method. `human-mtls` role (for engineer laptops accessing internal admin tools): `max_ttl=8h`, requester authenticates via SSO-backed OIDC auth method. No role permits wildcard SANs across environments.
>
> **4. Automation path.** cert-manager `ClusterIssuer` (vault-backed) is the only in-cluster path to a signed cert; it holds a scoped Vault token capable only of calling `pki_int/sign/internal-services`, never `pki_int/intermediate/*` or anything root-related. The root key is never loaded onto any network-connected system at any point after the initial ceremony that produced each intermediate.

## Pitfalls

- **"Offline" that isn't actually offline.** A root key encrypted on a laptop that occasionally joins Wi-Fi to sync backups is not air-gapped — it's an online system with a passphrase. The test is physical: could this key be exfiltrated by someone with only network access, zero physical access? If yes, it's not offline.
- **Intermediate validity not nested inside the root's remaining validity.** If your root has 4 years of life left and you issue a 5-year intermediate, the chain silently stops validating the day the root expires, well before the intermediate's own `notAfter` — a self-inflicted version of the L05 expiry class, except it takes down every cert issued by that intermediate simultaneously.
- **Ceremony quorum with a bus factor of one in practice.** M-of-N on paper (say 3-of-5) but two of the five custodians are contractors who rotated off the project 18 months ago and were never replaced — you don't discover the quorum is broken until you need it during an actual incident.
- **CRL/OCSP endpoints never actually stood up.** Teams build the issuance path, ship it, and never wire up a working CRL distribution point or OCSP responder for the private CA — so revocation (L06) is theoretically supported in the cert's extensions but practically unusable, because no client can actually check status.
- **Overly broad automation roles.** A Vault PKI role or cert-manager Issuer scoped to `allowed_domains=*` or an unbounded `max_ttl` means any compromised pod with access to that role can mint a cert for *any* internal service name — quietly defeating the strong-identity guarantee mTLS (L08) is supposed to provide. Scope roles as tightly as the actual workload needs, per environment, per service class.
- **One intermediate shared across trust domains.** Using the same issuing CA for `prod` and `staging` "to save a ceremony" means a `staging` compromise is a `prod` compromise. The extra intermediate is cheap; the blast radius it buys back is not.
- **CP/CPS written once, then abandoned.** The doc says validation requires a valid ServiceAccount token; six months later someone adds a "break-glass" bypass role for on-call convenience and never updates the doc. Now the policy document is actively lying about what a cert from this CA proves — worse than having no document, because it's actively misleading anyone who audits it.
- **No disaster-recovery plan for the HSM itself.** What happens if the physical HSM holding the root fails or is destroyed? If there's no tested backup/cloning procedure for HSM-held key material (itself a sensitive, ceremony-grade operation), you find out the hard way, mid-incident, that your root is unrecoverable — which is functionally the same outcome as a compromise, minus the attacker.
- **Trust bundle rotation not distributed before the old one expires.** Rotating the intermediate without a completed rollout of the new trust bundle to every consumer (OS stores, language runtime bundles, `trust-manager` ConfigMaps) produces a fleet-wide validation outage the moment the old intermediate's validity lapses — entirely self-inflicted, and often worse than a single expired leaf cert because it's simultaneous across every service.

## Terms used

- **Root CA** — the top-of-hierarchy, self-signed, offline CA that signs only intermediates.
- **Intermediate/Issuing CA** — the online CA, signed by the root, that performs day-to-day leaf issuance.
- **HSM (Hardware Security Module)** — tamper-resistant hardware that generates/holds private keys and performs signing operations internally without exposing key material.
- **FIPS 140-2/3 Level 3** — the common certification target for CA-grade HSMs, mandating physical tamper-evidence/response in addition to logical non-export.
- **Key ceremony** — a scripted, witnessed, recorded procedure for any operation requiring the root (or other highly sensitive) private key.
- **M-of-N / quorum** — a control scheme requiring M out of N designated custodians to act together to invoke a sensitive key.
- **CP (Certificate Policy)** — the document/section stating what a certificate type promises to relying parties.
- **CPS (Certification Practice Statement)** — the document/section stating how the CA operationally fulfills that promise (RFC 3647 framework).
- **pathLenConstraint** — the X.509 Basic Constraints field capping how many further CA tiers can exist below a given CA certificate.
- **PKI secrets engine** — HashiCorp Vault's built-in CA/issuance subsystem (`pki` mount type).
- **step-ca** — Smallstep's open-source, ACME-native private CA server.
- **Trust bundle distribution** — the process of pushing a private CA's root+intermediate certs into every consumer's trust store (OS, language runtime, cluster ConfigMap).
- **Air-gapped** — physically disconnected from any network, not merely encrypted-at-rest.

## Going deeper

- **RFC 3647** — the framework defining the CP/CPS structure referenced above.
- **CA/Browser Forum Network and Certificate System Security Requirements (NCSSRs)** — the baseline public CAs must meet for protecting root/intermediate key material; worth reading even for a private CA as an off-the-shelf checklist of what "good" looks like.
- **Vault PKI secrets engine docs** (HashiCorp) — the concrete reference for everything in Step 3 above, including intermediate rotation and role-based issuance constraints.
- **cert-manager's Vault Issuer docs** — how `spec.vault` on an Issuer/ClusterIssuer authenticates and requests signatures without ever holding CA key material in-cluster.
- This corpus's **secrets-management** guide — Vault's broader operating model (auto-unseal, Transit engine, dynamic secrets) that the intermediate's key storage in this lesson leans on.
- This corpus's **kubernetes** guide — for the trust-distribution mechanics (`trust-manager`, ConfigMap propagation) referenced above.
- **L07 (`./L07-acme-and-automation.md`)** — step-ca and Vault PKI can both speak ACME internally; the exact automation client/challenge-handling patterns from that lesson work unmodified against your own private CA instead of Let's Encrypt.
- **L08 (`./L08-mtls-service-identity.md`)** — the private CA built here is almost always in service of the mTLS identity model that lesson covers; read them as a pair if you're designing a service mesh trust domain.
- **L10 (`./L10-build-vs-buy-incident-response.md`)** — this lesson designs the healthy-path architecture; L10 picks up exactly where it leaves off — what to do the day the intermediate (or root) key actually is compromised, and how to decide whether running your own CA was the right call in the first place versus buying a managed private-CA product.
