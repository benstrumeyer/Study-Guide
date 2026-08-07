# Security at Scale: Organizations, SCPs, Boundaries, and the Evaluation Engine

> **The true perimeter is the intersection of every policy layer, not just one of them**: IAM at scale means governing thousands of identities across dozens of accounts with rules that cannot be overridden locally — and understanding precisely why a request was denied.

**Tier:** Expert  ·  **Lesson handle:** Build a two-account Organization with an SCP that denies a region or action org-wide, set a permission boundary on a developer role, and trace a request through every evaluation layer to identify exactly which layer said no.

---

## Intuition

In rung 3 you learned IAM as a conversation between an identity and a resource: attach a policy, grant the action, done. That model breaks down the moment you have more than one account. A clever developer in your staging account can still attach `AdministratorAccess` to their role — unless something at a higher layer prevents it. A misconfigured S3 bucket policy can let anyone in the world read your data — unless something at the resource layer prevents that too. And when someone asks "why was my request denied?", you cannot answer by looking at only the identity policy.

The mental model for this rung is a **seven-layer filter stack**. Think of it like a series of security doors in a building. To reach the resource room, a request must pass through every door in sequence. Most doors are normally open — they only stop you if an explicit rule slams them shut. But a few doors work in reverse: they are normally closed and only open if you have an explicit pass. One door has a master override: even if every other door is open, if this one is locked, you do not get through. That door is the explicit deny.

The layers, in evaluation order, are:
1. Explicit deny anywhere (master override — immediate stop)
2. AWS Organizations Service Control Policies (SCPs)
3. AWS Organizations Resource Control Policies (RCPs) — introduced November 2024
4. Resource-based policies
5. Identity-based policies
6. Permission boundaries
7. Session policies (when using STS AssumeRole with inline policy)

A request is allowed only when every layer that applies to it says yes. The effective permission is the **intersection** of all permitting layers, not the union.

```mermaid
flowchart TD
    Start([API Request]) --> D{Explicit Deny<br/>in ANY layer?}
    D -- Yes --> Denied1[["AccessDenied<br/>(stops immediately)"]]
    D -- No --> SCP{SCP allows?}
    SCP -- No --> Denied2[AccessDenied]
    SCP -- Yes --> RCP{RCP allows?}
    RCP -- No --> Denied3[AccessDenied]
    RCP -- Yes --> RBP{Resource-based<br/>policy allows?}
    RBP -- No --> Denied4[AccessDenied]
    RBP -- Yes --> IBP{Identity-based<br/>policy allows?}
    IBP -- No --> Denied5[AccessDenied]
    IBP -- Yes --> PB{Permission boundary<br/>allows?}
    PB -- No --> Denied6[AccessDenied]
    PB -- Yes --> SP{Session policy<br/>allows, if present?}
    SP -- No --> Denied7[AccessDenied]
    SP -- Yes --> Allow([Request Allowed])
```
**A request must get a "yes" from every applicable layer — one "no" anywhere ends the request, and an explicit deny ends it immediately.**

---

## What's Actually Happening

### AWS Organizations and the account hierarchy

AWS Organizations is the service that groups AWS accounts into a tree. The root of the tree is the **management account** (formerly called the master account). Below it sit **Organizational Units (OUs)** — named containers, like "Production", "Development", or "Security". Each OU can nest child OUs. At the leaves sit individual AWS accounts.

The management account has a hard AWS rule: SCPs never apply to it. This is a critical fact. The management account is trusted at the platform level and cannot be restricted by organization policy. Everything this implies — that the management account is a high-value target, that you should do almost nothing in it — follows directly.

**Why one account per environment?** An account is the strongest isolation boundary AWS offers. IAM policies within an account can be misconfigured. VPC network controls can be bypassed. But an action in Account A fundamentally cannot touch Account B unless you have explicitly granted cross-account access. Blast radius is bounded by the account boundary. The dominant pattern for serious organizations is: one account for each environment (dev, staging, prod), one account for the security tooling, one account for shared networking, all grouped into OUs with SCPs applied at the OU level.

```mermaid
graph TD
    Mgmt["Management Account<br/>(SCPs never apply — do nothing here)"] --> Root[Organization Root]
    Root --> OU1[OU: Production]
    Root --> OU2[OU: Development]
    Root --> OU3[OU: Security]
    OU1 --> A1[Prod Account]
    OU2 --> A2[Dev Account]
    OU2 --> A3[Staging Account]
    OU3 --> A4[Security Tooling Account]
```
**SCPs attach at any level of this tree and apply to every account nested beneath — the management account itself is the one node they can never reach.**

