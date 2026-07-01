# CI/CD Pipelines — Continuous Integration & Delivery — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and ordered roughly alphabetically.

---

- **Approval gate**: A deliberate pause in the pipeline that requires a human (or group) to click "approve" before the next stage runs. Approval gates protect high-consequence environments — typically production — from automated promotion without human sign-off.

- **Artifact**: Any file or package that the build stage produces and later stages consume. An artifact is the concrete output of compilation, packaging, or bundling — a JAR, a Docker image, a ZIP of static assets — that can be stored, versioned, and promoted.

- **Artifact registry**: A versioned storage service that holds built artifacts and makes them addressable by name, version, and digest. Examples include container registries for Docker images and package repositories for language libraries. The registry is the handoff point between the build stage and all downstream stages.

- **Artifact signing**: Attaching a cryptographic signature to an artifact so that any consumer can verify it was produced by a trusted system and has not been tampered with since. Signing is a key building block of supply-chain integrity.

- **Attestation**: A signed, machine-readable statement about an artifact — for example, "this image was built from commit abc123 by pipeline run 42 on date X." Attestations let downstream systems verify provenance without re-running the build.

- **Approval gate**: See *Approval gate* above (also listed under *Gate* and *Manual approval*).

- **Blast radius**: The scope of damage if a bad change reaches production. Techniques like feature flags, canary releases, and staged environment promotion are all ways of constraining blast radius before committing to a full rollout.

- **Build once, promote many**: The principle that a deployable artifact is compiled and packaged exactly once — at the CI stage — and that same immutable artifact is then promoted through every subsequent environment. No rebuilding per environment; the binary you tested is the binary you ship.

- **Build stage**: The pipeline stage responsible for compiling source code, resolving dependencies, and producing a deployable artifact. The build stage is typically the first substantial stage; its output feeds all subsequent stages.

- **Cache**: A saved copy of expensive-to-reproduce intermediate results — downloaded dependencies, compiled object files, Docker layer tarballs — stored between pipeline runs so they do not need to be regenerated from scratch every time.

- **Cache invalidation**: The process of deciding that a cached result is no longer valid and must be discarded. Correct invalidation is triggered by a change in the cache key; incorrect or missing invalidation is a primary source of subtle pipeline bugs.

- **Cache key**: A string that uniquely identifies the contents of a cache entry. A good cache key is derived from the inputs that would change the cached output — for example, a hash of the dependency lockfile — so the cache is invalidated exactly when needed.

- **Cache poisoning**: A security attack in which a malicious actor injects bad content into a cache so that subsequent pipeline runs use that content as if it were legitimate. Pipelines that accept cache hits from untrusted pull requests are a common attack surface.

- **CI/CD pipeline**: An automated, commit-triggered sequence of stages — typically build, test, and deploy — that carries a code change from a developer's push through to a running environment without manual intervention at each step. The pipeline runs on shared infrastructure, not a developer's local machine.

- **Clean environment**: A pipeline execution environment that starts from a known, reproducible state with no leftover files, processes, or state from previous runs. Clean environments prevent "works on my machine" failures caused by local configuration drift.

- **Commit-derived version**: A version identifier computed directly from the commit that triggered the build — for example, a short Git SHA or a semantic version tag pointing to that commit. Commit-derived versions make it possible to trace any running artifact back to the exact source code that produced it.

- **Config injection**: The practice of supplying environment-specific configuration values (URLs, feature flags, resource limits) to an application at deploy time rather than baking them into the artifact. Config injection is what allows one immutable artifact to run correctly in dev, staging, and production.

- **Content addressing**: Identifying an artifact by a cryptographic hash of its contents rather than by a human-readable name alone. Content-addressed storage guarantees that two artifacts with the same address are byte-for-byte identical, regardless of when or where they were built.

- **Continuous delivery**: A software development practice in which every build that passes all automated checks is in a releasable state and can be deployed to production with a single manual action (or a small, deliberate trigger). Continuous delivery stops short of automatic production deployment but eliminates all other manual release ceremony.

