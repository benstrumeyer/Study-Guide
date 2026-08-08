# Your First Jenkinsfile — Pipeline as Code
> **The habit shift that matters most**: Move your build definition from Jenkins' UI into a `Jenkinsfile` committed alongside your code, so your pipeline is versioned, reviewed, and reproducible.

**Tier:** Beginner  ·  **Lesson handle:** Replace the Rung 1 Freestyle job with a committed declarative Jenkinsfile that has explicit Build, Test, and a placeholder Deploy stage, runs via a Multibranch Pipeline that discovers branches automatically, and show the stage view going green per stage.

---

## Intuition

In Rung 1 you configured a Freestyle job by clicking through the Jenkins UI: you set the SCM URL in one box, typed shell commands in another, and hit Save. It worked. But imagine your company has twenty developers, three environments, and a pipeline that has grown to thirty steps over two years. Now picture someone accidentally clicking the wrong checkbox in the UI configuration. Or worse: the Jenkins server dies, and no one can remember exactly how that job was set up. Where do you start?

This is the problem pipeline-as-code solves. The idea is simple: **your pipeline definition is a text file, `Jenkinsfile`, that lives in the root of your repository**. It travels with the code. Every branch has its own copy. Every change to the pipeline goes through the same pull-request review process as the code itself. If your Jenkins server dies, you restore it, point it at your repos, and every pipeline comes back automatically — no manual recreation.

Think of a Freestyle job like a whiteboard drawing of a recipe. It exists in one place, it is hard to version, and if someone erases it you are starting from scratch. A Jenkinsfile is the recipe printed in the cookbook that lives on the shelf. The whiteboard might be easier to scribble on, but you would never run a restaurant on a whiteboard recipe.

The second concept this lesson introduces is the **Multibranch Pipeline**. Whereas a regular Pipeline job points at one specific branch, a Multibranch Pipeline tells Jenkins: "Scan this repository. For every branch that contains a `Jenkinsfile`, create and run a pipeline job automatically." New branch appears with a Jenkinsfile? Jenkins discovers it and starts building. Branch is deleted? Jenkins cleans up the job. This is the foundation of branch-based development workflows: every feature branch gets its own CI automatically, with no human intervention in Jenkins.

---

## What's actually happening

### The declarative pipeline DSL

Jenkins ships with a Pipeline plugin that introduces a Groovy-based domain-specific language for describing builds. There are two syntaxes — declarative and scripted — and this lesson focuses exclusively on declarative. Scripted is covered in Rung 6 when you need the escape hatch.

A declarative pipeline is structured and opinionated. It has a fixed skeleton that Jenkins validates before execution begins. This validation is a feature: it catches obvious mistakes — a misspelled keyword, a missing closing brace — before a single shell command runs.

The top-level structure is:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                // do things here
            }
        }
        stage('Test') {
            steps {
                // do things here
            }
        }
    }
}
```

Every keyword here has a precise meaning:

- **`pipeline { }`** — the outermost block. Everything lives inside it. Jenkins sees this block and knows the file is a declarative pipeline.
- **`agent`** — declares *where* the pipeline (or an individual stage) runs. `agent any` means "run on any available executor." Rung 4 expands this into labels, Docker images, and Kubernetes pods; for now, `any` is correct.
- **`stages { }`** — the container for all your stage blocks. You can only have one `stages` block at the top level.
- **`stage('Name') { }`** — a named unit of work. Stages are what show up as columns in the stage view UI. Naming them well is a courtesy to your team: "Build", "Test", "Deploy" tell the story of your pipeline at a glance.
- **`steps { }`** — the actual commands inside a stage. A step is a single Jenkins-understood action: `sh` to run a shell command, `echo` to print a message, `checkout scm` to pull the source code.

### How Jenkins finds and executes the Jenkinsfile

When a Multibranch Pipeline job scans a repository, Jenkins:

1. Connects to the SCM (Git, GitHub, Bitbucket, etc.) using configured credentials.
2. Lists all branches (and optionally pull requests).
3. Checks each branch for a file named `Jenkinsfile` at the repository root (the path is configurable, but the root is the convention).
4. For each branch that has a `Jenkinsfile`, creates a sub-job under the Multibranch parent.
5. Queues a build for any branch whose tip commit has changed since the last scan.

At build time, Jenkins:

1. Checks out the branch onto the agent.
2. Reads `Jenkinsfile` from the workspace.
3. Parses and validates the declarative skeleton.
4. Executes stages in order, top to bottom.
5. Reports stage-level pass/fail into the Blue Ocean or classic stage view.

This means the `Jenkinsfile` that runs is always the one from *that branch's HEAD*. If you're on `feature/new-auth` and you change the Jenkinsfile there, your branch builds with your modified pipeline. The `main` branch is unaffected until you merge.

```mermaid
sequenceDiagram
    participant SCM as Git Host
    participant Jenkins as Multibranch Job
    participant Agent

    SCM->>Jenkins: webhook or scan trigger
    Jenkins->>SCM: list branches
    SCM-->>Jenkins: branch list
    Jenkins->>SCM: check each branch for Jenkinsfile
    Jenkins->>Jenkins: create sub-job per branch with Jenkinsfile
    Jenkins->>Agent: queue build for changed branch tip
    Agent->>SCM: checkout scm at branch HEAD
    Agent->>Agent: parse and validate Jenkinsfile
    Agent->>Agent: execute stages top to bottom
    Agent-->>Jenkins: report stage results
