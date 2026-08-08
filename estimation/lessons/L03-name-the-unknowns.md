# Rung 3 — Name the Unknowns: Find the Questions Hiding as Tasks

> **A task list isn't uniform**: some items are large-but-knowable and a few are questions wearing the costume of tasks — and confusing the two is where estimates collapse.

**Tier:** Novice  ·  **Lesson handle:** An annotated task list marking each item knowable or uncertain, with a one-line reason naming the specific thing you don't yet know for each uncertain one.

---

## Intuition

Picture two hiking trails on a map. Both appear as a single line, roughly the same length on paper. The first trail is one you've hiked a dozen times — it's long, your legs will burn, and you know exactly which section gets muddy after rain. You can tell your friend: "We'll be back by 3pm." The second trail has a small annotation next to it: *route unconfirmed*. Maybe someone mapped it from satellite imagery but no one in your group has walked it. It might be a clear path. It might involve scrambling over boulders, crossing a creek with no bridge, or discovering that the marked route ends at a private fence. Both trails look identical on the itinerary. They represent wildly different levels of risk.

Software tasks work exactly the same way. "Add pagination to the results list" is the first trail. You've done it before, you can picture every step, the only question is how long it takes to type. "Integrate with the payments provider" is the second trail. It's a single line on the list, sitting next to "add pagination" as if they're peers. But one of them is a known hike and the other is a question mark wearing hiking boots.

The beginner's mistake — and it's an extremely common one, made by experienced people under deadline pressure — is to assign a number to both items with the same confidence. "Add pagination: two hours. Integrate with payments: two days." That second number wasn't an estimate. It was a wish. The trail was marked *route unconfirmed* and you said "four hours" anyway because leaving the cell blank felt unprofessional.

This lesson is about learning to feel the difference between those two kinds of tasks, developing the vocabulary to describe it to others, and building the professional courage to say the thing that actually needs to be said: "I don't know enough to estimate this yet."

---

## What's Actually Happening

### The felt difference between knowable work and uncertain work

Knowable work has a particular texture. When you read the task, you can immediately begin narrating the steps in your head. "Set up the database migration, add the offset and limit parameters to the query, wire up the UI controls, test edge cases at the boundary." You might not have written those exact lines yet, but the path is clear. The only variable is time, and time is bounded — you know roughly how long each step takes because you've done similar steps before. The work might be tedious, even long, but it isn't mysterious. You could start it right now and have reasonable confidence you'd finish within your estimate.

Uncertain work has a different texture. When you read it, you find yourself adding mental qualifiers. "It depends on their API... I'd need to look at the docs first... I'm not sure how their authentication flow works... I think we need a webhook but I've never set one up with this provider... I assume their sandbox environment works like their production one." The moment you notice yourself using the words *depends*, *I think*, *I assume*, *I'm not sure*, or *I'd need to look into that first* — you've found uncertain work. The path isn't clear. You'd be guessing not just at duration but at the shape of the work itself.

A useful internal test: ask yourself, "Could I start this task right now, without any additional investigation, and have confidence I would finish within the time I'm about to write down?" If the answer is yes, the task is knowable. If the answer is "I'd need to figure some things out first," it's uncertain. That figuring-out is not in the estimate yet, and it's the part that will bite you.

### Known-unknowns and unknown-unknowns

There's a useful distinction between two categories of things you don't know. A known-unknown is a gap you're aware of. You've noticed the task says "integrate with the payments provider" and you've consciously registered: "I don't know their webhook format." That's a known-unknown. It's uncomfortable but manageable — you know where the question mark is, so you can go answer it.

An unknown-unknown is a gap you haven't noticed yet. It's the question you didn't know to ask. The task says "integrate with the payments provider" and you've dutifully noted the webhook question, but you haven't yet discovered that their sandbox environment has a rate limit two orders of magnitude lower than production, or that their API requires a PCI compliance attestation before they'll issue credentials, or that there's a four-business-day review process before you can test anything. These aren't things you could have known without investigation. They're the boulders hidden behind the first bend on the unconfirmed trail.

The riskiest line in any task list is often the one everyone nodded past — the item that sounded familiar enough to feel known but was actually carrying a pile of unknown-unknowns. "Integrate the auth system" at a new company, when the auth system was built by a team that no longer exists and the documentation is three years out of date. "Add real-time updates" when no one on the team has used WebSockets in production. "Connect to the legacy ERP system" when nobody mentioned that the ERP vendor charges a consulting fee for any API access.

