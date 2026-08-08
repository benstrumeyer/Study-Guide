# Lesson 6 — Identity-Based Access, Not Stored Credentials

> **The secret-zero trap**: every stored credential you use to fetch other credentials is just another secret waiting to leak — the only way out is to stop storing credentials altogether.

**Tier:** Intermediate  ·  **Lesson handle:** A workload identity attached to the running service, a least-privilege policy granting read on exactly one secret, and removal of every stored credential the app used to reach the manager — proving it authenticates with nothing long-lived on disk.

---

## Intuition

Picture a large office building with a badge-access system. Every door has a reader. Every room requires a different clearance level. You, as a visitor, are handed a physical key on your first day — a long-lived credential you carry in your pocket. If you lose that key, anyone who finds it can open every door it was cut to fit, any time of day or night. You have to actively remember to report the loss. Until you do, the building has no idea the key is in the wrong hands.

Now picture a different building. This one issues no keys at all. Instead, it photographs you when you walk in, registers your face with building security, and assigns your identity a clearance level. Every door has a camera. When you approach, the camera checks your face against the registry, confirms your clearance, and unlocks — or doesn't. When your contract ends, security deactivates your identity in one place. Every door in the building immediately stops letting you through. You never had a key to lose.

Your workload — a web server, a Lambda function, a Kubernetes pod — is like an employee in that building. The traditional approach hands it a key: an API key, a client secret, a long-lived token written into a config file or environment variable. That key has to live somewhere, which means it can leak from somewhere. The identity-based approach says: the platform knows this workload. The platform vouches for it. The workload never carries a key — it carries a face.

The "badge the building issues and verifies at every door" is the workload identity: an IAM role, a service account, a Kubernetes service account token, a managed identity. The building is your cloud platform or cluster. The doors are the secret manager, the database, the storage bucket. And the critical insight is that the building's security team — not you — handles rotating the badge credentials. You never see the underlying cryptographic material. You just present who you are, and the platform handles the rest.

---

## What's actually happening

### The secret-zero / bootstrapping problem

Before you can fetch a secret from a secret manager, your code needs some way to authenticate to that manager. In a naive setup, you store a credential — let's call it a manager access key — in an environment variable or a config file. But now you've just moved the problem one level down. That access key is itself a secret. Where did it come from? How did it get onto the server? Who rotates it? What happens when it leaks?

This is the **bootstrapping problem**, also called **secret-zero**: the first credential in the chain always has to come from somewhere. If you store it, you haven't solved the problem — you've just renamed it. You still have a long-lived secret sitting on disk, waiting to be read by anyone who can read that file or that environment variable.

Secret-zero is the "who guards the guards" problem applied to credentials. If Guard A watches Guard B, who watches Guard A? If your vault access key is protected by another key, what protects that key? At some point the chain has to end. The insight of identity-based access is that it can end at the platform itself — and the platform is not a secret you store, it's an authority that knows who you are.

### Workload identity: what it looks like in practice

Different platforms implement workload identity differently, but the underlying concept is the same everywhere: the runtime environment issues a cryptographically verifiable proof of the workload's identity, and that proof is what the workload presents when authenticating to downstream services.

**VM and cloud instances (IAM roles).** When you launch a virtual machine on a cloud platform and attach an IAM role to it, the platform's metadata service exposes a temporary credential endpoint from inside the VM. Your application code calls that endpoint (or a higher-level SDK call that calls it automatically) and receives a short-lived token — typically valid for an hour or less. The cloud platform issued that token. It's signed by the platform's own certificate authority. The secret manager trusts that signature. Your application code never touches a long-lived key; it just calls the metadata endpoint, which the platform controls. The credential that comes back rotates automatically. If the VM is terminated, the role is detached, and no further tokens are issued.

**Serverless (service accounts and execution roles).** A function running on a serverless platform runs under an execution role or service account. The platform injects a credential into the function's execution environment before your code runs. Again, your code doesn't store anything — it inherits the execution context. The lifecycle of that credential is entirely managed by the platform.