```
*Scan time discovers branches and Jenkinsfiles; build time always reads from that branch's own HEAD.*

### The stage view

Classic Jenkins renders completed pipeline runs as a table: columns are stages, rows are build numbers. Each cell is green (passed), red (failed), or grey (skipped/not run). This is enough feedback for most teams. Blue Ocean, a Jenkins plugin available from the plugin manager, renders the same data as a full-screen visual timeline with real-time log streaming per stage. Both read the same underlying build data; it is purely a presentation choice.

### Multibranch scan triggers

By default, a Multibranch Pipeline scans on a schedule or when a webhook arrives. The webhook approach is strongly preferred: your Git server (GitHub, GitLab, Bitbucket) notifies Jenkins the instant a push happens, and Jenkins starts scanning within seconds. The polling fallback works but introduces lag and wastes Jenkins resources. Webhook configuration lives on the Git server side and is covered in practice in Rung 3 and beyond; for now, you can use the manual "Scan Repository Now" button to trigger discovery.

---

## The workflow (copy this)

These steps assume you completed Rung 1 and have a running Jenkins instance accessible in your browser, and a Git repository you can push to.

**1. Create a Jenkinsfile in your repository root.**

On your local machine, in the root of the repository you used in Rung 1, create a file named exactly `Jenkinsfile` (no extension). Paste in the starter skeleton from the "Produce the artifact" section below. Commit it and push to your repository's default branch (usually `main` or `master`).

```bash
git add Jenkinsfile
git commit -m "ci: add declarative Jenkinsfile"
git push origin main
```

**2. Create a second branch so you can see multibranch in action.**

```bash
git checkout -b feature/hello-pipeline
git push origin feature/hello-pipeline
```

You do not need to change anything on this branch for the exercise. Its existence is enough: Jenkins will discover it and create a sub-job for it.

**3. In Jenkins, create a Multibranch Pipeline job.**

- From the Jenkins dashboard, click **New Item**.
- Enter a name (e.g., `my-app-pipeline`).
- Select **Multibranch Pipeline** from the list. Click **OK**.

**4. Configure the Branch Source.**

On the configuration page:

- Under **Branch Sources**, click **Add source** and select **Git** (or **GitHub**, **Bitbucket**, depending on your setup).
- Enter the repository URL — the same URL you used for the Freestyle job in Rung 1.
- If the repository requires authentication, select the credential you configured previously. If it is a public repository, you may not need credentials here.
- Leave **Behaviours** at defaults for now. The default discovers all branches.

**5. Set the build configuration.**

- Under **Build Configuration**, confirm that **Mode** is set to **by Jenkinsfile** and **Script Path** is `Jenkinsfile`. These are the defaults; you are just verifying them.

**6. Set a scan trigger (optional for local practice).**

- Under **Scan Multibranch Pipeline Triggers**, check **Periodically if not otherwise run** and set it to 1 minute. In production you would use webhooks instead, but this keeps the practice loop tight.

**7. Click Save, then click "Scan Repository Now".**

Jenkins scans your repository immediately. Watch the **Scan Repository Log** that appears. You should see lines like:

```
Checking branch main
  Met criteria
Checking branch feature/hello-pipeline
  Met criteria
