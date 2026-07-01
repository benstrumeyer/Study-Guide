# Environments, Config & Deploy Safety — Build Once, Promote Many — Dictionary

Every term used in this guide, defined in plain English so the words mean the same thing to everyone touching the pipeline.

### Artifact

The single deployable thing produced by a build — the compiled, packaged bytes you hand to the test suite and then carry unchanged into staging and production. Treating the artifact as the unit of promotion (rather than re-running the build) is what makes "it worked in staging" mean something.

### Blast radius

How much breaks and who is affected if a given change goes wrong. Naming the blast radius before a deploy — "this migration touches the participant profile table; every survey in flight could stall" — is what separates disciplined shipping from hoping for the best.

### Blue-green deploy

A deployment pattern that keeps two production-sized slots running simultaneously and switches live traffic from the old slot (blue) to the new one (green) in a single cut. Rollback is repointing traffic back to blue, not rebuilding anything, which makes recovery fast and mechanical.

### Build once, promote many

The principle that a build runs exactly once, producing an artifact, and that same artifact is promoted up the environment ladder without recompilation. Because staging and production run identical bytes, a bug that didn't appear in staging genuinely didn't exist in what you promoted — not just in what you thought you promoted.

### CI (continuous integration)

The practice of automatically running the build and test suite against every change the moment it lands in the shared branch. CI surfaces integration breaks immediately, when they're cheapest to fix, rather than letting them accumulate until a release.

### Config

The per-environment, non-secret settings that change across rungs of the ladder while the artifact stays identical — things like which vendor sandbox to hit, which base URL to use, or which feature flags are active. Config is injected at deploy time; it is never baked into the artifact.

### COPPA exposure

The legal and operational risk that arises when children's personally identifiable information is handled incorrectly — a live concern for the GEG panel, which includes verified minors. It is one of the primary reasons strict environment separation and careful data handling exist: prod-level protections must never be bypassed in any environment that could touch or approximate real minor data.

### Continuous delivery

A practice where every change that passes the full pipeline is kept in a shippable state, but a human makes the explicit decision to release. The pipeline automates the preparation; the human controls the timing.

### Continuous deployment

A practice where every change that passes the full pipeline is released to production automatically, with no human in the loop. Appropriate for low-blast-radius products; requires mature rollback and monitoring before applying to systems handling PII.

### Dev environment

A shared integration sandbox where individual changes are wired together for the first time against real-ish dependencies but throwaway data. Dev is where you discover that two features don't compose cleanly, before that surprise reaches staging.

### Drift

The slow, silent divergence between two environments — staging and production most critically — as each accumulates small differences over time (schema patches applied directly, config values edited in a console, libraries upgraded only in one place). Drift is dangerous because it makes staging an unreliable rehearsal: what works there may not work in prod, and vice versa.

### Environment parity

How closely a lower rung of the ladder mirrors production in runtime version, database schema, integration wiring, config shape, and data volume. High parity means staging is a trustworthy dress rehearsal; low parity means it's theater.

### Ephemeral / preview environment

A throwaway, prod-shaped environment spun up automatically for a single branch or pull request and torn down after review. Preview environments let reviewers and automated checks exercise a change against a full stack before it merges, eliminating the failure mode where something looks fine in code review but breaks on real wiring.

### Expand-then-contract

A safe database migration pattern: first add the new shape alongside the old (expand), migrate data and update code to use the new shape, then remove the old shape once nothing depends on it (contract). At every step the database is in a state the current running code can handle, preserving rollback safety throughout.

### Fail-closed

The design principle that a gate or check defaults to blocking rather than passing when it encounters an error, silence, or an indeterminate result. A scan stage that fails closed will halt the pipeline if it can't reach the secrets scanner — it will never silently skip the check and let a leaked credential through.

### Gate

A checkpoint between pipeline stages that inspects its inputs and only releases output downstream if all checks pass. Gates are what make a pipeline a safety system rather than a conveyor belt.

### Human-approval gate

A deliberate pause inserted before a participant-facing or destructive deploy, requiring a named person to review and approve before execution proceeds. This is the PanelOps decline-before-execute philosophy applied to shipping: the system surfaces what is about to happen, and a human confirms it is safe to proceed.

### Immutable artifact

A build output that is sealed at creation and never modified afterward — not patched, not recompiled, not hot-edited. Immutability is what makes provenance meaningful: if the artifact hash matches what was tested, you know exactly what is running.

