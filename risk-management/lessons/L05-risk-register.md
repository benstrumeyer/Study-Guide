# L05 — The Risk Register: Making Risk a Living Artifact

> **The kickoff brainstorm decays the moment the project moves**: a risk list written once and never touched again is not risk management — it is theater with extra steps.

**Tier:** Intermediate  ·  **Lesson handle:** A populated risk register table for a real project (top-five risks, all standard columns filled), plus a three-sentence cadence statement defining how often the register is walked, who owns the walk, and the rule for retiring a risk.

---

## Intuition

Imagine two ships crossing the North Atlantic in the era before satellite navigation.

The first ship's captain, the morning they left port, gathered the crew, drew a rough weather chart based on the seasonal averages, posted it on the chart-room wall, and said: "There's your risk picture." The crew nodded. The chart stayed on the wall. Three weeks into the voyage, when a storm front appeared from a direction the seasonal chart had marked as low-probability, nobody updated the chart, nobody changed the watch schedule, nobody altered course — because the chart was already filed away in everyone's mind as "done." The storm was survivable, but it caught them unprepared.

The second ship's captain kept a logbook. Every morning the watch officer wrote today's conditions, any new observations — unusual swells suggesting a distant storm, fog banks, ice sightings from other vessels — and crossed out yesterday's entries that were no longer relevant. They re-evaluated what was still a live threat versus what had passed. New intelligence got added. Old fears got retired. When the storm front appeared, the logbook already had three days of converging evidence that something was building from that direction, because the officer on watch had been logging the anomalies, and the captain had been reading them every morning at 0600.

The logbook is a risk register. The weather chart pinned to the wall and never updated is not.

The difference between the two captains is not how carefully they thought about risk at the start. It is whether they treated risk identification as a moment in time — something you do at kickoff and declare done — or as an ongoing practice with a mechanism to keep it current. The mechanism is the register. But the register only works if it is living. A register that nobody opens after week one is just a more elaborate version of the weather chart on the wall.

This lesson is about building that logbook: what columns it needs, why each one earns its place, and — most importantly — how you keep it alive through the only thing that actually matters, which is a recurring review with clear rules for retiring old risks and adding new ones.

---

## What's actually happening

### The register as the artifact that makes risk management ongoing

You have already learned, in rungs one through four, how to see a risk clearly (uncertain future, not a present problem), how to find risks systematically across categories, how to size them on a likelihood-by-impact grid, and how to choose a response — mitigate, avoid, transfer, or accept. All of that work produces a list. The risk register is what you do with that list so that it stays useful beyond the first day.

Without the register as a formal, named artifact that lives in a known location and has a scheduled review, what actually happens is this: the kickoff produces a rich risk conversation, someone takes notes, the notes get posted somewhere, the project begins moving, everyone gets busy, and the risk discussion from the kickoff slowly becomes archaeological. New risks appear as the project unfolds and nobody formally records them. Old risks quietly disappear — either they fired and became incidents, or the context changed and they became irrelevant — but nobody struck them from the list. By week six, the document is a mixture of resolved history, current threats, and obsolete phantom risks, and because it is so hard to read, nobody reads it.

The register solves this by giving risk management a shape: a table with specific columns, a named owner for the whole thing, a scheduled review that is on everyone's calendar, and explicit rules for what to do when a risk's status changes. The shape makes upkeep possible. Without shape, "keep the risk list current" is a vague intention that loses to the urgency of the immediate sprint.

### The columns and why each earns its place

A useful risk register has the following columns. Each one is there because it does a specific job that the others cannot do.

**ID.** A short unique identifier — R01, R02, R03, and so on. This column exists so you can refer to a specific risk unambiguously in conversation, in meeting notes, and in status reports without having to quote the entire description. "We need to talk about R03 before Thursday" is cleaner than "we need to talk about the third-party authentication library risk where their pricing model might change." IDs also make it easier to add cross-references later.

**Description (cause-and-effect format).** This is the most important column, and also the most commonly done badly. A description written as a noun phrase — "third-party library" or "key person dependency" — tells you almost nothing actionable. A description written as a cause-and-effect statement tells you exactly what you are worried about and why it matters.

