# Rung 2 — Reproduce, Describe, and File a Real Bug Report

> **A bug report is a teleporter for understanding**: its entire job is to move a failure from your head into a developer's head with zero loss in transit.

**Tier:** Beginner  ·  **Lesson handle:** A real defect filed (or rewritten) with steps-to-reproduce, expected result, actual result, environment, and evidence — reduced to a minimal repro — plus a classification line and a documented duplicate check.

---

## Intuition

Imagine you're trying to give a stranger directions to a coffee shop you visited once. You know exactly where it is — you were just there. But the stranger has never been to that part of town, has no idea which landmarks you consider obvious, and cannot call you once they're on their way.

If you say "it's near the old bank, turn left somewhere by the park," the stranger will wander. If you say "start at the corner of 5th and Main, walk two blocks north, turn left on Elm, it's the green door on your right — you'll see a hand-painted sign," they will arrive. The failure rate of the first version isn't about the stranger being incompetent. It's about the information you transferred.

A bug report is directions to a failure. The developer reading it has never seen what you saw. They are sitting at a different machine, with different data in the database, possibly a different browser version, certainly a different mental model of what just happened. Their first question — always, whether they say it aloud or not — is "can I get there myself?" If they cannot reproduce the failure, they cannot fix it. If they have to come back to you with five questions before they can even try, the report has already cost two people a half-day.

The discipline of writing a real bug report is therefore the discipline of directions. You strip out everything that is only meaningful to someone who already knows the way. You write down every turn that is not obvious. You include the landmark that helped you confirm you were in the right place (the screenshot, the error log, the network response). You reduce the route to the minimum necessary so that no one wastes time on detours that turned out not to matter.

When you do this well, the developer reads the report, follows your steps, sees the same broken thing you saw, and immediately starts thinking about causes — not about what you meant, not about what environment you were in, not about whether it was really broken or just user error. That transition from "what happened" to "why it happened" is the moment a bug report earns its existence.

---

## What's actually happening

### The non-negotiable fields

A bug report has five fields that are not optional. Everything else is commentary. The five are:

**Steps to reproduce.** A numbered sequence of actions starting from a known state, written at the level of a stranger who has never used the software, leading precisely to the point of failure. "Go to the settings page" is not enough if the settings page is reached in three different ways and only one of them triggers the bug. "Log in as a standard user (not admin), click the avatar in the top-right corner, choose Account Settings from the dropdown, scroll to the Notifications section, click Edit" is enough. Each step is one action. If a step contains the word "and," split it.

**Expected result.** What should have happened, stated in terms the product's own documentation, design, or stated requirements would support. Not what you personally prefer. Not what a competing product does. What this product, given its own stated contract with the user, was supposed to do. "The notification preferences should save and a confirmation toast should appear" is an expected result. "It should work like Gmail" is not.

**Actual result.** What happened instead — observed, not inferred. "The page went blank" is an observation. "The database is corrupted" is an inference. Write what you saw, heard, or measured. If an error message appeared, quote it verbatim. If a spinner appeared and never stopped, say that. If nothing happened at all, say that — that is itself information.

**Environment.** Every system coordinate that might be relevant to reproducing or explaining the failure. At minimum: the browser name and version, the operating system and version, the device type and model if relevant, the application version or build number, and the account type or data state that was in play. The environment is often where a developer narrows the failure from "this is broken" to "this is broken specifically on Safari 17 on iOS when the account has more than fifty notification rules." That narrowing is most of the diagnosis.

**Evidence.** A screenshot, a screen recording, a log file, a network capture, a console error dump — whatever artifact proves the failure happened and gives the developer the most additional information. A screenshot of an error message tells the developer something. A recording of the full sequence, including the moment things went wrong, tells them far more. A browser console log or a server log tells them something no visual recording can. Attach what you have. If you have multiple forms of evidence, attach all of them — the developer will pick what is useful.

### The operational test

Before you file, run a single mental test: could a developer who has never seen this failure, sitting at a different machine, follow your report and reproduce the failure without contacting you? If the answer is "probably not," find the gap and fill it. Common gaps: the steps assume prior context the developer doesn't have; the environment section is missing or vague; the expected result is subjective rather than grounded in the product's own spec; the actual result describes what you think caused it rather than what you observed.

This test is not about making the report longer. It is about making the report complete. Many long reports fail it because they are full of commentary and thin on precise steps. Many short reports pass it because the author was ruthless about precision.

### Minimal reproduction as a spectrum

When you first notice a failure, you are usually deep inside a workflow — thirty minutes into a session, with specific test data loaded, particular settings in place, several things done in a particular order. Your first instinct is often to file the report right there, describing everything you did since you logged in. Resist that instinct.

Minimal reproduction means finding the fewest steps and the simplest data state that still trigger the failure. This matters for two reasons.

