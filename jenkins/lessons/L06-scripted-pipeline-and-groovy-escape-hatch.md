# Scripted Pipeline and the Groovy Escape Hatch
> **Two syntaxes, one execution model**: Declarative gives you guardrails; scripted gives you the full language — knowing when to cross the line is the skill.

**Tier:** Intermediate  ·  **Lesson handle:** Take a declarative pipeline and introduce a `script {}` block that generates stages dynamically from a list, add a `try/catch/finally` that converts a failure into a clean status, then write a paragraph deciding which parts genuinely needed scripted Groovy and which should have stayed declarative.

---

## Intuition

Picture a professional kitchen. The declarative pipeline is the line-cook station: every tool is in its place, the prep list is laminated to the wall, and the expediter (Jenkins) checks each ticket against a fixed schema before it ever reaches a burner. That rigidity is a feature — a new cook can walk in, read the process, and produce a consistent plate. Mistakes are caught early because the station itself enforces the rules.

The scripted pipeline is the head chef's private notebook. No schema, no expediter. You can invent a new sauce mid-service, loop over whatever mise en place you happen to have, and catch your own mistakes in a `try/catch` block the way you'd catch a falling pan. The freedom is real. So is the risk of producing something nobody else can read or maintain.

The `script {}` block inside a declarative pipeline is a kitchen within the kitchen: a pass-through window where the line cook can hand a ticket directly to the head chef for one unusual item, then go right back to the laminated process for the rest of the meal.

That's the mental model this lesson builds: declarative as your default posture, scripted as the escape hatch you reach for deliberately and with justification, and the `script {}` block as the smallest possible opening between the two worlds.

---

## What's Actually Happening

### Declarative vs. Scripted: Two DSLs, One Runtime

Jenkins pipelines are Groovy programs. Both pipeline syntaxes compile to Groovy bytecode and execute on the same runtime. The difference is purely about structure and what the parser enforces before your code ever runs.

**Declarative pipeline** wraps everything in a `pipeline {}` block. Jenkins pre-validates the structure — every `stage`, every `steps`, every `post` block — against a schema before execution begins. If you write an unknown directive or misplace a block, you get a parse-time error with a clear message, not a cryptic runtime failure after 40 minutes of build time. The trade-off is that you can't use arbitrary Groovy control flow (loops, conditionals, try/catch) directly inside `steps {}` — the schema doesn't allow it.

**Scripted pipeline** drops the outer `pipeline {}` wrapper. You get a blank Groovy script where you call Jenkins DSL steps (`node`, `stage`, `sh`, `checkout`) directly. There is no pre-validation. The entire file is Groovy, so loops, closures, dynamic dispatch, custom classes — all of it is available everywhere. The trade-off is that there's nothing stopping you from writing a 600-line spaghetti script that only its author can debug.

**The `script {}` block** is the bridge. Inside a declarative pipeline's `steps {}`, you can open a `script {}` block and write arbitrary Groovy. Whatever is inside is treated as scripted pipeline syntax. Everything outside is still validated by the declarative schema. This is the escape hatch: use it for the one thing that genuinely needs imperative control, keep everything else declarative.

### CPS Transformation: Why Your Groovy Isn't Quite Groovy

Here's the part most people skip, and it's the source of the most baffling runtime errors.

When Jenkins compiles your pipeline, it applies a transformation called **Continuation-Passing Style (CPS)**. The pipeline doesn't execute top-to-bottom in one call stack the way a normal Groovy script does. Instead, at every step that might block (waiting for a build to finish, waiting for user input, waiting for a shell command), Jenkins checkpoints the pipeline's state to disk. If the Jenkins controller restarts mid-build, the pipeline can resume from where it left off.

That's the feature. The constraint is that for this checkpointing to work, the entire call stack at any pause point must be **serializable** — every object in scope must be able to be written to disk and read back. Standard Java/Groovy objects are usually serializable. Closures, certain collections, and objects from third-party libraries often are not.

This creates a real-world problem. You write perfectly valid Groovy. It works on your laptop. In Jenkins it throws `NotSerializableException` at runtime, sometimes minutes into a build. The code isn't wrong in the Groovy sense; it's wrong in the CPS sense.

### The `@NonCPS` Annotation

The escape hatch within the escape hatch. If you annotate a method with `@NonCPS`, Jenkins will execute it outside the CPS transformation engine — it runs as a plain Groovy method call with no checkpointing. This means:

- It can use non-serializable objects freely.
- It cannot call CPS-transformed steps (like `sh`, `echo`, `checkout`) from inside itself.
- It must return a serializable value to the CPS context that called it.

