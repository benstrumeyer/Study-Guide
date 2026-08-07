# Data Protection — The Route Up

Data protection is not "is it encrypted, yes or no." It's a set of specific, composable engineering decisions — what state is the data in, what attacker are we naming, what mechanism closes that gap, and what does it cost. This lesson takes you from the single honest question ("which copy, in which state, against which attacker?") to running data protection as a governed, org-wide program spanning classification, key custody, compliance, and incident response.

By the end you'll be able to: trace one sensitive field through every physical copy it makes and name the real gap in each; design TLS/mTLS and at-rest encryption correctly and know exactly what each does and doesn't stop; build envelope encryption (DEK/KEK) with a deliberate blast-radius target; choose field-level vs storage-level encryption per column, including deterministic vs randomized ciphertext; correctly separate "secret" from "key" so you revoke vs. rotate correctly; run a full key lifecycle including rotation and crypto-shredding; use tokenization to remove data from a system's blast radius, shrinking compliance scope as a side effect; give an honest, non-marketing assessment of confidential computing and homomorphic encryption; and run all of it as one governed, org-wide program.

Each level depends on the one below it. The three-state frame (Level 1) is the lens every later level applies. Envelope encryption (4) generalizes the DEK/KEK pattern that key lifecycle (7) manages over time. Tokenization (8) and encryption-in-use (9) both answer "what if encrypting in place isn't enough." Level 10 fuses classification, governance, compliance, and incident response into one program.

## How to use this lesson

Read it top to bottom once — it's built for teaching aloud, level by level, using each "Prove it" line as a pause point to try the artifact yourself. Come back to any level as reference; the Glossary carries every term.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Name the three states of data and the specific attacker each state's protection defeats. |
| 2 | Beginner→Practitioner | Explain the TLS handshake and chain of trust; design mTLS; audit where internal hops go unencrypted. |
| 3 | Practitioner | Enable FDE/TDE/SSE; state precisely what at-rest encryption does *not* cover. |
| 4 | Practitioner→Advanced | Design envelope encryption (DEK/KEK); choose CMK vs provider-managed vs BYOK/HYOK. |
| 5 | Advanced | Choose field-level vs storage-level encryption per column; pick deterministic vs randomized. |
| 6 | Advanced | Sort any protected value into secret or key; apply the correct compromise response. |
| 7 | Advanced | Write a full key-rotation runbook: crypto-period, re-encryption strategy, crypto-shredding. |
| 8 | Advanced | Choose vaulted vs vaultless tokenization; explain the compliance-scope reduction. |
| 9 | Advanced | Give an honest assessment of an encryption-in-use proposal. |
| 10 | Architect | Run classification, key governance, compliance mapping, incident response as one program. |

---

## Level 1 — The Three States of Data

**Capability:** Name the three states data can exist in and, for a real system, say which states are protected and which attacker each control stops.

**Concepts:** data at rest / in transit / in use as a threat-model frame; the multi-copy problem; "encrypted" as a fact about a hop, not a system; TLS termination; naming the specific attacker.

### Teaching

"Is our data encrypted?" has no yes/no answer. The honest answer is "which copy, in which state, against which attacker?" A flat "yes" answers a compliance question, not a security one.

Picture an SSN on paper: locked in a filing cabinet (**at rest** — stops someone grabbing the folder), carried in a sealed envelope (**in transit** — stops interception en route), or open on a desk while a clerk types it in (**in use** — nothing protects it, because the clerk must read it to do the job; that's the point of the clerk existing). A building can have an excellent vault and sealed-envelope couriers and still leak constantly, because every clerk reads it in the clear, and nobody asked who's allowed to be a clerk or how many desks a copy visits.

**Data at rest**: persistent storage, not moving, not loaded into a process — database heap files, S3 objects, EBS blocks, backups, Kafka log segments, Redis snapshots, a `.env` file. Threat: someone getting the *storage medium* — a stolen disk, a misconfigured bucket, a leaked backup. **Data in transit**: crossing a network boundary between processes that don't share memory. Threat: someone *on the wire* — a tap, a compromised router, a tenant sharing a segment. **Data in use**: loaded into a running process's memory, actively read/transformed. Threat: someone with access to *process memory* — root on the host, a hypervisor operator, a debugger, a core dump.

Two consequences matter more than the definitions. First: **one logical field has many physical copies, each independently in its own state.** Trace an SSN: an HTTPS body (transit), a variable in a handler (use), a row in the primary DB (rest), a row on the replica moments later (rest — a *second* copy), a line in a debug log shipped to a third-party APM (rest — a *third* copy, often unencrypted), a field in last night's backup (rest — a *fourth* copy, maybe under different key management), a value replicated to a DR region (transit then rest — a *fifth* copy). "We encrypt our data" rarely specifies which of these copies the claim covers.

Second: **"encrypted" is a fact about a hop, not a system.** TLS on the public load balancer says nothing about whether it talks to the app server over plaintext internally — **TLS termination**, the hop where encryption is decrypted back to plaintext. A config that terminates TLS publicly and forwards to `http://app-server-internal.vpc.local:8080` looks fine to a scanner hitting the public endpoint, because the internal hop was never evaluated. Volume encryption on a database says nothing about whether a DBA running `SELECT ssn FROM patients` sees plaintext — they do, because returning plaintext to authenticated callers is the point of a queryable database.

Workflow: pick **one** sensitive field, not the whole system. Draw the actual data flow hop by hop — including logging middleware, error trackers, analytics pipelines, backups, replicas, any ad-hoc query path. Classify every arrow as transit, every box as rest, every process boundary as use. For each state, name the specific attacker — the on-call SRE with prod DB creds, the cloud provider's own staff, whoever finds a decommissioned laptop. No specific role in mind means you've named a slogan, not a risk. Mark each state **protected**, **assumed-protected-but-isn't**, or **unprotected** — the middle category is where incidents live. Prioritize by ease of attacker access, not drama: "in use" sounds scariest but usually needs host compromise; a plaintext SSN in a broadly-searchable third-party log is often the easier real compromise, and it's "at rest," the state everyone assumes is solved.

Worked trace (Northwind Clinic, telehealth intake): Browser→ALB is TLS, protected. ALB→app server is plaintext internally — unprotected and *assumed* protected ("it's internal"). Inside the app process the SSN sits decoded in memory — an honest, acknowledged gap. RDS has storage encryption on — stops stolen-volume, does nothing against the SQL-access attacker, the realistic SaaS threat, though "the database is encrypted" reads fine on a SOC 2 form. A debug middleware logging `req.body` on errors ships the SSN in plaintext to Datadog — badly assumed-protected, since nobody thought of an error-log line as a copy of the SSN. Nightly `pg_dump` backups have SSE-S3 on, protecting stolen-disk-style access only — whether the backup's key management matches production was never verified.

### Pitfalls

Treating "encrypted" as one system-wide fact instead of asking "which copies, against whom?" Confusing at-rest encryption with access control — it stops stolen media, not a query through the normal app interface with valid credentials, which is how most breaches happen. Assuming TLS termination secures the whole path — "we use HTTPS" is a claim about hop 1 only. Forgetting backups, logs, caches, and replicas are separate copies, often weaker than the audited primary. Believing "in use" closes the way rest/transit can — an app must decrypt to be useful; the honest answer is usually "unprotected, and here's why that's acceptable." Not naming the attacker — a slogan, not a threat model. Assuming internal network traffic is inherently trusted. Auditing the primary system and calling the field "handled" when a weaker copy exists elsewhere.

**Prove it:** For one real system, trace one sensitive field hop by hop (including logs, backups, replicas, third-party tools) and produce a table: state, location, named attacker, protected/unprotected/assumed-protected-but-isn't.

---

## Level 2 — Encryption in Transit

**Capability:** Explain the TLS handshake and chain of trust, design mTLS, audit where internal hops silently go unencrypted.

**Concepts:** the TLS handshake (1.2 vs 1.3); certificate chain of trust/PKI; mTLS; TLS termination points; forward secrecy; confidentiality vs authentication.

### Teaching

Picture a sealed envelope relayed through couriers: you seal it, courier #1 opens it at a depot and reseals it for courier #2 — and past the loading dock, someone walks it over unsealed because "it's inside the building." That's TLS in a real system: "encrypted" is a claim about one leg of a relay, not the whole journey. Every hop — browser to CDN, CDN to load balancer, app server to database, app server to a log shipper — is a separate decision.

Two things get conflated: **confidentiality** (nobody reads the bytes) is what "TLS" usually means; **authentication** (the other end is who it claims to be, cryptographically) is what a *validated* chain and mTLS buy, and it's what people skip wiring internal services in a hurry. Encryption without authentication is real — a self-signed cert with validation disabled is scrambled bytes going to a MITM who happily re-encrypts.

**The handshake.** TLS 1.2 is a 2-round-trip negotiation; TLS 1.3 collapses this to 1 by having the client guess a key-exchange group up front, so the server responds with cert, verification, and a derived key in one flight. TLS 1.3 also removed static RSA key exchange entirely, so every 1.3 handshake gets forward secrecy by construction.

**Certificate chain of trust (PKI).** Your server holds a leaf certificate signed by a CA via an intermediate, whose cert is signed by a root baked into the OS/browser trust store. The client verifies each signature up the chain, checks validity windows, and checks the leaf's SAN matches the hostname dialed. Public CAs issue short-lived certs on purpose (Let's Encrypt: 90 days) to force automation via ACME (RFC 8555); Certificate Transparency logs make mis-issuance detectable.

