# L02 — The Backlog and the User Story: A Unit of Value, Not a Spec

> **A story is not a spec**: it is a named unit of value that promises a conversation will happen before anyone touches a keyboard.

**Tier:** Beginner  ·  **Lesson handle:** One feature written as a user story with a value statement and three observable acceptance criteria, plus two more backlog items labeled story/task/bug and ordered by priority with reasons.

---

## Intuition

Picture a restaurant on a busy Saturday night. Tickets are flying in from every table. Each ticket is short — "Table 4: salmon, medium-rare, allergy: shellfish" — not a recipe. The ticket doesn't say how to poach the fish, what pan to use, or which burner runs hottest. It says *what the customer wants and why it matters to them right now*. The head chef looks at the rail, reads the tickets in order, and the kitchen works the top ticket before touching the next one.

The kitchen doesn't stop to debate the sequence in the middle of service. Priority was already settled. The ticket at the front of the rail is the most important thing; the ticket at the back is a rough sketch that will get more detail before the night is done. Some tickets that were added early in the evening get crossed off without ever being cooked — the table changed their mind, or the fish ran out.

That rail is your **product backlog**. Each ticket is a **user story**. The head chef reading tickets in order is the team working from highest priority to lowest. The moment a ticket becomes uncooked food on a plate that a customer can actually taste — that is your **increment**: something real, something that can be reacted to.

Now notice what the ticket is *not*. It is not a procedure manual. It is not an architectural diagram. It is not a list of database columns. It is not a frozen commitment that can never be questioned. It is a short, human-readable statement of desire that exists to start a conversation between the person who wants the salmon and the person who is about to cook it. Once the conversation happens and both sides understand each other, the ticket has done its job.

The minute you start treating the ticket as a contract — as a thing that locks in every detail so that nobody has to talk to anyone — you have turned a coordination tool into a wall. The kitchen stops calling out questions ("Can they have cream sauce or is dairy also out?") and just cooks. The customer gets the wrong plate.

That is the whole rung in a single metaphor. Everything else in this lesson is unpacking it carefully.

---

## What's actually happening

### The user story defined: value from the user's point of view

A user story is a short description of something a person wants to accomplish, written from that person's perspective, paired with a reason the accomplishment matters to them.

The canonical three-part format you will see almost everywhere is:

> **As a** [type of user], **I want** [to do something], **so that** [I get some value].

This format is not sacred scripture. Teams shorten it, modify it, and sometimes abandon the literal sentence in favor of a plain-English title. What matters is not the words "as a / I want / so that" — what matters is that somewhere in or near the story you can answer three questions:

1. **Who** is affected?
2. **What** do they want to do?
3. **Why** does it matter to them?

If you cannot answer all three, you probably have a task masquerading as a story, or you have a story whose value nobody has thought through yet.

The "who" keeps you honest about the user. Teams that write stories entirely from an internal perspective ("The system shall store the user's email address") have already drifted from the point. A system storing an email is an implementation fact, not a piece of value. Value lives in what the user can now do differently in their world because the feature exists.

The "what" keeps the story sized appropriately. If the "what" requires three screens, two API integrations, and a new database table, the story is almost certainly too big. The "what" should describe one narrow slice of behavior that a user could complete in a single sitting.

The "why" is the most important part and the most often skipped. It is the part that lets the team make good decisions when reality diverges from the plan mid-sprint. If the team knows *why* a feature exists, they can adapt. If they only know *what* was written down three weeks ago, they either stop and wait for clarification or guess wrong.

### The deep idea: a story is a promise to talk

Ron Jeffries, one of the original XP practitioners, described user stories using a three-C model: **Card, Conversation, Confirmation**.

The card (or the backlog item, or the ticket) is just the reminder. It says: "there is a thing we need to talk about, and when we talk about it, it will involve something like this." The card is intentionally thin. If you write a five-page requirements document, you have already had the conversation with yourself and now you are presenting conclusions to the team. That is not a conversation; that is a lecture. People who receive lectures do not feel ownership of the outcome.

The conversation is the point. It happens during backlog refinement, during sprint planning, when a developer realizes mid-implementation that a case was not considered. It is the back-and-forth between the person who wants the value and the people building it — the moment where the rough sketch becomes shared understanding. Good stories trigger good conversations. Bad stories (either too vague or too detailed) suppress them.

