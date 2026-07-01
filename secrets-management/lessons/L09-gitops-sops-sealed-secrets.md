# Secrets in GitOps: SOPS, Sealed Secrets, and Encrypted-in-Repo

> **The binder problem**: GitOps wants your entire system state declared in one git repository — but you cannot tape the house keys into a binder you hand to strangers.

**Tier:** Expert  ·  **Lesson handle:** A deployment manifest with a plaintext secret converted using two of the three patterns (SOPS-encrypted values + an External Secrets manifest), plus a written comparison of their key-custody and disaster-recovery tradeoffs.

---

## Intuition

Imagine you are an architect who designs houses and hands the complete blueprint to a construction crew. GitOps is exactly this: a git repository holds the full desired state of your infrastructure, and a reconciliation controller (ArgoCD, Flux, and similar tools) continuously reads that repository and drives the live cluster toward whatever the repository says. If the repo says three replicas, the cluster converges to three replicas. If the repo says a ConfigMap with a database host, the cluster gets that ConfigMap. The system is elegant because the repo is the single source of truth, every change is reviewed via pull request, and history is auditable forever.

But here is the unavoidable tension: your application also needs secrets — database passwords, API keys, private certificates — and those are part of the desired state too. A naive engineer might put them straight into the manifest, commit the file, and let the controller apply it. The repo becomes the source of truth for everything, secrets included. This is precisely the catastrophe Rung 1 named: version-control history is permanent and source travels. Even in a private repo, a contractor gets access, a token leaks, a repo is inadvertently made public for thirty seconds. The credential is now out in the world forever, because git history does not forget.

So the problem is sharp: GitOps demands everything in git, and security demands no plaintext secrets in git. You cannot have both — unless you are deliberate about which of three distinct strategies you are choosing.

Think of three different ways to handle the keys to a house whose blueprints are in a public binder:

**SOPS** is like a document with the sensitive lines redacted in a way that only authorized parties can unredact. The binder is public. Anyone can read the floorplan, see the window dimensions, check the electrical layout. But the line that says "alarm code: 4821" appears in the binder as "alarm code: AQICAHi...==" — encrypted ciphertext. The structure of the document is fully readable; only the sensitive values are obscured. If you hold the right key (backed by a KMS or an age private key), you can decrypt those values in-place and get the real document back.

**Sealed Secrets** is like a mailbox with a public slot. Anyone — a developer, a CI pipeline, an external contributor — can drop a sealed envelope into the mailbox. The envelope is locked with a padlock whose combination only the homeowner (the in-cluster controller) knows. You can hand someone a sealed envelope and tell them to drop it in the mailbox, and there is no risk: they cannot open it. The cluster, and only the cluster, holds the private key that decrypts those envelopes. The sealed ciphertext is what lives in git. It is committable, reviewable, and useless to anyone without the cluster's private key.

**External Secrets** is like a binder that is completely key-free. The blueprint says "the alarm code lives in the safe-deposit box at First National Bank, drawer 17." At move-in time, a trusted agent goes to the bank, retrieves the code, and programs the alarm. The binder never contained the code. Git never contained the secret. The manifest in git is a reference — a pointer to a real secret manager (Vault, AWS Secrets Manager, GCP Secret Manager) — and an in-cluster controller fetches the real value at runtime and materializes it as a Kubernetes Secret.

These are not three implementations of the same idea. They are three fundamentally different custody models, with different recovery profiles, different trust assumptions, and different operational tradeoffs. Choosing among them is an architectural decision, not a configuration detail.

---

## What's actually happening

### The tension: GitOps reconciles desired state from git; rule one says no plaintext secrets in git

A GitOps controller watches a branch. When a commit lands, the controller diffs the cluster's current state against the declared state in git and applies the delta. This is powerful: you get a full audit log of every change, rollback is a git revert, and your entire system is reproducible from the repository.

