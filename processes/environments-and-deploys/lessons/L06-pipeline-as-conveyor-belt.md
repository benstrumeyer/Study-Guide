# The Pipeline as a Conveyor Belt — build, test, scan, deploy

> CI/CD is a conveyor belt of stages — build, test, scan, deploy — where a failure at any station stops the belt instead of passing a defect downstream.

**Tier:** Intermediate · **Lesson handle:** A written stage-by-stage breakdown of one real (or realistic) pipeline for an AI-generated integration in the GEG estate, annotated with what each gate checks and what "fail-closed" means at that gate.

---

## Intuition

Picture a car assembly line. A door panel arrives at Station 3 — paint inspection. The inspector finds a scratch. What happens? The belt stops. The panel does not move to Station 4 (upholstery) and Station 5 (glass installation) and finally into the finished car. It gets pulled. The defect costs one door panel, not a completed vehicle that has to be disassembled.

Software pipelines work on exactly this logic. The "belt" is a sequence of automated stations: build the artifact, run the tests, scan for secrets and vulnerable dependencies, deploy to the target environment. Each station has a gate — a pass/fail check. When a gate fails, the belt stops. The artifact is discarded. Nothing downstream ever sees a defective build.

The alternative is what most teams live with before they install this discipline: a developer finishes a change, pushes it, and manually runs "whatever they remember to run" before deploying. On a Tuesday morning with plenty of sleep and zero pressure, that list might be complete. On a Friday at 6 PM with a deadline, the scan gets skipped. The dependency check gets skipped. The integration test gets skipped. The defect — or the leaked API key, or the vulnerable package — rides the change straight into production. Nobody built a system that stops it; they trusted human memory, and human memory is not reliable under pressure.

The pipeline is the antidote. The discipline lives in the machine, not in a person's recall or good intentions.

---

## What's actually happening

### The four stations

**Station 1 — Build.** Source code is compiled, transpiled, or packaged into a single deployable artifact. This might be a Docker image, a compiled binary, a zip of a serverless function, or a built JavaScript bundle. The key contract: one artifact, produced once, with a unique identifier (a content hash or an image digest). Everything downstream works with this exact artifact — it is never rebuilt. (This is the "build once, promote many" principle from Rung 5.)

**Station 2 — Test.** The artifact is run in an isolated environment and exercised by an automated test suite. Unit tests check individual functions. Integration tests check that the glue between systems behaves correctly — for example, that when a new panel member's record arrives from the CRM, the incentives integration correctly creates their account and does not duplicate it. The gate here is simple: every test must pass. A single failing test stops the belt.

**Station 3 — Scan.** This is the station most teams skip under pressure, and in an AI-generated glue estate, it is arguably the most important one. Two categories of scanning matter here:

- **Secret scanning.** AI coding tools (Lovable, Claude Code, Cursor, Copilot, Codex) are remarkably good at generating working code and remarkably indifferent to where credentials come from. A developer pastes a Supabase service-role key into a prompt to give the AI context. The AI embeds it in the generated code. The developer, trusting the output, ships it. Secret scanning — tools like `truffleHog`, `gitleaks`, or GitHub's native secret scanning — inspect every file in the repository and the artifact for patterns that look like API keys, connection strings, OAuth client secrets, and private keys. If a match is found, the gate fails. The key never reaches the deployed environment where it could be exposed in logs, error pages, or a public repository.

- **Dependency scanning.** Modern applications stand on hundreds of open-source packages. Any one of them can have a known vulnerability (a CVE). Tools like `npm audit`, `pip-audit`, Dependabot, or Snyk compare the dependency tree against a database of known vulnerabilities and flag packages that need updating. In an estate that handles real PII — verified panel members, biometric video consent data, payment details for incentives — a known-vulnerable dependency in a web-facing service is a liability that the pipeline should catch before it ships.

**Station 4 — Deploy.** The artifact that passed all previous gates is promoted to the target environment. For a non-production environment (dev, staging), this can be fully automated. For production, there is typically one additional element: a human-approval gate. A named person — ideally the change owner plus a second set of eyes — explicitly approves the deployment before the pipeline proceeds. This is not a bureaucratic speedbump; it is the moment where a human confirms that the right artifact, tested in the right environment, is about to land in the place where real panel data lives.

### The gate contract: fail-closed

