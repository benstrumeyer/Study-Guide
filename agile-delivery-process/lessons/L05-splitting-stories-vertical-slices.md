
# Rung 5 — Splitting Stories into Vertical Slices

> **The highest-leverage skill in iterative delivery**: split a too-big story into thin end-to-end slices that each ship demonstrable value — and refuse every horizontal layer disguised as a story.

**Tier:** Intermediate  ·  **Lesson handle:** One too-big story split into 3–5 vertical slices using a named pattern, each independently demoable, plus one sentence naming a fake horizontal split you rejected and why.

---

## Intuition

Imagine a wedding cake. It has four distinct horizontal layers: a dense sponge base, a layer of lemon curd, a layer of buttercream, and a fondant top. If you're catering a small wedding and you need to feed the first guests *right now*, you have a problem: none of those layers is edible on its own. The sponge alone is dry and sad. The buttercream alone is just fat and sugar. You cannot hand someone a slice of fondant and call it dessert. You have to assemble the entire cake before a single person gets to eat a single bite. If the kitchen runs out of lemon curd on the day, the whole cake is blocked. If the fondant comes out wrong, the cake is wrong. There is no intermediate point at which anyone is fed.

Now imagine you're cutting *vertical* slices. Each slice, however narrow, has all four layers. It has the sponge, the curd, the buttercream, the fondant. It is a complete, self-contained, edible piece of cake. You can hand the first guest a thin vertical slice right now. If you run out of one ingredient halfway through, every slice already cut was still a real dessert. If you decide the lemon curd was a mistake, you found out on slice one, not after baking eight tiers.

This is the story-splitting problem in a single image. Software features are cakes. They have layers: database schema, business logic, API surface, UI components, integration wiring. The horizontal trap is to build each layer as its own sprint deliverable. "Sprint 1: all the schema. Sprint 2: all the API endpoints. Sprint 3: all the UI." It feels organized. The swimlanes look tidy. The Gantt chart loves it. And at the end of sprint 3 — and only at the end of sprint 3 — does anyone get to taste the cake.

A vertical slice cuts through all the layers at once, but for just one narrow scenario. It is thin and complete. A user can actually use it. You can put it in front of a real person and get real feedback. If you're wrong about the design, you find out after one sprint's worth of work, not after twelve.

This lesson is about how to make that cut.

```mermaid
flowchart TB
    subgraph H["Horizontal layering — nothing shippable until the end"]
        direction TB
        H1["Sprint 1: all schema"] --> H2["Sprint 2: all API endpoints"] --> H3["Sprint 3: all UI"] --> H4["First demo — only now"]
    end
    subgraph V["Vertical slicing — every sprint ships something real"]
        direction TB
        V1["Slice 1: thin end-to-end (schema+API+UI)"] --> D1["Demo & feedback"]
        V2["Slice 2: thin end-to-end (schema+API+UI)"] --> D2["Demo & feedback"]
        V3["Slice 3: thin end-to-end (schema+API+UI)"] --> D3["Demo & feedback"]
    end
```
**Horizontal layers produce nothing usable until every layer is finished; vertical slices ship something real every sprint.**

---

## What's actually happening

### The horizontal trap, examined

The horizontal trap is seductive precisely because it maps to how engineers naturally think about technical work. Database migrations, API design, and UI components are genuinely different disciplines. They require different mental modes. Batching all migrations together and all API work together feels efficient — you're in the zone, you build momentum within a discipline, you avoid context switching between layers.

But this efficiency is an illusion, and it carries a hidden cost that compounds over time.

When you build all your database work in sprint 1, you've made a bet: you believe your schema is right. You haven't shown it to anyone yet. There's been no user testing, no real usage, no feedback from the product owner seeing the UI. You've locked in decisions — column names, relationships, constraints — based on assumptions about how the feature will ultimately work. Then in sprint 2, you write API endpoints against that schema. You've doubled down on those assumptions. Then in sprint 3, the UI developer finally wires up the real interface, the product owner sees it for the first time, and says "oh, I meant something different." Now the migration is wrong. The endpoints are wrong. The schema needs to be redone. You have three sprints of inventory — work that was done but never validated — and you have to undo much of it.

