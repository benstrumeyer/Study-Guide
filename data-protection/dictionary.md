# Data Protection — Dictionary

Every term used across the ten lessons, defined in plain English.

---

- **BYOK / HYOK (bring/hold your own key)**: BYOK lets a customer generate and supply the key-encryption key that a cloud provider's KMS uses to wrap their data, rather than accepting a fully provider-generated key. HYOK goes further — the key never leaves the customer's own key-management infrastructure at all, so the provider can wrap/unwrap but never independently possesses the key.

- **Certificate chain of trust / PKI**: The hierarchy of certificate authorities (root → intermediate → leaf) that lets a client verify a server's certificate is genuine without having met the server before. Public Key Infrastructure (PKI) is the overall system of issuance, signing, validation, and revocation that makes this chain trustworthy.

- **Confidential computing**: A set of technologies that keep data encrypted even while it is being processed in memory, typically by running the computation inside a hardware-isolated enclave so that even the host operating system or cloud provider cannot read it. It targets the "in use" state that traditional encryption at rest and in transit both leave exposed.

- **Crypto-agility**: The property of a system that lets it swap cryptographic algorithms, key sizes, or key material without a ground-up rebuild — for example, migrating off a deprecated algorithm before it's broken. It's an architectural investment made before it's needed, because retrofitting it after an algorithm is compromised is far more expensive.

- **Crypto-period**: The defined span of time a specific key is authorized to remain active for encrypting new data, after which it must be rotated. Setting a crypto-period balances the operational cost of rotation against the risk of prolonged exposure if that key is ever compromised.

- **Crypto-shredding**: A deletion technique where data is rendered permanently unrecoverable by destroying the key that encrypts it, rather than deleting the (possibly replicated, backed-up, or otherwise hard-to-fully-erase) ciphertext itself. It's especially useful for per-tenant or per-user deletion requests when data is commingled in shared storage.

- **Customer-managed key (CMK)**: A key-encryption key that the customer creates, owns, and controls the policy and rotation for within a provider's KMS, as opposed to a provider-managed key the platform generates and rotates on the customer's behalf. CMKs give the customer an independent point of revocation and audit control over their data.

- **Data at rest / in transit / in use**: The three states data can exist in: stored on disk or in a database (at rest), moving across a network (in transit), or loaded into memory and actively being computed on (in use). Each state has a different attacker profile and requires its own control — protecting one says nothing about the others.

- **Data classification**: A scheme (commonly 2–4 tiers, such as public/internal/confidential/restricted) for labeling data by sensitivity, which then determines which protection controls apply to it. Classification is the input that lets an organization apply strong, expensive controls only where they're warranted instead of uniformly everywhere.

- **Data encryption key (DEK)**: The symmetric key that directly encrypts and decrypts the actual data — a record, file, or database column. In envelope encryption, the DEK itself is wrapped (encrypted) by a key-encryption key so it never has to be stored or transmitted in plaintext.

- **Deterministic vs randomized (probabilistic) encryption**: Deterministic encryption always produces the same ciphertext for the same plaintext, which allows equality lookups and indexing but leaks patterns (repeated values are visibly repeated). Randomized encryption produces different ciphertext each time even for identical plaintext, hiding those patterns but breaking most indexing and equality search.

- **Envelope encryption**: A two-layer key pattern where a data-encryption key (DEK) encrypts the actual data, and a separate key-encryption key (KEK), typically held in a KMS, encrypts the DEK. This lets you rotate the KEK or re-key access without re-encrypting the (often much larger) underlying data itself.

- **Field-level encryption**: Encrypting individual data fields (a single column or JSON property) at the application layer before it's written to storage, rather than encrypting the whole storage volume or database transparently. It protects a specific sensitive value even from someone with raw database access, at the cost of losing native query/index support on that field.

- **Forward secrecy**: A property of a key-exchange protocol ensuring that if a long-term private key is compromised in the future, past recorded TLS sessions still cannot be decrypted, because each session used an ephemeral key that was never persisted. Modern TLS (1.3 and well-configured 1.2) provides forward secrecy by default via ephemeral Diffie-Hellman key exchange.

- **Format-preserving encryption**: An encryption technique that produces ciphertext in the same format as the original plaintext (a 16-digit number stays a 16-digit number), so it can slot into legacy systems, schemas, or validation rules that expect a specific shape without breaking them. It's commonly used as the underlying mechanism for vaultless tokenization.

- **Full-disk encryption (FDE)**: Encryption applied to an entire storage volume at the block/disk level, transparent to the applications and database running on top of it. It protects against physical media theft or improper decommissioning but does nothing once the volume is mounted and an application (or attacker with app-level access) reads the data.

