# Rung 2 — Decompose Into Tasks: Estimate the Pieces, Not the Whole

> **The blob problem**: "Add data export" is one sentence and three weeks of work nobody can see yet — you cannot forecast a thing you haven't divided into things you can actually picture.

**Tier:** Beginner  ·  **Lesson handle:** A task breakdown where every item is small enough to describe its steps, including at least three explicitly-named invisible tasks.

---

## Intuition

Picture a contractor standing in the doorway of an empty room, squinting, and saying "I'd say… around 200 square feet." Maybe he's right. Maybe it's 160. Maybe the L-shaped alcove behind the closet door makes it 230. He cannot know by looking at it as a whole, because the whole has no natural unit that maps cleanly to his intuition. His eye blends irregular walls, odd corners, and selective memory into a gestalt impression — which he then converts to a number with false confidence.

Now picture the same contractor pulling out a tape measure and tiling the room with imaginary one-meter squares. He measures the main rectangle. He measures the alcove. He subtracts the closet. Each measurement is boring and reliable. The total is the sum of reliable pieces, not a guess dressed up as arithmetic. His accuracy doesn't come from being smarter — it comes from having changed the question. He stopped asking "how big does this feel?" and started asking "how big is each piece?"

This is exactly what decomposition does for software estimates. A feature like "add data export" doesn't feel large or small — it feels like a feature. That feeling carries no reliable information. But "write a SQL query that assembles the export rows" feels like half a day. "Build the CSV serializer" feels like a day. "Add the download endpoint" feels like a few hours. "Write the migration that backfills historical records into exportable shape" is the piece you didn't see until you started writing the list, and it feels like two or three days once you know it's there.

There is a concept in mathematics and cartography called the coastline paradox. When you measure a coastline with a very long ruler — say, a hundred-kilometer segment at a time — you get one answer. When you switch to a one-kilometer ruler and trace all the bays and inlets, you get a longer answer. When you switch to a one-meter ruler and trace every rock and tide pool, the coastline is longer still. The measured length depends entirely on the precision of your measurement instrument.

Software work behaves similarly. The more carefully you tile a feature into pieces, the more work you find — because you are measuring with finer instruments. The contractor who tiles the room will always find the alcove. The developer who decomposes "add data export" will always find the migration she didn't notice when she was staring at the feature as a blob. This is not a flaw. It is the point. Decomposition is how you discover work, not just how you divide it.

---

## What's actually happening

### Why blobs forecast badly

When you estimate a single large task, all your uncertainty is concentrated in one place. If you say "data export will take two weeks" and you're wrong by 50%, you're off by a full week. There's nowhere for that error to go. The blob absorbs it silently and delivers it all at once on the day you expected to be done.

When you estimate a dozen smaller tasks, the errors spread across them. Some tasks take a little longer than expected. Some take a little less. These overruns and underruns don't all compound in the same direction — they partly cancel. A task that you thought would take three hours but takes five doesn't doom the project if another task you thought would take two days takes one. The errors pull in opposite directions, and the total prediction ends up closer to reality than any single blob estimate would have.

This error-cancellation effect is not guaranteed, but it's real. It requires that your tasks are roughly independent — that they're not all underestimated for the same systematic reason. We'll deal with systematic bias later in this ladder. For now, the key insight is: many small estimates, each imperfect, tend to sum to something more reliable than one large estimate that is also imperfect but has nowhere to spread the wrongness.

There is an additional structural advantage. When a task is large, you cannot tell whether you are 10% done or 80% done until you are nearly finished. The infamous ninety-percent-done trap — where a task sits at "almost done" for longer than the first ninety percent took — almost always happens to large tasks. Small tasks either look done or clearly aren't. Progress becomes visible and real rather than estimated-within-an-estimate.

### The right size: the "can I picture the steps?" test

How small is small enough? The reliable test is this: can you picture the individual steps you would take to complete this task? Not a vague cloud of activity, but actual discrete steps in sequence?

"Implement data export" — you probably can't. The steps are vague. You know there will be a database query, a file format, some kind of endpoint, but you don't know yet in what order or what complications exist at each step.

"Write the ActiveRecord query that joins orders, line_items, and products for the export" — most experienced developers can picture this. Open the model file, write the scope, run it against the test database, check the output shape, fix the N+1 you'll probably find, write a query spec. Roughly half a day to a day. The steps are concrete enough that the estimate can attach itself to something real.

