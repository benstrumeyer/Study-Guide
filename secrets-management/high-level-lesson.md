# Secrets & Key Management — Keeping Credentials Out of Code

A secret is any value that grants access: a password, an API key, a token, a private key, a signing key, a database connection string. This entire discipline rests on one principle repeated at every level: **secrets are managed at the platform level, never written into code.** Code gets cloned, backed up, pasted into chat, screenshotted, and recorded forever in version-control history — a secret living inside it inherits all of that exposure. This lesson takes you from spotting a hardcoded credential, through environment variables and their limits, into dedicated secret managers, encryption at rest, identity-based access, rotation and dynamic credentials, CI/CD and containers, encrypted-in-git GitOps patterns, and finally to designing organization-wide leak detection and response. By the end you will be able to reason about — and build — a full-stack secrets architecture and explain why each layer exists. Each level depends on the one below it: this is a ladder, not a menu.

**How to use this lesson:** Read it top to bottom once for the full arc, then use it as a reference — ask to go deeper on any level's concepts, or to role-play a specific scenario (a leaked key, a rotation design, a GitOps setup) using the vocabulary and patterns below. Voice Q&A works best if you name the level number when you ask.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Recognize a hardcoded credential as dangerous and know the first principle: get it out of code |
| 2 | Beginner | Move secrets to environment variables + a gitignored `.env`, with a committed `.env.example` |
| 3 | Novice | Articulate exactly why env vars aren't enough (leaks, sprawl, no rotation/audit) |
| 4 | Novice | Use a dedicated secret manager as the source of truth: store, fetch, scope, audit |
| 5 | Intermediate | Explain envelope encryption and how a KMS protects secrets at rest |
| 6 | Intermediate | Replace stored credentials with workload identity — solve secret-zero |
| 7 | Advanced | Design rotation and dynamic, short-lived credentials without downtime |
| 8 | Advanced | Get secrets safely through CI/CD pipelines and containers |
| 9 | Expert | Resolve the GitOps tension with SOPS, Sealed Secrets, or External Secrets |
| 10 | Master | Architect org-wide prevention, detection, and leak-response as one system |

---

## Level 1 — What a Secret Is and Why Code Is the Worst Place for It

**Capability:** Name the categories of secret, explain why a hardcoded credential is dangerous even in a private repo, and spot one in review.

**Concepts in this level's cluster:** categories of secret (passwords, API keys, tokens, private keys, connection strings, signing keys); what "access" means; why a literal credential in source is dangerous even in a private repository; the permanence of version-control history; the surprising reach of source code; the first principle — get the value out of the code.

**Teaching:**