Scheduled build for branch: main
Scheduled build for branch: feature/hello-pipeline
```

**8. Return to the Multibranch Pipeline job's index page.**

You should now see two sub-jobs: `main` and `feature/hello-pipeline`. Both will have a status icon showing the result of their first build.

**9. Click into the `main` sub-job, then click the most recent build number.**

You will land on the build's summary page. From here:

- Click **Console Output** to see the raw log.
- If you have Blue Ocean installed, click **Open Blue Ocean** to see the visual stage timeline.
- In the classic UI, the **Stage View** widget on the job's main page shows each stage as a column.

**10. Verify all three stages went green.**

The stage view should show Build, Test, and Deploy columns, each with a green checkmark. If any stage is red, click into that stage's log output to see the error message. The most common first-run issue is a missing tool (`mvn`, `npm`, `python`) on the agent — see Pitfalls below.

**11. Make a pipeline change on the feature branch and push it.**

On `feature/hello-pipeline`, edit the Jenkinsfile to change the echo message in the Build stage:

```bash
git checkout feature/hello-pipeline
# edit Jenkinsfile: change the echo text in the Build stage
git add Jenkinsfile
git commit -m "ci: update build echo message"
git push origin feature/hello-pipeline
```

Wait for Jenkins to scan (or click "Scan Repository Now") and watch the `feature/hello-pipeline` sub-job rebuild. The `main` sub-job is unaffected. This is the concrete demonstration that each branch runs its own pipeline from its own Jenkinsfile.

---

## Produce the artifact

This is the Jenkinsfile to commit. Read every comment — they are part of the lesson, not noise to be deleted.

```groovy
// Jenkinsfile — declarative pipeline skeleton
// Rung 2: Pipeline as Code
//
// This file lives at the repository root. Jenkins reads it automatically
// when a Multibranch Pipeline scans this branch.

