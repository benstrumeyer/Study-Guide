# Secrets, the GITHUB_TOKEN, and Least-Privilege Permissions
> **Security spine**: How credentials reach your workflow, and why you should hand each job only the keys it actually needs.

**Tier:** Intermediate  ·  **Lesson handle:** Take a workflow that implicitly relies on a broadly-scoped token, add an explicit `permissions:` block that grants only `contents: read` (plus exactly what a real step needs, e.g. `packages: write`), store a credential as a secret and consume it without it appearing in logs, then show the run still succeeds — demonstrating least privilege in practice.

---

## Intuition

Imagine you manage a large office building. Every contractor who enters gets a master key card — because that was the default when the building opened and nobody changed it. The electrician fixing a single outlet can now open every storeroom, the server closet, the executive suite. Most contractors are trustworthy. But if any one of them drops a card, or if you hired a bad actor by mistake, the blast radius is the entire building.

A smarter facilities manager would issue limited cards: the electrician gets access only to the floor they're working on, and only for the duration of their shift. When the shift ends, the card expires.

GitHub Actions, out of the box, behaves like the first building manager. Every job receives a `GITHUB_TOKEN` — an automatically-minted credential — with a scope wide enough to do almost anything in the repository. That's convenient. It's also exactly the wrong default when you start thinking about security.

This lesson is about becoming the second building manager. You'll learn:

- Where the `GITHUB_TOKEN` comes from and what it can do by default.
- How to lock it down with an explicit `permissions:` block.
- How repository, organization, and environment secrets work and how they flow into a job.
- Why fork-triggered pull requests are deliberately starved of secrets.
- The ways secrets can still leak even after you do everything right, and how to reduce that surface.

By the end you'll have a workflow that grants each job exactly the permissions it needs and nothing more.

---

## What's actually happening

### The GITHUB_TOKEN: an auto-minted, short-lived credential

When a workflow job starts, GitHub's backend mints a short-lived OAuth-style token specifically for that run. It's stored in an environment variable called `GITHUB_TOKEN` (and also available as `secrets.GITHUB_TOKEN` in expressions). The token is scoped to the repository the workflow runs in, and it expires when the job finishes — you can't steal it and use it tomorrow.

The token's *permissions* — what it's actually allowed to do — come from two places:

1. **The repository-level default.** In your repo's Settings → Actions → General, there's a slider: "Read repository contents and packages" vs. "Read and write permissions." The organization may set a policy that overrides this.
2. **The `permissions:` key in your workflow YAML**, which overrides the default for that workflow (or just one job, if you apply it at the job level).

When no `permissions:` key is present and the repo default is "read and write," your token has broad write access: it can push commits, create releases, comment on issues, delete packages. That's the master key card.

```mermaid
flowchart TD
    A["Repo Settings -> Actions:<br/>default token permissions"] --> B{"permissions: key<br/>present in workflow YAML?"}
    B -->|No| C["Job token uses the<br/>repo/org default"]
    B -->|"Yes, workflow-level"| D["Applies to every job<br/>unless overridden"]
    B -->|"Yes, job-level"| E["Overrides the workflow-level<br/>value for that job only"]
```

*The repo-wide default is only used when the workflow says nothing; a job-level block always wins.*

### The permissions map

The `permissions:` key accepts a map of *scope names* to *access levels* (`read`, `write`, or `none`). The full list of scopes includes things like:

| Scope | Controls |
|---|---|
| `contents` | Reading/writing repository files, creating releases, pushing tags |
| `packages` | Publishing/deleting packages in the GitHub Container Registry or npm registry |
| `pull-requests` | Creating/commenting on pull requests |
| `issues` | Creating/commenting on issues |
| `id-token` | Minting OIDC tokens (covered in L08) |
| `statuses` | Posting commit statuses |
| `deployments` | Creating deployment records |
| `checks` | Creating check runs and check suites |

Always verify the current scope list in the GitHub docs — the list grows as new features are added.

Setting `permissions: read-all` or `permissions: write-all` is a shorthand that sets every scope to read or write respectively. The useful thing about the map form is that you can be surgical: `contents: read` plus `packages: write` and `none` for everything else.