"Write a query" might still be ambiguous. "Write the query and fix whatever performance problems turn up" is honest but harder to estimate because the performance fix is uncertain. At rung 2 we handle this by naming the uncertainty explicitly ("write the query — time TBD based on what the query plan shows") rather than collapsing it into a padded number. We'll learn to handle genuine unknowns formally in rung 3. For now, the discipline is to notice when you can't picture the steps and treat that as a signal to split the task or label it as unknown.

The recursive rule is simple: if you can't picture the steps, split the task. Split it until you can. If you split it and still can't picture the steps, you may be looking at a spike — an investigation with a fixed time budget whose output is a better estimate. That's rung 4. At rung 2, just recognize you've hit a wall and label it accordingly.

As a rough heuristic, tasks that take more than two days of a single person's focused work are almost always worth splitting further. Not because two days is a magic threshold, but because tasks that large reliably contain hidden sub-problems you haven't thought about yet.

### Decomposition as discovery

This is the insight beginners most often miss: breaking work down isn't mainly a math exercise. It's an investigation. The act of writing the list forces you to walk through the feature step by step in your head — and that walk is how you find the stuff nobody mentioned.

Consider "add data export" in a real system. You start writing:

- Write the export query
- Build the CSV formatter
- Add the download endpoint
- Wire the UI button

Then you start asking follow-up questions, the way a careful cook reads a recipe all the way through before turning on the stove:

- What happens if the export is large? Does it stream or load everything into memory and time out?
- Where do the historical records live? Are they in the same schema as current records, or did you migrate the schema eighteen months ago and some data is in a different shape?
- Does the export need to be access-controlled? Can any user export any data, or only their own?
- Do we need to log that an export happened, for audit purposes?
- What does the unhappy path look like — if the export query takes forty-five seconds and the request times out, what does the user see?

None of these questions are exotic. Any developer who has shipped a data export feature has encountered most of them. But they are invisible when you look at "add data export" as a sentence. They only appear when you walk through the feature concretely. Decomposition is the walk.

This means the task list you produce is more valuable than its individual estimates. It's a map of what you now know you'll have to build. The estimates are attached to items on the map.

### The invisible-work catalog

Every software feature contains a class of work that almost never appears in the initial "what are the tasks?" brainstorm, because it isn't the feature itself — it's the work that makes the feature shippable, maintainable, and correct. Beginners leave this work out and are then surprised when features take longer than the visible tasks suggest.

Here are the most commonly-forgotten categories:

**Code review.** Every change you write needs to be reviewed. Review often surfaces issues that require rework. The rework needs to be re-reviewed. Depending on your team's culture and the complexity of the change, review can consume anywhere from a quarter to a half of the original writing time.

**Tests.** Unit tests, integration tests, and end-to-end tests. For a data export feature this might mean: query specs, formatter specs, endpoint specs, a test for the large-export case, a test for the empty-result case, a test for the permission boundary. If you practice test-driven development, you write them first and they're more naturally included. If you don't, they come after and beginners consistently underestimate them.

**Deployment and configuration.** Environment variables, feature flags, infrastructure changes, staging deployment, production deployment, post-deploy verification. None of this writes itself.

**Data migration.** If the feature requires data in a shape it isn't currently in, the migration to get it there is often as much work as the feature itself. And migrations carry risk: they run in production, they can be slow, they can be irreversible. The planning for a migration — writing it, testing it, rehearsing the rollback — is real work.

**Documentation and runbooks.** Not always required, but when it is, it's always underestimated. A feature that changes how users export their data might need updated help docs. A feature that adds a new background job might need a runbook for when the job falls behind.

**Observability.** Logging, metrics, alerting. "Add data export" probably needs at minimum a log entry for each export and a metric counting export attempts and failures. If it doesn't have this and something goes wrong, you'll have no visibility into the problem.

**The unhappy path.** The user clicks Export and the database query times out. What happens? The user tries to export four hundred thousand records in a single request. What happens? The user's permissions change between clicking the button and the export completing. These paths are almost always omitted from the initial task list and discovered during QA or, worse, in production.

**Integration glue.** When a feature touches more than one system or service, the work of connecting them is separate from building either end. An export feature that writes to S3 and emails the user a download link has integration work that belongs to neither the export query nor the email service — it lives in between.