**Kubernetes (service account tokens).** A pod in Kubernetes can be associated with a Kubernetes service account. The cluster's token controller injects a projected volume into the pod's filesystem containing a service account token. That token is bound to the pod's lifetime — it expires when the pod does, or on a configurable shorter interval. The secret manager (whether it's Vault, AWS Secrets Manager, or GCP Secret Manager) is configured to trust tokens issued by that cluster's OIDC issuer. The pod presents its token, the manager verifies the signature against the cluster's public keys, and access is granted. No long-lived key was ever stored.

**Managed identities (Azure and similar).** Some platforms give VMs, containers, or PaaS services a "managed identity" — a service principal whose lifecycle is tied to the resource. The platform handles credential issuance and rotation entirely. Your application code asks the local metadata endpoint for a token scoped to the service you need, and it gets one.

The spectrum matters here. At one end, you store a long-lived key and use it directly — maximum exposure, no automatic rotation. One step better: you store a long-lived key, but use it only to obtain a short-lived token, which you then use for actual requests — still has a stored secret, but blast radius is narrower. At the far end: pure platform identity with no stored credential whatsoever. No key file, no environment variable containing a secret, no rotation you're responsible for. The platform handles the full lifecycle.

```python
import boto3

# No access key, no secret, no credentials file passed in — the SDK's
# default credential chain finds the attached instance role or service
# account automatically.
client = boto3.client("secretsmanager")
```

```mermaid
sequenceDiagram
    participant Workload as VM or Pod
    participant Platform as Platform Metadata Endpoint
    participant SM as Secret Manager

    Workload->>Platform: request identity token
    Platform-->>Workload: short-lived signed token
    Workload->>SM: GetSecretValue with token
    SM->>SM: verify token signature and policy
    SM-->>Workload: secret value
    Note over Workload,SM: no long-lived credential ever stored
```

*The workload never holds a key — it presents a platform-issued token, and the manager verifies it.*

### The platform vouches: why this works

The reason identity-based access is actually secure comes down to a question of trust anchors. Your code is running on hardware that the cloud provider controls. That hardware has a Trusted Platform Module or equivalent mechanism that allows the hypervisor to cryptographically attest to what's running on it. When the metadata endpoint issues a token, it's not just generating a random string — it's generating a signed assertion backed by platform-level cryptographic infrastructure. The secret manager validates that signature. If the signature is valid, the issuer (the platform) is vouching: "yes, this request came from a workload we launched with this identity."

Your application code inherits trust from its execution environment rather than proving identity by presenting a secret it knows. The distinction is subtle but important: a secret you know can be copied and used elsewhere. An identity grounded in the execution environment is much harder to exfiltrate, because you'd need to exfiltrate the entire environment, not just a string.

### Least privilege at the policy level

Attaching a workload identity is only half the picture. The identity is meaningless without a policy that says what that identity is allowed to do. And "allowed to do" should be defined as narrowly as possible.

The principle of least privilege applied to workload identities means: this service account may call `GetSecretValue` on exactly this one secret ARN (or path, or resource name). Not all secrets in the project. Not all secrets whose names start with "prod-". Not a wildcard. One secret.

Why does this matter? Because a compromised workload — a server that's been exploited through a web vulnerability, a dependency with a backdoor, an insider threat — can only reach what its identity is permitted to reach. If the policy is scoped to one secret, an attacker who fully owns the running process still can't enumerate other secrets, can't access database credentials for other services, can't read encryption keys for the billing system. The blast radius is contained not by the hope that the workload won't be compromised, but by the architecture of what the workload is allowed to do even if it is.

Policy design is where least privilege most often breaks down in practice. It's tempting to write a policy that grants read access to all secrets in a namespace because it's easier. Resist this. The extra time it takes to list the exact resources pays off in every incident response scenario. Write the policy first, narrow it, then attach the identity to it.

### Why eliminating beats protecting

There's a common mental model that treats security as a layered-protection problem: you have a secret, you encrypt it, you rotate it, you audit access to it, you alert on anomalies, and you respond to leaks. All of that is valuable. But it's all downstream of the fundamental exposure: the secret exists, somewhere, as something a process can read.