A secret is any value whose entire job is to prove you're allowed in. It works as proof only because the right parties are the only ones holding it. The instant a third party holds it — a `git clone`, a Slack paste, a CI log — the proof is compromised, regardless of intent. The main shapes you'll meet: **passwords** (shared secrets you and a system both know); **API keys** (opaque strings a service issues to identify a caller); **tokens** (bearer tokens work for whoever holds them — "bearer" means exactly that — plus session and refresh tokens); **private keys** (the secret half of an asymmetric pair, used in TLS, SSH, JWT signing — leak one and an attacker can impersonate you or decrypt your traffic); **connection strings** (host+port+db+user+password bundled into one string, dangerous because they package location and credential together); and **signing/webhook keys** (used to prove a payload's authenticity — leak one and an attacker forges legitimate-looking messages).

Code is a uniquely bad home for these because code is never static — it lives in motion. It's cloned to every teammate's laptop, backed up by forgotten sync tools, checked out by CI runners, baked into deployment artifacts that pile up in registries "just in case," pasted into Slack, screenshotted, and fed to AI coding assistants. Every one of those is a copy, and a hardcoded secret is in every copy, forever.

The most underestimated fact in this whole subject: **version-control history is permanent**. Deleting a line in a later commit does not remove it from history — every clone already has it, `git log -p` and `git show <sha>` retrieve it trivially. History rewrites (`git filter-repo`) only fix the canonical remote; every clone made before the rewrite still has the old history. The only correct response to a secret that ever touched a repo is to treat it as compromised and rotate it — not to scrub history and hope.

"Private repo" is a policy, not a guarantee — access controls are managed by humans who misconfigure visibility settings, over-broad tokens survive offboarding, and forks propagate the full history with their own separate ACLs. Exposure is a spectrum from "only in your head" through "in a gitignored local file" through "committed to a private repo" to "public and scraped by automated harvesters" — and any point above "only the authorized service can read it" is a live problem.

This all resolves into one principle that runs through the entire ladder: **code should reference a secret by name, never contain it by value.** The application knows the name of what it needs; it never contains the literal.

**Prove it:** Take a program with a hardcoded credential, write a one-paragraph "travel map" of everywhere that value has already gone (history, clones, CI, backups), and capture a "before" snapshot you'll fix at Level 2.

---

## Level 2 — Environment Variables and the .env File

**Capability:** Read a credential from the environment at runtime, gitignore your local `.env`, and ship a keys-only `.env.example`.

**Concepts in this level's cluster:** reading a secret from a process environment variable at runtime; the local `.env` file as a convenience; adding `.env` to `.gitignore`; the committed `.env.example` with keys but no values; twelve-factor "config in the environment"; why this is a real improvement but only a starting point.

**Teaching:**

The process environment is a flat key-value map of strings the OS hands every process at launch — accessed via `os.environ` (Python), `process.env` (Node), `os.Getenv()` (Go). "At runtime" is precise: the source file contains only the key name, never the value; the value arrives from outside when the lookup executes. Prefer a **hard lookup** that raises/crashes if the key is missing over a soft lookup that silently returns `None` — a missing secret at startup should fail loudly and immediately, not surface as a confusing bug three layers deep.

In local development, a `.env` file — plain `KEY=value` lines — is read by a loader library (`python-dotenv`, `dotenv`, `godotenv`) at startup and populates the environment for you, so you're not manually exporting variables in every new terminal tab. Crucially, in production you don't need this file at all: a real injector (your cloud platform, container orchestrator, or CI system) populates the environment before your app starts.

The one line that undoes everything if skipped: **add `.env` to `.gitignore`** before it ever holds a real value. If `.env` was ever committed — even once, even years ago — `git log --all -- .env` will still show it, and the credential must be treated as compromised and rotated; `.gitignore` only stops future tracking, it has no retroactive effect, and `git rm --cached` only removes it going forward, not from history.

To keep new developers unstuck, commit **`.env.example`** — same key names, blank or obviously-fake placeholder values, safe to treat as a public document. Keep it in sync with real `.env` changes in the same PR; a stale example file is a documentation bug.

This whole pattern is the concrete implementation of the **twelve-factor app**'s Factor III ("Config: store config in the environment") — its litmus test is "could you open-source this codebase right now without compromising any credential?" Env vars from a gitignored `.env` pass that test. But see this clearly as one point on a spectrum: hardcoded literal (worst) → env var from local `.env` (real improvement, plaintext on disk, no rotation, no audit, informally shared) → env var from a real platform injector (slightly better, still no audit/rotation) → fetched at runtime from a secret manager (Levels 4+). This rung is a floor, not a ceiling.

**Prove it:** Refactor the Level-1 program to read its credential via a hard environment lookup, supply it through a gitignored `.env`, commit a matching `.env.example`, and confirm with `git status` that the real values never appear as trackable.

---

## Level 3 — Why Environment Variables Aren't Enough

**Capability:** Enumerate every concrete leak path of the env-var approach and explain why "we use environment variables" is not a security posture.

**Concepts in this level's cluster:** env vars visible across the process tree and via `/proc`, crash dumps, and debuggers; secrets leaking into logs and error reporters; no rotation; no audit trail; manual copying to many places with no source of truth; the committed-`.env` accident; the gap between "out of the diff" and "actually protected."

**Teaching:**

Env vars solve exactly one problem — "not in the diff" — and leave every other exposure open, because the model has no concept of confidentiality beyond that. **Child processes inherit the full parent environment by default**, so every subprocess your app spawns (a shell command, a migration tool, a background worker) sees every secret the parent holds — including its own possibly-verbose logging. On Linux, **`/proc/<pid>/environ`** exposes a running process's environment as a readable file to anything sharing its UID — on a multi-tenant host or a shared-UID container setup, that's a leak with no network activity at all. **Debuggers, core dumps, and crash dumps** capture full memory snapshots including the environment block; a crash-dump-to-disk policy you never thought about is a secrets-on-disk policy you never chose.

The subtlest and most common real-world leak: **error reporters and log aggregators** (Sentry, Datadog, structured loggers, APM tracers) routinely serialize "the full application state" on an unhandled exception — which means your database password gets shipped to a third-party dashboard the moment something breaks, and it sits there for the platform's full retention window (often 90 days), visible to everyone with dashboard access, including departed contractors. Masking rules help but are a safety net, not a fix — they must be configured per-integration, kept current as new secrets are added, and they only cover the platforms you thought to configure.

**Secret sprawl** is the natural steady state: the same value ends up hand-copied into a dozen `.env` files, a CI settings page, a deploy script, and a Slack DM from eighteen months ago — with no single source of truth and no way to know if you found every copy when it's time to change it. This absence of a source of truth compounds into two properties that env vars simply cannot provide: **rotation** (there's no mechanism for "this expires in 30 days" — replacing a value means manually finding and updating every copy, so it tends to happen only after an incident forces it) and **audit** (there's no ledger of who read what when — a post-incident investigation into "who touched this" always dead-ends at "we don't know").

Finally, the **committed-`.env` accident**: one wrong glob pattern, one `git add .` before the ignore rule lands, one scaffolding tool overwriting your `.gitignore` — and the file that was supposed to be the safe local copy is now in permanent git history. This isn't a story about careless developers; it's a story about a workflow that requires zero mistakes forever. Secret scanners and pre-commit hooks are a mitigation layer, not a fix for the underlying fragility — they match known patterns and miss custom-shaped credentials.

The honest inventory: env vars achieve "out of the diff." They achieve none of confidentiality-at-rest, confidentiality-at-runtime, access control, audit, rotation, or a source of truth. All of those require infrastructure env vars don't have — a central server that owns the value, logs every read, and can invalidate and reissue. That's a secret manager.

**Prove it:** Write a one-page threat list for a Level-2 setup: every concrete leak path (logs, `/proc`, crash dumps, sprawl, accidental commit) and an explicit note that rotation, audit, and access control are all absent.

---

## Level 4 — The Secret Manager as Source of Truth

**Capability:** Store a secret in a dedicated manager, scope one identity's read access to it, fetch it at runtime, and confirm the read in an audit log.

**Concepts in this level's cluster:** dedicated secret managers — cloud (AWS Secrets Manager, GCP Secret Manager, Azure Key Vault) and self-hosted (HashiCorp Vault); storing a secret and reading it back via SDK/CLI; central storage, access control, audit log, versioning; fetching at runtime instead of baking in; the manager as the single source of truth.

**Teaching:**

A secret manager is a purpose-built service whose entire job is being the one authoritative home for credentials — think bank vault with a teller and a ledger, versus cash loose in a drawer. **Cloud-managed** options (AWS Secrets Manager, GCP Secret Manager, Azure Key Vault) integrate tightly with their cloud's own IAM system, which matters enormously once you reach Level 6; they cost nothing to operate beyond usage. **Self-hosted** HashiCorp Vault trades operational burden for cloud-agnosticism and richer backends (including the dynamic-secret generation you'll meet at Level 7). Every manager in both families shares the same shape: a central store, an authentication layer, an access-policy engine, and an audit log — that shape is the point, not any particular vendor's feature list.

