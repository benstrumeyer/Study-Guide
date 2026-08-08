# L09 — Run the Validate-Cheaply Loop and Kill Bad Assumptions Before They Cost a Sprint

> **Being wrong early is a feature, not a failure**: the cheapest moment to discover a bad assumption is before engineering commits, not after the sprint review.

**Tier:** Expert  ·  **Lesson handle:** An assumption-risk table for a real upcoming feature, the riskiest assumption ranked and named, a test-design card specifying method and kill result, and a one-line case for running it to a build-now teammate.

---

## Intuition

Imagine you are building a house. Before you pour the foundation, an engineer inspects the soil. If the soil is soft clay, the whole design shifts — you might need pilings, a different footprint, a different material budget. The inspection takes a day. Discovering the clay problem after the first floor is framed takes weeks to fix and costs a structural redesign.

Every feature your team plans to build rests on load-bearing beams of belief. "Admins will trust an auto-scheduling algorithm." "Users will grant calendar access on first ask." "People understand what 'workspace' means in our product context." Most of those beams are fine — they're solid timber, load-bearing and proven. But one or two of them, in almost every plan, are hollow. They look like wood from the outside, but if you lean on them they snap.

The entire validate-cheaply loop is about finding the hollow beams before the house is framed. You do not inspect every beam with equal rigor — that would take longer than building the house. You look hard at the beams that, if hollow, collapse the most structure. You find a test that is just cheap enough to tell the difference between hollow and solid. And you run it before engineering commits.

A fully engineered feature that users don't want costs weeks of sprint work, a week of QA, a week of launch prep, and often months of confusion when the metric doesn't move. The same lesson learned from a paper sketch costs an afternoon and a handful of conversations. The asymmetry is so stark it almost seems too simple — but most teams skip it anyway, because building feels like progress and testing feels like delay.

The reframe is this: a feature killed by a one-day test is not a failure. It is a sprint saved. It is the best possible return on an afternoon.

---

## What's actually happening

### The loop, stated plainly

The validate-cheaply loop has five moves, and you repeat them continuously — interleaved with building, not performed once at the start of a project and then shelved.

1. **Name your assumptions.** Every plan rests on beliefs. Write them down explicitly.
2. **Rank by rework-if-wrong.** Which assumption, if false, forces the most expensive change?
3. **Pick the riskiest one.** Attack that one, not the easiest or most obvious.
4. **Choose the cheapest test that could actually falsify it.** Not the most thorough — the cheapest one that would genuinely change your plan if it returned the wrong result.
5. **Run it, update the plan, repeat.** Move the plan before engineering commits.

This is the build-measure-learn loop applied at the assumption level rather than the product level. The difference matters: build-measure-learn at the product level still costs a sprint before you learn anything. Assumption-level validation happens in hours to days, before code is written.

```mermaid
flowchart TD
    A[Name every assumption in the plan] --> B["Rank by rework-if-wrong"]
    B --> C[Pick the riskiest assumption]
    C --> D[Choose the cheapest test that could falsify it]
    D --> E[Write the kill/change condition before testing]
    E --> F[Run the test]
    F --> G{"Kill condition observed?"}
    G -->|Yes| H[Change the plan]
    G -->|No| I[Confirmed - proceed]
    H --> A
    I --> A
```
*The loop never terminates — each pass surfaces the next assumption to rank.*

### Every plan is a stack of beliefs

Stop thinking of a feature plan as a neutral description of work to be done. Every line of a feature spec encodes beliefs. When a spec says "users will set their preferences in onboarding," it assumes users complete onboarding, care about preferences, understand what the preference options mean, and will remember to apply them later. That is four assumptions in a single sentence, and each one can be wrong.

Common categories of belief in feature plans:

**Demand beliefs** — "Users want this outcome." "This problem is painful enough to change behavior." "People in this segment face this friction."

**Behavioral beliefs** — "Users will do X before doing Y." "People will grant this permission." "Users will return after the first session."

