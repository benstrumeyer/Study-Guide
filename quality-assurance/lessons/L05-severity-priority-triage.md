# Severity, Priority, and Honest Bug Triage

> **Two different questions, constantly confused**: severity asks "how bad is this?"; priority asks "how soon do we fix it?" — and collapsing them is how backlogs rot and engineers burn time on the wrong things.

**Tier:** Intermediate  ·  **Lesson handle:** Five or more open defects each assigned an explicit severity AND a separate priority with justification and a disposition, plus a written defense of one bug deliberately deferred to a stakeholder who wants it fixed now.

---

## Intuition

Picture the emergency room of a busy urban hospital on a Saturday night. The waiting room is full. There are a dozen things demanding the attention of a limited number of doctors and nurses. How do they decide who gets seen first?

Two axes are in play at once, and the triage nurses hold them separately in their heads.

The first axis is **severity**: how bad is the medical situation if it goes unaddressed? A severed artery is catastrophic — the patient could die in minutes. A broken finger is painful and real, but it will not kill anyone in the next hour. A mild allergic rash is uncomfortable. Severity is a fact about the injury itself, independent of anything else going on in the hospital.

The second axis is **priority**: given everything competing for the team's time right now, how soon does this person actually get seen? This is where the picture gets interesting and counterintuitive. The severed artery is obviously seen first — high severity and high priority align. But the broken finger might jump the queue past someone with a more severe-sounding diagnosis for perfectly rational reasons: the finger belongs to the chief of surgery who needs their hand for an operation in two hours; or the finger patient has been waiting four times as long; or the more-severe patient is already stabilized and comfortable. Meanwhile, the patient with the severe-sounding chest pain might turn out to be acid reflux, and after a quick EKG is bumped down in priority even though the initial severity estimate was high.

None of these judgments are arbitrary. Each one can be explained and defended. And critically, none of them involve pretending a severed artery is not a severed artery. The severity of the injury doesn't change. What changes is the calculus of when the team can get to it given everything else.

Software bug triage works exactly this way. Your defect backlog is the waiting room. Severity describes the injury — what goes wrong in the software and how bad it is. Priority describes the queue position — when, relative to all the other demands on engineering time, this gets worked. A catastrophic bug in a feature used by exactly zero people in production can honestly be low priority. A single-character typo on the homepage that's the first thing every new user reads can honestly be high priority. These are not contradictions. They are the honest, defensible result of keeping two separate measurements separate.

The senior skill this lesson is building is not just understanding the definitions. It is developing the courage and the language to defer a real defect and explain why — in writing, to a stakeholder who disagrees — and to have that conversation without lying, hedging, or pretending the bug is smaller than it is.

---

## What's Actually Happening

### Severity: A Measurement of Impact

Severity is a property of the defect itself. It answers: if this bug fires, how bad is the consequence to the user or the system? Severity does not care about how many people encounter the bug, how often it happens, or what else is on the roadmap. It is purely about the blast radius and nature of the harm when the bug occurs.

Most teams use a four- or five-level severity scale. The exact labels vary, but the concepts are consistent:

**Critical (S1):** The system or a core flow is completely broken. Data is corrupted or lost. Security is compromised. The application crashes for the affected user with no recovery path. There is no workaround. Examples: users cannot log in at all; checkout processes a payment but fails to create the order; a data migration deletes rows it should have preserved.

**Major (S2):** A significant feature is broken or heavily degraded. There may be a workaround, but it's awkward and not something users should need. The affected flow is blocked or unreliable. Examples: file uploads silently fail for files over a certain size; search returns no results when results exist; a critical report generates incorrect totals.

**Minor (S3):** A feature works but behaves unexpectedly or inconsistently. Workarounds are easy or the impact is limited to a subset of users. Examples: a filter remembers the wrong default; a confirmation email links to the wrong help article; a table column sorts incorrectly on the third click.

**Cosmetic (S4):** Visual or presentational issues that do not affect function. Labels are misaligned. Colors are slightly off. A tooltip has a typo. The feature works exactly as intended — only the appearance is wrong.

The scale is a spectrum, not four separate bins. Real bugs often sit between labels, and that's fine. The point is to have a shared language so "critical" means the same thing to the engineer, the PM, and the support rep. Without it, every conversation starts with re-litigating what "bad" means.