Identity-based access takes a different stance. The question is not "how do we protect this credential?" but "can we eliminate this credential entirely?" If there is no long-lived credential stored anywhere — not in an env file, not in a secrets manager entry, not in an encrypted config — then there is nothing to leak. An attacker who gains read access to your filesystem, your environment, your secrets manager — they find a short-lived platform token that expired an hour ago, or they find nothing.

The residual risk is not zero. The workload itself can be compromised and can abuse its identity in real time. But the attack has a much narrower window (the credential it receives is short-lived), a much narrower scope (the policy limits what it can do), and is much more detectable (every call to the secret manager is logged under that identity, and anomalies stand out against a baseline). Compare that to a long-lived key that was copied six months ago and has been quietly used ever since — with no way to distinguish legitimate use from attacker use.

### How this composes with what came before

Lessons 4 and 5 established two pieces of the puzzle. Rung 4 said: use a dedicated secret manager as the authoritative home for secrets, with access control and audit logs. Rung 5 said: the manager protects secrets at rest using envelope encryption — a data key encrypts the secret, a key-encryption key encrypts the data key, and the master key never leaves the KMS.

Rung 6 completes the picture at the authentication layer. The manager and envelope encryption are only as good as the mechanism that controls who can call `Decrypt` on the KMS key and who can call `GetSecretValue` on the manager. If that mechanism is a stored credential, you've traded one problem for another. If that mechanism is a platform workload identity, you've closed the loop: the secret is stored encrypted, decrypted only on authorized requests, and the authorization is verified by the platform against an identity it issued and controls. The app proves who it is without storing anything. There is no secret-zero.

---

## The workflow (copy this)

This is the procedure to migrate a service from a stored credential (an API key, a client secret, a static access key) that it uses to reach a secret manager, to a pure workload identity with no stored credential.

1. **Identify the stored credential.** Find every place the app authenticates to the secret manager using a long-lived key. This is usually one of: an environment variable containing an access key ID and secret, a credentials file on the filesystem, or a hardcoded string in config. List them all.

2. **Identify the correct workload identity primitive for your platform.** On AWS, this is an IAM role attached to the EC2 instance, Lambda execution role, or ECS task role. On GCP, it's a service account attached to the Compute Engine instance, Cloud Run service, or GKE workload identity binding. On Azure, it's a managed identity attached to the VM, App Service, or AKS pod identity. On Kubernetes with Vault, it's a Kubernetes service account with a Vault role binding.

3. **Create (or select) the identity.** Create a dedicated identity for this service — not a shared identity used by multiple services. The identity's name should make it obvious which service it belongs to.

4. **Write the least-privilege policy.** Write a policy that grants exactly the permissions this service needs to read exactly the secrets it reads. Name the resources explicitly. Do not use wildcards. Do not grant write or delete permissions unless the service genuinely needs them. Attach this policy to the identity.

5. **Attach the identity to the running service.** In most cloud environments, this is a single configuration change: attach the IAM role to the instance, assign the service account to the Cloud Run revision, set the task role on the ECS task definition, annotate the Kubernetes service account with the appropriate binding. The platform does the rest.

6. **Update the application code to use ambient credentials.** Most cloud SDKs have a credential provider chain that automatically detects the execution environment and uses the platform identity when no explicit credential is configured. Remove the explicit credential configuration — the access key ID, the secret, the path to the credentials file. If you're using an AWS SDK, the `DefaultCredentialsProvider` will find the instance role automatically. If you're using a GCP client library, Application Default Credentials will find the service account. Let the SDK do this automatically.

7. **Verify that authentication works with nothing stored.** Test the application. Confirm it can reach the secret manager and retrieve the secrets it needs. Confirm there are no long-lived keys in the environment, on the filesystem, or in the application's configuration. The test is: if you searched every environment variable, every config file, every encrypted secret in the manager, you would find no long-lived access key or client secret that the app uses to authenticate to the manager itself.

