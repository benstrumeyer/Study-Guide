---
title: "Jenkins — Automation Server: Dictionary"
tags: [jenkins, ci-cd, dictionary, devops]
---

# Jenkins — Automation Server: Dictionary

Exhaustive, alphabetically sorted glossary of Jenkins terminology. Each entry is written plainly; brief examples are included where they aid understanding. Version numbers and hard limits are kept qualitative — always verify against the current Jenkins documentation and plugin changelogs.

---

## A

**Agent directive** — A `pipeline { agent { ... } }` block that tells Jenkins where to run the entire pipeline or an individual stage. Common values are `any` (any available agent), `none` (no global agent; each stage must declare its own), `label 'linux'` (a node matching that label), and `docker { image '...' }` (a fresh container). The directive controls both node allocation and workspace creation.

**Architecture Decision Record (ADR)** — A short document that captures a significant architectural choice, its context, and the reasoning behind it. Teams maintaining Jenkins infrastructure often store ADRs in version control alongside the Jenkinsfile so future operators understand why a particular agent strategy or plugin was chosen.

**Artifact archiving** — The act of saving build outputs (JARs, WARs, binaries, reports) to the Jenkins controller so they can be downloaded from the build UI or consumed by downstream jobs. Triggered by `archiveArtifacts artifacts: 'target/*.jar'` in a Pipeline step or by the "Archive the artifacts" post-build action in a Freestyle project. Archived artifacts are stored under `JENKINS_HOME` and are accessible via the build's permalink.

**Autoscaling agents** — A pattern where Jenkins dynamically provisions agent nodes (e.g., via the Kubernetes plugin or EC2 plugin) when jobs enter the build queue, then terminates them once the workload subsides. This eliminates idle agent costs and scales capacity to demand without manual intervention.

---

## B

**Blue Ocean** — A now-legacy web UI plugin that provided a redesigned, pipeline-centric view of Jenkins with a visual stage editor and a cleaner branch/PR dashboard. Blue Ocean has been placed in maintenance mode by the Jenkins project; its successor is the built-in pipeline stage view and the modern Jenkins UI. Existing users should plan a migration path.

**Build agent (node)** — Any machine (physical, virtual, or container) that Jenkins connects to in order to run jobs. The controller dispatches work to agents; agents execute build steps and report results back. The terms "agent" and "node" are often used interchangeably, though "node" is the older terminology still visible in the UI.

**Build queue** — The ordered list of builds waiting to start because no suitable executor is currently free. Jenkins schedules builds from the queue onto matching executors as capacity becomes available. Long queue times usually indicate a need for more executors or better label-based routing.

**Build trigger** — Any event or schedule that causes Jenkins to start a build. Common triggers include SCM polling, inbound webhooks, periodic (cron) schedules, upstream job completion, and manual user action. Triggers are configured per-job and can be combined.

---

## C

**Cloud CI (GitHub Actions / GitLab CI)** — Hosted CI/CD platforms that compete with self-hosted Jenkins. GitHub Actions and GitLab CI are tightly integrated with their respective source platforms, offer managed runners, and require no server maintenance. Jenkins differentiates by supporting arbitrary infrastructure, a vast plugin ecosystem, and full on-premises control — but carries higher operational overhead. Teams choosing between them should weigh hosting burden against flexibility.

**Configuration as Code (JCasC)** — The Jenkins Configuration as Code plugin, which allows the entire Jenkins controller configuration (security realm, credentials, agent definitions, tool installations) to be expressed as YAML and committed to version control. JCasC eliminates manual click-through setup and enables reproducible controller bootstrapping. Example: a `jenkins.yaml` file that declares LDAP authentication and a shared library URL.

**Controller/agent isolation** — A security and stability principle that keeps business logic and plugin code running on agents rather than on the controller JVM. The controller should act as an orchestrator only; running heavyweight builds directly on it risks memory exhaustion, security exposure (agents run potentially untrusted code), and single-point-of-failure downtime.

**Credential domain** — A scoping mechanism within the Jenkins Credentials plugin that groups credentials by the network domain or set of URIs they apply to. Domains allow finer-grained credential selection when multiple secrets share the same ID but apply to different servers. Using domains is optional but useful in large, multi-tenant installations.