### Priority: A Measurement of Urgency in Context

Priority is not a property of the bug. It is a property of the bug in context — the context being everything else the team has to do. Priority answers: given our current sprint, roadmap, support load, upcoming release, and the competing bugs and features in the backlog, how soon should we address this?

The same severity-S2 bug might be P1 (fix before the next release ships) in one context and P3 (address in the next planning cycle) in another, and both decisions can be correct. What changed is the context, not the bug.

Common priority levels:

**P1 — Fix immediately / block the release:** The issue must be resolved before the current work can ship, or it requires a hotfix to production right now. The team stops other work.

**P2 — Fix in the current cycle:** This gets scheduled in the current sprint or milestone. It is not stopping work today, but it will not be deferred to a future planning cycle.

**P3 — Fix in a future cycle:** Real issue, real intent to fix, but it goes into the backlog for scheduling in a future planning cycle. The team is not lying about this — they genuinely intend to address it.

**P4 — Fix when convenient / low queue:** Will be addressed when it naturally comes up, possibly during a bug-bash or cleanup sprint. No specific commitment.

### The Two-Axis Matrix

Because severity and priority are independent, you get a two-by-two (really a four-by-four) matrix, and the interesting cases are the off-diagonal ones.

**High severity, low priority:** The catastrophic bug in the legacy admin tool that only two internal users access, both of whom know the workaround. The data-corruption issue in a code path that is behind a feature flag currently enabled for no one. The crash that only occurs when the database is fully saturated, which has never happened in production and has monitoring that would catch it. These are real bugs. Their severity is real. But finite engineering hours spent fixing them right now are hours not spent on something users are actually experiencing. Defer them honestly, document them clearly, and revisit when the calculus changes.

**Low severity, high priority:** The typo on the pricing page. The broken image in the app store screenshot. The misaligned button in the onboarding flow that every new user sees in their first sixty seconds. The incorrect date in the footer that makes the company look unattended. These affect almost nothing functionally, but they are high-visibility, high-frequency, and they carry reputational weight that exceeds their technical severity. Fix them fast.

This matrix is the central insight of the lesson. Once an engineer or QA person internalizes that severity and priority are genuinely different measurements, triage conversations become much cleaner. Instead of "how bad is this?" as a single question, you ask two separable questions and answer them with separate evidence.

```json
{
  "id": "BUG-4821",
  "summary": "PDF export silently fails for reports > 500 rows",
  "severity": "S2-Major",
  "priority": "P3-FixNextCycle",
  "blastRadius": "~8% of users who export large reports",
  "workaround": "CSV export works for all sizes",
  "disposition": "fix-later",
  "milestone": "v2.4"
}
```
*Severity and priority are stored as two independent fields on the ticket — never derived from each other.*

### The Ranking Inputs

Within a given priority tier, how do you sequence the work? Four inputs recur throughout this ladder and deserve internalization now:

**Blast radius:** How many users, sessions, or system functions are affected when this bug fires? A bug that hits every user on every page has a larger blast radius than one that only fires for users in a specific locale who use a specific feature on mobile. Blast radius is not just about user count — it includes whether the bug affects revenue flows, security surfaces, or integrations that downstream systems depend on.

**Workaround availability:** Is there a reasonable path for the affected user to accomplish their goal without encountering the bug? A checkout bug that corrupts the cart has no workaround — the user cannot buy the thing. A report-export bug that only affects PDF export has a workaround — the user can export CSV. Workaround availability does not reduce severity (the bug is still broken), but it is a significant input to priority because the urgency of fixing something drops meaningfully when affected users are not completely blocked.

**Reversibility:** If the bad outcome of this bug occurs, can it be undone? An email sent to the wrong address cannot be unsent. A deleted database row (without a soft-delete pattern) is gone. A wrong hex color on a button can be corrected with a deploy. Reversibility is the asymmetry axis — irreversible harms justify faster response even if the probability is low, because there is no recovery path. This is why data-corruption bugs are almost always critical and urgent regardless of how rarely they fire. If it happens once to one user, the damage is done.

