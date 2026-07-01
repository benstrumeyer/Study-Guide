# L01 — The Orientation Mindset: A Question, Not a Reading List

> **The single biggest productivity lever when entering an unfamiliar repo**: stop trying to understand it, and start navigating toward one specific question.

**Tier:** Beginner  ·  **Lesson handle:** A written one-specific-question statement for an unfamiliar repo, plus a paragraph naming what you expect to ignore and why — written before opening any source file.

---

## Intuition

Imagine you've just landed in a large foreign city for the first time. The city is enormous — millions of people, thousands of streets, hundreds of neighborhoods, each with its own character, its own history, its own logic. There's a magnificent chaos to it, and if you gave yourself infinite time, you could learn every alley.

But you don't have infinite time. You have a reason you came. Maybe you need to find the building where you're supposed to meet someone. Maybe you need to fix a broken pipe in an apartment on a specific street. Maybe you just need to understand how the transit system connects two neighborhoods.

Notice what you do not do: you do not start at the city limits and attempt to memorize every street before moving. You don't walk in alphabetical order through the neighborhood index. You don't study the phone book cover to cover. Those approaches might give you comprehensive knowledge eventually — in several lifetimes — but they give you zero ability to act on your reason for being there until that impossible coverage is complete.

What you actually do: you name your destination. You get a route to it. You follow the route, noticing landmarks along the way, learning the neighborhood you actually pass through. And you consciously ignore the rest. Not forever — but for now.

A large codebase is that city. The files are the streets. The modules are the neighborhoods. The directory tree is the map someone left in the hotel lobby, rough and incomplete but far better than nothing. There are well-traveled boulevards (the main service layer, the primary data model) and forgotten alleys (deprecated utilities, dead feature flags, integration tests for infrastructure that changed two years ago). The senior engineers who built it know the city like locals. You have arrived today.

Reading a codebase front-to-back is the equivalent of reading the phone book. The information is technically all there. The order has no relationship to why you came. By the time you reach anything useful, you've forgotten the beginning, your eyes have glazed, and you're no closer to completing your task than when you arrived.

The orientation mindset is the alternative. It is a shift in what you're doing: from reading (consuming text in sequence, hoping meaning accumulates) to navigating (moving toward a specific target, using the structure of the system to carry you there). Every technique in this guide — search, entry-point tracing, call-graph sketching, data-flow following, test-reading, git-blaming — is a navigation tool. None of them are worth much until you have a destination.

That destination is a question. One specific, concrete, answerable question. Everything else in rung one is about how to form that question well, and how to protect yourself from the two reflexes that prevent it.

---

## What's Actually Happening

### A large repo is a navigable layered structure, not a wall of text

When you first open a repository with thousands of files, it can feel like standing in front of a wall. But that perception is an illusion produced by treating a structure as a surface. A well-maintained codebase — and even most poorly maintained ones — has layers and regions with strong internal logic. There is a place where HTTP requests enter. There is a place where business rules live. There is a place where data gets stored and retrieved. There is a place where background jobs run. These regions have names, and the directory layout usually reflects them imperfectly but sufficiently.

Your brain cannot hold fifty thousand lines of code at once, and it doesn't need to. At any given moment you need to understand maybe three functions deeply. You need to be aware of maybe two dozen surrounding functions at a medium level. Everything else is ignorable background. The hard part is not holding the important code — it's giving yourself permission to declare most of the repo irrelevant to your current question.

That permission comes from having a question. When you know what you're looking for, "irrelevant" becomes a meaningful category. Without a question, everything is potentially relevant and you can never stop reading.

### Most code is irrelevant to any one task

Let's reason about this concretely. A moderately sized production codebase might have three hundred thousand lines of code. If you're fixing a bug in how password reset tokens are generated, the directly relevant code is probably fewer than two hundred lines — the token generation function, the mailer that sends it, the validation function on the other end, maybe a model. That's less than 0.1% of the codebase.

Even if you cast the net very wide and include everything tangentially related — the authentication module, the session handling, the user model, the test suite for all of these — you might reach two thousand lines. Still less than 1%. The other 99% is genuinely irrelevant to this task right now.

