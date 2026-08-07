# L09 — Encryption in Use and the Limits of the Model

## Intuition

Every rung before this one protected data while it was sitting still (at rest, [[./L03-encryption-at-rest.md|L03]]) or moving between two points (in transit, [[./L02-tls-in-transit.md|L02]]). Neither of those states describes the moment the data is actually useful. A record only earns its keep when some process reads it, joins it, scores it, or renders it on a screen — and that's the moment classical encryption has always had to step aside. You cannot run a SQL query, a fraud model, or a UI template against ciphertext with a normal CPU and a normal application. Somewhere, something has held the plaintext in RAM.

"Encryption in use" is the umbrella term for a set of techniques that try to shrink that exposed moment, instead of accepting it as a permanent hole in the model. Picture the three states as a document's life: at rest it's a locked filing cabinet, in transit it's inside an armored car, in use it's spread open on someone's desk. Nobody has ever built a lock for an open document being actively read — but two very different engineering bets try to get close: put the desk inside a vault only a verified, unmodified worker can enter (a trusted execution environment), or find a way to do the actual work through the envelope without opening it at all (homomorphic encryption).

Both are real technologies with real production deployments. Both are also two of the most over-marketed terms in security right now. The staff-level skill this lesson teaches isn't "know that TEEs and homomorphic encryption exist" — it's being able to look at a vendor's "we can never see your data" pitch and say precisely which attacker that claim defeats, which attacker it doesn't, and whether the juice is worth the squeeze compared to a boring control you already have.

## What's actually happening

**Confidential computing** is the industry umbrella term (coined and pushed by the Confidential Computing Consortium, a Linux Foundation project backed by Intel, AMD, Microsoft, Google, and others) for hardware-based techniques that keep data encrypted in memory while it is being computed on, and cryptographically prove to an outside verifier what code is running before any secret is handed to it.

**Trusted execution environments (TEEs)**, also called enclaves, are the mechanism. A TEE is a hardware-isolated region of a CPU where memory is encrypted with a key that never leaves the chip, and where even privileged software — the hypervisor, the host OS, a cloud provider's own admin tooling — cannot read or tamper with what's inside. Concrete implementations:

- **Intel SGX** (Software Guard Extensions) — application-level enclaves, small trusted code base, historically the most attacked (see Pitfalls).
- **AMD SEV-SNP** and **Intel TDX** — whole-VM confidential computing; the entire guest OS and app run encrypted, less code to port than SGX's "carve out just the sensitive part" model.
- **ARM TrustZone** — split into a "secure world" and "normal world," common in mobile and IoT.
- Cloud products built on these chips: AWS Nitro Enclaves, Azure confidential VMs, Google Confidential VMs/Confidential Space.

The mechanism that makes a TEE trustworthy to *you*, a party who doesn't control the machine, is **remote attestation**:

1. The enclave, at startup, produces a cryptographic measurement (a hash) of the exact code and configuration it loaded.
2. That measurement is signed by a key rooted in the chip vendor's hardware (Intel's or AMD's signing infrastructure) and sent to a verifier — you, or a policy service acting for you.
3. You compare the measurement against the value you expect for "the exact enclave image I audited and approved." If it matches, you release a decryption key to the enclave over a channel encrypted specifically to that enclave's attested identity.
4. Only then does the enclave decrypt data and compute.

What this genuinely defeats: a malicious or compromised cloud-provider insider, a compromised hypervisor, a compromised host OS reading process memory off a shared VM, and a malicious co-tenant on the same physical hardware. That is a real, meaningful attacker class — it is why banks running joint fraud-signal "clean rooms," healthcare orgs doing multi-institution model training, and cloud providers offering "we architecturally cannot see your workload" products all reach for this.

What it does **not** defeat:

- **Bugs in the code running inside the enclave.** A TEE protects the boundary, not the code quality inside it. SQL injection, a logic bug that returns more data than intended, a memory-safety bug — all still bugs, still exploitable, still leak plaintext, TEE or not.
- **Side-channel attacks.** SGX in particular has a rough public CVE history: Foreshadow/L1TF (2018) let attackers read enclave memory via a speculative-execution flaw; Plundervolt (2019) used voltage manipulation to corrupt enclave computation; multiple cache-timing and power-analysis attacks have recovered keys from supposedly isolated enclaves. Hardware isolation is a probabilistic, continually-patched guarantee, not an absolute one. (Intel has since pivoted much of its confidential-computing push from SGX toward TDX for this and adoption reasons.)
- **The attestation root of trust itself.** You are trusting the chip vendor's signing infrastructure, firmware update cadence, and disclosure practices. If the vendor's key or firmware is compromised, attestation can be forged.
- **Whatever happens after the enclave hands back a result.** If the enclave computes a risk score and returns it to your normal application code, the data is plaintext the instant it crosses the boundary back out. The enclave protected one hop, not the whole pipeline.

