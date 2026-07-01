# Stages, Steps, Agents, and Pipeline Lifecycle
> **The anatomy of a real pipeline**: Control where, when, and how each stage runs — and what evidence it leaves behind.

**Tier:** Novice  ·  **Lesson handle:** Author a parameterized pipeline that selects an agent per stage, injects environment variables, conditionally runs an integration stage only on the main branch, archives a build artifact, publishes JUnit results, and uses a `post` block to clean the workspace and report status on both success and failure.

---

## Intuition

Think of your pipeline as a film production, not a single camera.

In a movie shoot, the director does not personally hold every camera, carry every cable, or flip every light switch. Instead, the director calls out a scene ("we are shooting Scene 4, the rooftop fight"), assigns the right crew to the right location, sets preconditions ("only shoot this scene if the stunt coordinator has signed off"), and specifies what has to happen no matter what — the wrap-up, the safety check, the dailies review — whether the take was perfect or a disaster.

Your Jenkinsfile is that director's shot list.

- **Stages** are your scenes. They give the pipeline its narrative shape: Build, Test, Publish. They also become the columns in Jenkins' Stage View UI, so a glance at the board tells you exactly where things broke.
- **Steps** are the individual crew instructions inside each scene: compile this, run that test suite, copy this file.
- **Agents** are your location assignments. You are not locked into one server. Each stage can say "I need the Docker agent" or "I need the Windows node with the GPU label."
- **The `post` block** is your wrap protocol — the guaranteed actions that run regardless of success or failure. If an actor breaks their leg mid-shoot, you still do the safety debrief. If your build fails, you still clean up disk and send the Slack alert.
- **Parameters** let the director take requests from producers at trigger time: "make this a release build," "skip integration on this one."
- **`when` conditions** enforce gate logic: "only shoot the outdoor scene if the weather clears," or "only run the deploy stage if we are on the `main` branch."

The toy pipeline from rung 2 had none of this. It ran one stage, on one implicit agent, with no conditional logic and no cleanup. This lesson turns that toy into something that survives contact with a real team.

---

## What's Actually Happening

### The declarative pipeline model

Jenkins' declarative syntax is a structured DSL built on top of Groovy. When Jenkins parses your `Jenkinsfile`, it does not execute it top-to-bottom like a script. Instead, it compiles the declarative skeleton into a directed acyclic graph of stage nodes, then walks that graph under the rules of the **CPS (Continuation-Passing Style) interpreter** — a special runtime that can suspend and resume execution across controller restarts (more on CPS in rung 6). For now, the key fact is: the order you declare stages is the order they run, and Jenkins knows the whole shape before it executes the first step.

### Agents: allocation, not execution

When Jenkins encounters `agent { label 'docker' }`, it does not immediately find a machine. It posts a **work item** to the build queue with the label constraint. The Jenkins controller's queue scheduler picks this up, finds an executor on an agent whose label set includes `'docker'`, and only then begins the stage. If no matching executor is free, the stage waits in the queue. This is why agent allocation can be a bottleneck: more on that in rung 8.

Top-level `agent` declares a default for the whole pipeline. Per-stage `agent` overrides it for that stage only. If a stage specifies its own agent, that stage acquires a fresh workspace on the new agent — the workspace from a prior stage is not automatically available. This is a crucial source of confusion. Artifacts passed between stages that run on different agents must be explicitly transferred (via stashing, shared storage, or artifact archiving).

### Environment variables: three layers

Jenkins resolves environment variables in three layers, each able to override the one below:

1. **Jenkins built-ins** — variables Jenkins always injects: `BUILD_NUMBER`, `BUILD_URL`, `GIT_BRANCH`, `WORKSPACE`, and others. These are always available.
2. **The `environment` block** — variables you declare, either at pipeline scope (visible everywhere) or at stage scope (visible only in that stage). Values can be literal strings or credential references via `credentials()`.
3. **`withEnv` steps** — imperative overrides you write inside a step, for fine-grained control.

The `environment` block is evaluated lazily at runtime, not at parse time. You can reference other environment variables and even some build parameters in the values — but there are ordering subtleties (see Pitfalls).

### Parameters: build-time inputs

The `parameters` block is declared once, at the top of the pipeline. Jenkins renders it as a form in the "Build with Parameters" UI and makes the values available as `params.PARAM_NAME` anywhere in the pipeline. On the very first run after you add a `parameters` block, Jenkins may not yet have registered it — this is a known first-run quirk. Subsequent runs pick up the definitions properly.

