# Lesson 4 — Definition of Ready and Definition of Done: Shared Quality Gates

> **Two words everybody uses and nobody agrees on**: "ready" and "done" carry different meanings for every person on a team until the team writes down exactly what those words mean — these two checklists do that work.

**Tier:** Novice  ·  **Lesson handle:** A Definition of Ready (5–7 checks) and Definition of Done (5–7 checks) for one real team, plus a walkthrough of one backlog item through both gates, naming where it fails each.

---

## Intuition

Imagine a road trip with four people. Someone texts the group chat: "I'm almost ready." One person reads that and thinks five minutes. Another assumes twenty. A third figures the sender means ready to pack, not ready to leave. The fourth decides to grab coffee since there's clearly time.

When the car is supposed to leave at 9:00, three people are standing in the driveway at 9:05 and the fourth is still in the shower, because "almost ready" meant something different to every reader. Nobody lied. Nobody was careless. The word just wasn't pinned down.

Software teams do this constantly. "Is that story ready for the sprint?" — "Yeah, pretty much." "Is that ticket done?" — "It's done on my end." These answers feel honest to the person giving them. But "pretty much ready" might mean the acceptance criteria are written but nobody knows what the third-party API returns on an error. And "done on my end" might mean the code compiles and passes one happy-path manual test, while review, automated tests, staging deployment, and documentation are still untouched.

The Definition of Ready and the Definition of Done are the team's written agreement about what those two words mean. They're not methodology law handed down from a framework. They're a shared vocabulary the team writes together so that everyone is reading the same definition when they say the word.

The Definition of Ready (DoR) is the gate a backlog item must pass through before the team commits to it in a sprint. It answers: "Is this story safe to pick up?" The Definition of Done (DoD) is the gate work must pass through before it counts as finished. It answers: "Is this story actually complete, or just mostly-complete in someone's head?"

Both gates address the same root problem: invisible work. Work that exists but isn't accounted for. When invisible work surfaces in the middle of a sprint, or worse, in a pile at the end of a quarter, it disrupts flow, erodes trust in estimates, and quietly exhausts the team. Making the gates explicit makes the work visible and plannable.

---

## What's actually happening

### The problem these gates solve

Every team has a gap between what it says and what it means. In the absence of explicit agreements, each person fills the gap with their own private definition. This isn't a character flaw — it's just how language works when context is assumed but not stated.

The cost of that gap compounds over time. A story enters a sprint without clear acceptance criteria, and midway through a developer realizes they've been building the wrong behavior. A story gets marked "done" before it's been through code review, and review comments surface breaking changes the day before release. A stakeholder sees "12 stories done this sprint" and assumes they're shippable; the team knows three of them still need integration testing, but nobody said that out loud.

Both the Definition of Ready and the Definition of Done are pre-commitments. The team agrees, at a calm moment when there's no immediate pressure, what the bar is. Then, when the pressure is on, the checklist holds the line.

### Definition of Ready: the gate before commitment

The Definition of Ready specifies what must be true about a backlog item before the team agrees to pull it into a sprint. Think of it as the intake checklist for a surgical ward: the patient doesn't go into the operating room until the prep work is done, because half-prepared patients cause problems during surgery that are far more expensive than delaying admission.

A typical DoR has five to seven checks. The exact list belongs to the team, but here are the categories that almost always belong on it:

**Value is clear.** The story should explain what user or business need it addresses. If a developer reads it and can't answer "why does this matter?", it's not ready. This isn't bureaucracy — it's the minimum context a person needs to make good decisions while building.

**Acceptance criteria exist.** The story should specify observable conditions that confirm it's working correctly. "User can reset password" is not acceptance criteria. "User receives a reset email within 60 seconds, the link expires after 24 hours, and submitting an unknown email shows a generic confirmation message rather than disclosing account existence" is acceptance criteria. These don't have to be exhaustive test scripts, but they have to be specific enough to drive a conversation if the developer has a question, and to anchor what "done" means for this particular story.

**Dependencies are known.** If this story depends on another team's API, a design asset, a legal sign-off, or a story not yet completed — those dependencies should be identified and either resolved or have a clear path to resolution before the sprint starts. Discovering a blocked dependency mid-sprint is one of the most common causes of sprint failure.

**Small enough for one iteration.** A story that will take three or four weeks to complete can't be completed in a one- or two-week sprint. That means the team can never call it done within the timebox, which defeats the whole point of the sprint. Stories that are too big belong back in refinement to be split. The DoR makes "small enough" a named requirement rather than an afterthought. (This connects directly to rung 5, where you'll learn the patterns for splitting well.)