**Credential scope** — Determines which parts of Jenkins can see a credential. **Global** scope makes a credential visible to all jobs and pipelines. **System** scope restricts it to the Jenkins backend (e.g., agent connections, email). **Folder** scope (where supported) limits visibility to a specific folder and its children.

**Credentials store** — The centralized registry where Jenkins stores secrets (usernames/passwords, SSH keys, secret files, secret text, certificates). Credentials are referenced by a user-defined ID and retrieved at runtime by plugins or the `withCredentials` step. The underlying storage is encrypted on disk; the encryption key lives in `JENKINS_HOME`.

**Custom step (call convention)** — A step defined in a shared library's `vars/` directory as a Groovy file whose name becomes the step name. The file exposes a `call(...)` method; Pipeline code invokes it as if it were a built-in step. Example: `vars/deployApp.groovy` with `def call(String env) { ... }` lets pipelines call `deployApp('production')`.

---

## D

**Declarative pipeline** — A structured, opinionated Pipeline syntax introduced to make Jenkinsfiles easier to read and write. It wraps everything in a `pipeline { }` block with mandatory sections (`agent`, `stages`) and optional sections (`environment`, `post`, `options`, etc.). Declarative pipelines enforce a schema, enabling better tooling and validation, at the cost of some flexibility compared to the Scripted syntax.

**Disaster recovery** — The operational plan for restoring a Jenkins controller after a catastrophic failure. Key components include regular backups of `JENKINS_HOME`, infrastructure-as-code for controller provisioning (ideally via JCasC), storing Jenkinsfiles in SCM (so job definitions survive a lost controller), and documented runbooks. RPO and RTO targets should drive backup frequency.

---

## E

**Environment block** — A `environment { KEY = 'value' }` block available at the pipeline or stage level that injects environment variables into the build environment. Values can be literals or references to credentials (`credentials('my-id')`). Variables declared here are available to all `sh`, `bat`, and other steps within the scope of the block.

**Ephemeral agent** — An agent that is created on demand for a single build (or a short window of builds) and then destroyed. Kubernetes pod agents and cloud-provider VM agents are typically ephemeral. They guarantee a clean, reproducible environment for every run and eliminate drift from long-running agents accumulating stale state.

**Executor** — A slot on a node that can run one build at a time. A node may have multiple executors, allowing it to run several builds in parallel. The number of executors is configured per node and should reflect the machine's CPU/memory capacity. The controller also has a (usually small) executor count for lightweight administrative jobs; running heavy builds on controller executors is discouraged.

---

## F

**failFast** — An option on `parallel` or `matrix` blocks that causes the entire parallel group to abort as soon as any one branch fails. Without `failFast`, Jenkins waits for all branches to finish before marking the overall stage as failed. Example: `parallel(failFast: true, branchA: { ... }, branchB: { ... })`.

**Freestyle project** — The original, click-to-configure Jenkins job type. Build steps, SCM settings, triggers, and post-build actions are all configured through the web UI. Freestyle projects are easy to get started with but do not support Pipeline as Code or the full expressiveness of Declarative/Scripted pipelines. They are suitable for simple, linear builds.

---

## G

**Global vs folder library** — Shared libraries can be registered at two scopes. A **global library** is configured at *Manage Jenkins > Configure System* and is available to every pipeline on the controller. A **folder-scoped library** is configured on a Folder item and is available only to pipelines within that folder. Folder libraries enable teams to maintain their own versioned libraries without affecting the entire controller.

**Groovy CPS** — Continuation-Passing Style transformation applied by the Pipeline Groovy runtime to enable pauseable, serializable execution. Jenkins needs to be able to suspend a running build (e.g., when waiting for user input) and resume it — even after a controller restart. The CPS transformation rewrites Groovy closures so execution state can be saved to disk. This imposes constraints: not all Groovy constructs are safe inside CPS-transformed code.

---

## H

**HashiCorp Vault integration** — An integration (typically via the HashiCorp Vault plugin) that allows Jenkins pipelines to authenticate to Vault and dynamically fetch secrets at build time rather than storing them in the Jenkins Credentials store. Secrets are never persisted in `JENKINS_HOME`; each build gets a short-lived token or lease. This is preferred for organizations with strict secret lifecycle management requirements.

**High availability** — A deployment topology that minimizes controller downtime, typically achieved by running Jenkins behind a load balancer with a hot-standby controller that can take over if the primary fails. True active-active Jenkins HA is complex; the more common approach is fast failover (warm standby) combined with shared or replicated `JENKINS_HOME` storage. Verify current plugin support for your chosen HA strategy.

