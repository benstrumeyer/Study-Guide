# L08 — Integrating Models into the Lifecycle

> **A threat model that lives in a folder is a threat model that lies to you**: the system has changed, the model has not, and every decision it records is now about a system that no longer exists.

**Tier:** Advanced  ·  **Lesson handle:** One earlier model integrated — a change-trigger checklist, the threat-decision list attached to a design doc or PR, at least two findings converted into homes (ticket + owner, test, or CI rule), plus three specific improvements to a peer's threat model.

---

## Intuition

Think about what happens to a building's blueprints over decades of use.

The original architectural drawings are meticulous. Every load-bearing wall, every egress route, every fire suppression line is documented. The building gets built according to them, and then — because the building is alive and people use it — things change. A wall gets removed to open a floor plan. A server room replaces a storage closet. A new HVAC intake punches through what was once an exterior wall, now adjacent to a parking structure. A tenant runs ethernet cable through a fire stop.

In one version of this story, every renovation goes through the official redlining process: the blueprints get updated, the as-built drawings track reality, and a structural engineer signs off on anything load-bearing. In the other version, the original blueprints get framed and hung in the lobby as a kind of heritage artifact. Beautiful. Accurate as of 1987. Useless and actively misleading for anyone who needs to know what the building actually is today.

Most organizations' threat models are the framed lobby blueprint. They were accurate at launch. The system has been through twelve feature releases, two infrastructure migrations, and three acquisitions' worth of new integrations. The threat model still says "users authenticate via username/password." The system has offered SSO for two years. The model is not just out of date — it is a liability, because it signals a decision was made when no decision has actually been revisited.

Now think about a different analogy. Your house has a smoke detector. It is wired into the house's electrical system and tested quarterly. When there is smoke, it screams. It is not a note on the refrigerator that says "remember to sniff for smoke before bed." It is not a log entry from 2019 that says "we reviewed fire risk and determined smoke detectors are a good idea." It is a live sensor, wired into the thing it is protecting, that responds to real conditions automatically.

This is what a threat model integrated into a lifecycle looks like. The model is attached to the design doc — it sits next to the thing it governs. It has a list of conditions that would trigger a revisit. When a qualifying change is proposed, the process routes it through a lightweight review before it ships. Findings have owners and homes: a ticket that must close, a test that must pass, a CI rule that must not regress. The model tracks reality because it is structurally obligated to.

The goal of this lesson is to wire your threat model into the house. Not to produce a more thorough report. To make the thing alive.

---

## What's actually happening

### Attaching the model to the design doc or PR

A threat model that exists as a separate document, in a separate folder, maintained by a separate team, is a threat model that no one will consult when making decisions about the feature it describes. The physical distance between the model and the decision point is not just inconvenient — it is a structural guarantee that the model will be ignored.

The first integration move is embarrassingly simple: put the threat-decision list in the design doc. Not linked from the design doc. In it. A section called "Threat decisions" or "Security considerations" that contains the actual table of threats and dispositions from the review session. When an engineer reads the design doc to understand how the feature works, they read the threat model. When a reviewer comments on the design doc, they can comment on the threat model. When the design doc gets updated because the feature changed, the threat model section is right there, demanding to be updated alongside it.

For changes that arrive as pull requests rather than design docs — small features, refactors with security impact, configuration changes — the same principle applies. The PR description includes the relevant threat decisions: what was considered, what was mitigated, what was accepted and why. A reviewer who cannot see the threat model cannot verify that the implementation matches it.

This is not bureaucracy. The two-paragraph "Security considerations" section in a design doc takes ten minutes to write if you ran a proper Rung 5 feature threat review. Its value is not the documentation — it is that it forces the question to be asked before code is written, and it anchors the question for everyone who comes after.

### Change-triggered gating: which changes move the threat picture

The strongest objection to integrating threat modeling into the lifecycle is the tax argument: if every change requires a security review, the team grinds to a halt, engineers route around the process to stay productive, and you have replaced real security work with theater. This objection is entirely correct and must be answered directly.

The answer is gating by change type, not by change existence. The threat picture of a system changes when certain specific things change. It does not change when other things change. A security review gate that cannot distinguish between the two is useless and will be abandoned.

The changes that move the threat picture — the ones that warrant a fresh review — cluster into recognizable categories:

