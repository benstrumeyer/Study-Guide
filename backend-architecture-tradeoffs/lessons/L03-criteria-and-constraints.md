# Surfacing the Real Criteria

> **Criteria first, options second**: Most bad architecture calls are bad requirements in disguise — pin down what actually matters before you touch a whiteboard.

**Tier:** Novice  ·  **Lesson handle:** Write a weighted criteria sheet for a real or sample decision: 5–8 named criteria, each marked hard-constraint or weighted-preference, with the threshold or weight that makes it real, and at least one explicit non-goal.

---

## Intuition

Imagine you are apartment hunting in a new city. You open a spreadsheet, list three apartments, and start comparing them: square footage, commute time, monthly rent, parking situation, natural light. After an hour of debate you pick the one with the best natural light and the shortest commute.

Two weeks after moving in you discover your company requires you to be on-site by 7 AM, and the apartment's parking situation means a 40-minute bus ride. The natural light is gorgeous. You picked the wrong apartment not because you compared poorly, but because you compared the wrong things. You optimized for criteria that felt important instead of criteria that were actually binding.

This is the failure mode that kills architecture decisions. A team spends a week debating whether to use a message queue or a direct HTTP fan-out, eventually picks the queue because it "feels more scalable," and then discovers six months later that their actual bottleneck is a single Postgres table that neither option addresses. The queue was not wrong, exactly. It just answered a question nobody had.

The fix is not better comparison. It is better excavation. Before you compare any two options, you need a written list of what the system must do and what qualities it must have — stated precisely enough that someone could tell, without ambiguity, whether a proposed solution passes or fails.

That written list is called a **criteria sheet**, and producing it is the only thing this lesson is about.

---

## What's actually happening

When an engineer says "it depends," they are acknowledging that the right answer is a function of context. But "it depends" without enumeration is useless. The skill this lesson builds is converting the implicit list in your head into an explicit, ordered, weighted list on paper. Let's name the components precisely.

### Functional requirements vs. quality attributes

A **functional requirement** describes what the system does: "users can upload a video," "the API returns the 100 most-recent orders for a given customer," "the job scheduler fires tasks no more than once." These are behaviors.

A **quality attribute** (sometimes called a non-functional requirement) describes how well the system does it or what properties it must have while doing it: "the API must return in under 200 ms at the 99th percentile," "the system must handle 50,000 concurrent connections," "the data must be durable across a single availability zone failure." These are constraints on the behavior.

Architecture decisions almost never hinge on functional requirements — any reasonable architecture can be made to implement most behaviors. They hinge on quality attributes, because quality attributes rule out whole families of approaches at once. "Latency under 50 ms at p99" eliminates any path that requires a synchronous round-trip to a geographically distant database. "Exactly-once delivery" eliminates any queue implementation that cannot produce idempotent consumers. The quality attributes are the real levers.

### Hard constraints vs. weighted preferences

Not all criteria are equal. Some are **hard constraints**: binary pass/fail lines that eliminate an option outright, regardless of how well it scores elsewhere. Others are **weighted preferences**: dimensions where more is better (or less is worse) and the best option is the one that scores highest across the weighted sum.

The distinction matters because conflating them produces bad decisions. If you treat a regulatory requirement (GDPR data residency: all user data must live in EU regions) as a weighted preference, you might pick an option that scores 9/10 overall but fails compliance. That option is not "almost good enough." It is disqualified. Hard constraints are not negotiable; they do not trade off against other dimensions.

Weighted preferences, by contrast, require you to be explicit about the relative importance of dimensions. "Performance" and "operational simplicity" are both good things. When they conflict — as they often do — you need to have decided in advance which matters more for this particular system at this particular moment.

### Thresholds make criteria real

A criterion without a threshold is not a criterion. "Low latency" is a direction, not a requirement. "p99 response time under 200 ms, measured at the load balancer, under a sustained load of 5,000 requests per second" is a criterion you can test against. "Scalable" is a direction. "Must handle 10x current traffic (from 500 RPS to 5,000 RPS) without a re-architecture, within the current 3-person team's operational budget" is a criterion.

The act of adding thresholds forces two useful conversations:

1. **Where did this number come from?** "200 ms" is a common heuristic because research suggests users notice latency above roughly 100–200 ms in interactive interfaces. But if your system is an overnight batch job, 200 ms is irrelevant. If it is a low-frequency financial settlement system, even 5 seconds might be acceptable. The number needs a source: user research, product requirements, a regulatory mandate, a competitive benchmark, or an explicit engineering judgment call.

2. **Is this number actually binding?** When you say "200 ms" out loud, stakeholders often reply "well, 400 ms is probably fine too." That is important information. A threshold that nobody will actually enforce is a soft preference masquerading as a hard constraint. Get it on record as a preference so you do not over-engineer for it.

### Non-goals are load-bearing

Every criteria sheet must include explicit **non-goals**: things the system is deliberately not trying to achieve. Non-goals do two things. First, they prevent scope creep during evaluation — without them, someone will always propose a requirement that sounds reasonable in isolation but expands the problem. Second, they signal where you are making a deliberate bet that might need to be revisited: "We are not optimizing for multi-region active-active availability in v1. We accept that a regional outage means downtime." That is a real architectural decision, and it needs to be written down, not merely omitted.

### The failure mode: optimizing for a requirement nobody has

The most common way a criteria sheet goes wrong is not missing a real criterion — it is including a phantom one. Phantom requirements usually come from one of three sources:

- **Cargo-culting**: "Netflix uses Kafka, so we need Kafka." The implicit criterion is "must use the same technology as companies we admire," which is not a real criterion.
- **Resume-driven development**: The engineer who will build it is excited about a technology, so the criteria sheet gets shaped, subtly or not, to favor that technology.
- **Premature scale anxiety**: "We might have a million users someday." Maybe. But the p99 latency at 100 users is not the same problem as at one million, and designing for the latter when you have the former is a phantom requirement that will cost you velocity without delivering any real value.

The cure is to ask, for every criterion: "What breaks if we miss this threshold? Who specifically is harmed, and by how much?" If you cannot answer that concretely, the criterion is probably phantom.

---

## The workflow (copy this)

Run this procedure every time you are about to make a meaningful architectural decision. "Meaningful" means: the decision will take more than a week to implement, or would be painful to reverse, or affects more than one team.

**Step 1: Name the decision in one sentence.**

Write down what you are deciding. Not the solution — the question. "Should we use Kafka or direct HTTP fan-out for the order-events pipeline?" "Should the notification service be an independent microservice or a module inside the monolith?" If you cannot write the question in one sentence without conjunctions, you are looking at two decisions, not one. Split them.

**Step 2: List everyone who has a stake in this outcome.**

Walk the stakeholder map: the product team (what user or business outcome depends on this?), the engineering team that will build it (what are their constraints and constraints?), the engineering team that will operate it (what is their on-call load and tooling?), finance (what does this cost?), security or compliance (what mandates apply?), and any downstream teams whose systems integrate with this one. Each stakeholder group has criteria you might not think of from inside engineering.

**Step 3: Conduct short interviews, not surveys.**

Do not send a Google Form asking stakeholders to rank importance on a 1–5 scale. Sit with them for 20 minutes and ask:

- "What does success look like to you, specifically?"
- "What would cause you to say this was the wrong call a year from now?"
- "What is the one thing this system absolutely cannot do, or absolutely must do?"
- "Are there any constraints — budget, compliance, team size, deadline — that are non-negotiable?"

Write down their exact words before translating them into engineering language. The translation often loses nuance. "I need to be able to fix it myself at 2 AM" is different from "the system must have a low operational burden" — the first one implies team skill constraints and tooling preferences that the second does not capture.

**Step 4: Separate what you heard into functional requirements and quality attributes.**

Go through your notes and sort each thing you heard into: behaviors the system must exhibit (functional), or properties the system must have (quality). Do not discard the functional requirements — they are important for scoping — but know that the quality attributes are where the architecture lives.

**Step 5: For each quality attribute, write a threshold.**

Do not allow vague direction words. Replace every instance of:

- "fast" → "p99 latency under X ms at Y RPS, measured at Z"
- "scalable" → "must handle X times current peak without rearchitecting, within Y team-months of work"
- "reliable" → "must achieve X nines of uptime, meaning no more than Y minutes of downtime per Z period; or: must not lose a write once committed"
- "cheap" → "monthly cloud spend must stay under $X at current scale"
- "maintainable" → "a mid-level engineer with no prior context must be able to diagnose and fix a p1 incident in under Y hours using only existing runbooks"

If you cannot write the threshold, that is a signal: either the criterion is phantom (remove it), or you need to do discovery work to find the real number before proceeding.

**Step 6: Classify each criterion as hard constraint or weighted preference.**

Ask: "If a solution fails this, is it automatically disqualified, no matter how well it does on everything else?" If yes: hard constraint. If no: weighted preference.

For weighted preferences, assign a weight (1–5 or a percentage) that reflects how much this criterion matters relative to the others. Be honest. If team size is 3 and everyone is already stretched, operational simplicity might genuinely outweigh raw performance. Write that down.

**Step 7: List explicit non-goals.**

Write down at least two things you are explicitly not trying to achieve in this decision. Common ones:

- "We are not optimizing for multi-region failover in this iteration."
- "We are not trying to support more than X tenants in v1."
- "We are not trying to minimize infrastructure cost below the current budget."
- "We are not trying to pick a technology that will work for the next 10 years — we are picking what will work for the next 18 months."

**Step 8: Get the sheet in front of at least one other engineer and one non-engineer stakeholder.**

The engineer will catch missing technical constraints. The non-engineer will catch where engineering has translated a business requirement into something the business does not actually recognize. Both types of misreadings are common and both are fatal.

**Step 9: Freeze the sheet before you look at options.**

This is the hardest step. Once you start evaluating options, the temptation is to add criteria that favor the option you prefer, or remove criteria that disqualify it. If the sheet changes after you start evaluation, document why — because a stakeholder changed their mind, or because discovery revealed a new constraint — and restart the evaluation. Do not silently reshape the criteria to fit the answer.

---

## Produce the artifact

Below is a worked example and then a blank template.

---

### Worked example: Notification delivery service

**Decision:** Should the notification delivery service (email + push + SMS) be extracted from the monolith into a standalone service, or remain as an embedded module?

**Context:** E-commerce platform, ~200k monthly active users, 3-person backend team, 18-month runway, 2 engineers who have run microservices in production before.

---

**Criteria sheet**

| # | Criterion | Type | Threshold / Weight | Source |
|---|-----------|------|--------------------|--------|
| 1 | Notification delivery latency | Weighted preference | Weight: 3/5. Target: email within 30 s of trigger, push within 5 s, SMS within 10 s at p95. Acceptable degradation to 2× under peak load (e.g. flash sale). | Product — users complain about delayed order confirmations |
| 2 | Operational burden on a 3-person team | Hard constraint | The team cannot add a second on-call rotation. Any extraction must be operable with the existing runbooks and alerting setup. Estimated ops overhead must not exceed 2 hours/week per engineer. | Engineering lead |
| 3 | Blast radius isolation | Weighted preference | Weight: 4/5. A notification failure must not take down the checkout flow. Acceptable: notification failures degrade silently and are retried asynchronously. Unacceptable: a notification bug causes 500s on order creation. | Post-mortem from incident 47, where a SendGrid rate-limit caused checkout failures |
| 4 | Deployment independence | Weighted preference | Weight: 2/5. Nice to have: the notification team (currently 0 dedicated engineers) can deploy changes without a full monolith release. Not blocking: we release the monolith twice a week, so coupling is manageable. | Engineering — future state consideration |
| 5 | Regulatory compliance (CAN-SPAM, GDPR opt-out) | Hard constraint | All unsubscribe signals must propagate to the delivery layer within 24 hours of receipt. Any architecture must preserve a single source of truth for opt-out state. | Legal |
| 6 | Time to implement and stabilize | Hard constraint | Must not consume more than 6 engineer-weeks. We have a product deadline in Q3 that requires engineering capacity. | Product + Engineering lead |
| 7 | Cost | Weighted preference | Weight: 1/5. Monthly infrastructure cost must stay under $500/month for notification infrastructure specifically. Current spend is ~$120/month (SendGrid + nothing else). | Finance |

**Non-goals:**