---

## I

**Inbound (JNLP) agent** — An agent connection model where the agent initiates the TCP connection back to the controller (the reverse of SSH agents). The agent runs `agent.jar` with the controller's URL and a secret token. Also called a "WebSocket agent" when the transport is upgraded to WebSocket. This model is useful when the controller cannot directly reach the agent (e.g., behind a NAT or firewall).

---

## J

**Jenkins controller** — The central Jenkins process that hosts the web UI, stores all configuration and job history, schedules builds, and dispatches work to agents. Previously called the "master." It is the single point of coordination for the entire Jenkins installation; its availability directly determines CI/CD availability. The controller should be treated as critical infrastructure and protected accordingly.

**JENKINS_HOME** — The root directory on the controller filesystem where Jenkins stores all persistent state: job configurations (`jobs/`), build histories and logs, workspace copies (for builds run on the controller), plugin JARs (`plugins/`), credentials, and the JCasC YAML if used. Backing up `JENKINS_HOME` is the foundation of any disaster recovery plan.

**Jenkinsfile** — A text file, typically committed to the root of a source repository, that defines a Jenkins Pipeline in either Declarative or Scripted syntax. Storing the Jenkinsfile in SCM means the pipeline definition is versioned alongside the application code, enabling peer review, branching, and history. Jenkins reads this file when executing a pipeline job.

**JUnit test publishing** — A built-in post-build capability (and Pipeline step `junit`) that parses JUnit-format XML test result files and displays pass/fail/skip counts, trends, and individual test histories in the build UI. Most major test frameworks (JUnit, pytest, NUnit, etc.) can emit JUnit XML, making this the lingua franca for Jenkins test reporting.

---

## K

**Kubernetes plugin** — A plugin that enables Jenkins to dynamically spin up Pod-based agents in a Kubernetes cluster. Each build gets a fresh Pod (defined by a `podTemplate`), stages run inside containers, and the Pod is deleted when the build finishes. This is the dominant approach for ephemeral, cloud-native Jenkins agents and supports multi-container pod definitions (e.g., a build container plus a Docker daemon sidecar).

---

## L

**Label (node label)** — A string tag assigned to one or more agent nodes to describe their capabilities (e.g., `linux`, `docker`, `gpu`, `windows-2022`). Pipeline `agent { label '...' }` directives and Freestyle project "Restrict where this project can be run" settings use labels to route builds to appropriate nodes. A single node can carry multiple labels; a label can match multiple nodes.

**@Library annotation** — A Pipeline annotation that imports a shared library into a Jenkinsfile. Example: `@Library('my-shared-lib@main') _`. The trailing underscore is idiomatic and imports the library without assigning it to a variable. The library name, version (branch/tag/SHA), and whether it must be pre-approved are configured on the controller.

**lock / throttle** — Concurrency-control steps/plugins. `lock('resource-name')` (from the Lockable Resources plugin) acquires a named mutual-exclusion lock, preventing two builds from accessing the same resource simultaneously (e.g., a shared test environment). The Throttle Concurrent Builds plugin provides quota-based throttling at the job or category level. Both are essential for coordinating builds that share stateful external resources.

**LTS release line** — The Long-Term Support release cadence for Jenkins. LTS releases are cut from a stable weekly release, receive backported security and bug fixes for an extended period, and are recommended for production installations. The weekly release line receives new features faster but with less stability guarantee. Always check the Jenkins project site for the current LTS version before upgrading.

---

## M

**Matrix** — A Pipeline directive that runs a set of stages across all combinations of axes (e.g., OS × JDK version). Declared with `matrix { axes { axis { name 'OS'; values 'linux', 'windows' } } stages { ... } }`. Jenkins generates one branch per combination and runs them in parallel, reporting per-cell results. `failFast` can be applied to the matrix block.

**Matrix authorization** — A security plugin that provides a fine-grained permission table where each row is a user or group and each column is a Jenkins permission (e.g., Job/Build, Job/Read, Administer). Administrators grant permissions by checking cells in the matrix. This is one of the most widely used authorization strategies for multi-user Jenkins instances.