This is the big-bang integration problem. Every plan-driven waterfall project experienced this. You gathered requirements, designed, built all the pieces, then integrated them at the end — and found out that the pieces didn't fit, the requirements were misunderstood, or the users wanted something different. Agile was invented precisely to escape this pattern. But if you allow horizontal splits inside an agile process, you've smuggled waterfall back in, just at a smaller scale. Instead of a six-month big bang, you get a six-sprint big bang within the feature. The rhythm is faster but the failure mode is identical.

There's a second, quieter cost: horizontal splits generate inventory. Work that is done-but-not-integrated is inventory. It's work that isn't delivering value yet. It's a pile of partially assembled cake sitting in the kitchen while guests are hungry. Inventory carries risk: it can become stale if requirements shift, it can rot if the engineer who built it leaves the team, it can block other work. The lean manufacturing insight — that inventory is waste — applies directly here. Every horizontal layer completed but not yet shippable is inventory you're accumulating, not value you're delivering.

### What a vertical slice actually is

A vertical slice is a complete, end-to-end implementation of a narrow scenario. "Narrow" is the operative word. Not all scenarios. Not all edge cases. Not all currencies. Not the full admin panel. Just one thing, fully done, from the user's first click all the way through to the database and back.

When we say "end-to-end" we mean: a real user can trigger the behavior and see a real result. Not a mocked result. Not a stub. Not "the frontend works but the backend is hardcoded." A real, working slice of the system.

When we say "narrow" we mean: it doesn't have to handle every case. A search feature doesn't have to handle empty queries, multiple filters, pagination, and international characters in the first slice. It has to handle a simple query from a logged-in user and return results. That's the slice. Everything else comes in later slices.

The test is: can you demo this to a real stakeholder and have them confirm they've seen working software? Not a wireframe. Not a prototype. Not a mocked demo. Running code that a user could actually use, right now, in production.

### The splitting toolbox: six patterns

Story splitting is a skill, and like all skills it has a toolbox. Different patterns apply to different shapes of story. Here are the six patterns you'll reach for most often.

**Pattern 1: By workflow step**

Many user stories describe a multi-step workflow: "As a user, I can submit an expense report." Submitting an expense report might involve: creating a draft, attaching receipts, selecting a category, submitting for approval, receiving a notification when approved. Each step in that workflow is a potential split point.

Slice 1: A user can create an expense report with a title and a single line item, submit it, and see it appear as "pending."
Slice 2: A user can attach a receipt image to an existing expense report.
Slice 3: A manager can see pending expense reports and approve or reject them.
Slice 4: The submitter receives a notification when their report is approved.

Each of these is a real, working feature a real user could use. None is a layer. All are vertical.

**Pattern 2: By business rule (simple case before special cases)**

Many stories have a core happy path plus a series of business rules that handle exceptions. "As a user I can check out." The simple case is: one item, one standard shipping option, a credit card. The special cases are: coupons, gift cards, expedited shipping, address validation failures, cards that decline, partial refunds.

Split by introducing one rule at a time:
Slice 1: A user can check out with a single item and a credit card (no discount, standard shipping).
Slice 2: A user can apply a discount code at checkout.
Slice 3: A user can choose expedited shipping at checkout.
Slice 4: A user sees a clear error when their card declines and can retry.

You're not shipping a broken feature in slice 1; you're shipping the simplest complete version of the feature. A real user with a valid card and no coupon can check out right now.

**Pattern 3: Happy path, then edge cases**

This is a close cousin of the business-rule pattern. Build the path that works first, then handle the paths that fail or diverge.

Slice 1: A user can log in with a valid username and password.
Slice 2: A user who enters the wrong password sees an error message and can try again.
Slice 3: A user who fails three times is locked out and can reset their password by email.

