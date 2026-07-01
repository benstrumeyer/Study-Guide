# CI vs. Continuous Delivery vs. Continuous Deployment — and the Human Gate

> A tiny team guarding real participant PII should run continuous delivery with a human-approval gate before prod — the pause is a feature, not immaturity.

**Tier:** Advanced · **Lesson handle:** A one-page decision document recommending continuous delivery (not continuous deployment) for Interpret's GEG integration stack, with a labeled diagram showing the two paths and a written rationale for which transitions may eventually relax and which never will.

---

## Intuition

Picture a postal sorting facility. Packages arrive continuously, get stamped, weighed, X-rayed, and sorted onto a conveyor. At the end of that conveyor, there are two doors. Door A opens automatically every time a package clears the scanner — the package is on a truck and gone before anyone looks at it twice. Door B has a human standing in front of it with a clipboard. The package is ready to ship, it passed every check, but that person glances at the label before pressing the green button. Both facilities are fast. Both facilities are automated. The difference is whether a human eyeball is the last thing between "ready" and "released."

That is the entire distinction between continuous deployment and continuous delivery — and the choice of which door you install matters enormously when the packages contain real people's personal data, payment information, and biometric video. Speed is not the goal here. The goal is that nothing goes out the wrong door by accident.

The confusion in this space almost always comes from the abbreviation "CI/CD," which collapses three distinct ideas into two letters. Before you can make a principled recommendation about what process fits a team guarding a research panel, you have to pull those three ideas apart and look at each one cleanly.

---

## What's actually happening

### Continuous Integration

CI is the oldest and least controversial of the three. The core idea: every developer merges their work into a shared branch frequently — multiple times a day if possible — and every merge triggers an automated build and test run. The point is to catch integration problems early, when they are cheap. The alternative — long-lived branches that diverge for weeks and then crash together — was called "integration hell" for good reason. CI is table stakes. Every serious software team runs it. It does not say anything yet about when or how you release.

In a glue-stack context like Interpret's, CI also means that when an AI-generated webhook handler or a Lovable-built sync job gets committed to version control, it immediately runs through static analysis, secret scanning, and the test suite before anyone could accidentally deploy it. The pipeline catches the AI's mistakes the same way it catches a human's.

### Continuous Delivery

Continuous delivery adds one thing on top of CI: every change that passes the automated pipeline is brought to a state where it *could* be deployed to production at any moment. "Could be" is the key phrase. The release itself is a deliberate human act. A product manager, a team lead, or an operations owner looks at what is staged and presses a button. The automation does everything except that final step.

This matters because it separates two questions that are often conflated: "Is this change safe to ship?" (answered by the pipeline) and "Is right now the right moment to ship it?" (answered by a human). Those are different questions. A change can be technically clean but poorly timed — shipping a new participant-data sync right before a major study launch, for instance, is a risk a pipeline cannot evaluate.

### Continuous Deployment

Continuous deployment removes that human button entirely. Every change that passes the pipeline ships to production automatically, without any human review of the specific release decision. This is genuinely powerful for the right context: a large team with very high test coverage, mature rollback infrastructure, a risk profile where most changes are low-stakes, and the throughput to justify removing the pause. Companies like Netflix and Etsy have written extensively about running hundreds of deploys a day this way.

The implicit assumption underneath continuous deployment is that your automated checks are thorough enough that the human gate adds more friction than protection. That is sometimes true. It is rarely true for a small team whose integration layer includes AI-generated code, live participant PII, incentive payment flows, and biometric video — all wired together with webhooks and sync jobs that were never formally tested for every edge case.

### The state machine your change lives inside

```mermaid
stateDiagram-v2
    [*] --> InDevelopment : developer commits

    InDevelopment --> CIPipeline : push to branch / open PR

    CIPipeline --> Failed : tests / scan / lint fail
    Failed --> InDevelopment : fix and re-push

    CIPipeline --> ReadyToRelease : all checks pass\n(artifact promoted to staging)

    ReadyToRelease --> HumanGate : change touches PII,\nmoney, or biometric video
    ReadyToRelease --> AutoRelease : low-risk non-participant\nchange (config docs, UI copy)

    HumanGate --> Released : owner approves
    HumanGate --> Blocked : owner declines / defers

    AutoRelease --> Released : auto-transition\n(continuous deployment path)

    Blocked --> InDevelopment : revise or defer

    Released --> [*]

    note right of HumanGate
        THIS TEAM RUNS THIS PATH
        for all participant-data,
        payment, and biometric changes.
        The gate is a feature.
    end note

    note right of AutoRelease
        Future option ONLY for
        provably low-risk changes
        (non-participant, non-PII,
        non-money, non-biometric).
    end note
```