- **Continuous deployment**: An extension of continuous delivery in which every build that passes all automated checks is automatically deployed to production without any manual step. Continuous deployment demands very high confidence in the automated test suite and a robust rollback mechanism.

- **Continuous integration (CI)**: The practice of merging developer changes into a shared mainline branch frequently — at least daily — and verifying each merge with an automated build and test run. CI surfaces integration conflicts early and keeps the mainline in a consistently buildable state.

- **Controlled inputs**: In a hermetic build, the explicit, declared set of dependencies and tools that the build is permitted to access. Controlling inputs makes a build reproducible because there are no hidden external fetches that could return different content on different days.

- **Coverage threshold**: A minimum percentage of code that must be exercised by automated tests for the quality gate to pass. Pipelines enforce coverage thresholds to prevent test-free code from silently entering the codebase.

- **Critical path**: The longest sequential chain of steps in a pipeline that determines the minimum possible wall-clock time to completion. Reducing the critical path — by parallelizing or eliminating steps on it — is the highest-leverage way to speed up a pipeline.

- **Declarative configuration**: A style of describing infrastructure or pipeline behavior by stating the desired end state rather than writing procedural instructions for how to reach it. GitOps tooling uses declarative configuration so that a reconciler can always compare desired state against actual state.

- **Deploy as merge**: The GitOps pattern in which deploying to an environment is equivalent to merging a change into the branch or directory that represents that environment in the Git repository. The act of merging triggers the reconciler, not a direct `kubectl apply` or equivalent.

- **Deploy stage**: The pipeline stage that takes a verified, promoted artifact and makes it live in a target environment. The deploy stage may involve updating a container orchestrator, running a database migration, or swapping a load-balancer target — depending on the deployment strategy.

- **Dependency scan**: An automated check that inspects a project's declared dependencies against a database of known vulnerabilities. A failing dependency scan is a quality gate that prevents shipping code with publicly known security holes.

- **Desired state**: In a GitOps system, the description of what the running environment should look like, as declared in a Git repository. The reconciler's job is to make actual state match desired state.

- **Determinism**: The property of a build or pipeline step that always produces the same output given the same inputs, regardless of when or where it runs. Determinism is a prerequisite for reproducibility and for trusting that a green build is meaningful.

- **Dev environment**: The earliest, least-protected deployment environment, used by developers and CI to verify that a change works at all before it moves downstream. Dev environments typically use lightweight or mocked external dependencies and have the loosest change-gate policies.

- **Digest**: A cryptographic hash (typically SHA-256) that uniquely and verifiably identifies the contents of an artifact. Referencing an artifact by digest rather than by tag guarantees you get exactly the bytes you expect, even if someone has pushed a new version under the same tag.

- **Drift**: Any difference between the desired state declared in Git and the actual state of a running environment. Drift accumulates when manual changes are made directly to infrastructure rather than through the Git-controlled pipeline.

- **Drift detection**: Automated comparison of actual environment state against the desired state declared in Git, producing an alert or automated correction when the two diverge. Drift detection is what makes a GitOps system self-healing.

- **Environment**: A distinct, isolated deployment target with its own infrastructure, configuration, and access controls. Common environments in a promotion sequence are dev, staging, and production; each environment may run the same artifact with different config.

- **Environment promotion**: The act of taking an artifact that has passed all checks in one environment and deploying it to the next environment in the sequence. Promotion moves the artifact forward through the trust hierarchy without rebuilding it.

- **Environment-specific config**: Configuration values that differ between environments — database connection strings, feature-flag settings, API endpoints — injected at deploy time rather than compiled into the artifact. Keeping config external to the artifact is what makes build-once-promote-many practical.

- **Exit code**: A number returned by a process to its caller when it finishes. A zero exit code conventionally means success; any non-zero value signals failure. CI runners use exit codes to determine whether a step passed or failed and whether to proceed to the next stage.