The happy path is shippable on day one. Every subsequent slice adds robustness to a feature that already works.

**Pattern 4: By data variation**

If a feature needs to handle multiple types of data — multiple currencies, multiple file formats, multiple languages — you can ship support for one variation first.

Slice 1: Users can view invoice totals in USD.
Slice 2: Users can view invoice totals in EUR.
Slice 3: Users can view invoice totals in any of our supported currencies, with the user's preference saved.

This is not a fake split. A user in the US can genuinely use slice 1. You're not hiding incomplete work; you're shipping incrementally expanding coverage.

**Pattern 5: By interface or channel**

If a feature needs to be accessible through multiple interfaces — a REST API, a UI, a mobile client, a webhook — you can build one interface at a time.

Slice 1: A developer can create a customer via the API and receive a success response with the customer ID.
Slice 2: An admin can create a customer through the admin UI, using the same underlying logic.
Slice 3: A customer can self-register through the public-facing signup page.

The API slice is genuinely shippable to developers and automated systems. The UI slices add access channels, each independently valuable.

**Pattern 6: By reducing scope within a single scenario**

Sometimes a story is too big not because it has multiple scenarios, but because the single scenario it describes is too complex. You can scope it down: instead of the full-featured version, build a simpler version that still delivers real value.

"As a user I can search for products with filters, sorting, and pagination" becomes:
Slice 1: A user can search for products by keyword and see a list of matching results (no filters, no sorting, no pagination).
Slice 2: A user can filter results by category.
Slice 3: A user can sort results by price or relevance.
Slice 4: Results are paginated so pages load quickly even with many matches.

Slice 1 is genuinely useful for a store with a small catalog. It is not a fake compromise; it is a real, working search feature, just a simple one.

### How to pick a pattern

You don't need to pick one pattern and stick to it. Look at the story and ask: "What's the simplest thing that would be demonstrably valuable?" Then ask which pattern helps you get there.

- If the story describes a workflow with sequential steps, try **by workflow step**.
- If the story has a clear main path plus exceptions, try **happy path then edge cases** or **by business rule**.
- If the story covers multiple types of data, try **by data variation**.
- If the story needs to work across multiple surfaces, try **by interface**.
- If the story is just scope-heavy in a single scenario, try **reducing scope**.

When in doubt, ask: "What is the very first thing a user could do with this feature that would feel real and useful?" That's your first slice.

```mermaid
flowchart TD
    Start["Story is too big"] --> Q1{"Sequential workflow steps?"}
    Q1 -->|Yes| P1["By workflow step"]
    Q1 -->|No| Q2{"Main path plus exceptions?"}
    Q2 -->|Yes| P2["Happy path / by business rule"]
    Q2 -->|No| Q3{"Multiple data types?"}
    Q3 -->|Yes| P3["By data variation"]
    Q3 -->|No| Q4{"Multiple interfaces?"}
    Q4 -->|Yes| P4["By interface or channel"]
    Q4 -->|No| P5["Reduce scope within the single scenario"]
```
**Which pattern to reach for follows directly from the shape of the story — work the questions top to bottom.**

### Why this compounds every iteration

The value of vertical slicing isn't just in any single sprint. It compounds because each slice does four things at once that horizontal layers cannot.

**Independently shippable.** A vertical slice can be deployed to production — or at least to a staging environment for a real demo — without depending on any other slice being complete. This means the team can ship value incrementally rather than holding a batch of work until everything is done.

**Demoable with real feedback.** When you demo a vertical slice, you're showing working software. The product owner, the stakeholder, the user isn't guessing what the finished feature will look like; they're seeing a real piece of it work. This generates feedback that is qualitatively different from reviewing a mockup. People respond differently to something they can click. They notice things they didn't know to specify. They change their minds in productive ways. You want them to change their minds on slice 1, not after slice 10.

