# Rung 4 — The Scientific Loop: Hypothesize and Falsify

> **The difference between an hour and a week is method**: debugging is not a sequence of edits — it is a loop of falsifiable hypotheses, and the fastest debuggers are the ones who most eagerly try to kill their own theories.

**Tier:** Novice  ·  **Lesson handle:** A written hypothesis log with at least three hypotheses, each recording a falsifiable prediction, the one-variable experiment used to test it, and the result — including one favorite theory you actively disproved.

---

## Intuition

Picture two people. The first is a tinkerer. A bug appears and they immediately start changing things — comment out this line, swap in a different value, restart the server, try a different browser. They are busy, they are moving fast, and they have been at it for four hours. The bug is still there. They are not quite sure which of the fourteen changes they made are still in place. They have a vague sense that it "might be the database" but they have no idea why, and they have no record of what they already tried. If you asked them to explain the bug right now, they would trail off. They are lost.

The second person is a scientist. They looked at the same evidence — the same stack trace from Rung 2, the same minimal reproduction from Rung 3 — and they wrote down a sentence: "I think the session token is being cleared before the redirect handler fires." Then they asked themselves: if that were true, what would I observe? They wrote: "If the session is cleared early, then logging the session object at the top of the redirect handler should show it as null or empty." Then they asked: what is the cheapest test that could prove that sentence wrong? They added one log line, ran once, read the output. The session was not null. Hypothesis dead. Good. That took four minutes. Now they have a shorter list of possible causes. They write down the next hypothesis.

In an hour, the second person has three dead hypotheses, one live one, and a clean change that fixes the bug.

This is the entire insight of Rung 4: debugging has a method, and the method is borrowed from science. Not because programmers need to be more academic, but because the scientific loop is the only process that guarantees you are actually learning something every time you run an experiment. The tinkerer might stumble onto the fix, but they cannot tell you what caused the bug. The scientist will find it and explain it.

The canonical image of this method in popular culture is House M.D. — the TV doctor who treats every diagnosis as a differential, a list of competing hypotheses ordered by likelihood and consequence. The team proposes causes, runs the cheapest test to cross one off the list, and when the list gets short enough, they have the answer. The show is melodramatic, but the method is sound: propose, test, cross off, repeat. Debugging is differential diagnosis for code.

---

## What's actually happening

### The loop, step by step

The scientific loop has six stages. They are not a waterfall — you cycle through them repeatedly, often very quickly, until the bug is found and understood.

**Observe.** You have a symptom. The test is failing. The response returns the wrong data. The UI flickers. This is the raw input. You are not yet interpreting. You are collecting: what exactly happens, under what exact conditions, consistently or sometimes, on which inputs, in which environment. The quality of your observation sets a ceiling on every subsequent step. A vague observation ("it sometimes crashes") produces vague hypotheses. A precise observation ("the crash happens on the third request in a session when the payload size exceeds roughly 8 KB") produces precise, testable hypotheses.

**Hypothesize.** A hypothesis is a candidate cause. Given your observation, what mechanism in the code could produce it? A hypothesis is not a fix; it is a claim about the state of the system. "The authentication token is expiring before the second request completes." "The sort comparator is not stable and produces a different order with larger data sets." "The event listener is being registered twice because the component re-mounts." Each of these is a named, specific, checkable claim about what is happening.

Writing your hypothesis down — even one sentence in a notes file, a comment, a notebook — matters more than it sounds. The act of writing forces precision. "I think it's something with the database" is not a hypothesis. "I think the connection pool is exhausted because the previous query never releases its connection" is a hypothesis.

**Predict.** This is the step that separates the scientific loop from ordinary guessing, and it is the step most people skip. A prediction says: if this hypothesis is correct, then when I run this specific experiment, I will observe this specific result. 

The prediction must be falsifiable. That means: you can imagine a world where the experiment runs and the result is different from what you predicted. If you cannot imagine that, the experiment will not teach you anything. "If the connection pool is exhausted, then logging the pool size before the query should show zero available connections" is falsifiable. "Something might be wrong with the database" is not falsifiable; no single result could prove it wrong, because it is too vague to be wrong.

