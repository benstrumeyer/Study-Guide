# Lesson 2 — Read a User's Goal, Task, and Mental Model

> **The export button that wasn't**: Every feature request is a user describing the pain they feel, not the fix they need — your job is to read past the proposed solution to the real goal underneath.

**Tier:** Beginner  ·  **Lesson handle:** A feature request rewritten as its underlying goal, the concrete task steps, one mental-model mismatch, and the vague audience restated as one specific person-in-a-moment.

---

## Intuition

Imagine a traveler trying to get from one city to another. They have a **destination** — the city they want to reach, their reason for the whole trip. They have a **route** — the specific turns, roads, and stops they plan to take. And they have a **map in their head** — their mental picture of how the road system is laid out, which highways connect where, how long each leg takes.

Those three things are completely separable, and that separation is where almost everything interesting in UX happens.

The destination is the **goal**: what the user ultimately wants to achieve in the world. "Visit my sister." "Close this deal." "Not lose this patient's records." It's the reason the user opened the software at all. Goals are durable. They persist across sessions, across devices, across whatever tool the user happens to be using today.

The route is the **task**: the sequence of concrete steps the user takes inside your system to move toward that goal. "Click Reports, filter by date range, export to CSV, open in Excel, copy the column, paste into the email." Tasks are fragile. They depend on your specific interface. Change the navigation and the route changes, even though the destination is identical.

The map in their head is the **mental model**: the user's working theory of how the system operates — what happens when they click save, where deleted things go, whether "archive" and "delete" are different actions or the same one. Mental models are neither right nor wrong. They are more or less aligned with how the system actually works, and every gap between the user's model and the system's actual behavior is a future moment of confusion, hesitation, or error.

The traveler can have a perfectly clear destination, a sensible route, and still get badly lost — because their map says the highway goes north when it actually goes east. That's a mental-model mismatch. It's not stupidity. It's a gap between what they expected and what is real.

This lesson teaches you to read all three — goal, task, mental model — every time you receive a feature request, a bug report, or a complaint. Once you can do that, you stop building the thing people said they wanted and start building the thing that actually solves their problem.

---

## What's actually happening

### Goal, task, and mental model are three different objects

They feel like one thing — "what the user wants" — but they're not.

**The goal** is the outcome the user wants to exist in the world when they're done. Goals almost never mention software. "I need my team to know their assignments before the week starts." "I need to prove to my manager that my project is on track." "I need to not make a mistake that harms someone." Goals are expressed in the language of the user's life, not the language of your product.

**The task** is the sequence of actions the user takes inside your product to move toward the goal. Tasks are expressed in the language of your interface: clicking, typing, navigating, uploading. "Go to the Schedule tab, click New Shift, select the employee from the dropdown, set start and end time, click Save." Tasks are what you observe when you watch someone use software. Goals are what you infer by asking why.

**The mental model** is the user's internal theory of the system: what the pieces are, how they relate, and what will happen if they do X. Mental models are built from prior experience — other software that looked similar, an analogy someone gave them, what worked last time, what the label suggested. The mental model determines which actions the user reaches for and what they expect to see after each one.

These three things interact in predictable ways:

- A user with a clear goal but an incomplete mental model will attempt tasks that make no sense from the outside. They're not confused about what they want; they're confused about how to get there.
- A user with a good mental model but a vague goal will complete tasks efficiently that don't actually help them. They know how to use the tool; they're applying it to the wrong problem.
- Two users with the same goal but different mental models will take completely different paths through the same interface — and be confused by completely different things.

### A concrete example: scheduling software

Suppose your product is a scheduling tool for a small medical clinic. A user's **goal** is: "Make sure my staff knows who covers which patients on Tuesday without me having to repeat myself four times."

Their **task** might be: open the schedule view, click Tuesday, create four shift entries, assign each to a person, and click Publish.