The format to follow is: *because X, there is a chance that Y, which would Z.* Read aloud: "Because our payment processor's API has had three breaking changes in the past two years, there is a chance they release another breaking change during our integration sprint, which would require an unplanned two-week re-integration effort and push our launch date." That sentence makes the risk specific, makes the mechanism visible, and makes the impact concrete. Anyone reading it for the first time — weeks later, without the context of the kickoff conversation — understands what they are looking at. This is what the description column is for.

Write every description in this form, or a close variant. Resist the urge to use noun phrases. A noun phrase hides the mechanism, and it is the mechanism you need to understand in order to monitor and respond.

**Category.** The category column — technical, dependency, schedule, scope, people/knowledge, external — comes from the systematic sweep you learned in rung two. Keeping the category visible in the register serves two purposes. First, it lets you scan for imbalances: if all your top-five risks are in the technical category, you may be under-watching dependencies or schedule. Second, it groups risks for the review conversation. When the team walks the register, it is often useful to review all dependency risks together, because the context for one often illuminates another.

**Likelihood.** A coarse band: Low, Medium, or High (or equivalently 1/2/3). Coarse bands are correct here. The precision of a percentage — "37% likelihood" — is false precision; you do not actually have that data, and a number like 37 will anchor people to a specificity that is not real. Low/Medium/High is honest about what you know.

**Impact.** Same coarse bands: Low, Medium, or High. Impact is measured on the axis that matters most for the project — typically timeline, cost, or quality, and sometimes all three. Specify when you fill this in. "High impact" should mean something defined: "would delay the release by more than two weeks," or "would require renegotiating the contract," not just a vague sense of badness.

**Priority.** Derived from likelihood and impact: High-High is Priority 1, High-Medium or Medium-High is Priority 2, and so on, following whatever heat-map logic you established in rung three. Some teams write this as a number, others use colors. The method matters less than using it consistently. Priority is the column that tells you which risks deserve the most attention in this week's review. Without it, the list is flat and you do not know where to look first.

**Response.** What you are doing about this risk: Mitigate, Avoid, Transfer, or Accept (rung four). For Mitigate, note the specific action being taken — "weekly sync with vendor account manager to monitor contract renewal" — not just the word "Mitigate." For Accept, note the explicit reasoning — "cost of mitigation exceeds expected cost of occurrence at current probability." A response column without specifics becomes boilerplate that no one trusts.

**Owner.** A single person's name. Not "the team," not "engineering," not "TBD." A single human being who is responsible for monitoring this risk, updating its entry in the register, carrying out or delegating the response action, and raising the alarm if the status changes. The principle here is harsh but correct: a risk owned by a team is owned by nobody. When something is owned by a team, each member of that team implicitly assumes that another member has it under watch. The owner column forces a decision. If you genuinely cannot decide who should own a risk, that is important information — it usually means the risk spans a boundary in your organization that needs to be explicitly discussed, not papered over with "the team."

The owner is not the person who has to personally execute the response. They are the person who is accountable for making sure the response happens and for keeping the register entry current. Those two things are separable.

**Status.** A lightweight field: Active, Watching, or Retired (or equivalent). Active means the risk is live and the response is in progress. Watching means the risk is low enough priority to not require active mitigation right now, but you want to keep it visible. Retired means the risk is no longer relevant — either the threat window has passed, the project changed such that this risk can no longer occur, or a mitigation has fully eliminated the root cause.

The status column, combined with the last-reviewed date, is what lets you distinguish a genuinely quiet risk from a forgotten one.

```mermaid
stateDiagram-v2
  [*] --> Active
  Active --> Watching: re-rated to lower priority
  Watching --> Active: re-rated to higher priority
  Active --> Retired: threat window passed
  Watching --> Retired: threat window passed
  Retired --> [*]
```
*A risk is in exactly one status at a time; re-rating moves it between Active and Watching, retirement ends its life in the register.*

If you're storing the register somewhere queryable rather than a plain table, one row looks like this:

```json
{
  "id": "R03",
  "description": "Because our payment processor's API has had three breaking changes in two years, there is a chance they release another during our integration sprint, which would require an unplanned two-week re-integration and push the launch date.",
  "category": "dependency",
  "likelihood": "medium",
  "impact": "high",
  "priority": "P1",
  "response": "mitigate: weekly changelog check + adapter layer",
  "owner": "priya",
  "status": "active",
  "lastReviewed": "2026-06-09"
}
```

**Last-reviewed date.** This is the column that exposes a dead register. If every entry in the register shows the same date — the date the register was first created — you know immediately that the register has never been updated. The last-reviewed date is not the date the risk was originally identified. It is the date someone last looked at this specific entry, considered whether its likelihood, impact, and response were still accurate, and decided the entry was still correct as written (or updated it if not).

When you see a last-reviewed date that is more than two review cycles old, that entry should be treated with suspicion. The world moved; the entry may not have.

### The owner of the whole register

Distinct from the per-risk owner is the owner of the register itself — the person responsible for scheduling and running the review, adding newly visible risks that arise in other meetings, and ensuring the document stays in a readable, trusted state. On small projects this is often the tech lead or engineering manager. On larger ones it may be a dedicated program manager or risk lead. What matters is that this role is named and accepted, not assumed. If nobody owns the register, the register drifts.

### Why upkeep is where everyone fails

Write-once is theater. This deserves to be said plainly, because the failure mode is so common and so expensive.

Writing a risk register at kickoff takes about ninety minutes. It feels productive. There is a table, there are rows, there are owners. The project feels de-risked. And then the project starts moving, and the register stops moving with it. The most common reason is not laziness or negligence — it is the absence of a forcing function. Nobody has a calendar reminder. Nobody's weekly check-in agenda includes the register. When things are going well, reviewing the register feels redundant. When things are going badly, there is too much fire to fight to stop and update a spreadsheet.

What actually works is making the register review a recurring calendar event with a fixed owner who is accountable for preparing the meeting. Not optional. Not "when we have time." A standing review at a predictable cadence. The cadence can be lightweight — thirty minutes every two weeks — but it must exist and it must happen even when nothing seems wrong. The reviews where nothing seems wrong are when you catch the risks that are quietly worsening.

### Working the register: retire, re-rate, add

Every review does three things.

**Retire past risks.** A risk that has passed its window — the third-party integration is complete, the key person did not leave, the budget approval came through — should be moved to Retired status. Do not delete it. Retired risks are history; they remind the team of what they were managing, and if the risk conditions return, the old entry is a starting point. Leaving everything as Active when it is no longer relevant is how registers get bloated and unread. Retire aggressively. If you are not sure whether to retire a risk, ask: "Can this still happen?" If the honest answer is no, retire it.

**Re-rate live risks.** As the project unfolds, your estimate of a risk's likelihood or impact changes. You learn things. The vendor releases new pricing documentation that makes a pricing change less likely. A key team member puts in notice, moving the people/knowledge risk from Low to High. The scope expands, increasing the schedule risk. The register should reflect current best estimates, not the estimates you had at kickoff. Re-rating is not an admission of failure; it is the register doing its job.

**Add newly visible risks.** Projects surface new risks continuously. A new dependency gets introduced in the architecture review. A competitor launches something that changes the external risk picture. A technical proof-of-concept reveals an assumption that was wrong. These risks belong in the register. The moment you identify a new risk in any context — sprint planning, architecture review, a casual conversation with a teammate — write it down and bring it to the next register review to be properly sized and assigned.

### The two failure modes

There are two opposite ways to fail with a risk register, and they are mirror images of each other.

**The dead register.** This is the register nobody reopens after the kickoff. It is technically a document that exists, so the project can claim it has a risk register, but it functions as pure ceremony. The risks it contains are a snapshot of what the team thought at kickoff, preserved forever in amber, drifting further from reality every week. The team does not trust it, so they do not use it. New risks arise and are managed — or not managed — in ad-hoc conversations that never get recorded. The dead register is worse than no register because it creates the illusion of risk management without the substance.