A good prediction is almost like a bet. You are putting your theory on the line. If you are right, you will see X. If you are wrong, you will see something else.

**Experiment.** This is where you touch the code. You add the log statement. You inject the intermediate assertion. You reproduce the scenario with a controlled variation. The experiment is a controlled action designed to produce evidence that can confirm or deny the prediction.

The key constraint: change one thing. One variable at a time. If you add a log statement and also change a code path and also switch from development to production mode, and then the bug disappears, you have learned nothing. You do not know which change mattered. You cannot confidently revert the others. You cannot explain the bug to the next person. You are back to being the tinkerer.

"One variable at a time" sounds obvious. It is astonishingly easy to violate under pressure. You will be tempted. Resist.

**Update.** You read the result. There are three meaningful outcomes. First: the result matches your prediction, which is weak evidence that the hypothesis is correct (you have failed to disprove it, not proven it). Second: the result does not match your prediction, which is strong evidence that the hypothesis is wrong — rule it out, move to the next one. Third: the result is ambiguous or unexpected, which usually means your understanding of the system has a gap — update your mental model and write a new hypothesis.

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Predicted: write falsifiable prediction
    Predicted --> Tested: run one-variable experiment
    Tested --> RuledOut: result contradicts prediction
    Tested --> StillAlive: result matches prediction
    StillAlive --> Predicted: design next disproving test
    RuledOut --> [*]
    StillAlive --> Confirmed: survives repeated attempts to kill it
    Confirmed --> [*]