**Reversible at low cost.** A slice that has been shipped but turns out to be wrong represents one sprint's worth of investment in the wrong direction. A full horizontal-then-integrated feature that turns out to be wrong represents all three or six or ten sprints' worth of investment. The earlier in a slice sequence you find out you're wrong, the cheaper the correction. This is empirical process control in action: you're not trusting a plan; you're testing a hypothesis against reality with each slice.

**Continuous learning.** As slices ship, the team learns: about the domain, about the users, about their own assumptions. They learn which parts of the system are more complex than expected (adjust the plan). They learn which parts the users care about most (reprioritize). They learn which technical decisions were wrong (correct early). This is the feedback loop that agile is built on, and vertical slicing is what makes that loop tight.

### Recognizing and refusing the fake split

This is where the skill gets hard. Fake splits are everywhere, and they are usually produced in good faith by engineers who are thinking about their work technically rather than in terms of user-visible value.

The most common fake split is a task disguised as a story. "Write the database migration for the expense reports table" is a task. It has no user-visible value. A user cannot do anything different because this migration exists. It is a horizontal layer with a story label on it. Accepting it as a story in your backlog reintroduces horizontal layering, sprint by sprint.

How to recognize a fake split: ask "what can a user do with this that they couldn't do before?" If the honest answer is "nothing, it's just technical groundwork," it's a fake split. It's a task or a sub-task, and it belongs nested under a real story, not as a standalone backlog item.

Other forms of fake splits:
- "As a developer I can deploy the new API contract" — no user value, this is an infrastructure task.
- "The UI component for expense report entry is built" — a component without the wiring to a real backend is a horizontal slice in the UI layer.
- "The backend for search is complete" — a backend no UI reaches is a layer.

Tasks are necessary. Writing migrations is necessary. Building components is necessary. But they are sub-steps in the production of a vertical slice, not slices themselves. They live inside a story, on the task board, not as independent backlog items.

The test is always the same: can a real user (or a product owner acting as a stand-in for a real user) observe a meaningful change in behavior? If no, it's not a story.

### The "thin but complete" test

Every slice you cut should pass a simple sanity check: is this something a real user could actually use, however narrow?

"A user can search by keyword and see results" — a real user with a real search need can use this. Pass.
"A user can see the search results page with placeholder text" — no real user is helped by this. Fail.
"A user can check out if they have exactly one item with no discount and a working Visa card" — a real (narrow) user can genuinely complete a purchase. Pass.
"The checkout form renders with all fields present" — a form with no backend isn't checkout. Fail.

The slice can be narrow. It can cover a small minority of real users in real scenarios. But within that narrow scope, it must be complete, real, and working.

### The relationship to estimation and flow

Small, uniform vertical slices have benefits that extend beyond feedback quality. They become the foundation of two more sophisticated practices you'll encounter in rungs 6 and 7.

When your stories are all roughly similar in size — because you've split them down to thin slices — you gain the ability to forecast delivery by counting stories rather than summing estimates. If you consistently ship four to six slices per sprint, you can project that a feature requiring twenty-four slices will take four to six sprints. This count-based forecasting (the core of the #NoEstimates approach at rung 6) only works if your stories are actually small and uniform. Huge stories that straddle multiple sprints break the model.

When your stories are small and independently shippable, WIP limits (rung 7) become meaningful. You can put a story in progress, finish it, and pull the next one — because each story is genuinely finishable in a day or two of focused work. Big stories that sprawl across a sprint make WIP limits impractical; you can't finish before starting if nothing is ever finished.

Splitting well is not just good discipline for feedback. It is the prerequisite for everything more sophisticated that comes later.

---

## The workflow (copy this)

Use this sequence whenever you encounter a story that might be too big to finish in a single sprint.

**Step 1: Read the story and assess size.**
Ask: "Could a focused developer finish this story — including tests, review, and deployment — within a single sprint?" If the honest answer is "probably not" or "only if everything goes perfectly," the story is too big. Flag it.

**Step 2: Identify the layers.**
Write down the layers this feature spans: What does it need in the database? In the business logic? In the API? In the UI? In notifications or integrations? You're drawing a map of the horizontal layers so you can cut vertically across them.