The pattern is: use `@NonCPS` methods to do Groovy-heavy computation (sorting, filtering, string manipulation with closures), return a plain `List` or `Map`, and let the CPS context use that result to drive Jenkins steps.

### How Stages Actually Appear in the UI

Jenkins builds the stage visualization from the stage names it encounters at runtime, not from static analysis of your Jenkinsfile. This matters for dynamic stage generation: if you compute stage names in a loop at runtime, those stages appear in the Blue Ocean / classic UI just as if you had written them explicitly. The pipeline graph is dynamic, not declared.

---

## The Workflow (Copy This)

**Goal:** Start with a declarative pipeline, add a `script {}` block that generates stages dynamically from a list, add a `try/catch/finally` that converts a test failure into a clean "UNSTABLE" status, then write a justification paragraph about what earned the scripted treatment and what didn't.

**Step 1: Start with a plain declarative baseline.**

Before adding any scripted complexity, make sure you have a working declarative pipeline. This is your control. You'll modify it deliberately, not wholesale rewrite it.

```groovy
pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                sh 'make build'
            }
        }
        stage('Test') {
            steps {
                sh 'make test'
            }
        }
    }
    post {
        always {
            junit 'reports/**/*.xml'
        }
    }
}
```

Commit this. Verify it runs green. Now you have a baseline to diff against.

**Step 2: Identify what genuinely needs dynamic generation.**

Suppose you have a list of deployment targets — `dev`, `staging`, `canary`, `prod` — and the list is expected to grow. Writing four identical stage blocks by hand is repetitive and will drift out of sync over time. This is a legitimate use case for dynamic stage generation.

Write the list as a pipeline parameter or a top-level variable. Keep it in one place.

**Step 3: Add the `script {}` block with a loop.**

Inside a `stage('Deploy')` step block, open `script {}` and generate stages dynamically. Note: in declarative, you cannot nest `stage` inside `steps` directly — you need `parallel` or a `script {}` block. For sequential dynamic stages, the pattern is to move the logic into a scripted section.

A common approach is to keep the outer shell declarative and use `script {}` only for the dynamic generation:

```groovy
stage('Deploy All Environments') {
    steps {
        script {
            def environments = ['dev', 'staging', 'canary', 'prod']
            for (env in environments) {
                stage("Deploy to ${env}") {
                    sh "make deploy TARGET=${env}"
                }
            }
        }
    }
}
```

**Step 4: Add `try/catch/finally` for graceful failure handling.**

Suppose your integration tests are flaky and you want to record failure as `UNSTABLE` rather than `FAILURE` — a warning, not a blocker. This requires catching the exception and setting the build result explicitly.

```groovy
stage('Integration Tests') {
    steps {
        script {
            try {
                sh 'make integration-test'
            } catch (Exception e) {
                currentBuild.result = 'UNSTABLE'
                echo "Integration tests failed: ${e.getMessage()}. Marking as UNSTABLE."
            } finally {
                junit allowEmptyResults: true, testResults: 'reports/integration/**/*.xml'
            }
        }
    }
}
```

The `finally` block runs whether the tests pass or fail, ensuring the JUnit results are always archived.

**Step 5: Extract any helper logic into a `@NonCPS` method if needed.**

If your environment list comes from parsing a file or filtering a collection with closures, extract that to a `@NonCPS` method above the `pipeline {}` block:

```groovy
@NonCPS
def parseEnvironments(String rawConfig) {
    // Groovy string splitting, filtering — non-serializable closures are safe here
    return rawConfig.split('\n').findAll { it.trim() && !it.startsWith('#') }.toList()
}

pipeline {
    // ...
    stage('Deploy All Environments') {
        steps {
            script {
                def environments = parseEnvironments(readFile('deploy/targets.conf'))
                for (env in environments) {
                    stage("Deploy to ${env}") {
                        sh "make deploy TARGET=${env}"
                    }
                }
            }
        }
    }
}
```

**Step 6: Write your justification paragraph.**

After the code is working, write — in a comment block at the top of the Jenkinsfile, or in your team's pipeline ADR (Architectural Decision Record) — a short paragraph answering:

- What did the `script {}` block buy us that declarative couldn't provide?
- Is this logic stable enough to stay inline, or should it move to a shared library?
- What would trigger us to revisit this decision?

This discipline is more important than the code itself. It's what separates a deliberate engineering decision from an accumulation of hacks.

---

## Produce the Artifact

Below is the complete pipeline combining all the techniques introduced above. Read it as a unit, then fill in the sections marked with comments for your own project.