### Service Control Policies (SCPs): the principal guardrail

An SCP is a policy document, written in the same IAM JSON syntax, that you attach to the organization root, an OU, or an individual account. It acts as a **maximum permissions boundary for all principals in that scope** — every IAM user, every IAM role, every service-linked role in every account under that attachment point.

SCPs do not grant permissions. They define the ceiling. Even if an IAM role in the account has `"Action": "*"` with `"Effect": "Allow"`, the SCP can carve out whatever it wants. The effective permission is the intersection: whatever the SCP allows AND whatever the identity policy allows.

There are two SCP strategies:

**Deny list (the default):** AWS attaches a default `FullAWSAccess` SCP to every account and OU. You then add explicit Deny statements to block what you do not want. This is operationally simpler because new services are accessible by default.

**Allow list:** You remove `FullAWSAccess` and enumerate only what is permitted. This is maximally restrictive but operationally expensive — every new service requires a policy update.

For a region lockdown using a deny list, the SCP looks like this:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNonApprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "support:*",
        "sts:*",
        "budgets:*",
        "cloudfront:*",
        "route53:*",
        "waf:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "us-west-2"]
        }
      }
    }
  ]
}
```

Notice `NotAction` rather than `Action`. The policy denies every action *except* the listed global services (IAM, Organizations, CloudFront, Route 53, etc. are global APIs that must be reachable from any region). This is the canonical AWS pattern for region restriction.

As of September 2025, AWS extended SCPs to support the **full IAM policy language**: conditions, individual resource ARNs, and `NotAction` with `Allow` statements. This was not available in earlier SCP syntax.

### Resource Control Policies (RCPs): the resource guardrail

Introduced in November 2024, RCPs are a sibling policy type to SCPs but work from the opposite direction. An SCP restricts what **principals** (identities) in your org can do. An RCP restricts what can be done **to your resources**, regardless of who the caller is.

The canonical use case: you want to ensure that no S3 bucket in your org can be accessed by a principal outside your organization, even if the bucket policy is misconfigured to be public. An SCP cannot solve this — SCPs only govern your own identities, not external callers. An RCP solves it:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnforceOrgAccessOnS3",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:PrincipalOrgID": "o-exampleorgid111"
        },
        "BoolIfExists": {
          "aws:PrincipalIsAWSService": "false"
        }
      }
    }
  ]
}
```

RCPs currently support: Amazon S3, AWS STS, AWS KMS, Amazon SQS, and AWS Secrets Manager. As the service list expands, RCPs become an increasingly powerful complement to SCPs.

### Permission boundaries: the developer-role guardrail

A permission boundary is an IAM-managed or customer-managed policy that you attach to an IAM role or user to set the **maximum permissions that the identity can have** from its identity-based policies.

This is different from an SCP. An SCP applies to an entire account or OU and cannot be set by account administrators. A permission boundary is set per identity — you attach it when you create the role or user — and it can be set by anyone with `iam:PutUserPermissionsBoundary` or `iam:CreateRole` with the boundary ARN.

The classic use case: you want to let developers create IAM roles for their services, but you want to prevent any role they create from escalating beyond what the developer themselves is allowed to do. You enforce a permission boundary on developer roles and require them to pass the same boundary to any role they create. Even if a developer attaches `AdministratorAccess` to their Lambda role, the permission boundary is the ceiling — the Lambda can only do what the boundary allows.

The effective permission for a principal with a boundary is:

```
effective_permission = identity_policy ∩ permission_boundary
```

If the boundary does not allow S3 PutObject, the identity cannot perform S3 PutObject even if the identity policy grants it.

### The full evaluation engine

AWS evaluates every API call through the following logic. Understanding this precisely is what separates an expert from a competent engineer.

**Step 1 — Explicit deny anywhere.** AWS checks every applicable policy (SCPs, RCPs, resource-based, identity-based, boundaries, session policies) for an explicit `"Effect": "Deny"`. If any policy at any layer says Deny for this action on this resource, the request is rejected immediately. No further evaluation. The error message is `AccessDenied`.