Common parameter types:
- `string` — a free-text field.
- `booleanParam` — a checkbox.
- `choice` — a dropdown of fixed options.
- `text` — a multi-line string.

### The `when` directive

`when` is evaluated before the stage's `agent` is allocated (unless you add `beforeAgent: false`). This is important: if the condition is false, Jenkins skips allocation entirely, which saves an executor slot and avoids workspace setup cost. The most useful built-in conditions are:

- `branch 'main'` — true only when `GIT_BRANCH` matches the pattern.
- `expression { return params.RUN_INTEGRATION == true }` — arbitrary Groovy expression.
- `environment name: 'DEPLOY_ENV', value: 'prod'` — checks an env var.
- `not { branch 'main' }`, `allOf { ... }`, `anyOf { ... }` — logical combinators.

### The `post` block

The `post` block is the pipeline's finally clause. It runs after all stages complete (or after a stage fails), and it runs even if a step throws an exception. You can nest `post` inside a stage for stage-level cleanup, or put it at the pipeline level for global teardown.

Condition blocks inside `post`:
- `always` — runs unconditionally.
- `success` — runs only if the pipeline/stage completed with status SUCCESS.
- `failure` — runs only if it completed with status FAILURE.
- `unstable` — runs if it completed UNSTABLE (tests passed but with failures — more on this shortly).
- `aborted` — runs if a human clicked "Abort."
- `changed` — runs if the status differs from the previous build's status (great for "back to green" notifications).
- `cleanup` — runs last, after all other `post` conditions, regardless of status. Use this for workspace wipes.

Multiple condition blocks can fire in the same run: `always` and `success` both fire on a green build, for example.

### Artifact archiving vs. stashing

`archiveArtifacts` copies files from the workspace to Jenkins' artifact store in `JENKINS_HOME`. These survive past workspace cleanup, are accessible from the build's URL, and can be downloaded by humans or downstream jobs. They are permanent for the lifetime of the build record.

`stash`/`unstash` is a lighter-weight mechanism: it temporarily bundles files into a named blob held in memory (or a temp area) for the duration of the current build only. Once the build finishes, stashes are gone. Use stash to pass files between stages on different agents within a single build; use archiveArtifacts for artifacts you want to keep.

### JUnit test result publishing

The `junit` step reads JUnit-format XML files produced by test runners (Maven Surefire, pytest with the right plugin, Go test with a formatter, etc.) and registers the results with Jenkins. Jenkins then:

- Marks the build UNSTABLE if any tests failed (rather than FAILURE, which is reserved for a step that threw an exception).
- Renders a test trend graph across builds.
- Shows individual test case pass/fail history.
- Lets you drill into a failing test's stack trace.

This distinction between UNSTABLE and FAILURE matters for `post`: a build where tests ran but some failed is UNSTABLE, not FAILURE. Your post conditions should handle both.

### Tools and build-tool provisioning

The `tools` block tells Jenkins to auto-install a specific version of a build tool (Maven, JDK, Gradle, Node.js via the NodeJS plugin, etc.) that has been pre-configured under **Manage Jenkins → Tools**. The tool's `bin` directory is prepended to `PATH` for the duration of the pipeline. This replaces the brittle practice of relying on whatever version happens to be installed system-wide on the agent.

---

## The Workflow (copy this)

Follow these steps on a Jenkins instance where you already have at least one agent configured (or use the built-in node for experimentation).

**1. Identify your agent labels.**
Go to **Manage Jenkins → Nodes**. Check the labels on each node. Write them down — you will reference them in your `agent` directives. If you only have one node, you can use `agent any` everywhere and still follow the lesson structure.

**2. Confirm a build tool is registered.**
Go to **Manage Jenkins → Tools**. If you are using Maven, make sure at least one Maven installation is defined (e.g., `Maven 3`). Repeat for JDK if needed. The name you give it here is what you will use in the `tools` block.

**3. Create or open your Jenkinsfile in the repo.**
You are editing `Jenkinsfile` at the root of your source repository — not clicking around in the UI. This file is version-controlled alongside your code.

**4. Add the `parameters` block first.**
Declare your build parameters at the top of the pipeline block. Start with one `booleanParam` (e.g., `RUN_INTEGRATION`) and one `string` (e.g., `DEPLOY_ENV`). Save, push, and trigger one manual build to let Jenkins register the parameters — you will see the "Build with Parameters" option appear after this first run.

