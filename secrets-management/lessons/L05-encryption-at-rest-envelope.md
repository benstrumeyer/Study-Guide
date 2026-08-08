# Lesson 5 — Encryption at Rest and Envelope Encryption

> **The locked-box inside the vault**: a secret manager doesn't just hide your credentials behind a password — it wraps them in a cryptographic chain so that stolen ciphertext, without the vault's cooperation, is permanently useless.

**Tier:** Intermediate  ·  **Lesson handle:** An ASCII envelope-chain diagram plus a paragraph explaining what an attacker who steals only ciphertext actually possesses and why it does them no good.

---

## Intuition

Imagine you need to mail a valuable document to a colleague across the country. You put it inside a small lockbox — the kind with a combination you can set yourself. You spin the dial to a random four-digit code, and now the document is encrypted. But here is the problem: your colleague needs the combination to open it. You could tape the combination to the outside of the box, but that defeats the purpose entirely. You could call her and read it over the phone, but then the combination is traveling separately and someone could intercept it. The "where do I keep the key to the key" problem turns out to be genuinely hard.

Now imagine a different arrangement. Instead of you choosing and remembering the combination, you walk into a bank and rent a safe-deposit box. The bank keeps a master key — not the key to your box, but a key that can unlock the mechanism that guards your box's key. Your combination is generated fresh for every document you mail, and the bank stores a locked copy of that combination inside the vault. When your colleague needs to open the lockbox, she visits the bank, proves her identity, and the bank — after logging the visit and checking that she's on the authorized list — uses its master key to unlock the combination, and hands it to her. She opens the box, reads the document, and the combination is gone.

This is envelope encryption. The "locked box" carrying the document is your data key encrypting the actual secret. The combination locked inside the bank vault is the data key encrypted by the KMS master key. The bank's master key never leaves the vault. You can mail the locked box anywhere in the world; without the bank's cooperation, it is a paperweight. That cooperation is audited, access-controlled, and revocable.

Every serious secret manager, encrypted disk, and encrypted database column you will ever use is built on exactly this shape. The names change — "key-encryption key," "customer master key," "wrapping key" — but the three-layer chain is the same. Once you see it clearly, you will understand not just what these systems do but why they are designed the way they are.

---

## What's actually happening

### Encryption at rest: ciphertext on disk, but where do the keys live?

"Encryption at rest" means that the bits written to a storage medium — a disk, a database file, an object in a bucket — are ciphertext rather than plaintext. If an attacker images your disk, copies your database file, or downloads your S3 bucket, they get a pile of scrambled bytes that tell them nothing about your secrets.

The naive version of this is: take your secret, encrypt it with a key, store the ciphertext. That is genuinely better than storing plaintext. But it immediately raises a question: where do you store the key? If you store the key on the same disk as the ciphertext, an attacker who gets the disk gets both and you have accomplished nothing. If you store the key on a different machine, you need a key for that machine's key store, and so on — the problem is turtles all the way down unless you establish a hard boundary somewhere.

The hard boundary is the KMS — Key Management Service. This is a hardened, dedicated piece of infrastructure whose entire job is to hold certain keys and perform encryption and decryption operations using them, without those keys ever being readable by anyone, including operators of the KMS itself. The raw key material for a master key exists only inside the KMS's hardware or software boundary. You cannot extract it via an API call, an admin console, or a support ticket. The KMS will use the key on your behalf — given proper authorization — but it will not show you the key.

That boundary is the answer to the infinite-regress problem. There has to be one point where you say "this key does not leave here." The KMS is that point.

### Why a single master key encrypting everything is brittle

Suppose instead of the envelope approach, you just use one master key directly to encrypt all your secrets. This works, but it has two serious weaknesses.

First, rotation is catastrophic. If you decide to rotate your master key — because it has been in service too long, or because you suspect it may have been compromised, or because a compliance requirement demands it — you must decrypt every single secret with the old key and re-encrypt every single secret with the new key. If you have ten secrets, this is annoying. If you have ten thousand secrets, this is a multi-hour operation with substantial blast radius during the transition window.