- **HSM (hardware security module)**: A dedicated, tamper-resistant hardware device that generates, stores, and performs operations with cryptographic keys without ever exposing the raw key material outside the device. KMS services are frequently backed by HSMs to give the root keys of a key hierarchy the strongest available protection.

- **Homomorphic encryption**: A cryptographic technique that allows computation directly on ciphertext, producing an encrypted result that decrypts to the same answer as if the computation had been done on the plaintext. Fully homomorphic encryption is mathematically real but remains orders of magnitude too slow for most production workloads today, making it more research frontier than practical control for most systems.

- **Key-encryption key (KEK)**: The key that wraps (encrypts) a data-encryption key in an envelope-encryption scheme, usually held and managed inside a KMS or HSM rather than alongside the data it protects. Because the KEK protects keys rather than data directly, rotating it is cheap — you re-wrap DEKs, not re-encrypt the underlying data.

- **Key lifecycle (generate/activate/use/deprecate/archive/destroy)**: The full set of stages a cryptographic key passes through from creation to permanent destruction, each with different allowed operations — for example, a deprecated key may still decrypt old data but must not encrypt new data. Managing this lifecycle deliberately (rather than treating a key as permanent) is what makes rotation and crypto-shredding possible.

- **KMS (Key Management Service)**: A centralized service (cloud-provided or self-hosted) that generates, stores, rotates, and controls access to cryptographic keys, and performs encrypt/decrypt or wrap/unwrap operations without ever exposing raw key material to the calling application. It's the org's authoritative source for key policy, access logging, and rotation.

- **mTLS (mutual TLS)**: An extension of TLS where both sides of a connection present and verify certificates, so the server authenticates the client's identity in addition to the client authenticating the server's. It's the standard pattern for securing service-to-service traffic inside a system, where you can't rely on a username/password login step.

- **Pseudonymization / masking**: Pseudonymization replaces identifying data with a consistent artificial identifier while keeping the mapping recoverable (typically stored separately), reducing direct identifiability without destroying data linkage. Masking (or redaction) instead partially or fully obscures a value for display (e.g., showing only the last four digits of a card number) without necessarily preserving a reversible mapping.

- **Server-side encryption (SSE)**: Encryption applied by an object storage service (like a cloud blob store) to data as it's written and decrypted as it's read, transparent to the client uploading or downloading the object. Like other storage-level controls, it protects against media-level exposure but not against a compromised application or credential that has legitimate read access.

- **Storage-level encryption**: Encryption applied transparently by the storage layer itself (disk, database engine, or object store) to everything it holds, without the application needing to encrypt or decrypt anything explicitly. It's broad and low-effort but coarse — anything with legitimate read access to the storage layer sees plaintext.

- **TLS (Transport Layer Security)**: The cryptographic protocol that encrypts and authenticates data traveling over a network connection, most commonly seen securing HTTPS traffic between a client and server. It provides confidentiality, integrity, and (via the certificate chain) server authentication for data in transit.

- **TLS termination**: The point in a network path where encrypted TLS traffic is decrypted back to plaintext — commonly a load balancer, API gateway, or reverse proxy — after which traffic may continue unencrypted to backend services unless mTLS or another transit control is applied for the remaining hops. Termination points are a common place where organizations assume encryption continues but it silently doesn't.

- **Tokenization**: Replacing a sensitive value with a non-sensitive substitute token that has no exploitable meaning on its own, with the real value held only in a separate, tightly controlled vault (or derivable via a reversible format-preserving scheme). Unlike encryption, which keeps sensitive data present but unreadable, tokenization removes the sensitive data from most of the system's footprint entirely.

- **Transparent data encryption (TDE)**: A database-engine-level feature that encrypts data files, logs, and backups on disk automatically, without requiring any change to queries or application code. Like FDE and SSE, it defends against media theft and improper disk disposal but not against anyone with legitimate database access or a compromised application.

- **Trusted execution environment (TEE)**: A hardware-isolated, encrypted region of a processor's memory (an "enclave") where code and data are protected from inspection or tampering by the host OS, hypervisor, or cloud operator, even with physical access. TEEs are the practical mechanism most confidential-computing offerings use today to achieve encryption in use.

- **Vaulted vs vaultless tokenization**: Vaulted tokenization stores the real value in a secure database (the vault) and issues an unrelated random token that must be looked up to reverse; vaultless tokenization instead derives the token algorithmically (often via format-preserving encryption) so no lookup vault is needed, trading storage and lookup overhead for a cryptographic dependency.