**The bloated unreadable register.** This is the register that grew without discipline. Every risk anyone ever mentioned got added. Old risks never got retired. Concerns that turned out to be non-issues are still sitting in the table, months after they became irrelevant. The table has forty rows. Reading it takes twenty minutes. Nobody wants to read it before a meeting, so nobody does, so nobody notices when an important entry becomes stale. The bloated register is abandoned in self-defense.

Both failure modes produce the same outcome: a document that looks like risk management but does not function as risk management. The cure for the dead register is the recurring review and the forcing function. The cure for the bloated register is aggressive retirement and a discipline about only adding risks that are specific, owned, and sized. A register that a busy team can read in ten minutes is infinitely more useful than a comprehensive one that nobody reads.

### Keep it short enough to read and current enough to trust

These two properties — short enough and current enough — are in tension, but they are both required. A register that is current but incomprehensibly long will not be read. A register that is short but outdated cannot be trusted. The target is a table of five to fifteen risks, each with a description specific enough to act on, maintained at a cadence that keeps the dates from going stale. That is a manageable practice. It is not heroic effort; it is a discipline.

---

## The workflow (copy this)

**Step 1: Set up the columns.**
Create a table with the following columns in order: ID, Description, Category, Likelihood, Impact, Priority, Response, Owner, Status, Last Reviewed. Use whatever tool your team already uses for shared documents — a spreadsheet, a wiki table, a project management tool. The format matters less than the accessibility: every project stakeholder should be able to find and read the register without asking someone to send them the link.

**Step 2: Populate with your current top risks.**
Start with five to ten risks. More is fine eventually, but starting with five forces prioritization and avoids the bloat trap. For each risk, write a full cause-and-effect description — *because X, there is a chance Y, which would Z* — before filling in any other column. The description is the hardest part and the most important. Do not move to the other columns until the description is specific enough that someone who was not in the kickoff meeting could read it and understand exactly what the team is watching for.

**Step 3: Fill the sizing and response columns.**
For each risk, assign Likelihood, Impact, and Priority using the coarse-band approach from rung three. Assign a Response (Mitigate, Avoid, Transfer, or Accept) with a one-line note on the specific action or reasoning. These should take five minutes per risk once the descriptions are clear.

**Step 4: Assign owners.**
Go through every row and name a single person. If you cannot name someone, the risk belongs to whoever has the most direct influence over the outcome — typically the tech lead for technical risks, the PM for schedule and scope risks, and the manager for people/knowledge risks. If a risk genuinely spans multiple people, assign it to the person who will be most embarrassed if it fires and nobody was watching it.

**Step 5: Schedule the recurring review.**
Put a standing meeting on the calendar before the project's first sprint ends. Name the owner of the whole register. The cadence depends on the project's pace: biweekly is a reasonable default for most sprinting teams; weekly for high-velocity or high-risk phases; monthly for slow-moving or low-risk projects. The meeting should take thirty minutes. Protect it.

**Step 6: Define the review rules.**
Before the first review, agree on three rules as a team:
- A risk is retired when [condition] — for example, "the threat window has definitively passed, the root cause has been fully eliminated, or the project has changed such that the risk can no longer occur."
- A risk is re-rated when [condition] — for example, "any new information changes our estimate of likelihood or impact by more than one band."
- A risk is added when [condition] — for example, "any team member identifies a new uncertain future event with at least Low likelihood and at least Medium impact."

Writing these rules down eliminates the silent assumptions that otherwise make reviews inconsistent.

**Step 7: Run the review.**
At each review, work through the Active and Watching rows in priority order. For each row: Is the last-reviewed date current? Has anything changed about likelihood, impact, or response? Should this risk be retired? Are there new risks from the past two weeks that should be added? Update the Last Reviewed date on every row you touch, even if no other field changes. That date is the evidence that you looked.

---

## Produce the artifact

The lesson handle is a populated risk register for a real project you are working on or have recently worked on. Below is the format. Fill every column; do not leave any cell blank (use "N/A" with a reason if a column genuinely does not apply).

