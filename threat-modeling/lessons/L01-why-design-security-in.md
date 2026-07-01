# Why Design Security In

> **The economics are brutal and the window is short**: catching a security flaw at the whiteboard costs a conversation; catching it after a breach costs a breach.

**Tier:** Beginner  ·  **Lesson handle:** A one-page "why" memo for one feature — design-time vs post-incident cost of its worst plausible flaw, the four anchor questions answered at a high level, and plain-English definitions of vulnerability, threat, and risk with an example of each.

---

## Intuition

Picture a structural engineer standing at a building site before a single cubic meter of concrete has been poured. She is not staring at blueprints because she enjoys paperwork. She is asking a specific, uncomfortable question: *how does this thing fail?* Where does load concentrate unexpectedly? What happens when the ground shifts? Which joint, if it cracks, causes the whole north wing to drop? She is doing this now, before the concrete, because the concrete is the point of no return. Once it sets, every answer to "how does this fail?" costs exponentially more to act on.

Security in software works exactly the same way, and most teams ignore it for exactly the same reason a contractor might ignore it: asking how something fails feels like pessimism when everyone is excited to build. The structural engineer is not being pessimistic. She is being cheap. Catching the problem at the question stage costs a conversation and a redline on a drawing. Catching it at the inspection stage costs a re-pour. Catching it after a collapse costs lives, litigation, and the company.

Now picture a different scenario: a house where the builder, pressed for time, ran the electrical wiring through the same conduit as the water supply pipes. It works fine for years. Nobody notices. Then the pipe corrodes and leaks. The wiring shorts. Now you do not have a plumbing problem. You have a plumbing-plus-electrical-plus-fire-hazard problem, and fixing it means opening every wall that the conduit runs through — which is most of the house — not just the one joint that leaked. The problem was architectural. The cost of fixing it was not proportional to the size of the original mistake; it was proportional to how much of the house had been built on top of that mistake by the time anyone noticed.

This is what retrofitting security looks like. The mistake is small at the moment it is made. The cost of remediation is vast at the moment someone decides to fix it. And there is a category of mistake — the architectural kind — that no amount of patching can fully fix, because the fundamental layout is wrong.

Threat modeling is the practice of being the structural engineer. It asks the uncomfortable question before the concrete sets, when the answer is still cheap. The rest of this lesson is the economic and conceptual case for why this matters, what the four questions are that drive the practice, and how to distinguish the three words — vulnerability, threat, and risk — that people use interchangeably and shouldn't.

---

## What's actually happening

### The cost asymmetry of when you find a flaw

There is a widely-cited pattern in software development, rooted in decades of practitioner observation across many organizations, that the cost of fixing a defect grows substantially the later it is found. The numbers vary by context and no single authoritative study produces a universal multiplier, but the directional claim is consistent enough to treat as a working principle: a flaw caught in design costs the least; the same flaw caught in testing costs more; caught in production costs substantially more still; and caught after a breach costs the most by a large margin.

Why? Because each phase buries the flaw deeper under layers that were built assuming it did not exist.

In the design phase, the flaw has not yet influenced anything. The cost of addressing it is a conversation — maybe a revised design doc, maybe a different component choice. No code exists that encodes the flaw. No tests were written to assume it is absent. No deployment automation configured around it. No user data is structured according to the assumption that the flaw is safe.

In production, after the system has been running for months, every one of those things is true. Code encodes the flaw. Tests were written around the current behavior. Deployment pipelines depend on the current shape of the system. Contracts and integrations with other teams assume the current interfaces. Fixing an architectural security flaw in production does not mean changing one line. It often means surgically removing a load-bearing assumption from a living system — and then doing the political and logistical work of convincing every system that depends on it to accept the new assumption.

And that is the best case: you find it yourself. If an attacker finds it first, you have all of the above *plus* an incident response, a forensic investigation, customer notifications, regulatory conversations, reputational damage, and a post-mortem that ends with "we should have caught this earlier." The cost of finding a flaw after a breach is not just the fix. It is the fix plus everything the attacker already did with it.

