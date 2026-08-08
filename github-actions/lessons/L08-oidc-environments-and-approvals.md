# Keyless Deploys: OIDC, Environments, and Approval Gates
> **Stop storing cloud keys**: Configure OIDC so GitHub mints a short-lived token your cloud trusts, then gate the deploy behind a protected environment that requires a human to approve.

**Tier:** Advanced  ·  **Lesson handle:** Configure a protected `production` environment with a required reviewer, wire a deploy job to that environment, and replace a stored cloud secret with an OIDC token exchange (`id-token: write` plus a cloud-side trust policy scoped to the environment) — then trigger a deploy and show it pausing for approval before assuming cloud credentials with no long-lived key stored anywhere.

---

## Intuition

Imagine you are the security guard at a government building. The old system hands every contractor a physical master key — if they lose it, or if someone picks their pocket, that key works until you manually revoke it. You have no way of knowing whether the person using the key is the original contractor or a thief. You issued the key weeks ago and have no record of what it opened since.

The new system works differently. When a contractor arrives, they present a photo ID badge issued by a trusted authority — the staffing agency. You call the agency, they confirm the badge is valid and that this particular contractor is authorized to enter the server room on this specific day for this specific project. You issue a temporary visitor pass that expires in one hour and is stamped with the room numbers they can enter. When the hour is up, the pass is worthless. There are no master keys to steal.

OpenID Connect (OIDC) is the new system. GitHub is the staffing agency. Your cloud provider is the security guard. The temporary visitor pass is the short-lived access token. The stamped room numbers are the claims — repo name, branch, environment — that scope exactly what the token can do.

The other half of this lesson is the approval gate. Even with a perfectly secure key system, you probably want a human to confirm that deploying to production right now is intentional. GitHub Environments are the mechanism: you declare a `production` environment with required reviewers, and any job that targets that environment pauses and sends a notification. Nobody gets a visitor pass until a reviewer clicks Approve.

Together — OIDC eliminating long-lived secrets, environments gating the deploy with human sign-off — you get what the security community calls defense in depth: the credentials are safe even if the workflow file is compromised, and the deploy still requires deliberate human intent.

---

## What's actually happening

### The OIDC handshake in detail

When a workflow job runs and has `id-token: write` permission, GitHub's OIDC provider generates a **JSON Web Token (JWT)** and makes it available to the runner via the `ACTIONS_ID_TOKEN_REQUEST_URL` and `ACTIONS_ID_TOKEN_REQUEST_TOKEN` environment variables. Actions like `aws-actions/configure-aws-credentials` and `google-github-actions/auth` call that endpoint on your behalf, receive the JWT, and then exchange it with the cloud provider.

The JWT is signed by GitHub and contains **claims** — structured assertions about the context of the run:

| Claim | Example value |
|---|---|
| `iss` (issuer) | `https://token.actions.githubusercontent.com` |
| `sub` (subject) | `repo:acme/myapp:environment:production` |
| `repository` | `acme/myapp` |
| `ref` | `refs/heads/main` |
| `environment` | `production` |
| `job_workflow_ref` | `acme/myapp/.github/workflows/deploy.yml@refs/heads/main` |
| `aud` (audience) | cloud-provider-specific |

The cloud provider — AWS, GCP, Azure, or others — has been configured ahead of time to **trust** the GitHub OIDC issuer. When it receives the JWT, it:

1. Verifies the signature against GitHub's published public keys (available at the OIDC discovery URL).
2. Checks the claims against the **trust policy** you configured. A trust policy says something like: "I will issue credentials to any token from `token.actions.githubusercontent.com` where `sub` equals `repo:acme/myapp:environment:production`."
3. If the claims match, it mints a short-lived credential — an AWS session token, a GCP access token — scoped to the IAM role or service account you specified.

That credential expires automatically. No rotation scripts. No secret stored in GitHub. No blast radius if someone exfiltrates the workflow file — the JWT they see in logs has already expired, and future JWTs will only be issued to the real runner in the real context.