```
## Risk Register — [Project Name]
**Register owner:** [Name]
**Last full review:** [Date]

| ID  | Description                                                                                                                                   | Category    | Likelihood | Impact | Priority | Response                                                                                          | Owner      | Status  | Last Reviewed |
|-----|-----------------------------------------------------------------------------------------------------------------------------------------------|-------------|------------|--------|----------|---------------------------------------------------------------------------------------------------|------------|---------|---------------|
| R01 | Because [cause], there is a chance that [event], which would [consequence].                                                                  | [Category]  | Medium     | High   | P1       | Mitigate: [specific action being taken]                                                           | [Name]     | Active  | [Date]        |
| R02 | Because [cause], there is a chance that [event], which would [consequence].                                                                  | [Category]  | Low        | High   | P2       | Accept: [reasoning — cost of mitigation exceeds expected cost at current probability]             | [Name]     | Watching| [Date]        |
| R03 | Because [cause], there is a chance that [event], which would [consequence].                                                                  | [Category]  | High       | Medium | P2       | Mitigate: [specific action]                                                                       | [Name]     | Active  | [Date]        |
| R04 | Because [cause], there is a chance that [event], which would [consequence].                                                                  | [Category]  | Medium     | Medium | P3       | Transfer: [how — e.g., contractual SLA with penalty clause]                                       | [Name]     | Active  | [Date]        |
| R05 | Because [cause], there is a chance that [event], which would [consequence].                                                                  | [Category]  | Low        | Medium | P3       | Mitigate: [specific action]                                                                       | [Name]     | Watching| [Date]        |

---
**Review cadence statement:**
This register is reviewed [every two weeks / weekly / monthly] in a standing [30-minute] meeting facilitated by [Register Owner Name]. A risk is retired when [the threat window has passed, the root cause has been fully eliminated, or the project has changed such that the risk can no longer occur — whichever applies first]. A risk is re-rated when new information changes the team's estimate of likelihood or impact by at least one band.
```

**A worked example** — a three-person team building a small SaaS product with a single contracted API for identity verification:

```
## Risk Register — VerifyFlow MVP
**Register owner:** Priya (Tech Lead)
**Last full review:** 2026-06-09

| ID  | Description                                                                                                                                                                                                  | Category   | Likelihood | Impact | Priority | Response                                                                                                                    | Owner  | Status  | Last Reviewed |
|-----|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|------------|--------|----------|-----------------------------------------------------------------------------------------------------------------------------|--------|---------|---------------|
| R01 | Because our identity-verification vendor has changed their API schema twice in the past eighteen months, there is a chance they push a breaking change during our integration sprint, which would require an unplanned re-integration effort and delay our beta by up to three weeks. | Dependency | Medium     | High   | P1       | Mitigate: pin to the current API version, monitor their changelog weekly, abstract the integration behind an internal adapter layer so a swap is bounded. | Priya  | Active  | 2026-06-09    |
| R02 | Because our team has no dedicated QA resource and all testing is manual by the same engineers writing the code, there is a chance that edge-case defects reach the beta cohort, which would damage early user trust and require an emergency patch cycle the week of launch. | Technical  | High       | Medium | P2       | Mitigate: add a lightweight pre-release checklist covering the ten highest-risk user paths; schedule a structured manual pass the week before beta. | Dani   | Active  | 2026-06-09    |
| R03 | Because the third co-founder (Marcus) holds all the infrastructure credentials and institutional knowledge about the deployment pipeline, there is a chance that a medical leave or departure leaves the team unable to deploy or recover from an outage, which would take an estimated week to untangle. | People/Knowledge | Low  | High   | P2       | Mitigate: Marcus to document the full deployment runbook by end of sprint 3; Priya to do a supervised deploy alongside Marcus once before his vacation. | Marcus | Active  | 2026-06-09    |
| R04 | Because our hosting budget is based on a free-tier estimate and we have not load-tested beyond 50 concurrent users, there is a chance that the beta cohort's activity exceeds our tier limits, which would cause throttling or service degradation during the launch window. | Technical  | Low        | Medium | P3       | Accept: cost of load-testing now exceeds expected cost of a throttling event; monitor dashboard during launch day and have a credit card ready for tier upgrade. | Dani   | Watching| 2026-06-09    |
| R05 | Because our target market is currently being courted by two well-funded competitors, there is a chance a competitor ships a comparable feature set before our beta, which would reduce the differentiation in our launch messaging and require a positioning adjustment. | External   | Medium     | Low    | P3       | Accept: we cannot accelerate the roadmap to outrun competition without sacrificing quality; monitor competitor release notes monthly and maintain a differentiation document. | Priya  | Watching| 2026-06-09    |

---
**Review cadence statement:**
This register is reviewed every two weeks in a standing 30-minute Monday sync facilitated by Priya. A risk is retired when the threat window has definitively passed, the root cause has been fully eliminated, or the project has changed such that the risk can no longer materialize. A risk is re-rated when any team member brings new information that shifts the likelihood or impact estimate by at least one band — this can happen outside the formal review; Priya updates the register and announces the change in the team Slack channel.
```

