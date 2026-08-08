# L10 — Building the Engineering Culture You Want

> **The norms that persist when you're not in the room**: culture is not a values document or an all-hands slide — it is the specific behaviors your team defaults to when no one is watching, and those behaviors are yours to shape deliberately or to abdicate to chance.

**Tier:** Master  ·  **Lesson handle:** A one-page team culture document — three to five behaviors that define how this team works at its best, one example of each in action, how you reinforce them, and what you do when they're violated.

---

## Intuition

Two engineering teams at similar-stage companies. Both have strong engineers, similar stacks, similar pressure.

On the first team: code review is a ritual. Comments are specific, educational, and generous. When something goes wrong, the first response is curiosity about the system, not blame toward a person. Junior engineers ask questions in public because they've seen that questions are welcomed. The senior engineers review each other's architectural decisions with genuine challenge, not deference. When someone does great work, three people name it specifically before the end of the day.

On the second team: code review is a formality. "LGTM" is the default. Incidents get post-mortems that conclude with blame. Junior engineers stay quiet in meetings because they've seen what happens when they're wrong. Senior engineers protect their domains. Positive feedback is vague and rare.

Both teams have similar engineers. The difference is culture — the accumulated set of defaults that shape how everyone behaves, every day, without anyone making a deliberate choice in the moment.

Culture is built by managers and corroded by neglect. It doesn't emerge from mission statements. It emerges from what behavior gets rewarded, what gets ignored, and what gets addressed.

---

## What's Actually Happening

### What culture actually is

Culture is the set of shared defaults that govern behavior without requiring explicit decision-making in each moment. When an incident happens, the cultural default determines whether the first conversation is about blame or about the system. When a junior engineer has a question, the cultural default determines whether they ask it publicly or hide it. When a code review reveals a significant design problem, the cultural default determines whether the reviewer says so clearly or writes "might be worth considering X?"

These defaults are not written anywhere. They're learned through observation: what happens when someone violates a norm, what gets praised in public, what the senior engineers model, what the manager does when a value is tested. Every day you behave as a manager, you are contributing to the cultural defaults your team will internalize.

The practical implication: you cannot set culture by decree. You set it by example and by response — by what you do and what you respond to consistently, over time. A single example, contrary to the stated value, that goes unaddressed recalibrates the culture more effectively than ten statements of the value that wasn't violated.

### The behaviors, not the values

Culture fails when it's defined at the level of values ("we value quality") rather than behaviors ("we do not merge PRs without test coverage for new paths; when a PR arrives without tests, we decline it and explain why"). Values are too abstract to teach, too abstract to enforce, and too abstract to hire against.

Behaviors are specific, observable, and learnable. They can be modeled, taught, recognized when present, and corrected when absent. Three to five specific behaviors are more useful than a list of ten values.

Examples of culture at the behavioral level:

**Code quality**: "We write a test for every new behavior we introduce. If a PR lands without tests for new code paths, it doesn't get merged — not because we're rigid, but because we've learned what happens when we let it slide."

**Feedback**: "We give specific, behavioral feedback to each other as peers, in code review and in person. Vague positives ('nice work') are fine, but vague negatives ('this feels off') get a follow-up question: what specifically?"

**Psychological safety**: "Questions are welcomed publicly, including from junior engineers. If someone asks a 'basic' question in #engineering-general, the first response is an answer, not a redirect to documentation. The implicit signal is that asking is always okay."

**Ownership**: "When something breaks in your domain, you own the diagnosis and the fix, including cross-team coordination. You don't wait to be asked; you surface it immediately and drive it to resolution."

**Learning from failure**: "We write a post-mortem for every significant incident, and the post-mortem template does not have a 'who caused this' field. We're looking for the system failure, not the human failure."

### How culture is built: the three mechanisms

**Modeling**: What you do, consistently, is the primary input to culture. If you give specific feedback, the team learns that specific feedback is the norm. If you ask in a retro "what should we have caught earlier?" rather than "who was responsible?", the team learns how incident review works. You are watched more carefully than you know. Every behavior you repeat becomes evidence of what the culture is.

**Reinforcement**: What you recognize — specifically and in public — tells the team what the culture values. "In Thursday's incident, Alex surfaced the bug to the whole team immediately, even though it was in his code. That's exactly the kind of ownership we want — the faster we all know, the faster we fix it." That single public recognition teaches more about the desired culture than a page of values.