- **Fail-fast**: A pipeline design principle that runs the cheapest, most likely-to-fail checks first so that a broken change is caught as early as possible, minimizing wasted compute and developer wait time. A linting failure that is caught in thirty seconds is far cheaper than one discovered after a twenty-minute build.

- **Fan-out**: Splitting a pipeline into multiple parallel jobs that run simultaneously rather than sequentially. Fan-out is the primary technique for reducing wall-clock time when the work can be divided into independent units.

- **Flaky step**: A pipeline step that sometimes passes and sometimes fails on identical inputs, not because of a code defect but because of timing issues, external service dependencies, or non-deterministic test behavior. Flaky steps erode trust in the pipeline because a red build no longer reliably signals a real problem.

- **Fork PR**: A pull request submitted from a repository fork rather than a branch of the main repository. Fork PRs are a common attack surface for secret leakage because pipeline runs triggered by forks may have access to repository secrets they should not see.

- **Gate**: A checkpoint between pipeline stages that must be passed before execution continues. Gates can be automated (quality gates that check test results or scan outputs) or manual (approval gates that require a human decision).

- **GitOps**: A deployment and operations model in which all desired system state is declared in a Git repository and a reconciler continuously ensures the live environment matches that declaration. Git becomes the single source of truth for both application code and infrastructure config.

- **Golden path**: An opinionated, supported, well-maintained route for building and deploying software within an organization. A golden-path CI/CD platform provides pipeline templates, a shared artifact registry, and pre-configured gates so that teams do not have to reinvent infrastructure from scratch.

- **Green build**: A pipeline run in which every stage and step exited with a zero exit code — meaning the code compiled, all tests passed, all quality gates cleared, and the artifact was produced successfully. A green build is the signal that a change is safe to promote.

- **Hermetic build**: A build that is fully isolated from the network and the ambient environment after its declared inputs are fetched, ensuring that only controlled, pinned inputs can influence the output. Hermetic builds are the gold standard for reproducibility.

- **Immutability**: The property of an artifact that, once built and stored, cannot be changed. Immutable artifacts ensure that what you tested is exactly what you deploy; a new version requires a new build and a new address.

- **Job**: In most CI/CD platforms, a job is a collection of steps that run together on a single runner instance, sharing a workspace and environment. Jobs within a pipeline can run sequentially or in parallel; jobs that run in parallel constitute a fan-out.

- **Least privilege**: The security principle that a pipeline credential, service account, or secret should have the minimum permissions necessary to perform its specific task and nothing more. Applying least privilege limits the blast radius of a compromised credential.

- **Lockfile**: A file generated by a package manager (such as `package-lock.json`, `Pipfile.lock`, or `Cargo.lock`) that records the exact resolved versions of every dependency, including transitive ones. Committing the lockfile to version control is the primary mechanism for pinning dependencies.

- **Manual approval**: A human decision required before a pipeline stage (typically a production deploy) is allowed to proceed. Manual approval is implemented as an approval gate and provides a deliberate human checkpoint that automated tests cannot replace.

- **Nondeterminism**: The property of a build or test that can produce different outputs from the same inputs. Common sources include timestamps baked into binaries, randomly ordered test execution, and calls to external services that return different data over time. Nondeterminism makes reproducibility impossible.

- **Parallelization**: Running multiple independent pipeline steps or jobs at the same time rather than one after another. Parallelization reduces wall-clock time without reducing the total work done.

- **Pinned dependency**: A dependency whose exact version is locked — either in a lockfile or by a digest reference — so the build always resolves to the same code regardless of when it runs. Pinning is the foundational technique for making builds reproducible.

- **Pinning**: The general practice of specifying exact, immutable references for all inputs to a build — dependency versions, base image digests, tool versions — rather than floating ranges. Pinning is what converts "it works today" into "it works deterministically."

- **Pipeline-as-code**: The practice of defining a CI/CD pipeline in a version-controlled file that lives alongside the application code. Pipeline-as-code makes the pipeline reviewable, diffable, branchable, and revertible through the same workflows used for application changes.

