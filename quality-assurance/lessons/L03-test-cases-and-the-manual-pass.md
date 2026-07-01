# Test Cases, Checklists, and the Manual Pass

> **The recipe and the pre-flight card**: A test case is a recipe another cook can follow to produce the exact same dish; a checklist is the laminated pre-flight card that makes a routine surface safe every time you touch it.

**Tier:** Novice  ·  **Lesson handle:** A small test-case suite for one feature covering happy path, two or more negative paths, and boundaries — each with precondition, steps, and expected result — run as a manual pass with recorded verdicts and evidence.

---

## Intuition

Think about a recipe. A good recipe does not say "add some salt and cook until done." It says: start with these specific ingredients at room temperature, do these steps in this order, and the result will be a loaf that springs back when you press the center and reads 93°C at the core. Another cook — a stranger, a future version of yourself, someone who has never met you — can follow that recipe, in any kitchen, and confirm whether the output matches the described result. They do not need to interpret what "looks right" means. The expected outcome is specified.

A test case is exactly that recipe, applied to software. It begins with a setup — the kitchen and ingredients — called the precondition. It has a numbered sequence of actions, the steps. And it ends with a specific, observable result: not "the form works," but "the success banner reads 'Account created' and the user's email appears in the confirmation line beneath it." Anyone — a new hire, a contractor, a developer doing a quick self-check — can execute that test case and reach the same verdict you would.

Now extend the analogy. Imagine you run a restaurant and every shift a cook preps the same five dishes for the lunch rush. You could hand them the recipe binder every time and make them re-read everything. Or you could distill the critical checkpoints into a laminated card that hangs by the station: the pre-flight checklist. Pre-flight checklists are not dumbed-down recipes. They are the accumulated wisdom of what actually goes wrong in practice, compressed into a fast, repeatable format. Commercial pilots use them not because they forget how to fly but because memory under pressure is unreliable, and a missed step during startup has killed people.

The manual pass — executing a set of test cases systematically and recording the results — is where these two tools come together. You are not poking around randomly. You are following your recipe book, noting which dishes came out right and which didn't, and keeping the kitchen log that lets someone reconstruct exactly what happened and why.

One more thing the recipe analogy illuminates: a cookbook only tells you how to make the dishes the author knew about. It cannot protect you from discovering, mid-service, that a customer is allergic to something not mentioned, or that your oven runs hot. Scripted test cases are similarly constrained to what you already thought of. They are strong at confirming the known. They are structurally blind to the unknown. That humility matters, and we will return to it.

---

## What's Actually Happening

### The anatomy of a test case

A test case has three required parts. Without all three, it is not a test case — it is a note.

**Precondition** is the starting state of the world before you take any action. This is the most commonly skipped part, and its absence is the most common cause of non-reproducible test runs. "User is logged in" is a precondition. "The cart has two items: one in-stock, one out-of-stock" is a precondition. "The account has email notifications disabled" is a precondition. If the precondition is not stated, two people running the "same" test case are running different experiments. One of them finds the bug; the other doesn't; they argue about whose environment is broken.

Preconditions should be specific enough that someone can set them up from scratch. "Test user exists with valid payment method attached" is better than "user with payment set up." If setting up the precondition requires its own steps — creating an account, seeding data — document those separately or reference a shared test-data setup document. The test case itself should start at the moment the precondition is true.

**Steps** are the numbered sequence of actions the tester takes. Each step is one action. Not "fill in the form and submit" — that is two or three actions. "Type 'alice@example.com' in the Email field," "Type 'hunter2' in the Password field," "Click the Create Account button." The level of granularity should be fine enough that a new person cannot take a wrong turn between steps. The enemy here is the pronoun "it" — "click it," "fill it in," "submit it." What is "it"? Name the element.

**Expected result** is the specific, observable state of the system after the final step. Not "it works" or "no error." Observable means: a banner appears with this text; the URL changes to this path; the item count in the cart badge decrements by one; the database record shows this field value. If the expected result requires judgment to evaluate — "the page looks correct" — the case is not done yet. Push yourself: what does correct look like? If you cannot specify it, you do not fully understand the feature yet, which is itself useful information.

A well-written test case also has:

