# L10 — PKI Architecture Judgment: Build vs Buy, Incident Response, Key Compromise

## Intuition

Everything in L01 through L09 was mechanism: how a certificate is shaped, how trust chains up, how handshakes validate, how renewal and revocation and ACME and mTLS and private CAs actually work. L10 is judgment: given all that mechanism, who should run it, and what do you personally do the day it breaks?

Think of PKI the way you'd think about a municipal water system, not a one-time construction project. You don't "finish" a water system and walk away — you own leak detection, emergency shutoff valves, and a plan for the day the reservoir gets contaminated. PKI is the same shape. The build-vs-buy decision is really a decision about who holds the emergency shutoff valve: you, or a vendor you're paying to hold it for you. And no matter who holds it, two categories of emergency will eventually happen to every organization that runs enough TLS: something expires when it shouldn't have (an availability incident), and a private key ends up somewhere it shouldn't be (an integrity/confidentiality incident). Neither is optional risk you can engineer away completely — they're recurring operational realities you plan for in advance, the same way you plan for a database failover or a data-center outage.

The single mindset shift at this rung of the ladder: stop asking "is our PKI secure?" as a yes/no question. Start asking "when — not if — a cert-related outage or key compromise happens, how long until we detect it, how long until we contain it, and who is authorized to act at 3am without waiting for a meeting?" An architect who can answer those three questions crisply has actually done the job. One who can only describe the happy-path renewal pipeline has not.

## What's actually happening

### Build vs buy: three real options, not two

Most people frame this as "buy a cert from a public CA" vs "run your own CA," but there are three distinct tiers, and conflating them is where bad decisions come from:

1. **Public CA + ACME** — Let's Encrypt, ZeroSSL, Google Trust Services, DigiCert via ACME. You don't run any CA infrastructure; you automate issuance against someone else's. This is the default for anything a browser or public client needs to trust.
2. **Managed private PKI** — Venafi, HashiCorp Vault (Cloud or self-managed with vendor support), AWS Private CA, Smallstep Certificate Manager, Cloudflare SSL/TLS. You get a private CA hierarchy (so you can issue for internal names, custom lifetimes, custom extensions) but someone else operates the signing infrastructure, HSM custody, and often the CP/CPS governance overhead.
3. **Self-hosted private CA** — you stand up `step-ca`, EJBCA, OpenSSL-based tooling, or similar, and you own root/intermediate custody, HSM procurement, key ceremonies, and CP/CPS authorship yourself (see L09).

These aren't mutually exclusive — nearly every real org runs at least two of them simultaneously (public CA for the marketing site, private CA for internal mTLS). The mistake is treating it as one org-wide decision instead of scoring it per use case.

### The real criteria

| Criterion | Public CA + ACME | Managed private PKI | Self-hosted private CA |
|---|---|---|---|
| Public-facing trust (browsers must accept it) | Yes, only option | No (unless it *also* chains to a public root) | No |
| Internal-only names / non-DNS identities (SPIFFE IDs, service names) | No — public CAs won't issue for these | Yes | Yes |
| Compliance needing custom CP/CPS, audit trail, FIPS 140-2 HSM | Weak fit — you can't dictate a public CA's practices | Good fit — vendor provides attestations | Good fit, but you author and defend the CP/CPS yourself |
| Issuance volume (10s–100s/day) | Fine, watch rate limits | Fine | Fine |
| Issuance volume (1000s/day — K8s pods, service mesh, ephemeral workloads) | Rate-limited, cost scales badly | Usually fine, priced for it | Fine, and cheapest per-cert at this scale |
| Engineering ownership available | Minimal needed | Low-to-moderate (vendor runs the hard parts) | High — you own root custody, HSM, ceremonies, 24/7 incident response for the CA itself |
| Cost shape | Free–cheap, scales with automation quality | Subscription/license, predictable | Capital + headcount, cheap marginal cost at scale |
| Time to first cert | Hours | Days–weeks (procurement, integration) | Weeks–months (design, ceremony, hardening) |