*Two paths from "ready" to "released": the left path (HumanGate) is where Interpret's GEG integration changes live now and for the foreseeable future; the right path (AutoRelease) is a future option only for the narrowest class of provably low-risk changes.*

### Why team size is the key variable

The case for continuous deployment scales with team throughput. If you are shipping fifty changes a day, a human gate on every one creates a queue that defeats the purpose of the automation. But a small team running a research panel is not shipping fifty changes a day to the integration layer. They are shipping, perhaps, a handful of meaningful changes a week. The human gate costs them almost nothing in speed. What it buys them is a moment of deliberate review — a chance to ask "is right now actually the right moment?" and "do I understand what this change does?" before real participant data flows through new code.

The maturity argument goes the other way too. Full continuous deployment requires extremely high confidence in your test suite, your rollback infrastructure, your monitoring, and your canary deployment tooling. A team that is still hardening AI-generated glue code does not yet have that confidence. Choosing continuous delivery is not a sign of an immature process — it is a sign of honest self-assessment about where the risk actually sits.

### The PanelOps parallel: decline-before-execute

Here is the insight that ties the deploy pipeline to the broader PanelOps philosophy: the human-approval gate on a deploy is structurally identical to the human-approval gate on an agent action. In PanelOps, before any AI agent can send a message to a participant, update a payment record, or trigger a survey, a human sees the proposed action and can decline it. The system does not ask for permission because it is unsure of itself — it asks because the action is consequential and irreversible, and a human with context should make the final call.

The deploy gate works the same way. The pipeline has already done everything automated tooling can do: it built the artifact, ran the tests, scanned for secrets, checked dependencies. The gate is not a check on whether the code compiles. It is a check on whether a human with operational context — someone who knows what studies are running, what vendors are mid-integration, what the support queue looks like — has seen this change and said "yes, now."

This is not bureaucracy. It is the same principle that makes surgical checklists valuable even for experienced surgeons. The pause does not exist because the surgeon is incompetent. It exists because consequential, partially-irreversible actions benefit from a moment of deliberate confirmation, and the cost of that pause is far lower than the cost of the mistake it prevents.

---

## The workflow (copy this)

A practical continuous delivery setup for Interpret's integration stack:

1. **Branch and PR**: developer (or AI coding tool) opens a pull request. The CI pipeline runs immediately on every push to that branch: lint, type-check, unit tests, integration tests against a stubbed external-API layer, secret scan, dependency vulnerability scan.

2. **PR review**: at least one human reviews the diff before merge. For AI-generated code, this review is not optional — the human is the check on the AI.

3. **Merge triggers staging deploy**: when the PR merges to main, the pipeline promotes the immutable artifact to staging automatically. No human decision needed here — staging is not production.

4. **Staging validation**: automated smoke tests run against staging. For participant-data flows, a manual walkthrough of the critical path happens before the change is considered release-candidate.

5. **Human gate — the approval step**: a designated release approver (the operations owner, a team lead, or the engineer who owns the integration) reviews what is staged, checks the timing (no major study running, vendor not in a maintenance window), and presses the deploy button. This is the gate.

6. **Production deploy**: the exact artifact from staging — not a rebuild — deploys to production. Deployment is logged with who approved, when, and what artifact SHA was deployed.

7. **Post-deploy verification**: automated health checks and a brief manual smoke test confirm the integration is live and behaving. Any anomaly triggers a rollback, not a fix-forward.

### Where the gate eventually relaxes — and where it never does

Some changes are genuinely low-risk: updating a typo in a UI label, changing a non-participant-facing config value, bumping a documentation page. For a mature team with good test coverage and monitoring, a human gate on every one of these creates noise without protection. The gate can, over time, be relaxed for changes that meet a strict definition: no participant data touched, no payment flow affected, no biometric data in scope, no external integration modified, and the change is trivially reversible.

The gate does not relax — ever — for:
- Any change to code that reads, writes, or transmits participant PII
- Any change to incentive or payment processing logic
- Any change to biometric video handling or storage
- Any change to OAuth/OIDC flows that govern panel member authentication
- Any change to webhook handlers that receive data from CRM or survey tools
- Any schema migration on participant-adjacent tables

The reasoning is not paranoia. It is that the cost of a mistake in these areas — a data leak, a double-payment, a biometric record sent to the wrong destination — is not a bug you fix in the next sprint. It is a breach-notification event, a compliance failure, or a trust violation with real people who consented to participate in research. The human gate before those changes is permanent policy, not a temporary scaffold.

---

## Produce the artifact

Write a one-page decision document (a memo, not a slide) addressed to the operations owner of Interpret's GEG integration stack. It should:

1. Define CI, continuous delivery, and continuous deployment in plain English — one crisp sentence each, no jargon.
2. State clearly which practice you are recommending and why, given the team size and the PII/money/biometric stakes.
3. Include the state-diagram from this lesson (or a simplified hand-drawn version) with the two paths labeled.
4. Name the two categories of change: those where the gate applies permanently, and those where it could eventually relax — with concrete examples from Interpret's stack for each.
5. Close with one sentence connecting this to the PanelOps principle: the same gate that guards a deploy guards an agent action.

This document should be written for a non-technical operations owner. No pipeline YAML, no CI tool names. The argument is operational, not technical.

---

## Pitfalls

**Treating the gate as a rubber stamp.** The human-approval step only has value if the approver actually looks at what is being released. A gate that gets clicked in two seconds, every time, without review is not a gate — it is theater. The operations owner needs to know what questions to ask: What does this change? What integrations does it touch? What happens if it goes wrong?

**Confusing "automated" with "continuous deployment."** Everything in continuous delivery is automated except the release decision. Continuous delivery pipelines are just as automated as continuous deployment pipelines. The word "continuous" in continuous delivery refers to the state of readiness, not to the automatic release.

**Letting the gate list grow stale.** The categorization of "always-gated" versus "eventually-relaxable" changes needs to be a living document. As the integration estate changes — new vendors, new data types, new AI-generated components — the gate criteria need to be reviewed. A change category that was low-risk six months ago may not be low-risk after a new biometric integration.

**Building the gate into the wrong place.** The approval gate should be in the pipeline tooling (GitHub Actions environment protection rules, a Slack-based approval bot, a deployment tool like Argo CD or Spinnacle with manual promotion gates), not in a person's head. "We just all know to check with Sarah before deploying" is not a gate — it is a single point of failure that disappears when Sarah is on vacation.

**Using continuous deployment as aspiration theater.** Sometimes teams adopt continuous deployment because it sounds more mature, without actually having the test coverage or rollback infrastructure to support it. The result is fast deploys and slow recoveries. Continuous delivery is not a stepping stone to continuous deployment — for many teams and many risk profiles, it is the right permanent answer.

---

## Terms used

**Continuous Integration (CI):** The practice of merging developer changes to a shared branch frequently, with each merge triggering an automated build and test run. Catches integration problems early.

**Continuous Delivery:** An extension of CI where every passing change is brought to a releasable state automatically, but the actual release to production requires a deliberate human decision.

**Continuous Deployment:** An extension of CI where every passing change ships to production automatically, without a human release decision. Appropriate for high-throughput teams with mature rollback infrastructure and high test confidence.

**Human-approval gate:** A mandatory pause in the deploy pipeline where a designated human must explicitly approve before a change proceeds to the next environment, typically production.

**Release candidate:** An artifact that has passed all automated checks and is ready for production deployment, pending the human approval gate.

**Decline-before-execute:** The PanelOps principle that any consequential or irreversible action — whether an agent action or a production deploy — requires a human to see the proposed action and explicitly approve it before it runs.

**Immutable artifact:** A build output (container image, zip package) that is produced once, tagged with a unique identifier, and promoted through environments without being rebuilt. What you tested is exactly what you ship.

**Environment protection rules:** Pipeline configuration (e.g., in GitHub Actions) that prevents a deployment from proceeding to a protected environment (like production) without explicit approval from designated reviewers.

---

## Going deeper

The most important thing to read in this space is not a tool's documentation — it is Jez Humble and David Farley's *Continuous Delivery* (2010), which defined the term and laid out the argument for the human gate with more rigor than anything since. The core insight from that book: "the goal of continuous delivery is to make deployments — whether of a large-scale distributed system, a complex production environment, a large-scale open source project, or an embedded system — a low-risk, frequent, cheap, push-button process."

Low-risk is the operative word. For Interpret's stack, low-risk includes the human gate. The gate is not evidence that the process is immature or that the team lacks confidence. It is evidence that the team understands where the real risk sits and has placed a deliberate control at that exact point.

The next layer to explore is GitHub Actions environment protection rules, which let you encode the gate in version-controlled configuration rather than tribal knowledge. An environment named `production` with required reviewers set to the operations owner is a gate that exists in the repository, gets reviewed in pull requests, and is auditable in the deployment log. That is the right place for it.

Finally: the conversation about where the gate relaxes is worth having explicitly with the operations owner, not just internally among engineers. The owner of the integration estate should be the one who decides which changes earn automatic promotion and which require her sign-off. Handing her that decision — and building the tooling to support whatever she decides — is what it looks like to treat operational safety as a shared responsibility rather than a technical afterthought.
