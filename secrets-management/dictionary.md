# Secrets & Key Management — Keeping Credentials Out of Code — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and ordered roughly alphabetically.

---

- **`/proc`**: A virtual filesystem on Linux that exposes live process information, including the environment variables of every running process, as readable files. On a multi-tenant or compromised host, an attacker with filesystem access can read another process's secrets directly from `/proc/<pid>/environ`.

- **`.env` file**: A plain-text file, conventionally named `.env` and placed at the project root, that holds `KEY=VALUE` pairs for local development. It is loaded into the process environment at startup by libraries such as `dotenv`. It must never be committed to version control.

- **`.env.example`**: A committed, keys-only template of the `.env` file with all values replaced by empty strings or descriptive placeholders. It documents which variables the application needs without exposing any real secrets.

- **`.gitignore`**: A configuration file tracked by Git that tells Git which paths and patterns to exclude from staging and commits. Adding `.env` to `.gitignore` is the minimum step to avoid accidentally committing local secrets.

- **Access control**: The set of rules and mechanisms that determine which identities (users, services, roles) are allowed to perform which operations on which resources. In secret management, access control governs who can read, write, rotate, or delete a given secret.

- **Access policy**: A formal, machine-readable statement of access control rules attached to a resource or identity. AWS IAM policies and HashiCorp Vault policies are examples; they specify the exact actions and paths an identity is permitted.

- **Age**: A modern file-encryption tool designed to be simple and composable. SOPS can use `age` as its encryption backend, encrypting secrets with `age` public keys and decrypting with the corresponding private keys.

- **API key**: A long random string issued by a service that authenticates a caller and authorizes access to that service's API. API keys are secrets; they must be stored and transmitted with the same care as passwords.

- **Audit log**: An append-only, tamper-evident record of every action taken on a system, including who did what and when. Secret managers produce audit logs for every read, write, rotation, and deletion of a secret.

- **Audit trail**: The broader concept of maintaining a traceable record of events; an audit log is the concrete implementation. A good audit trail answers "who accessed this secret, and when?" during an incident investigation.

- **AWS Secrets Manager**: Amazon Web Services' managed secret store. It stores secrets as versioned JSON blobs, encrypts them with AWS KMS, enforces IAM-based access policies, and supports automatic rotation via Lambda functions.

- **Azure Key Vault**: Microsoft Azure's managed service for storing secrets, keys, and certificates. It integrates with Azure Active Directory for identity-based access and supports both software-protected and HSM-backed keys.

- **Bearer token**: An opaque string that grants access to a resource to whoever presents ("bears") it, without requiring additional proof of identity. The name reflects the risk: anyone who obtains the token can use it.

- **Blast radius**: The scope of damage that results if a particular secret is compromised. A single, long-lived, org-wide API key has a large blast radius; a short-lived, service-scoped dynamic credential has a small one.

- **Bootstrap problem**: See *secret-zero problem*.

- **Bootstrapping problem**: See *secret-zero problem*.

- **Break-glass**: An emergency access procedure that grants elevated privileges outside the normal access path, used when the standard mechanism is unavailable. Break-glass access should be logged, time-limited, and audited after the fact.

- **Build argument**: A value passed into a Docker image build with `--build-arg`. Build arguments are baked into the image layer history and are visible via `docker history`; they must never be used to pass secrets into a build.

- **Build-time secret mount**: A Docker BuildKit feature (`--mount=type=secret`) that makes a secret available to a build step as a temporary in-memory mount without writing it into any image layer. It is the correct way to supply secrets during a build.

- **Canary token**: A unique, monitored secret or URL that has no legitimate use — its sole purpose is to trigger an alert if it is ever accessed. Embedding canary tokens in code, configs, and leaked-credential scenarios provides early warning of exfiltration.

- **CI/CD**: Continuous Integration / Continuous Delivery (or Deployment). The automated pipeline that builds, tests, and deploys software. CI/CD systems need secrets to interact with cloud providers, registries, and deployment targets, making them a high-value target for attackers.