The confirmation is what settles the conversation into something testable: the acceptance criteria. We will get to those in a moment.

```mermaid
flowchart LR
    A["Card<br/>thin reminder of value"] --> B["Conversation<br/>team + stakeholder align on details"]
    B --> C["Confirmation<br/>acceptance criteria written"]
    C --> D["Shared understanding<br/>work can begin"]
```

**The card is not the spec — it's a promise that the conversation still has to happen before the confirmation locks in what "done" means.**

This framing matters for a reason that is easy to miss at the beginner level: it changes who is responsible for the story being understood. When a story is a frozen spec, the person who wrote it is responsible for being clear, and the developer is responsible for executing exactly what was written. When a story is a conversation placeholder, *both sides* are responsible for reaching shared understanding before work begins. That shared ownership changes the dynamic of the team entirely. Developers stop being code machines executing written orders and start being collaborators figuring out the best way to deliver a piece of value.

### Acceptance criteria: making "working" observable

A story without acceptance criteria is an intention without a finish line. The developer ships something, the stakeholder looks at it and says "that's not what I meant," and nobody has any ground to stand on because there was no shared definition of done for this particular piece of work.

Acceptance criteria are the **confirmation** layer of the three Cs. They are written in plain English as testable conditions: things that are either true or not true at the end of implementation. When every criterion is satisfied, the story is done. When any criterion is not satisfied, the story is not done, regardless of how much code was written.

Good acceptance criteria have several properties:

**Observable.** You can check whether the criterion is met without knowing how the code works. "A logged-in user who clicks 'Forgot Password' receives an email within two minutes containing a reset link that expires after 24 hours" is observable. "The system handles password resets gracefully" is not.

**From the user's perspective, not the implementation's.** The criterion describes what the user experiences, not what the database does. "The reset link becomes invalid after 24 hours" is a user-visible behavior. "The tokens table stores an expiry timestamp" is an implementation detail that may or may not express the actual criterion.

**Specific enough to test, not so specific they become a requirements document.** Three to eight criteria per story is a reasonable range. A story with fifteen criteria is probably two stories. A story with zero criteria will cause a production argument.

**Covering the edges that matter, not every conceivable edge.** Acceptance criteria are not an exhaustive test suite. They capture the happy path, the two or three failure modes that people actually disagree about, and any constraints (performance, accessibility, security) that are load-bearing for this story. The rest lives in the test suite, not the story card.

The process of writing acceptance criteria is often where the real conversation happens. Someone starts writing criteria and immediately discovers that nobody agrees on what happens when the user enters an expired email address. That discovery — before a line of code is written — is exactly what acceptance criteria are for. They make the hidden disagreements visible while the cost of resolving them is still low.

### The three distinctions: story, task, and bug

Teams that put everything in the same bucket — features, tasks, defects — end up with a board that doesn't tell them what is actually happening. The three types of backlog items are meaningfully different, and mixing them up causes real problems.

**A user story** is a slice of user-visible value. It is something a user can notice and benefit from. When it is delivered, the user can do something they could not do before, or do something faster, more safely, or more pleasantly. Stories are the primary currency of a product backlog.

**A task** is a unit of work that supports delivering value but is not itself valuable to a user. Upgrading a dependency, writing documentation for a new API, migrating data to a new schema, setting up a deployment pipeline — these are tasks. No user wakes up excited that you upgraded your testing library. Tasks are often necessary; they just are not value in the user's eyes. Conflating tasks with stories is a problem because tasks have no intrinsic priority in terms of user value. They get done because some story requires them, or because the team is managing technical health. Listing a task as a story inflates the backlog with work that cannot be prioritized against user needs.

**A bug** is a defect in existing behavior — something the system was supposed to do but currently does not. A bug is different from a story because it is not adding new value; it is restoring promised value that broke. This distinction matters for prioritization. A bug in a critical workflow that is blocking paying customers has a different urgency profile than a story for a nice-to-have feature. A bug that turns out to be intentional behavior that the user simply does not like is actually a story in disguise — it is asking for a change, not a repair.

The practical rule: ask "is this something new, something broken, or something supporting?" Stories are new. Bugs are broken. Tasks are supporting. If you cannot answer that question, you may not understand the work well enough to start it.