```mermaid
sequenceDiagram
    participant W as Workflow job
    participant G as GitHub OIDC provider
    participant C as Cloud provider

    W->>G: Request JWT (id-token, write)
    G-->>W: Signed JWT with claims (sub, repository, ref, environment)
    W->>C: Present JWT, request credentials
    C->>C: Verify signature against GitHub's public keys
    C->>C: Check claims against trust policy
    alt claims match trust policy
        C-->>W: Short-lived credential, expires automatically
    else claims do not match
        C-->>W: Rejected, no credential issued
    end
```
*The cloud never receives a password — it verifies a signed, self-expiring claim.*

### Why the `sub` claim and environment claim matter so much

The `sub` claim is the primary scoping handle. Its format depends on the trigger:

- Pull request (no environment): `repo:acme/myapp:pull_request`
- Push to main (no environment): `repo:acme/myapp:ref:refs/heads/main`
- Job targeting an environment: `repo:acme/myapp:environment:production`

If you configure your cloud trust policy to only accept `sub` values ending in `:environment:production`, then a workflow job that does *not* target that environment — even in the same repo — cannot assume those credentials. A developer who adds a rogue deploy step to a different job will get a 403. The environment claim is both an approval gate and a credential scope.

```mermaid
flowchart TD
    A["Workflow triggered"] --> B{"What triggered the job?"}
    B -->|"Pull request"| C["sub = repo:acme/myapp:pull_request"]
    B -->|"Push to main"| D["sub = repo:acme/myapp:ref:refs/heads/main"]
    B -->|"Job targets environment"| E["sub = repo:acme/myapp:environment:production"]
    C --> F{"Trust policy requires<br/>:environment:production?"}
    D --> F
    E --> F
    F -->|"No match"| G["Credential request rejected, 403"]
    F -->|"Match"| H["Credentials issued"]
```
*Only a job that actually targets the `production` environment produces a `sub` claim the trust policy accepts.*

### Environments: how GitHub models them

A GitHub Environment is a named deployment target you declare in the repository settings (Settings → Environments). Each environment can have:

- **Required reviewers**: one or more people or teams who must approve before a job targeting the environment is allowed to proceed.
- **Wait timer**: a mandatory delay (e.g., 10 minutes) after approval before the job starts — giving you a window to abort.
- **Deployment branch rules**: restrict which branches can deploy to this environment. Only `main` can deploy to `production`.
- **Environment secrets**: secrets scoped to this environment, visible only to jobs that target it and have been approved.

When a job declares `environment: production`, GitHub pauses that job before it runs any steps. It sends a notification to required reviewers. The job sits in a `waiting` state. Once a reviewer approves (or the wait timer expires), the job proceeds. The approval event is recorded in the deployment history — a permanent, auditable log of who approved what and when.

```mermaid
stateDiagram-v2
    [*] --> Waiting: Job targets protected environment
    Waiting --> Rejected: Reviewer declines
    Waiting --> Approved: Required reviewer approves
    Rejected --> [*]
    Approved --> WaitTimer: Wait timer configured
    Approved --> Running: No wait timer configured
    WaitTimer --> Running: Timer expires
    Running --> Done: Steps complete
    Done --> [*]: Recorded in deployment history
```
*The job's steps do not run at all until it leaves the Waiting state — a rejected approval never touches the cloud.*

### The `id-token: write` permission

By default, jobs have no ability to request an OIDC token. You must explicitly grant it:

```yaml
permissions:
  id-token: write
  contents: read
```

This follows the least-privilege pattern from L06. You are granting exactly the permission needed — the ability to call the OIDC token endpoint — and nothing more. Without this, any attempt to fetch a token will receive a 403 with a message about insufficient permissions.

Note that `contents: read` is usually required alongside it because most deploy workflows need to check out code. Always declare both explicitly rather than relying on defaults.

### The cloud-side setup (the part that happens outside GitHub)

OIDC requires a one-time trust configuration in your cloud provider. This is outside the workflow file but is the prerequisite for the whole scheme. The details differ by cloud:

**AWS**: You create an IAM OIDC Identity Provider pointing to `https://token.actions.githubusercontent.com`. You then create an IAM role with a trust policy that allows `sts:AssumeRoleWithWebIdentity` when the `sub` claim matches your repo and environment. You pass the role ARN into the workflow (as a non-secret variable, since it is not sensitive — it is just an address).

**GCP**: You create a Workload Identity Pool and Provider, configure the attribute mapping to surface GitHub claims, and then grant the identity (matched by the `sub` or other claims) the `roles/iam.workloadIdentityUser` binding on a service account. The workflow uses `google-github-actions/auth` to perform the exchange.

**Azure**: You create a federated credential on an App Registration, specifying the GitHub repo and environment as the trusted subject. The workflow uses `azure/login` with the client ID and tenant ID (non-secret).

In every case, the cloud never receives a static password or API key from GitHub. The trust is established once, at the identity-provider level, and then tokens are minted on demand.

---

## The workflow (copy this)

This procedure walks you through the complete setup for a production deploy with OIDC and approval gates. We use AWS as the example cloud; the pattern is the same for GCP or Azure — only the action name and inputs change.

### Step 1 — Create the `production` environment in GitHub

1. Go to your repository on GitHub.
2. Click **Settings** → **Environments** → **New environment**.
3. Name it `production` (exact spelling matters — it must match your workflow's `environment:` key and your cloud trust policy's `sub` claim).
4. Under **Deployment protection rules**, check **Required reviewers**. Add yourself or your team lead.
5. Optionally add a **Wait timer** of 5–10 minutes — useful for giving operators a window to abort after approving.
6. Under **Deployment branches**, select **Selected branches** and add `main`. This prevents any other branch from deploying to production even if someone approves.
7. Click **Save protection rules**.

The environment now exists with a gate. No job targeting it will run without a reviewer's click.

### Step 2 — Configure the cloud trust policy (AWS example)

In the AWS console or via IaC (Terraform, CloudFormation):

1. Navigate to **IAM** → **Identity Providers** → **Add provider**.
2. Choose **OpenID Connect**.
3. Provider URL: `https://token.actions.githubusercontent.com`
4. Audience: `sts.amazonaws.com` (AWS-specific; verify current docs for your cloud).
5. Click **Get thumbprint**, then **Add provider**.

Now create an IAM role:

1. **IAM** → **Roles** → **Create role**.
2. Choose **Web identity** as the trusted entity.
3. Select the OIDC provider you just created.
4. For **Audience**, choose `sts.amazonaws.com`.
5. Under **Condition**, add a condition on `token.actions.githubusercontent.com:sub` using `StringEquals` with value `repo:YOUR_ORG/YOUR_REPO:environment:production`.
6. Attach whatever IAM policies the deploy needs (e.g., S3 write, ECS deploy). Scope them tightly.
7. Note the **Role ARN** — it looks like `arn:aws:iam::123456789012:role/github-actions-prod`.

This role can only be assumed by a token whose `sub` claim exactly matches your repo and the `production` environment. A token from any other repo, any other environment, or a job not targeting an environment will be rejected.

### Step 3 — Store the role ARN as a repository variable (not a secret)

The role ARN is not sensitive — it is an address, not a credential. Store it as a repository variable (Settings → Secrets and variables → Actions → Variables tab) named `AWS_ROLE_ARN`. Using a variable rather than a secret means it will appear in logs, which is fine and actually helpful for auditing.

### Step 4 — Write the workflow file

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Production

on:
  push:
    branches:
      - main

# Declare least-privilege permissions at the workflow level.
# Jobs can narrow these further; they cannot broaden them.
permissions:
  contents: read