**Comprehension beliefs** — "Users understand what this term means." "People interpret this icon correctly." "Users know they're looking at an editable field."

**Trust beliefs** — "Admins will trust the system's recommendation." "Users will believe this estimate." "People will share this data with us."

**Workflow beliefs** — "Users encounter this friction point at this moment in their job." "The timing of this notification matches when they're ready to act."

None of these are obvious guesses. Many come from reasonable extrapolation of past data or similar products. But reasonable is not validated, and the cost of being wrong varies enormously across them.

### Ranking by rework-if-wrong

The mechanism that makes this loop work is the ranking. You are not trying to validate everything. You are trying to find the one assumption that, if false, collapses the most planned work.

Think of it as expected waste. If assumption A is wrong, what gets thrown away? If only the copy changes, that is cheap rework. If the entire interaction model changes — the user flow, the data model, the API contracts, the state machine — that is expensive rework. Rank your assumptions by the cost of discovering they are wrong after engineering is committed.

A useful quick heuristic: ask "if this assumption is false, what does the team have to undo?" If the answer is "the copy on a button," rank it low. If the answer is "the entire navigation model," rank it high.

A second useful heuristic: ask "how confident are we in this, and why?" If the answer is "we believe it because it seems reasonable" or "a stakeholder said so," that is an untested belief. If the answer is "we watched twelve users do exactly this in a study six months ago," that is a tested belief and ranks lower on your risk list.

The riskiest assumption is usually not the one anyone is worried about. Teams worry about the technically hard parts. The risky assumption is often the one everyone quietly agrees on without evidence, because it seems obvious.

### The cheap-test toolkit

Each method in this toolkit is matched to a class of assumption. The art is picking the method that gives you signal on your specific belief with the least investment.

**Paper prototype**
A hand-drawn or rough digital mock of the interaction, tested with five or fewer representative users. Suited for: comprehension assumptions ("do users understand what this does?"), flow assumptions ("do users know what step comes next?"), and information architecture assumptions ("can users find this in the right place?"). Cost: one afternoon to build, one afternoon to run. Kill signal: users consistently interpret the prototype differently from your intent, try to go a different path, or ask "what does this mean?" on a term you assumed was clear.

**Five-user usability test**
Give representative users a realistic task scenario with a rough prototype (paper or clickable), stay silent, watch them work. This is the method from rung 4, applied at the hypothesis level. Suited for: workflow assumptions ("users will do X before Y"), comprehension assumptions, and flow assumptions. Cost: half a day to recruit, half a day to run. Kill signal: three or more of five users fail the task, take an unexpected path, or express confusion at the moment your plan assumed they would act confidently.

**Fake-door test (painted-door test)**
You surface a UI element — a button, a menu item, a feature toggle — that looks real but leads nowhere (or to a "coming soon" message). You measure whether users click it, and how often. Suited for: demand assumptions ("users actually want this option"), discovery assumptions ("users will notice this entry point"), and priority assumptions ("users want this often enough to justify the cost"). Cost: a few hours of engineering for the placeholder plus instrumentation. Kill signal: click rate is far below the threshold that would make the feature worthwhile to build, or the feature is never found at all.

```javascript
exportButton.addEventListener("click", () => {
  analytics.track("fake_door_click", { feature: "bulk_export", variant: "A" });
  showModal("Bulk export is coming soon - we'll email you when it's ready.");
});
```
*Instrumentation behind a fake-door button — the click is the data, the modal is the honest disclosure.*

**Wizard-of-Oz prototype**
The user interacts with something that looks automated but is actually operated by a human behind the scenes. A chatbot response is actually a person typing. A "smart recommendation" is actually a researcher picking from a list. Suited for: trust assumptions ("users will act on automated recommendations"), value assumptions ("users find this output useful"), and demand assumptions ("users want this kind of intelligence in the workflow"). Cost: a few hours of setup, a few hours of manual operation during the test. Kill signal: users ignore the output, second-guess it, ask how it works in a way that signals distrust, or find it less useful than expected.