Second, the key has to be present everywhere decryption happens. If your application on every server needs to decrypt secrets, and the master key is doing the decryption directly, then every application server is a potential exfiltration point for the master key. The attack surface scales with the number of consumers.

Envelope encryption solves both problems simultaneously, and the insight is elegant: the master key never touches the actual secret data. It only touches the data key — a much smaller thing — and data keys can be rotated cheaply and silently.

### The envelope: three-layer chain

Here is the structure, stated plainly:

1. **The secret** (your database password, your API key, your signing key) is encrypted with a **data key** — a randomly generated symmetric key, typically an AES-256 key created fresh for this specific secret (or this specific batch of secrets). The result is the **secret ciphertext**.

2. The **data key itself** is then encrypted by the **key-encryption key (KEK)** — also called the master key or customer master key — which lives inside the KMS. The KMS performs this encryption on your behalf; you pass it the plaintext data key, it returns the **encrypted data key**. The plaintext data key is then discarded from memory. Only the encrypted version is kept.

3. **Both ciphertexts are stored together**: the secret ciphertext and the encrypted data key, typically as a single blob or a record in the secret manager's storage backend. They are meaningless without the KMS master key, which never leaves the KMS boundary.

To decrypt:
1. Retrieve the blob (both ciphertexts).
2. Send the encrypted data key to the KMS with a decrypt request. The KMS checks your identity and your permissions, logs the request, uses the master key internally, and returns the plaintext data key.
3. Use the plaintext data key to decrypt the secret ciphertext in memory.
4. The plaintext data key is used once and discarded.

At no point does the master key leave the KMS. At no point is the plaintext data key persisted to disk.

```python
import boto3

kms = boto3.client("kms")
# Ask the KMS to mint a fresh data key, wrapped by the master key
resp = kms.generate_data_key(KeyId="alias/secrets-master-key", KeySpec="AES_256")
plaintext_data_key = resp["Plaintext"]        # used once, then discarded
encrypted_data_key = resp["CiphertextBlob"]   # stored alongside the secret ciphertext
```

### The KMS boundary: what "never leaves" actually means

When vendors and documentation say the master key "never leaves" the KMS, they mean it in a technical, architectural sense. The KMS is designed so that its encrypt and decrypt operations happen inside a boundary — hardware security modules (HSMs) in the most hardened deployments — from which private key material cannot be exported. There is no "download this key" API endpoint. Decrypt operations require an authenticated, authorized API call that the KMS logs. The raw key bits are not accessible to the operator console, not accessible to support staff, and not accessible to the calling application.

This is different from access control on a file. You cannot just bypass it by getting elevated permissions. The architecture physically prevents extraction. For managed KMS services offered by cloud providers, the HSM boundary is what they certify under compliance frameworks — it is the hardware guarantee that "never leaves" means never.

The access-controlled decrypt operation is also an audit event. Every time a data key is decrypted — meaning every time a secret is retrieved — the KMS logs: who asked, what key they asked to use, what time, from what source IP. This audit trail is what makes the KMS meaningfully different from just storing an encrypted key next to the ciphertext.

### Two payoffs: cheap rotation and worthless stolen ciphertext

**Payoff one: cheap master-key rotation.** When you rotate the master key, you do not need to touch the secret ciphertexts at all. You only need to re-encrypt the data keys. A data key is a small blob — a hundred bytes or so. Re-encrypting ten thousand data keys takes seconds, not hours. The secret ciphertexts are completely untouched by master-key rotation. This makes rotation practical enough to do routinely, which means rotation actually happens.

**Payoff two: worthless stolen ciphertext.** Suppose an attacker gains read access to your secret manager's storage backend. They extract every row from the database. They have the secret ciphertexts. They have the encrypted data keys sitting right next to them. What do they have? Nothing usable. To decrypt the data keys, they need the KMS to cooperate. The KMS will check their identity and their permissions, and those checks will fail. Without a successful KMS decrypt call, the ciphertext is an opaque blob that reveals nothing. The attacker has a pile of locked boxes and no way to reach the bank that holds the master key.