The structural implication is simple: the highest-leverage security activity available to any team is spending time on the design question before writing code. Not because good design prevents all problems — it doesn't — but because the ratio of investment to impact is nowhere better than at the whiteboard.

### Why "pen test before launch" is not a strategy

A penetration test — an authorized simulated attack where skilled researchers try to break into a system — is a valuable activity. Pen testers find real problems, produce concrete findings, and provide a form of adversarial check that purely defensive thinking cannot replicate. None of that is in dispute.

The problem is treating a pen test as the primary security gate, run once before launch. This is a strategy with two serious structural flaws.

The first flaw is timing. A pen test happens when the system is nearly done. Which means it happens when every flaw it finds is at peak cost to fix. The team has to weigh whether to delay launch (expensive), ship with known flaws (risky), or do an emergency sprint to address findings at the worst possible moment. None of these is good. The pen test finding was always cheaper before the code existed.

The second flaw is scope. A pen test can find exploitable vulnerabilities in the running system — authentication bypasses, injection points, misconfigured endpoints. What it generally cannot find, at least not without enormous effort and sometimes not at all, are architectural flaws that are not themselves exploitable in isolation but that create systemic risk. If the design decision was to put all user data in a single undifferentiated store with no isolation between tenants, a pen test might find an injection flaw that crosses that boundary. But the strategic problem — the lack of isolation — is a design decision, not a vulnerability in the usual sense. No automated tool or hands-on tester will surface it as clearly as a design review that asked "what is our data isolation model and what happens when it breaks?"

Pen tests also happen once (or on some schedule), which means they represent a snapshot of the system at the time of the test. Threat modeling is meant to be a living practice, re-engaged whenever the system changes in ways that shift the threat picture. A pen test cannot substitute for that continuity.

Use pen tests. Use them for what they are good at. But build your security posture on design-time thinking, not on finding problems when they are already expensive.

### The four anchor questions

The Threat Modeling Manifesto — a community-produced statement of values and principles for the practice — frames the entire activity around four questions. These questions are simple enough to memorize and deep enough to drive any review, whether you are spending thirty minutes on a single feature or several days on a new system.

**What are we building?**

This is the grounding question. Before you can ask what can go wrong, you need a shared, honest picture of what the system is: what it does, what data it handles, who uses it, what it depends on, and where it connects to things outside your control. This question sounds obvious and is routinely skipped. Teams that skip it discover partway through a review that different people had different mental models of the system, and the interesting threats live in the gap between those models. The output of this question is a picture — typically a simple diagram showing data moving through the system — not a prose description. Prose descriptions let people read past ambiguity. A diagram forces it into the open.

**What can go wrong?**

This is the adversarial question. Given the thing you just described, what could an attacker make it do that you did not intend? What could go wrong by accident? What assumptions does your design rely on that turn out to be wrong? This question has a tendency to produce either a flood of undifferentiated worries or complete silence, depending on the team. Later rungs introduce structured techniques — particularly STRIDE — for breaking the blank-page paralysis. At this rung, the key insight is simply that the question must be asked explicitly, by someone wearing the attacker's hat, before the design is complete.

**What are we going to do about it?**

This is the decision question. For each thing that can go wrong, you need a choice: fix it now, fix it later, transfer the risk, or consciously accept it. "We will address security" is not an answer to this question. "We will parameterize all database queries, rate-limit this endpoint, and accept the risk of this low-likelihood scenario because the blast radius is small" is an answer to this question. The output here is a set of decisions, not a set of worries.

**Did we do a good enough job?**

This is the retrospective question, asked after the previous three. It is a check against the common failure mode of going through the motions — filling out a template, calling it done, and filing it. It asks: did the review actually change any decisions? Did we look at this system honestly, or did we look at the system we wished we were building? Did we cover the most important surfaces? Is the model still accurate given what we learned during implementation? This question is what distinguishes a living practice from security theater.

These four questions do not require any particular tool, framework, or methodology. They can be worked through in a meeting room with a whiteboard or in a document that takes twenty minutes to write. They are the minimum viable practice. Everything else is scaffolding around these four questions.