**New external input.** Any time the system starts accepting data from a source it did not previously accept data from, the attack surface grows. A new API endpoint, a new file upload field, a new webhook receiver, a new message queue consumer — all of these are new attacker-controlled inputs that deserve fresh STRIDE analysis.

**Authentication or authorization change.** Any change to how the system establishes who a requester is, or what they are allowed to do, touches the most critical controls in the model. New login flow, new OAuth scope, new role, removed permission check, changed session lifetime — these need review because the controls protecting every other threat often depend on auth being correct.

**New data store.** When the system starts persisting data somewhere new — a new database, a new cache, a new S3 bucket, a new queue — questions of confidentiality, integrity, and access control are freshly opened. What is sensitive in that store? Who can read it? Can it be tampered with? These are not questions that carry over automatically from the old stores.

**New integration.** A new dependency on an external service, a new third-party SDK, a new upstream API — each adds a new trust boundary. What is the system now trusting? Under what conditions? What can that dependency do to the system if it misbehaves or is compromised?

**New trust boundary.** Any architectural change that moves where trust zones meet: a service getting split out behind an API gateway, a previously internal service getting exposed externally, a new admin interface, a new background worker with elevated privileges.

**Any change to how secrets or credentials are handled.** Changes to where keys live, how they rotate, who can access them, or how they flow through the system are always in scope.

This list is a checklist, not a heuristic. The right way to use it is to maintain it explicitly as part of the model's living documentation, and to classify proposed changes against it as a routine part of the development process — ideally in the PR template or the design doc template so that it happens automatically.

### Saying explicitly what does not need review

This is the move most teams skip, and it is what separates a sustainable process from a tax.

For every category in your change-trigger checklist, there is a corresponding category of changes that explicitly do not require a new review. Write those down too.

A CSS change does not require a security review. A refactor that moves code between files without changing behavior does not require a security review. Adding a unit test does not require a security review. A dependency version bump that patches a known CVE already in your accepted-risk log does not require a new design-level review (though it does need to close the relevant finding). A localization string change does not require a security review.

When you write the exemptions down, two things happen. First, engineers know they can ship the easy thing without routing it through the process, which eliminates the perception of tax for the vast majority of changes. Second, you create an implicit accountability structure: if someone tries to use an exemption for a change that isn't actually exempt, the checklist exposes the reasoning gap.

The exemption list is not a loophole. It is the thing that makes the trigger list credible. A gate that admits everything provides no signal. A gate that admits the right things, and demonstrably exempts the rest, provides a lot.

### Living artifact: the model tracks reality

A threat model is not a snapshot. It is a commitment that the analysis tracks the system as the system evolves. This sounds obvious and is almost universally ignored.

The practical mechanism is a revisit cadence attached to the model document itself. Every threat model should have, in its metadata or its final section, a set of revisit conditions: "Revisit this model when: (a) any item on the change-trigger checklist fires, (b) a finding in the accepted-risk column reaches its review date, or (c) a significant incident occurs that the model did not anticipate."

The revisit on change trigger is the routine case: whenever a qualifying change is proposed, someone with context updates the relevant section of the model before the change ships. This does not mean rewriting the whole model. It means adding a row to the threat table if the change introduces a new threat, updating a disposition if a previous decision no longer holds, and marking stale sections as stale so they get addressed.

The revisit on review date is for accepted risks. When a team decides to accept a risk — to ship knowing a threat is real and unmitigated — they should record not just who owns the decision but when it gets revisited. Accepted risks are not eternal decisions. The system changes. The threat landscape changes. What was acceptable risk for a beta product with three users may be unacceptable risk for a product with a million. The review date is the mechanism that prevents accepted risk from quietly becoming forgotten risk.

The revisit on incident is the most valuable and most painful. When something goes wrong in production, the right question is not just "what failed" but "what did our threat model say about this." If the model did not anticipate the incident, that is a signal: either the scope was too narrow, or a persona was under-modeled, or a boundary was missing, or assumptions were wrong. The incident is free information about what the model missed. Use it.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Attached: attached to design doc or PR
    Attached --> Living: change-trigger checklist and revisit dates set
    Living --> Stale: system changes without a matching review
    Stale --> Living: revisit triggered, findings updated
    Living --> [*]: feature retired
