# Promoting Code Across Environments

> Build once, combine with config at release time, promote the same immutable artifact up the ladder — never rebuild per environment.

---

**Tier:** Applied · **Lesson handle:** promotion

---

## Intuition

Every environment in your ladder exists to catch a different class of problem before production (see [why-environments](./L01-why-environments-exist.md)). Promotion is the discipline of moving one exact thing — a versioned, immutable artifact — through those checkpoints in a controlled way.

The failure mode it prevents: you build the code on your laptop, test it in staging, then build it *again* for prod. That second build is subtly different. A different dependency got pulled. An env variable was baked in at compile time. You just validated something you're not deploying.

The fix is the 12-Factor principle **build, release, run**:

| Phase | What happens | Who owns it |
|---|---|---|
| **Build** | Source + dependencies → versioned artifact (image, JAR, bundle) | CI, once per commit |
| **Release** | Artifact + environment config → deployable unit | CD pipeline, once per target env |
| **Run** | Execute the release in the target environment | Scheduler / orchestrator |

Config changes are new releases. Code changes are new builds. The two are versioned and audited independently.

---

## What's actually happening

### The single artifact rule

Your CI pipeline produces one artifact — a Docker image tag, a compiled binary, a versioned S3 bundle — and that tag is the thing that moves. It never gets rebuilt. Staging ran `api:sha-abc123`. Prod will run `api:sha-abc123`.

```
git push
    │
    ▼
┌─────────────────────────────────────────────────────────────┐
│  CI BUILD (runs once)                                       │
│  source code → docker build → image:sha-abc123 → registry  │
└─────────────────────────────────────────────────────────────┘
    │
    ▼  (same tag all the way down)
  dev ──► staging ──► prod
```

The per-environment config — DATABASE_URL, STRIPE_KEY, LOG_LEVEL — is injected at release time, not baked into the image. See the [config-and-secrets](./L04-config-and-secrets-per-env.md) lesson for how that injection works.

### The promotion pipeline with gates

Each boundary between environments is a **gate**: a set of conditions that must be satisfied before the artifact advances. Gates range from automated checks to human approval.

```
 LOCAL DEV
    │
    │  gate: compiles, unit tests pass
    ▼
 DEV / INTEGRATION
    │
    │  gate: integration tests pass, smoke test green, no open P0 alerts
    ▼
 STAGING
    │
    │  gate: full regression suite, performance baseline, manual QA sign-off
    │        (sometimes: product owner approval)
    ▼
 PRODUCTION
    │
    │  gate: deploy approval (manual or automated), canary health check
    ▼
 LIVE TRAFFIC
```

This maps directly to your CI/CD pipeline (see the **cicd-pipelines** guide for the pipeline mechanics). What this lesson owns is the *strategy* — what each gate checks and why.

### Gate anatomy

| Gate | Typical checks | Who approves |
|---|---|---|
| local → dev | unit tests, linter, type-check | automated |
| dev → staging | integration tests, contract tests, smoke test, no broken migrations | automated + on-call eng |
| staging → prod | regression suite, load test baseline, security scan, data migration dry-run | team lead / release manager |
| prod canary → full prod | error rate, latency p99, business metrics within bounds | automated (with kill switch) |

Resist the urge to make every gate a manual approval. Manual gates are blockers when your release manager is at lunch. Automate what you can measure; keep human gates for decisions that require judgment (business risk, customer-facing changes, regulatory sign-off).

### Artifact versioning and traceability

You need to answer, at any moment: *which commit is running in staging right now?*

Two common patterns:

**Git SHA as the tag** — `api:sha-abc1234`. Unambiguous, traces directly to source. Works well for services deployed frequently.

**Semantic version + build metadata** — `api:1.4.2+build.447`. Human-readable, maps to a changelog entry. Works well for libraries or less-frequent releases.

Whatever you choose, maintain a **deployment manifest** — a record that maps environment → artifact version → deploy timestamp → deployer. A simple table in your CD tool's audit log, or a row in a `deployments` table:

```
env       artifact_tag       commit_sha   deployed_at          deployed_by
-------   -----------------  -----------  -------------------  -----------
dev       api:sha-abc1234    abc1234      2026-06-14 09:12 UTC  ci-bot
staging   api:sha-abc1234    abc1234      2026-06-14 11:30 UTC  alice
prod      api:sha-def5678    def5678      2026-06-13 16:00 UTC  bob
```

Your on-call engineer should be able to pull this table in under 30 seconds during an incident.

### Manual approval gates vs automated promotion

| Scenario | Recommendation |
|---|---|
| High-velocity team, mature test suite, good observability | Automate dev→staging; keep manual gate only at staging→prod |
| Regulated industry (HIPAA, PCI, SOC 2) | Manual approval + change record required at staging→prod |
| Monorepo, many small services | Automated all the way to prod with canary + automated rollback |
| Early-stage startup, thin test coverage | Manual gates everywhere until test coverage earns automation |

The goal is to make the path to prod fast *and* safe. Friction at gates is a signal your test suite or observability isn't trusted yet.

---

## The workflow (copy this)

### Standard promotion checklist