**5. Add the `environment` block.**
Declare any values that should be visible across all stages. Good candidates: build artifact name, version derived from `BUILD_NUMBER`, registry URLs.

**6. Author your stages with explicit `agent` directives.**
Give each stage a concrete agent assignment. Even if all your stages run on the same agent, making the assignment explicit is a good habit — it documents intent and makes future migration to a distributed fleet a one-line change per stage.

**7. Add a `when` condition to the integration stage.**
Your integration stage should only run when `GIT_BRANCH == 'main'` (or your primary branch name). Add the `when` block inside that stage.

**8. Add `archiveArtifacts` and `junit` steps to the appropriate stages.**
Archive your build output (a JAR, a tarball, a compiled binary) in the Build or Package stage. Publish JUnit XML in the Test stage.

**9. Write the `post` block.**
At the pipeline level, add `always`, `success`, `failure`, and `cleanup` conditions. At minimum: print a status message in `always`, send a meaningful notification in `failure`, and wipe the workspace in `cleanup`.

**10. Push, trigger, and read the Stage View.**
Open the build in Jenkins. Observe the stage columns — green, red, or skipped. Click a stage to see its logs. Check the "Test Results" tab. Download the archived artifact. Confirm the workspace was cleaned.

---

## Produce the Artifact

Below is a complete, annotated Jenkinsfile. It is intentionally realistic: a Java/Maven project that compiles, tests, optionally runs integration tests, packages a JAR, and cleans up. Adapt the agent labels, tool names, and file globs to your environment.