**Multibranch pipeline** — A Jenkins job type that automatically discovers branches and pull requests in a SCM repository, creates a sub-pipeline job for each, and runs the Jenkinsfile found on that branch. When a branch is deleted in SCM, Jenkins can optionally remove the corresponding job. This is the standard job type for projects where every branch should have its own CI pipeline.

---

## N

**NonCPS** — The `@NonCPS` annotation applied to a Groovy method in a Pipeline script to exempt it from the CPS transformation. Methods annotated with `@NonCPS` run as normal (non-serializable) Groovy, which allows the use of Groovy constructs that are incompatible with CPS (e.g., iterators, closures passed to collection methods). However, `@NonCPS` methods must not call CPS-transformed code and must complete quickly because their execution state cannot be checkpointed.

---

## P

**Parallel step** — A Pipeline step that executes multiple branches concurrently on available executors or agents. Declared as `parallel(branchA: { ... }, branchB: { ... })`. Parallel steps are used to speed up builds by running independent tasks (e.g., test suites on different platforms, independent microservice builds) at the same time. Results from all branches are aggregated before the pipeline continues.

**Parameterized build** — A job configured to accept runtime input values (strings, booleans, choice dropdowns, file uploads, etc.) before a build starts. Parameters are declared in the `parameters { }` block (Declarative) or via the "This project is parameterized" checkbox (Freestyle). Inside the build, they are accessible as environment variables or via the `params` map in Pipeline.

**Pipeline (Workflow)** — The Jenkins feature set (and underlying plugin suite, formerly called "Workflow") that enables defining an entire CI/CD process as code. A Pipeline can span multiple agents, persist across controller restarts, and express complex flows (parallel stages, conditional logic, approval gates). "Pipeline" refers both to the feature and to an individual pipeline job instance.

**Pipeline-as-code** — The practice of storing pipeline definitions (Jenkinsfiles) in source control alongside application code rather than configuring them through the Jenkins UI. This makes pipelines reviewable, versionable, and auditable, and means the pipeline definition survives even if the Jenkins controller is rebuilt from scratch.

**Plugin** — A packaged extension that adds functionality to Jenkins. Jenkins itself is a thin orchestration core; virtually all useful features (SCM integrations, build tools, notifications, security, UI enhancements) come from plugins. There are hundreds of community-maintained plugins; plugin quality and maintenance status vary widely — evaluate before adopting.

**Plugin update center** — The hosted service Jenkins queries to discover available plugins and updates. The default update center is operated by the Jenkins project. Air-gapped installations can configure a mirror or internal update center. Keeping plugins up to date is critical for security; lagging on updates is one of the most common sources of Jenkins vulnerabilities.

**Post block** — A `post { ... }` section in a Declarative pipeline that defines steps to run after a stage or pipeline completes, conditional on the build result. Standard conditions include `always`, `success`, `failure`, `unstable`, `changed`, `aborted`, and `cleanup`. Example: sending a Slack notification on failure via `post { failure { slackSend ... } }`.

---

## R

**Role-based authorization** — A security strategy (provided by the Role Strategy plugin) that defines named roles (e.g., `developer`, `ops`, `readonly`) with sets of permissions, then assigns users or groups to those roles globally or per-project pattern. Preferred over Matrix authorization in larger installations because roles are reusable and easier to audit than per-user matrix rows.

---

## S

**SCM polling** — A build trigger in which Jenkins periodically (on a cron schedule) queries the source code management system for new commits and starts a build if changes are detected. Polling is simple to configure but introduces latency proportional to the poll interval and puts load on both Jenkins and the SCM server. Webhooks are preferred where possible.

**Script approval** — A mechanism in the Script Security plugin whereby a Jenkins administrator can review and approve specific Groovy script snippets or method signatures that would otherwise be blocked by the sandbox. Approvals are stored persistently and apply to all pipelines. Over-approving is a security risk; prefer shared libraries and sandbox-compliant code over broad approvals.

**Script block** — The `script { }` step in a Declarative pipeline that creates an escape hatch into Scripted pipeline Groovy. Code inside a `script` block can use arbitrary Groovy constructs that are not expressible in Declarative syntax. It should be used sparingly; if a `script` block grows large, it is usually a sign that the logic belongs in a shared library step.

**Script security sandbox** — A restricted Groovy execution environment enforced by the Script Security plugin. Sandboxed code can only call an allowlisted set of Java and Groovy methods. Code that tries to call non-allowlisted methods is blocked and triggers a script approval request. The sandbox protects the controller from malicious or accidental privilege escalation in pipeline code.

