# Rung 8 — Environment Promotion and GitOps: Declaring Where Things Should Be

> **You built once and gated hard — now design where that artifact travels and who decides it goes there**: promotion is a deliberate, auditable decision to advance a single immutable artifact from one environment to the next, and GitOps is the discipline of declaring each environment's desired state in a repository so a reconciler — not a human at a keyboard — converges reality to the declaration.

**Tier:** Advanced  ·  **Lesson handle:** A promotion flow document that advances a single artifact version dev→staging→prod with per-environment config injected, plus a declarative desired-state snippet for the production environment, plus one sentence each describing how a deploy, a rollback, and a detected drift play out under that model.

---

## Intuition

Imagine a house with central heating. You do not walk to the furnace, hold a flame to a pilot, count to sixty, then walk back to your bedroom to feel whether the temperature changed. You set the thermostat to 20 °C and walk away. The thermostat — a small feedback controller — continuously reads the room's actual temperature, compares it to the target you declared, and opens or closes a valve to close the gap. If someone opens a window and cold air floods in, you did not issue a command to respond; the controller detected the deviation on its own and compensated. If you want a different target temperature, you change the declaration on the thermostat — you do not touch the furnace at all.

That is GitOps in a single image. Your Git repository is the thermostat display. The number you set there is the desired state — "production should be running artifact version 2.7.14 with these config values." A reconciler process, running near or inside your environment, is the controller. The live cluster is the room temperature. The reconciler continuously samples the gap between what the repo says and what the cluster is actually running, and when it finds a gap it drives the cluster toward the declaration. A deploy is not an imperative command you send outward; it is a change to the thermostat setting — a merge into the repository. A rollback is turning the thermostat back down — a revert. Drift — someone who SSH'd into the furnace room and manually turned a valve — is detected the next time the controller reads the room temperature and finds it disagrees with the declared target.

But before you can declare desired state per environment, you need a clean artifact to declare *about*. Rung 4 taught you to build once and promote that immutable artifact through environments. Rung 6 taught you to gate that artifact with quality and security checks before it advances. Rung 8 takes both of those and asks: what does the full cross-environment flow look like when you design it deliberately, and how do you express it so the system can manage itself?

---

## What's actually happening

### Promotion: advancing a decision, not a rebuild

When people first set up CI/CD they often write a pipeline that builds from source in every environment: one job that builds and deploys to dev, another that builds *again* and deploys to staging, another that builds a third time for production. This feels natural — each environment gets a fresh build from the same branch. It is also quietly wrong.

Every time you build, you introduce a gap. The build tool version on the runner might differ. A transitive dependency might have been updated in your package registry between the two builds. The compile flags might differ. Even with excellent pinning and lockfiles, you have introduced an opportunity for the staging artifact to not be byte-for-byte identical to the dev artifact. When something goes wrong in production, you want to be able to say with certainty: "the binary in production is the binary we tested." If you rebuilt at each stage you cannot say that.

Promotion eliminates that gap. You build once — in the earliest stage, the moment a commit lands — and you put the resulting artifact into an artifact registry under an immutable address (a content digest, a commit-derived version tag, or both). Every subsequent environment does not build; it *fetches that artifact by address* and deploys it. Dev ran artifact `app:sha-a3f4b2c`. Staging ran `app:sha-a3f4b2c`. Production will run `app:sha-a3f4b2c`. The artifact is a constant across the entire promotion flow.

Promotion is therefore a decision event, not a build event. Something — a person pressing an approval button, an automated gate checking that tests passed, a scheduled promotion window — makes the judgment: "this version is ready to advance to the next environment." That decision is recorded. The pipeline or deployment system then fetches the already-built artifact and deploys it into the target environment.

```mermaid
flowchart LR
    Commit["Commit lands"] --> Build["Build once<br/>artifact registry: app:sha-a3f4b2c"]
    Build --> Dev["Deploy to dev<br/>(fetch by address)"]
    Dev --> GateStage{"Gate:<br/>tests passed?"}
    GateStage -->|yes| Staging["Deploy to staging<br/>(fetch same artifact)"]
    GateStage -->|no| Blocked1["Promotion blocked"]
    Staging --> GateProd{"Gate:<br/>approval + soak"}
    GateProd -->|yes| Prod["Deploy to prod<br/>(fetch same artifact)"]
    GateProd -->|no| Blocked2["Promotion blocked"]
```
*The same artifact address moves through every gate — nothing downstream ever rebuilds it.*

