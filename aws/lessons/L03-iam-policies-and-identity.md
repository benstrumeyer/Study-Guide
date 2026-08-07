
# IAM Done Correctly: Identities, Policies, and Least Privilege
> **Identity is the perimeter**: in the cloud, a stolen credential is a stolen castle key — IAM roles and temporary credentials are how you stop handing keys out.

**Tier:** Novice  ·  **Lesson handle:** Replace a hardcoded access key with an IAM role — attach an instance profile to an EC2 instance that grants read-only access to exactly one S3 bucket via a scoped resource ARN, then confirm it cannot touch any other bucket.

---

## Intuition

Imagine you run a secure office building. Early days, you give every contractor a copy of the master key. It is fast, it works, and it feels fine — until a contractor loses their lanyard in a taxi. Now you have no idea which doors have been compromised, and rekeying the whole building is expensive. So you switch to a visitor badge system: a contractor shows up, the front desk issues them a badge that works only on the rooms they need, and only for the hours they are in the building. When the shift ends, the badge expires. A lost badge is annoying, not catastrophic.

AWS IAM access keys are master keys. IAM roles with STS temporary credentials are visitor badges.

The mental shift is this: **you do not give your EC2 instance (or Lambda, or container) a permanent identity**. Instead, you tell AWS "this workload is allowed to assume this role," and AWS vends a short-lived credential automatically. The credential expires. It rotates. Your code never sees a secret at all.

That is the whole lesson. Everything below is just spelling it out precisely.

---

## What's actually happening

### The cast of characters

**IAM Users** are human-operated identities with a permanent username and optional long-term credentials: a password (for the Console) and/or access keys (for the API/CLI). AWS still has them, but the guidance is increasingly clear: users are for humans, and even human access is better handled through identity federation (your company's SSO provider → an IAM role) than via native IAM users. Never create IAM users for application code.

**IAM Groups** are collections of users that share a set of permissions. They are a convenience for human administration — you add a new engineer to the "developers" group and they inherit the group's policies. Groups cannot be assumed by services; they have no role in programmatic access.

**IAM Roles** are identities with no permanent credentials. A role has a *trust policy* (who is allowed to assume it) and one or more *permission policies* (what the assumed identity can do). When a principal assumes a role, AWS STS issues a set of temporary credentials: an access key ID, a secret access key, and a *session token*. All three are required together; the session token is the proof that this is a temporary credential. The credentials expire — from 15 minutes to 12 hours depending on how the role is configured.

**STS (Security Token Service)** is the under-the-hood API that issues temporary credentials. The two calls you will see most often are `AssumeRole` (a principal requests temporary access to a different role) and the implicit call that happens when an EC2 instance retrieves credentials from the Instance Metadata Service.

**The Principal** is the entity that is *making* a request. In a policy, `Principal` names who the policy applies to. In a trust policy attached to a role, the Principal element specifies who is allowed to assume the role. A principal can be an AWS account, an IAM user, another IAM role, or an AWS service like `ec2.amazonaws.com`.

### The anatomy of a JSON policy

Every IAM policy is a JSON document. Every document has a `Version` (always `"2012-10-17"` — this is the policy language version, not a date you update) and a `Statement` array. Each statement has the following elements:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnlyOneSpecificBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-app-assets",
        "arn:aws:s3:::my-app-assets/*"
      ]
    }
  ]
}
```

- **Effect** — either `"Allow"` or `"Deny"`. By default everything is denied; you write Allow statements to open things up. Explicit Deny statements cannot be overridden by any Allow.
- **Action** — the AWS API operation(s) this statement covers, written as `service:Operation`. Wildcards are valid (`s3:*`), but using them is almost always wrong in production. Note the `s3:ListBucket` action applies to the bucket itself while `s3:GetObject` applies to objects inside it, which is why you need two separate ARNs in the Resource block.
- **Resource** — the ARN(s) of the specific AWS resource(s) this statement covers. `"*"` means all resources, which is a red flag unless the service has no resource-level granularity (e.g., `sts:AssumeRole` on a specific role ARN is best practice; some older actions require `*`).
- **Condition** — optional key-value block that further constrains when the statement fires. You can require MFA, restrict to a source IP range, require that requests come from a specific VPC endpoint, or enforce encryption. Conditions are powerful and frequently underused.
- **Sid** — optional Statement ID. Just a human-readable label; use it generously.

```mermaid
flowchart TD
    A[Request arrives] --> B{Explicit Deny in any\napplicable policy?}
    B -- Yes --> D[DENY]
    B -- No --> C{Explicit Allow in any\napplicable policy?}
    C -- Yes --> E[ALLOW]
    C -- No --> D2[DENY\nimplicit default]