Translating that into decisions:

- **Public-facing web traffic** → public CA + ACME, essentially always. There is no scenario where running your own root for a public website beats a well-automated ACME pipeline — you'd be re-solving trust-store distribution, a problem the CA/Browser Forum ecosystem already solved for you.
- **Internal service-to-service identity (zero-trust, mTLS)** → private CA (managed or self-hosted). Public CAs structurally can't and won't issue certs for `payments.internal` or a SPIFFE URI SAN — and you want short-lived, high-volume, automatically-rotated leaf certs at a cadence public CA rate limits don't accommodate anyway (see L08, L07).
- **Regulated environments** (healthcare, finance, government) needing a documented CP/CPS, key-custody attestations, and FIPS-validated HSMs → managed PKI or self-hosted with HSM. A pure public-CA-only strategy rarely satisfies an auditor asking "show me your key ceremony log."
- **Massive ephemeral-cert volume** (every pod, every sidecar) → self-hosted private CA with `cert-manager` + `step-ca`/Vault, because the cost and rate-limit model of hitting a public or even managed endpoint thousands of times a day doesn't fit; you want issuance latency measured in milliseconds, on your own network, with no external dependency in your pod-startup critical path.
- **Small team, no dedicated security/platform engineering** → do **not** self-host a CA. An unowned CA is a liability, not an asset — the root key becomes the org's biggest unmanaged risk. Use a public CA for everything that can take one, and a managed PKI vendor for the rest. Self-hosting is a decision you earn by having someone whose job it is to own it, not a default.

```mermaid
flowchart TD
    Start{"What is being certified?"}
    Start -->|"Public-facing web traffic"| Public["Public CA plus ACME"]
    Start -->|"Internal service-to-service identity"| Reg{"Regulated, needs audited CP/CPS?"}
    Reg -->|Yes| Managed["Managed private PKI"]
    Reg -->|No| Vol{"Thousands of ephemeral certs per day?"}
    Vol -->|Yes| SelfHosted["Self-hosted private CA"]
    Vol -->|No| Team{"Dedicated security/platform team owns it?"}
    Team -->|Yes| SelfHosted
    Team -->|No| Managed
```
*The same three build-vs-buy tiers from the criteria table, walked as the decision a team actually makes per certificate use case.*

The cost of self-hosting is never really the software (`step-ca` is free and good). It's the surrounding governance: writing and maintaining a CP/CPS, procuring and rotating HSMs, running key ceremonies with witnesses, and — the part this lesson is really about — owning incident response for the CA itself, forever, as long as anything trusts it.

### Incident response: "production cert expired unexpectedly"

This is one of the most common Sev1s in any org running TLS, and it's almost always avoidable in hindsight, which is exactly why the runbook matters more than the postmortem blame.

**Why it happens despite automation** (per L05/L07 — renewal is automated, so why did this happen anyway?):

- The renewal job failed silently days or weeks ago — a permissions change, a DNS provider API credential that expired, an ACME account key that got rotated in one place but not the automation config.
- The ACME challenge broke — HTTP-01 challenge path got moved behind auth, or a DNS-01 TXT record write started failing after a DNS provider migration.
- Rate limits were hit during a burst of re-issuance (e.g., after a mass SAN change) and the retry silently gave up.
- `cert-manager` (or equivalent) is stuck in a `CertificateRequest` failure loop that nobody is alerting on, only visible if you look at the CRD status directly.
- **The intermediate CA certificate expired**, not the leaf — dashboards that only watch leaf `notAfter` miss this entirely, and it breaks every leaf under that intermediate simultaneously.
- Monitoring checked the wrong endpoint (a health-check port that terminates TLS differently than the public listener) and reported green while the customer-facing listener was already broken.

**Fast diagnosis (first five minutes):**

