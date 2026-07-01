# Shared Libraries — Building a Reusable Pipeline Platform
> **From pipeline author to platform builder**: Centralize your organization's build standards in a versioned, testable shared library so every team gets a five-line Jenkinsfile instead of five hundred.

**Tier:** Advanced  ·  **Lesson handle:** Build a shared library exposing a custom step (`standardBuild`), pin it by version with `@Library`, refactor two application Jenkinsfiles down to a few lines each, and document the contract the library presents to consuming teams.

---

## Intuition

Imagine a large publishing house. Every book that goes to print must pass the same checklist: copy-editing, legal review, ISBN assignment, cover-art approval, final proof. Each author does not invent that process from scratch. Instead, the publisher maintains a *production manual* — a single authoritative document that every editor consults. When the legal department changes its review criteria, they update the manual once, and every future book automatically inherits the new requirement. No author needs to remember to change anything.

Jenkins shared libraries are that production manual for your CI/CD pipelines.

Without them, every team writes their own Jenkinsfile from scratch. Team A remembers to run unit tests. Team B forgets to archive artifacts. Team C hard-codes credentials. Team D has no post-failure notification. Six months later you have forty repositories and forty subtly different pipeline definitions. Adding a new mandatory security scan means touching all forty files, counting on forty different engineers to merge the change, and hoping none of them breaks anything.

With a shared library, you write the production rules once in a dedicated repository. Teams reference your library with a single annotation and call a high-level step. The library handles everything underneath. When you add the security scan, you deploy a new version of the library, teams bump their pin (or you do it for them), and the scan appears everywhere at once.

The shift in mindset is important: you stop being a pipeline *author* and become a pipeline *platform builder*. Your consumers are other engineers. Your deliverable is a stable, documented API — a contract — not a working build for a single project.

---

## What's Actually Happening

### The Library Repository Layout

A Jenkins shared library is a plain Git repository with a conventionally structured directory tree:

```
my-pipeline-library/
├── vars/
│   ├── standardBuild.groovy
│   └── notifySlack.groovy
├── src/
│   └── com/
│       └── acme/
│           └── BuildConfig.groovy
├── resources/
│   └── com/
│       └── acme/
│           └── default-checkstyle.xml
└── test/
    └── groovy/
        └── StandardBuildSpec.groovy
```

**`vars/`** is where you define *global variables* — the steps that consuming Jenkinsfiles call by name. Each `.groovy` file in this directory automatically becomes a callable identifier with that exact filename (minus the extension). `vars/standardBuild.groovy` becomes the global `standardBuild` step.

**`src/`** is a standard Groovy source tree following Java package conventions. Classes here are not auto-exposed; you import them explicitly from within your `vars/` scripts or from other `src/` classes. Use `src/` for internal helpers, data classes, and logic you want to unit-test in isolation without Jenkins.

**`resources/`** mirrors `src/` in package structure but holds non-Groovy assets — XML configs, JSON schemas, shell scripts, templates. You retrieve them at runtime with the `libraryResource` step: `def xml = libraryResource 'com/acme/default-checkstyle.xml'`.

**`test/`** is not a Jenkins convention — it is your convention. Shared libraries are regular Groovy code and you can test them with JenkinsPipelineUnit or with standard Spock/JUnit. Put your tests here and run them in a CI pipeline for the library itself. A library without tests is a library you are afraid to change.

### The `call()` Convention

When Jenkins encounters `standardBuild(arg1, arg2)` in a Jenkinsfile, it looks in `vars/standardBuild.groovy` for a method named `call`. You define `call` with whatever signature makes sense:

```groovy
// vars/standardBuild.groovy
def call(Map config = [:]) {
    // pipeline logic here
}
```

The `Map config = [:]` idiom (a named-parameter map defaulting to empty) is the idiomatic way to expose keyword arguments. Callers write:

```groovy
standardBuild(language: 'java', notify: true, skipTests: false)
```

That map arrives as `config` in your `call`. You access entries as `config.language`, supply defaults with `config.get('notify', true)`, and validate required keys explicitly so failures are readable.

### Loading a Library: `@Library`

There are two ways to make a library available to a pipeline.

