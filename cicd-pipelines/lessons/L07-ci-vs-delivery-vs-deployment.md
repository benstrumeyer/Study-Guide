# L07 — CI vs Continuous Delivery vs Continuous Deployment: Saying What You Actually Do

> **Three terms, three different promises**: "CI/CD" is shorthand that collapses three distinct practices into one phrase — and the collapse causes real organizational harm when teams think they're doing one thing and are actually doing another.

**Tier:** Advanced  ·  **Lesson handle:** A one-paragraph org diagnosis stating which of the three practices a service actually follows today (with evidence from how changes reach production), which it could reach next, and the specific precondition — test maturity, deploy safety, or rollback capability — that currently blocks the jump.

---

## Intuition

Picture a relay race.

In a relay, four runners carry a baton around a track. The whole point of a relay — what distinguishes it from four solo sprints — is the handoff. If each runner goes off whenever they feel like it, taking their own route, the race is chaos. The baton gets dropped. The second runner starts before the first has finished. By the time you reach the finish line, nobody is sure which leg of the race actually happened cleanly.

**Continuous Integration is everyone running on the same track and handing off cleanly.** Every runner (every developer) starts from the same exchange zone (the shared main branch), runs their leg (writes their change), and passes the baton cleanly (merges frequently, with the automated pipeline verifying the handoff is clean). The emphasis is on the merge. CI is about making sure all the runners stay synchronized — that divergence never grows so large that a merge becomes a wrestling match.

**Continuous Delivery is the baton always ready at the finish line, handed to a race official.** After CI does its job, every successful run ends with the baton placed cleanly in a designated spot: the build is verified, packaged, and ready to be handed to production at the official's discretion. The official — a human — decides when to send it. The baton is always ready. The decision to deploy it is still made by a person.

**Continuous Deployment is the baton passing itself.** The mechanism is automated end to end. When the baton crosses the final exchange zone, it moves to the finish line on its own with no human decision point. A green build is not just releasable — it releases. If the runner stumbles, the system catches it automatically, pulls the baton back, and re-routes. No human hand is in the loop.

```mermaid
flowchart TD
    subgraph CI["Continuous Integration"]
        A1[Merge to shared branch] --> A2[Pipeline builds and tests]
        A2 --> A3[Merge accepted or rejected]
    end
    subgraph CD1["Continuous Delivery"]
        B1[Green build] --> B2[Artifact packaged and ready]
        B2 --> B3{Human decides to deploy}
        B3 -->|"Yes, click deploy"| B4[Deploy to production]
        B3 -->|"Not yet"| B2
    end
    subgraph CD2["Continuous Deployment"]
        C1[Green build] --> C2[Artifact packaged]
        C2 --> C3[Deploy to production automatically]
    end
```

*No human decision point separates a green build from production in Continuous Deployment.*

The three practices are a progression. Each one adds a new precondition on top of the last. You can have CI without Continuous Delivery. You can have Continuous Delivery without Continuous Deployment. But you cannot honestly claim Continuous Deployment if you haven't built the foundation of the two practices beneath it.

---

## What's actually happening

### Continuous Integration: It's about the merge

The word "integration" tells you what CI is really about. When two developers work in isolation for a week and then try to combine their code, they are integrating late. Late integration has a blast radius: the longer branches diverge, the harder the merge, the more likely something breaks at the seams, and the harder it is to pinpoint which change caused the break.

Continuous Integration is the practice of integrating frequently — at minimum daily, ideally several times per day — to a shared branch. Each integration is verified automatically by the pipeline before it is accepted into the shared branch. The pipeline runs the build and the test suite, and if either fails (a red build), the integration is rejected or immediately flagged. The developer fixes it before moving on.

The integration is the unit of work, not the feature. A feature may span many integrations. Each integration is a small, reviewable, verified slice.

**What CI demands in practice:**

