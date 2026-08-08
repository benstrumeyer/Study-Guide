# Parallelism, Throughput, and Pipeline Performance
> **Make time work for you, not against you**: fan work out across agents deliberately so wall-clock shrinks while capacity stays predictable.

**Tier:** Advanced  ·  **Lesson handle:** Convert a serial test stage into a parallel/matrix fan-out across several shards or platform axes with `failFast`, use `stash`/`unstash` to share the build output to each parallel branch, measure wall-clock before and after, and explain the executor-capacity ceiling that limits further speedup.

---

## Intuition

Picture a commercial kitchen plating a twelve-course tasting menu for a full dining room. If one chef does everything — searing, sauce, garnish, dessert, one plate at a time — guests wait hours. The moment the head chef splits the brigade into stations, each working a different course simultaneously, throughput multiplies. But there is a hard ceiling: adding a thirteenth station does nothing if the kitchen only has twelve burners. The food can only move as fast as the slowest bottleneck the brigade cannot parallelize around.

Jenkins pipelines follow exactly the same physics. A serial pipeline is a single chef. Every stage must finish before the next begins, so wall-clock equals the sum of all stage durations. A parallel pipeline is the brigade: stages that do not depend on each other run simultaneously on separate agents, and wall-clock collapses toward the duration of the *longest* branch — not the sum. But the number of executors is the number of burners. If you fan out to eight branches and your fleet only has five free executors, three branches queue until a burner opens, and you regain only as much speed as your spare capacity allows.

Understanding that trade-off — fan-out speed versus executor-fleet cost — is the whole lesson. Everything else (the syntax, the stash, the matrix, the lock) is mechanics in service of that one decision.

---

## What's actually happening

### The pipeline execution model

When the Jenkins controller evaluates a Declarative pipeline it compiles it into an internal directed acyclic graph (DAG) of "flow nodes." Each `stage` is a node; the `parallel` step inserts a fork node that spawns multiple simultaneous branches, rejoining at a barrier node when all branches complete (or when `failFast` aborts remaining branches on the first failure).

Every branch that declares `agent { label '...' }` inside a `parallel` block requests an executor from the matching agent. If the executor is available immediately, the branch starts at once. If not, the branch sits in the build queue until one frees up. This queuing is invisible to the pipeline author unless they look at the executor/queue view on the controller — a common source of confusion when "we added parallel and it didn't get faster."

### Stash and unstash

Parallel branches typically run on *different* agents. The Jenkins workspace is local to each agent node, not shared. If you compile on one agent and want to test on six others, you need an explicit artifact-passing mechanism. Jenkins provides two complementary tools:

- **`stash`**: zips a file glob from the current workspace and uploads it to the controller's temporary stash store (inside `JENKINS_HOME`). The stash lives for the duration of the build and is garbage-collected when the build completes.
- **`unstash`**: downloads and unpacks a named stash into the current agent's workspace.

Stash is not a release artifact store — it is a short-lived handoff mechanism between pipeline stages. For large binaries or long-lived artifacts, you should push to a proper artifact repository (Nexus, Artifactory, S3) and pull explicitly. That said, stash is the right tool for the "compile once, test many" pattern in a single build run.

```mermaid
sequenceDiagram
    participant BuildAgent as Agent - Build
    participant Controller
    participant Shard1 as Agent - Shard 1
    participant Shard2 as Agent - Shard 2

    BuildAgent->>BuildAgent: compile output
    BuildAgent->>Controller: stash build-output
    Controller-->>BuildAgent: stash stored

    par Shard 1
        Shard1->>Controller: unstash build-output
        Controller-->>Shard1: build-output files
        Shard1->>Shard1: run test shard 1
    and Shard 2
        Shard2->>Controller: unstash build-output
        Controller-->>Shard2: build-output files
        Shard2->>Shard2: run test shard 2
    end
```
*The controller is the relay — each parallel branch pulls the same stash into its own, otherwise-empty workspace.*

### The `parallel` step

Inside a `stage`, the `parallel` step accepts a map of branch names to closures. All branches start concurrently (subject to executor availability). The stage does not complete until every branch completes or until `failFast: true` triggers an abort.