The manager fixes, concretely, each failure Level 3 named. **Single source of truth**: the canonical value lives in the manager; anything a running process holds is an ephemeral fetched copy. **Fine-grained access control**: instead of "any code in this process can read any env var," a policy says identity X may read secret Y and nothing else. **Audit log**: every read, write, and failed attempt is timestamped and attributed — the ledger that answers "who touched this, and when?" **Version history**: previous values are retained, so a bad rotation can be rolled back in one operation instead of reconstructed from memory at 11pm on a Friday.

The conceptual shift is **"fetch, don't bake."** With env vars, the value arrives before your code runs — an orchestrator injects it and the app just finds it waiting. With a secret manager, the application actively calls the manager's API at startup, presents its identity, and receives the value only if authorized — meaning misconfiguration surfaces immediately as a failed fetch, not silently as a bad connection later.

This is the **hinge** of the whole ladder: almost everything from Level 5 onward — envelope encryption, identity-based access, rotation, CI/CD injection, GitOps patterns — only works cleanly because there is now one canonical place to do it. Rotation, revocation, and audit stop being multi-day archaeological expeditions across seventeen `.env` files and become single operations in one system.

Be honest about what Level 4 does *not* yet solve: the application still needs *something* to authenticate to the manager itself. Often that's a static access token injected as an env var — you've moved the problem one level up, not eliminated it. This is the **secret-zero problem**, and it's the reason Level 4 is not the final rung; Level 6 resolves it with workload identity. For now, a short-lived, tightly scoped manager-access token is vastly better than the alternative, because every other property — audit, rotation, scoping, versioning — is now in place.

**Prove it:** Store a Level-3 credential in a secret manager (cloud or local Vault), grant exactly one identity read access to just that secret, update the app to fetch it at startup via SDK/CLI, and confirm the read in the manager's audit log.

---

## Level 5 — Encryption at Rest and Envelope Encryption

**Capability:** Explain how a secret manager actually protects stored values, using envelope encryption, and reason about what a stolen ciphertext is worth to an attacker.

**Concepts in this level's cluster:** encryption at rest; the key management service (KMS); envelope encryption — data key encrypts the secret, key-encryption key (in the KMS) encrypts the data key; the master key never leaving the KMS boundary; cheap master-key rotation; why ciphertext access is useless without decrypt permission; how this underpins managed stores and disk/DB encryption.

**Teaching:**

"Encryption at rest" means the bits on disk are ciphertext, not plaintext — but that immediately raises the turtles-all-the-way-down question: where does the key that encrypted it live? If it's on the same disk, an attacker who gets the disk gets both. The hard boundary that ends the regress is the **KMS (Key Management Service)**: hardened infrastructure whose whole job is to hold certain keys and perform encrypt/decrypt operations with them without ever exposing the raw key material — not to admins, not to support staff, not via any "download this key" API. It will use the key on your behalf, given authorization, but never show it to you.

A single master key encrypting everything directly is brittle for two reasons: rotating it means decrypting and re-encrypting *everything*, which at scale is a multi-hour operation with real blast radius; and the key must be present wherever decryption happens, so every consumer server becomes a potential exfiltration point. **Envelope encryption** solves both by never letting the master key touch the actual secret data — it only ever touches a much smaller **data key**. The chain: the secret is encrypted by a randomly generated **data key** (typically AES-256); that data key is itself encrypted by the **key-encryption key (KEK)**, aka the master key, which lives inside the KMS; both ciphertexts (the encrypted secret and the encrypted data key) are stored together, meaningless without the KMS's cooperation. To decrypt: send the encrypted data key to the KMS, which checks identity/policy, logs the call, and returns the plaintext data key in memory only — never persisted — which is then used once to decrypt the secret and discarded.

This buys two payoffs. **Cheap rotation**: rotating the master key means re-encrypting only the small data keys (hundreds of bytes each), not the bulk secret data — seconds instead of hours, which is exactly what makes routine rotation practical enough to actually happen. **Worthless stolen ciphertext**: an attacker who exfiltrates your entire storage backend gets secret ciphertexts and encrypted data keys — both cryptographically useless without a successful, access-controlled KMS decrypt call that their identity will fail. Storage compromise and key-management compromise must happen *independently and simultaneously* for any plaintext to leak.

This pattern is universal once you know to look for it: managed secret stores (AWS/GCP/Azure) all use it internally; full-disk encryption (LUKS, FileVault, BitLocker) encrypts a volume key with a passphrase-derived KEK; transparent database encryption wraps a tablespace key with an external master key; S3 SSE-KMS gives each object its own data key wrapped by a designated KMS key. Once you can locate the data key, the KEK, and the KMS boundary in any of these, you can read any vendor's encryption docs without confusion.