```groovy
// Deployment pipeline — L06 artifact
//
// JUSTIFICATION FOR SCRIPTED SECTIONS:
// 1. Dynamic stage generation (Deploy loop): The set of environments is maintained
//    in deploy/targets.conf and expected to grow. Generating stages from the list
//    avoids duplicated stage blocks that drift out of sync. Kept in script {} rather
//    than a shared library because this pipeline is the only consumer.
// 2. try/catch in Integration Tests: The flakiness rate of the integration suite
//    makes FAILURE too harsh a signal. UNSTABLE communicates "tests ran but some
//    failed" without blocking downstream pipelines that treat FAILURE as a gate.
//    This logic stays inline because it is a single catch block; if it grows,
//    it moves to a shared library step.
//
// WHAT STAYED DECLARATIVE (and why):
// - Checkout, Build, Unit Test, and post {} all fit naturally in declarative.
//   No dynamic logic, no exception handling beyond the default. Adding script {}
//   there would be noise, not signal.

@NonCPS
def loadTargets(String filePath) {
    // @NonCPS: uses .findAll with a closure — not safe under CPS transformation.
    // Returns a plain ArrayList, which IS serializable.
    def raw = new File(filePath).text  // replace with readFile() call in script {} block
    return raw.split('\n')
              .findAll { line -> line.trim() && !line.startsWith('#') }
              .collect { it.trim() }
              .toList()
}

pipeline {
    agent any

    parameters {
        // FILL IN: add parameters relevant to your project
        booleanParam(name: 'SKIP_INTEGRATION', defaultValue: false,
                     description: 'Skip integration tests (use for hotfix deploys)')
    }

    environment {
        // FILL IN: credentials bound here stay masked in logs automatically
        // DEPLOY_KEY = credentials('deploy-ssh-key')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'make build'
                // FILL IN: archive build artifacts if needed
                // archiveArtifacts artifacts: 'dist/**', fingerprint: true
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'make test-unit'
            }
            post {
                always {
                    junit 'reports/unit/**/*.xml'
                }
            }
        }

        stage('Integration Tests') {
            when {
                // Skip if the parameter is set — stays declarative, no script {} needed
                expression { return !params.SKIP_INTEGRATION }
            }
            steps {
                script {
                    // SCRIPTED: try/catch converts flaky test failure to UNSTABLE
                    try {
                        sh 'make test-integration'
                    } catch (Exception e) {
                        currentBuild.result = 'UNSTABLE'
                        echo "Integration tests failed: ${e.getMessage()}. Build marked UNSTABLE."
                    } finally {
                        junit allowEmptyResults: true, testResults: 'reports/integration/**/*.xml'
                    }
                }
            }
        }

        stage('Deploy All Environments') {
            when {
                // Only deploy from the main branch — declarative when{} handles this cleanly
                branch 'main'
            }
            steps {
                script {
                    // SCRIPTED: dynamic stage generation from a config file.
                    // The config file lives in the repo; the pipeline adapts automatically
                    // when environments are added or removed.
                    def rawTargets = readFile('deploy/targets.conf')

                    @NonCPS
                    def parseLines = { String text ->
                        text.split('\n')
                            .findAll { it.trim() && !it.startsWith('#') }
                            .collect { it.trim() }
                            .toList()
                    }

                    // Safer pattern: call @NonCPS helper or inline non-closure logic
                    def environments = rawTargets.split('\n')
                                                 .findAll { it.trim() && !it.startsWith('#') }
                                                 .collect { it.trim() }

                    for (String target in environments) {
                        // 'target' must be captured in a local variable for loop-closure safety
                        def deployTarget = target
                        stage("Deploy to ${deployTarget}") {
                            echo "Deploying to ${deployTarget}..."
                            // FILL IN: replace with your actual deploy command
                            sh "make deploy TARGET=${deployTarget}"
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully.'
            // FILL IN: notify Slack, update ticket, etc.
        }
        unstable {
            echo 'Pipeline completed with test failures — review before merging.'
        }
        failure {
            echo 'Pipeline failed. Check logs above.'
        }
        cleanup {
            // cleanup{} runs last, even after failure — good for workspace hygiene
            cleanWs()
        }
    }
}
```

**The `deploy/targets.conf` file** (committed alongside the Jenkinsfile):

```
# Deployment targets — one per line
# Lines starting with # are ignored
dev
staging
canary
prod
```

---

## Pitfalls

### Pitfall 1: `NotSerializableException` mid-build

**What happens:** Your pipeline runs for 20 minutes, then crashes with a stack trace mentioning `NotSerializableException` and a class name from a Groovy or Java library.