**Homomorphic encryption (HE)** takes a different bet: instead of trusting hardware to fence off plaintext, use encryption schemes where certain math operations performed *directly on ciphertext* produce a result that, once decrypted, equals the result of doing that operation on the plaintext. Nobody — not the cloud, not the CPU, not an attacker with root — ever sees plaintext, because plaintext is never materialized during the computation at all.

There's a real spectrum, and conflating the three is the single most common error non-cryptographers make:

- **Partially homomorphic encryption (PHE)** — supports exactly one operation, unlimited times. RSA is multiplicatively homomorphic; Paillier is additively homomorphic. Mature, fast, genuinely used in production (e.g., some private-tallying and voting systems use Paillier).
- **Somewhat homomorphic encryption (SHE)** — supports a limited number of mixed operations before noise in the ciphertext makes decryption fail.
- **Fully homomorphic encryption (FHE)** — supports arbitrary computation (any circuit, unlimited depth), made theoretically possible by Craig Gentry's 2009 breakthrough (lattice-based cryptography plus a technique called *bootstrapping* to refresh accumulated noise so computation can continue indefinitely).

FHE is the one that gets the breathless "compute on encrypted data, full stop" marketing, and it's also the one that is mostly impractical today, for concrete, quantifiable reasons:

- **Performance**: FHE operations run 1,000x to 1,000,000x slower than the plaintext equivalent, depending on the operation and library. A model inference that takes 5ms in plaintext can take seconds to minutes under FHE.
- **Ciphertext expansion**: encrypted values are dramatically larger than their plaintext counterparts — kilobytes to represent a single encrypted integer is normal.
- **Bootstrapping cost**: the noise-refresh operation needed for deep computation is itself extremely expensive and is the main bottleneck separating "somewhat" from "fully" homomorphic in practice.
- **Narrow operation fit**: only workloads expressible as circuits of additions and multiplications over integers or approximated reals map cleanly. Comparisons, branching, string operations, and anything with data-dependent control flow are awkward-to-impossible to express efficiently.

Where FHE shows up in real deployments today, it's narrow and specialized: private set intersection, some private genomic-matching research pilots, and constrained ML inference where a model has been specifically re-architected (often with polynomial approximations replacing non-linear activations) to fit the operation set — using libraries like Microsoft SEAL, OpenFHE, or Zama's Concrete/concrete-ml. Nobody runs a general-purpose application — a web app, a normal database — under FHE. It is not a drop-in replacement for "encrypt the column."

There's a third sibling worth knowing by name even though it's not this lesson's focus: **secure multiparty computation (MPC)**, which splits a computation across multiple parties such that no single party ever sees another's input, using cryptographic protocols (secret sharing, garbled circuits) rather than hardware or homomorphism. Also slow, also narrow, but used in production for things like threshold key signing and some private auction/benchmarking systems.

| | Trusted Execution Environment | Homomorphic Encryption (FHE) |
|---|---|---|
| Performance | Near-native CPU speed | 1,000x–1,000,000x slower |
| What you trust | Chip vendor, firmware, attestation, enclave code | Only the math (no hardware trust) |
| Operation coverage | Any code | Narrow: mostly +/× circuits |
| Production maturity | Real, deployed (clean rooms, confidential VMs) | Mostly research/pilot, narrow production niches |
| Main failure mode | Side-channels, attestation policy laxity | Impracticality forces silent fallback to plaintext |

**The decrypt-to-use limit of the whole model.** This is the point every lesson in this guide has been building toward, and it's worth stating plainly rather than letting it stay implicit: at every rung — rest ([[./L03-encryption-at-rest.md|L03]]), transit ([[./L02-tls-in-transit.md|L02]]), envelope encryption ([[./L04-envelope-encryption-and-kms.md|L04]]), field-level encryption ([[./L05-field-vs-storage-level.md|L05]]) — the underlying limit has been the same: an application that legitimately needs to *do something* with data must, at some point, hold usable plaintext (or, in the tokenization case from [[./L08-tokenization-and-minimization.md|L08]], a token that resolves to it on demand). Encryption in use does not repeal that limit. What it does is shrink the *where* and the *who* of that exposure:

- Without confidential computing, plaintext exists across the entire trusted computing base (TCB): app server, OS, hypervisor, and every human with admin access to any of those.
- With a TEE, plaintext exists only inside the attested enclave's memory — the TCB shrinks to "the chip vendor + the specific attested code," but it does not shrink to zero, and the moment a legitimate result leaves the enclave, plaintext exists in the ordinary world again.
- With true FHE, plaintext genuinely never exists anywhere in the computing system — the TCB shrinks to "the math is correctly implemented and the key holder who eventually decrypts the final answer." This is the only approach that removes the decrypt-to-use requirement entirely, and it's precisely why it's so impractical: doing *useful, general* work without ever touching plaintext is fundamentally, mathematically expensive.

So the honest one-sentence summary for a design review: **confidential computing shrinks the trusted computing base — it does not eliminate it.** Anyone pitching it as "zero trust, we literally cannot see your data" owes you a precise answer to "cannot see it under what attacker model, and what happens to the output the moment it leaves the enclave."

## The workflow

Use this sequence any time a proposal ("let's put this in an enclave," "let's homomorphically encrypt this field," "the vendor says their confidential computing offering means they can't see our data") lands on your desk.

1. **Name the actual attacker.** Not "attackers" in the abstract — a specific one: a malicious cloud-provider insider? a compromised hypervisor? your own over-privileged ops team? a subpoena compelling the provider to hand over data? a nation-state-level hardware attacker with physical chip access? a curious co-tenant on shared infrastructure? If you can't write the attacker down in one sentence, you cannot evaluate whether the proposed control matches them.
2. **Map the workload's real operations to what the tech can do.** Does the workload need arbitrary application logic (comparisons, branches, joins, string handling)? That's TEE territory, not FHE. Does it need only additions/multiplications over a bounded numeric range with no hardware trust allowed at all (e.g., a regulator explicitly forbids trusting any single vendor's silicon)? That's the narrow band where HE might actually apply — and even then, budget for the performance cost being a hard blocker.
3. **Identify the residual trust anchor.** For a TEE: the chip vendor's attestation infrastructure, firmware patch cadence, and — critically — whoever wrote and audited the code running inside the enclave. For HE: the correctness of the scheme's implementation and the party who eventually holds the decryption key for the final answer. Neither one gets you to "trust nobody."
4. **Price the complexity.** Attestation infrastructure and policy (who verifies measurements, how measurement updates are rolled out without breaking key release), enclave-compatible tooling and language restrictions (SGX in particular has historically required rewriting code against a constrained SDK), ciphertext size and latency budget for HE, ongoing patch/CVE monitoring for the specific hardware platform, and real vendor lock-in.
5. **Compare against the simpler control already available at a lower rung.** Envelope encryption with narrow IAM scoping ([[./L04-envelope-encryption-and-kms.md|L04]]), field-level encryption for the specific sensitive columns ([[./L05-field-vs-storage-level.md|L05]]), strict audit logging on every decrypt, and network segmentation often get you 90% of the practical risk reduction most orgs actually need, for a fraction of the engineering cost. Ask explicitly: does this workload's threat model require decrypt-time protection, or does "fewer humans and services can ever reach plaintext, and every access is logged" already close the gap?
6. **Decide, document, and set a revisit cadence.** Write down which attacker the chosen control defeats and which it doesn't — that sentence is the artifact for this lesson. This is a genuinely fast-moving space (SGX's CVE history alone means a decision made in 2022 deserves a fresh look in 2026), so put a revisit date on the calendar rather than treating the decision as permanent.

## Produce the artifact

The deliverable is a one-page honest assessment of one proposed "encryption in use" solution for a real (or realistic) workload at your org, structured as: workload, proposed control, attacker defeated, attacker not defeated, complexity added, verdict. Below is a worked example in that exact shape — pattern-match your own workload against it.

---

**Workload:** Third-party GPU cloud runs inference for a patient chest-X-ray triage model. The GPU cloud is not a HIPAA business associate we fully trust with raw imagery; we want inference to happen without the GPU provider's staff or infrastructure ever holding decrypted patient images.

**Proposed control:** Run the inference workload inside AWS Nitro Enclaves (or an Azure confidential VM using SEV-SNP), with the DEK for the image batch released only after remote attestation confirms the enclave is running our exact, signed inference container image.

