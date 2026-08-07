# The Account, the Console, and the Shared Responsibility Line

> **Everything is an API call**: AWS is a global API surface, and the Console, CLI, and SDK are three ways to call the same endpoints — securing that surface starts the moment you create an account.

**Tier:** Beginner  ·  **Lesson handle:** Lock down a fresh account — MFA on root, an IAM admin identity for daily work, a billing alarm, and the same `DescribeRegions` call run three ways to prove they all hit one API.

---

## Intuition

Imagine a managed data center where you rent space. There is a hard physical fence: the building, the power, the cooling, the locks on the server room door. That is the landlord's problem. But once you are inside your cage, what you mount in the rack, how you cable it, which ports you leave open, whether you put a padlock on the cabinet — that is entirely yours. The landlord cannot see your passwords and will not save you from running an open SSH port.

AWS is the same arrangement, scaled to planetary size and automated. The "fence" is called the **Shared Responsibility Model**, and the line it draws is one of the most important mental models in cloud engineering. AWS secures *of* the cloud: the physical facilities, the hypervisor, the global fiber, the managed service hardware. You secure *in* the cloud: your operating systems, your firewall rules, your IAM policies, your S3 bucket permissions, your encryption keys.

Here is the second core mental model: the AWS Console, the AWS CLI, and the AWS SDKs are not different systems. They are three different keyboards attached to the same piano. Every click you make in the Console's EC2 panel, every `aws ec2 describe-instances` you type in the terminal, every `boto3.client('ec2').describe_instances()` call in your Python script — each one is serialized into an HTTPS request, signed with your credentials, and dispatched to the same regional API endpoint. The Console just generates those calls on your behalf and renders the JSON response as a web page. Understanding this collapses a lot of perceived complexity: there are no "Console-only" features or "CLI-only" behaviors. There is only the API.

```mermaid
sequenceDiagram
    participant You
    participant Console as Management Console (browser)
    participant CLI as AWS CLI
    participant SDK as SDK (boto3, etc.)
    participant API as ec2.us-east-1.amazonaws.com

    You->>Console: click "Regions and Zones"
    Console->>API: POST / DescribeRegions (SigV4-signed)
    You->>CLI: aws ec2 describe-regions
    CLI->>API: POST / DescribeRegions (SigV4-signed)
    You->>SDK: ec2.describe_regions()
    SDK->>API: POST / DescribeRegions (SigV4-signed)
    API-->>Console: same JSON response
    API-->>CLI: same JSON response
    API-->>SDK: same JSON response
```

**Console, CLI, and SDK are three keyboards on one piano — they all end up signing and sending the identical API call.**

The third mental model for this rung: AWS is organized geographically, not as one global monolith. Every API call you make is scoped to a **Region** — a named geographic cluster like `us-east-1` (Northern Virginia) or `eu-west-1` (Ireland). Resources you create in one Region generally stay there and are invisible from others. This matters immediately for security (billing alarms live in `us-east-1`), for latency (pick the Region closest to your users), and for compliance (some regulations require data to stay in a specific country).

---

## What's actually happening

### The global footprint

As of mid-2026, AWS operates more than 38 Regions, comprising over 120 Availability Zones, with several more announced. Each Region is a collection of at least three **Availability Zones (AZs)** — physically separate data centers within a geographic area, close enough for synchronous replication (low single-digit millisecond round-trips) but far enough apart that a power failure, flood, or fire in one does not take down the others. AZs are the unit of fault isolation inside a Region.

Beyond Regions and AZs, AWS runs **edge locations** (also called Points of Presence) in hundreds of cities worldwide. These serve Amazon CloudFront (CDN), Route 53 (DNS), and AWS Global Accelerator. Edge locations are not full Regions — you cannot launch EC2 instances there — but they are the outermost layer of the infrastructure that makes global content delivery fast.

When you pick `us-east-1` as your Region, your API requests go to endpoints like `ec2.us-east-1.amazonaws.com`. The URL is the address, your IAM credentials are the key, and the JSON body is the command. Every service in that Region is reachable this way.

### The Shared Responsibility Model in detail

AWS publishes a diagram that splits responsibility along a service-type axis. The split is different depending on whether you are using infrastructure services (EC2), container services (RDS), or abstracted services (S3, Lambda):