Their **mental model** might include beliefs like: "When I click Save on a shift, my staff can see it immediately." That may or may not be true. If your system actually queues changes in a draft state until the user explicitly publishes, there's a mismatch — the user's model says "Save = visible to staff" and the system's behavior says "Save = local draft." The user will click Save, tell their staff to check their schedules, and everyone will see last week's version. Nobody made a mistake. The interface had a gap between the user's model and the system model.

```json
// What the user believes "Save" produced
{ "status": "visible_to_team", "lastSavedAt": "2026-08-07T14:02:00Z" }

// What the system actually stored
{ "status": "draft", "visible_to_team": false, "publishedAt": null }
```
*The same save action, described two ways — the user's mental model versus the system's actual state.*

Now flip it. "Delete" is another example that reliably causes confusion. A user's mental model of delete is shaped by every prior experience: email trash that recovers, file system recycle bins, games that ask "are you sure?", databases that have "soft delete" meaning archive. If your system permanently and immediately destroys data on delete, but the user's mental model says delete means "put it somewhere recoverable," you have a gap. The feature works exactly as engineered. The user still loses data they meant to keep. That is a design problem, not a user problem.

### Mental models are not right or wrong — they exist on a spectrum of alignment

This is important enough to say explicitly, because the natural human response when a user's mental model is wrong is to dismiss it: "They just don't understand how it works." That response is useless. You cannot educate your way out of a mental-model mismatch at scale. You will not always be there to explain. You have to design for the model the user actually arrives with, not the model you wish they had.