```
1. BUILD
   [ ] CI produces a single versioned artifact on merge to main
   [ ] Artifact is pushed to a shared registry (ECR, GCR, Artifactory, GHCR)
   [ ] Artifact tag includes commit SHA

2. DEPLOY TO DEV
   [ ] CD pipeline auto-deploys on new artifact
   [ ] Integration tests run against the deployed service
   [ ] Smoke test confirms the app is up and key paths work

3. PROMOTE TO STAGING
   [ ] All dev gates green
   [ ] Deploy the *same* artifact tag to staging with staging config
   [ ] Full regression suite runs
   [ ] Performance baseline compared to last release
   [ ] Manual QA sign-off (if required)

4. PROMOTE TO PROD
   [ ] All staging gates green
   [ ] Change record created / approval obtained (if required)
   [ ] Deploy using a safe strategy: canary or blue/green (see release-management guide)
   [ ] Monitor error rate + latency for bake window (15-60 min)
   [ ] Full cutover or rollback decision

5. POST-DEPLOY
   [ ] Deployment manifest updated
   [ ] Feature flags cleaned up (see release-management guide)
   [ ] Staging pinned to prod-equivalent artifact for next cycle
```

### How to record "what's where"

Tag your deployments at the infrastructure level too. In Kubernetes, annotate the deployment:

```yaml
metadata:
  annotations:
    deploy.example.com/git-sha: "abc1234"
    deploy.example.com/deployed-at: "2026-06-14T11:30:00Z"
    deploy.example.com/deployed-by: "alice"
```

In AWS ECS or Lambda, use resource tags. In any CD tool (ArgoCD, Spinnaker, GitHub Actions), the pipeline run log *is* your audit trail — link it to the artifact.

---

## Produce the artifact

Draw (or generate) the following promotion-flow diagram for your own system and keep it in your runbook. Here is a reference version:

```
                          ARTIFACT REGISTRY
                         (immutable storage)
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
              ▼                  ▼                  ▼
         api:sha-abc         api:sha-abc         api:sha-abc
              │                  │                  │
     ┌────────┴─────┐   ┌────────┴──────┐  ┌───────┴────────┐
     │   DEV ENV    │   │  STAGING ENV  │  │   PROD ENV     │
     │              │   │               │  │                │
     │ config: dev  │   │ config: stg   │  │ config: prod   │
     └──────┬───────┘   └──────┬────────┘  └───────┬────────┘
            │                  │                    │
            │  GATE A          │  GATE B            │  GATE C
            │  ─────────       │  ─────────         │  ─────────
            │  · int tests     │  · regression      │  · canary
            │  · smoke         │  · perf baseline   │    health
            │  · no P0s        │  · QA sign-off     │  · biz metrics
            │                  │                    │
            └──────────────────┘────────────────────┘
                      all gates: SAME ARTIFACT TAG
```

The key insight the diagram makes visual: the artifact tag is identical in every box. Only the config wrapper changes per environment.

**Your action:** Fill this template in for your system — replace DEV/STAGING/PROD with your actual env names, list the real checks at each gate, and publish it in your team wiki or runbook. If you can't fill in Gate B, that staging environment isn't doing its job (see [staging](./L06-staging-that-catches-bugs.md)).

---

## Pitfalls

**Rebuilding per environment.** "We just set `NODE_ENV=production` and run `npm run build` again." This violates the single artifact rule. Even if the output is usually identical, "usually" is the problem. Build once.

**Config baked into the image.** `ENV DATABASE_URL=postgres://prod-db` in a Dockerfile. Now your image is environment-specific and you can't promote it. All config must come from outside the artifact at release time.

**No artifact version recorded in the environment.** During an incident, no one knows what's deployed. Make artifact tracking a first-class concern, not an afterthought.

**Bypassing gates under pressure.** "Just push it straight to prod, it's a one-line fix." One-line fixes have taken down production services. The gate exists for these moments. If your gates are too slow for emergencies, fix the gates — don't bypass them.

**Staging gates that don't match prod shape.** You added a gate that checks against a Postgres 13 schema, but prod runs Postgres 15. Staging caught nothing about the behavior difference. Parity (see [parity](./L03-environment-parity.md)) is a prerequisite for meaningful gates.

**Treating rollback as a special case.** Rollback is just promotion in reverse — deploy a known-good previous artifact tag with its config snapshot. If you can't roll back in under 10 minutes, your promotion process is too fragile.

**Long-lived artifact tags.** Using `latest` as your artifact tag means you can never reliably say "what's in prod." Immutable tags (SHA, semver) only.

---

## Terms used

| Term | Meaning |
|---|---|
| **Artifact** | The immutable output of a build: a container image, binary, archive, or bundle with a fixed content hash |
| **Promotion** | Deploying the same artifact to the next environment up the ladder |
| **Gate** | A set of automated checks or human approvals that must pass before promotion proceeds |
| **Release** | 12-Factor: the pairing of a specific artifact + a specific environment's config |
| **Build** | 12-Factor: the transformation of source code into an artifact (happens once) |
| **Run** | 12-Factor: executing a release in an environment |
| **Canary** | A partial rollout to a small slice of production traffic, used as a final gate before full cutover |
| **Blue/green** | Two identical production environments; traffic flips atomically from old to new |
| **Deployment manifest** | A record of which artifact version is deployed in each environment and when |
| **Bake window** | A monitoring period after deploy before declaring the release healthy |

---

## Going deeper

- **[The Twelve-Factor App](https://12factor.net/)** — Factors V (Build, release, run) and III (Config in the environment) are the direct theoretical foundation for this lesson. Read them back-to-back.
- **Sibling guide: cicd-pipelines** — The pipeline mechanics that execute promotion (pipeline triggers, job dependencies, artifact publishing). This lesson sets the *strategy*; that guide covers the tooling.
- **Sibling guide: release-management** — Deploy strategies (blue/green, canary, feature flags) that make the final prod gate safer. Promotion gets you to the prod boundary; release management handles what happens inside it.
- **Sibling guide: secrets-management** — How per-environment config (especially secrets) is injected at release time without leaking into artifacts or logs. Directly relevant to the Build/Release separation described here.