### Vulnerability vs threat vs risk — a spectrum of abstraction

These three words get used interchangeably in casual conversation and in a lot of security writing. Using them interchangeably is not just imprecise — it actively poisons prioritization, because the three things are at different levels of abstraction and carry different implications for what you do next.

**Vulnerability** is a property of your system. It is a flaw or weakness — something about your design, code, configuration, or dependencies that could be exploited. Vulnerabilities are things you own. You can discover them, fix them, or accept them. They exist whether or not anyone ever tries to exploit them. "Our password reset endpoint does not rate-limit reset requests" is a vulnerability.

**Threat** is a potential bad outcome caused by an attacker. It is best phrased as a specific adversary action against a specific part of your system. Threats require both a vulnerability and a party willing to exploit it. They are about the attacker's interaction with your system. "An attacker sends thousands of password reset requests for targeted accounts, exhausting reset tokens and locking out legitimate users" is a threat. Notice that it names an action, an agent, a target, and an outcome. Vague worries — "our password system could be attacked" — are not threats in the useful sense. A concrete, actionable threat names who does what to which part of your system and with what result.

**Risk** is a threat weighted by how likely it is and how much it would cost if it happened. Risk is the decision input. Two threats may both be real, but if one is highly likely and catastrophic in its impact and the other is nearly impossible and trivially reversible, they deserve very different treatment. Risk is what you prioritize. Risk is what you accept or refuse. "An attacker sends thousands of password reset requests" might be a high-likelihood, medium-impact risk for a consumer authentication endpoint — or a low-likelihood, high-impact risk for a rarely-used enterprise admin portal, depending on who your attackers are and what data is behind the door. The same threat; very different risk profiles.

The reason confusing these three matters: if you treat everything as "a security issue" without distinguishing the layer, you will end up doing one of two things. Either you will spend enormous energy patching low-risk vulnerabilities because they feel concrete, while leaving high-risk architectural decisions unaddressed because they feel vague. Or you will generate a long list of vague threats, call them all "medium," and do nothing useful with the list because there is no decision attached to any item.

Keeping the three concepts separate forces discipline: first name the vulnerability (what is wrong with our system), then name the threat (what would an attacker do with it), then estimate the risk (how much does this actually matter), then decide (what are we going to do). This is a pipeline, not a synonym.

### Output is decisions, not a document

This bears stating plainly because the failure mode is ubiquitous: threat modeling is frequently done to produce a document. The document gets filed. The document does not change anyone's behavior. The document gets read by no one except the security team during an audit. This is security theater — the appearance of rigor without the substance.

The output of threat modeling is decisions. Which design choices are we making or changing because of what we found? Which threats are we accepting and who owns that decision? Which mitigations are we building and how will we verify they work? These decisions may be recorded in a document, but the document is a record of decisions, not the goal in itself.

This distinction has practical consequences. A useful threat model is one where, at the end of the session, you can point to at least one design decision that changed, one risk that was consciously accepted with a named owner, or one mitigation that is now on someone's work list. A threat model that produces only "here is a list of concerns we might address someday" has produced a document, not decisions.

---

## The workflow (copy this)

Use this workflow the first time you do this for any feature. It takes roughly thirty minutes.

1. **Pick one feature.** Choose something real that your team is designing or recently designed. Limit scope ruthlessly: one feature, one data flow, one interesting decision. Broad scope at this stage produces vague outputs. A tight feature produces concrete ones.

2. **State the worst plausible flaw in plain English.** Sit with the feature for a few minutes and ask: if this feature went wrong for a user because of something an attacker did, what would that look like? Write one sentence. Not a comprehensive list — just the one thing that, if it happened, would be genuinely bad. "An attacker could impersonate another user and see their data" is a good example. "Security issues" is not.

3. **Estimate the cost difference between finding this flaw now versus after an incident.** You do not need numbers. Use rough categories: what would it take to fix this at the design stage (a different design decision, a meeting, a changed data model)? What would it take to fix this after a breach (incident response, forensic investigation, customer notification, regulatory engagement, emergency patch, reputational damage, possible litigation)? Write a sentence for each. The contrast is the point.