---

## Pitfalls

**Pitfall 1: Write-once theater.**
*The tell:* Every row in the register shows the same Last Reviewed date — the date the register was first created. The document looks complete but has never been opened again.
*Fix:* Make the register review a calendar event before the project's first sprint ends. The review is the mechanism. Without it, the register is decoration. Schedule it the same week you create the register, not "when things settle down" (they never do).

**Pitfall 2: Unowned risks.**
*The tell:* The Owner column says "team," "engineering," or "TBD" on multiple rows. Nobody notices when those risks worsen because everyone assumes someone else is watching.
*Fix:* Before you leave the register-creation session, every row must have a single person's name. If you genuinely cannot decide, assign it to whoever will be most accountable if the risk fires — usually the tech lead or PM. A name can be changed; "TBD" never becomes anyone's responsibility.

**Pitfall 3: Logging every conceivable hazard.**
*The tell:* The register has thirty-plus rows, most of them low-likelihood and low-impact, many of them noun-phrase descriptions with no specificity. Nobody reads it before the review because it takes too long.
*Fix:* Apply a filter: only add risks that are at least Low likelihood and at least Medium impact. Everything below that threshold is not worth the cognitive overhead of tracking. You can acknowledge low-low risks in a brief "parking lot" note at the bottom of the document without giving them full rows.

**Pitfall 4: Never retiring anything.**
*The tell:* Risks from the first sprint are still listed as Active in week ten, long after the associated work is complete. The register is a mix of current threats and resolved history, and nobody can tell which is which without reading every row carefully.
*Fix:* Ask at every review: "Can this risk still happen?" If the answer is no, retire it immediately. Moving a risk to Retired status takes ten seconds and makes every subsequent review faster and clearer. Retired risks are not deleted; they sit below the active table as history.

**Pitfall 5: Stale ratings masquerading as current assessments.**
*The tell:* The Likelihood and Impact columns still reflect the estimates from kickoff, even though the project has moved significantly and the team has learned things that should change those estimates. A dependency risk that was Medium at kickoff is still Medium, even though the vendor has since announced a pricing restructure.
*Fix:* At every review, explicitly ask about each Active row: "Has anything changed that should update our likelihood or impact estimate?" Make re-rating a standing agenda item, not an exceptional event. The register's value is that it reflects current understanding, not the understanding of six weeks ago.

**Pitfall 6: Descriptions that are noun phrases, not cause-and-effect.**
*The tell:* The Description column reads "vendor dependency," "key person risk," "timeline," "scope creep" — labels that name a worry without explaining the mechanism or the consequence. Two weeks later, nobody can reconstruct what the concern actually was.
*Fix:* Rewrite every description in the form "because X, there is a chance Y, which would Z" before the register is shared with anyone. If you cannot complete the sentence, you do not yet understand the risk well enough to manage it. The act of completing the sentence is part of the analysis.

---

## Terms used

