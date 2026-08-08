Data Protection. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/high-level-lesson.md)
5. [Rest Transit And Use](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/lessons/L01-rest-transit-and-use.md)
6. [Tls In Transit](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/lessons/L02-tls-in-transit.md)
7. [Encryption At Rest](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/lessons/L03-encryption-at-rest.md)
8. [Envelope Encryption And Kms](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/lessons/L04-envelope-encryption-and-kms.md)
9. [Field Vs Storage Level](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/lessons/L05-field-vs-storage-level.md)
10. [Secrets Vs Keys](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/lessons/L06-secrets-vs-keys.md)
11. [Key Rotation And Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/lessons/L07-key-rotation-and-lifecycle.md)
12. [Tokenization And Minimization](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/lessons/L08-tokenization-and-minimization.md)
13. [Encryption In Use](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/lessons/L09-encryption-in-use.md)
14. [Org Wide Data Protection Program](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/lessons/L10-org-wide-data-protection-program.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/dictionary.md)
18. [Design](https://github.com/benstrumeyer/Study-Guide/blob/main/data-protection/_design.md)


Part 1. Index.

Data Protection, Encryption at Rest, in Transit, and in Use.

A practical map through protecting data across its three states, at rest, in transit, and in use, from TLS and envelope encryption through KMS, key rotation, tokenization, and the honest limits of confidential computing. The goal isn't reciting "we encrypt everything"; it's naming exactly which attacker each control defeats, choosing the right granularity (storage level vs field level) for a given data class, and running key lifecycle and incident response like a discipline rather than an afterthought.

Map.
Rubric
Concepts
Dictionary

Lessons.
Where Data Actually Lives, Rest, Transit, and Use
TLS and Encryption in Transit
Encryption at Rest, Disk, Database, and Object Storage
Envelope Encryption and KMS for Application Data
Field Level vs Storage Level Encryption
Secrets vs Keys, Two Objects, Two Lifecycles
Key Rotation and Lifecycle Management
Tokenization and Data Minimization
Encryption in Use and the Limits of the Model
The Architect, An Org Wide Data Protection Program


Part 2. Rubric.

Data Protection, Self Assessment Rubric.

Rate yourself 1, 10 on each dimension. Be honest about what you can actually design and defend under questioning, not what you have read about once. The bands are: 1, 3 (Beginner, knows the words), 4, 6 (Practitioner, can apply one control to one real system), 7, 8 (Advanced, can scope what a control does and doesn't cover, and design across trade offs), 9, 10 (Architect, runs the control as an org wide, governed program).


Part 3. Concepts.

Data Protection, The Route Up.

Ten rungs from "is this encrypted?" as a vague yes/no to running an org wide data protection program. Each rung depends on the one below it: the three state frame (rung 1) is the lens every later rung applies; envelope encryption (rung 4) generalizes the KEK/DEK pattern that key lifecycle (rung 7) then manages; tokenization (rung 8) and encryption in use (rung 9) are both answers to "what if encrypting in place isn't enough"; the architect rung (10) is where classification, governance, compliance, and incident response fuse into one program.
The three states of data. At rest, in transit, and in use are a threat model frame, not a checklist item, "encrypted" only means something once you name the state and the attacker it defeats.
Encryption in transit. The TLS handshake, the certificate chain of trust, and mTLS for service to service calls, plus the honest audit of where traffic silently goes unencrypted internally, at load balancer termination points and beyond.
Encryption at rest. Full disk encryption, transparent data encryption (TDE), and object store server side encryption defend against media theft; they say nothing about app layer or credential compromise, and knowing that boundary is the actual skill.
Envelope encryption, generalized. The DEK/KEK pattern moves from protecting a single secret to protecting bulk data, a data encryption key per record, tenant, or file, wrapped by a key encryption key in a KMS, with customer managed vs provider managed keys (BYOK/HYOK) as the governing decision.
Granularity: storage level vs field level. Transparent storage level encryption is cheap and broad; field level application encryption is precise but costs queryability, deterministic vs randomized ciphertext is the knob that trades searchability for protection.
Secrets vs keys. A secret proves identity or access and gets revoked when compromised; a key protects data and gets rotated or deprecated, two different objects with two different lifecycles, and conflating them is where designs quietly break.
Key lifecycle management. Generate, activate, use, deprecate, archive, destroy, plus crypto period, DEK vs KEK rotation strategy, lazy vs eager re encryption, crypto shredding as a deletion mechanism, and crypto agility as the property that makes all of this survivable.
Tokenization and data minimization. Instead of encrypting sensitive data in place, remove it from the system's blast radius entirely, vaulted vs vaultless/format preserving tokenization, which shrinks compliance scope as a direct side effect.
Encryption in use, honestly. Confidential computing, TEEs/enclaves, and homomorphic encryption promise to protect data while it's being computed on; this rung is about knowing where that promise is real today, where it's marketing, and that the running app must still decrypt to use the data.
The architect: an org wide program. Data classification mapped to controls, centralized key governance across teams, compliance mapping (PCI DSS/HIPAA/GDPR), a crypto agility roadmap, and a rehearsed key compromise incident response, the staff level system view that ties every earlier rung into one governed program.


Part 4. High Level Lesson.

Data Protection, The Route Up.

Data protection is not "is it encrypted, yes or no." It's a set of specific, composable engineering decisions, what state is the data in, what attacker are we naming, what mechanism closes that gap, and what does it cost. This lesson takes you from the single honest question ("which copy, in which state, against which attacker?") to running data protection as a governed, org wide program spanning classification, key custody, compliance, and incident response.

By the end you'll be able to: trace one sensitive field through every physical copy it makes and name the real gap in each; design TLS/mTLS and at rest encryption correctly and know exactly what each does and doesn't stop; build envelope encryption (DEK/KEK) with a deliberate blast radius target; choose field level vs storage level encryption per column, including deterministic vs randomized ciphertext; correctly separate "secret" from "key" so you revoke vs. rotate correctly; run a full key lifecycle including rotation and crypto shredding; use tokenization to remove data from a system's blast radius, shrinking compliance scope as a side effect; give an honest, non marketing assessment of confidential computing and homomorphic encryption; and run all of it as one governed, org wide program.

Each level depends on the one below it. The three state frame (Level 1) is the lens every later level applies. Envelope encryption (4) generalizes the DEK/KEK pattern that key lifecycle (7) manages over time. Tokenization (8) and encryption in use (9) both answer "what if encrypting in place isn't enough." Level 10 fuses classification, governance, compliance, and incident response into one program.

How to use this lesson.

Read it top to bottom once, it's built for teaching aloud, level by level, using each "Prove it" line as a pause point to try the artifact yourself. Come back to any level as reference; the Glossary carries every term.

The 10 Level Map.

Level 1, The Three States of Data.

Capability: Name the three states data can exist in and, for a real system, say which states are protected and which attacker each control stops.

Concepts: data at rest / in transit / in use as a threat model frame; the multi copy problem; "encrypted" as a fact about a hop, not a system; TLS termination; naming the specific attacker.

Teaching.

"Is our data encrypted?" has no yes/no answer. The honest answer is "which copy, in which state, against which attacker?" A flat "yes" answers a compliance question, not a security one.

Picture an SSN on paper: locked in a filing cabinet (at rest, stops someone grabbing the folder), carried in a sealed envelope (in transit, stops interception en route), or open on a desk while a clerk types it in (in use, nothing protects it, because the clerk must read it to do the job; that's the point of the clerk existing). A building can have an excellent vault and sealed envelope couriers and still leak constantly, because every clerk reads it in the clear, and nobody asked who's allowed to be a clerk or how many desks a copy visits.

Data at rest: persistent storage, not moving, not loaded into a process, database heap files, S3 objects, EBS blocks, backups, Kafka log segments, Redis snapshots, a file. Threat: someone getting the storage medium, a stolen disk, a misconfigured bucket, a leaked backup. Data in transit: crossing a network boundary between processes that don't share memory. Threat: someone on the wire, a tap, a compromised router, a tenant sharing a segment. Data in use: loaded into a running process's memory, actively read/transformed. Threat: someone with access to process memory, root on the host, a hypervisor operator, a debugger, a core dump.

Two consequences matter more than the definitions. First: one logical field has many physical copies, each independently in its own state. Trace an SSN: an HTTPS body (transit), a variable in a handler (use), a row in the primary DB (rest), a row on the replica moments later (rest, a second copy), a line in a debug log shipped to a third party APM (rest, a third copy, often unencrypted), a field in last night's backup (rest, a fourth copy, maybe under different key management), a value replicated to a DR region (transit then rest, a fifth copy). "We encrypt our data" rarely specifies which of these copies the claim covers.

Second: "encrypted" is a fact about a hop, not a system. TLS on the public load balancer says nothing about whether it talks to the app server over plaintext internally, TLS termination, the hop where encryption is decrypted back to plaintext. A config that terminates TLS publicly and forwards to looks fine to a scanner hitting the public endpoint, because the internal hop was never evaluated. Volume encryption on a database says nothing about whether a DBA running sees plaintext, they do, because returning plaintext to authenticated callers is the point of a queryable database.

Workflow: pick one sensitive field, not the whole system. Draw the actual data flow hop by hop, including logging middleware, error trackers, analytics pipelines, backups, replicas, any ad hoc query path. Classify every arrow as transit, every box as rest, every process boundary as use. For each state, name the specific attacker, the on call SRE with prod DB creds, the cloud provider's own staff, whoever finds a decommissioned laptop. No specific role in mind means you've named a slogan, not a risk. Mark each state protected, assumed protected but isn't, or unprotected, the middle category is where incidents live. Prioritize by ease of attacker access, not drama: "in use" sounds scariest but usually needs host compromise; a plaintext SSN in a broadly searchable third party log is often the easier real compromise, and it's "at rest," the state everyone assumes is solved.

Worked trace (Northwind Clinic, telehealth intake): Browser becomes ALB is TLS, protected. ALB becomes app server is plaintext internally, unprotected and assumed protected ("it's internal"). Inside the app process the SSN sits decoded in memory, an honest, acknowledged gap. RDS has storage encryption on, stops stolen volume, does nothing against the SQL access attacker, the realistic SaaS threat, though "the database is encrypted" reads fine on a SOC 2 form. A debug middleware logging req.body on errors ships the SSN in plaintext to Datadog, badly assumed protected, since nobody thought of an error log line as a copy of the SSN. Nightly pg dump backups have SSE S3 on, protecting stolen disk style access only, whether the backup's key management matches production was never verified.

Pitfalls.

Treating "encrypted" as one system wide fact instead of asking "which copies, against whom?" Confusing at rest encryption with access control, it stops stolen media, not a query through the normal app interface with valid credentials, which is how most breaches happen. Assuming TLS termination secures the whole path, "we use HTTPS" is a claim about hop 1 only. Forgetting backups, logs, caches, and replicas are separate copies, often weaker than the audited primary. Believing "in use" closes the way rest/transit can, an app must decrypt to be useful; the honest answer is usually "unprotected, and here's why that's acceptable." Not naming the attacker, a slogan, not a threat model. Assuming internal network traffic is inherently trusted. Auditing the primary system and calling the field "handled" when a weaker copy exists elsewhere.

Prove it: For one real system, trace one sensitive field hop by hop (including logs, backups, replicas, third party tools) and produce a table: state, location, named attacker, protected/unprotected/assumed protected but isn't.

Level 2, Encryption in Transit.

Capability: Explain the TLS handshake and chain of trust, design mTLS, audit where internal hops silently go unencrypted.

Concepts: the TLS handshake (1.2 vs 1.3); certificate chain of trust/PKI; mTLS; TLS termination points; forward secrecy; confidentiality vs authentication.

Teaching.

Picture a sealed envelope relayed through couriers: you seal it, courier number 1 opens it at a depot and reseals it for courier number 2, and past the loading dock, someone walks it over unsealed because "it's inside the building." That's TLS in a real system: "encrypted" is a claim about one leg of a relay, not the whole journey. Every hop, browser to CDN, CDN to load balancer, app server to database, app server to a log shipper, is a separate decision.

Two things get conflated: confidentiality (nobody reads the bytes) is what "TLS" usually means; authentication (the other end is who it claims to be, cryptographically) is what a validated chain and mTLS buy, and it's what people skip wiring internal services in a hurry. Encryption without authentication is real, a self signed cert with validation disabled is scrambled bytes going to a MITM who happily re encrypts.

The handshake. TLS 1.2 is a 2 round trip negotiation; TLS 1.3 collapses this to 1 by having the client guess a key exchange group up front, so the server responds with cert, verification, and a derived key in one flight. TLS 1.3 also removed static RSA key exchange entirely, so every 1.3 handshake gets forward secrecy by construction.

Certificate chain of trust (PKI). Your server holds a leaf certificate signed by a CA via an intermediate, whose cert is signed by a root baked into the OS/browser trust store. The client verifies each signature up the chain, checks validity windows, and checks the leaf's SAN matches the hostname dialed. Public CAs issue short lived certs on purpose (Let's Encrypt: 90 days) to force automation via ACME (RFC 8555); Certificate Transparency logs make mis issuance detectable.

mTLS adds a client certificate the server validates the same way normal TLS validates the server, the standard pattern for service meshes (Istio, Linkerd) authenticating service to service calls via short lived certs (often SPIFFE/SPIRE identities, rotated hourly) instead of a long lived API key that can leak.

TLS termination points, where encryption actually stops is the crux of the honest audit. TLS is terminated and maybe re established at every hop that needs to read traffic: a CDN terminates the client's TLS for caching/WAF, then either re encrypts to origin (recommended) or passes plaintext (common misconfiguration). A load balancer terminates on its listener, then forwards to backend targets over HTTP unless an HTTPS target group is explicitly configured. Internal service calls are commonly plain HTTP because "internal" got treated as synonym for "safe." Postgres's sslmode is worth memorizing: disable (none), allow/prefer (may silently fall back to plaintext, prefer is a quiet trap), require (encrypts, doesn't verify the chain, any MITM cert succeeds), (verifies chain, not hostname), (the only fully safe setting).

Forward secrecy. Some TLS 1.2 cipher suites encrypted a premaster secret with the server's long term RSA key, meaning a future private key compromise decrypts every past recorded session ("harvest now, decrypt later"). Forward secrecy closes this via ephemeral Diffie Hellman (ECDHE), a session specific key discarded after the connection. TLS 1.3 made this mandatory.

Audit workflow: pick one real, multi system request (login, checkout). Enumerate every hop, including DNS, CDN, LB, internal service calls, DB, cache, queue, third party API, logging pipeline. For each: TLS or plaintext? Version/cipher? Terminated and re encrypted or passthrough? One way or mTLS? Use / for live endpoints, read the actual LB listener config (don't guess), tcpdump to settle DB hop arguments, check the deployed sslmode. Diagram it, flag the worst finding with a remediation ticket. A worked audit typically finds 2 3 of 8 hops plaintext or unverified once traced, that gap is the whole point.

Pitfalls.

Conflating infra level link encryption with your app's actual TLS posture. TLS termination at the edge creating a false "it's all HTTPS", the single most common real audit gap. mistaken for full protection, it encrypts but doesn't verify. Cert validation disabled in code from local dev and never removed. Legacy TLS 1.0/1.1 and CBC mode ciphers left enabled (BEAST, POODLE, no forward secrecy). "It's inside our VPC so it's fine", segmentation controls who can route in, not what someone already inside can read. mTLS cert rotation left manual and undocumented, failure mode is a hard outage, not a quiet gap. Logging/metrics pipelines shipping PII in plaintext because "logging" doesn't feel like "the application." Treating "in transit" as satisfied by the client facing hop alone.

Prove it: Trace one real request end to end, diagram every hop labeled encrypted/plaintext/mTLS, and produce the annotation table naming the risk at each weak leg.

Level 3, Encryption at Rest.

Capability: Enable FDE/TDE/SSE and state precisely what each defends against (media theft) and what it doesn't (app layer or credential compromise).

Concepts: FDE, TDE, SSE; the shared "media theft" threat model; provider managed vs customer managed keys (foreshadowing Level 4); the Capital One breach.

Teaching.

Three ways to get your data: walk out with a hard drive; get root, a valid DB session, or an authenticated API call; or exploit the app and read data the way it does. At rest encryption exists almost entirely to stop the first. It's a lock on a filing cabinet, steal the cabinet, get unreadable paper; have a key to the office and open the drawer, and the lock never mattered, because it opens for anyone allowed in the room, and the "room" is the OS, the DB engine, or the storage API. "Transparent" does the work here: the app, the DBA, the query all see plaintext, because nothing above the storage layer notices encryption exists.

FDE operates at the block device layer (LUKS/dm crypt, BitLocker, EBS/Persistent Disk encryption). The kernel holds the key, unsealed at boot, and decrypts every block on read. Stops: a stolen drive, a decommissioned SSD, a lost laptop. Doesn't stop: a running, mounted instance, anyone with OS access (SSH, RCE, root) reads plaintext with zero extra effort.

TDE operates inside the database engine (SQL Server, Oracle, MySQL/InnoDB natively; Postgres has none, so FDE on the volume substitutes). The engine encrypts data files, logs, backups on disk, decrypting into the buffer pool on read, a DBA's sees plaintext. Stops: raw data file theft, unencrypted backups, forensic recovery. Doesn't stop: a valid credential, SQL injection, an over privileged role, a compromised DBA account, all get a live decrypted connection.

SSE is the object storage version (S3's SSE S3/SSE KMS/SSE C; Azure/GCS by default). Stops: physical media theft at the provider. Doesn't stop: a public bucket, an over permissioned IAM role, a leaked key or presigned URL, all authenticate at the API layer, which SSE sits entirely below.

The pattern: the threat model is media theft, full stop, not "someone got in," not "an attacker has valid credentials," just physical possession of the medium disconnected from the system that reads it. Key custody matters too: a provider managed key gives encryption but no independent audit trail or revocation; a customer managed key (CMK) gives your own policy, rotation, and revocation, the difference PCI DSS and HIPAA audits actually care about.

Workflow: inventory every place data lands on disk, buckets, backups, replicas, queue/cache persistence, local instance disks, log storage. Check the mechanism is actually enabled, not just supported. Determine key custody. Confirm backups and derived copies inherit protection, turning on StorageEncrypted doesn't retroactively encrypt old snapshots, and an mongodump pulled to a laptop "for a quick look" is now unencrypted regardless of the managed service. Write the threat model paragraph naming the attacker, what's covered, what isn't.

The Capital One pattern: S3 data was encrypted at rest the whole time, exactly as documented. It didn't matter, a misconfigured WAF got the attacker temporary credentials for an over permissioned IAM role with legitimate access, and the API decrypted on request like for any authorized caller. At rest encryption was never the control that could have stopped it, because the attacker never touched the media.

Pitfalls.

Treating "encrypted at rest: yes" as a security control instead of a checkbox. Old snapshots/backups predating the encryption toggle staying unencrypted. Assuming TDE stops a DBA or app layer attacker. SSE C confusion, it needs the client to supply the key; if nothing does, nothing happens. Provider managed keys presented as equivalent to CMKs for compliance. FDE protecting only powered off/removed disks, RCE on a running instance gets plaintext just as easily as unencrypted. Forgetting data leaving the store boundary, debug logs, core dumps, local dev copies, CSV exports. Encrypted data files but unencrypted WAL/redo logs. Confusing storage level encryption with the app layer gap only field level encryption or tokenization (Levels 5, 8) can close.

Prove it: Pick one real data store, confirm what's actually enabled, and write the one paragraph threat model statement naming key custody, coverage, and what the realistic breach path bypasses.

Level 4, Envelope Encryption, Generalized.

Capability: Design envelope encryption (DEK/KEK) for bulk data with a chosen granularity, and choose CMK vs provider managed vs BYOK/HYOK.

Concepts: the DEK/KEK pattern and why it generalizes; KMS as an org wide authority; CMK vs provider managed; BYOK vs HYOK; DEK granularity as the central blast radius decision.

Teaching.

You need confidentiality at rest, but can't hand every service a shared key, and can't ask a remote KMS to encrypt the actual bytes of every row on every request, too slow, and your most sensitive payload crosses the network on every read. So split the job: a data encryption key (DEK), a plain AES key, generated locally, used briefly, discarded, does the real work; a key encryption key (KEK), which never leaves a KMS, does nothing but wrap/unwrap DEKs. The KMS call is cheap (wrapping 32 bytes), the plaintext DEK never touches disk, and you now choose DEK granularity independently of the KEK, one KEK can wrap millions of DEKs, each scoped to a record, tenant, or file. That granularity choice is a blast radius decision as much as a cryptography one.

Concretely: data is encrypted locally with a DEK (AES 256 GCM); the DEK is wrapped by a KEK in KMS; the wrapped DEK sits beside the ciphertext; the plaintext DEK is discarded. To decrypt: send the wrapped DEK to KMS, get the plaintext DEK back, use it, discard it again. KMS's API surface is two calls regardless of data size.

KMS as an org wide authority, not a vault: it holds KEKs in HSM backed, non exportable storage; mediates use via IAM (wrap, unwrap, and administer are separable permissions); logs every operation by principal, giving an audit trail at rest encryption never provided; enforces lifecycle centrally (Level 7). The concept maps across vendors (AWS KMS CMK, GCP Cloud KMS Key, Azure Key Vault Key, Vault's transit engine) with the same two core operations regardless of naming.

Provider managed vs CMK. A one checkbox "encrypt at rest" almost always defaults to a provider managed key, encryption, but no IAM policy, no audit log, no independent revocation. A CMK is the same mechanism except you own the key policy, rotation, and deletion, the difference audits care about.

BYOK and HYOK go further. BYOK: key material originates in your own HSM and is imported into the provider's KMS, answers "I don't trust the provider's RNG," but the key still lives in their KMS after import. HYOK: key material never leaves your infrastructure at all, the provider calls out to your external key manager for every unwrap (AWS XKS, GCP EKM), answering "the provider must never be able to decrypt our data, even under legal compulsion." The tradeoff: every decrypt now needs your key manager up, so its outage takes down every encrypted read even though the provider's compute is fine, trading "trust the cloud provider" for "our infrastructure is now a single point of failure."

Design workflow: name the blast radius as a sentence ("if one DEK leaks, at most N records exposed"; "if the KEK leaks, shut off access within X minutes"). Choose DEK granularity from that target. Provision the key (provider managed/CMK/BYOK/HYOK) and write a real key policy, separate principals for wrap/unwrap/administer, no wildcard admin, no Decrypt for a write only role "just in case." Wire write and read paths. Test that disabling the CMK actually blocks reads within the stated window. Plan KEK/DEK rotation separately (Level 7).

Worked design: a multi tenant documents bucket, target "a compromised DEK exposes at most one document." One bucket wide DEK fails instantly (all or nothing). Per tenant DEK still exposes a tenant's whole history. Per object DEK meets the target but costs 20M KMS calls at 10M documents. The winning design is a two level envelope: one org CMK wraps a per tenant KEK (one KMS call per tenant, at provisioning); each document generates a fresh DEK locally (, no KMS call), wrapped by the in memory tenant KEK via local AES KW (also no KMS call). This meets the per document target while keeping KMS volume at "per tenant," making fine granularity affordable at scale. Every tenant KEK unwrap is a real, audited KMS call, a spike in Decrypt volume from a service role is a cheap, high signal alert for bulk exfiltration, and only exists at all with a CMK's per operation logging.

Pitfalls.

Logging or caching the plaintext DEK anywhere collapses the envelope back to "one key protects everything the log/cache touches." Reusing one DEK across records meant to be isolated, undoing the granularity decision. Confusing "encrypted with KMS" with "access controlled", an app layer compromise unwraps keys as easily as a legitimate request if the app's IAM role always has Decrypt. Treating provider managed keys as satisfying a CMK requirement. Over granularizing without a two level envelope and hitting KMS rate limits. Assuming KEK rotation re encrypts data, old DEKs still unwrap fine unless the old version is explicitly retired after a compromise. Single region KMS key as an availability blind spot. Adopting HYOK without pricing your key manager's uptime becoming a hard dependency. Treating envelope encryption as a substitute for reducing what data you hold (that's Level 8's job). Granting Decrypt to a write only role. No tested plan for a failed KMS call.

Prove it: For a real bucket/table with a stated blast radius sentence, design and justify the DEK granularity (with a rejected alternative), write the key policy, and sketch the write/read path.

Level 5, Field Level vs Storage Level Granularity.

Capability: Choose storage level vs field level encryption per column, pick deterministic vs randomized ciphertext, and state exactly what breaks.

Concepts: storage level vs field level as different trust boundaries; deterministic vs randomized encryption; blind indexes; where the key must actually live.

Teaching.

Storage level encryption is a locked warehouse: steal the building, get ciphertext; walk in with a valid badge (a live DB connection), every box is open, the warehouse doesn't distinguish which boxes are sensitive. Field level encryption puts specific boxes in their own safe inside the warehouse, now even a badge holder (a DBA, a SQLi attacker, a restored backup) sees a locked box, needing a second key that deliberately doesn't live in the warehouse.

Storage level (FDE/TDE/SSE) sits below the application; the engine decrypts pages into the buffer cache on read, so every query, index, and join works exactly as if encryption didn't exist. It stops disk/backup theft; it does not stop a live SQL connection, injection, or a compromised app server's normal credentials.

Field level (application level) moves the boundary into the app or a client side driver, before a query leaves the process, using a key the DB never sees (Level 4's pattern). A DB only compromise now yields unreadable blobs for that column, genuinely separate trust domains. The cost: the DB can no longer look inside the column, so WHERE, LIKE, joins, and indexes on it break or need a side channel.

Deterministic vs randomized is the knob. Deterministic: same plaintext, same ciphertext, supports equality lookups and indexes, but leaks equality (frequency analysis on repeated values). Randomized: different ciphertext every time via a random nonce, semantically secure, but useless for anything except retrieval by known primary key.

The practical middle ground is a blind index: encrypt the value randomized (maximum protection), and separately compute a deterministic, one way in a sibling column purely for equality lookup. It leaks equality (shared HMACs share a value) but never the value itself.

Per column workflow: classify the column (PII/PHI/PCI/credential vs non sensitive, if non sensitive, storage level TDE suffices, stop here). Name the actual query need, exact match, range/sort, substring, aggregate, or owner only retrieval. No query need beyond owner retrieval becomes field level randomized, zero query cost. Exact match need becomes randomized payload + blind index. Range/sort/aggregate need becomes usually a sign the field should stay storage level, since field level encryption can't support these without a derived unencrypted proxy column or app side computation that doesn't scale, say this trade off out loud. Decide where encrypt/decrypt actually happens, true application layer encryption happens before SQL serialization, so the DB never sees the key; DB native functions like Postgres pgcrypto's pgp sym encrypt are field shaped but not field level secure, because the key passes through the SQL layer and can end up in slow query logs. SQL Server Always Encrypted and MongoDB CSFLE are the correct references for "the DB never has the key." Trace the column downstream, storage level fields are plaintext the instant they leave the primary's encrypted disk (replicas, CDC, ETL, ORM query logs); field level ciphertext stays opaque through every hop. Write down exactly what breaks.

Worked schema (patients): non sensitive columns stay storage level. email/phone number get randomized payload + blind index, losing LIKE/prefix search, keeping exact lookup. full name goes fully randomized, losing autocomplete and sort, needing a separate app side search index. date of birth gets a blind index only, flagged high leakage risk since its 36,500 value domain makes frequency analysis meaningfully easier. ssn is randomized with no blind index, retrieved only by patient id, never logged. stay storage level deliberately, kept plaintext so reporting keeps working, a documented trade off, not an oversight.

Pitfalls.

Deterministic/blind indexed encryption on a small value domain is nearly as bad as plaintext, flag low cardinality fields explicitly. Putting the key next to the data it protects, defeating the whole point. Discovering the query break in production instead of design. Mistaking DB native encryption functions for application layer security. Forgetting fields fan out to replicas, CDC pipelines, ORM query logs recording bind parameters. Treating a blind index as leak free, it still allows. Underestimating rotation cost, a field level key rotation on a blind indexed column means recomputing every index and re encrypting every row, versus a TDE key wrap swap taking seconds. Field level encrypting a value another table joins against, silently breaking the join since ciphertexts differ even for equal values. Ignoring the KMS round trip on every encrypt/decrypt not served from a cached DEK.

Prove it: For a real schema with one sensitive column, produce the per column decision table (sensitivity, storage vs field level, deterministic vs randomized, exactly what breaks) and a migration/blind index sketch.

Level 6, Secrets vs Keys.

Capability: Given an inventory of protected values, sort each into secret or key and state the correct revoke vs rotate action.

Concepts: secret (identity/access, fixed by revocation) vs key (transforms data over time, fixed by rotation); bounded vs unbounded exposure; hybrids named like secrets but behaving like keys; the "verb test."

Teaching.

An ID card proves who you are, a bouncer checks it, hands it back. Lose it, and cancelling it is simple and total: nothing before the loss is retroactively at risk. A padlock is different, it protects contents over time. Copy the key, and cancelling doesn't help; everything ever locked inside, last week or last year, is readable by anyone holding the copy for as long as they have access to the box.

A secret is the ID card, it proves identity at a bounded, instantaneous moment, and compromise is fixed by revocation: kill it, issue a new one, done. A key is the padlock, it protects data continuously, and compromise is fixed by rotation: new key, plus re securing whatever the old one protected. Conflating the two means revoking something that needed re encryption (quietly leaving data exposed) or "rotating" something that just needed killing.

A secret's job is to be compared at one moment; once verified, it's done its work, compromise has a clean, bounded window from leak to revocation. Revocation is cheap because it touches no data, only what the verifier accepts. Examples: passwords, API keys, session tokens, OAuth secrets. A key is fed into an algorithm transforming data, often for years, compromise is retroactive and unbounded: anyone who captured it can decrypt everything it ever touched, for as long as they can reach that ciphertext. Deleting the key doesn't undo that. Rotation means a new key and, the step teams skip, re encrypting whatever the old one protected. Keys also rotate on a bounded crypto period without any compromise; that routine retirement is deprecation, no longer used for new encryption, still alive decrypt only until everything it wrote migrates.

The four question procedure: (1) Comparison or transformation? is a key; is a secret. (2) What does compromise expose, bounded/forward looking, or unbounded/retroactive? (3) Secret compromised becomes revoke, audit the window, no data touched. Key compromised becomes rotate, then assess/re encrypt whatever it protected, a data exposure incident, not a credential one. (4) Watch for hybrids, a JWT SECRET HMAC signing tokens is technically a key (fed into an algorithm over every issued token), but named like a secret; its lifecycle needs versioning (a kid) rather than a hot swap that instantly invalidates every outstanding token. Classify by what the value does, never what it's called.

Worked inventory: a Stripe API key is a secret (compared by Stripe) becomes revoke via dashboard rotation. A per tenant DEK is a key becomes rotate, re wrap, re encrypt. A KMS master KEK is a key becomes normally rotates transparently; on compromise, emergency re wrap everything it ever wrapped. A session token is a secret becomes revoke via denylist. A JWT SECRET is a hybrid, treated as key becomes rotate with versioning. A TLS private key is a key becomes rotate urgently. A webhook signing secret is a hybrid, treated as key. Every Secret row's "why" uses compared/looked up; every Key row uses encrypts/wraps/HMAC over, that verb test sorts a real inventory fast.

Pitfalls.

Deleting a key like it's a password, every row encrypted under an un migrated DEK becomes permanently undecryptable, an accidental crypto shred of live data. No key versioning on rotation, a hot swap with no kid invalidates every outstanding token at once, looking like an outage. Declaring the incident closed after just changing the key value, the attacker who captured the old key can still decrypt every piece of ciphertext they can still reach, since exposure was retroactive. No inventory of what encrypts what, turning a rotation event into a scramble. One value doing two jobs, revoking it breaks one function while rotating breaks another; split into two independent values. Satisfying a compliance rotation mandate on the wrong object.

Prove it: Build an inventory of every protected value in a real system, classify each with the verb test, and state the correct compromise response action.

Level 7, Key Lifecycle Management.

Capability: Write a full rotation runbook: crypto period, DEK vs KEK strategy, lazy vs eager re encryption, crypto shredding.

Concepts: the six stage lifecycle (generate/activate/use/deprecate/archive/destroy); crypto period and why KEK/DEK cadences differ; managed vs identifier rotation; lazy vs eager re encryption; crypto shredding; crypto agility; emergency rotation.

Teaching.

A landlord owns a 500 unit building; each unit has its own lock (a DEK), and the master key system is protected behind one well guarded master key (a KEK). A tenant moving out gets that one lock re keyed, the building stands, the other 499 tenants never notice. A key isn't a fact asserted once, it's an object with a birth, working life, retirement, and death.

Six stages (NIST SP 800 57's coarser four state model, pre operational/operational/post operational/destroyed, expanded to practitioner granularity): Generate (created in an HSM/KMS, tagged with owner/purpose/crypto period, not yet trusted). Activate (approved, distributed, can encrypt/decrypt). Use (the operational bulk of its life). Deprecate (retired from new encryption, still decrypts old data, the load bearing stage everyone underestimates, since it can sit here a long time under lazy re encryption). Archive (pulled offline but retained, because "nothing decrypts with it now" and "safe to permanently destroy" are different claims, a six month old backup might still need it). Destroy (irrecoverably wiped, the only irreversible stage).

Crypto period is the originator usage span (encrypting new data); NIST separately tracks a longer recipient usage span (decrypting old data), mapping to deprecate. Longer crypto period becomes bigger blast radius if compromised; shorter becomes more rotation events, itself a common self inflicted outage cause. A KEK and DEK get different cadences by blast radius: a KEK protecting every tenant's DEK needs a short, tightly governed period; a DEK's blast radius is already small, so most mature setups rotate it only reactively. Managed rotation (AWS KMS automatic CMK rotation) keeps the same ARN and re wraps transparently, nothing changes for the app. Identifier rotation (a DEK you own, a self managed KEK) mints a new key ID, and you track which ciphertext was wrapped under which version, this is where the operational complexity lives. Typical periods: TLS leaf certs 90 days, 1 year; root CA keys 5, 20 years; TDE keys 1 year; KMS KEKs 1 year, often automatic; per tenant DEKs event driven, not calendar.

Rotation runbook: classify blast radius, setting governance tier and crypto period. Pick the trigger, calendar or event based (offboarding, suspected compromise, algorithm deprecation, a deletion request); mature programs run both. Mint the new version, activate for encryption only; the old moves to deprecated. Choose re encryption strategy: eager (all ciphertext re encrypted immediately, for compromise/deadlines/small datasets, high I/O cost); lazy (new key for new writes only, old migrates opportunistically, for routine rotation/large datasets, but the old key stays live for decrypt indefinitely); hybrid (lazy plus a background sweep with a hard deadline, most production systems). Track key version in the ciphertext's own metadata, the mechanical core of crypto agility, without which lazy rotation is impossible. Monitor and force touch stragglers. Archive once nothing live needs decrypt. Destroy only after the archive window expires, with dual control (M of N approval).

Crypto shredding shortcuts all of that: jump a DEK straight to destroyed the moment its data subject needs forgetting. Destroying that one small key renders everything it encrypted permanently unrecoverable, without touching the data, this only works because envelope encryption made the DEK small and independently destructible, and only shreds cleanly when the destroyed unit's blast radius matches exactly what you intend to erase (destroying a KEK to delete one tenant takes every other tenant down with it). Worked procedure: revoke access; mark the DEK deprecated (a grace window against a false positive request); check legal holds; hard delete the wrapped key material (not a KMS ScheduleKeyDeletion call, the DEK was never a KMS resource, avoiding AWS's 7, 30 day wait); verify no plaintext survives in backups/mirrors/logs; leave the bulk ciphertext in place, now permanently unrecoverable; keep an audit trail.

Emergency rotation on suspected compromise inverts the sequence: revoke access first, before minting a replacement. Mint and activate immediately even if re encryption takes days. Force eager re encryption where affordable; hybrid lazy with short deadline elsewhere. Treat the old key as compromised, not merely deprecated, no leisurely archive, destroy on an accelerated timeline. Assume any plaintext it ever protected may already be in the attacker's hands.

Pitfalls.

Rotating the KEK but never tracking old DEK ciphertext's version, so destroying the old KEK version silently crypto shreds data meant to be kept. Confusing "rotate" with "protect", rotation theater if the old version stays retained and trusted for decrypt with no destroy step. Eager re encryption at scale without capacity planning, hitting KMS rate limits and self inflicting an outage. No key version in ciphertext metadata, forcing all or nothing eager rotation forever. Treating crypto shredding as a full erasure mechanism, it does nothing to plaintext already in backups/mirrors/logs made before deletion. Forgetting the KMS destroy waiting period, faster SLAs need a self controlled DEK, not a managed CMK. No dual control on destroy. Rotating without a rollback plan. Shredding the wrong layer of the hierarchy.

Prove it: Write a full rotation runbook for one real key (crypto period, trigger, re encryption strategy, ciphertext versioning) plus a worked crypto shredding procedure for a deletion request.

Level 8, Tokenization and Data Minimization.

Capability: Choose vaulted vs vaultless/format preserving tokenization and explain the resulting compliance scope reduction.

Concepts: tokenization as data minimization, not stronger encryption; vaulted vs vaultless (FPE); tokenization vs encryption vs masking vs pseudonymization vs anonymization; PCI DSS scope reduction.

Teaching.

Every earlier lesson protects a copy of sensitive data wherever it lives. Tokenization asks a more radical question: does this system need a copy at all? Think of a coat check: hand your coat to an usher and trust careful guarding (encryption, protect it in place), or hand it to a coat check and get back a numbered claim ticket meaning nothing to anyone else, a pickpocket gets a piece of paper unusable anywhere else.

That claim ticket is a token, no mathematical relationship to the coat, unlike ciphertext, which is a function of plaintext and key. A token's meaning exists only as a row in a lookup table, or a keyed transform, inside one deliberately narrow, hardened system. This is why tokenization is "data minimization," not "stronger encryption", every other system stops being a place the value can leak, not because it's better defended, but because it was never there. That compliance scope shrinkage is the direct mechanical consequence, and often the reason tokenization gets funded when "better encryption" doesn't.

Vaulted tokenization: a dedicated vault holds a random mapping; every other system stores only the token, and getting the real value requires an authenticated vault call. Vaultless tokenization, usually format preserving encryption (FPE) (NIST FF1/FF3 1): derives the token algorithmically, deterministic and format preserving (a 16 digit card number tokenizes to another 16 digit Luhn valid string), no vault, no network hop, scales horizontally. The honest part: vaultless tokenization is structurally deterministic encryption wearing a costume, the boundary moves entirely onto the key, and whoever holds it can regenerate every value instantly with no per record revocation possible. Treat the FPE key with KEK grade paranoia. Neither approach guarantees zero leakage in every sense: sequential vault tokens leak enrollment order; deterministic FPE tokens leak equality across systems.

Five words, structurally distinct: Encryption, reversible via a key, still "storing the regulated data" in most compliance frameworks even when encrypted. Tokenization, reversible only via a deliberately separate system, which is exactly what lets a system fall out of scope. Masking, irreversibly obscuring part of a value for display while the full value exists elsewhere; a UI control, not a storage control. Pseudonymization (GDPR Art. 4(5)), re linkable only via separately held info; architecturally identical to tokenization, but still legally personal data under GDPR. Anonymization, irreversible removal of identifying capability; genuinely anonymized data falls outside GDPR entirely. Never call tokenized data "anonymized."

Compliance scope reduction: under PCI DSS, a system storing only tokens, unable to reverse them itself, drops out of full scope, typically from SAQ D to SAQ A/A EP. The vault absorbs the burden; every other system sheds it entirely because none can produce a real card number under compromise. The same mechanism generalizes to SSNs and health identifiers, shrinking breach notification and HIPAA audit scope respectively.

Workflow: map every system touching the raw value (Level 1's hop by hop exercise). Separate "needs the real value" (usually one or two systems) from "needs a stable reference." Choose vaulted (hard perimeter, per record destroy) or vaultless (format compatibility, scale, KEK grade key discipline). Stand up the tokenization boundary as its own hardened system, IAM scoped narrowly, every detokenize call logged and rate limited. Tokenize at the point of capture, the gold standard is a processor hosted iframe so the raw value never reaches your servers. Propagate tokens downstream and re scope every token only system out of the compliance inventory in writing. Design erasure requests around the vault, deleting one vault row answers a GDPR request; downstream token only systems need no touch.

Worked redesign: PulseBill stores card number as envelope encrypted ciphertext across five copies, all SAQ D despite encryption. Switching to vaulted tokenization replaces card number with card token; the raw PAN never reaches PulseBill's servers at all, only the processor's hosted field and its own vault ever see it. Vaulted beats vaultless here specifically because nothing downstream depends on the 16 digit format, so FPE buys nothing while its key regenerates everything risk is pure downside, and vaulted lets support revoke one customer's card by deleting one row. Result: Postgres, its replica, the backup, and the analytics warehouse all drop out of PCI scope entirely; PulseBill's own checkout flow drops from SAQ D to SAQ A EP.

Pitfalls.

Calling vaultless FPE "not encryption" and assuming automatic scope exclusion, auditors look at whether the system can reverse the value, not the label. Leaving the token vault unguarded, recreating a leaked master key blast radius with a network hop in front. Confusing masking with removing data, the real value is one query away. Believing tokenization removes all obligations at the point of initial capture. Treating a consistent token as harmless when it becomes a cross system correlation key. Format preserving tokens mistaken for real values by downstream validation. Skipping rate limits and audit logging on detokenization. Treating tokenization as "just a payments thing." Leaving the raw value in logs before tokenization happens. Under provisioning token uniqueness, risking collisions. Assuming a vendor's PCI attestation covers your own integration mistakes.

Prove it: Redesign one real reversibly stored sensitive field as vaulted or vaultless tokenization, with a before/after data flow diagram and a compliance scope table naming exactly which systems fall out and why.

Level 9, Encryption in Use, Honestly.

Capability: Give an honest assessment of an encryption in use proposal, what attacker it defeats, what it doesn't, whether decrypt to use still applies.

Concepts: confidential computing as an umbrella term; TEEs/enclaves and remote attestation; homomorphic encryption's real spectrum and limits; secure multiparty computation; the decrypt to use limit.

Teaching.

Every earlier rung protected data sitting still or moving. Neither describes the moment data is actually useful, a record earns its keep when some process reads or computes on it, and that's the moment classical encryption has always had to step aside. "Encryption in use" tries to shrink that exposed moment via two engineering bets: put the desk inside a vault only a verified worker can enter (a TEE), or do the work through the envelope without opening it (homomorphic encryption). Both are real and both are among the most over marketed terms in security. The skill isn't knowing they exist, it's saying precisely which attacker a vendor's "we can never see your data" pitch defeats, which it doesn't, and whether it's worth the complexity over a boring control you already have.

Confidential computing (Confidential Computing Consortium, Intel/AMD/Microsoft/Google) is hardware based techniques keeping data encrypted in memory while computed on, with cryptographic proof of what code is running before secrets are released. TEEs/enclaves are the mechanism, a hardware isolated CPU region, key never leaving the chip, invisible even to the hypervisor. Implementations: Intel SGX (app level, historically most attacked), AMD SEV SNP/Intel TDX (whole VM), ARM TrustZone; cloud products like AWS Nitro Enclaves.

Remote attestation makes a TEE trustworthy to an outside party: the enclave produces a signed measurement of its exact code at startup; a verifier compares it to the approved value; only on a match is a decryption key released over an attested channel. Genuinely defeats: a malicious cloud insider, a compromised hypervisor, a malicious co tenant. Does not defeat: bugs in the enclave's own code (SQLi still leaks, TEE or not); side channel attacks (SGX has a rough CVE history, Foreshadow/L1TF, Plundervolt, cache timing recoveries); the attestation root of trust itself (you're trusting the chip vendor's firmware/signing); or anything after a result leaves the enclave, plaintext again the instant it crosses out.

Homomorphic encryption (HE) computes directly on ciphertext, producing a result that decrypts to the same answer as computing on plaintext, plaintext never materializes. Three real tiers, commonly conflated: partially homomorphic (PHE), one operation, unlimited times (Paillier for addition), mature and in production. Somewhat homomorphic (SHE), a limited number of mixed operations before noise breaks decryption. Fully homomorphic (FHE), arbitrary computation via bootstrapping (Gentry, 2009), but 1,000x, 1,000,000x slower than plaintext, with large ciphertext expansion and only additions/multiplications mapping cleanly, comparisons and branching are awkward to impossible. FHE shows up narrowly today (private set intersection, genomic matching research, specifically re architected ML inference), nobody runs a general web app under it. A sibling worth naming: secure multiparty computation (MPC) splits computation across parties with no one seeing another's input, also slow and narrow, used for threshold signing.

The decrypt to use limit is what this whole guide has built toward: an app that legitimately uses data must, at some point, hold usable plaintext. Encryption in use shrinks the where and who, not that requirement. Without confidential computing, plaintext exists across the whole trusted computing base (TCB), app, OS, hypervisor, every admin. With a TEE, it shrinks to "the chip vendor plus the attested code", not zero, and a result leaving the enclave is plaintext again in the ordinary world. With true FHE, plaintext never exists anywhere, the only approach removing decrypt to use entirely, and precisely why it's so impractical. Confidential computing shrinks the TCB, it does not eliminate it.

Evaluation workflow: name the actual attacker in one sentence, or you can't evaluate the control. Map the workload's operations to the tech, arbitrary logic is TEE territory, narrow math with zero hardware trust allowed is HE's narrow band, and even then budget for performance being a hard blocker. Identify the residual trust anchor. Price the complexity, attestation infrastructure, enclave tooling, ongoing CVE monitoring, vendor lock in. Compare against a simpler lower rung control, envelope encryption, field level encryption, and audit logging often get 90% of the risk reduction for a fraction of the cost. Decide, document, and set a revisit cadence in a fast moving space.

Worked assessment: a GPU cloud runs inference on patient X ray images, and isn't a fully trusted HIPAA associate. Proposed control: AWS Nitro Enclaves, DEK released only after attestation. Defeated: a compromised GPU cloud employee, hypervisor, co tenant. Not defeated: a bug in our own inference container, a side channel against that hardware, anything after the result leaves the enclave, or a subpoena served on us rather than the provider. Complexity: an attestation verification service, enclave tooling, ongoing CVE monitoring. Verdict: justified, the named attacker is exactly what TEEs are good at, and a simpler control can't close the "inference requires decrypted pixels in memory" gap, but it does not mean the provider can never see our data unqualified.

Pitfalls.

Attestation theater, releasing keys to any enclave with a valid vendor cert, not a specific pinned measurement, collapsing the whole "don't trust the host operator" story. HE scope creep, an unsupported operation gets a "temporary" plaintext fallback that quietly kills the whole guarantee. Treating enclave code as automatically secure, a TEE raises the wall, doesn't clean the room. Ignoring the side channel track record. Marketing capture, unqualified "we architecturally cannot see your data" claims deserve pushback naming the attacker model. Sizing FHE for branching/non polynomial workloads that were never going to fit. Skipping the boring alternative, months on confidential computing for a threat field level encryption plus IAM would have closed cheaper. Forgetting the key release policy is itself the trust boundary.

Prove it: Write the five section honest assessment for one real or realistic encryption in use proposal: workload, proposed control, attacker defeated, attacker NOT defeated, complexity added, verdict.

Level 10, The Architect: An Org Wide Data Protection Program.

Capability: Run classification mapped to controls, centralized key governance, compliance mapping, a crypto agility roadmap, and rehearsed incident response as one program.

Concepts: data classification (tiers, criteria, ownership); classification to control mapping; centralized key governance (root of trust, domain scoped KEKs, encryption context); compliance mapping done in the right order; crypto agility roadmap; rehearsed incident response.

Teaching.

Every earlier lesson answers "how do I protect this thing, at this hop?" for one layer, any senior engineer can answer that for their own service. The architect's job: with forty teams each making that same good local decision independently, does the company actually know what data it has, what protects each kind, who can turn a key, and what happens the first hour after a leak? Usually no, not because any one decision was wrong, but because nobody owns the shape of all the decisions together. One team field encrypts SSNs; another storing the same SSN in a support tool doesn't, because nobody told them it was regulated; a third hand rolls a key in a file because provisioning real KMS access took two sprints. Like city building codes versus a single blueprint, a blueprint says this room gets a fire door; code says every room of this occupancy class in every building gets one, inspected on a schedule. Levels 1, 9 are blueprints; this lesson is the code.

Five parts, composing in order:

1. Data classification, 3, 4 objective tiers: Public (fine if it leaks), Internal (low individual harm), Confidential (materially affects a person or the business), Restricted (regulated or serious harm, SSNs, PHI, PANs, credentials, biometrics). Classification attaches to data, not systems, one database can hold Internal and Restricted columns side by side.

2. Classification to control mapping, the table turning a tier into a buildable requirement (transit, at rest, field level, tokenization, logging, retention per tier), the direct payoff of Levels 2, 9. Without it, classification is a label with no teeth.

3. Centralized key governance, one KMS/HSM root of trust, a key hierarchy domain teams plug into instead of rolling their own, consistent IAM role access (not shared secrets, Level 6's anti pattern), centralized audit logging. An encryption context (e.g., tenant id) bound into IAM conditions ensures a decrypt call can't be replayed against another tenant's data.

4. Compliance mapping, shows, line by line, which regulatory requirement (PCI DSS, HIPAA, GDPR, SOC 2) each existing control satisfies. Built in this order, compliance is a report generated from a real system. Built backwards from an audit questionnaire, you get security theater.

5. Crypto agility and incident response make the program durable: the ability to swap an algorithm/key without a company wide migration, and a rehearsed plan for the day a key is compromised, a "when," not an "if," at scale.

Workflow: inventory data from actual systems (schema dumps, bucket contents, subprocessor lists), shadow data stores are where the worst gaps hide. Define tiers with objective criteria and examples. Classify every dataset with the business/data owner making the call, security reviewing, required in the new data store checklist. Build the tier to control mapping as one versioned table. Design the key hierarchy and governance model. Map the system to each regulation, marking every gap explicitly, a mapping with zero gaps rarely survives a real audit. Build the crypto agility roadmap by grepping the code for actual algorithms in use and dating migrations. Write and rehearse the incident response runbook as a tabletop exercise. Make classification and key provisioning gates in the new service lifecycle, not retrofits.

Worked example (Northwind Clinic, now HIPAA + PCI DSS + GDPR): the Restricted row is load bearing, TLS 1.3 only with mandatory mTLS, TDE plus a domain managed KEK, field level envelope encryption, tokenized PANs never touching Northwind's own database, every read logged, crypto shredding on erasure. Tokenizing PANs removes Northwind's own systems from PCI's cardholder data scope almost entirely, bigger than any encryption scheme alone. The governance model gives each domain its own KEK, provisioned self service against one root of trust no product team can console into, with encryption context IAM conditions and a RACI split (security Responsible for KMS infra, each domain Accountable for its own KEK's contents). The compliance mapping deliberately keeps a real gap visible: error logging middleware still captures raw PHI into a third party APM with no BAA covering that path, which alone would forfeit HIPAA's safe harbor regardless of database encryption quality, naming that gap with an owner and ticket is the artifact doing its job. The crypto agility roadmap dates concrete migrations (replacing a no auth tag AES CBC wrapper with AES GCM, dropping TLS 1.2 CBC ciphers, ciphertext versioning as a prerequisite for everything after it, an exploratory post quantum pilot for long retention PHI). The incident response runbook runs six rehearsed phases: detect (0, 15 min, SIEM alert), contain (15, 60 min, deny further calls, revoke the credential), assess blast radius (1, 4 hrs, query logs by encryption context, fast only because per tenant DEK boundaries exist), remediate (4, 24 hrs, new key, re encrypt), notify (parallel, the regulatory clock starts at detection, not containment), post mortem within a week.

Pitfalls.

Classification with no enforcement teeth, a label changes nothing unless something checks new services actually used the right controls. Decentralized, ad hoc key management, the single most common reason a program fails to be org wide, usually because the central path takes too long to provision. Treating the compliance mapping as the source of truth instead of a report generated from it. No crypto agility, discovered only when a CVE or auditor forces a migration under time pressure. A key compromise runbook never rehearsed, the gap between "a document" and "a capability" only shows up in a drill. Overclassifying everything as Restricted, producing fatigue and drowning the KEKs that actually matter. One company wide KEK "for simplicity," giving every compromise a blast radius of "everything." Confusing "compliant" with "secure", PCI/HIPAA/GDPR are floors, not ceilings; a program built to exactly satisfy them will pass an audit and still miss the gaps Levels 1, 9 spend their depth on.

Prove it: Produce the six part artifact for a real or realistic org: a classification scheme with examples, a classification to control mapping, a key governance model with a real IAM policy, a compliance mapping naming a real gap, a dated crypto agility roadmap, and a phased incident response runbook.

Glossary.
AAD, context (table/row id) bound into authenticated ciphertext so it can't be copied to a different row and still decrypt.
ACME, the protocol (RFC 8555) behind Let's Encrypt for automated cert issuance/renewal.
Always Encrypted / CSFLE, driver level field encryption where the key never reaches the DB server process, unlike pgcrypto style functions.
Anonymization, irreversible removal of identifying capability; genuinely anonymized data falls outside GDPR entirely.
Archive (lifecycle), offline retention of a deprecated key for compliance/recovery; still reversible, unlike destroy.
Blast radius, how much data a single compromised credential, key, or copy exposes.
Blind index, a deterministic, one way keyed token (HMAC) beside a randomized ciphertext, supporting equality lookup.
BYOK / HYOK, bring/hold your own key. BYOK: key material generated externally, imported into the provider's KMS. HYOK: key material never leaves your infrastructure; the provider calls out for every unwrap.
CA / PKI, Certificate Authority; the trust system making the certificate chain verifiable.
CDE, cardholder data environment, PCI DSS's scope of systems touching card data.
CMK, a KMS key you create and control the policy/rotation of, vs. a provider managed key.
Confidential computing, the umbrella term for hardware based encryption in use.
Crypto agility, swapping algorithms/keys without a ground up rebuild.
Crypto period, the authorized lifetime of a key for encrypting new data.
Crypto shredding, destroying a key to render everything it encrypted permanently unrecoverable.
Data at rest / in transit / in use, the three states, each with a different attacker profile.
Data classification, a scheme labeling data by sensitivity tier, driving which controls apply.
DEK, the key that directly encrypts/decrypts the actual data.
Deterministic vs randomized encryption, same ciphertext every time (indexable, leaks equality) vs. different every time (semantically secure, unqueryable).
Detokenization, reversing a token to its real value via a vault call or keyed decrypt.
Encryption context, metadata bound to a KMS call so ciphertext/credentials can't be replayed against a different tenant.
Envelope encryption, the DEK encrypts data, KEK encrypts DEK two layer pattern.
FDE, full disk encryption; protects powered off or removed media only.
Forward secrecy, a compromised long term key can't decrypt previously recorded sessions, via ephemeral key exchange (ECDHE).
FPE, format preserving encryption; ciphertext shaped like the plaintext; the mechanism behind vaultless tokenization.
HE, homomorphic encryption; computation directly on ciphertext; partial/somewhat/fully are the maturity tiers.
HSM, tamper resistant hardware generating/storing keys without exposing raw material.
HSTS, a header forcing browsers to never attempt plain HTTP to a host again.
KEK, the key that wraps/unwraps DEKs, held in a KMS/HSM.
Key lifecycle, generate/activate/use/deprecate/archive/destroy.
KMS, a centralized service generating, storing, rotating, and access controlling keys.
Masking, irreversibly obscuring part of a displayed value while the full value remains stored; a UI control.
mTLS, both client and server present and validate certificates.
Pseudonymization, GDPR's term for identifiers re linkable only via separately held info; still personal data under GDPR.
Revocation, invalidating a secret so future checks fail; no data migration needed.
Rotation, replacing a key and transitioning protected data to it.
Secret, a credential verified by comparison; compromise fixed by revocation.
SSE, server side (object storage) encryption applied before writing, removed before returning.
TDE, database engine level encryption of files/logs/backups on disk.
TEE / enclave, a hardware isolated CPU region, memory encrypted, inaccessible even to privileged host software.
TLS termination, the hop where encrypted traffic is decrypted back to plaintext.
Tokenization, replacing a sensitive value with a surrogate with no exploitable relationship outside one reversal system.
Trusted computing base (TCB), everything that must be trusted for a security guarantee to hold.


Part 5. Rest Transit And Use.

L01, Where Data Actually Lives, Rest, Transit, and Use.

Intuition.

Someone asks "is our data encrypted?" and the honest answer is never yes or no.
The honest answer is "which copy, in which state, protected against which
attacker?" Anyone who answers with a flat yes hasn't actually thought about it
yet, they've answered a compliance question, not a security one.

Think about a paper file holding someone's SSN. It can be in one of three
situations:
Locked in a filing cabinet (at rest), this protects against someone
walking into the room and grabbing the folder.
Being carried down the hallway in a sealed envelope (in transit), this
protects against someone intercepting it en route between two rooms.
Open on a desk while a clerk types it into a form (in use), nothing
protects it here. The clerk has to be able to read it to do the job. That's
not a bug, it's the whole point of the clerk existing.

A building can have an excellent vault (disk encryption) and a courier
service that only ever uses sealed envelopes (TLS everywhere), and still leak
the SSN constantly, because every clerk who touches the file reads it in the
clear at their desk, and nobody ever asked who is allowed to be a clerk, or
how many other desks a copy of this file ends up on (a photocopy for
records, a photocopy for the auditor, a photocopy that got faxed and is now
sitting in a fax machine's memory). "Encrypted" describes the envelope and
the vault. It says nothing about the desk, and it says nothing about how many
desks the file visits before the process is done.

This is the single most common mistake in real data protection work: treating
encryption as a property of the system ("we're SOC 2 compliant, everything
is encrypted") instead of a property of a specific field, in a specific
state, against a specific attacker. The moment you stop asking "is it
encrypted?" and start asking "for this field, at this hop, who sees plaintext
if this layer fails?", the entire subject becomes tractable, and arguable,
and reviewable. Every later lesson in this guide, TLS (L02), at rest
encryption (L03), envelope encryption (L04), field level encryption (L05),
key lifecycle (L06, L07), tokenization (L08), confidential computing (L09), is a deeper technical answer to "how do I close the gap at one specific
state, for one specific attacker?" This lesson is the frame that makes
those answers meaningful instead of a checklist to tick.

What's actually happening.

Data protection people talk about exactly three states, and it's worth being
precise about the vocabulary, because "encrypted" means a structurally
different thing in each one.

Data at rest is data sitting on persistent storage, not currently moving
across a network and not currently loaded into a process for computation.
Concretely: rows in a database's heap files on disk, objects in S3, blocks on
an EBS volume, a backup archive sitting in Glacier, a log file on a server's
local disk, a message sitting in a Kafka topic's log segment, a cached value
in Redis's RDB snapshot, a file on a laptop's SSD. The threat is
someone getting hold of the storage medium itself, a stolen disk, a
misconfigured public bucket, a leaked backup archive, a decommissioned drive
that was never wiped, a snapshot that got copied to a dev account.

Data in transit is data crossing a network boundary between two
processes that don't share memory. Concretely: browser to load balancer,
load balancer to app server, app server to database, app server to a
third party API, primary database to its read replica, one region's
datastore replicating to another, one microservice calling another over an
internal mesh. The threat is someone positioned on the wire between the two
endpoints, a network tap, a compromised router or switch, a
man in the middle proxy, or, very commonly in cloud environments, another
tenant or compromised node sharing the same internal network segment.

Data in use is data loaded into a running process's memory and actively
being read, transformed, or computed on: a variable holding a decrypted SSN
inside an API handler, a row your application just pulled out of Postgres and
deserialized into an object, a value sitting in CPU cache or a register
mid computation, a decrypted document buffered in memory while it's rendered
to a PDF. The threat is someone with access to the running process's
memory, root on the host, the hypervisor operator, a debugger attached to
the process, a core dump written to disk after a crash, or, at the sharpest
edge, another tenant on the same physical machine reading memory through a
side channel.

Two consequences of this list matter more than the definitions themselves.

First: a single logical piece of data has many physical copies, and each
copy has its own state, independently of the others. Trace one SSN from the
moment a user submits it: it's an HTTPS request body (transit), then a
variable inside the app's request handler (use), then a row in the primary
Postgres database (rest), then a row on the read replica a few milliseconds
later (rest, a second, independent copy), then possibly a line in a
request log because someone logged the raw request body for debugging (rest, a third copy, frequently unencrypted and shipped to a third party SaaS),
then a field inside last night's pg dump backup (rest, a fourth copy,
possibly under different key management than the primary), then a value
replicated to a disaster recovery region overnight (transit, then rest
again, a fifth copy). "We encrypt our data" almost never specifies which
of these five plus copies the claim is actually true for.

Second: "encrypted" is a fact about a hop, not a fact about a system. TLS
on the public facing load balancer says nothing about whether that load
balancer talks to the app server over plaintext HTTP internally, a pattern
so common it has a name (TLS termination) and is covered in full in L02.
Volume encryption on the RDS instance says nothing about whether a DBA
running sees plaintext, they do, because
returning plaintext to authenticated callers is the entire point of a
queryable database; that gap is the subject of L03. Every "is it encrypted"
question that doesn't name a hop is, structurally, unanswerable.

A minimal illustration of how "the transit leg is secure" quietly stops being
true one hop later. A load balancer config that terminates TLS and forwards
in the clear:

Nothing here is misconfigured by any normal definition, the public cert is
valid, the browser padlock is green, a scanner hitting the public endpoint
reports A+ on TLS. The transit state from the load balancer to the app
server is simply a second hop that was never evaluated, because the mental
model stopped at "we use HTTPS."

The workflow.

Building a real per state threat model for a system, step by step:
Pick one sensitive field, not the whole system. "Is our data
protected?" is too broad to answer with anything but a shrug. "Is the
customer SSN protected?" is answerable. Data classification, deciding
which fields deserve this level of scrutiny in the first place, is
covered in depth in L10; for this lesson, assume the field is already
known to be sensitive.
Draw the actual data flow, hop by hop, from origin to every
destination. Not the architecture diagram from the wiki, the real
path, including the parts nobody put in the diagram: logging middleware,
error tracking tools (Sentry, Datadog, New Relic) that capture request
and response payloads, analytics pipelines, backup jobs, read replicas,
and any place a human can run an ad hoc query or export.
Classify every arrow as transit, every box as rest, and every process
boundary the data enters as use. An arrow between two services is
transit even if it's "internal." A box is rest even if it's a cache with a
five minute TTL or a queue message that lives for ten seconds. A process
is "in use" for the field the entire time it holds a deserialized,
decrypted copy in memory, including inside a serverless function, inside
a log shipping sidecar that touches the raw payload before redaction, and
inside a stream processing consumer.
For each state, name the attacker who would see plaintext if that
specific layer's protection failed or never existed. Not "an
attacker", a specific human or role: the on call SRE with prod DB
credentials, the cloud provider's own infrastructure staff, whoever finds
a decommissioned laptop in the trash, the vendor operating your logging
SaaS, another tenant sharing a multi tenant Redis cluster. If no specific
person or role comes to mind, you haven't identified a risk yet, you've
identified a slogan.
Mark each state protected, assumed protected but isn't, or
unprotected, and write down why for the middle category, because
that's where real incidents live. "Assumed protected but isn't" means
someone on the team would confidently say "of course that's encrypted"
and be wrong: TLS terminated at the load balancer with plaintext to the
backend, at rest encryption that does nothing against an authenticated SQL
query, a logging pipeline capturing full request bodies before the app
ever validates or redacts anything, a backup whose key management was
never actually checked against the primary's.
Prioritize by ease of attacker access, not by how dramatic the state
sounds. "Data in use" sounds the scariest, memory! root!, but
compromising a running process usually requires host level compromise,
which is a comparatively high bar to clear. A plaintext SSN in a log file
shipped to a third party SaaS with broad internal search access, or an
unencrypted backup sitting in a bucket with a loose IAM policy, is
frequently the far easier compromise in practice, and it's "data at
rest," the state everyone assumes is already solved because "the disk is
encrypted."

Produce the artifact.

System: Northwind Clinic, a telehealth intake app. A patient fills out a
web form that includes their SSN, needed for insurance verification. Real
architecture: a React SPA behind CloudFront, an ALB, ECS app servers, an RDS
Postgres primary with one read replica, nightly pg dump backups pushed to
S3, request/response logging shipped to a third party APM (Datadog) for
debugging, and an S3 bucket holding uploaded ID documents.

Tracing the SSN field end to end, hop by hop:

The logging gap in row 5 is worth making concrete, because it's the single
most common real world instance of "assumed protected but isn't." A
perfectly reasonable looking debug middleware:

Every line of that middleware is defensible in isolation, logging the
request body on failure is a completely normal debugging aid. But it creates
an unencrypted, third party hosted, broadly searchable fifth copy of the SSN
that never shows up in a "is the database encrypted" conversation, because
nobody frames a logging line as a copy of the data at rest.

The one sentence version of this table for a stakeholder: TLS covers the
public leg, at rest encryption covers physical media theft on two of four
storage copies, and the SSN is sitting in plaintext both in a third party log
pipeline and inside a live process every time it's used, those are the two
gaps that would actually matter in a breach, and neither one shows up if the
only question asked is "is it encrypted?"

That table, filled in for a real system, for one real field, every hop
walked, one named attacker per row, is the artifact: a three state
threat model that turns a fuzzy compliance question into a short, prioritized
list of concrete gaps someone can actually go fix.

Pitfalls.

Treating "encrypted" as one fact about the whole system. The question "is
X encrypted?" has no single answer. The correct question is always "is X
encrypted at state, against attacker?" If a teammate answers "yes, it's
all encrypted," the right follow up is "which copies, and against whom?"

Confusing at rest encryption with access control. Disk, volume, and TDE
encryption defend against someone stealing the physical or virtual storage
medium. They do nothing against someone who queries the data through the
normal application or database interface with valid credentials, which is
how most real breaches actually happen. This is the most common false sense
of security in the whole field, and it's why "encrypted at rest: yes" boxes
on vendor security questionnaires are close to meaningless on their own (L03
goes deep on exactly what at rest encryption does and doesn't cover).

Assuming TLS termination means the whole path is encrypted. Load
balancers, CDNs, and API gateways commonly terminate TLS and speak plaintext
HTTP to the next hop because that hop is "internal" or "in the VPC." That
internal hop is still transit, still crosses a process and network boundary,
and is still visible to anyone positioned on that internal segment. "We use
HTTPS" is a claim about hop 1, not about hops 2 through N (L02 covers mTLS
as the standard fix for exactly this gap).

Forgetting backups, logs, caches, and replicas are separate copies with
their own protection status. Teams secure the primary database and stop
there. The backup, the replica, the cache layer, the search index, and the
log pipeline are all independent "at rest" instances of the same field,
frequently with weaker encryption, weaker key management, or weaker access
control than the one system everyone actually audited.

Believing "in use" can be closed the same way rest and transit can. A
running application, by definition, must decrypt data to do anything useful
with it, validate it, display it, compute on it. "In use" is the state
where the honest answer is usually "unprotected, and here's why that's an
acceptable, bounded risk," not "protected." Confidential computing and
homomorphic encryption (L09) narrow this gap in real but limited ways; they
do not close it into "just like TLS."

Not naming the attacker. "We should encrypt this to prevent unauthorized
access" is not a threat model, it's a slogan. Naming the attacker, external
network sniffer vs. insider with SQL access vs. cloud provider staff vs.
laptop thief, is what tells you which control actually addresses the
risk. TLS stops the sniffer and does nothing about the insider. Row level
access control stops the insider and does nothing about the laptop thief.
Disk encryption stops the laptop thief and does nothing about either of the
first two. A control that isn't matched to a named attacker is theater.

Assuming internal network traffic is inherently trusted. "It's inside
our VPC" is a network topology fact, not a security guarantee. Cloud
provider internal networks, container to container traffic, and service
mesh hops are all still transit, still susceptible to compromise of any
single node on that segment, and increasingly expected, by auditors and by
zero trust architectures alike, to be encrypted just like the public leg.

Auditing the primary system and calling the field "handled." A field
being protected in the system of record while an unprotected fifth copy sits
in an APM tool, a spreadsheet export, or a support ticketing system is not a
partial win, from the attacker's point of view, the field is exactly as
exposed as its weakest copy, full stop. The threat model has to be run
against every copy the earlier data flow step actually found, not just the
one everyone already thinks of as "the database."

Terms used.
Data at rest, data on persistent storage, not currently moving across
a network and not currently loaded into a process for computation (disk,
object storage, backups, logs, snapshots).
Data in transit, data crossing a network boundary between two
processes or hosts that don't share memory.
Data in use, data loaded into a running process's memory and being
actively read or computed on.
Threat model, an explicit statement of which attacker, with which
access, is being defended against for a given asset; without one,
"secure" is undefined.
Attacker, the specific actor (a role, not an abstraction) who would
gain something, plaintext, access, if a given control were absent or
failed.
Plaintext / ciphertext, data in its readable form versus its
encrypted form; the entire discipline is about minimizing where, and for
how long, plaintext exists.
TLS termination point, the network hop where encrypted traffic is
decrypted back to plaintext (a load balancer, CDN, or reverse proxy);
everything past this point is a new transit leg that needs its own
evaluation.
Trust boundary, a line across which you stop assuming the other side
is safe by default and require an explicit control (encryption,
authentication, validation) to cross it.
Defense in depth, layering independent controls (transit, rest,
access control, minimization) so a single control's failure doesn't expose
plaintext outright; the three state model is the map for where those
layers need to exist.
Blast radius, how much sensitive data a single compromised
credential, host, or copy exposes; introduced fully in L08 (tokenization),
foreshadowed here because every unprotected copy found in the artifact
table widens it.
Data flow diagram, the hop by hop map of where one specific field
actually travels, as distinct from the team's architecture diagram, which
usually omits logging, backups, and third party tooling.

Going deeper.

Next in this guide, the three states become three concrete technology
lessons, each closing one gap this lesson's artifact exposed:
L02, TLS and Encryption in Transit: closing
the transit gaps the artifact surfaces, handshake mechanics, certificate
chains of trust, and mTLS for service to service hops like row 2 above.
L03, Encryption at Rest, Disk, Database, and Object Storage:
what TDE, full disk, and server side object encryption actually cover, and
precisely why none of them cover the SQL access attacker in row 4.
L04, Envelope Encryption and KMS for Application Data:
the pattern for protecting the "in use" and "at rest" copies at the
application layer instead of relying on infrastructure defaults alone.
L05, Field Level vs Storage Level Encryption:
why row 4's gap often gets closed by moving protection from the storage
layer down to the field itself.
L08, Tokenization and Data Minimization:
the alternative strategy of never letting a field like the SSN exist in
five separate copies in the first place.
L09, Encryption in Use and the Limits of the Model:
the honest current state of confidential computing and homomorphic
encryption for the row 3 gap this lesson names but does not solve.
L10, The Architect, An Org Wide Data Protection Program:
turning a single field's table into a repeatable classification to controls
program run across every team and system.

Existing corpus, general purpose threat modeling method
(STRIDE, attacker enumeration); this lesson is that method specialized to
the data lifecycle specifically., for the mechanics of what "on the wire"
actually means at each network layer, useful for naming the transit
attacker with precision instead of vaguely.
and, for where "at
rest" and "in use" actually live inside a specific database engine (heap
files, WAL, buffer cache, page cache)., for how S3, RDS, and EBS encryption options map onto
the at rest state in a real cloud deployment, and their default settings., sensitive data exposure and cryptographic
failures as the vulnerability class this entire guide addresses from the
defender's side., HSTS and related headers as the
client side enforcement layer that keeps the transit leg from silently
downgrading to plaintext.


Part 6. Tls In Transit.

L02, TLS and Encryption in Transit.

Intuition.

Picture a sealed envelope handed through a relay of couriers between you and a warehouse. You seal it, courier number 1 carries it to a sorting depot, opens it, reads the address, puts the contents in a new envelope, and hands it to courier number 2, who does the same thing again before it reaches the warehouse loading dock, and from the loading dock to the shelf where the item actually lives, someone just walks it over unsealed because "it's inside the building, who's going to look."

That's TLS in a real system. "The connection is encrypted" is a claim about one leg of a relay, not a property of the whole journey. Every hop, browser to CDN, CDN to load balancer, load balancer to app server, app server to auth service, app server to database, app server to a third party API, app server to the log shipper, is a separate decision about whether encryption exists on that specific wire, and whether the two ends are proving who they are or just scrambling bytes.

The two things people conflate constantly:
Confidentiality (nobody can read the bytes on the wire), this is what most people mean by "TLS."
Authentication (the other end is who it claims to be, cryptographically, not just "it responded on the expected port"), this is what a validated certificate chain and mTLS actually buy you, and it's the part people skip when they wire up internal services in a hurry.

You can have encryption without authentication (a self signed cert with validation disabled, scrambled bytes going to an attacker in the middle who happily re encrypts). You can have TLS on the edge and nothing behind it. The honest posture is to trace one real request hop by hop and write down, for each leg, "encrypted? authenticated? both directions?", not to trust the padlock icon as a summary of the whole path.

What's actually happening.

The TLS handshake. Before any application data moves, client and server negotiate a shared secret and prove identity (usually just server identity; mTLS proves both). TLS 1.2 is a 2 round trip handshake: ClientHello becomes becomes becomes. TLS 1.3 collapses this to 1 round trip by having the client guess a key exchange group in its first message (ClientHello with a key share) so the server can usually respond with everything, cert, verification, and a derived key, in one flight. TLS 1.3 also removed static RSA key exchange entirely, so every TLS 1.3 handshake gets forward secrecy by construction (more on that below).

Certificate chain of trust (PKI in miniature). Your server holds a leaf certificate, a public key plus identity claims ("I am api.example.com"), signed by a Certificate Authority (CA). The CA doesn't sign directly with the key everyone trusts; it signs with an intermediate CA key, and that intermediate's certificate is itself signed by a root CA whose public key is baked into your OS/browser trust store. The server sends the leaf + intermediate(s) during the handshake (never the root, the client already has it). The client walks the chain: does the leaf's signature verify against the intermediate's public key, does the intermediate's signature verify against a root I already trust, is every cert in the chain within its validity window, does the leaf's SAN (Subject Alternative Name) list include the hostname I dialed? If all of that holds, the client trusts the leaf's public key belongs to that hostname, and the key exchange that follows proves the server actually holds the matching private key.

Public CAs today issue leaf certs with short lifetimes on purpose, Let's Encrypt certs are 90 days, specifically to force automation (ACME protocol, RFC 8555: your server proves control of the domain via an or challenge, gets a cert, and a cron/systemd timer renews it well before expiry). Certificate Transparency (CT) logs are mandatory for public trust since 2018: every publicly trusted cert gets logged to append only public logs, so mis issuance is detectable.

mTLS (mutual TLS). Normal TLS only authenticates the server. mTLS adds a client certificate: the client also presents a cert during the handshake, and the server validates it the same way the client validated the server's. This is how service meshes (Istio, Linkerd) authenticate service to service calls without a shared secret or bearer token, each workload gets a short lived certificate (often via SPIFFE/SPIRE identities, rotated every few hours) instead of a long lived API key that can leak. It's also how B2B partner APIs and Zero Trust architectures (Google's BeyondCorp model) authenticate machines/devices as a first class identity, separate from the human or service account acting through them.

TLS termination points, where the encryption actually stops. This is the crux of the "honest audit" this lesson is about. TLS is not one continuous tunnel from browser to database; it's terminated and (maybe) re established at every hop that needs to read the traffic to do its job:
A CDN/edge (Cloudflare, Fastly, CloudFront) terminates the client's TLS connection to do caching, WAF inspection, and routing, then either re encrypts to your origin (recommended: "Full (Strict)" mode) or passes plaintext HTTP to origin (common default misconfiguration).
A load balancer (ALB/NLB/nginx) terminates HTTPS on its listener to inspect headers, do path routing, or attach a WAF, then forwards to backend targets over HTTP unless you explicitly configure an HTTPS target group.
The app server calls internal services, auth, billing, search, over the network. Inside a VPC, it is extremely common for these calls to be plain HTTP because "it's internal" was treated as a synonym for "safe."
The app server talks to its database. Most DB client libraries default to either no TLS or TLS without verification unless you explicitly configure otherwise (see the sslmode table below for Postgres).
Logging, metrics, and tracing agents (Fluentd, Vector, the Datadog agent, an in house syslog forwarder) frequently ship structured logs, which often contain PII, to a collector over plain HTTP or unencrypted syslog, because nobody put it on the same checklist as "the API."

Forward secrecy. In TLS 1.2, some cipher suites did key exchange by having the client encrypt a premaster secret with the server's long term RSA public key (TLS RSA WITH AES.). That means if the server's private key is ever compromised, breach, subpoena, insider, every past session recorded off the wire can be decrypted retroactively. This is the "harvest now, decrypt later" risk: an adversary passively records encrypted traffic today and waits. Forward secrecy closes this by using an ephemeral Diffie Hellman exchange (ECDHE, Elliptic Curve Diffie Hellman, Ephemeral) to derive a session specific key that's discarded after the connection ends and was never transmitted anywhere in a form the static private key could unlock. TLS 1.3 made this mandatory by removing static RSA key exchange from the protocol entirely; in TLS 1.2 it's a cipher suite choice you can get wrong.

The workflow.

This is a repeatable audit procedure, not a one time exercise, treat it like a fire drill you rerun whenever the architecture changes.
Pick one real, representative request. Something that touches multiple systems and carries sensitive data, or are good choices because they touch auth, a database, and usually a third party (payment processor, email/SMS provider).
Enumerate every hop the request takes, in order, including the boring ones people forget: DNS resolution, CDN/edge, load balancer, app server, service to service calls the app server makes to fulfill the request, the database, any cache (Redis/Memcached), any message queue it publishes to, any third party API it calls, and the logging/tracing pipeline that captures the request for observability.
For each hop, answer four questions and write the answer down:
Is this leg TLS or plaintext?
If TLS, what version and cipher suite? (Legacy TLS 1.0/1.1 or CBC mode ciphers still enabled?)
Is it terminated and re encrypted at this hop, or passthrough?
Is it one way (server authenticated only) or mTLS (both sides authenticated)?
Use the right tool per hop:
Client becomes edge: browser DevTools Network tab (click the padlock becomes certificate viewer shows the chain, the negotiated TLS version, and the cipher).
Any live endpoint: shows the full chain, protocol, and cipher negotiated. shows the same handshake info more tersely.
Load balancer / CDN config: read the actual listener config, don't guess, an ALB listener on 443 forwarding to a target group on port 80 is plaintext behind the balancer even though the URL is.
Internal hops you control: for a few seconds on a box making a DB call is the fastest way to settle an argument, if you see readable SQL text in the capture, that hop is plaintext, full stop.
Database connection strings: check the actual sslmode (Postgres), useSSL/sslmode (MySQL), or driver TLS option in the deployed config, not the local dev config.
Message brokers: Kafka listeners are commonly configured with both a PLAINTEXT and an SSL listener side by side during migration, check which one producers/consumers actually point at.
Log/metrics shippers: check the agent's output config for vs, or blocks left empty/disabled.
Draw the diagram (see below) and annotate every arrow.
Flag the worst finding and write a remediation ticket with a rough cost estimate (config change vs. requires a network redesign vs. requires vendor negotiation). Not everything needs fixing today, a plaintext hop between two services inside a locked down, single tenant VPC with no other workloads is a different risk than plaintext to a database in a shared tenant environment, but every hop needs to be a decision, not an accident.

Produce the artifact.

The artifact is a hop by hop diagram of one real request, with every leg labeled encrypted / plaintext / mTLS. A worked example for a checkout request:

Annotation table underneath the diagram (this is where the actual audit value lives, the diagram is the map, this is the terrain report):

Three of eight hops on this "encrypted" checkout flow are plaintext or unverified once you actually trace it, that's the artifact doing its job. The point isn't that every org's diagram looks this bad; it's that you don't know your actual number until you trace one request end to end instead of trusting the aggregate claim "our traffic is encrypted."

Pitfalls.
Conflating infra level link encryption with app level TLS. Cloud providers sometimes encrypt physical links between availability zones at the network layer. That is not the same as your application's TLS posture, and it does nothing for a compromised host inside the same AZ reading your app's plaintext traffic. Don't let "AWS encrypts it" in a vendor doc stand in for tracing the actual hop.
TLS termination at the edge creating a false sense of "it's all HTTPS." The URL bar shows a padlock; the backend hop is HTTP. This is the single most common gap found in real audits, check the target group / upstream protocol, not just the public listener.
mistaken for full protection. In Postgres this encrypts the connection but does not verify the server's certificate, a network attacker presenting a self signed cert succeeds. The full table, worth memorizing:

prefer is the quiet trap: it looks like you configured TLS, and it'll use it when available, but it downgrades to plaintext without error the moment TLS isn't offered, e.g., during a misconfigured failover to a replica that never got its cert set up.
Certificate validation disabled in application code, usually added during local dev to work around a self signed cert and never removed, Python, Go. Traffic is still "TLS", it'll show up green in most monitoring, but the chain of trust check that makes TLS mean anything is off, so it's fully MITM able.
Allowing legacy protocol versions and cipher suites for compatibility. TLS 1.0/1.1 and CBC mode cipher suites (TLS RSA WITH AES 128 CBC SHA) carry known padding oracle weaknesses (BEAST, POODLE, Lucky13) and, for the RSA key exchange variants, no forward secrecy. Pin a minimum of TLS 1.2 with modern AEAD ciphers (GCM/ChaCha20 Poly1305) unless you have a named legacy client forcing your hand, and if you do, put an expiry date on that exception.
"It's inside our VPC so it's fine." The plaintext internal hop blind spot. Network segmentation controls who can route to a service; it does nothing for someone who's already landed inside that segment (compromised container, malicious insider, misconfigured peering to another team's VPC, a multi tenant shared subnet). Internal doesn't mean trusted; it means the next perimeter.
mTLS cert rotation as a manual, undocumented process. When the person who set up the service mesh's cert issuance leaves, and nobody owns rotation, the failure mode is a hard outage when certs expire simultaneously across the fleet, not a quiet security gap. Automate rotation before you announce mTLS as "done."
Log/metrics/tracing pipelines shipping PII in plaintext. This is the hop everyone forgets in the audit because "logging" doesn't feel like "the application." Trace it anyway, request bodies, auth headers, and user PII routinely flow through observability tooling with weaker scrutiny than the primary data path.
Treating "encryption in transit" as a checkbox satisfied by the client facing hop alone. The audit in this lesson exists specifically because that checkbox lies by omission.

Terms used.
TLS (Transport Layer Security), the protocol that negotiates a shared key and encrypts/authenticates a connection; successor to SSL (don't use SSL terminology for new work, but you'll still see sslmode and SSL CERT env vars as legacy naming).
PKI (Public Key Infrastructure), the system of CAs, certificates, and trust stores that lets a client verify a server's identity without having met it before.
CA (Certificate Authority), an entity trusted (via its root cert being in OS/browser trust stores) to vouch for the identity behind a public key by signing a certificate.
Root / intermediate / leaf certificate, the chain: root is self signed and pre trusted, intermediate is signed by root (or another intermediate), leaf is your server's cert, signed by an intermediate and containing your domain(s).
mTLS (mutual TLS), both client and server present and validate certificates, authenticating both ends of the connection instead of just the server.
Cipher suite, the specific combination of key exchange, authentication, bulk encryption, and MAC algorithms negotiated for a session, e.g. TLS AES 128 GCM SHA256.
Forward secrecy (PFS, Perfect Forward Secrecy), property that a compromise of long term keys doesn't let an attacker decrypt previously recorded sessions, achieved via ephemeral key exchange.
ECDHE (Elliptic Curve Diffie Hellman, Ephemeral), the key exchange algorithm that provides forward secrecy by generating a fresh key pair per session.
TLS termination, the point in the network where an encrypted connection is decrypted back to plaintext (or re encrypted as a new TLS session onward).
Passthrough, a proxy/load balancer forwards encrypted bytes without decrypting them, leaving TLS termination to the actual backend (TCP/SNI based routing, e.g. an NLB in TCP passthrough mode).
SNI (Server Name Indication), the hostname the client sends in the clear during the handshake so a server hosting multiple certs on one IP knows which cert to present.
ALPN (Application Layer Protocol Negotiation), handshake extension that negotiates the application protocol (e.g., HTTP/2 vs HTTP/1.1) alongside TLS.
HSTS (HTTP Strict Transport Security), a response header telling browsers to never attempt plain HTTP to this host again for a given period, closing the initial request over HTTP downgrade window.
ACME (Automatic Certificate Management Environment), the protocol (RFC 8555) behind Let's Encrypt and similar CAs that lets servers prove domain control and obtain/renew certs without a human.
sslmode, the Postgres (and similarly named in other DB clients) connection parameter controlling whether/how strictly TLS is enforced and verified; see the pitfalls table.

Going deeper.
HSTS preloading, submitting a domain to browsers' built in preload lists so even the very first request, before any HSTS header could be seen, is forced to HTTPS.
OCSP stapling, server periodically fetches its own revocation status from the CA and "staples" it to the handshake, so clients don't have to make a separate (slow, privacy leaking) revocation check per connection.
Certificate Transparency (CT) logs, public, append only logs of every publicly trusted cert issued; lets domain owners detect mis issuance (a CA issuing a cert for your domain that you didn't request).
Encrypted Client Hello (ECH), an emerging TLS extension that encrypts the SNI field itself, closing the last plaintext metadata leak in the handshake (today, SNI reveals which hostname you're connecting to even over TLS).
SPIFFE/SPIRE, a standard for workload identity (not human identity) used to automate mTLS certificate issuance in service meshes, giving each service a verifiable identity independent of network location.
TLS 1.3 0 RTT resumption, trades a round trip for replay risk on the very first request of a resumed session; fine for idempotent GETs, a real footgun if naively applied to state changing requests.
Cross links in this guide: L01 rest transit and use for the threat model frame this lesson assumes; L06 secrets vs keys for how a TLS private key and an mTLS client cert fit the "key" vs. "secret" distinction; L07 key rotation and lifecycle for cert rotation as a special case of key lifecycle management.
Related corpus guides: (how TLS/mTLS private keys get stored, issued, and rotated in practice), (the broader hop topology this lesson traces one path through), (HSTS and related response headers in depth), (how session tokens depend on the transport being what it claims to be), (naming the attacker who's on path vs. on endpoint changes which of these controls actually matter).


Part 7. Encryption At Rest.

L03, Encryption at Rest, Disk, Database, and Object Storage.

One line: What full disk encryption, transparent data encryption, and object store SSE actually defend against (media theft) and what they never touched (app layer or credential compromise).

Intuition.

Picture three ways someone could end up with your data:
They physically walk out of a datacenter with a hard drive.
They get root on the box, or a valid database session, or an authenticated API call to the storage bucket.
They exploit the running application and read the data the way the application itself reads it.

At rest encryption, full disk encryption (FDE), transparent data encryption (TDE), server side encryption (SSE), exists almost entirely to stop scenario 1. It is, at its core, a lock on a filing cabinet. If someone steals the cabinet, they get a heavy box of unreadable paper. If someone has a key to the office and just opens the drawer, the lock never mattered, it opens for anyone who's allowed to be in the room, and the "room" is the operating system, the database engine, or the storage API.

That's the whole lesson in one image: these controls encrypt the media, and they decrypt transparently for anything with legitimate access to the layer above the media. "Transparent" is doing a lot of work in "transparent data encryption", it means the application, the DBA, the SQL query, the S3 GetObject call, all see plaintext. Nothing above the storage layer notices the encryption is there. Which is exactly why it can't defend against anything that operates above the storage layer, and almost every real world breach does.

The recurring failure mode this lesson exists to prevent: a team ships "encryption at rest: ✅" on a compliance questionnaire, everyone feels safer, and then a SQL injection or a leaked API key empties the table anyway, through a path at rest encryption was never designed to touch.

What's actually happening.

There are three mechanisms in play, at three different layers of the stack, and they compose (or don't) in ways worth being precise about.

Full disk encryption (FDE) operates at the block device layer, below the filesystem. Linux uses LUKS/dm crypt; Windows uses BitLocker; cloud block storage (AWS EBS, GCP Persistent Disk, Azure Managed Disks) offers it as a volume level toggle. The kernel holds the decryption key (usually unsealed at boot from a TPM, a KMS call, or an operator supplied passphrase) and transparently decrypts every block as it's read, encrypts every block as it's written. Above that line, filesystem, database, application, nothing knows encryption is happening.

What it actually stops: someone pulling a drive out of a rack, a decommissioned SSD sold on eBay with data still on it, a lost laptop, a stolen backup tape, a cloud provider physically swapping failed hardware. What it does not stop: the machine is running and the volume is mounted, which is true almost all the time, so anyone with OS level access (SSH, a shell from an RCE, a misconfigured process running as root) reads plaintext with zero extra effort. FDE only really protects data at the moment the disk is powered off or physically removed.

Transparent Data Encryption (TDE) operates one layer up, inside the database engine. SQL Server, Oracle, and MySQL/InnoDB all ship native TDE: the engine encrypts data files, log files, and backups on disk using a database encryption key, and decrypts pages on the fly as they're read into the buffer pool. A DBA querying sees plaintext rows, TDE doesn't touch the query path at all, only what sits on disk between queries. Postgres has no native TDE equivalent (as of the versions in common use); the standard substitute is encrypting the underlying volume with FDE (or relying on cloud "storage encryption," which is really FDE at the EBS/Persistent Disk layer wearing a database shaped label) or licensing a fork that adds it.

What TDE actually stops: someone copying the raw / files off a decommissioned server, someone grabbing an unencrypted in transit backup file, forensic recovery from a stolen drive. What it does not stop: a valid database credential, a SQL injection vulnerability, an over privileged application role, a compromised DBA account, every one of these gets a live, decrypted connection to the engine, and TDE is invisible to all of them. This is the single most common misunderstanding in the field: people reach for TDE to satisfy a compliance checkbox about "encrypting sensitive data" and believe it has done something about insider threat or app compromise. It hasn't. It was never designed to.

Server side encryption (SSE) is the object storage version of the same idea. S3 offers SSE S3 (provider managed key), SSE KMS (customer managed key policy, still executed server side), and SSE C (caller supplies the key on every request). Azure Blob Storage and GCS encrypt by default now, transparently, with no toggle required. The storage service encrypts the object before writing it to physical media and decrypts it before returning it in a GetObject response. Exactly like TDE, this is invisible to the API caller, an authenticated pulls plaintext bytes whether or not SSE is on.

What SSE actually stops: physical media theft from the provider's datacenter (largely a threat model you can't act on directly, you're trusting AWS/Azure/GCP's physical security either way), and it satisfies a specific category of compliance language ("data must be encrypted at rest"). What it does not stop: a public bucket, an over permissioned IAM role, a leaked access key, a misconfigured bucket policy, a presigned URL that leaked into a log. All of these authenticate at the API layer, which SSE sits entirely below.

The pattern across all three: the threat model is media theft, full stop. Not "someone got in." Not "an attacker has valid credentials." Not "the application has a bug." Just: physical possession of the storage medium, disconnected from the system that knows how to read it.

Laid out side by side, the coverage gap is the same shape every time:

Reference, how each one actually gets turned on, so "it's supported" and "it's enabled" don't get conflated:

None of these commands touch the query path, the connection string, or the IAM policy that actually gates who can ask for the data. That's the point, they can't, by design.

The workflow.

This is less a build workflow and more an audit and reason workflow, the artifact at the end is a written threat model statement, not a config change (though the config change is a prerequisite).
Inventory every place data lands on disk. Not just the primary database, object storage buckets, database backups/snapshots, read replicas, message queue persistence (Kafka log segments, SQS if using a broker that spools to disk), cache persistence (Redis RDB/AOF files), local instance disks used for temp files or debug dumps, log aggregation storage. At rest encryption gaps hide in the stores nobody thinks of as "the database."
For each store, identify which mechanism applies and whether it's actually enabled, not just "supported by the vendor." A cloud provider offering encryption at rest as an option is not the same as your specific resource having it turned on. Check the actual setting:
RDS/Aurora: StorageEncrypted flag on the instance (this is EBS layer encryption presented as a database feature, not classic engine level TDE)
SQL Server: sys.dm database encryption keys, means encrypted
S3: bucket level default encryption configuration, plus check it isn't being overridden per object
MongoDB Atlas / self hosted with WiredTiger: encrypted storage engine flag, and which KMS backs it
Determine key custody. Provider managed key (you have no control, no audit trail on provider side key access) vs. customer managed key in a KMS (you control rotation, revocation, and get an audit log of every decrypt call). This matters because it changes which physical/insider threats are actually covered, a provider managed key means you're trusting the provider's internal access controls, full stop. (Full key custody mechanics, DEKs, KEKs, BYOK, are L04's territory; here you just need to know which bucket you're in.)
Confirm backups and derived copies inherit the same protection. This is the single most common real world gap. An RDS instance with today does not retroactively encrypt snapshots taken before that flag was set. A cross region snapshot copy can silently drop encryption if not explicitly re specified. An mongodump pulled to a local laptop for "just a quick look" is now sitting on an unencrypted disk regardless of what Atlas does. Trace the data through every copy it makes, not just its primary home.
Write the threat model paragraph (the artifact): for the specific store, in its specific deployment, state the attacker, what's covered, what isn't. Not a generic template, the actual answer changes based on who holds the key, whether backups are covered, and what's running on the same host.

Produce the artifact.

Pick one real data store you (or your team) actually operate, confirm what's enabled, and write one paragraph. Two worked examples to calibrate the level of specificity expected, yours should read like these, not like marketing copy.

Example 1, AWS RDS PostgreSQL instance

Check the setting, using the AWS managed default RDS key (not a customer managed key, note the alias, not a CMK ARN).
This instance has EBS layer encryption enabled on the default AWS managed KMS key. This protects against someone obtaining the underlying physical storage volume outside the AWS API, a decommissioned or misdirected disk, or a hypervisor level storage snapshot mishandled internally by AWS. It does not protect against anything that goes through a live database session: a leaked application DB credential, a SQL injection in the orders service, an over privileged read replica used for analytics, or an engineer with psql access and a legitimate reason to be there. It also does not cover the laptop of anyone who runs pg dump locally for debugging, that dump is plaintext the moment it lands on disk outside RDS. Because the key is AWS managed rather than customer managed, we also have no ability to revoke AWS's own decrypt capability or get a dedicated audit trail of key usage separate from RDS's own logs.

Example 2, S3 bucket storing uploaded user documents

SSE KMS with a customer managed key, public access blocked at the bucket level.
Objects in this bucket are encrypted at rest with a customer managed KMS key, which means we get a CloudTrail record of every decrypt and can revoke the key independently of deleting the bucket. This protects against physical media compromise at AWS and gives us a kill switch if we ever need to make the whole bucket unreadable fast. It does not protect against the actual likely breach path for this bucket: an IAM role or presigned URL with overly broad permissions, since the S3 API decrypts transparently for any authorized caller, SSE is invisible to that call entirely. Public access block is a separate control doing separate work; if it were ever misconfigured, SSE would not catch the resulting exposure, because a public GetObject request still authenticates successfully at the API layer and still gets plaintext back.

Notice what both paragraphs have in common: they name the specific key custody, the specific thing that is covered, and then are explicit that the realistic breach path (credential/API layer compromise) is untouched. That specificity, not the fact of encryption being "on", is the artifact.

Pitfalls.
Treating "encrypted at rest: yes" as a security control instead of a compliance checkbox. It closes one narrow threat (media theft) and says nothing about the threats that actually show up in breach reports, leaked credentials, SQLi, over permissioned roles, compromised app servers.
Old snapshots and backups predating the encryption toggle. Turning on StorageEncrypted for an RDS instance does not retroactively encrypt existing automated snapshots. Same for EBS volumes, same for exported database dumps sitting in an old backup bucket.
Assuming TDE stops a DBA or an app layer attacker. It decrypts transparently for any authenticated engine session. If your threat model includes "someone with a valid connection string," TDE is not the control you're looking for, that's an access control and application security problem, not an encryption at rest problem.
SSE C confusion. SSE C requires the client to supply the encryption key on every request, if nothing in your app is doing that, "the bucket supports SSE C" means nothing is actually happening. This is different from SSE S3/SSE KMS, which are on by configuration alone.
Provider managed keys presented as equivalent to customer managed keys. They satisfy the same compliance checkbox language ("data is encrypted with AES 256") but represent very different threat coverage, no independent audit trail, no revocation separate from deleting the resource, and implicit trust in the provider's internal controls.
FDE only protects a powered off or removed disk. A running, mounted instance decrypts on every read for the OS. If your mental model is "the disk is encrypted so RCE on this box is less bad," that's wrong, RCE gets plaintext exactly as easily as it would on an unencrypted disk.
Forgetting the data that leaves the "data store" boundary. Debug logs, core dumps, scratch files, local developer copies of production dumps, CSV exports for one off analysis, none of these inherit the origin store's encryption unless something explicitly re applies it.
Encrypted data files, unencrypted logs. Some database engines' TDE implementations historically covered the primary data files but left temp tablespaces, redo/WAL logs, or slow query logs in plaintext by default, sensitive values can leak through the side door even with the headline table "encrypted."
Confusing storage level encryption with the app layer gap it doesn't close. If the actual risk is "an attacker with a foothold in the app reads sensitive fields," the fix is field level encryption or tokenization (L05, L08), not a stronger at rest setting, at rest encryption cannot be strengthened its way into solving an application layer problem.
The Capital One pattern. In the 2019 Capital One breach, the data in S3 was encrypted at rest the whole time, SSE was on, exactly as documented. It didn't matter: a misconfigured web application firewall let the attacker get temporary credentials for an over permissioned IAM role, and that role had legitimate access. The API decrypted on request, same as it would for any authorized caller. This is the canonical real world case for the entire lesson: at rest encryption was never the control that could have stopped that breach, because the attacker never needed to touch the media, they went in through the front door with a stolen key to the room, not the filing cabinet.
"Encrypted" without saying which state. A vendor or a teammate saying "the data is encrypted" without specifying at rest, in transit, or in use is not giving you information you can act on, always push for the specific mechanism and the specific layer (see L01).

Terms used.
Full disk encryption (FDE), block device level encryption (LUKS/dm crypt, BitLocker, cloud volume encryption) that decrypts transparently for the mounted, running OS; protects powered off or removed media only.
Transparent Data Encryption (TDE), database engine level encryption of data files, logs, and backups on disk; decrypts transparently for any authenticated engine session, so it's invisible to SQL injection, leaked credentials, or DBA access.
Server side encryption (SSE), object storage level encryption (SSE S3, SSE KMS, SSE C) applied by the storage service before writing to media and removed before returning API responses; invisible to any authorized API caller.
Media theft threat model, the specific attacker at rest controls defend against: someone in physical possession of storage hardware, disconnected from the system that knows how to decrypt it.
Provider managed key vs. customer managed key (CMK), who holds and controls the encryption key; provider managed keys give no independent revocation or audit trail, CMKs do (full mechanics in L04).
Storage encrypted (RDS/EBS), cloud shorthand that usually means block volume (FDE equivalent) encryption under the hood, not classic engine level TDE, even when presented as a "database encryption" toggle.
SSE C, caller supplied key variant of S3 server side encryption; provides no protection unless the client actually supplies a key on every request.
Redo log / WAL (write ahead log), the database's durability journal; historically a common gap where TDE covered data files but not this log, letting sensitive values leak through backups of the log alone.
Data encryption key (DEK) / key encryption key (KEK), the two tier key structure most TDE and SSE KMS implementations use under the hood: a DEK encrypts the actual data, and a KEK (held in a KMS) encrypts the DEK. Full treatment in L04, here it's enough to know the "one key" story you're often told is actually two.

Going deeper.
L01 rest transit and use, the three states frame this lesson's threat model sits inside; at rest is one leg of a three legged stool, not the whole chair.
L02 tls in transit, the sibling control for data moving between systems; a store can be fully encrypted at rest and still leak everything over an unencrypted internal hop.
L04 envelope encryption and kms, the natural next question this lesson raises but doesn't answer: who actually holds the key, and how is it managed at scale (DEK/KEK, BYOK/HYOK).
L05 field vs storage level, the direct answer to this lesson's biggest gap: protecting specific sensitive fields against app layer and credentialed access, which storage level encryption structurally cannot do.
L06 secrets vs keys, the database credential or IAM key that lets an attacker bypass all of this transparently is a secret, not a key; understanding why they're managed differently matters here./postgresql/ index.md, for the mechanics (or absence) of native encryption options in Postgres specifically./mongodb/ index.md, for WiredTiger's encrypted storage engine and Atlas's encryption at rest configuration./aws/ index.md, for EBS, RDS StorageEncrypted, and S3 SSE configuration surfaces referenced throughout this lesson./database internals/ index.md, for how a buffer pool and page cache actually work, which explains why TDE's decryption point is "on read into memory," not "on query."


Part 8. Envelope Encryption And Kms.

L04, Envelope Encryption and KMS for Application Data.

Intuition.

You already know the shape of this problem from./secrets management/ index.md secrets management: never encrypt a secret directly with a key you use for everything, wrap a per item key with a master key instead. This lesson is that exact pattern, generalized from "one API token" to "ten million database rows" or "every file a user ever uploads."

The reason it generalizes cleanly is that the problem is the same at any scale: you need confidentiality for data at rest (./L03 encryption at rest.md L03 ), but you can't hand a single symmetric key to every service that touches the data, and you can't ask a remote key management API to encrypt or decrypt the actual bytes of every row on every request, that's too slow, too expensive, and it means your most sensitive payload has to leave your process and cross the network on every single read.

So you split the job in two. A data encryption key (DEK) does the actual work, it's a plain AES key, generated locally, used to encrypt/decrypt the bytes, then either discarded or cached briefly in memory. A key encryption key (KEK), which never leaves a key management service (KMS), does nothing but wrap and unwrap DEKs. The KMS call is cheap (it's encrypting 32 bytes, not your 4KB document), the plaintext DEK never touches disk, and, this is the part that makes it a design decision rather than just a cost optimization, you now get to choose the granularity of the DEK independently of the granularity of the KEK. One KEK in KMS can mint and wrap millions of distinct DEKs, each scoped to one record, one file, one tenant, or one table. That granularity choice is the actual engineering decision in this lesson, and it's a blast radius decision as much as a cryptography decision.

What's actually happening.

The envelope, concretely. For one piece of protected data:

To decrypt later: send encrypted DEK to KMS, KMS unwraps it using the KEK (which never leaves KMS), you get back the plaintext DEK, you use it locally to decrypt the ciphertext, then discard it again. The KMS API surface is exactly two calls, generate/wrap and unwrap, no matter how big the underlying data is.

KMS as the org's key authority. A KMS (AWS KMS, GCP Cloud KMS, Azure Key Vault, HashiCorp Vault's transit engine) is not a place you store data encryption keys. It's the authority that:
Holds KEKs in hardware backed storage (HSMs) and never returns key material in plaintext for anything above the DEK wrapping operation itself (a "non exportable" key).
Mediates every use through IAM: who can call Encrypt/GenerateDataKey (wrap) vs Decrypt (unwrap) vs RotateKey/ScheduleKeyDeletion (administer) are three separable permission sets.
Logs every single use, every wrap, every unwrap, by which principal, at what time, giving you an audit trail that "we encrypted the disk" (L03) never gave you.
Enforces key lifecycle centrally: rotation schedules, deletion holds, region policy, and (per L07, coming up) crypto period.

That last point is why KMS earns the word "authority": it's not a library, it's an org wide control point. Every team's app calls the same small set of KMS APIs against their own keys, and security/platform gets one place to see and revoke access, instead of forty services each rolling their own key file on disk.

The same idea, different vendor nouns. The pattern is identical everywhere; only the API names change, and knowing the mapping matters for reading someone else's infra code without re deriving the concept from scratch:

Customer managed key (CMK) vs provider managed key. When you turn on "encryption at rest" with one checkbox in RDS, S3, or Postgres TDE, the cloud almost always defaults to a provider managed key, a KEK the provider generates, owns, rotates, and controls access to. You get encryption, but you have no IAM policy over that key, no audit log you can query, and no ability to revoke it independently of deleting the resource. It satisfies "is the data encrypted at rest" but not "can you prove you control who can decrypt it."

A customer managed key (CMK) is the same mechanism, except you create the KMS key, you write the key policy (who may Encrypt, who may Decrypt, who may administer), you control rotation, and you can disable or schedule delete it independently of the data resource. This is the difference that shows up in a compliance audit: PCI DSS and most HIPAA BAAs don't ask "is it encrypted," they ask "who can decrypt it and can you prove that access is controlled and logged", a provider managed key can't answer that, a CMK can.

BYOK and HYOK, how far "customer managed" goes.

BYOK answers "I don't trust the provider's random number generator / I have a compliance mandate that key material must originate from our own HSM", but once imported, the key still lives in the provider's KMS and an unwrap is still a call to their service. HYOK answers a stronger requirement, "the cloud provider must never be capable of decrypting our data even under legal compulsion to them" (AWS calls this External Key Store / XKS, GCP calls it External Key Manager). The tradeoff is real: every decrypt now has an external network hop to your key manager, so if your key manager has an outage, the cloud provider's compute is up but every encrypted read fails. You've traded "trust the cloud provider" for "your own infrastructure is now a single point of failure for every read," which is exactly the kind of tradeoff worth naming out loud rather than defaulting into.

The workflow.

Designing the envelope chain for a real table or bucket, in order:
Classify what you're protecting and name the blast radius you're defending against. Not "sensitive data", a specific statement: "if one DEK is compromised, at most N records/files should be exposed" and "if the KEK is compromised, we need to be able to shut off access within X minutes." This number drives step 2.
Choose DEK granularity, per table, per tenant, per record, or per object/file. See the decision table in the artifact section; this is the central design call.
Provision the CMK. Decide provider managed vs CMK vs BYOK/HYOK based on compliance mandate and who needs demonstrable control. Write the key policy: which IAM principal(s) can GenerateDataKey/Encrypt (writers), which can Decrypt (readers), which can administer (rotate, disable, delete), these should usually be three different principals, not one. Concretely, that policy is a document, not a vague intention:

Note what's absent: no, no wildcard admin action granted to the service role, and the batch export or data science role that only ever needs to write new documents should not appear in this policy with at all, see Pitfalls.
Wire the write path: app calls KMS to generate a new DEK, encrypts the payload locally, stores ciphertext + wrapped DEK together, discards the plaintext DEK.
Wire the read path: app fetches ciphertext + wrapped DEK, calls KMS to unwrap, decrypts locally, discards the plaintext DEK (or caches it briefly with a short TTL if read volume demands it, see Pitfalls).
Instrument revocation. Confirm that disabling the CMK (or removing a principal's Decrypt grant) actually blocks reads within your stated window, and that this is tested, not assumed.
Plan rotation separately for KEK and DEK, covered in depth in./L07 key rotation and lifecycle.md L07, but the short version: KMS side KEK rotation re wraps automatically and needs no data touch; DEK rotation requires touching the data (lazy on next write, or an eager backfill job).

Produce the artifact.

Scope: a documents S3 bucket behind a multi tenant SaaS product. Each tenant's users upload files (signed contracts, ID scans, case attachments) that get stored as objects and referenced from a Postgres documents table (id, tenant id, s3 key, uploaded by, content type, created at).

Stated blast radius target: a single compromised DEK (e.g., leaked via a logging bug, a buggy cache, or a stolen worker process memory dump) must expose at most one document, never a whole tenant's document set and never the whole bucket. This is the sentence the granularity choice has to satisfy.

Granularity decision table:

Chosen design: two level envelope, per object DEK under a per tenant intermediate KEK, under one org CMK.
Layer 1 (org authority): one AWS KMS CMK, customer managed, key policy restricts to the IAM role only and to the same role; admin actions restricted to the platform security role. This is the single point where legal/compliance/security can pull the plug on the entire feature.
Layer 2 (blast radius boundary, tenant): on tenant provisioning, generate one tenant KEK: call GenerateDataKey against, store the wrapped tenant KEK in the tenants table (tenant id, wrapped tenant kek), discard the plaintext immediately after using it once (see next step). This is a KMS call only once per tenant, not once per document, this is what keeps call volume sane.
Layer 3 (blast radius boundary, document, the one that satisfies the stated target): on document upload, unwrap the tenant KEK locally in the app process (one KMS call, cached in memory for the duration of the request only, never persisted, never logged), generate a fresh random per document DEK locally (no KMS call, this is just ), encrypt the file with AES 256 GCM using that DEK, wrap the DEK with the in memory tenant KEK (local AES KW, no network call), store wrapped dek and the GCM nonce/tag in the documents row next to s3 key.

The read path is the exact mirror, and matters just as much for the audit story as the write path:

Every unwrap of the tenant KEK is a real KMS API call, which means it shows up in the provider's audit log with the caller identity attached, this is the artifact you hand to an auditor as evidence of "who decrypted what, when," something a provider managed key can't give you:

A spike in Decrypt call volume from that role, say, 50x the daily baseline overnight, is a cheap, high signal alert to wire up: it's one of the earliest indicators of a compromised app process attempting bulk exfiltration, and it's available for free once you're on a CMK with per operation logging (it doesn't exist at all for a provider managed key).

Justification against the blast radius target:
A leaked document DEK (e.g., a bug logs wrapped dek and it happens to have been unwrapped in the same process at that moment) exposes exactly one file, the target is met exactly, not approximately.
A leaked tenant KEK (compromise of the app process's memory while a tenant KEK is unwrapped in cache) exposes that tenant's documents only if the attacker also has the per document wrapped DEKs and ciphertext, it doesn't cascade to other tenants, and doesn't cascade to the org CMK.
The org CMK itself never leaves KMS in any form, so its "leak" scenario is really "the IAM policy is misconfigured", a policy review problem, not a key material problem, and revoking on it kills every tenant's access to every new tenant KEK unwrap immediately, which is the deliberate all stop lever.
KMS call volume stays at "provision time per tenant" instead of "per document," so this scales to millions of documents without hitting KMS rate limits or adding a network round trip to every upload/download, the two level envelope is what makes the fine granularity affordable.

Rejected alternative, and why: flat per object DEK directly under the org CMK (row 3 in the table) meets the same blast radius target but costs one KMS network call per upload and per download at scale, for a bucket serving thousands of downloads/minute, that's latency and cost with no additional security benefit over the two level design, since the tenant KEK layer already isolates blast radius to one document.

If this were a database table instead of a bucket: the same three layer chain applies to, say, a customer profiles table with a sensitive tax id column, the difference is only where the wrapped DEK and ciphertext live. Instead of an S3 object, the row itself carries tax id ciphertext, tax id wrapped dek, and tax id nonce as columns, and "per object DEK" becomes "per row DEK" (or per cell, if different sensitive columns in the same row need independent blast radius). The KMS/tenant KEK/CMK hierarchy, the write/read code shape, and the justification against the blast radius target don't change, only the storage substrate does. This is also exactly where the granularity question starts overlapping with field level encryption, which is./L05 field vs storage level.md L05 's subject.

Pitfalls.
Logging or caching the plaintext DEK. The entire model depends on the plaintext DEK existing only transiently in memory. A DEK that ends up in an application log, an APM trace, a Redis cache, or a core dump has silently collapsed your envelope back into "one key protects everything the log/cache/dump touches."
Reusing one DEK "for performance" across records that were supposed to be isolated. This is the single most common way teams accidentally undo the granularity decision they thought they made, a cache layer or connection pool ends up sharing a DEK across requests because generating a fresh one "felt expensive," which erases the blast radius boundary the design was built around.
Confusing "encrypted with KMS" with "access controlled." If the application's own IAM role always has, then an app layer compromise (stolen session, SSRF, RCE) unwraps keys exactly as easily as a legitimate request would, KMS stops media theft and unauthorized principal access, it does not stop a compromised application from reading its own data. This is the same at rest vs app layer boundary from./L03 encryption at rest.md L03, one level up.
Treating provider managed keys as satisfying a CMK compliance requirement. "It's encrypted at rest" and "you demonstrably control who can decrypt it" are different claims; auditors for PCI DSS/HIPAA ask the second one.
Over granularizing without a two level envelope and hitting KMS throttling. GenerateDataKey/Decrypt calls have account level rate limits (thousands/sec, not unlimited); a naive per row DEK design that calls KMS directly on every row read of a hot table will throttle under load. The fix is a KEK hierarchy (as in the artifact above) or a short TTL in memory DEK cache, not abandoning fine granularity.
Assuming KEK rotation re encrypts your data. Rotating the CMK in KMS produces a new key version and wraps future DEKs with it; DEKs already wrapped under the old version still unwrap fine (KMS keeps old versions live for exactly this reason), but if the rotation was a response to a suspected compromise, the old key version must be explicitly retired/destroyed and every DEK it ever wrapped must be re wrapped or the data re encrypted. "We rotated the key" is not the same claim as "the compromised key can no longer decrypt anything." Depth in./L07 key rotation and lifecycle.md L07.
Single region KMS key as an availability blind spot. If your CMK lives in one region and that region has an outage, every unwrap call fails even though your data plane (S3, DB) may be fine elsewhere, multi region keys exist for exactly this failure mode but add key material sync scope to reason about.
Adopting HYOK for the compliance story without pricing the operational cost. Holding your own key genuinely removes the cloud provider's ability to decrypt your data, but it also means your key manager's uptime is now a hard dependency for every read/write, including the cloud provider's own ability to serve you during an incident.
Treating envelope encryption as a substitute for reducing what data you hold at all. Encrypting a field well is not the same as not having the field, data minimization and tokenization (./L08 tokenization and minimization.md L08 ) remove data from scope entirely; envelope encryption only controls who can reveal it.
Granting Decrypt to a role that only ever needed to write. A batch export job, a data science notebook role, or a backup verification script often gets "just in case" during setup and never has it removed. That role is now part of the blast radius even though it never legitimately reads production plaintext, a compromised CI credential or a leaked notebook can use it to unwrap keys nobody expected it to hold. The write only path only ever needs GenerateDataKey/Encrypt; if a job later needs to read, that's a deliberate, reviewable policy change, not a default.
No tested plan for what happens when the KMS call fails. Every read and write now has a hard dependency on a network call to KMS succeeding. Teams that only test the happy path discover during a real KMS throttling event or regional blip that their retry logic is either absent (every read 500s) or unbounded (a retry storm that makes the throttling worse), this needs the same "what's the actual failure mode" scrutiny as any other external dependency, not an assumption that "AWS is basically always up."

Terms used.
DEK (data encryption key), the key that actually encrypts the data; generated per unit of granularity (record/tenant/file), used briefly, then discarded or cached with a short TTL.
KEK (key encryption key), the key that wraps/unwraps DEKs; lives inside a KMS and (ideally) never leaves it in plaintext form.
Envelope encryption, the two layer pattern: DEK encrypts data, KEK encrypts DEK, both are stored/managed, only the KEK requires a trusted service.
KMS (key management service), the centralized service (AWS KMS, GCP Cloud KMS, Azure Key Vault, Vault transit) that holds KEKs, mediates access via IAM, and logs every key operation.
CMK (customer managed key), a KMS key you create and control the policy/rotation/lifecycle of, as opposed to a provider managed key the cloud creates and controls for you by default.
Provider managed key, the default key behind a one checkbox "encrypt at rest" feature; you get confidentiality but no independent access control or audit trail over the key itself.
BYOK (bring your own key), key material generated outside the cloud provider (your own HSM) and imported into their KMS; the key still lives in their KMS after import.
HYOK (hold your own key), key material never leaves your own infrastructure; the cloud provider calls out to your external key manager for every unwrap (AWS XKS, GCP EKM).
Wrapping / unwrapping, encrypting/decrypting a key (as opposed to data) with another key; the KMS side operation.
Blast radius, the scope of data exposed if one specific key is compromised; the variable that DEK granularity is chosen to control.
Key policy / IAM policy on a key, the access control document naming which principals may Encrypt/GenerateDataKey (write) vs Decrypt (read) vs administer (rotate/delete) a given KMS key.
HSM (hardware security module), tamper resistant hardware that generates and stores key material such that it cannot be extracted in plaintext, underlying most KMS implementations.
Multi region key, a KMS key replicated across regions so unwrap calls survive a single region outage, at the cost of key material sync complexity.

Going deeper.
Siblings in this guide: this lesson assumes./L01 rest transit and use.md L01 's threat model framing and./L03 encryption at rest.md L03 's "at rest ≠ app layer safe" boundary. It feeds directly into./L05 field vs storage level.md L05 (does the DEK protect a whole object/row, or one field?)./L06 secrets vs keys.md L06 (a DEK/KEK is a key, not a secret, different lifecycle)./L07 key rotation and lifecycle.md L07 (rotation and crypto shredding mechanics referenced above)./L08 tokenization and minimization.md L08 (removing data from the envelope's scope entirely), and./L10 org wide data protection program.md L10 (KMS key governance across many teams, not just one bucket)./secrets management/ index.md secrets management, the single secret version of this exact envelope pattern; read that guide first if this lesson's KMS mechanics felt unfamiliar./aws/ index.md aws, KMS key policies, GenerateDataKey semantics, grants vs key policies, and multi region key replication in AWS specifically./postgresql/ index.md postgresql and./mongodb/ index.md mongodb, how TDE/provider managed at rest encryption in a managed database relates to (and is not a substitute for) application level envelope encryption of specific columns/fields./privacy compliance law/ index.md privacy compliance law, why auditors distinguish CMK from provider managed keys, and what BYOK/HYOK are typically invoked to satisfy (data residency and sovereign control requirements)./threat modeling/ index.md threat modeling, for formally stating the blast radius target this lesson's artifact justifies against, before picking DEK granularity.


Part 9. Field Vs Storage Level.

L05, Field Level vs Storage Level Encryption.

Intuition.

Storage level encryption is a locked warehouse. Steal the building, break in through the loading dock, walk off with a hard drive, you get nothing but ciphertext. But once you're standing inside with a valid badge (a live connection to the running database), every box on every shelf is wide open. The warehouse doesn't know or care which boxes hold birthday cards and which hold medical records; it protects the building, not the contents.

Field level encryption is putting specific boxes in their own safe, inside the warehouse. Now even someone with a badge, a DBA running, an attacker who got read access through a SQL injection bug, a leaked backup restored onto attacker controlled hardware, sees a locked box where the SSN column used to be. They need a second, independent key to open it, and that key deliberately does not live in the warehouse.

That's the whole trade off in one sentence: storage level encryption defends against someone stealing the disk; field level encryption defends against someone who is already inside the application's normal query path. Almost every real breach in the last decade, leaked DB dumps, SQL injection, an over permissioned analytics account, a compromised app server with a live DB connection, happens inside the warehouse, which is exactly the scenario storage level (TDE) encryption was never designed to stop. But field level encryption isn't free: the moment a column is encrypted client side, the database can no longer look inside it, and every WHERE, LIKE, JOIN, and index you were relying on for that column either breaks outright or has to be rebuilt on top of the ciphertext through a side channel. This lesson is about making that granularity decision column by column, on purpose, instead of discovering the trade off in production.

Quick reference before the mechanism, because this is the table people actually reach for mid design review:

What's actually happening.

Storage level (transparent) encryption sits below the application entirely. Full disk encryption, cloud object store server side encryption, and database TDE (Transparent Data Encryption, SQL Server, Oracle, and similar) all encrypt pages or blocks on their way to and from physical media. The database engine holds the key, decrypts pages into its buffer cache on read, and the application issues completely ordinary SQL against completely ordinary plaintext values in memory. Every index, every WHERE clause, every join works exactly as if encryption didn't exist, because from the query engine's point of view it doesn't, decryption happens one layer below the query planner. The threat this stops: someone walks off with a physical disk, a VM snapshot, or an unencrypted backup file. The threat this does not stop: anyone who can get the database engine itself to hand back rows, a live SQL connection, a SQL injection vulnerability, a compromised application server using its normal DB credentials, an internal user with broad read access, or a backup restored with the app's own decryption key still attached to it. TDE's key protects the media; it does nothing once the engine is willing to decrypt for you.

Field level (application level) encryption moves the encrypt/decrypt boundary up into the application, or into a client side driver layer that runs before a query ever leaves the app process. The value for a specific column is encrypted in application memory, using a key the database itself never has access to (see L04 envelope encryption and kms.md L04 for where that key comes from), and only the resulting ciphertext is sent to the database. The database stores, indexes (or fails to index), and returns bytes it cannot interpret. Now a DB only compromise, SQL injection, a leaked dump, a nosy DBA, a misconfigured read replica exposed to the internet, yields unreadable blobs for that column, because the attacker has database access but not application/KMS access. The two credentials are in genuinely separate trust domains. This is the entire value proposition of field level encryption: it narrows the blast radius of a database compromise down to "everything except the fields we bothered to encrypt," at the cost of the database no longer being able to do anything useful with those fields.

Deterministic vs. randomized ciphertext is the knob that decides how much of that cost you pay, per field.
Deterministic encryption: the same plaintext always produces the same ciphertext (e.g., AES SIV, or AES GCM with a nonce derived from the plaintext itself rather than randomly generated). This means you can put a unique constraint on the ciphertext column, do an equality lookup, and even build a B tree index on it that works exactly like it would on plaintext. The cost: it leaks equality. Anyone with read access to the raw ciphertext, even without the key, can see which rows share the same underlying value, and can run frequency analysis against it (two patients share a ciphertext in the diagnosis column becomes they very likely share a diagnosis, without ever decrypting anything).
Randomized (probabilistic) encryption: the same plaintext produces a different ciphertext every single time, because a fresh random IV/nonce is mixed in (standard AES GCM with a random nonce). This is semantically secure, ciphertexts leak nothing about equality, ordering, or frequency, but it is now useless to the database for anything except "give me the row I already know the primary key for." No equality search, no index, no sort, no join, no LIKE.

The practical resolution most real systems land on is a blind index: encrypt the actual stored value with randomized encryption (maximum security for the payload), and separately compute a deterministic, one way, keyed token, usually, stored in a sibling column purely for equality lookup. The blind index still leaks equality (two rows with the same HMAC share the same underlying value), but it never leaks the value itself, and the payload column stays fully randomized. This is the pattern behind tools like CipherSweet, MongoDB Client Side Field Level Encryption's equality queries, and most hand rolled "encrypted searchable" columns in production systems.

The workflow.

Work through this per column, not per table, granularity decisions don't generalize across a schema.
Classify the column. Is it PII, PHI, PCI, a credential, or genuinely non sensitive (a status enum, a timestamp, a foreign key)? If it carries no regulatory or privacy weight, storage level TDE is sufficient and you stop here, don't encrypt what doesn't need it, since every field level column adds real operational cost (see Pitfalls).
Name the query pattern the application actually needs on this column, today, not hypothetically. Exact match lookup (login by email)? Range query or sort (filter appointments by date)? Substring/prefix search (autocomplete by name)? Aggregation? Or is it write and retrieve by id only, never filtered or sorted on its own value (free text clinical notes, a stored SSN that's only ever pulled for one specific patient's record)?
Pick granularity from the answer to (2):
No query need beyond retrieval by owner becomes field level, randomized. Maximum protection, zero query cost because you were never querying on it anyway.
Exact match / uniqueness need becomes field level, randomized payload + deterministic blind index for the lookup path. Don't reach for plain deterministic encryption of the payload column itself when a blind index gets you the same lookup capability with a smaller leakage surface.
Range, sort, partial match, or aggregate need becomes this is usually a sign the field should stay storage level only, because field level encryption fundamentally cannot support these operations without either (a) building a parallel unencrypted index of derived, less sensitive values (e.g., store birth year in the clear for age bracket reporting while date of birth itself is encrypted), or (b) decrypting into the application and doing the operation there, which doesn't scale past small result sets. Say this trade off out loud to the team rather than discovering it during an incident.
Decide where the encrypt/decrypt boundary actually lives. "Field level encryption" is only as strong as where the key touches. True application layer encryption happens in app code (or an app adjacent client driver) before the value is ever serialized into a SQL statement, the DB process never sees the key. Native "column encryption" features that run key material through the database engine itself (Postgres pgcrypto's, MySQL AES ENCRYPT) are field shaped but not field level secure, because anyone with SQL access and the key argument in the same statement (or in a stored proc, or in the query log) can decrypt inline. Genuine client side field encryption, SQL Server Always Encrypted, MongoDB CSFLE/Queryable Encryption, or hand rolled app layer crypto, is the only version that survives a DBA or SQL injection level compromise.
Trace the column downstream. Storage level only fields are plaintext the instant they leave the primary's encrypted disk: read replicas, CDC streams (Debezium/Kafka), ETL into a data warehouse, ORM query logs with bind parameter values, and APM traces all see plaintext. Field level ciphertext stays opaque through every one of those hops, because it was never plaintext to begin with past the app boundary. This is often the deciding factor for "does this field really need to be field level," independent of the DB compromise threat model.
Write down exactly what breaks. For every field level column, state which SQL capabilities are gone: no partial match, no range predicates (, BETWEEN) on randomized fields, no on randomized fields, no case insensitive match without a separate normalized blind index, no full text search, no aggregate functions, no joins on randomized values. This list is the actual deliverable engineers downstream need, not "email is encrypted," but "email is encrypted; you can look it up by exact match via email bidx, you cannot LIKE it, and a case difference in the input will miss the blind index unless you normalize first."

Produce the artifact.

Real schema: a telehealth scheduling app's patients table. For each column, the granularity decision, the deterministic vs randomized call, and exactly what breaks.

Migration sketch for the email decision, showing the blind index pattern concretely:

Application side pseudocode for the write path:

The artifact's real deliverable is the table above plus one sentence per row justifying the call, that sentence is what a future engineer reads before they try to add a filter on email enc and can't figure out why it silently returns nothing.

Pitfalls.
Deterministic (or blind indexed) encryption on a small value domain is nearly as bad as plaintext. date of birth has roughly 36,500 possible values across a century. An attacker with DB only access (no key) can't decrypt, but if they can also get a single confirmed plaintext becomes ciphertext pair, from one leaked record, a public data source, or their own test account, frequency analysis and known plaintext attacks against the deterministic token get meaningfully easier as the domain shrinks. Flag low cardinality fields explicitly rather than blind indexing them by default.
Putting the key next to the data it protects. Field level encryption only works if the key lives in a genuinely separate trust boundary from the database, a KMS the app calls, not a config table in the same database, and not a KMS grant that's as broad as the DB's own read grant. If whoever can read the DB can also fetch the key, you've built storage level encryption with extra steps (see L04 envelope encryption and kms.md L04 ).
Discovering the query break in production, not in design. A team encrypts full name field level, ships it, and a week later product asks for name autocomplete. Panic driven fixes are almost always worse than the alternative would have been (a dedicated search index that never stores the raw value, built up front). Naming the broken capability in the artifact before shipping is the entire point of step 6 in the workflow.
Mistaking DB native "encryption functions" for application layer security. pgcrypto's run inside a SQL statement means the key passed through the SQL layer, into the query planner, potentially into pg stat statements, into slow query logs, into any replication stream that ships statements rather than rows. It is field shaped encryption, not field level security, unless the encrypt/decrypt genuinely never crosses into the database process. Always Encrypted (SQL Server) and CSFLE (MongoDB) are correct references for what "the DB never has the key" actually looks like.
Forgetting the fields fan out. Storage level only protection stops at the primary's disk. The same plaintext flows unencrypted into read replicas, CDC/Kafka pipelines, warehouse ETL jobs, and, very commonly missed, ORM/driver query logs that record bind parameter values at INFO or DEBUG level. Field level ciphertext is the only thing that survives all of those hops unchanged, which is often the real deciding factor, independent of the DB compromise threat model.
Treating a blind index as leak free. A blind index still allows, an attacker with read only DB access, no key at all, can still learn "these 40 rows share a value" without ever decrypting anything. State this residual leakage in the artifact instead of presenting blind indexes as a solved problem.
Underestimating rotation cost. Rotating a TDE/storage level key is usually a key wrap operation the engine does under the hood in seconds. Rotating a field level key on a deterministically indexed column means recomputing every blind index and re encrypting every row, a live, often multi hour migration. The queryability win at write time is paid back at rotation time (forward link to L07 key rotation and lifecycle.md L07 ).
Field level encrypting a value that another table joins against. If insurance member id were also stored as a foreign key like reference in a claims table, encrypting it randomized in one table and leaving it plaintext (or independently re encrypted, with a fresh nonce, so the ciphertext differs) in the other silently breaks the join, the values were logically equal but are no longer byte equal anywhere. Cross table joins on a sensitive value require either the same deterministic blind index computed identically on both sides, or moving the join key itself to a non sensitive surrogate (a UUID) and keeping the sensitive value out of the join path entirely, the better fix in most schemas.
Ignoring the KMS round trip. Every field level encrypt/decrypt that isn't served from a cached DEK means a network call to the KMS in the request path. Teams either eat the latency (fine for a login lookup, bad for a report that touches 50,000 encrypted notes) or cache the unwrapped DEK in app memory, which is the correct fix, but it reopens part of the exposure window field level encryption was trying to close: a compromised app process now holds live key material, not just a KMS credential. Cache lifetime is a real security decision, not just a performance tuning knob (forward link to L07 key rotation and lifecycle.md L07 for how long is defensible).

Terms used.
Storage level (transparent) encryption, encryption applied below the query engine (disk, TDE, object store SSE); application code is unaware it exists.
Field level / application level encryption, encryption applied to specific column values before they reach the database, using a key the database never holds.
Deterministic encryption, same plaintext always yields the same ciphertext; enables equality search and uniqueness constraints, leaks equality/frequency.
Randomized (probabilistic) encryption, same plaintext yields different ciphertext each time via a random nonce/IV; semantically secure, unqueryable by the DB.
Blind index, a deterministic, one way, keyed token (typically HMAC) stored alongside a randomized ciphertext payload, used purely to support equality lookup without weakening the payload's own encryption.
Semantic security, the property that ciphertexts reveal nothing about the plaintext, including whether two ciphertexts encrypt the same value (what randomized encryption provides and deterministic encryption gives up).
AAD (additional authenticated data), context (e.g., table name, row id) bound into an authenticated ciphertext so it can't be silently copied into a different row/column and still decrypt.
Always Encrypted / Client Side Field Level Encryption (CSFLE), driver level field encryption features (SQL Server, MongoDB) where the key never reaches the database server process, as opposed to server side functions like pgcrypto that run inside the DB.
Format preserving encryption (FPE), encryption whose ciphertext has the same shape as the plaintext (e.g., a 16 digit "card number" that's still 16 digits); a specialized tool, more often used for tokenization than general field protection, see L08 tokenization and minimization.md L08.

Going deeper.
L01 rest transit and use.md L01 for the threat model frame this whole granularity call sits inside, field level and storage level are both "at rest" answers to different attackers.
L04 envelope encryption and kms.md L04 for where the field level key actually comes from (DEK/KEK, KMS) and why it must live outside the DB's trust boundary.
L07 key rotation and lifecycle.md L07 for the rotation cost this lesson's Pitfalls section flags, deterministic/blind indexed fields are the expensive case.
L08 tokenization and minimization.md L08 for the next step past field level encryption: removing the sensitive value from the database's blast radius entirely instead of protecting it in place (this is what actually happens to card PANs, see the payment card last4 row in the artifact).
L09 encryption in use.md L09 for the honest state of "searching encrypted data" beyond blind indexes, structured/queryable encryption schemes (e.g., MongoDB Queryable Encryption) push the boundary but come with real, narrow limits, not a general solution.
for pgcrypto specifics and why native SQL layer encryption functions don't meet the field level bar on their own.
for CSFLE/Queryable Encryption as a concrete driver side implementation of the randomized payload plus blind index pattern.
for how the DEK/idx key used in this lesson's code samples is itself stored, accessed, and audited.
for how HIPAA's "minimum necessary" standard and PCI DSS's cardholder data scoping rules turn directly into the column by column classification pass in step 1 of the workflow.
for the general practice of naming the attacker before choosing a control, which is the exact move this lesson makes for encryption granularity specifically.


Part 10. Secrets Vs Keys.

L06, Secrets vs Keys, Two Objects, Two Lifecycles.

Intuition.

Think about the difference between an ID card and a padlock.

An ID card proves who you are. A bouncer checks it against your face, waves you in, and hands it back. If you lose the card, the fix is simple and total: report it lost, the old card stops working the moment it's cancelled, and you get a new one. Nothing that happened before the loss is retroactively at risk, the bouncer already checked your face on the nights you got in. The only exposure window is between "card went missing" and "card got cancelled."

A padlock is different. It doesn't prove anything about you, it protects the contents of a box over time. If someone copies your padlock's key, the fix isn't "cancel the key." The box is still sitting there, still locked with the old mechanism, and everything ever put in that box, last week, last year, is readable by anyone holding the copied key, for as long as they have access to the box. You have to change the lock itself and, worse, you have to physically move everything already inside it into a box with the new lock, or accept that the old contents stay exposed.

That's the whole lesson: a secret is an ID card, it proves identity or authorizes an action at the moment it's checked, and compromise is fixed by revocation (kill it, issue a new one, done). A cryptographic key is a padlock, it protects a body of data continuously over its lifetime, and compromise is fixed by rotation (new key, and, the part everyone forgets, re securing whatever the old key was protecting). Conflating the two means you either revoke something that needed re encryption (and quietly leave historical data exposed), or you try to "rotate" something that just needed to be killed (and waste an afternoon re encrypting nothing).

What's actually happening.

A secret is a credential. Its entire job is to be compared, against a stored hash, a lookup table, an expected signature, at a bounded, instantaneous moment: the login request, the API call, the SSH handshake. Once verification passes, the secret has done its work for that transaction. It doesn't keep "protecting" anything after the check; it just gates the next check. Examples: passwords, API keys, session tokens, database credentials, OAuth client secrets.

Because a secret only proves access, compromise has a clean boundary: an attacker can impersonate you from the moment they get the secret until the moment it's revoked. Nothing before that window is retroactively exposed (past authenticated actions already happened and are logged, not "leaked"), and nothing after revocation is exposed either, because the check simply starts failing. This is why the correct response to a compromised secret is revocation, delete or invalidate the credential record so the next verification attempt fails, issue a replacement, and audit what happened during the exposure window. Revocation is cheap and (mostly) instantaneous because it doesn't require touching any data, it just requires changing what the verifier accepts.

A cryptographic key is a transformation function's input. It doesn't get "checked", it gets fed into an algorithm (AES GCM, RSA, ECDSA, HMAC SHA256) that mathematically operates on a body of data, often for years, across potentially millions of records. Examples: a data encryption key (DEK) wrapping a tenant's rows, a key encryption key (KEK) in a KMS, a TLS certificate's private key, an HMAC signing key.

Because a key protects data, not a single access event, compromise is retroactive and unbounded: anyone who captured the key can decrypt every piece of ciphertext that key ever touched, last year's backups, last month's exports, today's writes, for as long as they can get their hands on that ciphertext (a DB snapshot, an S3 bucket, a leaked backup tape). Deleting or "revoking" the key doesn't undo that; the ciphertext is already sitting wherever it's sitting, and it stays exposed until it's either re encrypted under a new key or destroyed. This is why the correct response to a compromised key is rotation: generate a new key, and, the step teams skip, re encrypt (or plan the re encryption of) everything the old key protected, because the old key's exposure is not undone just because it's no longer used for new writes.

Keys also rotate on a schedule without any compromise, purely because cryptographic material has a crypto period, a bounded amount of time or ciphertext volume a given key should be trusted for, driven by algorithm aging, compliance mandates, and the statistical risk of reuse. That routine, non incident rotation is called deprecation: the old key stops being used for new encryption but stays alive in a decrypt only state until everything it wrote has aged out or been migrated. Secrets don't really have this concept in the same way, a password doesn't get less trustworthy the more times it's checked, only the longer it sits unchanged and unaudited.

Lifecycle divergence, side by side:

The practical consequence: revoking a secret is an API call. Rotating a key is a migration project. Designs "quietly break" when someone applies the cheap fix to the expensive problem, deleting a key like it's a password, or treating a key rotation like it's a five minute credential swap.

The workflow.

Use this four question procedure to classify any "protected value" in a system and derive the correct compromise response.

1. What is this value used for, comparison, or transformation?
Does the system compare it against an expected value to let something through (a secret), or does it feed it into a cryptographic algorithm to transform data (a key)? If you can point to the exact line of code where it's or, it's a key. If it's or a token lookup, it's a secret.

2. What does compromise actually expose?
For a secret: everything an attacker can do as you, from now until you revoke it. Bounded, forward looking.
For a key: everything an attacker can read or forge that was ever protected by it, including data written before the compromise was even discovered. Unbounded, retroactive.

3. What's the correct action?
Secret compromised becomes Revoke. Invalidate the credential immediately, issue a replacement, force re authentication for anything relying on it, and audit access logs for the exposure window. No data touches this operation.
Key compromised becomes Rotate. Generate a new key, stop using the old one for new writes, and, this is the step that's easy to skip, assess and re encrypt whatever ciphertext the old key protected (eagerly, or lazily on next access, mechanics covered fully in L07). Treat it as a data exposure incident, not a credential incident.

4. Watch for hybrids, one value doing two jobs.
Some values are named like secrets but behave like keys. A JWT SECRET env var used to HMAC sign session tokens is, technically, a cryptographic key: it's fed into an algorithm (HMAC) over a body of data (every token ever issued), not compared. Naming convention calls it a "secret," but its lifecycle needs key discipline, key versioning (a kid so old and new keys can both verify during a rollover window) rather than a hot in place swap, which would instantly invalidate every outstanding token. The rule of thumb: classify by what the value does, never by what it's called.

Produce the artifact.

Inventory of "protected values" for a mid size SaaS app, each classified and given a compromise response action:

Notice the pattern in the "why" column: every row classified Secret has a verb like compared or looked up; every row classified Key has a verb like encrypts, wraps, or HMAC operation over. That verb test is the fastest way to sort a real inventory without getting tangled in what each value happens to be named in an env file.

Pitfalls.
Deleting a key like it's a password. A team suspects a DEK is compromised and immediately deletes/disables it the way they would a leaked API key. Result: every row encrypted under that DEK that hasn't yet been migrated becomes permanently undecryptable, an accidental, premature crypto shred of live data, self inflicted by applying "revoke and forget" to something that needed "rotate and re encrypt."
No key versioning on rotation. A signing key (HMAC or JWT) gets hot swapped in place with no kid and no dual verification window. Every outstanding token fails validation the instant the swap happens, a mass logout that looks like an outage, caused by treating a key rotation like a one line secret update.
Declaring the incident closed after changing the key value. A leaked encryption key gets replaced going forward, and the team closes the ticket. But the attacker who captured the old key can still decrypt every piece of ciphertext they've already captured or can still reach, DB snapshots, S3 objects, backup tapes, because the exposure was retroactive and the old ciphertext was never re encrypted or destroyed. Rotating stops future exposure; it does nothing about the past unless someone explicitly re encrypts or destroys what's already out there.
No inventory of what encrypts what. Nobody has written down which KEK wraps which DEKs, or which service owns which signing key. When a KEK rotation event happens (scheduled or emergency), it turns into an unplanned discovery and scramble exercise instead of a runbook execution. The artifact produced above, a classified inventory with a named compromise response per row, is exactly the missing piece; without it, incident response starts with "wait, what does this key even protect?" (see L10 for the org wide version of this inventory).
One value doing two jobs. A static API key is also reused as an HMAC secret to sign outbound request payloads for audit purposes. Revoking it (correct for the authentication job) is fine going forward, but it also silently invalidates the verifiability of every previously signed audit log entry, and rotating it (correct for the signing job) requires every downstream consumer to update in lockstep, exactly like a shared key. The fix is to split the value into two independent secrets/keys, each with its own lifecycle, rather than letting one credential carry two unrelated responsibilities.
Satisfying compliance rotation mandates on the wrong object. PCI DSS and similar frameworks require periodic "key rotation" for anything protecting cardholder data. Teams that never separated their inventory into secrets vs. keys sometimes satisfy the audit by rotating an unrelated API key or password on the mandated cadence, while the actual cryptographic key protecting the cardholder data field has never been rotated at all.

Terms used.
Secret, a credential that proves identity or authorizes an action; verified by comparison at a bounded moment; compromise is fixed by revocation.
Cryptographic key, a value fed into an algorithm to transform data (encrypt/decrypt/sign/verify) over an extended, often data volume bound lifetime; compromise is fixed by rotation.
Revocation, invalidating a secret so future verification attempts fail; requires no data migration, only a change to what the verifier accepts.
Rotation, replacing a key with a new one and transitioning the data/messages it protected to the new key, either immediately (eager) or over time (lazy).
Deprecation, a key's non emergency retirement stage: no longer used for new encryption, kept alive in decrypt only mode until everything it wrote ages out.
Crypto period, the bounded time or ciphertext volume a given key is trusted to protect before scheduled rotation, independent of any compromise.
DEK (data encryption key), the key that directly encrypts application data (a record, a file, a tenant's rows); usually short lived and itself encrypted by a KEK.
KEK (key encryption key), the key that wraps/unwraps DEKs, typically held in a KMS or HSM; compromising a KEK exposes every DEK it has ever wrapped.
Key versioning / kid, tagging signed or wrapped material with which key version produced it, so old and new keys can both verify/decrypt during a rotation window.
HMAC, a keyed hash used to sign/verify data integrity; the "key" input makes it a cryptographic key even when the codebase names the variable.
Crypto shredding, destroying a key to render everything it protected permanently unreadable, used deliberately as a deletion mechanism (and, accidentally, as a pitfall when done prematurely).

Going deeper./data protection/L04 envelope encryption and kms.md L04, Envelope Encryption and KMS for Application Data, the DEK/KEK vocabulary this lesson assumes; read it first if "wraps/unwraps" is unfamiliar./data protection/L07 key rotation and lifecycle.md L07, Key Rotation and Lifecycle Management, the full mechanics of rotation this lesson only names: lazy vs. eager re encryption, crypto period math, crypto agility./data protection/L08 tokenization and minimization.md L08, Tokenization and Data Minimization, an alternative strategy that removes a sensitive value from the system entirely, sidestepping both revocation and rotation for that value./data protection/L10 org wide data protection program.md L10, The Architect: An Org Wide Data Protection Program, turning the single system inventory from this lesson into org wide key governance and incident response./secrets management/ index.md, the operational tooling (Vault, cloud secret managers) for storing, distributing, and revoking secrets day to day./web auth/ index.md, session tokens and JWTs as the secret side of this lesson's hybrid cases./threat modeling/ index.md, for systematically reasoning about "what does compromise expose" (Question 2 in this lesson's workflow) across a whole system, not just one value at a time.


Part 11. Key Rotation And Lifecycle.

L07, Key Rotation and Lifecycle Management.

Intuition.

Think of a landlord who owns a 500 unit apartment building. Each unit has its own lock (a data encryption key, one per tenant). The building's master key system, the thing a locksmith uses to cut all those unit keys, is itself protected behind one very well guarded master key (a key encryption key). When a tenant moves out, the landlord doesn't demolish the building or re key every other unit. He re keys that one lock, or simpler still, just throws away the only copy of that unit's key and changes the deadbolt. The building stands; the other 499 tenants never notice.

That's the whole chapter in one image. A key is not a fact you assert once ("we encrypt data"), it's a physical object with a birth, a working life, a retirement, and a death, and the way you manage that lifecycle determines whether rotation is a Tuesday afternoon non event or a multi week fire drill, and whether "delete this customer's data" is a single DELETE statement or a doomed grep through petabytes of backups.

Lesson 6 drew the line between secrets (revoked) and keys (rotated). This lesson is what "rotated" actually means in practice: the stages a key moves through, how long it should live at each stage, what happens to the data under it when you move it along, and the one trick, crypto shredding, that turns "destroy a key" into "delete data" without touching the data at all.

What's actually happening.

A cryptographic key is just a sequence of bits with a formally defined scope of legitimate use. Nothing about it is inherently permanent, deleting it is trivial (it's data, like any other data). What's hard is deciding when it's safe to delete it, and that's what lifecycle management formalizes. NIST SP 800 57 codifies this as a state machine so that "safe to delete" isn't a judgment call made under pressure during an incident.

The six stages, in order:
Generate, key material is created (ideally in an HSM or KMS, never by hand, never from a weak PRNG) but not yet trusted for real traffic. Pre flight: is the algorithm/length still approved? Is it tagged with an owner, a purpose, a crypto period?
Activate, the key is approved and distributed to whatever will use it. It can now be used to encrypt and decrypt.
Use, the operational phase. This is where a key spends most of its life: actively wrapping new DEKs, actively encrypting new records, actively decrypting reads.
Deprecate, the key is retired from new encryption but must still decrypt data that was written under it. This is the load bearing stage that everyone underestimates: a key doesn't go from "in use" to "gone," it goes from "read write" to "read only," and it can sit here for a long time if you're doing lazy re encryption (below).
Archive, the key is pulled out of the live path entirely (offline, cold storage, HSM export under seal, or "disabled" in your KMS) but retained because compliance, legal hold, disaster recovery, or an old backup snapshot might still need it. Nothing reads or writes with an archived key in normal operation, it only comes back out under an explicit recovery procedure.
Destroy, the key material is irrecoverably wiped. Any ciphertext still depending on it becomes permanently unrecoverable, forever. This is the only truly irreversible stage in the whole lifecycle.

If you've read NIST SP 800 57 directly, you'll see it collapses this into four coarser states, pre operational, operational, post operational, and destroyed, with generate/activate folding into pre operational becomes operational, use/deprecate both living inside operational (split by whether the key still does new encryption), and archive sitting inside post operational. The six stage version used here is the practitioner's expansion of that model: it's the same state machine, just broken out at the granularity that actually maps to distinct operational decisions (a key in "deprecate" needs different monitoring and different access controls than a key in "archive," even though NIST files both under the same umbrella term). Use whichever granularity your compliance framework asks for, the underlying discipline doesn't change.

Why bother with a separate archive stage instead of going straight from deprecate to destroy? Because "nothing currently decrypts with this key" and "it is safe to permanently destroy this key" are different claims. A backup snapshot taken six months ago might still be sitting in cold storage, encrypted under a key you deprecated five months ago. If you destroy that key the moment live traffic stops using it, that backup becomes silently unrecoverable, and you won't find out until the day you actually need to restore from it. Archive is the deliberate pause that exists specifically to let backup retention windows, legal holds, and audit requirements run out before you take the irreversible step.

Crypto period is the span of time a specific key is authorized for the originator usage function (encrypting new data), NIST also distinguishes a separate, usually longer, recipient usage period (decrypting old data), which is exactly the "deprecate" stage above. Crypto period isn't a security theater number, it's a real cost benefit line:
Longer crypto period becomes more ciphertext accumulates under one key, which means (a) a bigger blast radius if that key is ever compromised, and (b) more cryptanalytic material an attacker could theoretically stockpile against a single key.
Shorter crypto period becomes more rotation events, and rotation is one of the more common self inflicted outage causes in production systems (bugs in key lookup code, missed re wrap jobs, cache invalidation gaps).

The reason a KEK (key encryption key) and a DEK (data encryption key) get different rotation cadences isn't arbitrary, it falls straight out of blast radius. A KEK in an envelope encryption scheme (see L04) might protect the wrapped copies of every tenant's DEK, so its crypto period is short and its rotation is tightly governed. A DEK protects one tenant's or one record's worth of data, so its blast radius is already small by design, rotating it on a fixed calendar buys little, and most mature setups only rotate a DEK reactively (suspected compromise, algorithm deprecation, tenant offboarding) rather than proactively.

There's a subtlety that trips people up in managed clouds: AWS KMS "automatic key rotation" on a symmetric customer managed key does not change the key's ARN and does not require you to re wrap anything. AWS internally versions the backing key material and transparently picks the right version to decrypt old ciphertext while encrypting new ciphertext with the newest version. From your application's point of view, nothing changed, this is managed rotation. Contrast this with rotating a DEK you own (a row in your own database) or a self managed KEK (Vault Transit, an on prem HSM), there, rotation mints a brand new key identifier, and you are responsible for tracking which ciphertext was wrapped under which key version and orchestrating the re wrap. This is identifier rotation, and it's where all the operational complexity in this lesson actually lives.

Crypto periods aren't one universal number, they track how exposed a key is and how expensive rotating it is:

The pattern: the more data or trust a single key concentrates, the shorter its calendar crypto period should be, except when the platform makes rotation free (managed KMS rotation), in which case a longer nominal period is fine because the real protection comes from destroying old versions on a schedule, not from the calendar number itself.

The workflow.

A generic rotation runbook, whether you're rotating a KEK or a DEK:
Classify the key. What's its blast radius, one record, one tenant, one service, or the whole fleet? This sets its governance tier and crypto period. A root KEK gets quarterly review and dual control destroy; a per tenant DEK gets none of that ceremony.
Pick the trigger. Calendar based (fixed interval) or event based (something happened that invalidates the current key's trust). Most mature programs run both: a calendar backstop plus event driven early rotation.
Mint the new key version and activate it for encryption only. The old version moves to deprecated, it can still decrypt, it just stops being handed out for new writes.
Choose the re encryption strategy, this is the actual engineering decision:
Track key version in the ciphertext's own metadata, not in a side table you might forget to update. Every stored ciphertext needs to self describe which key wrapped it, so multiple key generations can coexist safely during the transition. This is the mechanical core of crypto agility, without it, lazy rotation is impossible and you're stuck doing eager rotation, in a panic, every single time.
Monitor the tail. Alert on ciphertext still pointing at a deprecated key past its migration deadline; force touch the stragglers rather than letting the deprecated key live forever "just in case."
Archive the deprecated key once nothing live references it for decrypt, but retain it for whatever backup/DR/legal hold window your compliance posture requires (often 30, 90 days past last use, sometimes years for regulated data).
Destroy, only after the archive retention window expires and you've explicitly verified no backup, snapshot, replica, or cache still needs it. Treat destroy as data loss equivalent, require dual control (M of N approval) the same way you'd require it for in production.
Crypto shredding is the shortcut around all of that. Instead of waiting out the archive/destroy timers, you jump a DEK straight from active/deprecated to destroyed the moment its data subject needs to be forgotten. Destroying that one small key renders every byte it ever encrypted permanently unrecoverable ciphertext, without touching the underlying data at all. That's deletion by proxy, and it only works because envelope encryption made the DEK small, disposable, and independently destructible in the first place.

The special case: emergency rotation on suspected compromise. The routine workflow above assumes you have time. A compromise doesn't give you that luxury, and the sequence inverts:
Revoke access first, don't wait for a clean rotation window, pull the IAM policy, disable the KMS key, or kill the Vault token before you've minted a replacement.
Mint and activate a replacement key immediately, even if downstream re encryption will take days.
Force eager re encryption on anything you can afford to touch synchronously (small/critical datasets); accept a hybrid lazy with short deadline for anything too large to do all at once.
Treat the old key as compromised, not merely deprecated, it does not get a leisurely archive period. Once you're confident no live ciphertext still depends on it for decrypt, destroy it on an accelerated timeline, overriding the normal retention window if your provider allows it.
Assume any plaintext the old key ever protected may already be in the attacker's hands, rotation limits future exposure, it does not undo past exposure. That's an incident response and disclosure question, not a key management one.

Produce the artifact.

Below is a real key rotation runbook for one KMS key in a multi tenant SaaS: an AWS KMS customer managed key  that wraps one DEK per tenant, plus the crypto shredding procedure that piggybacks on the same key hierarchy.

Pitfalls.
Rotating the KEK but never re wrapping/tracking old DEK ciphertext's key version. If you eventually destroy the old KEK version outside of managed rotation (e.g., moving providers), any DEK still wrapped under it becomes permanently unreadable, an accidental, silent crypto shred of data you meant to keep.
Confusing "rotate" with "protect." Rotating a KEK on a calendar, by itself, buys you almost nothing if the old key version is still retained and still trusted for decrypt (which it normally is, during deprecate). Compliance checkboxes that just say "we rotate keys quarterly" without a real destroy the old version step are rotation theater.
Eager re encryption at scale without capacity planning. Fanning out millions of Decrypt/Encrypt calls against a KMS during an incident response will hit request rate quotas (AWS KMS has default per second limits) and can turn a key compromise response into a self inflicted outage.
No key version in the ciphertext metadata. Without it, lazy rotation is structurally impossible, you're forced into all or nothing eager rotation every time, or into keeping every historical key alive forever ("key sprawl"), which quietly grows your blast radius over the years.
Treating crypto shredding as a full "right to erasure" mechanism on its own. Destroying the DEK renders the primary ciphertext unrecoverable, but does nothing to plaintext copies already sitting in backups made before deletion, search/analytics mirrors, logs, or caches. Erasure workflows need an explicit fan out checklist, not just "delete the key."
Forgetting the KMS destroy waiting period. A managed CMK can't be hard deleted instantly, AWS KMS enforces a 7, 30 day ScheduleKeyDeletion window. If your compliance SLA needs faster erasure than that, the shreddable unit has to be a DEK you store and control yourself, not the KEK.
No dual control on destroy. A single compromised credential with delete permission on a KEK can permanently destroy access to every tenant's data behind it, this is an availability/integrity risk, not just a confidentiality one, and deserves the same M of N approval you'd put on in production.
Rotating without a rollback plan. If new key material turns out to be bad (bug in the wrap logic, wrong algorithm parameter) after you've already started deprecating the old key, you can end up unable to cleanly decrypt either generation. Always keep the old key fully live for decrypt until the new key has been verified against real traffic.
Shredding the wrong layer of the hierarchy. Destroying a KEK to "delete" one tenant's data is like burning down the whole apartment building to evict one tenant, it takes every other tenant's DEK (and therefore every other tenant's data) down with it. Crypto shredding only works cleanly when the unit you destroy has exactly the blast radius you intend to erase; that's why per tenant DEKs exist in the first place.
Skipping the "verify decrypt" step before deprecating. Activating a new key version and immediately deprecating the old one, without confirming the new key actually round trips correctly against real production data, turns any latent bug in the new key path into an outage that surfaces the moment the old key's grace window closes.

Terms used.
Crypto period, the authorized lifetime of a key for encrypting new data (originator usage); a separate, usually longer, period covers decrypting old data (recipient usage), which maps to the deprecate stage.
KEK / DEK, key encryption key and data encryption key, the two tiers of envelope encryption (see L04); rotation cadence differs because blast radius differs.
Managed rotation vs. identifier rotation, managed rotation (e.g. AWS KMS automatic CMK rotation) keeps the same key identifier and handles old version decrypt transparently; identifier rotation mints a new key ID and pushes re wrap responsibility onto the application.
Lazy re encryption, new key used only for new writes; old ciphertext migrates opportunistically or via a background sweep with a deadline.
Eager re encryption, all existing ciphertext is re encrypted under the new key immediately, in one coordinated pass.
Crypto shredding, destroying a key (typically a DEK) to render everything it encrypted permanently unrecoverable, used as a deletion mechanism instead of deleting the underlying data.
Crypto agility, a system's ability to run multiple key/algorithm generations concurrently (via versioned ciphertext metadata) and swap primitives without a rearchitect.
Archive vs. destroy, archive is offline/cold retention for compliance or recovery, still reversible; destroy is the irreversible final wipe of key material.
Dual control / M of N approval, requiring multiple independent approvers for irreversible key operations (destroy), analogous to production database safeguards.
NIST SP 800 57, the standard reference for key management lifecycle states and crypto period guidance used throughout this lesson.

Going deeper./L04 envelope encryption and kms.md, the KEK/DEK split this lesson's rotation strategy is built on; re read it if the "why does rotation cost decouple from data volume" point in this lesson didn't land, since that's purely a consequence of envelope encryption's structure./L06 secrets vs keys.md, why keys rotate and deprecate while secrets are simply revoked; this lesson is the "rotate" half of that distinction made concrete./L08 tokenization and minimization.md, the alternative strategy to everything in this lesson: instead of managing the lifecycle of a key that protects sensitive data in place, remove the sensitive data from the system entirely so there's no key lifecycle to manage for it./L09 encryption in use.md, what happens to key lifecycle when computation itself needs to touch protected data; confidential computing and enclaves introduce their own attestation bound key material with a lifecycle stricter than anything covered here./L10 org wide data protection program.md, this lesson covers one key's runbook; L10 covers running this discipline consistently across every team, service, and KMS in an organization, plus the incident response playbook for a real key compromise., the sibling discipline for credential rotation and revocation; useful for contrasting how differently that lifecycle is shaped compared to the one in this lesson., AWS KMS mechanics referenced here in depth (automatic rotation semantics, ScheduleKeyDeletion waiting periods, per second API request quotas that bite during eager re encryption)., the legal deadlines (GDPR Art. 17 right to erasure, contractual offboarding SLAs) that crypto shredding is most often built to satisfy, and where the line is between "erased" and "still technically recoverable" in a regulator's eyes., how transparent data encryption and storage engine level encryption interact with key rotation underneath a database, as opposed to the application layer envelope encryption this lesson focuses on.
Outside the corpus: NIST SP 800 57 Part 1 (key management recommendations, the source of the lifecycle model used here), the AWS KMS documentation on automatic key rotation for customer managed keys, and HashiCorp Vault's Transit secrets engine docs on rotate / rewrap as a self managed alternative to a cloud KMS.


Part 12. Tokenization And Minimization.

L08, Tokenization and Data Minimization.

Intuition.

Every lesson so far in this guide has been about protecting a copy of sensitive data wherever it happens to live, encrypt the disk, encrypt the wire, encrypt the field, rotate the key. Tokenization asks a different, more radical question: does this system need to hold a copy of the sensitive data at all?

Think about a coat check at a theater. You could hand your coat to the usher and trust them to guard it carefully, lock the coat room, install cameras, vet the staff (that's encryption: protect the valuable thing in place, and trust a control to keep it safe). Or you could hand your coat to the coat check, and instead get back a numbered claim ticket that means nothing to anyone else. If a pickpocket lifts the ticket out of your bag, they get a piece of paper with a number on it. They can't wear it, sell it, or use it to claim anyone's coat but yours, and only at that one counter. The coat itself never left the coat room, and the coat room is the only place in the whole building anyone needs to harden.

That claim ticket is a token. It has no mathematical relationship to the coat, you cannot derive "gray wool overcoat, size 42" from the number "4471" no matter how hard you study it. Compare that to encryption: ciphertext is a mathematical function of the plaintext and the key. If you have the key, the ciphertext gives up the plaintext deterministically, every time, by design, that's what makes it reversible. A token, done correctly, has no such derivation. Its meaning exists only as a row in a lookup table (or as output of a keyed transform) sitting in one deliberately narrow, hardened system. Steal the token from anywhere else in the world, and you have a claim ticket to a coat room you can't reach.

This is why tokenization is filed under "data minimization" rather than "stronger encryption." It doesn't make the copy of the sensitive data harder to break, it removes the copy from every system except the one that was designed from the ground up to hold it. Every other system in your architecture, the app database, the analytics warehouse, the logs, the backups, the BI dashboards, stops being a place where the sensitive value can leak, not because it's better defended, but because it was never there. And because it was never there, that system usually stops being a system an auditor needs to inspect. That compliance scope shrinkage isn't a side benefit bolted on afterward, it's the direct, mechanical consequence of minimization, and it's often the reason tokenization gets funded when "better encryption" doesn't.

It's worth being precise about why this is a genuinely different move from everything in L02, L07, not just a fancier version of it. Envelope encryption (L04) answers "how do I protect this copy of the data, in this system, well enough that a breach of the system doesn't mean a breach of the data." Tokenization answers a prior question: "does this system need a copy of the data at all, or does it just need something that behaves like one, something it can store, index, join on, and pass around, without that thing ever being useful outside the one place designed to reverse it?" Most systems, once you actually ask, only need the second thing. A customer support tool doesn't need the real SSN to pull up an account; it needs a stable value that reliably identifies "this SSN" without being "this SSN." An analytics warehouse computing churn by payment method doesn't need the real PAN; it needs to know two transactions used the same card. Once you notice how rarely the real value is actually required outside one or two systems, tokenization stops looking like an exotic PCI specific technique and starts looking like the default you should reach for before reaching for field level encryption at all.

What's actually happening.

Tokenization replaces a sensitive value with a surrogate, the token, that carries no exploitable mathematical relationship to the original value on its own. Reversing a token back to the real value (detokenization) requires access to a specific, separate system: either a lookup table (a token vault) or a keyed algorithm that only the token issuing system controls. The defining property is that possessing the token, by itself, tells an attacker nothing. Possessing ciphertext plus the key tells an attacker everything. That's the whole distinction in one sentence.

There are two structurally different ways to build this.

Vaulted tokenization. A dedicated service, the token vault, holds a mapping table, generated using a random or pseudorandom value with no derivable relationship to the input. Every other system stores only the token. To get the real value back, a system has to make an authenticated network call to the vault and ask it to detokenize a specific token; the vault enforces its own access control, logging, and rate limiting on that call. The real value never leaves the vault except across that one narrow, auditable interface. This is how most PCI tokenization products (Braintree, Stripe, TokenEx, a self hosted HSM backed vault) actually work.

Vaultless tokenization, most commonly implemented as format preserving encryption (FPE), NIST modes FF1 or FF3 1 built on AES, derives the token algorithmically from the real value and a secret key, with no lookup table anywhere. The output is deterministic (same input, same key becomes same token, every time) and preserves the format of the original (a 16 digit card number tokenizes to another 16 digit string that passes a Luhn check, an SSN to another 9 digit string), which is valuable when downstream systems have hard coded format validation you don't want to touch. Detokenization is just running the algorithm in reverse with the key, there's no vault to call, no network hop, no lookup latency, and it scales horizontally with zero shared state.

Here's the part worth being honest about: vaultless tokenization is, structurally, a form of deterministic encryption wearing a token shaped costume. The "no vault" property is real and genuinely useful for scale, but the security boundary hasn't disappeared, it's moved entirely onto the key. Whoever holds the FPE key can regenerate every original value from every token instantly, with no vault breach required, no audit trail beyond whatever you bolted onto key access, and no ability to selectively revoke one record's exposure without re keying the whole dataset. A vault breach requires exfiltrating a database and getting through the vault's access controls on the way. A key breach for vaultless tokenization requires exfiltrating one key. Treat the FPE key with exactly the paranoia you'd give a KEK in L07, because that's what it functionally is.

Both approaches share a property that's easy to miss: neither one, by itself, guarantees the token is useless to an attacker in every sense. A vaulted token that's issued sequentially or predictably (tok 000001, tok 000002) leaks metadata, enrollment order, approximate account age, relative volume, even though it can't be reversed to the PAN. A vaultless FPE token, being deterministic, leaks equality: two systems can tell that two transactions used the same card without either one knowing what the card number is, which is sometimes exactly what you want (fraud correlation) and sometimes a re identification risk you didn't sign up for (see Pitfalls). "Can't be reversed" and "leaks nothing at all" are not the same claim, and conflating them is a common source of false confidence in a tokenization design review.

Tokenization vs. encryption vs. masking vs. pseudonymization, four words people use interchangeably that mean structurally different things:
Encryption (L02, L07): reversible via a key, and the ciphertext is a direct mathematical function of the plaintext. A system storing ciphertext is still, in most compliance frameworks, considered to be storing the regulated data, PCI DSS in particular does not reduce audit scope just because the PAN column is encrypted; the system holding that column is still in scope because it holds a reversible copy.
Tokenization: reversible only through a deliberately separate system or a specific key never exposed to the token holder. This separation of "holds the surrogate" from "can reverse the surrogate" is exactly what lets a system fall out of regulatory scope for the underlying value, discussed below.
Masking: irreversibly (usually) obscuring part of a value for display, while the full value still exists, unmasked, somewhere in storage. Masking is a UI/display control, not a storage security control. "We mask card numbers on screen" says nothing about what's sitting in the database behind that screen.
Pseudonymization: GDPR's term (Art. 4(5)) for replacing identifying fields with a pseudonym that can only be re linked to the individual using additional information kept separately, which is, architecturally, the exact same pattern as tokenization. The GDPR specific wrinkle: pseudonymized data is still legally "personal data" under GDPR, because it remains re identifiable in principle, which distinguishes it sharply from anonymization (irreversible removal of identifying capability, no key, no vault, no way back, and once genuinely anonymized, GDPR no longer applies to it at all). Tokenization is a pseudonymization technique, not an anonymization technique, never describe a tokenized dataset as "anonymized" in a legal or compliance document.

A quick decision table for which of the four to reach for on a given field:

Compliance scope reduction is the mechanical payoff, and PCI DSS is the cleanest worked example of how it actually functions. Under the PCI Council's tokenization guidance, if a system stores, processes, or transmits only tokens, and cannot, on its own, reverse a token back to the PAN, that system can be removed from full PCI DSS scope (typically dropping from a full SAQ D assessment to a lighter SAQ A or SAQ A EP, depending on how card capture is architected). The token vault itself absorbs essentially all of the PCI DSS burden: quarterly ASV scans, strict network segmentation, background checked personnel, key management controls, annual on site assessment. Every other system that used to touch the PAN, the app database, its read replicas, the nightly backups, the log pipeline, the analytics warehouse, the customer support tool where an agent looks up an order, sheds that burden entirely, because none of them can produce a real card number even under full compromise. The same mechanism generalizes past PCI: tokenizing SSNs shrinks the set of systems in scope for state breach notification laws and internal access reviews; tokenizing health identifiers shrinks the set of systems that need HIPAA grade audit logging. Fewer systems holding the reversible value means fewer systems anyone has to defend, encrypt at rest audit, background check staff for, or notify regulators about when something goes wrong.

The workflow.
Map every system that currently touches the raw sensitive value. This is the same hop by hop exercise as L01, app DB, replicas, backups, logs, analytics warehouse, support tooling, CSV exports someone runs monthly. Assume the map is longer than anyone remembers.
Separate "needs the real value" from "needs a stable reference to it." Usually only one or two systems in the whole map actually need the raw value to function, the payment processor that must submit the real PAN to the card network, the underwriter that must run a real SSN through a credit bureau. Everyone else, billing history, customer support lookup, analytics cohorts, fraud scoring on transaction patterns, only ever needs something that reliably identifies this customer's card/SSN, not the value itself.
Choose vaulted or vaultless using the table above: reach for vaulted when you want a hard, auditable perimeter and the ability to destroy one record's recoverability outright; reach for vaultless/FPE when you need format compatibility with legacy validation, horizontal scale, and no added network hop, and you're prepared to treat the FPE key with KEK grade rigor.
Stand up the tokenization boundary as its own hardened system, scoped IAM narrowly to the handful of callers that legitimately need to tokenize or detokenize, with every detokenize call logged and rate limited.
Tokenize as close to the point of capture as possible. The earlier the raw value is converted to a token, the smaller the set of systems that ever touch it. The gold standard pattern for card data is tokenizing inside a hosted iframe/SDK supplied by the processor, so the raw PAN never even reaches your servers, your backend only ever sees the token.
Propagate tokens everywhere downstream, app DB columns, logs, search indexes, the data warehouse, so the surrogate, not the real value, is what gets replicated, backed up, and queried.
Re scope every system that now only holds tokens. For each one, formally move it out of the sensitive data inventory and out of whatever compliance framework's audit list it used to sit on, and write down why (it cannot reverse a token to the real value on its own).
Verify the boundary holds under compromise. Confirm no downstream system's credentials can call the vault/key at scale, rate limit and alert on bulk detokenization, because a token vault that will detokenize anything an authenticated caller asks for has just quietly reintroduced the same single point of failure a leaked encryption key would create.
Design deletion and erasure requests around the vault, not the downstream copies. A GDPR/CCPA right to erasure request for a tokenized field is answered by deleting the vault row (or, for FPE, is structurally impossible to answer per record, another reason vaulted often wins for personal data specifically). Downstream systems holding only the now orphaned token don't need to be touched at all, because the token was never personal data on its own once the vault entry is gone.
Watch for token sprawl across vendors. A payment processor token, a separate fraud vendor token, and an internal vault token for the same underlying card number are common in real systems that layer several third party services. Each one is a legitimate minimization boundary on its own, but track which token belongs to which vault, conflating them, or building logic that assumes "a token" is interchangeable across vendors, reintroduces exactly the confusion tokenization was supposed to eliminate.

Produce the artifact.

System: PulseBill, a subscription billing service. Today, billing.card number stores the customer's PAN as ciphertext, envelope encrypted per L04 (DEK per row, KEK in KMS) directly in the primary Postgres database, replicated to a read replica, backed up nightly to S3, and periodically pulled into the analytics warehouse for churn/LTV modeling.

Before, the real PAN exists, reversibly, in five places:

Every one of those five boxes is a full PCI DSS SAQ D system today: encrypted, yes (per L04), but still holding a reversible copy, still requiring quarterly ASV scans, network segmentation, and background checked access.

Redesign: switch the field from encrypted in place to vaulted tokenization.

Before:

After:

I'm choosing vaulted here over vaultless/FPE for one deliberate reason: PulseBill's downstream systems (support tooling, analytics warehouse, logs) have no legacy dependency on the card number's 16 digit format, nothing in the system ever validates or displays the token as if it were a real PAN, so FPE's main advantage (format compatibility) buys nothing, while its main cost (an AES key that can regenerate every customer's PAN if it leaks) is pure downside. A vaulted token also lets support permanently and individually revoke a single customer's stored card by deleting one vault row, with zero effect on anyone else's data or any need to re key the dataset, closer in spirit to the crypto shredding pattern from L07, but without even needing a key at all.

Compliance scope justification: Before this change, billing.subscriptions, and every replica, backup, and warehouse copy derived from it, stored a reversible copy of the PAN and sat fully in PCI DSS scope as SAQ D systems: quarterly ASV vulnerability scans, annual on site assessment, strict network segmentation, background checks on anyone with DB access, and breach notification exposure if any of those copies were ever compromised. After this change, none of those systems can produce a real card number under any level of compromise, a stolen backup, a leaked replica credential, or a full read of the analytics warehouse yields nothing but opaque tokens.

That drops four internal systems out of PCI DSS scope entirely and reduces PulseBill's own assessment from SAQ D to SAQ A EP. Support engineers, analysts, and on call SREs who used to require PCI relevant access reviews because their systems held reversible card data no longer need them, because the systems they touch structurally cannot produce a PAN, the audit conversation moves from "prove every one of these five systems is hardened" to "prove none of these five systems can reverse a token, and point to the processor's own PCI attestation for the one system that can."

That redesigned schema, the capture/charge flow, the data flow diagrams, and the scope table above, naming exactly which systems fall out of scope and why the token can't be reversed by anyone but the vault, is the artifact.

Pitfalls.

Calling vaultless FPE "not encryption" and assuming it's automatically out of compliance scope. Auditors look at whether the system in question can reverse the value, not at what the transform is called. If the FPE key is reachable from the same system that stores the tokens, that system can reconstruct every real value and stays fully in scope, you've relabeled ciphertext as a "token" without changing the actual risk boundary.

Turning the token vault into the new single point of failure without hardening it accordingly. A vault that will detokenize any token an authenticated caller presents, with no rate limit and no anomaly detection, has recreated the exact blast radius of a leaked master encryption key, just with a network hop in front of it. The vault deserves at least the scrutiny of a KMS root key.

Confusing masking with removing the data. "We only show the last four digits in the UI" says nothing about what's stored. A masked display sitting on top of a fully reversible stored value is not a minimization control at all, the real PAN is still one query away.

Believing tokenization eliminates all obligations. The point of initial capture, wherever the raw value first arrives before being tokenized, is still fully in scope for whatever regulation covers it. Build your own card entry form instead of using a processor hosted field, and your servers are back to SAQ D territory even if everything downstream only ever sees tokens.

Treating a token as a harmless, universal identifier. If the same customer's card always tokenizes to the same token everywhere it's used (common with vaulted systems for consistency), that token becomes a stable cross system correlation key, usable to link a customer's activity across contexts without ever exposing the PAN. This is the tokenization analogue of GDPR's re identification risk for pseudonymized data, and it needs its own access control thinking, not an assumption that "it's just a token, it's safe."

Format preserving tokens getting mistaken for real values by downstream validation. A token that passes a Luhn check and looks exactly like a card number can slip past logic that expects "this field is definitely a real PAN," occasionally causing a token to get sent somewhere, a legacy batch job, a partner API, that expected an actual card number and silently fails or, worse, silently succeeds against test infrastructure.

Skipping rate limits and audit logging on detokenization. Every detokenize call should be logged with caller identity and reason, and bulk detokenization should be an alertable event. Without this, a single compromised service credential with detokenize permission can walk the entire vault, and you've lost the entire point of the architecture.

Only ever thinking of tokenization as "a payments thing." The pattern, remove the raw identifier from every system that doesn't strictly need it, replace it with a surrogate reversible in exactly one hardened place, applies just as well to SSNs, health record identifiers, and any other regulated field, not just card numbers. Scoping this narrowly to PCI is a missed opportunity to shrink audit surface everywhere else classification (L10) flags a field as sensitive.

Leaving the raw value in logs, error reports, or stack traces despite tokenizing the database. Tokenizing the storage layer does nothing about a request logging middleware that captured the raw PAN on the way in, before tokenization happened, or an exception handler that dumps the full request payload to an error tracker on a validation failure. The tokenization boundary has to be drawn at the earliest point the raw value enters any process, not just at the database write.

Under provisioning entropy or uniqueness checks on token generation. A vault issuing tokens from too small a keyspace, or without a uniqueness constraint, risks collisions, two different real values mapped to (or capable of colliding with) the same token, which is a correctness bug that's also a security bug: it can let one customer's detokenize request return another customer's data.

Assuming the vault vendor's PCI attestation transfers automatically to you. Using a PCI Level 1 certified tokenization vendor reduces your own scope, but you still have to correctly implement the integration (hosted fields, not custom capture forms; no logging of the raw value in the brief window before it reaches the vendor) for that scope reduction to actually apply. A vendor's certification covers their systems, not your mistakes in front of them.

Terms used.
Tokenization, replacing a sensitive value with a surrogate that carries no exploitable relationship to the original outside a specific reversal system.
Token, the surrogate value itself; meaningless to any system except the one authorized to detokenize it.
Token vault, the dedicated, hardened service holding the mapping and enforcing access control on detokenization.
Vaultless tokenization / format preserving encryption (FPE), deriving a token algorithmically from the value plus a secret key (NIST FF1/FF3 1), preserving the original's format, with no lookup table required.
Detokenization, reversing a token back to its real value, via a vault call or a keyed decrypt.
Masking, irreversibly obscuring part of a value for display while the full value remains stored elsewhere; a UI control, not a storage security control.
Pseudonymization, GDPR's term for replacing identifiers with values re linkable only via separately held information; architecturally identical to tokenization, and still legally "personal data" under GDPR.
Anonymization, irreversible removal of identifying capability; unlike pseudonymization, data that's genuinely anonymized falls outside GDPR entirely.
PCI DSS scope / SAQ (Self Assessment Questionnaire), the set of systems subject to PCI DSS controls, and the tiered questionnaire (A, A EP, D, etc.) reflecting how much of the cardholder data environment a merchant actually touches.
Data minimization, the principle of not holding a copy of sensitive data at all in systems that don't strictly need it, rather than protecting every copy in place.
Blast radius, how much sensitive data a single compromised credential, host, or copy exposes; tokenization's core payoff is shrinking this to nearly zero for every system except the vault.
Luhn check, the checksum algorithm real card numbers satisfy; format preserving tokens are often built to satisfy it too, so downstream validation logic doesn't need to change.
Linkage / re identification attack, inferring a real identity or value by correlating a stable surrogate (a deterministic token or pseudonym) across multiple contexts, even without ever reversing it directly.
HSM (hardware security module), the tamper resistant hardware a token vault or FPE key manager typically relies on to generate and guard the key material that the entire vault's security ultimately reduces to.

Going deeper.

Next in this guide:
L07, Key Rotation and Lifecycle Management: crypto shredding by destroying a key is the encryption side analogue of deleting one vault row, compare the two deletion mechanisms directly.
L09, Encryption in Use and the Limits of the Model: tokenization narrows blast radius at rest and in transit, but the system that actually charges the card still has to hold the real PAN in memory for a moment, this lesson's honest limit.
L10, The Architect, An Org Wide Data Protection Program: data classification is what decides which fields get the tokenization treatment versus field level encryption versus no special handling at all.

Earlier in this guide:
L01, Where Data Actually Lives, Rest, Transit, and Use: "blast radius" and the multi copy problem this lesson's minimization approach directly attacks.
L04, Envelope Encryption and KMS for Application Data: the pattern tokenization is often compared against and sometimes layered with (a token vault's own storage is itself typically envelope encrypted).
L06, Secrets vs Keys, Two Objects, Two Lifecycles: the credentials a service uses to call the token vault are secrets in exactly the sense L06 defines, and need the same revocation discipline.

Existing corpus, PCI DSS tokenization guidance and GDPR's pseudonymization/anonymization distinction in full regulatory detail., protecting the token vault's own API credentials and the FPE key, which are exactly as sensitive as the data they guard., modeling the token vault itself as a high value target, including the bulk detokenization abuse case., how a token vault's storage layer is typically built (often HSM backed) to survive being the one remaining system in full compliance scope., managed tokenization and payment cryptography services as an alternative to self hosting a vault.


Part 13. Encryption In Use.

L09, Encryption in Use and the Limits of the Model.

Intuition.

Every rung before this one protected data while it was sitting still (at rest./L03 encryption at rest.md L03 ) or moving between two points (in transit./L02 tls in transit.md L02 ). Neither of those states describes the moment the data is actually useful. A record only earns its keep when some process reads it, joins it, scores it, or renders it on a screen, and that's the moment classical encryption has always had to step aside. You cannot run a SQL query, a fraud model, or a UI template against ciphertext with a normal CPU and a normal application. Somewhere, something has held the plaintext in RAM.

"Encryption in use" is the umbrella term for a set of techniques that try to shrink that exposed moment, instead of accepting it as a permanent hole in the model. Picture the three states as a document's life: at rest it's a locked filing cabinet, in transit it's inside an armored car, in use it's spread open on someone's desk. Nobody has ever built a lock for an open document being actively read, but two very different engineering bets try to get close: put the desk inside a vault only a verified, unmodified worker can enter (a trusted execution environment), or find a way to do the actual work through the envelope without opening it at all (homomorphic encryption).

Both are real technologies with real production deployments. Both are also two of the most over marketed terms in security right now. The staff level skill this lesson teaches isn't "know that TEEs and homomorphic encryption exist", it's being able to look at a vendor's "we can never see your data" pitch and say precisely which attacker that claim defeats, which attacker it doesn't, and whether the juice is worth the squeeze compared to a boring control you already have.

What's actually happening.

Confidential computing is the industry umbrella term (coined and pushed by the Confidential Computing Consortium, a Linux Foundation project backed by Intel, AMD, Microsoft, Google, and others) for hardware based techniques that keep data encrypted in memory while it is being computed on, and cryptographically prove to an outside verifier what code is running before any secret is handed to it.

Trusted execution environments (TEEs), also called enclaves, are the mechanism. A TEE is a hardware isolated region of a CPU where memory is encrypted with a key that never leaves the chip, and where even privileged software, the hypervisor, the host OS, a cloud provider's own admin tooling, cannot read or tamper with what's inside. Concrete implementations:
Intel SGX (Software Guard Extensions), application level enclaves, small trusted code base, historically the most attacked (see Pitfalls).
AMD SEV SNP and Intel TDX, whole VM confidential computing; the entire guest OS and app run encrypted, less code to port than SGX's "carve out just the sensitive part" model.
ARM TrustZone, split into a "secure world" and "normal world," common in mobile and IoT.
Cloud products built on these chips: AWS Nitro Enclaves, Azure confidential VMs, Google Confidential VMs/Confidential Space.

The mechanism that makes a TEE trustworthy to you, a party who doesn't control the machine, is remote attestation:
The enclave, at startup, produces a cryptographic measurement (a hash) of the exact code and configuration it loaded.
That measurement is signed by a key rooted in the chip vendor's hardware (Intel's or AMD's signing infrastructure) and sent to a verifier, you, or a policy service acting for you.
You compare the measurement against the value you expect for "the exact enclave image I audited and approved." If it matches, you release a decryption key to the enclave over a channel encrypted specifically to that enclave's attested identity.
Only then does the enclave decrypt data and compute.

What this genuinely defeats: a malicious or compromised cloud provider insider, a compromised hypervisor, a compromised host OS reading process memory off a shared VM, and a malicious co tenant on the same physical hardware. That is a real, meaningful attacker class, it is why banks running joint fraud signal "clean rooms," healthcare orgs doing multi institution model training, and cloud providers offering "we architecturally cannot see your workload" products all reach for this.

What it does not defeat:
Bugs in the code running inside the enclave. A TEE protects the boundary, not the code quality inside it. SQL injection, a logic bug that returns more data than intended, a memory safety bug, all still bugs, still exploitable, still leak plaintext, TEE or not.
Side channel attacks. SGX in particular has a rough public CVE history: Foreshadow/L1TF (2018) let attackers read enclave memory via a speculative execution flaw; Plundervolt (2019) used voltage manipulation to corrupt enclave computation; multiple cache timing and power analysis attacks have recovered keys from supposedly isolated enclaves. Hardware isolation is a probabilistic, continually patched guarantee, not an absolute one. (Intel has since pivoted much of its confidential computing push from SGX toward TDX for this and adoption reasons.)
The attestation root of trust itself. You are trusting the chip vendor's signing infrastructure, firmware update cadence, and disclosure practices. If the vendor's key or firmware is compromised, attestation can be forged.
Whatever happens after the enclave hands back a result. If the enclave computes a risk score and returns it to your normal application code, the data is plaintext the instant it crosses the boundary back out. The enclave protected one hop, not the whole pipeline.

Homomorphic encryption (HE) takes a different bet: instead of trusting hardware to fence off plaintext, use encryption schemes where certain math operations performed directly on ciphertext produce a result that, once decrypted, equals the result of doing that operation on the plaintext. Nobody, not the cloud, not the CPU, not an attacker with root, ever sees plaintext, because plaintext is never materialized during the computation at all.

There's a real spectrum, and conflating the three is the single most common error non cryptographers make:
Partially homomorphic encryption (PHE), supports exactly one operation, unlimited times. RSA is multiplicatively homomorphic; Paillier is additively homomorphic. Mature, fast, genuinely used in production (e.g., some private tallying and voting systems use Paillier).
Somewhat homomorphic encryption (SHE), supports a limited number of mixed operations before noise in the ciphertext makes decryption fail.
Fully homomorphic encryption (FHE), supports arbitrary computation (any circuit, unlimited depth), made theoretically possible by Craig Gentry's 2009 breakthrough (lattice based cryptography plus a technique called bootstrapping to refresh accumulated noise so computation can continue indefinitely).

FHE is the one that gets the breathless "compute on encrypted data, full stop" marketing, and it's also the one that is mostly impractical today, for concrete, quantifiable reasons:
Performance: FHE operations run 1,000x to 1,000,000x slower than the plaintext equivalent, depending on the operation and library. A model inference that takes 5ms in plaintext can take seconds to minutes under FHE.
Ciphertext expansion: encrypted values are dramatically larger than their plaintext counterparts, kilobytes to represent a single encrypted integer is normal.
Bootstrapping cost: the noise refresh operation needed for deep computation is itself extremely expensive and is the main bottleneck separating "somewhat" from "fully" homomorphic in practice.
Narrow operation fit: only workloads expressible as circuits of additions and multiplications over integers or approximated reals map cleanly. Comparisons, branching, string operations, and anything with data dependent control flow are awkward to impossible to express efficiently.

Where FHE shows up in real deployments today, it's narrow and specialized: private set intersection, some private genomic matching research pilots, and constrained ML inference where a model has been specifically re architected (often with polynomial approximations replacing non linear activations) to fit the operation set, using libraries like Microsoft SEAL, OpenFHE, or Zama's Concrete/concrete ml. Nobody runs a general purpose application, a web app, a normal database, under FHE. It is not a drop in replacement for "encrypt the column."

There's a third sibling worth knowing by name even though it's not this lesson's focus: secure multiparty computation (MPC), which splits a computation across multiple parties such that no single party ever sees another's input, using cryptographic protocols (secret sharing, garbled circuits) rather than hardware or homomorphism. Also slow, also narrow, but used in production for things like threshold key signing and some private auction/benchmarking systems.

The decrypt to use limit of the whole model. This is the point every lesson in this guide has been building toward, and it's worth stating plainly rather than letting it stay implicit: at every rung, rest (./L03 encryption at rest.md L03 ), transit (./L02 tls in transit.md L02 ), envelope encryption (./L04 envelope encryption and kms.md L04 ), field level encryption (./L05 field vs storage level.md L05 ), the underlying limit has been the same: an application that legitimately needs to do something with data must, at some point, hold usable plaintext (or, in the tokenization case from./L08 tokenization and minimization.md L08, a token that resolves to it on demand). Encryption in use does not repeal that limit. What it does is shrink the where and the who of that exposure:
Without confidential computing, plaintext exists across the entire trusted computing base (TCB): app server, OS, hypervisor, and every human with admin access to any of those.
With a TEE, plaintext exists only inside the attested enclave's memory, the TCB shrinks to "the chip vendor + the specific attested code," but it does not shrink to zero, and the moment a legitimate result leaves the enclave, plaintext exists in the ordinary world again.
With true FHE, plaintext genuinely never exists anywhere in the computing system, the TCB shrinks to "the math is correctly implemented and the key holder who eventually decrypts the final answer." This is the only approach that removes the decrypt to use requirement entirely, and it's precisely why it's so impractical: doing useful, general work without ever touching plaintext is fundamentally, mathematically expensive.

So the honest one sentence summary for a design review: confidential computing shrinks the trusted computing base, it does not eliminate it. Anyone pitching it as "zero trust, we literally cannot see your data" owes you a precise answer to "cannot see it under what attacker model, and what happens to the output the moment it leaves the enclave."

The workflow.

Use this sequence any time a proposal ("let's put this in an enclave," "let's homomorphically encrypt this field," "the vendor says their confidential computing offering means they can't see our data") lands on your desk.
Name the actual attacker. Not "attackers" in the abstract, a specific one: a malicious cloud provider insider? a compromised hypervisor? your own over privileged ops team? a subpoena compelling the provider to hand over data? a nation state level hardware attacker with physical chip access? a curious co tenant on shared infrastructure? If you can't write the attacker down in one sentence, you cannot evaluate whether the proposed control matches them.
Map the workload's real operations to what the tech can do. Does the workload need arbitrary application logic (comparisons, branches, joins, string handling)? That's TEE territory, not FHE. Does it need only additions/multiplications over a bounded numeric range with no hardware trust allowed at all (e.g., a regulator explicitly forbids trusting any single vendor's silicon)? That's the narrow band where HE might actually apply, and even then, budget for the performance cost being a hard blocker.
Identify the residual trust anchor. For a TEE: the chip vendor's attestation infrastructure, firmware patch cadence, and, critically, whoever wrote and audited the code running inside the enclave. For HE: the correctness of the scheme's implementation and the party who eventually holds the decryption key for the final answer. Neither one gets you to "trust nobody."
Price the complexity. Attestation infrastructure and policy (who verifies measurements, how measurement updates are rolled out without breaking key release), enclave compatible tooling and language restrictions (SGX in particular has historically required rewriting code against a constrained SDK), ciphertext size and latency budget for HE, ongoing patch/CVE monitoring for the specific hardware platform, and real vendor lock in.
Compare against the simpler control already available at a lower rung. Envelope encryption with narrow IAM scoping (./L04 envelope encryption and kms.md L04 ), field level encryption for the specific sensitive columns (./L05 field vs storage level.md L05 ), strict audit logging on every decrypt, and network segmentation often get you 90% of the practical risk reduction most orgs actually need, for a fraction of the engineering cost. Ask explicitly: does this workload's threat model require decrypt time protection, or does "fewer humans and services can ever reach plaintext, and every access is logged" already close the gap?
Decide, document, and set a revisit cadence. Write down which attacker the chosen control defeats and which it doesn't, that sentence is the artifact for this lesson. This is a genuinely fast moving space (SGX's CVE history alone means a decision made in 2022 deserves a fresh look in 2026), so put a revisit date on the calendar rather than treating the decision as permanent.

Produce the artifact.

The deliverable is a one page honest assessment of one proposed "encryption in use" solution for a real (or realistic) workload at your org, structured as: workload, proposed control, attacker defeated, attacker not defeated, complexity added, verdict. Below is a worked example in that exact shape, pattern match your own workload against it.

Workload: Third party GPU cloud runs inference for a patient chest X ray triage model. The GPU cloud is not a HIPAA business associate we fully trust with raw imagery; we want inference to happen without the GPU provider's staff or infrastructure ever holding decrypted patient images.

Proposed control: Run the inference workload inside AWS Nitro Enclaves (or an Azure confidential VM using SEV SNP), with the DEK for the image batch released only after remote attestation confirms the enclave is running our exact, signed inference container image.

Attacker defeated:
A malicious or compromised employee at the GPU cloud provider reading VM memory or disk.
A compromised hypervisor or host level malware on the shared infrastructure.
A co tenant on the same physical hardware attempting a cross VM memory read.

Attacker NOT defeated:
A bug in our own inference container (e.g., an overly permissive logging statement that writes raw pixel data to a log line), the enclave protects the boundary, not our code's mistakes inside it.
A CPU level side channel attack against the specific SEV SNP/Nitro hardware generation in use, our residual trust is AWS/AMD's firmware and disclosure practices, not "nobody."
Anything after the inference result (a risk score) leaves the enclave and is written to our normal application database, that's back to being a plain./L04 envelope encryption and kms.md L04 style envelope encryption problem, not an in use problem.
A subpoena served on us (not the GPU provider) compelling us to decrypt, attestation defeats an untrusted infrastructure operator, not a legally compelled data owner.

Complexity added: New attestation verification service to build and operate (who checks the measurement, how do we roll out a patched container image without a window where key release is either blocked or insecure); enclave compatible container tooling; ongoing monitoring of Nitro/SEV SNP CVE advisories; vendor lock in to whichever cloud's confidential computing product we pick.

Verdict: Justified. The specific attacker we're defending against, an infrastructure provider we don't fully trust, handling regulated patient imagery, is exactly the attacker TEEs are good at. A simpler control (just encrypting the images at rest and in transit, per./L02 tls in transit.md L02 and./L03 encryption at rest.md L03 ) does not address the "the GPU provider's own staff or hypervisor could read the image while inference is running" gap, because inference inherently requires decrypted pixels in GPU memory. This is the rare case where the added complexity buys a real, non redundant risk reduction. We are explicit internally, however, that this does not mean "the GPU provider can never see our data" in an unqualified sense, it means a specific, named attacker is defeated, and we log and revisit the attestation policy quarterly given SGX/SEV SNP's CVE history.

Write your own version of this five section block for your actual workload. If you can't fill in "Attacker NOT defeated" with something concrete, you don't understand the control well enough to approve it yet.

Pitfalls.
Attestation theater. Teams stand up an enclave, wire the application into it, and declare victory, but never actually enforce that key release is gated on a specific, audited measurement. If the policy is "release the key to any enclave with a valid vendor certificate" rather than "release the key only to this exact, hash pinned code," the whole "we don't trust the host operator" story collapses back to "we trust whatever code anyone with cloud console access chooses to run."
HE scope creep into silent plaintext fallback. A team builds an HE prototype that handles the additions cleanly, then hits an operation the scheme doesn't support (a comparison, a lookup) and quietly decrypts "just for that one step, temporarily." That temporary step is where the entire "never materializes plaintext" guarantee dies, and it tends to happen exactly at the part of the pipeline nobody scrutinizes because "the rest of it is homomorphic."
Treating enclave code as automatically secure. A TEE raises the wall around the room; it does not clean the room. SQL injection, path traversal, an overly chatty debug log, a dependency with a known CVE, all still live inside the enclave and still leak data, TEE or not. Code review and the rest of your security program don't get to relax because "it's in an enclave."
Ignoring the side channel track record. SGX specifically has a public history of Foreshadow/L1TF, Plundervolt, and multiple cache timing recoveries of enclave secrets. Treat "hardware isolated" as "hardware isolated as of the last patch, with a nonzero and historically nontrivial chance of a new class of attack." Budget for monitoring vendor security advisories on whichever chip generation you deploy on, and don't assume last year's threat model still holds.
Marketing capture, unqualified "zero trust" claims. Any vendor pitch that says "we architecturally cannot see your data" without naming the attacker model is worth pushing back on in the sales call. If the vendor can unilaterally update the enclave's code or attestation policy, or if key release doesn't require your organization's approval of the measurement, they retain more access than the pitch implies.
Sizing FHE for the wrong job. Trying to homomorphically encrypt a workload with branching logic, string matching, or a deep, non polynomial computation graph is a common way to burn a quarter discovering that the performance and expressiveness ceiling makes the whole approach a non starter. Do the "map operations to what the scheme supports" step (workflow step 2) before any prototyping.
Skipping the boring alternative. The most expensive version of this pitfall is spending months building a confidential computing pipeline for a threat that a much cheaper control already solves, e.g., the real risk was an internal analyst with over broad database access, and field level encryption plus least privilege IAM plus audit logging (./L04 envelope encryption and kms.md L04./L05 field vs storage level.md L05./L06 secrets vs keys.md L06 ) would have closed that gap for a fraction of the engineering cost.
Forgetting the key release policy is itself the trust boundary. Even inside a well built enclave model, some system has to decide when to hand the DEK over. A sloppy policy, trusting any enclave with a valid vendor certificate rather than a specific, pinned application measurement, silently reintroduces the exact trust you set out to remove.

Terms used.
Encryption in use, protecting data while it is actively being computed on, as distinct from at rest or in transit.
Confidential computing, the industry umbrella term for hardware based encryption in use techniques and the ecosystem (Confidential Computing Consortium) built around them.
Trusted execution environment (TEE) / enclave, a hardware isolated region of a CPU where memory is encrypted and inaccessible even to privileged host software.
Remote attestation, the process of a TEE proving, via a vendor signed measurement, exactly what code it is running, before a verifier releases secrets to it.
Trusted computing base (TCB), the full set of hardware, software, and people that must be trusted for a security guarantee to hold; confidential computing shrinks it but does not zero it out.
SGX / SEV SNP / TrustZone / TDX, specific hardware TEE implementations from Intel, AMD, and ARM, each with different isolation granularity (application level enclave vs. whole VM) and different CVE histories.
Confidential VM, a cloud VM product (Azure, GCP, AWS) built on a whole VM TEE (SEV SNP or TDX) so an entire guest OS runs memory encrypted without app rewrites.
Homomorphic encryption (HE), encryption schemes allowing computation directly on ciphertext, producing a result that decrypts to the same answer as computing on plaintext.
Partially homomorphic (PHE), supports one operation type unlimited times (e.g., Paillier for addition).
Somewhat homomorphic (SHE), supports a limited number of mixed operations before noise breaks decryption.
Fully homomorphic (FHE), supports arbitrary computation via bootstrapping; theoretically unlimited, practically constrained by performance.
Bootstrapping, the expensive HE operation that refreshes accumulated ciphertext noise so computation can continue past its natural depth limit.
Ciphertext expansion, the (often large) increase in data size when plaintext is homomorphically encrypted.
Secure multiparty computation (MPC), cryptographic protocols letting multiple parties jointly compute a function without any party seeing another's input; a sibling to TEEs and HE, not covered in depth here.
Side channel attack, an attack that extracts secrets from indirect physical signals (cache timing, power draw, speculative execution) rather than breaking the cryptography or logic directly.
Clean room, a shared computing environment (often TEE based) where multiple parties contribute data for joint analysis without any party seeing another's raw inputs.

Going deeper./L01 rest transit and use.md L01, Where Data Actually Lives for the three states frame this lesson completes./L04 envelope encryption and kms.md L04, Envelope Encryption and KMS for the key release mechanics that attestation gated key release builds on./L06 secrets vs keys.md L06, Secrets vs Keys for why a key release policy is a lifecycle decision, not a one time setup./L10 org wide data protection program.md L10, The Architect for where encryption in use fits (or more often, doesn't yet fit) into an org wide control roadmap.
for rigor on step 1 of the workflow, naming an attacker precisely instead of gesturing at "attackers."
for AWS Nitro Enclaves specifics if your workload runs there.
for the regulatory angle on multi party clean rooms and cross border data sharing use cases that motivate a lot of real confidential computing adoption.
Outside the corpus: the Confidential Computing Consortium's public whitepapers, Microsoft SEAL and Zama's Concrete/concrete ml for hands on FHE experimentation, and Intel's and AMD's public security advisories for the ongoing SGX/SEV SNP CVE track record, worth checking on your revisit cadence, not just once at adoption time.


Part 14. Org Wide Data Protection Program.

L10, The Architect, An Org Wide Data Protection Program.

Intuition.

Every lesson before this one answers a version of the same question for one layer: "how do I protect this specific thing, at this specific hop?" TLS for the wire (L02), TDE for the disk (L03), envelope encryption for application data (L04), tokenization for the highest risk fields (L08). Any senior engineer can answer that question well for their own service.

The architect's job is different, and it's not "know more crypto." It's: with forty teams, each making that same good local decision independently, does the company as a whole actually know what data it has, what protects each kind, who can turn a key, and what happens in the first hour after a key leaks? Almost always the honest answer is no, not because any single decision was wrong, but because nobody owns the shape of all the decisions together. One team encrypts SSNs at the field level. Another team, storing the exact same SSN in a support ticket system, doesn't, because nobody told them SSN was a regulated field or gave them a KEK to use. A third team generates its own AES key in application code and commits it to a file because provisioning access to the real KMS took two sprints of ticket routing. Every individual decision can be locally defensible and the aggregate can still be indefensible.

Think of it like city building codes versus a single architect's blueprint. A blueprint says "this room gets a fire rated door." Building code says "every room of this occupancy class, in every building in this city, gets a fire rated door of this rating, inspected on this schedule, with this response plan if one fails." L01 through L09 are blueprints, good, correct answers to a local design problem. This lesson is the code: a classification scheme that says which rooms need which door, a permitting system (key governance) that makes sure doors are actually installed correctly and consistently across every building, a mapping to the actual legal codes (PCI/HIPAA/GDPR) the city enforces, a plan for updating the code as materials improve (crypto agility), and a fire drill (incident response) rehearsed before the real fire.

Nothing in this lesson is a new cryptographic primitive. It's the missing management layer that turns nine correct point solutions into one coherent, auditable program, the thing a staff or principal engineer is actually accountable for that an IC on a single team isn't.

What's actually happening.

An org wide data protection program has five moving parts, and they compose in order, each one is close to meaningless without the one before it.

1. Data classification is a small, finite set of tiers, defined by objective, checkable criteria, not by vibes ("this feels sensitive"). A workable scheme has 3 4 tiers, no more; more than that and nobody applies it consistently. A typical scheme:

The classification has to attach to data, not to systems, the same database can hold Internal rows and Restricted rows in different columns, and treating the whole system as one tier is how you end up either over controlling everything (friction, "classification fatigue," teams working around the process) or under controlling the one column that actually mattered.

2. Classification to control mapping is the table that turns a tier into a concrete, buildable requirement, the direct payoff of L02 through L09. Without this table, classification is a label with no teeth: a field gets tagged "Restricted" in a spreadsheet and nothing about how it's stored changes.

3. Centralized key governance is what makes the control mapping actually true in production instead of true in forty independent, inconsistent implementations. This is the part most orgs skip, and it's the part a staff engineer is specifically on the hook for: one KMS/HSM root of trust, a defined key hierarchy that domain teams plug into instead of rolling their own, consistent access control (IAM roles, not shared secrets, see L06), and centralized audit logging of every key operation.

4. Compliance mapping takes the classification and control system you already built for security reasons and shows, line by line, which regulatory requirement (PCI DSS, HIPAA, GDPR, and whatever else applies, SOC 2, state privacy laws) each control satisfies. Done in this order, compliance is a report generated from a real system. Done backwards, starting from a compliance questionnaire and building controls to answer specific audit questions, you get security theater: controls that satisfy the letter of a question without closing the actual risk (see the false safe harbor pitfall below).

5. Crypto agility and incident response are the two things that make the program durable instead of a one time project. Crypto agility is the ability to change an algorithm, key size, or key without a company wide code migration, because every cryptographic scheme in use today has a shelf life, and "our JWT library still hardcodes HS256 from 2019" is a normal, common finding at a five year old company. Incident response is the rehearsed plan for the day a key is compromised, which, unlike "if," is a when at sufficient scale, and the difference between an hour long contained incident and a six month breach investigation is almost entirely about whether the runbook existed and was rehearsed before it was needed.

The workflow.
Inventory the data. Not from a wiki page, from the actual systems: database schema dumps, S3 bucket contents, data flow diagrams built the way L01's workflow builds them, third party subprocessor lists. You cannot classify data you don't know exists; "shadow" data stores (a team's own DynamoDB table nobody told security about) are where the worst gaps live.
Define the classification tiers with objective criteria, not per team judgment calls. "Would a person be harmed if this specific field leaked, and does a named regulation cover it?" is a criterion. "Feels important" is not. Publish the scheme with explicit examples for each tier so a new engineer can self classify a new field correctly without asking security every time.
Classify every dataset against the scheme, with the business/data owner, not just engineering. The data owner (the team or role accountable for a dataset's purpose) makes the classification call; security reviews it. This step is where most programs stall, it's unglamorous, cross team, and easy to defer. Make it a required step in the "new data store" checklist (step 9) so it can't be skipped after launch.
Build the tier to control mapping (transit, at rest, field level, tokenization, logging, retention, see the artifact below) as a single company wide table. One table, one owner, versioned like code.
Design the centralized key hierarchy and governance model: one root of trust, domain scoped keys provisioned through a standard process (ideally self service via a Terraform module or internal platform tool, not a ticket queue), IAM scoped access per service, and audit logging shipped to a place security actually watches.
Map the classification and control system to each applicable regulation, requirement by requirement, and mark every gap explicitly, "satisfied," "partially satisfied, see remediation ticket," or "not yet addressed." A compliance mapping with no gaps listed either means the review wasn't thorough or the org is smaller than it looks.
Build the crypto agility roadmap: inventory every algorithm, key size, and hashing scheme actually in use (not what the docs claim, grep the code), flag anything deprecated or weak, and put dates on migrations. Store algorithm/key version metadata alongside ciphertext (per L07) so future migrations don't require touching every consumer at once.
Write the key compromise incident response runbook and rehearse it. A runbook nobody has run through a tabletop exercise is a document, not a capability, the first real incident is the worst possible time to discover the runbook assumes an IAM permission nobody actually has.
Make classification and key provisioning gates in the new service lifecycle, not one time retrofits. A "new data store" or "new service" checklist item, "what classification tier does this data get, and which KEK does it use?", is the only way the program survives org growth instead of decaying back into forty independent decisions within a year.

Produce the artifact.

System, continuing from L01's Northwind Clinic: what started as a simple telehealth intake app has grown. Northwind now (a) stores PHI, SSNs, diagnoses, visit notes, for US patients, (b) takes credit card payments directly for patients without insurance, and (c) has opened teleconsults to EU patients. That's HIPAA, PCI DSS, and GDPR simultaneously, a realistic staff level scope, not a toy example.

A. Classification scheme (the tiers table above, applied):

B. Classification to control mapping:

The PAN row is the load bearing decision in this table: rather than encrypting card numbers in place, Northwind tokenizes at intake through its payment processor's vault, so the real PAN never lands in Northwind's database at all. That single design choice, data minimization over encryption, per L08, removes Northwind's own systems from PCI DSS's cardholder data environment (CDE) scope almost entirely, which is a bigger compliance and risk win than any encryption scheme could deliver on its own.

C. Cross team key governance model:
Root of trust: one KMS account owned by the central Security/Platform team. No product team has console access to it.
Domain KEKs: each functional domain gets its own KEK, provisioned by a self service Terraform module against the central KMS, scoped by IAM policy to that domain's services only, (PHI), (auth/credentials), (non PAN billing metadata; the PAN itself is out of scope per the tokenization decision above). No team shares a KEK with another team, and no team hand rolls its own encryption library (this is precisely the anti pattern L06 warns about, a "key" that's really just a secret nobody governs).
DEKs: generated per patient record (clinical), per tenant (billing), wrapped by the owning domain's KEK, never persisted unwrapped, standard envelope encryption per L04.
Access: IAM roles scoped per service, not per person, with encryption context binding so a decrypt call for one tenant's DEK can't be replayed against another's:
Ownership (RACI): Central Security is Responsible for KMS infrastructure, key policy templates, and rotation cadence enforcement. Each domain team is Accountable for what gets encrypted under its KEK and for correct classification of its own data. The business data owner is Accountable for the initial classification call. Central Security is Consulted on every new KEK provisioning request. Every team is Informed via a company wide key inventory dashboard (which KEKs exist, who owns them, last rotation date, active DEK count) that anyone can query but only Security can modify.

D. Compliance mapping:

The HIPAA gap is deliberately left in this table rather than hidden: a compliance mapping that shows zero gaps on a live system almost never survived contact with an actual audit. Naming the gap, with an owner and a ticket, is the artifact doing its job.

E. Crypto agility roadmap:

F. Key compromise incident response runbook (rehearsed quarterly as a tabletop exercise, rotating which KEK is assumed compromised):
Detect (0 15 min), SIEM alert fires on anomalous KMS Decrypt volume, an unfamiliar principal using a domain KEK, or a credential leak scanner hit (e.g., a KMS adjacent IAM key found in a public repo). On call security engineer is paged.
Contain (15 60 min), Immediately deny further Decrypt/GenerateDataKey calls on the affected KEK via key policy, revoke the compromised IAM credential, and snapshot the relevant CloudTrail/KMS usage logs before they age out, for forensics.
Assess blast radius (1 4 hrs), Query KMS usage logs by encryption context to enumerate every DEK the compromised KEK ever wrapped, cross reference against the classification and tenant/patient mapping, and determine the actual exposure window (first anomalous use to containment), this is only fast if the per tenant DEK boundary from section C exists; without it, "blast radius" is "the entire domain," which is the whole argument for domain scoped KEKs over one company wide KEK.
Remediate (4 24 hrs), Provision a new KEK, re encrypt affected DEKs under it (lazy re encryption on next read is acceptable for Confidential tier data; eager re encryption is mandatory for Restricted tier, per L07's rotation strategies), and force re authentication for every service account that touched the compromised key.
Notify (parallel with remediation, the regulatory clock starts at detection, not containment), Legal/compliance determines whether GDPR's 72 hour, HIPAA's 60 day, or applicable state law breach notification thresholds are triggered, based on the exposure assessment from step 3, and drafts the required notifications.
Post mortem (within 1 week), Blameless review; check whether a tighter crypto period (L07) or stricter encryption context binding would have shrunk the blast radius; update the runbook; schedule the next rehearsal.

The six numbered sections above (A F), scheme, mapping, key governance model with a real access policy, compliance table with gaps named, agility roadmap with dates, and a phased incident runbook, are the artifact: the org level one pager a staff engineer would actually hand to a new team lead, an auditor, or a VP asking "are we protecting customer data?"

Pitfalls.

Classification with no enforcement teeth. A spreadsheet that says "SSN = Restricted" changes nothing if nothing checks that a new microservice storing SSNs actually used the Restricted tier controls before shipping. Classification only matters wired into the new service checklist (workflow step 9) and, ideally, into automated scanning (e.g., a CI check or a data discovery tool flagging PII shaped columns without the expected KEK).

Decentralized, ad hoc key management. Every team standing up its own KMS key, or worse, its own hand rolled encryption with a key in an environment variable, is the single most common reason an org wide program fails to actually be org wide. It's also usually not malicious, it's what happens when the central path (this lesson's section C) doesn't exist yet or takes six sprint weeks to provision, so teams route around it.

Treating the compliance mapping as the source of truth instead of a report generated from it. Building controls backwards from a specific audit question ("does encryption at rest satisfy this checkbox?") produces exactly the false safe harbor gap in the HIPAA row above: technically true answers that don't close the actual risk. Compliance should read off the classification and control system, never drive its design.

No crypto agility, discovered only when a migration is forced. A ciphertext format with no version tag, or a JWT library with the algorithm hardcoded, turns "we should move off this weak scheme" into a company wide synchronized cutover under time pressure, usually after a CVE or an auditor finding, not before.

A key compromise runbook that's never been rehearsed. The gap between "we have a document" and "we have a capability" only shows up during a tabletop exercise, missing IAM permissions, an on call rotation that doesn't actually include anyone who can approve a KEK rotation, a legal team that's never seen the notification thresholds before. Find these in a drill, not during a real incident.

Overclassifying everything as Restricted. Feels safer, isn't. It produces classification fatigue (engineers stop trusting or applying the labels), overloads the Restricted tier controls with data that didn't need them, and makes the KEKs that actually matter harder to monitor because they're drowning in low value traffic.

One company wide KEK "for simplicity." A single root key wrapping every DEK in the company means every compromise assessment (runbook step 3) has a blast radius of "everything," and every team's access requirements get OR'd together onto one key policy. Domain scoped KEKs cost more setup and are worth it specifically because they bound the blast radius and let per domain access control actually mean something.

Confusing "compliant" with "secure." PCI DSS, HIPAA, and GDPR are floors, negotiated by committees years ago, not ceilings. A program built to exactly satisfy the compliance mapping and nothing more will pass an audit and still miss the log pipeline style gaps that L01 through L09 spend their entire depth on. The compliance mapping is the last section of this artifact for a reason, it's a report on a program, not the program's design goal.

Terms used.
Data classification tier, a small, finite category (e.g., Public/Internal/Confidential/Restricted) assigned to a dataset based on objective harm/regulatory criteria, driving which controls apply.
Data owner / data steward, the accountable role (usually the owning product/business team, not engineering alone) who makes the classification call for a dataset.
Key hierarchy, the layered structure of a root of trust, domain/service scoped KEKs beneath it, and per record/per tenant DEKs beneath those (generalizing L04's envelope encryption to an org wide model).
Domain scoped key, a KEK whose access is limited by IAM policy to one functional area's services, bounding the blast radius of any single credential compromise.
Encryption context, key value metadata (e.g., tenant id) bound to a KMS encrypt/decrypt call so a captured ciphertext or credential can't be replayed against a different tenant's data.
Crypto agility, the ability to change an algorithm, key size, or key without a synchronized, all at once migration across every consumer, usually achieved by versioning ciphertext metadata (L07).
CDE (cardholder data environment), the PCI DSS defined scope of systems that store, process, or transmit cardholder data; minimizing this scope (via tokenization, L08) is usually cheaper than securing it.
Safe harbor (HIPAA), the provision exempting a breach from mandatory notification if the exposed PHI was encrypted with a NIST approved algorithm and the keys were not also compromised.
Article 32 / Article 17 (GDPR), the requirements for "appropriate technical measures" (encryption/pseudonymization) and the right to erasure, respectively; crypto shredding (L07) is a recognized way to satisfy Article 17 without physically locating every copy.
RACI, Responsible/Accountable/Consulted/Informed, a lightweight model for assigning cross team ownership of the key governance program itself.
Tabletop exercise, a rehearsed, simulated walkthrough of an incident runbook without a real incident, used to find gaps in the plan before they're found by an actual breach.
Blast radius, how much data a single compromised key, credential, or copy exposes; the primary variable a key hierarchy and classification scheme are designed to minimize.

Going deeper.

This lesson closes the loop on the whole guide, it's the system view that L01 through L09 build toward:
L01, Where Data Actually Lives, Rest, Transit, and Use: the per field threat model this lesson generalizes into a company wide classification scheme.
L02, TLS and Encryption in Transit and L03, Encryption at Rest: the concrete controls behind the "Transit" and "At rest" columns of the control mapping table.
L04, Envelope Encryption and KMS for Application Data: the KEK/DEK pattern this lesson scales from one application to a cross team key hierarchy.
L05, Field Level vs Storage Level Encryption: what backs the "Field level" column for Restricted tier data.
L06, Secrets vs Keys, Two Objects, Two Lifecycles: why IAM role scoped key access, not shared secrets, is non negotiable in the governance model.
L07, Key Rotation and Lifecycle Management: the rotation strategy and crypto shredding mechanism behind both the crypto agility roadmap and the GDPR erasure row.
L08, Tokenization and Data Minimization: the reasoning behind removing PAN from scope entirely rather than encrypting it in place.
L09, Encryption in Use and the Limits of the Model: the honest caveat that even a well governed program still decrypts data into memory to use it, this lesson governs keys and classification, it doesn't close that gap.

Existing corpus, the deeper legal detail behind the PCI DSS/HIPAA/GDPR mapping in this lesson's artifact; this lesson maps controls to regulation, that guide covers the regulation itself., for the credential/access control half of the key governance model (how services authenticate to reach the KMS in the first place)., the general method behind naming attackers and blast radius, applied here at the org level instead of the single field level from L01., for KMS specific mechanics (key policies, grants, encryption context) referenced in the key governance section., cryptographic failures and broken access control as the vulnerability classes this entire program exists to prevent at scale.
and, where classification tiers actually attach to schema (column level for Postgres, field level for MongoDB documents).
and, the transit layer enforcement mechanics behind the "Transit" column holding true across every service, not just the public edge.


Part 15. Debug.

Data Protection: Debugging at Staff Level.
When encryption breaks it rarely says "encryption broke", it says "500," "access denied," or worse, nothing at all while quietly serving plaintext. This is the playbook for the first fifteen minutes, the bisection tricks, the nightmare bugs, and the moment you stop root causing and stabilize.

Data protection bugs are uniquely nasty for two reasons. First, the failure and the cause are usually far apart, a key destroyed months ago surfaces as a restore failure today. Second, the worst failures are silent: a system that has stopped protecting data looks exactly like a system that is protecting data, right up until someone reads the plaintext. So debugging here is less about stack traces and more about disciplined reasoning across the three states of data (L01) and the key hierarchy underneath them (L04). Read this with tools.md open, the instruments there are what you'll actually reach for.

How this layer fails.

The characteristic failure modes of this domain, not generic outages:
Silent plaintext. The system keeps working while no longer protecting anything. TLS terminated a hop earlier than you thought and the internal leg runs in the clear (L02); a "field encrypted" column was actually written before the encryption wrapper was wired up; a debug log captures decrypted values at ingestion. Nothing errors. This is the most dangerous class precisely because there's no signal.
Unrecoverable ciphertext. A key was destroyed, a KEK version was dropped in a provider migration, or DEK metadata was lost, and now perfectly good ciphertext is permanent noise. This is an accidental crypto shred (L07): data you meant to keep is now indistinguishable from data you deliberately erased.
Decrypt denied cascades. A key policy change, an expired credential, a rotated KEK the app didn't pick up, or a KMS request rate quota hit during a re encryption sweep, and suddenly the app can't unwrap DEKs. Reads fail across the board because a single upstream key operation is refused.
Rotation half states. A rotation started and stalled: some ciphertext is under the new key, some under the old, and the migration tail never completed. The system limps along until the old key is destroyed on schedule and the stragglers become unreadable.
Cert and clock failures in transit. Expired leaf certs, a broken chain of trust after an intermediate rolled, mTLS rejecting a client whose cert expired, or validation failing because two hosts disagree about what time it is. These present as connection refusals, not "encryption" errors.
Secret vs key confusion made real. Someone "rotated" a key when they should have "revoked" a secret (or vice versa), and the object's lifecycle is now wrong for what it protects (L06), a leaked credential that got a leisurely deprecation instead of an instant kill, or a data key that got revoked out from under live ciphertext.

The triage sequence.

The first fifteen minutes have an order, and the order is not arbitrary, it walks down the dependency chain from symptom toward root, cheapest and most reversible checks first.

First: name the state and the direction. Is this a confidentiality failure (plaintext exposed) or an availability failure (can't decrypt / can't connect)? They pull in opposite directions. Availability failures you can often mitigate by making the old key live again; confidentiality failures you make worse by rushing, and the plaintext is already out. You must know which room you're in before you touch anything, because the reflexes are opposite.

Second: check the key's lifecycle state, not the app. Before you read a single line of application code, look at the KMS: is the key enabled, deprecated, scheduled for deletion, or destroyed? Is its policy intact? A huge fraction of "the app can't decrypt" incidents are a key that changed state, rotation, a policy edit, a scheduled deletion that fired, and that's a thirty second check that eliminates the entire application layer search space if it comes back clean. Look here first because it's the cheapest high value cut.

Third: read the KMS audit log for the decrypt timeline. Whatever the symptom, the decrypt ledger (tools.md) tells you what actually happened at the key: a flood of decrypts (possible exfiltration), a wall of AccessDenied (policy or credential problem), or an eerie silence (nothing's even reaching the KMS, the problem is upstream, in the network or the credential). The shape of the log points you at the layer to investigate next, which is why it comes before you go spelunking in any one service.

The logic of the order: you move from "which failure am I in" (frames everything) becomes "did the key change" (cheapest structural cause) becomes "what does the ledger show" (points at the right next layer). Only after those three do you descend into a specific service's code, because now you know which service and why.

Localizing the fault.

The domain specific bisection question is always the same shape: cut the search space along the axis the bug actually lives on. Pick the axis first.
Bisect by state. Reproduce the read path and ask where plaintext first appears or last disappears. Is the data wrong at rest (ciphertext corrupt / wrong key), in transit (TLS/mTLS leg failing), or in use (app decrypts fine but mangles it after)? Testing one hop of the path, against exactly one endpoint, isolates a transit fault to a single leg instead of "somewhere in the network."
Bisect by key generation. In a rotation half state, split the data by key version. Does everything under the new key fail while old key data reads fine (bug in the new key path), or the reverse (old key already gone)? Your ciphertext/key version inventory (L07) is the scalpel, without key version in the ciphertext metadata you can't even make this cut, which is why that metadata is non negotiable.
Bisect by principal. For decrypt denied, does it fail for every caller or one role? All callers becomes the key itself (disabled, deleted, policy revoked). One role becomes an IAM/credential problem scoped to that principal, not the key. This single question separates "the key is gone" from "this one service lost its access."
Bisect by hop for transit. Walk client becomes LB becomes service becomes DB and test each leg independently. The failure is almost never "the network"; it's one specific leg where TLS terminated, a cert expired, or mTLS is misconfigured. Halving the path each time finds it fast.
Bisect by time against the change log. Encryption incidents correlate hard with a change, a rotation, a policy edit, a cert renewal, a deploy that moved the encryption wrapper. Bisecting "when did it start" against "what changed then" usually lands the root cause faster than reading any code.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each.

The delayed crypto shred (the ghost from months ago). A key was destroyed or a KEK version dropped, and everything was fine, because nothing read that data for months. Then a restore, an audit export, or a cold tenant login hits ciphertext whose key no longer exists, and it's permanently gone. You corner it by never trusting "nothing uses this key anymore" as a reason to destroy, you prove it from the audit log and the ciphertext inventory across every store including backups, and you enforce an archive window long enough to outlast your longest backup retention (L07). Prevention is the only real cure; once the key's gone the data's gone.

The heisenbug of the migration tail. During lazy rotation, a small fraction of records never got re encrypted, and they only fail when someone finally reads that specific old record, so it reproduces for one user, one tenant, one report, and nowhere else. It vanishes when you look at aggregate metrics because it's a rounding error by volume. You corner it by querying the inventory for any ciphertext still pointing at the deprecated key past its deadline, rather than waiting for reports, you go find the stragglers instead of letting them find you.

The clock skew cert failure (prod only, intermittent). mTLS or cert validation fails on some hosts and not others, intermittently, because their clocks disagree and a cert is "not yet valid" or "expired" from one host's point of view. It's maddening because the cert is objectively fine and re running the request on a different host succeeds. You corner it by checking time sync across the fleet early, it's cheap, and by treating "works on retry, different host" as a near signature of a clock or a per host cert problem, not a flaky network.

The rate limit self outage during incident response. You're responding to a suspected compromise by eagerly re encrypting everything, you fan out millions of Decrypt/GenerateDataKey calls, and you hit the KMS's per second quota, turning your incident response into a second, self inflicted outage that looks like the attack escalating. You corner it by knowing the quota exists before the incident and choosing hybrid lazy with deadline over brute eager for large datasets, so your response doesn't DDoS your own key service (L07).

The deterministic encryption leak that isn't a bug. Someone reports that "encrypted" columns are leaking patterns, the same value produces the same ciphertext, so an attacker can see which rows share a value even without decrypting. This isn't a defect; it's the deliberate deterministic vs randomized tradeoff (L05) that bought you equality search. You corner it by recognizing it's a design question surfacing as a "bug" report, and deciding whether the queryability was worth the pattern leak for this data class, not by "fixing" the encryption.

False trails.

Symptoms in this domain that reliably send people at the wrong cause:
"The database is encrypted, so the data's safe." Storage level/TDE encryption (L03) defends against media theft and nothing else. If the symptom is data exposed to someone with app or credential access, TDE was never going to help and staring at the storage config wastes the incident. The exposure is app layer.
"TLS scan is A+, so transit is fine." The scan graded one hop, usually the public front door. The leak is almost always at or beyond a termination point (L02), on an internal leg the public scan never touched. A perfect front door grade actively misleads you away from the real hop.
"It's a network flake." Intermittent connection refusals that recover on retry look like flaky networking but are frequently expired certs, clock skew, or mTLS rejecting a specific client. Chasing packet loss burns time the cert/clock check would have saved.
"We rotated the key, so we're protected." Rotation without destroying the old version is rotation theater (L07), if the concern is a compromised old key, and that version is still enabled for decrypt (which it normally is during deprecate), rotating changed nothing about the exposure you care about.
"Crypto shredding deleted the customer's data." Destroying the DEK shredded the primary ciphertext, but the erasure claim is a false trail if plaintext still sits in backups made before the shred, search mirrors, logs, or caches (L08). "Key destroyed" reads as "done" and it isn't.
"The KMS denied the decrypt, so the KMS is broken." Almost always the KMS is working perfectly and correctly denying a caller whose policy or credential changed. The fault is in the principal's access, not the service.

When to stop debugging.

The staff judgment call: root causing and stabilizing are different jobs, and in this domain you often must do the second first.

Mitigate first when the failure is availability. If good data is unreadable because of a rotation or policy change, and the old key still exists, the move is to restore decrypt capability, re enable the old key version, revert the policy, before you understand exactly why the new path broke. Users can't wait for your root cause, and this failure mode is usually reversible. Root cause after the reads are working again.

Rollback first when a change caused it. If the incident started right after a rotation, a wrapper deploy, or a cert roll, and rollback is clean, roll back. The one exception that forbids rollback: never bring back a key you're rotating because it was compromised. There, going back reintroduces the exposure, you stabilize forward with a fresh key, not backward to the burned one.

Stop and stabilize when it's confidentiality. If plaintext is actively exposed, root causing how comes second to stopping the bleed: revoke the credential, disable the key, terminate the leaking path. The plaintext already out is an incident response and disclosure question, not a debugging one, rotation limits future exposure, it never undoes past exposure.

Preserve evidence while you stabilize. The staff discipline is stabilizing without destroying the forensic trail. Before you disable a key or revoke a role, make sure the KMS audit log is captured somewhere out of reach, you will need the decrypt timeline to answer "what did they actually read," and that question drives legal and disclosure obligations far beyond the outage. Disable rather than destroy a suspect key where you can: disabling stops the bleed and is reversible and still auditable; destroying is irreversible and burns the evidence with it. Snapshot the anomalous state, then mitigate.

See also.
Tools, the KMS, audit log, TLS scanner, and inventory you reach for while running this playbook.
Concepts, the ten rung map; every failure mode here maps to a rung., debugging credential leaks and revocation cascades, the sibling half of the secret vs key distinction., where "is it actually erased?" stops being an engineering question and becomes a regulator's, relevant to every crypto shredding and exposure incident above.


Part 16. Tools.

Data Protection: Tools.
The staff engineer's instrument panel for encryption, keys, and secrets, what each instrument actually answers, the one power move per tool, and the blind spot it can never see past.

Every tool in this domain answers exactly one question well and lies about everything else. A KMS tells you who called it, not who should have. A TLS scanner tells you the handshake is clean, not that the load balancer decrypts your traffic and forwards it in plaintext. The staff skill isn't knowing the tools, it's knowing the exact edge of what each one can see, so you never mistake a green dashboard for a protected system. This guide is about that edge.

Read this alongside concepts.md, which frames the three states of data (L01) that every tool below is ultimately measuring against.

The toolbox at a glance.

Core tools, deeply.

KMS, the key authority.

What it is. A centralized service that generates, stores, and controls access to key material, and performs wrap/unwrap (or encrypt/decrypt) operations without ever handing you the raw key. It is the single source of truth for key policy, access logging, and rotation across your org.

How a staff engineer actually uses it. Not as "the thing that encrypts my data", the KEK inside a KMS almost never touches your bulk data. You use it as a policy and revocation boundary. The real design question you bring to a KMS is never "which algorithm" (it picks a sane one); it's "what is the blast radius of this one key, and who holds Decrypt on it?" You scope keys so that the set of principals who can unwrap a given DEK is exactly the set who legitimately need that tenant's data, because the key policy, not the ciphertext, is what actually gates access once an attacker is already inside your account. A staff engineer reads the key policy the way a security reviewer reads an IAM boundary: as the real access control surface.

One power move. Split the KMS by blast radius, not by convenience. Give the root KEK that wraps every tenant's DEK its own key policy, its own review cadence, and dual control on destroy, then keep it far away from the day to day keys engineers actually touch. When an engineer offboards, you rotate the keys they had Decrypt on; if you scoped tightly, that's a small, boring list instead of "everything."

Blind spot. A KMS cannot tell you whether a decrypt was legitimate. It faithfully logs that principal X called Decrypt on key Y at time T and returned plaintext, it has no idea whether X was an attacker wearing X's stolen role. It also cannot see what happens to the plaintext after it hands it back: once your app has the decrypted bytes in memory, the KMS is blind. That's the "in use" gap (L09) no KMS closes.

KMS audit log, the decrypt ledger.

What it is. The append only record of every operation against your keys, CloudTrail Decrypt/GenerateDataKey events, or a Vault audit device. Separate from the KMS itself because during an incident you must trust it even if the KMS's access controls are what failed.

How a staff engineer actually uses it. As the answer to "is deprecation real?" A key you moved to deprecated is supposed to decrypt old data and never encrypt new, the audit log is how you prove nothing is still writing under it, and how you know the migration tail is finally empty so the key can be archived and eventually destroyed. During a compromise it flips to a forensic instrument: the decrypt volume timeline against a key is often the clearest picture of what an attacker actually reached, because they had to come through the KMS to read anything.

One power move. Baseline decrypt volume per key before you need it, and alert on the derivative. A tenant DEK that normally sees a decrypt every few minutes suddenly getting hammered thousands of times is either a runaway job or an exfiltration sweep, and you want that alert wired months before the bad night.

Blind spot. It sees calls, not intent, and it stops at the KMS boundary. It cannot tell you the plaintext was then written to a log, copied to a search mirror, or cached at a CDN. The decrypt was one event; the sprawl afterward is invisible to it.

TLS scanner /, the single hop truth teller.

What it is. A tool that completes (or inspects) a real handshake against one endpoint and reports the negotiated protocol version, cipher suite, certificate chain, expiry, and whether forward secrecy is in play.

How a staff engineer actually uses it. Not to get an A+ grade, to map where TLS stops. The tutorial usage is "scan my public domain." The staff usage is walking the whole path: client becomes load balancer becomes service becomes database, and asking at each hop "is this leg encrypted, or did we terminate TLS at the LB and forward plaintext across the internal network we've quietly decided to trust?" (L02). You point at the internal endpoints, not just the front door, because that's where the honest audit lives.

One power move. Test service to service legs for mTLS specifically, confirm the server rejects a client that presents no certificate. A one way TLS check passes happily on a link that was supposed to be mutually authenticated; the only way to know mTLS is actually enforced is to try connecting without a client cert and confirm you're refused.

Blind spot. It validates the pipe, not the payload or the peer's honesty. A perfect TLS score says nothing about whether the endpoint you reached logs the plaintext, whether the cert belongs to who you think, or whether the data was already exposed at a termination point one hop upstream. Transit encryption verified ≠ data protected.

Secrets manager, the credential home and kill switch.

What it is. A service whose entire job is to store credentials (DB passwords, API tokens, private keys as secrets), broker access to them, and let you revoke one instantly. The lifecycle it models is revocation, which is what separates a secret from a key (L06).

How a staff engineer actually uses it. As a revocation lever you can pull under pressure. The design goal is that when a credential leaks, the response is a single revoke that propagates everywhere, not a scavenger hunt through config files and environment variables. So you route every consumer through the manager (ideally with short lived dynamically issued credentials) precisely so that "rotate the DB password" is one action with a known blast radius, instead of an unknown number of services silently breaking.

One power move. Prefer dynamic, short TTL secrets over long lived static ones wherever the consumer can handle renewal. A credential that expires in an hour on its own turns most leaks into non events, the stolen value is dead before the attacker finishes reading your logs, and it makes rotation continuous instead of a scary quarterly event.

Blind spot. It knows where the secret lives and who's allowed to read it, but not everywhere it has already sprawled, the copy an engineer pasted into a, baked into a container image, or echoed into a CI log. That trail belongs to the secret scanner below, not here.

Secret scanner, the leak detector.

What it is. A pattern and entropy engine (gitleaks, trufflehog, provider push protection) that hunts live credentials in source, git history, images, and logs.

How a staff engineer actually uses it. As a CI gate first, a forensic tool second. Preventing the commit is worth a hundred post hoc scans, so you wire it into the push path. But when a leak does land, you use the same tool to size blast radius, how far back in history, which branches, which built images already shipped it, because a secret in git history is compromised even after you delete the file, and the honest response is "revoke it," not "force push the history away and hope."

One power move. Treat any hit as already compromised and revoke then rotate on the spot, before you finish investigating how it leaked. The credential's secrecy is gone the instant it hit a shared surface; debating whether anyone noticed is wasted time.

Blind spot. It finds shaped secrets, things that look like tokens. It's far weaker on a password that looks like an ordinary string, a credential split across variables, or a secret that leaked through a channel it doesn't scan (a screenshot, a support ticket, a third party log). Green scanner ≠ no leaks.

Ciphertext & key version inventory, the rotation compass.

What it is. Not a product, a query you can run over your own data's envelope metadata to answer "which key generation is each ciphertext under, right now?" It exists only if you put the key version in the ciphertext's own metadata (L07).

How a staff engineer actually uses it. As the thing that makes rotation finishable. Lazy rotation is only safe if you can see the tail, the stragglers still pointing at a deprecated key past their migration deadline. This inventory is how you know a deprecated key is finally safe to destroy (nothing references it) versus how you avoid an accidental crypto shred (something still does). Without it you're forced into panicky all or nothing eager rotation every single time.

One power move. Make every stored ciphertext self describe its key, carry the kek alias/dek id/algo in an envelope header on the object itself, never in a side table you might forget to update. That single discipline is what crypto agility actually is mechanically, and it converts rotation from a fire drill into a background sweep.

Blind spot. It only sees the stores you thought to instrument. The backup snapshot, the analytics mirror, the read replica, each holds ciphertext under some key version too, and if they're outside your inventory query, your "safe to destroy" verdict is wrong in exactly the direction that loses data.

Tokenization vault, the scope eraser.

What it is. A service that swaps a sensitive value for a meaningless token, holding the real value in a tightly controlled vault (or deriving it via format preserving encryption for the vaultless variant) (L08).

How a staff engineer actually uses it. As a blast radius reducer, not an encryption alternative. The move is to get the raw PAN or SSN out of ninety percent of your systems entirely, so those systems fall out of compliance scope as a direct side effect, the analytics database, the logs, the support tooling all now hold tokens that are worthless if stolen. You reach for tokenization exactly when "encrypt it in place" would still leave the sensitive value present (and therefore in scope) everywhere it flows.

One power move. Push the tokenization boundary as far upstream as you can, token at ingestion, before the value ever lands in your general purpose stores, so the largest possible fraction of your architecture never sees the real data at all.

Blind spot. It concentrates all the sensitivity into the vault. The vault (and the small set of systems that can detokenize) is now the crown jewel, and tokenization tells you nothing about how well that is defended. You've shrunk the blast radius, not eliminated it, you've moved it somewhere you'd better be watching closely.

Choosing under pressure.

"Is our customer data actually encrypted at rest?" Start at the KMS and its key policy, not the storage console's green "encrypted" badge. That badge usually means storage level encryption (L03), which defends against media theft and nothing else. The real question, does anyone with app access see plaintext, is answered by who holds Decrypt in the key policy, so read that first.

"We think a credential leaked." Secret scanner to confirm and size it, secrets manager to revoke it now, KMS audit log if the leaked credential had key access, in that order. Revoke before you finish investigating; a compromised credential's secrecy is already gone.

"Suspected data exfiltration." KMS audit log first, the decrypt volume timeline is your clearest window into what the attacker could actually read, because they came through the KMS to read it. Then classification/discovery scanning to find the plaintext copies (logs, mirrors, caches) the KMS never saw.

"We need to rotate a key that wraps a lot of data." Ciphertext/key version inventory first, you cannot plan lazy vs eager rotation, or ever safely destroy the old key, until you can see which data sits under which generation. The inventory is the rotation plan.

Setup that pays rent.

The staff move here is a refusal: the incident is not the time to add logging. Everything below must be wired before the bad night, because during the bad night you cannot retroactively create evidence that wasn't being recorded.
Turn on KMS access logging and ship it somewhere the KMS's own compromise can't reach. A decrypt ledger you started keeping after the breach tells you nothing about the breach. And baseline per key decrypt volume now, so anomaly alerts have something to compare against.
Put the key version in every ciphertext's metadata from day one. Retrofitting envelope headers onto data already at rest is its own migration project; do it before you have petabytes. This is the single cheapest thing that makes all future rotation survivable.
Wire the secret scanner into CI as a blocking gate, not a nightly report. Catching the secret at the push costs a re commit; catching it after it ships costs a rotation and a blast radius investigation.
Establish data classification before you're mapping controls under audit pressure (L10). You cannot apply "strong controls where warranted" if nothing is labeled by sensitivity, you'll either over spend uniformly or, worse, miss the restricted data hiding in an "internal" store.
Rehearse the revoke. Confirm, on a normal Tuesday, that revoking one credential or disabling one KMS key propagates the way you think it does. The first time you pull the lever should never be during a real compromise.
Instrument the sprawl paths, not just the primary store. Logs, search mirrors, read replicas, and CDN caches are where decrypted plaintext quietly accumulates. Know where they are before a crypto shred or erasure request forces you to prove no plaintext survives (L07).

See also.
Concepts, the ten rung conceptual map these tools operate against.
Debugging at Staff Level, when the instruments above disagree, or the system is failing and you have fifteen minutes.
Dictionary, plain English definitions for every term used here., the sibling discipline for credential lifecycle, where the secrets manager and scanner tooling above goes deep.


Part 17. Dictionary.

Data Protection, Dictionary.

Every term used across the ten lessons, defined in plain English.
BYOK / HYOK (bring/hold your own key): BYOK lets a customer generate and supply the key encryption key that a cloud provider's KMS uses to wrap their data, rather than accepting a fully provider generated key. HYOK goes further, the key never leaves the customer's own key management infrastructure at all, so the provider can wrap/unwrap but never independently possesses the key.
Certificate chain of trust / PKI: The hierarchy of certificate authorities (root becomes intermediate becomes leaf) that lets a client verify a server's certificate is genuine without having met the server before. Public Key Infrastructure (PKI) is the overall system of issuance, signing, validation, and revocation that makes this chain trustworthy.
Confidential computing: A set of technologies that keep data encrypted even while it is being processed in memory, typically by running the computation inside a hardware isolated enclave so that even the host operating system or cloud provider cannot read it. It targets the "in use" state that traditional encryption at rest and in transit both leave exposed.
Crypto agility: The property of a system that lets it swap cryptographic algorithms, key sizes, or key material without a ground up rebuild, for example, migrating off a deprecated algorithm before it's broken. It's an architectural investment made before it's needed, because retrofitting it after an algorithm is compromised is far more expensive.
Crypto period: The defined span of time a specific key is authorized to remain active for encrypting new data, after which it must be rotated. Setting a crypto period balances the operational cost of rotation against the risk of prolonged exposure if that key is ever compromised.
Crypto shredding: A deletion technique where data is rendered permanently unrecoverable by destroying the key that encrypts it, rather than deleting the (possibly replicated, backed up, or otherwise hard to fully erase) ciphertext itself. It's especially useful for per tenant or per user deletion requests when data is commingled in shared storage.
Customer managed key (CMK): A key encryption key that the customer creates, owns, and controls the policy and rotation for within a provider's KMS, as opposed to a provider managed key the platform generates and rotates on the customer's behalf. CMKs give the customer an independent point of revocation and audit control over their data.
Data at rest / in transit / in use: The three states data can exist in: stored on disk or in a database (at rest), moving across a network (in transit), or loaded into memory and actively being computed on (in use). Each state has a different attacker profile and requires its own control, protecting one says nothing about the others.
Data classification: A scheme (commonly 2, 4 tiers, such as public/internal/confidential/restricted) for labeling data by sensitivity, which then determines which protection controls apply to it. Classification is the input that lets an organization apply strong, expensive controls only where they're warranted instead of uniformly everywhere.
Data encryption key (DEK): The symmetric key that directly encrypts and decrypts the actual data, a record, file, or database column. In envelope encryption, the DEK itself is wrapped (encrypted) by a key encryption key so it never has to be stored or transmitted in plaintext.
Deterministic vs randomized (probabilistic) encryption: Deterministic encryption always produces the same ciphertext for the same plaintext, which allows equality lookups and indexing but leaks patterns (repeated values are visibly repeated). Randomized encryption produces different ciphertext each time even for identical plaintext, hiding those patterns but breaking most indexing and equality search.
Envelope encryption: A two layer key pattern where a data encryption key (DEK) encrypts the actual data, and a separate key encryption key (KEK), typically held in a KMS, encrypts the DEK. This lets you rotate the KEK or re key access without re encrypting the (often much larger) underlying data itself.
Field level encryption: Encrypting individual data fields (a single column or JSON property) at the application layer before it's written to storage, rather than encrypting the whole storage volume or database transparently. It protects a specific sensitive value even from someone with raw database access, at the cost of losing native query/index support on that field.
Forward secrecy: A property of a key exchange protocol ensuring that if a long term private key is compromised in the future, past recorded TLS sessions still cannot be decrypted, because each session used an ephemeral key that was never persisted. Modern TLS (1.3 and well configured 1.2) provides forward secrecy by default via ephemeral Diffie Hellman key exchange.
Format preserving encryption: An encryption technique that produces ciphertext in the same format as the original plaintext (a 16 digit number stays a 16 digit number), so it can slot into legacy systems, schemas, or validation rules that expect a specific shape without breaking them. It's commonly used as the underlying mechanism for vaultless tokenization.
Full disk encryption (FDE): Encryption applied to an entire storage volume at the block/disk level, transparent to the applications and database running on top of it. It protects against physical media theft or improper decommissioning but does nothing once the volume is mounted and an application (or attacker with app level access) reads the data.
HSM (hardware security module): A dedicated, tamper resistant hardware device that generates, stores, and performs operations with cryptographic keys without ever exposing the raw key material outside the device. KMS services are frequently backed by HSMs to give the root keys of a key hierarchy the strongest available protection.
Homomorphic encryption: A cryptographic technique that allows computation directly on ciphertext, producing an encrypted result that decrypts to the same answer as if the computation had been done on the plaintext. Fully homomorphic encryption is mathematically real but remains orders of magnitude too slow for most production workloads today, making it more research frontier than practical control for most systems.
Key encryption key (KEK): The key that wraps (encrypts) a data encryption key in an envelope encryption scheme, usually held and managed inside a KMS or HSM rather than alongside the data it protects. Because the KEK protects keys rather than data directly, rotating it is cheap, you re wrap DEKs, not re encrypt the underlying data.
Key lifecycle (generate/activate/use/deprecate/archive/destroy): The full set of stages a cryptographic key passes through from creation to permanent destruction, each with different allowed operations, for example, a deprecated key may still decrypt old data but must not encrypt new data. Managing this lifecycle deliberately (rather than treating a key as permanent) is what makes rotation and crypto shredding possible.
KMS (Key Management Service): A centralized service (cloud provided or self hosted) that generates, stores, rotates, and controls access to cryptographic keys, and performs encrypt/decrypt or wrap/unwrap operations without ever exposing raw key material to the calling application. It's the org's authoritative source for key policy, access logging, and rotation.
mTLS (mutual TLS): An extension of TLS where both sides of a connection present and verify certificates, so the server authenticates the client's identity in addition to the client authenticating the server's. It's the standard pattern for securing service to service traffic inside a system, where you can't rely on a username/password login step.
Pseudonymization / masking: Pseudonymization replaces identifying data with a consistent artificial identifier while keeping the mapping recoverable (typically stored separately), reducing direct identifiability without destroying data linkage. Masking (or redaction) instead partially or fully obscures a value for display (e.g., showing only the last four digits of a card number) without necessarily preserving a reversible mapping.
Server side encryption (SSE): Encryption applied by an object storage service (like a cloud blob store) to data as it's written and decrypted as it's read, transparent to the client uploading or downloading the object. Like other storage level controls, it protects against media level exposure but not against a compromised application or credential that has legitimate read access.
Storage level encryption: Encryption applied transparently by the storage layer itself (disk, database engine, or object store) to everything it holds, without the application needing to encrypt or decrypt anything explicitly. It's broad and low effort but coarse, anything with legitimate read access to the storage layer sees plaintext.
TLS (Transport Layer Security): The cryptographic protocol that encrypts and authenticates data traveling over a network connection, most commonly seen securing HTTPS traffic between a client and server. It provides confidentiality, integrity, and (via the certificate chain) server authentication for data in transit.
TLS termination: The point in a network path where encrypted TLS traffic is decrypted back to plaintext, commonly a load balancer, API gateway, or reverse proxy, after which traffic may continue unencrypted to backend services unless mTLS or another transit control is applied for the remaining hops. Termination points are a common place where organizations assume encryption continues but it silently doesn't.
Tokenization: Replacing a sensitive value with a non sensitive substitute token that has no exploitable meaning on its own, with the real value held only in a separate, tightly controlled vault (or derivable via a reversible format preserving scheme). Unlike encryption, which keeps sensitive data present but unreadable, tokenization removes the sensitive data from most of the system's footprint entirely.
Transparent data encryption (TDE): A database engine level feature that encrypts data files, logs, and backups on disk automatically, without requiring any change to queries or application code. Like FDE and SSE, it defends against media theft and improper disk disposal but not against anyone with legitimate database access or a compromised application.
Trusted execution environment (TEE): A hardware isolated, encrypted region of a processor's memory (an "enclave") where code and data are protected from inspection or tampering by the host OS, hypervisor, or cloud operator, even with physical access. TEEs are the practical mechanism most confidential computing offerings use today to achieve encryption in use.
Vaulted vs vaultless tokenization: Vaulted tokenization stores the real value in a secure database (the vault) and issues an unrelated random token that must be looked up to reverse; vaultless tokenization instead derives the token algorithmically (often via format preserving encryption) so no lookup vault is needed, trading storage and lookup overhead for a cryptographic dependency.


Part 18. Design.

Design, Data Protection.
Slug: data protection
Cluster: security
Scope: TLS, encryption at rest, envelope encryption, KMS, key rotation and lifecycle, tokenization, field level vs storage level, secrets vs keys.

Concepts Ladder.
The three states of data (at rest / in transit / in use) as a threat model frame, not a checkbox; "encrypted" only means something once you name the state and the attacker.
Encryption in transit: the TLS handshake, certificate chain of trust, mTLS for service to service, and where transit silently goes unencrypted (internal hops, LB termination points).
Encryption at rest: full disk encryption, transparent data encryption (TDE), object store server side encryption, what media theft protection actually covers and what it doesn't (app layer compromise).
Envelope encryption generalized from secrets to bulk data: data encryption key (DEK) per record/tenant/file, key encryption key (KEK) in a KMS, customer managed vs provider managed keys, BYOK/HYOK.
Granularity: storage level (transparent) vs field level (application) encryption, deterministic vs randomized ciphertext, and the queryability/searchability cost of protecting data at the field.
Secrets vs keys as two different objects with two different lifecycles: a secret proves identity/access and gets revoked; a key protects data and gets rotated/deprecated.
Key lifecycle management: generate/activate/use/deprecate/archive/destroy, crypto period, DEK vs KEK rotation strategy, lazy vs eager re encryption, crypto shredding as a deletion mechanism, crypto agility.
Tokenization and data minimization: removing sensitive data from a system's blast radius entirely (vaulted vs vaultless/format preserving) instead of just encrypting it in place, and the resulting compliance scope reduction.
Encryption in use and its honest limits: confidential computing, TEEs/enclaves, homomorphic encryption, where the "protect data while computing on it" promise is real today, where it's marketing, and the underlying limit that the running app must decrypt to use the data.
Architecting an org wide data protection program: data classification mapped to controls, centralized key governance across teams, compliance mapping (PCI DSS/HIPAA/GDPR), crypto agility roadmap, and key compromise incident response.

Lesson Table.

Rubric Dimensions.
Three state threat modeling, can precisely name what protects data at rest, in transit, and in use, and what each control does not cover.
TLS/mTLS and transport security design, including certificate trust and termination point awareness.
At rest encryption mechanics (FDE/TDE/SSE) and honest scoping of what media level encryption actually defends against.
Envelope encryption and KMS architecture applied to application data (not just secrets).
Field level vs storage level granularity judgment, including the searchability/performance cost of field encryption.
Secrets vs keys lifecycle separation, knows when to revoke vs when to rotate/deprecate.
Key lifecycle and rotation design: crypto period, re encryption strategy, crypto shredding, crypto agility.
Tokenization design and its use as a compliance scope reduction tool, not just an encryption substitute.
Encryption in use literacy, can separate genuine confidential computing value from marketing claims.
Compliance mapping, translates PCI DSS/HIPAA/GDPR requirements into concrete technical controls.
Org wide key governance, designs cross team key ownership, custody, and key compromise incident response.
Cost/performance trade off judgment across competing protection mechanisms for the same data.

Crosslinks.

Existing corpus guides this guide assumes or points to:
secrets management
owasp top 10
web auth
privacy compliance law
threat modeling
postgresql
mongodb
aws
networking
database internals
security headers