8. **Delete the old stored credential.** Revoke the old access key or client secret in the identity provider. Do not leave it around "just in case." A revoked credential is not a fallback — it's a liability. Delete it from every place it was stored: environment variable definitions, secrets manager entries, CI/CD variable stores, documentation.

9. **Verify the old credential is truly gone.** Search your codebase, your secrets manager, your CI/CD variable store, and your deployment configuration. Confirm the old credential does not appear anywhere. If you use a secret scanning tool, run it now.

10. **Add a least-privilege review to your deployment checklist.** Going forward, any new service that deploys gets a new dedicated identity with a new least-privilege policy before it ships.

---

## Produce the artifact

The artifact for this lesson is two things: a least-privilege policy sketch (showing the shape of a correctly scoped policy), and a "no stored credential" verification checklist (to confirm the migration is complete).

```
# Least-Privilege Identity Policy (generic shape)
#
# Replace <PLATFORM>, <SERVICE_NAME>, <SECRET_PATH> with real values.
# The key properties: exactly one effect (Allow), exactly the
# minimum actions required, exactly the specific resource(s) needed.
#
# This is a SKETCH — not a copy-paste deployment artifact.
# Your platform's policy syntax will differ.

Policy name: <SERVICE_NAME>-secret-read-only

Effect: Allow
Principal: <PLATFORM_IDENTITY_FOR_SERVICE_NAME>
  # e.g. arn:aws:iam::<account>:role/<SERVICE_NAME>-role
  # e.g. <project>.iam.gserviceaccount.com
  # e.g. system:serviceaccount:<namespace>:<service-account-name>

Actions:
  - secretmanager:GetSecretValue   # or equivalent on your platform
  # Do NOT include:
  #   - secretmanager:ListSecrets      (enumeration)
  #   - secretmanager:PutSecretValue   (write)
  #   - secretmanager:DeleteSecret     (destructive)
  #   - kms:*                          (overbroad)

Resources:
  - <EXACT_ARN_OR_PATH_OF_THE_ONE_SECRET_THIS_SERVICE_READS>
  # e.g. arn:aws:secretsmanager:<region>:<account>:secret:<name>-*
  # Be as specific as possible. Avoid wildcards that match multiple secrets.

Conditions (add as appropriate):
  - SourceVpc or SourceVpce: restrict to calls originating from your VPC
  - RequestedRegion: restrict to expected region
  # Conditions reduce blast radius further when the identity is stolen.
```

```
# No-Stored-Credential Verification Checklist
#
# Run this after completing the workload identity migration.
# Every item should be YES (present/confirmed) or NONE (not present).

[ ] IDENTITY ATTACHED
    - Confirm the IAM role / service account / managed identity is
      attached to the running compute resource (instance, function, pod).
    - Verify using the platform console or CLI, not just application logs.

[ ] POLICY SCOPED
    - Confirm the policy grants access to exactly the secrets this
      service reads — no wildcards that match unintended resources.
    - Confirm no write, delete, or list permissions unless explicitly required.

[ ] APP USES AMBIENT CREDENTIALS
    - Confirm the application code does NOT pass an explicit access key,
      client secret, or credentials file path to the SDK or HTTP client.
    - Confirm the SDK is configured to use default / ambient credentials.
    - Test: application successfully retrieves secrets in staging.

[ ] OLD CREDENTIAL REVOKED
    - The old access key / client secret has been revoked in the
      identity provider (AWS IAM, GCP IAM, Azure AD, etc.).
    - Revocation is confirmed — not just "we stopped using it."

[ ] OLD CREDENTIAL REMOVED FROM ALL STORAGE
    - Not present in any environment variable (local .env, CI/CD variables,
      server environment, container environment definition).
    - Not present in any secrets manager entry.
    - Not present in any config file (checked in or otherwise).
    - Not present in application code or comments.
    - Secret scanning tool shows no match for the old credential pattern.

[ ] AUDIT LOG BASELINE
    - At least one successful GetSecretValue call appears in the audit log
      attributed to the new workload identity (not to the old key).
    - No calls attributed to the old key appear in the audit log after revocation.

[ ] HUMAN ACCESS REVIEWED
    - Developers who previously needed the old credential to run locally
      have been given an equivalent scoped identity or an alternative
      local-development credential (not the old production key).
```

