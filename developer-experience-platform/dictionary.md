# Developer Experience & Platform Engineering — Dictionary

**Accidental platform** — A set of shared tools, scripts, or services that emerged organically (not by deliberate design) because multiple teams kept solving the same infrastructure problem. It works but usually lacks ownership, documentation, and a coherent roadmap until someone formalizes it into a real platform.

**Backstage** — An open-source internal developer portal framework (originally built by Spotify) that provides a service catalog, software templates, and TechDocs in one UI. It's the most widely adopted reference implementation of the "internal developer portal" concept.

**Batteries-included defaults** — Sensible, working configuration (logging, monitoring, security, CI) that ships automatically with a new service so developers don't have to assemble it themselves. The goal is that a fresh project is production-ready out of the box, not a blank slate.

**Cage (mandated gate)** — A hard, non-optional checkpoint a team must pass through (e.g., a required security review or manual approval) regardless of whether it fits their workflow. Contrasted with a "guardrail," a cage constrains by force rather than by making the safe path the easy path.

**Change failure rate** — One of the four DORA metrics: the percentage of deployments to production that result in a degraded service or require remediation (rollback, hotfix, patch). Lower is better; it's a proxy for release quality.

**CI/CD pipeline** — The automated sequence of steps (build, test, package, deploy) that takes a code change from commit to running in an environment. Short for Continuous Integration / Continuous Delivery (or Deployment) pipeline.

**Cognitive load** — The total mental effort a developer must expend to understand and work within a system — juggling tools, conventions, dependencies, and undocumented tribal knowledge. Platform engineering's core justification is reducing extraneous cognitive load so developers can focus on their actual problem.

**Complicated-subsystem team** — A Team Topologies team type that owns a piece of the system requiring deep specialist knowledge (e.g., a video-encoding engine or a pricing algorithm), shielding other teams from having to understand its internals.

**Consistency by default** — The property that services built through the platform's standard path automatically look and behave alike (same logging format, same deploy process, same folder structure), because consistency was designed into the defaults rather than enforced after the fact by review.

**Continuous Delivery** — The practice of keeping code in a state where it can be released to production at any time, with deployment itself possibly requiring a manual trigger. Distinguished from Continuous Deployment, where every passing change ships automatically.

**Continuous Integration** — The practice of frequently merging code changes into a shared branch, with each merge automatically built and tested to catch integration problems early.

**DevContainer** — See Dev container.

**Dev container** — A containerized, declaratively defined development environment (e.g., via a `devcontainer.json`) that gives every developer an identical set of tools, dependencies, and configuration, eliminating "works on my machine" drift.

**Dev/prod parity (Twelve-Factor)** — The Twelve-Factor App principle that development, staging, and production environments should be kept as similar as possible (same backing services, same dependency versions, small time gap between deploys) to prevent bugs that only show up in one environment.

**Deployment frequency** — One of the four DORA metrics: how often an organization successfully releases to production. Higher frequency (with low failure rate) is associated with high-performing engineering teams.

**Developer Experience (DX)** — The overall quality of a developer's day-to-day interaction with the tools, workflows, and systems they use to do their job — how easy, fast, and frustration-free it is to write, test, ship, and debug code.

**Developer satisfaction survey** — A periodic survey (quantitative and/or qualitative) asking engineers to rate their experience with tools, processes, and the platform. Used as a leading indicator alongside the SPACE framework and DORA metrics, since not everything that matters is easily instrumented.

**Discoverability** — The degree to which developers can easily find existing services, docs, libraries, or teams relevant to what they're building, rather than reinventing something that already exists. A core goal of a service catalog and internal developer portal.

**Docs-as-product** — Treating internal documentation with the same rigor as a shipped product: owned, versioned, kept up to date, and evaluated on whether it actually helps its "users" (fellow engineers), rather than as an afterthought nobody maintains.