This isn't to say the rest of the codebase is bad code or dead code. It's perfectly live and important code for its own purposes. It's just not your code today. Treating 99% of the codebase as out of scope is not laziness. It's discipline.

The engineers who built the codebase also work this way. Senior engineers in large codebases don't have comprehensive knowledge of every file. They have deep knowledge of the areas they've worked in, working knowledge of the areas adjacent to those, and comfortable ignorance of the rest. They navigate well because they've built good questions and used them to drive targeted explorations repeatedly over time. You can do the same thing starting on day one, just with less historical context to draw on.

### The cost model: hours saved vs. days lost

There's a direct cost to reading code you don't need to read. It isn't just opportunity cost — it also fills up the working memory you need to hold the relevant code.

Human working memory is genuinely limited. When you've read forty files looking for the right one, the first thirty are fuzzy. When you've been wandering through a codebase for three hours trying to "get familiar," you've incurred cognitive debt that makes the actual work harder. You're now tired, you have vague impressions of many things instead of sharp knowledge of a few things, and you still haven't answered the question you needed to answer.

Contrast this with a focused exploration: twenty minutes of targeted search and tracing, a handful of files read in depth, a clear answer. The work takes a fraction of the time. The understanding is often sharper because it's concentrated on what matters.

This math gets more dramatic as the codebase grows. In a small project — a few hundred files, maybe twenty thousand lines — reading it all isn't crazy. You could do it in a day and have reasonable coverage. In a fifty-file repo, the front-to-back read is fine. But at one hundred thousand lines, it's a week of reading before you've done anything. At a million lines (not unusual for large production monorepos), it's not even a realistic option. The scope of the repo mandates the method. The orientation mindset isn't optional at that scale — it's the only thing that works.

### The spectrum from small to large

There's a useful spectrum here rather than a binary. On one end: a single-file script, a weekend project, a two-file utility. Read it all. It'll take ten minutes and you'll have genuine complete knowledge.

Moving along the spectrum: a small focused library, maybe thirty files. Still fine to read it all, though now you might want to start with the README and main export.

A bit further: a backend service with several hundred files. Now you want to orient from the top before diving in. Reading it all is technically possible but probably wastes time you could spend on the specific thing you're trying to do.

At the far end: a monorepo with dozens of packages, a millions-of-lines platform codebase, a framework with extensive machinery. Here, reading it all is not a plan. It's a failure mode. The orientation mindset is mandatory.

The lesson for rung one is to internalize this spectrum and always ask: where is this repo on it? Even for a small repo, the habit of forming a question first costs you nothing and saves you from the two reflexes that follow.

### Why the two reflexes fail

**Reflex one: editing immediately.**

The first reflex when you need to fix something is to go find where it seems like the fix might go and start changing code. This feels productive. You're doing something. You're not just sitting there.

But editing before you've understood where the behavior lives is dangerous in a subtle way: it destroys your ability to predict impact. A change in code doesn't just change the behavior at the change point. It changes every place that calls that code, every assumption downstream of it, every test that relied on its current behavior. If you don't know the call graph around your change point — even roughly — you can't know what you're breaking.

More concretely: you make a change, tests fail in a file you didn't expect, you don't know why, and now you're debugging your fix instead of working on the original problem. Or worse: you make a change, tests pass, the system deploys, and something breaks in a different service that you didn't know was downstream.

The fix is simple: locate before you change. Know where the relevant code is before you touch anything. Rung one establishes this discipline; rungs four through six give you the tools.

**Reflex two: reading in directory order.**

The second reflex is more subtle. When you want to understand a codebase, it seems natural to start from the top of the directory tree and read down, file by file. This feels methodical. It has the structure of comprehensiveness.

The problem is that directory structure has essentially no relationship to task relevance. A typical repo might be arranged alphabetically (`api/`, `auth/`, `billing/`, `config/`, `db/`...) or by layer or by team or by some historical accident of how it grew. Whatever the arrangement, the directory tree does not represent the sequence in which code executes, the order in which a newcomer should understand things, or the grouping that is relevant to your specific task.

Reading in directory order means the code you need might be on page one or it might be on page forty. You have no way to tell until you've read everything in between. You will read irrelevant code. You will try to understand it in isolation, which is hard. And you'll be building a mental model in directory order, which is not how the system actually works.

