# L03 — Encryption at Rest — Disk, Database, and Object Storage

One-line: What full-disk encryption, transparent data encryption, and object-store SSE actually defend against (media theft) and what they never touched (app-layer or credential compromise).

## Intuition

Picture three ways someone could end up with your data:

1. They physically walk out of a datacenter with a hard drive.
2. They get root on the box, or a valid database session, or an authenticated API call to the storage bucket.
3. They exploit the running application and read the data the way the application itself reads it.

At-rest encryption — full-disk encryption (FDE), transparent data encryption (TDE), server-side encryption (SSE) — exists almost entirely to stop scenario 1. It is, at its core, a lock on a filing cabinet. If someone steals the cabinet, they get a heavy box of unreadable paper. If someone has a key to the office and just opens the drawer, the lock never mattered — it opens for anyone who's allowed to be in the room, and the "room" is the operating system, the database engine, or the storage API.

That's the whole lesson in one image: these controls encrypt the *media*, and they decrypt *transparently* for anything with legitimate access to the layer above the media. "Transparent" is doing a lot of work in "transparent data encryption" — it means the application, the DBA, the SQL query, the S3 GetObject call, all see plaintext. Nothing above the storage layer notices the encryption is there. Which is exactly why it can't defend against anything that operates above the storage layer — and almost every real-world breach does.

The recurring failure mode this lesson exists to prevent: a team ships "encryption at rest: ✅" on a compliance questionnaire, everyone feels safer, and then a SQL injection or a leaked API key empties the table anyway — through a path at-rest encryption was never designed to touch.

## What's actually happening

There are three mechanisms in play, at three different layers of the stack, and they compose (or don't) in ways worth being precise about.

**Full-disk encryption (FDE)** operates at the block-device layer, below the filesystem. Linux uses LUKS/dm-crypt; Windows uses BitLocker; cloud block storage (AWS EBS, GCP Persistent Disk, Azure Managed Disks) offers it as a volume-level toggle. The kernel holds the decryption key (usually unsealed at boot from a TPM, a KMS call, or an operator-supplied passphrase) and transparently decrypts every block as it's read, encrypts every block as it's written. Above that line — filesystem, database, application — nothing knows encryption is happening.

What it actually stops: someone pulling a drive out of a rack, a decommissioned SSD sold on eBay with data still on it, a lost laptop, a stolen backup tape, a cloud provider physically swapping failed hardware. What it does *not* stop: the machine is running and the volume is mounted — which is true almost all the time — so anyone with OS-level access (SSH, a shell from an RCE, a misconfigured process running as root) reads plaintext with zero extra effort. FDE only really protects data at the moment the disk is powered off or physically removed.

**Transparent Data Encryption (TDE)** operates one layer up, inside the database engine. SQL Server, Oracle, and MySQL/InnoDB all ship native TDE: the engine encrypts data files, log files, and backups on disk using a database encryption key, and decrypts pages on the fly as they're read into the buffer pool. A DBA querying `SELECT * FROM patients` sees plaintext rows — TDE doesn't touch the query path at all, only what sits on disk between queries. Postgres has no native TDE equivalent (as of the versions in common use); the standard substitute is encrypting the underlying volume with FDE (or relying on cloud "storage encryption," which is really FDE at the EBS/Persistent Disk layer wearing a database-shaped label) or licensing a fork that adds it.

What TDE actually stops: someone copying the raw `.mdf`/`.ibd` files off a decommissioned server, someone grabbing an unencrypted-in-transit backup file, forensic recovery from a stolen drive. What it does *not* stop: a valid database credential, a SQL injection vulnerability, an over-privileged application role, a compromised DBA account — every one of these gets a live, decrypted connection to the engine, and TDE is invisible to all of them. This is the single most common misunderstanding in the field: people reach for TDE to satisfy a compliance checkbox about "encrypting sensitive data" and believe it has done something about insider threat or app compromise. It hasn't. It was never designed to.

**Server-side encryption (SSE)** is the object-storage version of the same idea. S3 offers SSE-S3 (provider-managed key), SSE-KMS (customer-managed key policy, still executed server-side), and SSE-C (caller supplies the key on every request). Azure Blob Storage and GCS encrypt by default now, transparently, with no toggle required. The storage service encrypts the object before writing it to physical media and decrypts it before returning it in a `GetObject` response. Exactly like TDE, this is invisible to the API caller — an authenticated `aws s3 cp` pulls plaintext bytes whether or not SSE is on.

What SSE actually stops: physical media theft from the provider's datacenter (largely a threat model *you* can't act on directly — you're trusting AWS/Azure/GCP's physical security either way), and it satisfies a specific category of compliance language ("data must be encrypted at rest"). What it does *not* stop: a public bucket, an over-permissioned IAM role, a leaked access key, a misconfigured bucket policy, a presigned URL that leaked into a log. All of these authenticate at the API layer, which SSE sits entirely below.