```groovy
pipeline {

    // ── Top-level agent ────────────────────────────────────────────────────
    // Stages that don't declare their own agent fall back to this.
    // Use a label that matches a real node in your fleet.
    agent { label 'linux-build' }

    // ── Build parameters ───────────────────────────────────────────────────
    // Rendered as a form when "Build with Parameters" is clicked.
    // Available as params.PARAM_NAME anywhere in the pipeline.
    parameters {
        booleanParam(
            name: 'RUN_INTEGRATION',
            defaultValue: false,
            description: 'Force integration tests even on non-main branches'
        )
        choice(
            name: 'DEPLOY_ENV',
            choices: ['dev', 'staging', 'prod'],
            description: 'Target environment (informational; deploy stage uses this)'
        )
        string(
            name: 'ARTIFACT_NAME',
            defaultValue: 'myapp',
            description: 'Base name for the packaged artifact'
        )
    }

    // ── Pipeline-wide environment variables ────────────────────────────────
    // Evaluated at runtime. GIT_BRANCH and BUILD_NUMBER are Jenkins built-ins.
    environment {
        ARTIFACT_VERSION = "${params.ARTIFACT_NAME}-${BUILD_NUMBER}"
        JAVA_OPTS        = '-Xmx512m'
        // Credentials example (covered fully in rung 5):
        // NEXUS_CREDS = credentials('nexus-deploy-user')
    }

    // ── Build tool provisioning ────────────────────────────────────────────
    // 'Maven 3' must match the name in Manage Jenkins → Tools.
    // Jenkins prepends the tool's bin/ to PATH for the whole pipeline.
    tools {
        maven 'Maven 3'
        jdk   'JDK 17'
    }

    // ── Options ────────────────────────────────────────────────────────────
    options {
        // Fail the build if it exceeds this wall-clock time.
        timeout(time: 30, unit: 'MINUTES')
        // Keep only the last N build records (saves disk).
        buildDiscarder(logRotator(numToKeepStr: '20'))
        // Prevent concurrent builds of this job (avoids race conditions).
        disableConcurrentBuilds()
        // Timestamps in console output — invaluable for diagnosing slow steps.
        timestamps()
    }

    stages {

        // ── Stage 1: Compile ───────────────────────────────────────────────
        stage('Compile') {
            // Inherits top-level agent: linux-build
            steps {
                echo "Building ${env.ARTIFACT_VERSION} for env: ${params.DEPLOY_ENV}"
                sh 'mvn clean compile -B'
            }
        }

        // ── Stage 2: Unit Test ─────────────────────────────────────────────
        stage('Unit Test') {
            steps {
                sh 'mvn test -B'
            }
            post {
                // Stage-level post: always publish test results from this stage,
                // even if tests failed (so Jenkins can show the failure details).
                always {
                    junit 'target/surefire-reports/**/*.xml'
                }
            }
        }

        // ── Stage 3: Integration Test ──────────────────────────────────────
        // Only runs when we are on main OR when the parameter overrides it.
        // The when block is evaluated BEFORE agent allocation.
        stage('Integration Test') {
            when {
                anyOf {
                    branch 'main'
                    expression { return params.RUN_INTEGRATION == true }
                }
            }
            // Override the agent for this stage — integration tests need
            // a node with Docker available.
            agent { label 'linux-docker' }
            steps {
                echo 'Running integration test suite'
                sh 'mvn verify -P integration-tests -B'
            }
            post {
                always {
                    junit 'target/failsafe-reports/**/*.xml'
                }
            }
        }

        // ── Stage 4: Package ───────────────────────────────────────────────
        stage('Package') {
            steps {
                sh 'mvn package -DskipTests -B'
                // Rename the artifact so the build number is embedded.
                sh "cp target/*.jar target/${env.ARTIFACT_VERSION}.jar"
            }
            post {
                success {
                    // Archive the artifact into Jenkins' build record.
                    // Survives workspace cleanup; downloadable from the build URL.
                    archiveArtifacts artifacts: "target/${env.ARTIFACT_VERSION}.jar",
                                     fingerprint: true,
                                     onlyIfSuccessful: true
                }
            }
        }

        // ── Stage 5: Report ────────────────────────────────────────────────
        // Demonstrates a stage whose sole purpose is summarizing evidence.
        stage('Report') {
            steps {
                echo "Build ${env.ARTIFACT_VERSION} complete. Artifact archived."
                echo "Branch: ${env.GIT_BRANCH ?: 'unknown'}"
                echo "Integration tests ran: ${env.GIT_BRANCH == 'main' || params.RUN_INTEGRATION}"
            }
        }
    }

    // ── Pipeline-level post block ──────────────────────────────────────────
    // Runs after all stages, regardless of which stage failed (if any).
    post {

        always {
            echo "Pipeline finished. Status: ${currentBuild.currentResult}"
            // currentBuild.currentResult is SUCCESS, FAILURE, UNSTABLE, or ABORTED.
        }

        success {
            echo "All stages passed. Artifact: ${env.ARTIFACT_VERSION}"
            // Real pipelines trigger a Slack/Teams/email notification here.
            // Example with the Slack Notification plugin:
            // slackSend channel: '#builds', color: 'good',
            //           message: "Build ${env.ARTIFACT_VERSION} passed on ${env.GIT_BRANCH}"
        }

        unstable {
            echo "Build completed but some tests failed. Investigate test report."
            // Notify team that tests need attention, but the artifact may still
            // be useful for investigation.
        }

        failure {
            echo "Build FAILED at stage: check console for details."
            // Real pipelines alert the committer or on-call here.
            // Example:
            // emailext subject: "BUILD FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            //          body: "See ${env.BUILD_URL}",
            //          to: "${env.CHANGE_AUTHOR_EMAIL}"
        }

        cleanup {
            // cleanup runs LAST, after all other post conditions.
            // Wipes the workspace on the node — frees disk unconditionally.
            cleanWs()
        }
    }
}
```

### Key things this artifact demonstrates

| Concept | Where in the file |
|---|---|
| Top-level agent with label | `agent { label 'linux-build' }` |
| Per-stage agent override | `Integration Test` stage |
| Pipeline-wide environment vars | `environment { ARTIFACT_VERSION = ... }` |
| Build parameters | `parameters { booleanParam ... choice ... string }` |
| Conditional stage execution | `when { anyOf { branch 'main' ... } }` |
| Build tool auto-install | `tools { maven 'Maven 3'; jdk 'JDK 17' }` |
| JUnit result publishing | `junit 'target/surefire-reports/**/*.xml'` |
| Artifact archiving | `archiveArtifacts artifacts: "target/..."` |
| Stage-level post | `post { always { junit ... } }` inside a stage |
| Pipeline-level post | `post { success ... failure ... cleanup { cleanWs() } }` |
| `currentBuild.currentResult` | `always` block |

---

## Pitfalls

### Pitfall 1: Forgetting that per-stage agents have separate workspaces