```

*A hypothesis holds exactly one status at a time — the loop only advances by trying to kill it, not confirm it.*

This asymmetry is important. A matching result is a failure to disprove — it does not prove anything. A non-matching result is a definitive signal. Disconfirmation is the high-value signal in the loop. This is why you should prefer experiments designed to disprove rather than experiments designed to confirm. More on this below.

**Repeat.** You loop. Each cycle narrows the space of possible causes. After three or four well-chosen experiments, even on a genuinely subtle bug, you typically know where to look.

---

### Falsifiability: what makes a hypothesis useful

A hypothesis that cannot be falsified is not wrong — it is useless. It gives you no handle, no lever, nothing to test.

Compare these two:

- "I think there might be some sort of race condition somewhere in the async code."
- "I think the cache write and the request handler are racing — if I add a small artificial delay before the cache write, the bug should become more frequent."

The first is a guess with no traction. The second makes a concrete prediction (more delay should increase bug frequency), specifies an experiment (add an artificial delay), and could clearly be falsified (if adding the delay has no effect on frequency, this theory is wrong).

You do not need to be certain. You need to be specific enough that the experiment could tell you you are wrong. That specificity is what makes the experiment worth running.

---

### Prefer disproving experiments, not confirming ones

Here is the trap that drags debugging sessions from hours into days: confirmation bias. You form a theory, you like the theory, and unconsciously you start looking for evidence that supports it and ignoring or discounting evidence that undermines it.

The tinkerer form of confirmation bias looks like this: you try a change, the bug appears slightly less often, and you conclude you found the right area. But the bug is still there, and the reduction was random. You keep tugging on this thread for another hour before you accept it was a dead end.

The explicit form looks like this: you have a hypothesis that the bug is in module A. You inspect module A very carefully and find some slightly suspicious code. You spend ninety minutes refactoring it. The bug persists. Module A was fine.

The antidote is to ask, for every experiment: "Am I designing this test to confirm what I already believe, or to disprove it?" Actively ask what result would prove you wrong, and then try to produce that result.

This is counterintuitive. It feels wrong to try to kill your own favorite theory. But it is the move that separates fast debuggers from slow ones. If your theory is right, it will survive attempts to kill it. If it is wrong, you want to know that in four minutes, not four hours.

In practice: when you have a hypothesis you are emotionally invested in, ask yourself "what would I expect to observe if this hypothesis were false?" Then run that experiment first. If you see exactly that, your hypothesis is dead. Good. Move on.

---

### One variable at a time: the controlled experiment

The phrase "controlled experiment" has a precise meaning: you change exactly one thing between the old run and the new run. Everything else — environment, input, configuration, code — is held constant.

This is harder than it sounds. Bugs that span multiple systems often tempt you to change several things at once: "Let me upgrade the library, fix this null check, and also switch to the new API endpoint, and then see if the error goes away." This is understandable under time pressure. It is expensive.

The problems with multi-variable changes:

First, if the bug disappears, you do not know which change fixed it. You may have introduced a compensating error elsewhere that is now masking the original bug. The bug will resurface in a different guise.

Second, if the bug persists, you have not learned anything — you have only confirmed that those three specific changes, in combination, did not fix it. The space of possibilities has not narrowed.

Third, you cannot write a regression test for a bug you do not understand. You cannot explain it in the PR description. You cannot help the next person who encounters it.

Discipline: when you feel the pull to try multiple things at once, pause. Write down all the things you want to try. Then sequence them — try one, observe, record, then try the next. The overhead is small. The information gain is substantial.

---

### The ledger: your external memory

Hard bugs take longer than one uninterrupted sitting. They span days, interruptions, context switches, other people. Memory is the weakest tool in the debugging toolbox. The ledger is the solution.

A debugging ledger is a running record of what you have learned. It does not need to be elaborate. It can be a notes file open next to your editor, a comment block at the top of a test file, a message thread with yourself, a piece of paper. What matters is that it captures:

- The hypotheses you have considered
- The predictions each one made
- The experiments you ran
- The results you observed
- Whether each hypothesis is ruled in or ruled out

The ledger protects you from three expensive failure modes. First, re-testing dead ends. Without a record, you will have the same "I wonder if it's the cache" thought at 2pm that you had and ruled out at 10am. The ledger catches you and saves you thirty minutes. Second, losing progress during context switches. When you come back to a hard bug after lunch or the next morning, you can read the ledger and be immediately productive instead of reconstructing the investigation from scratch. Third, handoff failure. If someone else needs to pick up the investigation, the ledger gives them a standing start. A well-kept ledger is a gift to your future self and to your colleagues.

One more thing the ledger does: it shows you when you are going in circles. If you read back through and find you have tried variants of the same hypothesis three times with slightly different phrasings, the ledger makes that visible. You are rabbit-holing. Time to step back and consider fundamentally different hypotheses.

---

### Eagerness to kill your favorite theory

The most reliable signal that someone is a fast debugger is not intelligence or experience — it is how quickly they kill their own favorite theory.

Fast debuggers hold their theories lightly. They are curious about being wrong. When an experiment produces a result that undermines their hypothesis, they feel a small professional satisfaction — that is information, that is progress — rather than disappointment.

Slow debuggers protect their theories. When the experiment does not go as expected, they reach for explanations: maybe the log isn't showing up correctly, maybe the test environment is weird, maybe the timing was off. Sometimes those explanations are correct. Usually they are rationalization.

The habit to build is this: after each experiment, before you interpret the result, read it as literally as possible. What did the system actually show you, without any filtering? Then ask: does this result support or contradict my hypothesis? If it contradicts, say so explicitly, write it in the ledger ("Hypothesis 2 — RULED OUT, session was not null"), and move on.

You will be wrong about half of your hypotheses on a hard bug. That is not a failure. That is the method working.

---

### The binary thinking trap

One final subtlety. The scientific loop can be misapplied if you treat cause as a binary: either module A is the cause or it is not. Reality is less clean. The actual cause of many bugs is an interaction between two or more things, neither of which alone would trigger the symptom.

Concretely: you test whether the bug appears when you use input A. It does not. You test whether it appears with input B. It does not. You test both A and B together. It does. The bug requires both. A hypothesis like "the bug is caused by input A" is technically falsifiable and correctly falsified, but it led you to miss the interaction.

Interactions are common. Think of them as a category when your hypotheses keep getting ruled out but the bug is definitely still real. Ask: "Is there a configuration of two or more things that together cause this, that neither would cause alone?" That question often unlocks a new family of hypotheses.

The broader point: when the loop is not converging, it is often because you are thinking about cause as a single switch flipping. Try to frame hypotheses about relationships and combinations, not just single components.

---

## The workflow (copy this)

This is the scientific loop as a step-by-step procedure. Follow it until the bug is resolved.

**Step 1 — Write down what you know for certain.**
State the symptom as precisely as possible. What exactly happens? Under what inputs or conditions? How reliably? Do not mix in theories yet. Just facts. Write them in the ledger.

**Step 2 — Generate hypotheses.**
Looking at the observed facts, write down every candidate cause you can think of. Do not filter yet — write them all. Aim for at least three distinct hypotheses before you run any experiments. Getting a full list before you start experimenting prevents you from locking onto the first plausible-sounding idea.

**Step 3 — Order by likelihood and cheapness.**
For each hypothesis, estimate: how likely is this, and how cheap is it to test? Order your list so you are testing the most likely and cheapest hypotheses first. If two hypotheses are equally likely, always test the cheaper one first.

**Step 4 — For the top hypothesis, write a falsifiable prediction.**
Fill in the sentence: "If this hypothesis is correct, then when I [run this specific experiment], I will observe [this specific result]." Write it in the ledger before you run the experiment.

**Step 5 — Design the cheapest disproving experiment.**
Before you design a confirming test, ask: what result would prove this hypothesis wrong? Design an experiment that would produce that result if the hypothesis is false. Often the cheapest disproving experiment is a single log statement, a short test case, or a simple input variation.

**Step 6 — Change one variable.**
Before running, verify that you are changing exactly one thing. If you have accumulated multiple changes in your working tree, revert to a clean state and apply only the change the experiment requires.

**Step 7 — Run the experiment and read the result literally.**
Look at what the system actually produced. Before interpreting, write the raw result in the ledger.

**Step 8 — Update the ledger and your hypothesis list.**
Does the result match the prediction? If yes: hypothesis survives, it is still a candidate, you have not proven it — note "not yet disproved." If no: hypothesis is ruled out — note "RULED OUT" and the reason. If ambiguous: write what you actually saw and what gap in your mental model it reveals.

**Step 9 — Repeat from Step 4 with the next candidate.**
Continue until the hypothesis list is reduced to one surviving candidate. When you find the cause, write a one-sentence explanation of it in the ledger, then fix it.

**Step 10 — Verify the fix is targeted.**
After the fix, re-run the full reproduction from Rung 3. Confirm the symptom is gone. Then, if the codebase has a test suite, add a test that would fail without the fix. This is the regression test — it ensures you never silently reintroduce this bug.

---

## Produce the artifact

This is your hypothesis log template. Copy it into a notes file at the start of any non-trivial debugging session. Fill it in as you go, not after.

```
# Hypothesis Log
## Bug / Symptom
[Exact description of what is happening and under what conditions]

