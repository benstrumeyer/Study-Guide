# What Jenkins Is and the Build Loop

> **The automation server mental model**: Jenkins is a long-lived server that watches for code changes, runs repeatable commands in response, and preserves every result on disk — not magic in the cloud, but a process you own and operate.

**Tier:** Beginner  ·  **Lesson handle:** Stand up a local Jenkins instance, create a Freestyle job that checks out a Git repo and runs a build/test command, trigger it, and read the console log to explain exactly what ran, where the workspace lived, and why the build went green or red.

---

## Intuition

Imagine you hired an extremely disciplined lab assistant. Every time a scientist drops a new sample into the inbox tray, the assistant: picks it up, runs it through the same protocol — always, without shortcuts — records every step in a lab notebook, and files the notebook under a sequential run number. The assistant never forgets a step. The assistant never argues that "it worked on my bench." The notebook is always there for anyone to audit.

Jenkins is that lab assistant for software. The "samples" are commits or pull requests. The "protocol" is a sequence of shell commands — compile, test, package, lint, whatever your project needs. The "lab notebook" is the console log. The "run number" is the build number.

The critical thing the analogy captures is **continuity**. The lab assistant is always at the bench. They don't spawn into existence when a sample arrives and vanish when it's done. They have a desk, a filing cabinet, a long memory. Jenkins is the same: it is a server process running continuously. Its memory — every job definition, every build history, every credential — lives in a directory on disk called `JENKINS_HOME`. If you lose `JENKINS_HOME`, you lose Jenkins. If you back up `JENKINS_HOME`, you can restore Jenkins to another machine in minutes.

That "state on disk, not in the cloud" fact is the single most important thing to internalize at this rung. Cloud CI products (GitHub Actions, CircleCI, etc.) hide this from you. With Jenkins, you see it immediately: files in a directory, organized predictably, readable by humans.

---

## What's Actually Happening

### The Jenkins server process

Jenkins runs as a Java web application — a `.war` file — inside a servlet container (usually Jetty, bundled with it). When you start Jenkins, you get an HTTP server typically listening on port 8080. Every interaction — the dashboard you click, the API a webhook hits, the agent that phones home — goes through this HTTP interface.

The process is stateful. It holds in memory:

- The list of configured jobs and their parameters
- The build queue (builds waiting for an executor)
- The set of available executors (slots for running builds)
- Plugin state and extension points

All of that in-memory state is periodically (and on change) serialized to XML files under `JENKINS_HOME`. The process trusts `JENKINS_HOME` as ground truth: if you restart Jenkins, it reads `JENKINS_HOME` and reconstructs its state from the files.

### JENKINS_HOME layout

When Jenkins first starts, it creates a directory structure under `JENKINS_HOME`. The paths that matter most to you right now:

```
JENKINS_HOME/
  jobs/                    # One subdirectory per job/project
    my-first-job/
      config.xml           # The job's full configuration
      builds/              # One subdirectory per build run
        1/
          log              # The console log for build #1
          build.xml        # Metadata: result, duration, start time
        2/
          log
          build.xml
        ...
  workspace/               # Where source code is checked out during builds
    my-first-job/          # The working directory for that job's builds
  plugins/                 # Installed plugins (.jpi files)
  secrets/                 # Encrypted credentials
  users/                   # User accounts
  nodes/                   # Agent node configurations
```

You don't need to memorize this. You do need to internalize the structure: **jobs have config, builds have logs, and it's all just files**. When something goes wrong, you can literally open the `log` file in a text editor. When you want to understand what a job was configured to do three months ago, you can read `config.xml` or diff it in git if you're storing config in source control (which is exactly what later rungs teach you to do with Jenkinsfile).

```xml
<build>
  <number>2</number>
  <result>FAILURE</result>
  <duration>4231</duration>
  <startTime>1733600000000</startTime>
</build>
```
*A trimmed `build.xml` — the metadata Jenkins keeps alongside each build's console `log`.*

### Jobs and projects