**Step 2 — SCP filter.** Is there an SCP attached to the account's OU hierarchy that allows this action? If the account has the default `FullAWSAccess` SCP, all actions are allowed here. If a deny-list SCP blocks the action, the request is denied (technically this would have been caught in Step 1 as an explicit Deny, but conceptually the SCP is evaluated as a guardrail before identity policies matter).

**Step 3 — RCP filter.** Does an RCP attached to the OU hierarchy allow this action on this resource? Like SCPs, RCPs are evaluated as a guardrail over resource access.

**Step 4 — Resource-based policy.** Does a resource-based policy (S3 bucket policy, KMS key policy, SQS queue policy, etc.) apply to this request? If the resource-based policy grants the action directly to the caller's principal ARN or their account, it can short-circuit the identity policy evaluation for same-account calls. For cross-account calls, both the resource-based policy AND the identity-based policy must allow.

**Step 5 — Identity-based policy.** Does the identity's attached policies allow the action?

**Step 6 — Permission boundary.** If a boundary is attached, does it allow the action?

**Step 7 — Session policy.** If the call is made using temporary credentials from STS AssumeRole with an inline session policy, does the session policy allow it?

For the request to succeed, there must be an allow path through every layer that applies. The absence of an explicit allow is an implicit deny. An explicit deny anywhere overrides all allows.

**The cross-account nuance.** When Account A assumes a role in Account B:
- Account B's SCP must allow the action.
- Account B's trust policy (the resource-based policy on the role) must allow Account A's principal.
- Account A's identity policy must allow `sts:AssumeRole` on the Account B role ARN.
- Any permission boundary on the assumed role in Account B caps effective permissions.

All four of these must permit. This is the intersection rule made concrete.

```mermaid
sequenceDiagram
    participant A as Account A Identity
    participant IdP as Account A Identity Policy
    participant Trust as Account B Role Trust Policy
    participant SCP_B as Account B SCP
    participant Bound as Account B Permission Boundary

    A->>IdP: Allowed to sts:AssumeRole on this ARN?
    IdP-->>A: Allow
    A->>Trust: AssumeRole request
    Trust-->>A: Allow (Account A principal trusted)
    A->>SCP_B: Does Account B's SCP allow the action?
    SCP_B-->>A: Allow
    A->>Bound: Does the permission boundary allow the action?
    Bound-->>A: Allow
    Note over A,Bound: Only if all four say yes does the action succeed
```
**Cross-account access needs a "yes" from all four gates — Account A's own policy, Account B's trust policy, Account B's SCP, and Account B's boundary — not just one.**

### KMS key policies and encryption governance

KMS is the one AWS service where the resource-based policy (the key policy) is not optional — if you do not explicitly grant access in the key policy, no IAM identity policy can grant it. The key policy is the root of KMS authorization.

For customer-managed keys (CMKs), the canonical setup is:
- A key administrator statement granting the key-owning account's admin roles `kms:Create*`, `kms:Describe*`, `kms:Enable*`, `kms:List*`, `kms:Put*`, `kms:Update*`, `kms:Revoke*`, `kms:Disable*`, `kms:Get*`, `kms:Delete*`, `kms:ScheduleKeyDeletion`, `kms:CancelKeyDeletion`.
- A key usage statement granting application roles `kms:Decrypt`, `kms:Encrypt`, `kms:GenerateDataKey`, `kms:DescribeKey`.
- A cross-account usage statement when another account's roles need to use the key.

For cross-account KMS access, both the key policy in the key's account AND an IAM policy in the caller's account must allow the action. One without the other is insufficient.

### Secrets Manager and Parameter Store

AWS Secrets Manager stores secrets (database passwords, API keys, OAuth tokens) with automatic rotation, cross-account sharing, and fine-grained access via both resource policies and IAM policies. AWS Systems Manager Parameter Store is a lighter alternative — no automatic rotation, lower cost, two tiers (Standard and Advanced).

The access pattern for cross-account secrets:
1. The secret's resource policy in Account A grants Account B's role `secretsmanager:GetSecretValue`.
2. If the secret is encrypted with a CMK, Account B's role must also have KMS permissions as described above.
3. Account B's IAM role policy must allow `secretsmanager:GetSecretValue` on the secret's ARN.

### Detection services: GuardDuty, Config, Security Hub