1. Confirm it's actually a certificate problem before touching anything else — connection refused, DNS failure, and LB misconfiguration all masquerade as "site down" too.
   ```bash
   openssl s_client -connect app.example.com:443 -servername app.example.com </dev/null 2>/dev/null \
     | openssl x509 -noout -dates -issuer -subject
   ```
2. Check the **whole chain**, not just the leaf — an expired or newly-distrusted intermediate is a classic misdirection where the leaf's own dates look fine.
3. Determine scope: is this one node behind a load balancer serving a stale cert (fleet is inconsistent) or is it every node (global, systemic)? `curl` each backend directly, bypass the LB.
4. Pull the renewal automation's logs immediately — the failure almost always happened days ago, silently; the outage is a lagging indicator, and the logs will usually show you the real root cause faster than staring at the live outage will.

**Emergency reissuance — have this pre-scripted, not improvised:**

- For ACME: a documented fallback command that doesn't depend on whatever broke in the automation (e.g., if DNS-01 is broken, have a tested HTTP-01 fallback path, or vice versa), plus a known-good account key stored somewhere accessible without the down system.
  ```bash
  certbot certonly --standalone -d app.example.com \
    --preferred-challenges http --non-interactive --agree-tos
  ```
- For a private CA: a documented manual-signing procedure — who holds signing authority, where the intermediate key material lives, and the exact `step ca certificate` or equivalent command, tested in advance, not written for the first time during the incident.
- The goal during the incident is a **short-validity bridge certificate deployed fast**, not a permanent fix. Get something valid live in minutes, buy yourself hours, then fix the automation properly without outage pressure distorting your judgment.

**Communication:**

- Update the status page the moment scope is confirmed — "investigating TLS issue," even before root cause is known.
- Notify the internal incident channel with current scope (all traffic / subset) and ETA for the bridge fix.
- If any customer contract has an SLA or compliance clause tied to TLS-affecting outages (common in enterprise/healthcare/finance contracts), trigger that notification path — this is often missed and becomes its own post-incident problem.
- Postmortem must answer one specific question: **why didn't an alert fire at T-minus-14-days when the renewal first failed?** If the answer is "we don't monitor `notAfter` independently of the renewal job succeeding," that's the actual fix — see Pitfalls.

### Key-compromise response

A key compromise is a different animal from an expiry outage: expiry is a known clock you failed to beat; compromise is an unknown adversary who may already be acting on stolen material, and the clock is theirs, not yours.

**What counts as compromise:** private key material leaked into a git repo or log file, exfiltrated from a breached host, extracted from a stolen laptop or improperly-decommissioned HSM, or — the worst case — a CA's own issuing key (intermediate or root) is compromised, meaning an attacker can mint *any* certificate your trust chain will accept.

**Detection sources** (you need more than one, because no single source catches everything):