- We are not trying to build a multi-tenant notification platform that other teams or products could use. This is for this product only.
- We are not trying to achieve notification delivery SLAs stronger than p95 targets above. We are not a mission-critical alert system.
- We are not evaluating whether to change notification providers (SendGrid, Twilio). That is a separate vendor decision.

---

**Reading this sheet:**

Hard constraints 2, 5, and 6 are filters. Any option that violates them is out. An extracted microservice that requires a dedicated on-call rotation fails criterion 2 immediately, regardless of how well it scores on blast radius isolation. An embedded module that cannot enforce opt-out propagation within 24 hours fails criterion 5.

Weighted preferences 1, 3, 4, and 7 are scored. After filtering, you score remaining options on these four dimensions, multiply by weight, sum, and compare. Criterion 3 (blast radius isolation, weight 4) matters twice as much as criterion 4 (deployment independence, weight 2). If two options are equivalent on blast radius and one is better on deployment independence, you take the better one — but not at the cost of blast radius.

The non-goals tell the evaluator what not to add. If someone proposes a criterion like "must support white-labeling for future B2B customers," the non-goals section is the answer: that is explicitly out of scope for this decision.

---

### Blank template

```
## Criteria Sheet

**Decision (one sentence):**


**Context (2–3 sentences: system, team, moment):**


| # | Criterion | Type (HC = Hard Constraint, WP = Weighted Preference) | Threshold (HC) or Weight 1–5 (WP) + Target | Source / Rationale |
|---|-----------|------------------------------------------------------|---------------------------------------------|--------------------|
| 1 |           |                                                      |                                             |                    |
| 2 |           |                                                      |                                             |                    |
| 3 |           |                                                      |                                             |                    |
| 4 |           |                                                      |                                             |                    |
| 5 |           |                                                      |                                             |                    |
| 6 |           |                                                      |                                             |                    |
| 7 |           |                                                      |                                             |                    |
| 8 |           |                                                      |                                             |                    |

**Non-goals (minimum 2):**

-
-
-

**Open questions (criteria where the threshold is a guess and needs a spike or interview to validate):**

-
-
```

Fill in this template before you produce any candidate options. If a cell is empty, that is a gap in your understanding, not an acceptable blank.

---

## Pitfalls

### Pitfall 1: Writing criteria after you have already decided

Symptom: The criteria sheet mysteriously fits exactly one option. Every threshold is calibrated to just barely include the preferred choice and just barely exclude the alternatives.

Fix: Write the criteria sheet before you name any candidate options. If you have already been thinking about options, put them in a separate document and do not look at it until the criteria sheet is frozen and reviewed by someone who has not seen your preferred option.

### Pitfall 2: Using direction words instead of thresholds

Symptom: The sheet contains "fast," "scalable," "reliable," "maintainable," "cheap," or "simple" without a number attached.

Fix: For every direction word, ask: "What is the worst acceptable value of this property?" That number is your threshold. If you genuinely cannot answer, mark the criterion as an open question and assign someone to find the answer before evaluation proceeds.

### Pitfall 3: Missing the actual decision-makers

Symptom: The criteria sheet reflects only engineering concerns. Later, a non-engineer stakeholder blocks the chosen option on a criterion that was never on the sheet (compliance, cost, organizational politics).

Fix: Before you finalize the sheet, explicitly walk it past product, legal/compliance, finance, and whoever owns the team's roadmap. Twenty minutes each. You are not asking them to approve the criteria — you are asking them if you have missed anything that would make them object to the eventual choice.

### Pitfall 4: Too many weighted criteria, all at the same weight

Symptom: The sheet has eight weighted preferences all at weight 3/5, so the scoring is noise. Any option with a slight advantage on any dimension "wins."

Fix: Force differentiation. At least one criterion should be weight 5 (most important) and at least one should be weight 1 (least important, but still on the sheet because it is real). If you cannot rank your preferences, you have not thought hard enough about the actual tradeoffs yet.

### Pitfall 5: Phantom criteria from premature scale anxiety

Symptom: The sheet includes "must support 10 million concurrent users" for a system that currently has 2,000 daily active users and no meaningful growth hypothesis.