**No blocking unknowns.** There's a difference between "we know roughly how to do this" and "there's a question about this that could invalidate our approach entirely." If there's a significant technical or business unknown that could send the work sideways, the right move is a spike — a short, timeboxed investigation whose outcome is knowledge, not shippable code — before the story enters a sprint. A spike resolves a specific question ("can we integrate with this third-party service?") and produces a conclusion ("yes, here's how / no, here's why not"). The DoR check is: has that spike happened? If yes, carry on. If no, the story isn't ready — add the spike to the backlog, do it first, then re-evaluate.

```mermaid
flowchart TD
    A["Technical/business unknown\nthat could invalidate the approach"] --> B{"Is it actually\nblocking?"}
    B -- No --> C["Not a DoR blocker —\nproceed"]
    B -- Yes --> D{"Has a spike already\nresolved the question?"}
    D -- Yes --> C
    D -- No --> E["Not ready:\nadd spike to backlog,\nrun it, then re-evaluate"]
```

**A blocking unknown is not a reason to guess — it's a reason to spike first and re-check the DoR after.**

These checks are not hoops. They're the team's collective judgment about what information a person needs before they can do the work efficiently. When a story lacks any of these, the work stalls not because the developer is slow but because the answer to a necessary question isn't in the room.

### DoR's organizational purpose

The Definition of Ready gives the team standing to push back. Without it, saying "I don't think this story is clear enough to start" feels like a personal judgment call — maybe even an obstructionist move. With a DoR, it's not personal: "The story doesn't have acceptance criteria yet. Per our DoR, it's not ready. Let's finish defining it in refinement and bring it to the next sprint."

That shift matters enormously. It moves the conversation from "you're being difficult" to "we have a shared standard and this item doesn't meet it yet." The standard was agreed on in advance by everybody in the room, including the person who wrote the story.

The DoR is also what refinement sessions are for. Refinement (sometimes called backlog grooming) is the ongoing team practice of reviewing upcoming stories and pulling them to ready. It's the manufacturing prep work before the sprint begins — making sure the raw materials are actually ready to be worked. Teams that skip refinement consistently find themselves starting sprints with stories that aren't ready, and then losing days to questions that could have been answered before the sprint began.

### Definition of Done: the gate before "finished"

The Definition of Done specifies what must be true about a piece of work before the team counts it as complete. It's the quality bar that every story must clear.

A typical DoD also has five to seven checks. Again, the exact list belongs to the team, but the categories that almost always appear:

**Code reviewed.** Another team member has read the code, understood it, and either approved it or had their comments addressed. Review catches bugs, shares knowledge, and keeps the codebase coherent. A "done" story whose code hasn't been reviewed is a story that may have defects nobody has seen yet.

**Automated tests written and passing.** Whatever the team's testing strategy is — unit tests, integration tests, a targeted set of end-to-end tests — the story's tests exist and pass. If the team has a coverage standard, it's met. "It works when I run it manually" is not the same as "the tests run green in CI."

**Merged to the main branch.** The code isn't done if it's living in a long-lived feature branch that hasn't been integrated. Integration debt — branches that have diverged — is a real cost that gets paid when the branch finally merges. Done means merged, not "ready to merge."

**Deployed to the appropriate environment.** Depending on the team's deployment pipeline, done might mean deployed to a staging environment, to production, or to whatever the agreed-upon target is. A story that works locally but hasn't been deployed to staging is a story that might fail in staging for reasons that have nothing to do with the code itself. Done means deployed, not "works on my machine."

**Acceptance criteria verified.** The conditions written in the story were tested, and they pass. This is a direct link back to the DoR: you wrote the criteria before the story was started, and now you verify them before the story is closed.

**Documentation updated** (where applicable). If the feature changes user-facing behavior, or changes an API contract, or introduces a new configuration option — is the relevant documentation updated? Teams vary on this: some require it for every story, others only for interface-facing changes. What matters is that the team has an explicit agreement rather than hoping someone will remember.

### DoD's organizational purpose

The Definition of Done kills the lie that "done" is a feeling rather than a verifiable state.

Without a DoD, "done" means whatever the person closing the ticket thinks it means that day. On a good day, it means thoroughly finished. On a stressful day close to a sprint deadline, it means "I got the feature working and I'll clean up the tests later." The "later" almost never comes. The unfinished work doesn't disappear — it accumulates in a hidden backlog that the team isn't tracking or estimating.

