# Build Once, Promote Many — the immutable artifact

> Build the deployable artifact exactly once, then promote those identical bytes up the ladder — the thing tested in staging is the thing that ships.

**Tier:** Intermediate · **Lesson handle:** Write a one-page "artifact provenance card" for a real or hypothetical deploy — listing the commit SHA, build ID, artifact hash, and the config keys (not values) injected at each environment promotion.

---

## Intuition

Imagine a pharmaceutical company that manufactures a batch of tablets, stamps each bottle with a lot number, ships those exact bottles through QA, then to regional distribution, then to pharmacy shelves. At no point does the pharmacist dissolve the tablets and re-press them locally. The tablet you test in QA is the tablet the patient receives. That lot number is traceable all the way back to the raw ingredients and the machine that pressed them.

Software deployments that "rebuild for production" are doing the pharmaceutical equivalent of re-pressing the tablets in the back of the pharmacy. The formula is nominally the same, but the machinery is different, the environment variables that sneak into the build are different, a transitive dependency might have silently bumped a patch version overnight, and the person doing the pressing is under more pressure than the QA team was. The resulting tablet might be fine. It might not. And when it isn't, you cannot prove what changed, because you made a new thing.

"Build once, promote many" is the discipline of pressing the tablets exactly once — in a clean, reproducible CI environment — sealing them, giving them a serial number, and then moving that sealed container up through each environment. Staging tests the container. Production receives the same container. The only thing that changes between environments is the configuration injected at runtime: which database to point at, which API keys to use, which feature flags to enable. The artifact itself is inert and identical.

This rung is load-bearing for everything that comes later in this guide. Rollback (Rung 9) is only fast and safe because you are rolling back to a previously-sealed artifact that already ran in production — you are not trying to recreate a historical build from source. Legibility for the operations owner (Rung 10) is only possible because every artifact carries a provenance trail: commit SHA, build timestamp, version tag, dependency manifest. Without immutable artifacts, "what's running in prod right now?" has no reliable answer.

---

## What's actually happening

When a developer pushes a commit, a CI system (GitHub Actions, CircleCI, Jenkins, whatever runs in your stack) picks it up and executes a build step. That step compiles, bundles, transpiles, or packages the source code into a deployable unit. In a Node/React app this might be a `dist/` folder of static assets plus a compiled server bundle. In a Python service it might be a Docker image. In a serverless glue script it might be a zip archive uploaded to a cloud function runtime.

The key discipline: that build step runs exactly once per commit, and its output is stored in an artifact registry or object store — a Docker registry, an S3 bucket, a GitHub release asset, Vercel's internal CDN. The artifact is content-addressed or version-tagged: `my-app:commit-abc123` or `my-app-v2.1.4-build-9847.zip`. That identifier is the serial number on the crate.

Promotion then means: take the artifact from the registry, inject the environment-specific configuration (environment variables, secrets from the secrets manager, feature flag overrides), and deploy it to the next environment. The artifact bytes never change. Only the runtime context around them changes.

```mermaid
flowchart TD
    SRC["Source: commit abc123"] --> BUILD["Build step — runs ONCE\ncrate #4127 / commit abc123"]
    BUILD --> REG["Artifact registry\ncrate #4127 sealed here"]

    REG --> DEV_DEPLOY["Promote to DEV\ninject: DEV_DB_URL, DEV_API_KEY"]
    DEV_DEPLOY --> DEV["DEV environment\ncrate #4127 running"]

    DEV --> STG_DEPLOY["Promote to STAGING\ninject: STG_DB_URL, STG_API_KEY"]
    STG_DEPLOY --> STG["STAGING environment\ncrate #4127 running"]

    STG --> PRD_DEPLOY["Promote to PROD\ninject: PROD_DB_URL, PROD_API_KEY"]
    PRD_DEPLOY --> PRD["PROD environment\ncrate #4127 running"]

    NOTE["Config/secrets injected at each promotion\nArtifact bytes never change"] -.-> DEV_DEPLOY
    NOTE -.-> STG_DEPLOY
    NOTE -.-> PRD_DEPLOY
```