- **Infrastructure services (EC2):** AWS manages physical host, hypervisor, and network fabric. You manage guest OS, patches, firewall rules (security groups), application, and data.
- **Container services (RDS, Elastic Beanstalk):** AWS takes the OS and database engine patching. You manage network access, encryption at rest and in transit, database user permissions, and backup configuration.
- **Abstracted services (S3, DynamoDB, Lambda):** AWS manages almost everything underneath. You manage data classification, IAM policies, bucket/function permissions, and encryption settings.

| Service type | Example | AWS manages | You manage |
|---|---|---|---|
| Infrastructure | EC2 | Physical host, hypervisor, network fabric | Guest OS, patches, security groups, app, data |
| Container | RDS, Elastic Beanstalk | OS and database engine patching | Network access, encryption, DB user permissions, backups |
| Abstracted | S3, DynamoDB, Lambda | Almost everything underneath | Data classification, IAM policies, resource permissions, encryption settings |

**The more managed the service, the less OS work you do — but your IAM and data responsibilities never shrink to zero.**

The key insight: the more managed the service, the less OS-level work you do, but your IAM and data configuration responsibilities stay constant or grow. A misconfigured S3 bucket policy can expose everything even though AWS has perfect uptime. The security line does not disappear as services become more managed — it shifts.

### The root user vs. IAM identities

Every AWS account is created with a single **root user**, identified by the email address you used to sign up. The root user is omnipotent — no IAM policy can restrict it. It can delete the account, remove all IAM users, cancel Support plans, and close billing. This is both its purpose and its danger.

AWS's current guidance (enforced as of mid-2025) is unambiguous: MFA is now mandatory for root users across all account types. AWS has begun automatically enforcing this for member accounts in Organizations. The root user should be used for approximately six tasks that literally require it (change account email, close account, restore access when all IAM admin users are locked out, change Support plan, enable Organizations, and a handful of marketplace and tax settings). For everything else — including daily administration — you use an **IAM identity**.

An IAM identity can be one of three things:
1. **IAM user** — a long-lived identity with permanent credentials (username/password and/or access keys). Still exists and works, but AWS's current best-practice guidance discourages creating IAM users for human access. Use roles and federation instead.
2. **IAM role** — an identity with no permanent credentials. A principal (a person, another AWS service, a CI system) *assumes* the role and receives temporary credentials good for 15 minutes to 12 hours. This is the correct model.
3. **IAM Identity Center (formerly AWS SSO)** — the recommended approach for new accounts. You create users in Identity Center, federate with your corporate IdP (Entra ID, Okta, Google Workspace), and assign permission sets that map to roles in target accounts. Humans never hold long-term AWS access keys.

```mermaid
flowchart TD
    A[Every AWS account] --> B[Root user\nomnipotent, MFA mandatory]
    B -->|break-glass tasks only| C[~6 root-only tasks:\nclose account, change email,\nrestore locked-out access, etc.]
    A --> D[IAM identity\nfor everyday work]
    D --> E[IAM user\nlong-lived credentials\ndiscouraged for humans]
    D --> F[IAM role\nno permanent creds\nassumed, temporary — correct model]
    D --> G[IAM Identity Center\nfederated SSO\nrecommended for new accounts]
```

**Root is for break-glass only; daily work always goes through an IAM identity — ideally a role or Identity Center, not a long-lived IAM user.**

For a brand-new solo account without a corporate IdP, the pragmatic setup is: lock root behind hardware MFA, create a single IAM user or Identity Center user with AdministratorAccess for daily work, and never let access keys for that user leave your machine unencrypted.

### The control plane: Console, CLI, SDK

Every action in AWS goes through one of these three surfaces, all backed by the same set of HTTPS endpoints:

**The Management Console** is a browser application at `console.aws.amazon.com`. It authenticates you (IAM or SSO), discovers your permissions, and translates UI interactions into API calls. It is the right tool for exploration, learning a new service's concepts, and one-off manual operations. It is the wrong tool for repeatable infrastructure.

**The AWS CLI** is a Python-based command-line tool (`aws`) that signs API requests using credentials from your environment (`~/.aws/credentials`, environment variables, or instance metadata). `aws ec2 describe-regions` makes exactly the same API call as clicking the region selector in the Console, but the output is JSON you can pipe, script, and version-control. Install it from the official AWS documentation for your OS.

**The AWS SDKs** (boto3 for Python, aws-sdk for JavaScript/TypeScript, the Java/Go/Rust/etc. equivalents) are libraries that wrap the same API calls in language-native functions. `boto3.client('ec2').describe_regions()` hits the same endpoint as the CLI call above and the Console click. The SDK is the right tool for application code, automation, and Infrastructure as Code tooling that calls AWS APIs directly.