---

## Pitfalls

**Pitfall 1: Over-broad role — "read all secrets"**

The tell: the policy has a wildcard resource like `arn:aws:secretsmanager:*:*:secret:*` or grants access to all secrets in a project, namespace, or path prefix that covers more than this one service's secrets.

Fix: list the exact ARN, path, or resource name of every secret this service actually reads. If the list is long, that's a signal to review whether all of those secrets are genuinely needed by one service, not a justification for a wildcard. Wildcards are an invitation for lateral movement inside a compromised workload.

**Pitfall 2: Leaving the old stored credential around "just in case"**

The tell: the old access key or client secret still exists — it's just no longer referenced in the current config. Maybe it's in an old `.env` file, a disabled CI/CD variable, a comment in the code, or a secrets manager entry that's "no longer used." Perhaps someone reasoned "we'll delete it once we're sure the new approach works."

Fix: revoke and delete immediately, not eventually. "Just in case" preserved credentials have a long history of being found and used — by attackers, by future developers who don't know the context, or by automated tooling that picks up all credentials in scope. The moment the migration is verified, the old credential is gone. If you're nervous, the solution is better rollback procedures, not a lingering key.

**Pitfall 3: Sharing one identity across many services**

The tell: multiple services — perhaps all services in a tier, a namespace, or an environment — are attached to the same IAM role or service account. The policy on that shared identity grants access to all the secrets any of those services needs.