When you specify any scope explicitly, all unmentioned scopes are automatically set to `none`. That's the safe default: if you say `contents: read`, you haven't accidentally left `issues: write` open.

### Where permissions: lives: workflow-level vs. job-level

```yaml
# Workflow-level: applies to all jobs unless overridden
permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps: [...]

  publish:
    runs-on: ubuntu-latest
    # Job-level: overrides only for this job
    permissions:
      contents: read
      packages: write
    steps: [...]
```

The pattern above is the recommended structure: set the most restrictive baseline at the top of the file, then explicitly elevate exactly the jobs that need more.

### Repository, organization, and environment secrets

Secrets are encrypted key-value pairs. They live at three levels:

**Repository secrets** are the most common. You add them in Settings → Secrets and variables → Actions. They're available to all workflows in that repository.

**Organization secrets** live at the organization level and can be scoped to all repos, selected repos, or repos matching a policy. Useful for shared credentials — a shared Docker Hub login, a Slack webhook.

**Environment secrets** are attached to a named *environment* (e.g., `production`, `staging`) and are only available when a job explicitly targets that environment with `environment: production`. This lets you keep production credentials completely inaccessible to jobs that don't need them. You'll use environments heavily in L08 when you add approval gates.

In your workflow YAML, you access any secret via `${{ secrets.MY_SECRET_NAME }}`. GitHub masks the value in logs — if it appears in stdout it's replaced with `***`. This masking happens for repository, organization, and environment secrets, and also for the `GITHUB_TOKEN`.

### The fork firewall

Suppose someone forks your repo and opens a pull request. The `pull_request` event fires. Does that contributor's job get access to your secrets?

No — and this is deliberate.

When a workflow is triggered by a `pull_request` event from a fork, the `GITHUB_TOKEN` has **read-only** permissions and **no repository secrets are available**, regardless of what your `permissions:` block says. The reason is obvious once you say it out loud: a random contributor could open a PR that adds a step like `run: echo ${{ secrets.PROD_DATABASE_PASSWORD }}` and exfiltrate your credentials to their own server.

This is why CI workflows for open-source projects follow a specific pattern: the `pull_request` trigger handles build and test (no secrets needed), and a separate `pull_request_target` trigger — which runs in the context of the base repo, with access to secrets — is used only when human review has already been completed. L09 covers this threat in more detail. For now, remember: **fork PRs cannot touch your secrets, and that is a feature**.

The one exception is the `GITHUB_TOKEN` itself: even in fork PRs it exists, but it only has read permission on public repositories and effectively no useful permissions on private ones.

```mermaid
flowchart TD
    T["pull_request event fires"] --> F{"PR opened from a fork?"}
    F -->|Yes| R["GITHUB_TOKEN: read-only<br/>No repository secrets available"]
    F -->|"No, same repo"| N["Token permissions per permissions: block<br/>Repository secrets available"]
```

*Forked PRs get a read-only token and zero secrets, no matter what the `permissions:` block requests.*

### How secrets are injected

When you reference `${{ secrets.MY_SECRET }}` in a step, GitHub's runner injects the value as an environment variable or directly into the field you referenced, just before the step runs. The value never touches your workflow YAML file on disk — it's resolved at runtime by the runner daemon.

```mermaid
sequenceDiagram
    participant Y as Workflow YAML
    participant R as Runner daemon
    participant S as Step process

    Y->>R: References secrets.MY_SECRET
    R->>R: Resolves value at run time
    R->>S: Injects value just before step runs
    S->>R: stdout, may contain the value
    R->>R: Replaces the value with ***
    R-->>Y: Log shows ***, not the secret
```

*The value is resolved and injected at the last possible moment, then scrubbed from anything the runner echoes back.*

The same pattern applies when you pass a secret to an action via `with:`:

```yaml
- uses: some-action/login@v1
  with:
    token: ${{ secrets.MY_TOKEN }}
```

The action receives the value in its input parameters. It's the action author's responsibility not to print it, but the runner's log masking provides a safety net.

---

## The workflow (copy this)

Here's the step-by-step procedure to harden an existing workflow.

### Step 1: Identify what the workflow actually needs