### Injection (config/secrets)

The practice of supplying environment-specific values — URLs, feature flags, credentials — to a running process at deploy time from a vault or platform environment variables, rather than embedding them in source code or the artifact. Injection is what makes one artifact runnable across all environments without modification.

### Local environment

A developer's laptop running the application against fake or seeded data. Local is where work begins, but it is the rung least like production: it has no shared state, no real integrations, and no PII. Changes must leave local before any meaningful confidence can be claimed.

### Migration

A versioned, code-managed change to a database schema — adding a column, renaming a table, dropping an index. Migrations are the highest-blast-radius change in most systems because they run directly against the tables where real participant PII lives; testing them against a prod snapshot before touching production is non-negotiable.

### Pipeline-as-code

Defining the CI/CD pipeline in version-controlled configuration files rather than through a GUI console. Pipeline-as-code means the pipeline itself is reviewed, diffed, and reproducible — there are no snowflake console settings that only one person knows about and that silently change behavior.

### PII (personally identifiable information)

Any data that can identify a real person — names, emails, payment details, survey responses, biometric video. For the GEG panel, PII belongs to real paid participants who have consented to specific uses. The entire environment discipline — separation, parity, gating, vaulting — exists ultimately to protect this data.

### Production (prod)

The live environment serving real participants with real money, real consent obligations, and real biometric video. Production is treated as sacred: changes enter only through the promotion ladder, never through direct edits, and every action taken there is logged.

### Promotion

The act of taking a sealed artifact that passed all checks at one rung and moving it — unchanged — to the next rung. Promotion is not a rebuild; it is a hand-off of the same bytes, which is what gives higher rungs their confidence.

### Provenance

The ability to answer, at any moment, exactly which commit produced which build, which artifact is deployed where, and when it was promoted. Provenance turns "something is wrong in prod" from a mystery into a traceable chain.

### Rollback

Returning to the previously running artifact by redeploying it — a mechanical operation, not an emergency project, when artifacts are immutable and versioned. Rollback is only safe when the previous artifact is still compatible with the current database schema; if a migration already ran, roll-forward may be the safer path.

### Roll-forward

Resolving a production problem by shipping a corrected version forward rather than reverting to the previous artifact. Roll-forward is the right call when a migration has already mutated the database in a way the previous artifact cannot handle, or when reverting would cause more disruption than a targeted fix.

### Runbook

A written, rehearsed set of steps for a defined operation — rollback, secret rotation, incident escalation — specifying who can execute it, in what order, and what success looks like. A runbook that has never been practiced is a hypothesis, not a safety net.

### Scan stage

The pipeline step that runs before any artifact is promoted, checking committed files for accidentally included secrets and checking dependencies for known vulnerabilities. A scan stage that fails closed stops the pipeline; it is never a soft warning that can be clicked past.

### Secret

A credential — API key, OAuth token, database password, webhook signing secret — that grants access to a system or to data. Secrets must be stored in a vault, injected at deploy time, rotated on a schedule or immediately after exposure, and never committed to a repository under any circumstances.

### Secret rotation

Replacing a live credential with a freshly issued one and retiring the old one. Rotation is the correct response to a leaked key — deleting the key from git history does not revoke it, and anyone who cloned the repo before deletion may still hold it.

### Self-inflicted outage

Downtime or data corruption caused by a change the team made — a deploy, a config edit, a migration, a webhook endpoint update — rather than by external load or third-party failure. Self-inflicted outages are the dominant failure mode for systems like Interpret's integration estate, and the entire pipeline discipline is designed to prevent them.

### Snapshot (restored)

A copy of the production database, sanitized of real PII or taken in a compliant way, used to rehearse a migration before it touches live participant tables. Running a migration against a prod snapshot reveals whether it succeeds, how long it takes, and what it does to query performance — with no risk to real data.

### Staging environment

The final dress rehearsal environment before production — prod-shaped, running the real artifact, wired to real (sandbox) integrations, but containing no real participant PII. A change that passes staging with high environment parity gives meaningful confidence that it will behave the same way in prod.

### Testing in prod (by accident)

The failure mode where a change is exercised against real participant data and live integrations not because anyone intended it, but because environment boundaries weren't enforced — a dev credential that happened to point at prod, a webhook that fired into the live system, a migration run against the wrong database. Preview environments and strict config injection exist to make this structurally impossible rather than merely unlikely.