4. **Answer the four anchor questions at a high level.** One to three sentences each. What are we building, precisely? What is the worst thing that can go wrong (expand from step 2)? What are we doing or going to do about it? How will we know we did enough?

5. **Name one vulnerability/threat/risk triple.** Pick the flaw from step 2. State it as a vulnerability (what is wrong with the system), a threat (what an attacker would specifically do), and a risk (how likely, how bad). Use plain English. One sentence each. This forces you to actually distinguish the three concepts rather than conflating them.

---

## Produce the artifact

This is the "why memo" — a one-page document you can produce for any feature in under an hour. Fill it out for the feature you chose above.

```
WHY-MEMO: THREAT MODELING — [Feature Name]
Date: [date]
Author: [your name]
Feature scope: [one sentence describing exactly what this feature does]

---

COST ASYMMETRY

Design-time cost of addressing the worst plausible flaw:
[One sentence: what would it take to fix this now, at the design stage?]

Post-incident cost of the same flaw:
[One sentence: what would it look like to deal with this after a breach?]

---

FOUR ANCHOR QUESTIONS

1. What are we building?
[1-3 sentences: what does this feature do, what data does it handle,
who uses it, what does it connect to outside our control?]

2. What can go wrong?
[1-3 sentences: the worst plausible adversarial outcome for this feature,
stated as a specific action by a specific type of attacker.]

3. What are we going to do about it?
[1-3 sentences: what design decision, control, or risk acceptance
addresses what can go wrong? Name the choice explicitly.]

4. Did we do a good enough job?
[1-3 sentences: honest assessment — what did this review change,
and what would we need to revisit if our assumptions turned out wrong?]

---

VOCABULARY CHECK

Vulnerability (a flaw in our system):
[One sentence naming the specific weakness.]

Threat (what an attacker would do with it):
[One sentence naming the attacker action, target, and outcome.]

Risk (how likely and how costly):
[One sentence stating the likelihood and impact in plain qualitative terms,
and whether this is a fix-now, fix-later, or accept.]

---

DECISION LOG

Decision: [What we decided to do or not do]
Owner: [Who is accountable for this decision]
Revisit if: [What would make us revisit this — new data, new threat, scope change]
```

---

## Pitfalls

**Pitfall 1: Treating the memo as the goal**
The tell: you write the memo, file it, and consider the security work done. No design decision changed. No one acts on any finding.
Fix: Before closing any review session, ask explicitly: "What decision did this change?" If the answer is nothing, either the feature genuinely has no interesting threat surface (fine, say that) or the review was insufficiently adversarial (more common). The output is a decision, not a document.

**Pitfall 2: "Security is the security team's job"**
The tell: engineers on the feature team treat the memo as something they fill out to satisfy a compliance gate, not something they own. The security team is expected to produce all the findings.
Fix: The people who designed the feature know it best and are most capable of finding its flaws. The security team's job is to consult, to bring patterns and broader context, and to review — not to do the design-time threat work on behalf of engineers who are closer to the system. Threat modeling is not a security team activity. It is a design activity.

**Pitfall 3: Conflating threat and vulnerability**
The tell: your "threats" section is a list of vulnerabilities — "SQL injection risk," "weak session tokens," "missing input validation" — with no attacker, no action, and no outcome.
Fix: For each item, ask: who does what to which part of our system, and with what result? A vulnerability becomes a threat when you can state it as an action. "An attacker sends crafted input to the search endpoint to exfiltrate rows from the database via SQL injection" is a threat. "SQL injection risk" is a vulnerability that has not yet been turned into a threat.

**Pitfall 4: Assuming a scanner or pen test substitutes for design thinking**
The tell: the team points to their automated security scanning and scheduled pen tests as the reason a design-time review is unnecessary.
Fix: Scanners and pen tests find exploitable vulnerabilities in code and running systems. They cannot find architectural decisions that are not themselves exploitable but create systemic risk. They find things when they are expensive to fix. Design thinking finds things when they are cheap to fix. These activities are complements, not substitutes.