If `Compile` runs on `linux-build` and `Integration Test` runs on `linux-docker`, the JAR built in `Compile` does not magically appear on `linux-docker`. Each agent gets its own workspace checkout. **Fix:** Use `stash`/`unstash` to pass files across agent boundaries within a build, or rely on a shared NFS/artifact store. Alternatively, structure your pipeline so all stages that share files use the same agent.

```groovy
// In Compile stage (linux-build):
stash includes: 'target/**/*.jar', name: 'built-jar'

// In Integration Test stage (linux-docker):
unstash 'built-jar'
```

### Pitfall 2: `when` with `beforeAgent: true` (the default) and checkout timing

By default, `when` is evaluated before the agent is allocated and before the workspace is checked out. If your `when` expression references a file that only exists after checkout, it will fail or silently evaluate wrong. **Fix:** Add `beforeAgent false` to your `when` block to force evaluation after the agent is allocated and checkout completes, accepting the cost of allocating the executor even for skipped stages.

```groovy
when {
    beforeAgent false
    expression { return fileExists('integration/enabled') }
}
```

### Pitfall 3: The first-run parameters problem

Adding a `parameters` block and immediately running "Build Now" (without "Build with Parameters") means Jenkins has not yet parsed and registered the parameter definitions. The `params.MY_PARAM` references evaluate to `null` on this first run, which can cause a NullPointerException in expressions that don't guard for it. **Fix:** Always trigger a dummy "Build Now" after adding parameters for the first time, let it fail or succeed, then use "Build with Parameters" from the second run onward. Alternatively, guard with: `params.MY_PARAM ?: 'default-fallback'`.

### Pitfall 4: UNSTABLE vs. FAILURE confusion in `post`

A build where tests ran but some failed is UNSTABLE. Your `failure` post condition will NOT fire. If you write your Slack alert only in `failure`, you will miss notifying on broken tests. **Fix:** Always handle `unstable` separately, or use `unsuccessful` (a meta-condition that matches both FAILURE and UNSTABLE).

```groovy
post {
    unsuccessful {
        // fires on both FAILURE and UNSTABLE
        echo "Something went wrong: ${currentBuild.currentResult}"
    }
}
```

### Pitfall 5: `cleanWs()` wiping files before `archiveArtifacts`

If you put `cleanWs()` in `always` instead of `cleanup`, it runs before `success` and other conditions. The workspace is gone by the time you try to archive artifacts. **Fix:** Always put `cleanWs()` in `cleanup` — it is guaranteed to run last among all `post` conditions.

### Pitfall 6: Referencing `params` in the `environment` block

The `environment` block is parsed early. Referencing `params.PARAM_NAME` in a pipeline-level `environment` value works in most cases, but only after the first build has registered the parameters. Before that, `params` may be null. **Fix:** Use the same `params.PARAM_NAME ?: 'fallback'` pattern, or move the derived variable into a stage-level environment block where it is evaluated later.

### Pitfall 7: Credential values leaking into `environment` without masking

If you assign a credential to a variable via `credentials()` in the `environment` block, Jenkins automatically masks the value in the console log. However, if you manually `echo` the variable or pass it as a shell argument that gets logged, it will appear in plain text. **Fix:** Treat credential-bearing environment variables as write-once. Never echo them. Prefer the `withCredentials` step for fine-grained scope (covered in rung 5).

### Pitfall 8: `tools` block on per-stage agents

The `tools` block at the pipeline level installs tools on the top-level agent. If a stage runs on a different agent, that tool is NOT automatically available on the new agent unless it is also registered and auto-installable there. **Fix:** Either declare a `tools` block inside the stage as well, or pre-install the tool on all agents you use, or restructure the pipeline so tool-dependent stages share an agent.

### Pitfall 9: `archiveArtifacts` glob patterns and working directory

`archiveArtifacts` resolves globs relative to the workspace root. If your build tool puts output in a nested `module/target/` directory, your glob must reflect that: `'module/target/*.jar'`. A pattern that does not match any files will fail the step by default. **Fix:** Test your glob with `sh 'ls -la target/*.jar'` before archiving, and consider adding `allowEmptyArchive: true` if the artifact may not exist in some build configurations.

---

## Terms Used

**Stage**
A named logical division of a pipeline. Stages are declared sequentially and appear as columns in the Stage View UI. They are the primary unit of visibility — a failed stage name tells you immediately where to look.

**Step**
An individual operation inside a stage: a shell command, a plugin call, a file copy. Steps are the atomic work units. Multiple steps appear in a stage's console output in order.