- **Trunk-based development or very short-lived branches.** If a branch lives for two weeks, you are not doing CI regardless of what your pipeline YAML says. The pipeline may be running, but you are integrating infrequently. The branch IS the late integration deferred. Short-lived branches (hours to a day or two at most) mean integration happens constantly. Trunk-based development, where everyone commits directly to main or merges feature branches within a day, is the canonical model.

- **Pipeline feedback fast enough that developers merge often.** If the pipeline takes forty minutes, developers batch their changes to avoid waiting. Batching means fewer, larger merges. Fewer, larger merges means CI is degrading back into periodic integration. Fast feedback — typically under ten minutes for the CI verification pass — is a structural requirement, not a nicety. Rung 5 covers the mechanics of keeping pipelines fast.

- **A shared branch that is always in a passing state.** If the main branch is red half the time, developers stop trusting it. They work around it, they disable tests, they merge to a separate "integration branch" that nobody looks at. The shared branch must be green as a norm, not an aspiration.

CI is the foundation. A team that is not doing CI is not doing CD of any kind, regardless of what their tooling vendor's landing page says.

### Continuous Delivery: It's about readiness

Continuous Delivery shifts the emphasis from the merge to the build artifact. The claim is: after every green build, the resulting artifact is in a state where it could be deployed to production right now, at the push of a button, and it would work correctly.

Note what that claim does NOT say. It does not say the artifact will be deployed. It says it could be. The deployment is a human decision. The business may choose to hold a release until a trade show. The team may batch several features for a coordinated rollout. A product manager may want to time a launch. All of that is fine. Continuous Delivery accommodates all of it. What it does not accommodate is a situation where the artifact is not deployable — where it would fail in production, where the deploy mechanism is manual and fragile, where a deployment requires a weekend maintenance window and a runbook.

The key mental model: the release decision is separated from the release capability. With Continuous Delivery, you always have the capability. You choose when to exercise it.

**What Continuous Delivery demands in practice:**

- **A verification suite trustworthy enough that green means shippable.** This is the hard part. If your test suite has a thousand tests but they cover only the happy path, and they miss the production failure modes your team has actually seen, then a green build does not mean shippable — it means "passed a weak test." Trustworthy coverage requires investment: not just unit tests but integration tests, contract tests, end-to-end tests for critical flows. The suite needs to catch regressions in the things that actually break. Rung 6 covers quality gates. The principle here is that the gate has to be real.

- **Safe-deploy machinery.** Deploying to production must not be a harrowing event that requires a senior engineer, a Slack notification to the whole company, and thirty minutes of post-deploy monitoring by hand. It needs to be a boring, repeatable, automated operation — triggered by a button click (or a merge, in continuous deployment), executed by the pipeline, observable through dashboards. Feature flags, blue-green deployments, canary releases — these are the techniques that make the actual execution of a deployment safe enough that a human can click "go" without it being a crisis. Rung 8 covers promotion and deployment strategy in depth.

- **Rollback that works.** If every green build is releasable, then a rollback to the previous release must also be fast and reliable. If rolling back requires a three-hour re-deploy of a previous artifact or a database migration in reverse, the "releasable at any time" claim is partial at best.

### Continuous Deployment: It's about automation

Continuous Deployment takes Continuous Delivery and removes the human gate. Every green build is not just releasable — it releases. The pipeline carries the artifact all the way to production without waiting for a human decision.

This is a meaningful difference in organizational posture, not just a pipeline configuration. When a human is in the loop, a bad test suite is survivable: an engineer notices the build passed but something looks off, hesitates, investigates. When every green build auto-releases, a bad test suite means bad code in production at full speed. The automated confidence must be genuinely high, because there is no human safety net between the tests and the users.

**What Continuous Deployment demands in practice:**

- **Very high automated confidence.** The test suite, the static analysis, the integration verification — all of it needs to be demonstrably good at catching the failure modes that matter. This is not a hard line ("must have 95% coverage") but a judgment: does the team have evidence that this pipeline catches regressions before they reach users? Flaky tests actively undermine this — a test that sometimes passes and sometimes fails for no code-related reason either gets muted (eroding confidence) or causes false alarms (eroding trust in the pipeline).