- **Ciphertext**: Data that has been transformed by an encryption algorithm into an unreadable form. Ciphertext is safe to store or transmit on untrusted infrastructure; it becomes readable only after decryption with the correct key.

- **Compliance**: Adherence to legal, regulatory, or contractual requirements governing how data and credentials are handled. Standards such as SOC 2, PCI-DSS, and HIPAA require demonstrable secret management practices including access control, audit logs, and rotation.

- **Config**: Configuration data that shapes how an application behaves. The twelve-factor app methodology distinguishes config (which varies per deployment) from code (which does not) and mandates storing config in the environment, never in source.

- **Connection string**: A structured string that bundles all the information needed to connect to a database or other data store — typically host, port, database name, username, and password. Connection strings are secrets because they contain credentials.

- **Core dump**: A file written by the operating system when a process crashes, containing a snapshot of the process's memory at the time of the crash. Core dumps can contain plaintext secrets that were live in memory.

- **Crash dump**: Functionally the same as a core dump; the term is more common in Windows contexts. Like core dumps, crash dumps may capture in-memory secrets and must be protected or disabled in production environments.

- **Data key**: In envelope encryption, the symmetric key generated to encrypt a specific secret or piece of data. The data key itself is then encrypted by the key-encryption key so that it can be stored alongside the ciphertext without being usable on its own.

- **Decrypt permission**: An IAM or policy grant that allows a specific identity to call the KMS decrypt operation. Granting decrypt permission to a workload identity means that workload can use the KMS to unwrap a data key and read an encrypted secret.

- **Disaster recovery**: The plans and procedures for restoring systems and secrets after a catastrophic failure. For secret management, disaster recovery includes backing up root keys, documenting break-glass procedures, and testing that secrets can be recovered without the primary system.

- **Docker inspect**: A Docker CLI command that returns low-level JSON metadata about containers and images, including environment variables passed at runtime. Secrets set as environment variables are visible in `docker inspect` output on any host with Docker socket access.

- **Dynamic secret**: A credential generated on demand by a secret manager for a specific caller, with a short time-to-live and automatic expiry. Dynamic secrets eliminate long-lived credentials entirely; the database password that expires in twenty minutes cannot be stolen for later use.

- **Encryption at rest**: Protecting data by encrypting it while it is stored on disk, in a database, or in object storage. Encryption at rest ensures that physical or logical access to the storage medium does not yield readable secrets.

- **Encryption in transit**: Protecting data by encrypting it while it moves across a network, typically via TLS. Encryption in transit prevents network-level interception of secrets being fetched or transmitted.

- **Envelope encryption**: An encryption pattern where a data key encrypts the actual secret, and a key-encryption key (held in a KMS) encrypts the data key. The secret and the encrypted data key are stored together; the plaintext data key never persists anywhere.

- **Environment variable**: A named string value present in a process's environment, inherited from its parent process. Environment variables are the standard mechanism for passing configuration and secrets into a process without hardcoding them.

- **Error reporter**: A service such as Sentry or Rollbar that captures and stores application exceptions and their context. Error reporters are a common accidental leak vector when exceptions include request objects, stack frames, or log lines that contain secret values.

- **External Secrets**: A Kubernetes operator that reads secrets from an external secret manager (Vault, AWS Secrets Manager, etc.) and creates or updates Kubernetes Secrets objects in the cluster. It keeps the external system as the source of truth and reconciles Kubernetes Secrets automatically.

- **Federated credentials**: An authentication mechanism where a workload proves its identity to an external service using a token issued by a trusted identity provider, rather than a stored secret. OIDC federation between GitHub Actions and AWS is a common example.

- **GCP Secret Manager**: Google Cloud Platform's managed secret store. It stores secrets with versioning and labels, encrypts them with Cloud KMS, and enforces IAM-based access control with full audit logging via Cloud Audit Logs.