Before touching YAML, audit the jobs:

- Does any step push a commit or tag? → `contents: write`
- Does any step publish a package or container image? → `packages: write`
- Does any step create a pull request? → `pull-requests: write`
- Does any step comment on an issue? → `issues: write`
- Does any step only *read* code and run tests? → `contents: read` is enough; everything else `none`

Most CI workflows — build, lint, test — need nothing beyond `contents: read`. Deployment workflows need more, but only in the specific job that deploys.

### Step 2: Add a restrictive baseline at the top

At the top of your workflow file, add:

```yaml
permissions:
  contents: read
```

This single line ensures that any job not explicitly elevated can only read repository contents. Everything else — issues, pull-requests, packages — is automatically `none`.

### Step 3: Elevate individual jobs

Find the jobs that genuinely need more. Add a job-level `permissions:` block to those jobs only:

```yaml
jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write    # only this job can push images
    steps:
      - uses: actions/checkout@v4
      - name: Log in to registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

### Step 4: Store external credentials as secrets

For any credential that isn't the `GITHUB_TOKEN` — an external registry password, a cloud API key, a Slack webhook URL — store it as a repository or environment secret:

1. Go to your repo → Settings → Secrets and variables → Actions → New repository secret.
2. Name it in `SCREAMING_SNAKE_CASE` (convention, not requirement).
3. Paste the value. GitHub encrypts it immediately; you can't retrieve it afterward — only overwrite it.

### Step 5: Consume secrets safely in YAML

Reference secrets only through the `secrets` context. Never hard-code credentials, never echo them directly:

```yaml
- name: Deploy to cloud
  env:
    CLOUD_API_KEY: ${{ secrets.CLOUD_API_KEY }}
  run: ./deploy.sh
```

By passing the secret as an environment variable, you keep it out of the step's command string (which is visible in logs) and inside the environment (which is not logged).

If you must pass a secret as a command-line argument — which is generally inadvisable — be aware that process listings (`ps aux`) can expose it to other processes on the runner. Prefer environment variables.

### Step 6: Verify the run still succeeds

Push the change. Open the run in the Actions tab. Check:

- The job that needs `packages: write` can still push the image.
- A build/test job that only has `contents: read` still checks out code and runs tests.
- The logs show `***` wherever the secret value would appear.

If a job fails with a `403` or "insufficient permissions" error after locking down, that's the permissions block catching a scope you missed. Add the missing scope to that specific job — don't raise the baseline.

---

## Produce the artifact

Here is a complete, realistic workflow that demonstrates least privilege. It runs on push to `main`, builds and tests the application, then — only on success — publishes a container image to the GitHub Container Registry. The test job has only read access; the publish job has exactly what it needs and nothing more.

```yaml
# .github/workflows/ci-and-publish.yml
name: CI and Publish

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

# Baseline: every job starts with read-only access to repo contents.
# All other scopes (issues, pull-requests, packages, etc.) default to none.
permissions:
  contents: read

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # -------------------------------------------------------
  # Job 1: build and test
  # No elevated permissions needed — contents: read suffices.
  # -------------------------------------------------------
  test:
    name: Build and Test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

  # -------------------------------------------------------
  # Job 2: publish container image
  # Only runs on push to main (not on PRs — no secrets for forks).
  # Elevated to packages: write for this job only.
  # -------------------------------------------------------
  publish:
    name: Publish Image
    runs-on: ubuntu-latest
    needs: [test]
    # Only publish on pushes to main; skip for pull_request events.
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    # Job-level override: this job needs packages: write.
    # contents: read is repeated explicitly to be self-documenting.
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          # GITHUB_TOKEN is the built-in token, scoped to packages: write above.
          # No external credential needed for GHCR.
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata for Docker
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}

      - name: Build and push container image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}

  # -------------------------------------------------------
  # Job 3: notify on completion (uses an external secret)
  # Demonstrates consuming a non-GITHUB_TOKEN secret.
  # This job has no permissions it doesn't need.
  # -------------------------------------------------------
  notify:
    name: Slack Notification
    runs-on: ubuntu-latest
    needs: [publish]
    if: always() && github.event_name == 'push' && github.ref == 'refs/heads/main'
    # No special GitHub API permissions needed; only an external webhook.
    # The baseline permissions: contents: read applies here.
    steps:
      - name: Post to Slack
        env:
          # Pass secret as env var, not as a CLI arg, to keep it out of logs.
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
        run: |
          STATUS="${{ needs.publish.result }}"
          curl -s -X POST "$SLACK_WEBHOOK_URL" \
            -H 'Content-type: application/json' \
            --data "{\"text\": \"Publish job finished with status: $STATUS\"}"