**Amazon GuardDuty** is a threat detection service. It continuously analyzes CloudTrail events, VPC Flow Logs, and DNS logs using ML models and threat intelligence to surface anomalous behavior: unusual API call patterns, cryptocurrency mining, compromised credentials calling from unexpected IP addresses. You enable it per-region per-account, but in a multi-account org you designate a **delegated administrator** account — typically the security tooling account — and GuardDuty aggregates all findings there.

**AWS Config** is a configuration change recorder and compliance evaluator. It records every resource configuration change (an EC2 instance launched, a security group rule added, an S3 bucket ACL changed) and evaluates configurations against Config Rules. Rules can be AWS-managed (e.g., `s3-bucket-server-side-encryption-enabled`) or custom Lambda functions. Organizations Config aggregation gives a single pane of glass showing compliance status across all accounts.

**AWS Security Hub** is a findings aggregator and standards checker. It ingests findings from GuardDuty, Config, IAM Access Analyzer, Macie, Inspector, and third-party tools, normalizes them to the AWS Security Finding Format (ASFF), and evaluates accounts against security standards: AWS Foundational Security Best Practices, CIS AWS Foundations Benchmark, PCI DSS. Like GuardDuty, it uses a delegated administrator in the security tooling account for org-wide aggregation.

The three services complement each other: Config tells you what changed and whether it violates a policy; GuardDuty tells you if active behavior looks malicious; Security Hub gives you the cross-account aggregated view with prioritized remediation.

---

## The Workflow (copy this)

This walkthrough creates a minimal two-account Organization, attaches a region-denying SCP, and traces the evaluation chain. You need two AWS accounts and the ability to create an Organization. If you only have one account, you can simulate the SCP effect by reading the evaluation output from the IAM Policy Simulator with an explicit Deny attached to a role.

### Phase 1: Set up the Organization

**1. Create the Organization from the management account.**
```bash
aws organizations create-organization --feature-set ALL
```
`ALL` enables SCPs and RCPs. If you choose `CONSOLIDATED_BILLING`, policy features are disabled.

**2. Invite your second account.**
```bash
aws organizations invite-account-to-organization \
  --target '{"Type":"ACCOUNT","Id":"222222222222"}'
```
Accept the invitation from the second account:
```bash
aws organizations accept-handshake --handshake-id h-xxxxxxxxxxxx
```

**3. Create an OU under the root.**
```bash
# Get the root ID
ROOT_ID=$(aws organizations list-roots --query 'Roots[0].Id' --output text)

# Create the OU
aws organizations create-organizational-unit \
  --parent-id $ROOT_ID \
  --name "WorkloadAccounts"
```

**4. Move the second account into the OU.**
```bash
aws organizations move-account \
  --account-id 222222222222 \
  --source-parent-id $ROOT_ID \
  --destination-parent-id ou-xxxx-xxxxxxxx
```

### Phase 2: Apply the region-denying SCP

**5. Create the SCP policy document** (save as `deny-non-approved-regions.json`):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNonApprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "support:*",
        "sts:*",
        "budgets:*",
        "cloudfront:*",
        "route53:*",
        "waf::*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "us-west-2"]
        }
      }
    }
  ]
}
```

**6. Create and attach the SCP.**
```bash
POLICY_ID=$(aws organizations create-policy \
  --name "DenyNonApprovedRegions" \
  --description "Deny all services outside us-east-1 and us-west-2" \
  --type SERVICE_CONTROL_POLICY \
  --content file://deny-non-approved-regions.json \
  --query 'Policy.PolicySummary.Id' --output text)

aws organizations attach-policy \
  --policy-id $POLICY_ID \
  --target-id ou-xxxx-xxxxxxxx
```

**7. Verify the SCP is effective from Account B.** In Account B, attempt to launch an EC2 instance in `eu-west-1`. The call should fail with `AccessDenied` and the error will indicate it was blocked by an organization policy.

### Phase 3: Create a permission-bounded developer role

**8. Create the permission boundary policy** in Account B (save as `developer-boundary.json`):
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowedServices",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket",
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

```bash
aws iam create-policy \
  --policy-name DeveloperBoundary \
  --policy-document file://developer-boundary.json \
  --profile account-b
```

**9. Create the developer role with the boundary attached.** Save trust policy as `trust-policy.json`:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::222222222222:root"},
    "Action": "sts:AssumeRole"
  }]
}
```

```bash
aws iam create-role \
  --role-name DeveloperRole \
  --assume-role-policy-document file://trust-policy.json \
  --permissions-boundary arn:aws:iam::222222222222:policy/DeveloperBoundary \
  --profile account-b
```