With a DoD, "done" is a checklist. Either all the boxes are checked or the story isn't done. There is no "done on my end." There is no "mostly done." There is done — checklist passed — and not done. That's a much less comfortable place to work in the short term. It means some sprints end with stories that didn't make it across the line. It means having a direct conversation: "This story isn't done. It doesn't have tests." But it produces an honest picture of where things stand, which is the only foundation you can plan and forecast on.

### The invisible work failure mode

This is the most consequential thing to understand about the DoD, and it's worth spending real time on.

When a DoD is incomplete — when it omits testing, or code review, or deployment — the team is not actually skipping that work. They're just not scheduling it. The work doesn't go away. It piles up.

Imagine a sprint where six stories are "done" in the first sense: the features work locally. But none of them have been reviewed, tested properly, or deployed. In sprint terms, the team shipped six stories. In reality, the team has a pile of six untested, unreviewed, undeployed chunks of code that all need the same finishing work at the same time. When the quarter ends and there's a release push, all of that deferred work lands at once. The team suddenly has what looks like a "bug sprint" or "hardening sprint" — not because something went wrong, but because the real work was never accounted for in the definition of done.

This is the invisible backlog. Every "done" story that wasn't actually done carried invisible work with it. The team's velocity numbers looked healthy throughout the quarter because they were measuring a fictional definition of done. The crunch at release was predictable, had anyone been looking.

A complete DoD makes that finishing work visible and forces it to be planned. If review, testing, and deployment are part of done, they can't be deferred — they show up in capacity estimates, they block the story from being counted, and they force the team to think about testing infrastructure, deployment pipelines, and review practices as real work rather than assumed background activity.

This connects directly to estimation. Any work omitted from the DoD is work that can't be estimated, because it's not counted. Stories will consistently complete faster in the sprint than they do in reality — because reality includes the hidden work and the sprint didn't. This is one of the most common sources of velocity inflation and forecast unreliability. Rung 6 covers estimation in depth; for now, the principle is: you can't estimate what you don't name.

### Both gates are team agreements, not methodology law

Neither the DoR nor the DoD is handed down by Scrum or any other framework. The frameworks gesture at the concepts, but the content belongs to the team.

This means a startup building an internal prototype might have a DoD that says: code reviewed, manually tested on staging, merged. A team building financial software might have a DoD that adds: security review passed, audit log updated, compliance checklist signed off. A team with a large legacy system and no CI pipeline might have a DoD that includes: deployed manually, smoke test completed, rollback plan documented. None of these is wrong. They're calibrated to context.

The appropriate DoD is the minimum bar that lets the team say, honestly, "a user or the business could rely on this." That bar differs by domain, by deployment frequency, by regulatory requirements, and by team maturity.

What's not acceptable is a DoD shaped by wishful thinking rather than actual quality standards. A DoD that says "code written, seems to work" is not a quality gate — it's a formalization of corner-cutting. The team has to be honest about what "done enough to rely on" actually requires in their context, and then name all of it.

Similarly, a DoR that says "a ticket exists" is not a real gate. And a DoR so exacting that it requires design specs, legal sign-off, infrastructure pre-provisioning, and stakeholder sign-off before any story can enter a sprint will mean nothing ever gets in. Both gates need to be calibrated to "the minimum we need to not be blocked or surprised" rather than either perfunctory or aspirational.

### The spectrums, not binaries

Ready and done are not binary in the real world. Teams often find themselves in gray zones:

- The story has acceptance criteria but they're ambiguous on one edge case. Ready? Probably — if the team can answer the ambiguity quickly in planning.
- The code is reviewed and tested but docs aren't updated for a minor internal change. Done? The team decides.
- The deployment is blocked by a downstream dependency outside the team's control. Done? Probably not — but the team might have a "done pending deploy" state for this scenario.

The gates are decision aids, not rigid barriers. The team uses them to have consistent conversations rather than idiosyncratic ones. When a gray zone appears, the conversation to have is: "What's the spirit of this check? Does this situation satisfy it?" And then the team makes a call and records it. If the same gray zone recurs, it becomes a refinement point for the next version of the checklist.

---

## The workflow (copy this)

This is the repeating cycle for introducing and maintaining the two gates.

**Step 1: Draft the DoR together as a team (one session, ~45 minutes)**