- **GitOps**: An operational model where the desired state of infrastructure and applications is declared in Git and an automated system reconciles the live environment to match. GitOps creates tension with secret management because secrets should not be stored as plaintext in Git.

- **HashiCorp Vault**: An open-source, self-hosted secret management platform with a plugin architecture. Vault supports static and dynamic secrets, multiple authentication backends, lease-based access, and detailed audit logging. It can be run on-premises when cloud-managed options are not available.

- **History scanning**: The practice of scanning the full commit history of a Git repository for secrets that were committed in the past and may since have been removed from the working tree. Tools like `trufflehog` and `git-secrets` perform history scanning.

- **IAM role**: An AWS identity that carries a set of permissions and can be assumed by services, EC2 instances, Lambda functions, or other AWS principals. Assigning an IAM role to a workload removes the need for the workload to hold a long-lived access key.

- **Image history**: The record of every layer added to a Docker image during its build, viewable with `docker history`. Build arguments and `RUN` commands that echo secrets leave traces in image history even if those layers appear absent from the final image.

- **Image layer**: A single read-only filesystem snapshot that makes up one step in a Docker image. Secrets written into a layer during a build remain in that layer permanently and are visible to anyone who can pull or inspect the image.

- **Incident runbook**: A step-by-step procedure document that guides responders through a specific incident type. A secrets leak runbook covers the ordered steps: revoke, rotate, audit scope of compromise, notify, and remediate.

- **Instance identity**: A cryptographic proof-of-identity issued by a cloud provider to a compute instance (EC2, GCE, Azure VM) that the instance can present to other services to authenticate itself without holding a static credential.

- **Key custody**: The organizational and technical controls governing who holds copies of cryptographic root keys, how they are stored, and who can access them. Good key custody requires separation of duties and documented, tested recovery procedures.

- **Key-encryption key (KEK)**: In envelope encryption, the key that encrypts the data key. The KEK lives inside a KMS and never leaves it in plaintext. Only the encrypted form of the data key is stored alongside the ciphertext it protects.

- **KMS (Key Management Service)**: A managed service that creates, stores, and operates cryptographic keys in hardware security modules. KMS operations (encrypt, decrypt, sign) happen inside the service; the raw key material is never exposed to callers.

- **Kubernetes service account**: An identity object within Kubernetes that represents a workload rather than a human user. Pods can be bound to a service account, whose token can then be exchanged for credentials from Vault or a cloud IAM system without any hardcoded secret.

- **Leak detection**: The set of practices — secret scanning, canary tokens, anomaly detection — aimed at discovering that a secret has been exposed, ideally before an attacker exploits it.

- **Lease**: In HashiCorp Vault's dynamic secrets model, a time-limited grant that authorizes a caller to use a dynamically generated credential. When the lease expires, Vault can revoke the credential at the source.

- **Lease expiry**: The moment a Vault lease (or similar time-bound grant) reaches its time-to-live and the associated credential is automatically invalidated. Lease expiry is the mechanism that makes dynamic secrets self-cleaning.

- **Least privilege**: The principle that every identity should be granted only the minimum permissions necessary to perform its defined task, and nothing more. Least privilege limits blast radius when a credential is compromised.

- **Managed identity**: The Azure-specific term for a cloud-platform-managed workload identity. A managed identity is an Azure Active Directory identity whose credentials are rotated automatically by the platform; the application never handles the underlying secret.

- **Master key**: The ultimate root of trust in a KMS hierarchy. The master key encrypts key-encryption keys; it lives in hardware (an HSM) and never leaves the KMS in plaintext. Compromise of the master key compromises everything it protects.

- **OIDC (OpenID Connect)**: An identity layer on top of OAuth 2.0 that lets services verify identity claims via signed JWTs issued by a trusted identity provider. In CI/CD contexts, OIDC lets a pipeline job prove its identity to a cloud provider without a stored secret.