```

**Everything is denied unless an Allow says otherwise, and one explicit Deny beats any number of Allows.**

The `Principal` element is present in **resource-based policies** and **trust policies**, but *not* in identity-based policies. If you put `Principal` in a policy you attach to a role or user, the policy will fail validation.

### Identity-based vs resource-based policies

**Identity-based policies** are attached to an IAM identity — a user, group, or role. They define what that identity can do. The identity making the request is implicit; you do not name it.

**Resource-based policies** are attached to the resource itself — most famously the S3 bucket policy, but also SQS queue policies, KMS key policies, Lambda resource policies, and others. They name a Principal (who is allowed) and specify what that principal can do. They can grant access to principals in *other* AWS accounts, which identity-based policies alone cannot do.

For the scenario in this lesson, you only need an identity-based policy on the role. The S3 bucket needs no bucket policy at all as long as the EC2 instance's role has permission and the bucket is not intentionally public.

### How the EC2 instance gets the credentials: the Instance Metadata Service

When you attach an IAM role to an EC2 instance via an *instance profile*, AWS places temporary credentials at a well-known local address inside the instance: `http://169.254.169.254/latest/meta-data/iam/security-credentials/<role-name>`. This address (169.254.169.254) is a link-local address, reachable only from inside the instance — it is not on the internet.

The AWS CLI and all AWS SDKs check this address automatically as part of their credential provider chain. Your application code does not need to retrieve or pass credentials; just instantiate an S3 client normally and the SDK handles the rest.

**IMDSv1 vs IMDSv2.** The original metadata service (v1) responded to a plain HTTP GET with no authentication — any process on the instance (or any server-side request forgery that could reach it from the internet) could pull credentials. IMDSv2 adds a session token: you first make a PUT request to get a token, then include that token as a header in subsequent GET requests. As of mid-2024, newly launched EC2 instance types require IMDSv2 by default. You should enforce IMDSv2 on all instances by setting `HttpTokens = required` in the instance metadata options. The SDKs support IMDSv2 transparently.

```mermaid
sequenceDiagram
    participant App as App/SDK on EC2
    participant IMDS as IMDS (169.254.169.254)
    participant STS as AWS STS
    participant S3 as Amazon S3

    App->>IMDS: PUT /latest/api/token (IMDSv2)
    IMDS-->>App: session token
    App->>IMDS: GET .../security-credentials/<role-name>\n(with token header)
    IMDS->>STS: issues temp credentials for the role
    IMDS-->>App: AccessKeyId, SecretAccessKey, SessionToken
    App->>S3: GetObject (request signed with temp creds)
    S3-->>App: object data, or AccessDenied if out of scope
```

**Your code never sees or handles a secret — the SDK fetches short-lived, auto-rotating credentials from IMDS on every request cycle.**

### Instance profiles

An *instance profile* is the container object that holds an IAM role and allows it to be attached to EC2. The confusion: in the Console, when you create a role for EC2, an instance profile with the same name is created automatically and invisibly. In CloudFormation or the CLI, you must create them as distinct resources. Every EC2 instance can have at most one instance profile (and therefore one role) attached. If you need multiple permission sets, consolidate them into one role.

### Why access keys are the number-one leaked credential

Long-lived access keys (the `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` pair) are a secret that exists outside AWS. Once generated, they must be stored somewhere: an environment variable, a config file, a CI/CD secret. Every one of those storage locations is a potential exposure point. The GitHub secret-scanning team has documented thousands of real AWS key leaks per week. When a key leaks:

1. The attacker has all the permissions of that user or key, indefinitely, until the key is manually rotated or deactivated.
2. Finding the key in logs after the fact is hard.
3. You usually do not know when the exposure started.