Every gate in this system operates on a single principle: **fail-closed**. A gate has exactly two outputs — pass (proceed) or fail (stop). There is no third state called "uncertain" or "skipped" or "timed out but probably fine." If a stage produces no output (a timeout, a crash, a missing config), the gate interprets that as failure. Silence does not mean proceed.

This matters because in practice, pipelines break in quiet ways. A scan tool fails to start because its API key expired. A test runner hangs and the pipeline times out. A misconfigured step outputs nothing. In a fail-open system, any of these silences would let the artifact proceed to the next station. In a fail-closed system, silence is a red light. The belt stops. A human investigates.

The diagram below shows the full flow:

```mermaid
flowchart LR
    A([Source code pushed]) --> B[Build artifact]
    B --> G1{Build gate}
    G1 -- pass --> C[Run tests]
    G1 -- fail --> STOP([STOP belt — artifact discarded])
    C --> G2{Test gate}
    G2 -- pass --> D[Scan\nSecrets + vulnerable deps]
    G2 -- fail --> STOP
    D --> G3{Scan gate\nsecrets + vulnerable deps}
    G3 -- pass --> E[Deploy]
    G3 -- fail --> STOP
    E --> G4{Human-approval gate\nbefore prod}
    G4 -- approved --> F([Artifact live in environment])
    G4 -- declined or timeout --> STOP

    style STOP fill:#c0392b,color:#fff
    style F fill:#27ae60,color:#fff
    style G3 fill:#f39c12,color:#fff
    style G4 fill:#2980b9,color:#fff
```

*The CI/CD conveyor belt: each station must pass its gate before the artifact moves right. Failure at any gate routes to a common stop node — the artifact is discarded, never promoted. The scan gate (orange) catches secrets and vulnerable dependencies; the deploy gate (blue) requires explicit human approval before production.*

### Why automation removes the human-memory failure mode

Consider the last time a critical step was missed in a process that relied on a checklist that a person had to remember to consult. Checklists are excellent tools — when people use them. Under time pressure, context-switching, or simple fatigue, humans skip steps. The pipeline does not experience time pressure. It does not context-switch. It runs the same stations in the same order on every single push, at 2 AM on a Saturday with the same rigor it applies at 10 AM on a Monday.

In an AI-glued estate like Interpret's, this matters in a specific way. The volume of generated code is high and the velocity is high. A developer using Lovable or Base44 can produce a working webhook integration in an afternoon. Without a pipeline, that integration might go to production after a quick manual test. With a pipeline, it passes through the same gauntlet as a handcrafted piece of code: artifact built, tests run, secrets scanned, dependencies checked, human approves. The pipeline does not care that the code was AI-generated. It applies the same standard.

---

## The workflow (copy this)

When evaluating or designing a pipeline for a GEG integration, walk through these questions in order:

**1. What is the artifact?**
Name it precisely. "A Docker image containing the webhook handler that receives CRM events and writes to Supabase" is an artifact. "The code" is not. You need a specific, versioned, immutable thing that can be identified, tested, and promoted.

**2. What does the test stage exercise?**
At minimum: does the handler accept a valid event payload and produce the correct write? Does it reject an invalid payload without crashing? Does it behave correctly when the downstream Supabase call fails? If there are no automated tests, the test gate does not exist and the belt has a gap.

**3. What does the scan stage check?**
Name the tools. Name the failure conditions. "Secret scanning with gitleaks; fails on any match against the default ruleset plus a custom rule for Supabase keys. Dependency scanning with npm audit; fails on any critical-severity CVE." Vague answers here mean the gate is not real.

**4. Who approves the production deploy, and what is the timeout?**
Name the role (not a specific person, since people leave). Define what happens if the approver does not respond within the window — by default, fail-closed: the deploy does not proceed.

**5. Where do failures go?**
A gate failure that produces no notification is nearly as bad as no gate at all. Every failure should route to a named channel (Slack, email, PagerDuty) so a human sees it within minutes.

---

## Produce the artifact

Write a stage-by-stage breakdown of one pipeline — real or realistic — for an AI-generated integration in the GEG estate. A good subject: the webhook handler that receives a "new panel member verified" event from the CRM and creates the corresponding record in the incentives/payments platform.

For each of the four stages (build, test, scan, deploy), write:
- What the stage does, in one sentence.
- What the gate checks — specifically.
- What "fail-closed" means at this gate: name two failure modes that should stop the belt (not just a wrong answer, but a timeout, a missing tool, a skipped step).
- What notification is sent on failure, and to whom.