```groovy
parallel(
    'branch-a': { /* ... */ },
    'branch-b': { /* ... */ },
    failFast: true
)
```

`failFast` is a key operational decision: set it when the failure of any one branch makes the remaining branches pointless (e.g., the same binary on a different platform). Omit it when branches are independent enough that you want all results even if some fail (e.g., optional compatibility tests).

### The `matrix` directive

`matrix` is Declarative syntax sugar built on top of `parallel`. Instead of writing eight `parallel` branches by hand, you declare the axes and Jenkins generates every combination:

```groovy
matrix {
    axes {
        axis {
            name 'PLATFORM'
            values 'linux', 'windows', 'macos'
        }
        axis {
            name 'JAVA_VERSION'
            values '17', '21'
        }
    }
    stages { /* ... */ }
}
```

This produces six cells automatically. You can prune combinations you do not need with an `excludes` block. Matrix cells share the same `stages` definition but each runs in its own context with its own `PLATFORM` and `JAVA_VERSION` environment variables injected.

### Executor and queue capacity

The Jenkins controller keeps a global executor pool across all connected agents. Each agent has a configured number of executors (typically one or two per CPU core, verified by testing your workload). The build queue is the waiting room for work that has no free executor yet.

The throughput ceiling is:

```
max simultaneous branches = total free executors matching the required label
```

If you design a ten-branch fan-out but only have six matching executors, four branches queue. Real wall-clock improvement is:

```
serial duration: sum(all stage times)
ideal parallel: max(branch times)
real parallel:  max(branch times) + queue_wait(branches that had to wait)
```

Queue wait is the gap between design and reality. Measuring it means looking at the "Timing" or "Stage View" display in the Jenkins UI, or emitting timestamps in your pipeline and diffing them.

### Throttling and locking contended resources

Some resources cannot be shared — a shared test database, a hardware device, a license server with a fixed seat count. The **Throttle Concurrent Builds** plugin and the **Lockable Resources** plugin address these:

- **Throttle**: caps how many builds of a job (or across a category of jobs) may run simultaneously.
- **Lock**: acquires a named mutual-exclusion lock before a stage begins; other builds queue until the lock is released. This is the `lock` step from the Lockable Resources plugin.

These deliberately *reduce* parallelism in specific spots to protect a contended resource. Use them surgically — a lock around an entire pipeline is just a serial pipeline with extra ceremony.

### Caching

Agents do not share workspace state between builds by default. Re-downloading dependencies on every build adds minutes that compound across a high-frequency pipeline. Common strategies:

- **Agent-local cache**: store `~/.m2`, `node_modules`, or equivalent in a directory outside the workspace (configured via tool install paths or explicit environment variables). Works well when builds hit the same agent repeatedly.
- **Shared NFS/SMB cache volume**: mount a network share all agents read from. Reduces download time at the cost of network I/O and cache-invalidation complexity.
- **Artifact repository as cache**: push built dependencies to Nexus/Artifactory once; pull on subsequent builds. Most robust; adds infrastructure.
- **stash for intra-build reuse**: already covered above.

For the lesson's hands-on exercise, agent-local cache is sufficient. Caching strategy choice is an operational decision that depends on your agent fleet topology, which you set up in L04.

---

## The workflow (copy this)

These steps transform a serial "compile then test" pipeline into a compile-once, test-in-parallel fan-out. Work through them in order.

**Prerequisites:** You have a Jenkinsfile in a repo, a Jenkins controller, and at least two agent executors with the label `linux` (more is better for observing parallelism).

### Step 1 — Establish a serial baseline

Before you parallelize anything, record the ground truth.

1. Ensure your Jenkinsfile has a single `Test` stage that runs all tests serially. If you do not have a real test suite, create a placeholder that sleeps for a predictable duration (e.g., `sh 'sleep 30'`) to simulate work.
2. Trigger a build and note the wall-clock time from the Stage View. Write it down. This is your **serial baseline**.
3. Commit this baseline Jenkinsfile with a comment marking it as the pre-parallelization version.

### Step 2 — Compile once and stash the output

Wrap your compile step in its own stage and stash the result so test branches can reuse it without recompiling.

