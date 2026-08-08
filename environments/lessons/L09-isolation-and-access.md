# Environment Isolation & Access Control

> Environments that can reach each other are not separate environments — they're one big risk surface waiting for a bad day.

**Tier:** Advanced · **Lesson handle:** isolation-and-access

---

## Intuition

Imagine a developer runs a database migration script. It works fine on staging — tables altered, data backfilled, job done. Three minutes later, your on-call phone rings: the script ran against prod. Why? The staging job was configured with a prod database URL that had been copy-pasted into a `.env` file six months ago and never rotated.

This is not a rare story. It is the canonical environment disaster, and it has two root causes:

1. **Shared or mis-routed credentials** — nothing stopped the staging process from connecting to prod.
2. **Insufficient access control** — the person who ran the script had no reason to have prod DB write access from their laptop.

Isolation and access control are two halves of the same defense. Isolation means a process in environment A physically *cannot* reach environment B without explicit, auditable action. Access control means the humans and service accounts operating in each environment hold only the permissions they actually need — and the most sensitive environment, prod, is the hardest to touch.

This lesson is about blast-radius thinking: designing the environment ladder so a mistake in any rung can only damage that rung.

---

## What's actually happening

### Isolation dimensions

Isolation is not one switch. It is a stack of independent boundaries, and the strength of your isolation is the strength of its weakest layer.

```
┌─────────────────────────────────────────────────────────┐
│  ISOLATION STACK (each layer independent)               │
│                                                         │
│  5. Credentials / Secrets  ← unique per env, rotated   │
│  4. Data stores            ← separate DBs, buckets      │
│  3. Network / DNS          ← VPCs, firewall rules       │
│  2. Compute / Cluster      ← separate nodes/namespaces  │
│  1. Account / Project      ← separate cloud accounts    │
└─────────────────────────────────────────────────────────┘
```

The layers are additive. Teams that rely only on layer 5 (different credentials) but share a network and cloud account discover that a leaked token can still reach prod. Teams that separate cloud accounts but share secrets management can still accidentally route to the wrong target. You want depth.

| Layer | What it separates | AWS example | GCP example |
|---|---|---|---|
| Account / Project | Billing, IAM boundary, API limits | Separate AWS accounts per env | Separate GCP projects |
| Compute | Blast radius of a compromised workload | Separate EKS clusters | Separate GKE clusters / node pools |
| Network | Lateral movement, data exfiltration | Separate VPCs, no VPC peering to prod | Separate VPC networks, no shared VPC to prod |
| Data stores | Accidental reads/writes, migration disasters | Separate RDS instances, S3 buckets, DynamoDB tables | Separate Cloud SQL, Cloud Storage buckets |
| Credentials | Token reuse across envs | IAM roles / OIDC per env, no shared long-lived keys | Workload Identity per project, no shared service account keys |

### The two canonical disasters

**Disaster 1 — Cross-env database write**

A scheduled job in staging is configured (often via a leaked or copy-pasted secret) with the prod database URL. The job runs. Prod data is mutated or deleted. Recovery requires a snapshot restore and an incident post-mortem.

Prevention: separate credentials at every layer. If staging literally cannot resolve the prod database hostname (network isolation) and has no credential that would authenticate to it (credential isolation), this disaster is structurally impossible.

**Disaster 2 — Engineer deletes prod thinking it's staging**

An engineer with broad prod write access runs a `kubectl delete deployment` or `terraform destroy` because they thought the terminal was pointed at staging. Tab confusion is real.

Prevention: access control — engineers do not have write access to prod by default. The only path to prod write access is break-glass (see below), which requires explicit intent, leaves an audit trail, and expires automatically.

### Access control model

Every environment should have an explicit matrix of who (human role or service account) can do what (deploy, read logs, write data, manage infra, etc.).

**Human roles to consider:**

| Role | Local | Dev/Integration | Staging | Prod |
|---|---|---|---|---|
| Developer | Full | Deploy + logs | Read logs only | Read logs, break-glass write |
| Senior / Tech Lead | Full | Full | Deploy + logs | Read logs, break-glass write |
| SRE / Platform | Full | Full | Full | Full (standard) |
| CI/CD pipeline (bot) | — | Deploy only | Deploy only | Deploy only (gated) |
| Data analyst | — | Read replica | Read replica | Read replica (anonymized) |
| On-call engineer | — | — | — | Break-glass write (time-limited) |