```mermaid
flowchart TD
    N["New backlog item"] --> Q1{"Is it new<br/>user-visible value?"}
    Q1 -->|Yes| S["Story"]
    Q1 -->|No| Q2{"Is it a defect in<br/>existing behavior?"}
    Q2 -->|Yes| Bg["Bug"]
    Q2 -->|No| T["Task"]
```

**One question at a time settles the label: new value is a story, broken value is a bug, everything else supporting is a task.**

### The backlog as a structure: ordered, not sorted

A backlog is not a to-do list, a wishlist, or a braindump. It is an **ordered queue**: the top item is the most important thing the team should work on next, the second item is next after that, and so on. Priority is not a tag you apply ("this is high priority") — it is a position in a sequence. There can only be one item at position one.

This matters because it forces a decision. When everything is "high priority," nothing is. When you have to put items in order, you have to make real trade-off calls: is fixing the checkout bug more important than building the wishlist feature? You cannot avoid the answer by marking them both urgent.

The backlog also has a characteristic shape — a funnel from top to bottom:

**The top of the backlog** is refined. Items near the top are small enough to be completed in a sprint, have clear acceptance criteria, are understood by both the product owner and the development team, and have had any blockers resolved. They are ready to be picked up.

**The middle of the backlog** is partially refined. Items here have been thought about, may have some criteria, but still need work before they are sprint-ready.

**The bottom of the backlog** is rough. Items at the bottom are ideas, notes, possibilities. They might be epics that need to be broken down. They might be half-formed hunches that have never been discussed. They do not need to be detailed — they will either rise up as they become relevant and get refined, or they will quietly expire without ever being built.

This funnel shape is healthy and intentional. Teams that try to fully refine every item in the backlog are wasting time on items that will change or disappear before they are ever picked up. Teams that pick up items from the bottom without refinement are starting work they do not understand.

```mermaid
flowchart TD
    subgraph Backlog["Product backlog, top to bottom"]
        Top["Top — refined<br/>sprint-ready, clear acceptance criteria"]
        Mid["Middle — partially refined<br/>some criteria, needs more work"]
        Bottom["Bottom — rough<br/>ideas, epics, half-formed hunches"]
    end
    Bottom -->|"refined as it becomes relevant"| Mid
    Mid -->|"refined further"| Top
    Bottom -.->|"quietly expires"| Gone["Deleted / never built"]
```

**Items earn their way to the top through refinement or fall off the bottom unbuilt — fully detailing every item up front is wasted work.**

### Refinement as an ongoing practice

Backlog refinement (sometimes called grooming) is the ongoing activity of keeping the backlog in the right shape. It is not a single big meeting at the start of the project; it is a continuous process — usually a recurring short session once or twice per sprint, plus ad-hoc work as new information arrives.

In a refinement session, the team typically:

- Reviews items that are approaching the top of the backlog and checks whether they are actually ready
- Writes or sharpens acceptance criteria for items that are still fuzzy
- Splits large items (epics or stories that are too big) into smaller pieces
- Reorders items based on new information — a competitor just shipped something, a customer complaint revealed a new priority, a technical discovery changed the cost of an item
- Deletes items that are no longer relevant

Refinement is where the team builds the shared understanding that makes sprint planning fast. A team that does good continuous refinement walks into sprint planning with a queue of well-understood, properly sized items and spends the session confirming the sprint goal and making capacity decisions. A team that skips refinement walks into sprint planning and spends it arguing about what items mean — or worse, picks up items nobody understands and discovers the problems mid-sprint.

### The junk-drawer anti-pattern

The most common backlog failure is the infinite junk drawer: a backlog of six hundred items accumulated over years, most of them never looked at after the day they were created, with no clear priority, no acceptance criteria, and no real plan to build most of them.

A junk-drawer backlog creates several problems. First, it makes prioritization impossible — you cannot hold six hundred items in your head well enough to order them meaningfully. Second, it creates false comfort. A long backlog feels like you have everything covered, but most of those items are outdated, duplicate, or irrelevant to what the product actually needs right now. Third, it wastes time. Every refinement session requires wading through old items to find the relevant ones.

**Pruning is a feature, not a failure.** Deleting an old backlog item that nobody will ever build is not giving up — it is keeping the queue honest. A backlog of thirty well-understood items with clear priority is more useful than a backlog of six hundred items where the first thirty are actually going to be built and the rest are noise. Many teams set an explicit maximum backlog depth and delete from the bottom whenever the list grows past it.