### Config injection: the only thing that changes

If the artifact is constant, something must vary between environments — and that something is configuration. The application image you built does not know whether it is in dev, staging, or production. It reads its configuration at startup. Configuration includes things like:

- **External service URLs**: dev talks to a dev database, staging to a staging database, production to the production database
- **Feature flags**: staging might enable a feature that production has not yet turned on
- **Resource sizing**: dev might run with a single replica on a small instance; production might run with ten replicas on larger instances
- **Logging verbosity**: dev and staging might emit debug logs; production might emit only warnings and errors
- **Secret references**: which secret in the secret store should be mounted as the database password for this environment

None of these belong inside the artifact. The artifact is the what — the compiled code. The configuration is the how-it-runs, and it is injected at deploy time from sources that are environment-specific: environment variables, mounted config files, secret store references, or a combination.

A key discipline here is keeping configuration *additive* across environments rather than *divergent*. Every environment should be running the same application, reading from the same configuration schema, just with different values. When staging has a config key that production does not, or production has a resource shape that was never tested in staging, you have introduced a hidden gap — and that gap will eventually surface as a production incident that staging never caught.

### Auditability: who promoted what, when

Promotion creates natural audit points. A well-designed promotion flow records, for every advancement:

- Which artifact version was promoted (the digest or version tag)
- From which environment to which environment
- Who or what authorized the promotion (a named person via approval, an automated gate, a scheduled window)
- When the promotion happened
- What the previous version was in the target environment before the promotion

This record is not optional ornamentation. It is what lets you answer "what was running in production at 14:32 last Tuesday?" which is the question that always matters during an incident. It is also what lets you answer "who approved this version going to production?" for compliance purposes.

In a GitOps model, much of this audit trail is provided automatically by the Git history of the repository that declares the environments' desired states — every merge that advanced a version is timestamped and attributed. In a non-GitOps promotion model, you need an explicit promotion log in your pipeline tool, your artifact registry's event log, or a deployment tracking system.

### GitOps: Git as the source of truth for desired state

GitOps is a practice, not a product or a standard. The core principle is: the desired state of each environment is expressed as files in a Git repository, and a reconciler process continuously ensures the live environment matches those files.

What does "desired state" look like as a file? It depends on your runtime. For a container platform, it is typically a set of manifests — descriptions of what should be running, with what image, how many instances, what configuration, what resource limits, what network policies. The manifests describe the *end state you want*, not the *procedure to reach it*. You declare that production should have three replicas of the application container running image `app@sha256:a3f4b2c...`, with a config map containing certain values and a secret mounted from the secret store. The reconciler reads that declaration and makes it true. You do not write imperative commands: "scale to 3, then pull image, then restart, then check health." You write the desired outcome, and the reconciler figures out the procedure.

The repository that holds these declarations is sometimes called the "environment repo" or "config repo." Some teams keep it in the same repository as the application source code; others keep it separate. The tradeoffs are real: a single repo is simpler and keeps application version and its deployment config in one place; a separate repo means you can audit infrastructure changes without sifting through application commits, and you can give deployment access to a reconciler without giving it access to application source code.

### The reconciler: a controller that never sleeps

The reconciler is the engine of GitOps. It is a process — typically running inside or adjacent to the environment it manages — that does three things on a loop:

1. **Read desired state** from the Git repository
2. **Read actual state** from the live environment
3. **Compute the diff** between desired and actual, and apply changes to close the gap

When the diff is empty, the reconciler does nothing. When someone merges a change to the environment repo — updating the artifact version, changing a replica count, modifying a config value — the reconciler notices the new desired state, computes what needs to change, and applies it. This is a deploy. No one SSHd into a server. No one ran a script. The deploy happened because the reconciler read the new declaration and converged.