- **OIDC federation**: A trust relationship configured between a workload's identity provider (such as GitHub Actions or a Kubernetes cluster) and a target service (such as AWS or GCP). The target trusts tokens issued by the provider, enabling credential-free authentication.

- **Overlap window**: During a two-phase rotation, the period when both the old and the new credential are simultaneously valid. The overlap window gives running workloads time to pick up the new credential before the old one is revoked, enabling zero-downtime rotation.

- **Platform-not-code principle**: The design philosophy that secret management concerns — storage, access control, rotation, auditing — belong in the infrastructure platform, not in application code. Application code should fetch secrets at startup and use them; it should not contain logic for managing secrets.

- **Plaintext**: Data in its original, unencrypted, human- and machine-readable form. Plaintext secrets in source code, logs, or environment variables are the central hazard this guide addresses.

- **Pre-commit hook**: A script that runs automatically before Git records a commit, allowing checks to block the commit if they detect problems. Secret-scanning pre-commit hooks can catch credentials before they enter version-control history.

- **Private key**: The secret half of an asymmetric key pair (RSA, EC, Ed25519). Private keys are used to sign data or decrypt messages encrypted with the corresponding public key. They are among the most sensitive secrets in a system because their exposure can compromise identity, signed artifacts, and encrypted communications simultaneously.

- **Process environment**: The set of key-value pairs that the operating system provides to a running process. Environment variables are the standard mechanism for delivering configuration to processes, but the process environment is readable by child processes and visible in `/proc` on Linux.

- **Process tree**: The hierarchy of parent and child processes on an operating system. A child process inherits its parent's environment variables; this means secrets in an environment variable are accessible to every subprocess spawned by the application.

- **Public-key encryption**: Encryption using an asymmetric key pair where data is encrypted with the public key and can only be decrypted with the corresponding private key. Sealed Secrets and SOPS use public-key encryption to allow secrets to be encrypted by anyone but decrypted only by the holder of the private key.

- **Push protection**: A GitHub feature that scans commits as they are pushed to a remote repository and blocks the push if recognized secret patterns are detected. Push protection catches secrets that pre-commit hooks miss (e.g., when a developer bypasses local hooks).

- **Reconciliation**: The process by which a GitOps operator compares the desired state declared in a repository with the actual state of the live system and makes changes to eliminate differences. External Secrets uses reconciliation to keep Kubernetes Secrets in sync with an external secret manager.

- **Registry**: A service that stores and distributes container images (Docker Hub, Amazon ECR, Google Artifact Registry). Images pushed to a registry carry all their layers, including any layers that contain accidentally baked-in secrets.

- **Revocation**: The act of immediately invalidating a credential so it can no longer be used, regardless of its scheduled expiry. Revocation is the first action in any secret-leak response.

- **Revoke**: To invalidate a credential, token, or key before its natural expiry. Revoking a compromised credential limits the window during which an attacker can exploit it.

- **Root-key custody**: The policies and controls governing the storage, access, and recovery of the master keys at the root of a cryptographic hierarchy. Root-key custody typically requires hardware security modules, split knowledge (Shamir secret sharing or multi-person authorization), and documented recovery drills.

- **Rotate-then-retire**: The two-phase rotation pattern: issue the new credential, deploy it to all consumers, then revoke the old credential after a brief overlap window. This ordering ensures no consumer is broken before the new credential is available.

- **Rotation**: The process of replacing an existing credential with a new one. Regular rotation limits the usable lifetime of any given credential; immediate rotation after a suspected compromise is the primary incident-response action.

- **Rotated-static secret**: A secret that is long-lived but replaced on a schedule (e.g., a database password rotated every 30 days). Rotated-static secrets reduce risk compared to never-rotated credentials but still exist as long-lived secrets during their lifetime.

- **Runtime injection**: The practice of delivering secrets to a running process or container at startup time rather than baking them into the image. Runtime injection keeps secrets out of image layers and allows credentials to change between deployments without rebuilding images.