**Agent directive**
The declaration of where a stage (or the whole pipeline) should run. At the pipeline level it sets the default; at the stage level it overrides. Can be `any`, `none`, `{ label '...' }`, `{ docker '...' }`, and others.

**`environment` block**
A declarative block that sets environment variables available to all steps within its scope (pipeline or stage). Variables defined here are resolved at runtime and visible as `env.VAR_NAME` or just `$VAR_NAME` in shell steps.

**`parameters` block**
Declares build-time inputs rendered as a UI form. Values are accessed as `params.PARAM_NAME`. Defined once per pipeline and registered by Jenkins on first parse.

**`when` directive**
Declares a condition that must be true for the stage to execute. Evaluated before agent allocation by default. Supports `branch`, `expression`, `environment`, `tag`, `not`, `allOf`, `anyOf`, and others.

**`post` block**
A block containing condition sub-blocks (`always`, `success`, `failure`, `unstable`, `aborted`, `changed`, `cleanup`) that run after stages complete. Guarantees teardown and notification regardless of build outcome. Can appear at pipeline or stage level.

**`tools` block**
Instructs Jenkins to auto-install a named build tool (Maven, JDK, Gradle, etc.) configured in Manage Jenkins → Tools, and to prepend its `bin/` directory to `PATH`.

**`archiveArtifacts`**
A step that copies files matching a glob from the workspace into Jenkins' artifact store, where they persist for the build record's lifetime and are downloadable via the build URL.

**`junit` step**
A step that reads JUnit-format XML test reports and registers results with Jenkins, enabling test trend graphs, per-test history, and UNSTABLE build marking when tests fail.

**`stash` / `unstash`**
Temporary within-build file transfer mechanism. `stash` bundles files into a named blob; `unstash` retrieves it on any agent in the same build. Stashes do not persist after the build ends.

**UNSTABLE**
A build status indicating the build infrastructure succeeded but quality gates did not: tests ran, some failed. Distinct from FAILURE (a step threw an exception or exited non-zero). The `junit` step triggers UNSTABLE; failing `sh` triggers FAILURE.

**`cleanWs()`**
A step provided by the Workspace Cleanup plugin that recursively deletes the current workspace. Best placed in the `cleanup` post condition so it runs last.

**`currentBuild.currentResult`**
A built-in Groovy variable accessible anywhere in the pipeline that holds the current build's result string: `'SUCCESS'`, `'FAILURE'`, `'UNSTABLE'`, or `'ABORTED'`. Useful for composing notification messages.

**`beforeAgent`**
An option inside the `when` block. When `true` (the default), the condition is evaluated before the agent is allocated. When `false`, the agent is allocated and the workspace is available before evaluation. Controls whether you pay the allocation cost on skipped stages.

**`disableConcurrentBuilds()`**
A pipeline option that prevents more than one build of this job from running simultaneously. Useful when your build touches shared resources (a deployment environment, a database).

**`buildDiscarder`**
A pipeline option that configures automatic cleanup of old build records. `logRotator(numToKeepStr: 'N')` is the most common form: keep only the N most recent builds.

---

## Going Deeper

### What to study next

**Multi-stage artifact passing:** Experiment with `stash` and `unstash` across two stages that run on different agents. Observe that the stash disappears after the build finishes and that it is not the right tool for keeping build outputs long-term.

**Test result deep dives:** Open the "Test Results" page in a build that has `junit` results. Drill into a single failing test. Note that Jenkins tracks pass/fail history per test case across builds — this is the foundation of "flaky test" detection.

**The `options` block:** Try adding `retry(2)` to a specific stage (not the whole pipeline). Observe how Jenkins retries only that stage on failure without re-running earlier stages.

**Parameterized triggers:** In another job, trigger this pipeline from a downstream job and pass parameters programmatically. This is the foundation of multi-job orchestration.

**The `tools` block in practice:** Add a second tool (e.g., a different JDK version) and reference it in a stage. Observe that Jenkins installs it on-demand if it is not already cached on the agent.

### Bridge to rung 4

Every agent label you wrote in this lesson implies a machine somewhere. So far you have taken on faith that `linux-build` and `linux-docker` exist and have the right capabilities. Rung 4 pulls back the curtain: you will learn how the Jenkins controller and its agents are structured as a system, why routing builds away from the controller is both a scaling and a security decision, and how to reason about your fleet's executor capacity when multiple pipelines compete for the same labeled nodes.