The pattern across all three: **the threat model is media theft, full stop.** Not "someone got in." Not "an attacker has valid credentials." Not "the application has a bug." Just: physical possession of the storage medium, disconnected from the system that knows how to read it.

Laid out side by side, the coverage gap is the same shape every time:

| Mechanism | Layer it sits at | Who holds the key | Decrypts transparently for | Actually stops | Does NOT stop |
|---|---|---|---|---|---|
| FDE | Block device, below the filesystem | Kernel, unsealed at boot from TPM/KMS/passphrase | Any process on the mounted, running OS | Stolen/lost/decommissioned physical disk, misdirected hardware | RCE, valid SSH/OS shell, malware on a running host — the volume is already mounted |
| TDE | Inside the database engine | Engine's database encryption key, often wrapped by a master key | Any authenticated database session | Raw data-file theft, unencrypted backup files, forensic disk recovery | SQL injection, leaked DB credentials, over-privileged roles, DBA/insider access |
| SSE | Storage service API | Storage provider or customer-managed KMS key | Any authorized API caller | Physical media theft at the provider's datacenter | Public buckets, leaked IAM keys, over-broad bucket policy, leaked presigned URLs |

Reference — how each one actually gets turned on, so "it's supported" and "it's enabled" don't get conflated:

```bash
# FDE: Linux, LUKS/dm-crypt
cryptsetup luksFormat /dev/sdb1
cryptsetup luksOpen /dev/sdb1 data_crypt
# entry in /etc/crypttab so it unlocks (from a key file or TPM) at boot

# FDE: Windows, BitLocker
manage-bde -on C: -RecoveryPassword

# TDE: SQL Server
CREATE DATABASE ENCRYPTION KEY
  WITH ALGORITHM = AES_256
  ENCRYPTION BY SERVER CERTIFICATE MyServerCert;
ALTER DATABASE MyDb SET ENCRYPTION ON;

# TDE-equivalent: MySQL/InnoDB per-table encryption
ALTER TABLE patients ENCRYPTION = 'Y';

# SSE: S3 bucket default encryption with a customer-managed key
aws s3api put-bucket-encryption --bucket app-user-uploads \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":
  {"SSEAlgorithm":"aws:kms","KMSMasterKeyID":"arn:aws:kms:...:key/1234-cmk"}}]}'

# Encrypted storage engine: MongoDB (self-hosted, WiredTiger)
mongod --enableEncryption --encryptionKeyFile /etc/mongodb/keyfile
```

None of these commands touch the query path, the connection string, or the IAM policy that actually gates who can ask for the data. That's the point — they can't, by design.

## The workflow

This is less a build workflow and more an audit-and-reason workflow — the artifact at the end is a written threat-model statement, not a config change (though the config change is a prerequisite).

1. **Inventory every place data lands on disk.** Not just the primary database — object storage buckets, database backups/snapshots, read replicas, message queue persistence (Kafka log segments, SQS if using a broker that spools to disk), cache persistence (Redis RDB/AOF files), local instance disks used for temp files or debug dumps, log aggregation storage. At-rest encryption gaps hide in the stores nobody thinks of as "the database."

2. **For each store, identify which mechanism applies and whether it's actually enabled** — not just "supported by the vendor." A cloud provider offering encryption-at-rest as an option is not the same as your specific resource having it turned on. Check the actual setting:
   - RDS/Aurora: `StorageEncrypted` flag on the instance (this is EBS-layer encryption presented as a database feature, not classic engine-level TDE)
   - SQL Server: `sys.dm_database_encryption_keys` — `encryption_state = 3` means encrypted
   - S3: bucket-level default encryption configuration, plus check it isn't being overridden per-object
   - MongoDB Atlas / self-hosted with WiredTiger: encrypted storage engine flag, and which KMS backs it

3. **Determine key custody.** Provider-managed key (you have no control, no audit trail on provider-side key access) vs. customer-managed key in a KMS (you control rotation, revocation, and get an audit log of every decrypt call). This matters because it changes *which* physical/insider threats are actually covered — a provider-managed key means you're trusting the provider's internal access controls, full stop. (Full key-custody mechanics — DEKs, KEKs, BYOK — are L04's territory; here you just need to know which bucket you're in.)

4. **Confirm backups and derived copies inherit the same protection.** This is the single most common real-world gap. An RDS instance with `StorageEncrypted=true` today does not retroactively encrypt snapshots taken before that flag was set. A cross-region snapshot copy can silently drop encryption if not explicitly re-specified. An `mongodump` pulled to a local laptop for "just a quick look" is now sitting on an unencrypted disk regardless of what Atlas does. Trace the data through every copy it makes, not just its primary home.