**mTLS** adds a client certificate the server validates the same way normal TLS validates the server — the standard pattern for service meshes (Istio, Linkerd) authenticating service-to-service calls via short-lived certs (often SPIFFE/SPIRE identities, rotated hourly) instead of a long-lived API key that can leak.

**TLS termination points — where encryption actually stops** is the crux of the honest audit. TLS is terminated and maybe re-established at every hop that needs to *read* traffic: a CDN terminates the client's TLS for caching/WAF, then either re-encrypts to origin (recommended) or passes plaintext (common misconfiguration). A load balancer terminates on its listener, then forwards to backend targets over HTTP unless an HTTPS target group is explicitly configured. Internal service calls are commonly plain HTTP because "internal" got treated as synonym for "safe." Postgres's `sslmode` is worth memorizing: `disable` (none), `allow`/`prefer` (may silently fall back to plaintext — `prefer` is a quiet trap), `require` (encrypts, doesn't verify the chain — any MITM cert succeeds), `verify-ca` (verifies chain, not hostname), `verify-full` (the only fully safe setting).

**Forward secrecy.** Some TLS 1.2 cipher suites encrypted a premaster secret with the server's long-term RSA key — meaning a future private-key compromise decrypts every past recorded session ("harvest now, decrypt later"). Forward secrecy closes this via ephemeral Diffie-Hellman (ECDHE), a session-specific key discarded after the connection. TLS 1.3 made this mandatory.

Audit workflow: pick one real, multi-system request (login, checkout). Enumerate every hop, including DNS, CDN, LB, internal service calls, DB, cache, queue, third-party API, logging pipeline. For each: TLS or plaintext? Version/cipher? Terminated-and-re-encrypted or passthrough? One-way or mTLS? Use `openssl s_client`/`curl -v` for live endpoints, read the actual LB listener config (don't guess), `tcpdump` to settle DB-hop arguments, check the deployed `sslmode`. Diagram it, flag the worst finding with a remediation ticket. A worked audit typically finds 2-3 of ~8 hops plaintext or unverified once traced — that gap is the whole point.

### Pitfalls

Conflating infra-level link encryption with your app's actual TLS posture. TLS termination at the edge creating a false "it's all HTTPS" — the single most common real-audit gap. `sslmode=require` mistaken for full protection — it encrypts but doesn't verify. Cert validation disabled in code from local dev and never removed (`NODE_TLS_REJECT_UNAUTHORIZED=0`, `verify=False`). Legacy TLS 1.0/1.1 and CBC-mode ciphers left enabled (BEAST, POODLE, no forward secrecy). "It's inside our VPC so it's fine" — segmentation controls who can route in, not what someone already inside can read. mTLS cert rotation left manual and undocumented — failure mode is a hard outage, not a quiet gap. Logging/metrics pipelines shipping PII in plaintext because "logging" doesn't feel like "the application." Treating "in transit" as satisfied by the client-facing hop alone.

**Prove it:** Trace one real request end to end, diagram every hop labeled encrypted/plaintext/mTLS, and produce the annotation table naming the risk at each weak leg.

---

## Level 3 — Encryption at Rest

**Capability:** Enable FDE/TDE/SSE and state precisely what each defends against (media theft) and what it doesn't (app-layer or credential compromise).

**Concepts:** FDE, TDE, SSE; the shared "media theft" threat model; provider-managed vs customer-managed keys (foreshadowing Level 4); the Capital One breach.

### Teaching

Three ways to get your data: walk out with a hard drive; get root, a valid DB session, or an authenticated API call; or exploit the app and read data the way it does. At-rest encryption exists almost entirely to stop the first. It's a lock on a filing cabinet — steal the cabinet, get unreadable paper; have a key to the office and open the drawer, and the lock never mattered, because it opens for anyone allowed in the room, and the "room" is the OS, the DB engine, or the storage API. "Transparent" does the work here: the app, the DBA, the query all see plaintext, because nothing above the storage layer notices encryption exists.

**FDE** operates at the block-device layer (LUKS/dm-crypt, BitLocker, EBS/Persistent Disk encryption). The kernel holds the key, unsealed at boot, and decrypts every block on read. Stops: a stolen drive, a decommissioned SSD, a lost laptop. Doesn't stop: a running, mounted instance — anyone with OS access (SSH, RCE, root) reads plaintext with zero extra effort.

**TDE** operates inside the database engine (SQL Server, Oracle, MySQL/InnoDB natively; Postgres has none, so FDE on the volume substitutes). The engine encrypts data files, logs, backups on disk, decrypting into the buffer pool on read — a DBA's `SELECT *` sees plaintext. Stops: raw data-file theft, unencrypted backups, forensic recovery. Doesn't stop: a valid credential, SQL injection, an over-privileged role, a compromised DBA account — all get a live decrypted connection.

**SSE** is the object-storage version (S3's SSE-S3/SSE-KMS/SSE-C; Azure/GCS by default). Stops: physical media theft at the provider. Doesn't stop: a public bucket, an over-permissioned IAM role, a leaked key or presigned URL — all authenticate at the API layer, which SSE sits entirely below.

The pattern: **the threat model is media theft, full stop** — not "someone got in," not "an attacker has valid credentials," just physical possession of the medium disconnected from the system that reads it. Key custody matters too: a **provider-managed key** gives encryption but no independent audit trail or revocation; a **customer-managed key (CMK)** gives your own policy, rotation, and revocation — the difference PCI-DSS and HIPAA audits actually care about.

Workflow: inventory every place data lands on disk — buckets, backups, replicas, queue/cache persistence, local instance disks, log storage. Check the mechanism is *actually enabled*, not just supported. Determine key custody. Confirm backups and derived copies inherit protection — turning on `StorageEncrypted` doesn't retroactively encrypt old snapshots, and an `mongodump` pulled to a laptop "for a quick look" is now unencrypted regardless of the managed service. Write the threat-model paragraph naming the attacker, what's covered, what isn't.

**The Capital One pattern**: S3 data was encrypted at rest the whole time, exactly as documented. It didn't matter — a misconfigured WAF got the attacker temporary credentials for an over-permissioned IAM role with legitimate `s3:GetObject` access, and the API decrypted on request like for any authorized caller. At-rest encryption was never the control that could have stopped it, because the attacker never touched the media.

### Pitfalls

Treating "encrypted at rest: yes" as a security control instead of a checkbox. Old snapshots/backups predating the encryption toggle staying unencrypted. Assuming TDE stops a DBA or app-layer attacker. SSE-C confusion — it needs the *client* to supply the key; if nothing does, nothing happens. Provider-managed keys presented as equivalent to CMKs for compliance. FDE protecting only powered-off/removed disks — RCE on a running instance gets plaintext just as easily as unencrypted. Forgetting data leaving the store boundary — debug logs, core dumps, local dev copies, CSV exports. Encrypted data files but unencrypted WAL/redo logs. Confusing storage-level encryption with the app-layer gap only field-level encryption or tokenization (Levels 5, 8) can close.

**Prove it:** Pick one real data store, confirm what's actually enabled, and write the one-paragraph threat-model statement naming key custody, coverage, and what the realistic breach path bypasses.

---

## Level 4 — Envelope Encryption, Generalized

**Capability:** Design envelope encryption (DEK/KEK) for bulk data with a chosen granularity, and choose CMK vs provider-managed vs BYOK/HYOK.

**Concepts:** the DEK/KEK pattern and why it generalizes; KMS as an org-wide authority; CMK vs provider-managed; BYOK vs HYOK; DEK granularity as the central blast-radius decision.

### Teaching

You need confidentiality at rest, but can't hand every service a shared key, and can't ask a remote KMS to encrypt the *actual bytes* of every row on every request — too slow, and your most sensitive payload crosses the network on every read. So split the job: a **data encryption key (DEK)** — a plain AES key, generated locally, used briefly, discarded — does the real work; a **key encryption key (KEK)**, which never leaves a KMS, does nothing but wrap/unwrap DEKs. The KMS call is cheap (wrapping ~32 bytes), the plaintext DEK never touches disk, and you now choose DEK **granularity** independently of the KEK — one KEK can wrap millions of DEKs, each scoped to a record, tenant, or file. That granularity choice is a blast-radius decision as much as a cryptography one.

Concretely: data is encrypted locally with a DEK (AES-256-GCM); the DEK is wrapped by a KEK in KMS; the wrapped DEK sits beside the ciphertext; the plaintext DEK is discarded. To decrypt: send the wrapped DEK to KMS, get the plaintext DEK back, use it, discard it again. KMS's API surface is two calls regardless of data size.

**KMS as an org-wide authority**, not a vault: it holds KEKs in HSM-backed, non-exportable storage; mediates use via IAM (wrap, unwrap, and administer are separable permissions); logs every operation by principal, giving an audit trail at-rest encryption never provided; enforces lifecycle centrally (Level 7). The concept maps across vendors (AWS KMS CMK, GCP Cloud KMS Key, Azure Key Vault Key, Vault's transit engine) with the same two core operations regardless of naming.

**Provider-managed vs CMK.** A one-checkbox "encrypt at rest" almost always defaults to a **provider-managed key** — encryption, but no IAM policy, no audit log, no independent revocation. A **CMK** is the same mechanism except you own the key policy, rotation, and deletion — the difference audits care about.

**BYOK and HYOK** go further. **BYOK**: key material originates in your own HSM and is imported into the provider's KMS — answers "I don't trust the provider's RNG," but the key still lives in their KMS after import. **HYOK**: key material never leaves your infrastructure at all — the provider calls out to your external key manager for every unwrap (AWS XKS, GCP EKM) — answering "the provider must never be able to decrypt our data, even under legal compulsion." The tradeoff: every decrypt now needs your key manager up, so its outage takes down every encrypted read even though the provider's compute is fine — trading "trust the cloud provider" for "our infrastructure is now a single point of failure."

Design workflow: name the blast radius as a sentence ("if one DEK leaks, at most N records exposed"; "if the KEK leaks, shut off access within X minutes"). Choose DEK granularity from that target. Provision the key (provider-managed/CMK/BYOK/HYOK) and write a real key policy — separate principals for wrap/unwrap/administer, no wildcard admin, no `Decrypt` for a write-only role "just in case." Wire write and read paths. Test that disabling the CMK actually blocks reads within the stated window. Plan KEK/DEK rotation separately (Level 7).

Worked design: a multi-tenant `documents` bucket, target "a compromised DEK exposes at most one document." One bucket-wide DEK fails instantly (all-or-nothing). Per-tenant DEK still exposes a tenant's whole history. Per-object DEK meets the target but costs ~20M KMS calls at 10M documents. The winning design is a **two-level envelope**: one org CMK wraps a per-tenant KEK (one KMS call per tenant, at provisioning); each document generates a fresh DEK *locally* (`os.urandom(32)`, no KMS call), wrapped by the in-memory tenant KEK via local AES-KW (also no KMS call). This meets the per-document target while keeping KMS volume at "per tenant," making fine granularity affordable at scale. Every tenant-KEK unwrap is a real, audited KMS call — a spike in `Decrypt` volume from a service role is a cheap, high-signal alert for bulk exfiltration, and only exists at all with a CMK's per-operation logging.

### Pitfalls

Logging or caching the plaintext DEK anywhere collapses the envelope back to "one key protects everything the log/cache touches." Reusing one DEK across records meant to be isolated, undoing the granularity decision. Confusing "encrypted with KMS" with "access-controlled" — an app-layer compromise unwraps keys as easily as a legitimate request if the app's IAM role always has `Decrypt`. Treating provider-managed keys as satisfying a CMK requirement. Over-granularizing without a two-level envelope and hitting KMS rate limits. Assuming KEK rotation re-encrypts data — old DEKs still unwrap fine unless the old version is explicitly retired after a compromise. Single-region KMS key as an availability blind spot. Adopting HYOK without pricing your key manager's uptime becoming a hard dependency. Treating envelope encryption as a substitute for reducing what data you hold (that's Level 8's job). Granting `Decrypt` to a write-only role. No tested plan for a failed KMS call.

**Prove it:** For a real bucket/table with a stated blast-radius sentence, design and justify the DEK granularity (with a rejected alternative), write the key policy, and sketch the write/read path.

---

## Level 5 — Field-Level vs Storage-Level Granularity

**Capability:** Choose storage-level vs field-level encryption per column, pick deterministic vs randomized ciphertext, and state exactly what breaks.

**Concepts:** storage-level vs field-level as different trust boundaries; deterministic vs randomized encryption; blind indexes; where the key must actually live.

### Teaching

Storage-level encryption is a locked warehouse: steal the building, get ciphertext; walk in with a valid badge (a live DB connection), every box is open — the warehouse doesn't distinguish which boxes are sensitive. Field-level encryption puts specific boxes in their own safe *inside* the warehouse — now even a badge holder (a DBA, a SQLi attacker, a restored backup) sees a locked box, needing a second key that deliberately doesn't live in the warehouse.

**Storage-level** (FDE/TDE/SSE) sits below the application; the engine decrypts pages into the buffer cache on read, so every query, index, and join works exactly as if encryption didn't exist. It stops disk/backup theft; it does not stop a live SQL connection, injection, or a compromised app server's normal credentials.

**Field-level (application-level)** moves the boundary into the app or a client-side driver, before a query leaves the process, using a key the DB never sees (Level 4's pattern). A DB-only compromise now yields unreadable blobs for that column — genuinely separate trust domains. The cost: the DB can no longer look inside the column, so `WHERE`, `ORDER BY`, `LIKE`, joins, and indexes on it break or need a side channel.

**Deterministic vs randomized** is the knob. **Deterministic**: same plaintext, same ciphertext — supports equality lookups and indexes, but leaks equality (frequency analysis on repeated values). **Randomized**: different ciphertext every time via a random nonce — semantically secure, but useless for anything except retrieval by known primary key.

The practical middle ground is a **blind index**: encrypt the value randomized (maximum protection), and separately compute a deterministic, one-way `HMAC-SHA256(index_key, normalize(plaintext))` in a sibling column purely for equality lookup. It leaks equality (shared HMACs share a value) but never the value itself.

Per-column workflow: classify the column (PII/PHI/PCI/credential vs non-sensitive — if non-sensitive, storage-level TDE suffices, stop here). Name the actual query need — exact match, range/sort, substring, aggregate, or owner-only retrieval. No query need beyond owner retrieval → field-level randomized, zero query cost. Exact-match need → randomized payload + blind index. Range/sort/aggregate need → usually a sign the field should stay storage-level, since field-level encryption can't support these without a derived unencrypted proxy column or app-side computation that doesn't scale — say this trade-off out loud. Decide where encrypt/decrypt actually happens — true application-layer encryption happens before SQL serialization, so the DB never sees the key; DB-native functions like Postgres `pgcrypto`'s `pgp_sym_encrypt` are field-*shaped* but not field-level *secure*, because the key passes through the SQL layer and can end up in slow-query logs. SQL Server Always Encrypted and MongoDB CSFLE are the correct references for "the DB never has the key." Trace the column downstream — storage-level fields are plaintext the instant they leave the primary's encrypted disk (replicas, CDC, ETL, ORM query logs); field-level ciphertext stays opaque through every hop. Write down exactly what breaks.

Worked schema (`patients`): non-sensitive columns stay storage-level. `email`/`phone_number` get randomized payload + blind index — losing `LIKE`/prefix search, keeping exact lookup. `full_name` goes fully randomized — losing autocomplete and sort, needing a separate app-side search index. `date_of_birth` gets a blind index only, flagged high-leakage-risk since its ~36,500-value domain makes frequency analysis meaningfully easier. `ssn` is randomized with **no blind index** — retrieved only by patient id, never logged. `address_city/state/zip` stay storage-level deliberately, kept plaintext so `GROUP BY state` reporting keeps working — a documented trade-off, not an oversight.

### Pitfalls

Deterministic/blind-indexed encryption on a small value domain is nearly as bad as plaintext — flag low-cardinality fields explicitly. Putting the key next to the data it protects, defeating the whole point. Discovering the query break in production instead of design. Mistaking DB-native encryption functions for application-layer security. Forgetting fields fan out to replicas, CDC pipelines, ORM query logs recording bind parameters. Treating a blind index as leak-free — it still allows `COUNT(*) GROUP BY email_bidx`. Underestimating rotation cost — a field-level key rotation on a blind-indexed column means recomputing every index and re-encrypting every row, versus a TDE key-wrap swap taking seconds. Field-level-encrypting a value another table joins against, silently breaking the join since ciphertexts differ even for equal values. Ignoring the KMS round trip on every encrypt/decrypt not served from a cached DEK.

**Prove it:** For a real schema with one sensitive column, produce the per-column decision table (sensitivity, storage vs field-level, deterministic vs randomized, exactly what breaks) and a migration/blind-index sketch.

---

## Level 6 — Secrets vs Keys

**Capability:** Given an inventory of protected values, sort each into secret or key and state the correct revoke-vs-rotate action.

**Concepts:** secret (identity/access, fixed by revocation) vs key (transforms data over time, fixed by rotation); bounded vs unbounded exposure; hybrids named like secrets but behaving like keys; the "verb test."

### Teaching

An ID card *proves who you are* — a bouncer checks it, hands it back. Lose it, and cancelling it is simple and total: nothing before the loss is retroactively at risk. A padlock is different — it protects *contents* over time. Copy the key, and cancelling doesn't help; everything ever locked inside, last week or last year, is readable by anyone holding the copy for as long as they have access to the box.

A **secret** is the ID card — it proves identity at a bounded, instantaneous moment, and compromise is fixed by **revocation**: kill it, issue a new one, done. A **key** is the padlock — it protects data continuously, and compromise is fixed by **rotation**: new key, plus re-securing whatever the old one protected. Conflating the two means revoking something that needed re-encryption (quietly leaving data exposed) or "rotating" something that just needed killing.

A secret's job is to be *compared* at one moment; once verified, it's done its work — compromise has a clean, bounded window from leak to revocation. Revocation is cheap because it touches no data, only what the verifier accepts. Examples: passwords, API keys, session tokens, OAuth secrets. A key is *fed into an algorithm* transforming data, often for years — compromise is retroactive and unbounded: anyone who captured it can decrypt everything it ever touched, for as long as they can reach that ciphertext. Deleting the key doesn't undo that. Rotation means a new key *and* — the step teams skip — re-encrypting whatever the old one protected. Keys also rotate on a bounded **crypto-period** without any compromise; that routine retirement is **deprecation** — no longer used for new encryption, still alive decrypt-only until everything it wrote migrates.

The four-question procedure: (1) Comparison or transformation? `algorithm.encrypt(key, data)` is a key; `if (submitted == stored)` is a secret. (2) What does compromise expose — bounded/forward-looking, or unbounded/retroactive? (3) Secret compromised → revoke, audit the window, no data touched. Key compromised → rotate, then assess/re-encrypt whatever it protected — a data-exposure incident, not a credential one. (4) Watch for **hybrids** — a `JWT_SECRET` HMAC-signing tokens is technically a key (fed into an algorithm over every issued token), but named like a secret; its lifecycle needs versioning (a `kid`) rather than a hot swap that instantly invalidates every outstanding token. **Classify by what the value does, never what it's called.**

Worked inventory: a Stripe API key is a **secret** (compared by Stripe) → revoke via dashboard rotation. A per-tenant DEK is a **key** → rotate, re-wrap, re-encrypt. A KMS master KEK is a **key** → normally rotates transparently; on compromise, emergency re-wrap everything it ever wrapped. A session token is a **secret** → revoke via denylist. A `JWT_SECRET` is a **hybrid, treated as key** → rotate with versioning. A TLS private key is a **key** → rotate urgently. A webhook signing secret is a **hybrid, treated as key**. Every Secret row's "why" uses *compared*/*looked up*; every Key row uses *encrypts*/*wraps*/*HMAC over* — that verb test sorts a real inventory fast.

### Pitfalls

Deleting a key like it's a password — every row encrypted under an un-migrated DEK becomes permanently undecryptable, an accidental crypto-shred of live data. No key versioning on rotation — a hot swap with no `kid` invalidates every outstanding token at once, looking like an outage. Declaring the incident closed after just changing the key value — the attacker who captured the old key can still decrypt every piece of ciphertext they can still reach, since exposure was retroactive. No inventory of what encrypts what, turning a rotation event into a scramble. One value doing two jobs — revoking it breaks one function while rotating breaks another; split into two independent values. Satisfying a compliance rotation mandate on the wrong object.

**Prove it:** Build an inventory of every protected value in a real system, classify each with the verb test, and state the correct compromise-response action.

---

## Level 7 — Key Lifecycle Management

**Capability:** Write a full rotation runbook: crypto-period, DEK-vs-KEK strategy, lazy vs eager re-encryption, crypto-shredding.

**Concepts:** the six-stage lifecycle (generate/activate/use/deprecate/archive/destroy); crypto-period and why KEK/DEK cadences differ; managed vs identifier rotation; lazy vs eager re-encryption; crypto-shredding; crypto-agility; emergency rotation.

### Teaching

A landlord owns a 500-unit building; each unit has its own lock (a DEK), and the master key system is protected behind one well-guarded master key (a KEK). A tenant moving out gets that one lock re-keyed — the building stands, the other 499 tenants never notice. A key isn't a fact asserted once — it's an object with a birth, working life, retirement, and death.

**Six stages** (NIST SP 800-57's coarser four-state model — pre-operational/operational/post-operational/destroyed — expanded to practitioner granularity): **Generate** (created in an HSM/KMS, tagged with owner/purpose/crypto-period, not yet trusted). **Activate** (approved, distributed, can encrypt/decrypt). **Use** (the operational bulk of its life). **Deprecate** (retired from new encryption, still decrypts old data — the load-bearing stage everyone underestimates, since it can sit here a long time under lazy re-encryption). **Archive** (pulled offline but retained, because "nothing decrypts with it now" and "safe to permanently destroy" are different claims — a six-month-old backup might still need it). **Destroy** (irrecoverably wiped — the only irreversible stage).

**Crypto-period** is the *originator-usage* span (encrypting new data); NIST separately tracks a longer *recipient-usage* span (decrypting old data), mapping to deprecate. Longer crypto-period → bigger blast radius if compromised; shorter → more rotation events, itself a common self-inflicted outage cause. A **KEK** and **DEK** get different cadences by blast radius: a KEK protecting every tenant's DEK needs a short, tightly governed period; a DEK's blast radius is already small, so most mature setups rotate it only reactively. **Managed rotation** (AWS KMS automatic CMK rotation) keeps the same ARN and re-wraps transparently — nothing changes for the app. **Identifier rotation** (a DEK you own, a self-managed KEK) mints a new key ID, and *you* track which ciphertext was wrapped under which version — this is where the operational complexity lives. Typical periods: TLS leaf certs 90 days–1 year; root CA keys 5–20 years; TDE keys ~1 year; KMS KEKs 1 year, often automatic; per-tenant DEKs event-driven, not calendar.

Rotation runbook: classify blast radius, setting governance tier and crypto-period. Pick the trigger — calendar or event-based (offboarding, suspected compromise, algorithm deprecation, a deletion request); mature programs run both. Mint the new version, activate for encryption only; the old moves to deprecated. Choose re-encryption strategy: **eager** (all ciphertext re-encrypted immediately — for compromise/deadlines/small datasets, high I/O cost); **lazy** (new key for new writes only, old migrates opportunistically — for routine rotation/large datasets, but the old key stays live for decrypt indefinitely); **hybrid** (lazy plus a background sweep with a hard deadline — most production systems). Track key version in the ciphertext's own metadata — the mechanical core of **crypto-agility**, without which lazy rotation is impossible. Monitor and force-touch stragglers. Archive once nothing live needs decrypt. Destroy only after the archive window expires, with dual control (M-of-N approval).

**Crypto-shredding** shortcuts all of that: jump a *DEK* straight to destroyed the moment its data subject needs forgetting. Destroying that one small key renders everything it encrypted permanently unrecoverable, without touching the data — this only works because envelope encryption made the DEK small and independently destructible, and only shreds cleanly when the destroyed unit's blast radius matches exactly what you intend to erase (destroying a KEK to delete one tenant takes every other tenant down with it). Worked procedure: revoke access; mark the DEK deprecated (a grace window against a false-positive request); check legal holds; hard-delete the wrapped key material (not a KMS `ScheduleKeyDeletion` call — the DEK was never a KMS resource, avoiding AWS's 7–30 day wait); verify no plaintext survives in backups/mirrors/logs; leave the bulk ciphertext in place, now permanently unrecoverable; keep an audit trail.

**Emergency rotation** on suspected compromise inverts the sequence: revoke access first, before minting a replacement. Mint and activate immediately even if re-encryption takes days. Force eager re-encryption where affordable; hybrid lazy-with-short-deadline elsewhere. Treat the old key as compromised, not merely deprecated — no leisurely archive, destroy on an accelerated timeline. Assume any plaintext it ever protected may already be in the attacker's hands.

### Pitfalls

Rotating the KEK but never tracking old DEK ciphertext's version, so destroying the old KEK version silently crypto-shreds data meant to be kept. Confusing "rotate" with "protect" — rotation theater if the old version stays retained and trusted for decrypt with no destroy step. Eager re-encryption at scale without capacity planning, hitting KMS rate limits and self-inflicting an outage. No key version in ciphertext metadata, forcing all-or-nothing eager rotation forever. Treating crypto-shredding as a full erasure mechanism — it does nothing to plaintext already in backups/mirrors/logs made before deletion. Forgetting the KMS destroy waiting period — faster SLAs need a self-controlled DEK, not a managed CMK. No dual control on destroy. Rotating without a rollback plan. Shredding the wrong layer of the hierarchy.

**Prove it:** Write a full rotation runbook for one real key (crypto-period, trigger, re-encryption strategy, ciphertext versioning) plus a worked crypto-shredding procedure for a deletion request.

---

## Level 8 — Tokenization and Data Minimization

**Capability:** Choose vaulted vs vaultless/format-preserving tokenization and explain the resulting compliance-scope reduction.

**Concepts:** tokenization as data minimization, not stronger encryption; vaulted vs vaultless (FPE); tokenization vs encryption vs masking vs pseudonymization vs anonymization; PCI-DSS scope reduction.

### Teaching

Every earlier lesson protects a copy of sensitive data wherever it lives. Tokenization asks a more radical question: does this system need a copy at all? Think of a coat check: hand your coat to an usher and trust careful guarding (encryption — protect it in place), or hand it to a coat check and get back a numbered claim ticket meaning nothing to anyone else — a pickpocket gets a piece of paper unusable anywhere else.

That claim ticket is a **token** — no mathematical relationship to the coat, unlike ciphertext, which *is* a function of plaintext and key. A token's meaning exists only as a row in a lookup table, or a keyed transform, inside one deliberately narrow, hardened system. This is why tokenization is "data minimization," not "stronger encryption" — every other system stops being a place the value can leak, not because it's better defended, but because it was never there. That compliance-scope shrinkage is the direct mechanical consequence, and often the reason tokenization gets funded when "better encryption" doesn't.

**Vaulted tokenization**: a dedicated vault holds a random `token ↔ real_value` mapping; every other system stores only the token, and getting the real value requires an authenticated vault call. **Vaultless tokenization**, usually **format-preserving encryption (FPE)** (NIST FF1/FF3-1): derives the token algorithmically, deterministic and format-preserving (a 16-digit card number tokenizes to another 16-digit Luhn-valid string) — no vault, no network hop, scales horizontally. The honest part: vaultless tokenization is structurally deterministic encryption wearing a costume — the boundary moves entirely onto the key, and whoever holds it can regenerate every value instantly with no per-record revocation possible. Treat the FPE key with KEK-grade paranoia. Neither approach guarantees zero leakage in every sense: sequential vault tokens leak enrollment order; deterministic FPE tokens leak equality across systems.

**Five words, structurally distinct**: **Encryption** — reversible via a key, still "storing the regulated data" in most compliance frameworks even when encrypted. **Tokenization** — reversible only via a deliberately separate system, which is exactly what lets a system fall out of scope. **Masking** — irreversibly obscuring *part* of a value for display while the full value exists elsewhere; a UI control, not a storage control. **Pseudonymization** (GDPR Art. 4(5)) — re-linkable only via separately-held info; architecturally identical to tokenization, but still legally personal data under GDPR. **Anonymization** — irreversible removal of identifying capability; genuinely anonymized data falls outside GDPR entirely. Never call tokenized data "anonymized."

**Compliance-scope reduction**: under PCI-DSS, a system storing only tokens — unable to reverse them itself — drops out of full scope, typically from SAQ D to SAQ A/A-EP. The vault absorbs the burden; every other system sheds it entirely because none can produce a real card number under compromise. The same mechanism generalizes to SSNs and health identifiers, shrinking breach-notification and HIPAA-audit scope respectively.

Workflow: map every system touching the raw value (Level 1's hop-by-hop exercise). Separate "needs the real value" (usually one or two systems) from "needs a stable reference." Choose vaulted (hard perimeter, per-record destroy) or vaultless (format compatibility, scale, KEK-grade key discipline). Stand up the tokenization boundary as its own hardened system, IAM-scoped narrowly, every detokenize call logged and rate-limited. Tokenize at the point of capture — the gold standard is a processor-hosted iframe so the raw value never reaches your servers. Propagate tokens downstream and re-scope every token-only system out of the compliance inventory in writing. Design erasure requests around the vault — deleting one vault row answers a GDPR request; downstream token-only systems need no touch.

Worked redesign: PulseBill stores `card_number` as envelope-encrypted ciphertext across five copies, all SAQ D despite encryption. Switching to vaulted tokenization replaces `card_number` with `card_token`; the raw PAN never reaches PulseBill's servers at all, only the processor's hosted field and its own vault ever see it. Vaulted beats vaultless here specifically because nothing downstream depends on the 16-digit format, so FPE buys nothing while its key-regenerates-everything risk is pure downside — and vaulted lets support revoke one customer's card by deleting one row. Result: Postgres, its replica, the backup, and the analytics warehouse all drop out of PCI scope entirely; PulseBill's own checkout flow drops from SAQ D to SAQ A-EP.

### Pitfalls

Calling vaultless FPE "not encryption" and assuming automatic scope exclusion — auditors look at whether the system can reverse the value, not the label. Leaving the token vault unguarded, recreating a leaked-master-key blast radius with a network hop in front. Confusing masking with removing data — the real value is one query away. Believing tokenization removes all obligations at the point of initial capture. Treating a consistent token as harmless when it becomes a cross-system correlation key. Format-preserving tokens mistaken for real values by downstream validation. Skipping rate limits and audit logging on detokenization. Treating tokenization as "just a payments thing." Leaving the raw value in logs before tokenization happens. Under-provisioning token uniqueness, risking collisions. Assuming a vendor's PCI attestation covers your own integration mistakes.

**Prove it:** Redesign one real reversibly-stored sensitive field as vaulted or vaultless tokenization, with a before/after data-flow diagram and a compliance-scope table naming exactly which systems fall out and why.

---

## Level 9 — Encryption in Use, Honestly

**Capability:** Give an honest assessment of an encryption-in-use proposal — what attacker it defeats, what it doesn't, whether decrypt-to-use still applies.

**Concepts:** confidential computing as an umbrella term; TEEs/enclaves and remote attestation; homomorphic encryption's real spectrum and limits; secure multiparty computation; the decrypt-to-use limit.

### Teaching

Every earlier rung protected data sitting still or moving. Neither describes the moment data is actually useful — a record earns its keep when some process reads or computes on it, and that's the moment classical encryption has always had to step aside. "Encryption in use" tries to shrink that exposed moment via two engineering bets: put the desk inside a vault only a verified worker can enter (a TEE), or do the work through the envelope without opening it (homomorphic encryption). Both are real and both are among the most over-marketed terms in security. The skill isn't knowing they exist — it's saying precisely which attacker a vendor's "we can never see your data" pitch defeats, which it doesn't, and whether it's worth the complexity over a boring control you already have.

**Confidential computing** (Confidential Computing Consortium, Intel/AMD/Microsoft/Google) is hardware-based techniques keeping data encrypted in memory while computed on, with cryptographic proof of what code is running before secrets are released. **TEEs/enclaves** are the mechanism — a hardware-isolated CPU region, key never leaving the chip, invisible even to the hypervisor. Implementations: Intel SGX (app-level, historically most attacked), AMD SEV-SNP/Intel TDX (whole-VM), ARM TrustZone; cloud products like AWS Nitro Enclaves.

**Remote attestation** makes a TEE trustworthy to an outside party: the enclave produces a signed measurement of its exact code at startup; a verifier compares it to the approved value; only on a match is a decryption key released over an attested channel. Genuinely defeats: a malicious cloud insider, a compromised hypervisor, a malicious co-tenant. Does **not** defeat: bugs in the enclave's own code (SQLi still leaks, TEE or not); side-channel attacks (SGX has a rough CVE history — Foreshadow/L1TF, Plundervolt, cache-timing recoveries); the attestation root of trust itself (you're trusting the chip vendor's firmware/signing); or anything after a result leaves the enclave — plaintext again the instant it crosses out.

**Homomorphic encryption (HE)** computes directly on ciphertext, producing a result that decrypts to the same answer as computing on plaintext — plaintext never materializes. Three real tiers, commonly conflated: **partially homomorphic (PHE)** — one operation, unlimited times (Paillier for addition), mature and in production. **Somewhat homomorphic (SHE)** — a limited number of mixed operations before noise breaks decryption. **Fully homomorphic (FHE)** — arbitrary computation via bootstrapping (Gentry, 2009), but 1,000x–1,000,000x slower than plaintext, with large ciphertext expansion and only additions/multiplications mapping cleanly — comparisons and branching are awkward-to-impossible. FHE shows up narrowly today (private set intersection, genomic-matching research, specifically re-architected ML inference) — nobody runs a general web app under it. A sibling worth naming: **secure multiparty computation (MPC)** splits computation across parties with no one seeing another's input — also slow and narrow, used for threshold signing.

**The decrypt-to-use limit** is what this whole guide has built toward: an app that legitimately uses data must, at some point, hold usable plaintext. Encryption in use shrinks the *where* and *who*, not that requirement. Without confidential computing, plaintext exists across the whole trusted computing base (TCB) — app, OS, hypervisor, every admin. With a TEE, it shrinks to "the chip vendor plus the attested code" — not zero — and a result leaving the enclave is plaintext again in the ordinary world. With true FHE, plaintext never exists anywhere — the only approach removing decrypt-to-use entirely, and precisely why it's so impractical. **Confidential computing shrinks the TCB — it does not eliminate it.**

Evaluation workflow: name the actual attacker in one sentence, or you can't evaluate the control. Map the workload's operations to the tech — arbitrary logic is TEE territory, narrow math with zero hardware trust allowed is HE's narrow band, and even then budget for performance being a hard blocker. Identify the residual trust anchor. Price the complexity — attestation infrastructure, enclave tooling, ongoing CVE monitoring, vendor lock-in. Compare against a simpler lower-rung control — envelope encryption, field-level encryption, and audit logging often get 90% of the risk reduction for a fraction of the cost. Decide, document, and set a revisit cadence in a fast-moving space.

Worked assessment: a GPU cloud runs inference on patient X-ray images, and isn't a fully trusted HIPAA associate. Proposed control: AWS Nitro Enclaves, DEK released only after attestation. Defeated: a compromised GPU-cloud employee, hypervisor, co-tenant. Not defeated: a bug in our own inference container, a side-channel against that hardware, anything after the result leaves the enclave, or a subpoena served on us rather than the provider. Complexity: an attestation-verification service, enclave tooling, ongoing CVE monitoring. Verdict: justified — the named attacker is exactly what TEEs are good at, and a simpler control can't close the "inference requires decrypted pixels in memory" gap — but it does not mean the provider can never see our data unqualified.

### Pitfalls

Attestation theater — releasing keys to any enclave with a valid vendor cert, not a specific pinned measurement, collapsing the whole "don't trust the host operator" story. HE scope creep — an unsupported operation gets a "temporary" plaintext fallback that quietly kills the whole guarantee. Treating enclave code as automatically secure — a TEE raises the wall, doesn't clean the room. Ignoring the side-channel track record. Marketing capture — unqualified "we architecturally cannot see your data" claims deserve pushback naming the attacker model. Sizing FHE for branching/non-polynomial workloads that were never going to fit. Skipping the boring alternative — months on confidential computing for a threat field-level encryption plus IAM would have closed cheaper. Forgetting the key-release policy is itself the trust boundary.

**Prove it:** Write the five-section honest assessment for one real or realistic encryption-in-use proposal: workload, proposed control, attacker defeated, attacker NOT defeated, complexity added, verdict.

---

## Level 10 — The Architect: An Org-Wide Data Protection Program

**Capability:** Run classification mapped to controls, centralized key governance, compliance mapping, a crypto-agility roadmap, and rehearsed incident response as one program.

**Concepts:** data classification (tiers, criteria, ownership); classification-to-control mapping; centralized key governance (root of trust, domain-scoped KEKs, encryption context); compliance mapping done in the right order; crypto-agility roadmap; rehearsed incident response.

### Teaching

Every earlier lesson answers "how do I protect this thing, at this hop?" for one layer — any senior engineer can answer that for their own service. The architect's job: with forty teams each making that same good local decision independently, does the company actually know what data it has, what protects each kind, who can turn a key, and what happens the first hour after a leak? Usually no — not because any one decision was wrong, but because nobody owns the *shape* of all the decisions together. One team field-encrypts SSNs; another storing the same SSN in a support tool doesn't, because nobody told them it was regulated; a third hand-rolls a key in a `.env` file because provisioning real KMS access took two sprints. Like city building codes versus a single blueprint — a blueprint says this room gets a fire door; code says every room of this occupancy class in every building gets one, inspected on a schedule. Levels 1–9 are blueprints; this lesson is the code.

Five parts, composing in order:

**1. Data classification** — 3–4 objective tiers: **Public** (fine if it leaks), **Internal** (low individual harm), **Confidential** (materially affects a person or the business), **Restricted** (regulated or serious harm — SSNs, PHI, PANs, credentials, biometrics). Classification attaches to *data*, not systems — one database can hold Internal and Restricted columns side by side.

**2. Classification-to-control mapping** — the table turning a tier into a buildable requirement (transit, at-rest, field-level, tokenization, logging, retention per tier) — the direct payoff of Levels 2–9. Without it, classification is a label with no teeth.

**3. Centralized key governance** — one KMS/HSM root of trust, a key hierarchy domain teams plug into instead of rolling their own, consistent IAM-role access (not shared secrets — Level 6's anti-pattern), centralized audit logging. An **encryption context** (e.g., `tenant_id`) bound into IAM conditions ensures a decrypt call can't be replayed against another tenant's data.

**4. Compliance mapping** — shows, line by line, which regulatory requirement (PCI-DSS, HIPAA, GDPR, SOC 2) each existing control satisfies. Built in this order, compliance is a *report generated from a real system*. Built backwards from an audit questionnaire, you get security theater.

**5. Crypto-agility and incident response** make the program durable: the ability to swap an algorithm/key without a company-wide migration, and a rehearsed plan for the day a key *is* compromised — a "when," not an "if," at scale.

Workflow: inventory data from actual systems (schema dumps, bucket contents, subprocessor lists) — shadow data stores are where the worst gaps hide. Define tiers with objective criteria and examples. Classify every dataset with the business/data owner making the call, security reviewing — required in the new-data-store checklist. Build the tier-to-control mapping as one versioned table. Design the key hierarchy and governance model. Map the system to each regulation, marking every gap explicitly — a mapping with zero gaps rarely survives a real audit. Build the crypto-agility roadmap by grepping the code for actual algorithms in use and dating migrations. Write and rehearse the incident-response runbook as a tabletop exercise. Make classification and key provisioning gates in the new-service lifecycle, not retrofits.

Worked example (Northwind Clinic, now HIPAA + PCI-DSS + GDPR): the Restricted row is load-bearing — TLS 1.3-only with mandatory mTLS, TDE plus a domain-managed KEK, field-level envelope encryption, tokenized PANs never touching Northwind's own database, every read logged, crypto-shredding on erasure. Tokenizing PANs removes Northwind's own systems from PCI's cardholder-data scope almost entirely — bigger than any encryption scheme alone. The governance model gives each domain its own KEK, provisioned self-service against one root of trust no product team can console into, with encryption-context IAM conditions and a RACI split (security Responsible for KMS infra, each domain Accountable for its own KEK's contents). The compliance mapping deliberately keeps a real gap visible: error-logging middleware still captures raw PHI into a third-party APM with no BAA covering that path, which alone would forfeit HIPAA's safe harbor regardless of database encryption quality — naming that gap with an owner and ticket is the artifact doing its job. The crypto-agility roadmap dates concrete migrations (replacing a no-auth-tag AES-CBC wrapper with AES-GCM, dropping TLS 1.2 CBC ciphers, ciphertext versioning as a prerequisite for everything after it, an exploratory post-quantum pilot for long-retention PHI). The incident-response runbook runs six rehearsed phases: detect (0–15 min, SIEM alert), contain (15–60 min, deny further calls, revoke the credential), assess blast radius (1–4 hrs, query logs by encryption context — fast only because per-tenant DEK boundaries exist), remediate (4–24 hrs, new key, re-encrypt), notify (parallel — the regulatory clock starts at detection, not containment), post-mortem within a week.

### Pitfalls

Classification with no enforcement teeth — a label changes nothing unless something checks new services actually used the right controls. Decentralized, ad-hoc key management — the single most common reason a program fails to be org-wide, usually because the central path takes too long to provision. Treating the compliance mapping as the source of truth instead of a report generated from it. No crypto-agility, discovered only when a CVE or auditor forces a migration under time pressure. A key-compromise runbook never rehearsed — the gap between "a document" and "a capability" only shows up in a drill. Overclassifying everything as Restricted, producing fatigue and drowning the KEKs that actually matter. One company-wide KEK "for simplicity," giving every compromise a blast radius of "everything." Confusing "compliant" with "secure" — PCI/HIPAA/GDPR are floors, not ceilings; a program built to exactly satisfy them will pass an audit and still miss the gaps Levels 1–9 spend their depth on.

**Prove it:** Produce the six-part artifact for a real or realistic org: a classification scheme with examples, a classification-to-control mapping, a key-governance model with a real IAM policy, a compliance mapping naming a real gap, a dated crypto-agility roadmap, and a phased incident-response runbook.

---

## Glossary

- **AAD** — context (table/row id) bound into authenticated ciphertext so it can't be copied to a different row and still decrypt.
- **ACME** — the protocol (RFC 8555) behind Let's Encrypt for automated cert issuance/renewal.
- **Always Encrypted / CSFLE** — driver-level field encryption where the key never reaches the DB server process, unlike `pgcrypto`-style functions.
- **Anonymization** — irreversible removal of identifying capability; genuinely anonymized data falls outside GDPR entirely.
- **Archive (lifecycle)** — offline retention of a deprecated key for compliance/recovery; still reversible, unlike destroy.
- **Blast radius** — how much data a single compromised credential, key, or copy exposes.
- **Blind index** — a deterministic, one-way keyed token (HMAC) beside a randomized ciphertext, supporting equality lookup.
- **BYOK / HYOK** — bring/hold your own key. BYOK: key material generated externally, imported into the provider's KMS. HYOK: key material never leaves your infrastructure; the provider calls out for every unwrap.
- **CA / PKI** — Certificate Authority; the trust system making the certificate chain verifiable.
- **CDE** — cardholder data environment, PCI-DSS's scope of systems touching card data.
- **CMK** — a KMS key you create and control the policy/rotation of, vs. a provider-managed key.
- **Confidential computing** — the umbrella term for hardware-based encryption-in-use.
- **Crypto-agility** — swapping algorithms/keys without a ground-up rebuild.
- **Crypto-period** — the authorized lifetime of a key for encrypting new data.
- **Crypto-shredding** — destroying a key to render everything it encrypted permanently unrecoverable.
- **Data at rest / in transit / in use** — the three states, each with a different attacker profile.
- **Data classification** — a scheme labeling data by sensitivity tier, driving which controls apply.
- **DEK** — the key that directly encrypts/decrypts the actual data.
- **Deterministic vs randomized encryption** — same ciphertext every time (indexable, leaks equality) vs. different every time (semantically secure, unqueryable).
- **Detokenization** — reversing a token to its real value via a vault call or keyed decrypt.
- **Encryption context** — metadata bound to a KMS call so ciphertext/credentials can't be replayed against a different tenant.
- **Envelope encryption** — the DEK-encrypts-data, KEK-encrypts-DEK two-layer pattern.
- **FDE** — full-disk encryption; protects powered-off or removed media only.
- **Forward secrecy** — a compromised long-term key can't decrypt previously recorded sessions, via ephemeral key exchange (ECDHE).
- **FPE** — format-preserving encryption; ciphertext shaped like the plaintext; the mechanism behind vaultless tokenization.
- **HE** — homomorphic encryption; computation directly on ciphertext; partial/somewhat/fully are the maturity tiers.
- **HSM** — tamper-resistant hardware generating/storing keys without exposing raw material.
- **HSTS** — a header forcing browsers to never attempt plain HTTP to a host again.
- **KEK** — the key that wraps/unwraps DEKs, held in a KMS/HSM.
- **Key lifecycle** — generate/activate/use/deprecate/archive/destroy.
- **KMS** — a centralized service generating, storing, rotating, and access-controlling keys.
- **Masking** — irreversibly obscuring part of a displayed value while the full value remains stored; a UI control.
- **mTLS** — both client and server present and validate certificates.
- **Pseudonymization** — GDPR's term for identifiers re-linkable only via separately held info; still personal data under GDPR.
- **Revocation** — invalidating a secret so future checks fail; no data migration needed.
- **Rotation** — replacing a key and transitioning protected data to it.
- **Secret** — a credential verified by comparison; compromise fixed by revocation.
- **SSE** — server-side (object storage) encryption applied before writing, removed before returning.
- **TDE** — database-engine-level encryption of files/logs/backups on disk.
- **TEE / enclave** — a hardware-isolated CPU region, memory encrypted, inaccessible even to privileged host software.
- **TLS termination** — the hop where encrypted traffic is decrypted back to plaintext.
- **Tokenization** — replacing a sensitive value with a surrogate with no exploitable relationship outside one reversal system.
- **Trusted computing base (TCB)** — everything that must be trusted for a security guarantee to hold.