**Detectability:** Will users or monitoring notice this bug when it fires, or does it fail silently? A visible error message has high detectability — the user knows something went wrong, and support tickets arrive quickly. A silent miscalculation in a background job that slightly understates a metric has low detectability — it may run for weeks before anyone notices, and by then you have a much larger cleanup problem. Low detectability raises urgency because the window of unknowing harm is longer.

These four inputs — blast radius, workaround, reversibility, detectability — are not a formula. You cannot multiply them together and get a number. They are lenses to hold simultaneously when you are deciding where a bug sits in the queue. A bug that scores poorly on all four is a genuine emergency. A bug that scores well on all four can wait.

### Dispositions: The Six Outcomes of Triage

Triage is not just ranking — it is making a decision about what happens to each item in the backlog. Every defect should have one of six dispositions, and that disposition should be explicit and written down.

**Fix now (P1/P2):** The bug goes into the current work cycle with a commitment. Someone owns it. It has a target.

**Fix later — specific milestone:** The bug is real, it will be fixed, and there is a named future milestone where it lands. This is different from vague deferral. "Fix in the v2.3 release" is a real commitment. "Fix eventually" is not a disposition.

**Won't fix — with reason:** This is the honest close. The bug is real and understood, and the team is making a deliberate decision not to fix it. The reason must be written. Common reasons: the feature is deprecated and will be removed; the fix cost exceeds the value to affected users; a workaround exists and the team accepts the UX tradeoff; the behavior is technically correct and the confusion is a documentation problem.

Won't-fix is not "we're ignoring this." It is the team saying clearly: we have thought about this, we understand the impact, and we are making an explicit decision that other uses of engineering time are more valuable. It is the most professionally honest disposition available, and it is also the one teams avoid most because it requires courage to defend.

**Can't reproduce:** The bug report is credible but the team cannot make the bug happen. This is not the same as won't-fix. The right action is to improve the bug report (rung 2 territory — add steps, environment details, logs), mark the ticket as needs-more-info, and set a time boundary: if it cannot be reproduced with better information within a defined window, it moves to won't-fix with a note that it was unrepro.

**Duplicate:** The bug is a real bug, already tracked under another ticket. Close this one with a link to the canonical ticket. Do not let the backlog accumulate multiple tickets for the same issue — it inflates the apparent backlog, makes triage harder, and creates confusion about where the fix discussion lives.

**Working as designed (by-design):** The behavior the reporter experienced is the intended behavior. This is not a bug. It may be a documentation problem, a UX problem, or a feature request, but it is not a defect in the current design. Close it with an explanation. If the intended behavior is genuinely confusing, open a separate improvement ticket.

### The Senior Behavior: Deferring a Real Bug

The hardest part of triage is not assigning a severity level. It is looking a stakeholder in the eye — or writing them a clear message — and saying: "Yes, this is a real bug. No, we are not fixing it right now. Here is why."

This conversation fails in two common ways. The first failure is backing down when the stakeholder pushes — dropping the defect into the current sprint to end the argument, even though the team's actual judgment is that something else matters more. This is triage by loudness, and it is one of the most corrosive patterns in engineering culture. The work that gets done stops reflecting the team's best judgment about value and risk, and starts reflecting who pushed hardest in the last meeting.

The second failure is giving a mealy-mouthed non-answer: "We're looking into it," "It's on our radar," "We'll get to it when we can." These responses feel diplomatic but they are actually dishonest. They leave the stakeholder with the impression that the bug is being actively worked when it is not. When the fix never comes, the relationship damage is worse than if you had said clearly and once: we've assessed this, here is our disposition, here is the reasoning.

The honest deferral has a specific structure. It names the bug specifically. It acknowledges the severity without minimizing it. It explains what it is competing against and why the competing work wins on the inputs that matter — blast radius, user impact, irreversibility, detectability. It offers a condition under which the decision would change. It does not promise a timeline it cannot keep.

An example of this in practice might sound like: "The export bug you flagged is real — it affects PDF exports for reports with more than five hundred rows. We've rated it S2. Right now we're prioritizing the login reliability issue which is blocking new user onboarding for all users. The export bug has a workaround (CSV export works fine) and affects a specific edge case. Once the login work ships, we'll reassess. If the export bug becomes more frequent or if the workaround stops being viable, that changes the calculation."