Two important non-substitutions to hold onto: encryption at rest is not access control (it protects against storage exfiltration, not against an authorized-looking application call requesting secrets it shouldn't have — you need both) and encryption in transit (TLS) is not encryption at rest (they protect against completely different threats and are fully independent — a secret can be safe on the wire and unsafe on disk, or vice versa).

**Prove it:** Draw the envelope-encryption chain for a secret in your chosen store (secret → data key → encrypted data key → KMS master key that never leaves), then write the paragraph explaining exactly what an attacker who steals only the ciphertext actually possesses.

---

## Level 6 — Identity-Based Access, Not Stored Credentials

**Capability:** Attach a workload identity to a running service, scope a least-privilege policy to exactly one secret, and remove every stored credential the app used to reach the manager.

**Concepts in this level's cluster:** workload identity — IAM roles, service accounts, Kubernetes service accounts, instance/managed identities; the app authenticating *as* an identity with no stored long-lived credential; least-privilege policy (this identity reads only these secrets); why eliminating the credential beats protecting it; the bootstrapping/"secret-zero" problem.

**Teaching:**

Level 4 left a quietly circular problem: to read a secret from the manager, the app needs a credential — so where does *that* credential live? If it's another stored key, you've renamed the **secret-zero (bootstrapping) problem**, not solved it. The resolution is **identity-based access**: the platform the workload runs on issues it an identity, and it authenticates *as* that identity with no long-lived secret ever stored. Concretely: a cloud VM's metadata service exposes a temporary-credential endpoint and hands your app a token valid for roughly an hour, signed by the platform's own CA; a serverless function inherits an execution role injected before your code runs; a Kubernetes pod gets a projected service-account token bound to its own lifetime, verified by the manager against the cluster's OIDC issuer; an Azure managed identity has its entire credential lifecycle — including rotation — handled by the platform, invisibly.

Why this actually works: your code runs on hardware the platform controls, and that hardware can cryptographically attest to what's running on it (via a TPM or equivalent). The token the metadata endpoint issues isn't a random string — it's a signed assertion the platform is vouching for. Your app inherits trust from its execution environment instead of proving identity by presenting something it knows. A known secret can be copied and reused elsewhere; an identity grounded in the execution environment can't be exfiltrated without exfiltrating the whole environment.

**Least privilege at the policy level** is the other half: the identity is meaningless without a policy narrowly stating what it can do — "this service account may call `GetSecretValue` on exactly this one secret path," never a wildcard across a namespace. This matters because a compromised workload — through a web vulnerability, a backdoored dependency, an insider — can only reach what its policy allows, even if fully owned. Blast radius is contained by architecture, not by hoping the workload stays uncompromised. Writing the narrow policy takes a few extra minutes; resist the wildcard shortcut.

The deeper philosophical move here: **eliminating a credential beats protecting one.** Protection is downstream of the exposure existing at all — encrypt it, rotate it, audit it, alert on it. Elimination asks whether the credential needs to exist as something-a-process-can-read in the first place. If there's no long-lived credential anywhere, there's nothing to leak; an attacker who compromises your filesystem finds an already-expired platform token, or nothing.

This closes the loop opened at Level 4: the manager holds secrets encrypted (Level 5), decryptable only via KMS permission, and now *that* permission itself is granted to a platform-issued identity rather than a stored key. There is no secret-zero left in the chain.

**Prove it:** Attach a workload identity (IAM role, service account, or managed identity) to your running service, write a least-privilege policy granting read on exactly one secret, and remove every stored credential the app previously used to reach the manager — prove it authenticates with nothing long-lived on disk.

---

## Level 7 — Rotation and Dynamic, Short-Lived Credentials

**Capability:** Design credentials that change — either scheduled rotation with zero downtime, or fully dynamic on-demand generation.

**Concepts in this level's cluster:** static-secret rotation (value replaced on schedule, consumers re-fetch) vs dynamic secrets (store generates a fresh short-lived credential per request, revoked at lease end); rotation without downtime (overlapping validity, two-phase rotate-then-retire); blast radius as a function of credential lifetime; choosing which credentials should be dynamic vs rotated-static.

**Teaching:**

A credential's danger scales with **lifetime × spread**. A credential valid for fifteen minutes, used by one process, never logged, is a near-zero blast radius even if captured. A credential valid for years, copied into a dozen CI configs and forgotten Slack messages, is an enormous one — and rotation attacks the lifetime dimension specifically (spread is addressed by access control and audit).

**Rotated-static secrets** stay conventional in form (a password, an API key) but are replaced on a schedule or event. The manager creates version N+1; consumers that fetch at runtime naturally pick it up, but consumers that cached version N at startup keep using it until they restart or re-fetch — which is exactly why runtime fetching (Level 4) is a prerequisite for rotation to work at all. The **overlap window** is the deliberate period where both old and new values are simultaneously valid, giving cached consumers time to catch up. The **two-phase rotate-then-retire** pattern makes this explicit: Phase 1 creates the new value and switches consumers over, waiting out the overlap; Phase 2, only after confirming no legitimate traffic still uses the old value, revokes it. Collapsing these into one step — changing the backing password and deleting the old manager entry simultaneously — is the single most common cause of rotation-induced outages, because consumers mid-connection or holding pooled connections don't re-fetch until something forces them to.

**Dynamic secrets** are qualitatively different: instead of storing and periodically replacing a static value, the manager acts as a broker that mints a brand-new credential per request and automatically revokes it at lease end. The canonical case: instead of one shared database password, the manager creates a fresh, uniquely-named database user with a **lease** — say twenty minutes — and drops that user when the lease expires, with no human intervention. If an attacker captures it from a memory dump, they have a window measured in minutes before it self-destructs, and because each instance/request gets its own credential, one leak doesn't expose others. **Revocation** is what makes this credible — the manager needs actual authority in the backing system (a privileged DB account that can drop users, or API authority to call a provider's revoke endpoint) or the whole model is theater.