**DORA metrics** — Four key software delivery metrics identified by Google's DevOps Research and Assessment team: deployment frequency, lead time for changes, change failure rate, and mean time to restore. Used to benchmark engineering organization performance.

**Enabling team** — A Team Topologies team type that helps stream-aligned teams acquire missing capabilities (e.g., a testing or security specialist team) through consulting and knowledge transfer, without taking over the work itself.

**Ephemeral environment** — A short-lived, on-demand environment (often spun up per pull request or per branch) used for testing or review, then automatically torn down. Reduces contention over shared staging environments.

**Feedback loop** — The cycle of time between making a change and learning whether it worked (a test passing, a deploy succeeding, a user reaction). Developer experience work is largely about shortening and tightening these loops.

**Flaky pipeline** — A CI/CD pipeline that intermittently fails or passes for reasons unrelated to the actual code change (timing issues, shared-state pollution, infrastructure hiccups). Erodes trust in the pipeline and trains developers to ignore failures or blindly retry.

**Golden path** — A well-documented, officially supported, easiest way to accomplish a common task (e.g., standing up a new service) that the platform team has paved and maintains. Developers are free to deviate, but the golden path is optimized to be the path of least resistance.

**Guardrails** — Automated or structural constraints that prevent developers from making dangerous or costly mistakes (e.g., policy checks, permission boundaries) while still leaving them free to move quickly within those bounds — contrasted with a "cage," which blocks via a mandatory manual gate.

**IaC** — See Infrastructure as Code.

**IDP** — See Internal Developer Platform (also sometimes used for Internal Developer Portal — the two are related but distinct; see both entries).

**Infrastructure as Code (IaC)** — Managing and provisioning infrastructure (servers, networks, databases) through machine-readable declarative configuration files rather than manual setup, so infrastructure changes are versioned, reviewable, and repeatable.

**Inner loop** — The tight, local cycle of code → build → test → debug that a developer runs entirely on their own machine (or dev environment) without needing to push anywhere. Fast inner loops are a primary DX lever.

**Inner source** — Applying open-source development practices (public-within-the-company visibility, external contributions via pull request, shared ownership norms) to internal codebases, so teams can contribute to each other's projects without needing to join the owning team.

**Internal Developer Platform (IDP)** — The layer of self-service tooling, infrastructure abstractions, and automation that a platform team builds so product/stream-aligned teams can provision, deploy, and operate their own services without needing deep infrastructure expertise.

**Internal Developer Portal** — The user-facing interface (often a web UI, e.g., Backstage) to an Internal Developer Platform, presenting the service catalog, documentation, templates, and self-service actions in one discoverable place.

**Lead time for changes** — One of the four DORA metrics: the time it takes from a code commit to that code running successfully in production. Shorter lead time indicates a smoother, less obstructed delivery pipeline.

**Local/prod parity** — See Dev/prod parity.

**Mean time to restore (MTTR)** — One of the four DORA metrics: how long it takes to recover service after a production incident or failure. Lower MTTR reflects strong incident response and observability.

**Outer loop** — The slower cycle that happens after code leaves a developer's machine: CI runs, code review, staging deploys, integration tests. Distinguished from the inner loop, which is local and fast.

**Ownership metadata** — Structured information (often in a catalog entry or manifest) recording which team owns a given service, repo, or component, including on-call contact and escalation path. Essential for discoverability and incident response at scale.

**Paved road** — Synonym for golden path: the officially supported, well-maintained default route through the toolchain that the platform team keeps smooth, even though other routes technically exist.

**Pipeline as a product** — Treating the CI/CD pipeline itself as something with users (developers), a roadmap, and quality bar — actively maintained and improved — rather than a pile of scripts nobody owns.

**Platform-as-a-product** — The philosophy that an internal platform should be built and run the way an external product is: with real users (internal developers), user research, a roadmap, and success metrics, rather than being dictated top-down.