The discipline to cut things that probably will not get built is one of the clearest signs of a mature product owner. It takes courage to close an item that someone was excited about once. It takes more courage to keep the list short enough to mean something.

---

## The workflow (copy this)

Follow this sequence every time you bring a new piece of work into the backlog.

**Step 1: Capture as a value statement.**
Write a short description of the user-visible outcome. Use the three-part format ("As a [user], I want [capability], so that [value]") or a plain-English equivalent that still answers who, what, and why. If you cannot answer all three, do not write the story yet — go have the conversation first.

**Step 2: Classify it.**
Is this new user-visible value (story), a defect in existing behavior (bug), or supporting work with no direct user value (task)? Label it. If you are not sure, it is probably a story whose "why" has not been surfaced yet.

**Step 3: Write acceptance criteria.**
List three to eight specific, observable conditions that, when all true, mean the story is done. Write them from the user's perspective. Make each one testable: someone who did not write the story should be able to look at the running software and determine whether the criterion is met or not. Challenge vague criteria ("it should work correctly") — replace them with specifics.

**Step 4: Place it by priority.**
Where does this item belong in the ordered sequence relative to what is already in the backlog? Do not add it at the bottom by default. Ask: what does this displace? What is it more important than? What is it less important than? Place it at the correct position. Write a brief reason for the priority call — this will save you time in future refinement sessions when someone asks why it is where it is.

**Step 5: Size it (roughly).**
Is it small enough to be completed in a sprint? If not, it is probably an epic and needs to be broken down before it can be picked up. You do not need a point estimate at this stage — just a gut check that the story is a reasonable unit of work.

**Step 6: Refine or cut.**
As the item moves toward the top of the backlog, revisit it. Are the acceptance criteria still accurate? Has the priority changed? Is it still relevant? If the team has not talked about this item in three sprints and it has not moved up in priority, ask whether it belongs in the backlog at all.

---

## Produce the artifact

The output of this lesson is a three-item mini-backlog. Use this template:

```
BACKLOG (ordered by priority — item 1 is highest)

─────────────────────────────────────────────────
Item 1 — [STORY]
Title: <plain-English name of the feature>

Story:
  As a <type of user>,
  I want <to do something>,
  so that <I get some value>.

Acceptance criteria:
  - [ ] <Observable condition 1>
  - [ ] <Observable condition 2>
  - [ ] <Observable condition 3>

Priority reason: <One sentence explaining why this is the top item right now.>
─────────────────────────────────────────────────
Item 2 — [TASK / STORY / BUG — pick one]
Title: <plain-English name>

Description:
  <One or two sentences. For a task: what work gets done.
   For a bug: what is broken and what is the expected behavior.
   For a story: who/what/why.>

Priority reason: <One sentence explaining why it sits here, below item 1.>
─────────────────────────────────────────────────
Item 3 — [TASK / STORY / BUG — pick one]
Title: <plain-English name>

Description:
  <Same as above.>

Priority reason: <One sentence explaining why it sits here, below item 2.>
─────────────────────────────────────────────────
```

**Worked example** (a simple notes application):

```
BACKLOG (ordered by priority)

─────────────────────────────────────────────────
Item 1 — [STORY]
Title: Save a note with a title and body

Story:
  As a user who wants to capture a thought quickly,
  I want to type a title and body and save the note,
  so that I can find and read it again later.

Acceptance criteria:
  - [ ] A user can type a title (up to 120 characters) and a body (up to 10,000
        characters) and press Save without an error.
  - [ ] After saving, the note appears in the user's note list with its title
        and the time it was saved.
  - [ ] If the user navigates away and returns to the note, the title and body
        are unchanged from what was saved.

Priority reason: This is the core action of the product — nothing else can be
built until users can save a note.
─────────────────────────────────────────────────
Item 2 — [BUG]
Title: Note list does not refresh after saving a new note

Description:
  When a user saves a new note, the note list on the home screen does not
  show the new note until the page is manually refreshed. Expected behavior:
  the list updates immediately after save without requiring a page reload.

Priority reason: Directly undermines confidence in Item 1 — a user who saves
a note and does not see it in the list will assume the save failed.
─────────────────────────────────────────────────
Item 3 — [TASK]
Title: Set up automated end-to-end test run in CI

Description:
  Configure the CI pipeline to run the end-to-end test suite on every pull
  request so regressions are caught before merge.

Priority reason: Important for long-term quality but does not block any
user-visible value today; lower priority than the two items above.
─────────────────────────────────────────────────
```

