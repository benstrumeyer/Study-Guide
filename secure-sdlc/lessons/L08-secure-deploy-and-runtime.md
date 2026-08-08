# L08 — Secure by Default, Part Two — Deploy and Runtime

## Intuition

L03 taught you to make the safe choice the only choice inside your code — fail closed, validate at the boundary, deny by default. This lesson takes that same instinct and points it at everything that happens after `git merge`: the image your code ships in, the identity it runs as, where it gets its secrets, and whether anyone finds out when it starts behaving strangely at 2 a.m.

Here's the uncomfortable truth most teams learn the hard way: a perfectly reviewed, SAST-clean, dependency-pinned, gate-passed pull request can still ship a vulnerability, because the *deployment* introduced it. The code was never the problem. The container ran as root. The IAM role could read every S3 bucket in the account instead of just its own. The database password was a build ARG baked into a public image layer. Nobody was watching the logs, so the breach ran for eleven months before a customer noticed their data on a paste site.

Secure-by-default doesn't stop at the compiler. It has to survive `docker build`, `terraform apply`, and 3 a.m. on a Tuesday when nobody's looking. This lesson is about making the deployed, running system just as hard to misuse as the code that produced it — and making sure that when something does go wrong, a signal fires instead of silence.

Two named failure modes worth holding in your head as you read the rest of this lesson, because they're the ones that recur across nearly every real-world breach postmortem: **over-privileged blast radius** (the compromise itself was small, but the identity it ran under could reach everything) and **silent compromise** (the compromise was detectable, but nothing was watching, so it ran for months instead of minutes). Neither is a code defect. Both are deploy/runtime defaults that were never set.

## What's actually happening

Think of your SDLC as having two very different trust boundaries. Up through CI/CD gates (L01–L07), you're defending the artifact — the code, the dependency tree, the built image. But an artifact sitting in a registry can't hurt anyone. The moment it becomes a running workload, a whole second set of defaults kicks in, and most teams don't design those defaults with the same rigor they apply to code:

- **Who is this process allowed to be?** Every workload runs as *some* identity — a Linux user inside the container, a cloud IAM role, a Kubernetes service account. If nobody deliberately narrows that identity, it inherits the broadest permissions that were convenient to grant, which in practice means "admin," because admin never breaks anything in staging.
- **What does this workload know that it shouldn't have to remember?** Database passwords, API keys, signing certs. If they're not in the code, where are they? A shocking number of teams answer "in an environment variable set at build time, baked into the image" — which means the secret now lives forever in every layer of every registry that ever hosted that image, readable by anyone who can pull it.
- **What is this workload standing on?** The base image. `node:18` pulled fresh from Docker Hub today is not the same bits as `node:18` pulled six months ago — same tag, different CVEs, potentially different maintainer. If you don't pin and scan the base layer, you've imported someone else's supply chain risk (see L05) at the exact layer that's hardest to audit because it's "just infrastructure."
- **Does anyone notice when it misbehaves?** A workload with perfect deploy-time hardening can still get compromised through a zero-day, a leaked credential, or an insider. The question that separates a contained incident from a six-month breach is: does the system emit a signal when behavior looks wrong, and does that signal reach a human who can act on it?

The pattern across all four questions is the same one from L03: **explicit, minimal, and enforced by the platform — not by discipline.** A developer remembering to `chown` the container to a non-root user is discipline. A base image that has no root-capable shell at all is a default. Discipline fails under deadline pressure. Defaults don't, because there's nothing to remember.

The other shift in mindset: deploy and runtime hardening is not a security team deliverable bolted onto ops. It's part of the same Infrastructure-as-Code (IaC) and Dockerfile changes that a feature engineer already owns. If the Terraform module that provisions your service's IAM role lives in the same repo, under the same PR review and CI gates as your application code (L07), hardening isn't a separate program — it's just another line in the diff.

It also helps to be explicit about where each earlier lesson's defenses stop and this one's begin — otherwise "secure deploy" quietly becomes "redo code review on infra," which nobody has time for:

| Earlier lesson's defense | Stops at | This lesson picks up |
|---|---|---|
| L04 secret scanning (pre-merge) | Catches secrets committed to *source* | Catches secrets that never touch source but still leak via image layers or env vars |
| L05 dependency hygiene | Your `package.json` / lockfile tree | The OS packages inside the base image your app runs on |
| L07 CI/CD gates | Block a bad *artifact* from being built or published | Block a bad *deployment* of a technically clean artifact (over-broad role, missing secret rotation) |
| L06 abuse-case testing | Proves the app rejects bad input | Proves nothing about what the app can reach if it's compromised anyway — that's a blast-radius question, answered by least privilege |

That last row is the mental model worth keeping: testing and code review reduce the *odds* of compromise. Deploy and runtime hardening reduce the *damage* when the odds don't hold — which they eventually won't, for every system, given enough time.

## The workflow

Walk one service from "builds a working image" to "runs safely in production" using four defaults, in this order:

**1. Harden the base image.**
- Pin the base image by digest, not just tag: `FROM node:20.11.1-alpine@sha256:abc123...` — a tag can be repointed; a digest cannot.
- Prefer minimal/distroless images. Fewer packages means fewer CVEs to track and a smaller attack surface if someone does get a shell.
- Run a container image scanner (Trivy, Grype, or your registry's built-in scanner) in the same CI stage as your SAST/dependency gates from L07 — same block/warn threshold logic, just pointed at the built image instead of the source tree.
- Multi-stage builds: compile with a full SDK image, ship only the runtime artifact in a slim final stage. The build toolchain (compilers, package managers, `curl`) has no business existing in the production image — it's pure attack surface with no runtime purpose.
- Pin transitively too: a Dockerfile that pins your base image by digest but then `RUN apt-get install`s unpinned OS packages has moved the supply-chain risk from L05 down one layer instead of closing it. Either pin package versions explicitly or accept that the scan step (not the pin) is your real control for that layer.

**2. Run as least-privilege identity, at both the container and infra layer.**
- Container layer: `USER` directive to a non-root UID, `readOnlyRootFilesystem: true` where the app allows it, drop all Linux capabilities and add back only what's needed (`cap_drop: ALL`, then explicit `cap_add` for anything genuinely required — rare). In Kubernetes this is a `securityContext`, not a Dockerfile line:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
```

- Infra layer: the workload's IAM role / service account gets a policy scoped to the exact resources and actions it uses — not `s3:*` on `*`, but `s3:GetObject`/`s3:PutObject` on the three specific buckets this service touches. Write the policy by reading the code's actual AWS/GCP/Azure SDK calls, not by copying a broader policy that "definitely covers it."
- No workload should be able to escalate its own privileges — no service account with `iam:PassRole` unless that's its literal job (e.g., a deploy orchestrator).
- Every service gets its *own* identity. Sharing one broad "app-role" IAM identity across ten microservices means a compromise of the least-important service grants access equal to the most-important one — the opposite of blast-radius containment.

**3. Inject secrets at runtime; never bake them into the image.**
- Secrets come from a secrets manager (AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager) or an orchestrator-native mechanism (Kubernetes Secrets backed by an external provider, not raw base64 manifests checked into git).
- The image and its build process never see the plaintext secret. `ARG` and `ENV` in a Dockerfile are both wrong places for secrets — `ARG` values persist in image history (`docker history` reveals them), and `ENV` values persist in the running container's environment, visible to anything with `docker inspect` or process-list access.
- The workload authenticates to the secrets manager using its own IAM identity from step 2 (not a static credential), fetches secrets at startup or on-demand, and holds them only in memory.
- Rotation becomes possible for free: rotate in the secrets manager, workload picks up the new value on next fetch/restart, no redeploy required.
- Concretely, this looks like a Kubernetes `ExternalSecret` (via the External Secrets Operator) syncing from the manager into a native `Secret` that's mounted as a file or env var at pod start — the plaintext exists only inside the cluster's secret store and the running pod's memory, never in a manifest checked into git and never in an image layer:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: billing-db-credentials
spec:
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: billing-db-credentials   # native k8s Secret, created/synced by the operator
  data:
    - secretKey: DATABASE_URL
      remoteRef:
        key: prod/billing-service/db-url
```

```mermaid
sequenceDiagram
    participant W as Workload
    participant K as K8s Secret (synced)
    participant O as External Secrets Operator
    participant M as Secrets Manager
    O->>M: fetch prod/billing-service/db-url
    M-->>O: return secret value
    O->>K: sync into native Secret
    W->>K: read DATABASE_URL at startup
    K-->>W: secret value, held in memory only
```
*The plaintext secret never touches a Dockerfile, an image layer, or a checked-in manifest — only the operator, the cluster secret store, and the running pod's memory see it.*

**4. Define what "wrong" looks like at runtime, and route it to a human.**
- Pick a small number of *security-relevant* signals — not "CPU is high," but "this service account just called an API it has never called before," "five failed auth attempts from one IP in ten seconds," "a process spawned inside the container that isn't in the expected binary allowlist."
- Each signal needs: a detection query/rule, a severity, and a named routing destination (PagerDuty, Slack channel, on-call). A signal nobody reads is a checkbox, not a control.
- Log the security-relevant fields at the source: auth decisions (allow/deny, principal, resource), not just "request completed." You cannot alert on data you never captured — this is the runtime mirror of L02's "put the requirement in the design doc before you need it." Compare the two log lines below; only the second one is usable for detection:

```
# Before — useless for security detection
INFO: request completed 200 in 42ms

# After — structured, principal-aware, decision-explicit
INFO auth_decision principal=svc-billing action=s3:GetObject
     resource=arn:aws:s3:::billing-invoices/2026/06 result=DENY
     reason=policy_scope_exceeded request_id=8f2a...
```

- Set at least one security SLO — e.g., "mean time to detect an anomalous auth pattern < 15 minutes" — so the signal has a bar to clear, not just a rule that technically exists.
- Distinguish a security signal from a general ops alert by what action it implies: an ops alert says "go fix performance," a security signal says "go determine whether this is an attacker," and the two should never share a queue, or the security one gets triaged with the same laziness as a flaky-test alert.
- Not every signal deserves a page. Calibrate severity to routing deliberately, the same way L07 calibrates block-vs-warn:

| Severity | Example | Routing |
|---|---|---|
| Critical | Root shell spawned inside a production container | Page on-call immediately, auto-isolate the pod/instance if the platform supports it |
| High | IAM policy denies a call from a workload identity, or a new/unbaselined action appears | Page on-call within the SLO window; open an incident ticket |
| Medium | Repeated auth failures from a single principal below the lockout threshold | Slack alert to security channel; reviewed same business day |
| Low | A dependency in the running image gets a new CVE published post-deploy | Ticket queued for the next patch cycle; no page |

A signal that always pages regardless of severity trains the on-call rotation to snooze it — the runtime equivalent of the alert-fatigue pitfall below.

## Produce the artifact

The artifact for this lesson is a hardened deployment config for one real service in your stack, plus one defined production security signal with its alert routing. Concretely, produce:

**A. The hardened Dockerfile diff** (before → after), showing at minimum:

```dockerfile
# Before
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
ARG DB_PASSWORD
ENV DATABASE_URL=postgres://user:${DB_PASSWORD}@db:5432/app
CMD ["node", "server.js"]

# After
FROM node:20.11.1-alpine@sha256:c0a3badbd8a...  # pinned by digest
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
RUN addgroup -S app && adduser -S app -G app
USER app
# DATABASE_URL is fetched at startup from Secrets Manager — not injected as a build arg
CMD ["node", "server.js"]
```

**B. The least-privilege IAM/role policy** for the service, scoped to what it actually calls — a JSON/HCL snippet showing the narrowed policy next to a one-line note on what the old (broad) policy granted and why each removed permission was unused:

```hcl
# Before: attached AmazonS3FullAccess "to unblock the sprint" — never revisited.
# Grants s3:* on every bucket in the account, including buckets this
# service has no business touching (analytics-raw, other-team-uploads).

# After: scoped to the two buckets billing-service actually calls,
# and only the two actions its code paths use (verified against SDK call sites).
resource "aws_iam_role_policy" "billing_service" {
  name = "billing-service-s3-scoped"
  role = aws_iam_role.billing_service.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = ["s3:GetObject", "s3:PutObject"]
      Resource = [
        "arn:aws:s3:::billing-invoices/*",
        "arn:aws:s3:::billing-receipts/*"
      ]
    }]
  })
}
```

**C. The secrets wiring**, in whatever form your stack uses (Terraform resource for a Secrets Manager entry + the workload's fetch call at startup, or a Kubernetes `ExternalSecret` manifest). Show that the secret's plaintext never appears in the Dockerfile, the image layers, or a checked-in manifest.

**D. One defined production security signal**, written as a short spec:

| Field | Value |
|---|---|
| Signal | Service account `svc-billing` calls an AWS API action outside its documented policy baseline |
| Source | CloudTrail + IAM Access Analyzer (or equivalent) |
| Detection logic | Alert if a call is denied by IAM *or* if a new action appears that wasn't in the baseline captured at deploy time |
| Severity | High — likely credential compromise or privilege-escalation attempt |
| Routes to | #security-oncall Slack + PagerDuty (business hours: Slack only; after hours: page) |
| SLO | Alert fires within 5 minutes of the denied/anomalous call |
| Runbook link | `runbooks/svc-billing-iam-anomaly.md` |

That table, plus the three config artifacts above, is the full deliverable — a service that's harder to compromise *and* one tripwire proving someone will know if it is. Before calling it done, verify each piece the way you'd verify any other control:

- [ ] Grep the built image's layers (`docker history`, or a registry layer inspector) for the secret value — it should not appear anywhere.
- [ ] Attempt an action outside the new IAM policy's scope from inside the workload and confirm it's denied, not just that in-scope actions succeed.
- [ ] Kill the workload's pod/instance and confirm it restarts cleanly, re-authenticates to the secrets manager, and comes back healthy — a hardened config that can't recover from a restart isn't production-ready.
- [ ] Trigger the condition behind the defined security signal in a non-prod environment and confirm the alert actually routes to the destination in the table, not just that the detection query returns a match.

## Pitfalls

- **"We'll harden it after launch."** The unhardened version ships, gets traffic, and becomes the thing nobody wants to touch because "it's working." Hardening deferred past launch is hardening that doesn't happen — same cost-of-fix curve as L01, just moved to the infra layer.
- **Scanning the image but not gating on it.** Running Trivy in CI and printing the output to a log nobody reads is theater. It needs the same block/warn threshold treatment as source-level SAST (L07), or it's not a control.
- **Broad IAM "to unblock the sprint," never revisited.** `s3:*` gets attached under deadline pressure with a mental note to narrow it later. Later doesn't arrive until an incident forces it. Time-box the broad grant explicitly (e.g., a ticket with a date, per L07's exception process) rather than leaving it implicit.
- **Secrets in `ENV` instead of `ARG`, thinking that's safer.** It's marginally better (no image-history leak) but still puts the plaintext in every process listing and `docker inspect` call inside the running container. Both are wrong; only runtime injection from a secrets manager is right.
- **Rotating secrets in the manager but never testing that the workload actually picks up the new value.** Rotation that silently fails leaves you running on a stale credential with a false sense of security — worse than no rotation, because nobody's watching for it to break.
- **Alert fatigue from over-broad signals.** "Alert on every 4xx" produces so much noise that the one real signal drowns. Fewer, sharper, security-*specific* signals (per step 4) beat a firehose of generic error alerts.
- **A signal with no owner or routing.** A Grafana panel that shows something bad happening, but no alert, no on-call, no Slack channel — is a dashboard, not detection. If nobody's paged, it isn't monitored, it's decorated.
- **Treating base-image CVEs as someone else's problem.** "It's a Docker Hub image, not our code" is exactly the supply-chain blind spot from L05, just one layer deeper (the OS packages inside the image, not your `package.json`).
- **Root by default because it's the path of least resistance.** Most official base images default to root; overriding with `USER` is one line. Skipping it because "the container is isolated anyway" ignores that container escapes and misconfigured volume mounts are exactly the failure modes root-in-container was supposed to prevent.
- **One shared IAM identity across many services "for simplicity."** Convenient until one low-value service gets popped and the attacker inherits access to everything the shared role could touch — the blast-radius mistake called out in step 2.
- **Copy-pasting the previous service's policy instead of deriving this service's from its actual calls.** The fastest way to "least privilege" a new service is to skim its own SDK/API call sites, not to start from a sibling service's policy and prune — pruning from a working broad policy under deadline pressure quietly turns into "leave it as-is, it works."
- **No test for the negative case.** Teams verify the scoped IAM policy lets the service do its job, then stop. They never verify it *denies* the actions it shouldn't have — the same fail-open blind spot from L03, just relocated to a cloud policy instead of an `if` statement.

## Terms used

- **Least privilege (infra)** — an identity (IAM role, service account, container user) granted only the specific actions and resources it demonstrably needs, nothing broader "to be safe."
- **Secrets manager** — a dedicated service (Vault, AWS/GCP Secrets Manager) that stores credentials encrypted at rest, controls access via IAM, and supports rotation; the intended alternative to secrets in env vars or config files.
- **Baked-in secret** — a credential embedded in a container image at build time (via `ARG`/`ENV`/`COPY`), persisting in every image layer and readable by anyone who can pull the image.
- **Base image hardening** — minimizing and pinning the OS/runtime layer a container is built from: minimal package set, pinned digest, regular CVE scanning.
- **Distroless / minimal image** — a container base with no shell, package manager, or unnecessary OS tooling, reducing the tools available to an attacker who gets code execution inside the container.
- **Image digest pinning** — referencing a container base by its immutable SHA256 content hash rather than a mutable tag, so the same build always resolves to the same bits.
- **Runtime security monitoring** — detection tooling and logging aimed at the running system's behavior (auth decisions, API call patterns, process activity), as distinct from build-time static checks.
- **Security-relevant signal** — a specific, named, alertable condition (not a generic error or performance metric) that indicates a plausible security event, with defined detection logic and routing.
- **Alert routing** — the explicit path a signal takes from detection to a human who can act — which channel, which on-call rotation, what severity triggers a page versus a message.
- **Security SLO** — a measurable target for a security process, most commonly mean-time-to-detect or mean-time-to-respond for a defined class of signal.
- **Capability dropping** — removing Linux kernel capabilities (`CAP_NET_RAW`, `CAP_SYS_ADMIN`, etc.) from a container so a compromised process has fewer kernel-level actions available even with root inside the container.
- **Immutable infrastructure** — the practice of never patching a running instance/container in place; instead rebuilding and redeploying a new hardened artifact, so the running system always matches a known-good, scanned build.
- **Blast radius** — the scope of resources and data an attacker can reach once they've compromised a given workload; least privilege is the primary lever for shrinking it.
- **External Secrets Operator (or equivalent syncer)** — a controller pattern that mirrors entries from an external secrets manager into native platform secret objects (e.g., Kubernetes `Secret`s), so application manifests reference a synced secret rather than embedding one.
- **Policy-as-code for infra** — expressing IAM/role policies as versioned, reviewable files (Terraform, CloudFormation) rather than console click-ops, so least-privilege changes go through the same PR review as application code.

## Going deeper

- `../secrets-management/_index.md` — the full lifecycle of a secrets manager: rotation, access policies, break-glass procedures, and audit trails, beyond the "don't bake it in" default covered here.
- `../supply-chain-security/_index.md` — extends L05's dependency hygiene to the base-image and build-toolchain layer covered in this lesson's step 1.
- `../cicd-pipelines/_index.md` — where the image-scanning gate from this lesson plugs into the broader pipeline architecture from L07.
- `../sre-reliability-engineering/_index.md` — the SLO discipline this lesson borrows for security signals originates here; read it to see how error-budget thinking generalizes to security detection.
- `../incident-response/_index.md` — what happens the moment the signal from step 4 actually fires; this lesson stops at "alert routes to a human," IR picks up from there (see also L09, next).
- `../authorization/_index.md` — deepens the least-privilege identity model from step 2, particularly for service-to-service auth patterns beyond simple IAM role scoping.
- `../security-headers/_index.md` — a narrower, HTTP-specific instance of the same "safe default enforced by the platform, not by developer memory" principle, applied at the edge instead of the deploy layer.
- Continue to **L09 — Closing the Loop: Incidents Rewrite the Model** (`./L09-closing-the-feedback-loop.md`) to see how a real firing of the signal defined in this lesson's artifact feeds back into every earlier stage — design docs, gates, and defaults alike.