This is the fundamental security property envelope encryption delivers: **separating the data from the keys that protect it, and protecting those keys in a separate hardened system with its own access control and audit trail.** An attacker must compromise both the storage layer and the key management layer independently to extract anything useful.

### The spectrum from naive to robust

It helps to see this as a spectrum rather than a binary:

**Plaintext on disk** — secrets stored directly in a file, database, or environment variable. Whoever reads the file has the secret. No encryption at all.

**Single-key encryption** — secrets encrypted with a key that is stored somewhere nearby (another file, another environment variable, a hardcoded constant). Better than plaintext, but if the attacker can read the secret ciphertext, they can usually find the key too. Key rotation means re-encrypting everything.

**Envelope encryption with a KMS** — secret encrypted with a data key; data key encrypted with a master key that never leaves the KMS. Key rotation is cheap, stolen ciphertext is useless without KMS cooperation, every decrypt is audited.

Real systems exist at all points on this spectrum. A startup that gitignores a `.env` file is at the left end. A bank using HSM-backed KMS with envelope encryption is at the right. Your goal is to understand what the intermediate steps actually protect and what they do not.

### Where this pattern shows up in practice

You do not have to implement envelope encryption yourself. Every mature platform has already done it for you:

**Managed secret stores** — AWS Secrets Manager, GCP Secret Manager, and Azure Key Vault all use envelope encryption internally. When you store a secret, the platform generates a data key, encrypts your secret, sends the data key to their KMS (AWS KMS, Cloud KMS, or Azure Key Vault HSM respectively), stores the encrypted data key alongside the secret ciphertext, and discards the plaintext data key. When you retrieve the secret, they reverse the process. You interact with a clean API that hides all of this, but the envelope is there.

**Disk encryption** — Full-disk encryption on Linux (dm-crypt/LUKS), macOS (FileVault), and Windows (BitLocker) all work on the same principle. The disk's data is encrypted with a volume encryption key (VEK). That VEK is encrypted by a key-encryption key derived from your passphrase or TPM. If someone steals your laptop, they have ciphertext. Without your passphrase (or access to your TPM for the hardware-bound variant), the VEK is inaccessible and the data is useless.

**Transparent database encryption (TDE)** — Databases like PostgreSQL, MySQL Enterprise, and SQL Server offer transparent encryption where data files on disk are encrypted with a tablespace key, which is encrypted by a master key managed outside the database process. An attacker who steals the raw data files has ciphertext, not plaintext rows.

**Cloud object storage** — S3 server-side encryption with KMS (SSE-KMS) uses envelope encryption: each object gets its own data key, that data key is encrypted with a KMS key you designate. Downloading the raw encrypted bytes gives an attacker nothing.

The pattern is universal. Once you internalize it, you can read any cloud documentation about encryption and immediately locate where the data key is, where the KEK is, and where the master key boundary is.

---

## The workflow (copy this)

Use this workflow whenever you need to reason about how a secret is protected at rest, or when you are evaluating whether a system's encryption design gives you meaningful protection.

**Step 1: Identify your secret.**
Name the plaintext thing you are protecting. "The production database password." "The Stripe API key." "The RSA private key for signing tokens." Being specific forces you to think about what an attacker actually gets if the encryption fails.

**Step 2: Find the data key.**
Ask: what symmetric key is directly encrypting this secret? In a managed service, this is generated for you, often per-secret or per-namespace. In a system you are designing, you decide the granularity — one data key per secret, per tenant, per day. Finer granularity limits blast radius if a data key is ever compromised.

**Step 3: Find the key-encryption key (the master key in the KMS).**
Ask: what encrypts the data key, and where does that key live? Is it a key in AWS KMS? GCP Cloud KMS? A HashiCorp Vault transit key? An HSM? The answer tells you where your hard boundary is — the place the raw key material never leaves.

