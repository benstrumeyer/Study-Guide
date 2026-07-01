# Designing the Whole Environment Strategy

> Stop inheriting an environment topology by accident — design it as a deliberate system with clear cost, coverage, and risk tradeoffs.

**Tier:** Architect · **Lesson handle:** environment-strategy

---

## Intuition

Every team has an environment topology. Most of them were never designed — they grew. Someone added a staging server when a bug escaped to prod. An intern spun up a "dev2" that nobody decommissioned. Prod is in AWS; local dev runs SQLite.

The architect's job is to make this a conscious decision: how many environments, what each one is for, how they're provisioned, who can touch them, and what it costs. The answer is different for a solo developer and a 200-person org, but the *questions* are the same.

This lesson gives you a framework to answer those questions, then walks you through producing the artifact: a one-page environment strategy doc your team can actually use.

---

## What's actually happening

### The core tension: coverage vs. cost

Every environment you add gives you another gate to catch bugs before prod. Every environment you add also costs money, maintenance time, and cognitive overhead. The strategy is the tradeoff curve you draw deliberately.

```
Coverage
  ^
  |       Enterprise
  |          *
  |     Scale-up
  |        *
  |   Startup
  |      *
  |  Solo
  |   *
  +-------------------------> Cost + Complexity
```

There is no universally correct number of environments. There is only the right number *for your risk profile*.

### The canonical ladder (and when to skip rungs)

| Env | Primary purpose | Long-lived? | Who provisions? |
|---|---|---|---|
| Local | Fast inner loop; unit/integration tests | Yes (per dev) | Developer (docker-compose, devcontainer) |
| Ephemeral / Preview | Per-PR isolation; stakeholder review | No — dies with PR | CI/CD (IaC module) |
| Dev / Integration | Cross-service integration; shared QA | Yes | IaC + CI |
| Staging / Pre-prod | Production-parity smoke; load test | Yes | IaC + CI |
| Production | Real users, real data | Yes | IaC + CI + human gate |

**When to skip rungs:**

- Solo dev shipping a personal project → local + prod. Maybe a preview env via Vercel/Render PR deploys. That's it.
- 5-person startup → local + staging + prod. Add ephemeral envs when staging becomes a merge conflict bottleneck.
- 20+ engineers → full ladder. Ephemeral envs become load-bearing; shared dev becomes unstable without them.
- Enterprise / regulated → may add a UAT env between staging and prod for business sign-off, and a DR env that mirrors prod.

### Pets vs. cattle — the provisioning shift

Long-lived environments that were configured by hand are *pets*: named, cared for, unreproducible. When the staging server drifts from prod (see lesson `parity`), it's usually because someone SSHed in and made a one-off change.

The modern answer is *cattle*: every environment is defined in code (Terraform modules, Helm charts, Pulumi stacks — see the **terraform** sibling guide) and can be torn down and recreated from scratch in minutes. This makes ephemeral environments cheap and makes parity automatic.

```
OLD MODEL (pets)
  staging-server-1  <-- hand-configured, drifts from prod
  staging-server-2  <-- "we needed it for that demo"

NEW MODEL (cattle)
  terraform module: env/
    ├── main.tf         # VPC, compute, DB, cache — parameterized
    ├── variables.tf    # env_name, instance_size, replica_count
    └── outputs.tf      # URLs, secrets ARNs

  invoke once per environment:
    terraform workspace new pr-1234
    terraform apply -var="env_name=pr-1234" -var="instance_size=small"
    # → ephemeral env, identical topology to prod, tears down on PR merge
```

Cross-reference: the **cicd-pipelines** sibling guide covers the CI/CD mechanics that automate this provisioning on PR open/close events.

### Ephemeral / preview environments in depth

Ephemeral environments are the highest-leverage addition a growing team can make. They unlock:

- **Parallel QA** — reviewers test the actual PR build, not a shared staging branch.
- **No staging queue** — teams stop stepping on each other waiting for staging slots.
- **Safe integration testing** — each PR runs against its own isolated DB/queue/cache.
- **Stakeholder demos** — product and design can click a link, not wait for a deployment.

The lifecycle looks like this:

```
PR opened
    │
    ▼
CI triggers IaC apply ──► ephemeral env spun up (2-5 min)
    │                           │
    │                     URL posted to PR
    │                     smoke tests run
    │
PR merged / closed
    │
    ▼
CI triggers IaC destroy ──► env deleted, costs stop
```

Cost containment is critical. Ephemeral envs should:
- Use smaller instance sizes than prod (fine for correctness testing, not perf).
- Use in-memory or ephemeral databases (no persistent volumes unless you need migration testing).
- Have a hard TTL — auto-destroy after N hours even if the PR is still open.
- Be excluded from backups, monitoring alerts, and SLO tracking.

