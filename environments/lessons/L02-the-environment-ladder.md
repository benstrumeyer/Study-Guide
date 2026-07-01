# The Environment Ladder — Local → Dev → Staging → Prod

> Every environment rung exists to catch a specific class of problem before the one above it — understand the ladder and you understand why shipping safely is mostly about moving *up* it correctly.

**Tier:** Foundational · **Lesson handle:** the-ladder

---

## Intuition

Think of the environment ladder as a series of filters. Each rung is coarser than the last.

```
  ┌─────────────────────────────────────────────────────────┐
  │                     PRODUCTION                          │
  │          Real users · Real data · Real money            │
  │                   ▲   artifact only                     │
  ├─────────────────────────────────────────────────────────┤
  │                  STAGING / PRE-PROD                     │
  │     Prod-shaped infra · Anonymized data · Last gate     │
  │                   ▲   artifact only                     │
  ├─────────────────────────────────────────────────────────┤
  │              DEV / INTEGRATION (shared)                 │
  │     Branches meet · Integration smoke · QA begins       │
  │                   ▲   artifact only                     │
  ├─────────────────────────────────────────────────────────┤
  │               LOCAL (per-engineer)                      │
  │     Fast feedback · Unit tests · Exploratory work       │
  └─────────────────────────────────────────────────────────┘

  Code/artifacts flow UP.   Prod data must NOT flow DOWN raw.
```

Each transition is a *promotion* — the same immutable build artifact moves up; what changes is the configuration envelope that wraps it. This is the core discipline covered in `config-and-secrets` (L04) and the promotion mechanics in `promotion` (L07).

---

## What's actually happening

### The four canonical rungs

| Rung | Who uses it | Clock speed | Primary failure class caught |
|------|-------------|-------------|------------------------------|
| **Local** | Individual engineer | Seconds–minutes | Syntax errors, unit logic, dev-time wiring |
| **Dev / Integration** | The whole team | Minutes–hours | Branch merge conflicts, service integration, basic e2e smoke |
| **Staging / Pre-prod** | QA, product, stakeholders | Hours–days | Prod-config bugs, migration correctness, load/performance, UX sign-off |
| **Production** | Real users | Continuous | Everything that escaped all gates |

### What each rung actually is

**Local**
Your laptop or a dev container on it. The inner loop — edit, run, test — must be *fast*. Sacrifices are acceptable here: Docker Compose instead of Kubernetes, SQLite instead of Postgres, mocked third-party APIs. The risk is that these substitutions hide drift bugs. The `parity` lesson (L03) is entirely about managing this tension.

**Dev / Integration (shared)**
A persistent environment all engineers push to — usually auto-deployed from `main` or `develop` after a PR merges. It is the first place where *your* code meets *everyone else's* code running simultaneously. Expect instability. This is not a demo environment. Common failures here: a migration that works in isolation but conflicts with another branch, a config key you forgot to set, a service dependency nobody updated.

**Staging / Pre-prod**
The highest-fidelity copy of production you can afford. Same infra sizing class (or close), same secrets strategy, same CDN, same database engine and version, real (anonymized) data if feasible. The audience broadens: QA runs regression suites, product signs off on UX, sometimes select customers participate in UAT. This is the last gate before real users see the change. A staging environment that doesn't resemble prod is worse than none — it gives false confidence. See `staging` (L06) for what "prod-like" concretely means and how to actually catch bugs here.

**Production**
Real traffic, real data, real consequences. After promotion here you rely on observability, feature flags for gradual rollout, and runbooks for rollback — not "it worked in staging." The `release-management` guide (feature flags / safe deploys) owns this layer.

### What flows which direction

```
  UPWARD (allowed, encouraged)
  ────────────────────────────
  Immutable build artifacts (Docker image SHA, compiled binary)
  Configuration values scoped to the target environment
  Database migrations (applied during promotion, not pre-baked)

  DOWNWARD (dangerous, controlled)
  ─────────────────────────────────
  Anonymized/scrubbed prod data snapshots → staging (safe with process)
  Schema definitions / migration files → all envs (these are code)

  NEVER DOWNWARD RAW
  ──────────────────
  Production PII or financial records → lower envs
  Production secrets / credentials → lower envs
  Live prod database connection strings → lower envs
```

The "one immutable artifact promoted upward" principle is from 12-Factor's **build/release/run** separation: you build once, then release = artifact + config, then run. Rebuilding per environment is a mistake — you can no longer guarantee what you tested is what you shipped.

---

## The workflow (copy this)

```
1. Engineer works locally
   └─ fast inner loop: run tests, iterate

2. Open PR → CI runs
   └─ lint, unit tests, build artifact (tagged with git SHA)

3. PR merges → auto-deploy to DEV
   └─ integration smoke tests run
   └─ team verifies nothing broke together

4. Release candidate cut → deploy artifact to STAGING
   └─ QA regression suite
   └─ product / stakeholder sign-off
   └─ migration dry-run / verify
   └─ performance baseline check

5. Gate passes → promote SAME artifact to PROD
   └─ staged rollout (canary or feature flag)
   └─ observe error rates / latency for N minutes
   └─ full rollout or rollback

Artifact SHA is constant from step 2 through step 5.
Config envelope changes at each step — artifact does not.
```

---

## Produce the artifact

Draw your project's actual environment ladder. Use the template below and fill every cell honestly — blank cells are gaps to fix.