**Step 4: Draw the chain.**
Produce the chain explicitly (see artifact below). This is not just documentation — the act of drawing it reveals whether any link is weak. A common finding: "the data key is encrypted by a key-encryption key stored in an environment variable" — meaning the KMS boundary doesn't exist and the protection is illusory.

**Step 5: Reason about the stolen-ciphertext case.**
Ask: if an attacker fully compromises your storage backend — gets a copy of every secret ciphertext and every encrypted data key — what do they have? They should have nothing useful. If your answer is "they'd also need to compromise the KMS to get anything," you have envelope encryption providing meaningful protection. If your answer is "well, the key is also in that database," you don't.

**Step 6: Check decrypt permissions.**
Ask: which identities are authorized to request decryption from the KMS? Is that list as narrow as possible? This is the access-control side of the coin — encryption at rest is only as good as the access control on the decrypt operation. A wildcard policy that lets every application in your org decrypt every key is much weaker than per-service, per-key permissions, even if the cryptography is identical.

**Step 7: Check that the master key can actually be rotated.**
Ask: if you had to rotate the master key today, how long would it take and what would be affected? If the answer is "we'd have to touch every secret" rather than "we'd re-encrypt the data keys," your architecture is single-layer encryption, not true envelope encryption.

---

## Produce the artifact

The lesson handle is: an ASCII envelope-chain diagram plus a paragraph explaining what an attacker who steals only ciphertext actually has.

```
=====================================================================
ENVELOPE ENCRYPTION CHAIN
=====================================================================

  PLAINTEXT SECRET
  (e.g., "db-password: hunter2")
        |
        |  encrypted with
        v
  DATA KEY (dk-abc123)
  [randomly generated AES-256 key, lives in memory only during
   encrypt/decrypt operations, never persisted in plaintext]
        |
        |  encrypted with
        v
  ENCRYPTED DATA KEY (blob: eyJ0eXBlIjoiZWRrIiwidm...)
  [stored alongside the secret ciphertext in the secret store's DB]
        |
        |  encrypted by
        v
  ┌─────────────────────────────────────────────────────────────┐
  │   KMS / HSM BOUNDARY                                       │
  │                                                             │
  │   MASTER KEY (kmsCMK-xyz)                                  │
  │   - raw key bits NEVER leave this boundary                  │
  │   - every decrypt call is authenticated + logged            │
  │   - access to decrypt is governed by an IAM/access policy   │
  │                                                             │
  └─────────────────────────────────────────────────────────────┘

STORED ON DISK (secret store's backend):
  [ SECRET CIPHERTEXT ]  +  [ ENCRYPTED DATA KEY ]

TO DECRYPT:
  1. Send ENCRYPTED DATA KEY to KMS with credentials
  2. KMS checks identity, checks policy, logs the call
  3. KMS returns PLAINTEXT DATA KEY (in-memory only)
  4. Use PLAINTEXT DATA KEY to decrypt SECRET CIPHERTEXT
  5. Discard PLAINTEXT DATA KEY from memory

=====================================================================
```

**What an attacker who steals only ciphertext actually has:**

An attacker who successfully exfiltrates your secret store's backend database — every row, every blob — walks away with two things per secret: the secret ciphertext and the encrypted data key. These two pieces are cryptographically useless without the KMS master key. The secret ciphertext cannot be decrypted without the plaintext data key. The encrypted data key cannot be decrypted without making an authenticated, authorized API call to the KMS — and the KMS will reject that call because the attacker's identity is not on the access policy. The attacker holds a large collection of locked boxes and a large collection of locked combination safes. The bank that holds the master key to open those safes has a list of authorized visitors, and the attacker is not on it. Until and unless the attacker also compromises the KMS access control layer — a completely separate system — the stolen ciphertext is permanently worthless. This is the core security guarantee of envelope encryption: storage compromise and key management compromise must happen independently and simultaneously for any plaintext to be exposed.

---

## Pitfalls