**Global trusted libraries** are configured by a Jenkins administrator in *Manage Jenkins → System → Global Pipeline Libraries*. Once configured, any Jenkinsfile anywhere on the controller can reference the library by name. Because the library runs in a trusted execution context (it can call Java APIs that sandboxed Groovy cannot), global libraries carry more power and more responsibility. They should be locked down: only platform engineers push to them, changes go through PR review, and releases are tagged.

**Folder-level libraries** are configured on a specific Folder item and are available only to jobs inside that folder. They run in a *semi-trusted* context — slightly less privileged than global, appropriate for team-specific helpers that haven't been vetted for org-wide trust.

At runtime, a consuming Jenkinsfile declares its dependency at the very top of the file:

```groovy
@Library('my-pipeline-library@v2.1.0') _
```

The `@Library` annotation takes the library name (as registered in Jenkins) followed by `@` and a Git ref — a branch name, tag, or full commit SHA. The trailing `_` is a Groovy syntax artifact; it tells Groovy you are not importing anything from the annotation into a local variable. You need it; without it the script fails to parse.

You can load multiple libraries:

```groovy
@Library(['my-pipeline-library@v2.1.0', 'security-checks@main']) _
```

### Pinning by Version

The `@` ref in `@Library` is the mechanism that makes shared libraries safe. Branch references (`@main`) are mutable — they follow HEAD and can silently change behavior when you push. Tag references (`@v2.1.0`) are immutable; the pipeline gets exactly the code that was tagged, forever.

For a production platform, **always tag releases** and **always pin consuming Jenkinsfiles to a tag**. The workflow looks like standard semantic versioning:

- Patch bumps (`v2.1.1`) for bug fixes that don't change the API.
- Minor bumps (`v2.2.0`) for backward-compatible new features.
- Major bumps (`v3.0.0`) for breaking changes to the step API.

Document this policy and enforce it socially or via PR checks. Letting teams pin to `@main` feels convenient until your 2 AM hot-fix breaks their production deploys.

### Trusted vs. Untrusted Execution

Code in a Jenkins shared library runs in one of two sandboxes. *Trusted* code (global libraries approved by admins) can call any Java/Groovy API without administrator approval — it has the same power as a plugin. *Untrusted* code (anonymous libraries loaded via `library()` call or libraries from SCM without admin approval) runs in the same CPS sandbox as regular Jenkinsfile code; any non-whitelisted API call is rejected at runtime.

This distinction matters in practice: if you need to read a file from the agent's filesystem, parse JSON, interact with the Jenkins API, or call an HTTP endpoint, you may need to be in a trusted library. If your logic is purely pipeline orchestration (stages, steps, sh calls), the sandbox rarely gets in the way.

---

## The Workflow (Copy This)

Follow these steps to build and deploy a real shared library.

**Step 1 — Create the library repository**

```
mkdir my-pipeline-library
cd my-pipeline-library
git init
mkdir -p vars src/com/acme resources/com/acme test/groovy
```

Add a `README.md` and a `Jenkinsfile` for the library's own CI. Your library deserves a pipeline too.

**Step 2 — Write the global step**

Create `vars/standardBuild.groovy`. Start with the simplest version that is still useful:

```groovy
// vars/standardBuild.groovy

/**
 * standardBuild — run a conventional build+test+archive pipeline.
 *
 * @param config  Map of optional overrides:
 *   language    : 'java' | 'node' | 'python'   (required)
 *   agentLabel  : string label for the build agent  (default: 'linux')
 *   notify      : boolean — post Slack on failure   (default: true)
 *   skipTests   : boolean — skip unit-test stage     (default: false)
 *   jdkVersion  : string — tool name in Jenkins config (default: 'JDK-17')
 */
def call(Map config = [:]) {
    // --- validate required keys up front ---
    if (!config.containsKey('language')) {
        error("standardBuild: 'language' is required. Pass language: 'java' | 'node' | 'python'.")
    }

    // --- resolve defaults ---
    def lang        = config.language
    def agentLabel  = config.get('agentLabel', 'linux')
    def notify      = config.get('notify', true)
    def skipTests   = config.get('skipTests', false)
    def jdkVersion  = config.get('jdkVersion', 'JDK-17')

    pipeline {
        agent { label agentLabel }

        tools {
            jdk jdkVersion
        }

        options {
            timeout(time: 30, unit: 'MINUTES')
            buildDiscarder(logRotator(numToKeepStr: '20'))
            timestamps()
        }

        stages {
            stage('Checkout') {
                steps {
                    checkout scm
                }
            }

            stage('Build') {
                steps {
                    script {
                        if (lang == 'java') {
                            sh './gradlew assemble'
                        } else if (lang == 'node') {
                            sh 'npm ci && npm run build'
                        } else if (lang == 'python') {
                            sh 'pip install -r requirements.txt && python -m build'
                        } else {
                            error("standardBuild: unsupported language '${lang}'. Expected 'java', 'node', or 'python'.")
                        }
                    }
                }
            }

            stage('Test') {
                when {
                    expression { !skipTests }
                }
                steps {
                    script {
                        if (lang == 'java') {
                            sh './gradlew test'
                        } else if (lang == 'node') {
                            sh 'npm test'
                        } else if (lang == 'python') {
                            sh 'pytest'
                        }
                    }
                }
                post {
                    always {
                        junit allowEmptyResults: true, testResults: '**/test-results/**/*.xml'
                    }
                }
            }

            stage('Archive') {
                steps {
                    script {
                        if (lang == 'java') {
                            archiveArtifacts artifacts: 'build/libs/*.jar', fingerprint: true
                        } else if (lang == 'node') {
                            archiveArtifacts artifacts: 'dist/**', fingerprint: true
                        } else if (lang == 'python') {
                            archiveArtifacts artifacts: 'dist/*.whl,dist/*.tar.gz', fingerprint: true
                        }
                    }
                }
            }
        }

        post {
            failure {
                script {
                    if (notify) {
                        notifySlack(message: "Build FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}", color: 'danger')
                    }
                }
            }
            success {
                script {
                    if (notify) {
                        notifySlack(message: "Build PASSED: ${env.JOB_NAME} #${env.BUILD_NUMBER}", color: 'good')
                    }
                }
            }
        }
    }
}
```

**Step 3 — Write a helper step**

Create `vars/notifySlack.groovy`. This step is simpler — a utility the library uses internally and also exposes publicly for teams that want to post custom messages:

```groovy
// vars/notifySlack.groovy

/**
 * notifySlack — post a message to the team Slack channel.
 *
 * @param config  Map:
 *   message : string (required)
 *   color   : 'good' | 'warning' | 'danger' | hex color (default: '#439FE0')
 *   channel : override the default webhook channel (optional)
 */
def call(Map config = [:]) {
    if (!config.message) {
        error("notifySlack: 'message' is required.")
    }
    def color   = config.get('color', '#439FE0')
    def channel = config.get('channel', '')

    withCredentials([string(credentialsId: 'slack-webhook-url', variable: 'SLACK_URL')]) {
        def payload = groovy.json.JsonOutput.toJson([
            text        : config.message,
            color       : color,
            channel     : channel ?: null
        ].findAll { it.value != null })

        sh "curl -s -X POST -H 'Content-type: application/json' --data '${payload}' \$SLACK_URL"
    }
}
```

**Step 4 — Add a Groovy class for complex logic**

Keep orchestration logic in `vars/` and business logic in `src/`. A simple example:

```groovy
// src/com/acme/VersionResolver.groovy
package com.acme

class VersionResolver implements Serializable {
    static String fromGitTag(String tagOutput) {
        def match = tagOutput.trim() =~ /v(\d+\.\d+\.\d+)/
        if (match) return match[0][1]
        return 'SNAPSHOT'
    }
}
```

Use it from a `vars/` script:

```groovy
import com.acme.VersionResolver
def version = VersionResolver.fromGitTag(sh(script: 'git describe --tags', returnStdout: true))
```

Note the `implements Serializable` — every class used in a pipeline must be serializable because Jenkins checkpoints pipeline state to disk. Forgetting this causes cryptic `NotSerializableException` errors at runtime, not at compile time.

**Step 5 — Tag a release**

