# Secrets in CI/CD and Containers

> **The pipeline is the highest-traffic, lowest-watched handoff in your entire delivery chain**: a secret that falls out here doesn't just compromise one server — it compromises every environment the pipeline can reach.

**Tier:** Advanced  ·  **Lesson handle:** A pipeline deploying a containerized app where the cloud credential comes from OIDC (no stored key in CI) and the runtime secret is injected at deploy time — proven by an image whose history and `docker inspect` output contain no secret.

---

## Intuition

Picture the receiving dock at a large hospital. Dozens of trucks arrive every shift. Boxes come off conveyor belts, get sorted, relabeled, and sent down three different corridors. Everyone is busy, everyone is moving fast, and the dock supervisor is usually somewhere else. Now imagine that one of those boxes is labeled "pharmacy narcotics" and it sits on the open dock for twenty minutes between trucks. No one signed for it. Any orderly walking past could have looked at the label.

Your CI/CD pipeline is that loading dock. Code arrives, gets built, tested, packaged, and shipped to production — often in under ten minutes, often triggered by a merge, often watched by no one except a dashboard that turns green or red. Secrets transit the dock constantly: a database password to run migrations, a cloud API key to push an image to a registry, an SMTP credential to send test notifications. If your process isn't deliberate about where each secret enters, how long it lives there, and where it exits, you will eventually leave a box on the dock with the combination written on the outside.

There are two distinct failure modes to internalize before we talk mechanics. The first is the **pipeline failure**: a long-lived cloud credential gets stored in CI's variable settings, where it sits for years, visible to anyone with repo-admin access, occasionally logged when someone adds a debug step, and never rotated because rotation would require updating it in five different repos. The second is the **image failure**: a developer passes a secret to `docker build` as a build argument, or copies a credentials file into the image during construction, and that secret becomes a permanent fixture of the image — baked into a layer, readable from the registry, surfaced by `docker history` to anyone who can pull the image, forever. These two failure modes feel different but share a root cause: the secret was placed somewhere it could persist when it should only have been present for the instant it was needed.

The goal of this lesson is to route every secret through a path where it is present exactly when required and absent everywhere else — at rest in the manager, never at rest in CI config or image layers.

---

## What's actually happening

### Principle restated: pull from the manager, don't store in CI

The natural instinct when you first set up a CI pipeline is to go to the CI platform's "secrets" or "environment variables" settings page and paste in every credential the build needs. GitHub Actions calls these "encrypted secrets." GitLab calls them "CI/CD variables." CircleCI calls them "environment variables" or "contexts." They are all encrypted at rest in the CI platform's database, and they are all injected as environment variables into each job.

This is a significant improvement over hardcoding credentials in the repository, and for many teams it is a reasonable stopping point. But it has structural weaknesses that grow more serious as the organization scales.

First, **sprawl**: every secret stored in CI config is a copy that must be tracked, rotated, and decommissioned separately. If you have ten repositories each deploying to three environments, and you store a database password in each one, you have thirty copies of that password. When it rotates, you must update thirty places. If you miss one, that repo breaks silently.

Second, **persistence**: a secret entered into CI settings in 2019 may still be there in 2024. No one remembers why it was added. No one knows if it is still used. It has no expiry. The platform may log it if a build step echoes it accidentally — and build logs are often retained for months.

Third, **audit gap**: most CI platforms have limited audit logging for secret access. You know when a build ran; you may not know which builds actually read which secrets, or whether a human with admin access exported them through the settings UI.

The principle that addresses all three problems is: **store secrets in the secret manager, not in CI**. CI should only hold the credential needed to authenticate to the secret manager, and even that credential should be as short-lived as possible — ideally eliminated entirely via OIDC federation.

### OIDC federation: the pipeline earns trust without carrying a key

OIDC stands for OpenID Connect. In the context of CI/CD, OIDC federation is a protocol handshake that lets a pipeline job prove who it is to a cloud provider without holding a long-lived key.