**Pitfall 1: Thinking the KMS stores the secret — "The KMS is our secret manager."**
The tell: teams say "we store secrets in KMS" and route every secret retrieval through a KMS decrypt API call against a directly-encrypted blob.
Fix: understand the role separation. The KMS stores and operates on cryptographic keys; it does not have a secret-versioning model, metadata, access-per-secret policies, or a retrieval API for named credentials. A dedicated secret manager (Secrets Manager, Vault, Key Vault) wraps the KMS and adds those features. Using a KMS directly as a secret store is misusing the tool — you end up manually implementing what the secret manager already provides, often badly.

**Pitfall 2: Leaving decrypt permission too broad — "All our services can decrypt any key."**
The tell: a single KMS key policy grants decrypt permission to every application's service account or every IAM role in the account with a wildcard resource condition.
Fix: encrypt secrets with per-service or per-namespace KMS keys, and grant each service decrypt permission only on its own key. An attacker who compromises one service's credentials should not be able to decrypt secrets belonging to a different service. Envelope encryption provides great protection against storage compromise; it provides nothing against overly broad KMS access policies.

**Pitfall 3: Conflating encryption at rest with access control — "It's encrypted, so it's secure."**
The tell: a team encrypts their secret store but grants broad read access at the application layer, assuming encryption makes the access control problem go away.
Fix: encryption at rest and access control are complementary, not substitutes. Encryption at rest protects you if the storage layer is exfiltrated by someone who bypasses your application (e.g., direct database access, backup theft, cloud misconfiguration exposing a bucket). Access control protects you when someone uses your application or API to request secrets they should not have. You need both. Encryption at rest with no access control just means that authorized readers (all of them) can read everything in plaintext, which is no better than no encryption for the access-control threat.

**Pitfall 4: Assuming TLS (encryption in transit) covers the at-rest problem.**
The tell: a team says "our secrets are encrypted" and means "we use HTTPS to fetch them from the secret manager."
Fix: encryption in transit and encryption at rest protect against completely different threats. TLS protects the secret while it is moving over a network — it prevents a network observer from reading the credential as it travels from the secret manager to your application. Encryption at rest protects the secret while it is sitting on a storage medium — it prevents someone who gets physical or logical access to that medium from reading the data. A secret can be encrypted in transit (safe on the wire) but stored plaintext on disk (unsafe at rest), or vice versa. Both matter, and they are independent.

**Pitfall 5: Never rotating the master key because "the data is encrypted."**
The tell: organizations set up envelope encryption, feel secure, and never rotate the master key because rotation feels risky and unnecessary — "everything is ciphertext anyway."
Fix: the purpose of master-key rotation is to limit the window during which a compromised or leaked master key is useful. If your master key has been the same for three years and it was ever exposed — in a log, in a support ticket, in a memory dump taken during an incident — then every secret encrypted under it is potentially compromised. Envelope encryption makes rotation cheap precisely to remove the excuse for not rotating. Schedule it. Automate it. The fact that data keys mean you only re-encrypt a small number of small blobs is the whole point — use that affordance.

**Pitfall 6: Using the same data key for all secrets — "One data key to rule them all."**
The tell: a system generates one data key at startup and uses it to encrypt all secrets, storing that one encrypted data key alongside all of them.
Fix: data key granularity defines your blast radius. If a single data key covers all secrets, then a successful KMS decrypt of that one key exposes everything. Generate data keys at appropriate granularity — per-secret, per-tenant, or per-namespace depending on your threat model. The cost is negligible (generating and storing a small blob), and the benefit is that a compromised data key only affects the secrets it was used to encrypt.

---

## Terms used

- **Encryption at rest** — the practice of storing data on disk or other persistent media as ciphertext rather than plaintext, so that physical or logical access to the storage medium does not directly expose the data.

- **Encryption in transit** — the practice of encrypting data while it moves over a network (typically via TLS), protecting it from interception by a network observer. Distinct from and complementary to encryption at rest.

- **KMS (Key Management Service)** — a dedicated, hardened system whose purpose is to generate, store, and operate on cryptographic keys, with access control and audit logging on every key operation. The defining property is that raw master key material cannot be exported from its boundary.