## What I know for certain
- [Fact 1]
- [Fact 2]
- [...]

---

## Hypothesis 1: [Short name]
**Claim:** [One sentence stating the candidate cause]
**Prediction:** If this is correct, then [experiment] will produce [specific result].
**Experiment:** [What exactly I will change or observe — one variable only]
**Result:** [What I actually observed]
**Status:** RULED OUT / STILL ALIVE
**Notes:** [Why it was ruled out, or what else it suggested]

---

## Hypothesis 2: [Short name]
**Claim:**
**Prediction:**
**Experiment:**
**Result:**
**Status:**
**Notes:**

---

## Hypothesis 3: [Short name]
**Claim:**
**Prediction:**
**Experiment:**
**Result:**
**Status:**
**Notes:**

---

## Root Cause (when found)
[One sentence: the actual mechanism that caused the symptom]

## Fix
[What was changed and why]

## Regression test
[Where the test lives, or why one was not written]
```

The only rule for using this template: fill in the **Prediction** and **Experiment** fields before you run the experiment. If you fill them in after, you are fooling yourself. Hindsight makes everything look like it was expected.

Include at least one entry where **Status** is RULED OUT on a hypothesis you initially believed was the most likely cause. If every hypothesis you formed turned out to be correct, you were not trying hard enough to kill them. The honest debugger is the one who killed the best theory they had.

---

## Pitfalls

**Pitfall 1: Confirmation bias — "theory love"**
The tell: you keep finding reasons your first hypothesis is still alive even as the evidence weakens. You run three experiments, each of which would have ruled it out, each of which you explained away ("the log might be buffered," "the test environment is probably different"). The hypothesis has survived not because it is correct but because you protected it.
Fix: After each experiment that does not kill a hypothesis, ask yourself aloud: "Am I reading this result objectively, or am I protecting a theory?" Then try to design the next experiment to maximally disprove it. Also useful: share your hypothesis and the evidence with a colleague and ask them what they would conclude. Fresh eyes are immune to your confirmation bias.

**Pitfall 2: Multi-variable changes**
The tell: you fix the bug but when your colleague asks "what was wrong?" you say "I changed a few things and it started working." You are not sure which change mattered. You remove one of the changes as an experiment and the bug comes back, but now you have lost an hour undoing and redoing.
Fix: Before running any experiment, do a quick diff of your working tree. If more than one thing has changed, stash or revert everything except the single change your current experiment requires. It feels slower. It is not.

**Pitfall 3: No record keeping**
The tell: on day two of a hard bug, a colleague asks where you are, and you find yourself saying "I've tried a bunch of stuff" without being able to say specifically what. You go to re-run an experiment and realize you cannot remember whether you already ran it. You spend thirty minutes on a dead end that you ruled out yesterday.
Fix: Open the hypothesis log template at the start. Even if you are confident the bug will be quick to find, the log is cheap to keep and expensive to not have. The moment you think "this might take a while," you should already have it open.

**Pitfall 4: Rabbit-holing on one theory**
The tell: you have been investigating one hypothesis for more than thirty or forty minutes. You have run multiple experiments, each of which has slightly changed the behavior in interesting ways, but you have not gotten a definitive ruled-in or ruled-out verdict. You keep digging.
Fix: Time-box each hypothesis. If a hypothesis has not been definitively confirmed or ruled out after a fixed number of experiments (three is a reasonable limit), park it. Write in the ledger "inconclusive — revisit." Move to the next hypothesis on the list. Often you will come back to the parked one with fresh context after ruling out two others, and the answer becomes obvious.

**Pitfall 5: Treating a passed experiment as proof**
The tell: the experiment produced the result you predicted, so you conclude the hypothesis is confirmed and proceed to write the fix. The fix does not work, or it works but a different manifestation of the same bug appears.
Fix: Internalize that a passed experiment is a failure to disprove, not a proof. A hypothesis can survive ten experiments and still be wrong. What actually gives you confidence is a convergence of multiple independent experiments pointing to the same cause, combined with a causal explanation that accounts for all the observed symptoms. When you have that, you are not proven right — you are well-positioned to make an informed fix. Stay humble until the fix is verified.

**Pitfall 6: Mistaking a symptom for a cause**
The tell: your hypothesis is "the bug is that the value is null here." That is not a hypothesis about cause — it is a redescription of the symptom. You confirm it (yes, the value is null), but you have not gotten any closer to understanding why.
Fix: When you catch yourself writing a hypothesis that is a restatement of what you already observed, push one level deeper. Ask: "If this is true, what made it true?" A useful hypothesis names a mechanism — a code path, a race, a missing initialization, a wrong assumption at a boundary — not just a variable state.

---

## Terms used

- **Hypothesis**: A specific, named candidate cause for an observed bug. A hypothesis makes a claim about the mechanism producing the symptom. It is distinct from a guess because it is precise enough to test, and distinct from a fix because it does not change anything — it only claims something about what is happening.

- **Falsifiable / falsification**: A hypothesis is falsifiable if you can construct an experiment whose result could prove it wrong. Falsification is what happens when the experiment's result contradicts the prediction, ruling out the hypothesis. Falsifiability is not about whether something is false — it is about whether it could in principle be shown to be false by evidence.

- **Prediction**: The specific, observable outcome you expect to see if the hypothesis is correct. Written before the experiment, not after. A prediction is valid only if you can describe what a non-matching result would look like.

- **Experiment**: A controlled action taken to test a hypothesis. A good debugging experiment changes exactly one thing, observes the result, and was designed with a specific prediction in mind. Changing one variable at a time is what makes it a controlled experiment rather than random tinkering.

- **Confirmation bias**: The tendency to seek, favor, and remember evidence that supports what you already believe, and to discount or explain away evidence that contradicts it. In debugging, confirmation bias is the primary reason a fast investigation turns slow. The antidote is to design experiments that try to disprove your current favorite hypothesis.

- **Controlled experiment (one variable at a time)**: An experiment that changes exactly one thing between the baseline run and the test run, so that any difference in outcome can be attributed to that one change. Changing multiple things simultaneously destroys the controlled nature of the experiment and removes your ability to attribute outcomes.

- **Differential diagnosis**: A method borrowed from clinical medicine: maintain a list of candidate causes ranked by likelihood, and use tests to cross them off until only one remains. The diagnostic process is a loop of hypothesis → test → elimination, not a direct path to the answer.

- **Scientific loop**: The debugging method described in this lesson: observe → hypothesize → predict → experiment → update → repeat. Each iteration narrows the space of candidate causes. The loop terminates when one hypothesis survives all disproving attempts and fully explains all observed symptoms.

- **Ledger (rule-in / rule-out notes)**: A persistent written record of the investigation: hypotheses proposed, predictions made, experiments run, results observed, and verdicts reached. The ledger is the external memory that prevents re-testing dead ends, survives context switches, and enables handoffs to other investigators.

- **Symptom**: The observable manifestation of a bug — what you see, not what is causing it. A crash, a wrong return value, a missing UI element. The symptom is almost never the cause; it is the starting point of the investigation.

- **Bug**: A discrepancy between what the code actually does and what it is supposed to do. A bug is a gap in the system's behavior relative to its specification, not necessarily an error in the code's syntax or a crash. Silent wrong behavior is still a bug.

---

## Going deeper

**Read:** Any introduction to the philosophy of science covering Karl Popper's concept of falsificationism will deepen your intuition for why disproving experiments are more informative than confirming ones. You do not need the academic version; the core idea is: a theory that cannot be falsified is not a scientific theory, and a theory that has survived many serious attempts to disprove it is more credible than one that has merely been confirmed.

**Practice:** Take the last bug you fixed by "trying things" and reconstruct it using the hypothesis log template. How many of the things you tried were implicitly testing a hypothesis? What was the hypothesis? Could you have written a disproving experiment at the start that would have gotten you there faster? This retrospective is one of the highest-value debugging training exercises available.

**Practice:** On your next debugging session, start the hypothesis log before you touch any code. Write at least three hypotheses before you run any experiment. Force yourself to write the prediction before you run the test. At the end, count how many hypotheses you ruled out versus confirmed.

**Bridge to Rung 5:** The scientific loop gives you the method. What it does not give you is visibility into live program state. When you write "I predict the session object will be null," you need a way to observe it. A log statement is one way, but it is blunt — it shows you only what you explicitly print, at the moment you thought to print it. A debugger is the precision instrument: you attach it to the running process, pause execution at any point, and inspect the full state of the program — every variable, every stack frame, every closure, every object in the heap. Rung 5 is about learning that instrument. The workflow you built here — form a hypothesis, write a prediction, design a disproving experiment — becomes dramatically more powerful when the experiment is "let the program run to this exact point and show me what every relevant variable actually contains," rather than "hope the log statement I added captures the right information at the right time." The loop is the same. The instrument gets sharper.