- **Pipeline credential**: A secret or token issued to the pipeline runner that allows it to interact with external systems — pushing to a registry, deploying to a cloud environment, reading from a secret store. Pipeline credentials should be scoped to least privilege and rotated regularly.

- **Pipeline template**: A reusable, organization-approved scaffold for a CI/CD pipeline that encodes standard stages, gates, and policies. Teams instantiate a template rather than writing a pipeline from scratch, which enforces consistency and reduces the chance of misconfiguration.

- **Production environment**: The live environment that serves real users or processes real business data. Production is the final and highest-trust environment in the promotion sequence; it typically requires manual approval gates and has the strictest change controls.

- **Promotion**: Moving an artifact from one environment to the next in the deployment sequence. Promotion does not involve rebuilding; it involves deploying the same artifact with the configuration appropriate to the destination environment.

- **Provenance**: A verifiable record of where an artifact came from — which source commit, which pipeline run, which build system, and under what conditions. Provenance is the evidence chain that lets you trust a built artifact.

- **Pull-based reconciliation**: The GitOps deployment model in which a reconciler running inside the target environment periodically pulls desired state from Git and applies any necessary changes, rather than a pipeline pushing changes from outside. Pull-based reconciliation is more secure because the cluster does not need inbound network access.

- **Push-based deploy**: A deployment model in which the CI/CD pipeline directly pushes changes to the target environment by running commands against it. Push-based deploys are simpler to set up but require the pipeline to hold credentials for the target environment.

- **Quality gate**: An automated checkpoint that measures a specific property of the code or artifact — test pass rate, coverage percentage, vulnerability count, static analysis score — and fails the build if the measurement falls below an acceptable threshold.

- **Red build**: A pipeline run in which at least one stage or step failed. A red build is a signal that the change broke something; the pipeline stops (or should stop) advancing the artifact until the failure is resolved.

- **Reconciler**: A process that continuously compares the desired state declared in Git against the actual state of a running environment and applies changes to close any gap. Argo CD and Flux are common GitOps reconcilers for Kubernetes environments.

- **Reconciliation**: The act of a reconciler detecting drift between desired and actual state and converging the two. Reconciliation is continuous and automated in a GitOps system, meaning the environment self-heals when manual changes cause drift.

- **Red build**: See above.

- **Releasable build**: A build that has passed all automated checks and is technically ready to be deployed to production, even if no one has decided to deploy it yet. Continuous delivery requires that every merge to the mainline produce a releasable build.

- **Reproducibility**: The ability to run a build again with the same inputs and get a byte-for-byte (or functionally identical) output. Reproducibility requires determinism, pinning, and controlled inputs; it is what allows a green build to be meaningful evidence rather than a lucky coincidence.

- **Restore keys**: Fallback cache keys used when an exact cache key match is not found. Restore keys allow a pipeline to partially reuse an older cache rather than starting cold, accepting that some cached content may be stale.

- **Rollback**: Reverting a production environment to a previously known-good state after a bad deployment. In a build-once-promote-many system, rollback typically means redeploying the previous artifact rather than reverting code and rebuilding.

- **Rollback as revert**: The GitOps pattern in which rolling back a deployment is equivalent to reverting the Git commit that represented the bad desired state. The revert produces a new commit, which the reconciler detects and uses to restore the previous configuration.

- **Runner**: The compute environment — a virtual machine, container, or dedicated agent — that executes a pipeline job. Runners can be hosted by the CI/CD platform (cloud runners) or self-hosted on the organization's own infrastructure.

- **Secret**: A sensitive credential — a password, API key, token, or certificate — that an application or pipeline step needs to function but that must never appear in source code, logs, or build output.

- **Secret injection**: Supplying a secret to a pipeline step at runtime, from a secret store, rather than hard-coding it in the pipeline definition or in source code. Injection ensures the secret is available when needed without ever being persisted in the repository.

