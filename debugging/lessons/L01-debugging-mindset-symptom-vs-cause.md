# L01 — The Debugging Mindset: Symptom vs. Cause

> **The most expensive habit in software is reaching for the keyboard before reaching for an understanding**: changing code without knowing why it is wrong destroys the evidence you need to know whether your fix actually worked.

**Tier:** Beginner  ·  **Lesson handle:** An `Expected: … / Actual: …` statement for a recent bug, plus one sentence separating the symptom from the suspected cause and a note on whether the first error message was or wasn't the real problem.

---

## Intuition

Picture a doctor who walks into the exam room, glances at a patient with a red face and a cough, and immediately writes a prescription for antibiotics — without taking a temperature, without asking how long the cough has lasted, without listening to the lungs. Sometimes they get lucky. More often they treat a viral infection with a drug that does nothing, the underlying problem persists, the patient returns two weeks later feeling worse, and now there are new symptoms layered on top of the original ones.

That is exactly what happens when a developer opens a failing test, sees an error message, and immediately starts editing code. The error message is the red face and the cough. It is a *symptom* — the surface place where the body finally broke down and signaled distress. The actual problem might be a systemic infection three organs upstream. Prescribing before diagnosing doesn't just fail to cure the patient; it makes the next diagnosis harder because now you have antibiotic side effects muddying the picture.

There is a second analogy that captures a different dimension of the same problem. A detective arrives at a crime scene and finds a broken vase, muddy footprints, and an open window. A disciplined detective photographs everything, sketches the layout, and reads the evidence before forming conclusions. A panicked bystander who wants to help starts cleaning up — wiping the footprints, picking up the shards, closing the window — and in their urgency to restore order, destroys the only record of what actually happened.

Shotgun editing is that panicked bystander. Every time you change a line of code before you understand what it does, you wipe a footprint. You might accidentally make the error message disappear while leaving the real bug intact, or you might introduce a second bug while chasing the first, or you might mask the problem in a way that lets it surface again later in a form you no longer recognize. The codebase is the crime scene. Your job is detective, not janitor.

---

## What's actually happening

### What a bug actually is

The word "bug" gets used to mean almost anything that feels wrong: a crash, a test failure, an unexpected result, a user complaint, even a performance problem. For debugging purposes, a more precise definition is useful:

**A bug is a gap between what you believe the code does and what the code actually does.**

This definition matters because it locates the problem in two places at once — in the code *and* in your mental model of the code. Sometimes the code is wrong and your mental model is right. Sometimes your mental model is wrong and the code is faithfully doing exactly what it says. Sometimes both are subtly off. The investigation has to surface which one it is, and it cannot do that if you start changing things before you've made your model explicit.

When the gap is zero — when your understanding perfectly matches the behavior — there is no bug. That sounds obvious, but it has a practical implication: debugging is fundamentally an exercise in *learning*, not in patching. You are acquiring accurate knowledge about your system. The patch is a side effect of that knowledge, not the goal itself.

### The expected/actual reframe

"It doesn't work" is a non-statement. It is the equivalent of telling a doctor "I feel bad." It conveys distress but contains no information that can guide an investigation. The minimum viable bug report — even an internal one you write only to yourself, even if you immediately throw it away — has two components:

**Expected:** What you believed would happen. Be specific. Not "it should display the list" but "it should render a list of three user names, each on its own line, with the email address beneath the name."

**Actual:** What actually happened. Be equally specific. Not "nothing shows" but "the component renders but the list container is empty; the browser console shows no errors; the network tab shows the API call returning a 200 with what looks like the right payload."

The act of writing these two statements does something important: it converts panic into a target. Panic is diffuse and paralyzing. A target is specific and actionable. You now have a concrete gap to close rather than a vague feeling of wrongness to escape.

There is a second benefit that only becomes apparent later. The expected/actual pair is the seed of a *falsifiable hypothesis*. Once you have a precise statement of the gap, you can form guesses about what causes it and design experiments that would prove those guesses wrong. Without the precise statement, you are guessing in a fog. With it, you are doing science. Rung 4 of this guide is entirely about that scientific loop; this lesson plants the seed.

### Symptom vs. cause — the last-domino problem

Imagine a line of dominoes. The first one tips, and the chain reaction eventually knocks over the last one with a loud crash. You hear the crash. You are standing at the end of the table, so the last domino is what you see first. It would be absurd to blame the last domino for falling — it fell because the preceding forty-nine pushed it. Yet that is what a developer does when they treat the error message as the location of the bug.