Temporary credentials from STS, by contrast, expire on their own. A leaked session token is still bad — but the blast radius is bounded by the TTL and the scope of the role.

---

## The workflow (copy this)

This procedure replaces a hypothetical hardcoded key with a role-backed instance profile and verifies the scope is correct. All AWS CLI commands assume your local machine already has credentials (e.g., via AWS SSO or your own IAM user) with sufficient permissions to manage IAM and EC2.

**Step 1 — Identify (and remove) the hardcoded key**

If your EC2 instance is currently running code that was given `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` in an environment variable, a config file, or baked into AMI user-data: find it and delete it. You will replace it with nothing — the SDK will find credentials on its own via the metadata service.

```bash
# On the instance — check if any key is configured
aws configure list
# Look for "credentials file" or "env" in the "type" column — those are the red flags
```

**Step 2 — Create the permission policy**

Create a file called `s3-readonly-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListTargetBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME"
    },
    {
      "Sid": "ReadObjectsInTargetBucket",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

Replace `YOUR-BUCKET-NAME` with the exact bucket name. Do not use `*` as the resource.

```bash
aws iam create-policy \
  --policy-name AppReadOnlyS3 \
  --policy-document file://s3-readonly-policy.json
# Note the returned Policy ARN — you need it in Step 4
```

**Step 3 — Create the role with a trust policy**

Create a file called `ec2-trust-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

This says: only the EC2 service is allowed to assume this role. No human, no Lambda, no other account — just EC2.

```bash
aws iam create-role \
  --role-name AppEC2Role \
  --assume-role-policy-document file://ec2-trust-policy.json
```

**Step 4 — Attach the permission policy to the role**

```bash
aws iam attach-role-policy \
  --role-name AppEC2Role \
  --policy-arn arn:aws:iam::YOUR-ACCOUNT-ID:policy/AppReadOnlyS3
```

**Step 5 — Create an instance profile and add the role to it**

In the Console this happens automatically. From the CLI, do it explicitly:

```bash
aws iam create-instance-profile \
  --instance-profile-name AppEC2InstanceProfile

aws iam add-role-to-instance-profile \
  --instance-profile-name AppEC2InstanceProfile \
  --role-name AppEC2Role
```

**Step 6 — Attach the instance profile to your EC2 instance**

If the instance is already running:

```bash
aws ec2 associate-iam-instance-profile \
  --instance-id i-0123456789abcdef0 \
  --iam-instance-profile Name=AppEC2InstanceProfile
```

If launching a new instance, use the `--iam-instance-profile` flag in `aws ec2 run-instances`.

**Step 7 — Enable IMDSv2 on the instance**

```bash
aws ec2 modify-instance-metadata-options \
  --instance-id i-0123456789abcdef0 \
  --http-tokens required \
  --http-endpoint enabled
```

**Step 8 — Verify from inside the instance**

SSH in and confirm:

```bash
# Credentials should show source = "iam-role"
aws configure list

# This should succeed
aws s3 ls s3://YOUR-BUCKET-NAME

# This should return an Access Denied error
aws s3 ls s3://some-other-bucket-you-do-not-own
```

The second command failing with `AccessDenied` is the proof that scope is working. An `allow *` policy would let you list any bucket; a scoped ARN stops you at the boundary you drew.

---

## Produce the artifact

The deliverable for this rung is a screenshot or terminal output showing three things side by side:

1. The contents of your `s3-readonly-policy.json` — demonstrating the scoped ARN.
2. `aws s3 ls s3://YOUR-BUCKET-NAME` succeeding from inside the EC2 instance.
3. `aws s3 ls s3://a-different-bucket` returning `An error occurred (AccessDenied)`.

If you want to go further, add a `Condition` element to the policy that restricts access to requests made via a specific VPC endpoint:

```json
{
  "Sid": "ReadObjectsInTargetBucket",
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*",
  "Condition": {
    "StringEquals": {
      "aws:SourceVpc": "vpc-0123456789abcdef0"
    }
  }
}
```

This means even if the credentials leaked outside the VPC, they could not call S3 — the condition would always fail.

---

## Pitfalls

**Pitfall 1: Using `"Resource": "*"` out of habit.**
This is the single most common mistake when writing a first IAM policy. A wildcard resource grants the action against *everything in your account* (and for some actions, across accounts). Always ask: "Do I actually need this action against every resource?" The answer is almost always no. Scope to the specific ARN.