```bash
git add .
git commit -m "feat: initial standardBuild step v1.0.0"
git tag v1.0.0
git push origin main --tags
```

Push to your internal Git host (GitHub Enterprise, GitLab, Bitbucket — wherever Jenkins can reach).

**Step 6 — Register the library in Jenkins**

Navigate to *Manage Jenkins → System → Global Pipeline Libraries* and add an entry:

- **Name:** `my-pipeline-library` (this is the name callers use in `@Library`)
- **Default version:** `main` (the fallback when no `@` ref is specified — set it to something stable)
- **Retrieval method:** Modern SCM → Git → your repo URL
- **Credentials:** whichever credential Jenkins uses to clone your library repo
- Check **Allow default version to be overridden** so teams can pin to a specific tag

Click Save. Jenkins will now resolve `@Library('my-pipeline-library')` against this registration.

**Step 7 — Refactor the first consuming Jenkinsfile**

Before:

```groovy
// Old Jenkinsfile for the payments-service (Java)
pipeline {
    agent { label 'linux' }

    tools { jdk 'JDK-17' }

    options {
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { sh './gradlew assemble' }
        }
        stage('Test') {
            steps { sh './gradlew test' }
            post {
                always {
                    junit testResults: '**/test-results/**/*.xml'
                }
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'build/libs/*.jar', fingerprint: true
            }
        }
    }

    post {
        failure {
            // someone forgot to add Slack here
        }
    }
}
```

After:

```groovy
// New Jenkinsfile for the payments-service
@Library('my-pipeline-library@v1.0.0') _

standardBuild(language: 'java')
```

Two lines. The platform engineer's decisions — timeout, JDK version, archiving, Slack notification, test publishing — are all encoded in the library and automatically applied to every team that adopts it.

**Step 8 — Refactor the second consuming Jenkinsfile**

The frontend team needs Node, wants to skip Slack notifications (they manage alerts elsewhere), and runs on a special agent with a browser installed:

```groovy
// Jenkinsfile for the dashboard-ui (Node)
@Library('my-pipeline-library@v1.0.0') _

standardBuild(
    language:    'node',
    agentLabel:  'linux-browser',
    notify:      false
)
```

Still five lines. The library absorbed the differences; the Jenkinsfile describes *what the project is*, not *how the platform works*.

**Step 9 — Write the contract documentation**

Put a `CONTRACT.md` at the root of the library repository. This is the API reference for consuming teams. Keep it short, current, and accurate — it is your README and your changelog combined.

---

## Produce the Artifact

Below is the complete, copy-paste-ready file tree for a minimal but real shared library. Create this structure, push it, and the workflow above will immediately apply.

```
my-pipeline-library/
│
├── vars/
│   ├── standardBuild.groovy     # primary step — full code in workflow above
│   └── notifySlack.groovy       # utility step — full code in workflow above
│
├── src/
│   └── com/
│       └── acme/
│           └── VersionResolver.groovy   # example internal class (Serializable)
│
├── resources/
│   └── com/
│       └── acme/
│           └── default-checkstyle.xml  # retrieved at runtime via libraryResource()
│
├── test/
│   └── groovy/
│       └── StandardBuildSpec.groovy    # Spock spec — see Pitfalls section
│
├── Jenkinsfile                  # CI for the library itself
├── CONTRACT.md                  # public API reference
└── CHANGELOG.md                 # version history
```

**CONTRACT.md skeleton:**

