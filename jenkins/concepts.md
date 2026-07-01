# Jenkins — Automation Server: Concepts Ladder

Jenkins is an open-source automation server that orchestrates the repetitive work of software delivery — compiling code, running tests, packaging artifacts, and deploying builds — so engineers don't do it by hand. It sits at the center of a CI/CD pipeline, watching for changes, dispatching work to build agents, and recording exactly what happened and why. The ladder below takes you from first contact with a running server all the way to owning the strategic decision of whether Jenkins is the right tool for your organization at all.

---

## Rung 1 — [Beginner] What Jenkins Is and the Build Loop

**Cluster: Mental model of an automation server**

Jenkins thinks in *jobs* (also called projects): discrete units of work that can be triggered, queued, and executed. Each execution produces a numbered *build run* with its own console output, workspace directory, and result status. The *build queue* serializes work when executors are busy, and JENKINS_HOME is the single directory on disk that holds every job definition, build history, plugin, and configuration — it is the authoritative source of truth for the whole server.

**Handle:** Stand up a local Jenkins instance (via Docker or a native installer), create a Freestyle job that checks out a Git repository and runs a build/test command, trigger it manually, then read the console log end-to-end. Identify exactly which shell commands ran, where the workspace directory lives on the executor, and trace the specific line that determined the green or red outcome.

---

## Rung 2 — [Beginner] Your First Jenkinsfile — Pipeline as Code

**Cluster: Why pipeline-as-code beats the UI**

A Jenkinsfile checked into the repository travels with the code: it is code-reviewed, versioned, and reproducible across machines. The *declarative pipeline* DSL provides a structured skeleton — `pipeline` wrapping `agent`, `stages`, each `stage` holding `steps` — that is readable without deep Groovy knowledge. A *multibranch pipeline* project reads the repository and automatically discovers every branch that carries a Jenkinsfile, giving you per-branch CI without manual job creation.

**Handle:** Replace the Rung 1 Freestyle job with a committed declarative Jenkinsfile that defines explicit Build, Test, and a placeholder Deploy stage. Wire it into a multibranch pipeline, push a feature branch, and verify that the stage view (Blue Ocean or classic) shows each stage going green independently — demonstrating that the pipeline lives in source control rather than in Jenkins' brain.

---

## Rung 3 — [Novice] Stages, Steps, Agents, and Pipeline Lifecycle

**Cluster: Anatomy of a real pipeline**

A production Jenkinsfile uses more than just stages and steps. The `environment` block injects variables; `parameters` lets callers pass values at trigger time; `when` conditions gate stages on branch name, parameter values, or prior stage results; the `post` block runs cleanup and notifications regardless of outcome (via `always`, `success`, `failure`, and `cleanup` subsections). The `tools` block provisions JDK, Maven, or other build tools from the global tool config, and `archiveArtifacts` plus `junit` publish build outputs Jenkins can track over time.

**Handle:** Author a parameterized pipeline that selects a different agent per stage, injects environment variables, conditionally runs an integration-test stage only on the main branch, archives a build artifact, publishes JUnit XML results, and uses a `post` block to clean the workspace and emit a status message on both success and failure. Confirm that skipped stages are visually distinct in the stage view.

---

## Rung 4 — [Novice] Controller/Agent Architecture and Distributed Builds

**Cluster: How Jenkins scales work**

The *controller* orchestrates: it stores config, schedules builds, and serves the UI. It must not execute untrusted build steps — that is the agent's job. *Agents* (nodes) connect via inbound TCP/JNLP or outbound SSH, each exposing one or more *executors* that run builds in parallel. Labels let you route stages to agents with the right capabilities (e.g., `linux`, `docker`, `gpu`). Static agents are always on; ephemeral agents (cloud plugins, Kubernetes) spin up per build and vanish, keeping the fleet right-sized. The controller staying lean is both a performance and a security principle.