The problem is that a Kubernetes `Secret` resource is, in its native form, just a YAML document:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  password: c3VwZXJzZWNyZXQ=   # base64, not encryption
```

That `c3VwZXJzZWNyZXQ=` is `supersecret` in base64. Base64 is encoding, not encryption. Anyone who reads the file can decode it in seconds. Committing this YAML to git is identical to committing the plaintext password. It will live in git history forever, cloneable by anyone with repo access now or in the future.

Every GitOps team eventually hits this wall. The three patterns below are the established answers, each resolving the tension differently.

---

### SOPS: encrypt only the values, keep the structure readable

SOPS (Secrets OPerationS, maintained by Mozilla) takes a different philosophical stance from "encrypt the whole file." It encrypts only the values in a structured document — YAML, JSON, ENV, INI, or binary — while leaving the keys readable. The result looks like this:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials   # plaintext — not sensitive
type: Opaque
data:
  password: ENC[AES256_GCM,data:abc123...,iv:XYZ...,tag:AAA...,type:str]
sops:
  kms:
    - arn: arn:aws:kms:us-east-1:123456789:key/mrk-abc...
      created_at: "2024-01-15T10:00:00Z"
      enc: AQICAHi...
  lastmodified: "2024-01-15T10:00:00Z"
  mac: ENC[AES256_GCM,data:...]
  version: 3.8.1
```

Several things to notice:

- The key `password` is visible. You can read the manifest structure, understand what secrets exist by name, and review metadata changes in pull requests — without ever seeing a value.
- The value is a structured ciphertext block. SOPS uses envelope encryption: a data key encrypts the value, and a key-encryption key (held by your KMS or age key) encrypts the data key. The `sops` block at the bottom stores the encrypted data key and metadata.
- Git diffs are meaningful. If someone rotates the password, the diff shows that `password` changed — even though you cannot read the new value. You can still review who changed what and when.