```
*A threat model has exactly one status at a time — the revisit conditions are what move it out of Stale before it becomes a fossil.*

### Connecting findings to homes

A threat model that produces a list of threats and nothing else has produced a document. A threat model that produces a list of threats with actions has started to produce security.

Every finding that is not explicitly accepted needs a home. A home is the concrete place where the finding lives so it gets acted on. There are three canonical homes, and each has a different function:

**A ticket with an owner.** The finding becomes a work item in the team's issue tracker. It has an assignee who is accountable for it, a description of what needs to be built or changed, a link back to the threat model entry that generated it, and an acceptance criterion that makes it clear when it is done. The ticket is how the finding survives the sprint it was created in. Without a ticket, findings live in meeting notes and get forgotten.

**A test in the test suite.** The finding becomes an automated test that verifies the control is in place. This is the most durable form of home for a mitigated threat. A test that checks "unauthenticated requests to /admin return 403" will continue to check that for as long as the test suite runs — which is to say, forever, automatically, with every build.

```python
def test_admin_endpoint_rejects_unauthenticated_requests():
    response = client.get("/admin/users")
    assert response.status_code == 403
```
*This is the regression guard for finding T-01 in the finding-to-home mapping below — it fails the build the moment the check is removed, not just when someone notices.* A test that checks "the export function does not include password_hash in the response fields" will catch a regression if someone touches that code two years from now. The test is not documentation of the decision. It is a regression guard: it will tell you if the decision ever gets undone.

**A CI rule.** For classes of threat that map to static patterns — SQL injection, hardcoded credentials, known-vulnerable dependency versions — the finding can become a SAST rule or a dependency scanning policy in CI. This is different from a test in that it is a guardrail: it prevents the class of threat from being reintroduced anywhere in the codebase, not just in the specific place the finding was found. A CI rule that fails the build on `eval(userInput)` does more work than a code review comment on a single PR.

Accepted risks are the fourth case. They also need a home, and it is the decision record: the written note in the threat model that says what was decided, why, who is the risk owner, and when it gets revisited. An accepted risk without a decision record is a hidden risk. It exists, but no one will know to revisit it, and no one can reconstruct the reasoning when the system changes.

The mapping from finding to home should be mechanical. After every review session, before the session is considered complete, someone runs through every non-accepted finding and confirms it has a home. This takes five minutes and is the difference between a threat model that reduces real risk and one that produces paperwork.

### Reviewing others' models: what to look for

At the advanced level, you will be asked to review threat models that others have produced. This is high-leverage work and needs its own discipline.

The most common failures in peer threat models are not wrong answers — they are missing questions.

**The missed boundary.** The diagram shows data flowing from user to service to database, with a trust boundary at the user-to-service edge. But there is also an admin API, used by the deployment pipeline, with no boundary drawn. Or the service calls a third-party analytics endpoint, and that call crosses a real boundary that was never marked. Walk the diagram looking for every place data leaves or enters a component that is not under the team's full control. If there is no boundary there, ask why.

**The ignored persona.** The model considered the external attacker and the anonymous internet user. It did not consider the authenticated user who is malicious rather than confused. It did not consider the insider: the employee, the contractor, the person who has legitimate access to the deployment pipeline. It did not consider the supply-chain attacker who controls a dependency. Ask: who is a realistic adversary for this system that the personas section does not name?

**The fake accept.** A threat disposition of "accept" should be accompanied by a rationale: why is this risk tolerable, what is the exposure if it materializes, who is accountable for that exposure, and when does the decision get revisited. A "accept" with no rationale is not a decision — it is a deferral that has been dressed up as a decision. Ask: what would have to be true for this accept to become unacceptable? If the owner cannot answer that, the accept is fake.

**The unverifiable mitigation.** A mitigation that says "we will validate all input" or "we will make sure tokens expire" is not a verifiable control. It is an intention. Ask: how would you know if this stopped being true? If the answer is "we would notice during code review," that is not a regression guard. Push for a test or a CI rule.

**The scope that excludes the hard part.** Sometimes a threat model's scope statement is honest: "This model covers the payment API and explicitly excludes the fraud detection system." Sometimes the scope statement is avoiding a difficult conversation: "This model covers the data pipeline and does not consider the internal admin tooling that has write access to the same database." Audit the scope against the actual system. If the model is scoped around the hard part, name it.

When reviewing, the goal is not to rewrite the model. The goal is to produce three to five specific, actionable improvements: "Add a trust boundary between the deployment pipeline and the production database." "Add a persona for malicious authenticated user." "Replace the accept on T-07 with a decision record that names an owner and a review date." These are contributions to the model. Rewriting it wholesale disrespects the work that produced it and loses the context embedded in the original decisions.

---

## The workflow (copy this)

**1. Attach the model to the design doc or PR.**
Open the design doc or PR description. Add a "Threat decisions" section. Paste in the threat-to-decision table from the feature threat review (Rung 5). If no review exists yet, run one before continuing. The section should include: the scope of the review, the threats identified, and the disposition for each (mitigate / accept / eliminate / transfer). This section lives in the design doc permanently and gets updated when the feature changes.

**2. Write the change-trigger checklist.**
Below the threat decisions section (or in a separate living-model document), write the change-trigger checklist for this feature or service. Format: a two-column table. Column one: "Changes that trigger a new review." Column two: "Changes that are explicitly exempt." Use the categories from the lesson — new external input, auth/authz change, new data store, new integration, new boundary, credential handling change — as your starting point and adapt to the specifics of the system. The exemption list is as important as the trigger list.

**3. Classify a recent change list against the checklist.**
Pull the last ten to twenty merged PRs for the relevant service. For each one, classify it: trigger or exempt. Ask: should any of these have gone through a review that didn't? If yes, note that the model may have drifted from reality, and schedule a catch-up review for the affected areas. This step calibrates the checklist — if everything is triggering or nothing is triggering, the checklist is miscalibrated.

**4. Convert findings into homes.**
For every open finding in the threat-to-decision table — every threat that was not accepted — assign it a home. Write the home next to the finding in the table. Ticket: include the tracker ID and the owner's name. Test: include the test file path and a one-line description of what it checks. CI rule: include the tool name and the rule identifier. Accepted risk: include the decision record fields (rationale, owner, review date). Do not close this step until every finding has a home.

**5. Set a revisit cadence.**
At the top of the model document (or the design doc's threat section), write three revisit conditions:
- "Revisit when any item on the change-trigger checklist fires for a proposed change to this service."
- "Revisit accepted risks on: [date, one year from now or when the risk owner specifies]."
- "Revisit if an incident occurs that the model did not anticipate."

Put the accepted-risk review date in the team's calendar or issue tracker as a reminder. Without this step, the living artifact commitment is aspirational rather than structural.

**6. Review a peer's model and list three improvements.**
Find a threat model produced by someone else on the team — or a model from a different feature that touches the same system. Read it through the five lenses from the lesson: missed boundaries, ignored personas, fake accepts, unverifiable mitigations, scope avoiding the hard part. Produce a list of three to five specific, actionable improvements, written as concrete changes to the model (not as general concerns). Deliver this as a comment on the model document or as a short written note. Do not rewrite the model.

---

## Produce the artifact

Below is the template for the two core artifacts of this lesson. Fill them in for a real feature or service you work on.

```
# Threat Model Integration — [Feature / Service Name]
Last updated: [Date]
Owner: [Name]
Revisit conditions:
  - Any change-trigger item fires (see checklist below)
  - Accepted risks reach review date (see per-row dates below)
  - Incident that the model did not anticipate