*Fix:* For S3, remember that `ListBucket` targets the bucket ARN and `GetObject` targets the objects ARN (with `/*` at the end). They are different. Both need to be listed explicitly.

**Pitfall 2: Forgetting the trust policy.**
Creating an IAM policy and attaching it to a role is not enough. If the trust policy does not name the right principal, nothing can assume the role, and the EC2 instance will behave as though it has no credentials at all. The SDK will silently fail over to other credential sources (environment variables, `~/.aws/credentials`), which may hide the problem.

*Fix:* Always check `aws iam get-role --role-name AppEC2Role` and inspect the `AssumeRolePolicyDocument` to confirm it says `"Service": "ec2.amazonaws.com"`.

**Pitfall 3: Confusing the role with the instance profile.**
In the Console, AWS auto-creates a matching instance profile when you create an EC2 role and presents it as one step. In the CLI or CloudFormation, the instance profile is a separate resource (`AWS::IAM::InstanceProfile`). Forgetting to create it or add the role to it results in `aws ec2 associate-iam-instance-profile` failing with a "NoSuchEntity" error.

*Fix:* In CloudFormation, explicitly declare both `AWS::IAM::Role` and `AWS::IAM::InstanceProfile`, and reference the role in the instance profile's `Roles` property.

**Pitfall 4: `s3:ListBucket` vs `s3:ListAllMyBuckets`.**
`s3:ListBucket` lists the *objects inside a named bucket*. `s3:ListAllMyBuckets` lists the *bucket names in your account*. They sound similar. If you grant only `s3:GetObject`, the `aws s3 ls s3://my-bucket` command will return `AccessDenied` even though you can read objects — because listing is a separate permission.

*Fix:* For a read-only "the app needs to read files from a bucket" use case, grant `s3:GetObject` (objects ARN) and `s3:ListBucket` (bucket ARN) together.

**Pitfall 5: Leaving IMDSv1 enabled.**
SSRF (server-side request forgery) vulnerabilities in application code have been used to exfiltrate AWS credentials via the metadata service. IMDSv1 requires only a plain GET to `169.254.169.254` — no authentication. A vulnerable HTTP client in your app can be weaponized by an attacker to fetch those credentials.

*Fix:* Set `HttpTokens = required` at launch, or enforce it account-wide via a Service Control Policy that denies launching instances without `HttpTokens: required`. The AWS SDKs (v2+) and CLI support IMDSv2 automatically.

**Pitfall 6: Thinking "least privilege" is a one-time setup.**
Permissions tend to accumulate. A developer adds `s3:*` to unblock themselves during a debug session and never removes it. IAM Access Analyzer, AWS Config rules, and the IAM console's "Last accessed" column all give you data on which permissions have never been used. That data is actionable.

*Fix:* Periodically audit roles with AWS IAM Access Analyzer and generate a least-privilege policy from actual CloudTrail activity. The Console can generate a policy suggestion based on 90 days of observed usage.

**Pitfall 7: Storing credentials in the AMI or user-data.**
EC2 user-data is visible to anyone who can describe the instance. AMI metadata is persisted and shared if you share or copy the AMI. Both are common accidental credential-baking locations.

*Fix:* No credentials belong in user-data or baked into an AMI. If a bootstrap script needs to pull a secret (like a database password), it should call AWS Secrets Manager or SSM Parameter Store *using the instance's role* — not with a static key.

---

## Terms used

- **IAM (Identity and Access Management)** — The AWS service that controls who (users, roles, services) can do what (actions) to which resources, and under what conditions.

- **IAM User** — A persistent identity with a name, password, and optional long-term access keys. Appropriate only for humans who cannot federate through SSO.

- **IAM Group** — A named collection of IAM users that share attached policies. Groups cannot be used by services or assumed programmatically.

- **IAM Role** — An identity with no permanent credentials. Assumed by a principal (a service, a user, another account) to obtain temporary credentials via STS. The correct identity primitive for all non-human access.

- **Trust Policy** — A resource-based policy attached to an IAM role that specifies who is allowed to call `sts:AssumeRole` on it. The Principal in a trust policy can be a service, user, role, or account.