**Backing key options:** SOPS supports AWS KMS, GCP KMS, Azure Key Vault, age (a modern, simple file-based key format that supersedes PGP for this use case), and PGP. In a Kubernetes GitOps workflow, the most common setups are KMS (where the cluster's workload identity is granted decrypt permission, so no credential is needed at runtime) or age (where the private key is stored as a cluster secret, typically bootstrapped once manually or via a sealed secret).

**How decryption happens at deploy time:** Flux has native SOPS support. When the controller sees a SOPS-encrypted manifest, it calls the SOPS library with whatever key source the controller has access to (typically an IAM role via workload identity for KMS, or an age key stored as a Kubernetes Secret) and decrypts the values before applying. The plaintext never touches git. ArgoCD supports SOPS via a plugin (the `argocd-vault-plugin` or a custom config management plugin).

**The critical rule:** the private key — whether an age private key or KMS access — must never be committed to the repository. The whole model breaks if the key is in git alongside the ciphertext.

---

### Sealed Secrets: public-key encrypt into committable ciphertext, cluster decrypts at apply time

Sealed Secrets (from Bitnami, now widely adopted) works on a different principle. It uses asymmetric cryptography: anyone can encrypt using the cluster's public key, but only the cluster's sealing controller (which holds the private key) can decrypt.

The workflow is:

1. You install the Sealed Secrets controller in your cluster. It generates a key pair on startup and stores the private key inside the cluster.
2. You fetch the cluster's public key using the `kubeseal` CLI: `kubeseal --fetch-cert > pub-cert.pem`.
3. You take a plaintext Kubernetes `Secret` manifest and seal it: `kubeseal --cert pub-cert.pem < secret.yaml > sealed-secret.yaml`.
4. The output is a `SealedSecret` custom resource — a new Kubernetes resource type that the Sealed Secrets controller understands.
5. You commit `sealed-secret.yaml` to git. It is safe to commit because it is ciphertext. The controller is the only entity that can decrypt it.
6. The GitOps controller applies the `SealedSecret` to the cluster. The Sealed Secrets controller watches for `SealedSecret` resources, decrypts them using its private key, and creates or updates the corresponding Kubernetes `Secret` in the cluster.

The SealedSecret in git looks like:

```yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: db-credentials
  namespace: production
spec:
  encryptedData:
    password: AgBy3i4OJSWK+PiTySYZZA9rO43cGDEq...
  template:
    metadata:
      name: db-credentials
      namespace: production
    type: Opaque
```

**Scoping:** Sealed Secrets are scoped by default to a specific namespace and name. This is intentional: a `SealedSecret` intended for the `production` namespace cannot be replayed into the `staging` namespace by an attacker who gets read access to git. The ciphertext is bound to the destination at sealing time.

**The key-custody reality:** The sealing controller's private key is the single point of recovery. If you lose the cluster and you have not backed up the controller's private key, every SealedSecret in your repository becomes permanently unrecoverable ciphertext. You would need to re-seal everything from the original plaintext values — which you presumably have somewhere, but now your recovery process is manual, error-prone, and potentially undocumented. The controller key should be exported, encrypted, and stored in a separate system (a real secret manager, a HSM, a locked offline backup) as part of cluster bootstrap.

The controller key can be rotated, but this requires re-sealing all existing SealedSecrets with the new key. There is a grace period during which both old and new keys are valid, but this is an operational burden.

---

### External Secrets: nothing secret in git, cluster fetches from a real manager at runtime

External Secrets Operator (ESO) takes the cleanest philosophical position: the git repository contains no secret values at all, not even encrypted ones. Instead, manifests describe where to find secrets and how to map them into Kubernetes Secrets. An in-cluster controller does the actual fetching at runtime.

An ExternalSecret manifest looks like:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-credentials        # the Kubernetes Secret to create/update
    creationPolicy: Owner
  data:
    - secretKey: password       # key in the resulting K8s Secret
      remoteRef:
        key: prod/db/credentials   # path in AWS Secrets Manager
        property: password          # field within the secret
```

The manifest tells the cluster: "Go to the `aws-secrets-manager` store, look up the path `prod/db/credentials`, get the field `password`, and put it in a Kubernetes Secret named `db-credentials` under key `password`. Refresh it every hour."

Nothing sensitive is in this manifest. The actual value lives in AWS Secrets Manager (or Vault, or GCP Secret Manager — ESO supports all major providers). The cluster's workload identity gives the controller permission to read from that store. This is the identity-based access model from Rung 6 applied to the GitOps secret problem.

**The runtime dependency:** ESO reintroduces a dependency that the encrypted-in-git approaches eliminate. At apply time, the cluster must be able to reach the secret manager. If the secret manager is unavailable — network partition, misconfigured IAM, regional outage — the ExternalSecret will fail to sync and the Kubernetes Secret may be stale or absent. This is a real operational risk that needs to be accounted for in your availability model.

ESO mitigates this somewhat: it caches the last-fetched value as a Kubernetes Secret, so a short-term manager outage does not immediately break running pods (they already have the Secret). But a fresh cluster bootstrapping from scratch, or a new deployment, will fail if the manager is unreachable.

**The bootstrap question:** If ESO needs credentials to talk to the secret manager, where do those credentials come from? The answer is workload identity: if your cluster is on AWS (EKS), the controller uses IRSA (IAM Roles for Service Accounts) to authenticate to AWS Secrets Manager without any stored credential. If you are not on a cloud with workload identity, you need to bootstrap the ESO controller credentials somehow — often using a Sealed Secret for the initial credential, which is a common hybrid approach.

---

### Custody and recovery tradeoffs

The three patterns have meaningfully different custody and disaster-recovery profiles. Understanding these is the core of the architectural decision.

**SOPS custody:** The keys that protect your secrets are your KMS keys (or age private keys). For KMS-backed SOPS, recovery is as resilient as your KMS. AWS KMS keys can be backed up by enabling multi-region keys; GCP KMS keys are regionally durable. If you lose a cluster completely, you can build a new cluster, give it the same KMS permissions, and decrypt every manifest in git immediately — no additional recovery step. For age-backed SOPS, the age private key must be backed up securely. Loss of the age key means loss of access to every SOPS-encrypted value in git — you must re-encrypt everything with a new key.

SOPS works well in multi-cluster scenarios: you can encrypt with multiple KMS keys simultaneously (one per cluster, one for break-glass access), and each cluster can decrypt only its own values. Different clusters can share a repository with different encryption keys per namespace or per cluster.

**Sealed Secrets custody:** The sealing controller's private key is cluster-bound. A SealedSecret encrypted for cluster A cannot be decrypted by cluster B. This is good for isolation but terrible for multi-cluster workflows and for disaster recovery. If you provision a second cluster for failover and want the same secrets, you must either export the controller key from the primary cluster and import it into the secondary (making them share a key, defeating isolation) or re-seal every secret for each cluster separately (manual burden). Key backup is not optional; it is a critical operational requirement that teams routinely neglect until disaster strikes.

**External Secrets custody:** There is no key to lose in git. The custody question is entirely about the secret manager and the workload identity configuration. Recovery means: provision a new cluster with the right IAM bindings, install ESO, and apply the manifests. ESO will re-fetch all secrets from the manager automatically. This is the cleanest DR story. The downside is that the secret manager is a hard runtime dependency, and its access control configuration (IAM policies, Vault policies) must be maintained separately from the git repo.

---

### The spectrum: where each pattern sits

It helps to think of this as a spectrum of how much sensitive material lives in git:

```
Plaintext in git         Encrypted in git         Nothing in git
      (never)            SOPS / Sealed Secrets     External Secrets
         |                       |                       |
  Full exposure         Structure visible,         Zero exposure,
  to anyone with        values ciphertext          full runtime dep
  repo access           (diffs meaningful)         on secret manager
```

Encrypted-in-git approaches accept that an attacker with git access can see the ciphertext. This is not zero-risk: a weak or leaked key turns ciphertext back into plaintext. But for most threat models, the ciphertext in git is not the attack vector — the key is. Protecting the key is the whole game.

External Secrets accepts that git is genuinely clean but adds an operational dependency. This is the right choice when your secret manager is already your authoritative store and you are committed to identity-based access as your primary model.

---

### Choosing deliberately by threat model, recovery needs, and operational maturity

There is no universally correct choice. The right pattern depends on:

**Threat model:** Who might get read access to your repository? External contributors on an open-source project face a different threat model than a single-tenant internal cluster. For high-sensitivity environments with broad repo access, External Secrets' no-ciphertext-in-git stance is cleanest. For single-team closed repos, SOPS encrypted with a KMS key is often sufficient.

**Multi-cluster complexity:** If you run many clusters that share a repository (a common GitOps pattern), Sealed Secrets' cluster-bound keys become painful. SOPS with per-cluster KMS keys, or External Secrets with per-cluster IAM policies, scales better.

**Operational maturity around secret managers:** External Secrets is only a good choice if you already operate a reliable secret manager. If your team has never used Vault or AWS Secrets Manager and has no runbooks for it, adding ESO alongside a secret manager you are not confident in adds two failure modes instead of one.

**Disaster recovery requirements:** If rapid cluster rebuild from git alone (without operational access to a secret manager) is a requirement — for instance, in air-gapped or disconnected environments — then encrypted-in-git (SOPS or Sealed Secrets) is necessary. External Secrets cannot bootstrap a cluster that cannot reach the manager.

**Key rotation burden:** With SOPS on KMS, key rotation is handled by the KMS; you do not need to re-encrypt the manifests (the KMS manages the key hierarchy). With Sealed Secrets, rotating the controller key requires re-sealing every manifest — a significant operational event. With External Secrets, rotation happens entirely in the secret manager and ESO picks up new values on the next refresh; git is uninvolved.

Many mature teams run a hybrid: Sealed Secrets or SOPS for the ESO controller's own credentials (the bootstrap credential), and External Secrets for everything else. This keeps the steady-state clean while acknowledging the bootstrapping problem honestly.

---

## The workflow (copy this)

This workflow takes a plaintext Secret manifest and implements two patterns: SOPS encryption and an External Secrets equivalent.

**Step 1: Start with the plaintext manifest**

```yaml
# secret-plaintext.yaml — NEVER commit this
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: production
type: Opaque
stringData:
  password: "supersecretpassword"
  username: "app_user"
```

Add this file to `.gitignore` immediately. It should never appear in git.

**Step 2: Implement Pattern A — SOPS with age**

Generate an age key pair (one-time setup per operator or cluster):

```bash
age-keygen -o age-key.txt
# age-key.txt contains:
# Public key: age1abc...
# AGE-SECRET-KEY-1XYZ...

# Store the private key securely — NOT in git
# Typically: create a K8s Secret in the cluster for Flux to use
# kubectl create secret generic sops-age \
#   --namespace=flux-system \
#   --from-file=age.agekey=age-key.txt
```

Create a `.sops.yaml` file at the repo root (this IS committed — it contains only public keys):

```yaml
# .sops.yaml
creation_rules:
  - path_regex: .*/secrets/.*\.yaml$
    age: age1abc...xyz   # the public key from age-keygen
```

Encrypt the manifest:

```bash
sops --encrypt secret-plaintext.yaml > secrets/db-credentials.enc.yaml
```

Inspect the result — notice keys are readable, only values are encrypted:

```yaml
# secrets/db-credentials.enc.yaml — safe to commit
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
  namespace: production
type: Opaque
stringData:
  password: ENC[AES256_GCM,data:...,type:str]
  username: ENC[AES256_GCM,data:...,type:str]
sops:
  age:
    - recipient: age1abc...xyz
      enc: |
        -----BEGIN AGE ENCRYPTED FILE-----
        ...
        -----END AGE ENCRYPTED FILE-----
  lastmodified: "2024-01-15T10:00:00Z"
  mac: ENC[AES256_GCM,data:...,type:str]
  version: 3.8.1
```

Configure Flux to decrypt with the age key:

```yaml
# flux-kustomization.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: production-secrets
  namespace: flux-system
spec:
  interval: 10m
  path: ./secrets
  prune: true
  sourceRef:
    kind: GitRepository
    name: flux-system
  decryption:
    provider: sops
    secretRef:
      name: sops-age   # the K8s Secret holding the age private key
```

**Step 3: Implement Pattern B — External Secrets**

First ensure the cluster has access to your secret manager. For AWS, this means the ESO controller's service account has an IAM role with permission to call `secretsmanager:GetSecretValue` on the relevant paths.

Create a `ClusterSecretStore` (one per cluster, cluster-scoped):

```yaml
# cluster-secret-store.yaml — safe to commit, no secrets
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: aws-secrets-manager
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets
            namespace: external-secrets
```

Create the ExternalSecret manifest that replaces the raw Secret:

```yaml
# externalsecrets/db-credentials.yaml — safe to commit, no secrets
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-credentials
    creationPolicy: Owner
  data:
    - secretKey: password
      remoteRef:
        key: prod/db/credentials
        property: password
    - secretKey: username
      remoteRef:
        key: prod/db/credentials
        property: username
```

Commit both to git. No sensitive values appear anywhere in the repository.

**Step 4: Verify both patterns**

For SOPS: confirm that the encrypted file in git cannot be decoded without the age private key. On a fresh machine without the key, `sops --decrypt secrets/db-credentials.enc.yaml` should fail. On the cluster, verify the Secret was created: `kubectl get secret db-credentials -n production`.

For External Secrets: verify the ExternalSecret status: `kubectl describe externalsecret db-credentials -n production`. Check the status conditions for `SecretSynced: True`. Verify the resulting Secret: `kubectl get secret db-credentials -n production`.

**Step 5: Document custody and DR for each pattern**

Write a short runbook entry for each (see artifact below).

---

## Produce the artifact

A comparison table plus DR runbook entries for the two patterns you implemented:

```markdown
## Pattern Comparison: SOPS vs External Secrets

| Dimension              | SOPS (age-backed)                              | External Secrets                                 | Sealed Secrets (reference)                      |
|------------------------|------------------------------------------------|--------------------------------------------------|-------------------------------------------------|
| What lives in git      | Encrypted ciphertext (structure readable)      | Pointer manifests only — zero secret content     | Sealed ciphertext (opaque blob)                 |
| Who holds the key      | age private key (stored as cluster Secret)     | Secret manager + workload identity (IAM role)    | Sealing controller (in-cluster private key)     |
| Key type               | Symmetric (envelope via age/KMS)               | No key in git; IAM is the access control         | Asymmetric (public key to encrypt, private to decrypt) |
| Diffs meaningful?      | Yes — keys visible, only values change         | Yes — manifest changes are structural            | No — entire blob changes on any update          |
| Multi-cluster support  | Good — encrypt with multiple recipients        | Good — per-cluster IAM policies                  | Poor — keys are cluster-bound by default        |
| Runtime dependency     | No — decrypted at apply time from in-cluster key | Yes — secret manager must be reachable          | No — decrypted at apply time from in-cluster key|
| DR: lose the cluster   | Rebuild cluster, restore age key, all secrets recoverable | Rebuild cluster, restore IAM bindings, ESO re-fetches | Rebuild cluster, MUST restore controller private key |
| DR: lose the key       | Re-encrypt all SOPS files with new key (manual) | N/A — key is IAM; rotate IAM, no git changes    | Re-seal all SealedSecrets with new controller key |
| Bootstrap complexity   | Low — age key as one K8s Secret                | Medium — workload identity setup required        | Low — controller auto-generates key             |
| Rotation workflow      | Re-encrypt SOPS files with new key             | Rotate in secret manager; ESO picks up on refresh | Rotate controller key; re-seal all manifests   |
| Air-gapped / offline   | Yes — no external calls at apply time          | No — requires network access to secret manager  | Yes — no external calls at apply time           |
| Recommended when       | You want encrypted-in-git with meaningful diffs and KMS/age | You already run a secret manager and want git fully clean | Simple single-cluster, team owns key backup |

## DR Runbook Entries

### SOPS (age-backed) — Disaster Recovery

**Scenario: Complete cluster loss, rebuilding from git.**

1. Provision new cluster.
2. Retrieve the age private key from your secure backup (offline storage, separate secret manager, HSM).
3. Create the `sops-age` Kubernetes Secret in `flux-system` namespace:
   `kubectl create secret generic sops-age --namespace=flux-system --from-file=age.agekey=<path-to-key>`
4. Install Flux and point it at the repository. Flux's SOPS decryption configuration is already in the Kustomization manifest in git.
5. Flux will decrypt all SOPS-encrypted manifests and apply them. All Secrets are restored.

**Scenario: age private key compromised.**

1. Generate a new age key pair.
2. Re-encrypt every SOPS-encrypted file in the repository using the new public key.
3. Rotate the `sops-age` cluster Secret to the new private key.
4. Revoke or delete the old key.
5. Audit git history — the old ciphertext is still there, but without the old private key it is inaccessible. If you believe the old key was exfiltrated, treat every secret it protected as compromised and rotate them.

### External Secrets — Disaster Recovery

**Scenario: Complete cluster loss, rebuilding from git.**

1. Provision new cluster.
2. Ensure the new cluster's node identity / service account has the required IAM permissions to the secret manager. This is infrastructure-as-code (Terraform / CloudFormation) that should itself live in git.
3. Install External Secrets Operator.
4. Apply the git manifests (ClusterSecretStore + ExternalSecret resources). ESO will immediately begin fetching values from the secret manager.
5. All Secrets are restored within one refresh interval.

**Scenario: Secret manager temporarily unreachable.**

- Running pods: unaffected, they already hold the Kubernetes Secret in memory/mounted volumes.
- New deployments: will fail to start if the Secret does not exist yet (first-time deployments).
- Mitigation: set `refreshInterval` conservatively so cached values stay reasonably fresh; monitor ExternalSecret status conditions in your alerting stack.
```

---

## Pitfalls

**Pitfall 1: Committing the SOPS or age private key**
The entire SOPS security model rests on the private key never entering git. The ciphertext in git is useless without the key — unless the key is also in git, at which point every encrypted value is trivially recoverable.
*The tell:* `git log --all -- age-key.txt` or `git log --all -- .sops-private-key.txt` returns results. The key is in git history.
*Fix:* Add private key files to `.gitignore` before any work begins. If a key has been committed, treat every secret encrypted with it as compromised: rotate all values immediately, then purge the key from git history using a history-rewriting tool. Rekeying does not undo the exposure — assume the key was seen.

**Pitfall 2: No backup of the Sealed Secrets controller key**
The Sealed Secrets controller auto-generates a key pair on first startup and stores it as a Kubernetes Secret inside the cluster. If the cluster is destroyed and no one exported and backed up the controller key, every SealedSecret in the git repository becomes permanently unrecoverable ciphertext. The only path forward is to find the original plaintext values, re-seal everything with a new controller key, and recommit. On a large repository with hundreds of sealed secrets, this is a painful multi-hour incident.
*The tell:* The onboarding runbook for new clusters has no step that says "export and back up the controller key."
*Fix:* On every new cluster, immediately after installing the Sealed Secrets controller, export the private key: `kubectl get secret -n kube-system -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-key-backup.yaml`. Store this file in a separate secure location (not in git). Automate this as part of your cluster bootstrap process.

**Pitfall 3: Encrypting keys and values so diffs are useless**
One of SOPS's main advantages over "encrypt the whole file" approaches is that diffs remain meaningful. If you misconfigure SOPS to encrypt everything — including keys, metadata, and non-sensitive structure — you lose this benefit entirely. A diff of a "change the database host" commit will look like a wall of changed ciphertext, indistinguishable from a "change the password" commit.
*The tell:* A pull request diff of a SOPS-encrypted file shows every field as changed ciphertext, even fields that are clearly not sensitive (like `metadata.name` or `metadata.namespace`).
*Fix:* Review your SOPS encryption rules. SOPS for Kubernetes Secrets should encrypt only the `data` and `stringData` values, not the metadata or structural fields. Use `--encrypted-regex` or `--encrypted-suffix` options to scope encryption precisely.

**Pitfall 4: Assuming encrypted-in-git removes the need for a real secret manager**
Teams sometimes adopt SOPS or Sealed Secrets and declare victory on secret management. But encrypted-in-git does not give you audit logging of secret access, automatic rotation, fine-grained access policies, or revocation. If a developer decrypts a SOPS file locally and copies the value into a note, there is no record of that. A real secret manager provides these controls; SOPS and Sealed Secrets provide only a transit-safe encoding for git.
*The tell:* The team says "we use SOPS, so we don't need Vault" — but they have no audit trail of who has decrypted what, no rotation policy, and no revocation mechanism.
*Fix:* Treat encrypted-in-git as a git-safety mechanism, not a secret management platform. For secrets requiring audit trails, rotation, and access policies, use a real secret manager (Vault, cloud provider) as the authoritative store, and use SOPS or External Secrets to get values into the cluster.

**Pitfall 5: Forgetting External Secrets adds a runtime failure mode**
External Secrets Operator makes git clean and DR simple — but it means your applications cannot start on a fresh cluster if the secret manager is unreachable. Network partitions, misconfigured IAM, expired credentials, or secret manager regional outages all become potential causes of deployment failure. Teams that adopt ESO without monitoring ExternalSecret status conditions and without testing "what happens if the manager is down during a deploy" discover this failure mode in production.
*The tell:* No alerting on `ExternalSecret` status conditions. No runbook entry for "secret manager unreachable during cluster bootstrap."
*Fix:* Add monitoring for ExternalSecret sync failures (ESO exposes Prometheus metrics and Kubernetes conditions). Test your bootstrap procedure with the secret manager intentionally unavailable. Document what actions to take.

**Pitfall 6: Reusing one encryption key across all clusters**
Using a single SOPS age key or a single Sealed Secrets controller key for all environments (development, staging, production) means that anyone with decrypt access to the development cluster can decrypt production secrets from the git repository. Blast radius from a compromised key spans the entire organization.
*The tell:* `.sops.yaml` lists one age public key, and it is the same key referenced in every cluster's `sops-age` Kubernetes Secret.
*Fix:* Generate separate keys per environment. With SOPS, use per-environment `creation_rules` in `.sops.yaml` matching path patterns (e.g., `environments/production/*` uses the production KMS key, `environments/dev/*` uses the dev key). With Sealed Secrets, each cluster has its own controller and its own key pair. A developer's local access to the dev key grants them nothing on production.

---

## Terms used

- **GitOps** — An operational model in which the desired state of infrastructure and applications is declared in a git repository, and a reconciliation controller continuously drives live systems to match that declared state.

- **SOPS** — Secrets OPerationS; a tool and file format from Mozilla that encrypts only the values in structured documents (YAML, JSON, etc.) while leaving keys and structure readable, enabling meaningful git diffs of encrypted files.

- **age** — A simple, modern file encryption tool and format designed as a replacement for PGP in contexts like SOPS. Uses X25519 key exchange. A public key is used to encrypt; a private key to decrypt.

- **Sealed Secrets** — A Kubernetes controller and CLI (from Bitnami) that implements asymmetric encryption for Kubernetes Secrets: anyone can encrypt a secret using the cluster's public key into a `SealedSecret` resource; only the in-cluster controller (holding the private key) can decrypt it.

- **sealing controller** — The in-cluster Kubernetes controller component of Sealed Secrets that holds the cluster's private key and decrypts `SealedSecret` resources into Kubernetes `Secret` resources at apply time.

- **public-key encryption** — An asymmetric encryption scheme using a key pair: a public key (safe to share) for encryption and a private key (must be protected) for decryption. Sealed Secrets uses this so anyone can create sealed secrets without access to the private key.

- **External Secrets** — External Secrets Operator (ESO); a Kubernetes operator that reads `ExternalSecret` manifests declaring where to find secrets in external stores (Vault, AWS Secrets Manager, GCP Secret Manager, etc.) and materializes them as Kubernetes `Secret` resources at runtime.

- **reconciliation** — The continuous process by which a GitOps controller compares the desired state declared in git against the live state in the cluster and applies changes to close the gap.

- **key custody** — The policies, procedures, and systems governing who holds encryption keys, how they are protected, and how access is authorized. In GitOps secret patterns, key custody determines both the security model and the disaster recovery story.

- **disaster recovery** — The processes and capabilities for restoring a system to a functional state after a catastrophic failure. In GitOps secrets, the key question is: if the cluster is destroyed, can secrets be recovered, and from what?

- **KMS** — Key Management Service; a managed cloud service (AWS KMS, GCP Cloud KMS, Azure Key Vault) for generating, storing, and managing cryptographic keys. The master key never leaves the KMS; all cryptographic operations happen inside it.

- **envelope encryption** — A two-layer encryption scheme in which a data key encrypts the plaintext, and a key-encryption key (typically held by a KMS) encrypts the data key. Decryption requires decrypting the data key first, then using it to decrypt the ciphertext.

- **ciphertext** — The encrypted output of an encryption operation; unintelligible without the corresponding decryption key.

- **plaintext** — Unencrypted data; human-readable and usable without any decryption step. In the context of secrets, plaintext is the actual credential value.

- **blast radius** — The scope of systems or users affected if a secret is compromised. A credential with access to one database has a smaller blast radius than one with access to all databases.

- **workload identity** — A mechanism by which a running workload (a Kubernetes pod, a VM, a Lambda function) authenticates to cloud services using its own identity — derived from its execution context — rather than a stored credential. Eliminates the need for long-lived secrets to be placed in the workload's environment.

- **IAM role** — An AWS identity with a set of permissions that can be assumed by a workload, user, or service. When assumed via workload identity (IRSA in EKS), no long-lived credential is needed.

- **reconciliation controller** — The GitOps agent (Flux, ArgoCD) that reads the git repository on a schedule or in response to events, computes the desired state, and applies the necessary changes to the cluster.

- **secret-zero** — The bootstrapping problem: to access a secret manager, you need a credential, but that credential is itself a secret that must be stored somewhere. Workload identity solutions eliminate secret-zero by deriving credentials from execution context rather than storing them.

---

## Going deeper

**Read:**
- The SOPS project documentation covers all encryption backends (KMS, GCP KMS, age, PGP), the `creation_rules` configuration in `.sops.yaml`, and integration with Flux's native decryption support. Study the `--encrypted-regex` option for precise value-only encryption.
- Flux documentation on SOPS decryption describes how to configure the Kustomization resource and how Flux discovers and uses the age key or KMS access.
- The Bitnami Sealed Secrets README covers key rotation procedures, the `kubeseal` CLI flags for scoping (`--scope cluster-wide`, `--namespace`, `--name`), and the controller key export/import workflow for cluster migration.
- The External Secrets Operator documentation covers all supported providers, the difference between `SecretStore` (namespace-scoped) and `ClusterSecretStore` (cluster-scoped), and the `PushSecret` resource for the reverse direction (writing cluster secrets into a manager).

**Practice:**
- Take a working GitOps repository (or set one up with k3d or kind locally) and implement the full SOPS workflow end-to-end: generate an age key, configure `.sops.yaml`, encrypt a manifest, configure the controller to decrypt, and verify the resulting Secret in the cluster.
- Simulate the Sealed Secrets disaster recovery scenario: install the controller, create a SealedSecret, export the controller key, delete the cluster, create a new cluster, import the key, and verify the SealedSecret decrypts correctly. Then try the scenario without importing the key to feel concretely what "unrecoverable ciphertext" means.
- If you have access to a cloud provider, deploy External Secrets Operator with IRSA (EKS) or Workload Identity (GKE) and verify that no stored credentials are needed anywhere in the cluster to access the secret manager.

**Bridge to Rung 10:** You now know how to choose and implement the right pattern for keeping secrets out of git. But tools chosen wisely for one team in one cluster are not the same as org-wide secret hygiene across dozens of teams, hundreds of repositories, and multiple clusters at different maturity levels. Rung 10 zooms out to the full organizational system: how do you enforce these patterns at scale, detect when someone violates them (secret scanning in pre-commit hooks and push protection, canary tokens that alert when accessed), and respond when a leak does happen — with a revoke-and-rotate-first runbook, a defined incident response process, and root-key custody policies that ensure no single person or system is a single point of failure for your entire organization's secrets.