The spectrum runs from "completely misaligned" (the user's theory of the system predicts the opposite of what the system does) to "perfectly aligned" (the user's theory matches system behavior in every case they'll encounter). Most real users are somewhere in the middle. They've built a model that works well enough for their common paths and fails them on edge cases.

Your job isn't to make the user's mental model correct. Your job is to design a system whose behavior is predictable from the mental models users are likely to bring — which means learning what those models are before you build.

### Feature requests are clues, not specifications

Here is one of the most practically useful truths in all of UX: **users describe problems in the vocabulary of solutions**.

When a user says "we need an export button," they are not delivering a specification. They are describing their pain in the only technical vocabulary available to them. "Export button" is the nearest thing they can name that sounds like it would help. The actual problem might be any of these:

- They are copying the same data into another tool forty times a month and want that to stop.
- They need to share a view of the data with someone who doesn't have system access.
- They don't trust the system's numbers and want to verify them against their own spreadsheet.
- Their manager requires a specific report format that the system doesn't produce.
- They made a mistake and want a backup before something changes.

Each of those underlying goals implies a completely different best solution. If you build a CSV export for the first person, it helps. If you build it for the fourth person, they'll export the data and immediately spend two hours reformatting it, which was most of the pain — you just moved it downstream. If you build it for the fifth person and they're the only person asking, the real solution might be undo history.

The request is a clue. Your job when you receive a feature request is not to evaluate whether to build it. Your first job is to ask: "What goal is this person trying to reach? What task are they currently doing that's painful? What does their mental model of this problem look like?"

Then you design for the goal, not the request.

### Why designing for a demographic fails

"We're building this for doctors."

That sentence contains less information than it feels like it does. Doctors are a wildly diverse population in terms of context, urgency, technical fluency, and what they're trying to accomplish in a given moment. A hospitalist rounding at 6am on thirty patients has completely different goals, tasks, and mental models than a dermatologist doing a leisurely chart review in their private practice at 2pm on a Tuesday. They are both "doctors." They will use the same software completely differently.

The unit that actually gives you design-relevant information is not a demographic. It's a **person in a specific moment** — one human being, with a specific goal, in a specific context, with a specific history with your product or something like it.

"Doctors" tells you almost nothing about what to design.

"Mia, a clinic admin at a high-volume community health center, at 11pm, trying to reconcile the next day's patient schedule after two providers called out sick, on a laptop with a cracked trackpad and a browser with eleven tabs open" — that tells you an enormous amount. It tells you that Mia needs to move fast and can't afford confusion. It tells you that error states need to be immediately visible and recoverable. It tells you that complex modal interactions are going to be painful with a damaged input device. It tells you that cognitive load matters because she's already managing seven things in her head.

This is the **person-in-a-moment** frame. You are not designing for a job title. You are designing for a specific human, in a specific context, trying to accomplish a specific goal. The specificity isn't limiting — it's generative. Once you can see Mia clearly, you can design for her, test whether your design works for her, and then ask whether other people in her situation would have the same needs.

Vague audience definitions produce vague designs that serve everyone poorly. Specific person-in-a-moment descriptions produce designs you can actually evaluate.

### The workaround tells you where the real pain is

There's a particular kind of evidence that's worth paying attention to: the workaround. A workaround is what a user does when the tool can't do what they need, so they bend their behavior to compensate. They copy from the app into a spreadsheet. They take a screenshot of the screen and email it instead of using the share feature. They create a fake record with a dummy name to hold a slot they can't officially reserve yet. They maintain a second list in a notebook because the app's search is unreliable.

Workarounds are gold. They tell you that the user has a real, urgent need that the current design isn't meeting — urgent enough that they invented a workaround rather than giving up or complaining. The workaround itself tells you a lot about what the underlying goal is, because the user is using whatever adjacent tool most closely matches the shape of what they're trying to do.

The mistake is to design for the workaround. If users are exporting to a spreadsheet to do calculations, the right solution might not be "build calculations into the export" — it might be "build calculations into the app, at the point where they need them." The workaround shows you the gap; it doesn't tell you how to fill it.

---

## The workflow (copy this)

This is a five-step read you can do any time you receive a feature request, a user complaint, a bug report, or a brief from a product manager. It takes about ten minutes the first time and becomes automatic.

**Step 1: Write down the literal request.**

Capture the exact words the user or stakeholder used. Don't paraphrase yet. "We need an export button on the Shifts screen." "Add a bulk edit mode." "The delete function is broken." Write it verbatim.

**Step 2: Ask "What are they trying to do?" and write the goal.**

Translate the request from the vocabulary of solutions to the vocabulary of outcomes. What does this person want to be true in the world when they're done? If you can't answer this confidently from the request alone, write your best guess and mark it as a guess. "Goal (guessed): They want to get shift data into their payroll system without re-entering it manually."

Write the goal in the user's language, not yours. "Avoid duplicating data entry" is better than "reduce system redundancy." If the goal mentions your product, you haven't gone far enough upstream.

**Step 3: Map the task steps as they exist today.**

Write out the sequence of actions the user currently takes to accomplish this goal — with your system as it is, or without your system if it doesn't exist yet. Be concrete. "Open app. Go to Reports. Filter by week. Click Export. Open email. Attach file. Send to payroll." Include every step, including the ones that happen outside your product. The steps outside your product are often where the most pain is.

Mark which steps are the ones they're complaining about, if that's obvious. If it isn't obvious, that's a signal you need more information.

**Step 4: Predict the mental-model mismatch.**

Ask: "What does this user probably believe about how the system works in this area?" Then ask: "What does the system actually do?" The gap between those two answers is the mismatch.

For a feature that doesn't exist yet: what will users assume the new feature does, based on their experience with other software? For a feature that exists but is confusing: what are users probably expecting that they're not getting?

You are making a prediction here, not a certainty. Write it down. "Predicted mismatch: Users probably expect Export to give them a file immediately; our system actually emails it, which may take up to five minutes. Users will think it's broken."

**Step 5: Name the specific person in a specific moment.**

Replace your demographic description with one concrete scenario. You are not inventing a fictional person — you are sharpening your existing understanding into a specific enough image to design against.

Format: "[Name], a [role], [context/constraints], trying to [goal]."

"Chen, a night-shift charge nurse at a long-term care facility, trying to reassign three patients' care assignments at the end of a shift because the oncoming nurse called out sick, on a shared workstation where he can't stay logged in for more than five minutes."

This doesn't need to be a full persona. It needs to be specific enough that you could ask "would this design help Chen right now?" and get a real answer.

---

## Produce the artifact

Copy this template for every feature request you receive. Fill in each section. The blank spaces will tell you exactly where your understanding is thin.

```
FEATURE REQUEST REWRITE
=======================

Original request (verbatim):
  "[paste the exact words]"

1. UNDERLYING GOAL
   What the user ultimately wants to be true in the world:
   "[Goal in user's language — no product vocabulary]"
   Confidence: [High / Medium / Low — if Low, flag for research]

2. CURRENT TASK STEPS
   What the user does today to reach this goal (or tries to do):
   Step 1: 
   Step 2: 
   Step 3: 
   Step 4: 
   [add or remove steps]
   
   Painful steps (where they're stuck or complaining):
   - 

3. MENTAL-MODEL MISMATCH
   What the user probably believes the system does:
   "[their model]"
   
   What the system actually does:
   "[system behavior]"
   
   The gap:
   "[what breaks when their model meets the system]"
   
   Confidence: [High / Medium / Low — if Low, flag for research]

4. PERSON-IN-A-MOMENT
   Vague description from the original request:
   "[e.g., 'nurses', 'managers', 'our power users']"
   
   Sharpened to one specific person in context:
   "[Name], a [role], [context and constraints], trying to [goal]."

5. DESIGN IMPLICATION (optional, write after completing 1-4)
   Given this goal, these task steps, this mismatch, and this person:
   The most useful thing we could build is probably:
   "[one sentence — or 'unknown, needs research']"
```

Use this template as a thinking tool, not a form to file away. The act of filling it in will surface what you don't know. The blanks and low-confidence flags are your research agenda.

---

## Pitfalls

**Pitfall 1: Building the literal request**
The tell: Your team spends two weeks building an export button. After launch, the user who requested it uses it twice, then goes back to copying data by hand because the format isn't right for their use case.
Fix: Before any implementation decision, fill out steps 1 and 4 of the artifact template. If you can't write the goal in the user's language without guessing, you don't know enough yet to build anything. The request is a starting point for inquiry, not a specification.

**Pitfall 2: Designing for a demographic**
The tell: The design brief says "for our enterprise users" or "for healthcare professionals" and nobody has written down what that person is specifically trying to do in which context.
Fix: Require a person-in-a-moment statement before any design or scoping conversation. "Who specifically is this for, right now, in what situation?" If the room goes quiet, that's the answer: nobody knows, and guessing is about to produce a mediocre design that doesn't fully serve anyone.

**Pitfall 3: Assuming your mental model is the user's mental model**
The tell: You know exactly how the system works because you built it. So you design the affordances, labels, and feedback based on the system model — what actually happens — rather than what a new user would expect to happen. Everything makes sense to you. Users are confused.
Fix: This is the curse of knowledge, and you cannot think your way out of it by trying harder. The only fix is to watch people who don't know the system use it. Even informal observation — a teammate who hasn't seen this feature, a friend who isn't in tech — will surface mismatches you are constitutionally unable to see from inside your own expertise. At minimum, write down what a user coming from the closest competing product would expect your feature to do.

**Pitfall 4: Confusing the workaround for the need**
The tell: Users are exporting data to spreadsheets every day, so you invest in making the export richer and faster. Adoption of the export improves; user satisfaction scores don't move.
Fix: Ask what they do with the spreadsheet after they export it. The export is a symptom. The goal is whatever they're doing in the spreadsheet. If they're doing calculations, the goal is getting correct numbers fast. If they're formatting a report for their manager, the goal is producing a professional-looking artifact without extra effort. Design for the goal, and the workaround may become unnecessary rather than just smoother.

**Pitfall 5: Ignoring context in the person-in-a-moment**
The tell: Your persona says "Sarah, a nurse practitioner, wants to update patient records quickly." That's a character description, not a person-in-a-moment. There's no context — no time pressure, no device constraint, no competing demands, no reason this moment is hard.
Fix: Add the situation. Where is Sarah? What else is happening? What would make this moment harder or easier? What does failure cost her right now? The context is where design constraints live. A feature that works perfectly when someone is calm and focused at a desk may fail completely when they're standing, interrupted, using one hand, and have thirty seconds.

**Pitfall 6: Treating mental-model gaps as user education problems**
The tell: After users are confused by the save/publish distinction, the team's response is to add tooltip documentation, an onboarding guide, and an email explaining the workflow.
Fix: Documentation is a band-aid on a design problem. If a significant fraction of users expect save to mean "visible immediately," the interface should either make the behavior match that expectation, or make the actual behavior so unmistakably clear (a prominent "draft — not visible to your team" state) that the mismatch is impossible to miss. Design for the model they arrive with; don't make them learn the model you wished they had.

---

## Terms used

- **Goal**: The outcome a user wants to exist in the world — expressed in the language of their life, not the language of your product. Goals are durable across sessions and tools.

- **Task**: The concrete sequence of actions a user takes inside a product to move toward their goal. Tasks are interface-specific and fragile — they change when the interface changes.

- **Mental model**: A user's internal working theory of how a system operates — what happens when they take an action, what the pieces are, how they relate. Mental models are built from prior experience and analogy, and they are neither right nor wrong, only more or less aligned with the system's actual behavior.

- **System model**: The actual behavior of the system as designed and implemented — the ground truth against which mental models are measured. A gap between the mental model and the system model is a mismatch.

- **Person-in-a-moment**: A design frame that replaces a vague demographic description with one specific person, in a specific context, with a specific goal and constraints. The specificity is what makes the frame useful for evaluating design decisions.

- **Workaround**: A behavior a user invents to compensate for something the product can't do. Workarounds are evidence of unmet needs — they reveal what users care about enough to route around, and they point toward the real goal underneath the gap.

- **Feature request**: A user's description of a solution to a pain they feel, expressed in the vocabulary of software features. Feature requests are clues to underlying goals, not specifications. Treating them as specifications produces the literal thing instead of the right thing.

- **Goal vs. task confusion**: The mistake of treating a user's described task steps (route) as if they were the user's goal (destination) — which produces improvements to the wrong path rather than solutions to the real problem.

- **Curse of knowledge**: The cognitive bias that makes it hard for experts to imagine not knowing what they know. In UX, it causes designers and engineers to predict user behavior from the system model rather than the mental model — and to be surprised when users are confused by things that feel obvious.

---

## Going deeper

**Read:**
At rung 2, you are reading goals, tasks, and mental models from the evidence available to you — requests, complaints, watching people use the product. But that evidence is limited. You are inferring, and your inferences are educated guesses.

Rung 3 teaches you to stop inferring and start asking. User interviews — done correctly, without leading questions, probing past the first answer — are how you discover what goals actually are when you can't observe them. The skill you're building here (translating a request into a goal) is the skill you'll need to interpret what you hear in an interview. When a user says "I want a dashboard with all the key metrics," rung 2 tells you that's a feature request, not a goal. Rung 3 teaches you the questions that reveal what "key metrics" means to that specific person, and why.

**Practice:**
Take the last three feature requests your team received — from users, from stakeholders, from internal feedback channels — and run each one through the five-step workflow. Don't filter for interesting ones. Take whatever came in. Fill in the template for each. Count the low-confidence flags. Each flag is a decision your team is currently making by guessing.

Then pick the one with the most low-confidence flags and make a list of the two or three questions that, if answered, would let you fill those blanks with confidence. Those questions are your research agenda. At rung 3, you'll learn how to ask them.

**Bridge to rung 3:**
There is a limit to how far you can get by reading feature requests and inferring goals. At some point you have to talk to users. But talking to users is its own skill, and it goes badly in predictable ways: you accidentally telegraph the answer you want, you ask about what someone would do hypothetically instead of what they actually did, you accept the first answer and miss the real reason underneath. Rung 3 is about structuring a conversation so the user teaches you their goal rather than validating the goal you guessed.