Jenkins uses "job" and "project" interchangeably in the UI (you'll see both). A job is a named, persistent configuration that tells Jenkins:

- Where to get source code (the SCM configuration)
- What to do with it (build steps)
- When to run (triggers)
- What to do with the results (post-build actions: archive artifacts, send notifications, etc.)

Job types matter. The two you'll encounter immediately:

**Freestyle project** — The original Jenkins job type. You configure everything through web forms: checkboxes, text fields, dropdown menus. Straightforward to understand. The configuration lives only in `config.xml` on the Jenkins server — not in your repository. This is the type you'll use in this lesson's hands-on section.

**Pipeline** — Introduced later in Jenkins history, and the subject of L02. The entire build definition lives in a file called `Jenkinsfile` committed to your repository alongside your code. This is the correct way to work in modern Jenkins. You learn Freestyle first because it exposes the underlying mechanics without the pipeline abstraction layer in the way.

### Build numbers and build lifecycle

Every time a job runs, Jenkins assigns it a sequential build number starting at 1. Build #1 is the first run, build #2 is the second, and so on. This number never resets (unless you deliberately delete build history). It is the stable identifier for that particular execution of that particular job.

A build transitions through states:

1. **Queued** — The trigger fired (you clicked "Build Now," a webhook arrived, a schedule fired). The build is waiting for a free executor.
2. **Running** — An executor picked up the build. Jenkins checked out the code, is running your commands.
3. **Finished** — The build completed with a result:
   - **SUCCESS** (green ball) — All steps exited with code 0.
   - **FAILURE** (red ball) — At least one step exited non-zero, or Jenkins itself encountered an error.
   - **UNSTABLE** (yellow ball) — Steps completed but post-build checks flagged something (e.g., test failures recorded by a plugin, but the build step itself didn't fail).
   - **ABORTED** (grey ball) — A human or a timeout stopped it.

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Running: executor becomes free
    Running --> SUCCESS: all steps exit 0
    Running --> FAILURE: a step exits non-zero
    Running --> UNSTABLE: post-build checks flag an issue
    Running --> ABORTED: human or timeout stops it
    SUCCESS --> [*]
    FAILURE --> [*]
    UNSTABLE --> [*]
    ABORTED --> [*]
```
*A build occupies exactly one of these states at a time — the ball color on the dashboard is a snapshot of this lifecycle.*

The ball icon color (or, in modern Jenkins, a weather metaphor) is the job's health indicator on the dashboard. A string of recent red builds is a thunderstorm. A string of greens is sunshine.

### The workspace

When a build starts, Jenkins needs somewhere on disk to put the source code. That location is called the **workspace**. For a Freestyle job, the default workspace is `JENKINS_HOME/workspace/<job-name>/`. (For agent-based builds, it's a directory on the agent machine — more on that in L04.)

The workspace persists between builds by default. Jenkins checks out fresh source code into it each build (either a full clone or a pull, depending on configuration). This means if your build leaves behind temporary files — a compiled binary, a generated report — they'll still be there on the next run unless you clean up explicitly. This is a common source of subtle bugs: build #5 passes because it's using a compiled artifact that build #4 happened to produce, even though the source for that artifact changed. The fix is either a "clean before checkout" option or a `clean` step in your build script. Keep this in mind now; you'll feel it later.

### Build triggers

A trigger is what causes a build to start. Jenkins supports several:

**Manual trigger** — You click "Build Now" in the UI (or call the API). The simplest trigger. Always available. Useful for one-off runs, testing configuration, or re-running a failed build.

**SCM polling** — Jenkins periodically asks your version control system "has anything changed since the last time I checked?" On a cron-like schedule (e.g., every 5 minutes), it compares the latest commit hash to what it last built. If different, it queues a build. This works but is wasteful: Jenkins is making outbound requests on a timer whether or not anything changed.

**Webhook / push trigger** — Your version control host (GitHub, GitLab, Bitbucket) is configured to send an HTTP POST to Jenkins the moment a push happens. Jenkins receives the event and immediately queues a build. No polling delay, no wasted requests. This is the preferred approach in real environments, though it requires Jenkins to be network-reachable from the VCS host.

**Scheduled trigger** — A cron expression causes a build to run at a fixed time, regardless of whether code changed. Used for nightly builds, scheduled reports, maintenance jobs.

**Upstream trigger** — Job B is configured to run automatically whenever Job A completes successfully. Useful for chaining (build, then deploy, then smoke test as separate jobs).

For this lesson you'll use manual triggering. The other trigger types are demonstrated after you have a working job.

### The console log

The console log is a real-time, append-only stream of everything that happened during a build: Jenkins internal messages (what it's doing, where it's checking out to), the stdout and stderr of every command it ran, and a final result line. It is the primary debugging tool. Read it top to bottom when a build fails. The last non-blank line before the "Finished: FAILURE" marker almost always tells you what broke.

Jenkins streams the log to the browser in near-real time while the build runs. After the build, the log is persisted to `JENKINS_HOME/jobs/<name>/builds/<number>/log`. You can download the raw log, search it, or reference it in a bug report.

---

## The Workflow (copy this)

This procedure stands up a local Jenkins instance using Docker, creates a Freestyle job against a public Git repository, triggers a build, and reads the console output. Verify each step before moving on.

### Prerequisites

- Docker installed and running (verify: `docker info` exits cleanly)
- A terminal / shell
- A browser
- A Git repository URL that Jenkins can reach — a public GitHub repo works fine. If you don't have one handy, use any small public project (a simple Node or Python project is easiest to demonstrate).

### Step 1 — Pull and start Jenkins

```bash
docker run \
  --name jenkins-local \
  --detach \
  --publish 8080:8080 \
  --publish 50000:50000 \
  --volume jenkins-home:/var/jenkins_home \
  jenkins/jenkins:lts
```

What each flag does:

- `--name jenkins-local` — gives the container a stable name so you can refer to it later
- `--detach` — runs in the background
- `--publish 8080:8080` — maps the container's Jenkins web UI to your machine's port 8080
- `--publish 50000:50000` — maps the agent JNLP port (you won't use it yet, but it's conventional to include it)
- `--volume jenkins-home:/var/jenkins_home` — stores `JENKINS_HOME` in a named Docker volume, so data survives container restarts
- `jenkins/jenkins:lts` — the official Jenkins Long-Term Support image. Always use `lts` for anything you care about; the `latest` tag tracks the weekly release stream and can contain regressions. Verify the current LTS version on the Jenkins download page before using in production.

Wait about 30 seconds, then check the container is running:

```bash
docker logs jenkins-local 2>&1 | tail -30
```

You're looking for a line that says the instance is ready and contains the initial admin password. Copy that password — it's a long hex string.

### Step 2 — Complete the setup wizard

Open `http://localhost:8080` in your browser.

1. Paste the initial admin password.
2. Click "Install suggested plugins." Wait for the installation to complete (a minute or two depending on your connection).
3. Create the first admin user when prompted. Use something memorable — this is a local dev instance, so password strength doesn't matter.
4. Accept the default Jenkins URL (`http://localhost:8080/`).
5. Click "Start using Jenkins."

You are now looking at the Jenkins dashboard. It is empty — no jobs yet.

### Step 3 — Explore the dashboard before touching anything

Before creating a job, spend two minutes clicking around to build spatial memory:

- **Manage Jenkins** (left sidebar or top menu) — this is where you configure the server itself: global settings, plugins, credentials, nodes.
- **Build History** (left sidebar) — a cross-job timeline of recent builds.
- **New Item** — where you create jobs.

Notice the left sidebar also shows "0 builds" in the queue and executor status. Jenkins starts with a small number of executors configured (check your instance — often 2). Each executor can run one build at a time. If you trigger 5 builds simultaneously, 3 will queue. This is the first concrete manifestation of the "server with finite capacity" model.

### Step 4 — Create a Freestyle job

1. Click **New Item**.
2. Enter a name: `hello-jenkins`. Names become part of file paths in `JENKINS_HOME` — avoid spaces and special characters.
3. Select **Freestyle project**.
4. Click **OK**.

You are now on the job configuration page. This is the UI-form equivalent of `config.xml`. Walk through the sections:

**General** — Description, display name, number of builds to keep (important for disk management — set "Discard old builds" and keep the last 10 or so). Leave defaults for now.

**Source Code Management** — Select **Git**. Enter your repository URL in the "Repository URL" field. For a public repo, leave credentials as "None." Set the branch specifier to `*/main` or `*/master` depending on your repo's default branch name. If you don't have a repo handy, use `https://github.com/jenkinsci/jenkins` (the Jenkins source itself — it will take a while to clone but works as a demo).

**Build Triggers** — Leave all unchecked for now. You'll trigger manually.

**Build Environment** — Leave defaults.

**Build Steps** — Click **Add build step** → **Execute shell** (on Linux/macOS containers) or **Execute Windows batch command** (on Windows). Enter:

```bash
echo "=== Build environment ==="
echo "Workspace: $WORKSPACE"
echo "Build number: $BUILD_NUMBER"
echo "Job name: $JOB_NAME"
echo ""
echo "=== Repository contents ==="
ls -la
echo ""
echo "=== Running tests ==="
# Replace this with whatever your repo's test command is
# For a Node project: npm install && npm test
# For a Python project: pip install -r requirements.txt && python -m pytest
# For no real project: just exit 0
echo "No real tests — demonstrating the loop"
exit 0
```

**Post-build Actions** — Leave empty for now.

Click **Save**.

You are back on the job's main page. Notice the URL: `http://localhost:8080/job/hello-jenkins/`. Everything about this job lives at this URL stem. Build #1 will be at `http://localhost:8080/job/hello-jenkins/1/`.

### Step 5 — Trigger the first build

Click **Build Now** in the left sidebar.

Watch the **Build History** section at the bottom left. A progress bar appears for build #1. Click it, or click **#1** when it finishes, to open the build page.

### Step 6 — Read the console log

On the build page, click **Console Output** in the left sidebar.

Read the entire log from top to bottom. You will see sections like:

```
Started by user admin
Running as SYSTEM
Building in workspace /var/jenkins_home/workspace/hello-jenkins
...
Cloning the remote Git repository
Cloning repository https://...
...
=== Build environment ===
Workspace: /var/jenkins_home/workspace/hello-jenkins
Build number: 1
Job name: hello-jenkins
...
Finished: SUCCESS
```

Identify:

1. **Who triggered the build** — "Started by user admin" (manual) or "Started by an SCM change" (poll/webhook).
2. **Where the workspace is** — the absolute path where Jenkins checked out code.
3. **The commands that ran** — your shell script lines, interleaved with their output.
4. **The final result** — "Finished: SUCCESS" or "Finished: FAILURE."

### Step 7 — Inspect JENKINS_HOME on disk

From your terminal, look inside the Docker volume:

```bash
docker exec jenkins-local ls /var/jenkins_home/jobs/hello-jenkins/
docker exec jenkins-local ls /var/jenkins_home/jobs/hello-jenkins/builds/
docker exec jenkins-local cat /var/jenkins_home/jobs/hello-jenkins/builds/1/log
```

The last command prints the raw console log — the same text you read in the browser. This confirms that what you see in the UI is just a rendering of files on disk.

### Step 8 — Trigger a second build and introduce a failure

Go back to the job page. Click **Configure**. Change the shell command's last line from `exit 0` to `exit 1`. Save. Click **Build Now**.

Watch build #2 fail (red ball). Open its console log. The final lines will show your commands executing and then:

```
Build step 'Execute shell' marked build as failure
Finished: FAILURE
```

Change the exit code back to `0`. Build #3 goes green. Now look at the job's main page: you see a build history showing red for #2 and green for #1 and #3. This is the weather metaphor in action. Jenkins is tracking your project's health over time.

### Step 9 — Enable SCM polling (optional but instructive)

Go to **Configure**. Under **Build Triggers**, check **Poll SCM**. Enter the schedule `H/5 * * * *` (poll every 5 minutes with a hash-based offset to spread load). Click Save.

Now make a commit to your repository. Within 5 minutes, Jenkins will detect it and automatically queue a build. The console log will say "Started by an SCM change." This is the basic automated loop — code in, build out — that the rest of the curriculum builds on.

---

## Produce the Artifact

Below is the reference shell build step you should be able to produce and explain line by line. Paste this into your Freestyle job's "Execute shell" build step:

```bash
#!/usr/bin/env bash
set -euo pipefail

# ── Environment diagnostics ─────────────────────────────────────────────────
echo "Build number  : ${BUILD_NUMBER}"
echo "Job name      : ${JOB_NAME}"
echo "Workspace     : ${WORKSPACE}"
echo "Git commit    : ${GIT_COMMIT:-not-set}"
echo "Node hostname : $(hostname)"
echo ""

# ── Source validation ────────────────────────────────────────────────────────
echo "Files at workspace root:"
ls -la "${WORKSPACE}"
echo ""

# ── Build / test ─────────────────────────────────────────────────────────────
# Replace the block below with your actual build commands.
# Examples:
#   Node:   npm ci && npm test
#   Python: pip install -r requirements.txt && pytest
#   Maven:  mvn -B clean verify
#   Make:   make all test

echo "=== Simulated build step ==="
echo "Compiling..."
sleep 1
echo "Running tests..."
sleep 1
echo "All tests passed."

echo ""
echo "=== Build complete ==="
```

What makes this a good reference artifact:

- `set -euo pipefail` — the shell exits immediately on any error (`-e`), treats unset variables as errors (`-u`), and propagates pipeline failures (`-o pipefail`). Without this, a failing command in the middle of the script silently continues and the build shows green.
- Built-in Jenkins environment variables (`BUILD_NUMBER`, `JOB_NAME`, `WORKSPACE`) are documented in Jenkins under **Manage Jenkins → System Information → Environment Variables**. They are always available inside build steps.
- The structure — diagnostics, validation, build — gives you a checklist to verify at each phase of a failing build.

---

## Pitfalls

### The job shows green but nothing actually ran

**Symptom:** Console log is short; your commands aren't in it; build finishes in under a second.

**Cause:** The build step is misconfigured — often the wrong step type (e.g., "Execute Windows batch command" on a Linux container, or vice versa), or the step was accidentally removed.

**Fix:** Open Configure, verify at least one Build Step exists, match the step type to the container OS. On the Jenkins/Jenkins Docker image, you want "Execute shell," not batch.

---

### Git checkout fails with "couldn't find remote ref"

**Symptom:** Console log says `error: pathspec 'refs/remotes/origin/master' did not match any file(s) known to git` or similar.

**Cause:** The Branch Specifier in your job configuration (`*/master`) doesn't match the actual default branch name of the repository (`main`).

**Fix:** In Configure → Source Code Management → Branch Specifier, change to `*/main` or whatever the repo uses. GitHub repositories created after mid-2020 default to `main`.

---

### Build fails because the previous build left junk in the workspace

**Symptom:** Build #1 passes. You change something in your repo. Build #2 fails with errors about stale files, duplicate symbols, or "file already exists."

**Cause:** The workspace is not cleaned between builds. Artifacts from build #1 persist into build #2.

**Fix (immediate):** In Configure → Build Environment, check "Delete workspace before build starts."

**Fix (better long-term):** Have your build script's first step clean its own output directory (`rm -rf dist/ target/ build/` etc.) rather than relying on Jenkins to do it. This makes the cleanup visible and intentional in your script.

---

### The console log shows the password or secret in plaintext

**Symptom:** You hardcoded a password directly in the shell build step. It appears in the console log. Anyone with access to Jenkins (or to `JENKINS_HOME/jobs/.../log`) can read it.

**Cause:** Secrets in build step commands are not masked. Jenkins only masks secrets that are bound through the Credentials system.

**Fix:** Never put secrets in build step commands directly. This is introduced properly in L05. For now, just know it's a real risk and don't do it.

---

### Jenkins dashboard is accessible to everyone without login

**Symptom:** You open `http://localhost:8080` in an incognito window and can see everything without logging in.

**Cause:** The default Jenkins security configuration during setup wizard allows anonymous read access. This is fine for a laptop-only local instance but catastrophic if Jenkins is network-accessible.

**Fix for production:** Manage Jenkins → Configure Global Security → enable "Logged-in users can do anything" and disable anonymous access, or configure a proper authorization strategy. This is covered in depth in L09.

---

### SCM polling never triggers a build despite new commits

**Symptom:** You pushed a commit, waited more than 5 minutes, and no build fired.

**Cause (most common):** The poll schedule syntax is wrong. Jenkins uses a cron-like syntax but with a Jenkins-specific `H` symbol (hash) for distributing load. A typo in the schedule silently disables polling.

**Fix:** Check Manage Jenkins → System Log for polling errors. Click the job's name, then "Git Polling Log" (if visible) to see what Jenkins found. Verify the schedule by hovering over the schedule field — Jenkins shows you the next trigger time.

---

### Build queue grows indefinitely; builds take forever to start

**Symptom:** You trigger several builds and they sit in the queue for a long time.

**Cause:** Jenkins has a finite number of executors. The default is often 2. If 2 builds are already running, a third queues.

**Fix (for local dev):** Manage Jenkins → Configure System → increase the "# of executors" on the built-in node to 4 or so. For production, the real fix is dedicated agent machines, which is L04's subject. Do not run heavy builds on the Jenkins controller in production.

---

## Terms Used

**Jenkins** — An open-source automation server written in Java. It orchestrates build, test, and deployment workflows triggered by code changes or schedules.

**JENKINS_HOME** — The root directory on disk where Jenkins stores all state: job configurations, build histories, plugin files, credentials, user accounts. Backing this directory up is equivalent to backing up Jenkins.

**Job / Project** — A named, persistent configuration that defines what to build, how to build it, and when. The words are synonymous in Jenkins; both appear in the UI.

**Freestyle project** — The original Jenkins job type. Configuration lives entirely in the Jenkins UI (and the corresponding `config.xml`). No code in the repository describes the build.

**Build** — A single execution of a job. Identified by a sequential build number. Has a lifecycle: queued → running → finished (SUCCESS, FAILURE, UNSTABLE, or ABORTED).

**Build number** — A sequential integer assigned to each build run of a job, starting at 1. Stable, never reused within a job.

**Executor** — A slot for running a build. Jenkins can run multiple builds in parallel up to the number of configured executors on the controller (or on each agent).

**Build queue** — The list of builds waiting for a free executor.

**Workspace** — The directory on disk where Jenkins checks out source code and runs build steps for a given job. Persists between builds unless explicitly cleaned.

**Console log** — The complete, ordered record of everything that happened during a build: Jenkins system messages, stdout and stderr of each command, and the final result. Stored at `JENKINS_HOME/jobs/<name>/builds/<number>/log`.

**Build trigger** — The mechanism that causes a build to start: manual, SCM poll, webhook, schedule, or upstream job.

**SCM polling** — A trigger mode where Jenkins periodically checks the version control system for new commits and queues a build if changes are detected.

**Webhook** — An HTTP POST sent by a VCS host (GitHub, GitLab, etc.) to Jenkins the instant a push event occurs. More efficient than polling; requires Jenkins to be network-reachable from the host.

**Controller** — The Jenkins server process itself. Manages configuration, the build queue, and the web UI. Distinct from agents, which run the actual build commands.

**LTS (Long-Term Support)** — A Jenkins release line that receives backported bug and security fixes for an extended period. Preferred over the weekly release line for any instance you operate.

**`set -euo pipefail`** — A bash idiom that makes scripts fail fast: exit on error (`-e`), treat unset variables as errors (`-u`), propagate pipeline failures (`-o pipefail`). Prevents silent failures in build scripts.

---

## Going Deeper

You now have a working mental model of what Jenkins is, how its state lives on disk, what the build loop looks like in practice, and how to read the evidence it produces. Every subsequent lesson adds precision and power to this foundation.

The most important next step is breaking the dependency on the UI for build configuration. Right now, if you delete the Jenkins container and forget to back up `JENKINS_HOME`, your job is gone. If a teammate wants to review your build logic, they have to log into Jenkins to see it. Neither is acceptable in a real team.

**L02 — Your First Jenkinsfile: Pipeline as Code** solves this by moving the build definition out of `config.xml` and into a file called `Jenkinsfile` committed alongside your code. When you finish L02, your build configuration will be version-controlled, diffable in pull requests, and reproducible on any Jenkins instance — the single most impactful habit shift in the whole guide.

Before moving on, make sure you can answer these without looking:

1. Where does Jenkins store a job's console log on disk?
2. What is the difference between a build and a job?
3. What does `exit 1` in a shell build step do to the build result?
4. Why is SCM polling less efficient than a webhook?
5. What would you do first if a build turned red and you had no idea why?