Key principle: **least privilege**. The CI bot that deploys to staging has no business reading your prod secrets. A developer debugging a staging issue has no business writing to prod data. Default to the minimum permission set, and make elevating to prod access a deliberate, logged action.

Cross-ref: the secrets-management guide covers *how* credentials are stored and scoped per environment. This lesson is about the access *policy* — who gets them and when.

### Break-glass for prod

Break-glass is the emergency escalation path for when someone genuinely needs prod write access outside the normal pipeline. It should be:

1. **Explicit** — requires an action (approve a request, run a CLI command) rather than being always-on.
2. **Time-limited** — the elevated access expires (e.g., 1 hour, 4 hours). No permanent prod write grants outside SRE.
3. **Audited** — every break-glass event is logged: who, when, what command, from which IP.
4. **Reviewed** — break-glass events trigger a notification to the team and are reviewed in the next incident/on-call sync.

AWS implementation sketch: use AWS SSM Session Manager with a time-limited assume-role into a prod-write IAM role, gated by an MFA step. The role has a `MaxSessionDuration` and CloudTrail logs every API call made during the session.

```mermaid
sequenceDiagram
    participant Eng as Engineer
    participant Ticket as Incident Ticket
    participant IAM as AWS STS
    participant Trail as CloudTrail
    participant Page as PagerDuty

    Eng->>Ticket: open ticket, record what and why
    Eng->>IAM: assume-role break-glass, MFA token
    IAM-->>Eng: temporary credentials, 1 hour TTL
    IAM->>Trail: log assume-role event
    Trail->>Page: alert on break-glass role usage
    Page-->>Eng: notify on-call channel
    Eng->>Ticket: comment, what ran and what changed
    Note over IAM: role expires automatically after 1 hour
```

*Every step is logged before the engineer types a single prod command — the audit trail exists whether or not anything goes wrong.*

GCP sketch: use `gcloud iam roles` with a time-bound `expireTime` via IAM Conditions, triggered by a Jira/Linear ticket approval flow.

---

## The workflow (copy this)

**Setting up isolation for a new environment:**

```
1. Create a new cloud account / project (not a namespace in the existing prod account)
2. Bootstrap separate VPC / network with no peering to prod
3. Provision separate data stores (database, cache, object storage)
4. Create separate service accounts / IAM roles scoped to this env only
5. Store env credentials in a separate secrets namespace (see secrets-management guide)
6. Add env to your CI/CD pipeline with its own deploy role (see cicd-pipelines guide)
7. Document the access matrix (env x role x permission) — template below
```

**Checking your isolation before go-live:**

```bash
# Can staging reach prod DB? Should fail.
psql "postgresql://prod-db.internal:5432/app" --command "SELECT 1"
# => could not connect to server: Connection refused / network unreachable

# Does staging CI role have prod S3 access? Should be denied.
AWS_PROFILE=staging-ci aws s3 ls s3://prod-app-data
# => An error occurred (AccessDenied)

# Does a developer have prod write access by default?
# Run your IAM policy simulator or check role bindings.
```

**Break-glass procedure (one-time setup):**

```
1. Create a prod-break-glass IAM role with MaxSessionDuration=1h
2. Restrict assume-role to a specific group (SRE + on-call rotation)
3. Require MFA for the assume-role call
4. Attach CloudTrail / Cloud Audit Logs alert: any action under this role pages the team
5. Document the runbook: how to invoke, how to verify intent, how to exit cleanly
```

---

## Produce the artifact

**Access matrix template** — fill one row per environment, one column per role. Use this in your team's runbook or internal wiki.

| | Dev (engineer) | Senior / TL | SRE / Platform | CI bot | Data analyst | On-call (break-glass) |
|---|---|---|---|---|---|---|
| **Local** | full | full | full | — | — | — |
| **Dev / Integration** | deploy, logs, DB read | deploy, logs, DB read/write | full | deploy only | read replica | — |
| **Staging** | logs read | deploy, logs | full | deploy only | read replica (anonymized) | — |
| **Prod** | logs read (no PII) | logs read | full | deploy only (gated) | read replica (anonymized) | write, time-limited, audited |

**Break-glass runbook (one page):**