**Step 3: Choose a splitting pattern.**
Look at the story and decide which pattern fits:
- Multi-step workflow? → split by workflow step.
- Core path plus exceptions? → split by happy path / business rule.
- Multiple data types? → split by data variation.
- Multiple interfaces? → split by interface.
- Just large? → reduce scope within the single scenario.

**Step 4: Name your slices.**
Write 3–5 candidate slices, each phrased as a user story: "As a [user], I can [do this narrow thing], so that [I get this narrow value]." Each slice should span all layers (UI, logic, data) for its narrow scenario.

**Step 5: Apply the "thin but complete" test to each slice.**
For each slice ask: can a real user do something real with just this slice, in production? If the answer is no, it's a fake split or a task. Rewrite it or promote it to a sub-task under a real slice.

**Step 6: Check for independence.**
Each slice should be shippable without the other slices. Slice 2 can build on what slice 1 delivered — that's fine. But slice 2 should not be blocked by slice 3 being incomplete. If they're tightly entangled, you may need to reconsider the cut.

**Step 7: Name one fake split you rejected.**
Write one sentence: "We considered [X] as a slice but rejected it because [it has no user-visible value / it is a horizontal layer / a user cannot use it on its own]." This forces conscious awareness of the horizontal temptation and documents the reasoning for the team.

**Step 8: Bring slices to refinement.**
Present the slice breakdown to the team in backlog refinement. Confirm that each slice fits within a sprint. Write acceptance criteria for each slice. Sequence them: which slice is most valuable to ship first?

---

## Produce the artifact

Use this template. Fill it in for your story before the next refinement session.

```
STORY SPLITTING WORKSHEET
==========================

ORIGINAL STORY (too big):
  As a [persona], I can [original capability],
  so that [original value].

  Estimated size / concern: [why we flagged this as too big]

SPLITTING PATTERN CHOSEN: [name the pattern and why]

LAYER MAP (what layers this feature touches):
  - Data: [e.g., new table / columns / queries]
  - Logic: [e.g., validation rules / calculations / service calls]
  - API: [e.g., new endpoints / changed contracts]
  - UI: [e.g., new page / form / component]
  - Integrations: [e.g., email / third-party / webhooks]

VERTICAL SLICES:

  Slice 1 (ship first):
    Story: As a [persona], I can [narrow action], so that [narrow value].
    Layers touched: UI + logic + data (describe briefly)
    Thin-but-complete check: [what a real user can do with just this slice]
    Acceptance criteria:
      - [ ] [observable behavior 1]
      - [ ] [observable behavior 2]
      - [ ] [observable behavior 3]

  Slice 2:
    Story: As a [persona], I can [narrow action], so that [narrow value].
    Layers touched: [...]
    Thin-but-complete check: [...]
    Acceptance criteria:
      - [ ] [...]

  Slice 3:
    Story: As a [persona], I can [narrow action], so that [narrow value].
    Layers touched: [...]
    Thin-but-complete check: [...]
    Acceptance criteria:
      - [ ] [...]

  [Add Slice 4 / Slice 5 if needed — aim for 3–5 total]

FAKE SPLIT REJECTED:
  We considered "[X]" as a standalone slice but rejected it because
  [it has no user-visible value / it is a horizontal layer / no user
  can use it without another slice / it is a task, not a story].
  It will instead be tracked as a sub-task under Slice [N].

SEQUENCING NOTE:
  Ship order: Slice [N] → [N] → [N] because [brief rationale for order].
```

Fill in every section. The discipline of writing "layers touched" for each slice forces you to verify that each is genuinely end-to-end. The discipline of naming a rejected fake split builds muscle memory for the horizontal trap.

---

## Pitfalls

**Pitfall 1: Horizontal layering with agile labels**

The tell: Backlog items that name a technical layer — "implement the reporting database schema," "build the notification service," "create all the API routes for billing." Each item might be a sprint of work, but none of them is a thing a user can use.