```markdown
# my-pipeline-library Contract

## Versioning
Releases follow semantic versioning (MAJOR.MINOR.PATCH).
- PATCH: bug fixes, no API change
- MINOR: new optional parameters, backward-compatible
- MAJOR: removed or renamed parameters — consuming Jenkinsfiles must update

Always pin to a tag: `@Library('my-pipeline-library@vX.Y.Z') _`
Never pin to `@main` in production pipelines.

## standardBuild(Map config)

| Parameter    | Type    | Required | Default  | Description                                      |
|--------------|---------|----------|----------|--------------------------------------------------|
| language     | String  | YES      | —        | `'java'`, `'node'`, or `'python'`                |
| agentLabel   | String  | no       | `linux`  | Jenkins agent label to run the build on          |
| notify       | Boolean | no       | `true`   | Post Slack notification on pass/fail             |
| skipTests    | Boolean | no       | `false`  | Skip the Test stage (use only for hotfix builds) |
| jdkVersion   | String  | no       | `JDK-17` | Jenkins-configured JDK tool name                 |

### Example
```groovy
@Library('my-pipeline-library@v1.0.0') _
standardBuild(language: 'java')
```

## notifySlack(Map config)

| Parameter | Type   | Required | Default      | Description                    |
|-----------|--------|----------|--------------|--------------------------------|
| message   | String | YES      | —            | Text to post                   |
| color     | String | no       | `#439FE0`    | `good`, `warning`, `danger`, or hex |
| channel   | String | no       | webhook default | Override destination channel |