**Why:** CPS transformation requires every object on the call stack at a pause point to be serializable. Many Groovy builtins — certain iterator types, closures captured as variables, `GString` in some contexts — are not.

**The fix:** Move the non-serializable computation into a `@NonCPS` method. That method runs outside CPS and can use anything, but it must return a serializable type (`String`, `List`, `Map`, primitives) to the caller.

```groovy
// WRONG — closure variable may not serialize correctly
def matcher = { it.size() > 0 }
def results = someList.findAll(matcher)  // crashes if paused here

// RIGHT — push the non-serializable work into @NonCPS
@NonCPS
def filterNonEmpty(List items) {
    return items.findAll { it.size() > 0 }.toList()
}
// Then in the pipeline:
def results = filterNonEmpty(someList)  // safe — results is a plain ArrayList
```

### Pitfall 2: Loop variable capture in closures

**What happens:** You loop over a list, define a `stage` for each item, and every stage runs with the last value of the loop variable — a classic closure capture bug.

**Why:** Groovy closures capture variables by reference, not by value. By the time the closure executes, the loop has finished and the variable holds the last value.

**The fix:** Assign the loop variable to a new local variable inside the loop body before using it in any closure or nested stage.

```groovy
// WRONG
for (env in environments) {
    stage("Deploy to ${env}") {
        sh "deploy.sh ${env}"  // env might always be 'prod' by the time this runs
    }
}

// RIGHT
for (env in environments) {
    def deployTarget = env  // new local binding per iteration
    stage("Deploy to ${deployTarget}") {
        sh "deploy.sh ${deployTarget}"
    }
}
```

### Pitfall 3: Using `script {}` as a crutch for everything

**What happens:** A developer discovers `script {}` unlocks full Groovy and begins writing all pipeline logic inside it. The Jenkinsfile becomes a 300-line imperative program with no declarative structure visible.

**Why:** The escape hatch is convenient. There's no linter that flags overuse.

**The fix:** Code review. Whenever you see `script {}`, ask: could this be a `when {}` expression? Could this be a declarative `parallel` block? Could this move to a shared library step? If the answer to all three is no, scripted is probably right. If any answer is yes, refactor.

### Pitfall 4: Calling CPS steps from inside `@NonCPS`

**What happens:** You annotate a helper method `@NonCPS` and then call `sh`, `echo`, or `checkout` from inside it. Jenkins throws an error about calling a CPS method from a non-CPS context.

**Why:** `@NonCPS` opts the method out of the CPS transformer. Jenkins DSL steps (`sh`, `echo`, etc.) are themselves CPS-transformed. Calling a CPS method from outside the CPS context is not allowed.

**The fix:** Keep `@NonCPS` methods purely computational. They prepare data; they do not execute steps. Pass their return value back to the CPS context and call steps there.

```groovy
@NonCPS
def buildMatrix(Map config) {
    // Pure computation — no sh(), no echo(), no Jenkins steps
    return config.environments.collectEntries { env ->
        [(env): config.defaults + [target: env]]
    }
}

// In the pipeline:
script {
    def matrix = buildMatrix(myConfig)  // safe — @NonCPS computes, returns Map
    for (entry in matrix) {
        sh "deploy.sh ${entry.key}"     // sh() called in CPS context — correct
    }
}
```

### Pitfall 5: Confusing `currentBuild.result` with `error()`

**What happens:** You want to mark a build UNSTABLE. You call `error('tests failed')`. The build marks FAILURE, not UNSTABLE.

**Why:** `error()` throws an exception that propagates as a build failure unless caught. Setting `currentBuild.result = 'UNSTABLE'` changes the result field without throwing — the pipeline continues executing.

**The fix:** Use `currentBuild.result = 'UNSTABLE'` inside a `catch` block and let execution continue. Use `error()` only when you want execution to halt with a FAILURE.

```groovy
// MARKS UNSTABLE and continues
try {
    sh 'make flaky-test'
} catch (e) {
    currentBuild.result = 'UNSTABLE'
    echo "Test suite failed, continuing pipeline."
}

// STOPS EXECUTION and marks FAILURE
sh 'make critical-check'  // if this fails, error() will propagate
```

### Pitfall 6: Dynamic stages not appearing in Blue Ocean

**What happens:** You generate stages in a loop inside `script {}`, the build runs, but Blue Ocean shows a flat single-stage graph instead of the individual dynamic stages.

**Why:** Some Jenkins and Blue Ocean version combinations do not render dynamically created `stage()` calls inside `script {}` blocks in the graphical view, even though the stages execute correctly. This is a known UI limitation, not a pipeline execution bug.