---

## Change-Trigger Checklist

| Changes that TRIGGER a new review          | Changes that are EXEMPT                    |
|--------------------------------------------|--------------------------------------------|
| New API endpoint or external-facing route  | Refactor with no behavioral change         |
| New file/data accepted from external input | CSS / copy / localization change           |
| Any change to authentication logic         | Adding or updating unit tests              |
| Any change to authorization / permissions  | Patching a dep for a CVE already in tracker|
| New data store (DB, cache, queue, file)    | Internal rename / code move                |
| New third-party service or SDK integrated  | Documentation-only change                  |
| New service exposed beyond current boundary| Logging format change (no new data fields) |
| Any change to how secrets/keys are handled | Build tooling / CI config (no new inputs)  |
| [Add system-specific rows as needed]       | [Add system-specific exemptions as needed] |

Calibration note: If the last 20 PRs were all triggers or all exempt, revisit the checklist.

---

## Finding-to-Home Mapping

| ID   | Threat (short)                           | Disposition | Home                                               | Owner       | Review Date |
|------|------------------------------------------|-------------|----------------------------------------------------|-------------|-------------|
| T-01 | [e.g. Unauth access to /admin endpoint]  | Mitigate    | Test: tests/security/test_admin_auth.py — 403 check | [Name]      | —           |
| T-02 | [e.g. SQL injection via search param]    | Mitigate    | CI: SAST rule — parameterized-query enforcement    | [Name]      | —           |
| T-03 | [e.g. Export includes PII fields]        | Mitigate    | Ticket: PROJ-1234 — strip PII from export response | [Name]      | —           |
| T-04 | [e.g. Rate limit on password reset]      | Mitigate    | Test: tests/security/test_rate_limit.py            | [Name]      | —           |
| T-05 | [e.g. No alerting on admin action]       | Accept      | Decision: low-volume internal tool, revisit at    | [Name]      | 2026-01-15  |
|      |                                          |             | scale; owner [Name]                                |             |             |
| T-06 | [e.g. Dep X has known CVE]              | Mitigate    | Ticket: PROJ-1235 — upgrade dep X to >=Y.Z         | [Name]      | —           |