Combine dynamic short lifetimes with the least-privilege scoping from Level 6 and blast radius genuinely collapses — a fifteen-minute credential with narrow permissions is qualitatively different risk than a two-year credential with broad access, even though both can technically do damage inside their window.

The judgment call: **which credentials can be dynamic?** Relational databases and cloud provider temporary credentials (an STS-style mechanism) usually can, because the backing system exposes programmatic create/revoke. Third-party SaaS API keys (Stripe, Twilio, GitHub) usually can't — you don't control issuance, so these stay rotated-static, automated as far as the provider's API allows. Signing/encryption keys are a special case that often stay long-lived by design because rotating them means re-signing or re-encrypting existing data.

**Prove it:** Take one credential and make it short-lived — either configure dynamic generation with a short lease, or implement two-phase rotate-then-retire with an overlap window — then demonstrate the rotation or lease expiry causing zero failed requests.

---

## Level 8 — Secrets in CI/CD and Containers

**Capability:** Move a secret through an entire build-and-deploy pipeline without it ever landing in CI config, an image layer, or an inspectable env var.

**Concepts in this level's cluster:** injecting secrets at deploy time from a manager rather than storing in CI config; OIDC federation (pipeline exchanges a short-lived signed token for cloud credentials, no stored key); the container traps — `--build-arg`/`COPY` baking a secret permanently into an image layer; env-var secrets visible in `docker inspect` and `/proc`; build-time secret mounts vs runtime injection; keeping secrets out of image history.

**Teaching:**