- **Sealed Secrets**: A Kubernetes operator from Bitnami that allows secrets to be stored encrypted in Git. A `SealedSecret` resource is encrypted with the sealing controller's public key; only the controller running in the cluster holds the private key and can decrypt it.

- **Sealing controller**: The Kubernetes controller component of the Sealed Secrets system. It holds the cluster's private key, watches for `SealedSecret` resources, decrypts them, and creates the corresponding Kubernetes `Secret` objects.

- **Secret**: Any piece of information that grants access to a system or resource and whose exposure to unauthorized parties would cause harm. Passwords, API keys, private keys, and connection strings are all secrets.

- **Secret manager**: A dedicated service for storing, versioning, auditing, and controlling access to secrets. Secret managers replace ad-hoc secret storage (env vars, config files, spreadsheets) with a system that provides access control, audit logs, and rotation support.

- **Secret scanning**: Automated detection of secrets — using pattern matching against known formats for API keys, tokens, and private keys — in source code, commit history, CI logs, or other text. Tools include `trufflehog`, `gitleaks`, GitHub's built-in secret scanning, and `detect-secrets`.

- **Secret sprawl**: The condition where secrets proliferate across many locations — developer laptops, CI systems, Slack messages, spreadsheets, multiple config files — with no central inventory or control. Secret sprawl makes rotation and revocation difficult and leak detection nearly impossible.

- **Secret versioning**: The ability of a secret manager to store multiple historical versions of a secret alongside the current one. Versioning enables rollback if a rotation causes problems and supports audit trails showing what value a secret held at any point in time.

- **Secret-zero problem**: The bootstrapping paradox of secret management: to fetch a secret from a secret manager, the workload needs some initial credential — but that initial credential is itself a secret that must be secured. Identity-based authentication (workload identities) solves this by replacing the stored bootstrap secret with a platform-issued identity assertion.

- **Separation of duties**: The principle that no single person or system should have unchecked authority over an entire sensitive process. In secret management, separation of duties means the engineer who writes code cannot also approve access to production secrets, and the engineer who holds root keys cannot also deploy applications unilaterally.

- **Service account**: A non-human identity representing an application or service, used to authenticate to other services. In Google Cloud, a service account is a principal in IAM; in Kubernetes, it is a cluster-scoped identity object.

- **Signing key**: A private key used to produce cryptographic signatures that prove authenticity and integrity. Signing keys used for code signing, JWT issuance, or webhook verification are secrets; their compromise allows forgery of signed artifacts.

- **SOPS (Secrets OPerationS)**: An open-source tool from Mozilla that encrypts selected fields within YAML, JSON, ENV, and INI files while leaving keys and structure in plaintext. SOPS-encrypted files can be committed to Git; only holders of the decryption key (KMS, age, PGP) can read the values.

- **Source of truth**: The authoritative, canonical location for a piece of data. In secret management, a secret manager (not application config files or developer laptops) should be the single source of truth for every production secret.

- **Token**: A short-lived, scoped credential issued by an authentication system to represent an authenticated session or identity. Tokens are preferable to long-lived credentials because they can be scoped narrowly and expire automatically.

- **Twelve-factor**: A methodology for building software-as-a-service apps, originally documented at 12factor.net. Factor III ("Config") states that configuration — including credentials — must be stored in the environment and never in code.

- **Two-phase rotation**: A rotation strategy with an explicit overlap window: phase one issues the new credential and deploys it alongside the old; phase two retires the old credential after all consumers have migrated. The two-phase approach enables zero-downtime rotation.

- **Version-control history**: The complete, append-only record of every change committed to a repository, including files that have since been deleted or modified. A secret committed to a repository remains in its history indefinitely and is retrievable even after it has been removed from the working tree.

- **Workload identity**: A platform-managed identity assigned to a compute workload (a VM, container, Lambda function, CI job) rather than a human user. Workload identities allow services to authenticate to each other using platform-issued assertions instead of stored credentials.