Bring the whole team — developers, QA, product owner, anyone who touches stories before or during a sprint. Start with a real backlog item that recently caused confusion or stalled during a sprint. Ask: "What would we have needed to know about this story before starting it to avoid what happened?" Collect answers. Group them. Those groups become your DoR checks. Aim for five to seven. Write them as yes/no questions or binary conditions. ("Do acceptance criteria exist?" rather than "Acceptance criteria are pretty clear.") Post the result somewhere visible — a wiki page, a pinned Slack message, a laminated card above the board.

**Step 2: Draft the DoD together (same session or separate, ~45 minutes)**

Same process, different question: "What work are we consistently deferring that we then have to finish later?" Common answers: tests, review, deployment, documentation. Each named item becomes a DoD check. Be honest about what the team actually relies on to feel confident shipping. Again, five to seven checks, binary, posted visibly.

**Step 3: Apply the DoR at refinement**

During every refinement session, use the DoR checklist as the exit gate. Stories that pass all checks move to "ready" status. Stories that fail one or more are flagged with the specific check they're failing. Someone — usually the product owner — owns resolving those failures before the next refinement. The team doesn't argue about whether a story is ready; they check the list.

**Step 4: Apply the DoD before closing any story**

When a developer or pair believes a story is finished, they walk through the DoD before moving the card to "done." If any check isn't green, the card stays in progress. The card moves to done only when every check passes. In code review or CI tools, some of these checks can be automated: a PR can't be merged until tests pass, for instance. Automate what you can; the rest is manual discipline.

**Step 5: Revisit both gates at retrospectives**

The DoR and DoD are living documents. At each retrospective, spend five minutes asking: "Did our DoR catch what it should have? Did any story enter the sprint and immediately stall on a question that a DoR check would have caught? Did our DoD fully represent what 'done' should mean, or did we find ourselves doing work after the card was closed?" Update the lists when the answer to any of these is yes. The gates should improve as the team learns.

```mermaid
flowchart TD
    A["Backlog item drafted"] --> B{"Passes DoR checklist\nat refinement?"}
    B -- No --> C["Flag failing check,\nback to refinement"]
    C --> B
    B -- Yes --> D["Ready — enters\nsprint planning"]
    D --> E["Work happens in sprint"]
    E --> F{"Passes DoD checklist\nbefore closing?"}
    F -- No --> G["Stays in progress"]
    G --> E
    F -- Yes --> H["Done"]
    H --> I["Retrospective:\nrevisit DoR/DoD"]
    I -.->|"gates updated"| B
```

**Every story flows through the same two gates, and the gates themselves get revised every retro — the cycle never stops.**

---

## Produce the artifact

Below is a template for the two checklists, followed by a worked walkthrough of a single story through both gates.

```
=== DEFINITION OF READY ===
A story is ready to enter a sprint when ALL of the following are true:

DoR-1: The value statement is clear — we can explain what user/business need this addresses.
DoR-2: Acceptance criteria are written and specific enough to test.
DoR-3: All known dependencies (on other teams, designs, legal, infra) are identified
        and either resolved or have a clear path to resolution before sprint end.
DoR-4: The story is small enough to be completed in one sprint.
DoR-5: Any blocking technical unknowns have been resolved via a spike.
DoR-6: The team has estimated or acknowledged the size (no surprises expected).

Optional additions based on context:
DoR-7: UX designs are final and accessible to the developer.
DoR-8: Required test data or environments are available.

=== DEFINITION OF DONE ===
A story counts as done only when ALL of the following are true:

DoD-1: Code has been reviewed by at least one other team member and all comments resolved.
DoD-2: Automated tests covering the acceptance criteria are written and passing in CI.
DoD-3: Code is merged to the main branch (no long-lived feature branches).
DoD-4: The feature is deployed to the agreed-upon target environment (staging / production).
DoD-5: Acceptance criteria have been manually verified against that environment.
DoD-6: Any user-facing or API-facing documentation is updated.

Optional additions based on context:
DoD-7: Product owner has signed off on the implementation.
DoD-8: Security checklist passed (for features handling user data or auth).
```

### Worked walkthrough

**The story:**

> *As a registered user, I want to reset my password via email so that I can regain access if I forget it.*

**Walking it through the DoR:**