jobs:
  # ── Build ──────────────────────────────────────────────────────────────
  build:
    runs-on: ubuntu-latest
    outputs:
      artifact-name: ${{ steps.set-name.outputs.name }}
    steps:
      - uses: actions/checkout@v4

      - name: Set artifact name
        id: set-name
        run: echo "name=app-${{ github.sha }}" >> "$GITHUB_OUTPUT"

      - name: Build application
        run: |
          # Replace with your real build command
          echo "Building..."

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: ${{ steps.set-name.outputs.name }}
          path: dist/          # adjust to your build output directory
          retention-days: 1

  # ── Deploy ─────────────────────────────────────────────────────────────
  deploy:
    needs: build
    runs-on: ubuntu-latest

    # This is the key line. It gates this job behind the 'production'
    # environment's protection rules (required reviewer, branch rules,
    # wait timer). It also scopes the OIDC sub claim to:
    #   repo:YOUR_ORG/YOUR_REPO:environment:production
    environment: production

    # Grant id-token: write so this job can request an OIDC token.
    # contents: read to check out code if needed.
    permissions:
      id-token: write
      contents: read

    steps:
      - uses: actions/checkout@v4

      - name: Download build artifact
        uses: actions/download-artifact@v4
        with:
          name: ${{ needs.build.outputs.artifact-name }}
          path: dist/

      # Configure AWS credentials via OIDC — no secret stored anywhere.
      # The action calls the GitHub OIDC endpoint, receives a JWT,
      # and exchanges it with AWS STS for a short-lived session.
      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1    # adjust to your region

      # From here, the runner has AWS credentials scoped to the role.
      # No AWS_ACCESS_KEY_ID or AWS_SECRET_ACCESS_KEY was ever stored.
      - name: Deploy to S3 (example)
        run: |
          aws s3 sync dist/ s3://my-production-bucket/ --delete

      - name: Invalidate CloudFront cache (example)
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ vars.CLOUDFRONT_DISTRIBUTION_ID }} \
            --paths "/*"
```

### Step 5 — Push to main and observe the gate

1. Merge a change to `main`.
2. Navigate to **Actions** → find the running workflow.
3. The `build` job runs immediately.
4. The `deploy` job shows status **Waiting** with a yellow clock icon.
5. A notification goes to the required reviewer (email and/or GitHub notification).
6. The reviewer visits the run, clicks **Review deployments**, selects `production`, and clicks **Approve and deploy**.
7. If you set a wait timer, the job remains in **Waiting** for that duration even after approval.
8. The job starts. Observe the "Configure AWS credentials (OIDC)" step — it will log the role ARN it assumed and the session token expiry time. No key ID appears.
9. The deploy completes. The deployment record appears under the `production` environment in the repository's **Environments** panel with a green checkmark, the approver's name, and a timestamp.

### Step 6 — Verify the scope by trying to break it

Add a second job that tries to assume the same role but does *not* target the environment:

```yaml
  probe:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - name: Try to assume production role without environment
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: us-east-1
```

This job will fail at the credential exchange step with an error from AWS — something like `Not authorized to perform sts:AssumeRoleWithWebIdentity`. The token's `sub` claim will be `repo:YOUR_ORG/YOUR_REPO:ref:refs/heads/main`, which does not match the trust policy's required value of `repo:YOUR_ORG/YOUR_REPO:environment:production`. The cloud rejected it automatically. Remove this probe job once you have confirmed the behavior.

---

## Produce the artifact

Below is a complete, annotated template you can drop into a real project. Fill in the items marked `# CONFIGURE`. The structure works for AWS; for GCP or Azure, swap the credentials action and its inputs.