```groovy
stage('Build') {
    agent { label 'linux' }
    steps {
        sh './gradlew assemble'           // or mvn package -DskipTests, npm run build, etc.
        stash name: 'build-output', includes: 'build/libs/**,build/classes/**'
    }
}
```

Key decisions:
- The `includes` glob must cover everything the test stage needs and nothing it does not. Over-stashing sends unnecessary bytes to the controller.
- Name the stash something stable and descriptive. The name is the key used by every `unstash` call that follows.

### Step 3 — Split your test suite into shards (or axes)

Decide how to divide work. Two common patterns:

**Option A — Shards by test filter:** Split tests by package, module, or a test-count heuristic. Most test frameworks support a filter flag (e.g., `--tests "com.example.a.*"`, `pytest tests/module_a/`, `jest --testPathPattern=auth`). Create three or four non-overlapping filters that together cover the full suite.

**Option B — Platform/version matrix:** Run the same suite on different OS labels or runtime versions. This is more meaningful when portability is a concern (cross-platform library, multi-JDK support).

For this exercise, use Option A with four shards. Write them down as filter strings before touching the Jenkinsfile.

### Step 4 — Replace the serial Test stage with a parallel fan-out

```groovy
stage('Test') {
    parallel {
        stage('Shard 1') {
            agent { label 'linux' }
            steps {
                unstash 'build-output'
                sh './gradlew test --tests "com.example.a.*"'
            }
            post {
                always {
                    junit 'build/test-results/**/*.xml'
                }
            }
        }
        stage('Shard 2') {
            agent { label 'linux' }
            steps {
                unstash 'build-output'
                sh './gradlew test --tests "com.example.b.*"'
            }
            post {
                always {
                    junit 'build/test-results/**/*.xml'
                }
            }
        }
        stage('Shard 3') {
            agent { label 'linux' }
            steps {
                unstash 'build-output'
                sh './gradlew test --tests "com.example.c.*"'
            }
            post {
                always {
                    junit 'build/test-results/**/*.xml'
                }
            }
        }
        stage('Shard 4') {
            agent { label 'linux' }
            steps {
                unstash 'build-output'
                sh './gradlew test --tests "com.example.d.*"'
            }
            post {
                always {
                    junit 'build/test-results/**/*.xml'
                }
            }
        }
    }
}
```

Notice:
- Each shard calls `unstash` before running tests. The build output arrives from the controller into the fresh agent workspace.
- Each shard publishes its own JUnit results via `post { always { ... } }`. If you skip this, a branch failure swallows test evidence.
- No `failFast` yet — you want all shard results for the first measurement.

### Step 5 — Measure wall-clock and compare

1. Trigger a build. Watch the Stage View — you should see all four Test shards appear side by side.
2. Record the wall-clock for the Test stage in this build. Compare it to the serial baseline.
3. Check the "Timing" graph if your Jenkins has the Pipeline Stage View plugin. Note where shards started and where they finished.

If the shards finished nearly simultaneously and you see speedup close to 4x, your executors were ready and waiting — ideal conditions. If speedup was less, check the build queue view to see whether shards had to wait for a free executor. That queue wait is the gap the executor ceiling caused.

### Step 6 — Add failFast

Add `failFast true` inside the `parallel` block (Declarative syntax places it as a property of the `parallel` directive):

```groovy
stage('Test') {
    failFast true
    parallel {
        // ... same shard stages as above
    }
}
```

Now trigger a build where one shard fails (temporarily break a test in one package). Observe that Jenkins aborts the remaining running shards rather than waiting for them to finish. This behavior is correct when a failure in any shard makes the overall result a failure regardless — you recover compute capacity sooner. Remove the intentional break and restore the tests.

### Step 7 — Refactor to matrix (optional but instructive)

If your use case is platform-axis fan-out, replace the hand-written parallel block with a `matrix`:

```groovy
stage('Cross-Platform Test') {
    matrix {
        axes {
            axis {
                name 'OS'
                values 'linux', 'windows'
            }
            axis {
                name 'JDK'
                values '17', '21'
            }
        }
        agent { label "${OS}" }
        stages {
            stage('Test') {
                steps {
                    unstash 'build-output'
                    sh "./gradlew test -Djava.version=${JDK}"
                }
                post {
                    always { junit 'build/test-results/**/*.xml' }
                }
            }
        }
    }
}
```