| Check | Verdict | Notes |
|---|---|---|
| DoR-1: Value clear | Pass | Recovering locked-out accounts is obvious user value. |
| DoR-2: Acceptance criteria | Fail | The story has no criteria. Does the link expire? What happens if the email isn't registered? What if the user clicks the link twice? All unspecified. |
| DoR-3: Dependencies known | Partial | The team uses a transactional email provider, but nobody has confirmed the API key is provisioned and working in staging. |
| DoR-4: Small enough | Pass | Single flow, probably two to three days of work. |
| DoR-5: No blocking unknowns | Fail | Nobody knows if the current session invalidation logic handles the case where a user resets their password while still logged in on another device. That's a security-relevant unknown that needs a spike or a product decision before building. |
| DoR-6: Size acknowledged | Pass | Team agrees it's a medium story. |

**Verdict: Not ready.** Two hard failures and one partial. The story needs acceptance criteria written, the email provider dependency confirmed, and the session-invalidation question answered (either via spike or an explicit "out of scope for this story" decision). Put it back in refinement.

---

**After refinement — assume the story is now properly specified. Walking it through the DoD mid-sprint:**

Developer says: "I'm done — the feature works. I've tested it manually in my local environment. Pushing to done."

| Check | Verdict | Notes |
|---|---|---|
| DoD-1: Code reviewed | Fail | PR is open, no reviews yet. |
| DoD-2: Tests written and passing | Fail | No automated tests exist for this flow. |
| DoD-3: Merged to main | Fail | Still on the feature branch. |
| DoD-4: Deployed to staging | Fail | Local only. |
| DoD-5: Acceptance criteria verified | Partial | Developer tested the happy path manually. Edge cases (expired link, unknown email, double-click) not tested. |
| DoD-6: Docs updated | Pass | Password reset is self-explanatory; no documentation change needed per team agreement. |

**Verdict: Not done.** This is "works on my machine, happy path only, unreviewed, untested, undeployed." Marking it done would push four chunks of real work into the invisible backlog. The card stays in progress until all checks pass.

---

## Pitfalls

**Pitfall 1: No gates at all — "done" is vibes**
The tell: Teams disagree in sprint reviews about whether a story is really done. The same story gets re-opened repeatedly. Velocity numbers look good but releases are chaotic.
Fix: Run a single team session to draft both checklists. Even a rough first draft beats nothing. The gates don't have to be perfect to be useful — they just have to exist.

**Pitfall 2: DoR so strict nothing is ever ready**
The tell: Stories sit in refinement for weeks because the team keeps finding more criteria to satisfy before they'll commit. Sprints start thin or sprint planning becomes a hunt for anything ready to pull.
Fix: Revisit the DoR and ask for each check: "Has failing this check ever actually caused a sprint problem?" Remove checks that are theoretical rather than empirical. The DoR should block half-baked stories, not merely imperfect ones. There's a meaningful difference.

**Pitfall 3: DoD omits testing, review, or deployment — the invisible work accumulates**
The tell: Sprints look productive by story count but releases require a "hardening sprint" or "bug bash." The team is always surprised by how much work remains at release time.
Fix: Audit the DoD against what actually happens at release: "What do we always end up doing to stories right before we ship?" Each item on that list belongs in the DoD. Make the work visible; then it can be planned.

**Pitfall 4: Gates handed down rather than team-owned**
The tell: Nobody actually uses the checklists. They exist in a Confluence page last updated two years ago. People check them only when a process auditor asks.
Fix: The team has to write the checks themselves. A DoD that a manager imposed feels like bureaucracy. A DoD the team wrote together feels like self-protection. Run the drafting session, put the list somewhere everyone can see it during the sprint, and refer to it explicitly in sprint reviews and retros. Ownership comes from authorship.

**Pitfall 5: "Done" vs "done-done" confusion**
The tell: Someone says a story is "done" and a teammate asks "done or done-done?" — meaning, the colloquial done or the DoD done. The question exists because the two are known to differ.
Fix: "Done-done" shouldn't be a separate concept. If the word "done" means two things on the team, the DoD isn't being enforced. Every time a story gets closed without meeting all DoD checks, name it explicitly in the retro. The phrase "done-done" is a symptom — the team already knows the bar isn't being held, and they've developed a vocabulary around the gap.

**Pitfall 6: Gates never revisited as context changes**
The tell: The DoR requires a design spec, but the team moved to a continuous discovery process where designs emerge alongside development. The DoD requires deployment to staging, but the team now has a zero-downtime CI/CD pipeline and deploys every merge to production. The checklists describe a team that no longer exists.
Fix: Build a "five-minute gate audit" into every retrospective. Two questions: "Did any story enter that shouldn't have? Did any story get closed that wasn't actually done?" If yes, update the lists. The gates are a living document. Outdated gates become noise that the team learns to tune out — and then you're back to no gates at all.