- **Permission Policy** — A policy attached to an identity (user, group, or role) that defines what API actions the identity can perform and against which resources.

- **STS (Security Token Service)** — The AWS service that issues temporary credentials. Called implicitly when EC2 retrieves credentials from IMDS, and explicitly when you call `AssumeRole`.

- **Temporary Credentials** — A three-part credential set (access key ID, secret access key, session token) with a built-in expiration time. Issued by STS. Cannot be used without the session token.

- **Instance Profile** — A container object that holds exactly one IAM role and allows it to be associated with an EC2 instance. In the Console, created automatically when you create an EC2 role; in CLI/CloudFormation, a distinct resource.

- **IMDS (Instance Metadata Service)** — A link-local HTTP endpoint inside every EC2 instance at `169.254.169.254`. Serves instance metadata including temporary IAM role credentials. IMDSv2 adds a session token for security.

- **IMDSv2** — The current and recommended version of IMDS. Requires a pre-flight PUT request to obtain a session token before metadata can be retrieved. Mitigates SSRF-based credential theft.

- **ARN (Amazon Resource Name)** — A globally unique identifier for any AWS resource, in the form `arn:aws:service:region:account-id:resource`. Used in policy `Resource` fields to scope permissions precisely.

- **Least Privilege** — The principle of granting only the minimum permissions necessary for a task, scoped to the minimum resources, for the minimum duration.

- **Identity-based policy** — A policy attached to an IAM identity. Defines what actions that identity can take. No `Principal` element.

- **Resource-based policy** — A policy attached to a resource (e.g., an S3 bucket policy). Names a `Principal` (who is allowed) and defines what that principal can do. Can grant cross-account access.

- **Condition** — An optional element in a policy statement that restricts when the statement applies, using context keys (source IP, VPC, MFA presence, request time, etc.).

- **Access Key** — A long-lived API credential consisting of an Access Key ID and Secret Access Key. Associated with an IAM user. The primary source of credential leaks; avoid for all non-human use cases.

- **IAM Access Analyzer** — An AWS service that identifies resources shared with external principals and can generate least-privilege policy suggestions based on observed CloudTrail activity.

---

## Going deeper

**IAM policy simulator** — Before attaching a policy to a role in production, test it with the IAM Policy Simulator in the Console. It evaluates a simulated request against all applicable policies and tells you Allow or Deny with the reason. Essential for debugging "why is this still denied?"

**Permissions boundaries** — An advanced IAM feature that sets the maximum permissions an identity-based policy can grant to a role. Used primarily to delegate IAM administration safely: you can let a developer create roles, but a permissions boundary ensures no role they create can exceed a ceiling you define. This is a rung 8 topic, but worth knowing exists.

**IAM Access Analyzer policy generation** — In the Console, navigate to a role's "Generate policy" option. It examines up to 90 days of CloudTrail events and produces a least-privilege policy based on what the role actually called. Run this quarterly on your production roles.

**AWS Organizations Service Control Policies (SCPs)** — Organization-wide guardrails that cap what any identity in a member account can do, regardless of what IAM policies say. An SCP `Deny` is the highest-precedence deny in the policy evaluation chain. Covered in rung 8.

**Cross-account role assumption** — The ExternalId condition key in a trust policy prevents the "confused deputy" problem: when a third party (SaaS vendor, partner) assumes a role in your account, requiring them to pass a secret ExternalId you both share prevents a compromised vendor from pivoting into other customers' accounts. A two-line Condition block in the trust policy is all it takes.

**What to read:**
- AWS documentation: *IAM Identities (users, user groups, and roles)* — the canonical reference.
- AWS documentation: *Policies and permissions in IAM* — the full grammar of the JSON policy language.
- AWS Security Blog: *Techniques for writing least privilege IAM policies* — real-world examples.

**Bridge to rung 4:** The next lesson covers managed databases and stateful services — RDS, DynamoDB, Aurora. Every database connection in AWS passes through IAM in some form: RDS IAM authentication lets you skip password management entirely for database users, and DynamoDB fine-grained access control lets you scope a policy to individual table items. The role and policy mechanics you learned here carry forward directly — same JSON grammar, same ARN scoping, just applied to database resources instead of S3.