**Attacker defeated:**
- A malicious or compromised employee at the GPU cloud provider reading VM memory or disk.
- A compromised hypervisor or host-level malware on the shared infrastructure.
- A co-tenant on the same physical hardware attempting a cross-VM memory read.

**Attacker NOT defeated:**
- A bug in *our own* inference container (e.g., an overly permissive logging statement that writes raw pixel data to a log line) — the enclave protects the boundary, not our code's mistakes inside it.
- A CPU-level side-channel attack against the specific SEV-SNP/Nitro hardware generation in use — our residual trust is AWS/AMD's firmware and disclosure practices, not "nobody."
- Anything after the inference result (a risk score) leaves the enclave and is written to our normal application database — that's back to being a plain [[./L04-envelope-encryption-and-kms.md|L04]]-style envelope-encryption problem, not an in-use problem.
- A subpoena served on us (not the GPU provider) compelling us to decrypt — attestation defeats an untrusted *infrastructure* operator, not a legally compelled *data owner*.

**Complexity added:** New attestation-verification service to build and operate (who checks the measurement, how do we roll out a patched container image without a window where key release is either blocked or insecure); enclave-compatible container tooling; ongoing monitoring of Nitro/SEV-SNP CVE advisories; vendor lock-in to whichever cloud's confidential-computing product we pick.

**Verdict:** Justified. The specific attacker we're defending against — an infrastructure provider we don't fully trust, handling regulated patient imagery — is exactly the attacker TEEs are good at. A simpler control (just encrypting the images at rest and in transit, per [[./L02-tls-in-transit.md|L02]] and [[./L03-encryption-at-rest.md|L03]]) does not address the "the GPU provider's own staff or hypervisor could read the image while inference is running" gap, because inference inherently requires decrypted pixels in GPU memory. This is the rare case where the added complexity buys a real, non-redundant risk reduction. We are explicit internally, however, that this does **not** mean "the GPU provider can never see our data" in an unqualified sense — it means a specific, named attacker is defeated, and we log and revisit the attestation policy quarterly given SGX/SEV-SNP's CVE history.

---

Write your own version of this five-section block for your actual workload. If you can't fill in "Attacker NOT defeated" with something concrete, you don't understand the control well enough to approve it yet.

## Pitfalls

- **Attestation theater.** Teams stand up an enclave, wire the application into it, and declare victory — but never actually enforce that key release is gated on a specific, audited measurement. If the policy is "release the key to any enclave with a valid vendor certificate" rather than "release the key only to *this exact, hash-pinned* code," the whole "we don't trust the host operator" story collapses back to "we trust whatever code anyone with cloud-console access chooses to run."
- **HE scope creep into silent plaintext fallback.** A team builds an HE prototype that handles the additions cleanly, then hits an operation the scheme doesn't support (a comparison, a lookup) and quietly decrypts "just for that one step, temporarily." That temporary step is where the entire "never materializes plaintext" guarantee dies, and it tends to happen exactly at the part of the pipeline nobody scrutinizes because "the rest of it is homomorphic."
- **Treating enclave code as automatically secure.** A TEE raises the wall around the room; it does not clean the room. SQL injection, path traversal, an overly chatty debug log, a dependency with a known CVE — all still live inside the enclave and still leak data, TEE or not. Code review and the rest of your security program don't get to relax because "it's in an enclave."
- **Ignoring the side-channel track record.** SGX specifically has a public history of Foreshadow/L1TF, Plundervolt, and multiple cache-timing recoveries of enclave secrets. Treat "hardware-isolated" as "hardware-isolated as of the last patch, with a nonzero and historically nontrivial chance of a new class of attack." Budget for monitoring vendor security advisories on whichever chip generation you deploy on, and don't assume last year's threat model still holds.
- **Marketing capture — unqualified "zero trust" claims.** Any vendor pitch that says "we architecturally cannot see your data" without naming the attacker model is worth pushing back on in the sales call. If the vendor can unilaterally update the enclave's code or attestation policy, or if key release doesn't require *your* organization's approval of the measurement, they retain more access than the pitch implies.
- **Sizing FHE for the wrong job.** Trying to homomorphically encrypt a workload with branching logic, string matching, or a deep, non-polynomial computation graph is a common way to burn a quarter discovering that the performance and expressiveness ceiling makes the whole approach a non-starter. Do the "map operations to what the scheme supports" step (workflow step 2) before any prototyping.
- **Skipping the boring alternative.** The most expensive version of this pitfall is spending months building a confidential-computing pipeline for a threat that a much cheaper control already solves — e.g., the real risk was an internal analyst with over-broad database access, and field-level encryption plus least-privilege IAM plus audit logging ([[./L04-envelope-encryption-and-kms.md|L04]], [[./L05-field-vs-storage-level.md|L05]], [[./L06-secrets-vs-keys.md|L06]]) would have closed that gap for a fraction of the engineering cost.
- **Forgetting the key-release policy is itself the trust boundary.** Even inside a well-built enclave model, some system has to decide when to hand the DEK over. A sloppy policy — trusting any enclave with a valid *vendor* certificate rather than a specific, pinned *application* measurement — silently reintroduces the exact trust you set out to remove.