**Secret masking** — A Jenkins behavior that automatically replaces the values of credentials-backed environment variables with `****` in build logs. Masking is applied when secrets are injected via `withCredentials` or the `credentials()` helper in an `environment` block. Note: masking is best-effort — secrets that appear in log output via unusual encodings or interpolations may not be masked.

**Shared library** — A versioned Groovy library stored in its own SCM repository (or a sub-directory) that multiple Jenkinsfiles can import. Shared libraries promote DRY pipelines by centralizing common logic (build, test, deploy steps) in one place. They follow a conventional directory layout with `src/` for class files, `vars/` for global steps, and `resources/` for static assets.

**SSH agent** — An agent connection model where the Jenkins controller opens an SSH connection to the agent machine and launches `agent.jar` remotely. The controller must be able to reach the agent's SSH port and must hold the agent's SSH private key as a Jenkins credential. This is the traditional agent connection mode for persistent, administrator-controlled agent machines.

**Stage** — A named logical division within a pipeline (e.g., `Build`, `Test`, `Deploy`). Stages are the primary unit of visualization in the Stage View and Blue Ocean UI. They group related steps, allow per-stage `agent` and `post` declarations, and produce the colored status blocks seen in pipeline run summaries.

**Stage view** — The built-in Jenkins UI panel (on a Pipeline job's main page) that shows each stage as a column and each build as a row, color-coded by result. It provides a quick historical overview of which stages pass or fail over time, and links to per-stage logs. Stage view is the default pipeline visualization in modern Jenkins without Blue Ocean.

**stash / unstash** — A pair of Pipeline steps that temporarily save files from one node's workspace (`stash name: 'compiled', includes: 'build/**'`) and restore them on a different node (`unstash 'compiled'`). Stashes are stored on the controller for the duration of the build and are automatically cleaned up afterward. They are the standard mechanism for passing build artifacts between parallel branches or stages running on different agents.

**Step** — The smallest unit of work in a Jenkins Pipeline — a single action such as `sh 'mvn test'`, `echo 'hello'`, `git url: '...'`, or `archiveArtifacts`. Steps are provided by plugins and by the Pipeline DSL itself. Many steps are thin wrappers over plugin functionality and are available in both Declarative and Scripted pipelines.

---

## T

**Throttle (see lock / throttle)** — See the **lock / throttle** entry.

---

## V

**vars directory** — The top-level `vars/` directory in a shared library repository. Each `.groovy` file in this directory defines a global pipeline variable (custom step). The filename (without `.groovy`) becomes the step name available in Jenkinsfiles that import the library. A companion `.txt` or `.md` file of the same name provides help text visible in the Pipeline Snippet Generator.

---

## W

**Webhook** — An HTTP callback registered with a SCM host (GitHub, GitLab, Bitbucket, etc.) that causes the SCM to POST a payload to Jenkins whenever a relevant event occurs (push, pull request, tag). Jenkins parses the payload and triggers the appropriate pipeline immediately. Webhooks eliminate the latency and polling overhead of SCM polling and are the preferred trigger mechanism for internet-connected installations.

**when directive** — A Declarative pipeline directive that conditionally executes a stage based on a logical expression. Built-in conditions include `branch 'main'` (matches the current branch name), `environment name: 'DEPLOY', value: 'true'`, `expression { return params.RUN_TESTS }`, `changeRequest` (triggers only on PRs), and others. Multiple conditions can be combined with `allOf`, `anyOf`, or `not`.

**withCredentials** — A Pipeline step that binds one or more Jenkins credentials to local variables within its block, ensuring the values are available to build steps and masked in logs afterward. Example: `withCredentials([usernamePassword(credentialsId: 'my-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) { sh 'curl -u $USER:$PASS ...' }`. Credentials are not available outside the block.

**Workspace** — The directory on an agent node where Jenkins checks out source code and runs build steps for a particular job. Each job typically gets its own workspace directory under the agent's configured workspace root. Workspaces persist between builds on the same node by default; the "Wipe out repository & force clone" option or `deleteDir()` step can force a clean workspace.

---

*Verify all version-specific behavior, plugin API details, and security advisories against the current [Jenkins documentation](https://www.jenkins.io/doc/) and the [Jenkins Security Advisories](https://www.jenkins.io/security/advisories/) page.*