---

## Terms used

- **Definition of Ready (DoR):** A team-authored checklist specifying what must be true about a backlog item before the team commits to it in a sprint. Prevents half-baked work from entering the iteration.

- **Definition of Done (DoD):** A team-authored checklist specifying what must be true before a story counts as complete. Prevents "done" from meaning anything less than the full quality bar.

- **Done-done:** Informal team phrase for work that has met the full Definition of Done — as opposed to "done" in the sense of "developer finished coding." The phrase itself is a signal that the DoD isn't being enforced.

- **Quality gate:** A checkpoint at which work is evaluated against an explicit, agreed-upon standard before it can proceed (into a sprint) or be counted (as complete).

- **Invisible work:** Work that must be done to actually finish a story — testing, review, deployment, documentation — that isn't named in the Definition of Done and therefore isn't planned for or estimated. Invisible work accumulates as a hidden backlog.

- **Spike:** A short, timeboxed piece of work whose output is a specific answer to a technical or business question, not shippable code. Used to resolve a blocking unknown before a story is committed to a sprint.

- **Acceptance criteria:** Explicit, observable conditions that must be true for a user story to be considered correctly implemented. Specific enough to verify, general enough not to prescribe the implementation.

- **Backlog refinement (grooming):** The ongoing team practice of reviewing upcoming backlog items, applying the DoR, resolving gaps, and pulling stories to a "ready" state before sprint planning.

- **Sprint:** A fixed-length iteration (commonly one or two weeks) during which the team commits to completing a set of stories. The unit of work that DoR governs at entry and DoD governs at exit.

- **Sprint planning:** The ceremony at the start of a sprint in which the team pulls ready stories from the backlog and commits to a sprint goal.

- **Retrospective:** The ceremony at the end of a sprint in which the team reflects on its process and makes specific improvements. The appropriate moment to revisit and update both the DoR and DoD.

- **Velocity:** The number of story points (or stories) a team completes per sprint, used as a capacity signal for future planning. Meaningless or misleading if the Definition of Done is incomplete, because "completed" stories carry hidden work.

- **Vertical slice:** A thin end-to-end implementation that touches every layer needed to deliver a piece of value — relevant here as the solution to a story that fails the "small enough" DoR check.

- **Working software:** Software that is tested, reviewed, integrated, and deployable — the standard a complete DoD is designed to enforce.

- **Timebox:** A fixed window of time in which a task or ceremony must complete. Sprints are timeboxes; spikes are timeboxes.

- **Blocker:** A dependency or unresolved question that prevents a story from being started or completed. The DoR is specifically designed to surface blockers before they stall a sprint.

---

## Going deeper

**Read:**

- The Scrum Guide (free at scrumguides.org) defines Done and Product Backlog Refinement in a few concise pages. Read it for the baseline, then notice what it deliberately leaves unspecified — that's the space your team fills with its own DoR and DoD.
- "Agile Estimating and Planning" by Mike Cohn has an extended treatment of what belongs in a Definition of Done and how it connects to release planning.

**Practice:**

- Pull three recent stories your team closed as "done" and walk each one through your current DoD. How many pass every check? What was skipped? The gaps in that exercise are the gaps in your DoD.
- Audit your last two sprints for any story that got reopened after being closed, or any bug filed against a story that was "done." Each of those is evidence of a DoD check that was missing or not enforced.
- Time how long your team's stories actually spend in review and testing versus coding. If the post-coding work is significant and your DoD doesn't call it out explicitly, you're underplanning by that amount every sprint.

**Bridge to Rung 5 — Vertical Slicing:**

One of the DoR's checks is that a story must be small enough to complete in one sprint. In practice, this is the check that fails most often for teams working on complex features. The solution isn't to relax the check — it's to learn to split stories well.

Rung 5 teaches the patterns for splitting a too-big story into thin, vertical slices that each deliver demonstrable end-to-end value. The key word is *vertical*: each slice touches every layer (API, logic, UI, persistence) for a narrow scope, rather than "the back-end layer first, the front-end later." Horizontal splits — back-end now, front-end next sprint — are a common trap that produces slices that can't be independently verified, demoed, or shipped. They also obscure whether the integration between layers works until late in the process.

Learning to split well is what makes the "small enough" DoR check passable without just gaming it. If you find yourself either marking half-baked stories as ready or struggling to get anything into a sprint, rung 5 is your next step.