A complete task breakdown sweeps for all of these explicitly. You don't just ask "what do I need to build?" You ask "what is all the work required to ship this, including everything that isn't the feature?"

### The spectrum: too coarse to too fine

There is such a thing as over-decomposing. If you have a task that reads "add a CSS class to the button" as its own line item, you've probably gone too fine. You've entered what might be called estimation theater — the appearance of rigor without the substance. Breaking work into tasks so small that each takes minutes creates overhead that exceeds the value. It also produces a list so long that the important items get lost in the noise.

The spectrum looks like this:

**Too coarse:** "Implement data export feature — 2 weeks." Unestimable, undiscoverable, untrackable. The whole blob.

**Right-sized:** Tasks of roughly half a day to two days each. Describable in a sentence or two. Concrete enough to picture the steps. Large enough that the list stays readable.

**Over-decomposed:** "Add `export` method to the `User` model — 20 minutes." Technically a task, but not useful at the planning level. Better suited to a detailed design doc or a to-do list inside the implementation, not the project estimate.

The test for right-sized is always the same: can you picture the steps? And is this item distinct enough that it could meaningfully overrun or underrun independent of its neighbors? If the item is so small that it can't meaningfully surprise you, it's probably too fine for the estimation list.

---

## The workflow (copy this)

This sequence is repeatable. Run it every time you face a feature you need to estimate.

**Step 1: Restate the feature in your own words.**
Before you write a single task, write a one or two sentence description of what the feature does from the user's perspective. Not the technical implementation — the user outcome. "Users can download a CSV of their order history from the account settings page." This forces you to understand the feature before you break it down. It also gives you a reference to check your task list against at the end.

**Step 2: List the obvious tasks.**
Do a fast first pass. Write down everything you immediately know you'll have to build. Don't filter, don't evaluate, just dump. At this stage you're building momentum. The list will be incomplete — that's fine. A typical fast pass looks like: database query, CSV formatter, endpoint, UI button, tests. Five to eight items, all of them obvious, none of them complete.

**Step 3: Apply the "can I picture the steps?" test to each item.**
Go through every item on your list. For each one, ask: can I picture the individual steps I would take to do this? If yes, leave it. If no, split it. Keep splitting until every item passes the test. If an item fails the test and you genuinely can't split it because you don't know enough about it, label it "unknown — needs investigation" and move on. Don't invent a number for it.

**Step 4: Sweep for invisible work.**
Now go through the invisible-work catalog explicitly. For each category — review, tests, deployment, migration, docs, observability, unhappy paths, integration glue — ask: does this feature have any of this? Add tasks for everything that applies. Do not skip this step. This is the step that separates a task list that will surprise you from one that won't.

**Step 5: Check the list against "what would surprise me?"**
Read the full list and ask: if this project ran long, what would be the cause? If the answer is something not on the list, add it. This is a final sweep for things you know are risky but haven't written down yet. Common additions: "performance testing the large-export case," "stakeholder review of the CSV column format," "finding and fixing the N+1 in the query."

**Step 6: Sanity-check the shape.**
Look at the list as a whole. Are there items that are much larger than the others? Split them. Are there items so small they're noise? Consider whether they belong in a sub-task inside a larger item rather than on the main list. Does the total feel plausible given what you know about the system? If it feels wildly off in either direction, find out why before you commit to it.

**Step 7: Estimate the tasks, not the feature.**
Only now do you attach numbers. Estimate each item individually. Sum them. The sum is your bottom-up estimate for the feature. Treat it as a starting point for discussion, not a final answer — you'll learn to add ranges and buffers in later rungs.

---

## Produce the artifact

The deliverable for this lesson is a task breakdown in the following format. Fill it out for any feature you're currently working on or have recently estimated.