## Credentials Required (configured by platform team)
- `slack-webhook-url` — Secret text, Slack incoming webhook URL
```

---

## Pitfalls

### 1. Using `pipeline {}` inside `vars/` is not always what you want

A `vars/` step that contains a full `pipeline { }` block works, but it means the consuming Jenkinsfile *cannot* add its own stages. The entire pipeline is defined in the library. This is called a *template pipeline* and is intentional for strongly standardized workflows, but it blocks customization. If teams need to insert custom stages, expose finer-grained steps (`buildJava()`, `runTests()`, `archiveArtifacts()`) and let teams compose them in their own `pipeline {}` block.

**Fix:** Decide consciously. Template pipeline = maximum standardization, minimum flexibility. Composable steps = maximum flexibility, more team responsibility.

### 2. Forgetting `implements Serializable` on `src/` classes

Any class instantiated during a CPS-executed pipeline must survive serialization checkpoints. If a class is not `Serializable`, Jenkins will throw a `NotSerializableException` the first time the pipeline pauses (waiting for input, sleeping, etc.). The error appears far from the class definition and is confusing to debug.

**Fix:** Put `implements Serializable` on every class in `src/`. It costs nothing and prevents a class of hard-to-diagnose failures.

### 3. Pinning to `@main` in production

Branch refs are mutable. If someone pushes a breaking change to `main`, every pipeline pinned to `@main` breaks on its next run — possibly silently changing behavior rather than outright failing. You may not notice until something goes wrong in production.

**Fix:** Tag every release. Document the version policy in `CONTRACT.md`. Provide a migration guide when major versions break API. Some teams enforce this with a pre-commit hook or a PR check that rejects `@main` pins in Jenkinsfiles outside the staging environment.

### 4. Putting too much logic in `vars/` scripts

`vars/` scripts run in the CPS-transformed execution model, which has subtle restrictions. Heavy Groovy logic — complex loops, closures, non-serializable objects — frequently hits CPS limitations and produces confusing `MethodNotImplemented` or serialization errors.

**Fix:** Move non-trivial logic into `src/` classes, which are regular Groovy and compile normally. Call those classes from `vars/` at clearly bounded points. The `vars/` script should read like an orchestration script, not a business logic module.

### 5. No CI for the library itself

Teams treat the shared library as configuration rather than code and skip testing it. When a bug ships in the library, it affects every consumer simultaneously — a force-multiplied outage.

**Fix:** Give the library its own `Jenkinsfile`. Run Spock or JenkinsPipelineUnit tests on every PR. Gate merges on green tests. A library without tests is a library you are afraid to change, which means it becomes stale and teams start forking it rather than contributing back.

### 6. Exposing credentials in library code

The temptation is strong to hard-code credential IDs as strings inside the library ("every project uses `slack-webhook-url`, so why not just bake that in?"). This works until it doesn't — when a team uses a different credential ID, or when the organization rotates credentials and renames them.

**Fix:** Accept the credential ID as a parameter with a sensible default. Teams that diverge pass their own ID; the rest get the default. Document required credentials in `CONTRACT.md` rather than hiding them inside the implementation.

### 7. Breaking the API without a major version bump

A platform engineer adds a required parameter to `standardBuild`. Every existing consumer that doesn't pass that parameter now fails. This is a breaking change disguised as a feature.

**Fix:** New parameters must always be optional with a default. If you genuinely must remove or rename a parameter, bump the major version, mark the old parameter deprecated for one minor version cycle, and communicate the migration path before release. Treat your library the way you would treat a public API.

---

## Terms Used

**Shared library** — A versioned Git repository containing reusable Groovy code that Jenkins loads into pipelines via the `@Library` annotation.

**`vars/` directory** — The folder in a shared library where global variable files live. Each file `vars/foo.groovy` becomes a callable step named `foo` in any pipeline that loads the library.

**`src/` directory** — Standard Groovy/Java source tree inside a shared library. Classes here are imported explicitly and are not auto-exposed as pipeline steps.

**`resources/` directory** — Non-Groovy assets (XML, JSON, shell scripts) stored in the library and retrieved at runtime via `libraryResource()`.

**`call()` method** — The Groovy method Jenkins invokes when a `vars/` step is called like a function. Defining `def call(Map config = [:])` is the idiomatic signature.

**Global Pipeline Library** — A shared library registered at the Jenkins controller level by an administrator, available to all jobs and executing in a trusted context.

**Folder-level library** — A shared library scoped to a Jenkins Folder item, available only to jobs inside that folder.

**`@Library` annotation** — The Jenkinsfile directive that declares a dependency on a shared library. The `@` suffix pins to a specific Git ref (branch, tag, or SHA).

**Trusted library** — A library that runs outside the Groovy CPS sandbox and can call any Java API. Requires administrator approval via the global library configuration.

**Untrusted library** — A library that runs inside the CPS sandbox with the same restrictions as regular Jenkinsfile code.

**CPS (Continuation-Passing Style)** — The execution model Jenkins uses to serialize and resume pipeline state. Code in `vars/` is CPS-transformed; code in `src/` classes is not.

**Template pipeline** — A library step that defines an entire `pipeline { }` block, giving consuming teams a one-call Jenkinsfile with no room to insert custom stages.

**Composable steps** — Fine-grained library steps that teams assemble inside their own `pipeline { }` block, trading standardization for flexibility.

**`implements Serializable`** — The Java/Groovy interface `src/` classes must implement so Jenkins can checkpoint pipeline state to disk without throwing `NotSerializableException`.

**`libraryResource()`** — A built-in Jenkins Pipeline step that loads a file from the `resources/` directory of a loaded shared library and returns it as a string.

**Semantic versioning** — A version numbering scheme (`MAJOR.MINOR.PATCH`) where MAJOR bumps signal breaking API changes, MINOR signals backward-compatible additions, and PATCH signals backward-compatible fixes.

---

## Going Deeper

**JenkinsPipelineUnit** — The community testing framework for Jenkins shared libraries. It lets you mock Pipeline steps, simulate runs, and assert on calls made — all in a regular JUnit/Spock test without a live Jenkins instance. If you want to treat your library seriously as a product, start here.

**`library()` step for dynamic loading** — As an alternative to `@Library`, the `library()` step lets you load a shared library at runtime, with the Git ref determined by a variable computed during the pipeline. This enables dynamic version selection (e.g., "load the same library version as the service being deployed") but sacrifices the static-analysis-friendliness of the annotation form.

**Jenkins Configuration as Code (JCasC)** — The YAML-driven configuration plugin that lets you declare your Global Pipeline Library registrations as code rather than clicking through the UI. When you reach rung 9, you will codify the entire Jenkins configuration — including your library registrations — in a file you can version-control and restore from.

**Groovy `@NonCPS` annotation** — A method annotation that tells Jenkins *not* to CPS-transform the annotated method, letting you use arbitrary Groovy idioms (complex closures, regex, non-serializable types) safely. The tradeoff: `@NonCPS` methods cannot call CPS-aware pipeline steps. Learning when to reach for `@NonCPS` versus pushing logic into a `src/` class is a key skill for advanced library authors.

**Next rung — L08: Parallelism, Throughput, and Pipeline Performance.** Now that your platform is consistent and centralized in a shared library, the next bottleneck is wall-clock time. Rung 8 teaches you to fan work out across agents in parallel and in matrix configurations, and to reason carefully about the executor capacity that determines how many concurrent pipelines your fleet can actually sustain.