Notice what the worked example demonstrates:

- The story (Item 1) has a concrete who, what, and why — and criteria a tester could check against the running app without reading any code.
- The bug (Item 2) is clearly a defect in *existing* behavior, not a new feature request.
- The task (Item 3) has no user-visible value but is legitimate work that belongs in the backlog.
- Each item has a priority reason, making the ordering legible to anyone who looks at the backlog later.

---

## Pitfalls

**Pitfall 1: The story as frozen spec**

The tell: The story card is three pages long. It contains wireframes, database schema sketches, API field names, and edge-case handling for scenarios that have not yet been validated as real. The developer treats the card as a contract and builds exactly what it says, even after discovering mid-implementation that a section is wrong or incomplete. The stakeholder reviews the output, points to a part of the card that was misread, and nobody knows whose fault it is.

Fix: Keep the card short enough to fit on an index card (the original format). Put details in the conversation and in the acceptance criteria, not in the card body. If you find yourself writing more than a paragraph of prose on a story card, ask whether you are documenting decisions that should be made collaboratively during refinement instead.

**Pitfall 2: Acceptance criteria that are not observable**

The tell: Criteria use words like "correctly," "appropriately," "gracefully," "good performance," or "user-friendly." None of these can be tested without subjective judgment. Two people can look at the same feature and genuinely disagree about whether it is "user-friendly" — meaning the acceptance criterion provides no real shared understanding.

Fix: For every criterion, ask: "Could I hand this to someone who has never seen the system, point them at the running software, and have them tell me unambiguously whether this is true or false?" If the answer is no, rewrite the criterion. Replace "loads quickly" with "loads in under two seconds on a standard broadband connection." Replace "handles errors gracefully" with "displays a readable error message when the save fails and preserves the user's unsaved text."

**Pitfall 3: Calling tasks stories**

The tell: The backlog contains items like "Write unit tests for the payment module," "Upgrade React to the latest version," "Migrate users table to new schema," all labeled as stories. The velocity chart looks healthy, but the product has not visibly changed for weeks.

Fix: Classify explicitly. For any item, ask: "If this is the only thing we build this sprint, can a user tell the difference?" If no, it is a task or a spike, not a story. Tasks belong in the backlog (or attached to the story they enable), but they should not be counted toward velocity as if they were user value.

**Pitfall 4: An unprioritized flat list**

The tell: The backlog has tags like "P1," "P2," "P3" but forty items share the P1 tag. Or there are swim lanes labeled "must have / should have / nice to have" but nothing within the swim lanes is ordered. When sprint planning starts, the team argues about which item to pick up first.

Fix: Make priority a position, not a label. The backlog should be strictly ordered so that the item at the top is unambiguously the next thing to work on. If two items feel equally important, ask: "If we could only build one of them this sprint, which one?" That is your ordering criterion. You do not have to be certain — you just have to make the call and be willing to revisit it.

**Pitfall 5: The infinite junk-drawer backlog**

The tell: The backlog has hundreds of items. Nobody remembers why most of them were added. The product owner feels guilty about deleting anything because "someone might want it someday." Refinement sessions spend more time triaging old items than preparing upcoming work. The team has lost trust that the backlog represents what the product actually needs.

Fix: Set a maximum depth — pick a number that the team can actually hold in their heads as a coherent roadmap. Anything below that line must earn its place by being actively refined and moved up, or it gets cut. Hold a periodic "backlog pruning" session focused exclusively on deletion. Closing items that will never be built is not failure; it is honesty about what the product is and is not.

**Pitfall 6: Story format cargo-culted without the "why"**

The tell: Every story starts with "As a user, I want a button to..." The word "user" is used indiscriminately for every persona. The "so that" clause is either absent or a restatement of the "I want" clause: "As a user, I want to export my data so that I can export my data." The format is present but the thinking is not.