The alternative — forming a question and navigating toward it — means the first code you read is likely to be relevant code. Your mental model builds around the task. Surrounding context arrives in the order it's actually needed.

### What a good question looks like

A question is good when it is concrete enough that you would recognize when you'd found the answer.

Bad question: "Understand how authentication works."  
This is a topic, not a question. Authentication can mean token generation, session management, middleware, OAuth flows, permission checking, refresh logic — dozens of subsystems. You can't finish this. It has no end state.

Better question: "Where is the JWT token generated when a user logs in?"  
This has an answer. There is a specific function, in a specific file, that does this. When you find it, you know you've found it. You can stop.

Even better question: "Where is the JWT token generated when a user logs in, and what claims are put into it?"  
Now you have a clear deliverable: the function, the file, and the claim list.

The pattern is: topic → behavior → specific artifact or location.

"Auth" (topic) → "token generation on login" (behavior) → "the function and its inputs/outputs" (specific artifact).

"Billing" (topic) → "subscription creation" (behavior) → "where a new subscription record is created and what triggers it" (specific artifact).

"Performance bug" (topic) → "N+1 query in the orders endpoint" (behavior) → "the query that runs inside a loop" (specific location).

The other dimension of question quality is question type. Different question types call for different navigation techniques:

- **Locate-a-behavior**: "Where does X happen?" — You need search and entry-point tracing.
- **Find-an-insertion-point**: "Where should I put Y?" — You need to understand the existing structure well enough to find the right place for your change to live.
- **Understand-a-flow**: "How does Z work end to end?" — You need to trace a path from input to output, possibly sketching the call graph.

Knowing the question type before you start tells you which tools to pick up. Rungs two through six each serve a particular question type. But all of them start here: with a stated question.

### Naming your ignore list

The question gives you a positive target. Almost as important is the negative space: what are you explicitly not trying to understand right now?

This matters because large codebases have gravity. One file leads to another leads to another. Each function you read contains calls to other functions you haven't read. If you follow every link, you'll be reading forever. You need a stopping condition, and the stopping condition comes from declaring in advance what's out of scope.

For a question like "where is the JWT token generated," your ignore list might be:

- The OAuth integration (different flow)
- The session management layer (separate concern)
- The permission checking middleware (downstream of the token)
- All frontend code (out of scope entirely)
- All test infrastructure files (I'll look at tests for the specific function later if needed)
- All vendor and dependency code (not first-party)

Writing this out before you start does something important: it gives you a rule for when to stop following a link. When you're reading the auth module and you notice it calls into the OAuth provider, you can look at that call site, note that it's on your ignore list, and deliberately choose not to descend. That's a decision you made in advance, not an oversight. And it keeps you from spending two hours in the OAuth integration when your question is about the JWT claim set.

Your ignore list will be wrong in some places. You'll declare something ignorable and then discover it's actually relevant to your question. That's fine. Update the list. The act of forming it is still valuable because it externalizes your assumptions so you can revise them deliberately rather than discovering them by accident after you've already read forty files.

---

## The Workflow (Copy This)

Follow these four steps every time you land in an unfamiliar repo with a task.

**Step 1: State the task as a concrete question.**

Write a sentence — literally write it down, don't hold it in your head — that names a specific behavior, location, or artifact you're trying to find. Use the pattern: topic → behavior → specific artifact or location.

If your task is given to you as "fix the slow orders endpoint," your question might be: "What query or computation is causing the slow response in the orders endpoint, and which file and function it lives in?"

If your task is "add a rate-limit to the login endpoint," your question might be: "Where in the code does the login request enter the system, and what is the right place to insert rate-limiting logic?"

Keep refining until the question passes this test: would you recognize when you'd found the answer? If yes, you have a good question.

**Step 2: Classify the question type.**

Look at your question and classify it:

- **Locate-a-behavior**: you're looking for where existing behavior lives.
- **Find-an-insertion-point**: you're looking for where new behavior should go.
- **Understand-a-flow**: you're tracing an end-to-end path through the system.

Many questions are combinations — "find-insertion-point" questions usually require you to first locate-a-behavior nearby. Classify the dominant type. This tells you roughly which rungs of this guide are most relevant to your question.

**Step 3: Write your ignore-list hypothesis.**

Spend two to five minutes — before opening any source file — listing the parts of the codebase you expect to be irrelevant to your question. This list is a hypothesis, not a commitment. You're writing it to externalize your assumptions.

Name the modules, the subsystems, the file types, or the layers that you're deliberately setting aside. For each item, write one phrase explaining why you expect it to be out of scope.

**Step 4: Accept disorientation and commit to method.**

This step is about posture, not action. Large codebases are disorienting. The disorientation is not a sign that you're doing it wrong or that you're not smart enough. It's the normal experience of landing in a complex system for the first time. Even experienced engineers feel it.

The cure for disorientation is method, not heroics. You do not need to understand everything before you can act. You need to navigate toward your question, using the tools each rung of this guide gives you. Trust the method more than the feeling.

Concretely: when you feel lost, return to your written question. Ask yourself: am I closer to answering it than I was ten minutes ago? If yes, keep going. If no, you may have drifted — check your ignore list, check your question, and redirect.

---

## Produce the Artifact

Your deliverable for this lesson is a written question-and-ignore-paragraph. Here is the template:

```
ORIENTATION STATEMENT
=====================

Repo: <name or brief description of the repo>
Task as given: <the raw task you were handed, verbatim>

My question:
<One to two sentences stating a specific behavior, location, or artifact
you are trying to find. Use the pattern: topic → behavior → specific artifact
or location. The question should pass the test: "Would I recognize when I've
found the answer?">

Question type: <locate-a-behavior | find-an-insertion-point | understand-a-flow>

What I expect to ignore (and why):
- <Module or subsystem> — <one phrase explaining why it's out of scope>
- <Module or subsystem> — <one phrase explaining why it's out of scope>
- <Module or subsystem> — <one phrase explaining why it's out of scope>
- <Module or subsystem> — <one phrase explaining why it's out of scope>
- <Module or subsystem> — <one phrase explaining why it's out of scope>
(Add more as needed. Aim for at least four items.)

What might pull me off course:
<One sentence naming the likeliest distraction — the interesting-looking
subsystem you'll want to explore but that isn't your question.>
```

Fill this out before you open a single source file. Do it in a text editor, a comment, a sticky note — anywhere that makes it real and external rather than fuzzy and internal.

A worked example, for a task on a hypothetical web backend:

```
ORIENTATION STATEMENT
=====================

Repo: acme-api (Node.js REST API for the Acme SaaS product)
Task as given: "Users are reporting that the 'forgot password' email
sometimes doesn't arrive. Investigate."

My question:
Where in the code is the password-reset email sent, what triggers it,
and what conditions might cause it to silently fail or not be queued?

Question type: locate-a-behavior

What I expect to ignore (and why):
- Frontend code — the symptom starts server-side
- Payment/billing module — unrelated domain
- Analytics and event-tracking module — not on the send path
- OAuth and social-login flows — different auth path
- Admin panel routes — different user-facing surface
- Database migrations — schema is not the question

What might pull me off course:
The email templating system looks interesting and I'll want to read
it in full, but I only need to understand if/how/when the template
is invoked, not its internals.
```

This artifact takes five to ten minutes to produce. It will save you hours.

---

## Pitfalls

**Pitfall 1: "I'll just read it to get familiar first."**

The tell: you've been in the repo for ninety minutes. You've opened many files. You have some impressions. But you can't answer a specific question about where anything is, and you haven't made progress on your task.

Fix: Stop. Write the question-and-ignore-paragraph template right now. It's not too late. The familiarity you've built is not wasted — it will inform your ignore list. But you need a question before you go further.

**Pitfall 2: Analysis paralysis from the question itself.**

The tell: you spend twenty minutes trying to write the "perfect" question. You keep revising it. It doesn't feel precise enough. You're anxious about committing to a question in case it's wrong.

Fix: The question is a hypothesis, not a contract. Write the best version you can in five minutes and start navigating. You will refine it as you learn more. A slightly wrong question that gets you moving beats a perfect question you never finish writing. The orientation mindset is a practice, not a ritual.

**Pitfall 3: Editing before locating.**

The tell: you opened the file that seemed related, you saw something that looked like the right place, and you've already started changing it. Now tests are failing somewhere unexpected and you're not sure why.

Fix: Undo the change. Finish locating first. Write out your current understanding of the call graph around the code you were about to change — even a rough one. Confirm that it's actually the right place to change before touching it. One extra ten minutes of locating prevents one extra hour of debugging.

**Pitfall 4: Treating your ignore list as a coarse map.**

The tell: you wrote an ignore list and now you're telling people "I understand the repo — billing, OAuth, and the admin panel are out of scope for my task, and the core is the auth module." But you haven't actually read anything yet. The ignore list is just negative space; it isn't a map.

Fix: The ignore list is a starting posture. A coarse map comes from rung two — reading the README, the directory layout, the package manifest. Don't mistake the negative space you declared for positive knowledge you haven't built yet.

**Pitfall 5: Vague questions that masquerade as specific ones.**

The tell: your question is "understand how the auth system works." It feels specific because you've named a subsystem. But you can't state what it would mean to have answered it. How do you know when you're done? What artifact would demonstrate that you understand it?

Fix: Apply the done-test ruthlessly: "Would I recognize when I've found the answer?" If the answer is "I'd just kind of feel like I understood it," the question is still too vague. Add a specific artifact: "...well enough to answer: where is the session token validated on each incoming request, and what happens if validation fails?"

**Pitfall 6: Refusing to update the question when you learn something that changes it.**

The tell: you're ten minutes into navigation and you've discovered that your question was based on a wrong assumption — the feature you're looking for is implemented differently than you expected. But you keep navigating toward the original question anyway, because you committed to it.

Fix: The question is a navigational tool, not a vow. When you learn something that changes the shape of what you're looking for, update the question. Write a new version of the template. The ten minutes you spent isn't wasted — it informed the revision.

---

## Terms Used

- **Navigate vs. read**: Treating a codebase as a structure you move through toward a question, rather than text you consume linearly. Navigation is goal-directed and selective; reading implies linear coverage.

- **Scoping**: Deliberately bounding how much of a system you read. Deciding what to ignore is as important as deciding what to study. An ignore list is a scoping document.

- **Coarse map**: A rough, high-level picture of a system's major parts and how it starts. The goal of first contact with a repo is to build a coarse map, not comprehensive knowledge. Your ignore list is the negative side of this map; the positive side comes from rung two.

- **Entry point**: A place execution begins — a `main`, a server bootstrap and route table, a CLI command, a queue or event subscriber, or a scheduled job. These are the natural starting points for tracing control flow inward. Preview concept for rungs two and four.

- **Mental model**: The working internal picture of a system, built just deep enough to act. The goal is not a complete mental model — that doesn't exist — but a model accurate enough for your current question.

- **First-party vs. vendored**: Code the team wrote by hand versus third-party dependency code living in `node_modules/`, `vendor/`, `site-packages/`, or equivalent. You should almost never need to read vendored code to answer a task-specific question. Preview of rung two's ignore-list guidance.

- **Blast radius**: The scope of code and behavior a change can affect. Not understanding the blast radius before editing is the root cause of Pitfall 3.

---

## Going Deeper

**Read:** No specific external text is required for this rung — the lesson is about posture and practice. If you want a framing essay, Richard Gabriel's writing on habitability in software (his essay "Habitability and Piecemeal Growth" in *Patterns of Software*) captures why large systems must be navigable rather than comprehensible. But practice matters more than reading here.

**Practice:** Take any real repository you have access to — an open-source project, a work codebase, anything with more than fifty files — and produce the orientation artifact before looking at any source. Pick a real task or invent a plausible one. Time yourself. Notice when the urge to skip the question and just start reading arrives. Write the question anyway.

**Bridge to Rung 2:** You have a question. You have an ignore list. Now you need a map — and the good news is that the repo already has one waiting for you. The README, the docs directory, the directory layout, and the package manifest's scripts are a free orientation package that most engineers skip too quickly. Rung two is about reading that package with intention: extracting the entry points, the vocabulary the team uses, and the shape of the system before touching source. The orientation mindset (rung one) and the free map (rung two) together are the foundation every later technique depends on.