```
TASK BREAKDOWN
==============
Feature (in your words):
  [Restate what the user can do when this feature ships, in one or two sentences]

VISIBLE TASKS (the code itself)
--------------------------------
[ ] [Task name, concrete enough to picture the steps]        [estimate]
[ ] [Task name]                                              [estimate]
[ ] [Task name]                                              [estimate]
...

INVISIBLE TASKS (review, tests, deploy, migration, etc.)
---------------------------------------------------------
[ ] Code review (all PRs for this feature)                   [estimate]
[ ] Write / fix tests: [name what tests]                     [estimate]
[ ] Deployment: [describe what changes in production]        [estimate]
[ ] Data migration: [describe what changes in the DB]        [estimate]   <- if applicable
[ ] Docs / runbook: [describe what needs writing]            [estimate]   <- if applicable
[ ] Observability: [describe logs/metrics/alerts needed]     [estimate]
[ ] Unhappy path: [name the failure scenarios to handle]     [estimate]
[ ] Integration glue: [name the in-between work]             [estimate]  <- if applicable

UNKNOWNS (not estimable yet — needs investigation)
--------------------------------------------------
[ ] [Describe the unknown]                                   [spike needed]
...

TOTALS
------
Visible tasks:                   [sum]
Invisible tasks:                 [sum]
Unknowns:                        [TBD after investigation]
Subtotal (known work):           [sum of visible + invisible]

SANITY CHECK
------------
What would surprise me if this ran long?
  [Write one sentence]

Does the total feel plausible?
  [Yes / No — if No, explain what seems off]
```

**A worked example** using a simplified "add data export" feature:

```
TASK BREAKDOWN
==============
Feature (in your words):
  Users can download a CSV of their complete order history from the
  Account Settings page. The export includes all orders, line items,
  and shipping addresses.

VISIBLE TASKS
--------------
[ ] Write SQL query joining orders + line_items + addresses           1 day
[ ] Build CSV serializer (headers, row format, encoding)              0.5 day
[ ] Add /account/export download endpoint with auth check             0.5 day
[ ] Wire the "Export my data" button + loading state in the UI        0.5 day
[ ] Stream large exports instead of loading into memory               1 day

INVISIBLE TASKS
---------------
[ ] Code review (two PRs expected: backend + frontend)                0.5 day
[ ] Write tests: query spec, serializer spec, endpoint spec,
    large-export smoke test, empty-result case                        1 day
[ ] Deploy: add S3 bucket for temp files, deploy env var              0.5 day
[ ] Data migration: backfill 3 years of archived orders into
    current schema shape (test on staging first)                      2 days
[ ] Observability: log each export attempt, add metric for
    export duration                                                    0.5 day
[ ] Unhappy path: timeout handling, partial failure, empty
    result message in UI                                              0.5 day

UNKNOWNS
--------
[ ] Performance of query against 400k-row order table                spike needed
[ ] Whether archived orders need a schema transform or just
    a join                                                            spike needed

TOTALS
------
Visible tasks:                   3.5 days
Invisible tasks:                 5 days
Unknowns:                        TBD
Subtotal (known work):           8.5 days

SANITY CHECK
------------
What would surprise me if this ran long?
  The migration. If archived order schema diverges more than expected,
  the backfill could be significantly larger.

Does the total feel plausible?
  Yes — and notably, the invisible work is larger than the visible work,
  which is normal and often missed in naive estimates.
```

Notice that the invisible tasks total more than the visible ones. This is common and consistently surprises beginners. The code is often the smaller part of shipping software.

---

## Pitfalls

**Pitfall 1: Estimating the blob.**
The tell: your entire task list is one item. "Implement data export — 2 weeks." You've done no decomposition, just named the feature and attached a number to the name. The number is a guess based on vibes, and it has no mechanism for being corrected until the day you're supposed to be done.

Fix: refuse to estimate anything you haven't written at least five to eight tasks for. If you can't write five tasks, you don't understand the feature well enough to estimate it. Ask questions until you can.

**Pitfall 2: Forgetting tests and deployment.**
The tell: your task list ends at the last line of production code. Tests, code review, and deployment don't appear. Your estimate is for writing the code, not for shipping the feature.

Fix: make "write tests" and "deploy and verify" a mandatory line item on every single breakdown, no exceptions. Never ship them in the same task as the code that makes them pass — keep them separate so they can't be cut invisibly.

**Pitfall 3: Decomposing into meaningless micro-tasks.**
The tell: you have twenty tasks, most of them taking less than an hour, with names like "add the import" or "rename the variable." Your list is now a to-do list inside an implementation, not a project estimate.

Fix: if a task is less than about a half-day, consider whether it belongs inside a slightly larger task rather than as a stand-alone item. The estimation list should contain items that could meaningfully overrun or underrun. Micro-tasks can't.

**Pitfall 4: Stopping at the happy path.**
The tell: your task list assumes everything goes right. Every task ends with a happy user and no error states. There are no tasks for what happens when the database is slow, the user's session expires mid-operation, or the input data doesn't match expectations.