**10. Attach a permissive identity policy to the role** (broader than the boundary):
```bash
aws iam attach-role-policy \
  --role-name DeveloperRole \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess \
  --profile account-b
```

`AdministratorAccess` grants everything. The boundary allows only S3 and CloudWatch Logs. Effective permission is the intersection: only S3 and Logs actions work.

### Phase 4: Trace the evaluation chain

**11. Assume the DeveloperRole** from Account B.
```bash
aws sts assume-role \
  --role-arn arn:aws:iam::222222222222:role/DeveloperRole \
  --role-session-name TestSession \
  --profile account-b
```
Export the returned credentials as `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`.

**12. Test an allowed action** (S3 ListBuckets — permitted by boundary and identity policy, in us-east-1):
```bash
aws s3 ls
```
This should succeed.

**13. Test a boundary-blocked action** (EC2 DescribeInstances — permitted by identity policy via AdministratorAccess, but not in boundary):
```bash
aws ec2 describe-instances --region us-east-1
```
This should fail with `AccessDenied`. The layer that said no: **permission boundary**.

**14. Test an SCP-blocked action** (S3 ListBuckets in eu-west-1 — permitted by identity policy and boundary, but SCP denies non-approved regions):
```bash
aws s3 ls --region eu-west-1
```
This should fail with `AccessDenied`. The layer that said no: **SCP**.

**15. Use the IAM Policy Simulator to confirm.** In the AWS Console, navigate to IAM → Policy Simulator. Select the DeveloperRole from Account B. Test `s3:ListBuckets` with `aws:RequestedRegion` set to `eu-west-1`. The simulator will show "denied" with the reason pointing to the SCP.

---

## Produce the Artifact

The completed artifact for this rung is a written **evaluation trace** for the three test calls in Phase 4. Format it like this for each call:

---

**Request:** `ec2:DescribeInstances` in `us-east-1` by `DeveloperRole` in Account B

| Layer | Policy | Decision | Reason |
|---|---|---|---|
| Explicit deny | None found | Pass | No explicit Deny in any policy |
| SCP | `FullAWSAccess` + `DenyNonApprovedRegions` | Pass | us-east-1 is an approved region; FullAWSAccess SCP allows EC2 |
| RCP | None attached | Pass | No RCP in this org |
| Resource-based policy | None (EC2 has no resource policy) | Pass | N/A |
| Identity-based policy | `AdministratorAccess` | Allow | Grants `ec2:*` |
| Permission boundary | `DeveloperBoundary` | **DENY** | Boundary does not include `ec2:DescribeInstances` |
| Final decision | **AccessDenied** | — | Implicit deny from boundary |

---

**Request:** `s3:ListBuckets` in `eu-west-1` by `DeveloperRole` in Account B

| Layer | Policy | Decision | Reason |
|---|---|---|---|
| Explicit deny | `DenyNonApprovedRegions` SCP | **DENY** | Explicit Deny — eu-west-1 not in approved region list |
| Final decision | **AccessDenied** | — | SCP explicit deny, evaluation stops here |

---

**Request:** `s3:ListBuckets` in `us-east-1` by `DeveloperRole` in Account B

| Layer | Policy | Decision | Reason |
|---|---|---|---|
| Explicit deny | None found | Pass | |
| SCP | `FullAWSAccess` + `DenyNonApprovedRegions` | Pass | us-east-1 is approved |
| RCP | None | Pass | |
| Resource-based policy | None | Pass | |
| Identity-based policy | `AdministratorAccess` | Allow | Grants `s3:*` |
| Permission boundary | `DeveloperBoundary` | Allow | Boundary includes `s3:ListBucket` |
| Final decision | **Allow** | — | All layers pass |

---

Produce this trace for your specific setup. If any layer's actual policy differs from the example, update the trace accordingly. The trace is the proof artifact — not the infrastructure itself.

---

## Pitfalls

**Forgetting that the management account ignores SCPs.**
SCPs never apply to the management account, not even deny-all policies. Operations performed from the management account are fully unconstrained by organization policy. Treat the management account as radioactive: use it only for organization management tasks (account creation, SCP administration, billing). Never deploy workloads there. Create a separate "infrastructure" or "platform" account for shared tools.

*Fix:* Use AWS Config Rules and CloudWatch Alarms in the management account to alert on any EC2 launches, IAM user creations, or workload-looking activity. Enforce MFA and break-glass access patterns.