The request lifecycle for all three is identical: construct the API call → sign it with AWS Signature Version 4 (SigV4) using your credentials → send it over HTTPS to the regional endpoint → receive a JSON response → handle errors. The Console hides all of this; the CLI and SDK expose it progressively.

### Billing and the Free Tier

AWS bills per-resource, per-second or per-request or per-GB, depending on the service — check current AWS pricing pages for exact numbers, as they change. The **Free Tier** offers three types of free usage on a new account:

- **Always free:** certain services up to a monthly limit that never expires (Lambda invocations, DynamoDB read/write units, CloudWatch metrics, etc.)
- **12 months free:** services free for the first 12 months after account creation at defined limits (EC2 t2.micro/t3.micro hours, S3 storage, RDS db.t3.micro, etc.)
- **Trials:** short-term free usage for specific new services

The danger is that Free Tier limits are easy to blow past. Leaving an EC2 instance running past the monthly free hours, or accidentally creating resources in multiple Regions (where you forget about the ones in `ap-southeast-1`), generates real charges. Setting a billing alarm before you do anything else is not paranoia — it is a prerequisite.

Billing metrics in CloudWatch are stored exclusively in the `us-east-1` Region and represent worldwide account charges. You must switch to us-east-1 to create billing alarms, regardless of where your resources live.

### The AWS Health Dashboard

There are two faces of the AWS health system:

- **Service Health (public):** `health.aws.amazon.com` — visible to anyone without login, shows current and historical status of every AWS service in every Region. This is your first stop when something breaks and you suspect the platform.
- **Your Account Health (personal):** The "AWS Health" section inside your Console, shows events that actually affect *your* resources — scheduled maintenance windows, service disruptions impacting your specific instances, notices about upcoming API deprecations in services you use. You can route these to EventBridge for automated alerting.

The distinction matters in practice: the public dashboard can show "all green" for a Region while your specific account has an issue with a service you are using (capacity constraints, account-level limits hit, etc.). Check both when diagnosing outages.

---

## The workflow (copy this)

This is the setup sequence for a brand-new AWS account. Run it before creating any other resources. Steps 1–5 take about 30 minutes; step 6 is a 5-minute proof exercise.

**Prerequisites:** A phone or hardware key for MFA. The AWS CLI installed locally. Python 3.8+ and boto3 for the SDK step.

---

**Step 1 — Create the account and immediately lock root**

1. Sign up at `aws.amazon.com`. Use an email alias you control (`aws-root@yourcompany.com` or a personal equivalent) — not your daily email. Write down the root email and a strong password in a password manager.
2. Log in as root. Navigate to your account name (top-right) → **Security credentials**.
3. Under "Multi-factor authentication (MFA)", click **Assign MFA device**.
4. Choose your device type:
   - **Authenticator app** (TOTP): Google Authenticator, Authy, 1Password — scan the QR code and enter two consecutive codes to verify.
   - **Security key / passkey** (FIDO2 hardware key, e.g., YubiKey): AWS's strongly preferred option. Plug it in and follow the browser prompt.
   - You can register up to 8 MFA devices. Register at least two (a hardware key + an authenticator app) if you can.
5. Verify MFA is active: sign out, sign back in as root. You should be prompted for your second factor.
6. Sign out of root immediately. You are done with root for a long time.

---

**Step 2 — Enable billing alerts**

You must do this while signed in as root the first time, or as an IAM user with billing permissions after enabling delegated billing access.

1. Go to **Billing and Cost Management → Billing Preferences**.
2. Under "Alert preferences", click **Edit** and enable both:
   - "Receive AWS Free Tier usage alerts" — sends an email when you approach Free Tier limits.
   - "Receive CloudWatch billing alerts" — enables the billing metric in CloudWatch.
3. Save. This populates the `AWS/Billing` CloudWatch namespace in `us-east-1`.

---

**Step 3 — Create a billing alarm in CloudWatch**

1. Switch your Console Region to **US East (N. Virginia) / us-east-1**. Billing metrics are only available here.
2. Open CloudWatch → **Alarms → Create alarm**.
3. Click **Select metric → Billing → Total Estimated Charge**.
4. Select the metric with currency USD and click **Select metric**.
5. Set the threshold: "Greater than" a dollar amount you are comfortable with (e.g., $5 or $10 for a new account — whatever makes a surprise charge visible).
6. Under "Notification", create or select an SNS topic that sends email to your address. Confirm the subscription email.
7. Name the alarm `billing-alert-monthly-threshold`. Create it.