```

Walk through the key decisions:

- The top-level `permissions: contents: read` block means any job that forgets to declare its own permissions is already in a safe state.
- The `publish` job declares `packages: write` explicitly. No other job has it.
- The `notify` job uses `SLACK_WEBHOOK_URL` from secrets. It arrives as an environment variable, not a command-line argument. Even if `curl` logged its arguments, it only sees `$SLACK_WEBHOOK_URL` — already expanded but masked in the Actions log.
- The `publish` and `notify` jobs are guarded by `if: github.event_name == 'push'`. A pull request from a fork cannot reach them even if the fork somehow had secrets (it doesn't).

---

## Pitfalls

### Pitfall 1: Forgetting to add permissions: and inheriting write-all

**Symptom:** The workflow works fine; no one realizes it's running with broad write access.

**Fix:** Add a `permissions:` block to every new workflow file, even if you write it as `permissions: read-all` as a starting point. Making it explicit means future readers (and auditors) can see what was intended.

### Pitfall 2: Printing a secret with echo or run

```yaml
# WRONG
- run: echo "My token is ${{ secrets.MY_TOKEN }}"
```

**Symptom:** Logs show `***` — it looks safe. But the secret was still resolved and passed to `echo`; any process that captures stdout, any log shipper, any artifact upload that includes raw logs can potentially capture it. The masking is a last-resort safety net, not a license to print secrets.

**Fix:** Never reference `secrets.*` inside a `run:` command string. Pass secrets as environment variables and let the program read them from the environment.

### Pitfall 3: Storing secrets in plaintext in the repo

**Symptom:** Someone commits a `.env` file or hardcodes a key in a config file "just for testing."

**Fix:** Store credentials in GitHub's secrets UI, never in the repository. Add `.env` to `.gitignore`. Run `git-secrets` or similar tooling in CI to detect accidental commits.

### Pitfall 4: Expecting secrets to be available in fork pull requests

**Symptom:** An open-source contributor's CI run fails with authentication errors. The workflow references `secrets.NPM_TOKEN` for a step that all contributors need.

**Fix:** Redesign the workflow so that fork-safe jobs (build, unit test) don't require external credentials. If you genuinely need a secret for a step that also runs on fork PRs, consider restructuring to a `pull_request_target` pattern — but only after understanding the security implications (see L09). In most cases, the better answer is to make the fork-triggered step credential-free.

### Pitfall 5: Elevating the whole workflow instead of one job

```yaml
# WRONG: the whole workflow now has packages: write
permissions:
  packages: write

jobs:
  test:
    ...   # test job now has packages: write too — unnecessary
  publish:
    ...