```yaml
# .github/workflows/deploy.yml
# Keyless production deploy: OIDC + protected environment + approval gate.
#
# Prerequisites:
#   1. GitHub Environment named 'production' with required reviewers configured.
#   2. Cloud IAM role/identity with trust policy scoped to:
#        sub = repo:ORG/REPO:environment:production
#   3. Repository variable AWS_ROLE_ARN set to the role ARN (not a secret).

name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:   # allow manual triggers for hotfix deploys

permissions:
  contents: read       # workflow-wide default; jobs declare their own additions

jobs:
  # ── CI gate: tests must pass before deploy is even queued ──────────────
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4           # CONFIGURE: pin to a SHA for supply-chain safety (see L09)
      - name: Run tests
        run: make test                       # CONFIGURE: your test command

  # ── Build: compile, bundle, or package ────────────────────────────────
  build:
    needs: test
    runs-on: ubuntu-latest
    outputs:
      image-tag: ${{ steps.tag.outputs.value }}
    steps:
      - uses: actions/checkout@v4
      - name: Set image tag
        id: tag
        run: echo "value=sha-${{ github.sha }}" >> "$GITHUB_OUTPUT"
      - name: Build
        run: make build                      # CONFIGURE: your build command
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: release-${{ github.sha }}
          path: dist/                        # CONFIGURE: your build output

  # ── Deploy: gated by environment, uses OIDC credentials ───────────────
  deploy:
    needs: build
    runs-on: ubuntu-latest

    # The environment declaration does three things:
    #   1. Pauses the job until required reviewers approve.
    #   2. Enforces branch restrictions (only 'main' can deploy here).
    #   3. Sets the OIDC sub claim to include ':environment:production'.
    environment:
      name: production
      url: https://my-app.example.com       # CONFIGURE: shown in deployment history

    permissions:
      id-token: write    # required to call the OIDC token endpoint
      contents: read

    steps:
      - uses: actions/checkout@v4

      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: release-${{ github.sha }}
          path: dist/

      # ── AWS OIDC credential exchange ──────────────────────────────────
      # Swap this block for google-github-actions/auth or azure/login
      # if using GCP or Azure.
      - name: Authenticate to AWS via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}    # CONFIGURE: repository variable
          aws-region: us-east-1                        # CONFIGURE: your region
          # Optional: give the session a meaningful name for CloudTrail logs
          role-session-name: github-deploy-${{ github.run_id }}

      # ── Deploy steps (examples — replace with your real deploy) ───────
      - name: Sync to S3
        run: |
          aws s3 sync dist/ s3://my-production-bucket/ \
            --delete \
            --cache-control "max-age=31536000,immutable"  # CONFIGURE: your bucket

      - name: Invalidate CDN
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ vars.CLOUDFRONT_DISTRIBUTION_ID }} \  # CONFIGURE
            --paths "/*"

      - name: Notify deployment
        if: success()
        run: |
          echo "Deployed ${{ needs.build.outputs.image-tag }} to production"
          # CONFIGURE: post to Slack, PagerDuty, etc.
```

### GCP variant for the credential step

```yaml
      - name: Authenticate to GCP via OIDC
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ vars.GCP_SERVICE_ACCOUNT }}
```

The `workload_identity_provider` is a resource name like `projects/123/locations/global/workloadIdentityPools/my-pool/providers/my-provider` — not sensitive, stored as a variable.

### Azure variant for the credential step

```yaml
      - name: Authenticate to Azure via OIDC
        uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
```

All three Azure values are identifiers, not secrets — store them as variables.

---

## Pitfalls

### Pitfall 1 — Forgetting `id-token: write` on the deploy job

**Symptom**: The credential action fails immediately with a message like `Error: Credentials could not be loaded` or a 403 when calling the token endpoint.