The symptom is the last domino. The cause — the thing that, if you had prevented it, would have stopped the whole chain — is the first domino. The root cause is wherever the faulty logic or missing check or incorrect assumption entered the system.

A classic example: a `NullPointerException` (or its equivalent in whatever language you're working in) in a rendering function deep in a UI framework. The stack trace points at the rendering code. The rendering code is innocent — it received a null value and crashed because no code should receive a null value there. The cause is wherever that null came from: maybe a database query that returned nothing, maybe an API response that omitted a field, maybe a parsing function that silently swallowed an error and returned null as a sentinel. The rendering function is the last domino. The missing null-check on the API response is the first.

If you patch the rendering function — add a guard that returns early when the value is null — you have treated the symptom. The rendering no longer crashes. But the value is still null, which means some other piece of code that depends on that value will also fail, and the user still doesn't see their data. You've merely moved the last domino.

```javascript
// Symptom fix — makes the crash go away, leaves the cause intact
function renderProfile(user) {
  if (!user.name) return null; // silently drops the row
  return `<div>${user.name}</div>`;
}

// Cause fix — the profile fetch is what actually failed
async function fetchProfile(id) {
  const res = await api.getUser(id);
  if (!res.name) throw new Error(`user ${id} missing name field`);
  return res;
}
```

*The guard in `renderProfile` hides the null; the check in `fetchProfile` catches it where it was actually produced.*

This pattern is so common it deserves a name: **fixing the symptom**. It is seductive because it makes the error message go away. The test turns green. The CI pipeline passes. The developer feels productive. The user experience is silently broken in a way that may not surface until much later.

The discipline of separating symptom from cause is not just intellectually satisfying — it is the difference between a fix that solves the problem and a fix that hides it.

### The first error message is usually not where the bug lives

This is a corollary of the last-domino problem, and it catches many beginners off guard. You run your code. Something crashes. An error message appears. Your instinct is that the error message is pointing at the bug.

The error message is pointing at the *crash site* — the place where the program ran out of ways to continue. That is often very far from the place where the faulty assumption was introduced. A value was computed incorrectly in one module, passed through three other modules that didn't validate it, and finally encountered a function that expected a certain shape of data and received something incompatible. The error surfaces at that final incompatibility. The bug lives where the value was first computed incorrectly.

Stack traces make this worse in a subtle way: they show the call stack at the moment of the crash, not the call stack at the moment the bad data was created. The crash site and the bug site are connected by a data flow that the stack trace does not show.

This is not to say error messages are useless — they are the first and most important clue you have, and Rung 2 of this guide is dedicated to reading them carefully. The point is that "error message says X" and "bug is at X" are not the same statement.

### The reframe: understand, don't just silence

There is a subtler trap underneath all of this, which is the goal itself. Many developers, especially under time pressure, frame their goal as **make the error go away**. This goal is technically achievable without understanding anything. You can wrap the crashing call in a try-catch. You can add a null guard at the symptom site. You can comment out the test. You can delete the failing assertion. All of these make the error go away. None of them fix the bug.

The correct goal is **understand why this error occurs**, which necessarily includes understanding what the code was supposed to do, what it actually does, and why the gap exists. Once you genuinely understand that, the fix is usually obvious and often trivial. The fix without the understanding is a guess — and a guess that happens to pass the current tests is not the same as a correct fix.

This reframe has an uncomfortable implication: fixing a bug correctly sometimes takes longer than just silencing it. That is true. It also means the fix is actually a fix, the same bug does not recur, you understand your system better than you did before, and you have not created a debt of masked failures that will compound over time.

### Emotional debugging — the hidden tax

Under deadline pressure, debugging changes character. The urgency to make it work *now* crowds out the patience to understand *why* it's broken. You start changing things faster, checking hypotheses less carefully, moving on before confirming that a fix actually solved the right problem. This is rational in a very short-term sense and catastrophic in a slightly longer-term sense.

The irony is that undisciplined debugging under pressure usually takes longer than disciplined debugging, because the undisciplined path generates new bugs, loses track of which changes have been made, and eventually requires a full revert and a fresh start. Slowing down to write the expected/actual pair, to name the symptom, to form one hypothesis before touching anything — this feels slower but is almost always faster.

Naming this explicitly matters because the emotional pull toward action is real and strong. You are not weak for feeling it. You are human. The discipline is not suppressing the feeling; it is having a ritual that structures your action despite the feeling. The workflow in the next section is that ritual.

---

## The workflow (copy this)

This is the minimum-viable debugging protocol. It takes about two minutes to follow before you touch any code, and it will save you hours over the course of your career.

1. **Stop.** Do not touch the code yet. Do not add a print statement. Do not comment anything out. Stop.

2. **Write the expected behavior.** In a comment, a scratch file, a notebook, or just a text editor — write one specific, concrete statement of what you believed would happen. "The function returns the sum of all positive integers in the array." "The login request returns a 200 with a session token." "The component renders three list items." Be specific enough that a stranger could verify whether the behavior is correct or not.

3. **Write the actual behavior.** Write one equally specific statement of what actually happened. "The function returned zero." "The login request returned a 401." "The component renders an empty list." Include the exact error message if one appeared.

4. **Name the symptom.** Identify what the system showed you — the crash site, the error message, the wrong output. This is the last domino. Write it down.

5. **Propose a hypothesized cause.** Before you look at any code, write one sentence about where you think the problem might be originating. "I think the function is treating negative numbers as zero." "I think the authentication token is expired." "I think the API response is returning an empty array and the component isn't handling that case." This does not need to be right — it needs to be falsifiable. It is your starting hypothesis, not your conclusion.

6. **Note whether the first error message is likely the bug location or the crash site.** One sentence. "The stack trace points at the rendering function, but the rendering function received bad data — the bug is probably upstream in the data layer." Or: "The error message points directly at the off-by-one in the loop — this seems like the actual bug site."

7. **Now act.** With the expected/actual pair written and the symptom separated from the hypothesized cause, you can begin investigating. Your first action should be the cheapest possible check that could confirm or deny your hypothesis — not a code change, but an observation.

---

## Produce the artifact

This is the template you will fill out for every bug you debug from this point forward. In the early rungs, write it out explicitly every time. As the habit solidifies, you may internalize it — but in the beginning, the physical act of writing it is the point.

```
Bug Report (Private — Investigation Notes)
===========================================

Date: [date]
Context: [the feature or system you were working on]

EXPECTED:
[One specific, concrete statement of what you believed would happen.
Be precise enough that a stranger could verify it.]

ACTUAL:
[One specific, concrete statement of what actually happened.
Include the exact error message or wrong output.]

SYMPTOM (crash site / error location):
[Where did the error surface? Stack trace location, error message,
UI behavior, test failure message. This is the last domino.]

HYPOTHESIZED CAUSE (first guess — not final):
[Where do you think the problem originates? One sentence.
Does not need to be right — just specific enough to test.]

IS THE FIRST ERROR MESSAGE THE BUG LOCATION?
[ ] Yes — the error points directly at faulty logic
[ ] No — the error is a downstream crash from an upstream bad value
[ ] Unclear — need to investigate the data flow

FIRST INVESTIGATION STEP (observe, don't change):
[What is the cheapest check that could confirm or deny your hypothesis?
A log statement, a debugger inspection, reading the relevant code — not a fix.]
```

Keep this document open as you debug. Update it as you learn. When you identify the actual cause (which may differ from your hypothesized cause), note that too. By the time you write the fix, you should be able to point to every field and say: this is what I knew, this is what I found, this is why the fix addresses the actual cause and not just the symptom.

---

## Pitfalls

**Pitfall 1: Shotgun editing**
The tell: You've changed five things in the last ten minutes and the error is still there, but you're not sure which of your changes did what.
Fix: Revert everything. Go back to the original failing state. Write the expected/actual pair. Then make one change at a time, verifying the result after each change, so you know exactly what each edit did.

**Pitfall 2: Fixing the symptom**
The tell: The error message went away but the user experience is still broken — or the test passes but a different test now fails.
Fix: Ask yourself: "Did I address the place where the incorrect data or behavior was created, or the place where it crashed?" If you patched the crash site, trace back to where the bad value came from and fix it there.

**Pitfall 3: Trusting the first error message as the bug location**
The tell: You spend twenty minutes examining the code at the stack trace location and can't find anything wrong with it.
Fix: Step back. The code at the crash site might be perfectly correct — it simply received bad input. Trace where its inputs come from. The bug is likely in that upstream path.

**Pitfall 4: Assuming you know without checking**
The tell: You say (aloud or internally) "I know what's wrong, it's obviously the X," and start changing X immediately without verifying that X is actually behaving incorrectly.
Fix: Write down your hypothesis explicitly, then design the cheapest possible check that could falsify it. A hypothesis you haven't tested is just a guess. Check it first; change it after.

**Pitfall 5: Emotional debugging under pressure**
The tell: Your changes are getting faster, less deliberate, and less reversible. You've lost track of what state the code is in. You're changing multiple things at once.
Fix: Stop. Breathe. Revert to a known state. Write the expected/actual pair from scratch. The five minutes you spend doing this will save you more than five minutes of flailing.

**Pitfall 6: Treating "I don't understand this code" as "the code is wrong"**
The tell: You're confused by a piece of code and immediately assume it's the bug, rather than recognizing that your mental model might simply be incomplete.
Fix: Before concluding the code is wrong, ask: "Is it possible this code is correct and my expectation is the problem?" Read the code carefully, read any documentation or tests, and update your mental model before forming a hypothesis.

---

## Terms used

- **Bug**: A gap between what you believe the code does and what it actually does. The word covers both the faulty logic and the incorrect mental model; debugging closes both gaps simultaneously.

- **Symptom**: The observable sign that something is wrong — the error message, the crash, the wrong output, the failing test. The symptom is where the problem became visible, not necessarily where it originated. It is the last domino.

- **Cause**: The immediate reason the symptom occurred — the specific code path, data value, or condition that produced the incorrect behavior. Distinguishing the cause from the symptom is the core skill of this lesson.

- **Root cause**: The deepest underlying reason the bug exists — the incorrect assumption, missing validation, or logical error that, if corrected, would prevent the entire failure chain. Cause and root cause are sometimes the same; often they are not. The root cause is the first domino.

- **Expected vs. actual**: The two-part framing that converts a vague sense that something is wrong into a specific, investigable gap. Expected is what you believed would happen; actual is what happened. Together they define the target of the investigation.

- **Regression**: A bug that was not present in a previous version of the code — the behavior worked correctly before and now does not. Knowing whether a bug is a regression constrains where the cause can be (it must be in the code that changed). Covered in depth at Rung 6.

- **Reproduction (repro)**: The ability to trigger the bug reliably on demand. You cannot debug what you cannot reproduce. This lesson uses the term in passing; Rung 3 is dedicated entirely to the art of producing a minimal, reliable reproduction.

- **Confirmation bias**: The tendency to seek out evidence that confirms your existing hypothesis while discounting evidence that contradicts it. A particularly dangerous failure mode in debugging: you believe you know what's wrong, so you unconsciously interpret ambiguous evidence as supporting your belief. The fix is the scientific discipline of rung 4 — explicitly trying to prove your hypothesis wrong, not right.

- **Differential diagnosis**: A concept borrowed from medicine — the practice of systematically listing all possible causes of a symptom and ruling them out with evidence until one remains. A useful mental model for hypothesis generation when the cause is not obvious.

---

## Going deeper

**Read:** The rest of this guide builds directly on the foundation laid here. Before adding any new technique, verify you can reliably produce the expected/actual artifact for any bug you encounter. That habit is the prerequisite for everything that follows.

**Practice:** Find a bug you fixed in the last month — from your own code, a code review, or a closed ticket. Reconstruct the expected/actual pair retroactively. Then ask: was the first error message pointing at the bug, or at the crash site? How many dominoes were between the symptom and the cause? Write down what you would do differently now that you have this framing.

**Practice:** The next time something breaks while you're working, stop before you touch anything. Write the expected/actual pair in a scratch file. Force yourself to write one full sentence separating the symptom from the hypothesized cause. Only then proceed. Do this ten times in a row, and the habit will begin to feel automatic.

**Bridge to Rung 2:** You now have a framework for what you're looking for — the gap between expected and actual, and the distinction between symptom and cause. The next question is: what evidence does the system already hand you for free, before you probe anything? Stack traces, error types, log lines, and exit codes all contain information that narrows the search space before you touch a single line of code. A developer who reads that evidence carefully before acting is doing less work overall, not more — the evidence tells you where *not* to look, which is almost as valuable as telling you where to look. That is what Rung 2 is about.