**Platform Engineering** — The discipline of designing and building the internal platforms, tools, and golden paths that let product engineering teams self-serve infrastructure and deployment, reducing their cognitive load and undifferentiated heavy lifting.

**Platform team** — A Team Topologies team type that builds and operates the Internal Developer Platform as an internal product, enabling stream-aligned teams to deliver with substantial autonomy.

**Reproducibility** — The property that running the same build or deployment process again, on any machine, produces the same result. Underpins dev containers, Infrastructure as Code, and CI/CD reliability.

**Rollback** — Reverting a deployment to a previous known-good version, typically done automatically or with one action when a new release causes problems. A core capability of a healthy self-serve deploy pipeline.

**Scaffolding** — Auto-generating the initial skeleton of a new project or service (folder structure, boilerplate config, starter code) from a software template, so developers start from a working baseline instead of from zero.

**Self-serve deploy** — The ability for a developer to deploy their own service to any environment (through the platform's tooling) without filing a ticket or waiting on another team.

**Self-service infrastructure** — Infrastructure (compute, databases, queues, environments) that developers can provision themselves on demand through platform tooling, instead of requesting it manually from an ops team.

**Service catalog** — A structured, browsable inventory of every service, API, library, and its ownership metadata within an organization — the discoverability backbone of an internal developer portal.

**Software template** — A predefined, parameterized starting point for a new service or component (used to generate scaffolding), encoding the golden path's conventions so new projects are consistent by default.

**SPACE framework** — A model for measuring developer productivity across five dimensions: Satisfaction and well-being, Performance, Activity, Communication and collaboration, and Efficiency and flow. Designed to counter narrow, purely activity-based productivity metrics.

**Stream-aligned team** — A Team Topologies team type organized around a continuous flow of work (a product, service, or user journey) with the autonomy to deliver value end-to-end, minimizing hand-offs to other teams.

**TechDocs** — Backstage's built-in documentation feature that renders docs stored as markdown alongside the code (docs-as-code) directly in the developer portal, keeping documentation close to the source it describes.

**Team Topologies** — A framework (from the book by Matthew Skelton and Manuel Pais) for organizing engineering teams into four fundamental types — stream-aligned, platform, enabling, and complicated-subsystem — and defining the interaction modes between them to optimize flow.

**Thinnest Viable Platform (TVP)** — The practice of building the smallest possible internal platform that still delivers real value, then growing it incrementally based on actual demand, instead of over-building speculative infrastructure up front.

**Ticket-ops** — A workflow where developers must file a ticket and wait for another team to manually perform an infrastructure action (provisioning, access, deploys) on their behalf. The pattern platform engineering and self-service infrastructure are meant to replace.

**Time to first commit** — The time it takes a newly onboarded developer to get their local environment set up and land their first code change. A common DX health metric — long times signal friction in onboarding and the inner loop.

**Time to production** — The time it takes for a new change (or a new service) to go from written to actually running in production. A broader, end-to-end companion metric to lead time for changes.

**Twelve-Factor App** — A methodology of twelve best practices (config in environment variables, dev/prod parity, stateless processes, etc.) for building software-as-a-service apps that are portable, scalable, and easy to deploy consistently across environments.

**TVP** — See Thinnest Viable Platform.

**Undifferentiated heavy lifting** — Necessary but generic infrastructure and operational work (provisioning servers, wiring up CI, managing certificates) that doesn't differentiate a product but must be done anyway — the work platform teams aim to absorb so product teams can focus on differentiated work.

**Value stream** — The end-to-end sequence of activities required to take a piece of work (an idea, a feature) from conception through delivery to the end user. Platform and process improvements are often evaluated by how much friction they remove from the value stream.

**Works on my machine** — The ironic phrase describing when code behaves correctly in one developer's local environment but fails elsewhere (another developer's machine, CI, or production), usually due to environment drift — the problem dev containers and dev/prod parity are meant to solve.