Notes:
- Every non-accepted finding must have a ticket ID, test path, or CI rule — not an intention.
- Every accepted finding must have an owner and a review date.
- After each finding is resolved (ticket closed / test passing / CI rule live), mark it CLOSED here.

---

## Peer Review Notes (for a model you reviewed)

Model reviewed: [Link / identifier]
Reviewer: [Name]
Date: [Date]

Improvements identified:
1. [Specific, actionable: e.g. "Add a trust boundary between the deploy pipeline (CICD-01)
   and the production DB (DS-02) — the pipeline has write access and this boundary is missing."]
2. [Specific, actionable: e.g. "Add a malicious authenticated user persona — the model only
   models anonymous external attackers; insider misuse is not addressed."]
3. [Specific, actionable: e.g. "T-09 disposition is 'accept' with no rationale, owner, or
   review date — convert to a decision record or re-open for mitigation."]
```

---

## Pitfalls

**Pitfall 1: Model created once and fossilized.**
The tell: the threat model has a single creation date, no revision history, and describes the system as it existed at launch. References to features that have since changed or been removed are still present. The team vaguely knows the model exists but does not reference it when making decisions.
Fix: Add three revisit conditions to the model document. Schedule the first accepted-risk review date. Put the change-trigger checklist in the PR template. The model has no way to stay alive unless there is a structural mechanism that forces the update — good intentions are not enough.

**Pitfall 2: Gating everything (security tax) or gating nothing (security theater).**
The tell (tax): every PR triggers a mandatory async security review, engineers wait days for approval on trivial changes, the process becomes a bottleneck and a source of resentment. The tell (theater): the security review checkbox is on every PR template but has never blocked a merge; it is equivalent to the "did you think about security?" checkbox that everyone checks yes.
Fix: Write an explicit, calibrated change-trigger checklist with a real exemption list. Test the checklist against recent PR history to confirm it is discriminating: some triggers, many exemptions. Gating is only credible if it exempts the easy things clearly.

**Pitfall 3: Findings with no owner or home.**
The tell: the threat model table has a disposition column filled with "mitigate" and an empty or vague notes column. There are no ticket IDs, no test references, no CI rule names. Six months later, the mitigations were never built, and no one can tell from the model whether they were.
Fix: The review session is not complete until every non-accepted finding has a home. Run the five-minute sweep: go through each finding, confirm the home exists (ticket ID is live in the tracker, test file path exists, CI rule is named and active), and record it in the table. An intention is not a home.

**Pitfall 4: Not revisiting when the system changes.**
The tell: the system has had three new integrations, a new authentication provider, and a new data export feature since the threat model was last touched. The model's diagram and threat table describe the original architecture. No one flagged the changes against the trigger checklist.
Fix: Put the change-trigger checklist somewhere engineers actually see it: in the PR description template, in the team's definition of done, in the design doc template. The checklist only works if it is part of the workflow, not a separate document someone has to remember to find.

**Pitfall 5: Treating SAST or dependency scanning as a substitute for design-level review.**
The tell: "We have SAST in CI" is offered as the reason a design-level threat review is not necessary. Or the reverse: the team has a thorough design review process but no automated enforcement, so mitigations regress silently.
Fix: SAST and dependency scanning are finding homes — they are where you put certain categories of finding so they are enforced automatically. They are not a replacement for the design-level conversation about what threats exist in the first place. A SAST tool cannot tell you that you designed a trust boundary in the wrong place. The two activities complement each other: design review identifies the threats, automated tools enforce the controls and catch regressions.

**Pitfall 6: Rewriting a peer's model instead of improving it.**
The tell: the reviewer returns a nearly complete rewrite of the threat model. The original threat IDs are gone, the original dispositions are replaced, and the original author's context and reasoning have been discarded. The reviewer has done more work and produced less value.
Fix: Peer review of a threat model is additive. The goal is specific, actionable improvements: a missing boundary, a missing persona, a fake accept that needs a decision record. Improvements are numbered, described concretely, and delivered as changes to the existing model. If you find yourself rewriting more than adding, you have overstepped. Surface the significant gaps and let the owner address them.

---

## Terms used

- **Living artifact** — a threat model kept up to date as the system changes, rather than a one-off document filed at launch and forgotten.
- **Change trigger** — a kind of change (new external input, auth change, new data store, new integration, new boundary) that warrants a fresh threat review because it moves the threat picture.
- **Gating** — requiring a threat review for changes that move the threat picture while explicitly exempting those that do not; the gate only works if the exemptions are as well-defined as the triggers.
- **Design doc** — a written feature design to which a lightweight threat model is attached, so threats sit next to what they govern and are visible to everyone reading the design.
- **Finding home** — the concrete place a threat-model finding lives so it is acted on: a ticket with an owner, a test in the test suite, or a CI rule that enforces the control automatically.
- **Regression guard** — a test or CI check that fails if a previously fixed issue is reintroduced; the durable form of an enforced mitigation.
- **SAST (static application security testing)** — automated source-code scanning for security flaws, wired into CI as a guardrail for finding classes of vulnerability that map to code patterns.
- **Dependency scanning** — automated checking of third-party components for known vulnerabilities, run in CI to catch the moment a used version is flagged.
- **CI (continuous integration)** — the automated build-and-check pipeline where security tests and scans can enforce mitigations continuously rather than by human review.
- **Threat model review** — a structured examination of a threat model produced by someone else, with the goal of identifying specific improvements rather than rewriting the work.
- **Secure SDLC** — a software development lifecycle with security activities integrated throughout — not bolted on at the end — including threat modeling, automated scanning, and security-aware design review.
- **Decision record** — a written note capturing a risk decision: what was decided, why, who owns it, and when it gets revisited; the required companion to every accepted-risk disposition.
- **Risk owner** — the named person accountable for an accepted risk and its revisit; without a named owner, accepted risk becomes invisible risk.
- **Accepted-risk library** — a record of prior accepted-risk decisions that can be reused across similar features, preventing the same decision from being remade in isolation every time.
- **Disposition** — the chosen response to a ranked threat: mitigate, eliminate, transfer, or accept; a disposition without a home or a decision record is incomplete.

---

## Going deeper

**Read:**
- The Threat Modeling Manifesto (threatmodelingmanifesto.org) for the values that motivate living models over filed snapshots — particularly the principle of continuous refinement over a one-time exercise.
- OWASP's guidance on threat modeling in the SDLC for concrete examples of how design review integrates with agile sprint cycles.
- Any writing on shift-left security that distinguishes automated guardrails (SAST, dependency scanning, secure defaults) from design-level review — the goal is to understand what each layer can and cannot catch, so you assign findings to the right home.

**Practice:**
- Take the last ten merged PRs in a service you work on. Classify each against the change-trigger categories from this lesson. Were any changes made that should have triggered a review and didn't? If yes, update the model for the relevant areas.
- Write a change-trigger checklist for a real service — not a hypothetical one. Get it reviewed by someone who ships code for that service. Calibrate it until the exemption list is as specific as the trigger list.
- Identify one accepted-risk item in an existing model that has no review date. Assign it a date and an owner. Watch whether it gets revisited.

**Bridge to Rung 9:**
This lesson wires one model into one team's lifecycle. Rung 9 is the question: how do you get a whole team — many engineers, many features, varying levels of security fluency — to do this consistently? The answer requires reusable scaffolding (diagram conventions, prompt sheets, templates that embed the change-trigger checklist automatically), defaults that reduce the per-feature burden, and the ability to recognize security theater when the practice starts to drift. If this lesson gave you a personal operating procedure, Rung 9 gives you a team operating system.