Fix: Rewrite every item in the backlog to pass the "thin but complete" test. If an item can't pass, demote it to a sub-task under the story it serves. If there's no story it serves yet, the item shouldn't exist in the backlog at all — it's speculative infrastructure.

**Pitfall 2: Fake splits — tasks in story clothing**

The tell: Stories that begin with "As a developer..." or "The system will..." or that describe implementation steps rather than user-observable outcomes. "As a developer I can call the payment API" has no user value. "The data model supports multiple currencies" is a migration, not a story.

Fix: Apply the "what can a user do?" filter ruthlessly. If the item describes what the engineering team does rather than what a user gains, it is a task. Tasks are valid and necessary — they live inside stories as sub-tasks on the task board, not as independent backlog items.

**Pitfall 3: Slices that are still too big**

The tell: You've split the original story, but your slices are still three or four weeks of work each. The splitting exercise looks correct on paper but hasn't actually changed anything.

Fix: Apply the splitting patterns recursively. A slice that is still too big is just a smaller story — split it again. Keep splitting until each piece could realistically be finished, tested, reviewed, and deployed within a single sprint by a focused developer. There is no rule that says you must stop at the first level of splitting.

**Pitfall 4: Over-splitting into meaningless slivers**

The tell: You've created slices so thin that each one is a single API endpoint, a single UI button, or a single database column — and none of them delivers a coherent user experience that anyone can meaningfully test or demo.

Fix: Re-apply the "thin but complete" test from the other direction. The slice doesn't need to be large; it needs to be coherent. A user needs to be able to do a real thing, even if that thing is narrow. If a slice can only be validated by developers reading logs, it's too thin — it's a task, not a story.

**Pitfall 5: Losing the end-to-end thread**

The tell: You've split a story using the "by interface" or "by layer" pattern, but each slice only covers part of the stack. Slice 1 is the API without a UI. Slice 2 is the UI without integration testing. You've reintroduced horizontal layers under different names.

Fix: Every slice must run all the way through. An API-only slice is only valid if the API *is* the user interface — i.e., if a real developer integrating against your API is your user. If the end users are human beings using a browser or app, every slice needs UI. The stack participation can be minimal, but it must be complete.

**Pitfall 6: Demoing "progress" that isn't usable**

The tell: In the sprint review, the team demos a partially working feature: "here's the form — it submits but nothing happens yet" or "the search returns results but they're not filtered or sorted." The stakeholder nods politely but cannot actually validate the feature.

Fix: Only demo slices that pass the thin-but-complete test. If a slice isn't independently usable, it wasn't ready for the sprint. Demoing incomplete work erodes stakeholder trust and defeats the purpose of the review. Better to not include a slice in the sprint goal than to include it and present a half-built artifact as done.

---

## Terms used

- **Vertical slice**: An end-to-end implementation of a narrow scenario that touches all layers of the stack (UI, logic, data) and produces something a real user can use. The fundamental unit of agile delivery.

- **Horizontal slice**: A layer of the stack — schema, API, UI — delivered in isolation without the other layers. Not independently usable; creates inventory and defers integration risk.

- **Story splitting**: The practice of decomposing a too-large user story into smaller stories that are each independently shippable and demoable.

- **Splitting pattern**: A named technique for decomposing a story into vertical slices. Common patterns include: by workflow step, by business rule, by happy-path-then-edge-case, by data variation, by interface.

- **Fake split**: A story that appears to be a slice but is actually a horizontal layer or a task. Fails the "thin but complete" test because no user can do anything real with it alone.

- **Independently shippable**: A story or slice that can be deployed to production — or demoed as working software — without depending on any other in-progress story being complete.

- **Reversibility**: The property of small incremental changes that makes them cheap to undo or correct when feedback reveals they were wrong. Vertical slices preserve reversibility; big-bang integration destroys it.

- **Happy path**: The core scenario where everything works as expected — no errors, no edge cases, no unusual inputs. Typically the first slice cut when splitting by business rule or happy-path-then-edge-cases.