- **Risk register**: The structured, living table that records all identified risks along with their descriptions, sizing, responses, owners, and statuses — maintained throughout the project, not just at kickoff.

- **Cause-and-effect statement**: The description format for a risk entry: "because X, there is a chance Y, which would Z." It makes the mechanism and consequence explicit and keeps the entry actionable for anyone who reads it later.

- **Risk owner**: The single named person accountable for monitoring a specific risk, keeping its register entry current, and escalating if its status changes. Not the person who executes every mitigation action — the person responsible for ensuring the risk is watched.

- **Last-reviewed date**: The date on which a specific register entry was last examined and confirmed (or updated) to reflect current best understanding. Distinguishes a genuinely stable risk from a forgotten one.

- **Risk review cadence**: The recurring schedule — biweekly, weekly, monthly — at which the team formally walks the register to retire past risks, re-rate live ones, and add newly visible threats.

- **Retiring a risk**: Changing a risk's status to Retired when it can no longer occur — because the threat window passed, the root cause was eliminated, or the project changed. Does not mean deleting the entry; retired risks remain as history.

- **Re-rating a risk**: Updating the Likelihood or Impact estimate for a live risk when new information changes the team's understanding by at least one coarse band.

- **Priority**: The derived ranking of a risk, combining Likelihood and Impact, used to determine which risks deserve the most attention in the current review.

- **Risk response**: The chosen strategy for a given risk — Mitigate, Avoid, Transfer, or Accept — with a specific note on what action is being taken or what reasoning justifies acceptance.

- **Risk category**: The domain bucket a risk belongs to — technical, dependency, schedule, scope, people/knowledge, or external — used to spot imbalances in what the team is watching.

- **Status**: The current lifecycle state of a risk entry: Active (live, response in progress), Watching (low priority but kept visible), or Retired (no longer possible or relevant).

- **Likelihood**: A coarse-band estimate (Low/Medium/High) of how probable it is that the risk event occurs within the project's timeframe. Intentionally imprecise to reflect actual epistemic state.

- **Impact**: A coarse-band estimate (Low/Medium/High) of how severely the project would be affected if the risk fired, typically measured in time, cost, or quality.

- **Scope creep**: The gradual expansion of project requirements beyond what was originally agreed, a common source of schedule and budget risk.

- **Risk appetite**: The level and type of risk an organization or team is willing to accept in pursuit of its objectives — a project with low risk appetite should have more aggressive mitigation and lower acceptance thresholds.

---

## Going deeper

**Read:**
- If your organization uses any formal project management methodology, look for its guidance on the risk register format — not because you must follow it exactly, but because seeing a standardized version will sharpen your understanding of which columns are universal versus context-specific.
- The PMI Body of Knowledge's risk management chapter is verbose, but its treatment of the risk register and its relationship to the issue log (risks that fired) is worth reading once.

**Practice:**
- Take a project you are currently on and spend ninety minutes building a real register from scratch. The discipline of writing full cause-and-effect descriptions for every row is the practice — do not skip it in favor of noun phrases.
- Run one review cycle end-to-end: walk every row, retire what you can, re-rate what has changed, and add anything new. Notice what it reveals about the project's current state that was not visible before the review.
- At the end of a project, compare the register at kickoff to the register at closeout. Which risks fired? Which never materialized? Which did you miss entirely? This retrospective is how you calibrate your risk identification instincts over time.

**Bridge to Rung 6:**
The register tells you that a risk exists and what you are doing about it. What it cannot tell you is *when the risk is waking up* — that is, whether a specific risk is quietly transitioning from possible to probable right now, in the days between reviews. By the time the lagging indicator arrives (the vendor sends the contract change, the key person gives notice, the schedule slip becomes visible in the burndown), you have often lost the cheap response window.

Rung 6 attaches observable **leading indicators** to your top risks — specific, measurable signals that precede the risk firing — and pairs each one with a pre-decided response threshold. Instead of waiting for the register review to notice a risk is worsening, you are watching for the early signal continuously. A register without leading indicators is a watch that tells you the time when you look at it. A register with leading indicators is an alarm that wakes you before the deadline.