Fix: Treat the "so that" clause as mandatory and non-trivial. If you cannot complete it without repeating the "I want" clause, the value of the story has not been identified yet. Stop and ask: what changes in the user's world when this feature exists? What can they do that they could not do before? What risk or pain does this remove? Until you can answer that, the story is not ready to be written.

---

## Terms used

- **Backlog**: The ordered list of all work the team has identified as potentially worth doing — user stories, bugs, and tasks — with the highest-priority item at the top.

- **Product backlog**: The full set of backlog items owned by the product owner, covering everything the team might build across all future iterations.

- **Sprint backlog**: The subset of backlog items the team has committed to completing in a single sprint, plus the tasks required to complete them.

- **User story**: A short description of a piece of user-visible value, written from the user's perspective, that names who wants it, what they want to do, and why it matters to them. Intended as a placeholder for a conversation, not a complete specification.

- **Acceptance criteria**: A set of specific, observable conditions that must all be true for a user story to be considered done. Written from the user's perspective and testable without knowing the implementation.

- **Value statement**: The "so that" clause of a user story — the reason the feature matters to the user, expressed in terms of the outcome they get rather than the feature they receive.

- **Task**: A unit of work that supports delivery but has no direct user-visible value on its own. Examples: writing tests, upgrading dependencies, setting up infrastructure.

- **Bug**: A defect in existing behavior — something the system was supposed to do but currently does not. Distinct from a story because it represents restoring promised value rather than adding new value.

- **Epic**: A large, coarse-grained story that is too big to be completed in a single sprint and must be broken down into smaller stories before it can be picked up.

- **Backlog refinement (grooming)**: The ongoing practice of reviewing, sharpening, splitting, reordering, and pruning backlog items so that the top of the backlog is always ready to be worked on.

- **Prioritization**: The act of deciding the order of items in the backlog — which is most important, which comes next, and which can wait or be cut.

- **Sprint**: A fixed-length iteration (typically one to four weeks) during which the team works on a selected set of backlog items and produces a potentially shippable increment.

- **Increment**: The sum of all completed work at the end of an iteration — something that exists in the world, has been tested, and could theoretically be shipped.

- **Working software**: Software that actually runs and does what users need — the primary measure of progress in an empirical process, as opposed to documents, plans, or partially built features.

- **Definition of Ready**: A shared checklist of conditions a story must meet before the team will pick it up in sprint planning (covered in depth at Rung 4).

- **Definition of Done**: A shared checklist of conditions that must be true for any story to count as done — test coverage, code review, deployed to staging, etc. (covered in depth at Rung 4).

- **Spike**: A time-boxed investigation or experiment — a form of task used to reduce technical or business uncertainty enough to write a real story.

- **Vertical slice**: A thin piece of end-to-end functionality that touches every layer of the system and delivers observable user value (covered in depth at Rung 5).

- **Throughput forecasting**: Using the team's historical rate of completing items to predict how much work will be finished by a future date, rather than estimating each item individually.

---

## Going deeper

**Read:**

- *User Stories Applied* by Mike Cohn is the most thorough treatment of the three-C model (Card, Conversation, Confirmation) and the INVEST criteria for well-formed stories (Independent, Negotiable, Valuable, Estimable, Small, Testable). Even reading the first four chapters will sharpen your instincts significantly.

- *Fifty Quick Ideas to Improve Your User Stories* by Gojko Adzic and David Evans is a practical companion — each chapter is a short, concrete technique for a specific failure mode.

**Practice:**

- Take three features from a product you use every day and write them as user stories with acceptance criteria. Then deliberately attempt to break Pitfall 6 on each one: make the "so that" clause as specific and concrete as possible. Notice how it changes the story.

- Audit an existing backlog you have access to (or make one up). Classify each item as story, task, or bug. Count how many items have observable acceptance criteria. Note how many items you could not explain without reading surrounding context. This audit will tell you more about the backlog's health than any metric.

**Bridge to Rung 3 — The Sprint Loop:**

You now have a well-formed backlog: ordered, top-refined, with items you can actually pick up. The next question is: what do you do with it in the context of a time-boxed iteration? Rung 3 walks through the full sprint loop — planning, standup, review, and retrospective — explaining what each ceremony is actually for, what its failure mode looks like, and how a team moves from "we have a backlog" to "we have a shipped increment and a better process than we had four weeks ago." The backlog is the fuel; the sprint loop is the engine.