*The same sealed artifact (crate #4127 / commit abc123) is promoted up each rung; only the injected config differs at each environment boundary.*

Provenance is what you get for free once you do this correctly. At any moment you can answer: "What commit is running in prod?" Answer: `abc123`. "What were the dependencies at build time?" Answer: the lockfile at that commit. "When was it built?" Answer: the build timestamp in the artifact metadata. "Has it been tampered with since it was built?" Answer: compare the artifact hash against the registry. That chain of custody is what "immutability" means in practice — not that the artifact is physically impossible to change, but that you built a system where changing it would break the audit trail.

### The config injection model

The artifact is a sealed crate. It contains your application code but no environment-specific secrets. At deploy time, the orchestrator (the platform, the CI job, the deploy script) reaches into a secrets manager — AWS Secrets Manager, HashiCorp Vault, GitHub Actions secrets, Vercel environment variables, Doppler — pulls the values appropriate for that environment, and exposes them to the running process as environment variables or mounted secret files. The application reads `process.env.DATABASE_URL` and gets the staging URL in staging, the production URL in production. It never knew the difference.

This is why hardcoding secrets into a build is a category error. A secret baked into a Docker image is now permanently in the image history, retrievable by anyone with registry access, and identical across all environments — making the whole model collapse. Config must always be external.

### Glue-stack reality: when full immutability isn't available

Here is where honesty about tradeoffs matters. Many platforms that teams like Interpret's use — Vercel, Netlify, Railway, Render, some Supabase edge function setups — run their own build step on every deploy. You push a commit, the platform rebuilds from source. You do not get a pre-built artifact you hand to the platform; the platform is also the build system.

In that world, "build once, promote many" degrades gracefully to a set of disciplines that preserve as much of the spirit as possible:

1. **Pin your dependency versions.** Your `package-lock.json` or `pnpm-lock.yaml` must be committed and the CI/platform must use it. `npm install` without a lockfile can pull a different transitive dependency version in staging versus prod if a package publishes a patch between the two builds.

2. **Lock the commit.** Never deploy "latest main" to production without knowing the exact commit SHA that was tested in staging. Most platforms let you deploy a specific commit. Use that. The commit SHA is your artifact identifier even when you cannot pre-build.

3. **Capture migrations as explicit artifacts.** Database migrations are a separate axis of the deploy that must be treated as first-class gated steps (covered more in Rung 7). Even on a platform that rebuilds, the migration SQL is a file in version control with its own history.

4. **Record the build ID or deploy ID the platform assigns.** Vercel assigns a deployment ID to every build. Netlify assigns a deploy ID. These are your serial numbers. Capture them. Log them in your incident notes. They make "what was running at 2pm when the webhook started failing?" answerable.

The goal is that at any moment you can identify, with precision, the exact code and configuration that is running in each environment. Full artifact immutability is the cleanest way to achieve that. Platform-managed rebuilds can get close if you maintain the disciplines above.

---

## The workflow (copy this)

**For teams with full artifact control (Docker / zip-based deploys):**

1. On every push to a release branch, CI builds the artifact once and pushes it to the registry tagged with the commit SHA: `my-app:abc123`.
2. CI runs all tests against that tagged image. If they pass, the artifact is marked "promotion-ready" in the registry (a label, a release note, a status check).
3. A deploy job promotes the artifact to dev: pulls `my-app:abc123`, injects dev secrets, deploys.
4. After dev smoke tests pass (automated or human), the same job promotes to staging: same image, staging secrets injected.
5. After staging sign-off, the production deploy runs: same image, prod secrets.
6. The artifact SHA is logged to an incident log / deploy record: "Deployed `abc123` (build #4127) to prod at 14:32 UTC. Deployer: CI pipeline. Approver: Ben S."

**For teams on Vercel / Netlify / platform-managed builds:**

1. Merge to main triggers a platform build. Note the deploy ID the platform assigns.
2. The "staging" deploy (preview deploy or a staging site) is tested. Its deploy ID is the artifact identifier.
3. Promote to production by "promoting" the preview deploy in the Vercel/Netlify UI — this re-uses the same build, not a new one. Do not trigger a new build.
4. Record the deploy ID in your deploy log.
5. Ensure `package-lock.json` is committed and the platform is configured to use it.

**Config hygiene in both cases:**

- Secrets live in the secrets manager, not in `.env` files committed to the repo.
- Each environment has its own secret values. Staging never uses prod credentials.
- The list of config keys (not values) is documented: `DATABASE_URL`, `SURVEY_WEBHOOK_SECRET`, `INCENTIVE_PLATFORM_API_KEY`. Anyone deploying knows what must be present.

---

## Produce the artifact

Write a one-page **artifact provenance card** for a real or hypothetical deploy in an Interpret-style glue stack. It must contain:

- **Commit SHA** (or fabricate a realistic one: `a7f3c91`)
- **Build ID / Deploy ID** (e.g., `build-2847` or a Vercel deploy ID)
- **Artifact identifier** (Docker tag, zip filename with version, or platform deploy URL)
- **Build timestamp** (ISO 8601)
- **What was built** (e.g., "GEG panel sync webhook receiver — Node 20, pnpm 8.15.1")
- **Dependency lockfile hash** (the SHA of your lockfile at that commit)
- **Per-environment promotion table:**

| Environment | Promoted at | Config keys injected | Approver |
|-------------|-------------|----------------------|----------|
| dev         | 2026-06-18T09:12Z | `DATABASE_URL`, `PANEL_SYNC_KEY` | CI auto |
| staging     | 2026-06-18T10:44Z | `DATABASE_URL`, `PANEL_SYNC_KEY`, `COPPA_FLAG` | Ben S. |
| prod        | 2026-06-19T14:05Z | `DATABASE_URL`, `PANEL_SYNC_KEY`, `COPPA_FLAG`, `PROD_AUDIT_WEBHOOK` | Ben S. (approved) |

This card is what you hand to the operations owner when she asks "what exactly is running in production and how did it get there?" If you cannot fill it in, you are rebuilding per environment. That is the bug.

---

## Pitfalls

**Rebuilding for production because "we want to be sure."** The instinct feels safe but is backwards. Rebuilding for production means the thing you are deploying was never tested. Test the build, then ship the build.

**Environment variables leaking into the build.** Some frameworks embed env vars into the compiled output at build time (React's `REACT_APP_*`, Next.js's `NEXT_PUBLIC_*`). If you build once, these values are baked into the artifact. This is fine for non-secret, environment-specific flags like a public API URL — but you must know which vars are build-time versus runtime, and you must build with the values appropriate for ALL environments (typically non-secret public config) or use runtime injection for anything that differs. Getting this wrong means your "single artifact" silently contains staging URLs in production.

**Forgetting that the lockfile IS the artifact for dependency resolution.** A team that commits source but runs `npm install` without a lockfile in CI will get different dependency trees on different days. Pin everything. The lockfile is not optional bureaucracy; it is part of the artifact.

**Platform "promote" versus "redeploy."** On Vercel, there is a meaningful difference between promoting a preview deployment (re-uses the exact build) and triggering a new deployment of the same commit (rebuilds from source). Always promote; never redeploy when you intend to ship what was tested.

**No deploy log.** The artifact provenance card is useless if it only exists in someone's head. Write it down. A Slack message with the deploy ID, commit SHA, and who approved it is better than nothing. A proper deploy log in your incident tooling is better still. The operations owner at Interpret cannot manage vendor relationships and data safety if she cannot answer "what version of the GEG sync is running right now?"

**Treating database migrations as part of the application artifact.** They are related but not the same thing. The application artifact can be rolled back cheaply. A migration that has already run cannot. These require separate gating, covered in Rung 7.

---

## Terms used

**Artifact** — The deployable output of a build: a Docker image, a compiled bundle, a zip archive, a platform-assigned deploy. The unit that gets promoted up the environment ladder.

**Artifact registry** — A versioned store for artifacts: Docker Hub, AWS ECR, GitHub Container Registry, GitHub Releases. Each artifact is addressable by a tag or SHA.

**Build once, promote many** — The discipline of running the build step exactly once per commit and moving the resulting artifact (unchanged) through each environment, injecting only config at each promotion.

**Config injection** — The act of supplying environment-specific values (database URLs, API keys, feature flags) to a running artifact at deploy time, without modifying the artifact itself.

**Content-addressed** — An artifact identified by a hash of its own contents. If the bytes change, the hash changes, and you know the artifact was tampered with.

**Deploy ID** — The identifier a platform (Vercel, Netlify, Render) assigns to a specific build/deploy run. The serial number for platform-managed builds.

**Immutable artifact** — An artifact that, once built and sealed, is never modified. The same bytes that ran in staging are the bytes that run in production.

**Lockfile** — A file (`package-lock.json`, `pnpm-lock.yaml`, `Pipfile.lock`) that pins the exact version of every dependency (including transitive dependencies) resolved at a point in time. Ensures reproducible installs.

**Promotion** — Moving a sealed artifact from one environment to the next by deploying it with that environment's config. The artifact is not rebuilt; only the surrounding context changes.

**Provenance** — The verifiable chain of custody for an artifact: what commit produced it, when it was built, what dependencies it contains, where it has been deployed.

**Runtime injection** — Supplying configuration to a running process via environment variables or mounted secret files, as opposed to baking config into the build at compile time.

---

## Going deeper

The build-once discipline is the entry point into a broader practice called **supply chain security**. Once you have immutable, content-addressed artifacts, you can sign them (Sigstore/cosign for Docker images), publish a Software Bill of Materials (SBOM) listing every dependency, and have your deployment pipeline verify the signature before promoting. For Interpret, where the GEG panel data is PII-sensitive and the integration glue is AI-generated, the ability to prove "this exact code, with these exact dependencies, was what ran when that participant record was written" is a compliance asset, not just an engineering nicety.

The formal name for the properties this rung establishes is **SLSA (Supply-chain Levels for Software Artifacts)**, pronounced "salsa." SLSA levels 1 through 4 describe increasingly rigorous controls over how artifacts are built and verified. Level 1 is "build is scripted and produces provenance metadata." Most teams doing this lesson are reaching for Level 1 or 2. It is worth knowing the framework exists so you can speak to it if the conversation goes there.

For the glue-stack reality — the world of Lovable, Base44, Claude Code, Cursor-generated integration scripts — the discipline most likely to fail is lockfile hygiene. AI-generated code tends to be copy-pasted into new projects with an empty `node_modules` and a fresh `npm install`, which means no lockfile, which means the "artifact" is non-deterministic from the first deploy. The remediation is mechanical: commit the lockfile on first install, configure CI to run `npm ci` (which respects the lockfile and fails if it is absent) rather than `npm install`. That single habit closes a large fraction of the "works in staging, breaks in prod" surface area for dependency-related divergence.

Finally: this rung is the reason rollback (Rung 9) is described as a button rather than a project. If every production deploy is a promotion of a versioned, immutable artifact, then rolling back is just promoting the previous artifact back to production — the same operation you have already done dozens of times, just pointed at an older version. No archaeology, no "let me reconstruct what was running last Thursday," no emergency rebuild from a tagged branch. The button exists because the artifact does.