You now have a financial tripwire. Any month your account charges exceed your threshold, you get an email.

---

**Step 4 — Create your daily-use IAM admin identity**

For a new single-person account without a corporate IdP, an IAM user with console access is the pragmatic starting point. (In a team or organization context, you would use IAM Identity Center instead — see Going Deeper.)

1. Open **IAM → Users → Create user**.
2. Name it something like `admin-yourname`. Enable **console access**.
3. Set a strong password; require a password reset on first login if you like (you're the only user, so optional).
4. On the permissions page, choose **Attach policies directly** and attach `AdministratorAccess`. (You will replace this with a more targeted policy once you learn IAM in rung 3; for now this is appropriate for a single-person admin account.)
5. Enable MFA on this user too: navigate to the user → **Security credentials → Assign MFA device**. Use your authenticator app (reserve the hardware key for root).
6. If you want CLI access, create access keys: **Security credentials → Create access key → Command Line Interface**. Download the CSV and run `aws configure` on your local machine, pasting in the key ID and secret. Set your default Region.

Sign out of root entirely. From this point forward, you log in as this IAM user or use its access keys.

---

**Step 5 — Verify your setup**

- Sign into the Console as your IAM user (not root). Confirm you can access EC2, S3, IAM.
- Check **IAM → Dashboard**: the Security Recommendations section should show no critical issues (root MFA enabled, no root access keys, etc.).
- Check **Cost Management → Budgets** or **CloudWatch → Alarms** and confirm your billing alarm is in an OK state.

---

**Step 6 — Run the same call three ways**

This is the rung's proof artifact. The goal: run `ec2:DescribeRegions` from the Console, the CLI, and the SDK, and observe that you get the same list back from all three.

See the next section for the exact commands.

---

## Produce the artifact

### The three-way DescribeRegions proof

**Via the Console:**

1. Log in as your IAM user.
2. Navigate to **EC2 → (left sidebar) → Regions and Zones** — or simply open `https://us-east-1.console.aws.amazon.com/ec2/v2/home?region=us-east-1#Settings:tab=zones`.
3. You will see a table of AWS Regions with their status (enabled/disabled for your account). The Console made a `DescribeRegions` API call to render this page.

Alternatively: in the Console, open **CloudShell** (the terminal icon in the top nav bar, requires no local setup) and run the CLI command from there.

**Via the CLI:**

```bash
aws ec2 describe-regions --output table
```

Expected output (truncated):
```
-----------------------------------------------------------
|                     DescribeRegions                     |
+----------------------------------------------------------+
||                        Regions                        ||
|+-------------------+---------------------+------------+|
||    Endpoint       |      RegionName      | OptInStatus||
|+-------------------+---------------------+------------+|
||  ec2.af-south-1.amazonaws.com  |  af-south-1  |  not-opted-in  ||
||  ec2.ap-east-1.amazonaws.com   |  ap-east-1   |  not-opted-in  ||
||  ec2.us-east-1.amazonaws.com   |  us-east-1   |  opt-in-not-required  ||
...
```

To filter to only opted-in Regions:
```bash
aws ec2 describe-regions \
  --filters "Name=opt-in-status,Values=opt-in-not-required,opted-in" \
  --query "Regions[*].RegionName" \
  --output text
```

**Via the SDK (Python / boto3):**

```python
import boto3

ec2 = boto3.client('ec2', region_name='us-east-1')
response = ec2.describe_regions(
    Filters=[{'Name': 'opt-in-status', 'Values': ['opt-in-not-required', 'opted-in']}]
)

for region in sorted(response['Regions'], key=lambda r: r['RegionName']):
    print(f"{region['RegionName']:20s}  {region['OptInStatus']}")
```

Run this with `python3 describe_regions.py` (assumes `boto3` is installed: `pip install boto3`).

**What to verify:** All three outputs list the same Regions. The CLI and SDK outputs should be identical JSON structures — the `--output table` flag is just a display formatter. The Console is rendering the same JSON data as a web UI. All three are calling `ec2.us-east-1.amazonaws.com` → `POST / HTTP/1.1` with action `DescribeRegions` in the request body.

### The account security checklist (your artifact)

Save this as a markdown file or text document alongside your account notes:

```markdown
## Account Foundations Checklist

### Root user
- [ ] Root MFA enabled (hardware key preferred, or TOTP authenticator)
- [ ] Root access keys: NONE (verify in IAM → Security credentials)
- [ ] Root email stored in password manager, not daily-use inbox
- [ ] Root usage: only for break-glass scenarios

### Daily admin identity
- [ ] IAM user (or Identity Center user) created for daily use
- [ ] MFA enabled on daily-use identity
- [ ] Access keys stored in ~/.aws/credentials (never hardcoded in code)
- [ ] `aws configure list` shows correct profile and region

### Billing
- [ ] Free Tier usage alerts enabled (Billing Preferences)
- [ ] CloudWatch billing alerts enabled (Billing Preferences)
- [ ] Billing alarm created in us-east-1 with SNS email notification
- [ ] Subscription email confirmed

### Verification
- [ ] aws ec2 describe-regions returns expected output
- [ ] boto3 describe_regions() returns same list
- [ ] Console EC2 → Regions shows same list
- [ ] IAM Dashboard shows no critical security recommendations
```

---

## Pitfalls

**Pitfall: Using the root user for daily work.**
You log in as root to set up the account and never bother creating an IAM user because "it's just me." Then you accidentally generate root access keys, or your session token gets phished, or you run a destructive CLI command with full root privileges. Fix: the moment you finish the root-MFA setup, create the IAM user and never log in as root again. Most AWS-savvy engineers go weeks or months without touching root credentials.

**Pitfall: Forgetting to confirm the SNS email subscription for billing alerts.**
You create the billing alarm, the email arrives, you ignore it. The alarm exists but the SNS topic has no confirmed subscriber, so the notification goes nowhere. Fix: open the email from `no-reply@sns.amazonaws.com` immediately after creating the alarm and click the confirmation link. Then test by temporarily lowering the threshold, waiting for the alarm to fire, raising it back.

**Pitfall: Billing metric not visible in CloudWatch.**
You navigate to CloudWatch → Metrics → Billing and see nothing. The billing preferences opt-in is the prerequisite. Fix: go to Billing and Cost Management → Billing Preferences and confirm "Receive CloudWatch billing alerts" is enabled. The metric appears within a few hours of opt-in.

**Pitfall: Billing alarm created in the wrong Region.**
You are working in `us-west-2` and create the billing alarm there. It does not fire because billing metrics are only populated in `us-east-1`. Fix: always switch to us-east-1 before creating billing alarms, regardless of where your other resources live.

**Pitfall: Root access keys exist.**
During account creation, or in a moment of "I'll fix this later," root access keys are created. This is the single most dangerous credential in cloud computing — root keys with no IAM policy guardrails whatsoever. Fix: navigate to the root user's Security credentials page and delete any access keys that exist. Verify the IAM Dashboard shows "No root access keys."

**Pitfall: Treating Regions as equivalent.**
You put resources in `us-east-1` because the default, then forget you also created an S3 bucket in `eu-central-1` while clicking around. Resources in other Regions are billing you and are not visible in the us-east-1 console view. Fix: use the Resource Groups → Tag Editor or AWS Config (rung 7) to see all resources globally. For now: always check the Region indicator (top-right of the Console) before creating anything.

**Pitfall: Sharing access keys in code or `.env` files committed to git.**
You run `aws configure` and then accidentally add `~/.aws/credentials` to a public GitHub repo, or paste access key values into application code. AWS has an automated key scanner on GitHub that detects and alerts on exposed keys. Fix: store credentials only in `~/.aws/credentials` (which should be in your `.gitignore` globally), use environment variables for CI/CD, and use IAM roles for anything running inside AWS. Never put `AWS_SECRET_ACCESS_KEY` in source code.

**Pitfall: MFA on root but not on the daily IAM user.**
You carefully hardware-key the root user and then leave the IAM admin user unprotected. If those access keys leak, an attacker has AdministratorAccess. Fix: enable MFA on every identity that has elevated permissions. For the IAM user approach, you can enforce this with an IAM policy that denies all actions unless MFA is present in the session.

---

## Terms used

- **AWS Region**: A named geographic cluster of AWS data centers (e.g., `us-east-1`, `eu-west-1`). Resources and API calls are scoped per-Region. Regions are independent; failure in one does not affect others.

- **Availability Zone (AZ)**: A physically separate data center (or cluster of data centers) within a Region, with independent power and networking. At least three per Region. Named like `us-east-1a`, `us-east-1b`, `us-east-1c`.

- **Edge location / Point of Presence (PoP)**: A smaller AWS facility in a major city used by CloudFront, Route 53, and Global Accelerator for content caching and low-latency DNS. Not a full Region; no compute services.

- **Shared Responsibility Model**: AWS's contract with customers dividing security duties. AWS secures *of* the cloud (physical infrastructure, hypervisor, managed service hardware). Customers secure *in* the cloud (OS, apps, data, IAM policies, network config).

- **Root user**: The identity tied to the AWS account email address. Omnipotent — no policy can restrict it. Should be used only for account-level administrative tasks, never for daily work, and always protected by MFA.

- **IAM (Identity and Access Management)**: AWS's service for managing who can do what. Provides users, roles, policies, and groups. Enforces least-privilege access control.

- **IAM user**: A long-lived identity with a username/password and optional access keys. AWS's current guidance recommends using roles/federation for human access instead, but IAM users remain common in single-person or legacy setups.

- **IAM role**: An identity with no permanent credentials. Assumed by a principal (person, service, EC2 instance) to receive temporary credentials. The correct model for granting AWS access.

- **IAM Identity Center**: AWS's managed SSO service (formerly AWS SSO) for human federated access to multiple accounts. The recommended approach for teams and organizations.

- **MFA (Multi-Factor Authentication)**: A second proof of identity beyond password. AWS supports TOTP authenticator apps, FIDO2 hardware security keys, and synced passkeys. Hardware FIDO2 keys are AWS's strongly preferred option.

- **Access keys**: A key ID + secret key pair used to authenticate programmatic API calls (CLI, SDK). Long-lived and should be treated like a password. Not appropriate for workloads running inside AWS — use roles instead.

- **Management Console**: The browser-based GUI at `console.aws.amazon.com`. A web application that makes API calls on your behalf and renders responses as a UI.

- **AWS CLI**: A command-line tool (`aws`) that makes signed HTTPS calls to AWS API endpoints. The same API calls as the Console, but scriptable.

- **AWS SDK**: A language-native library (boto3 for Python, aws-sdk for JS/TS, etc.) that wraps AWS API calls. Same endpoints as CLI and Console.

- **SigV4 (Signature Version 4)**: AWS's request-signing protocol. Every API call is signed with your credentials using SigV4, which proves identity and prevents tampering.

- **Free Tier**: A set of per-service usage limits that AWS offers at no charge, split into always-free, 12-months-free, and short-term trial categories.

- **CloudWatch**: AWS's metrics, logs, alarms, and dashboards service. Billing alarms are a CloudWatch alarm on the `AWS/Billing` metric namespace.

- **SNS (Simple Notification Service)**: A pub/sub messaging service. CloudWatch alarms send notifications to SNS topics, which fan out to email subscribers, Lambda functions, etc.

- **AWS Health Dashboard**: Two-part dashboard: public Service Health (`health.aws.amazon.com`) showing platform-wide status, and your personal Account Health showing events affecting your specific resources.

- **`ec2:DescribeRegions`**: The AWS EC2 API action that lists Regions and their opt-in status. Used here as a proof that Console, CLI, and SDK all hit the same API.

---

## Going deeper

**Immediate practice:**
- Read the [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) official page — it includes service-level diagrams that clarify how responsibility shifts for EC2 vs RDS vs S3.
- Read [Security best practices in IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) — the canonical AWS guidance for credential hygiene.
- Explore the [AWS Global Infrastructure map](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/) and note the Regions relevant to your work.

**Recommended next reads:**
- AWS Well-Architected Framework — Security Pillar (free whitepaper): shared responsibility in the context of the five pillars.
- AWS CLI Getting Started guide: how to configure profiles, assume roles from the CLI, and output formatting.
- boto3 Quickstart: credential chain resolution (how boto3 picks up credentials from env, config file, instance metadata in that order).

**What to watch for in rung 2:**
Rung 1 established that you interact with AWS through API calls scoped to a Region. Rung 2 — *The Three Primitives: Compute, Storage, and a Network to Put Them In* — introduces the irreducible building blocks you will actually deploy inside those Regions. The moment you launch your first EC2 instance, everything from this rung becomes load-bearing: which Region it lives in, which IAM identity has permission to launch it, whether your billing alarm will catch the cost if you forget to stop it. The "every action is an API call" and "security is your responsibility in the cloud" mental models apply to every resource from here forward.