- **Master key** (also "customer master key," "key-encryption key," "root key") — the top-level cryptographic key in the envelope hierarchy, held inside the KMS boundary. It is used only to encrypt and decrypt data keys, never to encrypt secret data directly. Its raw key bits never leave the KMS.

- **Key-encryption key (KEK)** — a synonym for the master key in the context of envelope encryption; the key whose job is to encrypt other keys rather than data directly.

- **Data key** — a symmetric key (typically AES-256) generated randomly to directly encrypt a specific secret or set of secrets. It exists in plaintext only ephemerally in memory during encrypt and decrypt operations; it is persisted only in its encrypted form (encrypted by the master key).

- **Envelope encryption** — a key management pattern in which a data key encrypts the secret, and a master key in a KMS encrypts the data key. The secret ciphertext and encrypted data key are stored together; neither is useful without the KMS's cooperation to decrypt the data key.

- **Ciphertext** — the output of an encryption operation: the scrambled, unreadable form of data that results from applying an encryption algorithm and key to plaintext. Ciphertext without the corresponding key reveals nothing about the underlying data.

- **Plaintext** — unencrypted data in its original, human-readable or machine-usable form. In the context of secrets, plaintext is the actual credential value (the password, the token, the private key).

- **Decrypt permission** — an authorization granted to a principal (user, service account, role) to request that the KMS perform a decrypt operation using a specific key. This is the access-control layer of envelope encryption; without this permission, an entity cannot turn an encrypted data key back into a plaintext data key.

- **Secret** — any piece of data whose exposure to unauthorized parties would create a security risk: passwords, API keys, tokens, private keys, connection strings, signing keys.

- **Blast radius** — the scope of damage if a specific security control fails or a specific credential is compromised. Envelope encryption with fine-grained data keys limits blast radius: a compromised data key only exposes the secrets it covers.

- **Audit log** — a tamper-evident record of security-relevant events. In the KMS context, every decrypt operation generates an audit log entry recording who requested the decrypt, which key, at what time, from what source.

- **Access control** — the rules governing which principals (identities) are allowed to perform which operations on which resources. In the KMS context, access control determines which services are allowed to call decrypt on which keys.

---

## Going deeper

**Read:** Your cloud provider's documentation on envelope encryption is worth reading in full — AWS has a whitepaper on "AWS Key Management Service Concepts" that traces exactly this three-layer chain for KMS keys. GCP Cloud KMS documentation has a similar "envelope encryption" concept page. Both are accurate, non-marketing technical documents that will reinforce what you just learned with real API shape and real key hierarchy.

**Practice:** Take a secret manager your team already uses (or spin up a local Vault instance with Docker). Store a secret, then use the provider's admin tools to inspect the stored record — find where the encrypted data key lives alongside the secret ciphertext. Then look at the KMS configuration to identify which master key covers it. Draw your organization's actual envelope chain using the diagram template from this lesson. Then answer: if your storage backend were fully exfiltrated, what would an attacker need to do next to get plaintext secrets?

**Practice:** Try exercising a master-key rotation in a non-production environment. Observe whether it touches secret ciphertexts or only re-encrypts data keys. If you can instrument the KMS with CloudTrail or audit logs, watch the volume of decrypt calls during rotation versus normal operation — the difference in volume illustrates exactly why the envelope pattern makes rotation cheap.

**Bridge to Rung 6:** Envelope encryption answers the "stolen ciphertext" threat: even if your storage is compromised, the attacker cannot decrypt without the KMS, and the KMS enforces access control. But who is allowed to ask the KMS for a decrypt? Right now, that permission is probably granted to a service account credential — a stored API key or a long-lived secret that your application uses to authenticate to the KMS. That stored credential is itself a secret, and it is subject to all the risks from Rung 3: it can be committed, leaked, logged, or stolen. Rung 6 cuts this knot entirely by replacing stored credentials with workload identity — IAM roles, service accounts, and managed identities that your platform asserts on your behalf based on where your code is running, not based on a secret it holds. Once you understand that, the decrypt permission in the KMS becomes grantable to an identity rather than a credential, and the last long-lived secret in the chain disappears.