**Using `Action: "*"` in SCPs when you mean to use a deny list.**
If you remove the default `FullAWSAccess` SCP and do not explicitly allow the services you need, you have accidentally created an allow-list SCP with nothing in it, blocking everything for all accounts in scope.

*Fix:* When adopting a deny-list strategy, never remove `FullAWSAccess` from any OU or account until you have verified a replacement allow-list SCP is in place and tested. Prefer the deny-list strategy unless you need airtight allowlisting.

**SCPs blocking service-linked roles and breaking AWS services.**
AWS-managed service-linked roles (e.g., `AWSServiceRoleForAutoScaling`) perform actions on your behalf. If your SCP denies the actions those roles perform — even in an approved region — those services will silently fail or error.

*Fix:* Use the `aws:PrincipalArn` condition in SCPs to exclude service-linked roles from deny statements:
```json
"Condition": {
  "ArnNotLike": {
    "aws:PrincipalArn": "arn:aws:iam::*:role/aws-service-role/*"
  }
}
```

**Confusing permission boundaries with SCPs.**
Both cap permissions but at different scopes. SCPs are org-wide, set by org admins, and the account administrator cannot override them. Permission boundaries are per-identity, set by account IAM admins, and apply only to that identity.

*Fix:* Use SCPs for org-wide guardrails (region lockdowns, deny risky services, require encryption). Use permission boundaries for developer self-service patterns where you want to let devs create roles without privilege escalation risk.

**Missing the KMS key policy for cross-account encryption.**
If a role in Account B tries to use a CMK in Account A, an IAM policy in Account B granting `kms:Decrypt` is not sufficient. The key policy in Account A must also explicitly grant Account B's role (or Account B's root) access.

*Fix:* For every cross-account CMK usage, verify both the key policy (in the key's account) and the IAM policy (in the caller's account) permit the action. Use the IAM Policy Simulator in the key's account to test cross-account access.

**Setting a permission boundary and then not enforcing it on child roles.**
A developer role with a boundary can still call `iam:CreateRole` and create a child role without a boundary, then use that role to exceed the original boundary.

*Fix:* Add a condition to the permission boundary and to the identity policy:
```json
{
  "Sid": "RequireBoundaryOnRoleCreation",
  "Effect": "Deny",
  "Action": ["iam:CreateRole", "iam:PutRolePermissionsBoundary"],
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {
      "iam:PermissionsBoundary": "arn:aws:iam::222222222222:policy/DeveloperBoundary"
    }
  }
}
```
This denies role creation unless the caller passes the required boundary.

**Ignoring the difference between implicit deny and explicit deny in error messages.**
Both produce `AccessDenied` errors, but the root causes are opposite. An implicit deny means nothing granted it. An explicit deny means something actively blocked it. GuardDuty and CloudTrail record the same error code for both.

*Fix:* Use CloudTrail + Athena or CloudWatch Logs Insights to inspect the `errorCode` and `errorMessage` fields of denied API calls. For the IAM evaluation engine, the relevant field in CloudTrail is `additionalEventData`. Also use the IAM Policy Simulator — it explicitly names the policy and layer responsible.

**Enabling GuardDuty and Config without designating a delegated administrator.**
If you enable GuardDuty independently in each account without org-level delegation, findings are siloed per-account and your security team has to log into every account separately.

*Fix:* In the management account, designate the security tooling account as the delegated administrator for GuardDuty, Security Hub, and Config:
```bash
aws organizations enable-aws-service-access \
  --service-principal guardduty.amazonaws.com

aws guardduty enable-organization-admin-account \
  --admin-account-id 333333333333  # security tooling account
```
Then from the security tooling account, enable auto-enrollment of new accounts.

---

## Terms Used

- **AWS Organizations** — The service that groups multiple AWS accounts into a tree hierarchy (root → OUs → accounts) and enables centralized policy management and billing.

- **Management account** — The root-level account of an Organization. SCPs never apply to it. Should be used only for org-level administration, never for workloads.

- **Organizational Unit (OU)** — A named container within an Organization hierarchy. SCPs attached to an OU apply to all accounts and child OUs nested under it.

- **Service Control Policy (SCP)** — An organization-level authorization policy that sets the maximum permissions available to principals (users and roles) in member accounts. Does not grant permissions; only restricts them.