```json
{
  "recommendedAction": "reassign_shift",
  "candidate": { "name": "Chen T.", "id": "prov_2291" },
  "confidence": "manually_reviewed_by_researcher"
}
```
*What the "smart" recommendation looks like to the user — actually assembled by a human off-screen.*

**Hallway intercept (guerrilla testing)**
You find someone who is not on your team — a colleague from a different department, someone in a coffee shop, anyone who fits a loose approximation of your user — and spend five to ten minutes showing them something or asking about a behavior. Suited for: fast comprehension checks ("does this label make sense?"), quick flow checks, and initial reactions to a concept. Cost: fifteen to forty-five minutes of your time. Kill signal: the person consistently reads the thing differently from your intent, without any coaching from you.

**Heuristic evaluation**
One or two people with UX knowledge walk through the interface against a structured list of heuristics (Nielsen's ten, or a domain-specific list) and note violations. This is a desk method — no users required. Suited for: spotting usability failures in an existing flow before a study, de-risking a design before it goes to engineers, and identifying obvious friction before you spend time recruiting. Cost: two to four hours per evaluator. Kill signal: a cluster of heuristic violations on the same moment in the flow, especially severity-three or severity-four violations that suggest a fundamental interaction problem.

### Picking the cheapest test that works

The art here is not "pick the most rigorous method." Rigor is not the goal. Learning velocity is the goal.

Ask: "What is the cheapest method that, if it returns the wrong result, I would actually change the plan?" If a hallway intercept with three people asking about a label is enough to falsify the comprehension assumption, do not run a formal recruited study. If the assumption is about whether a specific population of enterprise admins trusts automated recommendations, a hallway intercept with a colleague is not enough — you need something closer to a Wizard-of-Oz test with actual admins.

The test must be genuinely falsifiable. This is the hard part. A falsifiable test has a pre-defined result that, if observed, changes the plan. "If three of five users cannot explain what 'workspace sync' means without help, we rename this concept before building it." That is a falsifiable test. "We'll do some testing to get a feel for things" is not — it produces impressions, not a decision rule.

If you cannot define the kill-or-change result before running the test, you are not ready to run the test. Write the kill condition first.

### Learning velocity over thoroughness

The metric that matters in the validate-cheaply loop is not the quality of any individual test. It is how many assumptions you falsify per unit of time, before engineering commits.

A team that runs a thirty-minute hallway intercept, updates one label, runs another thirty-minute intercept, and updates the flow has made two test-update cycles in a morning. A team that spends two weeks designing the perfect recruited study and fielding it has made one test-update cycle. The first team has higher learning velocity.

This does not mean every test should be thirty minutes. It means you should always ask whether a faster test would produce enough signal to make a decision. Sometimes the answer is no — the assumption is high-stakes enough that you need recruited participants and a moderated session. But often the answer is yes, and teams default to thoroughness out of habit or anxiety rather than genuine need.

### The cultural reframe

The hardest part of the validate-cheaply loop is not technical. It is social.

In most teams, building feels like progress and testing feels like delay. An engineer who says "I can have this shipped by Friday" sounds like a hero. A designer who says "I want to spend a day testing before we start" sounds like an obstacle. The bias toward building is structural — velocity is measured in shipped features, not in sprints avoided.

The reframe is risk management. Spending a day validating a key assumption before a sprint is equivalent to an engineer spending a day reviewing infrastructure design before writing a service that would need to be redesigned anyway. Nobody calls that a delay. It is called engineering diligence.

When a teammate says "let's just build it and see," you can respond: "We have three big assumptions in this plan. If assumption A is wrong, we're looking at a redesign of the whole flow. I can design a test that would tell us within a day whether assumption A is likely false. That's a day versus a possible sprint. What would you prefer to find out: now, or after we've built it?"

The test you are proposing is not a pause in the work. It is the cheapest possible version of the work — the version where you only build what you've confirmed is worth building.

### Continuous loop, not a one-time phase

The mistake most teams make is treating UX validation as a discovery phase at the start of a project. You do research, you do testing, you finish discovery, you build. Research is considered complete.

The validate-cheaply loop never completes. Every sprint adds new assumptions. Every engineering decision implies beliefs about users. Every new edge case reveals a new assumption that was hiding in the plan.

The right mental model is a continuous interleaving: as the team designs, they surface assumptions. As assumptions are named, the cheapest falsifying test is designed. As the test runs, the plan updates. As the plan updates, new assumptions surface.

Measure the health of this loop not by whether you did a discovery phase, but by two things: how many assumptions were falsified before engineering committed to them, and how much rework was avoided as a result.

---

## The workflow (copy this)

1. **Pull out the feature spec or plan you are working on.** This can be a Jira ticket, a design brief, a user story, a Figma description, or a conversation summary. Any description of a thing you are about to build.

2. **Write down every assumption the plan encodes.** Go line by line. For each claim about user behavior, comprehension, demand, or trust, write it as an explicit belief. "Users will X." "People understand Y." "Admins trust Z." Expect to find five to fifteen assumptions in a typical feature.

3. **Rank each assumption by rework-if-wrong.** For each one, ask: if this turns out to be false after engineering is committed, what changes? Categorize as Low (copy or surface change), Medium (one flow or component changes), or High (navigation model, data model, or core interaction changes).

4. **Mark the one assumption rated High that you are least confident in.** This is your riskiest assumption. It is the hollow beam.

5. **Name the cheapest test that could actually falsify it.** Match to the toolkit: paper prototype, five-user test, fake-door, Wizard-of-Oz, hallway intercept, heuristic pass. The test must be genuinely cheaper than the rework it would prevent.

6. **Write the kill/change result.** Complete this sentence: "If [specific observed result], we change the plan by [specific change]." Do not run the test until you have written this sentence.

7. **Run the test.** Spend the minimum time required to get a reliable signal on the kill condition. Take notes on what you observe. Do not interpret as you go — capture first.

8. **Compare results to the kill condition.** Did you observe the kill condition or not? Make the decision the kill condition specified. Do not renegotiate with yourself.

9. **Update the plan.** If the assumption was confirmed, move forward. If the assumption was falsified, change the plan — rename, restructure, redesign, or remove what the assumption was supporting.

10. **Return to step 2 with the updated plan.** Surface the next riskiest assumption. Repeat until engineering commits.

---

## Produce the artifact

```
ASSUMPTION-RISK TABLE

Feature / plan: _______________________________________
Date: ___________________
Author: _________________

| # | Assumption (write as "Users will X" or "People understand Y") | Category (Demand / Behavioral / Comprehension / Trust / Workflow) | Confidence (Low / Medium / High) | Rework-if-wrong (Low / Medium / High) | Risk rank |
|---|----------------------------------------------------------------|-------------------------------------------------------------------|----------------------------------|---------------------------------------|-----------|
| 1 |                                                                |                                                                   |                                  |                                       |           |
| 2 |                                                                |                                                                   |                                  |                                       |           |
| 3 |                                                                |                                                                   |                                  |                                       |           |
| 4 |                                                                |                                                                   |                                  |                                       |           |
| 5 |                                                                |                                                                   |                                  |                                       |           |
(add rows as needed)

Riskiest assumption (circled): #___
Stated plainly: ___________________________________________________


---

TEST-DESIGN CARD

Assumption being tested:
  _______________________________________________________________

Why this is the riskiest:
  _______________________________________________________________

Test method chosen:
  [ ] Paper prototype
  [ ] Five-user usability test
  [ ] Fake-door test
  [ ] Wizard-of-Oz prototype
  [ ] Hallway intercept
  [ ] Heuristic evaluation
  [ ] Other: ______________

Why this method (not a more thorough one):
  _______________________________________________________________

Who we are testing with (describe, don't name):
  _______________________________________________________________

What we will show / ask / measure:
  _______________________________________________________________

Kill/change condition (fill this in BEFORE running the test):
  "If [observed result], we will [specific plan change]."
  _______________________________________________________________

Estimated time to run:
  _______________________________________________________________

One-line case for running this (for a build-now teammate):
  "This assumption, if wrong after we build, costs us [X]. This
   test costs [Y]. We will know in [Z]."
  _______________________________________________________________

Result (fill in after):
  _______________________________________________________________

Decision made:
  [ ] Confirmed — proceed as planned
  [ ] Falsified — plan change: ________________________________
```

---

## Pitfalls

**Pitfall 1: Testing the safe assumption, not the riskiest one**
The tell: your test addresses a question the team already agrees on, or a part of the design everyone likes. The test will probably confirm what you believe, the team feels good, and you proceed — while the hollow beam sits untested.
Fix: Before designing a test, explicitly ask "what assumption would cost us the most rework if it turned out to be false?" Name it. Test that one, even if it is uncomfortable, even if a stakeholder is invested in it being true.

**Pitfall 2: Over-testing (gold-plating validation)**
The tell: you are designing a multi-week recruited study for an assumption that a two-hour paper prototype could answer. The team is in planning meetings about the research plan instead of talking to users.
Fix: Ask "what is the cheapest test that would genuinely change our plan if the kill condition is observed?" Match the rigor to the stakes. A hallway intercept that gives you a real decision is more valuable than a methodologically perfect study that gives you the same decision two weeks later.

**Pitfall 3: Building it "to test it"**
The tell: someone says "let's just ship a version and see what the data says." The team starts a sprint before any assumption-level testing. The assumption is that you need a working version to learn anything.
Fix: For almost every assumption, there is a cheaper test than a shipped product. The question "do users understand this term?" does not require a shipped feature — it requires a piece of paper with the term on it and five minutes with a user. Identify the cheapest falsifying test before writing code.

**Pitfall 4: Tests that cannot actually falsify the belief**
The tell: your kill condition is vague. "If users seem confused, we'll revisit." "If the response is lukewarm, we'll reconsider." You will watch the test, have a subjective reaction, and proceed because no bright line was crossed.
Fix: Write the kill condition as a specific, observable result before running the test. "If fewer than three of five users can complete step two without help, we redesign step two." If you cannot write a specific kill condition, the test is not designed yet. Write the condition first.

**Pitfall 5: Treating a killed feature as a failure**
The tell: a test reveals that the planned feature rests on a false assumption. The team feels deflated. The designer feels like they failed. The work is described as "wasted."
Fix: Recalibrate what failure means. A feature killed by an afternoon test is a sprint saved. The work invested in naming assumptions and designing the test was the minimum cost to avoid the maximum rework. Celebrate falsified assumptions explicitly — they are the output the loop is designed to produce.

**Pitfall 6: Running one validation phase and calling it done**
The tell: the team did user research at the start of the project, ran some tests, finished "discovery," and now considers the validation work complete. New assumptions added in sprint planning go untested.
Fix: Treat assumption surfacing as a recurring habit attached to any planning artifact. Any time a spec changes, a new user story is written, or a technical constraint changes the interaction model, ask "what new assumptions did we just add?" Surface them. Rank them. Test the riskiest one.

---

## Terms used

- **Assumption** — A belief embedded in a plan that has not been tested against evidence. Plans contain many assumptions; the validate-cheaply loop makes them explicit so they can be ranked and tested.

- **Riskiest-assumption test** — The practice of identifying which assumption, if false, causes the most rework, and designing the cheapest test that could falsify it — as opposed to testing the most convenient or most obvious assumption.

- **Fake-door test (painted-door test)** — A test in which a UI element is surfaced to real users to measure whether they would use a feature, before the feature is built. The element looks real but leads to a placeholder, a "coming soon" message, or a manual response. Measures demand and discoverability.

- **Wizard-of-Oz prototype** — A test in which a system that appears automated is actually operated manually by a person out of sight. Used to test whether users find value in a type of automated output, without building the automation first.

- **Paper prototype** — A rough, hand-drawn or quickly sketched mock of an interface, used in user testing to evaluate comprehension, flow, and navigation assumptions before digital design is finalized. Fidelity is intentionally low to reduce attachment and speed iteration.

- **Hallway (guerrilla) testing** — Quick, informal usability testing with whoever is conveniently available — a colleague, a person in a common area — rather than recruited representative users. Suited for fast comprehension checks and initial reaction tests. Not a substitute for tests with representative users when the assumption is high-stakes.

- **Falsifiable** — A belief or hypothesis is falsifiable if there exists a possible observation that, if made, would prove it wrong. A test is well-designed only if it could falsify the assumption — if every possible result would confirm the belief, the test is not falsifiable.

- **Learning velocity** — The rate at which a team falsifies assumptions per unit of time, before engineering commits. High learning velocity means many test-update cycles per sprint; low learning velocity means long gaps between assumption and evidence.

- **Build-measure-learn loop** — A cycle in which a team builds something, measures how users respond, and learns what to do next. Applied at the assumption level (build the cheapest falsifying test, measure the result, learn whether to proceed), this loop runs much faster than at the product level.

- **Sunk cost** — The investment already made in a project or plan, which is irrelevant to the decision of whether to continue. Sunk cost thinking leads teams to continue building on a false assumption because "we've already invested so much." The validate-cheaply loop is designed to catch false assumptions before sunk cost becomes a factor.

- **Five-user rule** — The observation that five representative users completing a task-based usability test will surface the large majority of usability failures in a flow. Used here as a guide for the minimum viable usability test — not a hard rule, but a practical benchmark for when you have enough signal to act.

- **Heuristic evaluation** — A desk-based UX review in which one or more evaluators walk through an interface and identify violations of established usability heuristics. Produces a ranked list of issues without requiring user recruitment. Used in the validate-cheaply loop as a fast, low-cost method to de-risk a design before it goes to engineering.

- **Learning velocity** — (see above)

- **Stakeholder** — Anyone with a stake in the outcome of a design or product decision — a product manager, an engineer, an executive, a client. Stakeholders often hold strong beliefs about what users want; the validate-cheaply loop is partly a mechanism for replacing those beliefs with evidence.

- **Discovery** — The research and synthesis phase at the start of a project or feature, in which the team learns about user needs, goals, and context. A common mistake is treating discovery as a one-time phase rather than a continuous habit.

---

## Going deeper

**Read:**
- Any material on the lean startup and build-measure-learn cycles is useful background for the assumption-validation mindset — the discipline of stating hypotheses before running experiments.
- Giff Constable's writing on assumption-mapping (particularly the "riskiest assumption" framing) covers the ranking methodology at length.
- Steve Krug's *Rocket Surgery Made Easy* covers the practical logistics of cheap usability testing — recruitment, scripts, note-taking, and deciding when you have enough signal.

**Practice:**
- Take the next feature spec your team is planning. Spend thirty minutes writing every assumption it contains. Rank them by rework-if-wrong. Show the ranked list to a teammate and ask if they agree on the top three. The conversation that follows is the beginning of the practice.
- Design a kill condition for your riskiest assumption before the next sprint planning meeting. Bring it to planning and propose running the test before the sprint begins. Watch the reaction. Adjust your pitch based on what objections you hear — they are useful data about the team's current culture.

**Bridge to rung 10:**
Rung 9 is about your own practice — your ability to name assumptions, rank them, and run cheap tests before committing. Rung 10 is about making this habit structural: building it into how the whole team plans, prioritizes, and ships, so that the validate-cheaply loop runs automatically, not just when you personally remember to run it. The bridge question is: how do you move from "I do this individually" to "we do this by default"? That means sprint rituals, definition-of-done criteria, shared vocabulary, and team-level metrics for assumption falsification — the infrastructure of a user-centered team, not just a user-centered engineer.