**Fix**: Add `permissions: id-token: write` to the specific job (not just the workflow level, though the workflow level can provide it if the job doesn't override). Remember: if you declare a `permissions` block anywhere in the workflow, every undeclared permission drops to `none`. Always declare `contents: read` alongside `id-token: write`.

### Pitfall 2 — Trust policy sub claim doesn't match

**Symptom**: The credential exchange step reaches AWS/GCP/Azure but gets a 403 or `AccessDenied`. You see a message mentioning the token's claims.

**Fix**: Check what `sub` claim the token actually carries. You can decode it by adding a debug step:

```yaml
      - name: Debug OIDC token claims (remove before merging)
        run: |
          TOKEN=$(curl -s -H "Authorization: bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
            "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=sts.amazonaws.com" | jq -r '.value')
          echo "$TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null | jq .
```

Compare the actual `sub` value to what your trust policy expects. Common mismatches: a typo in the repo name, using `ref:refs/heads/main` instead of `environment:production` because the job doesn't have `environment:` set, or a case mismatch in the environment name.

**Remove this debug step before merging** — it prints the raw JWT to logs.

### Pitfall 3 — Environment name mismatch between GitHub and the trust policy

**Symptom**: The approve button appears, reviewer approves, job starts, but the credential exchange fails.

**Fix**: The `environment:` name in the workflow YAML must exactly match the environment name in Settings and in the cloud trust policy's `sub` condition. `Production` and `production` are different strings. Choose a convention (lowercase is conventional) and be consistent across all three places.

### Pitfall 4 — Required reviewer is the person who triggered the deploy

**Symptom**: The reviewer requirement appears to be bypassed, or GitHub tells you that the person who triggered the workflow cannot approve their own deployment.

**What's happening**: GitHub disallows self-approval on required reviewer gates — the person who pushed the commit cannot be the sole required reviewer of their own deploy. This is intentional. You need at least one other reviewer, or a team that includes others.

**Fix**: Add a second person or a team as a required reviewer. For solo projects or very small teams, you may need to accept that the environment gate requires pairing up for production deploys — which is arguably the correct policy anyway.

### Pitfall 5 — Environment secrets not available

**Symptom**: A secret you configured on the environment (not at the repository level) is empty in the deploy job, even though the job targets that environment.

**Fix**: Environment secrets are only available *after* the approval gate passes and the job starts. They are not available to jobs that do not target the environment. Double-check that the job has `environment: production` set (not just `needs:` pointing to a job that has it). The secrets are scoped to the job, not inherited transitively through `needs`.

### Pitfall 6 — Artifact not available to the deploy job

**Symptom**: The `download-artifact` step in the deploy job fails because the artifact isn't found.

**What's happening**: Artifacts uploaded by the `build` job are available to all other jobs in the same workflow run — but only after the upload step completes. If the build job is still running or failed, the artifact won't exist.

**Fix**: Make the deploy job `needs: build` (and any other upstream job). Also check that the artifact name is consistent between upload and download — using `github.sha` in the name, as in the template, is a reliable way to ensure uniqueness and consistency.

### Pitfall 7 — Treating the role ARN or workload identity provider as a secret

**Symptom**: You stored the role ARN in a secret instead of a variable, and now it appears as `***` in logs, making debugging the trust policy nearly impossible.

**Fix**: Role ARNs, Workload Identity Provider resource names, client IDs, tenant IDs — these are identifiers, not credentials. Storing them as secrets gains you nothing (they're not useful to an attacker without the ability to mint a valid JWT) and costs you debuggability. Use repository variables for these values.

### Pitfall 8 — Using `pull_request_target` without understanding the security implications

**Symptom**: You want OIDC to work on pull requests from forks.

**What's happening**: `pull_request` events from forks run without write access and cannot request OIDC tokens (by design, to prevent fork PRs from deploying to production). Some teams switch to `pull_request_target` to work around this, which runs in the context of the base repo and *does* have access — but it also runs untrusted code with that access if you check out the PR's code.

**Fix**: Do not use OIDC for deploying on pull requests from forks without a thorough security review. The approval gate on a protected environment is actually the better pattern here: merge to main first, then deploy. If you need preview environments for PRs, scope the cloud permissions extremely tightly and do not use the same role as production.

---

## Terms used

**OIDC (OpenID Connect)**
A standard identity protocol built on OAuth 2.0. In this context, GitHub acts as an OIDC provider — an authority that issues signed identity tokens (JWTs) asserting who is asking for access and in what context.

**JWT (JSON Web Token)**
A signed, base64-encoded token with a header, payload (claims), and signature. The payload contains structured assertions about the token's subject. The signature, made with the issuer's private key, lets any holder of the public key verify the token without calling back to the issuer.

**OIDC claim**
A key-value assertion inside a JWT. GitHub populates claims like `sub`, `repository`, `ref`, `environment`, and `job_workflow_ref`. Cloud providers evaluate these claims against their trust policy to decide whether to issue credentials.

**`sub` claim (subject)**
The primary identity field in a JWT. GitHub sets this to a string that encodes the workflow context — e.g., `repo:acme/myapp:environment:production`. Cloud trust policies usually filter on this field.

**Trust policy**
A cloud-side configuration that declares which OIDC issuers and which claim values are allowed to assume a given role or service account. It is the cloud's half of the OIDC handshake.

**Short-lived credential**
A cloud access token with a finite expiry (often one hour or less) issued after a successful OIDC exchange. It cannot be refreshed without another OIDC exchange. If exfiltrated, it expires on its own.

**IAM role (AWS) / Service account (GCP) / App Registration (Azure)**
The cloud identity that the OIDC token is exchanged for. The credentials issued are scoped to the permissions of this identity.

**GitHub Environment**
A named deployment target defined in repository settings. Environments can have required reviewers, wait timers, branch restrictions, and their own secrets. Jobs target environments with `environment: <name>`.

**Deployment protection rule**
A gate applied to a GitHub Environment. Types include required reviewers (one or more humans or teams must approve), wait timers (a mandatory delay), and branch restrictions (only certain branches can deploy here).

**Required reviewer**
A person or team configured on an environment who must click Approve before a waiting job is allowed to proceed. The approval is recorded in the deployment history.

**Wait timer**
An optional delay (configured in minutes) that starts after all required reviewers approve. The job remains in Waiting state for this duration before starting, giving operators a window to abort.

**`id-token: write`**
A GitHub Actions permission that grants the job the ability to call the OIDC token endpoint and receive a signed JWT. Without it, OIDC exchange is impossible. Must be declared explicitly; it is not included in the default permission set.

**Environment secret**
A secret stored on a specific GitHub Environment rather than at the repository or organization level. It is only available to jobs that target that environment and only after protection rules have been satisfied.

**Deployment history**
A per-environment log in the GitHub repository showing every deployment: who triggered it, who approved it, which commit was deployed, and whether it succeeded.

**`configure-aws-credentials` action**
An official AWS-provided GitHub Action that performs the OIDC token request and STS `AssumeRoleWithWebIdentity` call, then sets the standard AWS credential environment variables for subsequent steps.

**Workload Identity Federation (GCP)**
Google Cloud's implementation of OIDC-based credential issuance for external identity providers. Requires creating a Workload Identity Pool, a Provider, and attribute mappings.

**Federated credential (Azure)**
Azure Active Directory's mechanism for trusting external OIDC tokens. Configured on an App Registration and specifies the trusted issuer, subject, and audience.

---

## Going deeper

This lesson gave you the keyless deploy pattern: OIDC eliminates the long-lived secret, and a protected environment adds the human gate. The two work together — OIDC alone still deploys immediately on push; the environment alone still uses a stored secret. Paired, they are the modern baseline for production deploys.

The next rung — **L09: Hardening the Supply Chain** — takes a step back and asks: what if the *workflow itself* is the attack surface? If an attacker can influence the workflow YAML, they may be able to craft steps that abuse OIDC to exfiltrate a credential before it expires, or inject commands through untrusted inputs like PR titles and commit messages. L09 covers pinning actions to immutable SHAs so a compromised third-party action cannot suddenly start stealing tokens, neutralizing script injection from `${{ github.event.pull_request.title }}` and similar expressions, and reasoning about why self-hosted runners change the threat model significantly. Having secured the credentials in L08, L09 secures the code that uses them.

Some specific things worth reading before L09:

- **GitHub's OIDC documentation** — the official docs list all available claims and describe the token format in detail. Claims like `job_workflow_ref` (which identifies the specific reusable workflow file, not just the repo) are powerful scoping handles that this lesson did not cover.
- **Your cloud provider's OIDC federation docs** — AWS, GCP, and Azure all have detailed guides on configuring the trust policy with specific condition operators. The nuances of `StringEquals` versus `StringLike` matter: `StringEquals` requires an exact match; `StringLike` allows wildcards. Using `StringLike` with a too-broad pattern (e.g., `repo:acme/*:environment:production`) lets any repo in your org deploy to your production resources.
- **Environment deployment history** — spend a few minutes navigating the Environments tab in a real repo to see how the approval record looks. The audit trail is part of the value proposition: you get a timestamped, person-attributed record of every deploy decision, which matters in regulated industries and incident postmortems.
- **Deployment API** — GitHub exposes the deployment state machine via its API. Tools like Heroku, Vercel, and Railway hook into this API to post deployment status back into the GitHub UI. Understanding the API helps when you want custom deployment integrations.