The pipeline is a high-traffic, low-scrutiny handoff — secrets *must* pass through it but few people watch closely. The default instinct is to paste every credential into the CI platform's "secrets" settings page. That's a real improvement over hardcoding, but it accumulates **sprawl** (every repo × every environment is a separate copy to track and rotate), **persistence** (a value added in 2019 with no expiry, possibly still there, possibly leaked into a debug-mode build log with months of retention), and an **audit gap** (most CI platforms can't tell you which builds actually read which secrets). The fix: store secrets in the real manager, and let CI hold only what's needed to authenticate to *that* — ideally nothing durable at all.

**OIDC federation** eliminates even that bootstrap credential. When a CI job starts, the platform's OIDC provider mints a signed JWT asserting claims about the job — repo, branch, environment. The job presents that token to a cloud provider, which verifies the signature against the CI platform's published keys and, if the claims match a configured trust relationship, issues short-lived cloud credentials (an hour or so) — then they expire on their own. Nothing durable ever lived in CI settings; there's no key to steal, because the pipeline's identity *is* the credential. This is Level 6's secret-zero fix applied to the CI context. Scope the trust conditions tightly — "any GitHub Actions job anywhere" is a catastrophically broad trust relationship; "only `main` branch of `acme/payments-api` deploying to `production`" is the correct shape.

Containers introduce their own sharp, easy-to-miss traps. A Docker image is a stack of immutable layers, one per `RUN`/`COPY`/`ADD` instruction. **`--build-arg`** passed a secret is stored in the image's metadata and visible forever via `docker history --no-trunc`, regardless of whether the app ever uses it at runtime. **`COPY`-ing a credentials file** and deleting it in a later `RUN` doesn't help — the layer where the file existed still exists underneath, extractable from the tarball, exactly like git history. **`ENV SECRET=value`** in a Dockerfile is possibly worse because it also affects every running container: visible in `docker inspect`, visible in `/proc/1/environ` inside the container. The correct tool for build-time needs is the **build-time secret mount** (Docker BuildKit's `RUN --mount=type=secret`) — the secret exists as a tmpfs file only for the duration of that one instruction, never written to a layer, invisible to `docker history`.

For runtime secrets, `docker run -e SECRET=value` is the equivalent trap: visible in full via `docker inspect` to anyone with Docker socket access, and readable inside the container via `/proc/1/environ` by any process sharing that namespace. The correct model is **runtime injection from the orchestrator or manager** — the app fetches its own secrets at startup, or the orchestrator mounts them as files in a non-persisted volume (Kubernetes Secret volume mounts, or better, a secret-manager CSI driver / sidecar that never even copies the value into etcd).

**Prove it:** Configure a pipeline to deploy a containerized app where the cloud credential comes from OIDC (no stored key in CI) and the runtime secret is injected at deploy time, then prove the built image's `docker history` and `docker inspect` output contain no secret.

---

## Level 9 — Secrets in GitOps: SOPS, Sealed Secrets, and Encrypted-in-Repo

**Capability:** Resolve the tension between "declare everything in git" and "no plaintext secrets in git," choosing deliberately among three real patterns.

**Concepts in this level's cluster:** the GitOps tension — declare everything in git, but no plaintext secrets in git; SOPS (encrypt only the values in YAML/JSON, backed by KMS or age); Sealed Secrets (public-key encrypt, in-cluster controller holds the private key to decrypt); the External Secrets pattern (cluster pulls from a real manager at runtime, nothing secret in git); key-custody and disaster-recovery tradeoffs; choosing deliberately.

**Teaching:**

GitOps wants the entire desired state of a system, reconciled automatically from a git repository by a controller (Flux, ArgoCD) — powerful, because you get review-via-PR and full audit history for free. But a raw Kubernetes `Secret` is just base64-encoded YAML — base64 is *encoding*, not encryption, decodable in seconds — so committing it is identical to committing the plaintext, and git history's permanence (Level 1) makes that catastrophic. Three deliberately different strategies resolve the tension.

**SOPS** (Secrets OPerationS, Mozilla) encrypts only the *values* in a structured file, leaving keys and structure readable. A diff still shows *that* `password` changed even though you can't read the new value — this preserves meaningful code review. It's backed by a KMS (AWS/GCP/Azure) or by **age**, a modern, simple asymmetric file-encryption format. Under the hood it's envelope encryption again: a data key encrypts the value, a KEK held by your KMS or age key encrypts the data key. Flux has native SOPS decryption support at apply time using whatever key the controller can reach (typically workload identity for KMS-backed setups). The one absolute rule: the private key or KMS access must never itself land in git — the entire model collapses if it does.

**Sealed Secrets** (Bitnami) uses asymmetric public-key encryption: anyone can encrypt a secret using the cluster's public key into a committable `SealedSecret` resource; only the in-cluster **sealing controller**, holding the matching private key, can decrypt it back into a real Kubernetes `Secret` at apply time. SealedSecrets are scoped by default to a specific namespace and name, so a leaked ciphertext can't be replayed into a different environment. The sharp edge: the controller's private key is the single point of recovery — lose the cluster without a backed-up controller key, and every SealedSecret in the repo becomes permanently unrecoverable ciphertext, forcing a manual re-seal of everything from original plaintext (if you even still have it).

**External Secrets** (ESO) sidesteps in-git ciphertext entirely: manifests contain no secret material at all, only a pointer — "fetch key `prod/db/credentials` from this ClusterSecretStore" — and an in-cluster controller does the actual fetch from a real manager (Vault, cloud manager) at runtime, using workload identity (Level 6) for its own authentication. Git stays genuinely clean. The tradeoff is a reintroduced runtime dependency: if the secret manager is unreachable during a fresh deploy or cluster bootstrap, the sync fails (though already-running pods keep their last-fetched cached value).

Custody and disaster-recovery profiles differ sharply: with **SOPS on KMS**, recovery is as durable as your KMS (often multi-region) — rebuild a cluster with the right permissions and everything decrypts immediately; with age-backed SOPS, losing the age key means re-encrypting everything with a new one. With **Sealed Secrets**, the controller key is cluster-bound — good for isolation, painful for multi-cluster sharing or failover, and *mandatory* to back up outside the cluster or disaster recovery is a manual, error-prone rebuild. With **External Secrets**, there's no key to lose in git at all; DR means provisioning correct IAM bindings and letting the controller re-fetch — the cleanest DR story, paid for with a hard runtime dependency.

Choose based on threat model (who has repo read access?), multi-cluster complexity (Sealed Secrets' cluster-bound keys scale poorly across many clusters; SOPS with per-cluster keys or ESO with per-cluster IAM scale better), operational maturity around running a real secret manager, and whether air-gapped/rapid-rebuild-from-git-alone is a hard requirement (only the encrypted-in-git approaches support that; ESO cannot bootstrap without reaching the manager). Many mature teams run a deliberate hybrid: Sealed Secrets or SOPS just for the ESO controller's own bootstrap credential, External Secrets for everything else.

**Prove it:** Take a deployment manifest with a plaintext secret and implement two of the three patterns (e.g., SOPS-encrypt the values, then convert to External Secrets), and write a short comparison of their key-custody and disaster-recovery tradeoffs.

---

## Level 10 — The Architect: Org-Wide Secret Hygiene and Leak Response

**Capability:** Design secret management as an organizational system spanning prevention, detection, and response — and teach it well enough that it outlasts any one person's attention.

**Concepts in this level's cluster:** automated leak detection (pre-commit scanning, push protection, history scanning, runtime canary tokens); the incident runbook (any leaked credential is compromised — revoke and rotate first, investigate second); the org identity-and-rotation strategy (what's dynamic, what's rotated-static, maximum credential lifetime); root-key custody (break-glass, separation of duties); audit/compliance; teaching and driving the platform-not-code principle; knowing tools' qualitative limits.

**Teaching:**

At org scale, secret management becomes a public-health system: **prevention** (sanitation), **detection** (surveillance), and a rehearsed **response** (outbreak plan) — not a per-app afterthought. Optimizing only one pillar leaves the whole system fragile: prevention-only orgs have no idea what leaked through a gap; detection-only orgs drown in alerts they can't respond to fast enough; response-only orgs discover in a crisis that the runbook lived only in one person's head.

**Prevention** is the platform-not-code principle made mandatory, not optional — identity-based access (Level 6), the secret manager as the sole source of truth (Level 4), and short-lived credentials (Level 7) as *defaults*. This requires inverting the effort gradient: the platform-backed path must be the *easy* path, or engineers under deadline pressure will reach for the string literal. That takes real platform investment — workload identity wired up for every compute tier, OIDC federation for every CI provider, and an ongoing migration plan retiring legacy stored credentials.

**Detection is layered**, because no single mechanism catches everything. **Pre-commit hooks** run client-side and give instant feedback, but are bypassable and not universally installed. **Push protection** runs server-side at the git host and rejects a push containing a detected pattern — this is the real security boundary, not the pre-commit hook, because it's outside the developer's control. **History scanning** periodically sweeps the entire commit history (all branches, all tags) to catch anything that predates your other controls or slipped through a bypass — triage requires human judgment on each finding. **Canary tokens** are qualitatively different: a deliberately planted, monitored fake credential with no legitimate use, whose only job is to alert the instant anyone touches it — valuable for backups, archives, and old snapshots that no active control watches.

The **incident runbook** rests on one non-negotiable rule, stated first because hesitation is the actual danger: **a credential that may have leaked is compromised — revoke and rotate first, investigate second.** The cost asymmetry is stark: rotating a credential that turned out fine costs minutes; hesitating on one that was actually compromised costs a breach. Structure the runbook in phases — **Phase 1 (acute, target under fifteen minutes):** triage, revoke, rotate, verify, notify — this is a fire evacuation, not an investigation. **Phase 2 (assessment, within 24 hours):** pull the audit log, look for access outside the expected pattern, assess blast radius. **Phase 3 (root cause, within 72 hours):** determine how it actually leaked and fix the systemic gap. **Phase 4:** blameless post-incident review that updates the runbook itself.

Underneath incident response sits the **rotation-and-lifetime policy substrate**: every credential class categorized as dynamic (implicit expiry, no manual rotation needed — the target state wherever technically feasible), rotated-static (a defined maximum lifetime, ideally automated, ninety days as a common baseline), or emergency-rotation (systems where rotation is slow or hard, requiring a tested, pre-staged procedure). The policy must also cover offboarding — a human-owned credential must be rotated or transferred *before* offboarding completes, or it's an incident waiting to happen.

**Root-key custody** governs the master keys everything else depends on — KMS master keys, Vault root tokens, HSM recovery keys. **Separation of duties** (M-of-N / threshold authorization, e.g. Shamir Secret Sharing) ensures no single compromised or malicious person can unilaterally access and exfiltrate via a root credential. **Break-glass procedures** provide a documented, audited emergency path for when normal access has failed (a sealed cluster, an outage) — physical, tamper-evident storage for the most sensitive break-glass material is not paranoia. **Backup and recovery** must be tested, not just filed — a fragment you've never actually retrieved in a drill is not a backup you can trust.

**Audit and compliance** should be a byproduct of a well-built system, not a separate effort bolted on before a review: if every secret lives in the manager with a policy and an audit log, "who accessed this in the last 30 days" is an export, not an investigation. But compliance specifics (SOC 2, PCI-DSS, HIPAA, ISO 27001) vary by standard and revision — verify against the current standard, not a remembered summary.

The architect also holds a discipline about **knowing where their own knowledge expires**: detection patterns, default-on features, and deprecated auth methods shift faster than practitioner memory. Verify current vendor documentation — not a blog post, not a two-year-old conference talk — before betting an org's architecture on a specific remembered tool behavior, especially when advising other teams who won't independently verify what you told them with confidence.

The crowning skill is **teaching the whole ladder** so the system runs correctly without the architect in the room — getting a developer in their first week to reach for the secret manager not because a linter blocked the alternative, but because they understand, instinctively, that code is a terrible home for a secret. A one-page brief that a developer who's never seen it can read and immediately act on is the concrete artifact of that teaching.

**Prove it:** Produce an org-level plan: wire up pre-commit/push-protection/history scanning on a repo, write the revoke-and-rotate-first runbook, define the rotation-and-lifetime policy and root-key custody model, and write a one-page brief teaching platform-not-code to a team.

---

## Glossary

- **`/proc`**: Linux virtual filesystem exposing live process info, including a process's environment via `/proc/<pid>/environ`, readable by anything sharing its UID.
- **`.env` file**: Local-dev-only plaintext `KEY=VALUE` file loaded into the process environment at startup. Must be gitignored, never a production mechanism.
- **`.env.example`**: Committed, keys-only template of `.env` with placeholder values — setup documentation, never real secrets.
- **`.gitignore`**: Tells git which paths to never track. Has no retroactive effect on already-committed files.
- **Access control / access policy**: Rules governing which identities may perform which operations on which resources; formalized as a policy document (IAM policy, Vault policy).
- **age**: Modern, simple asymmetric file-encryption tool; a common SOPS backend and PGP replacement.
- **API key**: Long opaque string a service issues to identify/authorize a caller.
- **Audit log / audit trail**: Append-only, tamper-evident record of who did what and when; the primary tool for post-incident investigation and compliance evidence.
- **AWS Secrets Manager / GCP Secret Manager / Azure Key Vault**: The three major cloud-managed secret stores, each backed by their cloud's own KMS and IAM.
- **Bearer token**: Credential usable by whoever holds it, no further proof required.
- **Blast radius**: Scope of damage if a given secret is compromised — a function of lifetime and spread.
- **Bootstrap / bootstrapping / secret-zero problem**: The circularity of needing a credential to fetch a credential; resolved by workload identity.
- **Break-glass**: Documented emergency access path bypassing normal controls, logged and reviewed after use.
- **Build argument**: `docker build --build-arg` value; baked permanently into image metadata/history — never use for secrets.
- **Build-time secret mount**: Docker BuildKit's `--mount=type=secret`; makes a secret available during one build step without writing it to any layer.
- **Canary token**: A monitored fake credential whose only use triggers an alert — pure detection instrument.
- **CI/CD**: Continuous Integration/Delivery pipeline; a high-traffic, low-scrutiny secrets handoff point.
- **Ciphertext / plaintext**: Encrypted vs. original readable form of data.
- **Compliance**: Demonstrable adherence to a regulatory/contractual standard (SOC 2, PCI-DSS, HIPAA); ideally a byproduct of good practice, not the design goal itself.
- **Config**: In twelve-factor terms, everything that varies by deployment environment — stored in the environment, never in code.
- **Connection string**: URL-like string bundling host/port/db/credentials into one secret.
- **Core dump / crash dump**: OS-written memory snapshot on process crash; can capture live secrets.
- **Data key**: Symmetric key that directly encrypts a secret in envelope encryption; itself encrypted by a KEK.
- **Decrypt permission**: Authorization to call a KMS decrypt operation on a specific key.
- **Disaster recovery**: Plans for restoring systems/secrets after catastrophic failure; tested, not just documented.
- **Docker inspect**: CLI command exposing full container config including env vars in plaintext JSON.
- **Dynamic secret**: Credential minted fresh per request with a bounded lease, auto-revoked at expiry — no static form ever exists.
- **Encryption at rest / in transit**: Protecting stored data vs. data moving over a network — independent, complementary protections.
- **Envelope encryption**: Data key encrypts the secret; a KEK in a KMS encrypts the data key; the master key never leaves the KMS.
- **Environment variable**: Named string in a process's environment, inherited by children, readable by any code in-process.
- **Error reporter**: Service (Sentry, etc.) capturing exception context — a common accidental secret-leak vector.
- **External Secrets (ESO)**: Kubernetes operator that fetches from a real external manager at runtime and materializes Kubernetes Secrets — nothing secret lives in git.
- **Federated credentials / OIDC federation**: Trust relationship letting a workload exchange a signed identity token for short-lived credentials, no stored key.
- **GitOps**: Declaring desired system state in git, reconciled automatically — creates tension with "no secrets in git."
- **HashiCorp Vault**: Widely used self-hosted secret manager; supports dynamic secrets and multiple auth backends.
- **History scanning**: Scanning a repo's entire commit history (all branches/tags) for secrets, including ones later "removed."
- **IAM role**: AWS identity with attached permissions, assumable by a workload with no password.
- **Image history / image layer**: The immutable, inspectable record of everything ever added to a Docker image.
- **Incident runbook**: Step-by-step leak-response procedure; hard rule is revoke-and-rotate before investigating.
- **Instance identity**: Cryptographic platform-issued proof of a compute instance's identity.
- **Key custody / root-key custody**: Governance over who holds and can access root cryptographic keys.
- **Key-encryption key (KEK) / master key**: The top-level key in envelope encryption that encrypts data keys; never leaves the KMS.
- **KMS (Key Management Service)**: Hardened service performing crypto operations on keys it never exposes.
- **Kubernetes service account**: In-cluster identity a pod can present, exchangeable via OIDC for external credentials.
- **Leak detection**: Layered mechanisms (scanning, canaries) for discovering exposure before or as it's exploited.
- **Lease / lease expiry**: Bounded validity window on a dynamic credential; auto-revoked at expiry.
- **Least privilege**: Grant only the minimum permissions needed — applied to both workload and human identities.
- **Managed identity**: Azure's fully platform-managed workload identity.
- **Master key**: See key-encryption key.
- **OIDC (OpenID Connect)**: Identity layer over OAuth2 using signed JWTs; the mechanism behind workload identity federation.
- **Overlap window**: Period during two-phase rotation when both old and new credentials are valid, preventing outages.
- **Platform-not-code principle**: Secrets management belongs in infrastructure, never in application code.
- **Pre-commit hook**: Client-side script blocking a commit containing a detected secret; bypassable, so not the security boundary.
- **Private key**: Secret half of an asymmetric keypair (TLS, SSH, signing).
- **Process environment / process tree**: The env var map a process is given and the parent-child inheritance chain that propagates it.
- **Push protection**: Server-side git-host feature blocking a push containing a detected secret.
- **Reconciliation**: A GitOps controller's continuous diff-and-apply loop between git and live state.
- **Registry**: Server storing/distributing container images, carrying all layers including accidentally baked secrets.
- **Revocation / revoke**: Immediately invalidating a credential before natural expiry — the first incident-response action.
- **Rotate-then-retire / two-phase rotation**: Issue new, migrate consumers, wait, then retire old — the downtime-free rotation pattern.
- **Rotated-static secret**: A conventional credential replaced on a schedule, still long-lived during its validity window.
- **Rotation**: Replacing a credential with a new value, scheduled or event-driven.
- **Runtime injection**: Delivering a secret to a running process at start/operation time rather than baking it into a build artifact.
- **Sealed Secrets / sealing controller**: Kubernetes pattern where anyone encrypts with a public key but only the in-cluster controller (holding the private key) can decrypt.
- **Secret**: Any value whose exposure to an unauthorized party causes harm because its whole function is proving authorized access.
- **Secret manager**: Dedicated service providing central storage, access control, audit logging, versioning, and rotation for secrets.
- **Secret scanning**: Pattern-matching detection of credential shapes in code, history, or logs.
- **Secret sprawl**: Same secret value existing in many untracked locations with no source of truth.
- **Secret versioning**: A manager's retention of prior secret values, enabling rollback.
- **Secret-zero**: See bootstrap problem.
- **Separation of duties**: No single person/system holds unchecked authority over a sensitive process end-to-end.
- **Service account**: Non-human identity used by an application to authenticate to other services.
- **Signing key**: Private key producing cryptographic signatures proving authenticity/integrity.
- **SOPS (Secrets OPerationS)**: Tool encrypting only the values within a structured file, leaving keys/structure plaintext and diffs meaningful.
- **Source of truth**: The single authoritative location for a value; all other copies are derived or ephemeral.
- **Token**: Short-lived, scoped credential representing an authenticated session or identity.
- **Twelve-factor**: Methodology mandating config (including credentials) live in the environment, never in code.
- **Version-control history**: Git's complete, permanent, append-only record — including anything ever committed and later "deleted."
- **Workload identity**: Platform-issued identity for a running compute resource, replacing any stored long-lived credential.