- **A unique identifier** (TC-001, TC-023, etc.) so you can reference it in bug reports and test runs without re-describing it.
- **A title** — a one-line description of what it covers (e.g., "Signup: valid email and password creates account and shows confirmation").
- **Optionally, test data** — specific values to use (the exact email address, the boundary-case quantity, the special character string).

### Deriving test cases from a feature

Given a feature or user story, how do you decide which test cases to write? There is a simple mental model: cover the space of possible inputs and system states by moving through four zones.

**The happy path** is the primary intended use: the user does exactly what the feature was built for, with valid data, in the expected environment, making no mistakes. Every feature has exactly one canonical happy path. It is the scenario most likely to be tested by the developer who built it, and the one most likely to work. Write it first, but know it is the floor, not the ceiling.

**Obvious error paths** are the situations the system is explicitly designed to handle: submitting a form with a required field empty, entering a password that doesn't meet the minimum length, trying to pay with an expired card, attempting to upload a file type that isn't supported. For each of these, the question is not just "does the system reject it?" but "does it reject it cleanly?" — with a clear, helpful message, without corrupting state, without leaking internal detail.

**Boundary cases** are the edges of valid ranges. If an input accepts 1 to 100 characters, the boundaries are 0, 1, 2, 99, 100, and 101. If a quantity must be at least 1 and at most 999, test 0, 1, 2, 998, 999, and 1000. Boundaries are where off-by-one errors live. They are where "less than or equal to" gets misimplemented as "less than." Write at least the lower boundary (the minimum valid value), the value just below it (the first invalid), the upper boundary (the maximum valid), and the value just above it (the first invalid above). For string inputs: empty string, single character, maximum length, and one character over maximum.

**Special and surprising inputs** are the cases that fall outside the explicit validation spec but a real user might attempt: a very long name that wraps awkwardly, an email address with unusual-but-valid characters, a quantity entered as a decimal when the field expects an integer, a Unicode emoji in a name field, a script tag in a text input. These are not edge cases in the boundary sense — they are cases that expose assumptions the developer made without writing them down.

A practical rule of thumb for a novice: for any non-trivial feature, aim for roughly one happy path, three to five error paths, and two to four boundaries. This is not a formula — it scales with the complexity and risk of the feature. A password reset flow for a financial application warrants more cases than a display-name change. But it gives you a starting number to work toward.

### Positive testing vs. negative testing

These terms describe two complementary orientations.

**Positive testing** asks: does the system do the right thing when used correctly? It covers the happy path and valid-input variations. The expected results are "the feature works as described." Positive tests confirm that the product delivers its value.

**Negative testing** asks: does the system do the right thing when used incorrectly? It covers invalid inputs, missing required data, unauthorized access attempts, and misuse scenarios. The expected results are not that the system crashes or silently accepts bad data — they are that the system rejects the bad input cleanly: a meaningful error message to the user, no data corruption, no leaked stack trace, no silent wrong-answer.

Negative testing is underweighted by beginners because it feels like testing for failure. But it is exactly as important as positive testing. A system that does the right thing with valid input but corrupts the database on invalid input, or that shows a raw exception to the user when a session expires, has not passed its negative tests. Users misuse features constantly — not out of malice, but because they are distracted, make typos, and approach software with different mental models than the developer had.

The conjunction of positive and negative testing is sometimes called **robustness**: the system does the right thing across the full range of expected inputs, not just the happy ones.

### The manual pass

A manual pass is the disciplined execution of your test case suite, in sequence, with results recorded.

"Disciplined" is doing real work here. A manual pass is not the same as casually clicking around an app. It is:

- **Sequential**: you go through your cases in order. You do not skip cases that feel obvious or that you ran last week.
- **Documented**: you record a verdict (Pass / Fail / Blocked) for each case, with the timestamp, the tester's name or initials, the build or version being tested, and the environment.
- **Evidenced**: for any failure, you capture evidence — a screenshot, a screen recording, a console log, a network response — sufficient to reproduce and communicate the bug. For passes, light evidence (a screenshot of the success state) is optional but sometimes worth the seconds it takes. For critical flows, always capture it.
- **Honest**: if you could not execute a case because its precondition couldn't be set up, you mark it Blocked, not Pass. Blocked is valuable information. Silently skipping cases is not.