Here is the sequence in plain English. When a GitHub Actions job starts, GitHub's OIDC provider mints a signed JWT — a JSON Web Token — that asserts claims about the job: the repository name, the branch, the workflow name, the environment being deployed to. The job can present this token to AWS, GCP, or Azure (all three support OIDC federation). The cloud provider's IAM system verifies the token's signature using GitHub's public keys (which the cloud provider fetches from GitHub's OIDC discovery endpoint). If the claims in the token match the conditions of a configured trust relationship, the cloud provider issues short-lived credentials — an AWS access key that expires in an hour, a GCP access token valid for an hour, an Azure access token valid for an hour. The pipeline uses those credentials to do whatever it is authorized to do, and then they expire on their own.

What lives in CI settings? Nothing. There is no long-lived AWS access key stored anywhere in GitHub. There is no secret to rotate, because the credential is re-issued fresh for each job. There is no secret to steal from CI settings, because CI settings hold no secret. The trust relationship lives entirely on the cloud provider's side — in an IAM role's trust policy, a workload identity federation configuration, or a federated credential on a service principal — and the CI platform's identity is the proof of access.

This is the solution to what Rung 6 called the "secret-zero problem" in the CI context. You do not need a stored credential to bootstrap access, because the pipeline's identity itself is the credential.

The trust conditions matter a great deal. A well-configured OIDC trust relationship on AWS might say: "I will issue credentials to tokens from GitHub Actions, but only for the repository `acme-corp/payments-api`, only for the `main` branch, and only for the `production` deployment environment." A badly configured one might say: "I will issue credentials to any token from GitHub Actions." The latter means any GitHub Actions job anywhere on GitHub — from any public repository — could obtain your cloud credentials. Always scope the trust conditions as tightly as the claim structure allows.

```mermaid
sequenceDiagram
    participant Job as CI Job
    participant OIDC as CI OIDC Provider
    participant Cloud as Cloud IAM

    Job->>OIDC: request identity token
    OIDC-->>Job: signed JWT with repo, branch, environment claims
    Job->>Cloud: exchange JWT for credentials
    Cloud->>Cloud: verify signature and trust conditions
    Cloud-->>Job: short-lived access credentials
    Note over Job,Cloud: no long-lived key stored in CI settings
```

*The pipeline's identity is the credential — nothing durable sits in CI configuration to steal.*

```yaml
permissions:
  id-token: write

steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789012:role/ci-deploy-role
      aws-region: us-east-1
```

### The image-layer trap: secrets baked into construction

A Docker image is a stack of layers. Each layer is the filesystem diff produced by one instruction in the Dockerfile. `RUN`, `COPY`, and `ADD` instructions create new layers. Those layers are immutable — once created, they are part of the image's history, addressable by content hash, and readable by anyone with pull access to the registry.

The trap has two common forms.

**Form one: `--build-arg`.** A developer passes a secret as a build argument: `docker build --build-arg NPM_TOKEN=secret123 .`. Inside the Dockerfile, `ARG NPM_TOKEN` exposes it as an environment variable during the build. Even if the Dockerfile never writes the token to disk explicitly, the argument value is stored in the image's metadata and visible in the output of `docker history --no-trunc`. It does not matter that the container does not use the token at runtime; it is in the image forever.

**Form two: `COPY` or `RUN` that reads a credentials file.** A developer copies a `.npmrc` or `pip.conf` that contains an auth token into the image for the install step, then deletes it in a later `RUN` instruction. The deletion creates a new layer that hides the file — but the layer where the file existed still exists underneath. Someone who extracts that layer's tar archive finds the file. A multi-stage build that only copies the final artifacts from the last stage is immune to this, but a single-stage build with a `RUN rm credentials.txt` is not.

The analogy: a secret `COPY`'d into an image layer is like sealing the combination to a safe inside the wall during construction. The wall looks finished. You cannot see the combination from outside. But anyone who breaks the wall open — or pulls the image and reads its layers — finds it intact. You cannot unbuild the wall without tearing the whole structure down and starting over.

**Form three: `ENV` in the Dockerfile.** `ENV SECRET=value` bakes the value into the image's environment configuration. Every container started from that image will have that environment variable, it will appear in `docker inspect`, and it will appear in `/proc/1/environ` inside the container. This is perhaps the most dangerous form because it affects runtime, not just build time.

The correct tool for build-time secret needs is the **build-time secret mount**, which many build systems support. Docker BuildKit's `RUN --mount=type=secret` syntax mounts a secret as a file available during a specific `RUN` instruction. The file is present only for the duration of that instruction; it is never written to any layer; it does not appear in `docker history`. The secret is passed in from outside at build invocation time and used ephemerally. BuildKit must be enabled (it is the default in recent Docker Desktop versions and in most CI environments), and the pipeline must supply the secret value — ideally by fetching it from the secret manager just before calling `docker build`.

### The runtime-env trap: secrets visible through inspect and /proc

Even when an image contains no baked-in secret, the way a container is started can expose secrets in ways that are hard to anticipate.

`docker run -e DATABASE_URL=postgres://user:pass@host/db my-image` passes the connection string as an environment variable. The application reads it, connects, everything works. But:

- `docker inspect <container-id>` returns the full container configuration, including all environment variables, in plaintext JSON. Anyone on the host with Docker socket access can read every secret passed this way.
- Inside the container, `/proc/1/environ` contains the process environment of PID 1 as a null-delimited string. Any process inside the container that can read files — including a compromised dependency — can read every environment variable of the main process.
- Container orchestration platforms typically log container configuration, and a misconfigured log shipper may forward environment variables to a log aggregator.
- If the container crashes and a crash dump or core dump is captured, the process environment may be embedded in it.

The right model for runtime secrets in containerized workloads is **runtime injection from the orchestrator or secret manager**, not static environment variables set at image build time or even at container start via `-e`. The application fetches its secrets from the manager at startup, or the orchestrator injects them as files into a tmpfs-mounted volume that is not persisted to disk and is not visible in `docker inspect`. Kubernetes Secrets mounted as volumes are a common implementation of this pattern; they appear as files inside the container at a path the application reads, and they are not in the container's environment configuration visible to `docker inspect`. A more robust version uses the secret manager's sidecar or CSI driver to inject secrets as ephemeral files with no copy stored in etcd.

The spectrum from worst to best for a given secret's position:

1. **Hardcoded in source** — in git history, visible to everyone, permanent.
2. **In CI config as a stored variable** — better, but sprawled, persistent, limited audit.
3. **In CI config, fetched from manager at job start** — good, manager is source of truth, CI variable is just the bootstrap auth.
4. **No CI config variable, OIDC bootstrap, fetch from manager** — excellent, nothing durable in CI.
5. **Image layer (build arg or COPY)** — disaster at build time, leaked to registry.
6. **Container env var (`-e` flag or `ENV` instruction)** — bad, visible via inspect and /proc.
7. **Build-time secret mount, runtime injection from manager** — correct, never persists.

---

## The workflow (copy this)

This workflow assumes a containerized application deployed via a CI/CD pipeline to a cloud provider that supports OIDC federation. It walks through replacing a stored cloud key with OIDC, fetching runtime secrets from the manager, using build-time secret mounts, and verifying the image is clean.

**Step 1: Configure OIDC trust on the cloud provider.**
On your cloud provider's IAM console, create a trust relationship between the provider's IAM system and your CI platform's OIDC issuer. Specify claim conditions: restrict to your organization's repository, the target branch, and the deployment environment. Note the role ARN, service account email, or managed identity client ID — this is what the pipeline will request credentials for.

**Step 2: Remove the stored cloud key from CI settings.**
Delete the long-lived access key or service account key JSON from CI's secrets or environment variables settings. Verify no workflow file references it. This step is irreversible only if you also revoke the key in the cloud provider's IAM console — do both.

**Step 3: Add OIDC token exchange to the pipeline job.**
Most CI platforms have a first-party action or step type for OIDC exchange. In GitHub Actions, set `permissions: id-token: write` on the job, then use the official AWS, GCP, or Azure OIDC action to exchange the token for short-lived credentials. The credentials are injected into subsequent steps' environments automatically. The entire exchange happens inside the CI runner's memory for the duration of the job; nothing is written to CI settings.

**Step 4: Fetch runtime secrets from the manager using the exchanged credentials.**
With the short-lived cloud credentials now available, add a pipeline step that uses the cloud provider's CLI or SDK to fetch each runtime secret from the secret manager and write it to a temporary file or export it as a masked environment variable scoped to the current job run. This is not the same as storing it in CI settings — it is ephemeral, exists only for this job execution, and is fetched fresh every run.

**Step 5: Build the image using build-time secret mounts.**
If any secret is needed during `docker build` (a private registry token, a private package feed token), pass it using BuildKit's secret mount syntax rather than `--build-arg`. The pipeline step looks like:

```
docker build \
  --secret id=npm_token,env=NPM_TOKEN \
  -t my-image:$COMMIT_SHA .
```

Inside the Dockerfile, the relevant `RUN` instruction uses:

```dockerfile
RUN --mount=type=secret,id=npm_token \
    NPM_TOKEN=$(cat /run/secrets/npm_token) npm ci
```

The token is never in a layer.

**Step 6: Push the image and deploy.**
The pipeline pushes the image to the registry (using the short-lived registry credential, itself obtained via OIDC or from the manager) and deploys to the orchestration platform. At deploy time, the orchestrator injects runtime secrets as volume-mounted files from its secret store, not as environment variables set in the deployment manifest.

**Step 7: Verify the image is clean.**
After the build completes, run two verification checks before allowing the image to be deployed:

```bash
# Check build history for any suspicious values
docker history --no-trunc my-image:$COMMIT_SHA

# Check the image's environment configuration
docker inspect my-image:$COMMIT_SHA | grep -A 20 '"Env"'
```

Neither output should contain any secret value. If your CI platform supports it, add a secret-scanning step that runs `docker history --no-trunc` and pipes the output through your secret scanner. A clean image — no secrets in history, no secrets in inspect — is the artifact the pipeline produces.

---

## Produce the artifact

The handle for this lesson is a pipeline secret-flow checklist. Use this as a review gate before merging any CI pipeline change or Dockerfile change.

```
## Pipeline Secret-Flow Checklist
## Run this review on every PR that touches .github/workflows/, .gitlab-ci.yml,
## Dockerfile, docker-compose.yml, or any deployment manifest.

### Source (secret manager)
[ ] All secrets live in the secret manager as the authoritative source of truth.
[ ] No plaintext secret values are present in any .env file committed to the repo.
[ ] No plaintext secret values are present in any CI configuration file.

### CI authentication (OIDC or minimal bootstrap)
[ ] The pipeline authenticates to the cloud provider via OIDC federation.
    -- OR --
    The pipeline uses a short-lived bootstrap credential stored in CI settings
    solely to authenticate to the secret manager, with no other permissions.
[ ] No long-lived cloud access key or service account key JSON is stored
    in CI's secret/variable settings.
[ ] OIDC trust conditions are scoped: repo name, branch, and environment are
    all constrained. ("Any GitHub Actions token" is NOT acceptable.)

### Build time
[ ] No secret is passed as a --build-arg to docker build.
[ ] No secret is placed in an ENV instruction in any Dockerfile.
[ ] No credentials file is COPY'd or ADD'd into any image layer, even temporarily.
[ ] Build-time secrets (e.g., private package feed tokens) use BuildKit
    --mount=type=secret syntax.
[ ] Multi-stage builds copy only final artifacts to the shipped stage; no
    intermediate stage containing a secret credential is present in the
    final image.

### Image verification (automated gate)
[ ] docker history --no-trunc <image> contains no secret values.
[ ] docker inspect <image> Env section contains no secret values.
[ ] Image has been scanned by the secret scanner; scan passed.

### Deploy / runtime
[ ] Runtime secrets are injected at deploy time from the orchestrator or manager,
    not set as static environment variables in the deployment manifest.
[ ] Secrets injected as volume-mounted files, not as -e flags or env: keys
    in the deployment config, wherever the orchestrator supports it.
[ ] No secret value is logged by any build or deploy step.
    (Check for echo, print, set -x, debug: true patterns.)

### Rotation & cleanup
[ ] Each secret in the manager has a defined rotation schedule.
[ ] Any old CI-settings secret that was replaced by OIDC has been revoked
    at the cloud provider, not just deleted from CI settings.
[ ] Build logs are retention-limited and access-controlled.
```

---

## Pitfalls

**Pitfall 1: Passing secrets as build arguments.**
The tell: `docker build --build-arg SECRET=value` appears in a pipeline script, or `ARG` appears in a Dockerfile near an instruction that fetches private dependencies. The secret ends up in `docker history --no-trunc` and is readable by anyone who can pull the image from the registry.
Fix: Switch to BuildKit secret mounts. `RUN --mount=type=secret,id=my_secret` makes the secret available as a tmpfs file for that instruction only, never written to any layer.

**Pitfall 2: Echoing secrets in build or deploy logs.**
The tell: A build step contains `echo $SECRET` for debugging, or `set -x` is active in a shell script that handles secrets, or a dependency installer prints the auth URL with embedded credentials during install. The secret now lives in build logs, which are often retained for ninety days or more and accessible to everyone with repo read access.
Fix: Never echo secret values. Use `set +x` around any code that handles secrets if the pipeline uses `set -x`. Use credential helpers (like Docker's `docker credential-helper` or npm's `_auth` mechanism that reads from a file rather than embedding in URLs) to prevent tokens from appearing in URLs. Mask secrets in the CI platform's settings so they are redacted from logs, but treat masking as a safety net, not a primary defense — a partially printed secret, or a secret split across two log lines, may not be masked.

**Pitfall 3: Storing a long-lived cloud key in CI settings.**
The tell: AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY are present in CI's environment variables settings and have been there since the project was created. The key has never been rotated. Multiple pipelines and developers know the key value. It has broad permissions because it was originally created for convenience.
Fix: Migrate to OIDC federation. Configure the cloud provider trust relationship, remove the stored key from CI settings, and revoke the key in the cloud provider's IAM console. The revocation step is critical — deleting from CI settings alone does not invalidate the key if it was ever exported or logged.

**Pitfall 4: Setting runtime secrets as environment variables in the image or deployment manifest.**
The tell: The Dockerfile contains `ENV DATABASE_URL=...` with a placeholder that gets substituted at build time, or the Kubernetes deployment YAML has `env: - name: SECRET value: $(SECRET_VALUE)` with the value resolved from a CI variable rather than a Kubernetes Secret object.
Fix: Never bake runtime secrets into the image. For Kubernetes, use a Secret object and reference it via `envFrom` or a volume mount. For static environments, use the orchestrator's native secret injection mechanism. Prefer volume-mounted files over environment variables: files are not visible in `docker inspect`, are easier to rotate without restarting the container (some orchestrators can update the mounted file in place), and do not appear in `/proc/1/environ`.

**Pitfall 5: Assuming a private registry makes baked-in layers safe.**
The tell: "It's fine — our registry is private, so only our team can pull the image." The assumption is that access control on the registry is a sufficient defense against layer leakage.
Fix: Defense in depth. Private registries are a valid control, but they do not protect against: a registry misconfiguration, a compromised developer laptop that has registry credentials, a build artifact stored in a less-controlled location (local Docker daemon cache, a test environment), or a future decision to open-source the project. If no secret is in the layer, none of these vectors expose a secret. Treat image cleanliness as a property of the image itself, not a property of the registry's access control.

**Pitfall 6: Multi-stage builds that still carry the secret in an early stage.**
The tell: A Dockerfile uses a multi-stage build and the developer believes this "removes" the secret because the final `FROM scratch` or `FROM alpine` stage does not contain it. The intermediate build stage — the one that ran `npm ci` with `--build-arg NPM_TOKEN` — still exists in the build cache and may be pushed to the registry as an intermediate image by some CI configurations.
Fix: Use BuildKit secret mounts rather than build args regardless of staging strategy. If you cannot avoid passing a secret in an early stage, ensure your CI configuration does not push intermediate layers to the registry (most modern CI configurations with `docker buildx` and inline caching do push them by default for cache purposes — check explicitly). The cleanest approach is to treat every stage as potentially leakable and use secret mounts throughout.

---

## Terms used

- **CI/CD**: Continuous Integration / Continuous Delivery (or Deployment). The automated pipeline that runs on code changes to build, test, and ship software. The "CI" phase typically handles building and testing; the "CD" phase handles deploying to environments.

- **OIDC**: OpenID Connect. An identity layer built on top of OAuth 2.0 that allows one system to verify the identity of another system using a signed JWT. In the CI/CD context, the CI platform acts as an identity provider that issues signed tokens representing individual job runs.

- **OIDC federation**: A trust relationship between a CI platform's OIDC identity provider and a cloud provider's IAM system. The cloud provider trusts signed tokens from the CI platform, and will issue short-lived credentials to jobs whose tokens match specified claim conditions. No long-lived key is exchanged or stored.

- **Federated credentials**: The configuration object on the cloud provider's side that defines the trust relationship for OIDC federation — which issuer is trusted, which claims are required, and what role or identity to assume when the conditions match.

- **Image layer**: An immutable filesystem diff produced by a single Dockerfile instruction (`RUN`, `COPY`, `ADD`). Layers are stacked to produce the final image. Each layer is independently addressable by content hash and can be extracted and inspected by anyone with image pull access.

- **Build argument**: A value passed to `docker build` via the `--build-arg` flag and declared inside a Dockerfile with `ARG`. Build arguments are available as environment variables during the build. Their values are stored in the image's metadata and visible in `docker history --no-trunc`, making them an unsafe vehicle for secrets.

- **Build-time secret mount**: A mechanism (in Docker BuildKit: `RUN --mount=type=secret`) that makes a secret available as a file during a single `RUN` instruction without writing it to any image layer. The file exists only in a tmpfs mount for the duration of that instruction. It does not appear in `docker history` and is not present in the final image.

- **Runtime injection**: Delivering a secret to a running container at the moment the container starts (or during its operation), rather than embedding it in the image. Common implementations include Kubernetes Secret volume mounts, AWS Secrets Manager sidecar containers, and HashiCorp Vault Agent injectors.

- **docker inspect**: A Docker CLI command that returns detailed configuration and state information about a container or image in JSON format, including all environment variables. A secret present in a container's environment will appear in plaintext in this output, accessible to anyone with Docker socket access on the host.

- **Image history**: The record of all instructions that produced an image's layers, viewable with `docker history`. With the `--no-trunc` flag, full command strings are shown, including build argument values. This is the mechanism by which a secret passed as `--build-arg` becomes visible after the fact.

- **Registry**: A server that stores and distributes container images. Images are pushed to a registry after building and pulled from it during deployment. A private registry restricts who can push and pull, but does not prevent layer inspection by authorized users.

- **Credential**: A piece of information used to authenticate or authorize — a password, an API key, a private key, a token. The term is broader than "secret" but for practical purposes in this lesson they are used interchangeably.

- **Token**: A compact, self-contained string used for authentication or authorization. In the OIDC context, a JWT (JSON Web Token) signed by the issuer. Tokens can be short-lived and scoped, which is what makes them preferable to long-lived keys in pipeline contexts.

- **Blast radius**: The scope of damage if a secret is compromised. A stored CI key with broad IAM permissions has a large blast radius; an OIDC-issued credential valid for one hour scoped to one operation has a small blast radius.

- **Secret manager**: A dedicated system (AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, HashiCorp Vault) that stores secrets encrypted at rest, provides access-controlled fetch operations, maintains audit logs, and supports versioning and rotation.

- **Audit log**: A tamper-evident record of who accessed what, when. A proper secret manager emits an audit log entry for every secret fetch operation, enabling forensic investigation after a suspected leak.

---

## Going deeper

**Read:** The Docker BuildKit documentation covers `--mount=type=secret` in detail, including how to pass secrets from the host environment, from a file, or from a Docker secret object. The section on multi-stage builds and cache behavior is worth reading alongside it.

**Read:** Your cloud provider's OIDC federation documentation is the definitive reference for configuring trust relationships. AWS calls the feature "Web Identity Federation" or "OIDC identity providers." GCP calls it "Workload Identity Federation." Azure calls it "Federated credentials on a managed identity or app registration." Each has a subtly different claim structure; study the exact claim names before writing trust conditions.

**Practice:** Take an existing pipeline that uses stored cloud credentials. Configure OIDC federation on the cloud provider for a test role with minimal permissions. Update the pipeline to use the OIDC exchange action and confirm the stored key can be deleted. Then run `docker inspect` on the image the pipeline produces and verify no secret appears.

**Practice:** Build a small image with a deliberately bad Dockerfile — one that copies a credentials file and deletes it in a later layer — then run `docker history --no-trunc` and observe the credential in the history. Then rebuild using a BuildKit secret mount and observe the absence. The contrast is instructive and concrete.

**Bridge to Rung 9:** Everything on this rung assumes the secret manager is the authoritative store and the pipeline fetches from it at runtime. But some teams use GitOps: the desired state of the cluster, including which secrets are needed, is declared in a Git repository and applied by a reconciliation controller. GitOps creates a tension — everything should be in Git, but secrets cannot be in Git as plaintext. Rung 9 resolves that tension with tools like SOPS (which encrypts secret values in-place in a YAML file, commits the ciphertext, and decrypts at apply time), Sealed Secrets (which encrypts a Kubernetes Secret object using the cluster's public key and commits the sealed ciphertext), and External Secrets (which keeps secrets entirely in the manager and generates Kubernetes Secret objects from them at reconciliation time). Each approach has different custody, recovery, and trust-boundary tradeoffs — which is exactly the question Rung 9 answers.