For the deploy stage, also name the human-approval role and the timeout behavior.

Length: one page. This is a working document, not an essay.

---

## Pitfalls

**"The scan ran but found nothing" is not the same as "the scan is configured correctly."**
A secret scanner that does not have a rule for your specific key format will find nothing and pass the gate — incorrectly. After installing a secret scanner, test it deliberately: add a fake key that matches the pattern, push it, and verify the gate fails. If it does not, your rule is wrong.

**Skipping the test stage because "the code is simple."**
AI-generated integrations are often simple in the happy path and subtly wrong in error paths. The incentives webhook that works perfectly when the CRM sends a clean payload may silently drop events when the payload is malformed — and "silently drop" means a panel member never gets paid, which is a real operational and trust problem. Test the unhappy paths.

**Treating the human-approval gate as a rubber stamp.**
If the approver clicks "approve" without reading the change, the gate is theater. The gate's value is that a named human has read what is about to land in production and made a conscious decision. Build a culture where "I approved without reading" is as serious as "I deployed without testing."

**Long-running pipelines that people learn to ignore.**
A pipeline that takes 45 minutes to run trains people to push and forget. They merge their next change before the first one's gate has run. When a gate fails, nobody is watching. Keep pipelines fast — under 10 minutes for most integrations — or people will route around them.

**Fail-open defaults in pipeline tooling.**
Some CI platforms default to "continue on error" for certain step types. Read the documentation for your pipeline tool carefully. Any step that can silently pass on error is a hidden gap in your gate. Set explicit `continue-on-error: false` or the equivalent for every gate step.

---

## Terms used

**Artifact** — The specific, versioned, deployable output of the build stage. An artifact is immutable: once built, it does not change. Downstream stages test and deploy this exact thing.

**CI (Continuous Integration)** — The practice of automatically building and testing every code change as it is pushed. The "continuous" means it happens on every push, not on a schedule or manually.

**CVE (Common Vulnerabilities and Exposures)** — A public registry of known security vulnerabilities in software packages. Dependency scanners compare your package list against this registry.

**Dependency scanning** — Automated inspection of a project's package dependencies against a database of known vulnerabilities. Catches cases where a package you rely on has a published security flaw.

**Fail-closed** — A gate design where any ambiguous outcome (timeout, error, missing output) is treated as failure. The opposite of fail-open, where ambiguity is treated as success.

**Gate** — The pass/fail check between pipeline stages. A gate that passes releases the artifact to the next stage; a gate that fails stops the belt.

**Pipeline** — The ordered sequence of automated stages (build, test, scan, deploy) that every code change must pass through before reaching its target environment.

**Secret scanning** — Automated inspection of source code and build artifacts for strings that match the pattern of credentials: API keys, connection strings, OAuth secrets, private keys. Catches credentials accidentally committed or embedded by AI coding tools.

**Stage** — One discrete step in the pipeline. Each stage has a defined input (usually the artifact or source), a defined action (compile, run tests, scan, deploy), and a defined output that either passes or fails the gate.

---

## Going deeper

The conveyor belt metaphor breaks down in one important way: a physical belt can only run one item at a time, but a software pipeline can (and should) run multiple changes in parallel. This creates a new problem — if two changes are both in-flight and the first one's gate fails, what happens to the second one? Most pipeline tools handle this with queue semantics: gates run in the order changes were pushed, and a failing change blocks everything behind it until resolved. This is intentional. It keeps the main branch in a known-good state.

For the GEG estate specifically, the scan stage deserves more than a passing thought. The estate runs AI-generated glue at high velocity. The attack surface for credential leakage is not theoretical — it is the normal operating mode of these tools. An AI assistant given a Supabase connection string as context will sometimes reproduce it in generated code. A developer copying from a prior project may carry over credentials. The scan stage is the last automated line of defense before these credentials reach a deployed environment where they could appear in logs, error responses, or a repository that becomes public.

The practical next step after this lesson is Rung 7: Pipeline-as-Code. The pipeline described here only has value if it is defined in version control alongside the code it governs — so that the pipeline itself is reviewable, auditable, and cannot be quietly altered to skip the scan gate on a deadline Friday. A pipeline defined in a YAML file checked into the repository is a pipeline whose changes go through code review. That is the discipline that makes the conveyor belt trustworthy over time, not just on the day it was installed.