The run record — the document showing which cases were run, by whom, on which build, with which verdicts — is the evidence that the test happened. Without it, "I tested it" is an assertion. With it, it is a fact.

### Reusable checklists for recurring surfaces

Some surfaces recur across features and products: the signup flow, the authentication flow, permission-guarded pages, form validation patterns, checkout flows, file upload patterns. For these, it is worth investing in a reusable checklist — a compact, ordered list of the critical things to check every time you touch that surface.

A checklist is not a test case suite. It does not specify full precondition/steps/expected. It is a prompt — a fast memory aid that ensures you do not forget an entire category of check when you are moving quickly. "Verified: empty state handled," "Verified: error message is user-readable," "Verified: page renders on mobile viewport," "Verified: keyboard navigation reaches all interactive elements."

The value of a checklist accumulates over time. The first version you write is a guess. After a few release cycles, each item on the list was put there by a real bug or near-miss. The checklist becomes a compressed incident history: everything the team has ever forgotten, distilled into a prompt so they don't forget it again.

Checklist rot is real. A checklist that has items no longer relevant to the product gets ignored wholesale. Keep them short enough to read in two minutes. Review them quarterly. Delete items that no longer apply. Add items after every significant escape.

### The central humility: confirmed known ≠ quality

Here is the most important conceptual point of this entire lesson, and the most commonly violated: **passing all your test cases means the feature meets the expectations you had when you wrote those test cases. It does not mean the feature is good.**

This is not a pessimistic statement. It is a structural one.

Your test cases are a model of how the feature could be used. Every model is incomplete. You did not think of every input combination. You did not think of every interaction between this feature and every other feature in the system. You did not think of every environment your users will run it in. You did not think of every sequence of actions a user might take before arriving at this screen.

A green test run is necessary evidence that a feature is ready to ship. It is not sufficient. A test suite that covers the happy path and five negative cases has confirmed five things about a feature that has hundreds of possible behaviors. The ones you confirmed are known to work. The ones you didn't cover are unknown.

This is not an argument against writing test cases. A recipe book is still worth having even though it doesn't contain every recipe. The argument is for holding the result with appropriate calibration: "all test cases passed" means "all anticipated scenarios behaved as expected," which is meaningfully different from "this feature is ready for anything users will throw at it."

The failure mode is assuming the two statements are equivalent. Teams that equate green test suites with product quality end up surprised by production incidents in scenarios they never thought to test. The honest stance is: test cases confirm the known; something else must discover the unknown. That something else is the subject of the next rung.

---

## The Workflow (Copy This)

**Step 1: Understand the feature before writing a single case.**

Read the spec, the user story, or the acceptance criteria. If there is no written spec, have a five-minute conversation with the developer or product owner and write down what you understood. The questions you ask during this step often surface ambiguities that save hours later. Ask: "What happens if the user does X?" at least three times with different X values.

**Step 2: Identify the scope of your test case suite.**

Write down the feature name and the specific scope you're covering. Not the whole product — this feature, this flow. If the feature has multiple sub-flows (e.g., a file upload feature with drag-and-drop, file-picker, and URL-import), decide now whether you're covering all three or just the primary one. Out-of-scope items belong on a list, not forgotten.

**Step 3: Brainstorm your cases across four zones.**