- **Fast automatic rollback.** When something does slip through — and it will — the system must detect it quickly (through error rate monitoring, latency signals, or automated smoke tests after deploy) and roll back automatically, or at minimum alert in a way that a human can respond within minutes. Without automatic rollback, continuous deployment is betting that the test suite has zero blind spots. It doesn't. Rung 8 covers the mechanics of environment promotion and rollback strategy; this lesson intentionally points there rather than re-teaching it.

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant Prod as Production
    participant M as Monitoring
    P->>Prod: Deploy green build automatically
    M->>Prod: Watch error rate and latency
    M-->>M: Anomaly detected
    M->>Prod: Trigger automatic rollback
    Prod->>Prod: Revert to previous known-good artifact
```

*Without this loop, continuous deployment is betting that the test suite has zero blind spots.*

- **Blast radius management.** Not every service should auto-deploy. A payment processing service, a service touching medical records, a service that writes irreversible state — these may be appropriate candidates for Continuous Delivery (human decision) rather than Continuous Deployment (automatic), regardless of test quality. The practice you adopt should match the cost of a production incident.

### The three as a progression

It helps to see these as a staircase rather than three unrelated options:

```
Continuous Deployment
  └── requires: very high automated confidence + fast auto-rollback
      └── built on top of:
Continuous Delivery
  └── requires: trustworthy verification suite + safe-deploy machinery
      └── built on top of:
Continuous Integration
  └── requires: trunk-based development + fast feedback + green main branch
```

You climb this staircase one step at a time. Each rung inherits the requirements of the rung below. A team that claims to do Continuous Deployment but has long-lived branches (violating the CI precondition) has built a tall structure on a cracked foundation. The crack will show.

### The honesty problem

Here is the uncomfortable truth: most teams that say "we do CI/CD" are, on honest examination, doing one of the following:

- **Periodic integration with automation.** They have a pipeline, but branches live for days or weeks. The pipeline runs but the integration is not continuous.

- **Continuous Integration but not Continuous Delivery.** Every merge to main triggers a build and tests. But deploying to production requires a manual process, a rebuild from source, a human running a script, or a calendar event. The builds are verified but not releasable on demand.

- **Continuous Delivery with fear.** Every build is technically deployable, but nobody clicks deploy without a meeting, a checklist, and a senior engineer on call. The machinery exists but the organizational trust does not.

- **Continuous Deployment in name, periodic deployment in practice.** The pipeline is configured to auto-deploy but the team disables it around major releases, freezes deploys during high-traffic periods, or requires a ticket to be opened before any deploy can proceed. The automation exists intermittently.

The diagnostic question is not "what does your pipeline YAML say?" It is: **how does a change actually reach production?** Walk through the last ten changes that reached production. How did each one get there? Who decided? What was the gap between the merge and the production deploy? Was the deploy automatic or manual? Did it require any out-of-band steps?

The answers to those questions tell you which practice you are actually following. The pipeline config tells you which practice you aspire to.

### Matching the practice to the context

None of the three is universally better. Continuous Deployment is not the correct answer for every service.

The relevant variables are:

- **Test maturity.** How confident is the team that a green build means no regressions? A team with a young codebase, sparse tests, and a history of surprising production failures should not auto-deploy. A team with years of investment in a trusted test suite, observable failures, and low incident rates has the foundation.

- **Risk tolerance and blast radius.** What is the cost of a production incident? A personal productivity app with a few thousand users and no financial transactions has a very different blast radius than a service that processes payroll or controls physical infrastructure. The appropriate practice is partly a function of what "wrong" costs.

- **Deploy safety.** Can the team deploy and roll back safely without heroics? If a rollback requires a migration, a customer notification, or a weekend window, the deploy mechanism is not safe enough for continuous deployment.

The goal is not to maximize automation for its own sake. It is to ship reliable software at the speed that serves the business. Sometimes that means Continuous Delivery with a human release decision. Sometimes that means Continuous Deployment for lower-risk services while maintaining a manual gate for higher-risk ones in the same organization.

---

## The workflow (copy this)

Use this workflow to trace a real change and produce your org diagnosis.

**Step 1: Pick one service you know well.**
Choose a service where you have direct visibility into how changes move from commit to production. Don't pick an idealized service — pick the one you actually work on.

**Step 2: Trace the last five production deploys.**
For each one, write down:
- When was the commit merged to the shared branch?
- When did it reach production?
- Who (or what) made the deploy decision?
- Was the deploy automatic, manual-button, or manual-script?
- Were there any out-of-band steps (ticket, approval, Slack message, rebuild)?

**Step 3: Assess the CI precondition.**
Look at your branch lifetimes. Are most feature branches merged within a day or two? Is the main branch green as a norm? Does the CI pipeline give feedback in under ten or fifteen minutes? Mark: CI met / CI partial / CI not met.

**Step 4: Assess the Continuous Delivery precondition.**
Does a green build reliably mean shippable? Can a deploy be triggered by a single action (click or merge) without a rebuild? Does rollback work without heroics? Mark: CD met / CD partial / CD not met.

**Step 5: Assess the Continuous Deployment precondition.**
Do deploys happen automatically on green, with no human gate? Does the system detect and roll back failures without a human initiating it? Is the blast radius of a bad deploy survivable at that speed? Mark: ContinuousDeploy met / not met / not appropriate.

```mermaid
flowchart TD
    Q1{"CI precondition met?"} -->|No| R1[Practice: periodic integration with automation]
    Q1 -->|Yes| Q2{"CD precondition met?"}
    Q2 -->|No| R2[Practice: Continuous Integration only]
    Q2 -->|Yes| Q3{"Continuous Deployment precondition met?"}
    Q3 -->|No| R3[Practice: Continuous Delivery]
    Q3 -->|Yes| R4[Practice: Continuous Deployment]