```mermaid
sequenceDiagram
    participant Repo as Environment repo
    participant Recon as Reconciler
    participant Env as Live environment

    loop Every reconciliation cycle
        Recon->>Repo: Read desired state
        Recon->>Env: Read actual state
        Recon->>Recon: Compute diff
        alt Diff is empty
            Recon-->>Recon: Do nothing
        else Diff found
            Recon->>Env: Apply changes to close gap
        end
    end
```
*The reconciler pulls from both sides on a loop, nobody pushes commands into the environment.*

The "pull-based" aspect is crucial. The reconciler reaches outward from the environment to read the repository. The repository does not push commands into the environment. This has a security implication: the environment's network boundary does not need an inbound port for deployment tooling to reach through. The credentials for write access to the environment live *inside* the environment (held by the reconciler), not in the CI system. This is particularly valuable when the environment is in a locked-down network, a customer's cloud account, or a highly regulated perimeter where you want a small, audited surface for what can modify production.

### Pull-based reconciliation vs push-based deploys

Pull-based reconciliation is not the only model, and it is not right for every situation. Push-based deploys — where the CI pipeline directly commands the environment to deploy, via a CLI, an API call, or an SSH command — are simpler to set up and easier to reason about for small setups.

**Push-based deploys** work like this: the pipeline, after building and testing the artifact, calls the target environment's API and says "run this version now." The pipeline has credentials for the target environment (carefully scoped). The deploy is synchronous from the pipeline's perspective — it can wait for the deployment to complete and fail the pipeline run if the deploy fails.

Push-based deploys are fine and often appropriate when:
- You have a small number of target environments (one to a handful)
- The environments are accessible from the CI network
- Deployment is infrequent enough that synchronous rollout makes sense
- You do not need the audit-trail and drift-detection properties of GitOps
- Your environments are not clustered systems that have their own notion of desired state

**Pull-based reconciliation** becomes compelling when:
- The number of target environments grows large (dozens of clusters, hundreds of namespaces)
- Environments are air-gapped, in customer tenants, or behind strict perimeters
- Drift is a genuine operational risk (people have historically made hand-edits to production)
- You want Git history as a first-class audit trail of every change to every environment
- You want rollback to be an atomic, low-risk operation (a Git revert that the reconciler picks up)

The tradeoff is complexity and lag. With push-based deployment, the pipeline knows immediately when a deploy succeeds or fails. With pull-based reconciliation, there is an inherent lag between when you merge the state change and when the reconciler notices it, fetches the new state, applies it, and reports health. That lag is usually short — seconds to a couple of minutes — but it means "merge to deploy" is not instantaneous, and the CI pipeline run that merged the change may have already shown green before the deploy actually completes. Monitoring the reconciler's own status is a separate concern from monitoring the pipeline run.

### Deploy, rollback, and drift under GitOps

**A deploy** is a pull request that updates the artifact version (and any related config changes) in the environment's desired-state files, reviewed and merged into the main branch of the environment repo. The reconciler detects the change, computes the diff, and applies the new version to the live environment. The Git commit is the record of who deployed what, when.

**A rollback** is a revert commit in the environment repo. You identify the last known-good state in Git history — the commit that declared version 2.7.12 before you merged 2.7.14 — and you create a new commit that restores those file contents. The reconciler detects the change to desired state and applies it, effectively re-deploying the previous artifact version. Because the artifact is immutable and still in the registry under its original address, the rollback does not require rebuilding anything; it is purely a change to what the environment is pointing at.

**Drift** is the state where the live environment has diverged from what the repository declares. This happens when someone bypasses the GitOps flow and makes a direct change to the running environment — editing a config value via a dashboard, scaling a service manually from the CLI, patching a running container. The reconciler, on its next reconciliation loop, compares desired state to actual state, finds the gap, and corrects it — reverting the manual change. This can surprise operators who are used to being able to make quick fixes by hand. The discipline of GitOps is that the repository is the only place you make changes. If you need to make an emergency change, you make it in the repository (even if you merge without full review in an incident), and the reconciler applies it.