```markdown
## Prod Break-Glass Runbook

**When to use:** you need to take a manual action in prod that cannot wait for a pipeline run.
**Who can invoke:** SRE team + current on-call engineer.

### Steps
1. Open a Linear/Jira incident ticket — record what you're about to do and why.
2. Run: `aws sts assume-role --role-arn arn:aws:iam::PROD_ACCOUNT:role/break-glass --duration-seconds 3600 --mfa-serial arn:aws:iam::SELF_ACCOUNT:mfa/yubikey --token-code <MFA>`
3. Export the temporary credentials to your shell.
4. Run ONLY the commands listed in the incident ticket.
5. Exit the shell / unset credentials when done.
6. Add a comment to the ticket: what ran, what changed, what to verify.

### What happens automatically
- CloudTrail logs every API call made under this role.
- PagerDuty alert fires to #incidents channel within 60 seconds.
- Role expires after 1 hour regardless of activity.

### After the incident
- Review in next on-call handoff: was break-glass justified? Could a pipeline have done this?
- If a new runbook step is needed, add it to the pipeline so break-glass isn't needed next time.
```

---

## Pitfalls

**Shared credentials across environments.** The single most common root cause of cross-env disasters. Rotate credentials on environment creation, not just on compromise. Each environment gets its own database password, its own API keys, its own service account — never a copy of prod's.

**Network peering that opens blast radius.** Teams add VPC peering between staging and prod "just so we can share the internal DNS resolver" and forget it also means a compromised staging process can now reach prod services. Use shared services (DNS, logging collectors, artifact registries) through narrow, explicitly firewalled endpoints, not broad peering.

**IAM roles that are too broad.** A CI bot that deploys to staging does not need `iam:*` or `s3:*`. Scope every role to the exact actions and resources it needs. AWS IAM Access Analyzer and GCP's IAM Recommender will surface over-privileged roles you already have.

**No audit trail on prod access.** If you can't answer "who ran what in prod last Tuesday at 3 PM," you can't do incident analysis. CloudTrail, GCP Cloud Audit Logs, and Kubernetes audit logs should be on, exported to immutable storage, and retained for at least 90 days.

**Break-glass that never gets reviewed.** Break-glass exists for emergencies, but if you never ask "why did we need this?" it becomes a routine shortcut. Track every invocation and review it.

**Staging with prod-scale access but dev-scale scrutiny.** Staging often has the same access patterns as prod (to test realistic behavior) but none of the operational discipline. Run the same IAM reviews and secret rotations on staging as you do on prod — it is a stepping stone to prod, so a compromised staging environment is a prod risk.

**Namespace-only isolation in Kubernetes.** Kubernetes namespaces are a soft boundary. Without NetworkPolicies, a pod in the `staging` namespace can reach a pod in the `prod` namespace on the same cluster over the cluster network. Either use NetworkPolicies (see the kubernetes guide) or — better for high-security prod — use separate clusters.

---

## Terms used

| Term | Meaning |
|---|---|
| Blast radius | The scope of damage a single mistake or breach can cause |
| Least privilege | Grant only the permissions actually needed, nothing more |
| Break-glass | An emergency escalation path to elevated access, audited and time-limited |
| IAM | Identity and Access Management — the system that defines who can do what in a cloud account |
| VPC | Virtual Private Cloud — an isolated network boundary in AWS (similar constructs in GCP/Azure) |
| Service account | A non-human identity used by applications and automation pipelines |
| OIDC | OpenID Connect — a protocol CI platforms (GitHub Actions, GitLab) use to obtain short-lived cloud credentials without storing long-lived secrets |
| Audit log | An immutable record of who did what, when, and from where |
| NetworkPolicy | Kubernetes resource that restricts traffic flow between pods |

---

## Going deeper

- **The Twelve-Factor App — Config** (12factor.net/config): the foundational argument for why configuration (including credentials) must vary per environment while the build artifact stays the same. Directly informs why shared credentials across envs are an anti-pattern.
- **AWS Well-Architected Framework — Security Pillar** (docs.aws.amazon.com/wellarchitected): covers IAM least privilege, account separation strategy, and detective controls (CloudTrail, GuardDuty). The multi-account strategy section maps directly to the account/project isolation layer.
- **Sibling guide — secrets-management**: covers *how* to store and inject per-environment credentials (Vault, AWS Secrets Manager, etc.). This lesson sets the policy; that guide implements the mechanism.
- **Sibling guide — cicd-pipelines**: covers how the CI/CD system authenticates to each environment and gates promotion. The deploy-only CI bot role in the access matrix above is implemented there.
- **Sibling lesson — promotion (L07)**: covers the gating logic that controls when an artifact moves up the ladder — the other half of "only deliberate, audited actions touch prod."