- **Resource Control Policy (RCP)** — An organization-level authorization policy (introduced November 2024) that sets the maximum permissions available for resources in member accounts, governing access by any principal — including external ones. Currently supports S3, STS, KMS, SQS, and Secrets Manager.

- **Permission boundary** — An IAM managed policy attached to an IAM role or user that sets the maximum permissions that identity can obtain from its identity-based policies. The effective permission is the intersection of identity policy and boundary.

- **Identity-based policy** — A policy attached to an IAM user, group, or role that grants or denies permissions for the identity performing actions.

- **Resource-based policy** — A policy attached to a resource (S3 bucket, KMS key, SQS queue, IAM role trust policy) that controls which principals can access it and how.

- **Session policy** — An inline policy passed when calling `sts:AssumeRole`, `sts:GetFederationToken`, or similar. Caps the permissions of the resulting session to the intersection of the role's policies and the session policy.

- **Explicit deny** — A policy statement with `"Effect": "Deny"` that immediately and unconditionally blocks the matched action. Overrides any number of allows elsewhere in the evaluation engine.

- **Implicit deny** — The default outcome when no policy grants the requested action. Not caused by a Deny statement — just the absence of an Allow. Both produce `AccessDenied` errors but have different diagnostic paths.

- **Evaluation engine** — The AWS authorization logic that processes every API call through all applicable policy layers and produces an allow or deny decision.

- **Customer Managed Key (CMK)** — A KMS key you create and control, as opposed to an AWS managed key. CMKs have an explicit key policy that governs all access, including cross-account access.

- **Delegated administrator** — An organization member account designated to manage a specific AWS service (GuardDuty, Security Hub, Config) on behalf of the entire organization, receiving aggregated findings from all accounts.

- **AWS Config** — A service that records resource configuration changes and evaluates configurations against compliance rules across all accounts in an organization.

- **Amazon GuardDuty** — A threat detection service that analyzes CloudTrail, VPC Flow Logs, and DNS logs to surface anomalous or malicious behavior.

- **AWS Security Hub** — A findings aggregation and security standards evaluation service that consolidates results from GuardDuty, Config, Inspector, Macie, and third-party tools.

- **AWS Secrets Manager** — A service for storing, rotating, and retrieving secrets (database credentials, API keys). Supports resource-based policies and cross-account sharing.

- **AWS Systems Manager Parameter Store** — A simpler secret and configuration store, lower cost than Secrets Manager but without native automatic rotation.

- **Deny list strategy** — An SCP approach that keeps the default `FullAWSAccess` SCP and adds explicit Deny statements for disallowed actions. New services are accessible by default.

- **Allow list strategy** — An SCP approach that removes `FullAWSAccess` and enumerates only permitted services. Maximally restrictive; requires active maintenance as new services are needed.

---

## Going Deeper

**What to read and practice next:**

- **AWS IAM Policy Evaluation documentation** — `docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html`. The canonical source for the evaluation order. Read the section on cross-account evaluation specifically.

- **AWS Organizations SCP evaluation** — `docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html`. Explains how SCPs at multiple OU levels compose — every level in the path from root to account must allow.

- **AWS Security Blog: "How to use SCPs to set permission guardrails"** — Practical deny-list and allow-list examples from the AWS security team.

- **IAM Access Analyzer** — A service that uses formal mathematical reasoning (Zelkova) to analyze resource-based policies and identify resources shared externally or with excess permissions. An essential complement to manual policy review at scale.

- **AWS Control Tower** — A higher-level service that sets up a landing zone — a pre-configured multi-account structure with SCPs, Config Rules, CloudTrail, and account vending — on top of Organizations. If you are building from scratch, Control Tower is the operational starting point; Organizations + manual SCPs is the educational one.

- **Practice:** Set up IAM Access Analyzer in Account B and observe which resources it flags as externally accessible. Then write an SCP that prevents new resource-based policies from granting access outside the organization, and re-run the analyzer.

**Bridge to rung 9:** You now have the governance and security layer that makes multi-account architectures safe to operate. Rung 9 — Resilience Architecture — asks the question of what happens when a Region or Availability Zone fails, and how you spread a system across accounts and Regions deliberately. The account boundaries you set in this rung are the containers that rung 9 will fill with active-active and active-passive patterns. The SCP region-lockdown you just built is also the constraint that forces explicit decisions about which Regions your resilience architecture spans.