Fix: Ask the scale-anxiety question: "What breaks if we miss this threshold, who specifically is harmed, and when does that happen?" If the answer is "well, if we grow a lot, someday..." the criterion is phantom. Replace it with a reversibility criterion instead: "Must not make it catastrophically difficult to scale to 10M users if growth justifies it." That is a real, testable criterion about architectural flexibility, not an ungrounded demand for a system that does not need to exist yet.

### Pitfall 6: No non-goals

Symptom: The criteria sheet has no non-goals section, or it has vague non-goals like "we are not trying to over-engineer this."

Fix: Non-goals must be specific enough to resolve a real argument. "We are not building for multi-tenancy" resolves the argument about whether to add a tenant_id column to every table. "We are not trying to achieve sub-10ms latency" resolves the argument about whether to add an in-process cache. If a non-goal would not resolve any real argument, it is too vague to be useful.

### Pitfall 7: Treating the criteria sheet as permanent

Symptom: The criteria sheet gets written, gets used to pick an option, and is then filed away and never updated. Six months later, the system is re-architected under constraints that were never written down.

Fix: The criteria sheet is a living document for the duration of the decision. Once the decision is made, it gets archived in the ADR (Architecture Decision Record — see L05) as the "why" behind the "what." If circumstances change (new regulatory requirement, the team doubles in size, a product pivot changes the volume projections), the ADR should be revisited and either reaffirmed or superseded.

---

## Terms used

- **Functional requirement**: A behavior the system must exhibit — what it does, not how well it does it. Example: "The system must send an email when an order is placed."

- **Quality attribute** (non-functional requirement): A property the system must have while exhibiting its behaviors. Example: "The email must be sent within 30 seconds of order placement at p95."

- **Hard constraint**: A criterion that is binary pass/fail. An option that fails a hard constraint is disqualified regardless of its score on other dimensions. Example: "All data must reside in EU-West regions (GDPR)."

- **Weighted preference**: A criterion where performance is a spectrum and more is better (or less is worse). Options that pass all hard constraints are ranked by their weighted score across preferences. Example: "Operational simplicity (weight 4/5)."

- **Threshold**: The specific, measurable value that defines the boundary of a criterion. Turns a direction word into something testable. Example: "p99 < 200 ms at 5,000 RPS."

- **Non-goal**: An explicit statement of what the system is deliberately not trying to achieve in this decision. Prevents scope creep and records deliberate bets.

- **Phantom requirement**: A criterion that sounds real but is not backed by an actual user need, business outcome, or constraint. Common sources: cargo-culting, resume-driven development, premature scale anxiety.

- **Criteria sheet**: The written artifact produced by this lesson: a table of 5–8 named criteria, each marked hard-constraint or weighted-preference, with threshold or weight, source, and at least one explicit non-goal.

- **Stakeholder map**: The set of people and groups whose work or outcomes are affected by the decision. Engineering, product, legal/compliance, finance, and downstream teams are common stakeholders missed in architecture exercises.

- **Open question**: A criterion where the threshold is a guess that should be resolved by a spike, interview, or experiment before the evaluation proceeds. Open questions are not a reason to delay the criteria sheet — they are things to track and close.

---

## Going deeper

**Practice:** Take a real decision your team made in the last six months — a database choice, a framework upgrade, a service split. Reconstruct what the criteria sheet would have looked like if you had written one. Then compare it to what actually drove the decision. Are there criteria on your reconstructed sheet that were never explicitly discussed? Are there things that drove the decision that never made it to the sheet? That gap is the cost of skipping this step.

**Read:** The RFC and ADR (Architecture Decision Record) literature gives you formats for capturing the criteria sheet as part of a durable decision record. Michael Nygard's original ADR proposal (freely available online) is worth reading for context. The "Context" section of an ADR is exactly where the criteria sheet lives.

**Next:** L04 — Comparing Options Against Criteria. Once the criteria sheet is frozen, the comparison is almost mechanical: you generate real candidate options, score each one against the hard constraints and weighted preferences, and flag where a score is a guess that needs a cheap experiment to validate. The criteria sheet you built in this lesson is the scoring rubric for that exercise. The quality of the comparison is entirely determined by the quality of the criteria.