**The fix:** Check the classic pipeline view (not Blue Ocean) for accurate stage names. Verify the stages are executing correctly in the console log. For critical visibility, consider using `parallel {}` with a map (which Blue Ocean renders reliably) if the stages can run concurrently.

---

## Terms Used

**Declarative pipeline**
The structured Jenkins pipeline syntax that wraps everything in a `pipeline {}` block. The structure is pre-validated against a schema before execution. Supports a fixed set of directives (`stages`, `steps`, `post`, `when`, `environment`, `parameters`, etc.). Cannot use arbitrary Groovy control flow outside a `script {}` block.

**Scripted pipeline**
The older, unconstrained Jenkins pipeline syntax. The entire Jenkinsfile is a Groovy script. You call Jenkins DSL functions (`node`, `stage`, `sh`) directly. No schema validation; full imperative control. Still CPS-transformed.

**`script {}` block**
A directive available inside a declarative pipeline's `steps {}` that allows arbitrary Groovy scripted pipeline syntax. The smallest possible escape hatch from declarative to scripted. Best practice: keep `script {}` blocks small and focused.

**CPS (Continuation-Passing Style)**
The program transformation Jenkins applies to pipeline Groovy code so that pipeline state can be checkpointed to disk and resumed after a Jenkins restart. All pipeline code runs under CPS unless explicitly opted out with `@NonCPS`.

**Serializable**
A property of Java/Groovy objects meaning they can be converted to a byte stream (written to disk) and reconstructed. CPS requires all objects on the call stack at a pause point to be serializable. `NotSerializableException` is the runtime error when this requirement is violated.

**`@NonCPS`**
An annotation on a Groovy method that tells Jenkins to execute that method outside the CPS transformation engine. Useful for Groovy-heavy computation using non-serializable objects. Methods annotated `@NonCPS` cannot call CPS-transformed Jenkins DSL steps.

**`currentBuild.result`**
A Jenkins pipeline global variable that holds the current build's result string: `'SUCCESS'`, `'UNSTABLE'`, `'FAILURE'`, `'ABORTED'`. Setting it explicitly changes the build result without stopping execution.

**Dynamic stage generation**
The technique of calling `stage()` inside a loop (usually inside `script {}`) so that the set of stages is determined at runtime rather than statically encoded in the Jenkinsfile. Useful when the set of work items (environments, services, test suites) is variable or configuration-driven.

**Loop variable capture**
A closure bug where a loop variable is captured by reference rather than by value, causing all closures from the loop to use the final value of the variable. Fixed by assigning the loop variable to a new local before using it in a closure.

**`post {}` block**
A declarative pipeline directive that defines steps to run after stages complete, conditioned on build outcome (`always`, `success`, `failure`, `unstable`, `cleanup`). `cleanup` runs last, after all other post conditions.

**Pipeline ADR (Architectural Decision Record)**
A short written record of a significant technical decision — what was decided, why, and what would trigger revisiting it. Recommended practice for documenting why a `script {}` block exists rather than a declarative construct.

---

## Going Deeper

This lesson drew the boundary between declarative and scripted and showed you how to cross it intentionally. The natural next question is: what happens when your `script {}` blocks grow large enough that they belong in a shared, versioned home that every pipeline can import?

That's **Shared Libraries** — the subject of L07. Where this lesson showed you how to put complex logic into a `script {}` block inline, L07 shows you how to extract that logic into a separate repository, version it, test it independently, and let every team's pipeline call it as a named step. The jump from "pipeline as code" to "pipeline platform" happens at that step.

Before going there, two things worth pursuing in parallel:

**The CPS executor model in depth.** The Jenkins documentation on "Pipeline CPS method mismatches" and the Cloudbees blog series on CPS transformation are the canonical references. Reading one concrete `NotSerializableException` post-mortem will cement the mental model faster than any tutorial.

**Script Security and the In-Process Script Approval.** When your `script {}` blocks call methods that Jenkins considers unsafe (direct file I/O, reflection, certain network calls), Jenkins will sandbox the execution and possibly reject the call. The Script Security plugin maintains an approval list; understanding it matters before you put significant Groovy logic inline. This topic intersects with L09 (Security Hardening) but the basics are worth knowing now.

**Practice prompt:** Take the pipeline artifact from this lesson and deliberately trigger a `NotSerializableException` by capturing a Groovy closure as a variable inside `script {}` and pausing execution (add an `input` step). Read the error, apply the `@NonCPS` fix, and confirm the error disappears. That one cycle of break/fix/understand will do more than re-reading this lesson twice.