### Multi-region and multi-tenant wrinkles

If your production runs in multiple regions (us-east-1, eu-west-1) or serves multiple tenants with data isolation requirements, the environment strategy gets more complex:

**Multi-region prod, single-region staging** is the common middle ground. Staging lives in one region; the IaC modules are parameterized enough that promoting to multi-region prod is a variable change, not a structural one. The risk: you don't catch region-specific networking or latency issues in staging.

**Tenant isolation** (e.g., each customer gets a namespace or separate DB schema) should be modeled in your IaC module from day one. An ephemeral env for a PR should mirror the tenant model, even if it only seeds one test tenant. Retrofitting this is painful.

### Configuration and secrets per environment

Each environment needs its own config surface: different database URLs, feature flags, log levels, external API keys. The build artifact is identical across environments; only the runtime config changes. This is 12-Factor Factor III ("config in the environment") — see lesson `config-and-secrets` for the full mechanics.

The strategy decision here is which config store you use:

| Approach | Good for | Watch out for |
|---|---|---|
| Environment variables injected at deploy | Simple services, 12-factor apps | Sprawl with many vars |
| AWS SSM Parameter Store / Secrets Manager | AWS shops; per-env paths | IAM complexity |
| HashiCorp Vault | Multi-cloud, dynamic secrets | Operational overhead |
| Doppler / Infisical | Teams wanting a UI | Vendor dependency |

Whatever you choose, the rule is: no secrets in code, no secrets in IaC state files. See the **secrets-management** sibling guide.

### Data strategy per environment

Data is where environment strategies most often break down. See lesson `data` for full coverage; the strategy-level decisions are:

- **Prod data never flows down** to developer laptops or ephemeral envs without scrubbing (PII, PCI, HIPAA — all of it).
- **Staging should have a realistic data shape** — row counts and distribution matter for query plans.
- **Ephemeral envs use seed scripts**, not copies. Seed scripts live in the repo; they're versioned, fast, and safe.
- **Migrations run forward-only** in the promotion pipeline. No env should be on a schema version newer than the one above it in the ladder.

### Access control per environment

The access control model should be explicit in the strategy doc. A simple starting point:

| Environment | Developers | QA / PM | On-call SRE | Automated CI |
|---|---|---|---|---|
| Local | Full | N/A | N/A | N/A |
| Ephemeral | Read + deploy | Read | N/A | Full |
| Staging | Read + deploy | Read + write test data | Read | Full |
| Production | Read logs only | None | Break-glass write | Deploy only |

"Break-glass" access to prod should require approval, be time-limited, and be fully audited. See lesson `isolation-and-access`.

---

## The workflow (copy this)

When you're designing or redesigning an environment strategy from scratch:

```
1. Map your risk profile
   - Team size?
   - Deploy frequency? (once/quarter vs. many/day)
   - Regulatory requirements? (HIPAA, SOC2, PCI)
   - Consequence of prod incident? (annoyance vs. revenue loss vs. safety)

2. Choose the ladder rungs
   - Start minimal: local + staging + prod
   - Add ephemeral envs when staging becomes a bottleneck
   - Add UAT/pre-prod when business sign-off is required

3. Define each env's contract
   - What does it prove? (correctness / integration / parity / perf)
   - Who provisions it and how? (IaC module + CI pipeline)
   - What data does it carry? (seed / scrubbed / synthetic)
   - Who can access it and how?
   - What does it cost, and how is that controlled?

4. Write the strategy doc (see artifact below)

5. Build the IaC modules
   - One parameterized module per service tier
   - Env name / size / replica count as input variables
   - CI/CD pipeline triggers provisioning (see cicd-pipelines guide)

6. Enforce parity by construction
   - Same Docker images, same OS, same runtime version (see lesson parity)
   - Different only in: instance size, replica count, config values

7. Review quarterly
   - Is staging still a shared bottleneck? → add ephemeral envs
   - Is the ephemeral env cost surprising? → add TTLs or size limits
   - Has prod drifted from staging topology? → update IaC
```

---

## Produce the artifact

A one-page environment strategy doc. Below is a template — fill in the bracketed fields.