The goal of this lesson isn't to eliminate unknown-unknowns — that's impossible. The goal is to shrink the population of unknown-unknowns by actively hunting for them, and to correctly label the known-unknowns so you handle them explicitly rather than burying them in a false confidence number.

### Why uncertainty clusters at boundaries

Uncertainty in a task list isn't randomly distributed. It concentrates at particular kinds of tasks, and recognizing the pattern helps you quickly spot the risky items. Uncertainty tends to cluster wherever you cross a boundary.

**Third-party integrations** are the classic example. Any task that requires coordinating with a system you don't control — a payment processor, a shipping API, an identity provider, a government data feed — is almost certainly uncertain. You don't control the documentation quality. You don't control the sandbox environment. You don't control the onboarding process or the support response time. The task might be fast once everything is set up, but "everything is set up" is hiding a tremendous amount of work.

**Unfamiliar technology** is a close second. When you've never used a technology before, you cannot reliably estimate it. You might think you can, because you've seen it from a distance and it looks similar to things you know. But the surface similarity is deceptive. The mental model you're applying to estimate it is wrong in ways you can't see yet. This doesn't mean the work is impossible — it means the work needs investigation before it can be estimated.

**Vague requirements** create uncertainty even for familiar technology. "The admin should be able to manage users" could mean a single page with a name field and a delete button, or it could mean role hierarchies, audit logging, bulk import, and SCIM provisioning. You might think you know what it means because of assumptions you're making. But assumptions aren't requirements. When the requirement is vague, the task is uncertain — not because the work is technically hard, but because you don't yet know what "done" means.

**Dependencies on other teams** create uncertainty through coordination. "Once the mobile team finishes the new auth flow, we wire up our service to it." The technical work might be straightforward, but the timeline depends on someone else's delivery, someone else's schedule, someone else's definition of "finished." That dependency is uncertain in a way your own work isn't.

### The spectrum: confident to "I'd be inventing a number"

Uncertainty isn't binary. It's a spectrum, and it's useful to train yourself to locate tasks on it rather than snapping every item into "I know this" or "I don't know this."

At the confident end: tasks you've done many times, in a codebase you know well, with clear requirements and no external dependencies. Your estimate is based on direct experience. You're not perfectly certain — surprises happen — but you're operating from a real foundation.

In the middle: tasks that are somewhat familiar but have some gaps. You've used the library before but not this version. The requirements are mostly clear but one edge case is undefined. The technology is known but this particular use of it is new. You can give a rough estimate, but it carries more uncertainty than a confident one, and you should say so.

At the far end: tasks where you'd be inventing a number. You have no direct experience with this type of work, or the requirements are substantially undefined, or the task depends on external systems you've never examined. Any number you put on this is a fabrication. It's not an estimate — it's a guess dressed up as an estimate. And a dressed-up guess is worse than an honest "I don't know" because it gives false confidence to everyone relying on the plan.

Naming where on this spectrum each task falls is the core skill of this rung.

### The courage move

There is a social pressure in estimation that pushes hard against honesty about uncertainty. When someone asks "how long will this take?" and you say "I don't know yet," the room gets uncomfortable. It can feel like you're admitting incompetence. The person asking has a roadmap to fill in and a meeting with stakeholders tomorrow. They need a number. The professional move, you might feel, is to give them one.

This is a trap. An invented number isn't professional. It's a lie told in units of days. When that number is wrong — and it will be wrong, because it was invented — you'll be asked why. And "I wasn't sure when I gave it" is a much worse answer a month into a late project than it would have been at the beginning.

Saying "I don't know enough to estimate this yet" is a professional signal. It tells your team and your manager that you understand the difference between what you know and what you're guessing. It triggers the right response: investigation before commitment, rather than commitment followed by scrambling. It demonstrates that your estimates — the ones you do give with confidence — can be trusted, precisely because you distinguish them from your guesses.

The honest statement isn't "I can't do this." It's "I can't estimate this reliably until I find out X." That's actionable. It names the specific thing that needs investigation. It sets up the next move: the spike, which is what rung 4 covers. But you can't spike something you haven't named.