First, it saves the developer's time. Following thirty steps to get to a failure is expensive. Following four steps is cheap. The faster a developer can reproduce a bug, the faster they can form a hypothesis and test it.

Second, it is half the diagnosis. When you reduce a repro from thirty steps to four, you often discover that twenty-six of those steps were irrelevant — and the six things you thought were necessary turned out to be three. Each irrelevant thing you eliminate is a constraint the developer no longer has to wonder about. By the time you have a truly minimal repro, you have almost certainly learned something about what the failure is sensitive to: a specific data value, a specific sequence, a specific account type. That knowledge is diagnosis. You are not just documenting — you are thinking.

Minimal reproduction lives on a spectrum. At one end is the raw session dump: "I was doing X, then Y, then Z, then Z again, then I went to page A, and then it broke." At the other end is a surgical four-step repro on a clean account with the minimum data. Getting to the surgical end is not always possible, and it is not always worth the time — an intermittent bug on a critical path may need to be filed immediately with whatever you have, and refined later. But as a default, always try to minimize before filing.

The discipline of minimizing is the same discipline as controlled experimentation. You are holding one variable constant and changing another, then observing whether the failure persists. If removing a step makes the failure disappear, that step mattered. If removing it makes no difference, omit it from the report.

### Classification before filing

Not every failure is a defect. This seems obvious in the abstract and is surprisingly tricky in practice. Before you file a bug, ask: which of these three things is this?

**Defect.** The software does something that violates its own stated contract — its spec, its documented behavior, its design mockups, the behavior it shipped with and that users depend on. "The Save button disappears when you tab into the form" is a defect if the save button is supposed to be visible at all times. Classification is clear.

**Working as designed — you disagree.** The software does exactly what someone decided it should do, and you think that decision was wrong. This is not a defect. This is a design disagreement, and filing it as a bug wastes everyone's time and breeds distrust in the tracker. The correct channel is a design conversation, a product discussion, a change request. File it there. If you are genuinely unsure whether something is intentional, it is reasonable to file a low-confidence bug and ask — but label it as such.

**Feature request dressed as a bug.** "The export doesn't include timestamps" is a feature request if timestamps were never promised. "The search doesn't support wildcards" is a feature request if wildcards were never in scope. Filing these as bugs creates noise, distorts defect metrics, and — over time — trains the team to distrust the tracker because too many "bugs" turn out to be things the software never claimed to do.

The classification line in your report is simply a field: `Type: Defect | Design Disagreement | Feature Request`. It takes five seconds to add and saves the triage meeting ten minutes.

### Duplicate hygiene

A tracker full of duplicates is a tracker no one trusts. When the same bug is filed six times under six different titles with six different owners, nobody knows whether it has been looked at, nobody knows what priority it actually is, and every discussion of the issue is fragmented across six tickets. The person who finally fixes it might close only one of the six, leaving five phantom open defects that haunt sprint planning forever.

Before filing, search the tracker. Use the error message text if there was one — error messages are often unique enough to surface the exact duplicate. Use the component name, the feature name, the action that triggered it. Read the top few results. This takes two minutes. It will occasionally save the team an hour.

If you find a likely duplicate, add your reproduction details as a comment on the existing ticket and close yours as a duplicate, linking to the original. Your reproduction notes are valuable even if the ticket already exists — they may describe a slightly different path, a different environment, or additional evidence that helps the developer.

A tracker where duplicates are rare is a tracker people trust to represent reality. That trust makes every meeting about prioritization faster and more honest.

### The intermittent non-reproducible bug

Some bugs will not reproduce on demand. You saw the failure once. You tried to reproduce it five times and it didn't happen. This is one of the most frustrating situations in QA, and it has a right and a wrong way to handle it.