This generates four cells: linux/17, linux/21, windows/17, windows/21. Adjust agent labels and test invocation to match your real fleet and build tool.

### Step 8 — Reason about the executor ceiling

Count your available executors with the label `linux` (or whatever label your shards use). Go to **Manage Jenkins → Nodes** and look at the executor count per node, then cross-reference with how many executors the Stage View showed running simultaneously.

If you have four shards and four executors:
- Ideal: all four start immediately, wall-clock = longest shard.
- Reality: often very close to ideal if no other builds compete.

If you have four shards and two executors:
- Two shards start; two queue.
- When a running shard finishes, a queued shard starts.
- Wall-clock = approximately `2 * longest_shard` in the worst case.

This is Amdahl's Law applied to CI: the speedup from parallelism is bounded by the resources available to execute the parallel work. Doubling shard count on a fixed fleet eventually yields diminishing returns, and at some point the queue wait erases the parallel benefit entirely.

Write a short comment in your Jenkinsfile (or a pipeline description) documenting the executor count you measured, the shard count you chose, and the resulting wall-clock. This makes the capacity decision visible to future maintainers rather than buried in institutional memory.

---

## Produce the artifact

Here is a complete Jenkinsfile skeleton for a compile-once, four-shard test fan-out. Fill in the placeholders marked with `# TODO`.

```groovy
// Jenkinsfile — parallel test shards with failFast
// Serial baseline recorded: <TODO: insert measured duration>
// Executor count at time of tuning: <TODO: insert count>
// Target wall-clock after parallelism: <TODO: insert estimate>

pipeline {
    agent none   // Each stage declares its own agent

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    stages {

        stage('Build') {
            agent { label 'linux' }
            steps {
                // TODO: replace with your actual build command
                sh './gradlew assemble'
                stash name: 'build-output',
                      includes: 'build/libs/**,build/classes/**'
            }
        }

        stage('Test') {
            failFast true
            parallel {

                stage('Shard — Package A') {
                    agent { label 'linux' }
                    steps {
                        unstash 'build-output'
                        // TODO: replace filter with your real package or module
                        sh './gradlew test --tests "com.example.a.*"'
                    }
                    post {
                        always {
                            junit allowEmptyResults: true,
                                  testResults: 'build/test-results/**/*.xml'
                        }
                    }
                }

                stage('Shard — Package B') {
                    agent { label 'linux' }
                    steps {
                        unstash 'build-output'
                        sh './gradlew test --tests "com.example.b.*"'
                    }
                    post {
                        always {
                            junit allowEmptyResults: true,
                                  testResults: 'build/test-results/**/*.xml'
                        }
                    }
                }

                stage('Shard — Package C') {
                    agent { label 'linux' }
                    steps {
                        unstash 'build-output'
                        sh './gradlew test --tests "com.example.c.*"'
                    }
                    post {
                        always {
                            junit allowEmptyResults: true,
                                  testResults: 'build/test-results/**/*.xml'
                        }
                    }
                }

                stage('Shard — Package D') {
                    agent { label 'linux' }
                    steps {
                        unstash 'build-output'
                        sh './gradlew test --tests "com.example.d.*"'
                    }
                    post {
                        always {
                            junit allowEmptyResults: true,
                                  testResults: 'build/test-results/**/*.xml'
                        }
                    }
                }

            }
        }

        stage('Publish Results') {
            agent { label 'linux' }
            steps {
                // TODO: aggregate test reports, push to artifact store, notify
                echo 'All shards complete — aggregating'
            }
        }

    }

    post {
        failure {
            echo 'Build failed — check Stage View for the failing shard'
        }
    }
}
```

**Matrix variant** — if your scenario is platform axes rather than test shards, replace the `Test` stage with:

```groovy
stage('Cross-Platform Test') {
    matrix {
        axes {
            axis {
                name 'OS'
                values 'linux', 'windows'   // TODO: adjust to your labels
            }
            axis {
                name 'RUNTIME'
                values '17', '21'           // TODO: adjust to your runtimes
            }
        }
        excludes {
            // TODO: add any combinations you want to skip, e.g.:
            // exclude { axis { name 'OS'; values 'windows' }
            //           axis { name 'RUNTIME'; values '17' } }
        }
        agent { label "${OS}" }
        stages {
            stage('Test') {
                steps {
                    unstash 'build-output'
                    sh "./gradlew test"
                }
                post {
                    always {
                        junit allowEmptyResults: true,
                              testResults: 'build/test-results/**/*.xml'
                    }
                }
            }
        }
    }
}
```