5. **Write the threat-model paragraph** (the artifact): for the specific store, in its specific deployment, state the attacker, what's covered, what isn't. Not a generic template — the actual answer changes based on who holds the key, whether backups are covered, and what's running on the same host.

## Produce the artifact

Pick one real data store you (or your team) actually operate, confirm what's enabled, and write one paragraph. Two worked examples to calibrate the level of specificity expected — yours should read like these, not like marketing copy.

**Example 1 — AWS RDS PostgreSQL instance**

Check the setting:

```bash
aws rds describe-db-instances \
  --db-instance-identifier prod-orders-db \
  --query 'DBInstances[0].[StorageEncrypted,KmsKeyId]'
# ["true", "arn:aws:kms:us-east-1:...:key/aws/rds"]
```

`StorageEncrypted: true`, using the AWS-managed default RDS key (not a customer-managed key — note the `aws/rds` alias, not a CMK ARN).

> This instance has EBS-layer encryption enabled on the default AWS-managed KMS key. This protects against someone obtaining the underlying physical storage volume outside the AWS API — a decommissioned or misdirected disk, or a hypervisor-level storage snapshot mishandled internally by AWS. It does **not** protect against anything that goes through a live database session: a leaked application DB credential, a SQL injection in the orders service, an over-privileged read replica used for analytics, or an engineer with `psql` access and a legitimate reason to be there. It also does not cover the laptop of anyone who runs `pg_dump` locally for debugging — that dump is plaintext the moment it lands on disk outside RDS. Because the key is AWS-managed rather than customer-managed, we also have no ability to revoke AWS's own decrypt capability or get a dedicated audit trail of key usage separate from RDS's own logs.

**Example 2 — S3 bucket storing uploaded user documents**

```bash
aws s3api get-bucket-encryption --bucket app-user-uploads
# SSEAlgorithm: aws:kms, KMSMasterKeyID: arn:aws:kms:...:key/1234-cmk
aws s3api get-public-access-block --bucket app-user-uploads
# BlockPublicAcls: true, BlockPublicPolicy: true, ...
```

SSE-KMS with a customer-managed key, public access blocked at the bucket level.

> Objects in this bucket are encrypted at rest with a customer-managed KMS key, which means we get a CloudTrail record of every decrypt and can revoke the key independently of deleting the bucket. This protects against physical media compromise at AWS and gives us a kill switch if we ever need to make the whole bucket unreadable fast. It does **not** protect against the actual likely breach path for this bucket: an IAM role or presigned URL with overly broad `s3:GetObject` permissions, since the S3 API decrypts transparently for any authorized caller — SSE is invisible to that call entirely. Public-access-block is a separate control doing separate work; if it were ever misconfigured, SSE would not catch the resulting exposure, because a public `GetObject` request still authenticates successfully at the API layer and still gets plaintext back.

Notice what both paragraphs have in common: they name the specific key custody, the specific thing that *is* covered, and then are explicit that the realistic breach path (credential/API-layer compromise) is untouched. That specificity — not the fact of encryption being "on" — is the artifact.

## Pitfalls