Fix: one service, one identity, one policy. The operational cost of managing more identities is low (it's mostly infrastructure-as-code). The benefit is that a compromised service can only reach its own secrets. When one identity serves five services, a compromised service in the group can read the secrets of all five. Shared identities also make audit logs ambiguous: you can see that the identity made a call, but you can't easily determine which service made it.

**Pitfall 4: Assuming identity means no audit trail needed**

The tell: the team stops reviewing access logs because "we're using workload identities now, so it's fine." Audit logging is treated as a substitute for rotation, not as a complement to identity-based access.

Fix: identity-based access makes the audit trail more useful, not less necessary. Because every call is attributed to a specific named identity, the logs are cleaner and anomalies are more obvious. Set up alerting on unexpected call patterns: calls from a new IP range, calls at unusual hours, calls for secrets the service doesn't normally read, a spike in call volume. The audit log is your detection layer; the identity is your access control layer. You need both.

**Pitfall 5: Forgetting that humans need scoped identities too**

The tell: developers on the team use their personal cloud accounts — which have broad administrative permissions — to test secret access locally, or a shared "dev team" credential is used for all local development. The production service has a scoped workload identity, but developers have far broader access to the same production secrets.

Fix: human access should be governed by the same least-privilege principle as workload access. Developers who need to read a secret for debugging should have a personal identity granted exactly that permission, with MFA enforced, and with access logged. The production workload identity is not a developer credential. And the "dev team admin" account is not a debugging tool — it's an attack surface. Treat human identities as workload identities: least privilege, specific scope, audit everything.

---

## Terms used

- **Workload identity** — The identity assigned by a platform to a running compute resource (a VM, a container, a function, a pod) that allows it to authenticate to other services without presenting a stored credential. The platform issues and rotates the underlying cryptographic material automatically.

- **IAM role** — A named set of permissions in a cloud identity and access management system that can be attached to a compute resource. The resource assumes the role and makes API calls under its permissions. Unlike a user identity, a role has no password — it is assumed by the platform on the resource's behalf.

- **Service account** — A non-human identity used by an application or compute resource, distinct from user accounts. In most cloud platforms, a service account can be granted specific permissions and attached to compute resources so those resources authenticate as the service account.

- **Kubernetes service account** — A namespaced Kubernetes object that represents an identity for processes running inside a pod. The cluster token controller can issue short-lived tokens for service accounts; these tokens can be used with external systems (like Vault or cloud IAM) via OIDC federation.

- **Managed identity** — A form of workload identity on platforms like Azure where the platform fully manages the service principal's lifecycle, including credential rotation. The application code requests tokens from the local metadata endpoint without storing any credential.

- **Instance identity** — The concept that a running instance (VM, container) has a cryptographically verifiable identity issued by the platform, distinct from any application-level credential. The metadata endpoint is the typical access point.

- **Secret-zero** — The bootstrapping problem of identity: the first credential in a chain must come from somewhere, and if it is stored, it is itself a secret that can leak. Identity-based access resolves secret-zero by grounding authentication in the platform rather than in a stored value.

- **Bootstrapping problem** — The circular dependency in credential management where fetching secrets requires a credential, which is itself a secret. Resolved by replacing stored credentials with platform-issued workload identities.

- **Least privilege** — The principle that an identity should be granted only the permissions necessary to perform its specific function — no more. Applied at the policy level: exact resources, exact actions, no wildcards.

- **Access policy** — A document or configuration that defines what actions an identity is allowed to perform on which resources. Policies are the mechanism through which least privilege is enforced.

- **Blast radius** — The scope of damage possible if a secret or identity is compromised. Identity-based access with least-privilege policies minimizes blast radius: a compromised workload can only do what its policy allows.

- **Audit log** — A timestamped, append-only record of every access event — who accessed what, when, from where. With workload identities, every call to the secret manager is attributed to a specific named identity, making anomaly detection straightforward.

- **Credential** — Any secret value used to authenticate: an API key, a client secret, a certificate, a token. Identity-based access eliminates the need to store long-lived credentials by replacing them with short-lived, platform-issued tokens.

- **Token** — A short-lived credential issued by an identity provider in exchange for a verified identity claim. Tokens have an expiry time and are typically scoped to specific services or actions.

- **OIDC (OpenID Connect)** — An identity layer on top of OAuth 2.0 that allows identity providers to issue signed tokens attesting to a workload's identity. Used in Kubernetes service account token projection and in federated identity scenarios to allow a cluster-issued token to be trusted by a cloud IAM system.

- **Rotation** — The process of replacing a credential with a new one while maintaining service continuity. Platform-managed workload identities rotate automatically; the application code never sees the underlying key material.

---

## Going deeper

**Read:** Your cloud platform's documentation on the credential provider chain (AWS), Application Default Credentials (GCP), or Azure Identity libraries. Understanding how the SDK automatically discovers ambient credentials helps you trust the "just remove the explicit credential" step. The underlying mechanism is almost always a metadata endpoint call that returns a short-lived token.

**Practice:** Take an existing service that authenticates to a secret manager (or any cloud API) using a stored credential. Follow the workflow in this lesson step by step. The goal is to reach a state where `grep -r "ACCESS_KEY\|CLIENT_SECRET\|credentials" .` returns nothing that looks like a stored secret, and the service still works.

**Practice:** Write the least-privilege policy for one service you own. Start with the broadest policy that would work (all secrets, all actions), and then narrow it until it covers exactly what the service actually reads, at the exact resource level. Count how many permissions you removed. This exercise calibrates your instinct for what "least privilege" actually means versus what feels like least privilege.

**Practice:** After attaching a workload identity, pull up the audit log for the secret manager and find the call attributed to the identity. Confirm it looks like what you expected: the right identity, the right secret, the right time. Now you know what a legitimate baseline looks like — anomaly detection starts here.

**Bridge to Rung 7:** Workload identity gives you a foundation that makes the next idea natural. Your workload authenticates as itself, with no stored credential. The token the platform issues has a lifetime — maybe an hour. Rung 7 asks: what if that lifetime were minutes? What if, instead of a static secret that you rotate monthly, you had a credential that exists for thirty minutes and then is gone? Vault and similar systems can issue database credentials, cloud tokens, and certificates with extremely short lifetimes — short enough that the overlap window between "credential issued" and "credential expired" is measured in minutes, not months. The blast radius of a leak shrinks proportionally. Identity is the prerequisite: once your workload can authenticate without storing anything, it can request short-lived dynamic secrets from Vault and use them with the same pattern. Rung 7 is the natural next step.
