# Environments — Local, Staging & Production Done Right — Dictionary

> Every term the ladder uses, in one place — look here first when a lesson drops a word without a full explanation.

---

**Artifact promotion**
Moving the same compiled, containerised, or packaged build through the environment ladder (dev → staging → production) without rebuilding it. The artifact is identical at every rung; only its configuration changes. See *immutable artifact*.

**Baseline environment**
The lowest shared environment (often called "dev" or "integration") against which a team continuously validates that merged work still coheres. Used as the reference point when measuring *drift*.

**Blast radius**
The scope of harm a failure can cause. Smaller environments have a smaller blast radius because fewer users, services, or data are affected. Every promotion gate is ultimately about limiting blast radius in production.

**Blue-green deployment**
A release strategy where two identical production environments ("blue" and "green") exist simultaneously. Traffic is switched from the live slot (blue) to the new slot (green) all at once. If green fails, you flip traffic back to blue in seconds. Covered in depth in the *release-management* guide.

**Break-glass access**
Emergency, time-limited, fully audited direct access to production — bypassing normal role-based permissions. Named after the literal glass panel you smash to reach a fire extinguisher. Should require a second approver and generate an alert. Related to secrets-management practices covered in the *secrets-management* guide.

**Build / release / run**
The three pipeline stages defined by the Twelve-Factor App. *Build* compiles source into an artifact. *Release* combines that artifact with environment-specific config. *Run* executes the release. The discipline: never bake config into the build; config is injected at the release stage.

**Canary**
A progressive-delivery strategy where a new version is first routed to a small percentage of real traffic (e.g. 1–5 %). Metrics are watched; if they stay healthy, the percentage ramps up. Named after the canary-in-a-coal-mine warning system. Covered in the *release-management* guide; mentioned here because canary is only safe when staging has already validated the build.

**Config (vs code)**
Everything that varies between environments: database URLs, API endpoints, feature-flag overrides, resource limits, log verbosity. Code is the same artifact at every rung; config is what makes that artifact behave differently per environment. Twelve-Factor Rule III: store config in the environment (environment variables or a secrets/config store), never hardcoded in source.

**Data classification**
Labelling data by sensitivity tier (e.g. public, internal, PII, regulated). Classification drives the rule for which data may exist in which environment — real PII in production only; masked or synthetic copies everywhere else.

**Dev/prod parity**
The Twelve-Factor principle that development, staging, and production should be as similar as possible — same OS, same services, same dependency versions — so that bugs found in prod were not hidden by environmental differences. Gaps in parity are the primary cause of "works on my machine" failures.

**Drift**
The gradual divergence of one environment from another (or from its declared Infrastructure-as-Code specification). Drift accumulates through manual hotfixes, undocumented config changes, or dependency skew. Unchecked drift means staging stops predicting prod behaviour.

**Environment**
A named, isolated runtime context — its own compute, network, config, and (often) data — through which a software change travels on its way to users. Each environment is designed to catch a specific class of problem before the next rung.

**Ephemeral environment**
A short-lived environment spun up automatically for a single pull request or branch and torn down when the branch is merged or closed. Also called a *preview environment*. Lets reviewers test a change in isolation without contaminating shared environments. Requires IaC to be economical at scale; see the *terraform* guide.

**Feature flag**
A runtime toggle that enables or disables a code path without a new deployment. Flags let a team deploy dark (code in prod but invisible to users), then release to a percentage of users, then remove the flag once stable. Covered in the *release-management* guide; relevant here because flags are one mechanism for decoupling *deployment* from *release*.

**Fixture / seed data**
Minimal, deterministic, version-controlled data loaded into an environment to make it usable for development or testing — e.g. a test user, a sample organisation, reference lookup tables. Fixtures are safe to commit; they contain no real PII. Contrast with *masked data* and *synthetic data*.

**Gate (promotion gate)**
A mandatory check that must pass before an artifact is promoted to the next environment. Examples: all CI tests green, a manual QA sign-off, a security scan, a performance benchmark, an ops approval. Gates are what make the ladder meaningful.

**Hotfix lane**
A fast path that bypasses some environment rungs to get a critical production fix deployed quickly. Legitimate but risky; hotfixes should be cherry-picked back into the main branch and replayed through the normal ladder as soon as the emergency is over.

**Immutable artifact**
A build output (Docker image, JAR, zip bundle) that is never modified after it is created. Its identity is fixed by a content hash or a unique version tag. Immutability is what makes *artifact promotion* trustworthy: you know staging tested the exact same bits that will run in prod. See the *docker* guide for image tagging conventions.

**Infrastructure-as-Code (IaC)**
Describing infrastructure (servers, networks, databases, DNS) in version-controlled configuration files so it can be created, updated, and destroyed repeatably and auditably. IaC is how ephemeral environments stay cheap and how environment parity is enforced mechanically rather than by convention. See the *terraform* guide.