That is a complete, defensible, honest disposition. No minimizing. No false promises. No capitulation.

### The Un-Triaged Backlog Problem

There is one more failure mode worth naming explicitly: the backlog that is never triaged at all. Tickets accumulate. No one assigns severity. No one assigns priority. No one dispositions anything. The list grows to hundreds of items, and every time someone needs to find a bug they're thinking of, it requires a manual scroll through undifferentiated noise.

An un-triaged backlog is worse than no backlog, in one specific way: it creates the illusion of tracking without the reality. Someone can say "yes, we have a ticket for that" while the ticket is buried in three hundred others with no priority, no owner, and no realistic path to being worked. The tracking is performative.

Regular triage — a weekly or bi-weekly session where new incoming tickets get severity, priority, and disposition before they age — is what makes the backlog a functional tool rather than a guilt pile. The cadence matters less than the habit. New bugs should not sit unreviewed for more than a week in an active product.

---

## The Workflow (Copy This)

**Step 1: Gather.** Pull all defects that are in an unreviewed or newly-filed state. In most issue trackers, this means filtering for status = "new" or "open" and no severity/priority assigned. Do not try to triage from memory or from Slack messages. Every defect needs to exist as a ticket before you triage it — if someone reports a bug verbally or in chat, file it first.

**Step 2: Deduplicate.** Before doing any other work, scan for duplicates. Search by symptom, affected feature, and component. When you find duplicates, link them, pick a canonical ticket, and close the others with "duplicate of #X." This matters because your priority and blast-radius estimates are only accurate if you're not counting the same bug twice.

**Step 3: Assign severity.** For each remaining ticket, assign a severity level — Critical, Major, Minor, or Cosmetic. Do this based solely on the impact when the bug fires: what breaks, how badly, with what consequences to the user or system. Do not let "how many people hit this" or "how easy it is to fix" contaminate the severity assignment. Severity is about the wound, not the waiting room.

**Step 4: Assign priority.** Now bring in context. Given the current sprint, upcoming milestones, competing work, and the ranking inputs (blast radius, workaround, reversibility, detectability), where in the queue does this go? Assign a priority level — P1 through P4. Write a one-sentence justification. If you cannot write the justification, you do not yet understand your own reasoning well enough to commit to the priority.

**Step 5: Disposition.** Make the explicit call: fix now, fix later (name the milestone), won't fix (write the reason), can't reproduce (request more info), duplicate (link to canonical), or by-design (explain the intent). No ticket should leave triage without a disposition.

**Step 6: Rank within tier.** Within each priority tier, sequence by the ranking inputs. The P2 bugs with the highest blast radius and lowest workaround availability go first. Use a simple ordering — you do not need a weighted algorithm, just a defensible sequence that you can explain.

**Step 7: Communicate.** Anything that is being deferred, won't-fixed, or closed as by-design needs a comment in the ticket explaining the decision. Anyone who filed or is watching the ticket deserves to know what happened to it. If a stakeholder is expecting a fix and the decision is to defer, proactively send them the honest disposition message before they ask.

---

## Produce the Artifact

Use this triage table template for your five defects. Each row must have all six columns filled.

```markdown
# Bug Triage — [Product / Sprint / Date]

| # | Bug Summary | Severity | Priority | Ranking Inputs | Disposition + Justification |
|---|-------------|----------|----------|----------------|----------------------------|
| 1 | [One-line description of the defect] | S[1-4] — [Critical/Major/Minor/Cosmetic] | P[1-4] — [Fix now / Fix in cycle / Fix later / Low queue] | Blast radius: [who/how many affected]. Workaround: [yes/no — describe]. Reversibility: [reversible / irreversible]. Detectability: [silent / visible]. | [Disposition label]. [2-3 sentences explaining why this severity + this priority, and what evidence or context drives the disposition.] |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |

---

## Deferred Bug Defense

**Bug:** [Title and ticket link]
**Severity:** [Level and why]
**Priority as assigned:** [P3 or P4 — Fix later]
**Stakeholder expectation:** [What they expect / why they want it fixed now]

**Defense:**
[2-4 sentences: name what this bug is competing against. Explain the ranking inputs that favor the competing work. Acknowledge the severity honestly — do not minimize. State the condition under which the decision would change.]
```