**Correction**: What you address when it's violated is as important as what you recognize when it's present. A value that's only stated but never enforced when violated is not a value — it's a preference. The same week a cultural norm is violated and not addressed is the week the culture shifts. Corrections don't have to be public or dramatic. "I noticed the post-mortem on the outage had a lot of blame language. That's not how we want to do these — let me show you what the template should look like" is a correction.

### Culture and hiring

The most powerful lever on culture is hiring — because every person who joins either reinforces the existing culture or begins to erode it. A single hire who consistently dismisses the feedback culture, who treats code review as a bureaucratic step, or who blames others for system failures does more damage to the culture than most managers want to confront. And the longer you wait to address it, the more that person's behavior has been observed and implicitly normalized.

Hiring for culture means:
- Being explicit about the specific behaviors you're hiring for, not just the technical skills.
- Interviewing for evidence of those behaviors, not just stated commitment to them. "Tell me about a time you received critical feedback you disagreed with" is more useful than "how do you feel about receiving feedback?"
- Being willing to decline a technically strong candidate who is a culture risk. A high-performing team that becomes a toxic team does not recover quickly.

### Culture after the founding team

At an early-stage company, culture is often built informally by the founding team. It's transmitted by proximity — everyone is in the same room (or the same Slack), the founders set the tone by example, and the team is small enough that deviations are immediately visible.

As the team grows, this informal mechanism breaks. New engineers can't learn culture by proximity when there are thirty people and four sub-teams. The culture must be made explicit — documented, taught, and deliberately transmitted during onboarding. And the manager has to be more intentional about modeling and reinforcement, because the physical proximity that was the informal transmission mechanism is gone.

The growth inflection point for culture is usually around ten to fifteen engineers. Below that threshold, informal transmission mostly works. Above it, culture starts to drift toward the defaults of whoever is newest, loudest, or most senior — not toward the intentional defaults the founders built.

### Culture maintenance and evolution

Cultures that don't evolve calcify. The specific behaviors that defined a three-person team may be the wrong behaviors for a thirty-person team. The feedback norms that worked when everyone was a senior engineer may not work when you're onboarding large numbers of juniors. The post-mortem process that fit a monolith may not fit a microservices architecture.

A healthy culture is self-reflective. It asks, periodically: are our norms still the right norms for the team we are now? Do the behaviors we reinforce still produce the outcomes we want? What would we change if we were starting over?

This is different from abandoning culture under pressure. "The sprint is tight, let's skip code review this week" is a culture violation disguised as pragmatism. "We've grown to twenty engineers and the code review norms that worked at five aren't scaling" is a legitimate cultural evolution conversation.

---

## The Workflow (copy this)

**Step 1: Name three to five specific behaviors you want this team to default to.**
Not values — behaviors. Observable, specific, teachable. "We default to X" form. What does this team do at its best, in concrete terms?

**Step 2: For each behavior, name one example that happened recently.**
A real example from the team. If you can't name one, the behavior isn't in the culture yet — it's only in the aspiration. Start modeling it yourself.

**Step 3: Identify how you currently reinforce each behavior.**
Do you recognize it in public when it happens? Do you model it consistently? If not, it is not being reinforced and will not persist.

**Step 4: Identify what you do when each behavior is violated.**
If the answer is "nothing" or "I note it privately," the behavior is not enforced. Name the correction you'll make the next time you see the violation.

**Step 5: Share the document with the team.**
Not as a decree — as a conversation. "Here's what I think we're at our best at. Does this match what you see? What am I missing? What would you add?"

**Step 6: Revisit quarterly.**
As the team grows and the work changes, the behaviors may need to evolve. The quarterly revisit is the mechanism for intentional evolution rather than accidental drift.

---

## Produce the Artifact

The handle for this lesson is a **team culture document**.

```markdown
## Team Culture — [Team Name]
**Last updated:** [Date]
**Version:** [Number — track evolution]

### The behaviors that define us at our best

**1. [Behavior name]**
What it looks like: [Specific, observable description]
A recent example: [Real example from the team]
How we reinforce it: [Recognition, modeling, ritual]
What we do when it's violated: [Specific, proportionate response]

**2. [Behavior name]**
[Same structure]

**3. [Behavior name]**
[Same structure]

**4. [Behavior name]** *(optional)*
[Same structure]

**5. [Behavior name]** *(optional)*
[Same structure]

---

### What we're working on
[Behaviors we aspire to but haven't built yet. Honest about the gap.]

### What we've decided we're not
[Explicit things this team is not — "we are not a team that works nights and weekends by default"; "we are not a team that ships without tests under deadline pressure"]
```