pipeline {

    // 'agent any' means: run on any executor Jenkins can find.
    // You will refine this to specific labels or Docker images in Rung 4.
    agent any

    // 'environment' declares variables available to all stages.
    // Values here are plain strings. Secrets never go here — Rung 5 covers that.
    environment {
        APP_NAME = 'my-app'
    }

    stages {

        stage('Build') {
            steps {
                // 'checkout scm' pulls the source code for this branch.
                // In a Multibranch Pipeline, 'scm' is automatically bound to
                // the correct branch. You do not hard-code a branch name here.
                checkout scm

                echo "Building ${env.APP_NAME} on branch: ${env.BRANCH_NAME}"

                // Replace the line below with your actual build command.
                // Examples:
                //   sh 'mvn -B clean package -DskipTests'
                //   sh 'npm ci && npm run build'
                //   sh 'go build ./...'
                sh 'echo "Build step — replace me with your real build command"'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'

                // Replace with your test runner.
                // Examples:
                //   sh 'mvn test'
                //   sh 'npm test'
                //   sh 'pytest'
                sh 'echo "Test step — replace me with your real test command"'

                // After real tests run, you will publish results here.
                // Example for JUnit XML reports (covered more in Rung 3):
                //   junit 'target/surefire-reports/**/*.xml'
            }
        }

        stage('Deploy') {
            // This stage is intentionally a placeholder.
            // In a real pipeline you would gate this on branch name:
            //   when { branch 'main' }
            // That conditional syntax is covered in Rung 3.
            steps {
                echo "Deploy stage — placeholder, not wired up yet."
                echo "Branch is: ${env.BRANCH_NAME}"
            }
        }

    }

    // 'post' runs after all stages, regardless of outcome.
    // It is the right place for notifications and cleanup.
    // Covered fully in Rung 3; included here so you see the slot exists.
    post {
        success {
            echo 'Pipeline finished successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the stage log above for details.'
        }
    }

}
```

### What each section does

| Section | Purpose | Where it shows up in the UI |
|---|---|---|
| `agent any` | Picks the executor | Build log header line |
| `environment { }` | Sets env vars for all stages | Accessible as `${env.VAR}` in any step |
| `stage('Build')` | First column in stage view | Green or red column labeled "Build" |
| `stage('Test')` | Second column | Green or red column labeled "Test" |
| `stage('Deploy')` | Third column | Green or red column labeled "Deploy" |
| `post { success }` | Runs when all stages pass | Part of the console log after the last stage |
| `post { failure }` | Runs when any stage fails | Same |

### The `env.BRANCH_NAME` variable

In a Multibranch Pipeline, Jenkins automatically injects `BRANCH_NAME` as an environment variable. This is not available in a standard Pipeline job. It is how a Jenkinsfile knows which branch it is running on, which you will use in Rung 3 to skip the Deploy stage on non-main branches.

---

## Pitfalls

### Pitfall 1: The file is named incorrectly

Jenkins looks for exactly `Jenkinsfile` with a capital J and no extension. `jenkinsfile`, `Jenkinsfile.groovy`, `jenkins/Jenkinsfile` — none of these will be found by default.

**Fix:** Check the filename with `ls -la` at your repo root. Confirm the Script Path field in the Multibranch Pipeline configuration matches whatever path you chose. If you want to put the file somewhere other than the root, set Script Path to the relative path (e.g., `ci/Jenkinsfile`).

### Pitfall 2: The branch scan finds nothing

You created the Multibranch Pipeline, clicked Scan, and the scan log says "No criteria met" or shows no branches at all.

**Fix — check credentials first.** If your repository requires authentication, Jenkins needs credentials with at least read access. Go to Manage Jenkins → Credentials, verify the credential exists, and re-select it in the Branch Source configuration.

**Fix — check the Jenkinsfile is on the branch.** A branch with no Jenkinsfile is deliberately ignored. Confirm you pushed the file: `git log --oneline origin/main` and look for your commit.

**Fix — check the repository URL.** Copy-paste the URL from the Git configuration and run `git ls-remote <url>` in a terminal to confirm Jenkins can reach it. HTTPS URLs are the least friction for beginners; SSH requires the Jenkins controller to have the private key configured.

### Pitfall 3: "No such DSL method" or "WorkflowScript: N: unknown step"

Jenkins parsed the file but hit a keyword it does not recognize. The most common cause is a missing plugin. For example, `junit` requires the JUnit plugin; `docker` steps require the Docker Pipeline plugin.

**Fix:** Go to Manage Jenkins → Plugins → Available, search for the relevant plugin, install it, and restart Jenkins. Then re-run the build.

### Pitfall 4: The build fails immediately with "sh: command not found"

Your shell command references a tool (`mvn`, `node`, `python3`) that is not installed on the agent.

**Fix — short term:** Install the tool on the agent machine. For Docker-based agents, add it to the Dockerfile. This is acceptable for a first run.

**Fix — longer term:** Use a Jenkins tool installation (`tools { }` block in the pipeline) or a Docker agent with the tool pre-installed. Rung 4 covers this properly.

### Pitfall 5: Editing the Jenkinsfile in the Jenkins UI "Replay" but not committing

Jenkins offers a "Replay" feature that lets you edit the Jenkinsfile in-browser and rerun the build without committing. This is useful for debugging, but it is a trap: changes in Replay are ephemeral. The next real run uses the committed version.

**Fix:** Use Replay only to prototype a fix. Once you find the right change, commit it to the repository. Never rely on Replay for permanent pipeline behavior.

### Pitfall 6: Assuming Multibranch auto-deletes stale branch jobs

When you delete a branch from your Git server, Jenkins does not immediately remove the corresponding sub-job. It removes it on the next successful scan. Until then, the old sub-job sits there with its last build result.

**Fix:** This is expected behavior. Configure the **Orphaned Item Strategy** in the Multibranch Pipeline configuration to set how many days or builds to retain orphaned branch jobs. For active repositories, a short retention (1–2 days) is fine.

### Pitfall 7: Thinking the Freestyle job and the Multibranch Pipeline job are the same thing

They are not. The Freestyle job you created in Rung 1 is still there. It is a completely separate job with its own build history. The Multibranch Pipeline does not replace or update that Freestyle job — it is an entirely new job type.

**Fix:** You can safely disable or delete the Rung 1 Freestyle job once you have verified the Multibranch Pipeline is working. Do not try to convert one into the other; just create the new one and decommission the old one.

---

## Terms used

**Jenkinsfile**
A text file, committed to the root of a repository, that contains a declarative (or scripted) pipeline definition. Jenkins reads this file when executing a build. Because it is a file in version control, it is diffable, reviewable, and reproducible.

**Declarative Pipeline**
The structured, opinionated Jenkins pipeline syntax. It uses a fixed DSL skeleton (`pipeline { agent … stages { stage { steps { } } } }`) that Jenkins validates before execution. Contrasted with Scripted Pipeline, which is free-form Groovy.

**Pipeline as Code**
The practice of expressing build, test, and deploy logic in source-controlled files rather than in GUI configuration. The key benefit is that the pipeline definition travels with the code and is subject to the same review process.

**`pipeline { }`**
The outermost block of a declarative Jenkinsfile. Everything must live inside it. Jenkins uses this block as the entry point.

**`agent`**
Declares where the pipeline or stage runs. `agent any` means any available executor. Later rungs introduce `agent { label 'linux' }`, `agent { docker 'node:20' }`, and others.

**`stages { }`**
The container block that holds all `stage` definitions. There is exactly one `stages` block at the top level of a declarative pipeline.

**`stage('Name') { }`**
A named unit of work within the pipeline. Stages appear as columns in the Jenkins stage view. A stage contains a `steps` block and optionally `agent`, `when`, `environment`, and `post` overrides.

**`steps { }`**
The block inside a `stage` where actual work happens. Each line inside `steps` is a Jenkins step: `sh`, `echo`, `checkout`, `junit`, etc.

**`sh`**
A built-in Jenkins step that runs a shell command (bash on Linux/Mac, cmd or PowerShell on Windows, depending on configuration). Example: `sh 'mvn test'`.

**`checkout scm`**
A step that checks out the source code for the current build from the SCM configuration associated with the job. In a Multibranch Pipeline, `scm` automatically resolves to the correct branch.

**`post { }`**
A block that runs after all stages complete, regardless of outcome. Contains conditional sub-blocks: `always`, `success`, `failure`, `unstable`, `changed`, and others.

**`environment { }`**
A block that declares environment variables, accessible as `${env.VAR_NAME}` in steps. Scoped to the pipeline (if declared at the top level) or to a single stage (if declared inside one).

**Multibranch Pipeline**
A Jenkins job type that scans a repository, discovers all branches containing a `Jenkinsfile`, and automatically creates and runs a sub-job for each. New branches are discovered; deleted branches are eventually cleaned up.

**Branch Source**
The SCM configuration within a Multibranch Pipeline that tells Jenkins which repository to scan and how to authenticate. Supports Git, GitHub, Bitbucket, GitLab, and others via plugins.

**Stage View**
The Jenkins UI widget (in the classic UI) that displays pipeline build results as a grid: stages are columns, build runs are rows, and each cell is green (pass), red (fail), or grey (skipped).

**Blue Ocean**
A Jenkins plugin that renders pipeline build results as a visual, full-screen timeline with per-stage log streaming. An alternative presentation layer on top of the same pipeline data the classic UI shows.

**Scan Repository Now**
A manual trigger in the Multibranch Pipeline UI that tells Jenkins to immediately re-scan the repository for new, changed, or deleted branches. In production this is replaced by SCM webhooks.

**`env.BRANCH_NAME`**
An environment variable automatically injected by Jenkins in Multibranch Pipeline builds. Contains the name of the branch being built (e.g., `main`, `feature/my-feature`). Not available in a standard single-branch Pipeline job.

**Orphaned Item Strategy**
A Multibranch Pipeline configuration option that determines how long Jenkins retains sub-jobs for branches that no longer exist in the SCM.

---

## Going deeper

**Practice extension — make the Test stage actually test something.** Replace the `echo` placeholder in the Test stage with a real test command for your project. If you have a Java project, `sh 'mvn test'` and a `junit` step to publish results. If you have a Node project, `sh 'npm test'`. Run it, break a test intentionally, and watch the stage turn red. This builds the intuition that stages are where failures surface, not buried in a wall of console text.

**Practice extension — add a `when` condition.** After the Deploy stage is working with its placeholder, add a `when { branch 'main' }` block inside it:

```groovy
stage('Deploy') {
    when {
        branch 'main'
    }
    steps {
        echo 'Would deploy here — only runs on main'
    }
}
```

Push this change to both branches. On `feature/hello-pipeline` the Deploy stage will show as skipped (grey). On `main` it will run. This is a preview of the conditional logic covered fully in Rung 3.

**Read the Jenkins declarative pipeline syntax reference.** The official Jenkins documentation has a complete reference for every keyword in the declarative DSL. Pay attention to `options { }` (timeout, retry, disableConcurrentBuilds), `parameters { }` (build parameters), and the full set of `post` conditions. These all appear in Rung 3.

**Understand Blue Ocean's limitations.** Blue Ocean is a great visual aid for learning but has not received major updates in recent years. Many production teams use the classic UI stage view or export build data to an external dashboard. Be aware that Blue Ocean is a view on top of the pipeline, not a requirement.

**What comes next.** Rung 3 — Stages, Steps, Agents, and Pipeline Lifecycle — takes the Jenkinsfile you just wrote and turns it into something that genuinely resembles a production pipeline. You will add conditional stage execution with `when`, declarative parameters so humans can pass inputs to builds, environment variable scoping, and the full `post` lifecycle for guaranteed cleanup and notification regardless of how the pipeline exits. By the end of Rung 3 your pipeline will handle real branching strategies and leave behind proper evidence — test reports, artifacts, and notifications — rather than just console output.