```

*Naming the practice you actually follow is a matter of walking down this chain, not reading the pipeline config.*

**Step 6: Name the practice you actually follow.**
Based on what you observed, not what your tooling is configured to do, name the practice: Continuous Integration only, Continuous Delivery, or Continuous Deployment.

**Step 7: Name the specific blocking precondition for the next rung.**
If you're at CI, what would it take to reach CD? If you're at CD, what would it take to reach continuous deployment — or is it appropriate to stay at CD for this service? Be specific: "our test suite misses the message-queue integration paths" is better than "our tests aren't good enough."

**Step 8: Write the one-paragraph diagnosis.**
See the artifact template below.

---

## Produce the artifact

Write one paragraph using this template. Fill in the bracketed placeholders with evidence from your trace.

```
[Service name] currently practices [CI / Continuous Delivery / Continuous Deployment].
Evidence: changes reach production via [describe the actual mechanism — automatic pipeline,
manual button click, manual script, etc.], typically [time range] after merging to the
shared branch. [Add one or two specific observations: e.g., "Deploys require a ticket opened
in the release system" or "The pipeline auto-deploys to production on every green build" or
"Branches routinely live for five or more days before merge."]

The next rung would be [Continuous Delivery / Continuous Deployment / staying here is
appropriate because...]. The specific precondition currently blocking that step is
[name one concrete thing: e.g., "the integration test suite does not cover the payment
service boundary, so a green build does not reliably mean shippable" / "no automatic
rollback exists; rollback requires a manual re-deploy with a runbook" / "branch lifetimes
average four days, meaning integration is not yet continuous"]. Reaching the next rung
requires [one concrete action or investment].
```

A good diagnosis is specific and evidenced. "We do CI/CD" is not a diagnosis. "We merge to main roughly twice a week per developer, the pipeline takes eighteen minutes, and production deploys require a JIRA ticket and a manual approval step from the release manager — placing us at Continuous Integration only, with the blocking precondition being our deploy mechanism, which is not yet safe or automated enough for Continuous Delivery" is a diagnosis.

---

## Pitfalls

**Pitfall 1: Calling frequent deploys "CI" when branches are long-lived.**
The tell: the team deploys to production often but branches regularly live for a week or more before merging. Deploying often is not the same as integrating continuously. If branches are long-lived, integration is infrequent by definition — the deploys are just accelerating the final step of an otherwise slow integration cycle.
Fix: measure branch lifetime, not deploy frequency. CI is about how often code is merged to the shared branch, not how often the pipeline runs.

**Pitfall 2: Claiming Continuous Delivery when deploys require a manual rebuild.**
The tell: a green build triggers the pipeline, but when it's time to deploy to production, someone runs the pipeline again, or checks out a tag and builds locally, or executes a script that pulls fresh source. The artifact is not promoted — it is rebuilt.
Fix: rung 4's principle applies here. Build once, promote that artifact. The Continuous Delivery promise is that the verified artifact is deployable; if you rebuild at deploy time, you've broken the chain of custody and the verification no longer applies to what you're shipping.

**Pitfall 3: Jumping to continuous deployment without rollback.**
The tell: the team enables auto-deploy because the pipeline is green and they're confident in their tests, but the first bad deploy causes a thirty-minute production outage because rollback requires re-running the previous pipeline manually while the on-call engineer frantically digs up the last good image tag.
Fix: rollback capability is a precondition, not an afterthought. Before enabling auto-deploy, validate that rolling back a deploy takes under five minutes and can be done by any engineer without a runbook. If it can't, the auto-deploy gate is premature.

**Pitfall 4: Equating tool adoption with practice.**
The tell: the team says "we do CI/CD" because they use GitHub Actions and have a deployment workflow. The tools are present; the practices may not be. Buying a treadmill is not the same as exercising.
Fix: evaluate the practice by its observable outputs — branch lifetime, time-to-production, who makes the deploy decision, whether rollback works — not by which tools are installed. Tools enable practices; they do not substitute for them.

**Pitfall 5: Assuming continuous deployment is the universal goal.**
The tell: a team with a high-blast-radius service (payments, medical records, irreversible writes) is pressured to "achieve continuous deployment" as a maturity metric, and so they configure auto-deploy without addressing the risk profile. The first incident is severe.
Fix: match the practice to the blast radius and risk tolerance. Continuous Delivery — every build releasable, human decides when — is the correct ceiling for some services, indefinitely. Maturity is not auto-deploy; maturity is the right practice for the context, with explicit reasoning for why.

**Pitfall 6: Ignoring the test suite's blind spots while claiming continuous deployment.**
The tell: the pipeline is green regularly and deploys automatically, but the team has learned over time that certain failure modes (specific message queue edge cases, third-party API contract breaks, load-dependent race conditions) don't show up in the automated suite. They've had incidents from these. The auto-deploy continues anyway because "that's the process."
Fix: the test suite must actually cover the failure modes that matter. If there are known blind spots, either close them before relying on auto-deploy for those paths, or add post-deploy automated smoke tests and monitoring that can trigger automatic rollback when the blind spot is hit in production.

---

## Terms used

- **Continuous Integration (CI):** The practice of merging code to a shared branch frequently — at minimum daily — with each merge verified automatically by the pipeline. The emphasis is on the merge and the smallness of integration increments.

- **Continuous Delivery:** The practice in which every green build produces an artifact that is deployable to production at the push of a button. A human decides when to deploy; the artifact is always ready.

- **Continuous Deployment:** The practice in which every green build is deployed to production automatically, with no human gate between the pipeline and the live system.

- **Trunk-based development:** A branching strategy in which all developers integrate directly to a single shared branch (trunk/main), or use very short-lived feature branches that merge within a day or two. The structural prerequisite for true continuous integration.

- **Short-lived branch:** A branch that exists for hours to a couple of days before merging to the shared branch. Short-lived branches enable continuous integration; long-lived branches undermine it.

- **Green build:** A pipeline run in which all stages — build, test, any other checks — complete successfully. In Continuous Delivery, a green build means the artifact is releasable. In Continuous Deployment, a green build triggers an automatic release.

- **Red build:** A pipeline run in which one or more stages fail. The integration is rejected; the developer is responsible for fixing the failure before it is merged.

- **Releasable build:** An artifact produced by a green build that is in a state where it can be deployed to production without additional modification, rebuild, or manual intervention.

- **Rollback:** Reverting production to a previously known-good version of the artifact. A prerequisite for Continuous Deployment is that rollback is fast, automatic or near-automatic, and does not require heroics.

- **Approval gate / Manual approval:** A point in the pipeline where a human must explicitly approve progress before the pipeline continues. In Continuous Delivery, the deploy-to-production step sits behind an approval gate (even if that gate is just "click deploy"). In Continuous Deployment, no such gate exists on the path to production.

- **Quality gate:** An automated check in the pipeline — coverage threshold, static analysis result, security scan pass/fail — that blocks progression if not met. Quality gates are the automated substitute for (some of) the human judgment in continuous deployment.

- **Blast radius:** The scope of harm a failure can cause. A service with a large blast radius (many users affected, irreversible writes, financial consequences) warrants more caution about automation than one with a small blast radius.

- **Flaky step:** A pipeline step that sometimes passes and sometimes fails for reasons unrelated to the code change being tested — timing issues, network instability, test interdependence. Flaky steps erode confidence in the pipeline and are especially damaging in continuous deployment, where every green build auto-releases.

- **Artifact:** The deployable output of the build stage — a container image, a compiled binary, a packaged archive. In Continuous Delivery and Continuous Deployment, the artifact produced by the green build is what gets deployed, not a fresh build from source.

- **Trigger:** The event that starts a pipeline run. In CI, the trigger is typically a push to a branch or a pull request. In Continuous Deployment, a trigger on a green build to the main branch also initiates the deploy stage.

- **Stage:** A logical grouping of steps in the pipeline — build, test, deploy are stages. Stages run in sequence; a failed stage stops the pipeline.

- **Fail-fast:** The principle of placing the cheapest, most likely-to-fail checks earliest in the pipeline so that the most common failures are caught quickly, without waiting for expensive later stages to run.

- **Pipeline-as-code:** The practice of storing the pipeline definition in a version-controlled file alongside the application code, making the pipeline reviewable, diffable, and branch-aware.

---

## Going deeper

**Read:**
- Jez Humble and David Farley's *Continuous Delivery* (the book) draws the original precise distinction between delivery and deployment, and goes deep on the deployment pipeline concept. Even if you read nothing else, the first two chapters are worth the time.
- Martin Fowler's article "Continuous Integration" on martinfowler.com is the canonical definition and remains precise after many years. His article "Continuous Delivery" is the companion.
- The concept of trunk-based development is documented thoroughly at trunkbaseddevelopment.com, which catalogs the patterns and failure modes in detail.

**Practice:**
- Run the workflow from this lesson on a real service you work on. Don't skip step 2 (tracing actual deploys). The gap between what the pipeline is configured to do and what actually happens is where the honest diagnosis lives.
- If your org is at CI-only, spend a session mapping the specific steps required to do a production deploy today. Draw it as a flowchart. Every human decision point, every manual script, every out-of-band step is a potential automation target on the path to Continuous Delivery.
- If your org is at Continuous Delivery, run a rollback drill. Time how long it takes to roll back a deploy from the moment a problem is detected. If it takes longer than five minutes or requires a senior engineer to navigate, you've found your blocker for Continuous Deployment.

**Bridge to Rung 8 — Environment Promotion and GitOps:**
The natural next question after "can I auto-deploy?" is "auto-deploy to *where*, and in what sequence?" Production is not the first environment a change touches. The artifact moves through dev, staging, and production — each with different configuration, different verification, and different risk. Rung 8 covers how to promote one immutable artifact through that chain, how to inject environment-specific config without baking it in, and how GitOps — declaring desired state in Git and using a reconciler to converge the live system to it — changes the deployment model. If Rung 7 was about deciding whether humans are in the loop on the deployment decision, Rung 8 is about how the artifact actually moves through the chain of environments once that decision is made.