The professional courage is to make the uncertainty visible rather than papering over it with a number, knowing that the short-term discomfort of saying "I don't know" is far smaller than the long-term damage of a plan built on invented numbers.

---

## The Workflow (copy this)

This is the process for moving through a task list after decomposition and finding the questions hiding as tasks.

**Step 1: Take the decomposed task list from rung 2.**
You should already have a list of tasks broken down small enough to picture. If your tasks are still large vague blobs, go back and decompose further. The granularity matters — a task like "handle errors" hides questions that a task like "return a 422 with a structured error body when the email field is missing" doesn't.

**Step 2: For each task, ask the picturing question.**
Read the task aloud (or in your head) and then ask: "Could I start this right now, without any additional investigation, and feel confident I'd finish within any number I'm about to write down?" This isn't asking whether you could physically start typing. It's asking whether your mental model of the work is complete enough to bound the effort.

**Step 3: Apply the dependency scan.**
Even if the task itself is clear, check: does it depend on a third party, an unfamiliar system, another team, or anything not yet defined? If yes, add a flag regardless of how clear the core work feels.

**Step 4: Assign a tag: K (knowable) or U (uncertain).**
K means: I have enough information to estimate this honestly. U means: I'd be guessing at something fundamental — the shape of the work, the requirements, or the behavior of a dependency.

**Step 5: For every U task, write one specific sentence naming the open question.**
Not "it's complicated" or "it depends on the API." Name the actual thing you don't know: "I don't know whether their sandbox environment requires approved credentials, or whether test credentials are self-serve." "I don't know if the client means just CRUD management or if they also want role-based permissions." "I've never set up an S3 event trigger before and don't know the IAM permission model."

**Step 6: For K tasks, write a rough time estimate.**
Because these are knowable, you have a foundation for estimation. You can write a number — ideally a range (covered in rung 5), but even a rough point estimate is valid here because it's grounded in real knowledge.

**Step 7: Leave U tasks without a time estimate.**
Write "TBD — pending investigation" or a similar phrase. Do not assign a number. The number will come after the spike (rung 4). A blank cell is more honest than a fabricated one.

**Step 8: Count and review.**
Look at how many U tasks you have. If more than a third of your list is uncertain, the project needs significant investigation before any schedule commitment is meaningful. This isn't a failure of decomposition — it's the list telling you true things about your current state of knowledge.

The tag-and-note pattern from steps 4–7 is small enough to hold as a type:

```typescript
type TaskAnnotation = {
  task: string;
  tag: "K" | "U";
  note: string;       // reason for U; brief rationale for K
  estimate?: string;  // present only when tag is "K"
};
```
*A knowable task always carries an estimate; an uncertain one never does — the shape enforces the discipline.*

---

## Produce the Artifact

The output of this lesson is an annotated task list. Below is a template you can copy directly. The example feature is "add file attachments to the messaging feature."

```
Feature: File Attachments in Messaging
Annotated Task List — Knowns vs. Unknowns

Legend:
  [K] = Knowable — I have enough information to estimate
  [U] = Uncertain — I'd be inventing a number; investigation needed first

------------------------------------------------------------------
TASK                                          | TAG | NOTE
------------------------------------------------------------------
Add "attach file" button to message composer  | [K] | Standard UI component, clear design spec
Validate file size and type client-side       | [K] | Requirements defined: max 10MB, images + PDF
Wire upload to existing file service          | [K] | I've used this service before; API is familiar
Display attachment thumbnail in message thread| [K] | Similar to existing image rendering
Show upload progress bar                      | [K] | Have done this pattern with XHR; knowable
------------------------------------------------------------------
Store attachments in object storage           | [U] | We've never used S3 directly from this service;
                                              |     | I don't know if uploads are server-side or
                                              |     | client-side presigned URLs, or what IAM
                                              |     | setup is required.
------------------------------------------------------------------
Set retention / expiry policy on stored files | [U] | Policy not defined by product; don't know if
                                              |     | we're deleting attachments when messages are
                                              |     | deleted, or retaining indefinitely.
------------------------------------------------------------------
Scan uploads for malware                      | [U] | No one mentioned this but it seems like a
                                              |     | requirement for any user-uploaded content;
                                              |     | don't know if we have a scanning service
                                              |     | already or need to procure one.
------------------------------------------------------------------
Handle attachments in mobile push notifications| [U] | Don't know if our push notification provider
                                              |     | supports rich media previews, or what the
                                              |     | size/format constraints are.
------------------------------------------------------------------

SUMMARY:
  K tasks: 5  (can estimate now)
  U tasks: 4  (need investigation before estimating)

  The S3 setup and malware scanning are blockers to a credible schedule.
  The retention policy question needs a product decision, not just investigation.
  Recommending spikes on S3 setup and push notification rich media before
  committing to any ship date.
```