---

## Pitfalls

### Pitfall 1 — Parallelizing before measuring

**Mistake:** Splitting into parallel shards without recording the serial baseline first, then being unable to quantify the improvement (or realizing there was none because tests already ran fast).

**Fix:** Always measure the serial wall-clock first. If the serial run takes four minutes, four shards on four executors will not get you below roughly one minute plus overhead. If it takes thirty seconds, parallelism adds overhead without benefit.

### Pitfall 2 — Stashing too much

**Mistake:** Using `includes: '**'` in a `stash` call. This zips the entire workspace — node_modules, `.git`, all downloaded dependencies — and uploads it to the controller. On a large project this can be hundreds of megabytes, saturating the controller's disk I/O and actually *slowing* the pipeline.

**Fix:** Be explicit about what the test stage actually needs. Stash only compiled class files, test resources, and the test runner. Use `excludes` to suppress large directories:

```groovy
stash name: 'build-output',
      includes: 'build/libs/**,build/classes/**',
      excludes: 'build/tmp/**'
```

### Pitfall 3 — Forgetting `post { always { junit ... } }` in each branch

**Mistake:** Putting the JUnit publisher only in the top-level `post` block or in a separate stage after `parallel`. When a branch fails midway, the XML files exist on that agent's workspace but are never collected. You get a failed build with no test evidence.

**Fix:** Publish test results inside each parallel branch's own `post { always { ... } }`. This runs even when the branch step fails. The controller merges all JUnit XML results from all branches into a single test report.

### Pitfall 4 — Assuming parallel always means faster

**Mistake:** Adding four shards on a two-executor fleet and being puzzled that wall-clock only improved modestly.

**Fix:** Go to **Manage Jenkins → Nodes** and count available executors matching your label. Then look at the build queue during the run. If you see queue wait, you are executor-bound. Either add more executors (scale out the agent fleet) or reduce the shard count to match available capacity. There is no point having more shards than free executors.

### Pitfall 5 — Using failFast when branches produce independent value

**Mistake:** Setting `failFast true` on a matrix that tests optional compatibility targets (e.g., older Java LTS versions that are not blocking for release). One optional target fails and aborts the other six, including the primary targets you care about.

**Fix:** Use `failFast` only when all branches serve the same gate. For mixed mandatory/optional tests, split them into two `parallel` blocks: one with `failFast true` for mandatory, one without for optional.

### Pitfall 6 — Locking the wrong scope

**Mistake:** Wrapping an entire parallel stage in a single `lock` step because one shared resource is accessed inside one of the branches. This serializes the entire fan-out instead of just the one critical section.

**Fix:** Move the `lock` step inside the specific step that accesses the contended resource:

```groovy
stage('Integration Test') {
    agent { label 'linux' }
    steps {
        unstash 'build-output'
        sh './gradlew unitTest'    // safe to run freely
        lock('shared-test-db') {
            sh './gradlew integrationTest'  // only this step is serialized
        }
    }
}
```

### Pitfall 7 — Not cleaning up workspaces between builds

**Mistake:** Relying on agent workspace state from a previous build. Stale compiled output, leftover test fixtures, or cached artifacts from a different branch can cause intermittent test failures that are extremely hard to reproduce.

**Fix:** Add a `cleanWs()` step (from the Workspace Cleanup plugin) either at the start of each branch's steps or in a `post { always { cleanWs() } }` block. Alternatively, use the `deleteDir()` built-in. Accept the small cost of clean workspaces for the large benefit of deterministic builds.

### Pitfall 8 — Treating stash as an artifact store

**Mistake:** Stashing build output and then trying to `unstash` it in a *different* build or pipeline. Stashes are scoped to a single build run. They do not persist across builds.

**Fix:** For cross-build artifact sharing, push to a proper artifact repository (Nexus, Artifactory, an S3 bucket, or a package registry) and pull explicitly. Use stash only for within-build handoffs between stages.