On paper or in a scratch doc, list case ideas without worrying about format yet:
- Happy path (one)
- Error paths (what happens with invalid, missing, or malformed inputs?)
- Boundary cases (what are the edges of valid ranges?)
- Surprising inputs (what might a real user try that isn't explicitly described?)

Aim for a raw list of ten to fifteen ideas before filtering.

**Step 4: Write the cases in full.**

For each case you're keeping, write:
- Unique ID (TC-001, TC-002, ...)
- Title (one line)
- Precondition (full setup state)
- Steps (numbered, one action each, no ambiguous pronouns)
- Expected result (specific, observable)

Be ruthless about the expected result. "The form submits successfully" is not an expected result. "A green banner reading 'Password updated' appears at the top of the page, and the user is not redirected" is an expected result.

**Step 5: Set up the test environment.**

Before running, confirm: which build are you testing? What environment (local, staging, production)? Are the preconditions for your first case actually set up? Do you have the test accounts, test data, and access you need? Record the build version and environment at the top of your run log.

**Step 6: Execute the manual pass.**

Go through each case in order. For each one:
1. Set up the precondition exactly as specified.
2. Follow the steps exactly as written. Do not improvise.
3. Compare the actual result to the expected result.
4. Record the verdict: Pass, Fail, or Blocked.
5. For any Fail: immediately capture evidence (screenshot, recording, log) before navigating away.
6. For any Blocked: note the reason.

Do not fix bugs as you find them and then re-test. Log the bug, record Fail, move on. Mixing fixing and testing in the same session contaminates the run record.

**Step 7: File bugs for all failures.**

Each Fail generates a bug report. Reference the test case ID in the bug report. Attach your evidence. The bug report and the test case now cross-reference each other.

**Step 8: Record the run summary.**

At the end of the pass, write a one-paragraph summary: how many cases run, how many passed, how many failed, how many blocked, what the failures were (by test case ID and bug ID). This is the artifact your team uses to decide whether the feature is ready for the next stage.

**Step 9: Distill a checklist.**

After the first full run of a new feature, review your cases and ask: which of these checks should I do every time this surface is touched, even on a quick regression? Compress those into a checklist — bullet points, no detailed steps. File it somewhere the team can find and reuse it.

---

## Produce the Artifact

Below is a template for a test-case suite and a separate checklist template. Copy, fill in, and adapt.

```
TEST CASE SUITE
Feature: [Name of the feature being tested]
Scope: [What is covered; what is explicitly out of scope]
Tester: [Name or initials]
Build/Version: [Build number or commit hash]
Environment: [Local / Staging / Production + browser/OS if relevant]
Run Date: [YYYY-MM-DD]

---

TC-001: [Happy path title — e.g., "Signup: valid email + password creates account"]
Precondition: [Full setup state — e.g., "User is not logged in. No account exists for the email address alice@example.com."]
Steps:
  1. Navigate to [URL].
  2. Enter "alice@example.com" in the Email field.
  3. Enter "SecurePass1!" in the Password field.
  4. Click "Create Account."
Expected result: [Specific, observable — e.g., "Success banner appears: 'Account created. Check your email to confirm.' User remains on the signup page. A confirmation email is sent to alice@example.com."]
Verdict: [ Pass / Fail / Blocked ]
Evidence: [Screenshot filename or "N/A"]
Notes: [Optional]

---

TC-002: [Negative path title — e.g., "Signup: missing email shows inline error"]
Precondition: [User is not logged in. Signup page is loaded.]
Steps:
  1. Leave the Email field empty.
  2. Enter "SecurePass1!" in the Password field.
  3. Click "Create Account."
Expected result: [Inline error appears beneath the Email field: "Email is required." No account is created. Page does not navigate away.]
Verdict: [ Pass / Fail / Blocked ]
Evidence: [Screenshot filename or "N/A"]
Notes:

---

TC-003: [Negative path title — e.g., "Signup: invalid email format shows inline error"]
Precondition: [User is not logged in. Signup page is loaded.]
Steps:
  1. Enter "notanemail" in the Email field.
  2. Enter "SecurePass1!" in the Password field.
  3. Click "Create Account."
Expected result: [Inline error beneath Email field: "Please enter a valid email address." No account created. Page does not navigate.]
Verdict: [ Pass / Fail / Blocked ]
Evidence:
Notes:

---

TC-004: [Boundary title — e.g., "Signup: password at minimum length (8 chars) is accepted"]
Precondition: [User is not logged in. Signup page is loaded. Spec states minimum password length is 8 characters.]
Steps:
  1. Enter "alice@example.com" in the Email field.
  2. Enter "Abcdef1!" in the Password field (exactly 8 characters).
  3. Click "Create Account."
Expected result: [Account is created. Success banner appears. No password-length error.]
Verdict: [ Pass / Fail / Blocked ]
Evidence:
Notes:

---

TC-005: [Boundary title — e.g., "Signup: password at one below minimum (7 chars) is rejected"]
Precondition: [User is not logged in. Signup page is loaded.]
Steps:
  1. Enter "alice2@example.com" in the Email field.
  2. Enter "Abcde1!" in the Password field (exactly 7 characters).
  3. Click "Create Account."
Expected result: [Inline error beneath Password field: "Password must be at least 8 characters." No account created.]
Verdict: [ Pass / Fail / Blocked ]
Evidence:
Notes:

---

RUN SUMMARY:
Cases run: [N]
Passed: [N]
Failed: [N]  (TC-00X, TC-00Y)
Blocked: [N]
Overall verdict: [ Ready for next stage / Not ready — bugs filed ]

---
---

REUSABLE CHECKLIST — Signup/Authentication Surface
(Run this any time the signup, login, or password-reset flow is modified.)

[ ] Happy path: valid credentials → success state confirmed
[ ] Empty required fields → inline error, no submission
[ ] Invalid email format → inline error, user-readable message
[ ] Password below minimum length → inline error, no account created
[ ] Duplicate email (already registered) → clear rejection message, no duplicate account
[ ] Password field masked (characters hidden) by default
[ ] Success state: confirmation message is accurate and user-readable
[ ] No stack trace or internal error detail visible in any failure state
[ ] Flow is completable with keyboard only (Tab to all fields, Enter to submit)
[ ] Error messages disappear or update when the user corrects the input
[ ] On mobile viewport: fields are usable, no overflow or cut-off labels
```

---

## Pitfalls

**Pitfall 1: Only writing happy-path cases**
The tell: Your test suite has one case, or all your cases describe successful outcomes. You tested that the feature works when used correctly and stopped there.
Fix: After writing the happy path, force yourself to ask "what if the user does it wrong?" at least five times. Each answer is a negative-path case. You are not done until you have at least two or three cases that expect the system to reject or handle bad input cleanly.

**Pitfall 2: Vague expected results**
The tell: Your expected results say things like "the page loads," "it works," "no error appears," or "form submits." These cannot be evaluated by someone other than the person who knows what "works" means in their head.
Fix: Replace every expected result with something a stranger could evaluate. Name the element, name the text, name the state. If you cannot specify it, you do not yet know what the feature is supposed to do — find out before writing the case.

**Pitfall 3: Non-repeatable steps**
The tell: Your steps use vague references ("click the button," "fill in the form," "navigate to the page"), ambiguous pronouns ("click it," "enter your details"), or skip setup assumptions ("assuming you're on the signup page"). Another person running your test takes a different path and either gets a different result or gets confused and gives up.
Fix: Read each step as if you have never seen the application. Would you know exactly what to click? Exactly what to type? Exactly where to navigate? If not, add the missing detail. Name UI elements specifically. State navigation targets as URLs where possible.

**Pitfall 4: Equating green cases with quality**
The tell: After a test run where all cases pass, the team's posture becomes "it's fine, we tested it." Conversations about the feature's readiness end with "all tests passed."
Fix: When reporting results, add a sentence about what was not covered. "All twelve cases passed. We did not test X, Y, or Z." This is not pessimism; it is honest communication. The team can then decide whether the uncovered areas warrant more testing before release, or whether the risk is accepted.

**Pitfall 5: Checklist rot**
The tell: Your reusable checklist has items on it that refer to features that no longer exist, flows that were redesigned, or conditions that can no longer occur. People skim past them automatically. Eventually the checklist gets ignored as overhead.
Fix: Keep checklists short (ideally under fifteen items for a single surface). Review every checklist at least once per quarter, or after any significant redesign of the surface it covers. Delete stale items without ceremony. A shorter, accurate checklist gets used; a long, stale one gets skipped.

**Pitfall 6: No evidence captured on failures**
The tell: A test run produces several Fail verdicts, but there are no screenshots, no console logs, no network traces — just the word "Fail" and maybe a vague note. The bug report is filed, but when the developer looks at it they cannot reproduce it or understand what happened.
Fix: Capture evidence immediately on failure, before you click anything else. A screenshot takes three seconds. A screen recording takes slightly more. A console log copy-paste takes ten seconds. That evidence often contains the difference between a bug that gets fixed in an hour and a bug that bounces around for a week because no one can reproduce it.

---

## Terms Used

- **Test case**: A documented scenario consisting of a precondition, a sequence of steps, and a specific expected result — written so that any tester can execute it independently and reach a consistent verdict.

- **Precondition**: The specific state the system (and test data, environment, and user account) must be in before the first step of a test case is executed. The completeness of the precondition determines whether a test is repeatable.

- **Steps to reproduce**: The numbered, granular sequence of actions a tester takes during a test case. Each step is a single action. Specificity is the goal: ambiguous steps produce inconsistent results.

- **Expected result**: The specific, observable state of the system after the final step of a test case. Must be evaluable by someone who did not write the case.

- **Manual pass**: The disciplined, sequential execution of a test case suite, with verdicts and evidence recorded for each case, against a named build and environment.

- **Checklist**: A compact, ordered list of verification prompts for a recurring surface — not a full test case suite, but a fast memory aid to prevent forgetting entire categories of check.

- **Happy path**: The primary intended use of a feature: valid data, correct sequence, expected environment, no user errors. The baseline positive test.

- **Positive testing**: Verifying that the system does the right thing when used correctly, with valid inputs and expected sequences.

- **Negative testing**: Verifying that the system handles invalid inputs, missing data, and misuse gracefully — with clear rejection, no data corruption, and no internal detail leaked to the user.

- **Boundary testing**: Testing at the edges of valid input ranges — the minimum valid value, one below minimum, the maximum valid value, one above maximum — where off-by-one errors and validation gaps are most common.

- **Edge case**: A valid but extreme or unusual input or scenario that falls near the boundary of what the system is designed to handle. Related to but distinct from boundaries.

- **Verification**: Confirming that the system was built correctly according to its specification — checking the output against the spec.

- **Validation**: Confirming that the right thing was built — checking that the spec itself reflects what users actually need.

- **Defect**: A deviation between the system's actual behavior and its specified or expected behavior. Synonymous with bug in most practical contexts.

- **Evidence (repro artifacts)**: Captured artifacts — screenshots, recordings, console logs, network traces — that document what actually happened during a test execution. Critical for bug reports and for confirming a failure is reproducible.

- **Test data**: The specific values used during test execution — email addresses, passwords, quantities, file names. Good test data is chosen deliberately to exercise the scenario being tested.

- **Regression**: Unintentional reintroduction of a defect that was previously fixed, or a new failure in previously working behavior caused by a code change.

- **Exploratory testing**: An approach to testing where the tester simultaneously designs and executes tests, learning about the system as they go — not following pre-written scripts, but using skill and judgment to probe for unexpected failures. Covered in Rung 4.

---

## Going Deeper

**Read:**
- The concept of equivalence partitioning — the formal name for dividing inputs into classes where every value in the class is expected to behave the same way. It is the theoretical underpinning of why you test one value per boundary zone rather than every possible value.
- Any writing on the difference between verification and validation — the distinction becomes important when test cases pass but the feature still fails to serve users.
- Cem Kaner's work on software testing, particularly his writing on the limits of scripted testing. He articulates the "confirmed known" problem more precisely than most.

**Practice:**
- Take any feature you use daily — a search bar, a login form, a shopping cart — and write a ten-case suite for it: one happy path, three negative paths, three boundaries, and three surprising inputs. Then execute it and record the results. You will likely find at least one case where the actual result surprises you.
- Write a reusable checklist for a form surface in a product you work on. Then run it against two different forms. Notice which checklist items apply to both and which are surface-specific. Revise accordingly.
- Practice being ruthless about expected results. Take a test case you have already written and ask: could a stranger evaluate this expected result without seeing the application? If not, rewrite it until they could.

**Bridge to Rung 4:**
Every test case you write represents something you thought of in advance. The gap between your test suite and reality — the space of all the things you did not think of — is not empty. It contains bugs. It contains unexpected interactions. It contains usage patterns that differ from your model of the user. Scripted testing cannot reach that gap by definition; you can only confirm what you already modeled.

Exploratory testing is the discipline of actively working that gap. In Rung 4, you will learn to run charter-driven, time-boxed sessions that treat the application as an adversary to be broken rather than a recipe to be followed. You will learn to move from the known to the unknown deliberately, using what you learn mid-session to steer toward fragility. The test cases you write in this lesson become the foundation for Rung 4: they define the known, and the charter defines the mission to find what lies beyond it.