```markdown
# Environment Strategy — [Product Name]
_Last updated: [date] · Owner: [team/person]_

## Topology

local → ephemeral (per PR) → staging → production

[ASCII diagram or table showing regions, services, data stores per env]

## Environment Contracts

| Env        | Proves            | Provisioned by          | Data          | Cost posture      |
|------------|-------------------|-------------------------|---------------|-------------------|
| Local      | Unit + integration| docker-compose / devcontainer | Seed script | Dev machine only |
| Ephemeral  | PR correctness    | CI → Terraform module   | Seed script   | Auto-destroy 4h TTL |
| Staging    | Pre-prod parity   | CI on merge to main     | Scrubbed dump (weekly refresh) | Always-on, t3.medium |
| Production | Real users        | CI + manual approval    | Live          | Right-sized, autoscaling |

## Parity Rules
- Same container image promoted unchanged through all envs (see lesson: promotion)
- Staging instance type: [X]. Prod: [Y]. Only size differs, not topology.
- Config injected via [SSM / Vault / Doppler] — no env-specific code paths.

## Data Rules
- No prod PII in any non-prod env.
- Staging refreshed from scrubbed prod snapshot [weekly / on-demand].
- Ephemeral envs use seed script at [repo path].
- Migrations run in CI before deploy, forward-only.

## Access Control
| Env        | Developers     | QA/PM           | SRE (on-call)      | CI/CD    |
|------------|----------------|-----------------|--------------------|----------|
| Local      | Full           | —               | —                  | —        |
| Ephemeral  | Deploy + read  | Read            | —                  | Full     |
| Staging    | Deploy + read  | Read + test data| Read               | Full     |
| Production | Read logs only | None            | Break-glass (audited) | Deploy |

## Cost Posture
- Ephemeral envs: capped at [N] concurrent; TTL [4h]; size [small].
- Staging: always-on; estimated [$X/mo].
- Total non-prod infrastructure budget: [$Y/mo].
- Review trigger: if non-prod > 30% of total infra spend.

## Provisioning
- IaC: Terraform, module at [repo path]/infra/modules/env/
- CI pipeline: [link to cicd-pipelines config]
- Env creation: `terraform workspace new <name> && terraform apply -var-file=envs/<name>.tfvars`
- Env teardown: automated on PR close; manual via `terraform destroy`
```

---

## Pitfalls

**The "we'll add staging later" trap.** Teams skip staging to ship fast, then discover prod is the only real test environment. Add staging before your first paying customer, not after your first prod incident.

**Snowflake staging.** Staging gets one-off changes ("just this once") that are never reflected in IaC. Six months later it catches nothing because it no longer resembles prod. Fix: treat staging drift as a P2 incident; every change goes through the module.

**Ephemeral env sprawl.** PRs get merged but the CI destroy hook was misconfigured. You accumulate 40 orphaned environments. Fix: tag every ephemeral env with `pr_number` and `created_at`; run a nightly reaper that destroys anything older than 12 hours.

**Environment count as a proxy for maturity.** "We have six environments" is not the point. Each env should have a clear job. If you can't name what class of bug an environment catches that the one below it misses, delete it.

**Config that changes the build.** A common anti-pattern: `if (process.env.NODE_ENV === 'staging')` in application code. Config should change *values*, not code paths. A different feature-flag value per env is fine; a different code branch per env is a smell (see the **release-management** sibling guide on feature flags).

**Forgetting the solo-dev case.** An elaborate six-environment strategy for a side project is waste. Local + a preview env (Vercel/Render/Railway handle this for free) + prod is often the right answer. Scale the strategy to the risk and team, not to what you read in a blog post about Google.

---

## Terms used

| Term | Meaning |
|---|---|
| Ephemeral environment | An environment that exists only for the lifetime of a PR or task; created and destroyed automatically |
| Preview environment | Common name for ephemeral envs created per PR, often with a shareable URL |
| Pets vs. cattle | Pets are hand-configured servers; cattle are identically provisioned from code and replaceable |
| Parity | The degree to which a non-prod environment resembles production in topology, config, and data shape |
| Promotion | Moving the same immutable artifact (container image, binary) up the environment ladder without rebuilding |
| IaC (Infrastructure as Code) | Defining infrastructure in version-controlled code (Terraform, Pulumi, CDK) so envs are reproducible |
| Break-glass access | Emergency elevated access to production, requiring approval, time-limited, and fully audited |
| TTL (time-to-live) | A hard expiry on ephemeral environments to prevent cost accumulation from orphaned envs |

---

## Going deeper

- **[The Twelve-Factor App](https://12factor.net/)** — Factors III (config), V (build/release/run), and X (dev/prod parity) are the direct foundations for everything in this guide. Short, free, canonical.
- **Sibling guide: terraform** — covers the IaC mechanics for writing the parameterized env modules this lesson describes. Start here once you have your topology drawn.
- **Sibling guide: cicd-pipelines** — covers the pipeline triggers that automate env provisioning on PR open/close and promotion gates between rungs.
- **Sibling lesson: `isolation-and-access` (L09)** — the access control model referenced in the strategy template; covers IAM, network isolation, and audit logging in depth.