---

## Terms used

**parallel step**
A Jenkins Pipeline step that accepts a map of branch names to closures and executes all of them concurrently. The enclosing stage waits at a barrier until all branches complete (or until failFast triggers).

**matrix directive**
Declarative Pipeline syntax that auto-generates a set of parallel stages from a combinatorial cross-product of named axes and values. Each generated cell runs the same nested `stages` block with axis values injected as environment variables.

**failFast**
A property of `parallel` and `matrix` that causes Jenkins to abort all still-running branches as soon as any one branch fails. Useful when the overall result is determined by any branch failing, and you want to recover compute capacity quickly.

**stash**
A Pipeline step that archives a file glob from the current workspace into temporary storage on the Jenkins controller, keyed by a name. Survives for the duration of the build run only.

**unstash**
A Pipeline step that retrieves a previously stashed file set by name and unpacks it into the current agent's workspace.

**executor**
A single unit of build capacity on an agent node. One executor runs one build step at a time. An agent node typically has one executor per CPU core (verify with your workload).

**build queue**
The waiting room where Pipeline branches (and full builds) sit when no executor matching their required label is currently free. Queue wait time is the primary gap between theoretical parallel speedup and actual measured speedup.

**Amdahl's Law (in CI context)**
The principle that speedup from parallelism is bounded by available parallel resources. In Jenkins terms: you cannot run more simultaneous branches than you have free executors, and the fraction of work that must remain serial (compilation, artifact publish) caps the maximum speedup regardless of how many test shards you add.

**lock step**
A step from the Lockable Resources plugin that acquires a named mutual-exclusion lock. Other builds that request the same lock queue until the current holder releases it. Used to serialize access to contended shared resources (test databases, hardware, license seats).

**Throttle Concurrent Builds**
A Jenkins plugin that caps the number of simultaneous executions of a job or a named throttle category. Prevents resource saturation without requiring explicit lock steps on every consumer.

**Stage View**
The Jenkins UI panel that renders each stage as a column across recent builds, showing timing and status. The primary tool for eyeballing where time is spent and whether parallel branches are actually running concurrently.

**matrix cell**
One specific combination of axis values in a `matrix` block. Each cell is an independent parallel branch with its own executor allocation, workspace, and result.

**excludes block**
A `matrix` sub-directive that prunes specific axis-value combinations from the generated cell set. Used to remove known-invalid or unnecessary platform combinations without enumerating every combination by hand.

**cleanWs()**
A step from the Workspace Cleanup plugin that deletes the entire current agent workspace. Used to ensure builds start from a clean state and do not inherit stale artifacts from previous runs.

---

## Going deeper

You have now seen the full fan-out pattern: compile once, stash, parallel/matrix with failFast, unstash on each branch, publish evidence per branch, and reason about the executor ceiling. The logical next question is: what happens when the pipeline infra itself becomes the bottleneck?

**Study next:**

- **Pipeline Stage View and Timing graphs** — learn to read the timing waterfall Jenkins generates. It shows executor wait visually and makes the queue ceiling concrete rather than abstract.
- **Throttle Concurrent Builds plugin** — when multiple pipelines compete for the same agent label, per-job throttle categories let you share capacity fairly without locking contended resources.
- **Lockable Resources plugin** — for hardware or DB fixtures your integration tests share, `lock` is the safe alternative to hoping tests do not stomp each other.
- **Jenkins Configuration as Code (JCasC)** — you set executor counts per node by hand today; JCasC lets you codify that and reproduce it. This matters when you are provisioning ephemeral cloud agents whose executor count must be consistent.
- **Kubernetes and ephemeral agents** — the logical next step past a fixed fleet: the agent pod spins up for exactly one build and terminates, making executor capacity elastic rather than a fixed ceiling. This is the topic that L09 (security and day-2 ops) and L10 (architecting at scale) build toward.

**Bridge to L09:** Once your pipeline is fast and well-structured, it becomes a valuable target — for attackers, for configuration drift, and for the single point of failure that an unmanaged Jenkins instance represents. L09 confronts that reality: hardening auth, containing plugin risk, and proving you can restore the controller after total loss.