**Handle:** Attach at least one separate agent node to your controller, assign it a label, route a pipeline stage to that label with `agent { label '...' }`, and set executor counts so two builds can run concurrently on different nodes. Watch the build executor status panel during parallel runs, then write a short explanation of why the controller itself should have zero executors (or a strictly minimal count) for anything beyond housekeeping.

---

## Rung 5 — [Intermediate] Credentials and Secrets Management

**Cluster: The credentials subsystem**

Jenkins stores secrets in a typed credential store with distinct kinds: username/password pairs, secret text, SSH private keys, secret files, and certificates. Credential *scope* (global vs. folder/system) controls visibility; *domains* let you restrict a credential to specific URL patterns. In a pipeline, `credentials()` inside the `environment` block binds a secret to an env var with automatic masking; `withCredentials` gives finer-grained control for short-lived scopes. Folder-scoped credentials isolate team secrets so a job in one folder cannot reference another team's tokens. For more sensitive or rotating secrets, plugins integrate with external stores such as HashiCorp Vault instead of persisting secrets in JENKINS_HOME.

**Handle:** Store a secret in the credential store, consume it both ways (environment binding and `withCredentials` block), confirm the value is masked as `****` in the console log, scope a second credential to a specific folder, and verify a job outside that folder cannot reference it. Write a short note explaining why secrets must never be echoed, interpolated into shell strings carelessly, or hardcoded in the Jenkinsfile.

---

## Rung 6 — [Intermediate] Scripted Pipeline and the Groovy Escape Hatch

**Cluster: Declarative vs. scripted, and CPS**

Declarative pipeline is a constrained DSL — easy to read, validated at parse time, and intentionally limited. Scripted pipeline is full Groovy: arbitrary loops, conditionals, and try/catch. The `script {}` block inside a declarative pipeline is the targeted escape hatch, letting you drop into scripted Groovy for a single step without abandoning the declarative wrapper. The important gotcha: the entire pipeline is a *CPS-transformed* (continuation-passing-style) Groovy program whose execution state must be serializable to disk for durability — certain Groovy idioms break under CPS and must be annotated `@NonCPS` or isolated inside `script {}`. Dynamic stage generation (building stages from a list at runtime) is the canonical case where scripted logic earns its place.

**Handle:** Take a declarative pipeline and add a `script {}` block that generates parallel stages dynamically from a list of values. Introduce a `try/catch/finally` that catches a deliberate failure and converts it to an `UNSTABLE` rather than `FAILURE` result. Then write a paragraph assessing which parts genuinely required scripted Groovy and which could have stayed declarative — making the case for keeping scripted surface area small.

---

## Rung 7 — [Advanced] Shared Libraries — Building a Reusable Pipeline Platform

**Cluster: DRYing pipelines across an org**

When dozens of teams each maintain their own Jenkinsfile, common patterns drift and diverge. Shared libraries solve this: a versioned Git repository with a conventional layout (`vars/` for global step scripts, `src/` for Groovy classes, `resources/` for static files) that any pipeline can load with `@Library('my-lib@v1.2')`. Steps in `vars/` expose a `call()` method that looks like a built-in step to callers. A *global trusted library* is configured by an admin and runs without sandbox restrictions; a *folder-level untrusted library* runs in the sandbox. The end state: app teams write a five-line Jenkinsfile that calls `standardBuild()`, and all CI logic — lint, test, artifact publication, notification — lives in the library under version control, treated as an internal product with a changelog and compatibility contract.

**Handle:** Create a shared library repository with a `standardBuild` step in `vars/`, load it in two different application Jenkinsfiles pinned to a specific tag with `@Library('...@v1.0')`, and reduce each Jenkinsfile to a handful of lines. Write a short contract document listing the step's accepted parameters, defaults, and version policy so consuming teams know what to expect across upgrades.

---

## Rung 8 — [Advanced] Parallelism, Throughput, and Pipeline Performance

**Cluster: Making pipelines fast and capacity-efficient**