**Pitfall 5: Doing the review after the code is written**
The tell: the team schedules the "threat model session" in the sprint after the feature ships to production, as a retrospective exercise.
Fix: A retrospective threat model is still useful — it can find things to address in the next sprint — but it has already paid the full cost of late discovery for anything it finds. The design phase, before substantial code is written, is when the review has the highest leverage. Build the habit of doing at least the why-memo before the first line of implementation.

**Pitfall 6: Over-investing in a trivial feature**
The tell: a team spends three hours on a threat model for a read-only, publicly accessible documentation page with no authentication and no user data.
Fix: Match the depth of the review to the threat surface. A feature with no sensitive data, no authentication, no external inputs beyond a URL, and no meaningful blast radius does not need a lengthy exercise. Right-sizing means giving serious attention to features with serious threat surfaces — new authentication flows, new data stores, new integrations with external services — and lightweight treatment to features where the realistic worst-case outcome is trivial.

---

## Terms used

- **Vulnerability** — a flaw or weakness in a system that could be exploited; a property of your system that you own and can fix or accept.

- **Threat** — a potential bad outcome caused by an attacker, best phrased as a specific adversary action against a specific element of your system, naming who does what to which part and with what result.

- **Risk** — a threat weighted by how likely it is and how much it would cost; the decision input that drives prioritization.

- **Threat model** — a structured analysis of what can go wrong with a system and what to do about it, produced before or alongside building rather than after; its real output is decisions, not a document.

- **Anchor questions** — the four questions that frame the entire practice: what are we building, what can go wrong, what are we going to do about it, did we do a good enough job; associated with the Threat Modeling Manifesto.

- **Threat Modeling Manifesto** — a community statement of values and principles for the practice, widely cited as the source of the four anchor questions.

- **Retrofitting** — adding security to a system after it is built; far more expensive and often architecturally impossible to do well compared to designing it in from the start.

- **Pen test (penetration test)** — an authorized simulated attack to find exploitable flaws; valuable but, when done only late, finds problems when they are most expensive to fix and cannot find architectural design flaws.

- **Attack surface** — the sum of all points where an attacker can interact with or affect a system, including inputs, dependencies, and assumptions.

- **Security theater** — security activity that produces reassurance and artifacts but changes no real decision and reduces no real risk.

- **Design phase** — the point in development before substantial code is written, where threat-model decisions are cheapest to act on.

- **Attacker mindset** — the habit of looking at any feature and asking what someone could make it do that was not intended.

---

## Going deeper

**Read:**
- The Threat Modeling Manifesto (threatmodelingmanifesto.org) — the primary source for the four anchor questions and the values behind the practice. Read the full text, not just the summary. The values section is more useful than the principles at this stage.
- Adam Shostack's *Threat Modeling: Designing for Security* is the standard book-length treatment; Chapter 1 makes the economic case in more depth. You do not need to read the whole book before moving to the next rung.

**Practice:**
- Produce the why-memo for a second feature — ideally one that is currently in design on your team. Notice what is easy and what is hard. The hardest part for most people is the four anchor questions: the first question ("what are we building") reveals gaps in your own mental model of your system, and the second ("what can go wrong") confronts blank-page paralysis.
- After writing two memos, compare them. Is the vocabulary getting more precise? Is it easier to distinguish the vulnerability from the threat from the risk in the second one than the first?

**Bridge to Rung 2:**
You have just answered the four anchor questions at a high level, and you have noticed that the second question — "what can go wrong?" — is hard to answer without a concrete picture of the system. You were working from a mental model, which means you were probably working from the parts of the system you understood well and skipping the parts you understood less well. That is where most interesting threats live.

Rung 2 is about fixing that: drawing a scoped data-flow diagram with the four element types — external entities, processes, data stores, and data flows — and overlaying the trust boundaries where threats concentrate. Once you have drawn the system rather than described it, the second anchor question becomes dramatically more tractable. Threats are not distributed evenly across a system; they cluster at the boundaries where data crosses from one zone of trust into another. The diagram makes those boundaries visible. Without it, you are threat-modeling from memory, and memory is optimistic.