```

**Fix:** Keep the workflow-level `permissions:` block at `contents: read` (or `read-all` as a starting ceiling). Put elevated permissions on the job that needs them.

### Pitfall 6: Using GITHUB_TOKEN to push commits that trigger more workflows

**Symptom:** A workflow pushes a commit using `GITHUB_TOKEN`. The push doesn't trigger other workflows. This is confusing but intentional — GitHub deliberately breaks the cycle to prevent infinite loops.

**Fix:** If you genuinely need a commit push to trigger downstream workflows, use a Personal Access Token (PAT) or a GitHub App token stored as a secret. Be thoughtful: this is a powerful capability and the resulting trigger chain can be hard to reason about.

### Pitfall 7: Rotating or deleting a secret mid-run

**Symptom:** A run that started before a secret was rotated fails partway through with an authentication error, because the value was already resolved at run start and is now invalid.

**Fix:** This is expected behavior. When rotating credentials, wait for in-flight runs to finish, rotate the secret, then re-trigger if needed. For long-running jobs, design the workflow so credential-using steps happen early.

### Pitfall 8: Confusing GITHUB_TOKEN with a PAT

**Symptom:** A workflow tries to push to a different repository using `secrets.GITHUB_TOKEN` and gets a 403.

**Fix:** `GITHUB_TOKEN` is scoped to the current repository only. It cannot access other repositories, create apps, or perform account-level operations. For cross-repo operations, create a PAT or GitHub App installation token with the appropriate scopes and store it as a secret.

---

## Terms used

**GITHUB_TOKEN**
An automatically-minted, short-lived OAuth-like token created by GitHub for each workflow job. It is scoped to the repository the workflow runs in and expires when the job ends. Available as `secrets.GITHUB_TOKEN` in expressions and as the `GITHUB_TOKEN` environment variable.

**permissions: block**
A YAML key that overrides the default token permissions for a workflow or a specific job. Specifying any scope sets all unmentioned scopes to `none`. Can appear at the workflow level (applies to all jobs) or at the job level (applies to that job only, overriding the workflow level).

**scope**
A named capability that the `permissions:` block controls — for example `contents`, `packages`, `pull-requests`, `issues`, `id-token`. Each scope can be set to `read`, `write`, or `none`.

**repository secret**
An encrypted key-value pair stored in a repository's Settings → Secrets. Available to all workflows in that repository via `secrets.SECRET_NAME`.

**organization secret**
An encrypted key-value pair stored at the organization level. Can be scoped to all repositories, selected repositories, or a policy-matched set. Available via the same `secrets.SECRET_NAME` syntax.

**environment secret**
An encrypted key-value pair attached to a named GitHub environment (e.g., `production`). Only available to jobs that declare `environment: production`. Provides an extra layer of isolation for sensitive production credentials.

**secrets context**
The `${{ secrets.* }}` expression namespace in GitHub Actions. Values in this context are masked in logs.

**log masking**
GitHub's runner replaces any occurrence of a secret's value in job logs with `***`. It is a last-resort safety net, not a substitute for avoiding printing secrets.

**fork firewall**
The behavior where workflows triggered by a `pull_request` event from a forked repository receive a read-only `GITHUB_TOKEN` and no access to repository secrets, preventing credential exfiltration by contributors.

**least privilege**
The security principle of granting a subject (a job, a user, a process) only the minimum permissions it needs to do its work, and nothing more.

**PAT (Personal Access Token)**
A user-generated token with configurable scopes that can be used in place of a password for GitHub API and git operations. Unlike `GITHUB_TOKEN`, a PAT is long-lived and user-owned, so it requires careful management and rotation.

---

## Going deeper

This lesson introduced the security concepts that protect your workflow at runtime. There are two natural directions to go deeper.

**Within this rung — tighten secrets hygiene further:**

- Enable "Require approval for all outside collaborators" in your repository's Actions settings. This puts a human gate before any fork PR can run workflows at all.
- Audit your existing workflows for broad `permissions:` blocks using a tool like [zizmor](https://github.com/woodruff-io/zizmor) or Semgrep's Actions ruleset.
- Understand that the `GITHUB_TOKEN`'s default permissions can be changed organization-wide in your org's Settings → Actions → General. Locking the org default to read-only forces every workflow to be explicit — a strong baseline.

**The next rung — keyless deploys with OIDC:**

The `GITHUB_TOKEN` solves the problem of authenticating to GitHub itself, but you still have to store long-lived cloud credentials as secrets when deploying to AWS, Azure, GCP, or similar. Those secrets are exactly the "master key cards" you've been trying to eliminate. The solution is OIDC (OpenID Connect): instead of storing a key, your workflow proves who it is — "I am the `publish` job in the `main` branch of `org/repo`" — and the cloud provider mints a short-lived, scoped token on the spot. No stored secret, no rotation burden, no blast radius if someone exfiltrates the token.

That's **L08: Keyless Deploys — OIDC, Environments, and Approval Gates**. Before you get there, L07 covers reusable workflows and composite actions — the DRY tools that let you share these hardened patterns across many pipelines without copy-paste rot.