A well-filled row looks like this:

```markdown
| 2 | PDF export silently fails for reports > 500 rows | S2 — Major | P3 — Fix in next cycle | Blast radius: affects ~8% of users who export large reports. Workaround: CSV export works for all sizes. Reversibility: user can re-export once fixed; no data loss. Detectability: user sees no error — they download an empty file. | Fix in v2.4 milestone. Severity is real (silent failure is bad UX), but workaround is viable and blast radius is narrow. Deprioritized in favor of the login reliability issue (no workaround, 100% blast radius on new signups). Re-evaluate if support tickets increase. |
```

The deferred bug defense section is not optional — it is the senior skill in this lesson. Write it as if you are actually sending it to the person who filed the bug.

---

## Pitfalls

**Pitfall 1: Collapsing severity into priority — "It's a critical, so it's P1."**
The tell: your team has no bugs rated above P2 that are lower than S2. Severity and priority map perfectly every time.
Fix: Explicitly ask two separate questions at triage and fill them in separately. The first question ("how bad is the impact?") gets answered before you consult the roadmap or the sprint. Only after the severity is assigned do you open the scheduling conversation.

**Pitfall 2: Loudest-voice triage — priority set by whoever complains most.**
The tell: the bugs that get fixed fastest are the ones raised by the same two or three stakeholders, regardless of their actual severity or blast radius. The backlog has stale high-severity tickets next to recently closed low-severity tickets from vocal reporters.
Fix: Anchor every priority decision to written, visible justification — blast radius, workaround, reversibility. When the justification is public, "this PM yelled about it" is not a defensible argument. Make the process legible enough that anyone can challenge a priority decision with a counter-argument on the same terms.

**Pitfall 3: Never closing anything as won't-fix.**
The tell: the backlog has tickets three years old still marked "open" with no movement. There are no won't-fix tickets in the tracker. When someone raises an old bug, the answer is always "it's in the backlog" rather than "we've decided not to fix that."
Fix: Won't-fix is a legitimate and professional disposition. It requires a reason, and the reason should be honest. A backlog that never closes anything as won't-fix is either a very well-resourced team (unlikely) or a team that is avoiding the honest conversation. Every ticket older than two planning cycles without movement should be reviewed: is this still real, still impactful, still worth tracking? If the answer is no to any of those, close it with a note.

**Pitfall 4: Letting the backlog go un-triaged.**
The tell: new bugs are filed and sit in "new" status for weeks or months. There is no regular triage session. The team knows roughly what the important bugs are, but that knowledge lives in people's heads rather than in the tracker.
Fix: Build a triage cadence into the team's operating rhythm. It does not need to be long — thirty minutes weekly for an active product is enough to process new incoming items. The goal is that every ticket gets a severity, priority, and disposition before it is a week old. The backlog should reflect the team's actual current judgment, not a historical accumulation of unprocessed signal.

**Pitfall 5: Justification-free triage.**
The tell: every ticket has a severity and priority label, but the fields are bare numbers with no explanation. When someone asks why a bug is P2, the answer is "that's just what it was set to" or requires a meeting to reconstruct.
Fix: One sentence of written justification per ticket, every time. It does not have to be long. "P2 because this affects the checkout flow with no workaround" is complete. The purpose is twofold: first, it forces the person doing triage to actually think through the reasoning rather than guessing a number; second, it makes the decision defensible and reversible — if new information arrives, you can look at the original reasoning and see exactly what changed.

**Pitfall 6: Ignoring reversibility when ranking.**
The tell: your team treats a bug that causes data loss with the same urgency as a bug that shows the wrong display name, as long as both are rated S1.
Fix: Make reversibility an explicit column in triage. Any defect that can cause irreversible harm — data loss, incorrect financial transactions, sent communications that cannot be recalled, security exposure that results in credential leakage — gets elevated urgency regardless of how rare the trigger condition is. One user experiencing an irreversible harm is worse in a specific and important way than many users experiencing a recoverable annoyance.

---

## Terms Used