```
Environment : LOCAL
Purpose     : Fast inner loop, unit-level confidence
Audience    : Individual engineer
Deploy trigger: Manual (docker compose up / npm run dev)
Config source : .env.local / docker-compose.override.yml
Data         : Seeded fixtures or dev DB (never prod)
Infra        : Laptop / devcontainer
Parity gaps  : [list where this differs from prod]
Gate to next : PR opened + CI green

Environment : DEV / INTEGRATION
Purpose     : Integration smoke, branch convergence
Audience    : Engineering team
Deploy trigger: Merge to main/develop
Config source : [your secret manager] dev namespace
Data         : Shared dev DB, reset weekly
Infra        : [your cloud], smaller sizing
Parity gaps  : [e.g., no CDN, smaller DB instance]
Gate to next : Smoke tests pass, no broken migrations

Environment : STAGING
Purpose     : Last gate before prod, stakeholder sign-off
Audience    : QA, product, select beta users
Deploy trigger: Release candidate tag / manual promotion
Config source : [your secret manager] staging namespace
Data         : Anonymized prod snapshot (refreshed N-weekly)
Infra        : Prod-equivalent sizing
Parity gaps  : [ideally: none]
Gate to next : Regression suite pass, PM sign-off

Environment : PRODUCTION
Purpose     : Real users, real data
Audience    : Customers
Deploy trigger: Manual promotion after staging gate
Config source : [your secret manager] prod namespace
Data         : Live
Infra        : Full prod sizing, HA, autoscaling
Parity gaps  : n/a — this IS the reference
Gate to next : n/a
```

Pin this doc in your team wiki. Review it every quarter — gaps creep back in.

---

## Variations: how many rungs does your team actually need?

| Team size / context | Common ladder | What to skip / add |
|---------------------|---------------|--------------------|
| **Solo / 2-person startup** | Local → Prod | Skip shared dev; staging is a stretch goal but worth having before you have real users |
| **Small team (3–10 eng)** | Local → Staging → Prod | Skip a persistent shared dev env; use ephemeral preview envs per PR instead |
| **Mid-size (10–50 eng)** | Local → Dev → Staging → Prod | Standard four-rung ladder; add ephemeral envs for large features |
| **Enterprise / regulated** | Local → Dev → QA → UAT → Staging → Prod | QA = automated regression owned by QA team; UAT = business stakeholders; sometimes a separate "performance" env |
| **Multi-tenant SaaS** | Add a **demo / sandbox** env | Shared by sales; seeded with realistic-looking but obviously fake data; never promoted to |

**Ephemeral / preview environments** are the modern addition: short-lived envs spun up per PR (Vercel preview URLs, Render preview deploys, ArgoCD app-of-apps per branch). They give integration-level confidence without a long-lived shared dev env that accumulates state. They are the top rung of a modern small-team ladder. The `promotion` lesson (L07) covers the mechanics of spinning these up and tearing them down cleanly.

**QA vs. UAT** are often conflated. QA = automated or manual *technical* verification (does the software behave correctly?). UAT (User Acceptance Testing) = business stakeholder verification (does the software do what we agreed?). Both can run against staging or a dedicated rung; the distinction matters when they have different audiences and different go/no-go authority.

---

## Pitfalls

**Treating dev as staging.** Dev is unstable by design — branches collide, engineers break things. Demoing to stakeholders or running serious regression suites against dev gives false signal. Staging needs to be a separate, stable, prod-shaped environment.

**Promoting code, not artifacts.** If your pipeline checks out source code and builds fresh on each environment, you cannot guarantee staging tested the same bits that reach prod. Build once, tag with git SHA, promote that image. This is a prerequisite for everything else to work.

**Letting staging drift from prod.** Old database version in staging, different secrets manager, different CDN config — staging stops catching the class of bugs it exists to catch. Schedule parity audits. The `parity` lesson (L03) is a full treatment of this.

**Raw prod data in lower environments.** A developer dumps the prod database to debug a staging issue — now PII lives on a laptop. This violates regulations (GDPR, HIPAA) and is often irreversible once data has been copied. The `data` lesson (L08) covers safe data strategies per environment.

**Skipping the ladder under pressure.** "It's a one-line fix, I'll push straight to prod." This is where most outages originate. A one-rung skip on Friday afternoon is how you spend Saturday on a rollback. Automation (CI gates, branch protection) enforces the ladder when human judgment weakens.

**Shared dev becoming a bottleneck.** A single shared dev environment means one engineer's bad deploy blocks everyone. Ephemeral envs per PR are the modern fix for teams that have felt this pain.

---

## Terms used

| Term | Meaning in this guide |
|------|-----------------------|
| **Environment** | A named, configured runtime context for the application (local, dev, staging, prod) |
| **Rung** | One step on the environment ladder |
| **Artifact** | The immutable build output (Docker image, compiled binary, ZIP) identified by a content hash or git SHA |
| **Promotion** | Moving an artifact from one environment to the next, with a gate check in between |
| **Parity** | The degree to which a lower environment resembles production |
| **Ephemeral environment** | A short-lived environment spun up per PR or feature branch and torn down after merge |
| **UAT** | User Acceptance Testing — business stakeholder sign-off, typically against staging |
| **Inner loop** | The edit → run → test cycle on a developer's local machine |
| **Config envelope** | The environment-specific configuration that wraps an immutable artifact at deploy time |

---

## Going deeper

- **The Twelve-Factor App — Factor III (Config) and Factor X (Dev/Prod Parity)**: https://12factor.net/config and https://12factor.net/dev-prod-parity — the canonical argument for why config belongs in the environment and why prod-like lower envs matter.
- **L03 — `parity`**: the full treatment of how environments drift from prod and how to measure and close the gap.
- **L07 — `promotion`**: the mechanics of moving an artifact up the ladder — gates, CI/CD wiring, ephemeral env lifecycle.
- **L08 — `data`**: strategies for handling data safely at each rung — seed fixtures, anonymization pipelines, migration sequencing.
- **The `cicd-pipelines` sibling guide**: where the artifact gets built and the trigger logic that fires promotions lives.