Keep it to one page. If it doesn't fit on one page, it won't be read.

---

## Pitfalls

**Pitfall 1: Defining culture with values, not behaviors**

The tell: the culture document says "we value quality, trust, and ownership." These are not culture — every company says this. They're aspirations without a behavioral anchor.

Fix: for each value, ask: what do we actually do that demonstrates this? That's the culture. Write that down instead.

---

**Pitfall 2: Allowing violations to go unaddressed "just this once"**

The tell: the code review norm was violated because it was a hot sprint. You let it go. The next sprint, it happens again. By sprint four, the norm is gone.

Fix: the first violation sets the expectation for whether the norm will be enforced. Address it same-week, proportionately. Not a formal conversation — a direct, clear note. "Hey, I noticed the auth PR went in without tests. We don't do that. Let's talk about adding them or rolling it back." One sentence is often enough.

---

**Pitfall 3: Building a culture that works only when you're present**

The tell: the team behaves one way when you're in the room and another way when you're not. The culture is compliance-based, not internalized.

Fix: culture that depends on surveillance is not culture — it's management theater. Build behaviors that the team holds each other to: peer code review standards, peer feedback norms, peer ownership of incidents. When the team enforces the culture with each other, you know it's real.

---

**Pitfall 4: Letting hiring slide on culture fit under headcount pressure**

The tell: you need an engineer and you have a candidate who is technically strong but your gut says they're going to be a culture problem. You hire them anyway because the sprint won't wait.

Fix: a culture-corrosive hire takes months or years to address and often more than one strong engineer leaves as a result. The cost of waiting for the right hire is almost always lower than the cost of the wrong hire. If you can't hold the line when understaffed, the culture bar wasn't actually the bar.

---

**Pitfall 5: Freezing culture when the team has evolved**

The tell: the norms were set when the team was five engineers and everyone was senior. Now there are twenty engineers and four are junior. The norms haven't changed and they're not serving the current team.

Fix: run the quarterly culture review as a real conversation. "Are these still the right norms for who we are now?" Evolving culture on purpose is healthy; having it drift without acknowledgment is not.

---

## Terms Used

- **Culture**: The set of shared behavioral defaults that govern how a team acts without requiring explicit decision-making in each moment. Not stated values — actual defaults.

- **Behavioral norm**: A specific, observable behavior that the team defaults to. The granular unit of culture — more specific than a value, more teachable, more enforceable.

- **Modeling**: Demonstrating the desired behavior yourself, consistently. The most powerful culture-building mechanism available to a manager.

- **Reinforcement**: Recognizing the desired behavior when it occurs — specifically and in public. The second most powerful culture mechanism.

- **Correction**: Addressing a violation of a cultural norm, same-week, proportionately. What makes a norm a norm rather than a preference.

- **Culture transmission**: The process by which new team members learn the cultural defaults — through proximity, onboarding, observation of what is recognized and what is corrected. Formal culture documentation is the explicit version of this.

- **Culture calcification**: When cultural norms that were right for an earlier version of the team persist unchanged as the team evolves, increasingly failing to serve the current context.

---

## Going Deeper

**Read:** Ben Horowitz's *What You Do Is Who You Are* — the most direct treatment of culture as behavioral default rather than stated value. The case studies (from Haitian slave culture to samurai codes to Genghis Khan) are unconventional and stuck.

**Read:** Patrick Lencioni's *The Advantage* — the organizational health model applied at team and company level.

**Read:** Kim Scott's *Radical Candor* — the chapter on "creating a culture of guidance" applies everything in this lesson to feedback culture specifically.

**Practice:** Find one cultural norm you believe in but haven't explicitly named or reinforced in the last month. Write one sentence defining the behavior. Then look for an opportunity to recognize it publicly this week when you see it happen.

**Bridge: completing the guide**

This is the final lesson. The arc from L01 to L10 moves from the individual identity shift through the structural habits (1:1s, feedback), through the developmental skills (coaching, career growth, performance management, mentoring, delegation), and finally to the system-level work (team health, culture). None of these stand alone — culture is the upstream cause of team health; team health is the context in which feedback, coaching, and delegation either work or don't; feedback only lands if the relationship built in 1:1s makes it safe. The guide is a whole. Return to the rubric every six months and find the next rung.