The wrong way is to either treat the bug as solid (describing it as if you can reproduce it reliably when you can't) or to ignore it entirely because you can't prove it. The first causes a developer to waste time chasing a ghost under the assumption the steps you gave are reliable. The second means a real failure goes unrecorded.

The right way is to file the report with everything you captured during the one occurrence, mark it explicitly as intermittent or non-reproducible, describe the conditions you were in as completely as you can (time of day, data state, system load, what you did in the session before it happened, whether it was a fresh page load or a long session, any timing that seemed relevant), and attach whatever evidence you captured. Then treat reproducibility as the first open question — not "is this a defect?" but "can we get this to happen again?"

An intermittent bug that kills data or crashes the application is still a high-severity issue even if you can only reproduce it one time in twenty. The fact of non-reproducibility affects how you report confidence and how you triage the effort to fix it. It does not make the failure unreal.

Sometimes intermittent bugs become reproducible when you learn more. A bug that seemed random was actually sensitive to a specific data length you didn't notice. A crash that seemed intermittent was actually happening reliably under a specific race condition that only manifests under load. The report you file when you first see it is not the last word — it is the opening of an investigation. File it, mark it accurately, and leave room for the evidence to grow.

---

## The workflow (copy this)

1. **Reproduce the failure yourself, deliberately.** Before doing anything else, go back and make it happen again from a fresh start. This confirms you didn't misread a one-time fluke, and it starts the minimization process. If you cannot reproduce it, go directly to step 6.

2. **Minimize.** Start removing steps. After each removal, try to reproduce. If the failure persists, the step was not necessary — leave it out. Keep going until you cannot remove anything without losing the failure. Record the final, minimal sequence.

3. **Capture evidence.** Take a screenshot or recording of the failure in the minimal repro. Open the browser console and note or capture any errors. Check the network tab for failed requests. If you have access to server logs, note the timestamp so they can be pulled. Attach everything you captured — do not filter for what seems relevant; the developer will do that.

4. **Record the environment.** Before you close the tab or navigate away, note every coordinate: browser name and version, OS and version, application version or build, account type, and any relevant data state (fresh account vs. seeded account, specific settings that were active, whether you were in a particular workflow state).

5. **Classify.** Ask yourself: is this a defect, a design disagreement, or a feature request? If you are genuinely unsure, note your uncertainty. Commit to a classification before filing.

6. **Search for duplicates.** Use the tracker's search. Try the error message text, the component name, and the action that triggered it. Spend two minutes. If you find a probable duplicate, add your reproduction details as a comment and close your draft as a dupe.

7. **Write the report.** Fill in all five non-negotiable fields — steps, expected, actual, environment, evidence. Write the steps as numbered actions at stranger-who-has-never-seen-this-software level. State the expected result in terms of the product's own contract, not personal preference. State the actual result as observation, not inference. Add the classification line. If the bug is intermittent, say so explicitly and include the conditions you were in.

8. **Run the operational test.** Read the report as if you are the developer. Could you follow these steps and reproduce the failure without contacting the reporter? If not, identify the gap and fill it.

9. **File and assign.** File the report, assign it to the appropriate component or team if your tracker uses that, and set the initial severity honestly.

---

## Produce the artifact

```
## Bug Report

**Title:** [Component] Short, specific description of what breaks and under what condition
**Type:** Defect | Design Disagreement | Feature Request (pick one)
**Severity:** Critical | High | Medium | Low
**Status:** Open
**Duplicate of:** [link if applicable, otherwise N/A]

---

### Steps to Reproduce

*Starting state:* [describe account type, data state, page you are on before step 1]

1. [One action. Be specific: which button, which field, which value.]
2. [Next action.]
3. [Continue until the failure occurs. Last step should be the one that triggers it.]

*Reproducibility:* Consistent | Intermittent (N of M attempts) | Reproduced once only

---

### Expected Result

[What the software should do, grounded in its own spec/design/documented behavior.]

---

### Actual Result

[What actually happened — observed, not inferred. Quote error messages verbatim. Describe
visual state precisely.]

---

### Environment

- **Browser:** [name + version, e.g. Chrome 124.0]
- **OS:** [name + version, e.g. macOS 14.4]
- **Device:** [if relevant, e.g. iPhone 15 Pro, or Desktop]
- **App version / build:** [version string or build ID]
- **Account type:** [e.g. standard user, admin, free tier, trial]
- **Data state:** [e.g. fresh account / seeded with X records / specific setting enabled]

---

### Evidence

- [ ] Screenshot attached: [filename or inline]
- [ ] Screen recording attached: [filename or link]
- [ ] Browser console log attached: [filename or paste]
- [ ] Network capture attached: [filename]
- [ ] Server log timestamp noted: [timestamp]

---

### Notes

[Anything that helps: what you tried during minimization, related behavior you noticed,
conditions you suspect but could not confirm, previous occurrences if intermittent.]
```

---

## Pitfalls

**Pitfall 1: "It's broken" with no steps**
The tell: the report reads "The settings page doesn't work" or "Export is broken." No numbered steps, no starting state, no path to the failure.
Fix: Before filing, ask yourself — if I handed this report to a new hire who has never opened the product, could they reproduce this? If no, add steps until the answer is yes. A report with no steps is a help request, not a defect report.

**Pitfall 2: Dumping the whole session**
The tell: the steps section contains every action taken in the last forty minutes, including tangents, random navigation, and things that turned out to be unrelated. Often accompanied by "I was testing the flow and then noticed..."
Fix: Minimize before filing. Go back to a clean state and try to reproduce with the fewest possible steps. If you genuinely cannot minimize before filing (a time-sensitive situation), mark the repro as un-minimized and schedule time to reduce it. A twenty-step repro that could be three steps is a courtesy debt you're passing to the developer.

**Pitfall 3: Missing or vague environment**
The tell: the environment section says "Chrome, latest" or "Mac" or is left blank entirely. The developer cannot reproduce it and suspects an environment-specific issue but has nothing to narrow with.
Fix: Before closing the tab where you saw the failure, capture the exact browser version (accessible in the browser's about menu), the OS version, the application build number. These take thirty seconds to find and can cut a debugging session from hours to minutes.

**Pitfall 4: Filing duplicates**
The tell: you file a bug and three days later someone comments "duplicate of #1432 which has been open for two months."
Fix: Spend two minutes searching the tracker before filing. Use the error message text as a search term — it's often unique. Use the component name. Use a key verb from your steps. A duplicate found before filing costs nothing. A duplicate found after filing costs everyone's attention.

**Pitfall 5: Treating intermittent as either solid or ignorable**
The tell (solid): the report says "reliably reproducible" but the developer tries it four times and nothing happens. They close it as "can't reproduce" and the bug lingers unfixed.
The tell (ignored): you saw a crash once, couldn't reproduce it, and discarded it without filing.
Fix: File it, mark it honestly as intermittent, describe every condition you were in, and treat reproducibility as the first open question. A one-time critical crash is still a critical crash.

**Pitfall 6: Arguing design in a bug ticket**
The tell: the bug report for a defect contains three paragraphs about how the current design is philosophically wrong and what the product should do instead. Or a design disagreement is filed as a P1 defect.
Fix: Classify first, then route appropriately. A defect ticket is a precise instrument for documenting a contract violation. If you disagree with the contract, that is a product conversation and belongs in a feature request or design discussion, not in the defect tracker. Mixing the two inflates defect counts, distorts severity metrics, and erodes trust in the tracker.

---

## Terms used

- **Bug report:** A structured document describing a software failure in enough detail that someone else can reproduce, understand, and act on it.
- **Steps to reproduce:** A numbered sequence of actions, starting from a known state, that leads reliably to a failure. Each step is one action.
- **Expected result:** What the software should do according to its own stated contract — its specification, documentation, or established behavior.
- **Actual result:** What the software did instead, stated as an observation rather than an inference.
- **Environment (test environment):** The full set of system coordinates relevant to a failure: browser name and version, operating system and version, device type, application version or build, account type, and data state.
- **Evidence (repro artifacts):** Tangible proof that the failure occurred — screenshots, screen recordings, browser console logs, network captures, server log excerpts.
- **Minimal reproduction:** The fewest steps and simplest data state that still trigger a failure. Reduces noise, saves developer time, and often surfaces the critical variable.
- **Defect:** A failure in which the software violates its own stated contract — it does something other than what it was designed and specified to do.
- **Working as designed:** A behavior that is functioning exactly as someone decided it should, even if the reporter disagrees with that decision. Not a defect; requires a design conversation to change.
- **Feature request:** A request for new behavior the software never claimed to have. Distinct from a defect, which is a violation of existing claims.
- **Duplicate defect:** A bug report that describes the same underlying failure as an already-filed report. Duplicates fragment information and erode tracker trust.
- **Intermittent (non-reproducible) bug:** A failure that cannot be reproduced consistently on demand. Should be filed with all available context, marked explicitly as intermittent, and treated with reproducibility as the first open question.
- **Precondition:** The data state and system state that must exist before the first step of a repro sequence can be followed.
- **Severity:** A measure of how bad the failure is when it occurs — how much it damages user experience, data integrity, or system function.
- **Can't-reproduce:** A disposition applied to a bug when the developer follows the reported steps and the failure does not occur. Often caused by missing environment detail, an un-minimized repro, or a genuinely intermittent failure.

---

## Going deeper

**Read:** Any bug tracker your team uses has a defect lifecycle documented somewhere. Read it end-to-end once. Understand what "can't reproduce," "by design," and "won't fix" actually mean as dispositions — these concepts become critical in rung 5 when you learn to triage.

**Practice:** Find three existing bug reports in a tracker you have access to — one that is clear and actionable, one that is vague, one that is probably a duplicate or a feature request. Rewrite the vague one using the template from this lesson. The exercise of rewriting someone else's report is faster at teaching the discipline than writing your own from scratch.

**Practice:** The next time you find a failure, resist filing immediately. Minimize first. Time how long it takes. Then file. After the developer picks it up, note how many follow-up questions they ask. A well-minimized report with complete environment data should generate zero clarifying questions.

**Bridge to rung 3:** Filing a bug report is a reactive act — something broke and you documented it. The natural question that follows is: how do you confirm systematically that things are working before they break? That is the move from rung 2 to rung 3. Test cases, checklists, and the manual pass turn individual observations into a structured sweep: instead of discovering failures by accident, you derive the expected behaviors from a feature description and verify each one deliberately. The difference between a bug report and a test case is the same as the difference between a crash report and a pre-flight checklist — one documents a failure after the fact, the other is designed to prevent the surprise.