Fix: explicitly ask, for each significant task, "what is the unhappy path here?" and add tasks for the failure cases that matter. This is especially important for any task involving external systems, user input, or asynchronous work.

**Pitfall 5: No integration task.**
The tell: you've listed tasks for the frontend and tasks for the backend, but there's no task for connecting them, testing them together, and resolving the inevitable mismatches in data shape or timing.

Fix: whenever a feature spans two systems, explicitly add an "integration and end-to-end testing" task. This work is real, it always takes longer than expected, and it will get cut from the estimate if you don't name it.

**Pitfall 6: Treating the first list as final.**
The tell: you write the list once, assign estimates, and move on. You never come back to it, even as you learn more. When you discover the migration during implementation, you add it to the code but not to the estimate.

Fix: treat the task list as a living document, especially early in a project. The first list is a starting point. As you learn more, update it — add newly discovered tasks, split tasks that turned out to be larger than they looked. The estimate should stay synchronized with your current understanding, not with what you believed on day one.

---

## Terms used

- **Decomposition**: The act of breaking a large unit of work into smaller, more concrete pieces that can be individually understood, estimated, and tracked.

- **Work breakdown**: The resulting list of tasks from decomposition. A work breakdown is the concrete output you take into planning conversations and sprint ceremonies.

- **Task**: A single piece of work with a clear definition of done, small enough that you can describe its individual steps.

- **Right-sizing**: Finding the level of granularity at which tasks are large enough to be meaningful and small enough to be pictureable. Too coarse and they're unestimable; too fine and the list becomes noise.

- **Can-I-picture-the-steps test**: The primary heuristic for deciding whether a task is small enough. If you can walk through the individual steps you would take to complete the task, it's probably the right size. If you can't, split it.

- **Invisible work**: The tasks required to ship software that don't feel like "the feature" itself — code review, writing tests, deployment, data migration, documentation, observability, and handling failure cases. Consistently the most-forgotten category in beginner estimates.

- **Happy path**: The execution sequence where everything works as expected and the user achieves the intended outcome. Feature descriptions almost always describe only the happy path.

- **Unhappy path**: Any execution sequence where something goes wrong — a slow query, an expired session, invalid input, an external service failure. Unhappy paths require real code and real time to handle.

- **Integration glue**: The work of connecting two systems or components — not the components themselves, but the coordination, data transformation, and end-to-end testing required for them to work together.

- **Point estimate**: A single number given as an estimate ("this will take 3 days"). Contrast with a range estimate, which acknowledges uncertainty explicitly.

- **Bottom-up estimation**: Building a total estimate by estimating individual pieces and summing them, as opposed to estimating the whole from the top down. Decomposition is what makes bottom-up estimation possible.

- **Ninety-percent-done trap**: The phenomenon where a task appears close to done but the remaining work expands unexpectedly, often because the last-mile integration, edge cases, and cleanup weren't clearly defined. Large tasks are especially prone to this.

---

## Going deeper

**Read:**
- Rung 1 of this guide, if you haven't — understanding the difference between an estimate and a commitment makes it much easier to defend a thorough breakdown when a stakeholder pushes back.
- Any post-mortem from a project that ran significantly late. Read it looking for which tasks were missing from the original estimate. You will almost always find invisible work that wasn't named.

**Practice:**
- Take a feature you've recently shipped and reconstruct the task breakdown in hindsight. Include every task including the invisible ones. Compare it to whatever estimate existed at the start. The gap is your calibration baseline.
- Pick any feature on your current backlog and apply the workflow from this lesson before anyone estimates it. Share the resulting list with a colleague and ask what's missing. Two sweeps find more than one.

**Bridge to Rung 3 — Name the Unknowns:**
The task breakdown you produced in this lesson contains two kinds of items: things that are tedious but basically knowable ("write the CSV serializer") and things that are genuinely uncertain ("performance of query against a large table"). These two categories look the same on the list right now — they're both just tasks. But they behave very differently during execution. The knowable work will mostly take about as long as you estimated. The uncertain work has fat tails: it might finish quickly, or it might turn into a rabbit hole. Rung 3 teaches you to label these categories explicitly — to look at each item on your breakdown and say not just "how long?" but "do I actually know enough to answer how long?" The discipline of saying "I don't know enough to estimate this yet" instead of inventing a number is what separates a credible plan from a confident-sounding guess.