The `parallel` step fans out named branches to run simultaneously on available executors; the `matrix` directive extends this to combinatorial axes (OS × Java version, browser × test shard) without hand-coding each combination. `failFast: true` aborts siblings the moment one branch fails, saving executor time. `stash` serializes a set of files from one agent and `unstash` retrieves them on another, letting parallel branches share a build artifact without re-running the build. Contended shared resources (a single license server, a staging environment) can be gated with the `lock` step from the Lockable Resources plugin. The ceiling on speedup is the number of available executors and the irreducible serial dependencies in the graph — throwing more agents at a pipeline with a wide sequential bottleneck yields diminishing returns.

**Handle:** Convert a serial test stage into a `matrix` or `parallel` fan-out across several test shards or platform axes with `failFast` enabled, use `stash`/`unstash` to deliver the compiled output to each parallel branch, and record wall-clock time before and after. Identify the executor count at which adding more agents stops reducing elapsed time, and explain the bottleneck.

---

## Rung 9 — [Expert] Plugins, Security Hardening, and Day-2 Operations

**Cluster: Operating Jenkins safely over time**

Plugins are Jenkins' superpower and its primary operational risk: each plugin is a dependency that can carry CVEs, break on Jenkins core upgrades, or quietly change behavior. Plugin discipline means auditing the installed set, removing what is unused, and pinning versions in automated provisioning rather than clicking "update all" reactively. On the security side: authentication should delegate to an existing identity provider (LDAP, SAML/OIDC, SSO) rather than Jenkins' own user database; authorization should follow a least-privilege matrix or role-based model rather than granting broad admin rights. The Groovy script console and approved-script list are high-value targets — review them regularly. Agent-to-controller security (the remoting channel) should restrict what agents can request from the controller. Configuration-as-Code (JCasC) captures every system configuration in YAML so the controller can be rebuilt from scratch; combined with a reliable JENKINS_HOME backup strategy, this is your disaster-recovery posture.

**Handle:** Harden a test instance: implement a least-privilege authorization matrix, audit and prune installed plugins while recording pinned versions in a provisioning manifest, capture the full system configuration in a JCasC YAML file that allows the instance to be rebuilt from code, and produce a backup/restore runbook for JENKINS_HOME. Finish with a one-page threat model identifying the controller, agents, credentials store, and plugin supply chain as attack surfaces and naming a concrete mitigation for each.

---

## Rung 10 — [Master] Architecting at Scale and Modernization Tradeoffs

**Cluster: Owning the strategy**

At scale, a single Jenkins controller becomes a bottleneck and single point of failure. Common topologies split load across multiple controllers (one per team, one per product line, or a shared platform controller plus team-owned controllers), with ephemeral agents provisioned on Kubernetes or a cloud autoscaler to handle burst workloads without idle capacity costs. High availability for Jenkins is non-trivial — the traditional approach is fast failover from backup rather than true active/active — so HA posture, RTO/RPO targets, and LTS upgrade cadence are explicit architectural decisions, not afterthoughts. Observability means instrumenting build queue depth, executor utilization, failure rates, and agent fleet cost so engineering leadership can see what the build system costs and where it hurts. The hardest strategic question is whether self-hosted Jenkins is still the right call: cloud-native CI (GitHub Actions, GitLab CI, CircleCI, and others) offloads operations entirely, but trades control, customizability, and data residency for convenience and vendor dependency. Migration is non-trivial — Jenkinsfiles do not port; shared libraries, plugin integrations, and institutional knowledge must all be re-expressed in the target system's model.

*Verify current limits and pricing against live vendor documentation before committing numbers to a decision record — they change.*

**Handle:** Produce an Architecture Decision Record (ADR) for a multi-team organization. Define the controller/agent topology with autoscaling ephemeral agents, specify HA/upgrade and DR posture with explicit RTO/RPO targets, and make a clear, evidence-based recommendation — keep and scale Jenkins, migrate to cloud CI, or adopt a hybrid — with the cost, operational burden, control, and lock-in tradeoffs stated explicitly and sourced from current documentation rather than assumptions.