- **Secret masking**: Automatic redaction of secret values from pipeline logs. Most CI/CD platforms mask any string that matches a registered secret, preventing accidental leakage in build output.

- **Secret store**: A dedicated, access-controlled system for storing and distributing secrets — for example, HashiCorp Vault, AWS Secrets Manager, or GitHub Actions encrypted secrets. Pipelines request secrets from the store at runtime rather than embedding them in configuration files.

- **Security scan**: A broad category of automated pipeline checks that look for security issues — including dependency vulnerabilities, container image CVEs, secrets accidentally committed to code, and static analysis for common coding flaws.

- **Short-lived branch**: A feature or fix branch that exists for a small number of days before being merged to the mainline and deleted. Short-lived branches are a core practice of trunk-based development; they minimize merge conflicts and keep integration feedback loops tight.

- **Source of truth**: The single authoritative location for a piece of configuration or state. In a GitOps system, Git is the source of truth for desired environment state; any change to the environment must be made through Git, not applied directly.

- **Stage**: A logical grouping of related pipeline steps that represents a phase of work — build, test, or deploy. Stages typically run sequentially; a stage does not start until the previous stage has passed its gate.

- **Staging environment**: An environment that closely mirrors production in configuration and data shape, used to validate a change under realistic conditions before it is approved for production. Staging is the last checkpoint before the final promotion gate.

- **Stale cache**: A cached result that is technically valid (its cache key still matches) but whose contents may no longer reflect current reality — for example, a cached vulnerability-scan result from days ago. Stale caches are a source of false confidence in pipeline outputs.

- **Step**: The smallest unit of work in a pipeline — a single command, script, or action that runs inside a job. Steps within a job run sequentially and share the job's working directory and environment variables.

- **Supply-chain integrity**: The assurance that every component of a software system — source code, dependencies, build tools, and the built artifact — comes from a trusted source and has not been tampered with. Artifact signing, provenance attestation, and dependency pinning are the main technical controls.

- **Test stage**: The pipeline stage that runs automated checks against the built artifact or source — unit tests, integration tests, end-to-end tests, linting, coverage measurement, and security scans. The test stage is the primary quality gate before promotion.

- **Toolchain pinning**: Locking the exact versions of the build tools themselves — compilers, container runtimes, package managers, linters — so that a change in tool behavior cannot silently alter build output. Toolchain pinning is often accomplished via a pinned base container image for the runner.

- **Trigger**: The event that causes a pipeline to start — most commonly a push to a branch, a merged pull request, a new tag, or a scheduled cron expression. Triggers define when and for what events the pipeline runs.

- **Trunk-based development**: A branching strategy in which all developers integrate their changes directly into a single mainline branch (the "trunk") frequently, typically using short-lived feature branches that live for at most a day or two. Trunk-based development is a prerequisite for effective continuous integration.

- **Trust-eroder**: Any practice, configuration, or failure mode that causes a green build to mean less — flaky tests, skipped quality gates, manually overridden failures, or non-hermetic builds that silently consume unpinned inputs. Identifying and eliminating trust-eroders is the central work of Rung 9.

- **Untrusted pull-request run**: A pipeline run triggered by a pull request from a contributor who does not have write access to the repository. Untrusted runs should be given read-only or no access to repository secrets to prevent a malicious PR from exfiltrating credentials.

- **Version tag**: A human-readable label applied to a specific artifact version in a registry — for example, `v1.4.2` or `latest`. Unlike a digest, a tag is mutable and can be reassigned to a different artifact; referencing by digest is safer when reproducibility matters.

- **Verify the docs**: The practice of confirming that documentation — runbooks, deployment guides, incident response playbooks — accurately reflects how the pipeline actually works, before a crisis requires them. Out-of-date docs are a common failure mode discovered only during incidents.

- **Wall-clock time**: The elapsed real-world time from when a pipeline starts to when it finishes, as measured by a clock on the wall. Reducing wall-clock time is the user-visible goal of pipeline optimization; it is reduced by parallelization and by shortening the critical path.