- Secret-scanning tooling (gitleaks, TruffleHog, GitHub secret scanning) catching key material committed to source control — the single most common real-world leak path.
- SIEM/host IDS alerting on anomalous access to key files or HSM APIs.
- **Certificate Transparency log monitoring** (crt.sh, Cert Spotter, your managed PKI's built-in CT watcher) catching a certificate issued for your domain that you never requested — this is frequently the *first* signal of compromise, sometimes arriving before any internal system notices anything wrong (see below).
- External report — a researcher, a bug bounty submission, or a customer noticing something off about a cert they were served.

**Blast-radius containment — do this before full root-cause analysis, not after:**

1. Identify everything issued from the compromised key, or — if an intermediate or root is what's compromised — everything issued *under* it. This is the step where per-service or per-environment intermediate separation (L09) pays for itself: a compromised leaf-issuing intermediate for one service doesn't force you to distrust the whole org's cert estate, only that slice.
2. Isolate first, analyze second: pull the affected host off the network or revoke its credentials immediately. Don't wait for a clean forensic picture before stopping active exposure.
3. Classify scope honestly and immediately, because the response shape is completely different at each level:
   - **Leaf key compromised** → local incident, contained to one service/host.
   - **Intermediate compromised** → everything that intermediate ever signed is now suspect; likely requires revoking the intermediate itself.
   - **Root compromised** → existential event for the entire trust hierarchy under that root (see below).

**Mass revocation:**

- Publish revocation for every affected serial via CRL and OCSP (L06) — but go in knowing revocation checking is commonly soft-fail on the client side. A client that can't reach your OCSP responder, or that simply doesn't hard-fail by policy, will accept the revoked certificate anyway. **Revocation alone does not stop an active MITM using the stolen key** — it's a record of intent, not an enforcement mechanism you can fully rely on.
- If you can't cleanly enumerate which specific leaves are affected (common when an intermediate is compromised and issuance logs are incomplete or also suspect), the safer move is to revoke the intermediate wholesale and force reissuance of everything under it, even though that's operationally expensive. Under-scoping a revocation because full reissuance is painful is how compromises linger.

**Rotation at scale — this is what actually stops the bleeding:**

- Generate entirely new keypairs. Never reuse or "re-wrap" compromised key material under new encryption — if the key itself was exposed, it's burned permanently.
- Issue new certificates, deploy them, cut traffic over, then formally decommission the old ones (don't just let them quietly expire — track decommission as an explicit, verified step).
- **Automation is the difference between a rotation that takes hours and one that takes weeks.** If your normal renewal pipeline can push a routine renewal, it can push an emergency rotation using the same mechanism — the incident becomes "trigger the pipeline early and for a different reason," not "invent a new deployment process under pressure." If rotation has only ever happened manually, you're now performing hundreds of manual, error-prone operations while an active incident clock is running.
- Run rotation as a **game day / fire drill** on a regular cadence, in staging, with no real incident pressure. A rotation your team has already executed once calmly is dramatically faster and more accurate the second time, under fire, than one improvised from scratch.

**Root key compromise, specifically:** this deserves its own paragraph because the cleanup shape is different in kind, not just degree. Recovering from a compromised root means distributing a brand-new root to every trust store that trusted the old one — OS/browser vendors for a public root (weeks to months, entirely outside your control), or MDM/config-management push for an internal root (days to weeks, inside your control but still slow and error-prone at scale). This is precisely why root keys should almost never be online at all (offline root + HSM + physical ceremony, per L09) — the practical response plan for root compromise is mostly about **preventing it from being usable in the first place** (physical security, ceremony logs, air-gapped storage) rather than cleaning up after, because cleanup at that level can be existential for the trust relationships you depend on.

### Forward-looking: post-quantum migration and Certificate Transparency as ecosystem-wide checks

Two forces an architect should be tracking now, without necessarily acting on either today:

**Post-quantum migration pressure.** NIST finalized its post-quantum cryptography standards in 2024 (ML-KEM, formerly Kyber, for key exchange; ML-DSA, formerly Dilithium, for signatures). The near-term risk isn't that today's TLS sessions get broken tomorrow — it's "harvest now, decrypt later": an adversary records encrypted traffic today and decrypts it once a sufficiently powerful quantum computer exists, which matters enormously for data with long confidentiality requirements and much less for a single web page load. Where this bites PKI architecture specifically is **long-lived key material** — root CAs with 20-year validity, code-signing keys, anything you're committing to today that needs to remain trustworthy for a decade or more. Hybrid certificates (carrying both a classical signature and a post-quantum one in parallel X.509 extensions) are already being piloted by major CAs and browsers. The architect-level move today isn't migrating your fleet to PQC — tooling and CA/browser support aren't mature enough for that yet — it's **not locking in decisions that assume classical-only crypto for the next decade** (e.g., think twice before minting a new 15-year root today) and tracking CA/Browser Forum and browser vendor timelines as a standing agenda item.

**Certificate Transparency as an ecosystem-wide check.** Since RFC 6962 and Chrome's 2018 enforcement, every publicly-trusted certificate must be logged to public, append-only CT logs or browsers refuse it. The architectural payoff is that mis-issuance — a CA issuing a certificate for your domain that you never requested, whether from an internal CA compromise, a validation bug, or outright CA malfeasance — becomes *detectable by anyone*, not just the compromised CA. This turns CT into a form of crowdsourced audit for the whole PKI ecosystem. The concrete, non-negotiable takeaway: **stand up CT log monitoring for every domain you own as a standing control**, not a reactive one. It is routinely the earliest available signal of both key compromise and CA-side failures — often arriving before any of your own internal systems notice anything is wrong at all.

## The workflow

1. **Inventory the cert estate.** Every certificate in production, who issued it, what it protects, who owns renewal — you cannot make a build-vs-buy call or write an incident plan for an estate you can't enumerate.
2. **Score build vs buy per use case**, not once for the whole org, against the criteria table above (public-facing vs internal mTLS vs code signing vs regulated workloads each may land differently).
3. **Write the decision and justification** — name the criteria that drove it, not just the conclusion, so the next architect can tell whether circumstances have changed enough to revisit it.
4. **Draft the "cert expired unexpectedly" incident runbook** — diagnosis steps, a pre-tested emergency reissuance procedure, and a communication plan with named owners.
5. **Draft the key-compromise response plan** — detection sources, containment steps, mass-revocation procedure (and its known soft-fail limitation), rotation-at-scale procedure, and a distinct escalation path for root/intermediate compromise.
6. **Log forward-looking risks (PQC, CT monitoring gaps) as standing monitoring items** on the roadmap, not urgent action items — but make sure someone owns checking on them quarterly.

## Produce the artifact

Write the architect-level PKI strategy memo. A worked example, scoped to a plausible mid-size SaaS company running a public web app plus an internal Kubernetes-based service mesh:

```markdown
# PKI Strategy Memo — Q3 2026

## 1. Build vs Buy Decision

| Use case | Decision | Justification |
|---|---|---|
| Public web/API (*.example.com) | Public CA + ACME (Let's Encrypt via cert-manager) | Browser trust is non-negotiable and already solved; volume (~40 certs) is well within rate limits; no compliance driver requires a custom CP/CPS for public-facing traffic. |
| Internal service mesh (mTLS, ~2,000 pods) | Self-hosted private CA (step-ca + cert-manager, short-lived 24h leaf certs) | Public CAs cannot issue for internal SPIFFE identities; issuance volume (thousands/day at pod churn rate) would blow public-CA rate limits and cost model; sub-second local issuance is required in the pod startup path. |
| Code signing | Managed PKI (cloud HSM-backed signing service) | Low volume, high consequence of key compromise, and we lack in-house HSM ceremony expertise — buying custody expertise here is cheaper than building it. |

Revisit trigger: re-score if service mesh cert volume grows past what our current step-ca cluster can serve, or if a compliance requirement (e.g., a future SOC 2 / HIPAA customer) mandates a documented CP/CPS we don't yet have for the internal CA.

## 2. Incident Runbook — "Production cert expired unexpectedly"

**Detect:** PagerDuty alert from `notAfter` monitor (independent of renewal-job success signal) firing at T-minus-14 days; live outage discovered via customer report or synthetic monitoring 5xx/TLS-alert spike.

**Diagnose (owner: on-call SRE, target 5 min):**
1. `openssl s_client -connect <host>:443 -servername <host> </dev/null | openssl x509 -noout -dates -issuer`
2. Check full chain for intermediate expiry, not just leaf.
3. Compare all backend nodes directly (bypass LB) to determine fleet-wide vs single-node scope.
4. Pull cert-manager / certbot logs for the last 30 days to find when renewal actually broke.

**Contain (owner: on-call SRE, target 15 min):** Issue emergency bridge cert via pre-tested fallback command (documented in runbook appendix, using HTTP-01 fallback if DNS-01 is the broken path). Deploy to affected nodes.

**Communicate (owner: incident commander):** Status page within 5 min of confirmed customer impact. Internal incident channel with scope + ETA. Trigger contractual SLA notification if applicable (check contracts tagged `tls-sla` in the CRM).

**Recover:** Fix underlying automation failure once bridge cert is stable and outage pressure is off. Do not debug automation live during customer impact.

**Postmortem must answer:** why the T-minus-14-day alert didn't fire or wasn't actioned.

## 3. Key-Compromise Response Plan

**Detection sources (standing, not reactive):**
- gitleaks pre-commit + CI scan on all repos
- CT log monitoring (crt.sh alerting) on all owned domains
- HSM/host IDS access alerts on key material paths

**Containment (target: begin within 15 min of confirmed detection):**
1. Classify scope: leaf / intermediate / root.
2. Isolate affected host or revoke affected credentials immediately, before full forensics.
3. Enumerate every certificate issued from the affected key (or under the affected intermediate).

**Mass revocation:** Publish CRL/OCSP updates for all affected serials within 1 hour of scope confirmation. If scope can't be cleanly enumerated (compromised intermediate with incomplete issuance logs), revoke the intermediate wholesale rather than under-scope.

**Rotation at scale:** Trigger the standard automated renewal pipeline against a forced-rotation flag to reissue all affected leaves with fresh keypairs. Decommission old certs explicitly (tracked checklist, not passive expiry). Rehearsed quarterly as a staging-environment game day.

**Root-specific escalation:** If root key compromise is suspected, engage the pre-named exec + security leadership escalation path immediately — new root distribution timelines are measured in weeks and require organization-wide coordination, not just an SRE runbook.
```

Adapt the structure above to your own estate, but keep all three sections — a build-vs-buy call without an incident plan is theory; an incident plan without a named decision behind it has no rationale to defend under audit.

## Pitfalls

- **Treating build-vs-buy as a one-time decision.** Orgs outgrow a public-CA-only strategy (hit rate limits, need internal identities) and nobody revisits the original call until an outage forces it.
- **Self-hosting a CA with no dedicated owner.** An unowned private CA — root key custody ad hoc, no CP/CPS, "whoever set it up two years ago" — is a bigger liability than not having one at all.
- **No emergency issuance path independent of the normal automation.** If the only way to get a certificate is through the exact pipeline that just broke, you have no way out of the incident that caused you to need one.
- **Believing revocation alone stops a key-compromise attack.** CRL/OCSP publication is necessary but not sufficient — many clients soft-fail, so rotation (making the stolen key useless because nothing trusts what it can sign anymore) is what actually ends the exposure.
- **Never rehearsing rotation.** The first real mass-rotation happening live, during an active compromise, with no prior drill, is where response times balloon from hours to days.
- **Storing root keys for convenience instead of deliberate inconvenience.** An online, easily-reachable root HSM is a design smell — the root should be hard to use on purpose (offline, ceremony-gated), even though that friction is the whole point, not a bug.
- **No CT log monitoring.** Mis-issuance gets discovered by a customer, a researcher, or a journalist instead of by your own tooling — the worst possible way to learn about your own incident.
- **Confusing "renewed" with "deployed."** Automation writes a fresh cert file to disk; a process holding an old file handle in memory, or a node that never picked up the reload, keeps serving the stale one — classic zero-downtime-reload gap that makes "but the cert says it renewed fine" a misleading postmortem statement.
- **Watching only leaf expiry, not intermediate expiry.** Dashboards built around leaf `notAfter` alone miss the case where an intermediate cert expires and takes down every leaf beneath it simultaneously.
- **Miscalibrating response scale.** Treating a single compromised leaf key like a root-level emergency wastes response capacity; treating a genuine intermediate compromise like routine key hygiene under-responds to something that needs wholesale revocation.

## Terms used

- **Build vs buy** — the decision of whether to run your own CA infrastructure, use a managed PKI vendor, or rely entirely on public CAs.
- **Managed PKI** — a vendor-operated private CA service (Venafi, AWS Private CA, Smallstep, Vault Cloud) where you get custom issuance without owning the signing infrastructure yourself.
- **CP/CPS** — Certificate Policy / Certification Practice Statement, the governing documents describing how a CA validates identity and protects its keys; required for audits and often for regulated environments.
- **Blast radius** — the set of certificates, services, or trust relationships affected by a given compromise; scoped by whether a leaf, intermediate, or root key was exposed.
- **Mass revocation** — publishing revocation status for many certificates at once via CRL/OCSP, typically in response to a compromise rather than routine expiry.
- **Key rotation** — generating new key material and reissuing certificates to replace old ones, as distinct from mere revocation (revocation says "don't trust this"; rotation makes the old key operationally irrelevant).
- **Game day / fire drill** — a scheduled, low-stakes rehearsal of an incident response procedure (e.g., mass rotation) run in staging before it's ever needed for real.
- **CT log (Certificate Transparency)** — public, append-only logs of every publicly-trusted certificate issued (RFC 6962); browsers require inclusion for public trust.
- **PQC (post-quantum cryptography)** — cryptographic algorithms (ML-KEM, ML-DSA) designed to resist attacks from sufficiently powerful quantum computers.
- **Harvest-now-decrypt-later** — the threat model where an adversary records encrypted traffic today intending to decrypt it once quantum computing matures.
- **Hybrid certificate** — a certificate carrying both a classical and a post-quantum signature/key-exchange parameter simultaneously, used during the PQC transition period.
- **HSM ceremony** — a formal, witnessed, logged procedure for generating or accessing a CA's private key material, typically used for root and sometimes intermediate keys.
- **Soft-fail / hard-fail revocation checking** — whether a client treats an unreachable or ambiguous revocation check as "proceed anyway" (soft-fail, common default) or "reject the connection" (hard-fail, stricter but riskier for availability).

## Going deeper

- [[./L05-expiry-and-rotation.md]] — the outage class this lesson's incident runbook is directly built on top of.
- [[./L06-revocation-crl-ocsp-stapling.md]] — why revocation alone is a soft control, referenced directly in the key-compromise section.
- [[./L07-acme-and-automation.md]] — the automation this lesson assumes exists, and assumes can fail.
- [[./L08-mtls-service-identity.md]] — the internal-mTLS use case driving the private-CA side of the build-vs-buy table.
- [[./L09-private-ca-hsms.md]] — root/intermediate separation and HSM ceremony detail that underpins the root-compromise escalation path here.
- `../incident-response/_index.md` — general incident command, communication, and postmortem discipline this lesson applies to the cert-specific case.
- `../threat-modeling/_index.md` — for reasoning systematically about blast radius and attacker capability when scoping a compromise.
- `../secrets-management/_index.md` — private keys are secrets; the detection and containment patterns here overlap heavily with general secret-leak response.
- `../supply-chain-security/_index.md` — code-signing key compromise (mentioned in the worked memo) is a supply-chain integrity problem as much as a PKI one.
- `../kubernetes/_index.md` — for the operational detail behind "thousands of ephemeral certs" and `cert-manager` patterns referenced in the build-vs-buy table.
- Real-world case studies worth reading in full: the 2011 DigiNotar compromise (a CA compromise that led to browsers permanently distrusting the CA — the canonical "intermediate/root compromise" horror story), and the 2017–2018 Symantec CA distrust (mis-issuance at scale leading to a phased browser distrust, illustrating what "ecosystem-wide check" actually looks like in practice via CT and browser policy).
- RFC 5280 (X.509), RFC 6962 (Certificate Transparency), and the CA/Browser Forum Baseline Requirements — the governing documents behind almost every judgment call in this lesson.