**Inner loop**
The fast cycle a developer runs hundreds of times a day: edit → run locally → see result. The inner loop must be sub-second or developers route around it. Slow inner loops create pressure to skip the local environment and test directly in shared environments, which is dangerous.

**Integration environment**
A shared, persistent environment where work from multiple developers is continuously merged and tested together. Its job: catch integration bugs — conflicts between two features that each passed their own tests. Often called "dev" or "int". Sits above local and below staging on the ladder.

**Lift-and-shift**
Migrating an application to a new platform (e.g. cloud) without redesigning it. Relevant here because lift-and-shift applications often violate Twelve-Factor principles (config baked in, no parity) and require extra effort to fit into a proper environment ladder.

**Local environment**
The developer's own machine. Fastest feedback loop, most divergent from prod. Typically runs dependencies (databases, queues, third-party APIs) as Docker containers or stubs. The inner loop lives here. Parity tools (Docker Compose, dev containers) narrow the gap to prod.

**Masked data**
A copy of production data with sensitive fields replaced by realistic-but-fake values (e.g. real email addresses → `user_7482@example.com`, real card numbers → tokenised stubs). Preserves data shape and distribution for realistic testing without exposing PII. Used in staging and integration environments when fixture data is too sparse to catch edge cases.

**Outer loop**
The slower cycle triggered by pushing a commit: CI runs, the artifact is built, automated tests execute across environments. The outer loop catches what the inner loop cannot — integration failures, performance regressions, security issues.

**Parity**
See *dev/prod parity*. More broadly: the degree of similarity between any two environments. Full parity is a goal, not a guarantee; teams track and consciously manage the gaps.

**Preview environment**
Synonym for *ephemeral environment* in many platforms (Vercel, Netlify, Railway). Each PR gets its own URL. Useful for design review, product sign-off, and end-to-end tests without touching shared environments.

**Production**
The live environment serving real users. The destination of the artifact promotion ladder. Any failure here has full blast radius. Changes to production should only arrive as promoted, tested, gated artifacts — never via direct edits or ad-hoc deployments.

**Promotion**
See *artifact promotion*. Sometimes used loosely to mean "merging a branch" but in environment strategy it specifically means advancing the same artifact to the next rung of the ladder after a gate passes.

**Real data**
Actual production data, including live PII and regulated records. Should exist only in production (and in tightly controlled, audited backups). Never copied into development or staging environments without masking or anonymisation.

**Release (build/release/run)**
In Twelve-Factor terms, the combination of an *immutable artifact* with a specific *config* for a specific environment. A release is what actually runs. You can roll back to a prior release without rebuilding; you just re-deploy the old artifact + old config combination.

**Runbook**
A documented, step-by-step procedure for a repeatable operational task — e.g. "how to promote to staging", "how to roll back prod", "how to invoke break-glass access". Runbooks reduce error during high-stress incidents. Closely related to the *release-management* guide.

**Secret**
A config value that must not be exposed in logs, source control, or error messages — API keys, database passwords, TLS private keys, OAuth client secrets. Secrets are a subset of *config* requiring special handling: encrypted at rest, injected at runtime, rotated regularly. Covered in depth in the *secrets-management* guide.

**Staging**
The environment that most closely mirrors production. Its job: catch the bugs that integration testing missed and validate that the release works against production-scale infrastructure, real (masked) data volumes, and production config before real users are affected. Also called "pre-prod" or "UAT" in some organisations.

**Synthetic data**
Entirely fabricated data generated by scripts or tools to resemble production data statistically, without being derived from any real records. Safer than masked data (no re-identification risk) but may miss the long tail of weird real-world edge cases.

**Twelve-Factor App**
A methodology (12factor.net) for building software-as-a-service that is portable and can be deployed repeatably across environments. The three factors most relevant to this guide: Factor III (config in the environment), Factor V (build/release/run separation), and Factor X (dev/prod parity). The ladder described in this guide is a practical implementation of these principles.

**UAT (User Acceptance Testing)**
A testing phase — often a named environment — where product owners, QA, or real end-users validate that a release meets requirements before it goes to production. Sometimes a separate environment slot, sometimes a stage gate within staging.

**Variable injection**
The mechanism by which environment-specific *config* is provided to a running process at the *run* stage — typically via environment variables, a secrets manager sidecar, or a mounted config map (in Kubernetes). The artifact itself never changes; the injected variables change per environment.

**Zero-downtime deployment**
Any deployment strategy that keeps the application serving requests throughout the update — blue-green, canary, rolling update. Requires health checks, graceful shutdown, and backward-compatible database migrations. Covered in the *release-management* and *kubernetes* guides.