```mermaid
flowchart TD
    Converged["Converged<br/>(actual = desired)"]
    Converged -->|"PR merged: new artifact version"| Deploy["Deploy<br/>reconciler applies new desired state"]
    Deploy --> Converged
    Converged -->|"Revert commit merged"| Rollback["Rollback<br/>reconciler applies prior desired state"]
    Rollback --> Converged
    Converged -->|"Manual change to live env<br/>(bypasses repo)"| Drift["Drift<br/>actual != desired"]
    Drift -->|"Next reconciliation loop"| Correct["Reconciler corrects<br/>+ emits drift alert"]
    Correct --> Converged
```
*Deploy and rollback both start with a Git change; drift starts without one, and the reconciler erases it regardless.*

### The relationship to deploy strategies

This lesson focuses on the *mechanics* of promotion and declaration. It deliberately does not cover canary deployments, blue-green switches, feature flags, traffic splitting, or progressive rollout strategies. Those topics belong to release management and deploy strategy. They layer on top of the foundation described here — you still need a clear promotion flow and a single source of truth for desired state regardless of whether your production deployment uses a canary or a full cutover. Rung 9 (reproducibility and trust) and a separate release-management guide are the right places to explore those patterns.

---

## The workflow (copy this)

This is the sequence you follow to design and operate a promotion flow with GitOps for production.

**1. Define the promotion path explicitly.**
Write down the environments in order: dev → staging → prod. For each transition, decide: what gate authorizes advancement? (Automated test pass? Manual approval? Both? A scheduled deployment window?) Write this down as a document or a pipeline policy before you write any pipeline YAML.

**2. Build the artifact exactly once.**
In the first pipeline stage — triggered by a commit to your integration branch — build the artifact and push it to your artifact registry under an immutable address derived from the commit (a content digest, a version tag incorporating the short commit SHA, or both). Do not build again anywhere downstream.

**3. Define environment-specific config separately from the artifact.**
For each environment, identify every value that differs: URLs, replica counts, resource limits, feature flag states, secret references. Store these in environment-specific config files (not inside the artifact). Commit these to your GitOps environment repo (but never put secret *values* there — only references to where secrets live in a secret store).

**4. Express each environment's desired state declaratively.**
In your environment repo, create a directory or set of files per environment. Each environment's files declare: which artifact version should be running, which config values apply, what resource shape the environment should have. Structure this so a diff between two commits clearly shows what changed between deploys.

**5. Configure the reconciler.**
Point a reconciler process at your environment repo (and the specific path or branch for each environment) and at the target environment. The reconciler will begin continuously comparing declared state to actual state.

**6. Execute a deploy by merging, not by running a script.**
When you want to advance artifact version X to staging, open a pull request in the environment repo that updates the artifact version in staging's desired-state files. Get it reviewed, merge it. The reconciler applies the change. Monitor the reconciler's status output (not the CI pipeline run) to confirm the deploy completed.

**7. Execute a promotion to production the same way.**
After staging is stable and whatever manual approval or automated soak-time gate you defined has passed, open a pull request in the environment repo that updates production's desired-state files to the same artifact version. Merge. The reconciler applies. Monitor.

**8. Execute a rollback by reverting.**
If production needs to go back, create a revert commit (or a new commit restoring the previous artifact version) in the environment repo. Merge it. The reconciler applies the rollback. The artifact is already in the registry at its original address; nothing needs to be rebuilt.