## Terms used

- **Encryption in use** — protecting data while it is actively being computed on, as distinct from at rest or in transit.
- **Confidential computing** — the industry umbrella term for hardware-based encryption-in-use techniques and the ecosystem (Confidential Computing Consortium) built around them.
- **Trusted execution environment (TEE) / enclave** — a hardware-isolated region of a CPU where memory is encrypted and inaccessible even to privileged host software.
- **Remote attestation** — the process of a TEE proving, via a vendor-signed measurement, exactly what code it is running, before a verifier releases secrets to it.
- **Trusted computing base (TCB)** — the full set of hardware, software, and people that must be trusted for a security guarantee to hold; confidential computing shrinks it but does not zero it out.
- **SGX / SEV-SNP / TrustZone / TDX** — specific hardware TEE implementations from Intel, AMD, and ARM, each with different isolation granularity (application-level enclave vs. whole-VM) and different CVE histories.
- **Confidential VM** — a cloud VM product (Azure, GCP, AWS) built on a whole-VM TEE (SEV-SNP or TDX) so an entire guest OS runs memory-encrypted without app rewrites.
- **Homomorphic encryption (HE)** — encryption schemes allowing computation directly on ciphertext, producing a result that decrypts to the same answer as computing on plaintext.
- **Partially homomorphic (PHE)** — supports one operation type unlimited times (e.g., Paillier for addition).
- **Somewhat homomorphic (SHE)** — supports a limited number of mixed operations before noise breaks decryption.
- **Fully homomorphic (FHE)** — supports arbitrary computation via bootstrapping; theoretically unlimited, practically constrained by performance.
- **Bootstrapping** — the expensive HE operation that refreshes accumulated ciphertext noise so computation can continue past its natural depth limit.
- **Ciphertext expansion** — the (often large) increase in data size when plaintext is homomorphically encrypted.
- **Secure multiparty computation (MPC)** — cryptographic protocols letting multiple parties jointly compute a function without any party seeing another's input; a sibling to TEEs and HE, not covered in depth here.
- **Side-channel attack** — an attack that extracts secrets from indirect physical signals (cache timing, power draw, speculative execution) rather than breaking the cryptography or logic directly.
- **Clean room** — a shared computing environment (often TEE-based) where multiple parties contribute data for joint analysis without any party seeing another's raw inputs.

## Going deeper

- [[./L01-rest-transit-and-use.md|L01 — Where Data Actually Lives]] for the three-states frame this lesson completes.
- [[./L04-envelope-encryption-and-kms.md|L04 — Envelope Encryption and KMS]] for the key-release mechanics that attestation-gated key release builds on.
- [[./L06-secrets-vs-keys.md|L06 — Secrets vs Keys]] for why a key-release policy is a lifecycle decision, not a one-time setup.
- [[./L10-org-wide-data-protection-program.md|L10 — The Architect]] for where encryption-in-use fits (or more often, doesn't yet fit) into an org-wide control roadmap.
- `../threat-modeling/_index.md` for rigor on step 1 of the workflow — naming an attacker precisely instead of gesturing at "attackers."
- `../aws/_index.md` for AWS Nitro Enclaves specifics if your workload runs there.
- `../privacy-compliance-law/_index.md` for the regulatory angle on multi-party clean rooms and cross-border data-sharing use cases that motivate a lot of real confidential-computing adoption.
- Outside the corpus: the Confidential Computing Consortium's public whitepapers, Microsoft SEAL and Zama's Concrete/concrete-ml for hands-on FHE experimentation, and Intel's and AMD's public security advisories for the ongoing SGX/SEV-SNP CVE track record — worth checking on your revisit cadence, not just once at adoption time.