- **Edge case**: A scenario that departs from the happy path — invalid inputs, unusual data, failure modes, boundary conditions. Typically addressed in later slices after the happy path is shipped.

- **User story**: A short description of a feature from the perspective of the user who will use it, expressing what they want to do and why. Format: "As a [persona], I can [action], so that [value]."

- **Acceptance criteria**: Observable, testable conditions that define when a story is done. They make the story's success criteria explicit before work begins.

- **Backlog refinement**: The ongoing process of reviewing, clarifying, splitting, and estimating backlog items to ensure the top of the backlog is ready for upcoming sprints.

- **Task**: A unit of technical work that contributes to completing a story but has no user-visible value on its own. Tasks live as sub-items inside a story, not as independent backlog entries.

- **Epic**: A large body of work that spans multiple sprints and is eventually split into multiple stories. An epic that isn't split is just a deferred big-bang delivery.

- **Increment**: A working piece of software that adds to the sum of all previously delivered increments. Each vertical slice produces an increment.

- **Inventory**: Work that has been done but not yet integrated, deployed, or delivering value. Horizontal layers generate inventory; vertical slices minimize it.

- **Spike**: A time-boxed exploration to answer a specific technical or design question. A spike produces knowledge, not a feature, and its output is typically used to refine a story before splitting.

- **Big-bang integration**: The risk pattern where all components of a system are integrated for the first time at the end of development, concentrating all integration risk into a single late event.

- **Empirical process control**: Managing work by observing real results (inspect) and adjusting plans based on what you learn (adapt), rather than trusting a detailed upfront plan. Vertical slicing produces the observable results that empirical control requires.

- **Working software**: Software that actually runs, passes its tests, and can be deployed — as opposed to documentation, mockups, or partially assembled components. The primary measure of progress in agile delivery.

- **Feedback loop**: The cycle of shipping something, observing how it performs or how users respond, and adjusting based on what you learned. Vertical slices close the feedback loop every sprint.

---

## Going deeper

**Read:**
- The original INVEST criteria (Independent, Negotiable, Valuable, Estimable, Small, Testable) attributed to Bill Wake are a useful checklist for evaluating whether a story is well-formed. Every vertical slice should pass all six.
- Richard Lawrence and Gojko Adzic have both written extensively on story splitting patterns. Lawrence's "How to Split a User Story" document has circulated in the agile community for years and is worth finding; it includes a flow diagram for choosing patterns.
- Mary Poppendieck's work on lean software development is the intellectual foundation for understanding inventory as waste — the lean lens on why horizontal layers are harmful.

**Practice:**
- Take one backlog item from a real project you're on (or have been on recently) that felt too big or didn't ship cleanly. Apply the splitting worksheet. See how many slices you can identify, which pattern fits, and what fake split you would have been tempted to accept.
- In your next refinement session, volunteer to split one story live in front of the team. Use the pattern names explicitly. The act of naming the pattern ("I think this is a workflow-step split — let me show you the steps") makes the reasoning visible and teachable.
- Look at your last three sprints' completed stories. For each one, ask: was this a genuine vertical slice that a user could use? Or was it a horizontal layer, a component, or a task with a story label? Count the fakes. The ratio tells you something real about the team's splitting discipline.

**Bridge to Rung 6 — Estimation Ceremonies: Points, Velocity, and #NoEstimates:**
Rung 6 takes the sliced, manageable stories you've learned to produce here and asks: how do you know how long a batch of them will take? The answer hinges on the shape of your stories. When stories are genuinely small and roughly uniform — as good vertical slicing produces — counting them becomes a viable forecasting method. When stories are large and lumpy, teams reach for story points to capture relative complexity. Rung 6 examines both approaches, teaches you to run relative sizing and read velocity as a capacity signal, and gives you the vocabulary to choose between them — or to recognize when a team is gaming whichever method they use. Everything in rung 6 is easier to understand if your stories are already well-split.