This template is intentionally plain. The point is not the formatting — it's the discipline of making every uncertain item explicit, and writing the specific open question rather than leaving a vague flag.

---

## Pitfalls

**Pitfall 1: Inventing numbers to look competent.**
The tell: you feel social pressure to fill in every cell, so you type a number for uncertain tasks anyway, while quietly knowing it's a guess. The number is usually optimistic because optimistic guesses feel less embarrassing than pessimistic ones.
Fix: Recognize that an invented number isn't neutral — it actively harms the plan. It will be used in a schedule. That schedule will be communicated to stakeholders. When the number is wrong, everyone who depended on it loses trust in you. An honest "TBD — needs investigation" is a better professional move than a fabricated estimate.

**Pitfall 2: Treating uncertain as merely big.**
The tell: you look at "integrate with the payments provider" and think "that's a big task, I'll give it a week." You've assigned size but not acknowledged uncertainty. The problem isn't that you don't know how long it takes — it's that you don't yet know what the work even involves.
Fix: Separate the question of size from the question of knowability. Some things are big and knowable (a major refactor in a codebase you know well). Some things are small and uncertain (a one-line config change that triggers an OAuth flow you've never debugged). Uncertain means the shape of the work is unclear, not just that it's large.

**Pitfall 3: Hidden assumptions turning uncertain work into "knowable."**
The tell: you tag a task K because you've assumed away the uncertainty. "Integrate with their API — K, it's a REST API, straightforward." But the assumption is that it's a well-designed REST API with good documentation, a working sandbox, and no unusual auth requirements. Any of those assumptions could be wrong.
Fix: When you're about to tag something K, ask: "Am I tagging this K because I actually know, or because I'm assuming something that I haven't verified?" If you're assuming, write the assumption down explicitly. An unexamined assumption is a known-unknown pretending to be a known-known.

**Pitfall 4: Ignoring the integration seam.**
The tell: both sides of an integration look straightforward in isolation, so you tag them both K. "Our side of the webhook handler — K. Their side sends the event — K." But the integration itself — the moment where two systems that were built independently need to agree on a data format, a timing assumption, and an error handling contract — is often where the real work lives.
Fix: Explicitly add "wire up the integration between X and Y" as its own task and evaluate it separately. Integration tasks almost always deserve a U until you've verified the contract between both sides.

**Pitfall 5: Anchoring on the optimistic interpretation of a vague task.**
The tell: the requirement says "admin user management" and you immediately picture the simple version — a list page with names and a delete button. Your estimate is for that version. But you haven't confirmed that's what the stakeholder means.
Fix: Before tagging a task K, state out loud (or in writing) what you're assuming "done" means. If there are multiple reasonable interpretations, the task is uncertain until the requirement is clarified. Scope ambiguity is uncertainty just as much as technical ambiguity is.

**Pitfall 6: Skipping the unknown-unknown scan.**
The tell: you've dutifully identified the obvious questions but you haven't paused to ask "what haven't I thought to ask?" Every feature has implicit requirements — security, observability, error states, edge cases — that often don't appear in the initial task list.
Fix: For each uncertain task, spend sixty seconds asking: "What would I discover three days into this that would make me say 'oh, I didn't know that was part of this'?" Common culprits: auth/permissions requirements, rate limits on external services, schema migrations, downstream consumers of data you're changing, and rollback complexity.

---

## Terms Used

- **Known-unknown**: A specific gap in your knowledge that you're aware of. You know that you don't know it, which means you can go investigate it. "I don't know what their webhook payload format looks like" is a known-unknown.

- **Unknown-unknown**: A gap in your knowledge that you haven't noticed yet. You don't know that you don't know it. Unknown-unknowns can't be catalogued in advance, but you can reduce their population by doing investigation before committing. They're the boulders hidden around the first bend on the unconfirmed trail.

- **Knowable work**: Work where the shape of the task is clear even if the execution takes effort. You could narrate the steps, you've done similar work before, and any uncertainty is about duration, not direction.

- **Uncertain work**: Work where the shape of the task is unclear. You'd be guessing not just at how long it takes but at what it involves. Any estimate you produce is an invented number, not a forecast.

- **Spike**: A fixed-time investigation whose sole deliverable is a better estimate (or a technical decision). Covered in rung 4. The output of naming an unknown is the decision to spike it.

- **Decomposition**: The process of breaking a large feature or task into pieces small enough to reason about individually. Covered in rung 2. Unknowns become visible only after decomposition — they hide inside large vague tasks.

- **Integration glue**: The work required to make two independently-built systems communicate — handling data format differences, error contracts, auth flows, and timing assumptions. Often underestimated because each side looks simple in isolation.

- **Point estimate**: A single number given as an estimate ("three days"). Does not express the range of possible outcomes. Covered more in rung 5.

- **Optimism bias**: The tendency to underestimate how long things will take and overestimate how smoothly they'll go. Uncertain tasks get hit especially hard because the estimator's mental model defaults to the best-case interpretation of an unconfirmed path.

- **Forecast**: A statement about a future outcome based on current knowledge, with an implied acknowledgment that the knowledge might be incomplete. Distinct from a commitment, which is a promise. Named unknowns are honest acknowledgments of forecast limitations.

- **Scope cut**: Reducing what gets built to hit a deadline. When an uncertain task resolves into something larger than expected, scope cut is often the tool used to protect the date. Naming the unknowns early gives you the option to scope-cut deliberately rather than accidentally.

- **Can-I-picture-the-steps test**: An informal check for whether a task is knowable. If you can narrate the steps clearly in your head, the task is probably knowable. If you find yourself saying "I'd have to figure out how to..." it's probably uncertain.

- **Happy path**: The scenario where everything works as expected — the API is well-documented, the credentials work, the data is clean. Estimates anchored to the happy path systematically undercount work because the unhappy paths are where the real time goes.

- **Unhappy path**: The scenarios where something goes wrong or behaves unexpectedly. Error handling, edge cases, retry logic, and the "oh, that's not what I expected" debugging sessions all live here.

---

## Going Deeper

**Read:**
- Daniel Kahneman's distinction between "System 1" and "System 2" thinking is useful here: the snap estimate ("two days") comes from pattern-matching that's often wrong when the situation is less familiar than it looks. Named unknowns are an invitation to engage System 2 before committing.
- The concept of "unknown-unknowns" has a long lineage in risk management literature. Searching for "Rumsfeld matrix" or "known knowns" will give you the canonical framing if you want to read more.

**Practice:**
- Take any task list you've estimated recently and go back through it with fresh eyes. For each item, ask: "Was this actually knowable when I estimated it, or was I assuming?" Specifically look for integration tasks and tasks involving technology you used for the first time on that project.
- Next time someone asks you to estimate something, narrate your knowns and unknowns out loud before giving any numbers. Notice the reaction. Most engineers and managers respond well to explicit calibration — it builds more trust than confident-sounding invented numbers.
- Keep a short log of tasks you estimated with high confidence that later surprised you. Over time, patterns will emerge: you probably have a category of work that consistently turns out to be more uncertain than it looked. This is calibration data, and it's the raw material for rung 9.

**Bridge to Rung 4 — Time-Box the Unknowns as Spikes:**
Naming an unknown is not the end of the story. The reason you name it is so you can do something about it. "I don't know how their webhook system works" is a named unknown. Staring at it doesn't make it smaller. What makes it smaller is going to find out — reading the documentation, building a minimal proof-of-concept against their sandbox, or having a thirty-minute call with their developer support. That investigation is what rung 4 calls a spike: a fixed-budget, time-boxed piece of work whose sole deliverable is a better estimate. The key discipline is that a spike has an explicit budget and an explicit output. It isn't "I'll look into it." It's "I will spend half a day and at the end I will produce either an estimate or a decision about whether this work is feasible." Rung 4 teaches you how to design and run that investigation so it doesn't itself become an open-ended unknown.