- **Severity:** A measurement of how bad the impact is when a defect fires — crash, data loss, blocked flow, cosmetic — independent of how often it happens or what else is on the backlog. A property of the defect itself.

- **Priority:** A measurement of how soon a defect should be fixed relative to everything else competing for engineering time. A property of the defect in context — the same bug can have different priority in different sprints or roadmap phases.

- **Triage:** The process of reviewing new or unassessed defects, assigning severity and priority, and making a disposition decision about each one. Analogous to emergency room triage — sorting by urgency and severity to direct limited resources.

- **Disposition:** The explicit decision about what happens to a defect ticket: fix now, fix in a named milestone, won't-fix, can't-reproduce, duplicate, or working-as-designed.

- **Won't-fix:** A deliberate decision not to fix a known defect, with a written reason. A legitimate professional outcome — not a neglect of the bug, but an explicit choice that other engineering work is more valuable.

- **Blast radius:** How many users, sessions, or system functions are affected when a bug fires. Includes both user count and the nature of what is affected (revenue flows, security surfaces, core features vs. edge cases).

- **Workaround:** A path for affected users to accomplish their goal despite the bug being present. Workaround availability does not reduce severity but reduces the urgency of priority. A workaround must actually be viable for the user — "just don't use that feature" is not a workaround.

- **Reversibility:** Whether the harm caused by a defect can be undone after the fact. Irreversible harms (sent emails, deleted data, completed financial transactions) warrant elevated urgency even at low probability. Reversible harms can be corrected once the fix ships.

- **Detectability:** Whether the defect's effect is visible to users or monitoring when it fires. A silent failure (wrong calculation with no error message) has lower detectability than a visible crash. Lower detectability increases the window of unknowing harm and raises urgency.

- **Backlog:** The full collection of tracked defects, features, and tasks not yet addressed. A healthy backlog is triaged — every item has a disposition and priority. An un-triaged backlog accumulates noise and loses the team's actual judgment about what matters.

- **Can't-reproduce:** A disposition for a bug that is credible but cannot be made to occur reliably with available information. Requires more investigation (better steps, environment details, logs) rather than immediate closure. Time-bounded — set a deadline after which it moves to won't-fix if still unrepro.

- **Duplicate defect:** A ticket that describes the same defect as another existing ticket. Closed with a link to the canonical ticket. Deduplication is the first step of triage to keep the backlog accurate.

- **Working as designed (by-design):** A behavior that matches the intended design — not a defect. May indicate a UX or documentation problem. Requires an explanation of the intent in the ticket close.

- **Defect:** A behavior in the software that diverges from what is expected or intended. Includes crashes, incorrect outputs, missing functionality, and failures that block users from accomplishing their goals.

---

## Going Deeper

**Read:** Work through any public writing on incident severity levels from companies that publish their operations runbooks — Google, PagerDuty, and Atlassian all have public material on severity classification for incidents. The logic maps directly to bug severity: severity is about the consequence to the user or system, not the cause or the fix complexity. Notice how they treat reversibility and blast radius as first-class inputs.

**Practice:** Take five real tickets from any product you work on or use. If you do not have access to a real backlog, use the public issue trackers of any major open-source project (they are public and full of real triage decisions to study). For each ticket: assign a severity label and write one sentence explaining it. Assign a priority label and write one sentence explaining what it is competing against. Choose a disposition. Then pick the ticket you would most expect a stakeholder to argue about and write the honest deferral defense.

**Practice:** Sit in on or read the notes from a sprint planning or bug triage session. Count how many priority decisions were driven by explicit ranking inputs (blast radius, workaround, reversibility) versus implicit factors (who raised the bug, how recently it was filed, how easy it looks to fix). The ratio tells you something real about triage health.

**Bridge to Rung 6 — Manual vs. Automated:** You now know how to rank a defect backlog by real impact. Rung 6 applies the exact same framework to test effort. Instead of asking "which bug do we fix first?", you ask "which checks should we automate, and which should stay human?" The inputs are the same family: frequency (blast radius over time), stability (reversibility of the test target — does the behavior change often?), stakes (severity of the failure mode if the check misses something), and cost. Triage logic applied to test effort is the core argument for automation investment.