- **Treating "encrypted at rest: yes" as a security control instead of a compliance checkbox.** It closes one narrow threat (media theft) and says nothing about the threats that actually show up in breach reports — leaked credentials, SQLi, over-permissioned roles, compromised app servers.
- **Old snapshots and backups predating the encryption toggle.** Turning on `StorageEncrypted` for an RDS instance does not retroactively encrypt existing automated snapshots. Same for EBS volumes, same for exported database dumps sitting in an old backup bucket.
- **Assuming TDE stops a DBA or an app-layer attacker.** It decrypts transparently for any authenticated engine session. If your threat model includes "someone with a valid connection string," TDE is not the control you're looking for — that's an access-control and application-security problem, not an encryption-at-rest problem.
- **SSE-C confusion.** SSE-C requires the *client* to supply the encryption key on every request — if nothing in your app is doing that, "the bucket supports SSE-C" means nothing is actually happening. This is different from SSE-S3/SSE-KMS, which are on by configuration alone.
- **Provider-managed keys presented as equivalent to customer-managed keys.** They satisfy the same compliance checkbox language ("data is encrypted with AES-256") but represent very different threat coverage — no independent audit trail, no revocation separate from deleting the resource, and implicit trust in the provider's internal controls.
- **FDE only protects a powered-off or removed disk.** A running, mounted instance decrypts on every read for the OS. If your mental model is "the disk is encrypted so RCE on this box is less bad," that's wrong — RCE gets plaintext exactly as easily as it would on an unencrypted disk.
- **Forgetting the data that leaves the "data store" boundary.** Debug logs, core dumps, `/tmp` scratch files, local developer copies of production dumps, CSV exports for one-off analysis — none of these inherit the origin store's encryption unless something explicitly re-applies it.
- **Encrypted data files, unencrypted logs.** Some database engines' TDE implementations historically covered the primary data files but left temp tablespaces, redo/WAL logs, or slow-query logs in plaintext by default — sensitive values can leak through the side door even with the headline table "encrypted."
- **Confusing storage-level encryption with the app-layer gap it doesn't close.** If the actual risk is "an attacker with a foothold in the app reads sensitive fields," the fix is field-level encryption or tokenization (L05, L08), not a stronger at-rest setting — at-rest encryption cannot be strengthened its way into solving an application-layer problem.
- **The Capital One pattern.** In the 2019 Capital One breach, the data in S3 was encrypted at rest the whole time — SSE was on, exactly as documented. It didn't matter: a misconfigured web application firewall let the attacker get temporary credentials for an over-permissioned IAM role, and that role had legitimate `s3:GetObject` access. The API decrypted on request, same as it would for any authorized caller. This is the canonical real-world case for the entire lesson: at-rest encryption was never the control that could have stopped that breach, because the attacker never needed to touch the media — they went in through the front door with a stolen key to the room, not the filing cabinet.
- **"Encrypted" without saying which state.** A vendor or a teammate saying "the data is encrypted" without specifying at-rest, in-transit, or in-use is not giving you information you can act on — always push for the specific mechanism and the specific layer (see L01).

## Terms used

- **Full-disk encryption (FDE)** — block-device-level encryption (LUKS/dm-crypt, BitLocker, cloud volume encryption) that decrypts transparently for the mounted, running OS; protects powered-off or removed media only.
- **Transparent Data Encryption (TDE)** — database-engine-level encryption of data files, logs, and backups on disk; decrypts transparently for any authenticated engine session, so it's invisible to SQL injection, leaked credentials, or DBA access.
- **Server-side encryption (SSE)** — object-storage-level encryption (SSE-S3, SSE-KMS, SSE-C) applied by the storage service before writing to media and removed before returning API responses; invisible to any authorized API caller.
- **Media theft threat model** — the specific attacker at-rest controls defend against: someone in physical possession of storage hardware, disconnected from the system that knows how to decrypt it.
- **Provider-managed key vs. customer-managed key (CMK)** — who holds and controls the encryption key; provider-managed keys give no independent revocation or audit trail, CMKs do (full mechanics in L04).
- **Storage encrypted (RDS/EBS)** — cloud shorthand that usually means block-volume (FDE-equivalent) encryption under the hood, not classic engine-level TDE, even when presented as a "database encryption" toggle.
- **SSE-C** — caller-supplied-key variant of S3 server-side encryption; provides no protection unless the client actually supplies a key on every request.
- **Redo log / WAL (write-ahead log)** — the database's durability journal; historically a common gap where TDE covered data files but not this log, letting sensitive values leak through backups of the log alone.
- **Data-encryption key (DEK) / key-encryption key (KEK)** — the two-tier key structure most TDE and SSE-KMS implementations use under the hood: a DEK encrypts the actual data, and a KEK (held in a KMS) encrypts the DEK. Full treatment in L04 — here it's enough to know the "one key" story you're often told is actually two.

## Going deeper

- [[L01-rest-transit-and-use]] — the three-states frame this lesson's threat model sits inside; at-rest is one leg of a three-legged stool, not the whole chair.
- [[L02-tls-in-transit]] — the sibling control for data moving between systems; a store can be fully encrypted at rest and still leak everything over an unencrypted internal hop.
- [[L04-envelope-encryption-and-kms]] — the natural next question this lesson raises but doesn't answer: who actually holds the key, and how is it managed at scale (DEK/KEK, BYOK/HYOK).
- [[L05-field-vs-storage-level]] — the direct answer to this lesson's biggest gap: protecting specific sensitive fields against app-layer and credentialed access, which storage-level encryption structurally cannot do.
- [[L06-secrets-vs-keys]] — the database credential or IAM key that lets an attacker bypass all of this transparently is a *secret*, not a *key*; understanding why they're managed differently matters here.
- ../postgresql/_index.md — for the mechanics (or absence) of native encryption options in Postgres specifically.
- ../mongodb/_index.md — for WiredTiger's encrypted storage engine and Atlas's encryption-at-rest configuration.
- ../aws/_index.md — for EBS, RDS `StorageEncrypted`, and S3 SSE configuration surfaces referenced throughout this lesson.
- ../database-internals/_index.md — for how a buffer pool and page cache actually work, which explains why TDE's decryption point is "on read into memory," not "on query."