**9. Treat drift alerts as incidents.**
Configure your reconciler to emit an alert when it detects that actual state differs from desired state and cannot automatically converge (for example, if the divergence involves something outside the reconciler's permissions). Treat these alerts as incidents, not noise. The discipline is: if it is not in the repo, it is not the desired state, and something is wrong.

**10. Record the promotion audit trail.**
Whether through Git history, your pipeline tool's promotion log, or a deployment tracking system, ensure you can answer "what version was in production at time T?" and "who authorized this version for production?" for any point in the last N months.

---

## Produce the artifact

Below is the template for the lesson handle: a promotion flow document, a declarative desired-state snippet for production, and three one-sentence scenarios. Fill in the bracketed placeholders for your service.

```markdown
# Promotion Flow: [Service Name]

## Artifact
- Built once at: CI pipeline run on merge to `main`
- Artifact address: `[registry-host]/[org]/[service]:[commit-sha]`
  (also tagged `:latest-staging` and `:latest-prod` as mutable convenience aliases
   but the immutable digest is the source of truth for promotion)

## Promotion Path

| Step | From     | To       | Gate                                          |
|------|----------|----------|-----------------------------------------------|
| 1    | —        | dev      | Automated: CI passes (unit + integration)     |
| 2    | dev      | staging  | Automated: e2e test suite passes on dev build |
| 3    | staging  | prod     | Manual: 1 engineer approval + 2-hour soak     |

## Per-Environment Config Injected at Deploy Time

### dev
- DATABASE_URL: injected from secret store ref `secrets/dev/database-url`
- REPLICA_COUNT: 1
- LOG_LEVEL: debug
- FEATURE_NEW_CHECKOUT: enabled

### staging
- DATABASE_URL: injected from secret store ref `secrets/staging/database-url`
- REPLICA_COUNT: 2
- LOG_LEVEL: info
- FEATURE_NEW_CHECKOUT: enabled

### prod
- DATABASE_URL: injected from secret store ref `secrets/prod/database-url`
- REPLICA_COUNT: 5
- LOG_LEVEL: warn
- FEATURE_NEW_CHECKOUT: disabled

## Promotion is NOT a rebuild
The artifact built at step 1 is the identical artifact deployed to staging and prod.
No source compilation occurs at steps 2 or 3.
```

---

```yaml
# GitOps environment repo: environments/prod/deployment.yaml
# This file is the single source of truth for what production should be running.
# To deploy: open a PR updating `image.tag`, get it reviewed, merge.
# To roll back: revert this file to a prior commit, merge.
# Drift: if the live cluster diverges from this file, the reconciler corrects it.

service: checkout-api
environment: prod

image:
  registry: registry.example.internal
  repository: org/checkout-api
  # Use the immutable digest, not a mutable tag.
  # Updating this value IS the deploy.
  digest: sha256:a3f4b2c8e1d9f7a02b6c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4
  # Human-readable label only — not used for pull
  tag: "2.7.14-a3f4b2c"

replicas: 5

resources:
  requests:
    cpu: "250m"
    memory: "512Mi"
  limits:
    cpu: "1000m"
    memory: "1Gi"

config:
  LOG_LEVEL: warn
  FEATURE_NEW_CHECKOUT: "false"
  # Secret values are NEVER written here.
  # References to the secret store are written here.
  DATABASE_URL_SECRET_REF: "secrets/prod/database-url"

health_check:
  path: /healthz
  initial_delay_seconds: 15
  period_seconds: 10

# Promotion metadata (informational; actual history is in Git)
promoted_from: staging
promoted_by: alice@example.com
promoted_at: "2026-06-14T11:32:00Z"
previous_digest: sha256:b2e5c1d7f3a8b0c4e6d2f9a1b3c5d7e8f0a2b4c6d8e0f2a4b6c8d0e2f4a6b8c0
```

---

```markdown
## Three Scenarios

**Deploy:** Merging a pull request that updates `image.digest` in
`environments/prod/deployment.yaml` to the new artifact version causes the reconciler
to detect the changed desired state and roll out the new artifact to the production
cluster, without anyone running a deploy command.

**Rollback:** Reverting the merge commit that introduced the new `image.digest` in
`environments/prod/deployment.yaml` causes the reconciler to detect the restored
prior digest as desired state and re-deploy the previous artifact version, which is
still available in the registry at its original immutable address.

**Drift:** An operator manually scales the production deployment to 10 replicas via
the cluster CLI; on its next reconciliation loop the reconciler detects that actual
replica count (10) diverges from declared replica count (5), corrects it back to 5,
and emits a drift alert attributing the correction to reconciliation of the
environments/prod/deployment.yaml source.
```

---

## Pitfalls

**Pitfall 1: Rebuilding at each environment instead of promoting**
The tell: your pipeline YAML has a `build` step inside both the staging and production deploy jobs, not just in the initial CI job. Two builds from the same commit SHA will usually produce the same artifact — but "usually" is not "provably," and the gap is exactly where subtle supply-chain problems and environment-specific compile differences hide.
Fix: build once in the earliest pipeline stage, push the artifact to a registry under its immutable address, and have all downstream stages fetch that address. Remove all `build` steps from deploy jobs.

**Pitfall 2: Config drift between environments — staging "proves" something prod won't have**
The tell: you discover a production incident where the root cause is a config value that exists in staging but was never added to prod's config, or vice versa. Staging passed; prod failed; the artifact was not the variable — an undeclared config difference was.
Fix: define the canonical set of config keys in one place and validate, as part of the promotion gate, that all required keys are present for the target environment. Any key in staging's config that is absent from prod's config should be a gate failure.

**Pitfall 3: Hand-editing production outside the repository**
The tell: engineers routinely make "quick fixes" to the live cluster via a dashboard or CLI, understanding that "the reconciler will sync eventually anyway." Over time, the repository drifts from reality, and when someone does look at the repo they see a state that does not match what is actually running.
Fix: treat the reconciler's correction of drift as an operational alert requiring a follow-up post-mortem question: "why did this change happen outside the repo?" Establish the cultural norm that the repo is the only channel for changes to production, including emergency changes.

**Pitfall 4: Secrets in the GitOps repo in plaintext**
The tell: the environment repo contains actual connection strings, API keys, or passwords in YAML or JSON files — because it was convenient to keep all config in one place.
Fix: never write secret *values* into the environment repo. Write *references* to secrets in your secret store (a path in a vault, the name of a platform secret, an external secrets operator reference). The reconciler or the workload fetches the actual value from the store at deploy time. Anyone with read access to the repo learns only that a secret exists and where it lives — not what it is.

**Pitfall 5: Treating "merge to deploy" as instantaneous and monitoring the CI run instead of the reconciler**
The tell: an engineer merges the deploy PR, sees the CI check go green, and announces in Slack that the deploy is done — while the reconciler is still converging, or has silently failed to apply a change due to a validation error.
Fix: distinguish between "the PR merged successfully" and "the reconciler has applied the desired state and the workload is healthy." Monitor the reconciler's own status — most reconciler tooling exposes a sync status and health status per environment that is the authoritative signal of deploy completion. Build alerting around reconciler health, not pipeline run status.

**Pitfall 6: No audit trail for promotions in a push-based model**
The tell: you can tell what is running in production right now from the cluster's state, but you cannot reconstruct what was running last Thursday at 14:00, who promoted it, or what gate authorized the promotion — because the promotion was a script run manually from an engineer's laptop with no recorded event.
Fix: require all promotions to go through a pipeline job (not a manual CLI invocation) that records the promotion event — artifact version, source environment, target environment, authorizing identity, timestamp — to a durable log before executing the deploy. In a GitOps model this is mostly handled by Git history, but you still need the annotations (who opened the PR, who approved it) to reconstruct intent.

---

## Terms used

- **Artifact**: The deployable output of a build — a container image, a compiled binary, a packaged archive — stored in a registry under an immutable address. Distinct from source code.

- **Artifact registry**: A storage service that holds versioned, immutable artifacts and serves them by address (digest or tag). The authoritative source from which every environment fetches the artifact to deploy.

- **Build once, promote many**: The practice of building the deployable artifact exactly once (on the first CI stage) and advancing that identical, tested artifact through each environment rather than rebuilding for each environment.

- **Config injection**: Supplying environment-specific values (URLs, replica counts, feature flag states, secret references) to a workload at deploy time, keeping those values out of the artifact itself.

- **Declarative configuration**: A description of the desired end state of a system, as opposed to imperative instructions for how to reach that state. The runtime figures out the procedure; you specify the outcome.

- **Desired state**: The authoritative description of what a system should be running — which artifact version, with which configuration, at which scale — expressed as files in a repository and enforced by a reconciler.

- **Deploy as merge**: The GitOps practice where a deployment is executed by merging a change to the environment repository, not by running an imperative deploy command.

- **Drift**: The condition where the live state of an environment has diverged from the desired state declared in the repository — typically because a change was made directly to the environment, bypassing the GitOps flow.

- **Drift detection**: The reconciler's process of continuously comparing desired state to actual state and identifying gaps. When drift is found, the reconciler attempts to correct it and/or emit an alert.

- **Environment**: A named, isolated runtime context (dev, staging, production) in which a specific version of an artifact runs with environment-specific configuration.

- **Environment promotion**: The deliberate, recorded act of advancing a specific artifact version from one environment to the next, authorized by a defined gate and traceable in an audit log.

- **Environment-specific config**: Configuration values that differ between environments — URLs, scaling parameters, feature flags, secret references — injected at deploy time from a source that is external to the artifact.

- **GitOps**: A practice in which the desired state of each environment is declared in a Git repository, a reconciler continuously compares live state to that declaration, and every deploy/rollback is a commit operation in the repository.

- **Immutability**: The property of an artifact whose content cannot change after it is published. An immutable artifact at address X always contains exactly the same bytes, regardless of when it is fetched.

- **Pull-based reconciliation**: A deployment model in which a reconciler running inside or adjacent to the target environment pulls desired state from the repository and applies it, rather than having an external system push commands into the environment.

- **Push-based deploy**: A deployment model in which the CI pipeline or a deploy tool reaches outward into the target environment and directly commands a deployment, using credentials held by the pipeline.

- **Reconciler**: A continuously running process that reads desired state from a repository, reads actual state from the live environment, and applies changes to close the gap between them.

- **Reconciliation**: One cycle of the reconciler's loop: read desired state, read actual state, compute diff, apply corrections.

- **Rollback**: Returning an environment to a previously known-good state. In GitOps, a rollback is a revert commit to the environment repository; the reconciler applies the restored prior desired state.

- **Rollback as revert**: The GitOps consequence that a rollback is mechanically identical to any other change — a commit to the environment repo — not a special emergency procedure.

- **Source of truth**: The authoritative record of what the system should be or is. In GitOps, the environment repository is the source of truth for desired state; the live cluster's observed state is a derivative.

- **Version tag**: A human-readable label applied to an artifact (e.g., `2.7.14-a3f4b2c`) for navigability. Distinct from an immutable content digest; a tag can be reassigned, so the digest is the reliable reference for promotion.

- **Commit-derived version**: An artifact version tag that incorporates the commit SHA from which the artifact was built, making it trivial to trace a running artifact back to its source commit.

- **Approval gate**: A pause in the pipeline that requires a named human to explicitly authorize advancement before the pipeline continues.

- **Promotion**: See *environment promotion*.

---

## Going deeper

**Read:**
The foundational GitOps paper by Weaveworks (the team that coined the term) is worth reading in full — search for "GitOps operating model" — for the original articulation of the four principles: declarative desired state, versioned and immutable state, automated application of desired state, and continuous reconciliation. Keep the thermostat mental model in mind while reading; it maps precisely.

For the artifact promotion side, revisit Rung 4's material on content addressing and digests. The ability to reference an artifact by its cryptographic digest — rather than a mutable version tag — is what makes "promote without rebuild" reliable at scale.

**Practice:**
Take a simple containerized service and set up a two-environment promotion flow by hand. Create two directories in a repository (`environments/staging/` and `environments/prod/`), write a desired-state file in each pointing at different artifact versions, and write a script that simulates a reconciler: it reads the file, compares it to a "live state" text file, and prints the diff. Then practice a deploy (update the file, run the reconciler), a rollback (revert, run the reconciler), and a drift (modify the live state file externally, run the reconciler).

**Bridge to Rung 9 — Reproducible, Trustworthy Pipelines:**
Everything in Rung 8 assumes that the artifact you are promoting is genuinely trustworthy — that the green build that produced it is real evidence of correctness and integrity. Rung 9 challenges that assumption. It asks: what makes a build *reproducible*, meaning that building the same source twice yields the same artifact? And what makes a build *provenance-attested*, meaning that an artifact carries signed evidence of how it was built, from what source, on what platform, by what pipeline run? Without reproducibility and attestation, "build once, promote many" and "reconciler applies the declared digest" are only as trustworthy as the pipeline and registry that sit beneath them — and those have their own attack surfaces. Rung 9 is where you learn to make a green build mean something.
