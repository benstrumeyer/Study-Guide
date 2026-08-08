Threat Modeling. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/high-level-lesson.md)
5. [Why Design Security In](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/lessons/L01-why-design-security-in.md)
6. [Drawing The System](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/lessons/L02-drawing-the-system.md)
7. [Stride What Can Go Wrong](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/lessons/L03-stride-what-can-go-wrong.md)
8. [Attacker Personas Abuse Cases](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/lessons/L04-attacker-personas-abuse-cases.md)
9. [Thirty Minute Feature Review](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/lessons/L05-thirty-minute-feature-review.md)
10. [Ranking Risk Likelihood Impact](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/lessons/L06-ranking-risk-likelihood-impact.md)
11. [Mitigate Accept Transfer Eliminate](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/lessons/L07-mitigate-accept-transfer-eliminate.md)
12. [Integrating Models Into Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/lessons/L08-integrating-models-into-lifecycle.md)
13. [Scaling The Practice](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/lessons/L09-scaling-the-practice.md)
14. [Threat Modeling As Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/lessons/L10-threat-modeling-as-architecture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/threat-modeling/dictionary.md)


Part 1. Index.

Threat Modeling as a Practice, Designing Security In.
Make "what can go wrong here, and what will we do about it?" a 30 minute design reflex, not a compliance ceremony you survive once before launch.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: why design security in
L02: drawing the system
L03: stride, a vocabulary for what can go wrong
L04: attacker personas and abuse cases
L05: the 30 minute feature threat review
L06: ranking risk, likelihood no impact
L07: mitigate, accept, transfer, eliminate
L08: integrating models into the lifecycle
L09: scaling the practice across a team
L10: threat modeling as architecture


Part 2. Rubric.

Threat Modeling as a Practice, Designing Security In: 1, 10 Self Assessment Rubric.

Threat modeling is often taught as a heavyweight ceremony, a daylong workshop with a facilitator, a wall of sticky notes, and a report nobody reads. In practice the engineers who actually prevent breaches do something much lighter and more habitual: they ask, before they write the code, "what is this feature trusting, who could abuse that trust, and what would it cost us if they did?" This rubric maps the climb from never having drawn a data flow diagram to making a 30 minute feature threat review a reflexive part of every design, and eventually to owning the practice across a team. Score yourself on what you can do reliably on a real feature under real deadline pressure, in a room with skeptical engineers, not on whether you have read the methodology once. Be honest: most engineers overestimate how attacker shaped their thinking actually is.


Part 3. Concepts.

Threat Modeling as a Practice, Designing Security In: The Route Up.

Most teams meet threat modeling as a compliance gate: a template to fill, a meeting to survive, a document filed and never reopened. The engineers who actually keep their systems from being breached do something lighter and far more powerful, they make "what can go wrong here, and what will we do about it?" a reflex they apply to every feature before the code is written. This ladder rebuilds threat modeling as that reflex: a cheap, repeatable design habit rather than a heavyweight ceremony. Each rung builds on the one beneath it. You cannot rank risk (rung 6) until you can name threats (rung 3); you cannot run a fast feature review (rung 5) until you can draw the system (rung 2) and have a vocabulary for what goes wrong; you cannot scale the practice to a team (rung 9) or make it architectural (rung 10) until you can do it well yourself and decide how to respond (rung 7). Work the handle on each rung before climbing, the artifact is the point, not the reading.
Beginner Why Design Security In.

Cluster: The economics of early security and the four anchor questions.

Threat modeling exists because of a brutal asymmetry: a flaw caught while you are sketching a design costs a conversation to fix, the same flaw caught after launch costs an incident, a patch, a postmortem, and sometimes a breach notification letter. Retrofitting security is like discovering after the house is built that the wiring runs through the water pipes, everything that was laid on top has to come up. "We'll get a pen test before we ship" is not a strategy, because a pen test late in the cycle finds problems when they are most expensive to fix and cannot find the ones baked into the architecture. Designing security in means asking, the way a structural engineer asks how a bridge fails before the concrete is poured, what could go wrong with this thing before it exists. The output of that asking is not a document, it is a set of decisions that change the code you write.

The whole practice, however dressed up, reduces to four anchor questions, usually attributed to the Threat Modeling Manifesto and widely taught: What are we building? What can go wrong? What are we going to do about it? Did we do a good enough job? Holding those four questions in your head is most of the discipline. To answer them you need three words kept distinct: a vulnerability is a flaw in the system; a threat is a potential bad outcome someone could cause, often by exploiting a vulnerability; and a risk is that threat weighted by how likely it is and how much it would cost. Confusing them is the root of most bad security conversations, you cannot prioritize threats if you are really arguing about vulnerabilities, and you cannot decide what to fix if you have not estimated risk.

Handle: Write a one page "why" memo for one feature you have built: state in plain language what it would have cost to fix its worst plausible security flaw at design time versus after a real incident, and answer the four anchor questions for it at a high level. Define vulnerability, threat, and risk in your own words with a concrete example of each from that feature.
Beginner Drawing the System.

Cluster: Data flow diagrams, the four element types, and trust boundaries.

You cannot reason about what can go wrong in a system you cannot see, so the practice begins with a picture, specifically a data flow diagram (DFD), the lingua franca of threat modeling. A DFD is deliberately simple and uses just four kinds of element: external entities (people or systems outside your control, a user's browser, a third party API), processes (your code that does something, a service, a function, a job), data stores (where data rests, a database, a cache, a file, a queue), and data flows (the arrows showing data moving between them). You are not drawing the org chart or the deployment topology; you are drawing how data moves through the feature as designed. The art is scoping: draw enough to reason about the threats and not one box more. A diagram of the whole company is useless; a diagram of one feature is a tool.

The single most important thing you add to the diagram is the trust boundary, a line marking where data or control crosses from one zone of trust into another. The browser to server boundary is the canonical one: everything that crosses it from the user side is attacker controlled, no matter how the UI tried to constrain it. But boundaries are everywhere there is a change in who or what is trusted: between your service and a third party API, between your application and its database, between one microservice and another, between a low privilege and a high privilege process. Nearly every interesting threat lives on a flow that crosses a boundary, because that is where trust is granted and can be abused. Marking the boundaries turns a vague diagram into a map of exactly where you must look.

Handle: Draw a data flow diagram for one feature using only the four element types, then overlay every trust boundary it contains. For each boundary, write one sentence naming what is trusted on each side and which direction data crosses. Confirm you scoped to the feature, not the whole system, by checking that the diagram fits on one page.
Novice STRIDE, A Vocabulary for "What Can Go Wrong".

Cluster: The six STRIDE categories and which elements they attach to.

Facing a diagram and asking "what can go wrong?" produces blank page paralysis. STRIDE is the prompt set that breaks it: a mnemonic of six threat categories, Spoofing (pretending to be someone or something you are not), Tampering (modifying data or code you should not), Repudiation (denying you did something with no way to prove otherwise), Information disclosure (exposing data to those who should not see it), Denial of service (making the system unavailable), and Elevation of privilege (gaining capabilities you should not have). Developed at Microsoft and now industry standard, STRIDE works because each category is the violation of a desirable property, authentication, integrity, non repudiation, confidentiality, availability, authorization respectively, so walking the six is a structured way to imagine an attacker's goals against every part of your design.

The technique that makes STRIDE practical is applying it per element of the diagram rather than to the system as a vague whole, "STRIDE per element." Different element types attract different categories: external entities can be spoofed; data flows can be tampered with, sniffed for disclosure, or flooded for denial of service; data stores worry about tampering, disclosure, and repudiation; processes can suffer all six. You do not need to force every category onto every element, a flow over a trusted internal link may not warrant a spoofing entry, and STRIDE is a creativity aid, not a form to complete to 100%. The discipline is to phrase each threat as a concrete attacker action ("an attacker replays the captured session token to impersonate the user") rather than a vague worry ("authentication might be weak"), because only concrete threats can be ranked and mitigated.

Handle: Take one trust boundary from your rung 2 diagram and run STRIDE against the elements it touches: for each applicable category, write one concrete attacker action threat. Note explicitly any category you judged not applicable and why. Produce at least one threat in each of at least four categories.
Novice Attacker Personas and Abuse Cases.

Cluster: Realistic adversaries, motivation/capability/access, and turning user stories into abuse cases.

A threat is only meaningful relative to someone who would carry it out, and modeling the wrong adversary wastes the whole exercise. The skill here is naming the realistic threat actors for this system and reasoning about each along three axes: motivation (what do they want, money, data, disruption, curiosity), capability (how skilled and resourced are they, a script kiddie running off the shelf tools versus a determined professional), and access (where do they start, anonymous on the internet, a registered user, an employee, a compromised dependency). Common personas worth a name include the opportunistic external attacker scanning for easy wins, the curious but authenticated user poking at IDs that are not theirs, the malicious insider with legitimate access, the automated bot, and the supply chain attacker upstream of you. Picking the wrong set, modeling a nation state against a weekend project, or worse, ignoring the authenticated malicious user who causes most real damage, produces a model that protects against fantasies while the real door stands open.

The companion technique is the abuse case: the dark mirror of a user story. For every "as a user, I can X," write "as an attacker, I abuse X." "As a user I can reset my password" becomes "as an attacker I reset someone else's password." "As a user I can upload an avatar" becomes "as an attacker I upload a malicious file that runs on your server." Abuse cases are powerful because they reuse the feature inventory you already have, every capability you built for legitimate users is a capability an attacker will try to bend. Tied to your personas, abuse cases tell you which threats from your STRIDE pass are actually reachable by an adversary you care about, which is the first cut at prioritization.

Handle: For one feature, write a short attacker persona table: name three realistic adversaries with their motivation, capability, and starting access, and mark which are in scope and which are out (with a reason). Then convert at least three of the feature's user stories into abuse cases, and note for each which persona could execute it.
Intermediate The 30 Minute Feature Threat Review.

Cluster: A time boxed, lightweight review that produces decisions, not a report.

Everything so far becomes a practice only when you can do it fast, on a real feature, as part of normal design work, which is what the 30 minute feature threat review is for. The shape is simple and repeatable: sketch the data flow for the feature (rung 2), mark the trust boundaries that matter, run STRIDE against those boundaries with your personas in mind (rungs 3, 4), and capture each finding as a single line, "threat becomes decision." Done alone it is a focused half hour with a notebook; done with one or two colleagues it is a short whiteboard session. The output is explicitly not a report nobody reads, it is a short list of decisions that shape the code about to be written, plus a couple of items to revisit. The review earns its keep by happening in the design phase, before the code calcifies around an insecure assumption.

The hard part is discipline, and most of it is about what not to do. Do not try to be exhaustive, you are surfacing the threats that matter, not cataloguing every theoretical one. Do not rat hole on the one exotic attack someone finds fascinating while the obvious IDOR goes unwritten. Do not let it metastasize into a recurring meeting with a facilitator and minutes; keep it as light as a code review. And right size it to the change: a new authentication flow or a feature that takes a new external input deserves the full half hour, while a copy change or an internal refactor with no new trust boundary may deserve a thirty second glance and a shrug. Knowing when a feature needs the review and when it does not is itself a core skill, over applying it teaches the team to resent and skip it.

Handle: Run an actual 30 minute (timed) threat review on one feature you are about to build or recently built. Produce the artifact: a one page sketch plus a "threat becomes decision" list where each line names the threat, its rough severity, and the decision (fix now / fix later / accept / not applicable). Note how you right sized the review and what you deliberately did not spend time on.
Intermediate Ranking Risk, Likelihood no Impact.

Cluster: Qualitative likelihood and impact, coarse bands over false precision, and deciding what to fix.

A raw threat list is not actionable until it is ranked, because you will never have time to address everything and pretending otherwise means the trivial and the catastrophic compete for the same attention. Risk is, informally, likelihood times impact, and the skill is estimating both qualitatively and honestly. Likelihood asks how exposed the surface is (internet facing versus internal), how much skill or luck the attack requires, and whether it is already automated and commodity. Impact asks the blast radius (one record or the whole table), the sensitivity of what is exposed (public metadata versus credentials or PII), the reversibility (can you undo it), and any regulatory or reputational weight. The deliberate move is to use coarse bands, high/medium/low, or a small ordinal scale, and to resist false precision. A score of 7.4 implies a measurement you did not make; "high likelihood, high impact" is honest and just as decisive.

The payoff of ranking is a clean three way split: what to fix now, what to fix later, and what to consciously accept. This is where the earlier rungs pay off, a concrete, persona grounded threat is rankable in a way a vague worry is not. The classic discriminator: a trivially exploitable information leak on customer PII outranks a theoretical privilege escalation that requires three other things to already be broken, even if the latter sounds scarier in isolation. You must be able to defend a ranking in a skeptical room and, just as important, to re rank gracefully when someone surfaces an exposure or a mitigating control you missed, ranking is a judgment, not a verdict. Beware the two failure modes: gold plating low risks because they are easy to fix, and waving away high risks because the fix is hard.

Handle: Take the threat list from your rung 5 review and rank it using coarse likelihood and impact bands (no invented decimals). Sort into fix now / fix later / accept. Write a one paragraph defense of your top ranked threat and your lowest, and include one threat you re ranked after reconsidering, with the reason.
Advanced Mitigate, Accept, Transfer, Eliminate.

Cluster: The four risk dispositions, structural vs compensating controls, and writing the decision down with an owner.

A ranked threat demands a response, and the mark of maturity is choosing the response deliberately instead of reflexively bolting on a control. There are four dispositions. Mitigate: add a control that lowers likelihood or impact, the default, but not always the best. Eliminate: redesign so the threat cannot occur at all, usually superior when affordable, because there is nothing left to bypass (removing a dangerous feature, or routing all outbound calls through an egress proxy so server side request forgery has nowhere to go). Transfer: move the risk to a party better positioned to hold it, using a managed identity provider instead of rolling your own auth, or insurance for a residual financial risk. Accept: decide the risk is tolerable, and, crucially, write that decision down with an owner and a rationale, so "we'll accept that" does not silently decay into "we forgot about that." Elimination beats mitigation beats acceptance when the economics allow, but all four are legitimate; the failure is choosing unconsciously.

For every mitigation you do choose, you owe three judgments. Is it structural (it makes the threat impossible by construction, like parameterized queries for injection) or compensating (it assumes the threat might occur and limits damage, like rate limiting or monitoring)? What residual risk remains after it, because no control is perfect, and the leftover is what you are implicitly accepting? And what does it cost in complexity, latency, or developer friction, since a control that makes the system unworkable will be removed or routed around? Finally, a mitigation that lives only as an intention is worthless: tie it to something verifiable, a test that reproduces the threat and then fails to, a CI check, a config assertion, so the control has a regression guard and a home. This is what turns a threat model from a wish list into engineering.

Handle: Take your top three ranked threats and assign each a disposition (mitigate / eliminate / transfer / accept) with a one line justification. For each mitigation, state whether it is structural or compensating, the residual risk, and a verifiable check that would confirm it works. For any accepted risk, write the decision record: what, why, who owns it, and when it gets revisited.
Advanced Integrating Models into the Lifecycle.

Cluster: Living artifacts, change triggered reviews, and connecting findings to tickets/tests/CI.

A threat model created once and filed away is a fossil; the practice only pays off when models live inside the way software actually ships. The first move is to attach a lightweight model to the design doc or the pull request that introduces a feature, so the threats and decisions sit next to the thing they govern rather than in a separate security silo. The second is to gate the right changes with a quick threat review checkpoint, the changes that alter the threat picture: a new external input, an authentication or authorization change, a new data store or third party integration, a new trust boundary. Changes that touch none of these (a copy edit, an internal only refactor) need no review, and saying so explicitly is what keeps the gate from becoming a tax everyone resents. The third move is treating the model as a living artifact: when the system changes, the model gets a quick revisit, so it tracks reality instead of describing a system that no longer exists.

The connective tissue is wiring findings into the tools the team already uses. A mitigation becomes a ticket with an owner; a structural control becomes a test in the suite; a class of issue becomes a SAST or dependency scanning rule in CI; an accepted risk becomes a tracked decision record with a review date. This is also the rung where you learn to review other people's threat models, to spot the boundary they missed, the persona they ignored, the "accept" that was really an "avoid thinking about it", and to improve a model without rewriting it from scratch. Done well, integration makes the practice nearly invisible: the threat review is just part of how a feature gets designed, the findings are just part of the backlog, and the regression guards are just part of CI.

Handle: Take one of your earlier models and integrate it: write the change trigger checklist (which kinds of change require a fresh review and which do not), attach the threat decision list to a design doc or PR description, and convert at least two findings into concrete homes, a ticket with an owner, a test, or a CI rule. Then review one threat model that is not yours (a teammate's or a public example) and write three specific improvements.
Expert Scaling the Practice Across a Team.

Cluster: Reusable scaffolding, teaching the mindset, shifting left into defaults, and detecting security theater.

Doing threat modeling well yourself is a personal skill; making a team do it consistently is a different and harder one, because the practice dies the moment it feels like a tax engineers route around. The lever is scaffolding that makes the practice cheap and consistent: a shared diagram convention so everyone's DFDs are legible, a STRIDE per boundary prompt sheet so nobody faces a blank page, a feature review template that fits on a screen, and, most valuable over time, a library of known threats and prior accepted risk decisions for your domain, so the tenth payment feature does not re derive the same nine threats from scratch. With that scaffolding the review becomes a fifteen minute fill in rather than an hour of invention, and consistency across people means findings can be compared and trends spotted.

The deeper work is cultural and pedagogical. You teach the attacker mindset by example, running reviews engineers leave feeling sharper rather than scolded, because a practice that shames people gets quietly abandoned. You shift the control "left" wherever you can: when a class of threat keeps recurring, the fix is not more reviews but a secure default, a guardrail, or a self service checklist so that most features never need a full review at all (the same logic as making the safe path the easy path). And you develop a nose for security theater, the threat model drawn to satisfy a process, with a tidy diagram and zero decisions that actually changed the design. When you smell it, you fix the incentive, not the artifact: a review that changes no decisions is a signal the practice has become ritual. The honest metric is not "models produced" but "classes of bug prevented" and "decisions changed before code was written."

Handle: Build a reusable threat modeling kit for a team: a one page diagram convention, a STRIDE per boundary prompt sheet, a feature review template, and a starter known threats / accepted risk library for your domain. Write a half page on how you would teach the mindset and shift one recurring threat class left into a secure default. Include one concrete test you would use to detect whether a given threat model is theater.
Master Threat Modeling as Architecture.

Cluster: Designing trust boundaries deliberately, eliminating threat classes by construction, and modeling at system of systems scale.

At the top, threat modeling stops being a review stage that follows architecture and becomes a primary input to it. The master designs trust boundaries deliberately rather than discovering them after the fact: minimizing how many there are (every boundary is a place trust is granted and can be abused), and shaping each remaining one into a chokepoint where a control naturally lives, a single authorization layer every request must cross, one egress point all outbound traffic must traverse, one ingress where all untrusted input is validated. Concentrating the boundaries means concentrating the controls, which means whole categories of threat have nowhere to hatch. This is the architectural payoff of everything below: you choose designs that eliminate threats by construction, an egress proxy so server side request forgery cannot occur, append only audit logs so repudiation is impossible, a token format that makes spoofing structurally hard, rather than scattering mitigations to catch threats after they exist.

Operating at this level means modeling systems of systems, where the attack surface includes not just your components but your assumptions and dependencies: the trust you place in a third party API, the failure modes of a shared queue, the blast radius if a single service is compromised. You prioritize across a whole portfolio by real exploitability and blast radius rather than by the severity label a tool printed, and you can defend why one boundary or control is structural while another is reassurance theater. Crucially, the master is honest about the practice's limits: a threat model is only as good as its scope and its candor about what was deliberately left out, and the most dangerous model is the one that feels complete. So you state the boundaries of the model explicitly, what adversaries, what surfaces, what time horizon were in scope, and you treat "what did we choose not to model, and why is that acceptable?" as a first class part of the answer. Because methodologies, tools, and framework specifics shift continually, you verify particulars against current authoritative sources rather than trusting a remembered version.

Handle: For one real system, produce a threat model as architecture memo: name the trust boundaries you would design in, justify minimizing or relocating at least one, and for two threat classes show the architectural choice that eliminates them by construction rather than mitigating them. Prioritize the residual risks by exploitability no blast radius. Conclude with an explicit scope statement, what adversaries, surfaces, and assumptions you modeled, and what you deliberately left out and why that is acceptable.


Part 4. High Level Lesson.

Threat Modeling as a Practice, Designing Security In.

Threat modeling is usually taught as a compliance ceremony: a template, a meeting, a document filed and never reopened. This lesson teaches it as the opposite, a cheap, repeatable design reflex that the engineers who actually prevent breaches apply to every feature before code is written: "what is this trusting, who could abuse that trust, and what would it cost us if they did?"

By the end you will be able to: draw a scoped picture of any feature, generate concrete attacker threats against it with a structured vocabulary, name realistic adversaries instead of imaginary ones, run a real 30 minute review that produces decisions instead of a report, rank threats honestly, choose a deliberate response to each one, wire the whole practice into how your team actually ships software, scale it beyond yourself, and eventually use it to shape architecture itself rather than critique it after the fact.

The ten levels build strictly on each other. You cannot rank risk (6) until you can name threats (3). You cannot run a fast review (5) until you can draw the system (2) and have STRIDE and personas in hand (3, 4). You cannot scale the practice (9) or make it architectural (10) until you can do it well yourself and choose dispositions deliberately (7). Climb in order.

How to use this lesson: Read it top to bottom once for the whole arc, then treat each level as a reference to return to when you're actually doing the work, sketching a diagram, running a review, writing an accept decision. Ask questions aloud as you go; this is meant to be talked through, not silently read.

The 10 Level Map.

Level 1, Why Design Security In.

Capability: Explain the cost asymmetry of finding flaws early versus late, state the four anchor questions, and distinguish vulnerability from threat from risk.

Cluster: The economics of early security and the four anchor questions.

Teaching

Imagine a structural engineer standing at a building site before any concrete is poured, asking "how does this fail?" She's not being pessimistic, she's being cheap. The answer costs a conversation now; it costs a re pour after the foundation sets; it costs lives and litigation after a collapse. Software security has the same asymmetry. A flaw caught at the design stage costs a conversation. Caught in production, it means surgically removing a load bearing assumption from a system that has already grown around it, every team that integrated with the flawed interface now has to accept a change. Caught after an attacker finds it first, you additionally pay for incident response, forensics, customer notification, and reputational damage. This is not a novel observation but a widely observed directional pattern: cost grows substantially the later a flaw is discovered, because each phase buries the flaw under layers built assuming it doesn't exist.

This is also why "we'll get a pen test before we ship" is not a security strategy. A pen test has two structural flaws: timing (it happens when the system is nearly done, so every finding is at peak cost to fix) and scope (testers find exploitable vulnerabilities in a running system, but rarely surface architectural decisions that are not themselves exploitable in isolation yet create systemic risk, like putting all tenants' data in one undifferentiated store with no isolation). Pen tests are valuable for what they're good at. They cannot substitute for design time thinking, and they represent only a snapshot, not a living practice.

The whole discipline compresses into four anchor questions, from the Threat Modeling Manifesto: What are we building? (the grounding question, usually best answered with a diagram, not prose, because prose lets ambiguity hide) What can go wrong? (the adversarial question, this rung just asks it explicitly; later rungs give you structured techniques) What are we going to do about it? (the decision question, "we will address security" is not an answer; "we will parameterize queries and accept this low likelihood scenario" is) Did we do a good enough job? (the retrospective check against going through the motions, did the review actually change a decision?).

To answer these you need three words kept rigorously distinct, because confusing them poisons prioritization. A vulnerability is a property of your system, a flaw you own, can fix or accept, that exists whether or not anyone exploits it ("our reset endpoint doesn't rate limit requests"). A threat is a potential bad outcome caused by an attacker, phrased as a specific action against a specific target ("an attacker sends thousands of reset requests to exhaust tokens and lock out legitimate users"). A risk is that threat weighted by likelihood and cost, the actual decision input. The same threat can be high risk on a consumer login and low risk on a rarely used enterprise portal. Treat these as a pipeline: name the vulnerability, then the threat, then the risk, then decide, don't collapse them into one vague "security issue."

Finally: the output of all of this is decisions, not a document. A threat model that gets filed and never changes a design choice, changes no code, and gets read by no one is security theater, the appearance of rigor without the substance. A useful session ends with at least one design decision changed, one risk explicitly accepted with an owner, or one mitigation now on someone's work list.

Prove it: Write a one page "why" memo for one feature you've built, the design time versus post incident cost of its worst plausible flaw, the four anchor questions answered at a high level, and plain English definitions of vulnerability, threat, and risk with one concrete example of each from that feature.

Level 2, Drawing the System.

Capability: Take one feature and draw a scoped data flow diagram with trust boundaries overlaid.

Cluster: Data flow diagrams, the four element types, and trust boundaries.

Teaching

A data flow diagram (DFD) is a subway map for your software, not a satellite photo. It deliberately distorts and simplifies to answer one question well: how does data move, and where does it cross from one zone of trust into another? You are not drawing the org chart or the Kubernetes topology, both drown the one question that matters in operational detail that doesn't help you find threats.

There are exactly four element types, and every notation you'll ever encounter builds on these. An external entity is a person or system outside your control, a user's browser, a third party API, even your own mobile app once it's running on someone's device you don't control. The test: if an attacker took it over and sent you anything they wanted, would you notice? If yes, it's external. Draw it as a rectangle. A process is your code doing something, a service, function, or job; draw as a circle, label with a verb phrase ("validate payment"). A data store is anywhere data rests, a database, cache, queue, file; draw as an open ended rectangle. A data flow is the labeled arrow between any two elements, and the label matters enormously: writing "reset token (plaintext, in URL)" on an arrow already surfaces a finding before you've formally analyzed anything.

Scope ruthlessly: one feature per diagram, fitting on one page. A diagram of the whole company reasons about nothing; a diagram of one feature is a tool people will actually use. Write an explicit one sentence scope statement, including what you're deliberately excluding, that sentence does real work later when someone assumes the model covers something it doesn't.

The high value overlay is the trust boundary, a dashed line marking where data or control crosses from one zone of trust into another. This is the single most important thing you add. Canonical boundaries: browser to server (everything crossing from the browser is attacker controlled no matter how careful the UI was, this is the original meaning of "attacker controlled"); service to external API (the response coming back is attacker influenced the moment you consider a compromised or misbehaving third party); application to database (data written months ago by an attacker sits in a row waiting to be read back and trusted); service to service (if Service A is compromised, can it make Service B do anything it wants? if so, you have no real boundary there); and even a privilege change within a single process (reading a config file is low privilege; using its contents to run a shell command is a boundary crossing).

Here's the key insight the whole practice rests on: nearly every real world exploit anatomy, SQL injection, XSS, broken auth, SSRF, is data under attacker influence crossing a boundary without adequate validation on the receiving side. Boundaries are not coincidentally dangerous; they are structurally the places where assumptions about data's trustworthiness change hands. This is why you draw the boundaries before hunting for threats: they are your checklist. A boundary is a location where controls belong, not a wall in itself, writing "auth here" on a boundary is a reminder, not evidence anything is enforced.

Prove it: Draw a data flow diagram for one feature using only the four element types, then overlay every trust boundary. For each boundary, write one sentence naming what's trusted on each side and which direction data crosses. Confirm you scoped to the feature (not the whole system) by checking it fits on one page.

Level 3, STRIDE: A Vocabulary for What Can Go Wrong.

Capability: Apply STRIDE per element to generate concrete, rankable attacker action threats.

Cluster: The six STRIDE categories and which elements they attach to.

Teaching

Facing a diagram and asking "what can go wrong?" produces blank page paralysis, like a safecracker staring at a vault with no starting point. STRIDE, developed at Microsoft by Loren Kohnfelder and Praerit Garg and popularized by Adam Shostack, is the laminated card of six questions that breaks the paralysis. Each letter names an attack category and the security property its violation breaks:

Spoofing (violates authentication), pretending to be someone or something you're not: forging a cookie, one service impersonating another, a phishing page harvesting credentials. The core question is always: what does the target use to verify identity, and can it be forged, stolen, or replayed?

Tampering (violates integrity), modifying data or code you shouldn't: altering a price in transit, injecting log content to mislead an audit trail, flipping a bit in a JWT before the signature check. Tampered data is insidious because it often looks completely legitimate downstream.

Repudiation (violates non repudiation), denying you did something with no way to prove otherwise: an attacker performs an action under someone else's credentials, or deletes records along with the audit log that would have proven it. This category gets skipped because it feels legal rather than technical, that's a mistake; in financial or compliance sensitive systems it's one of the costliest categories to have missed.

Information disclosure (violates confidentiality), exposing data to those who shouldn't see it: verbose error messages leaking stack traces, missing authorization checks exposing another tenant's data. The richness here is in the spectrum of sensitivity, a public product ID leaking is irrelevant; a session token leaking is catastrophic. Name the data and its sensitivity, not just "data could leak."

Denial of service (violates availability), making a system unavailable: exhausting a connection pool, triggering catastrophic regex backtracking, repeatedly locking accounts. This is underweighted because engineers associate it only with volumetric DDoS (someone else's problem); application layer DoS from a missing rate limit or an expensive query is a real design concern.

Elevation of privilege (violates authorization), gaining capabilities beyond what you're permitted: manipulating a parameter to act as admin, chaining a lower severity bug into a higher one. This is in some sense the capstone category, full privilege elevation collapses all the other properties at once (you can now read everything, change everything, act as anyone).

The technique that makes this practical is STRIDE per element: apply the six categories to each element of your diagram in turn, not to "the system" as a vague whole. "Can our system be tampered with?" has no actionable answer. "Can the payment amount on the checkout flow between browser and API gateway be tampered with?" is specific, rankable, and points directly at a control (verify price server side). Different element types have natural affinities: external entities mostly attract Spoofing; data flows attract Tampering and Information Disclosure; data stores attract Tampering, Information Disclosure, and Repudiation (because audit logs are themselves data stores); processes are the richest, subject to all six. Where a category genuinely doesn't apply, write an explicit N/A with a reason, that's more useful than a blank cell, because it proves you asked rather than forgot.

Critically, STRIDE is a creativity aid, not a completeness checklist. Finishing a STRIDE pass does not certify you found every threat, business logic abuse, supply chain compromise, and insider misconfiguration often fall outside any clean STRIDE bucket. The goal of a pass is not "did I complete the checklist" but "have I found threats that matter enough to decide something about."

The craft discipline throughout is phrasing every finding as a concrete threat, not a vague worry. The formula: " actor can action the element by mechanism because missing control, resulting in consequence." "The API could be tampered with" is an anxiety. "An attacker who intercepts mobile to gateway traffic can modify the quantity field because the gateway trusts the client provided total" is a threat, you can immediately decide whether to fix it.

Prove it: Take one trust boundary from your rung 2 diagram and run STRIDE against the elements it touches: for each applicable category, write one concrete attacker action threat, and explicitly note any category judged not applicable and why. Produce at least one threat in each of at least four categories.

Level 4, Attacker Personas and Abuse Cases.

Capability: Name realistic adversaries along three axes and invert user stories into abuse cases.

Cluster: Realistic adversaries, motivation/capability/access, and turning user stories into abuse cases.

Teaching

A threat is only meaningful relative to who would carry it out. "Spoofing is possible" means almost nothing until you ask: spoofing by whom, an anonymous script kiddie, a disgruntled employee with database access, a nation state? The technical finding is identical; the urgency and the right mitigation are not. Threat modeling without named adversaries produces one of two failure modes: assuming a maximally sophisticated attacker (everything looks critical, the model gets shelved as unworkable), or assuming a low skill opportunist (most threats get dismissed, and the insider walks out with the data anyway). Naming personas forces the team's assumptions into the open and makes them revisable.

Every persona lives on three axes. Motivation, money (the most common external driver, fraud, credential theft, ransomware), disruption or reputational damage (competitors, hacktivists, ex employees), data theft (industrial espionage, some insiders), curiosity (hobbyists who may escalate). Capability, a rough spectrum from "can paste a script from a forum" through "comfortable with Burp Suite and the OWASP Top 10" through "writes custom exploits and runs persistent infrastructure" to nation state resourcing. Most real attackers hitting most real applications sit in the lower half of this spectrum. Access, where the attacker starts, and the axis teams most often skip: anonymous internet user (outside every boundary), authenticated user (past login, nothing more), employee/contractor (inside the network and possibly several data boundaries), compromised dependency (inside your build pipeline or runtime, potentially with your application's own privileges). Access interacts with capability, a low skill insider with DB read access can do damage that would require extreme skill for an outsider to replicate.

A recurring, reusable roster: the opportunistic external scanner (low medium capability, no access, running broad automated scans for the path of least resistance, unpatched CVEs, default credentials, the most common attacker most applications face); the curious authenticated user (low medium capability but a legitimate account, dramatically undermodeled, because teams conflate "user" with "trusted" and forget users can have adversarial intent); the malicious insider (legitimate, often extensive access, motivation that has turned adversarial, responsible for a disproportionate share of serious breaches, and the most systematically undermodeled persona because imagining colleagues as adversaries is uncomfortable); the automated bot (a process, not a person, scrapes, stuffs credentials, abuses promo codes at a scale no human matches; the question is always "is this scalable enough to automate?"); and the supply chain attacker (the most sophisticated common persona, compromises a dependency or build tool and reaches you with your own application's privileges).

Scoping fails in two directions. Over modeling, imagining every persona at nation state sophistication, feels responsible but produces a model where everything is "critical" and nothing is actionable, so the exercise gets skipped next time. Under modeling is the dangerous one because it's silent: treating "user" as synonymous with "trusted," or assuming every attacker is low capability so every threat can be waved off as "hard to exploit." The discipline is explicit honesty in both directions, record who's in scope, who's out, and why, so a future reviewer can challenge a specific reason rather than inherit an unexamined assumption.

The companion technique is the abuse case, the dark mirror of a user story. "As a subscriber, I can export my data as CSV" becomes "as a malicious insider with a legitimate account, I export every user's data to sell the list," or "as an automated bot, I trigger thousands of export jobs in parallel to exhaust CPU," or "as a curious authenticated user, I increment the user id parameter to pull someone else's export." Same feature, three abuse cases, three different personas, three different controls (access scoping, rate limiting, authorization checks). The mechanical process is pure inversion: for each user story, ask which in scope persona could bend it to harm someone, and write down what that bending looks like, cataloging now, solving in later rungs.

Personas and abuse cases are your first prioritization cut. If you've scoped out nation states, you can drop any threat requiring zero day chains or telecom provider compromise, not forever, but recorded as out of scope with a rationale a future review can revisit.

Prove it: For one feature, write an attacker persona table naming three realistic adversaries with motivation, capability, and starting access, marking each in/out of scope with a reason. Convert at least three of the feature's user stories into abuse cases, noting which persona could execute each.

Level 5, The 30 Minute Feature Threat Review.

Capability: Run a time boxed, right sized review on a real feature that produces decisions, not a report.

Cluster: A time boxed, lightweight review that produces decisions, not a report.

Teaching

Think of a pilot's pre flight checklist, not an annual airworthiness audit, a focused, disciplined sweep of what matters for this flight, taking minutes, run every single time, not once at the aircraft's birth. That is the register this review lives in: light like a code review, not heavy like a compliance gate. The two are complementary, not substitutable, a pen test or full architectural review is the once a year audit; this is the daily checklist. Confusing the two (trying to make every feature review exhaustive, or skipping reviews because an audit is scheduled) is the central failure this rung guards against.

The repeatable skeleton, which you run in the same order every time so you stop having to think about what to do and can focus on finding things: sketch the flow (rung 2, quickly, feature scoped) becomes mark the boundaries that matter becomes STRIDE those boundaries with your personas in mind (rungs 3, 4) becomes write a threat to decision line for each finding becomes flag revisit items becomes stop at the buzzer. The output is a short table, threat, rough severity (high/medium/low, not yet the systematic banding of rung 6), decision. Every threat resolves to fix now, fix later, accept, or N/A (meaning it doesn't actually apply once reasoned through). If a row has no decision, it's still open, fine, as long as it's flagged as a revisit with an owner and a reason.

You can run this solo (which still forces you to articulate assumptions you'd otherwise leave implicit) or with one or two colleagues (better, because a colleague notices the boundary you glossed over, but keep it to one or two; five plus people becomes a meeting with status dynamics and drift toward whoever's most senior). The output lives wherever your team's work already lives, a ticket, a PR description, a design doc section, never as a standalone filed report requiring sign off. The practical test: if you cannot point to a line of code, a ticket, or a conscious decision the review influenced, it produced no value regardless of thoroughness.

Timing matters structurally: run this in the design phase, before code exists, because that is when changes are cheap. Running it on an already written PR is better than nothing, but the author now has psychological resistance to unwinding sunk work if a structural problem surfaces.

Right sizing is the core sustainability skill. Ask four questions of any change: does it introduce a new external input? Does it touch authentication or authorization? Does it introduce a new data store or external integration? Does it cross a trust boundary in a new way? If yes to any, run the full review. If no to all, internal refactor, copy edit, dependency bump with no API change, an explicit "reviewed, N/A" is the complete and correct review. Applying full scrutiny to trivial changes teaches your team that the practice is a tax, and they will route around it, which is worse than not having the practice.

The discipline is mostly about what not to do. Exhaustiveness creep, "let me just check one more thing" once the timer's gone off, breaks the timebox that makes this repeatable. Rat holing on one exotic threat for twenty minutes produces no more decision quality than writing it down as a revisit item and moving on. Ceremony accumulation, turning this into a standing meeting with minutes and a fixed attendee list, imports every dysfunction of meetings (attendance theater, decisions to satisfy process) into what should be a lightweight, work triggered motion. Producing a report instead of decisions, writing prose about "the threat landscape" instead of filling in a decision column, is the single most common failure; force the table format because a table demands you commit to a decision per row.

Prove it: Run an actual timed 30 minute review on a feature you're about to build or recently built. Produce a one page sketch plus a threat to decision list (threat, rough severity, decision: fix now / fix later / accept / N/A). Note how you right sized the review and what you deliberately skipped.

Level 6, Ranking Risk: Likelihood no Impact.

Capability: Rank a raw threat list with honest qualitative bands and split it into fix now / fix later / accept.

Cluster: Qualitative likelihood and impact, coarse bands over false precision, and deciding what to fix.

Teaching

Think of an ER triage nurse on a busy night: she doesn't treat patients in arrival order, or by who's loudest, or by whose injury sounds scariest described aloud. She sorts by severity and urgency and makes a call, resuscitation now, ten minutes, an hour, knowing she'll re triage if something changes. That's risk ranking: not a scientific measurement, but disciplined, revisable, current best judgment that lets the whole system function instead of freezing under a pile of undifferentiated "concerns."

Risk is informally likelihood no impact. Neither factor is measured; both are estimated. The multiplication metaphor illuminates two things: either factor can dominate on its own (a near certain but trivially reversible leak of public metadata may rank below an unlikely but catastrophic credential compromise), and a genuinely negligible likelihood (a threat behind three working, verified controls) effectively removes a threat from urgent consideration regardless of theoretical severity.

Likelihood has three dials: surface exposure (internet facing beats internal only beats admin only, the more restricted the starting position, the lower the likelihood), required attacker skill (commodity/off the shelf beats bespoke exploit research), and whether it's already automated (brute force login attempts and dependency scans are ambient, not hypothetical, if your surface is exposed and the attack is automated, your likelihood is high by default). Impact has four dials: blast radius (one record versus the whole table versus the whole system), data sensitivity (public metadata becomes PII becomes credentials/regulated data), reversibility (a leaked credential cannot be un leaked; a corrupted then restored record can be bounded), and regulatory/reputational weight (breach notification laws, contractual penalties, press).

Use coarse bands, resist false precision. A score of 7.4 implies a measurement you never made. Multiplying two guesses produces a precise looking guess, not a more rigorous one, and worse, it invites people to argue over whether something is 6.9 or 7.4 instead of interrogating the reasoning where the actual insight lives. High/medium/low crossed with high/medium/low gives nine cells; High/High is unambiguously top priority, Low/Low is unambiguously bottom, and the honest judgment calls cluster in the middle, exactly where you want the conversation focused.

The payoff is the three way split: fix now (threats you'd have no defensible answer for if exploited the day after ship, usually high impact crossed with at least medium likelihood), fix later (real, warrants a control, doesn't block the current sprint, gets a ticket, an owner, a revisit date), and accept (after honest scrutiny, tolerable in current form, but recorded, with an owner and rationale; "accept" without a written record is just "ignore" wearing a professional costume).

The canonical tie breaker when two threats are close: exploitability beats theoretical severity. A scary sounding "privilege escalation" that requires first compromising an admin account, then a race condition, then a correctly formatted internal RPC, is operationally remote. A mild sounding "information disclosure" that any anonymous caller triggers by incrementing a sequential ID is near certain to be found and exploited. Rank by what will actually happen to you, not by the category name's connotation.

A ranking is an argument, not a verdict. You should be able to defend the top and bottom items in two or three sentences of concrete reasoning ("it involves the database so it must be high" is pattern matching, not reasoning). When challenged, ask what new information changes the likelihood or impact estimate, if there's substance, re rank; if the objection is just "but that sounds serious," ask for evidence. Two failure modes to actively watch for: gold plating low risks (spending effort on the threat that's technically interesting rather than the one that matters, because it's psychologically easier) and waving away hard high risks (finding reasons a genuinely high risk is actually lower because the real fix is expensive or politically hard, the tell is a ranking that conveniently routes every hard to fix item into accept or fix later).

Prove it: Take your rung 5 threat list and rank it using coarse likelihood/impact bands (no invented decimals). Sort into fix now / fix later / accept. Write a one paragraph defense of your top ranked and lowest ranked threats, and include one threat you re ranked after reconsidering, with the reason.

Level 7, Mitigate, Accept, Transfer, Eliminate.

Capability: Choose a deliberate disposition for each ranked threat, classify controls, name residual risk, and tie mitigations to verifiable checks.

Cluster: The four risk dispositions, structural vs compensating controls, and writing the decision down with an owner.

Teaching

A homeowner in a flood plain has four real options: raise the house onto a new foundation (expensive, but the water physically cannot enter anymore, eliminate); install a sump pump and reinforce door seals (the water can still arrive, but its impact is reduced, mitigate, implicitly accepting whatever residual chance the pump fails or the storm exceeds capacity); buy flood insurance (the house is just as vulnerable, but the financial consequence moves to a party built to absorb it, transfer); or decide the historical flood record makes this a low enough concern, and, critically, write that down rather than deciding over coffee and forgetting (accept). That last option only counts as a legitimate disposition when it's explicit, written, owned, and dated for review; decided silently, it's not acceptance, it's neglect wearing acceptance's clothes.

The four dispositions, precisely: Mitigate, add a control that lowers likelihood or impact without removing the threat class; always leaves residual risk. Eliminate, redesign so the threat cannot occur at all (parameterized queries removing the injection class entirely, an egress proxy removing SSRF's destination reachability); generally preferred when affordable because there's no ongoing maintenance surface to keep calibrated. Transfer, move the risk to a party structurally better positioned to hold it (a managed identity provider, insurance); be precise about what actually transfers, an identity provider absorbing credential management risk does not transfer your own authorization logic or session handling, and "we transferred that to our cloud provider" is often a comfortable fiction that leaves most real exposure with you. Accept, decide the residual is tolerable given cost of treatment and risk appetite, and write it down.

Why the ordering (eliminate mitigate transfer/accept as defaults, though all four are legitimate tools): controls have maintenance surfaces. A rate limit adequate two years ago may not be adequate today; an input validation rule covering known attack patterns may miss new ones. Elimination has no such decay, the threat class is gone, not suppressed. This doesn't make elimination always right (sometimes it means rebuilding core architecture for a threat that a cheap mitigation handles fine), it means the choice should be deliberate across all four options, not a reflex default to "we'll add a control."

The distinction you owe for every mitigation is structural versus compensating. A structural control makes a threat impossible by construction, parameterized queries for injection, an append only log for repudiation, an egress allow list for SSRF, and works independent of whether an attacker tries hard or whether one engineer forgets to apply it somewhere. A compensating control assumes the threat may occur and limits blast radius or aids detection, rate limiting, anomaly monitoring, encryption at rest. Both are genuinely valuable (defense in depth needs both), but compensating controls can be misconfigured, tuned wrong, or bypassed, a danger arises specifically when a team believes a compensating control is structural ("we have monitoring" is not "this cannot succeed quietly") and under invests in the real structural fix as a result. Pressure test any "structural" claim: is there any realistic scenario where an attacker still succeeds despite this control? If yes, it's compensating.

Every control leaves residual risk, an implicit acceptance you should make explicit. Rate limiting implicitly accepts that a sufficiently slow, patient attacker under the threshold might still succeed. Naming the residual scenario in one sentence ("we accept that a patient attacker staying under the rate limit may still succeed") turns an invisible gap into a visible, ownable one.

Controls also have real costs, complexity, latency, developer friction, and a control too expensive to operate gets quietly disabled, bypassed, or routed around, often without anyone updating the threat model. A control that adds two seconds to every API call, or a second factor on every single action, will face enormous pressure to be removed. The best controls are the ones requiring the least ongoing human attention to stay effective, another argument for structural over compensating.

Finally, a mitigation that exists only as an intention, a line in a design doc, a comment in review, is not a mitigation. It's an unexecuted plan. A verifiable control is tied to something testable: a linter rule flagging raw SQL interpolation, an integration test that attempts the injection and asserts it's rejected, a CI assertion that a specific header is present. This is what turns a decision into a fact about the system, and what catches the regression automatically when someone unknowingly removes the protection two years later.

Prove it: Take your top three ranked threats. Assign each a disposition with a one line justification. For each mitigation, state structural or compensating, the residual risk, and a verifiable check. For any accepted risk, write the decision record: what, why, who owns it, when it's revisited.

Level 8, Integrating Models into the Lifecycle.

Capability: Attach threat models to real artifacts (design docs, PRs, tickets, tests, CI), gate the right changes, keep the model living, and review a peer's model well.

Cluster: Living artifacts, change triggered reviews, and connecting findings to tickets/tests/CI.

Teaching

Original architectural blueprints, framed and hung in a lobby, are accurate as of the year the building opened and actively misleading for anyone who needs to know what the building actually is today after twelve renovations. Most threat models suffer the same fate, accurate at launch, silently divorced from reality after a dozen feature releases. Compare a smoke detector: wired into the house, tested quarterly, screaming the instant conditions change, not a note on a fridge saying "remember to check for smoke." This rung is about wiring your model into the house rather than framing it for the lobby.

The first integration move is embarrassingly simple and easy to skip: put the threat decision list inside the design doc or PR description, not linked from it. Physical distance between the model and the decision point is a structural guarantee it will be ignored. When an engineer reads the design doc to understand the feature, they read the threat model too; when a reviewer comments, they can comment on both together.

The strongest objection to any integration is the tax argument, mandatory review on every change grinds engineering to a halt. The answer is gating by change type, not change existence. A defined, explicit list of changes that move the threat picture and warrant a fresh review: new external input (new endpoint, upload field, webhook receiver); authentication or authorization changes; a new data store; a new integration or third party dependency; a new trust boundary; any change to how secrets or credentials are handled. Equally important, and the move most teams skip, is writing down what does not need review: CSS changes, pure refactors with no behavioral change, dependency bumps that only patch a CVE already in your tracker, documentation changes. The exemption list is what makes the trigger list credible; a gate that admits everything provides no signal, and a gate that visibly exempts the easy things earns the trust to actually be followed for the hard ones.

A living artifact carries three explicit revisit triggers: whenever a change trigger item fires for this system, whenever an accepted risk reaches its scheduled review date, and whenever an incident occurs the model didn't anticipate (which is free information about exactly what the model missed, a missing persona, a missing boundary, a wrong assumption, use it).

Every non accepted finding needs a home, the concrete place it lives so it actually gets acted on. A ticket with an owner is how a finding survives past the sprint it was created in. A test in the suite is the most durable home for a mitigated threat, a test asserting "unauthenticated requests to /admin return 403" checks that forever, automatically, with every build, and will catch a regression two years from now when someone touches that code without remembering why. A CI rule (a SAST pattern, a dependency scanning policy) is a guardrail rather than a single instance test, it prevents the class of threat from being reintroduced anywhere in the codebase, not just the one place it was found. Accepted risks get the fourth kind of home: the decision record itself, with rationale, owner, and revisit date. A finding without a home will not be fixed, the mapping should be mechanical: after every review, walk every non accepted finding and confirm its home exists before calling the session complete.

Reviewing a peer's model is high leverage work with its own discipline. Look for five specific failure patterns: the missed boundary (a data flow leaves the diagram unmarked, an admin API used by the deploy pipeline, a third party analytics call); the ignored persona (only external anonymous attackers were considered, no malicious authenticated user, no insider, no supply chain angle); the fake accept (a disposition of "accept" with no rationale, owner, or revisit trigger, ask what would have to be true for this to become unacceptable, and if the owner can't answer, it's fake); the unverifiable mitigation ("we will validate all input" with no test, ask how you'd know if this stopped being true; "we'd notice in code review" is not a regression guard); and scope that quietly excludes the hard part (a scope statement that's technically honest but conveniently avoids the difficult conversation). Produce three to five specific, actionable improvements, additive comments on the existing model, not a wholesale rewrite that discards the original author's context and reasoning.

Prove it: Take one earlier model and integrate it: write the change trigger checklist (what requires a fresh review, what doesn't), attach the threat decision list to a design doc or PR, convert at least two findings into concrete homes (ticket + owner, test, or CI rule). Then review one threat model that isn't yours and write three specific improvements.

Level 9, Scaling the Practice Across a Team.

Capability: Build reusable scaffolding, teach the mindset by example, shift recurring threat classes into defaults, and detect security theater.

Cluster: Reusable scaffolding, teaching the mindset, shifting left into defaults, and detecting security theater.

Teaching

A professional kitchen at 10 a.m., two hours before service, is doing mise en place, "everything in its place." Chicken is broken down uniformly so it cooks predictably; sauces are pre portioned into squeeze bottles so a line cook plates in thirty seconds instead of hunting for a pan; every station shares one label convention so a new shift can take over without a briefing. The head chef is not inventing a new dish nightly, she's making it possible for seven other people to produce the same quality under pressure, reliably, without her. Doing threat modeling well yourself is a personal skill; making a team do it consistently is a harder, different one, because the practice dies the instant it feels like a tax people route around.

Scaffolding is the set of reusable artifacts that do the cognitive prep work in advance, so review time gets spent on the domain specific reasoning rather than re deriving mechanics. A diagram convention (one page: what the four elements look like, how boundaries are drawn and labeled, what granularity to use, where diagrams live) means anyone can read anyone else's model without a briefing. A STRIDE per boundary prompt sheet (one page, six categories, one domain specific warm up example each) eliminates blank page paralysis at the start of every review. A review template (one screen, no scrolling: feature, date, participants, a table of Threat / STRIDE category / Disposition / Owner / Due / Test) makes the output consistent, the Test column is the most commonly omitted and most important, because a finding without a test is an intention, not a commitment. The known threats library and accepted risk library compound the most value over time: a curated, domain specific catalog of recurring threats (with STRIDE category, applicable element types, and a pointer to the canonical mitigation) means the tenth payment feature doesn't re derive the same nine threats from scratch, and prior accepted risk decisions don't get silently re litigated feature by feature.

You cannot install the attacker mindset, the habit of asking "what can someone make this do that wasn't intended?", by writing a document about it. You install it by example, over time, through repeated low stakes practice. The most effective mechanism is the teaching review: instead of running the analysis yourself and handing over findings, you play guided questioner. "Walk me through what an attacker could do with this." When something's missed, you ask a question that makes it visible rather than announcing the gap. What kills this is a culture of scold, a review that leaves an engineer feeling grilled gets routed around next time, or produces models pre optimized to avoid criticism instead of pre optimized to find real problems. The measure of a good teaching review is whether the engineer leaves with two sharper questions they'll ask by default next time, not how many things you caught that they missed.

The single highest leverage move at scale is not running more reviews, it's shifting left: eliminating the need for a review at all for threat classes that recur constantly. When the same CSRF pattern, the same missing rate limit, the same IDOR structure keeps showing up review after review, the answer is not to re model it, it's a secure default (a CSRF protection middleware that's on unless explicitly disabled; an ORM that parameterizes queries by default; an authorization framework that denies unless explicitly granted) or a guardrail (a linter rule that fails the build on raw SQL interpolation; a CI check flagging endpoints missing auth annotations; a self service checklist that resolves a well understood class in five minutes without a security bottleneck). The three step process: find the class appearing in over half your reviews for a domain, design the structural fix, ship it and update the review template to say "confirm default is active" instead of "re derive mitigation." Some threats are inherently contextual and can't be defaulted away, the point isn't to eliminate review entirely, but to narrow it to what's genuinely novel, so it stays short, sharp, and consistently happens.

Security theater is a distinct failure mode from a bad or incomplete model, it's a model that looks complete, took real effort, and changed no real decision and reduced no real risk. It happens when teams are measured on models produced rather than threats addressed, when reviews run too late for architectural findings to be actionable, or when no one in the room has authority to change the design. The concrete detection test: for every entry in the threat to decision list, ask "what would have been different if this review had not happened?" A finding passes only if (a) a real decision changed, or (b) a risk was consciously accepted with a named owner and rationale. If fewer than half the findings on a given model pass, that model was theater, and the fix is not a better looking artifact, it's fixing the underlying incentive (timing, authority in the room, or the success metric itself).

The honest metric for the whole practice is not models produced or coverage percentage, both incentivize theater. It's classes of bug prevented and decisions changed before code was written, tracked as a before and after over time.

Prove it: Build a reusable team kit: a one page diagram convention, a STRIDE per boundary prompt sheet, a feature review template, and a starter known threats/accepted risk library for your domain. Write a half page on how you'd teach the mindset and shift one recurring threat class left into a secure default. Include one concrete test to detect whether a given threat model is theater.

Level 10, Threat Modeling as Architecture.

Capability: Design trust boundaries deliberately, eliminate threat classes by construction, model systems of systems, and state the model's scope with full honesty.

Cluster: Designing trust boundaries deliberately, eliminating threat classes by construction, and modeling at system of systems scale.

Teaching

Picture a medieval castle designed by engineers who understood violence: not a building with security bolted on afterward, but a structure where security was the architecture from the first line drawn. One controlled gatehouse, one drawbridge, murder holes positioned to bear on the single funnel every attacker or friend alike must pass through. Contrast a manor house grown room by room over two centuries, nineteen points of entry, seventeen forgotten, the weakest lock predictably on the coal hatch nobody remembers exists. That is the difference between designing trust boundaries and letting them accumulate.

At the master level, the threat model stops being a review stage that follows the architecture and becomes a primary input to it. Retrospective analysis has a ceiling: STRIDE ing a finished data flow diagram finds flaws in decisions already made, and some of those decisions, a data store in the wrong trust zone, a service with two callers at two different trust levels, aren't bugs you fix with a line of code; they're structural and require structural changes. The shift is bringing the threat lens to the whiteboard before any box appears on the diagram: what's the blast radius if this service is compromised, before you decide which service calls which.

A trust boundary at this level is a design primitive, like a function signature, you choose how many to have, where, and what shape. Two governing principles. Minimization: every boundary is a place trust can be abused, so between a design that creates three new boundaries and one that creates one, you choose one absent a strong functional reason not to (this doesn't mean zero boundaries, pretending zones of different trust don't exist is its own vulnerability). Concentration: a boundary crossed by many independent code paths is unmanageable; a boundary crossed by exactly one path, a chokepoint, is where a control naturally lives once, correctly, instead of eleven times with eleven chances to get it wrong. The payoff compounds: concentrating all inbound external input through one ingress with one validation layer means the whole injection threat class now has exactly one point to defend, rather than every place any service happens to read a request field. Your system's security posture becomes as strong as its strongest chokepoint, rather than as weak as its weakest isolated check scattered across services each implementing their own logic.

Eliminating threat classes by construction is categorically stronger than mitigating them, a control can be misconfigured or forgotten by an engineer three years from now; a structural property isn't eroded by anyone's ignorance. The master question for any threat class: is there a design choice that makes this impossible here, and can we afford it? (Always verify implementation specifics against current authoritative sources, the principle is durable, the tool details are not.) Qualitative illustrations: server side request forgery structurally bounded by an egress proxy with an allow list, so there's no code path capable of reaching an arbitrary destination, the blast radius of the whole class shrinks to whatever the allow list permits. Repudiation structurally addressed by an append only log, if no actor, including admins, can alter or delete audit entries by construction, "I never did that" becomes provably false; a policy saying "don't delete logs" is not a control, structure is. Token spoofing made structurally harder by a token format that's cryptographically self verifying at the chokepoint without a round trip to a central store, versus one checked by an opaque shared cache lookup.

Real systems are systems of systems, the combined attack surface includes not just each component's internals but the trust relationships between them. If service A trusts B, and B trusts C, a compromise of C may be sufficient to manipulate A. Modeling only each service in isolation finds all the threats living inside boxes and misses everything living in the connective tissue between them. The practical discipline is an explicit assumption inventory: for every external system, third party API, shared queue, or critical dependency, write down what you're trusting it to do and the blast radius if that trust is violated. This includes the software supply chain, which dependencies are critical path, and what happens if one turns malicious.

When prioritizing across many systems, resist scanner assigned severity labels, they assess a finding in isolation, divorced from context. Portfolio prioritization uses two axes instead: real exploitability (given this finding in this actual deployment, how readily can an attacker reach and trigger it?) and blast radius (how far does the damage spread if it succeeds?). A critical severity finding in an unreachable internal tool with a one record blast radius may matter less than a medium severity finding in an internet facing service handling credentials for everyone.

Finally, honesty about limits is the signature of a mature model, not a weakness to hide. Every model has a scope: which adversaries, which surfaces, which assumptions, which time horizon. The danger is an implicit, unstated scope that makes a model feel complete while quietly excluding the hard part. A rigorous scope statement names adversaries considered and deliberately excluded (and why); surfaces in scope and out (and why, with an owner for revisiting); assumptions taken on faith rather than verified; and a time horizon for when the model should be revisited. A model that says "we did not model the supply chain" is more valuable than one that implies completeness by never specifying what it left out, an invisible gap manages you; a visible, owned gap you can manage.

Prove it: For one real system, produce a threat model as architecture memo: name the trust boundaries you'd design in, justify minimizing or relocating at least one, and for two threat classes show the architectural choice that eliminates them by construction. Prioritize residual risks by exploitability no blast radius. Conclude with an explicit scope statement, what adversaries, surfaces, and assumptions you modeled, and what you deliberately left out and why that's acceptable.

Glossary.
Abuse case, the inverse of a user story: how an attacker bends a legitimate feature to a malicious end.
Accept, a conscious, written decision that a residual risk is tolerable, with an owner and rationale.
Accepted risk library, a record of prior accepted risk decisions reused across similar features.
Anchor questions, the four framing questions: what are we building, what can go wrong, what are we going to do about it, did we do a good enough job.
Append only log, an immutable record that cannot be altered or deleted, used to make repudiation structurally impossible.
Assumption, a belief the design relies on (e.g., trusting a third party API's output) that is itself part of the attack surface.
Attacker mindset, the habit of asking what a feature could be made to do that wasn't intended.
Attacker persona, a named adversary defined by motivation, capability, and access.
Attacker controlled, any data or behavior an adversary can influence, including everything crossing an inbound trust boundary.
Attack surface, the sum of all points where an attacker can interact with or affect a system, including assumptions and dependencies.
Availability, the property violated by Denial of Service.
Blast radius, how far damage from a successful attack spreads.
Change trigger, a kind of change (new input, auth change, new store, new integration, new boundary) warranting a fresh review.
CI (continuous integration), the automated pipeline where security tests and scans enforce mitigations.
Chokepoint, a deliberately concentrated trust boundary every relevant request must cross, where one control can live.
Compensating control, a control that assumes a threat may occur and limits damage (rate limiting, monitoring), rather than making it impossible.
Concrete threat, a threat phrased as a specific attacker action against a specific element, actionable and rankable.
Data flow, a DFD element: data moving between other elements, drawn as a labeled arrow.
Data sensitivity, how damaging exposure of given data would be.
Data store, a DFD element representing where data rests (database, cache, file, queue).
Data flow diagram (DFD), a scoped picture of data movement, built from four element types.
Decision record, a written note: what was decided, why, who owns it, when it's revisited.
Defense in depth, layering structural and compensating controls so a single bypass doesn't equal compromise.
Denial of service, making a system unavailable; violates availability.
Dependency, an external component whose compromise or failure becomes part of the attack surface.
Dependency scanning, automated checking of third party components for known vulnerabilities.
Design doc, a written feature design to which a threat model is attached.
Design phase, the point before code is written, where decisions are cheapest.
Diagram convention, a shared style for drawing DFDs so models are legible without translation.
Disposition, the chosen response to a threat: mitigate, eliminate, transfer, or accept.
Egress proxy, a single controlled outbound path with an allow list, making SSRF structurally hard.
Elevation of privilege, gaining capabilities beyond what's permitted; violates authorization.
Eliminate, redesigning so a threat cannot occur at all.
Eliminate by construction, designing so an entire threat class cannot occur, the strongest form of control.
Exploitability, how readily a vulnerability can actually be exploited in practice.
External entity, a DFD element representing a person or system outside your control.
False precision, assigning exact numeric scores to estimates that were never measured.
Feature threat review, a lightweight, time boxed review producing decisions, not a report.
Finding home, the concrete place a finding lives so it's acted on: a ticket, a test, or a CI rule.
Fix now / fix later / accept, the three way disposition split of a ranked threat list.
Gating, requiring review for changes that move the threat picture, exempting those that don't.
Guardrail, an automated constraint making the unsafe path the hard path.
Impact, a qualitative estimate of harm: blast radius, sensitivity, reversibility, regulatory weight.
Information disclosure, exposing data to those who shouldn't see it; violates confidentiality.
Insider threat, an adversary with legitimate access, often undermodeled.
Known threats library, a curated catalog of recurring domain threats.
Likelihood, a qualitative estimate of how probable a threat is.
Living artifact, a threat model kept current as the system changes.
Misuse case, a model of deliberate (or accidental) misuse, closely related to abuse case.
Mitigate, adding a control that reduces likelihood or impact without eliminating the threat.
Motivation, what a threat actor wants; one of the three persona axes.
Pen test, an authorized simulated attack; valuable but not a substitute for design time review.
Portfolio prioritization, ranking residual risks across systems by real exploitability and blast radius.
Process, a DFD element representing your code that does something.
Prompt sheet, a reusable cue list (e.g., STRIDE per boundary) breaking blank page paralysis.
Qualitative banding, rating risk in coarse ordinal levels rather than invented numbers.
Regression guard, a test or check that fails if a fixed issue is reintroduced.
Repudiation, denying you performed an action with no way to prove otherwise; violates non repudiation.
Residual risk, the risk remaining after a control is applied, implicitly accepted.
Retrofitting, adding security after the system is built, far more expensive than designing it in.
Reversibility, whether harm from an attack can be undone.
Review template, a screen sized form for capturing a review consistently.
Right sizing, matching review depth to the risk of the change.
Risk, a threat weighted by likelihood and cost; the unit of prioritization.
Risk owner, the named person accountable for an accepted risk and its revisit.
SAST, automated source code scanning for security flaws, wired into CI.
Scaffolding, reusable artifacts making a practice cheap and consistent to repeat.
Scope (of a model), the deliberate limits of what a threat model covers.
Scope statement, an explicit declaration of adversaries, surfaces, assumptions, and time horizon covered and excluded.
Secure by design, building security in as a property of architecture from the start.
Secure default, a configuration where the safe behavior is the out of the box behavior.
Secure SDLC, a development lifecycle with security integrated throughout.
Security property, a guarantee (authentication, integrity, non repudiation, confidentiality, availability, authorization) whose violation is a STRIDE category.
Security theater, security activity that changes no real decision and reduces no real risk.
Self service, enabling engineers to run reviews and apply defaults without a security bottleneck.
Shift left, moving security activity earlier in the lifecycle, ideally into defaults.
Spoofing, pretending to be someone or something you're not; violates authentication.
STRIDE, the six category mnemonic: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
STRIDE per element, applying STRIDE to each diagram element in turn, not the system as a whole.
Structural control, a control that makes a threat impossible by construction.
Supply chain attacker, an adversary who compromises a dependency or build tool to reach you indirectly.
System of systems, an architecture whose combined attack surface includes the trust relationships between components.
Tampering, modifying data or code you shouldn't; violates integrity.
Threat, a potential bad outcome someone could cause, phrased as a concrete attacker action.
Threat actor, a person or group who might attack the system.
Threat model, a structured analysis of what can go wrong and what to do about it, whose real output is decisions.
Threat Modeling Manifesto, the community statement of values and principles, source of the four anchor questions.
Threat to decision, the capture format of a lightweight review: each threat with its disposition.
Timebox, a fixed time limit keeping a review fast and forcing prioritization.
Transfer, moving a risk's consequences to a party better positioned to hold them.
Trust boundary, a line marking where data or control crosses from one zone of trust into another.
User story, a statement of a capability from a legitimate user's perspective, inverted into an abuse case.
Verifiable control, a mitigation tied to something testable, with a regression guard.
Vulnerability, a flaw or weakness in a system that could be exploited.
Zone of control, a region of a system under one party's trust or authority.


Part 5. Why Design Security In.

Why Design Security In.
The economics are brutal and the window is short: catching a security flaw at the whiteboard costs a conversation; catching it after a breach costs a breach.

Tier: Beginner Lesson handle: A one page "why" memo for one feature, design time vs post incident cost of its worst plausible flaw, the four anchor questions answered at a high level, and plain English definitions of vulnerability, threat, and risk with an example of each.

Intuition.

Picture a structural engineer standing at a building site before a single cubic meter of concrete has been poured. She is not staring at blueprints because she enjoys paperwork. She is asking a specific, uncomfortable question: how does this thing fail? Where does load concentrate unexpectedly? What happens when the ground shifts? Which joint, if it cracks, causes the whole north wing to drop? She is doing this now, before the concrete, because the concrete is the point of no return. Once it sets, every answer to "how does this fail?" costs exponentially more to act on.

Security in software works exactly the same way, and most teams ignore it for exactly the same reason a contractor might ignore it: asking how something fails feels like pessimism when everyone is excited to build. The structural engineer is not being pessimistic. She is being cheap. Catching the problem at the question stage costs a conversation and a redline on a drawing. Catching it at the inspection stage costs a re pour. Catching it after a collapse costs lives, litigation, and the company.

Now picture a different scenario: a house where the builder, pressed for time, ran the electrical wiring through the same conduit as the water supply pipes. It works fine for years. Nobody notices. Then the pipe corrodes and leaks. The wiring shorts. Now you do not have a plumbing problem. You have a plumbing plus electrical plus fire hazard problem, and fixing it means opening every wall that the conduit runs through, which is most of the house, not just the one joint that leaked. The problem was architectural. The cost of fixing it was not proportional to the size of the original mistake; it was proportional to how much of the house had been built on top of that mistake by the time anyone noticed.

This is what retrofitting security looks like. The mistake is small at the moment it is made. The cost of remediation is vast at the moment someone decides to fix it. And there is a category of mistake, the architectural kind, that no amount of patching can fully fix, because the fundamental layout is wrong.

Threat modeling is the practice of being the structural engineer. It asks the uncomfortable question before the concrete sets, when the answer is still cheap. The rest of this lesson is the economic and conceptual case for why this matters, what the four questions are that drive the practice, and how to distinguish the three words, vulnerability, threat, and risk, that people use interchangeably and shouldn't.

What's actually happening.

The cost asymmetry of when you find a flaw.

There is a widely cited pattern in software development, rooted in decades of practitioner observation across many organizations, that the cost of fixing a defect grows substantially the later it is found. The numbers vary by context and no single authoritative study produces a universal multiplier, but the directional claim is consistent enough to treat as a working principle: a flaw caught in design costs the least; the same flaw caught in testing costs more; caught in production costs substantially more still; and caught after a breach costs the most by a large margin.

Why? Because each phase buries the flaw deeper under layers that were built assuming it did not exist.

In the design phase, the flaw has not yet influenced anything. The cost of addressing it is a conversation, maybe a revised design doc, maybe a different component choice. No code exists that encodes the flaw. No tests were written to assume it is absent. No deployment automation configured around it. No user data is structured according to the assumption that the flaw is safe.

In production, after the system has been running for months, every one of those things is true. Code encodes the flaw. Tests were written around the current behavior. Deployment pipelines depend on the current shape of the system. Contracts and integrations with other teams assume the current interfaces. Fixing an architectural security flaw in production does not mean changing one line. It often means surgically removing a load bearing assumption from a living system, and then doing the political and logistical work of convincing every system that depends on it to accept the new assumption.

And that is the best case: you find it yourself. If an attacker finds it first, you have all of the above plus an incident response, a forensic investigation, customer notifications, regulatory conversations, reputational damage, and a post mortem that ends with "we should have caught this earlier." The cost of finding a flaw after a breach is not just the fix. It is the fix plus everything the attacker already did with it.

The structural implication is simple: the highest leverage security activity available to any team is spending time on the design question before writing code. Not because good design prevents all problems, it doesn't, but because the ratio of investment to impact is nowhere better than at the whiteboard.

Why "pen test before launch" is not a strategy.

A penetration test, an authorized simulated attack where skilled researchers try to break into a system, is a valuable activity. Pen testers find real problems, produce concrete findings, and provide a form of adversarial check that purely defensive thinking cannot replicate. None of that is in dispute.

The problem is treating a pen test as the primary security gate, run once before launch. This is a strategy with two serious structural flaws.

The first flaw is timing. A pen test happens when the system is nearly done. Which means it happens when every flaw it finds is at peak cost to fix. The team has to weigh whether to delay launch (expensive), ship with known flaws (risky), or do an emergency sprint to address findings at the worst possible moment. None of these is good. The pen test finding was always cheaper before the code existed.

The second flaw is scope. A pen test can find exploitable vulnerabilities in the running system, authentication bypasses, injection points, misconfigured endpoints. What it generally cannot find, at least not without enormous effort and sometimes not at all, are architectural flaws that are not themselves exploitable in isolation but that create systemic risk. If the design decision was to put all user data in a single undifferentiated store with no isolation between tenants, a pen test might find an injection flaw that crosses that boundary. But the strategic problem, the lack of isolation, is a design decision, not a vulnerability in the usual sense. No automated tool or hands on tester will surface it as clearly as a design review that asked "what is our data isolation model and what happens when it breaks?"

Pen tests also happen once (or on some schedule), which means they represent a snapshot of the system at the time of the test. Threat modeling is meant to be a living practice, re engaged whenever the system changes in ways that shift the threat picture. A pen test cannot substitute for that continuity.

Use pen tests. Use them for what they are good at. But build your security posture on design time thinking, not on finding problems when they are already expensive.

The four anchor questions.

The Threat Modeling Manifesto, a community produced statement of values and principles for the practice, frames the entire activity around four questions. These questions are simple enough to memorize and deep enough to drive any review, whether you are spending thirty minutes on a single feature or several days on a new system.

What are we building?

This is the grounding question. Before you can ask what can go wrong, you need a shared, honest picture of what the system is: what it does, what data it handles, who uses it, what it depends on, and where it connects to things outside your control. This question sounds obvious and is routinely skipped. Teams that skip it discover partway through a review that different people had different mental models of the system, and the interesting threats live in the gap between those models. The output of this question is a picture, typically a simple diagram showing data moving through the system, not a prose description. Prose descriptions let people read past ambiguity. A diagram forces it into the open.

What can go wrong?

This is the adversarial question. Given the thing you just described, what could an attacker make it do that you did not intend? What could go wrong by accident? What assumptions does your design rely on that turn out to be wrong? This question has a tendency to produce either a flood of undifferentiated worries or complete silence, depending on the team. Later rungs introduce structured techniques, particularly STRIDE, for breaking the blank page paralysis. At this rung, the key insight is simply that the question must be asked explicitly, by someone wearing the attacker's hat, before the design is complete.

What are we going to do about it?

This is the decision question. For each thing that can go wrong, you need a choice: fix it now, fix it later, transfer the risk, or consciously accept it. "We will address security" is not an answer to this question. "We will parameterize all database queries, rate limit this endpoint, and accept the risk of this low likelihood scenario because the blast radius is small" is an answer to this question. The output here is a set of decisions, not a set of worries.

Did we do a good enough job?

This is the retrospective question, asked after the previous three. It is a check against the common failure mode of going through the motions, filling out a template, calling it done, and filing it. It asks: did the review actually change any decisions? Did we look at this system honestly, or did we look at the system we wished we were building? Did we cover the most important surfaces? Is the model still accurate given what we learned during implementation? This question is what distinguishes a living practice from security theater.

These four questions do not require any particular tool, framework, or methodology. They can be worked through in a meeting room with a whiteboard or in a document that takes twenty minutes to write. They are the minimum viable practice. Everything else is scaffolding around these four questions.

Vulnerability vs threat vs risk, a spectrum of abstraction.

These three words get used interchangeably in casual conversation and in a lot of security writing. Using them interchangeably is not just imprecise, it actively poisons prioritization, because the three things are at different levels of abstraction and carry different implications for what you do next.

Vulnerability is a property of your system. It is a flaw or weakness, something about your design, code, configuration, or dependencies that could be exploited. Vulnerabilities are things you own. You can discover them, fix them, or accept them. They exist whether or not anyone ever tries to exploit them. "Our password reset endpoint does not rate limit reset requests" is a vulnerability.

Threat is a potential bad outcome caused by an attacker. It is best phrased as a specific adversary action against a specific part of your system. Threats require both a vulnerability and a party willing to exploit it. They are about the attacker's interaction with your system. "An attacker sends thousands of password reset requests for targeted accounts, exhausting reset tokens and locking out legitimate users" is a threat. Notice that it names an action, an agent, a target, and an outcome. Vague worries, "our password system could be attacked", are not threats in the useful sense. A concrete, actionable threat names who does what to which part of your system and with what result.

Risk is a threat weighted by how likely it is and how much it would cost if it happened. Risk is the decision input. Two threats may both be real, but if one is highly likely and catastrophic in its impact and the other is nearly impossible and trivially reversible, they deserve very different treatment. Risk is what you prioritize. Risk is what you accept or refuse. "An attacker sends thousands of password reset requests" might be a high likelihood, medium impact risk for a consumer authentication endpoint, or a low likelihood, high impact risk for a rarely used enterprise admin portal, depending on who your attackers are and what data is behind the door. The same threat; very different risk profiles.

The reason confusing these three matters: if you treat everything as "a security issue" without distinguishing the layer, you will end up doing one of two things. Either you will spend enormous energy patching low risk vulnerabilities because they feel concrete, while leaving high risk architectural decisions unaddressed because they feel vague. Or you will generate a long list of vague threats, call them all "medium," and do nothing useful with the list because there is no decision attached to any item.

Keeping the three concepts separate forces discipline: first name the vulnerability (what is wrong with our system), then name the threat (what would an attacker do with it), then estimate the risk (how much does this actually matter), then decide (what are we going to do). This is a pipeline, not a synonym.

Output is decisions, not a document.

This bears stating plainly because the failure mode is ubiquitous: threat modeling is frequently done to produce a document. The document gets filed. The document does not change anyone's behavior. The document gets read by no one except the security team during an audit. This is security theater, the appearance of rigor without the substance.

The output of threat modeling is decisions. Which design choices are we making or changing because of what we found? Which threats are we accepting and who owns that decision? Which mitigations are we building and how will we verify they work? These decisions may be recorded in a document, but the document is a record of decisions, not the goal in itself.

This distinction has practical consequences. A useful threat model is one where, at the end of the session, you can point to at least one design decision that changed, one risk that was consciously accepted with a named owner, or one mitigation that is now on someone's work list. A threat model that produces only "here is a list of concerns we might address someday" has produced a document, not decisions.

The workflow (copy this).

Use this workflow the first time you do this for any feature. It takes roughly thirty minutes.
Pick one feature. Choose something real that your team is designing or recently designed. Limit scope ruthlessly: one feature, one data flow, one interesting decision. Broad scope at this stage produces vague outputs. A tight feature produces concrete ones.
State the worst plausible flaw in plain English. Sit with the feature for a few minutes and ask: if this feature went wrong for a user because of something an attacker did, what would that look like? Write one sentence. Not a comprehensive list, just the one thing that, if it happened, would be genuinely bad. "An attacker could impersonate another user and see their data" is a good example. "Security issues" is not.
Estimate the cost difference between finding this flaw now versus after an incident. You do not need numbers. Use rough categories: what would it take to fix this at the design stage (a different design decision, a meeting, a changed data model)? What would it take to fix this after a breach (incident response, forensic investigation, customer notification, regulatory engagement, emergency patch, reputational damage, possible litigation)? Write a sentence for each. The contrast is the point.
Answer the four anchor questions at a high level. One to three sentences each. What are we building, precisely? What is the worst thing that can go wrong (expand from step 2)? What are we doing or going to do about it? How will we know we did enough?
Name one vulnerability/threat/risk triple. Pick the flaw from step 2. State it as a vulnerability (what is wrong with the system), a threat (what an attacker would specifically do), and a risk (how likely, how bad). Use plain English. One sentence each. This forces you to actually distinguish the three concepts rather than conflating them.

Produce the artifact.

This is the "why memo", a one page document you can produce for any feature in under an hour. Fill it out for the feature you chose above.

Pitfalls.

Pitfall 1: Treating the memo as the goal
The tell: you write the memo, file it, and consider the security work done. No design decision changed. No one acts on any finding.
Fix: Before closing any review session, ask explicitly: "What decision did this change?" If the answer is nothing, either the feature genuinely has no interesting threat surface (fine, say that) or the review was insufficiently adversarial (more common). The output is a decision, not a document.

Pitfall 2: "Security is the security team's job"
The tell: engineers on the feature team treat the memo as something they fill out to satisfy a compliance gate, not something they own. The security team is expected to produce all the findings.
Fix: The people who designed the feature know it best and are most capable of finding its flaws. The security team's job is to consult, to bring patterns and broader context, and to review, not to do the design time threat work on behalf of engineers who are closer to the system. Threat modeling is not a security team activity. It is a design activity.

Pitfall 3: Conflating threat and vulnerability
The tell: your "threats" section is a list of vulnerabilities, "SQL injection risk," "weak session tokens," "missing input validation", with no attacker, no action, and no outcome.
Fix: For each item, ask: who does what to which part of our system, and with what result? A vulnerability becomes a threat when you can state it as an action. "An attacker sends crafted input to the search endpoint to exfiltrate rows from the database via SQL injection" is a threat. "SQL injection risk" is a vulnerability that has not yet been turned into a threat.

Pitfall 4: Assuming a scanner or pen test substitutes for design thinking
The tell: the team points to their automated security scanning and scheduled pen tests as the reason a design time review is unnecessary.
Fix: Scanners and pen tests find exploitable vulnerabilities in code and running systems. They cannot find architectural decisions that are not themselves exploitable but create systemic risk. They find things when they are expensive to fix. Design thinking finds things when they are cheap to fix. These activities are complements, not substitutes.

Pitfall 5: Doing the review after the code is written
The tell: the team schedules the "threat model session" in the sprint after the feature ships to production, as a retrospective exercise.
Fix: A retrospective threat model is still useful, it can find things to address in the next sprint, but it has already paid the full cost of late discovery for anything it finds. The design phase, before substantial code is written, is when the review has the highest leverage. Build the habit of doing at least the why memo before the first line of implementation.

Pitfall 6: Over investing in a trivial feature
The tell: a team spends three hours on a threat model for a read only, publicly accessible documentation page with no authentication and no user data.
Fix: Match the depth of the review to the threat surface. A feature with no sensitive data, no authentication, no external inputs beyond a URL, and no meaningful blast radius does not need a lengthy exercise. Right sizing means giving serious attention to features with serious threat surfaces, new authentication flows, new data stores, new integrations with external services, and lightweight treatment to features where the realistic worst case outcome is trivial.

Terms used.
Vulnerability, a flaw or weakness in a system that could be exploited; a property of your system that you own and can fix or accept.
Threat, a potential bad outcome caused by an attacker, best phrased as a specific adversary action against a specific element of your system, naming who does what to which part and with what result.
Risk, a threat weighted by how likely it is and how much it would cost; the decision input that drives prioritization.
Threat model, a structured analysis of what can go wrong with a system and what to do about it, produced before or alongside building rather than after; its real output is decisions, not a document.
Anchor questions, the four questions that frame the entire practice: what are we building, what can go wrong, what are we going to do about it, did we do a good enough job; associated with the Threat Modeling Manifesto.
Threat Modeling Manifesto, a community statement of values and principles for the practice, widely cited as the source of the four anchor questions.
Retrofitting, adding security to a system after it is built; far more expensive and often architecturally impossible to do well compared to designing it in from the start.
Pen test (penetration test), an authorized simulated attack to find exploitable flaws; valuable but, when done only late, finds problems when they are most expensive to fix and cannot find architectural design flaws.
Attack surface, the sum of all points where an attacker can interact with or affect a system, including inputs, dependencies, and assumptions.
Security theater, security activity that produces reassurance and artifacts but changes no real decision and reduces no real risk.
Design phase, the point in development before substantial code is written, where threat model decisions are cheapest to act on.
Attacker mindset, the habit of looking at any feature and asking what someone could make it do that was not intended.

Going deeper.

Read:
The Threat Modeling Manifesto (threatmodelingmanifesto.org), the primary source for the four anchor questions and the values behind the practice. Read the full text, not just the summary. The values section is more useful than the principles at this stage.
Adam Shostack's Threat Modeling: Designing for Security is the standard book length treatment; Chapter 1 makes the economic case in more depth. You do not need to read the whole book before moving to the next rung.

Practice:
Produce the why memo for a second feature, ideally one that is currently in design on your team. Notice what is easy and what is hard. The hardest part for most people is the four anchor questions: the first question ("what are we building") reveals gaps in your own mental model of your system, and the second ("what can go wrong") confronts blank page paralysis.
After writing two memos, compare them. Is the vocabulary getting more precise? Is it easier to distinguish the vulnerability from the threat from the risk in the second one than the first?

Bridge to Rung 2:
You have just answered the four anchor questions at a high level, and you have noticed that the second question, "what can go wrong?", is hard to answer without a concrete picture of the system. You were working from a mental model, which means you were probably working from the parts of the system you understood well and skipping the parts you understood less well. That is where most interesting threats live.

Rung 2 is about fixing that: drawing a scoped data flow diagram with the four element types, external entities, processes, data stores, and data flows, and overlaying the trust boundaries where threats concentrate. Once you have drawn the system rather than described it, the second anchor question becomes dramatically more tractable. Threats are not distributed evenly across a system; they cluster at the boundaries where data crosses from one zone of trust into another. The diagram makes those boundaries visible. Without it, you are threat modeling from memory, and memory is optimistic.


Part 6. Drawing The System.

Rung 2, Drawing the System.
Your threat model is only as good as your picture of the system: a scoped data flow diagram is the shared map that makes every threat hunting conversation possible.

Tier: Beginner Lesson handle: A one page data flow diagram for one feature using only the four element types, with every trust boundary overlaid and a one sentence note per boundary naming what is trusted on each side and the direction data crosses.

Intuition.

Think about two ways you could represent a city's transit system.

The first is a satellite photograph. It's accurate. You can see every rail tie, every patch of gravel, every overhead wire. What you cannot do is read it quickly, not when you're standing on a platform trying to figure out how to get from the financial district to the airport in under forty minutes. The photograph is a faithful representation of reality, but it is nearly useless as a navigational tool because it refuses to simplify.

The second is a subway map. Every line is smooth and straight. Stations that are physically a kilometer apart look equidistant from ones that are actually adjacent. Bodies of water are decorative gestures, not true coastlines. The map lies about geography constantly, and yet it is exactly what you need, because it shows the thing that matters: where can I go, how do I get there, and where do the lines connect?

A data flow diagram is a subway map for your software. Its job is not to show deployment topology, container orchestration, or which engineers own which microservices. Its job is to show how data moves: where it starts, what transforms it, where it rests, and, most critically, where it crosses from one zone of trust into another.

Those crossings are the customs checkpoints. Picture an international airport. Your luggage leaves your hands at check in (one zone), passes through the airline's baggage handling (another zone), crosses the international boundary where customs officers may inspect it (a third zone), and eventually lands in the destination country's baggage claim where you pick it up again (a fourth zone). At each crossing, a different party has authority over what happens. At each crossing, new rules apply. At each crossing, someone could interfere, mislabel a bag, insert contraband, swap tags. Nobody worries about tampering with the luggage while it's in your own home because you control that zone. The interesting problems all happen at the boundaries.

That is the mental model for this entire lesson. We are not drawing to be comprehensive. We are drawing to locate the boundaries, because that is where attackers live, and that is where your controls need to be.

What's actually happening.

The four DFD element types.

A data flow diagram has exactly four kinds of things. Every threat model notation you'll encounter builds on these four, even when it invents new symbols. Learning them cleanly now means you can pick up any notation later without being confused.

External entity. An external entity is a person or system that is outside your control. Outside your control means you cannot dictate its behavior, you cannot see its source code, you cannot deploy changes to it, and you cannot assume it tells the truth. A user's browser is an external entity. A third party payment processor is an external entity. Another team's API that you call but do not own is an external entity. Your own mobile app running on a user's phone is an external entity, you wrote the code, but once it's on someone's device, you no longer control the environment it runs in.

The test for whether something is an external entity is simple: if an attacker could take control of it and send you whatever they wanted, would you notice? If yes, it's external.

Draw external entities as rectangles (or, in some notations, doubled rectangles). Label them with a noun that names the actor or system.

Process. A process is your code doing something. A backend API service is a process. A serverless function is a process. A background job that runs nightly to expire tokens is a process. A queue worker that consumes messages is a process. The word "process" here doesn't mean an OS level process, it means a unit of computation that transforms or routes data. You own it, you can inspect it, and you can change it.

Draw processes as circles or rounded rectangles. Label them with a verb phrase: "validate payment", "issue JWT", "export report".

Data store. A data store is where data rests when it's not moving. A relational database is a data store. A Redis cache is a data store. A message queue is a data store (data sitting in the queue waiting to be consumed). An S3 bucket is a data store. A local file your application writes to disk is a data store. The key property is persistence, even briefly, rather than the technology.

Draw data stores as two parallel horizontal lines (open ended rectangle, like a barrel viewed from the front). Label them with a noun: "user accounts DB", "session cache", "audit log".

The shape of what actually sits in a data store, this is what "reset tokens table" means concretely.

Data flow. A data flow is data moving between any two of the above elements. It's the arrow connecting them. An HTTP request from a browser to your API is a data flow. Your API querying the database is a data flow. A webhook notification arriving from a third party service is a data flow. The arrow's direction tells you which way the data moves.

Important: label the arrow. Don't just draw lines. "POST /login with credentials", "JWT", "SQL query + params", "query result rows", these labels are where a lot of threat thinking happens. When you label a flow "user password (plaintext)", you've already surfaced a finding before you've formally run any analysis.

Those four types are all there is. External entities, processes, data stores, data flows. Every threat modeling diagram in this guide will use exactly these four elements.

Modeling the system as designed, not the org chart or deployment topology.

Here is the mistake nearly every first time modeler makes: they draw what they can see rather than what matters.

What you can see includes: the Kubernetes pods and how they're networked together; the teams that own each service; the infrastructure diagram from the architecture review; the AWS VPC layout.

What matters for threat modeling is different: who sends what data to whom, what transforms it, and where it rests.

The deployment topology is not irrelevant, it becomes relevant when you think about network level threats at rung seven or eight. But at this stage, drawing containers and pods will drown the diagram in operational detail while obscuring the question you actually need to answer: at which seams does data leave a zone where you trust it and enter a zone where you don't?

An org chart is even more misleading. Team A owns services X, Y, and Z, but services X and Y might handle only internal administrative data while Z handles payment information that crosses into a card network. The org chart treats X, Y, and Z as equivalent. Your DFD will show immediately that Z is categorically different.

So when you sit down to draw: ignore infrastructure. Ignore ownership. Ask only: where does data come from, what code touches it, where does it go, and where does it rest? That's the diagram.

Scoping, feature sized, not company sized.

The second mistake is scope inflation. You're asked to threat model the "checkout flow" and you end up drawing the entire e commerce platform, including the recommendation engine, the warehouse fulfillment system, and the customer support portal.

A diagram that won't fit on a page will not be read, reasoned about, or maintained. It will be filed and forgotten. The purpose of drawing is to create a shared artifact that a small group of people can argue over in real time, pointing at specific elements and flows. That requires it to be readable at a glance.

The rule is: one feature, fits on one page. If you're modeling "user password reset," your diagram should contain: the user's email client or browser, your API endpoint that receives the reset request, your email delivery service, the token store, the user accounts database, and the flows between them. That's it. The search feature doesn't belong here. The billing service doesn't belong here unless the reset flow touches it, which it shouldn't.

Scope is also honest. When you intentionally leave something out of a model's scope, you write that down. "This model covers the password reset flow only; it does not cover session invalidation on other devices after a reset, which should be modeled separately." That sentence is doing real work, it prevents people from assuming the model covers things it doesn't, and it flags a follow on modeling task.

If a single feature is genuinely too large, decompose it. "Checkout" becomes "add to cart," "enter payment information," and "process payment and confirm." Model each piece separately if needed. Correctness matters more than comprehensiveness in a single diagram.

Trust boundaries as the high value overlay.

Once you have the four element diagram drawn, you overlay the trust boundaries. This is the layer that turns a pretty picture into a security instrument.

A trust boundary is a line you draw across the diagram marking where data or control crosses from one zone of trust into another. "Zone of trust" means: the collection of things controlled by the same party, running in the same security context, operating under the same authority.

Here are the canonical trust boundaries you will encounter in nearly every web application:

Browser to server. The user's browser is outside your control. The server is inside your control. Every HTTP request the browser sends crosses this boundary. This is the original attacker controlled input, someone hostile can fire any request they want at your server, with any headers, any body, any cookies. The server should never trust the browser unconditionally. Controls that belong at this boundary: authentication, input validation, CSRF protection, rate limiting.

Service to external API. When your backend calls a third party API, a payment processor, an SMS gateway, an identity provider, data flows out of your zone and into theirs, and responses flow back. The response from that API is attacker influenced the moment you consider what happens if that third party is compromised, or if someone can manipulate DNS, or if the API returns malformed data. This boundary is frequently under protected because engineers feel that an API they chose is "trusted." The question is not whether you chose them. The question is whether you validate what comes back.

Application to database. Your application code talking to its own database crosses a trust boundary, though it's subtler. The database is often implicitly trusted, it's "ours", but the data in it came from somewhere. A user injected a malicious payload three months ago and it's sitting in a row in that table. Your process is about to read it back out and do something with it. The flow from the database to the process carries attacker influenced data. This boundary matters primarily for injection vulnerabilities and for the question of which processes get read vs. write vs. admin level access to the store.

Service to service. In microservice architectures, services call each other. An internal call from Service A to Service B crosses a trust boundary even though both are "internal." If Service A is compromised, can it make Service B do anything it wants? If so, you have no meaningful internal boundary, you have one large zone that fails together. Meaningful boundaries here mean: Service B authenticates the caller, not just trusts the network.

Privilege change within a single process. This one surprises people. A single process can cross a trust boundary internally, when it escalates from a low privileged operation to a privileged one. Reading from a config file is low privilege. Using the contents of that config file to run a shell command is a privilege escalation. The trust boundary is the line between "data I read" and "code I execute" or "commands I run." This is the family of vulnerabilities behind injection attacks.

Mark each trust boundary on the diagram as a dashed line. Label it. The label should name what each side represents: "browser (attacker controlled) server (owned)". That label is a tiny decision, you've declared what you trust on each side, which is exactly what you'll challenge when you run STRIDE on the flows that cross it.

Why threats cluster on boundary crossing flows.

Here is the key insight this lesson is building toward, and it's worth stating plainly before you proceed to the workflow.

When you look at the history of real world exploits, SQL injection, cross site scripting, broken authentication, server side request forgery, insecure deserialization, nearly all of them have the same anatomy: data under attacker influence crossed a trust boundary and was not adequately validated or handled by the receiving side.

SQL injection: attacker controlled input from the browser crosses the browser to server boundary, then crosses the application to database boundary embedded in a query without proper separation of code from data.

Cross site scripting: attacker controlled content crosses the browser to server boundary, gets stored, and then crosses the server to browser boundary later and executes in a victim's browser.

Broken authentication: a request crosses the browser to server boundary claiming to be from a legitimate user. The server fails to verify the claim. The attacker has crossed a boundary without real credentials.

Server side request forgery: an attacker sends a URL to your server. Your server, behind the firewall, fetches that URL. Now the attacker has leveraged a boundary crossing, server is more trusted than browser, to reach internal resources the attacker could never directly contact.

This is not coincidence. Boundaries are the places where data changes hands, where assumptions about the data's source shift, where the receiving side may not know what the sending side knew. They are structurally the most dangerous places in any system.

This is why you overlay the boundaries before you hunt for threats. The boundaries are your checklist. Every arrow that crosses a boundary is a candidate for scrutiny. Not every crossing will have a live threat, but every interesting threat will involve a crossing.

The workflow (copy this).

This seven step process takes about thirty to sixty minutes for a typical feature the first time you do it, and ten to twenty minutes once you've done a few dozen.

Step 1: Pick the feature and write a one line scope statement.

Name the feature. Write exactly one sentence that says what it includes and, if there are obvious adjacent things that might get dragged in, what it explicitly excludes. Example: "This model covers the password reset flow: requesting a reset, receiving the email, using the link to set a new password. It excludes session invalidation and notification preferences."

Post this at the top of the diagram. When the conversation drifts during review, point at the scope statement.

Step 2: List every external entity that touches this feature.

Ask: who or what sends data into this feature, or receives data from it, that is outside my control? Write them down as a list before drawing anything. Common answers: end user browser, mobile app, third party OAuth provider, external webhook sender, email delivery service, admin dashboard (if operated by a different team or context), another team's API.

Don't argue yet about whether something is "inside" or "outside." If you're uncertain, put it on the external entity list. You can always demote it later. The cost of missing an external entity is much higher than the cost of including an extra one.

Step 3: List your processes.

What code runs as part of this feature? List the services, functions, or jobs that transform or route data. Don't list every microservice in your platform, list only the ones that participate in this feature's data flows. Typical answers for a password reset: reset request API endpoint, token generation logic, email dispatch job or function, token validation endpoint, password update logic.

If two of these run in the same service and under the same security context, you can represent them as one process in the diagram with sub labels, or as two circles connected by an internal flow. Either is fine. Keep readability in mind.

Step 4: List your data stores.

Where does data rest during this feature's execution? Be specific about what data and what store: user accounts table in the primary relational DB, reset tokens table (same DB or separate?), rate limit counters in Redis, email delivery queue. Every persistence point is a data store.

Also ask: does this feature read from any store that was written to by a different part of the system? If your reset flow reads user records that were written by the registration flow, that data store is shared and the data in it reflects attacker choices made during registration.

Step 5: Draw the flows.

Connect the elements with labeled arrows. The label on the arrow answers: what data specifically is moving, in which direction? At minimum, label the noun (token, credentials, reset link, query result). Where relevant, add context: "reset token (plaintext, in URL query param)" is a much more useful label than "token," because you've already surfaced an information exposure question.

Don't draw bidirectional arrows yet. Separate each direction into its own arrow. "Request" and "response" are two different flows with different data and different trust properties.

Check: can you trace a complete path from an external entity through your processes to data stores and back? If a path is missing, you're missing an element or a flow.

Step 6: Overlay the trust boundaries.

Draw dashed lines across the diagram, grouping elements by zone of trust. Label each line with a note on what each side represents. A typical diagram for a web feature will have two to four boundaries.

Now write a boundary table, a separate short table listing each boundary, what's trusted on each side, which flows cross it, and the direction of crossing. This table becomes your primary checklist in the next rung when you run STRIDE.

Check: is there any flow that crosses a boundary without you noticing? If yes, add a boundary line or reclassify one of the elements. There should be no surprise crossings.

Step 7: Sanity check, does it fit on a page?

Print it or zoom out. Can you see the whole thing without scrolling? Can someone unfamiliar with the feature orient themselves in sixty seconds? Can you point at any element and someone else immediately understands what it represents?

If no to any of these: cut scope, merge closely related processes that add no analytical value by being separate, or split the feature into two models. A model that no one reads has zero security value.

Produce the artifact.

Below is a template you can fill in. The ASCII art is deliberately rough, the diagram's value is in what it represents, not in its visual polish. Draw it in whatever tool your team uses (a whiteboard, a text file, a diagramming tool) and convert it into a shared, living document.

This is the artifact you hand to the next conversation, design review, or threat modeling session. Every analysis from rung 3 onward uses this as its starting point.

Pitfalls.

Pitfall 1: Drawing the whole architecture instead of one feature.
The tell: your diagram has more than a dozen elements, covers multiple distinct user journeys, and includes services that don't directly handle the data flows for your chosen feature.
Fix: pick the smallest meaningful slice of the system that produces user visible value on its own. Write the scope statement first, before drawing anything. Use it as a filter: if an element is not reachable by tracing data flows from the feature's entry point, leave it out.

Pitfall 2: Drawing deployment topology instead of data flows.
The tell: your diagram has VPCs, availability zones, load balancers, and container images but no labels on the arrows and no sense of what data is actually flowing where.
Fix: start with a blank page and ask only the data questions, where does the data come from, what code touches it, where does it go, where does it rest? Infrastructure details can be added as annotations if they're relevant to a specific trust boundary, but they should never be the skeleton of the diagram.

Pitfall 3: Forgetting internal boundaries.
The tell: you've drawn the browser to server boundary and stopped, treating everything behind the server as a single trusted zone.
Fix: after drawing the obvious external boundary, ask explicitly: "If an attacker compromised Service A in this diagram, what could they make Service B do?" If the answer is "anything," you're missing a boundary. Ask the same question about the application to database relationship: "If attacker controlled data is in the database, what happens when we read it back out?"

Pitfall 4: Treating a trust boundary as a wall rather than a checkpoint.
The tell: you draw the boundary and write "firewall here" or "auth here" and consider the boundary handled.
Fix: a boundary is not a control, it's the location where controls need to be applied. Writing "auth here" is a reminder that auth needs to happen, not evidence that it does. The controls themselves get documented in the threat to mitigation work at rungs 5 through 7. For now, the boundary is a marker, and you label it with what's trusted on each side, not with what you hope will protect it.

Pitfall 5: Omitting the boundary overlay entirely.
The tell: you have a complete four element data flow diagram but no dashed lines and no boundary table. The diagram shows what the system does but gives no guidance on where to focus.
Fix: treat the boundary overlay as mandatory, not optional. A DFD without trust boundaries is a system description. A DFD with trust boundaries is a threat model input. Do not finish step 6 of the workflow until every trust boundary crossing flow is labeled and tabulated.

Pitfall 6: Over detailing one corner while leaving others vague.
The tell: the payment processing corner of your diagram has ten elements and twelve flows with detailed labels, while "user authentication" is a single box with unlabeled arrows.
Fix: aim for consistent granularity across the whole diagram. If the auth subsystem is relevant to this feature, detail it enough to be useful. If it genuinely doesn't participate in this feature's scope, cut it. Uneven detail hides assumptions, the under specified corner is usually where something important is being glossed over.

Terms used.
Data flow diagram (DFD): A simple picture of how data moves through a system, built from four element types, used as the shared notation of threat modeling.
External entity: A DFD element representing a person or system outside your control, such as a user's browser or a third party API, whose behavior you cannot constrain.
Process: A DFD element representing your code that does something: a service, function, job, or any computation that transforms or routes data.
Data store: A DFD element representing where data rests, such as a database, cache, file, queue, or any persistence point.
Data flow: A DFD element representing data moving between other elements, drawn as a labeled arrow indicating what data moves and in which direction.
Trust boundary: A line marking where data or control crosses from one zone of trust into another; the location where nearly every interesting threat lives and where controls need to be placed.
Zone of control: A region of a system under one party's trust or authority; trust boundaries separate zones of control from one another.
Attacker controlled: Any data or behavior an adversary can influence, including everything that crosses an inbound trust boundary regardless of what UI constraints the attacker has bypassed.
Scope (of a model): The deliberate limits of what a threat model covers, which feature, which surfaces, which adversaries, which time horizon, along with an explicit statement of what it excludes.

Going deeper.

Read:
The Microsoft Threat Modeling Tool documentation describes a notation for DFDs that is consistent with what this lesson teaches, using the same four element types with a specific visual language. Reading it will give you a concrete reference implementation to compare against your own diagrams.

Adam Shostack's writing on threat modeling, and the documentation accompanying the Threat Modeling Manifesto, both describe the DFD as the recommended starting artifact, with explanations of why other representations (deployment diagrams, architecture diagrams) fail to surface the right questions.

Practice:
Take a second feature from the same system you just modeled, ideally one that shares a data store with your first model, and draw its DFD separately. Notice which trust boundaries appear in both models. Notice which data stores are shared. This overlap is where inter feature threats live: a weakness in how one feature writes to a shared store can be exploited by a different feature's read path.

After that, take an existing system you know well and draw the DFD without looking at any documentation. Then compare it to what you know the system actually does. The gaps between your mental model and the real diagram are your risk inventory.

Bridge to Rung 3:
You now have a labeled data flow diagram with trust boundaries overlaid and a boundary table. That table is the exact input STRIDE needs. Rung 3 takes each element type in your diagram and applies the six STRIDE categories, Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege, as prompts to generate concrete attacker action threats. The diagram you just drew is not background work; it is the artifact rung 3 operates on. Every boundary crossing flow in your table becomes a row in a threat list. That's the next step.


Part 7. Stride What Can Go Wrong.

STRIDE, A Vocabulary for What Can Go Wrong.
Blank page paralysis is the real enemy: STRIDE gives you six concrete lenses you rotate over every element in your diagram, turning "what can go wrong?" from an open ended question into a structured prompt set.

Tier: Novice Lesson handle: For one trust boundary, a STRIDE pass over the elements it touches, one concrete attacker action threat per applicable category, with explicit notes on any category judged not applicable and why, at least four categories populated.

Intuition.

Imagine you are a safecracker hired to break into a vault, legally, for a security audit. You walk up to the vault and stare at it. Your brain, flooded with possibilities, goes blank. Where do you even start? The combination lock? The hinges? The floor underneath? The guard who hands you the key?

Now imagine someone hands you a laminated card with six questions:
Can I pretend to be someone I'm not to get in?
Can I change what's inside without anyone knowing?
Can I deny I was ever here?
Can I see what's inside without permission?
Can I lock everyone else out?
Can I get deeper access than I was supposed to have?

Suddenly you have a starting point. You work through the card methodically. Some questions turn out irrelevant for this particular vault. Others open up three possible attack approaches each. You stop staring at the blank wall and start generating real findings.

That is exactly what STRIDE does for software systems. It is not a magic algorithm that finds every vulnerability. It is a prompt deck, a deliberate forcing function that breaks blank page paralysis by giving you six concrete lenses to rotate over each element in your data flow diagram, one at a time.

The analogy extends further. The safecracker's card doesn't promise that if you ask all six questions you have definitively checked every possible attack. Maybe the vault has a gas leak vulnerability that none of the six questions surface directly. But the card ensures you don't miss the obvious stuff, and it gives you a shared language to use with your team: "I checked the hinges, question two, tampering, no finding. But question one, spoofing, the guard's shift change is a real problem."

That shared language is the other thing STRIDE gives you. Before STRIDE (or any threat taxonomy), security conversations in design reviews tended to be impressionistic: "I just feel like this is risky," or "have you thought about security?" With STRIDE, you can say "the authentication token on this flow has a spoofing exposure because." and everyone in the room knows what terrain you are describing.

What's actually happening.

The six categories and the property each violates.

STRIDE is a mnemonic, and each letter names both a category of attack and implicitly names a security property whose violation it represents. Understanding both sides, the attack and the property, makes the categories stick and helps you recognize when a finding belongs in one bucket rather than another.

S, Spoofing / Authentication

Spoofing means pretending to be something or someone you are not. An attacker spoofs when they forge a cookie to claim they are a different user, when one service impersonates another service's identity in an API call, when a malicious process poses as the legitimate payment processor, or when a phishing page impersonates your login screen to harvest credentials before forwarding the real request.

The property being violated is authentication, the guarantee that "you are who you say you are." Every external entity on your diagram has an identity the rest of the system trusts. Every service to service call assumes the caller is who the token says it is. Spoofing attacks target that assumption directly.

What makes spoofing interesting to model is that the question is always: what does the target component use to verify identity, and can an attacker forge, steal, or replay it? Session tokens, API keys, client certificates, source IP addresses, shared secrets, all of these can be spoofed in different ways, and the concrete threat should name which mechanism is at risk.

T, Tampering / Integrity

Tampering means modifying data or code you should not be able to modify. An attacker tampers when they alter a request in transit to change a price or a quantity, when they modify a record in a database their privileges should not cover, when they replace a binary on disk before it is executed, when they inject content into a log so an audit trail is misleading, or when they flip a bit in a JWT payload before the signature is checked.

The property being violated is integrity, the guarantee that "data and behavior are what they are supposed to be." Unlike spoofing, which is about identity, tampering is about the contents of what flows between identities.

Tampered data is particularly insidious because it often looks completely legitimate to the receiving system. If the signature check is missing, the database blindly trusts the modified price. The concrete threat phrasing should specify what data gets modified, at what point in the flow, and what the downstream consequence is.

Rewriting the role claim before verification is exactly the integrity violation the T category names.

R, Repudiation / Non repudiation

Repudiation means denying that you performed an action, with no reliable way for the system to prove otherwise. An attacker repudiates when they make a financial transaction and then claim they never initiated it, when they delete records and the audit log was also deletable, when they perform an action under someone else's credentials so the trace points to the victim, or when weak logging means the system cannot reconstruct what happened.

The property being violated is non repudiation, the guarantee that "actions can be attributed to their actor and proven." This is the STRIDE category that most often gets skipped because it feels abstract or legal rather than technical. That is a mistake. Repudiation failures mean fraud cannot be detected, attacks cannot be forensically attributed, and support disputes cannot be resolved. In financial, medical, or compliance sensitive systems, repudiation is one of the most costly threat categories.

The concrete threat for repudiation usually involves some combination of: the actor can perform an action, the logging of that action is missing or inadequate, and/or the log itself can be altered. All three components matter.

I, Information Disclosure / Confidentiality

Information disclosure means exposing data to parties who should not see it. An attacker causes information disclosure when they extract a user's credentials from an error message, when they enumerate account IDs through a poorly designed API, when they read another tenant's data in a multi tenant system due to a missing authorization check, when they intercept traffic on an unencrypted channel, or when a verbose stack trace reveals internal architecture.

The property being violated is confidentiality, the guarantee that "data is only visible to those permitted to see it." This is one of the most commonly surfaced threat categories because it is concrete and resonates with both engineers and non technical stakeholders. Almost every data flow and data store will have at least one information disclosure threat worth noting.

What makes information disclosure threats rich to model is the spectrum of sensitivity. Disclosing a public product ID to an unauthenticated user is usually irrelevant. Disclosing another user's email address is a privacy concern. Disclosing a session token is catastrophic. The concrete threat should name the data and the sensitivity, not just say "data could leak."

D, Denial of Service / Availability

Denial of service means making a system or resource unavailable to legitimate users. An attacker causes denial of service when they flood an endpoint with requests it cannot serve fast enough, when they exhaust a connection pool so legitimate requests queue indefinitely, when they craft inputs that trigger catastrophic backtracking in a regex, when they consume all available disk space with log spam, or when they repeatedly lock accounts to block legitimate logins.

The property being violated is availability, the guarantee that "the system is accessible when users need it." DoS threats tend to be underweighted in threat models because engineers associate them only with large scale volumetric DDoS attacks, which feel like someone else's problem (the CDN, the load balancer). But application layer denial of service, the kind that comes from an expensive query, a missing rate limit, or a resource that can be exhausted per user, is a real design concern and belongs in the model.

The concrete threat should identify what resource is being exhausted and what trigger an attacker can pull to exhaust it. "An unauthenticated caller can hit the PDF generation endpoint with a large malicious file and consume all worker threads" is actionable. "The service could get DDoSed" is not.

E, Elevation of Privilege / Authorization

Elevation of privilege means gaining capabilities or access beyond what you are permitted. An attacker elevates privilege when they manipulate a parameter to act as an admin, when they exploit a bug in an authorization check to read another user's private data, when they abuse a service account's overly broad permissions to reach a resource it was never meant to touch, when they leverage a dependency vulnerability to execute arbitrary code with the process's privileges, or when they chain a lower severity vulnerability with a higher severity one to reach something they otherwise could not.

The property being violated is authorization, the guarantee that "authenticated actors can only do what they are permitted to do." Elevation of privilege is in some ways the capstone of the STRIDE categories: if an attacker can fully elevate privilege, all the other properties collapse. They can read everything (information disclosure), change everything (tampering), and act as anyone (spoofing).

The concrete threat for elevation of privilege should name the starting privilege level, the mechanism of escalation, and the resulting capability gain. "An authenticated regular user can send a crafted request to the admin endpoint because the authorization middleware only checks for authentication, not role" is precise and actionable.

STRIDE per element: the technique and its origin.

STRIDE was developed at Microsoft in the early 2000s, initially by Loren Kohnfelder and Praerit Garg, as a way to help developers who were not security specialists reason systematically about threats during design. It was formalized and spread through Microsoft's internal security training and eventually through Adam Shostack's widely read writing on the practice.

The key insight that makes STRIDE practically useful, and that is often lost when people first encounter it, is STRIDE per element. The technique is not "apply STRIDE to the system." It is "apply STRIDE to each element of your data flow diagram, one at a time."

This distinction matters enormously. If you ask "can our system be tampered with?" the answer is always a vague yes, and you have no idea where to start. If you ask "can the payment amount on the checkout flow between the browser and the API gateway be tampered with?" you now have a specific, rankable, actionable threat that maps to a concrete control (verify the price server side, sign the cart contents, or reconstruct the total from stored item records rather than accepting it from the client).

STRIDE per element turns a shape on a diagram into a set of specific security questions. Each element type has a natural subset of STRIDE categories that are most relevant to it, and walking through them systematically prevents the common failure mode of a threat modeling session that circles the same two obvious worries without ever surfacing the less obvious ones.

Which categories attach to which element types.

Not every STRIDE category applies equally to every element type. Understanding the natural fit prevents the frustration of forcing a category onto an element where it genuinely has nothing to say, and helps you focus where the real exposure is.

External entities are most naturally subject to Spoofing. External entities are principals with identities, users, third party services, other systems. The central question for any external entity is: can someone pretend to be this entity? Beyond spoofing, external entities can be sources of Tampering (malicious input in what they send), Repudiation (they can deny actions they performed), and Elevation of Privilege (they may try to exceed what they are supposed to be able to do). Information disclosure and denial of service are less about the external entity itself and more about what happens downstream.

Data flows are most naturally subject to Tampering and Information Disclosure. Data flowing across a wire, between services, or across a trust boundary can be intercepted (confidentiality) or modified in transit (integrity). Data flows can also contribute to Denial of Service (flooding a channel) and Spoofing (forging the source of a flow). Repudiation and elevation of privilege are less naturally a property of a flow than of what produces or consumes it, though there are edge cases.

Data stores are most naturally subject to Tampering, Information Disclosure, and Repudiation. A data store holds things, a database, a cache, a file, a queue. The central questions are: who can read it, who can modify it, and can we tell what was done to it? Repudiation is naturally associated with data stores because audit logs are themselves data stores, if the log can be modified or deleted, repudiation becomes possible. Denial of service applies to stores that can be exhausted (disk space, connection pool). Spoofing and elevation of privilege apply when access to the store is the mechanism of escalation.

Processes are the most versatile element type and are subject to all six STRIDE categories. A process has an identity (spoofing), produces and consumes data (tampering, information disclosure), performs actions (repudiation), consumes resources (denial of service), and runs with privileges (elevation of privilege). When in doubt about where to focus a STRIDE pass, processes, especially ones that sit across trust boundaries or handle sensitive data, are the richest source of findings.

Understanding these natural fits does not mean you ignore the less natural categories. It means you spend proportionally more time where the exposure is richest, and when a category yields no finding for a given element, you can note that explicitly rather than feeling like you missed something.

Which STRIDE categories attach most naturally to which DFD element type, processes take all six; the others take a subset.

STRIDE as a creativity aid, not a completeness checklist.

This is the most important conceptual correction most practitioners need. STRIDE is not a checklist you complete. It is a creativity aid you use.

The difference is significant. A completeness checklist implies: if you asked all six questions and found no finding for a given (element, category) pair, you can certify that no threat exists there. STRIDE does not give you that. It gives you a structured starting point that reliably surfaces the obvious and moderately obvious threats, biases you toward the less obvious ones (repudiation, denial of service) that people miss without prompting, and creates a shared vocabulary for discussing what you find.

There will be real threats that STRIDE does not surface for a given element. A business logic abuse case, using a legitimate feature to bulk extract data within rate limits, or timing a transaction to exploit a race condition in settlement, may not fall cleanly into any STRIDE bucket. A supply chain attacker who compromises a dependency you use may be missed if you never look at the trust assumptions around your package manager. An insider who deliberately misconfigures a service may appear to be acting within authorization while actually causing harm.

STRIDE is good enough to find enough real threats to make design decisions. That is its goal. When you are done with a STRIDE pass, the next question is not "did I complete the checklist?" but "have I found the threats that matter enough to decide something about?" If yes, move on. If you have a nagging sense that something important is missing, bring a threat actor persona into the analysis, which is exactly what rung four is for.

Concrete attacker action phrasing versus vague worry.

This is the craft dimension of STRIDE that separates useful models from useless ones. Every threat you record should be phrased as a specific attacker action against a specific element, with a specific consequence, so that it can be ranked, assigned, and eventually mitigated or accepted.

Here is the test. Read your threat statement aloud. Can someone who did not attend the threat modeling session:
Understand what element is at risk?
Understand what the attacker would actually do?
Understand what would go wrong if the attack succeeded?
Make a decision about whether to fix it and how?

If the answer to any of those is no, the threat is too vague to be useful.

Vague worry: "The API could be tampered with."

This is not a threat. It is an anxiety. You cannot rank it. You cannot decide what control would address it. You cannot assign it.

Concrete threat: "An attacker who can intercept traffic between the mobile client and the API gateway can modify the quantity field in a checkout request because the gateway does not re derive price from the catalog, it accepts the client provided total, resulting in completing a purchase at an attacker chosen price."

This is a threat. You know the element (the checkout flow), the attacker action (intercept and modify a field), and the consequence (arbitrary price manipulation). You can immediately decide: does the API re validate price server side? If not, fix it. If so, the threat does not apply. The concrete phrasing already implies the control.

The vulnerability is structural: nothing here is validated against the catalog before the charge is placed.

The formula for concrete threat phrasing is roughly: " actor can action the element by mechanism because missing or broken control, resulting in consequence." Not every word needs to be that explicit, but that frame prevents the vague worry failure mode.

The workflow (copy this).

This is the STRIDE per element workflow. Use it at the whiteboard, in a document, or on a shared call. It takes fifteen to forty five minutes for a single trust boundary, depending on complexity.

Step 1: Pick a trust boundary and list the elements it touches.

Do not try to do the whole diagram at once. Pick one trust boundary, ideally the one that feels most interesting or sensitive from your rung two DFD. List every element that the boundary crosses or sits adjacent to: external entities on one side, flows that cross it, processes and stores on either side.

If you have never done a STRIDE pass before, start with the smallest, most self contained boundary on your diagram. Build the muscle before tackling the most complex one.

Step 2: Take the first element and walk the six letters.

For each element, go through S T R I D E in order. The order matters less than the habit of going through all six, but sequential is fine.

Step 3: For each letter, ask "how would an attacker do this to this element, here, in this system?"

This is the question that generates concrete threats. Not "is spoofing a concern?" (too abstract), but "how would an attacker spoof this external entity in this system, given what I know about how identity is verified?" Let the answer be specific. If nothing comes to mind after genuine effort, the category may genuinely not apply to this element.

Step 4: Write each finding as a concrete attacker action threat.

Use the formula from the previous section. Element, actor, action, mechanism, missing control, consequence. Do not clean up or rate at this point. Just capture. You can phrase five threats in the time it takes to debate whether one of them is high or medium severity.

Step 5: Mark N/A with a reason for any category that doesn't apply.

The explicit N/A is not bureaucratic overhead. It is a record that you asked the question and decided it was not applicable, along with why. "N/A, this flow is internal to the same process, no external entity can forge its source" is more useful than a blank cell, because the next person who reads the model does not have to wonder whether you forgot.

Step 6: Move to the next element. Stop when you have the threats that matter.

You are not trying to produce the longest possible threat list. You are trying to produce the list that contains enough real, rankable threats to make decisions. When you have gone through all the elements at the boundary and the last several have yielded nothing new, you are done. If you are still generating novel findings on the fifteenth element, keep going.

A practical stopping signal: when you start writing threats that duplicate each other with minor variation, or when every new finding would get the same disposition as existing ones, the diminishing return has set in. Stop, review what you have, and decide if anything important was missed.

Produce the artifact.

The output of a STRIDE per element pass is a table. Copy this template:

Worked example, the login boundary of a hypothetical web application.

Boundary: browser to authentication service (crosses external internet, no mTLS, session token returned).

Elements at this boundary: browser (external entity), HTTPS flow inbound, authentication service (process), session token flow outbound, user credentials store (data store).

This is a more populated table than you need to produce for the lesson handle. For the handle, cover one trust boundary, populate at least four STRIDE categories with concrete threats, and explicitly note N/A with reasons for any category you judge not applicable.

Pitfalls.

Pitfall 1: Forcing every category onto every element, "The tell:" Your table has a concrete threat written for every cell, including Spoofing for a data store and Elevation of Privilege for a read only data flow, and the threats feel strained or circular. "Fix:" Embrace explicit N/A with a reason. A well reasoned N/A demonstrates more understanding than a forced threat. Data stores are not identities and cannot be spoofed in the same way an entity can; flows are channels, not privilege holders. Write N/A and say why.

Pitfall 2: Vague threats that can't be ranked, "The tell:" Your threat column reads like a list of anxieties: "data could leak," "users could be impersonated," "the service might go down." No specific element, no mechanism, no consequence. "Fix:" Apply the formula: actor + action + element + mechanism + missing control + consequence. If you cannot fill in the mechanism or the missing control, you have not thought it through yet. Sit with it, or skip it and come back.

Pitfall 3: Treating STRIDE as exhaustive, "The tell:" You finish the table, breathe a sigh of relief, and feel like you have certified security. The next review skips the model because "we already did STRIDE." "Fix:" Close every session by explicitly asking: "What real world attack on a system like ours does this model not capture?" STRIDE is a starting point. Business logic abuses, supply chain risks, and insider threats often need additional lenses beyond STRIDE.

Pitfall 4: Ignoring repudiation because it feels abstract, "The tell:" Your repudiation column is entirely N/A without a meaningful reason, or you skip it because "that's a legal thing, not engineering." "Fix:" Repudiation is deeply engineering. The questions are: can this actor perform this action without a reliable log being written? Can that log be modified or deleted? Can the action be performed under someone else's identity? If any of those is yes, you have a real threat. In financial, compliance, or multi user systems, missing repudiation coverage is a career defining miss.

Pitfall 5: Running STRIDE on the system as a blob, "The tell: You write "the system" in the element column and produce a list of vague categories against it. Every row reads like a general security concern rather than a specific diagram element. "Fix: Never model the system as a unit. Go back to your DFD and name specific elements. STRIDE per element is the technique. The moment you apply it to the whole system at once, you lose the spatial specificity that makes the threats rankable and the controls assignable.

Pitfall 6: Stopping at the obvious category, "The tell: Every element has exactly one threat, and it is always the most obvious STRIDE category for that element type. The auth flow has one Spoofing threat. The database has one Information Disclosure threat. Nothing surprising came up. "Fix: When you find the first threat on an element, keep going. The first threat is often the one the team already knows about. The third or fourth threat on the same element is often the one that would have been missed. Walk all six letters even when the early ones are fruitful. The sixth lens on an element sometimes yields the most important finding.

Terms used.
STRIDE, a mnemonic prompt set of six threat categories (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) developed at Microsoft to generate threats.
Spoofing, pretending to be a user, system, or component you are not; violates authentication.
Tampering, modifying data or code you should not be able to; violates integrity.
Repudiation, denying you performed an action with no reliable way to prove otherwise; violates non repudiation.
Information disclosure, exposing data to parties who should not see it; violates confidentiality.
Denial of service, making a system or resource unavailable to legitimate users; violates availability.
Elevation of privilege, gaining capabilities or access beyond what you are permitted; violates authorization.
STRIDE per element, the technique of applying the STRIDE categories to each element of a diagram in turn, rather than to the system as a vague whole.
Security property, a desirable guarantee (authentication, integrity, non repudiation, confidentiality, availability, authorization) whose violation corresponds to a STRIDE category.
Concrete threat, a threat phrased as a specific attacker action against a specific element, so it can be ranked and mitigated, versus a vague worry.
External entity, a DFD element representing a person or system outside your control, such as a user's browser or a third party API.
Process, a DFD element representing your code that does something, such as a service, function, or job.
Data store, a DFD element representing where data rests, such as a database, cache, file, or queue.
Data flow, a DFD element representing data moving between other elements, drawn as an arrow.
Trust boundary, a line marking where data or control crosses from one zone of trust into another; where nearly every interesting threat lives and where controls belong.
Threat, a potential bad outcome someone could cause, often by exploiting a vulnerability; phrased best as a concrete attacker action.

Going deeper.

Read:
Microsoft's original STRIDE documentation and Adam Shostack's writing on threat modeling methodology describe the technique's origin and its intended use at engineering depth. Shostack's book Threat Modeling: Designing for Security is the canonical long form treatment, chapter four covers STRIDE in full, with worked examples against DFDs. Avoid summaries that reduce STRIDE to a definition list; the value is in seeing it applied to diagrams.

Practice:
Take the DFD you drew in rung two and run a complete STRIDE pass on one data store, just the data store, all six categories, explicit N/A with reasons. Data stores are ideal practice targets because they have rich Tampering, Information Disclosure, and Repudiation exposure and moderate Denial of Service exposure, which forces you to think carefully about the N/A decisions for Spoofing and Elevation of Privilege.
After the data store pass, pick the most complex process on your diagram and repeat. Processes hit all six categories, so this forces you to produce concrete attacker action phrasing across the full spectrum.

Bridge to rung four:
You have been generating threats in this lesson with an implicit actor: "an attacker." But not all attackers are equal, and the same threat looks very different depending on whether the actor is an unauthenticated user on the public internet, an authenticated user in your own system, a disgruntled employee with internal access, or a nation state with unlimited time. A threat with no named actor can only be ranked vaguely. Rung four gives you attacker personas, named, characterized adversaries with a motivation, a capability level, and a starting access point, and shows you how to use them to sharpen the threats you just generated and to find the ones STRIDE missed. The rung three question is "what could go wrong?". The rung four question is "who would actually do this, and what does knowing that change?"


Part 8. Attacker Personas Abuse Cases.

Rung 4, Attacker Personas and Abuse Cases.
Threats are relative to an actor: name your adversaries before you reason about what can go wrong, or you'll waste half the exercise worrying about the wrong people.

Tier: Novice Lesson handle: An attacker persona table for one feature (three adversaries with motivation/capability/access, marked in/out of scope with reasons) plus at least three user stories converted into abuse cases, each tagged with the persona who could execute it.

Intuition.

Picture a heist movie. The director doesn't open with "someone might rob a bank." She opens by introducing the crew: the inside man who has a badge and knows every camera blind spot; the network hacker who can ghost into the alarm system from a parking lot; the opportunist who noticed the loading dock door doesn't latch properly. Each member of that crew has a different starting position, a different set of tools, and a different reason for being there. The job they could pull off, and the defenses that would stop them, are completely different depending on who we're talking about.

Now drop that framing into your last sprint. You shipped a "bulk export" button on the admin dashboard. Who would misuse it? A bored competitor scraping your customer list? An angry employee who's been given notice and wants to take something on the way out? An automated bot that found the endpoint in a JavaScript bundle? A nation state intelligence operation? These four scenarios share a feature name and a button, but they require entirely different responses. The competitor might be stopped by rate limiting. The insider might require an audit log and an out of band approval step. The bot needs a challenge or an auth wall. The nation state is probably out of scope for a fifteen person SaaS company, chasing that scenario wastes the room's time and dilutes attention from the threats that are actually going to bite you.

The lesson of the heist movie is this: know your crew before you design the vault. Attacker personas give your threat model a concrete, scoped cast of adversaries. Abuse cases give every feature in your backlog a dark mirror, a description of how a legitimate capability becomes a weapon in the hands of each persona. Together, they are your first prioritization cut: which threats are real at your threat level, with your actual adversaries, at your real scale.

What's actually happening.

Threats are relative to an actor.

STRIDE from rung 3 gave you a vocabulary for categories of bad outcomes. It's a powerful checklist. But a checklist is not yet a priority. "Spoofing is possible" says almost nothing until you ask: spoofing by whom? An unauthenticated visitor with a Chrome devtools panel? A disgruntled employee with read access to your session store? A well funded attacker with access to your telecom provider? The technical finding might be the same token, but the likelihood, the required mitigations, and the urgency are completely different depending on the actor.

Threat modeling without named adversaries tends to produce one of two failure modes. In the first, the team implicitly assumes the threat actor is a sophisticated, motivated, technically skilled attacker with unlimited time and resources. Everything looks scary. Every threat seems critical. The model becomes a catalog of existential concerns that no team could ever fully address, and it quietly gets shelved. In the second failure mode, the team implicitly assumes the attacker is an opportunist with almost no access or skill. Most threats get dismissed. The model produces a false sense of safety and the insider walks out with the data anyway.

Naming personas forces the team to make their assumptions explicit and revisable. It converts "we should worry about attackers" into "we are specifically worried about Alex the disgruntled contractor and Markov the credential stuffing bot, and we are explicitly not worried about the NSA this quarter, and here is why."

The three axes, motivation, capability, access.

Every attacker persona lives on three axes. Together, they give you enough resolution to scope the threat without inventing fictional biographies.

Motivation is what the attacker wants. Money is the most common driver for external attackers, ransomware, fraud, credential theft that feeds account takeover at scale. Disruption or reputational damage is common for competitors, hacktivists, and disgruntled former employees. Data theft, customer records, intellectual property, trade secrets, motivates industrial espionage and some insider threats. Curiosity or bragging rights motivates a segment of hobbyist attackers who aren't doing serious damage today but may escalate. Understanding motivation helps you reason about what the attacker will target first, how persistent they'll be, and whether they'll stay quiet or make noise.

Capability is how skilled and resourced the attacker is. A useful rough spectrum runs from "can paste a script from a forum" at the low end, through "understands OWASP Top 10 and can use Burp Suite comfortably," through "can reverse engineer binaries, write custom exploits, and operate persistent infrastructure," to "nation state resources and zero days" at the high end. Most real world attackers that hit most real world applications are somewhere in the lower half of this spectrum. They are opportunists, script runners, and credential stuffers, not elite hackers writing bespoke exploits. Placing your expected adversaries on this spectrum lets you dismiss threats that require capability far above your attacker tier without hand waving, you have a recorded rationale.

Access is where the attacker starts. This axis is the one teams most often skip, and skipping it is expensive. Access determines which trust boundaries the attacker has already crossed before the attack begins. An anonymous internet user starts outside every boundary. An authenticated user has passed the login boundary but nothing more. An employee or contractor starts inside the network boundary and possibly inside several data boundaries as well. A compromised dependency starts inside your build pipeline or runtime, which may mean it starts with the privileges of your application process itself. Access interacts with capability: a low capability insider with database read access can cause damage that would require extreme capability for an outside attacker to replicate.

Common personas.

Rather than inventing adversaries from scratch every time, most systems face a recognizable population of threat actors that recur across industries. Knowing this roster helps teams avoid both over invention and blind spots.

The opportunistic external scanner has low to medium capability, no special access, and is primarily motivated by finding the path of least resistance, an exposed admin panel, default credentials, a publicly disclosed CVE that hasn't been patched. This actor is automated or semi automated. They are not targeting you specifically; they are running broad scans across large swaths of the internet and harvesting whatever responds. They are the most common attacker most applications face, and the controls that stop them (patched dependencies, no default credentials, no accidental exposure of admin surfaces) are unglamorous but critical.

The curious authenticated user has low to medium capability but meaningful access: they have a legitimate account. Their motivation varies, some are genuinely curious about what they can see, some want a competitive advantage, some are a disgruntled customer. They know the application's feature set from the inside. They can test edge cases, enumerate IDs, try to access other users' data, or abuse rate limit gaps. This persona is dramatically undermodeled in most threat reviews, because teams frame "user" as the person the feature was built for and forget that users can have adversarial intent.

The malicious insider has legitimate, trusted access, often more than any external attacker, and motivation that has turned adversarial: they're about to be laid off, they're being paid by a competitor, or they've decided the data they can access is worth money. Capability varies but matters less here because access is the dominant axis. The insider threat is responsible for a disproportionate share of serious data breaches in practice. It is the one persona teams most systematically undermodel, partly because imagining your own colleagues as adversaries is uncomfortable.

The automated bot is not a person but a process, and it is worth naming as a persona. Bots scrape data, perform credential stuffing, abuse promo codes, create fake accounts, and conduct enumeration at a scale no human attacker could. Capability is typically low; motivation is economic; access starts anonymous. The relevant question for bots is always: does this endpoint or flow offer something scalable enough to automate? If the answer is yes, you should expect bots.

The supply chain attacker is the most sophisticated persona on the common roster. They compromise a dependency, a build tool, a CI plugin, or an upstream service and use that position to reach you indirectly. Their starting access is often deep inside your trust model, your own code may invoke their compromised package with the privileges of your application. Detecting and mitigating supply chain threats requires a different set of controls than perimeter or authentication focused work. Most teams scope supply chain threats out explicitly unless the application handles very high value data, and they should record that scoping decision.

The two scoping failures.

There are two ways to scope your adversary model badly, and they fail in opposite directions.

Over modeling is imagining adversaries of a sophistication level your application will never actually face. A hobby project or a small B2B SaaS explicitly scoping out nation state actors is making a correct and honest decision. The problem is when teams resist scoping and instead model every persona at full sophistication, producing a threat model that is technically comprehensive but practically useless, everything is "critical," nothing is actionable, and the exercise gets skipped next time. Over modeling is often well intentioned. It feels responsible to imagine the worst. But the cost is paralysis, and paralysis serves no one.

Under modeling is the dangerous failure. It happens silently. The most common form is ignoring the authenticated malicious user, treating "user" as synonymous with "trusted," which it is not once someone has compromised an account, shared credentials, or simply holds a legitimate account and adversarial intent. The second most common form is pretending every attacker is low capability, which means every threat can be dismissed as "hard to exploit" even when the attacker just needs to know the OWASP Top 10 and have a free afternoon. Under modeling does not generate a bad looking threat model; it generates a confident looking one that misses the attacks that will actually land.

The discipline of the persona table is to be explicit about both directions. Say who you're modeling, why, and who you've scoped out and why. That recorded honesty is the artifact that lets a future review catch errors rather than inherit them.

Abuse cases as the inverse of user stories.

If you've been doing rung 3 work, you already have a mental inventory of your feature's surfaces. Now you have adversary personas to attach to them. The mechanism for combining these two inputs is the abuse case.

A user story is a short statement of what a legitimate user wants to do and why: "As a subscriber, I want to export my data as a CSV so I can migrate to another service." It focuses on the happy path. It describes the capability the team is about to build. It is the unit of feature work.

An abuse case is the same capability seen through adversarial eyes: "As a malicious insider with a legitimate subscriber account, I want to export every user's data as a CSV so I can sell the list." Or: "As an automated bot, I want to trigger thousands of export jobs in parallel to exhaust server CPU and cause a denial of service event." Or: "As a curious authenticated user, I want to increment the user id parameter on the export endpoint to retrieve other users' data."

The same feature. Three different abuse cases. Each tied to a specific persona. Each pointing toward a different control: access scoping, rate limiting, authorization checks on the object being exported.

The mechanical process is pure inversion. Take each user story. Ask: which of my in scope personas could bend this capability to harm someone, the user, another user, or the system itself? What does that bending look like in concrete terms? Write it down. You don't need to solve it yet. You're cataloging. Solving comes in rungs 5 through 7.

The power of abuse cases over raw STRIDE output is that they are grounded in the feature inventory your team already thinks in. STRIDE tells you "tampering is a category." An abuse case tells you "Marcus the malicious insider could modify the audit log entries for his own account before exporting them." One of those is actionable. The other is a starting point.

Personas and abuse cases as the first prioritization cut.

Before you can rank threats by likelihood and impact (rung 6), you need to thin the threat list down to ones that are realistic for your actual adversary population. Personas do this. If you've scoped out nation state actors, you can remove any threat that requires zero day exploit chains, persistent access to your telecom provider, or compromise of your hardware supply chain. Those aren't dismissed forever, they're recorded as out of scope with a rationale, which a future review can revisit if the threat landscape changes.

What remains after scoping is a list of threats that are actually plausible given your adversary population. Against these threats, you now have abuse cases: specific stories about specific actors executing specific attacks against specific features. This is the input rung 5 needs. The 30 minute feature threat review takes exactly this material and runs it through a time boxed judgment pass to produce decisions. You cannot run that review efficiently without the persona and abuse case work that shapes its input.

The workflow (copy this).

Step 1, List candidate adversaries.

Start with the common persona roster: opportunistic external scanner, curious authenticated user, malicious insider, automated bot, supply chain attacker. Add any domain specific personas your threat landscape warrants (e.g., a regulated industry might add "fraud ring" or "sanctioned country actor"). You're brainstorming a long list before you cut it.

Step 2, Score each persona on motivation, capability, and access.

For each candidate, write one sentence each on motivation (what do they want?), capability (where do they sit on the low/medium/high spectrum?), and access (where do they start, anonymous, authenticated, employee, dependency?). Don't over engineer this. Three sentences per persona is plenty.

Step 3, Mark each persona in scope or out of scope with a reason.

This is the honest scoping step. "In scope: the automated bot, our signup endpoint has no challenge, bot activity is already visible in logs, and this is a realistic and immediate risk. Out of scope: nation state actor, we are a single tenant B2B analytics tool with no government contracts; the capability required exceeds any plausible attacker interest at our scale." Record your reasons. A future reviewer who disagrees with your scoping should be able to write a one sentence rebuttal to a specific reason, not argue with a vague assumption.

Step 4, List the feature's user stories.

Take the user stories already written for the feature. If they don't exist formally, write a brief informal version: "User can do X so that Y." You need at least one per major feature surface, typically two to five for a focused feature. You are not writing new requirements; you are capturing what you've already committed to building.

Step 5, Invert each user story into one or more abuse cases.

For each user story, ask: which of my in scope personas could misuse this capability? How? Write the abuse case in parallel form: "As persona, I want to action so that adversarial goal." If a user story maps to multiple personas with meaningfully different attack vectors, write a separate abuse case for each. If two personas would execute the same abuse case in the same way, collapse them.

Step 6, Tag each abuse case with the executing persona.

Make the linkage explicit. Each abuse case should have a persona label. This makes the artifact usable in rung 5: when you run the feature review, you can scan the tagged list and quickly see which personas' threats you haven't addressed.

Produce the artifact.

The artifact is two fenced tables. In practice, keep them in your design doc or a threat model notes file alongside the DFD from rung 2 and the STRIDE output from rung 3.

The two tables are the deliverable. They are small enough to live in a comment, a PR description, or a design doc appendix. They are specific enough to drive the review in rung 5. They are scoped enough that a future reader can challenge the scoping rather than inheriting unexamined assumptions.

Pitfalls.

Pitfall 1: Defaulting to the Hollywood hacker and ignoring insiders and authenticated users.
The tell: every persona in the table is "external attacker, high capability, no access." The insider row is missing. The curious authenticated user row is missing.
Fix: explicitly require at least one inside the perimeter persona (employee, contractor) and at least one authenticated user persona before closing the table. If you scope these out, write the reason. The discipline of writing the reason forces the question.

Pitfall 2: Over scoping to nation states.
The tell: the team spends thirty minutes on the nation state row, debating what a state sponsored APT could do, while the "bot at signup" row sits unaddressed and the actual credential stuffing campaign that landed last quarter goes unmentioned.
Fix: ask "is this adversary plausible given our scale, industry, and data?" If the honest answer is no, scope them out in thirty seconds with a written reason and move on. Speed is a feature here.

Pitfall 3: Vague personas with no access model.
The tell: personas are described as "hackers" or "bad actors" with no capability score and no access starting point. Every threat becomes equally murky.
Fix: enforce the three axis format. No persona goes in the table without motivation, capability, and access filled in. If you can't fill in access, you haven't yet asked "where does this attacker start?", which is the most important question.

Pitfall 4: Abuse cases not tied to a real persona.
The tell: the abuse case table has rows like "user could tamper with the export" with no persona column, or the persona column says "attacker" rather than a named, scoped persona from the table.
Fix: cross reference. Every abuse case must reference a persona by name from the persona table. If the persona isn't in the table, either add it or collapse the abuse case into an existing persona. Untethered abuse cases cannot be prioritized.

Pitfall 5: Forgetting the supply chain.
The tell: all personas start at your application's external boundary. No one asks "what if the npm package we're calling in our data processing job has been backdoored?"
Fix: supply chain attacker should appear in every initial candidate list. You may scope them out, that's fine. But naming and then explicitly scoping out is better than never naming. If your application handles high value data or runs in a privileged environment, supply chain risks are often in scope even for small teams.

Pitfall 6: Treating all in scope adversaries as equally likely.
The tell: the persona table has four in scope personas and the team treats every abuse case as equally urgent, producing a flat list with no natural prioritization.
Fix: the persona table is already a probability signal. An opportunistic bot with existing traffic evidence is more likely to execute tomorrow than a sophisticated insider who requires an employee to have turned adversarial. Use the access and motivation axes as informal likelihood inputs when the team needs to sequence work. Full ranking lives in rung 6; use this table to give rung 5 a natural starting order.

Terms used.
Threat actor, a person or group who might attack the system.
Attacker persona, a named, characterized adversary used to scope and reason about realistic threats; defined by motivation, capability, and access.
Motivation, what a threat actor wants (money, data, disruption, curiosity); one of the three persona axes.
Capability, how skilled and resourced a threat actor is; one of the three persona axes.
Access, where a threat actor starts (anonymous, authenticated user, employee, compromised dependency); one of the three persona axes.
Abuse case, the inverse of a user story: a description of how an attacker bends a legitimate feature to a malicious end.
User story, a statement of a capability from a legitimate user's perspective, inverted into an abuse case for threat modeling.
Insider threat, an adversary with legitimate access, such as a malicious or careless employee, who causes much real world damage and is often under modeled.
Supply chain attacker, an adversary who compromises a dependency, build tool, or upstream component to reach you indirectly.
Scope (of a model), the deliberate limits of what a threat model covers: which feature, which adversaries, which surfaces, which time horizon; a model is only as good as its scope and its honesty about it.
Misuse case, a model of how a system can be deliberately misused; closely related to an abuse case, often used as a synonym in older literature.

Going deeper.

Read:
The academic literature on misuse cases (the term predates "abuse case" and the two are used interchangeably in many texts) explores the formal mechanics of inverting use case diagrams into their adversarial mirrors. The underlying concept holds even if you never draw a formal diagram.
OWASP's testing guide includes attack scenarios organized by attacker type that are useful reference material for populating your common persona roster with realistic, observed behaviors.
Writing specifically about insider threat research (the CERT Insider Threat Center has published qualitative findings for years) will sharpen your intuition for the malicious insider axis, their research makes the "this doesn't happen to teams our size" assumption uncomfortable.

Practice:
Take a second feature from your current or most recent project, something with a different profile than the one you modeled in this lesson. Invert its user stories. Does the persona table need to change, or do the same five candidates show up? Notice which personas you automatically skip.
Try writing the abuse case table before you write the persona table on a small feature, then build the persona table retroactively. Observe whether the order matters to the quality of the output. Most practitioners find that personas first produces less vague abuse cases.
Look at a post mortem or incident report (your own, or a public one) and try to map the actual attacker to the three axis model retroactively. Which persona does the real attacker match? Was that persona in scope in your or the company's threat model at the time? This exercise builds calibration faster than most reading.

Bridge to rung 5:
You now have a persona table and an abuse case list. The natural question is: what do you do with them? Rung 5 answers that. The 30 minute feature threat review takes exactly this material, your scoped personas and your tagged abuse cases, and runs a time boxed, right sized judgment pass to convert them into decisions. Every abuse case becomes a threat entry. Every threat entry gets a disposition: fix now, fix later, or accept. The work you did in this lesson is the fuel; rung 5 is the engine that burns it into something actionable.


Part 9. Thirty Minute Feature Review.

The 30 Minute Feature Threat Review.
Threat modeling as a habit, not an event: A time boxed, right sized review run as part of normal design work that produces a short threat to decision list, not a report, not a ceremony, and not a burden.

Tier: Intermediate Lesson handle: An actual timed 30 minute review on one feature: a one page sketch plus a threat to decision list where each line gives the threat, rough severity, and decision (fix now / fix later / accept / N/A), with a note on how the review was right sized.

Intuition.

Think about the pre flight checklist a commercial pilot runs before every departure. It is not an annual airworthiness inspection. It is not a months long engineering audit of the aircraft's structural history. It is a focused, disciplined sweep of the things that matter right now, for this flight, in this configuration. It takes minutes, not days. It runs every time, not once at the aircraft's birth and then never again. The pilot does not try to verify every rivet. They hit the checklist, confirm the critical items, note anything that needs follow up, and then fly. The value comes entirely from the habit, not from the occasional heroic thoroughness.

That is the mental model for the feature threat review.

A code review works the same way. Nobody dreads a code review the way they dread a security audit. Code reviews are fast because they are scoped, one pull request, right now, with a specific question: does this change do what it claims, and does it introduce obvious problems? They are not an attempt to re examine the entire codebase. Their value is exactly the habit and the lightweight ritual, not comprehensive perfection. You do not need a facilitator, a conference room, a multi page report, or an executive summary. You need a few minutes of deliberate attention, a place to capture what you found, and the discipline to stop when time is up.

The threat review you are learning in this lesson is that kind of thing. It sits alongside the code review and the design doc, not in a separate "security lane" that requires special scheduling and sign off. It runs on features as you design them, before code gets written. It uses the skills from the four rungs below: the data flow sketch from rung 2, the STRIDE vocabulary from rung 3, and the attacker personas from rung 4. Rung 5 is about snapping those three things together into a repeatable, timed, right sized motion, and learning the discipline of when not to apply it.

The contrast to keep in mind is between a pre flight checklist and an annual airworthiness audit. The audit has its place. A once a year deep inspection by specialists finds things a daily checklist would never catch. But the audit cannot replace the checklist, and the checklist cannot replace the audit. They serve different purposes at different timescales. Your feature threat review is the checklist. A penetration test or a formal threat model of an entire product is the audit. Confusing the two, trying to make every feature review exhaustive, or skipping feature reviews because a pen test is scheduled for next quarter, is the central failure mode this lesson is designed to prevent.

What's actually happening.

The repeatable shape.

A feature threat review has a fixed skeleton. You run through the same motions every time, in the same order. This predictability is a feature, not a constraint, it is exactly what makes the review fast. When you internalize the shape, you stop wondering "what should I be doing right now?" and just do it.

The skeleton is: sketch the flow, mark the boundaries that matter, STRIDE those boundaries with your personas in mind, write a threat to decision line for each threat you surface, flag anything that needs a second look, and stop. That is the whole thing. Each step is short. The goal of step one is not a perfect diagram, it is a shared picture good enough to reason from. The goal of the STRIDE step is not to enumerate every possible attacker action, it is to break blank page paralysis and generate a handful of concrete, plausible threats. The goal of the capture step is decisions, not documentation.

The output is a list that looks like a small table: threat, rough severity, decision. Three columns. It fits on half a page. Printed out, it would not impress anyone at a compliance meeting. That is a feature. The threat to decision list is not for compliance. It is for the engineer writing the code tomorrow morning. It answers the question: "Given what we found in the review, what are we actually going to do?" Every line resolves to one of four dispositions: fix now, fix later, accept, or N/A (meaning the threat does not actually apply once you reason through it). If a threat is on the list and has a decision, the review did its job for that threat. If a threat is on the list and has no decision, it is still open, which is fine as long as it is flagged for follow up as a revisit item.

Solo vs. one or two colleagues.

You can run a feature threat review alone, and there is genuine value in doing so. Solo review forces you to articulate assumptions you would otherwise leave implicit. The act of drawing the sketch and walking through STRIDE, even in your own head, surfaces things that passive reading of a spec would not.

That said, a pair or a small group of three is usually better, for a specific reason: diversity of perspective. You have blind spots in what you built or what you are planning to build. A colleague who was not part of the design will immediately notice a boundary you glossed over, or will ask "wait, who controls that input?" in a way that opens a line of thinking you had closed prematurely. The personas from rung 4 partially substitute for this, thinking from the point of view of an insider threat or a supply chain attacker when you are a developer thinking about normal users is a deliberate perspective shift, but another human is still more effective.

The key constraint is that "one or two colleagues" means one or two. A feature threat review does not scale to a committee. The moment you have five or more people in the room, you have a meeting, and meetings have dynamics, status, deference, tendency to drift toward what the most senior person thinks, tendency to produce minutes rather than decisions. Keep it small, keep it informal, and keep the timer running.

Output is decisions that shape code, not a filed report.

This deserves its own section because it is the thing most people get wrong coming from enterprise security backgrounds where every activity produces an artifact that goes into a system of record. The threat to decision list is not a report. It is not filed. It is not emailed to a security team for review. It does not require sign off. It is working material, like a design doc comment thread or a whiteboard photo. Its value is entirely in how it changes what gets coded.

The practical test is this: if you cannot point to a line of code, a ticket, or a conscious decision that was influenced by the review, the review produced no value, regardless of how thorough it was. A beautifully formatted five page threat model that sits in a shared drive and is never consulted again is worth less than a scrawled half page that caused one engineer to add an authorization check they would otherwise have omitted.

This means the right home for the output is wherever the team's work actually lives. For most teams, that is a ticket in the project tracker (for "fix now" and "fix later" decisions), a note in the design doc or the pull request description (for "accept" decisions with rationale), and a mention in code review (for "N/A" items that might confuse a reader). The threat to decision list does not need to be a standalone document; it can be a section at the bottom of the design doc, or a comment on the issue that triggered the review.

Timing it in the design phase before code calcifies.

The design phase has a specific economic property: changes are cheap. Before a line of code is written, a decision costs a conversation. After the code exists, the same decision costs a rewrite, which may mean untangling assumptions that have already spread to other parts of the system. After the code ships to production, the decision may cost a security incident, a breach notification, customer churn, or regulatory scrutiny.

This is not a novel observation, it is the foundational argument for designing security in (rung 1). But it has a concrete implication for when to run the feature threat review: the review must happen before implementation begins, not after. "Before" means when there is still a design doc or a spec or at minimum a sketch of what the feature will do. Running the review on a pull request is better than nothing, but it is already compromised, if the review surfaces a structural problem, the author has to throw away work, which creates psychological resistance to acting on the finding.

The right trigger is the same trigger that sends you to write a design doc: "I am about to build something." When that thought arises, run the review. If the feature is small enough that you would not write a design doc, the review is proportionally lighter, but it still happens before you write the code, not after.

Right sizing, matching depth to the change.

Not every change deserves a 30 minute review. This is critical to the health of the practice. If you apply full scrutiny to a copy tweak, changing the label on a button from "Submit" to "Continue", you are training your team to resent the practice. They will start to see it as bureaucratic overhead, and they will route around it, which is worse than not having it at all.

Right sizing is a judgment about the threat picture of the change. The questions to ask are:

Does this change introduce a new external input? A new API endpoint, a new file upload capability, a new webhook receiver, a new form field that writes to the database, these all expand the attack surface. They get the full review.

Does this change touch authentication or authorization logic? Auth is where the most consequential mistakes live. Any change that affects who can do what, how identity is established, how sessions are managed, or how access tokens are issued or validated gets the full review. No exceptions.

Does this change introduce a new data store or a new integration with an external system? New data stores create new information disclosure and tampering surfaces. New integrations with third party services introduce trust assumptions. Both warrant review.

Does this change cross a trust boundary in a new way? If the change adds a new path by which attacker controlled data can reach a privileged process or a data store, review it.

If the answer to all of those is no, if the change is internal refactoring, a dependency version bump with no API changes, a UI copy edit, a documentation update, a configuration change to an existing well understood variable, then the review is a shrug. You note that you thought about it and found nothing, and you move on. The 30 minute ritual is reserved for changes that actually move the threat picture.

Right sizing is a small decision procedure, not a gut call, four questions decide whether the full review runs.

The discipline of what NOT to do.

The failure modes of a lightweight review are not that it misses things, it will always miss things, and that is acceptable. The failure modes are that it stops being lightweight.

Exhaustiveness creep. The impulse to be thorough is professionally admirable and tactically destructive in this context. The moment you start saying "let me just check one more thing," you have broken the contract with the timebox. A review that took three hours is not a better review, it is a review that will not happen next time because the team learned it costs three hours.

Rat holing. A close relative of exhaustiveness creep. You surface an interesting threat, and instead of capturing it in the list and moving on, you spend 20 minutes discussing its mechanics, its exploit scenarios, its relationship to three other features, and the theoretical mitigations. The threat does not become more actionable for any of this. Write it down, assign a rough severity, write the decision, and move forward. If it is genuinely complex, the right outcome is a revisit item, a flag that says "this one needs more thought, here is why, here is who will think about it."

Ceremony accumulation. A feature threat review is not a standing meeting. It does not have minutes. It does not have a recurring calendar event with a fixed attendee list. The moment it becomes a scheduled recurring ceremony, it starts accumulating the dysfunctions of meetings: attendance for appearance's sake, decisions made to satisfy the process rather than to address the threats, and eventual ritualization where everyone fills in the template without thinking. The review should be triggered by the work, not by the calendar.

Over application to trivial changes. Covered under right sizing above, but worth naming as a distinct discipline failure. Teams that apply the full review to every change, regardless of threat picture, quickly have a team that has learned "threat review = friction" and optimizes to route around it.

Producing a report instead of decisions. This was touched on under "output," but it is worth naming as a discipline failure specifically. The signal is when you find yourself writing prose, "in this section we describe the potential threats to the authentication subsystem", rather than making decisions. Prose is for design docs and post mortems. The threat to decision list uses a table, not paragraphs, because a table forces you to commit to a row: threat, severity, decision. If you cannot fill in the decision column, the review is not done.

Doing it after the code is written. Also covered above, but the discipline version is: if someone sends you a pull request and says "can you threat model this for me?", the correct response is "I will, but let's also talk about doing this earlier next time, what I find here we may not be able to act on cleanly." Review the PR, do your best, but treat the timing as a process debt to address, not as the intended workflow.

The workflow (copy this).

This is the repeatable motion. Run it every time, in this order. The annotations explain the why; once internalized, you only need the steps.

1. Set a timer for 30 minutes.
The timer is not motivational. It is structural. It tells you that exhaustiveness is not the goal. When the timer goes off, you stop, with whatever you have. The discipline of stopping is as important as the discipline of starting.

2. Sketch the flow for this feature.
Draw the data flow diagram at the feature level, not the system level. You do not need to re draw the entire system. Draw only what changes or what the feature touches: the new endpoints, the new process, the data stores it reads or writes, the external entities it interacts with. Use the four element types from rung 2 (external entity, process, data store, data flow) and draw them quickly, boxes and arrows, labels, nothing polished. If you are on a whiteboard, take a photo. If you are in a text document, ASCII boxes are fine. The sketch does not need to be pretty; it needs to be good enough to point at and say "the threat lives here."

3. Mark the boundaries that matter.
Look at your sketch and draw the trust boundaries, the lines that separate zones of control. For a feature review, the boundaries that matter are: where user controlled data enters your system, where your system talks to external services, where one service talks to another service with different trust, and where privilege levels change. Circle or underline these on the sketch. These are where you will spend your STRIDE attention. Internal function calls between code you own and control are usually not worth marking unless there is a meaningful privilege difference.

4. STRIDE the boundaries that matter, with your personas in mind.
For each marked boundary, run through the STRIDE categories. You do not need to generate a threat for every category at every boundary, you need to think about each category and either produce a concrete threat or consciously dismiss it. Keep your attacker personas from rung 4 in mind as you do this: which persona would attempt each threat, and is that persona realistic for this feature? An insider threat might be very relevant for an admin feature; an anonymous internet attacker is the right lens for a public API endpoint. A supply chain attacker matters when you are adding a new third party dependency. Use the personas to filter out implausible threats quickly and to make the plausible ones concrete.

For each concrete threat you surface, write a one line description: "An unauthenticated caller can POST to /api/export and trigger a database dump because the endpoint does not check the session." That specificity, actor, action, target, mechanism, is what makes the threat actionable. Vague worries ("someone could abuse the export feature") do not belong in the list.

5. Write the threat to decision lines.
For each concrete threat, write a row in the table: threat description, rough severity (high / medium / low, three buckets, not a number), and decision (fix now / fix later / accept / N/A). You do not need a precise severity score. High means: if this is exploited, the damage is significant and the attacker does not need unusual skill or access. Low means: exploitation requires effort or access that is unrealistic for any plausible attacker, or the damage is contained. Medium is everything in between. At this rung, you are not yet doing systematic likelihood times impact ranking, that is rung 6. You are making a quick judgment that is good enough to drive a disposition.

The decision column is non negotiable. Every row must have a decision. If you genuinely cannot decide right now, the decision is "revisit item, reason, who will revisit." That is still a decision.

6. Flag revisit items.
Some threats will surface something you cannot resolve in 30 minutes, a genuine architectural question, a dependency whose behavior you need to verify, a threat that requires input from someone not in the room. Flag these explicitly. A revisit item is not a failure; it is honest accounting. Write down what the item is, why it is deferred, and who is responsible for resolving it and by when. Without those three pieces, revisit items die in the list.

7. Stop at the buzzer.
When the timer goes off, stop. If you are mid STRIDE on a boundary, note where you are ("stopped mid review, covered boundaries 1 and 2, boundary 3 untouched, low risk based on sketch") and finish the decision list for what you did cover. An incomplete review of the high risk parts of a feature is more valuable than no review, and significantly more valuable than a three hour review that exhausted everyone and produced a report nobody will read.

Produce the artifact.

Copy this template for your review. Fill it in during the 30 minutes. The sketch goes in the first section (photo, ASCII, or link to a drawing tool). The table is the output.

A few notes on using this template:

The "right sizing note" forces you to say explicitly why you ran the full review. This is useful in two directions: it reminds you that the review was justified (not just habit), and it creates a record that can be pattern matched later to refine your right sizing heuristics.

The "what was NOT covered" section is not an apology. It is a scope statement. It tells any future reader exactly what the review did and did not examine, which prevents the document from being used as evidence that areas outside the scope were reviewed.

The threat descriptions should be specific enough that an engineer who was not in the room can read the line and understand what to fix. "Authentication weakness" is not a threat description. "An attacker who obtains any valid session token can access any user's export, because the export endpoint checks only that a session exists and not that the session belongs to the requesting user" is a threat description.

Pitfalls.

Pitfall 1: Exhaustiveness creep, "let me just check one more thing"
The tell: the timer has gone off and you are still generating threats. Or the review has expanded to cover not just the new feature but three adjacent services "while we're at it."
Fix: Trust the timebox. The review's value is the habit of doing it every time, not the completeness of any single instance. A review that misses some threats and takes 30 minutes beats a review that covers everything and takes three hours, because the 30 minute version will run again next sprint, and the three hour version will not. When you feel the pull to keep going, ask: "Is what I'm about to check more valuable than ensuring we do this review again next time?" Usually the answer is no.

Pitfall 2: Rat holing on an exotic threat
The tell: ten minutes have passed and you are still discussing one threat, its theoretical exploit chain, whether a nation state actor would bother, what the exact payload would look like.
Fix: Write the threat down, assign a severity, assign a decision, and move on. The purpose of the review is not to fully understand every threat; it is to make a decision about each one. If a threat requires extended analysis to decide on, that analysis is a separate piece of work, make the decision "revisit item" and keep moving. Rat holing is often a proxy for anxiety about getting the decision wrong; the antidote is accepting that an imperfect decision made now is better than a perfect decision made never.

Pitfall 3: Letting it become a standing meeting with minutes
The tell: someone books a recurring calendar event called "Threat Review" with a fixed attendee list and a rotating agenda. Attendees start showing up having not read the feature spec. Someone starts taking notes in a shared doc called "Threat Review Minutes."
Fix: Feature threat reviews are triggered by work, not by the calendar. If you find yourself in a standing meeting, cancel it. Establish instead that any engineer designing a new feature is responsible for running a review before implementation begins and sharing the threat to decision list in the design doc or PR. The accountability is individual and work triggered. Recurring ceremonies drift toward security theater with startling speed.

Pitfall 4: Applying the full review to trivial changes
The tell: someone has applied the full 30 minute review template to a change that renames an internal variable or fixes a typo in an error message. Engineers start complaining that "threat modeling takes forever." PRs sit unreviewed because nobody wants to spend 30 minutes on a one line fix.
Fix: Right size explicitly. Establish with your team a short list of change types that trigger a full review (new external input, auth change, new data store, new external integration) and change types that do not. Make the no review path explicit and documented, "this change does not cross any trust boundaries and introduces no new inputs; threat review: N/A" is a valid and complete threat review for a trivial change. The explicit N/A is important because it shows the decision was made, not skipped.

Pitfall 5: Producing a report instead of decisions
The tell: the output of the review is several paragraphs of prose describing the threat landscape, with recommendations and risk commentary but no column that says "fix now" or "accept." The document sounds authoritative but contains no commitments.
Fix: Force the decision column. If you cannot write a word in the decision column, "fix now," "fix later," "accept," "N/A," or "revisit", the review is not done. Prose descriptions of threats are useful context, but they are not decisions. A threat with a decision is actionable; a threat with a description and a recommendation is still open. The table format enforces this: you cannot write a row without filling in every column.

Pitfall 6: Running the review after the code is written
The tell: a developer submits a pull request and adds "here is the threat model I did" in the description. The threats identified require architectural changes, but the code is already written, tested, and the developer has moved on mentally.
Fix: Establish the expectation that the review happens in the design phase, attached to the design doc or the spec, not in the PR. When a review does arrive late, run it anyway, finding a problem late is better than not finding it, but note the timing explicitly and use it as a coaching moment. The question to ask is: "What would have needed to be true for this review to happen two weeks ago?" Usually the answer involves making the review a lighter, more habitual motion rather than a heavy ritual that gets scheduled separately.

Terms used.
Feature threat review: A lightweight, time boxed threat modeling session run on a single feature as part of normal design work, producing decisions rather than a report.
Timebox: A fixed time limit (such as 30 minutes) that keeps a review fast and forces prioritization. The timebox is not a target to hit; it is a ceiling not to exceed.
Threat to decision: The capture format of a lightweight review, recording each threat alongside the decision made about it (fix now, fix later, accept, N/A, or revisit). The decision column is what makes the list actionable.
Right sizing: Matching the depth of a review to the change, heavy scrutiny for new inputs or auth changes, a glance or explicit N/A for trivial edits. Right sizing is a judgment, not a formula.
Design phase: The point in development, before code is written, where threat model decisions are cheapest to act on. The design phase is the intended home of the feature threat review.
Revisit item: A threat or decision deliberately deferred for later reconsideration, with an explicit owner and date. A revisit item is not a failure; it is honest accounting.
Security theater: Security activity that produces reassurance and artifacts but changes no real decision and reduces no real risk. Standing threat review meetings with no connection to work in progress are a common form of security theater.
Facilitator: The person who runs the clock, keeps the review moving, prevents rat holing, and ensures every threat gets a decision rather than a discussion. In a solo review, you play this role for yourself.
STRIDE: The mnemonic prompt set of six threat categories (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) used at step 4 to generate concrete threats from the sketch and boundaries.
Trust boundary: A line marking where data or control crosses from one zone of trust into another. The boundaries marked in step 3 are where STRIDE attention is concentrated.
Attacker persona: A named, characterized adversary (with motivation, capability, and access) used to scope STRIDE to realistic threats and filter out implausible ones.
Concrete threat: A threat phrased as a specific attacker action against a specific element, who does what to which element and how, so it can be ranked and decided upon.
Disposition: The chosen response to a threat: fix now, fix later, accept, or N/A in the context of the feature review. Rung 7 will expand this vocabulary to mitigate, eliminate, transfer, and accept with explicit owners and rationale.
Scope statement: The explicit declaration of what the review covered and what it deliberately left out, written in the "what was NOT covered" section. A scope statement prevents the document from being misread as evidence of comprehensive review.

Going deeper.

Read:
The Threat Modeling Manifesto (threatmodelingmanifesto.org) is short, opinionated, and worth reading in full. Its core claim, that the output of threat modeling is decisions, not documents, is the philosophical foundation of this lesson.
Adam Shostack's writing on "lightweight threat modeling" and "agile threat modeling" describes the evolution from heavy, infrequent models toward the habitual, right sized reviews this lesson teaches. His framing of "when, what, why, how" maps cleanly onto the workflow here.
OWASP's Threat Modeling Cheat Sheet covers practical guidance on running threat models in engineering teams, with attention to the tradeoffs between lightweight and comprehensive approaches.

Practice:
Run the full workflow on a feature you are designing right now. Set a real timer. Do not skip the sketch. Fill in every row of the table, including the decision column. Note how long it actually took and where the time went.
Run a second review on a different feature, this time with one colleague. Compare what each of you surfaced independently before discussing. The delta, the things your colleague saw that you missed, and vice versa, is a direct measure of the blind spot problem that solo reviews cannot fully address.
Look back at a feature you built in the last few months. Draw the sketch now, mark the boundaries, run STRIDE. What do you find? How expensive would it be to address anything significant now versus during design?

Bridge to rung 6:
The threat to decision list you have just produced assigns a rough severity (high/medium/low) by intuition. That intuition is often good enough to make a fix now decision obvious, and it will always make the true low severity items obvious. But the middle band, the medium severity items where "fix later" and "accept" are genuinely close calls, is harder. Which medium threats deserve a ticket this sprint versus next quarter versus an explicit acceptance? The answer requires reasoning about likelihood and impact with slightly more structure than gut feel.

Rung 6 introduces qualitative banding, a lightweight, explicit framework for scoring likelihood and impact in coarse buckets and multiplying them into a priority tier. It does not add false precision; it adds shared vocabulary so two engineers discussing the same threat reach the same priority without arguing. The threat to decision list you produce at rung 5 is the raw input. Rung 6 shows you how to rank it so effort goes where it matters most.


Part 10. Ranking Risk Likelihood Impact.

Ranking Risk, Likelihood no Impact.
You can't fix everything at once, so sort by how bad and how plausible, then make a call.

Tier: Intermediate Lesson handle: The rung 5 threat list ranked with coarse likelihood/impact bands, sorted into fix now / fix later / accept, with a paragraph defending the top and bottom rankings and one threat re ranked after reconsideration.

Intuition.

Picture the trauma bay of a busy emergency department on a Saturday night. Twelve patients arrive in forty minutes. The triage nurse does not treat them in the order they walked in. She does not treat the most interesting case first, or the patient who is yelling the loudest, or the one whose injury sounds the scariest when described out loud. She sorts by two axes, how severe is this, and how urgent is this, and then she makes a call: resuscitation room immediately, treatment room within ten minutes, waiting room with a check every hour. That sorting is not a medical verdict. It is a judgment call under uncertainty, made with imperfect information, that allows the whole department to function instead of freezing while everyone debates who to help first. She will re triage the waiting room patient if his color changes. The ranking is not permanent; it is current best judgment.

Now picture a weather forecast. A good meteorologist does not say "there is a 73.2% chance of rain tomorrow at 2:47 PM." She says "high chance of afternoon showers." That number sounds more precise, but it is not more honest, the model uncertainty swamps any claim to one decimal place accuracy. The qualitative band captures what the data actually supports. Anyone who tells you their threat list has been ranked on a scale of 1, 10 with two decimal places has not done more rigorous work than the person with three bands. They have just hidden their guesswork behind arithmetic.

Ranking threats is triage. You take the raw list that came out of your feature threat review (rung 5), and you sort it by two independent questions: how plausible is this, and how bad would it be? Then you combine those into a rough rank and split the list into three buckets: fix now, fix later, accept. The whole exercise is in service of making decisions, not producing a perfect rank, not proving you were thorough, not covering yourself. The payoff is that when you walk out of the room, every threat has a bucket, someone is responsible for each bucket, and nothing fell through because it was hard to think about.

What's actually happening.

Risk ≈ likelihood no impact, informally.

Risk is not a thing you can measure directly. It is a concept that combines two other estimates, how probable is the bad outcome, and how much would it hurt, into a single ordering signal. You do not need a formula. The informal version is: a likely thing with small harm is a lower priority than an unlikely thing with catastrophic harm, and a very likely thing with very large harm goes to the top of the stack immediately. That mental model gets you most of the way there.

The multiplication metaphor is useful because it makes two important things visible. First, either factor alone can dominate. A threat that is near certain but trivially reversible (someone can enumerate your public list of product categories) might land lower than a threat that is improbable but catastrophic (a credential compromise that exposes your entire customer table). Second, a zero in either dimension effectively removes a threat from consideration, something that is technically possible but for which you have eliminated every attacker path has a likelihood that rounds to negligible, regardless of how bad it would theoretically be. This is why controls already in place matter: a threat that exists on paper but is behind three working mitigations is not the same risk as one with no controls at all.

You are not doing actuarial mathematics. You are doing ordered judgment. The result does not need to survive a statistics audit; it needs to survive a ten minute conversation with your tech lead.

Likelihood factors.

Likelihood asks: if an attacker in the relevant persona tried this, how probably would it succeed, and how often would they try?

Surface exposure is the first dial. Is this threat path reachable from the public internet, from any authenticated user, from a specific role, or from someone with physical access to a server? The more restricted the starting position, the lower the likelihood. A stored cross site scripting payload in a field only editable by admins is far less likely to reach victims than one in a field editable by any registered user.

Required attacker skill is the second dial. Some attacks are commodity, they are packaged in off the shelf tools, covered in tutorial blog posts, and require no custom research. An attacker who has decided to target your application can execute them immediately. Other attacks require original vulnerability research, months of reconnaissance, or custom exploit development. The commoditization of an attack technique dramatically increases likelihood, regardless of how impressive the technique sounds in a textbook. An automated credential stuffing attempt against your login endpoint is a near certain regular occurrence. A novel side channel attack against your specific hardware configuration is a remote theoretical.

Already automated is the third dial, and it is really a special case of required skill. Some threats are not just technically feasible but are being actively attempted against every internet facing service all the time. Brute force login attempts, dependency vulnerability scanning, and injection probes are not hypothetical; they are ambient. If your surface is exposed and the attack is automated, your likelihood band is high regardless of whether you have ever been specifically targeted.

The combination of these three factors gives you a band. You are not computing a number. You are asking: is this high, medium, or low? High means motivated, capable, and likely to try attackers can reach this with commonly available tools. Medium means some barrier exists, attacker skill, access restriction, or novelty. Low means the path requires unusual capability, highly restricted access, or attack techniques that are not yet widely available.

Impact factors.

Impact asks: if this threat succeeds, how bad is it really?

Blast radius is how far the damage propagates. A vulnerability that leaks a single user's preference settings on request has a blast radius of one record. A vulnerability in a shared session cache that allows arbitrary session fixation has a blast radius of every active user. A vulnerability in an admin API that allows schema modification has a blast radius of the entire data model. Always ask: if this goes wrong at scale, what is the worst reasonable outcome?

Data sensitivity is about what kind of information is at stake. Public metadata and internal counters are low sensitivity. Personal information, names, emails, behavioral records, is higher. Financial data, credentials, health information, and anything with regulatory significance (data subject to a specific compliance regime) are at the top. Sensitivity is not just about embarrassment; it is about the actual harm caused to real people if the data escapes and the legal and contractual consequences to your organization.

Reversibility asks whether you can undo the harm. A threat that allows an attacker to read data cannot be undone once the read happens, you cannot un expose information. A threat that allows corruption of a database can sometimes be mitigated by restoring from backup, which introduces downtime and data loss but is at least bounded. A threat that poisons a machine learning training set or injects data that gets propagated to downstream systems may be irreversible in practice. Irreversibility pushes impact up.

Regulatory and reputational weight is a real factor even though it is not purely technical. A threat that results in a breach of specifically regulated data (health records, payment data, personal data with notification requirements) carries consequences beyond the immediate technical harm, fines, mandatory disclosures, loss of certifications, press coverage. These downstream consequences are part of the impact estimate. You do not need to quantify them to a dollar figure; you need to acknowledge they exist and let them influence your band.

Coarse bands and why false precision is dishonest.

You will be tempted, or someone on your team will push you, to assign numeric scores. "Rate likelihood from 1 to 10 and impact from 1 to 10, then multiply." This feels more rigorous. It produces a number. Numbers feel authoritative. But consider what you actually know: you estimated likelihood from a few minutes of conversation about attacker skill and surface exposure. You estimated impact from a rough sense of blast radius and data sensitivity. Neither of those estimates was measured. Neither has an error bar. Multiplying two guesses produces a precise sounding guess, not a measurement.

Worse, numeric scoring invites false comparisons. A threat scored 7.4 looks meaningfully different from one scored 6.9, but your estimates do not support that distinction. It implies a level of accuracy that would require actuarial data you do not have. It gives your ranking false authority, people treat the number as a fact and stop interrogating the underlying reasoning, which is where all the insight lives.

Qualitative banding is more honest and, in practice, just as useful. High/medium/low for likelihood crossed with high/medium/low for impact gives you nine cells. You can collapse those nine cells into a three level priority order without any arithmetic. High likelihood and high impact is unambiguously your top priority. Low likelihood and low impact is unambiguously your bottom. The interesting judgment calls live in the middle, medium/medium, high/low, low/high, and those are exactly where you want your team's conversation focused, not on whether something is a 6.8 versus a 7.1.

The three band system also survives honest uncertainty. When you genuinely do not know if something is medium or high likelihood, you can say "probably medium, possibly high, let's keep it in view" without having to pretend you know whether it is a 5 or a 7.

The fix now / fix later / accept split as the payoff.

The point of ranking is not the rank itself. The rank is a means to an end. The end is sorting your threat list into three buckets that have different action implications.

Fix now is the bucket for threats where the combination of likelihood and impact means you cannot ship or proceed without a control in place. These are the threats that, if they materialized the day after you deploy, you would have no defensible answer for. They block progress. Concretely, fix now threats are those that land in the high impact / high likelihood cell, and often anything high impact with even medium likelihood deserves serious consideration here.

Fix later is the bucket for threats that are real, warrant a control, but do not block your current sprint. They get a ticket, an owner, and a revisit date. They are not forgotten or dismissed, they are deferred with intention. Medium likelihood / medium impact lives here most often, as does high likelihood / low impact (something annoying that will happen often but causes limited damage), and occasionally low likelihood / high impact when you judge the probability genuinely remote.

Accept is the bucket for threats that, after honest scrutiny, you decide to tolerate in their current form. This is not the same as ignoring them. Accepted risks are recorded explicitly, what the risk is, why you chose to accept it, who owns that decision, and when it gets revisited. A risk you can articulate and defend is a risk you have actually thought about. The distinction between accept and ignore is the written record. Accept without a record is just ignore with plausible deniability.

The three bucket outcome is what you bring out of the room. Not a ranked table for its own sake, but three lists: what's blocking, what has a ticket, and what's written down as accepted. That is a set of decisions. That is what threat modeling is for.

The canonical discriminator: exploitability over theoretical severity.

When two threats are close in your ranking and you need to break the tie, the right question is almost always: which one is more readily exploitable in practice? A theoretically severe threat that requires compromising three other systems first, finding a race condition with a millisecond window, and having authenticated access to an endpoint only used by internal tools is less urgent than a moderately severe threat any external user can trigger with a single malformed request. Severity describes the worst case; exploitability describes what will actually happen to you.

This is why "trivial PII leak beats theoretical privilege escalation behind three other breaks" is a useful heuristic. A personally identifiable information exposure that requires nothing but knowing a user ID in a predictable format and hitting an unauthenticated endpoint is almost certain to be discovered and exploited. A privilege escalation that requires first compromising an admin account, then exploiting a race condition in a job queue, then issuing a correctly formatted internal RPC is possible but operationally remote. The PII leak ranks higher, even if a pure severity assessment would put privilege escalation above it.

Exploitability pulls together the likelihood side of your estimate, but it also corrects overweighting of scary sounding names. "Privilege escalation" sounds serious. "Information disclosure" sounds mild. Neither name tells you the actual risk. The actual risk is: how hard is it to pull off, and how bad is the realistic outcome when someone does?

Defending and re ranking as judgment, not verdict.

A ranking is an argument, not a finding. When you present your ranked list, you should be able to explain, in two or three sentences, why the top item is there and why the bottom item is there. If you cannot explain those, you have probably been doing pattern matching rather than reasoning. "It involves the database so it must be high" is not reasoning. "An unauthenticated endpoint returns user records based on a sequential integer ID; any external actor can enumerate it, the data includes email addresses, and there's no rate limiting" is reasoning.

When someone challenges your ranking, and someone should, because disagreement surfaces evidence you missed, the right response is not defensiveness. It is to ask: what do you know that changes the likelihood or impact estimate? If a colleague points out that the endpoint you thought was public is actually behind an OAuth gate you didn't notice, your likelihood estimate drops. If a security engineer points out that the data in that store is also used for two factor authentication seed values, your impact estimate rises. Re ranking in response to new information is not weakness. It is the model working correctly.

The ranking is not a verdict you are defending in court. It is your current best judgment given what you know. Document the reasoning briefly, invite challenge, and update when challenged with substance.

Two failure modes to avoid.

Gold plating low risks is the failure mode where a team spends significant engineering time eliminating a threat that, on honest analysis, has negligible likelihood or trivially bounded impact. This happens partly because some threats are technically interesting and partly because it is psychologically easy to work on the threat you understand. The cost is opportunity: every hour spent on a low risk is an hour not spent on a high one. A coarse ranking that honestly reflects this should make the wasted effort visible.

Waving away hard high risks is the opposite failure mode and the more dangerous one. Some threats are genuinely hard to address, they require rearchitecting a core pattern, negotiating a dependency change, or having a conversation about a design decision that someone senior made. It is tempting to under rank these by finding reasons the attacker couldn't really get there, or by reclassifying the impact as lower than it honestly is. The tell is when your ranking conveniently places all the hard to fix items in the accept or fix later buckets. A ranking that never produces uncomfortable fix now decisions is probably not an honest ranking.

Both failure modes share a root cause: the ranking was made to serve the team's comfort rather than to map reality. The discipline of defending the top and bottom items out loud, explaining why they are where they are, to someone who will ask questions, is the best check against both.

The workflow (copy this).

Input: The raw threat list from your rung 5 feature threat review.

1. Take the raw list as is.
Do not sort, filter, or combine anything yet. Every threat from the review goes in. Resist the urge to pre cut anything before ranking, that pre cutting is the ranking, done silently and without scrutiny.

2. Band each threat on likelihood.
For each threat, ask three questions: How reachable is the attack path from the relevant attacker persona? How much skill or custom tooling does it require? Is this attack commonly automated or commodity? Assign a band: H (high), M (medium), or L (low). Write one phrase of reasoning next to each, not to show your work for its own sake, but because the phrase is the check against hand waving. If you cannot write the phrase, you have not actually thought about it yet.

3. Band each threat on impact.
For each threat, ask: What is the blast radius if this succeeds? What is the sensitivity of any data at risk? Is the damage reversible? Are there regulatory or reputational multipliers? Assign a band: H, M, or L. Again, one phrase per entry.

4. Combine into a rough rank.
High/High goes to the top. Low/Low goes to the bottom. For everything in between, use the following rough order: High/Medium and Medium/High are next. Medium/Medium is middle. High/Low and Low/High depend on context, high frequency/low damage is often lower than low frequency/high damage, but not always. Look at exploitability as the tiebreaker: which one is more readily triggered by a realistic attacker right now?

5. Sort into the three buckets.
Go through the ranked list top to bottom and assign each threat a bucket: Fix now, Fix later, or Accept. The canonical question for fix now is: "Would I be embarrassed to explain, the day after launch, why this had no control?" For accept, the canonical requirement is: you must write a sentence explaining why it is tolerable and who owns the decision.

6. Defend the top and the bottom.
Write one paragraph for the highest ranked threat explaining, in plain language, why it earned that position. Write one paragraph for the lowest ranked (accepted) threat explaining why you are comfortable leaving it in the accept bucket. Do this out loud in the room if you are in a group. It surfaces the assumptions.

7. Re rank where challenged.
Invite one round of challenge. For each objection, ask what new information it introduces about likelihood or impact. If there is new information, update the band and let the rank change. If the objection is "but that sounds really serious," ask for the concrete evidence that changes the estimate. Document the final ranking with any re ranking and the reason for the change.

Produce the artifact.

Your artifact is a ranked risk table with a short defense paragraph appended.

Pitfalls.

Pitfall 1: Inventing precise numeric scores
The tell: your ranking table has numbers like 7.4, 6.8, or 3.2. People are treating these as measurements rather than estimates.
Fix: Replace numeric scores with bands. If the team resists, ask them to explain what measured data produced the 7.4 versus 6.9 difference. The inability to answer is the argument.

Pitfall 2: Ranking by scary sounding name rather than exploitability
The tell: "Privilege escalation" and "SQL injection" float to the top of every list regardless of whether the specific instance is realistic, while "information disclosure" threats with trivial paths sit near the bottom.
Fix: For each top ranked threat, write the concrete attacker action and the concrete path. If you cannot write a specific sentence describing how a real attacker gets there from a realistic starting position, the rank is based on the category name, not the actual threat.

Pitfall 3: Gold plating cheap low risk fixes
The tell: The team spends the most time discussing a fix later or accept level threat because the fix is interesting or quick to implement. High ranked threats are deferred because they are architecturally complex.
Fix: Use the ranked table as a forcing function. Address fix now items before working on any fix later item. If you find yourself implementing a fix for a fix later item before the fix now ones are done, stop and ask why.

Pitfall 4: Ignoring high risks because the fix is hard
The tell: All the fix now items happen to be small, easy changes. The threats that would require real rework are in fix later or accept.
Fix: Separate the ranking from the disposition. Rank first on likelihood and impact, then decide the bucket. If a high/high threat ends up in accept, that decision needs explicit executive awareness and a written record, it should not slide there silently because the fix felt expensive.

Pitfall 5: Treating the ranking as final
The tell: The ranked table is archived at design time and never revisited even as the system changes, new information emerges, or context shifts.
Fix: Attach a revisit trigger to every accept entry and at least a ticket to every fix later entry. Threat rankings are current best judgment; they should be re evaluated when mitigating controls change, when adjacent systems change, or on any time interval you deem appropriate for the risk level.

Pitfall 6: Forgetting controls already present
The tell: Threats are ranked as if no controls exist, inflating the likelihood band for things that already have solid mitigations in place.
Fix: Before assigning likelihood bands, note any existing controls on each threat. A threat behind a working control has lower effective likelihood than the same threat on an unprotected path. The ranking should reflect the current state of the system, not the threat in a vacuum. (Note that the residual risk, what remains after the control, is what you are ranking.)

Terms used.
Risk, a threat weighted by how likely it is and how much it would cost; informally likelihood times impact.
Likelihood, a qualitative estimate of how probable a threat is, considering exposure, required attacker skill, and whether the attack is already automated.
Impact, a qualitative estimate of how much harm a threat would cause, considering blast radius, data sensitivity, reversibility, and regulatory weight.
Blast radius, how far the damage from a successful attack spreads, from a single record to an entire dataset or system.
Data sensitivity, how damaging exposure of given data would be, ranging from public metadata to credentials or personal data with regulatory significance.
Reversibility, whether the harm from an attack can be undone after the fact.
Qualitative banding, rating risk in coarse ordinal levels (high/medium/low) rather than invented precise numbers.
False precision, assigning exact numeric scores to estimates that were never measured, implying more rigor than the underlying data supports.
Exploitability, how readily a vulnerability can actually be exploited in practice, used to prioritize over theoretical severity.
Fix now / fix later / accept, the three way disposition of a ranked threat list: what to address immediately, what to defer with a ticket, and what to consciously tolerate with a written record.
Residual risk, the risk that remains after a control is applied, which is the risk you are actually ranking and implicitly accepting.
Disposition, the chosen response to a ranked threat: what bucket it goes into and what action (if any) follows.

Going deeper.

Read: Look into published writing on qualitative risk assessment in security contexts, and specifically into why DREAD style scoring (a numeric scheme once used at Microsoft that assigned scores across multiple axes) has been largely retired by practitioners who used it. The critiques of DREAD are a compact, practical education in why false precision in threat ranking causes real problems. The same critiques apply to any scheme that multiplies ordinal scores. Understanding the criticism will make you a better defender of the qualitative approach when someone on your team pushes for "more rigor."

Practice: Take a second raw threat list, either from a different feature review you have done or from a practice scenario, and rank it from scratch. Time yourself. The goal is to get a complete coarse ranking with defenses for the top and bottom in under twenty minutes. Speed is not the point; the point is discovering where you hesitate, which is where your model is thin.

Examine your assumptions about existing controls: Go back to a threat you rated low or medium likelihood because a control is already in place, and ask: how confident am I that control is actually working? Is it tested? Is it enforced in all paths? A control you cannot verify is weaker than you assumed. This connects directly to rung 8, where controls become verifiable by construction.

Bridge to Rung 7: You now have a ranked list and three buckets. The fix now bucket contains threats that need something done about them before you ship. But "do something about it" is not a complete answer. Rung 7 asks the next question: what exactly is the right response? There are four fundamental options, mitigate, eliminate, transfer, or accept, and they are not equivalent. Choosing the wrong one for a given threat wastes effort, creates false confidence, or leaves residual risk you did not intend to carry. The ranked list you just produced is the input to that decision. Everything in fix now needs a deliberate disposition, not just a vague intention to "add a control."


Part 11. Mitigate Accept Transfer Eliminate.

Mitigate, Accept, Transfer, Eliminate.
Disposition is a decision, not a default: every ranked threat demands a deliberate answer, and "we should probably fix that" is not an answer.

Tier: Advanced Lesson handle: For the top three ranked threats, a disposition each (mitigate / eliminate / transfer / accept) with justification; for each mitigation, structural vs compensating classification, residual risk, and a verifiable check; and a written decision record for any accepted risk (what / why / owner / revisit date).

Intuition.

Picture a homeowner who just learned that her house sits in a flood plain. The insurance agent has laid four options on the kitchen table.

The first option is to raise the house three feet onto a new foundation. Expensive upfront, disruptive for a month, but once done, the flood water physically cannot enter, the threat is eliminated by construction. The house does not remember floods. It simply cannot experience them the way it used to.

The second option is to install a sump pump in the basement and reinforce the door seals. The water can still arrive; the controls slow it down and pump it out. Some carpet might still get damaged in a really bad storm. The threat is mitigated, its impact is reduced, but not zeroed. She is implicitly accepting the residual: the pump could fail, the storm could exceed its capacity, and she will live with that remaining chance.

The third option is to buy flood insurance. She is not making the flood less likely or less destructive; she is transferring the financial consequence to a party, the insurer, whose entire business model is absorbing exactly that kind of risk at scale. The house is just as vulnerable. Her bank account is not.

The fourth option is to look up the historical flood record, note that the last significant flood was forty years ago, decide that the cost of any of the first three options outweighs a once in a generation event, and consciously decide to live with it, writing nothing down, telling no one. That last part is the trap. "Accept" as a disposition is only legitimate when it is explicit, written, owned, and scheduled for review. The homeowner who decides verbally over coffee and then forgets has not accepted the risk; she has merely ignored it, and those are very different things.

Now picture two ways to guard a building. One approach puts a single turnstile at the only entrance to the secure wing. Everyone who wants to reach the servers must pass through it. The turnstile is a structural chokepoint: the control is as hard to bypass as the physical architecture, and a single well designed gate covers every person regardless of their intent. The other approach hires a guard who patrols the corridors, watching for suspicious behavior. The guard is valuable, they catch things the turnstile misses, they can respond to incidents already in progress, but any determined attacker who sneaks past the guard on a coffee break, or distracts them, or comes in as a cleaner, gets all the way to the servers unchallenged.

The turnstile is a structural control. The patrolling guard is a compensating control. Your threat model's job at this rung is to know which kind you have, because confusing them leads to a dangerous overconfidence: you believe you have a wall, but you actually have a watchman.

What's actually happening.

The four dispositions defined.

When a threat has been named and ranked, you must answer one question: what are we going to do about it? Every answer falls into one of four buckets.

Mitigate means adding a control, a technical, process, or architectural change, that reduces the threat's likelihood (making it harder to exploit) or its impact (limiting damage when it does). A rate limit makes brute force less practical. Encryption in transit makes eavesdropping less damaging. Input validation makes injection harder to land. Mitigation does not make the threat disappear; it changes the economics for the attacker and the consequences for you. After the control, some risk remains, that remainder is residual risk, and you are now implicitly accepting it.

Eliminate means redesigning so the threat cannot occur at all. You do not patch the SQL injection vulnerability; you switch to parameterized queries and the entire injection class vanishes for that code path. You do not monitor for server side request forgery; you route all outbound calls through an egress proxy with an allow list, so there is no path by which attacker controlled input can reach arbitrary external URLs. Elimination costs something, it often requires more redesign work upfront, but it removes the ongoing maintenance burden of keeping controls calibrated and the ongoing residual risk of those controls being bypassed.

Transfer means moving the risk to a party better equipped to hold it. Managed cloud services transfer certain infrastructure risks, a managed database handles patching, replication, and physical security, offloading those threats from your engineering team. Cyber insurance transfers financial risk. A third party identity provider transfers much of the authentication attack surface. The threat does not disappear; your exposure to its consequences does (within whatever contractual or coverage limits apply). Transfer is appropriate when the other party has structural advantages, scale, specialization, dedicated security teams, that make them genuinely better at managing the risk than you are.

Accept means deciding that the remaining risk is tolerable given its likelihood, impact, cost of treatment, and your organization's risk appetite, and recording that decision explicitly. Accept is a legitimate, sometimes wise choice. Security resources are finite; not every low likelihood, low impact threat deserves engineering time. What makes accept legitimate is the writing down: a decision record with what was decided, why, who is accountable for watching it, and when it gets revisited. What makes it illegitimate, and extremely common, is doing this verbally, or not doing it at all, and calling the result "we've accepted that risk." Unwritten acceptance is silent neglect wearing a professional costume.

Why eliminate beats mitigate beats accept when economics allow, and why all four are real tools.

The preference ordering exists for a structural reason: controls have maintenance surfaces. Every mitigation you add must be kept calibrated, monitored, patched when the control itself has a vulnerability, and tested when the system changes around it. A rate limit that was adequate two years ago may be inadequate today. An input validation rule that covered known attack patterns may not cover new ones. Structural elimination does not have this problem: the threat class is removed, not suppressed.

This does not mean eliminate is always the right answer. Raising the house is expensive. Sometimes the mitigation is cheap and the elimination would require rebuilding core architecture. Sometimes transfer is the obvious move, you should not be running your own certificate authority when a managed certificate service exists. Sometimes accept genuinely is correct, a theoretical timing attack that requires local access to a machine you already consider compromised is not worth engineering resources.

The point is that the choice should be made deliberately, with a clear eyed look at all four options, rather than defaulting reflexively to "we'll add a control" without considering whether the threat could be eliminated or whether the risk is worth treating at all.

The four dispositions in the order they should be considered, eliminate and transfer are questions asked before you default to mitigate.

Transfer via managed providers and insurance.

Transfer deserves more examination than it usually gets. When you move an authentication system to a specialized identity provider, you are not just buying convenience, you are offloading a substantial threat surface to an organization whose entire business model is defending it, who runs dedicated red teams against their own infrastructure, and who can afford to invest in protections that would be disproportionate for a single product team. That is a rational security decision, not just a build vs buy tradeoff.

The important discipline around transfer is understanding what actually transfers. Contractual indemnification does not transfer reputational damage. An identity provider taking over credential management does not transfer your application's session handling, your authorization logic, or your data access controls. Cyber insurance covering incident response costs does not transfer the engineering work of containing a breach. You need to be precise about exactly which risk is moving to which party under which conditions, or "we've transferred that to our cloud provider" becomes a comfortable fiction that leaves most of the actual exposure with you.

Accept as a written, owned decision, not silent neglect.

The discipline of written acceptance deserves its own section because the failure mode is so common and so costly.

A team reviews a threat, decides the likelihood is low and the fix would require two weeks of refactoring, concludes informally that "it's probably fine," and moves on. Six months later, a new engineer asks why this code path has no protection against the obvious attack. No one remembers. The decision gets re examined at a much higher cost. Or worse, the attack happens, and in the post mortem no one can explain why the vulnerability was left, because there was no decision, only drift.

A proper acceptance record changes this. It says: on this date, this team looked at this specific threat, considered these alternatives, concluded the risk was acceptable for these reasons, assigned this person to monitor it, and set this date to reconsider. That record serves three functions. It demonstrates due diligence. It creates a forcing function for revisiting as context changes (the likelihood just went up because the attack became commoditized; the impact just went up because you started storing more sensitive data). And it makes the decision visible to people who join the team later, rather than leaving them to inherit invisible, unexplained gaps.

Structural vs compensating controls.

This distinction is one of the most practically important and most commonly blurred in security conversations.

A structural control changes the architecture so that a threat becomes impossible, or impossible via a specific vector. Parameterized queries do not make SQL injection harder, they make it impossible for that code path, because user input is never interpolated into the query string.

The second form doesn't make injection harder to pull off, there is no code path left for it to occur on.

An append only audit log does not make tampering with records harder, it makes retroactive alteration impossible by construction. An egress proxy with an allow list does not make SSRF harder, it makes it impossible to reach any destination not on the list. The control works independently of whether an attacker tries hard, whether an engineer forgets to apply it in one place, or whether monitoring is up.

A compensating control assumes the threat may still occur and limits the blast radius or increases the chance of detection. Rate limiting assumes a brute force attempt may arrive and slows it down. Anomaly detection assumes something bad may be happening and alerts on it. Encryption at rest assumes an attacker may reach the storage layer and reduces what they can read. These controls are genuinely valuable, defense in depth requires them. But they have two properties structural controls lack: they can be tuned wrong, and they can be bypassed.

The danger is treating a compensating control as though it were structural. "We have monitoring" is not the same as "this threat cannot succeed quietly." "We have rate limiting" is not the same as "brute force is architecturally impossible." When a team believes their compensating control is structural, they do not invest in the structural fix, and they do not treat the residual risk with appropriate seriousness.

Defense in depth means layering both kinds. Structural controls at the core, compensating controls in the surrounding layers. The failure mode to avoid is having only compensating controls and calling the posture strong.

Residual risk as the implicit acceptance after any control.

Here is the uncomfortable truth: every mitigation leaves a residual risk, and that residual is an implicit acceptance. When you add rate limiting to prevent brute force attacks, you are implicitly accepting that a very slow, patient attacker who stays under the rate limit might eventually succeed. When you add encryption in transit, you are implicitly accepting the risk that a compromised endpoint could still exfiltrate data before it is encrypted. When you add an authentication layer, you are implicitly accepting the risk of credential theft.

Good threat modeling names residual risks explicitly rather than leaving them implied. For each mitigation, the question is: after this control, what threat scenario still works? What would have to be true for an attacker to succeed despite the control? That remaining scenario is the residual risk you are now accepting. If the residual is unacceptable, you need a stronger or additional control. If it is acceptable, you should say so, in writing, with an owner.

This is also why "defense in depth" is more than a slogan. When you stack a structural control with compensating controls around it, the residual of the structural control (which should be very small) is covered by the compensating controls, and the residual of those compensating controls is reduced by the structural control behind them. The layers protect against each other's failure modes.

Cost in complexity, latency, friction, and why over heavy controls get routed around.

Security controls are not free. They add code that must be maintained. They add latency that affects user experience. They add friction that affects developer velocity. They add complexity that creates new failure modes. A control that is too expensive to operate will eventually be turned off, bypassed, or degraded, often quietly.

This is a real dynamic in engineering organizations. A security control that adds two seconds to every API call will face enormous pressure to be removed or disabled. An authentication step that requires a second factor on every action will be circumvented by users sharing sessions or engineers disabling it in development environments that later leak to production. A monitoring rule that fires a hundred false positive alerts per day will be muted, and then real alerts will be missed.

When you choose a mitigation, you are not just choosing a technical control, you are choosing a maintenance burden, a performance contract, and a friction budget. A control that is theoretically sufficient but practically unsustainable is worse than a slightly weaker control that actually stays on. The best controls are the ones that require the least ongoing human attention to remain effective, which is another argument for structural controls over compensating ones.

Tying mitigations to verifiable checks.

A mitigation that exists only as an intention, a decision in a threat model document, a comment in a PR, a verbal agreement in a review meeting, is not a mitigation. It is a plan that has not been executed, or an execution that has not been confirmed, or a confirmation that will not be repeated when the codebase changes.

A verifiable control has a test or assertion attached to it. For a structural control like parameterized queries, the verifiable check might be a linter rule that flags dynamic query construction, combined with an integration test that attempts injection and verifies it is rejected. For a compensating control like rate limiting, the check might be a test that fires requests at a rate above the limit and asserts the expected response. The check serves two purposes: it confirms the control is actually deployed, and it provides a regression guard, if someone removes or breaks the control later, the check fails, and the regression is caught before it reaches production.

This is the difference between a living security posture and a security posture that erodes silently. Controls without tests are beliefs. Controls with tests are facts.

The workflow (copy this).
Take one ranked threat from your priority list. Use the fix now / fix later ranking from Rung 6. Start with the highest priority threat that does not yet have a disposition.
Consider all four dispositions before committing to one. For each:
Eliminate: Is there a redesign that makes this threat impossible? What would it cost in time, complexity, and dependencies removed or changed?
Transfer: Is there a managed service, provider, or insurance product that is structurally better positioned to hold this risk? What exactly would transfer, and what would remain?
Mitigate: What control reduces likelihood or impact? Is it structural or compensating? What is the residual risk after the control?
Accept: Is the untreated risk tolerable given likelihood, impact, and cost of treatment? If yes, can you write that down with an owner and a revisit date?
Pick one disposition with an explicit rationale. Write one or two sentences explaining why this disposition is appropriate for this threat given your system, your team, and your risk appetite. "We're mitigating because elimination would require restructuring the data layer and the residual risk is low" is a rationale. "We'll add rate limiting" is not.
If you chose mitigate: classify the control. Is it structural (makes the threat impossible by construction) or compensating (assumes the threat may occur and limits damage)? If you called it structural, pressure test that claim: is there any realistic scenario in which an attacker succeeds despite the control? If yes, it is compensating.
Name the residual risk. After your control, what attack scenario still works? Write one sentence describing it. This is the risk you are implicitly accepting. If it is unacceptable, go back to step 2.
Attach a verifiable check. What test, assertion, or automated check would fail if this control were removed or broken? Assign it an owner. If you cannot name a verifiable check, the control is an intention, not a fact.
If you chose accept (or if the residual risk from a mitigation warrants its own record): write the decision record. Fill in: what the threat is, why you are accepting it, who owns this decision, and what date triggers a revisit. A change in context, new data sensitivity, new attack commoditization, new regulatory requirement, should trigger an early revisit regardless of the scheduled date.

Repeat for each threat in your priority list, working down until you reach threats where the cost of any treatment exceeds the risk.

Produce the artifact.

The artifact has two parts: a disposition table covering your top threats, and a decision record for any accepted risks.

Fill one disposition row per threat. Fill one decision record for every threat you are accepting (whether the primary disposition is accept, or whether you have a mitigation with a non trivial residual you are explicitly accepting).

Pitfalls.

Pitfall 1: Reflexively mitigating when elimination is cheap
The tell: The team immediately jumps to "we'll add a control" without asking whether the threat could be removed from the architecture entirely. Common in codebases where the structural change would touch established patterns, it feels easier to add a check than to change the design.
Fix: Make elimination the first question in every disposition discussion. Ask: "Is there a redesign that removes this threat class entirely? What would it cost?" If the cost is within a sprint and the threat class is significant, elimination is usually worth it. Only move to mitigation if elimination is genuinely disproportionate.

Pitfall 2: "Accepting" risk verbally with no owner or revisit
The tell: Someone in a review says "that's low enough risk, we don't need to do anything," everyone nods, and nothing gets written down. The threat model has a gap, no one knows why, and six months later the conversation repeats.
Fix: Accept is a decision that requires a decision record. No exceptions. If you are not willing to write it down, own it, and set a revisit date, you are not accepting, you are avoiding. The extra five minutes to fill in the template is the cost of intellectual honesty.

Pitfall 3: Mistaking a compensating control for a structural one
The tell: The team says "we're protected against injection because we have WAF rules" or "we're protected against privilege escalation because we have logging and alerting." These are compensating controls, they assume the attack may occur. Treating them as structural leads to under investment in the actual structural fix.
Fix: For any control you call structural, apply the pressure test: is there any realistic scenario in which an attacker succeeds despite this control? If yes, it is compensating. Structural controls admit no such scenario for the specific threat class they address. When in doubt, classify as compensating and treat residual risk accordingly.

Pitfall 4: Ignoring residual risk
The tell: The disposition table has a mitigation column but no residual risk column. The team believes that applying a control means the threat is handled. No one asks what attack scenario still works after the control.
Fix: Make residual risk a mandatory field. For every mitigation, write one sentence describing the attack that still works. If the residual is non trivial, either add a second control or write an explicit decision record accepting the residual. Leaving it unnamed means you are accepting it without knowing you are.

Pitfall 5: Adding controls so heavy they get bypassed
The tell: A security control that causes significant developer friction, significant latency, or significant operational overhead quietly gets disabled in staging environments, turned off during incidents, or worked around by engineers under deadline pressure. Nobody updates the threat model.
Fix: Before committing to a control, ask: will this control still be in place and calibrated correctly in eighteen months? If it requires constant maintenance or imposes enough friction to generate workaround pressure, it will degrade. Prefer controls with low ongoing maintenance burden. Lighter controls that stay on are better than heavy controls that get bypassed.

Pitfall 6: Mitigations that live only as intentions with no test
The tell: The threat model says "input will be validated before database access." The code review approves it. Six months later, a new contributor adds a fast path that skips the validation layer, because it was a convention in documentation rather than an enforced constraint. Nobody catches it until an incident.
Fix: Every mitigation gets a verifiable check at merge time. A linter rule, an integration test, a CI assertion, a security test that fails if the control is removed. The check is the difference between a mitigation that degrades silently and one that catches its own regression.

Terms used.
Disposition, the chosen response to a ranked threat: mitigate, eliminate, transfer, or accept. A disposition is a decision, not a category, it requires a rationale and an owner.
Mitigate, to add a control that reduces a threat's likelihood or impact without eliminating the threat class entirely. Always leaves residual risk.
Eliminate, to redesign so a threat cannot occur at all. Preferred over mitigation when affordable because it removes the ongoing maintenance burden and residual risk.
Transfer, to move a risk's consequences to a party better positioned to hold them, such as a managed provider, a specialized service, or an insurer. The threat remains; your exposure to consequences changes.
Accept, to decide that a residual risk is tolerable and record that decision explicitly with an owner and a revisit date. Not the same as ignoring or forgetting.
Residual risk, the risk that remains after a control is applied. Every mitigation leaves residual risk; naming it makes the implicit acceptance explicit.
Structural control, a control that makes a threat impossible by construction for a specific vector. Parameterized queries for injection, an egress proxy for SSRF. Does not require an attacker to fail, they simply cannot succeed via that path.
Compensating control, a control that assumes a threat may occur and limits damage or increases detection. Rate limiting, monitoring, encryption at rest. Valuable as defense in depth, but not a substitute for structural controls.
Defense in depth, layering controls so that a single bypass does not equal compromise, with structural controls at the core and compensating controls in surrounding layers.
Decision record, a written note capturing a risk decision: what was decided, why, who owns it, and when it gets revisited. The artifact that separates genuine acceptance from silent neglect.
Risk owner, the named person accountable for an accepted risk: monitoring the context for changes that invalidate the acceptance, and triggering re evaluation when warranted.
Verifiable control, a mitigation tied to something testable, an exploit test that flips, a CI assertion, a linter rule, so that if the control is removed or broken, the regression is caught automatically rather than discovered in an incident.

Going deeper.

Read:
The classic framing for risk treatment options appears in ISO 27001's risk treatment clause and in NIST SP 800 30's risk response section. Neither requires you to read the full standards, the risk treatment taxonomy sections are short and clarifying, particularly for distinguishing transfer and accept from each other.
The OWASP Proactive Controls catalog is a useful companion for the eliminate/mitigate decision: it shows which threat classes have structural solutions (controls that remove a class) versus which require layered compensating controls.
Gary McGraw's writing on software security architecture makes the structural vs compensating distinction in terms of "design level" versus "implementation level" controls, a framing that maps cleanly to this lesson's vocabulary.

Practice:
Take the disposition table template and apply it to a second threat set, ideally one from a different tier (try a Rung 6 risk ranked list from a colleague or from a past project). Notice which threats you reflexively mitigate when elimination was available, and which "accepted" risks lack a written record.
For any existing system you know well, audit three controls that are currently in place. Classify each as structural or compensating. Name the residual risk each one leaves. If any are described as structural but fail the pressure test (you can describe a scenario in which an attacker succeeds despite the control), reclassify them.
Write a decision record for an accepted risk in your current project. The discipline of filling in all fields, especially "what would change this decision" and a revisit date, is harder than it looks and worth practicing.

Bridge to Rung 8:
A disposition record is worthless if it lives only in a threat model document that no one reads after the design review. Rung 8 asks: how does a disposition become a fact about the system rather than an intention? The answer requires wiring dispositions into the artifacts that actually govern how the system gets built and changed, design docs, tickets, tests, and the CI pipeline. A mitigation with a verifiable check (the thing you defined in Step 6 of the workflow) is a seed of that wiring. Rung 8 is the practice of making every disposition seed grow into something the system enforces on itself, automatically, every time code ships.


Part 12. Integrating Models Into Lifecycle.

L08, Integrating Models into the Lifecycle.
A threat model that lives in a folder is a threat model that lies to you: the system has changed, the model has not, and every decision it records is now about a system that no longer exists.

Tier: Advanced Lesson handle: One earlier model integrated, a change trigger checklist, the threat decision list attached to a design doc or PR, at least two findings converted into homes (ticket + owner, test, or CI rule), plus three specific improvements to a peer's threat model.

Intuition.

Think about what happens to a building's blueprints over decades of use.

The original architectural drawings are meticulous. Every load bearing wall, every egress route, every fire suppression line is documented. The building gets built according to them, and then, because the building is alive and people use it, things change. A wall gets removed to open a floor plan. A server room replaces a storage closet. A new HVAC intake punches through what was once an exterior wall, now adjacent to a parking structure. A tenant runs ethernet cable through a fire stop.

In one version of this story, every renovation goes through the official redlining process: the blueprints get updated, the as built drawings track reality, and a structural engineer signs off on anything load bearing. In the other version, the original blueprints get framed and hung in the lobby as a kind of heritage artifact. Beautiful. Accurate as of 1987. Useless and actively misleading for anyone who needs to know what the building actually is today.

Most organizations' threat models are the framed lobby blueprint. They were accurate at launch. The system has been through twelve feature releases, two infrastructure migrations, and three acquisitions' worth of new integrations. The threat model still says "users authenticate via username/password." The system has offered SSO for two years. The model is not just out of date, it is a liability, because it signals a decision was made when no decision has actually been revisited.

Now think about a different analogy. Your house has a smoke detector. It is wired into the house's electrical system and tested quarterly. When there is smoke, it screams. It is not a note on the refrigerator that says "remember to sniff for smoke before bed." It is not a log entry from 2019 that says "we reviewed fire risk and determined smoke detectors are a good idea." It is a live sensor, wired into the thing it is protecting, that responds to real conditions automatically.

This is what a threat model integrated into a lifecycle looks like. The model is attached to the design doc, it sits next to the thing it governs. It has a list of conditions that would trigger a revisit. When a qualifying change is proposed, the process routes it through a lightweight review before it ships. Findings have owners and homes: a ticket that must close, a test that must pass, a CI rule that must not regress. The model tracks reality because it is structurally obligated to.

The goal of this lesson is to wire your threat model into the house. Not to produce a more thorough report. To make the thing alive.

What's actually happening.

Attaching the model to the design doc or PR.

A threat model that exists as a separate document, in a separate folder, maintained by a separate team, is a threat model that no one will consult when making decisions about the feature it describes. The physical distance between the model and the decision point is not just inconvenient, it is a structural guarantee that the model will be ignored.

The first integration move is embarrassingly simple: put the threat decision list in the design doc. Not linked from the design doc. In it. A section called "Threat decisions" or "Security considerations" that contains the actual table of threats and dispositions from the review session. When an engineer reads the design doc to understand how the feature works, they read the threat model. When a reviewer comments on the design doc, they can comment on the threat model. When the design doc gets updated because the feature changed, the threat model section is right there, demanding to be updated alongside it.

For changes that arrive as pull requests rather than design docs, small features, refactors with security impact, configuration changes, the same principle applies. The PR description includes the relevant threat decisions: what was considered, what was mitigated, what was accepted and why. A reviewer who cannot see the threat model cannot verify that the implementation matches it.

This is not bureaucracy. The two paragraph "Security considerations" section in a design doc takes ten minutes to write if you ran a proper Rung 5 feature threat review. Its value is not the documentation, it is that it forces the question to be asked before code is written, and it anchors the question for everyone who comes after.

Change triggered gating: which changes move the threat picture.

The strongest objection to integrating threat modeling into the lifecycle is the tax argument: if every change requires a security review, the team grinds to a halt, engineers route around the process to stay productive, and you have replaced real security work with theater. This objection is entirely correct and must be answered directly.

The answer is gating by change type, not by change existence. The threat picture of a system changes when certain specific things change. It does not change when other things change. A security review gate that cannot distinguish between the two is useless and will be abandoned.

The changes that move the threat picture, the ones that warrant a fresh review, cluster into recognizable categories:

New external input. Any time the system starts accepting data from a source it did not previously accept data from, the attack surface grows. A new API endpoint, a new file upload field, a new webhook receiver, a new message queue consumer, all of these are new attacker controlled inputs that deserve fresh STRIDE analysis.

Authentication or authorization change. Any change to how the system establishes who a requester is, or what they are allowed to do, touches the most critical controls in the model. New login flow, new OAuth scope, new role, removed permission check, changed session lifetime, these need review because the controls protecting every other threat often depend on auth being correct.

New data store. When the system starts persisting data somewhere new, a new database, a new cache, a new S3 bucket, a new queue, questions of confidentiality, integrity, and access control are freshly opened. What is sensitive in that store? Who can read it? Can it be tampered with? These are not questions that carry over automatically from the old stores.

New integration. A new dependency on an external service, a new third party SDK, a new upstream API, each adds a new trust boundary. What is the system now trusting? Under what conditions? What can that dependency do to the system if it misbehaves or is compromised?

New trust boundary. Any architectural change that moves where trust zones meet: a service getting split out behind an API gateway, a previously internal service getting exposed externally, a new admin interface, a new background worker with elevated privileges.

Any change to how secrets or credentials are handled. Changes to where keys live, how they rotate, who can access them, or how they flow through the system are always in scope.

This list is a checklist, not a heuristic. The right way to use it is to maintain it explicitly as part of the model's living documentation, and to classify proposed changes against it as a routine part of the development process, ideally in the PR template or the design doc template so that it happens automatically.

Saying explicitly what does not need review.

This is the move most teams skip, and it is what separates a sustainable process from a tax.

For every category in your change trigger checklist, there is a corresponding category of changes that explicitly do not require a new review. Write those down too.

A CSS change does not require a security review. A refactor that moves code between files without changing behavior does not require a security review. Adding a unit test does not require a security review. A dependency version bump that patches a known CVE already in your accepted risk log does not require a new design level review (though it does need to close the relevant finding). A localization string change does not require a security review.

When you write the exemptions down, two things happen. First, engineers know they can ship the easy thing without routing it through the process, which eliminates the perception of tax for the vast majority of changes. Second, you create an implicit accountability structure: if someone tries to use an exemption for a change that isn't actually exempt, the checklist exposes the reasoning gap.

The exemption list is not a loophole. It is the thing that makes the trigger list credible. A gate that admits everything provides no signal. A gate that admits the right things, and demonstrably exempts the rest, provides a lot.

Living artifact: the model tracks reality.

A threat model is not a snapshot. It is a commitment that the analysis tracks the system as the system evolves. This sounds obvious and is almost universally ignored.

The practical mechanism is a revisit cadence attached to the model document itself. Every threat model should have, in its metadata or its final section, a set of revisit conditions: "Revisit this model when: (a) any item on the change trigger checklist fires, (b) a finding in the accepted risk column reaches its review date, or (c) a significant incident occurs that the model did not anticipate."

The revisit on change trigger is the routine case: whenever a qualifying change is proposed, someone with context updates the relevant section of the model before the change ships. This does not mean rewriting the whole model. It means adding a row to the threat table if the change introduces a new threat, updating a disposition if a previous decision no longer holds, and marking stale sections as stale so they get addressed.

The revisit on review date is for accepted risks. When a team decides to accept a risk, to ship knowing a threat is real and unmitigated, they should record not just who owns the decision but when it gets revisited. Accepted risks are not eternal decisions. The system changes. The threat landscape changes. What was acceptable risk for a beta product with three users may be unacceptable risk for a product with a million. The review date is the mechanism that prevents accepted risk from quietly becoming forgotten risk.

The revisit on incident is the most valuable and most painful. When something goes wrong in production, the right question is not just "what failed" but "what did our threat model say about this." If the model did not anticipate the incident, that is a signal: either the scope was too narrow, or a persona was under modeled, or a boundary was missing, or assumptions were wrong. The incident is free information about what the model missed. Use it.

A threat model has exactly one status at a time, the revisit conditions are what move it out of Stale before it becomes a fossil.

Connecting findings to homes.

A threat model that produces a list of threats and nothing else has produced a document. A threat model that produces a list of threats with actions has started to produce security.

Every finding that is not explicitly accepted needs a home. A home is the concrete place where the finding lives so it gets acted on. There are three canonical homes, and each has a different function:

A ticket with an owner. The finding becomes a work item in the team's issue tracker. It has an assignee who is accountable for it, a description of what needs to be built or changed, a link back to the threat model entry that generated it, and an acceptance criterion that makes it clear when it is done. The ticket is how the finding survives the sprint it was created in. Without a ticket, findings live in meeting notes and get forgotten.

A test in the test suite. The finding becomes an automated test that verifies the control is in place. This is the most durable form of home for a mitigated threat. A test that checks "unauthenticated requests to /admin return 403" will continue to check that for as long as the test suite runs, which is to say, forever, automatically, with every build.

This is the regression guard for finding T 01 in the finding to home mapping below, it fails the build the moment the check is removed, not just when someone notices. A test that checks "the export function does not include password hash in the response fields" will catch a regression if someone touches that code two years from now. The test is not documentation of the decision. It is a regression guard: it will tell you if the decision ever gets undone.

A CI rule. For classes of threat that map to static patterns, SQL injection, hardcoded credentials, known vulnerable dependency versions, the finding can become a SAST rule or a dependency scanning policy in CI. This is different from a test in that it is a guardrail: it prevents the class of threat from being reintroduced anywhere in the codebase, not just in the specific place the finding was found. A CI rule that fails the build on does more work than a code review comment on a single PR.

Accepted risks are the fourth case. They also need a home, and it is the decision record: the written note in the threat model that says what was decided, why, who is the risk owner, and when it gets revisited. An accepted risk without a decision record is a hidden risk. It exists, but no one will know to revisit it, and no one can reconstruct the reasoning when the system changes.

The mapping from finding to home should be mechanical. After every review session, before the session is considered complete, someone runs through every non accepted finding and confirms it has a home. This takes five minutes and is the difference between a threat model that reduces real risk and one that produces paperwork.

Reviewing others' models: what to look for.

At the advanced level, you will be asked to review threat models that others have produced. This is high leverage work and needs its own discipline.

The most common failures in peer threat models are not wrong answers, they are missing questions.

The missed boundary. The diagram shows data flowing from user to service to database, with a trust boundary at the user to service edge. But there is also an admin API, used by the deployment pipeline, with no boundary drawn. Or the service calls a third party analytics endpoint, and that call crosses a real boundary that was never marked. Walk the diagram looking for every place data leaves or enters a component that is not under the team's full control. If there is no boundary there, ask why.

The ignored persona. The model considered the external attacker and the anonymous internet user. It did not consider the authenticated user who is malicious rather than confused. It did not consider the insider: the employee, the contractor, the person who has legitimate access to the deployment pipeline. It did not consider the supply chain attacker who controls a dependency. Ask: who is a realistic adversary for this system that the personas section does not name?

The fake accept. A threat disposition of "accept" should be accompanied by a rationale: why is this risk tolerable, what is the exposure if it materializes, who is accountable for that exposure, and when does the decision get revisited. A "accept" with no rationale is not a decision, it is a deferral that has been dressed up as a decision. Ask: what would have to be true for this accept to become unacceptable? If the owner cannot answer that, the accept is fake.

The unverifiable mitigation. A mitigation that says "we will validate all input" or "we will make sure tokens expire" is not a verifiable control. It is an intention. Ask: how would you know if this stopped being true? If the answer is "we would notice during code review," that is not a regression guard. Push for a test or a CI rule.

The scope that excludes the hard part. Sometimes a threat model's scope statement is honest: "This model covers the payment API and explicitly excludes the fraud detection system." Sometimes the scope statement is avoiding a difficult conversation: "This model covers the data pipeline and does not consider the internal admin tooling that has write access to the same database." Audit the scope against the actual system. If the model is scoped around the hard part, name it.

When reviewing, the goal is not to rewrite the model. The goal is to produce three to five specific, actionable improvements: "Add a trust boundary between the deployment pipeline and the production database." "Add a persona for malicious authenticated user." "Replace the accept on T 07 with a decision record that names an owner and a review date." These are contributions to the model. Rewriting it wholesale disrespects the work that produced it and loses the context embedded in the original decisions.

The workflow (copy this).

1. Attach the model to the design doc or PR.
Open the design doc or PR description. Add a "Threat decisions" section. Paste in the threat to decision table from the feature threat review (Rung 5). If no review exists yet, run one before continuing. The section should include: the scope of the review, the threats identified, and the disposition for each (mitigate / accept / eliminate / transfer). This section lives in the design doc permanently and gets updated when the feature changes.

2. Write the change trigger checklist.
Below the threat decisions section (or in a separate living model document), write the change trigger checklist for this feature or service. Format: a two column table. Column one: "Changes that trigger a new review." Column two: "Changes that are explicitly exempt." Use the categories from the lesson, new external input, auth/authz change, new data store, new integration, new boundary, credential handling change, as your starting point and adapt to the specifics of the system. The exemption list is as important as the trigger list.

3. Classify a recent change list against the checklist.
Pull the last ten to twenty merged PRs for the relevant service. For each one, classify it: trigger or exempt. Ask: should any of these have gone through a review that didn't? If yes, note that the model may have drifted from reality, and schedule a catch up review for the affected areas. This step calibrates the checklist, if everything is triggering or nothing is triggering, the checklist is miscalibrated.

4. Convert findings into homes.
For every open finding in the threat to decision table, every threat that was not accepted, assign it a home. Write the home next to the finding in the table. Ticket: include the tracker ID and the owner's name. Test: include the test file path and a one line description of what it checks. CI rule: include the tool name and the rule identifier. Accepted risk: include the decision record fields (rationale, owner, review date). Do not close this step until every finding has a home.

5. Set a revisit cadence.
At the top of the model document (or the design doc's threat section), write three revisit conditions:
"Revisit when any item on the change trigger checklist fires for a proposed change to this service."
"Revisit accepted risks on: date, one year from now or when the risk owner specifies."
"Revisit if an incident occurs that the model did not anticipate."

Put the accepted risk review date in the team's calendar or issue tracker as a reminder. Without this step, the living artifact commitment is aspirational rather than structural.

6. Review a peer's model and list three improvements.
Find a threat model produced by someone else on the team, or a model from a different feature that touches the same system. Read it through the five lenses from the lesson: missed boundaries, ignored personas, fake accepts, unverifiable mitigations, scope avoiding the hard part. Produce a list of three to five specific, actionable improvements, written as concrete changes to the model (not as general concerns). Deliver this as a comment on the model document or as a short written note. Do not rewrite the model.

Produce the artifact.

Below is the template for the two core artifacts of this lesson. Fill them in for a real feature or service you work on.

Pitfalls.

Pitfall 1: Model created once and fossilized.
The tell: the threat model has a single creation date, no revision history, and describes the system as it existed at launch. References to features that have since changed or been removed are still present. The team vaguely knows the model exists but does not reference it when making decisions.
Fix: Add three revisit conditions to the model document. Schedule the first accepted risk review date. Put the change trigger checklist in the PR template. The model has no way to stay alive unless there is a structural mechanism that forces the update, good intentions are not enough.

Pitfall 2: Gating everything (security tax) or gating nothing (security theater).
The tell (tax): every PR triggers a mandatory async security review, engineers wait days for approval on trivial changes, the process becomes a bottleneck and a source of resentment. The tell (theater): the security review checkbox is on every PR template but has never blocked a merge; it is equivalent to the "did you think about security?" checkbox that everyone checks yes.
Fix: Write an explicit, calibrated change trigger checklist with a real exemption list. Test the checklist against recent PR history to confirm it is discriminating: some triggers, many exemptions. Gating is only credible if it exempts the easy things clearly.

Pitfall 3: Findings with no owner or home.
The tell: the threat model table has a disposition column filled with "mitigate" and an empty or vague notes column. There are no ticket IDs, no test references, no CI rule names. Six months later, the mitigations were never built, and no one can tell from the model whether they were.
Fix: The review session is not complete until every non accepted finding has a home. Run the five minute sweep: go through each finding, confirm the home exists (ticket ID is live in the tracker, test file path exists, CI rule is named and active), and record it in the table. An intention is not a home.

Pitfall 4: Not revisiting when the system changes.
The tell: the system has had three new integrations, a new authentication provider, and a new data export feature since the threat model was last touched. The model's diagram and threat table describe the original architecture. No one flagged the changes against the trigger checklist.
Fix: Put the change trigger checklist somewhere engineers actually see it: in the PR description template, in the team's definition of done, in the design doc template. The checklist only works if it is part of the workflow, not a separate document someone has to remember to find.

Pitfall 5: Treating SAST or dependency scanning as a substitute for design level review.
The tell: "We have SAST in CI" is offered as the reason a design level threat review is not necessary. Or the reverse: the team has a thorough design review process but no automated enforcement, so mitigations regress silently.
Fix: SAST and dependency scanning are finding homes, they are where you put certain categories of finding so they are enforced automatically. They are not a replacement for the design level conversation about what threats exist in the first place. A SAST tool cannot tell you that you designed a trust boundary in the wrong place. The two activities complement each other: design review identifies the threats, automated tools enforce the controls and catch regressions.

Pitfall 6: Rewriting a peer's model instead of improving it.
The tell: the reviewer returns a nearly complete rewrite of the threat model. The original threat IDs are gone, the original dispositions are replaced, and the original author's context and reasoning have been discarded. The reviewer has done more work and produced less value.
Fix: Peer review of a threat model is additive. The goal is specific, actionable improvements: a missing boundary, a missing persona, a fake accept that needs a decision record. Improvements are numbered, described concretely, and delivered as changes to the existing model. If you find yourself rewriting more than adding, you have overstepped. Surface the significant gaps and let the owner address them.

Terms used.
Living artifact, a threat model kept up to date as the system changes, rather than a one off document filed at launch and forgotten.
Change trigger, a kind of change (new external input, auth change, new data store, new integration, new boundary) that warrants a fresh threat review because it moves the threat picture.
Gating, requiring a threat review for changes that move the threat picture while explicitly exempting those that do not; the gate only works if the exemptions are as well defined as the triggers.
Design doc, a written feature design to which a lightweight threat model is attached, so threats sit next to what they govern and are visible to everyone reading the design.
Finding home, the concrete place a threat model finding lives so it is acted on: a ticket with an owner, a test in the test suite, or a CI rule that enforces the control automatically.
Regression guard, a test or CI check that fails if a previously fixed issue is reintroduced; the durable form of an enforced mitigation.
SAST (static application security testing), automated source code scanning for security flaws, wired into CI as a guardrail for finding classes of vulnerability that map to code patterns.
Dependency scanning, automated checking of third party components for known vulnerabilities, run in CI to catch the moment a used version is flagged.
CI (continuous integration), the automated build and check pipeline where security tests and scans can enforce mitigations continuously rather than by human review.
Threat model review, a structured examination of a threat model produced by someone else, with the goal of identifying specific improvements rather than rewriting the work.
Secure SDLC, a software development lifecycle with security activities integrated throughout, not bolted on at the end, including threat modeling, automated scanning, and security aware design review.
Decision record, a written note capturing a risk decision: what was decided, why, who owns it, and when it gets revisited; the required companion to every accepted risk disposition.
Risk owner, the named person accountable for an accepted risk and its revisit; without a named owner, accepted risk becomes invisible risk.
Accepted risk library, a record of prior accepted risk decisions that can be reused across similar features, preventing the same decision from being remade in isolation every time.
Disposition, the chosen response to a ranked threat: mitigate, eliminate, transfer, or accept; a disposition without a home or a decision record is incomplete.

Going deeper.

Read:
The Threat Modeling Manifesto (threatmodelingmanifesto.org) for the values that motivate living models over filed snapshots, particularly the principle of continuous refinement over a one time exercise.
OWASP's guidance on threat modeling in the SDLC for concrete examples of how design review integrates with agile sprint cycles.
Any writing on shift left security that distinguishes automated guardrails (SAST, dependency scanning, secure defaults) from design level review, the goal is to understand what each layer can and cannot catch, so you assign findings to the right home.

Practice:
Take the last ten merged PRs in a service you work on. Classify each against the change trigger categories from this lesson. Were any changes made that should have triggered a review and didn't? If yes, update the model for the relevant areas.
Write a change trigger checklist for a real service, not a hypothetical one. Get it reviewed by someone who ships code for that service. Calibrate it until the exemption list is as specific as the trigger list.
Identify one accepted risk item in an existing model that has no review date. Assign it a date and an owner. Watch whether it gets revisited.

Bridge to Rung 9:
This lesson wires one model into one team's lifecycle. Rung 9 is the question: how do you get a whole team, many engineers, many features, varying levels of security fluency, to do this consistently? The answer requires reusable scaffolding (diagram conventions, prompt sheets, templates that embed the change trigger checklist automatically), defaults that reduce the per feature burden, and the ability to recognize security theater when the practice starts to drift. If this lesson gave you a personal operating procedure, Rung 9 gives you a team operating system.


Part 13. Scaling The Practice.

Scaling the Practice Across a Team.
The practice only survives if it costs less than it earns: building reusable scaffolding, teaching the attacker mindset by example, shifting recurring controls left into defaults, and knowing the difference between a real model and a tidy diagram that changed nothing.

Tier: Expert Lesson handle: A reusable team kit, one page diagram convention, STRIDE per boundary prompt sheet, feature review template, and a starter known threats/accepted risk library, plus a half page on teaching the mindset, a shift left plan for one recurring threat class, and a concrete theater detection test for any model the team produces.

Intuition.

Walk into a professional kitchen at 10 a.m., two hours before service. The work that is happening is not cooking. No one is improvising. The cooks are doing mise en place, the French phrase for "everything in its place." Chicken is broken down in a uniform cut so it cooks in a predictable time. Sauces are reduced and portioned into squeeze bottles so a line cook can plate in thirty seconds rather than searching for a pan. Every station has the same label convention, so the weekend crew can take over from the weekday crew without a briefing. The head chef is not in the back inventing a new dish every night. She is making it possible for seven other people to produce the same dish, at the same quality, under pressure, reliably.

That is exactly the problem you face when threat modeling at scale. You can be an excellent threat modeler yourself. You can sit in any design meeting and find the three threats that matter. But if the practice only happens when you are in the room, it is not a practice, it is a personal habit. The moment you go on vacation, or move to another team, or get pulled into an incident, the team stops doing threat modeling. Or worse, they do it anyway without you and produce models that are theater: tidy diagrams that consumed hours and changed nothing.

The mise en place insight has two parts. The first is the prep station insight: standard artifacts (diagram conventions, STRIDE prompt sheets, review templates, known threats libraries) make the practice cheap and consistent because they do the cognitive prep work in advance. The second part is the teaching someone to fish insight: you do not want a team that needs you to hand them a finding. You want a team that has internalized the attacker mindset well enough that they catch most things themselves, and come to you only at the edges of their capability. Those are different goals and require different interventions.

The mise en place also reveals a trap: you can spend all your time building the kitchen and never cook. A team that has a beautiful template nobody fills out, a known threats library nobody reads, and a diagram convention so elaborate it takes three hours to follow, that team has done mise en place theater. The standard cuts exist to serve the dish, not to justify the prep. Everything in this lesson is filtered through that constraint: does this artifact make the practice faster and more consistent, or does it just make the team feel like they are doing the practice?

What's actually happening.

Why the practice dies the moment it feels like a tax.

A threat modeling practice can survive exactly one thing reliably: perceived value exceeding perceived cost. The moment a review feels like a compliance checkbox, something you do to satisfy the security team before you can ship, engineers start pattern matching on what a "passing" model looks like, and the model they produce is optimized for that aesthetic rather than for finding real problems. The practice becomes security theater before anyone consciously decides to make it theater.

This happens faster than you expect, and it happens for mundane reasons. A review runs long because there was no time limit and no constraint on what to discuss. A finding gets logged in a document nobody reads and nothing changes. The same CSRF threat is discussed from scratch in eight consecutive payment feature reviews because there is no known threats library. A diagram takes two hours to draw because the team has no agreed convention, so the engineer spends forty minutes deciding whether to use rectangles or cylinders for databases. In each case, the overhead is real and the output is thin. The rational response, from a busy engineer with a deadline, is to do the minimum that satisfies the gate.

The fix is not to make the gate easier to pass. The fix is to reduce the real overhead (scaffolding) and increase the real output (decisions changed, threats actually addressed). If a feature threat review consistently takes thirty minutes, produces two actionable decisions, and prevents a class of bug the team has actually shipped before, engineers will protect the time for it. If it takes three hours and produces a document that nobody reads, engineers will route around it.

Scaffolding that makes it cheap and consistent.

Scaffolding is the set of reusable artifacts that do the cognitive prep work so the team can focus on the domain specific reasoning during a review, rather than re deriving the mechanics each time.

The diagram convention. A data flow diagram that uses a shared notation means anyone on the team can read anyone else's model without a briefing. The convention does not need to be elaborate. One page is the right length. It specifies: what the four element types look like (external entity, process, data store, data flow), how to draw trust boundaries (dashed line, labeled with what changes across it, authentication, authorization level, network zone), what level of granularity is appropriate (one process per service, not one process per function), and where the diagram lives (attached to the design doc, committed to the repo, or linked from the ticket). The point is that "how do I draw this" is a solved question before the review starts, so the thirty minutes gets spent on "what can go wrong" rather than "what shape should I use for a queue."

The STRIDE per boundary prompt sheet. STRIDE per element is the right technique for thorough analysis. But for a time boxed feature review, the most productive application is STRIDE per boundary: for each trust boundary in the diagram, ask all six STRIDE questions about data and control crossing that line. This is a one page cue card. It lists the six categories with a one sentence description and one warm up example from the team's domain. It lives in the repo alongside the diagram convention. Before a review, the engineer prints it or opens it in a second tab. The blank page paralysis problem disappears because the starting point is always "pick a boundary, ask all six questions."

The review template. A screen sized form that captures a feature threat review consistently. It has exactly what is needed and nothing more: the feature name, the date, who was in the room, a link to the diagram, a table with columns for Threat / STRIDE Category / Disposition / Owner / Due / Test. That last column, Test, is the most important and the most commonly omitted. A finding without a test is an intention, not a commitment. The template fits in a single view in a browser or editor so the engineer does not have to scroll during the review. When it is done, it gets attached to the design doc or committed to the repo. The total writing time should be under fifteen minutes.

The known threats library and accepted risk library. These are the two most underinvested artifacts in almost every team's security practice, and the ones that compound the most value over time. The known threats library is a curated, domain specific catalog of recurring threats. When your team builds payment features, authentication flows, file upload endpoints, or webhook receivers for the fifth time, the first four reviews produced real threat analysis. That analysis should not be re derived from scratch on the fifth feature. The library captures each recurring threat in a two to four sentence entry: what the threat is, which STRIDE category it falls under, which element types it typically applies to, and a pointer to the canonical mitigation or the prior decision. It is not a vulnerability database, it is the team's accumulated domain memory, organized so it can be consulted in under five minutes. The accepted risk library is its complement: a record of prior accepted risk decisions, with the rationale and the owner, so that when the tenth payment feature inherits the same residual risk that was consciously accepted on the third payment feature, the team knows it was considered and does not re litigate it from zero. Together these two libraries mean that a mature team can walk into a feature review for a familiar domain, consult the library for ten minutes, and focus the remaining time on what is genuinely new about this feature.

Teaching the attacker mindset by example.

You cannot install the attacker mindset in a team by writing a document about it. You install it by example, in real reviews, over time. This means how you run a review matters as much as whether you run one.

The attacker mindset is the habit of looking at any feature and immediately asking: "What is this not supposed to do? What can someone make it do that was not intended?" A senior engineer with this habit will, in the middle of a design discussion about a webhook receiver, pause and say "what stops someone from pointing this at an internal IP?", not because they read a playbook about SSRF, but because they have a trained reflex to look for the gap between intended and actual behavior. Building that reflex in a team requires repeated, low stakes practice where the question "what could go wrong here?" is normalized rather than treated as an interruption.

The most effective teaching mechanism is the teaching review. Rather than running a review yourself and handing the team findings, you run a review where the team does the analysis and you play the role of guided questioner. You look at a trust boundary and say "walk me through what an attacker could do with this." When they miss something, you do not announce the finding, you ask a question that makes the finding visible. "What if the caller's identity claim came from a header they set themselves? What would change?" Over time, the team learns not just the specific threats but the shape of the questions that find threats. They start asking those questions without prompting. That is the goal.

What kills teaching reviews is the culture of scold. If a review is an occasion to enumerate all the things the engineer missed, and the engineer leaves feeling embarrassed, they will route around future reviews or produce models pre optimized to avoid criticism rather than pre optimized to find problems. The review should leave people sharper and more capable, not more defensive. That requires reframing: the goal is not to catch everything the engineer missed. The goal is to leave the room with two more good questions the engineer will ask next time by default.

Shifting left, recurring threat classes into defaults.

The highest leverage move in scaling threat modeling is not running more reviews. It is running fewer reviews by eliminating the need for them. When a threat class recurs in review after review, the same CSRF pattern, the same lack of rate limiting, the same insecure direct object reference structure, the same missing output encoding, the right response is not to model it again. The right response is to ask: "Can we fix this threat class once, with a secure default or guardrail, so that most features that touch this area are protected without needing a full review?"

A secure default is a configuration, library, or framework behavior where the safe option is the out of the box option. A CSRF token middleware that is on by default and requires explicit opt out means engineers do not have to remember to add CSRF protection, they have to actively remove it. An ORM that uses parameterized queries by default means SQL injection is not a threat for features that use the ORM correctly. An authorization framework that denies access unless explicitly granted means that authorization checks are the default path, not the remembered path. These shift an entire threat class from "something threat models find and mitigations address" to "something the stack handles for you."

A guardrail is the complement: an automated or built in constraint that makes the unsafe path the hard path. A linter rule that fails the build when raw SQL string interpolation is used. A CI check that flags endpoints missing authentication annotations. A self service checklist (a short form that asks three questions and gives a disposition in under five minutes) that lets engineers handle a well understood threat class without routing through a security review bottleneck. Guardrails and defaults together implement the shift left principle in its purest form: security activity moves earlier in the lifecycle, and most features skip the manual review for the classes that are structurally handled.

The process for shifting a class left has three steps. First, identify a recurring class: look at your review history and find the threat that shows up in more than half of reviews for a domain. Second, design the structural fix: what default, library choice, or guardrail would make this threat not apply to features in this domain? Third, ship the fix and update the review template to reflect that this class is now covered structurally, the template notes it as "handled by default, confirm the default is in use" rather than "generate mitigations from scratch."

This process has a ceiling. Some threats are inherently contextual and cannot be addressed by a default, the specific business logic of a feature, the specific data it touches, the specific trust relationships it creates. For those, the manual review remains valuable. The point of shifting recurring classes left is not to eliminate threat modeling; it is to narrow the review to what is genuinely novel, which makes the review shorter, sharper, and more likely to happen consistently.

Detecting security theater.

Security theater is a specific failure mode, distinct from a bad threat model or an incomplete threat model. A bad model is one where the analysis is shallow or the findings are wrong. An incomplete model is one where the scope was too narrow. Theater is something more insidious: it is a model that looks complete, that took real effort to produce, and that changed no real decision and reduced no real risk. The artifact satisfies whatever gate it was meant to satisfy. The risk picture is exactly what it would have been if no model had been run.

Theater happens for several reasons. It happens when the incentive is to produce a model rather than to improve a system, a team measured on "threat models completed" rather than "threats addressed" will produce complete looking models regardless of their quality. It happens when the review is run after the design is final and the code is nearly done, so any finding that requires architectural change is practically impossible to act on, and the list of findings is thin for that structural reason. It happens when there is no one in the room with the authority or the relationship to change the design, the review produces findings and the findings go into a document that the design team never reads. It happens when the review is conducted by people who are not genuinely trying to break the feature, but are performing the ritual of trying to break the feature.

The concrete theater test is this: after the review, take the threat to decision list and ask one question per entry, "What would have been different if we had not run this review?" For each finding, either (a) a decision was changed that would not have been changed otherwise, or (b) a risk was consciously accepted with a named owner and a rationale, which constitutes a decision. If neither is true for a finding, that finding is theater. If most findings are theater, the model is theater. The artifact might look impressive. The diagram might be beautiful. The prose might be thorough. But if no decision changed, no risk reduced, the time was spent on aesthetics rather than security.

The fix for theater is not to produce a better looking artifact. It is to fix the incentive. When reviews are run early enough that architectural findings are actionable, when the people in the room have the authority to change the design, when the measure of success is "what decisions changed" rather than "was a document filed", theater becomes expensive to produce, because it requires doing all the work of a real review without getting any of the value.

The honest metric.

The honest metric for a threat modeling practice is not the number of models produced, the number of findings documented, or the coverage rate across features. Those are proxy metrics, and they are the metrics that most naturally incentivize theater. The honest metric is two things: classes of bug prevented (threats that were found in the design phase and fixed before they became vulnerabilities in production) and decisions changed (design choices, control choices, scope choices that were different because of the review). Both of these require tracking over time, a before and after. They require a team that is willing to look honestly at what its reviews actually produce, rather than what its review artifacts look like.

A team that has been doing this practice seriously for a year should be able to point to specific incidents that did not happen, or specific vulnerability classes that are no longer present, or specific architectural patterns that were adopted because the reviews consistently identified a class of risk. If none of those stories exist, the practice is not producing the value it should, and the right response is to diagnose whether the problem is scaffolding (too heavy, not adopted), teaching (mindset not built), defaults (recurring classes not shifted left), theater (incentives misaligned), or bottleneck (practice depends too heavily on one person).

The workflow (copy this).

Step 1, Standardize the diagram convention.
Write a one page document. Define the four element types (with shapes), how to draw trust boundaries (dashed line, labeled), what level of granularity to use (service level processes, not function level), and where diagrams live (design doc attachment, repo path, or ticket link). Post it in the team wiki. Add a pointer to it in the PR template for design significant changes.

Step 2, Build the STRIDE per boundary prompt sheet.
One page. List all six STRIDE categories with a one sentence description each. Add one warm up example per category drawn from your team's actual domain (not a generic textbook example). The examples do two things: they make the categories concrete for your domain, and they signal that the team takes domain specificity seriously. Print or pin the sheet where reviews happen.

Step 3, Build the review template.
One screen, no scrolling during a review. Fields: feature name, date, participants, diagram link. Then a table: Threat STRIDE Category Disposition Owner Due Test. Add a "revisit items" section for threats deliberately deferred. Add a "library hits" row at the top of the table for threats pulled directly from the known threats library (so the review record shows what was consulted, not just what was discussed). The template should be in a format the team actually uses (Markdown in a repo, a Notion template, a Google Doc template, whichever has zero friction for the team).

Step 4, Seed the known threats and accepted risk libraries.
Go back through the last six to twelve months of design docs, incident reports, or prior review artifacts. Identify threats that appeared in more than one review. Write each as a two to four sentence library entry: name, STRIDE category, element types it applies to, canonical mitigation pointer or prior decision. Aim for twenty to thirty entries for a mature team with a defined domain. Then capture the five to ten accepted risk decisions that recur, those are the seed of the accepted risk library. Both libraries live in the repo alongside the diagram convention and prompt sheet.

Step 5, Run a teaching review.
Pick a real feature currently in design. Run the review with the team, but do not lead the analysis, ask questions. When a boundary appears in the diagram, say "walk me through what crosses this boundary and what an attacker could do with it." When a STRIDE category is missed, ask a question that points toward it rather than announcing the gap. At the end, spend five minutes as a group discussing: "What did we find that we would not have found without the prompt sheet? What did we miss that we should add to the library?" The debrief is as important as the review.

Step 6, Pick one recurring class and shift it left.
Look at the last four to eight reviews in a single domain. Identify the threat that appeared in more than half of them. Design a default or guardrail that handles this class structurally: a middleware setting, a library choice, a linter rule, a CI check, a self service checklist for features in this domain. Ship it. Update the review template to note that this class is covered by the default (confirm at review, not re derive at review). Document the shift in the known threats library entry for that class.

Step 7, Audit a recent model for theater.
Take any model the team produced in the last ninety days. Go through the threat to decision list entry by entry. For each finding, ask: "What decision would have been different if this review had not happened?" Tally how many entries can answer that question. If fewer than half can, the review produced theater. Identify the structural reason (too late in the design cycle? wrong people in the room? findings not tracked to tickets or tests? incentive mismatch?) and fix that one thing before the next review cycle.

Produce the artifact.

The team kit lives in the repo (or wherever the team's design docs live) at a path like. It has four files. Below is a condensed template for each, plus the theater detection test.

Pitfalls.

Pitfall 1: Scaffolding nobody adopts because it's too heavy.
The tell: the diagram convention runs four pages; the review template has twelve sections; the STRIDE prompt sheet includes a three paragraph background on each category. Engineers look at the kit and immediately feel that using it correctly will take longer than the feature itself.
Fix: cut each artifact to the minimum that works. One page for the convention. One screen for the template. If an engineer can read the prompt sheet in ninety seconds, they will. If it takes fifteen minutes to understand, they will skip it. Build the lightest version that produces a meaningful improvement over blank paper, ship it, and add complexity only when a specific gap appears in reviews.

Pitfall 2: Reviews that shame engineers and get abandoned.
The tell: the security person runs the review and announces findings one by one. The engineer is quiet. After the meeting they describe it to a colleague as "getting grilled." They find reasons to skip the next one.
Fix: run teaching reviews where the engineer does the analysis and you guide with questions. Make the debrief forward looking ("what question would we want to ask next time?") rather than backward looking ("here is what you missed"). The measure of a good review is whether the engineer is more capable afterward, not whether you found more threats than they did.

Pitfall 3: Measuring models produced instead of decisions changed.
The tell: the team tracks a dashboard of "threat models completed this quarter." Everyone makes sure their feature has a completed model. The models are thin, the findings are generic, the decisions section is blank.
Fix: change the metric. The question you ask after every review cycle is: "What decisions changed because of a review this quarter?" Track that. A team that produced three models and changed six real decisions is doing better than a team that produced thirty models and changed two.

Pitfall 4: Never shifting recurring classes into defaults.
The tell: the same two threats appear in every review for the domain. The team knows them by heart. They are dutifully re derived and re mitigated every time.
Fix: the moment a threat appears in the majority of reviews for a domain, treat it as an engineering debt item, not a security review item. Design the default or guardrail, ship it, and retire the threat from the review template's active analysis section into a "verify default is active" row.

Pitfall 5: Tolerating theater because the diagram looks done.
The tell: the design doc has a polished diagram with color coded trust boundaries. The threat to decision table has seven findings. None of the findings has an owner, a due date, or a test. The design shipped unchanged from what it was before the review.
Fix: apply the theater detection test explicitly at the end of every review. Ask "what changed?" out loud in the room. If the answer is "nothing yet, but we documented the risks," decide immediately whether that is a conscious acceptance (record it as such, with an owner) or a finding that needs to become a ticket with a due date and a test. Documentation without decision is theater.

Pitfall 6: Making yourself the bottleneck instead of enabling self service.
The tell: engineers know a security review is required, and they schedule it by getting your calendar time. If you are unavailable for two weeks, nothing gets reviewed. The practice does not function without you physically present.
Fix: the goal is self service at the common case. The kit (diagram convention, prompt sheet, template, library) should be complete enough that a senior engineer can run a review for a familiar domain without you in the room. Reserve your direct involvement for novel threat classes, architectural pivots, and edge cases the library does not cover. If you are the bottleneck, the practice is not a team practice, it is a personal service you provide.

Terms used.
Scaffolding, reusable artifacts (diagram conventions, prompt sheets, templates, libraries) that make a practice cheap and consistent to repeat, by doing the cognitive prep work in advance.
Diagram convention, an agreed, shared style for drawing DFDs so everyone's models are legible and comparable without a briefing.
Prompt sheet, a reusable cue list (such as STRIDE per boundary) that breaks blank page paralysis during reviews by giving a structured starting point.
Review template, a screen sized form for capturing a feature threat review consistently, including a Test column so every finding has a regression guard, not just an intention.
Known threats library, a curated, domain specific catalog of recurring threats so similar features need not re derive them from scratch.
Accepted risk library, a record of prior accepted risk decisions with rationale and owner, reused across similar features to avoid re litigating consciously held positions.
Shift left, moving security activity and controls earlier in the lifecycle, ideally into defaults so most features do not require a full manual review for well understood threat classes.
Secure default, a configuration or library where the safe behavior is the out of the box behavior, removing a class of threat from most features that use the stack correctly.
Guardrail, an automated or built in constraint that makes the unsafe path the hard path (a linter rule, a CI check, a mandatory annotation), complementing secure defaults.
Security theater, security activity that produces reassurance and artifacts but changes no real decision and reduces no real risk; detectable by asking "what would have been different without this review?"
Attacker mindset, the habit of looking at any feature and asking what someone could make it do that was not intended; installed by repeated practice in teaching reviews, not by reading documents.
Self service, enabling engineers to run lightweight reviews and apply defaults themselves rather than routing through a security bottleneck; the goal of a scaled practice.
STRIDE, the six category mnemonic (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) used as the prompt structure for each boundary in a review.
Trust boundary, the line marking where data or control crosses from one zone of trust into another; the unit of analysis in STRIDE per boundary reviews.
Disposition, the chosen response to a ranked threat: mitigate, eliminate, transfer, or accept; every finding must have one.
Decision record, a written note capturing what was decided about a risk, why, who owns it, and when it gets revisited; the real output of a review.
Verifiable control, a mitigation tied to something testable so it has a regression guard rather than living as an intention.
Feature threat review, a lightweight, time boxed threat modeling session run on a single feature as part of normal design work, producing decisions rather than a report.
Risk owner, the named person accountable for an accepted risk and its revisit trigger.

Going deeper.

Read:
The Threat Modeling Manifesto (threatmodelingmanifesto.org), the values and principles framing the practice; its section on anti patterns is a direct account of how theater forms.
Adam Shostack's Threat Modeling: Designing for Security, Part III covers organizational adoption; the specific chapters on teaching and scaling are worth reading at this rung.
Efforts by teams at large organizations on "scaling threat modeling" or "threat modeling at scale", these case studies consistently surface the scaffolding theater bottleneck triad identified in this lesson, and their solutions converge on the same kit structure.

Practice:
Build the four file kit for your own team's domain. Start with the known threats library: go back through the last six months of incidents, review notes, or design docs and extract the twenty recurring threats. The library becomes immediately useful the first time a new feature review pulls from it.
Run one teaching review this sprint. Before the review, tell the team that you will not announce findings, you will ask questions. Debrief afterward on what questions were the most useful.
Pick the one threat that appears in the most reviews for your domain and scope out the default or guardrail that would eliminate it. Write the one paragraph technical spec for that default, even if you do not ship it immediately.
Apply the theater detection test to a review you ran in the last ninety days. Be honest about the ratio.

Bridge to Rung 10:
Everything in this lesson is about making the practice sustainable and consistent across a team. Rung 10 asks a harder question: what if the right answer is not to model a threat better, but to design the architecture so that entire threat classes cannot exist? At the architecture level, the shift left principle reaches its logical conclusion, instead of shifting controls earlier in the development cycle, you shift them into the structure of the system itself. A system with a single authenticated egress proxy cannot have most SSRF variants by construction. A system built on append only logs cannot have most repudiation variants by construction. Rung 10 is about designing those properties in deliberately, at the trust boundary level, across systems of systems, and about knowing when a threat model has done everything it can do, and the right next move is an architectural redesign.


Part 14. Threat Modeling As Architecture.

Threat Modeling as Architecture.
The model is the blueprint, not the inspection report: at the master level, you do not threat model the architecture after it is drawn, you draw the architecture by threat modeling first.

Tier: Master Lesson handle: A threat model as architecture memo for one real system: trust boundaries designed in (with at least one minimized or relocated and justified), two threat classes eliminated by construction, residual risks prioritized by exploitability no blast radius, and an explicit scope statement of what was modeled and what was deliberately left out and why.

Intuition.

Picture a medieval castle, not the romantic Hollywood kind, but a working military machine designed by engineers who understood violence. The architects did not build the castle first and then add security afterward. The security was the architecture. Every decision, where to put the gatehouse, how wide to make the drawbridge, where to cut the murder holes in the passage ceiling, how high to build the curtain wall, where to dig the moat, was a security decision dressed up as a building decision. The castle had exactly one controlled entry point. All traffic, friend and foe alike, had to pass through that single chokepoint. The garrison could concentrate its force there. Every defensive resource, archers, boiling oil, a portcullis, a drawbridge, was positioned to bear on that single funnel. You could not sneak in through a side window, because the side windows did not exist yet until the castle had already choked the threat.

Contrast that with a large manor house that grew room by room over two centuries. Each owner added a wing, a door, a servant's entrance, a coal hatch, a back garden gate. By the time the final owner arrived, the house had nineteen points of entry. The owner, sensibly alarmed, added a lock to each one. There were nineteen locks of varying quality, seventeen of which the owner could not remember existed. The weakest lock, predictably, was on the coal hatch. The house had not been designed; it had accumulated. Security had been bolted on, room by room, lock by lock, long after the floor plan made the problem structurally inevitable.

Now think about a bank vault inside a retail branch. The branch has doors that the public walks through. But the vault exists in its own layer of trust. To reach the vault you must pass through the public area, through a staff only door, through another keyed door, through a time lock door, and finally through the vault mechanism itself. Each layer narrows who can be present. The designers did not add locks to an existing room; they designed the concentric structure so that each layer was itself a chokepoint. Compromising the outer layer, propping open the public entrance, does not compromise the vault, because the vault's protection does not depend on the outer layer's integrity. The architectural decision about where to put walls and doors was the security decision. Every other control (cameras, alarms, guards) is a compensating layer around an already strong structural spine.

That is what it means to threat model as architecture. The threat model is not a checklist you run over a finished design. It is the lens through which you make design decisions in the first place, where to put the boundaries, how many to have, what shape to give each one, and which threats to make structurally impossible rather than merely guarded against.

What's actually happening.

Threat model as a primary input to architecture, not a review stage after it.

Everything in the earlier rungs of this ladder prepared you to do one thing well: look at a system and find what can go wrong. That is genuinely valuable. But there is a ceiling to what retrospective analysis can achieve. When you receive a finished architecture and run STRIDE over its data flow diagram, you are finding flaws in decisions that were already made. Some of those decisions are cheap to reverse. Many are not. A data store that sits in the wrong trust zone, a service that has two callers from two different trust levels, a queue that is accessible from both an internal worker and an external endpoint, these are not bugs you fix with a line of code. They are structural decisions that require structural changes: moving services, rewriting interfaces, redesigning the communication topology.

The architectural shift is this: you bring the threat modeling lens to the whiteboard session, not to the code review afterward. Before any box appears on the diagram, you ask the trust boundary questions. Before you decide which service calls which other service, you ask what the blast radius is if one of them is compromised. Before you choose a communication mechanism, you ask whether it introduces a threat class you could have avoided. The threat model stops being an output, a document produced from the architecture, and becomes an input, a constraint that shapes the architecture as it forms.

This requires a specific habit of mind. Engineers designing systems naturally think about functionality: what does each component do, how do they communicate, where does data live. The architectural threat modeler asks a second set of questions simultaneously: who must be able to cross which boundary, what happens if this assumption is false, and is this threat class something I am mitigating or something I can eliminate altogether. Those questions belong in the earliest conversations, not in a review meeting three sprints later.

Designing trust boundaries deliberately, minimizing count and concentrating chokepoints.

A trust boundary, at the master level, is not just a line on a diagram. It is a design primitive, like a function signature or a data type. You choose how many of them to have, where they go, and what shape they take. These choices have profound consequences for the threat surface of the finished system.

The first principle is minimization. Every trust boundary is a place where trust can be abused. An attacker who can influence data on one side of a boundary and induce a component on the other side to act on it has found a threat. The more boundaries you have, the more attack opportunities you have created. This does not mean you should try to have zero boundaries, trust boundaries exist because you genuinely have zones of different trust, and pretending otherwise is its own kind of vulnerability. But when you have a choice between a design that creates three new boundaries and one that creates one, you choose one, unless there is a strong functional reason not to.

The second principle is concentration. Not all trust boundaries are equally manageable. A boundary that is crossed by many different callers through many different code paths is hard to reason about and hard to control. A boundary that is crossed by exactly one path, one authorization layer, one ingress validator, one egress point, is a chokepoint. A chokepoint is valuable not because it is more secure in isolation but because it is the natural home for a control. If all inbound requests from external callers must pass through a single API gateway, you place your authentication and authorization logic there once, and you are done. If external calls can reach your services through eleven different paths, you need eleven copies of that logic, and any one of them that is wrong or missing is the castle's coal hatch.

Designing for chokepoints means thinking about the topology of your trust boundaries, not just their existence. You want ingress boundaries that funnel all external input through one narrow path. You want egress boundaries that collect all outbound requests through one controlled exit. You want data store boundaries that interpose one ORM or query layer between application logic and persistence. You want service to service boundaries where each service has a single defined interface and callers cannot reach its internal implementation. The goal is a diagram where you can point to each trust boundary and name exactly one place in the code where it is enforced.

Concentrating boundaries concentrates controls so threat classes have nowhere to hatch.

There is a multiplicative payoff to chokepoint design that is easy to miss. When you concentrate all inbound external input through one boundary, and you place a consistent input validation layer at that boundary, you have not just reduced the risk of injection attacks, you have created a structural condition where injection attacks require the attacker to bypass a layer that every single request passes through. The threat class does not disappear entirely; you still need to write the validation correctly. But the attack surface for that class is now exactly one point in the system rather than every place any service reads a request field.

The same logic applies to authorization. If every request that touches a protected resource must pass through one authorization layer, then elevation of privilege attacks must bypass that layer. If protected resources are scattered across services each implementing their own authorization, then elevation of privilege attacks have many independent targets of varying quality, and the weakest one defines the system's security. Concentration makes the system's security posture as strong as its strongest chokepoint rather than as weak as its weakest isolated check.

This is why the master level threat modeler cares about architectural decisions that seem purely organizational, microservice topology, API gateway configuration, data layer patterns, far more than about any individual control. Getting the topology right means every control you place is load bearing. Getting the topology wrong means some fraction of your controls are always guarding the wrong door.

Security is only as strong as the weakest of the scattered checks, the concentrated design has exactly one place to get it right.

Eliminating threat classes by construction.

Mitigation says: this threat can happen; here is a control that reduces the probability or limits the damage. Elimination says: this threat cannot happen here, because of how the system is built. Elimination is categorically stronger. A control can be misconfigured, bypassed, or forgotten in a code change three years from now. A structural property that makes a threat impossible is not eroded by an engineer who does not know it was protecting something.

The master question to ask about any threat class is: is there a design choice that would make this class structurally impossible, and can I afford it? Often the answer is yes, and the cost is lower than it appears, because you are trading future mitigation work and future incidents for a one time architectural decision.

Some examples of this pattern, described qualitatively, always verify specifics against current authoritative sources before implementing:

Server side request forgery is a class of attack where an attacker causes your server to make an outbound HTTP request to a destination of the attacker's choosing, typically to reach internal infrastructure. One structural response is an egress proxy: route all outbound HTTP requests through a single controlled exit that maintains an allow list of permitted destinations.

Any outbound request whose destination isn't on this list never leaves the proxy, SSRF has nowhere to go, regardless of what the attacker put in the URL.

If the system cannot make an outbound request to an arbitrary destination by construction, because there is no code path that bypasses the proxy, then SSRF becomes structurally far harder. The threat class is not eliminated in the logical sense (an attacker could still attempt to inject a request), but the impact is bounded by what the allow list permits. The design decision about the egress proxy eliminates the blast radius of the class, not just individual instances.

Repudiation is the threat that someone performs an action and later credibly denies it, with no reliable way to prove otherwise. The structural response is an append only log, a write once, never delete audit record. If the architecture makes it impossible for any actor, including administrators, to delete or alter audit entries, then the repudiation threat class is structurally addressed. The design of the log's storage (write once media, cryptographic chaining, replication to a secondary system the application cannot write to) is what does the work, not a policy that says "don't delete logs." Policies are not controls. Structure is a control.

Token spoofing, the threat that an attacker forges an authentication token, is made structurally harder by the choice of token format and the design of the verification path. A token whose authenticity can be verified cryptographically without a round trip to a central store, where the signing key is never transmitted and the verification logic runs at the chokepoint, is structurally more resistant than a token whose validity is checked by an opaque lookup in a shared cache. This does not eliminate spoofing entirely, it depends on key management being sound, but it changes the structural attack requirements dramatically.

In each case, the elimination is a design decision, not a control added to an existing design. It requires asking, at the architecture whiteboard: what is the simplest design that makes this class impossible here?

Modeling systems of systems, attack surface includes assumptions and dependencies.

Individual service threat models have a natural horizon: the boundary of the service. At the master level, that horizon is not enough. Real attacks routinely exploit not the service you modeled but the assumptions your model silently made, the third party API you trust, the shared queue you and another service both consume, the dependency whose credentials live in an environment variable, the certificate authority that your TLS trust chains through.

A system of systems has an attack surface that is larger than the union of its components' attack surfaces, because it includes the trust relationships between them. When service A trusts service B, and service B trusts service C, a compromise of service C may be sufficient to manipulate service A, depending on how that trust propagates. If you only model each service in isolation, you will find all the threats that live inside each box and miss all the threats that live in the connective tissue between them.

Modeling systems of systems means making your assumptions explicit and treating them as part of the attack surface. Every time the model relies on a belief, "this third party API will only return well formed data," "this shared queue is only written to by our own services," "this CDN does not modify response bodies", that belief is an assumption, and an assumption is a potential attack vector. A sophisticated attacker who can compromise any part of the system you assumed was trustworthy inherits all the trust you placed in it.

The practical step is an explicit assumption inventory: a list of every external component, service, or system the design relies on, annotated with what you are trusting it to do and what the blast radius is if that trust is violated. This inventory is part of the threat model, not a footnote to it. It surfaces questions like: if this third party authentication provider is compromised, what can an attacker do in our system? If this shared message queue is poisoned with malformed messages, what happens to our consumer? If this managed database service has an outage, what is our consistency model?

Dependency modeling is the same exercise applied to software libraries and build tooling. A supply chain attacker who can modify a widely used dependency reaches every system that depends on it. At the architectural level, the question is: which of our dependencies are critical path, and what is the blast radius of one of them being malicious? That question informs decisions about which dependencies to vendor, which to pin, and which access to restrict even from your own build pipeline.

Portfolio prioritization by real exploitability no blast radius, not tool severity labels.

When you are responsible for multiple systems, or when you are advising a team that owns many, you inevitably face a prioritization problem that transcends any single model. You cannot fix everything everywhere at once. You need a way to compare residual risks across different systems and make a defensible judgment about where to invest next.

The temptation is to use the severity labels that automated scanners assign. This is a mistake, not because the scanners are wrong, but because scanner severity is an assessment of a vulnerability in isolation, divorced from context. A critical severity finding in a system that is not externally reachable, handles no sensitive data, and has a one record blast radius may be less urgent than a medium severity finding in an internet facing service that handles credentials and can affect every user in the system.

Portfolio prioritization requires two axes: real exploitability and blast radius. Exploitability asks: given this finding in this actual system, how readily can an attacker reach it and trigger it? What access do they need? Is there automation for this class of exploit? Is the path clearly accessible or does it require multiple chained conditions? Blast radius asks: if this succeeds, how much does it damage? One record or all records? One session or all sessions? One service or the entire platform? Reversible or irreversible? Regulated data or not?

A qualitative two by two, high/low exploitability on one axis, high/low blast radius on the other, is usually sufficient for portfolio decisions. The upper right quadrant (high exploitability, high blast radius) is your fix now list. The lower left (low exploitability, low blast radius) is your accept with documentation list. The others require judgment. The key discipline is doing this assessment with people who know the actual systems, not by sorting a spreadsheet of scanner output.

Honesty about limits, a model is only as good as its scope and candor.

Every threat model has a scope: what it covered, which adversaries it considered, which surfaces it examined, which time horizon it assumed. Scope is not a weakness to apologize for; it is a necessary feature. You cannot model everything. The problem is when the scope is implicit, unstated, or invisible, when the model feels complete but is actually riddled with silent assumptions about what was excluded.

At the master level, the scope statement is not a paragraph at the end of the document. It is a primary artifact, written with as much care as the threat analysis itself. It names the adversaries the model considered and the ones it did not (a nation state adversary with zero day capabilities? a rogue employee with DBA access?). It names the surfaces it covered (the public API, yes; the internal admin tooling, no, and here is why that was a deliberate choice). It names the assumptions it made that were not verified (we assumed the third party identity provider is not itself compromised). It names the time horizon (this model reflects the system as designed for launch; it will be revisited before the first major integration is added).

A scope statement written this honestly does two things. First, it makes the model useful: a reader can tell immediately whether the model's conclusions apply to a new threat they are worried about, or whether that threat falls outside the model's coverage and requires fresh analysis. Second, it surfaces the model's gaps as explicit risks rather than buried assumptions. If the admin tooling was out of scope, someone now owns the question of when it will be in scope. The gap is visible. Invisible gaps are not risks you can manage; they are risks that manage you.

The scope statement is also a check against security theater, the production of impressive looking threat model documents that reassure stakeholders without actually reducing risk. A model that honestly declares "we did not model the supply chain" or "we did not consider a compromised cloud provider" is more valuable than one that implies it covered everything by never specifying what it did not. Honesty about limits is not a sign of a weak model. It is the signature of a mature one.

A final note on methodology: the specific tools, frameworks, taxonomies, and technique details cited in any threat modeling methodology evolve over time. Before treating remembered specifics, version numbers, tool APIs, precise CVSS scoring mechanisms, exact STRIDE subcategories as defined in a current standard, as authoritative, verify against current sources. The structural principles in this lesson are durable; the implementation details of any specific tool or framework should always be confirmed against its current documentation.

The workflow (copy this).

This workflow produces the lesson's artifact, a threat model as architecture memo for one real system. Work through it on an actual system you own or are designing. Do not use a toy; the value is in the real friction.

Step 1, Inventory existing trust boundaries.

Draw the current data flow diagram for the system. Mark every trust boundary. For each boundary, write one sentence: what crosses it, from which direction, and what trust decision is made there. Count the boundaries. Ask for each one: does this boundary need to exist, or did it accumulate? Is it enforced by one code path or many?

Step 2, Minimize and relocate where possible; justify each decision.

For each boundary, consider: can I eliminate it by merging trust zones where the functional difference does not justify a boundary? Can I concentrate it from many crossing points to one? Can I relocate it closer to the actual risk (earlier in the request path, tighter around the sensitive data)? Write one sentence of justification for each boundary you keep, each you eliminate, and each you reshape. The justification forces you to think, not just draw.

Step 3, Identify two threat classes and find the construction that eliminates each.

Choose two threat classes that appear in this system's threat picture, not the easiest ones, but the ones with the highest residual risk if they land. For each, ask: is there a design choice, a structural property of the system, that makes this class impossible here? Describe that design choice. Evaluate its cost. If you adopt it, write what changes in the architecture. If you reject it, write why and what mitigation you adopt instead.

Step 4, Map assumptions and dependencies as attack surface.

Write an explicit assumption inventory. For each external system, third party service, shared component, and major dependency: what does this model trust it to do? What is the blast radius if that trust is violated? Which of these are verified by construction or by monitoring, and which are taken on faith?

Step 5, Prioritize residual risk across the portfolio.

List the remaining threats after the structural decisions in steps 2 and 3. For each, assign qualitative exploitability (high / medium / low) and blast radius (high / medium / low) based on real context, not scanner labels. Sort by the combination. The top of the list is your fix now work. The bottom is your accept with documentation list.

Step 6, Write the explicit scope statement.

Write a paragraph covering: which adversaries this model considered and which it deliberately excluded (and why); which surfaces were in scope and which were out of scope (and why); which assumptions the model made and did not verify; and what the time horizon of the model is (when it should be revisited).

Produce the artifact.

The threat model as architecture memo. Copy this template and fill every section with specifics for your system. A memo with blanks left in is not yet the artifact.

Pitfalls.

Pitfall 1: Treating the model as a post architecture review

The tell: the threat modeling conversation happens after the architecture diagram is already drawn, sequence diagrams already exist, and someone has already started writing code. The model finds problems that the team addresses by adding controls to an existing design.

Fix: Make the threat modeling session a prerequisite for the architecture diagram, not a successor to it. Before the first whiteboard session, state explicitly: trust boundary placement and threat class elimination decisions must be made here, not retrofitted later. Put the threat modeler in the design conversation, not in the review meeting.

Pitfall 2: Proliferating boundaries instead of concentrating them

The tell: every new service, feature, or integration adds new trust boundaries, and the diagram accumulates lines until no one can articulate where controls live. Engineers add access checks at each new boundary independently. The system has many boundaries, each weakly enforced, with no chokepoints.

Fix: At the start of each architecture conversation, count existing boundaries and ask whether this new component requires a new one or can be brought inside an existing zone. When a new boundary is unavoidable, immediately ask: what is the one crossing point, and what single control will live there? Resist the instinct to say "each service will enforce its own authorization" when there is a structural alternative.

Pitfall 3: Mitigating a class you could eliminate

The tell: the team adds rate limiting, anomaly detection, and a WAF rule to defend against a class of attack, a multi layer compensating approach, when a single architectural decision would have made the attack structurally impossible. The controls are not wrong, but they have been applied to a problem that had a cheaper, more durable solution.

Fix: Before accepting any mitigation plan for a threat class, ask: is there a design choice that removes this class entirely? Add a column to the residual risk table: "elimination possible? (yes / no / unknown)." For every "yes," the team must make a deliberate choice to eliminate or mitigate, and write down why.

Pitfall 4: Ignoring assumptions and dependencies as attack surface

The tell: the threat model covers all the services the team built and none of the third party services, managed infrastructure, or open source libraries they rely on. When an incident occurs via a compromised dependency, the post mortem reveals that the threat model's diagram did not contain the attack path at all.

Fix: The assumption and dependency inventory is a required section of the memo, not optional. Every external trust, "we trust this library to be what it says it is," "we trust this API to return well formed data," "we trust this provider not to be compromised", is a row in that table. The section is reviewed and updated whenever a new dependency is added.

Pitfall 5: Prioritizing by scanner label rather than exploitability

The tell: the team's fix now list is determined by sorting a scanner's output by severity, and the team works through CRITICAL becomes HIGH becomes MEDIUM in order, regardless of whether the findings are exploitable, externally reachable, or high blast radius in context. A theoretical critical finding in an isolated internal tool is fixed before a medium finding in an externally reachable service handling credentials.

Fix: Scanner output is input to the prioritization conversation, not the output. For every finding on the candidate fix now list, require two annotations: real exploitability in this deployment context, and blast radius if exploited. Findings that are critical in isolation but low on both axes move down. Findings that are medium severity but high on both axes move up.

Pitfall 6: A model that feels complete but hides its scope gaps

The tell: the memo is thorough on the surfaces that were modeled and silent on what was left out. Readers come away with the impression that the model covered everything. Six months later, an attack path through admin tooling or a CI pipeline is exploited, and the post mortem reveals it was never modeled, but also never declared out of scope.

Fix: Write the scope statement last, but treat it as seriously as the threat analysis. Every explicit out of scope surface and assumption is a gap that someone must own. If you choose not to model it now, name it, record who owns the question, and set a date to revisit. A gap that is visible and owned is manageable. A gap that is invisible is a liability.

Terms used.
Trust boundary, a line marking where data or control crosses from one zone of trust into another; at the master level, treated as a design primitive that you choose deliberately, not a line you draw retrospectively.
Chokepoint, a deliberately concentrated trust boundary that every relevant request must cross, where a single control can be placed (one authorization layer, one egress point, one ingress validator).
Eliminate by construction, designing a system so an entire threat class cannot occur, rather than adding controls that mitigate instances of it after the fact.
Egress proxy, a single controlled outbound path that allows only pre approved destinations; used to make server side request forgery structurally far harder by removing the ability to make arbitrary outbound requests.
Append only log, an immutable write once record that cannot be altered after the fact; used to make repudiation structurally difficult by ensuring all actions have a durable, tamper resistant record.
System of systems, an architecture of interacting components and services whose combined attack surface includes the trust relationships, assumptions, and dependencies between them, not just the internals of each component.
Assumption, a belief the design relies on (such as trusting a third party API's behavior) that is itself part of the attack surface and should be made explicit.
Dependency, an external component or service relied upon, whose compromise or failure is part of the system's attack surface and must be represented in the threat model.
Attack surface, the sum of all points where an attacker can interact with or affect a system, including inputs, trust assumptions, and dependencies.
Exploitability, how readily a vulnerability can actually be exploited in practice in this specific deployment context, as distinct from its theoretical or scanner assigned severity.
Blast radius, how far the damage from a successful attack spreads, one record versus all records, one session versus all users, one service versus the entire platform.
Portfolio prioritization, ranking residual risks across many systems or features by real exploitability and blast radius, rather than by the severity labels automated tools assign.
Scope statement, an explicit declaration of which adversaries, surfaces, assumptions, and time horizon a threat model covered and what it deliberately left out and why; the primary defense against a model that feels complete while hiding its gaps.
Security theater, security activity that produces artifacts and reassurance but changes no real decision and reduces no real risk; honest scope statements are one of the primary defenses against it.
Secure by design, building security in as a property of the architecture from the start, not adding it as a layer of controls over a finished design.

Going deeper.

Read:

Look for material on secure by design architecture principles, literature from organizations that publish guidance on building security in structurally rather than through compensating controls. The Threat Modeling Manifesto (threatmodelingmanifesto.org) remains a useful anchor for values and principles; read it with fresh eyes now that you are operating at the architectural level. Academic and practitioner literature on defense in depth, least privilege as an architectural property, and compartmentalization will extend what this lesson covers. Verify any specific framework or tool recommendations against their current documentation before applying them.

Practice:

Take the memo template and apply it to a second system, ideally one you did not design, where you are forced to reverse engineer the trust boundary topology. The friction of modeling a system you did not build is where the skill sharpens fastest. Then run the memo again on the same system six months from now; notice which assumptions have changed and which boundaries have drifted.

Bridge to rung 10 (capstone synthesis):

This is the top rung of the ladder. There is no rung 11. Instead, the bridge is backward: return to rung 1 with architectural eyes. Read the beginner lesson again and notice how the four anchor questions look different now. The question "what are we building" is now a structural question, which trust boundaries exist, which were designed, which accumulated. The question "what can go wrong" is now a class elimination question before it is an enumeration question. The question "what are we going to do about it" is now "can we eliminate this, and if not, where is the chokepoint." The practice does not end at rung 10; it begins again, deeper.


Part 15. Debug.

Threat Modeling: Debugging at Staff Level.
When threat modeling fails it rarely fails loudly, it produces a tidy diagram, a filed document, and a breach nobody saw coming. Debugging the practice means finding the gap between the model and the system it was supposed to protect, usually before an attacker finds it for you.

You do not "debug" threat modeling the way you debug a crash, there is no stack trace. The bug is a silent divergence between the model and reality: a boundary you did not draw, a persona you dismissed, an "accept" that was really an "avoid thinking about it," or a mitigation that lives as an intention and nothing else. Sometimes the divergence surfaces as a live incident (a threat you modeled, or should have, just fired); more often it surfaces as a review that produced a beautiful artifact and changed zero decisions. Both are bugs in the practice. This playbook is how a staff engineer localizes and corners them.

How this layer fails.

The characteristic failure modes of threat modeling are specific, and none of them look like failure at the time:
The missing boundary. The single most common and most expensive bug. Nearly every interesting threat lives on a flow crossing a trust boundary, so a boundary you failed to draw is a threat class you structurally could not see. The classic: collapsing three services into one "process" box, hiding the internal boundary where the real spoofing threat lived.
The dishonest box. An element on the diagram that is trusted as a unit but is internally a boundary, a "database" that is actually a shared multi tenant store, a "process" that shells out to user controlled input. The diagram looks complete; the trust it asserts is a lie.
The wrong adversary. Modeling a nation state against a weekend project while ignoring the authenticated malicious (or merely curious) user who causes most real damage. The model protects against fantasies while the real door stands open. See L04.
The vague threat. "Authentication might be weak" instead of "an attacker replays the captured session token." Vague threats cannot be ranked, cannot be mitigated, and cannot be tested, they are noise that makes the model look thorough while protecting nothing.
The unowned "accept." A risk marked accepted with no owner, no rationale, and no revisit date. It decays from "we consciously accepted this" into "we forgot about this" the moment the review ends.
The intention only mitigation. A "mitigate" line with no test, no CI rule, no config assertion behind it. It reads as done and is not. The regression that reintroduces the flaw six months later sails through because nothing guards it.
The business logic blind spot. A valid user performing valid actions in an invalid order or quantity, STRIDE does not prompt toward it, so a STRIDE only model reliably misses it. IDOR, race conditions on balances, and workflow skipping abuse cases hide here.
Security theater. The terminal failure: a threat model drawn to satisfy a process, with a tidy diagram and zero decisions that changed the design. Everything looks healthy; nothing was protected. See L09.
The stale model. A model that described the system accurately once and now describes a system that no longer exists, because the code changed and the model did not. A fossil that actively misleads.

The triage sequence.

When you suspect a threat model is wrong, whether an incident just proved it or a review smells hollow, the first fifteen minutes have an order, and the order is not arbitrary. You move from cheapest and most likely to expensive and rare.
First: check scope and boundaries against reality. Pull up the DFD and walk every boundary, asking "is this the actual system today?" This is first because the missing/dishonest boundary is both the most common bug and the one that invalidates everything downstream, there is no point ranking threats on a diagram that does not match the system. If an incident is live, trace the attack path onto the diagram: the step where the path crosses a line you never drew is your bug.
Second: check the personas against who actually acted (or could). With the boundaries trusted, ask whether the adversary in play was in your model. A threat you "missed" is very often a threat you declined by scoping out the persona who executed it. This is second because a wrong persona silently narrows everything, but it is cheaper to check than re deriving threats.
Third: check the disposition, not just the discovery. Only now ask whether the threat was found but mishandled, an unowned accept, an intention only mitigation, a "fix later" that never got a ticket. This is third because it only matters once you have confirmed the threat was in scope to find at all; debugging a missing mitigation for a threat you correctly scoped out is wasted effort.

The discipline: do not jump to "our mitigation failed" (step 3) before confirming the threat was even in your model's scope (steps 1, 2). Most "our threat model missed this" incidents are step 1 boundary bugs wearing a step 3 costume.

Localizing the fault.

The search space is "everywhere the model might diverge from reality." You cut it in half with domain specific bisections:
Bisect by trust boundary. Every interesting threat crosses one, so the boundaries partition the whole attack surface. When something went wrong, ask which boundary the attack crossed, that immediately discards every threat on every other boundary and focuses the whole investigation on one line. This is the highest leverage cut in the practice.
Bisect by STRIDE category. A symptom usually implicates one violated property. Data showing up modified points at Tampering; data leaking points at Information disclosure; an action nobody can be pinned to points at Repudiation. Naming the category discards the other five and tells you which elements to re examine.
Bisect by element type. Map the symptom to external entity, process, data store, or flow. A tampered value at rest is a data store problem; a tampered value in transit is a flow problem; an impersonation is an external entity problem. The element type narrows where on the diagram to look.
Bisect the review artifact by "decision changed vs. not." When debugging a hollow review rather than an incident, split the findings into those that changed a design decision and those that did not. The did not pile is where theater hides; a review that is entirely did not is theater end to end.
Bisect by "was it in scope." For any threat that fired, first split: should the model have found this? In scope and missed is a process bug in your STRIDE pass; out of scope and hit is a scoping bug in your personas. These have completely different fixes, so making the cut first saves you from fixing the wrong thing.

The hard bugs.
The invisible boundary (the prod only bug of threat modeling). The threat that only exists in production because a boundary appears only under real deployment, a load balancer that terminates TLS, a shared cache across tenants, a debug endpoint left reachable. Your dev time diagram never showed the boundary, so STRIDE never ran against it. How you corner it: diagram the deployed system, not the logical one, and walk the boundaries a request actually crosses in production, including the infrastructure your feature diagram abstracted away. The tell is a component that is "just infrastructure" and therefore never got a box.
The compositional threat (the race condition of threat modeling). Two features, each individually safe, combine into an exploit, a password reset flow that is fine and an email change flow that is fine, but together allow account takeover. Per feature reviews structurally cannot see it because the threat lives between the models. How you corner it: when reviewing feature B, ask what feature A already grants the same persona, and model the sequence. Attack trees on a shared high value outcome (funds moving, account takeover) surface these because they force enumeration across features rather than within one.
The heisenbug of severity, re ranking under new information. A threat ranked "low" that is actually catastrophic because a mitigating control you assumed exists does not, or a compensating control you counted on was removed. The rank was honest given wrong inputs. How you corner it: treat every ranking as provisional and re rank the moment someone surfaces a missing control or a new exposure. The bug is not the wrong rank; it is refusing to re rank because the number felt settled. Ranking is a judgment, not a verdict.
The clock and token bug. Repudiation and spoofing threats that hinge on time and identity: a replayed session token, an audit log that can be edited after the fact, a timestamp an attacker controls. These are nightmare bugs because the disposition has to be designed in, you cannot bolt on non repudiation after the log is mutable. How you corner it: for any Repudiation or Spoofing finding, force the disposition to a structural control (append only log, short lived tokens with server side revocation) at design time, and verify the log is actually append only in the deployed system, not just in intent.
The theater bug (the one that fools the team). A model that passes every review, satisfies the process, and protects nothing, the most dangerous bug because it feels complete, and the feeling of completeness is precisely the danger. How you corner it: apply the one honest test, count the design decisions the review changed. Zero decisions changed on a non trivial feature means the review was ritual. Fix the incentive that produced the ritual, not the artifact.

False trails.

These symptoms reliably point people at the wrong cause:
The scary sounding exotic threat. A privilege escalation that requires three other things to already be broken sounds terrifying and pulls the whole room's attention, while the trivially exploitable PII leak sitting next to it gets no discussion. The scariness of a threat in isolation is not its risk; exploitability no blast radius is. Rank before you rat hole.
The tidy diagram. A clean, professional looking DFD reads as a thorough model. It is not evidence of anything, theater produces the tidiest diagrams of all, because effort went into the picture instead of the decisions. Judge the list, never the diagram's polish.
"The pen test passed." A late pen test that found nothing is taken as proof the design is sound. But a pen test cannot find the threats baked into the architecture, and a clean report late in the cycle mostly proves the testers did not stumble into the structural flaw, not that it is absent. Absence of found bugs is not evidence of a sound model.
"We have a WAF / we have monitoring." A compensating control is cited as if it were a structural fix, so the underlying threat gets marked handled. Compensating controls limit damage; they do not make the threat impossible. Mistaking one for the other is how a "mitigated" line hides a live threat.
The blamed component. In a live incident, the component that threw the error attracts blame, but the boundary the attacker actually crossed is often two hops upstream. The visible failure is downstream of the real trust violation. Trace the path back to the boundary, not to the crash.

When to stop debugging.

A staff engineer knows that root causing a model gap and stopping an active exploitation are different jobs, and the second comes first. When a modeled (or unmodeled) threat is being exploited right now, you switch from "why did our model miss this" to "how do we make it stop", mitigate first, understand later. See./incident response/ index.md for the containment mechanics.
Rollback or disable first when the bleeding is ongoing. If a feature is actively leaking or being abused, disable the feature or roll back the change, the eliminate disposition applied under fire. A threat that cannot occur because the feature is off is fully mitigated while you think. Do not hold the system open to preserve your investigation.
Preserve evidence while you stabilize. This is the staff move that distinguishes a clean stop from a blind one: before you roll back, capture the logs, the request traces, and the state you will need to reconstruct what happened, snapshot rather than delete. This is exactly why the tools.md "setup that pays rent" section insists on append only logs and request logging at design time: the disposition you wrote for a repudiation threat months ago is the evidence trail you now depend on. If you did not instrument it then, you are stabilizing blind now, and that gap is itself a finding to feed back into the model.
Time box the root cause. Once the threat is contained and evidence is captured, root causing the model gap is important but no longer urgent. Give it a real slot, but do not keep the system exposed for the sake of a cleaner explanation. The model bug will still be there tomorrow; the exposure will not wait.
Feed the fix back into the practice, not just the code. The final stop condition: the incident is not resolved when the code is patched, it is resolved when the class of threat has a new home. The missing boundary becomes a diagram convention update; the missed persona becomes a default persona; the intention only mitigation becomes a CI rule; the whole event becomes an entry in the known threats library so the next feature inherits the lesson. See L08 and L09. A debugged incident that leaves the practice unchanged is a bug you will meet again.

See also.
tools.md, the instruments whose blind spots produce most of these bugs, and the setup that gives you evidence mid incident.
concepts.md, the ladder these failure modes map back onto, rung by rung./incident response/ index.md, the containment, evidence, and postmortem mechanics for when a modeled threat actually fires./owasp top 10/ index.md, the concrete vulnerability classes behind most "our model missed this" incidents./security testing/ index.md, turning a debugged threat into a regression guard so it cannot silently return.


Part 16. Tools.

Threat Modeling: Tools.
The instruments of the practice are not software, they are the diagram, the prompt set, the risk band, the decision record, and the reusable library. Master the cheap ones and you rarely need the expensive ones.

Threat modeling is a discipline, not a product you install, so its "tools" are the concrete instruments you reach for when you sit down to ask what can go wrong here, and what will we do about it? A junior treats them as forms to fill; a staff engineer treats them as thinking aids that produce decisions that change the code. The whole point of the ladder in concepts.md is that these instruments are lightweight enough to use before the code calcifies, so this page is about wielding them under real time pressure, not admiring them in a template.

The toolbox at a glance.

Core tools, deeply.

The data flow diagram with trust boundaries.

What it is. Four element types, external entities, processes, data stores, data flows, plus lines marking where data crosses from one zone of trust into another. Nothing more. It is deliberately impoverished so that it stays cheap to draw and legible to everyone.

How a staff engineer actually uses it. Not as documentation drawn after the design is settled, but as the first sketch of the design itself, drawn on a whiteboard while the feature is still soft. The tutorial draws the whole system; you draw exactly one feature and stop at the page edge, because a diagram of the whole company is wallpaper and a diagram of one feature is a weapon. You draw the boundaries first and let them tell you where to look, nearly every interesting threat lives on a flow that crosses a boundary, so the boundaries are a heat map of where your attention is worth spending. When someone starts adding deployment topology or the org chart, you stop them: that is a different diagram answering a different question.

One power move. Draw the boundary and then ask, out loud, "what is trusted on each side, and which way does data cross?" for every line. The sentence "everything crossing this line from the user is attacker controlled no matter what the UI tried to enforce" is the single most productive thing said in most reviews, and it falls out of this exercise for free.

Its blind spot. A DFD shows structure, not behavior over time. It cannot show you a race condition, a time of check to time of use gap, or a threat that emerges only from the sequence of two legitimate calls. It also silently trusts whatever you drew as one box, if a "process" is really three services with a boundary between them you collapsed, the diagram hides your worst boundary. It tells you where trust changes; it does not tell you whether the box is honest.

The STRIDE per element prompt sheet.

What it is. Six categories, Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege, each the violation of one desirable property, walked against each element of the diagram rather than the system as a vague whole.

How a staff engineer actually uses it. As a creativity aid to defeat the blank page, never as a checklist to complete to 100%. You know which categories attach to which element types, flows get tampering, disclosure, and denial of service; external entities get spoofed; processes can suffer all six, so you move fast and skip the combinations that do not apply, noting why you skipped them rather than silently. The discipline that separates a staff pass from a novice one is phrasing: you write "an attacker replays the captured session token to impersonate the user," a concrete attacker action that can be ranked and mitigated, never "authentication might be weak," a worry that can do neither.

One power move. Run STRIDE against one trust boundary at a time rather than the whole diagram at once. Boundaries are where trust is granted and abused, so STRIDE per boundary concentrates the six prompts exactly where threats hatch and keeps a large diagram from becoming an unbounded exercise.

Its blind spot. STRIDE enumerates categories, not reachability. It will happily generate a beautiful spoofing threat that no adversary in your actual model can execute, and it says nothing about which threats matter. It is a generator, not a filter, that is what personas and ranking are for. It also has a known weak spot on business logic abuse (a valid user doing a valid thing in an invalid order); STRIDE will not prompt you toward it, so you supplement with abuse cases.

The attacker persona table.

What it is. A named short list of realistic adversaries for this system, each reasoned along three axes: motivation (what they want), capability (skill and resources), and access (where they start, anonymous, authenticated, insider, compromised dependency).

How a staff engineer actually uses it. As the filter that turns a sprawling STRIDE output into a ranked ready shortlist. The move that matters most is scoping honestly: writing "nation state, out of scope, and here is why" is as important as the personas you keep, because it stops the review from protecting against fantasies while the real door, usually the curious authenticated user poking at IDs that are not theirs, stands open. You explicitly mark in scope and out of scope, because an unstated scope decision is the one a reviewer will later, correctly, call theater.

One power move. Always include the authenticated malicious (or merely curious) user by default. Most real damage comes from someone with legitimate access using it wrongly, and it is the persona teams most often forget because their instinct pictures a hooded outsider.

Its blind spot. Personas are your guess about who cares about your system, and a wrong guess quietly narrows the whole model. If you under model the insider or fail to imagine an adversary who does not yet exist (a new integration partner, a future acquirer of the data), nothing downstream will catch it, every later tool inherits the blind spot you baked in here.

The likelihood no impact risk matrix.

What it is. A coarse two axis ranking. Likelihood weighs exposure (internet facing vs. internal), required skill or luck, and whether the attack is already automated and commodity. Impact weighs blast radius, data sensitivity, reversibility, and regulatory or reputational weight. Bands are high/medium/low or a small ordinal scale, deliberately not decimals.

How a staff engineer actually uses it. To force the clean three way split, fix now, fix later, consciously accept, and to defend it in a skeptical room. The senior tell is refusing false precision: a 7.4 implies a measurement you did not make, while "high likelihood, high impact" is honest and just as decisive. You use it as a conversation structurer, not an oracle: the value is that a trivially exploitable PII leak visibly outranks a theoretical privilege escalation that needs three other things already broken, even when the latter sounds scarier.

One power move. When two threats land in the same band, break the tie by exploitability and blast radius, not by which one sounds frightening, the boring commodity bug that a script hits today beats the exotic chain that needs a lab.

Its blind spot. The matrix launders your inputs. Garbage likelihood and impact estimates produce a confident looking ranking that is exactly as wrong as your guesses, and the coarse bands hide the fact that you may have mis estimated by an order of magnitude. It also cannot see correlated risk, ten "low" threats that all fire together in one compromise. Re rank gracefully when someone surfaces a control or an exposure you missed; the ranking is a judgment, not a verdict.

The threat becomes decision record.

What it is. The actual output of the practice: a short list where each line names a threat, its rough severity, and the decision, fix now, fix later, accept, or not applicable, with an owner and rationale for anything accepted.

How a staff engineer actually uses it. As the thing that makes threat modeling engineering rather than a wish list. You keep it one line per threat so it survives contact with a real backlog, and you tie every "mitigate" to something verifiable, a test that reproduces the threat and then fails to, a CI rule, a config assertion, so the control has a regression guard and a home (L08). The move that separates maturity from theater: an accepted risk gets a written decision record with an owner and a revisit date, so "we'll accept that" does not silently decay into "we forgot about that."

One power move. Attach the record to the design doc or the PR that introduces the feature, not to a separate security silo. Threats living next to the thing they govern get read; threats in a security wiki do not.

Its blind spot. A decision record captures what you decided, not whether the decision was right or whether it was ever implemented. A tidy record with a "mitigated" line and no test behind it is a fossil that lies. The record is only as trustworthy as the verifiable homes you gave its findings.

The attack tree.

What it is. A single bad outcome at the root (say, "attacker withdraws another user's funds") with the distinct paths to achieve it decomposed as branches, AND/OR style, down to concrete leaf actions.

How a staff engineer actually uses it. Sparingly, and only for a high value goal that justifies the cost, you do not attack tree every feature. Its value is completeness on one thing that must not happen: it forces you to enumerate every path to the crown jewel outcome, so you notice the cheap side door while everyone else is hardening the front gate. You prune branches your personas cannot reach, which keeps it from exploding.

One power move. Cost or difficulty each leaf and let the tree surface the cheapest path to the root, attackers take the easy route, so the tree's job is to find the branch you would be embarrassed to have missed.

Its blind spot. Attack trees combinatorially explode and give a false sense of completeness, you only ever enumerate the paths you could imagine, and the tidy tree hides the branch you never drew. They are expensive; reserve them for goals where that expense is repaid.

The known threats / accepted risk library.

What it is. A domain specific, accumulated record of threats you have seen before and accepted risk decisions you have already made, so recurring feature shapes come with a starter list.

How a staff engineer actually uses it. As the lever that turns a review from an hour of invention into a fifteen minute fill in and makes a team consistent (L09). The tenth payment feature inherits the nine threats the first nine surfaced, so the review spends its energy on what is genuinely new. Consistency is the quiet payoff: when everyone starts from the same library, findings are comparable and you can spot trends across features.

One power move. Every time a review surfaces a genuinely new threat or an accepted risk with real rationale, write it back into the library. The library is only as good as the discipline of feeding it; a stale library teaches the team to distrust it.

Its blind spot. A library breeds complacency, it is the fastest route to security theater at scale, because a team that fills in the known list can feel done without ever asking what is new about this feature. It also encodes yesterday's threat landscape. Treat it as a floor to start from, never a ceiling that ends the thinking.

Choosing under pressure.
"New feature, blank whiteboard, thirty minutes." DFD first (you cannot reason about what you cannot see), boundaries onto it, then STRIDE per boundary with your personas already in mind, capturing each finding as one line. This is the 30 minute review and it is your default instrument. Do not open an attack tree or a risk matrix yet, you have nothing to rank.
"A PR just landed, does it even need a review?" Reach for the change trigger checklist first, not the DFD. A new external input, an auth/authz change, a new data store, a new third party integration, or a new trust boundary earns the full half hour; a copy edit or an internal refactor earns a thirty second glance and a documented shrug. Saying "no review needed, here's why" out loud is what keeps the gate from becoming a tax the team routes around.
"We have twenty threats and one sprint." The risk matrix, immediately, an unranked list means the trivial and the catastrophic compete for the same attention. Rank in coarse bands, split into fix now / fix later / accept, and be ready to defend the top and bottom.
"One outcome absolutely cannot happen, account takeover, funds moving, PII bulk export." The attack tree, on that single goal, to enumerate every path before you spend on defenses. Then feed the surviving leaves back into a risk matrix. This is the one time the expensive tool earns its cost.

Setup that pays rent.

The staff move is that the review is not the moment to invent your instruments, you build them once, when calm, so the half hour under pressure is a fill in rather than a cold start. The incident is not the time to add logging, and the design review is not the time to write your first STRIDE sheet.
A shared diagram convention. Agree once on how your team draws the four element types and boundaries, so everyone's DFDs are legible to everyone else and findings are comparable across features. Divergent notation is a silent tax on every review.
A STRIDE per boundary prompt sheet. Pre write the six categories with the "which elements attract which" guidance, so no one ever faces the blank page. This single sheet is the difference between a review that flows and one that stalls.
A one screen feature review template. The table, pre shaped with columns for threat, severity band, disposition, owner, and verifiable check. Keep it to a screen; the moment it needs scrolling, people stop filling it.
The change trigger checklist, written down. Decide in advance which kinds of change require a fresh review and which do not, so the gate is a fast objective test, not a per PR argument. This is what makes the practice feel like part of shipping rather than a bolt on.
A seeded known threats / accepted risk library for your domain. Even a thin starter list, the recurring threats of your payment flows, your file uploads, your auth, repays itself the first time a feature inherits it instead of re deriving it.
The audit and evidence you'll want mid incident. Append only logs on the flows a repudiation or tampering threat touches, and enough request logging to reconstruct who did what. You decide this while threat modeling, precisely because the disposition for a repudiation threat is often "make the log append only", a design decision, not an incident time scramble. This is the handoff to debug.md: the evidence a good threat model tells you to instrument is exactly the evidence you will beg for when a threat you modeled actually fires.

See also.
debug.md, diagnosing when the practice itself is going wrong, and how the evidence you instrument here pays off during an incident.
concepts.md, the ten rung ladder these instruments hang on.
dictionary.md, precise definitions of vulnerability, threat, risk, and every STRIDE term used above./owasp top 10/ index.md, the concrete vulnerability classes your STRIDE and abuse case passes keep rediscovering./secure sdlc/ index.md, where the change trigger checklist and living model integration live in the wider lifecycle./risk management/ index.md, the general likelihood no impact discipline the risk matrix specializes.


Part 17. Dictionary.

Threat Modeling as a Practice, Designing Security In, Dictionary.

Every term used across all ten lessons, defined in plain English and listed roughly alphabetically.
Abuse case: The inverse of a user story, a description of how an attacker bends a legitimate feature to a malicious end. Writing abuse cases forces you to ask what a feature does in adversarial hands, not just in cooperative ones.
Accept: A conscious decision that a residual risk is tolerable, recorded with an owner and rationale rather than silently ignored. Accepting a risk is a legitimate outcome; failing to notice it is not.
Accepted risk library: A record of prior accepted risk decisions that can be reused across similar features, so teams do not re argue the same ground repeatedly.
Anchor questions: The four questions that frame the practice, what are we building, what can go wrong, what are we going to do about it, did we do a good enough job, associated with the Threat Modeling Manifesto. They are a complete loop from context through discovery to decision to verification.
Append only log: An immutable record that, once written, cannot be altered back dated or deleted, used to make repudiation structurally impossible. If every significant action is appended and never modified, denying that an action occurred becomes provably false.
Assumption: A belief the design relies on, such as trusting a third party API to return well formed data, that is itself part of the attack surface. Unexamined assumptions are among the most common sources of architectural surprises.
Attacker mindset: The habit of looking at any feature and asking what someone could make it do that was not intended. Developing this habit is the core cognitive shift the practice demands.
Attacker persona: A named, characterized adversary used to scope and reason about realistic threats, defined by motivation, capability, and access. Personas prevent the common mistake of imagining only a generic "hacker."
Attacker controlled: Any data or behavior an adversary can influence, including everything that crosses an inbound trust boundary regardless of UI constraints. A carefully built UI does not make attacker controlled data safe.
Attack surface: The sum of all points where an attacker can interact with or affect a system, including inputs, API endpoints, dependencies, and the assumptions baked into the design. Reducing attack surface is one of the most reliable security improvements available.
Availability: The guarantee that a system or resource is accessible to legitimate users when needed; the property whose violation corresponds to Denial of service in STRIDE.
Blast radius: How far the damage from a successful attack spreads, one record versus an entire dataset, one service versus the whole system. Blast radius is a key input to impact estimation.
Change trigger: A kind of change, new external input, auth change, new data store, new integration, new trust boundary, that warrants a fresh threat review. Triggers let teams gate reviews on what actually moves the threat picture rather than reviewing every commit.
CI (continuous integration): The automated build and check pipeline where security tests and scans can enforce mitigations and act as regression guards. CI is the natural home for SAST, dependency scanning, and exploit tests.
Chokepoint: A deliberately concentrated trust boundary every relevant request must cross, where a single control can be placed, one authorization layer, one egress point. Chokepoints allow defense in depth without duplicating the same control in dozens of places.
Compensating control: A control that assumes a threat may occur and limits its damage rather than making it impossible, for example, rate limiting or monitoring. Compensating controls are valuable but weaker than structural ones because they can be bypassed or misconfigured.
Concrete threat: A threat phrased as a specific attacker action against a specific element, so it can be ranked and mitigated, as opposed to a vague worry. "An unauthenticated caller can replay a signed request token after the user logs out" is concrete; "authentication issues" is not.
Data flow: A DFD element representing data moving between other elements, drawn as an arrow. Every arrow is a candidate for threats around what is carried, who authorized it, and whether it can be observed or modified in transit.
Data sensitivity: How damaging the exposure of given data would be, ranging from public metadata to credentials or personal data to regulated health or financial records. Sensitivity is a key input to impact estimation.
Data store: A DFD element representing where data rests, a database, cache, file, queue, or session store. Data stores are common targets for information disclosure and tampering threats.
Data flow diagram (DFD): A simple picture of how data moves through a system, built from four element types, external entity, process, data store, data flow, used as the shared notation of threat modeling. A DFD does not need to be precise engineering art; it needs to be accurate enough that threats found on it trace to real code.
Decision record: A written note capturing a risk decision, what was decided, why, who owns it, and when it gets revisited. Decision records transform threat modeling from a review that fades from memory into a durable audit trail.
Defense in depth: Layering controls so that a single bypass does not equal compromise, with structural controls at the core and compensating ones around them. Defense in depth is not the same as adding redundant controls of the same kind; each layer should address a different failure mode.
Denial of service: Making a system or resource unavailable to legitimate users; violates availability. DoS threats span from bandwidth exhaustion to algorithmic complexity attacks that consume CPU without network floods.
Dependency: An external component or service the system relies on, whose compromise or failure becomes part of the system's attack surface. Every dependency is an implicit trust assumption.
Dependency scanning: Automated checking of third party components for known vulnerabilities, run in CI. It is the primary guardrail against supply chain attackers reaching your users through a compromised library.
Design doc: A written feature design to which a lightweight threat model is attached so threats sit next to what they govern. Co locating the model with the design keeps both alive and mutually honest.
Design phase: The point in development, before code is written, where threat model decisions are cheapest to act on. Findings at design phase cost an afternoon; the same findings found in production cost weeks or quarters.
Diagram convention: An agreed, shared style for drawing DFDs so everyone's models are legible and comparable without translation effort. Conventions are the cheapest form of scaffolding.
Disposition: The chosen response to a ranked threat, mitigate, eliminate, transfer, or accept. Every threat that reaches a decision stage needs an explicit disposition; leaving one blank is an implicit accept without rationale.
Egress proxy: A single controlled outbound path that allow lists destinations, used to make server side request forgery structurally impossible. If code cannot reach arbitrary external hosts, SSRF attacks have nowhere to send the data.
Elevation of privilege: Gaining capabilities or access beyond what you are permitted; violates authorization. It is both a category of threat on its own and often the final step in multi stage attacks that begin with other STRIDE categories.
Eliminate: To redesign so a threat cannot occur at all, generally preferred over mitigation when it is affordable. Elimination is a structural change; a class of attack disappears rather than being resisted.
Eliminate by construction: Designing a system so an entire threat class cannot occur, parameterized queries that make SQL injection impossible, an append only log that makes repudiation impossible. Elimination by construction is the highest form of security control.
Exploitability: How readily a vulnerability can actually be exploited in practice, considering required skill, available tooling, and degree of access needed. High severity theoretical vulnerabilities with low exploitability should rank below medium severity but trivially exploitable ones.
External entity: A DFD element representing a person or system outside your control, a user's browser, a third party API, a partner service. External entities are not trusted, and every arrow from them into a trust boundary is a candidate attack path.
False precision: Assigning exact numeric scores to estimates that were never measured, implying more rigor than exists. A CVSS score carried to two decimal places from qualitative inputs is false precision; a three band rating (high/medium/low) is honest.
Feature threat review: A lightweight, time boxed threat modeling session run on a single feature as part of normal design work, producing decisions rather than a report. It is the format most teams can actually sustain at scale.
Finding home: The concrete place a threat model finding lives so it is acted on, a ticket with an owner, a test, or a CI rule. A finding without a home is a finding that will not be fixed.
Fix now / fix later / accept: The three way disposition of a ranked threat list deciding what to address immediately, defer to a later sprint, or consciously tolerate. The split forces explicit prioritization rather than vague intentions.
Gating: Requiring a threat review for changes that move the threat picture while explicitly exempting those that do not. Gating prevents both rubber stamping everything and reviewing everything, striking a sustainable balance.
Guardrail: An automated or built in constraint that makes the unsafe path the hard path, a library that escapes output by default, a linter rule that flags raw SQL string concatenation. Guardrails work at scale because they do not require each engineer to remember.
Impact: A qualitative estimate of how much harm a threat would cause, considering blast radius, data sensitivity, reversibility, and regulatory weight. Impact combined with likelihood produces a risk ranking.
Information disclosure: Exposing data to parties who should not see it; violates confidentiality. It ranges from verbose error messages leaking stack traces to credential exposure in logs.
Insider threat: An adversary with legitimate access, a malicious or careless employee, a contractor, a compromised service account, who causes a large share of real world damage and is often under modeled because teams focus on external attackers.
Known threats library: A curated, domain specific catalog of recurring threats so similar features do not have to re derive them from first principles each time. A library accelerates reviews and improves consistency.
Likelihood: A qualitative estimate of how probable a threat is, considering exposure, required attacker skill, and whether the attack is already automated or tooled. Likelihood combined with impact produces a risk ranking.
Living artifact: A threat model kept up to date as the system changes, rather than a one off document filed at launch and never opened again. A stale model is worse than no model because it gives false confidence.
Misuse case: A model of how a system can be deliberately misused; closely related to an abuse case and sometimes used interchangeably, though misuse cases can include non adversarial accidental misuse as well.
Mitigate: To add a control that reduces a threat's likelihood or impact without eliminating the threat entirely. Mitigation is often the only practical response for threats that cannot be eliminated by redesign.
Motivation: What a threat actor wants, money, data, disruption, curiosity, ideology, one of the three axes used to characterize an attacker persona. Motivation shapes which assets are targets and how persistent the attacker will be.
Pen test (penetration test): An authorized simulated attack intended to find exploitable flaws; valuable but, when done only late in a lifecycle, finds problems when they are most expensive to fix and misses architectural issues that only a design phase review can catch.
Portfolio prioritization: Ranking residual risks across many systems or features by real exploitability and blast radius rather than by tool assigned severity labels. At scale, portfolio prioritization is what prevents teams from drowning in scanner output.
Process: A DFD element representing your code that does something, a service, a function, a background job. Processes transform data and are the elements most often subject to tampering and elevation of privilege threats.
Prompt sheet: A reusable cue list, such as STRIDE per boundary applied to each arrow crossing a trust boundary, that breaks blank page paralysis during a review session. A good prompt sheet fits on one screen and can be used by a developer without a security background.
Qualitative banding: Rating risk in coarse ordinal levels, high, medium, low, rather than invented precise numbers. Coarse bands are honest about the limits of estimation and are faster to produce and easier to act on.
Regression guard: A test or check that fails if a previously fixed issue is reintroduced, turning a one time fix into a permanent constraint. Without a regression guard, a mitigation lives only as a comment or memory.
Repudiation: Denying you performed an action with no reliable way to prove otherwise; violates non repudiation. Repudiation threats matter wherever accountability is important, financial transactions, administrative actions, compliance sensitive operations.
Residual risk: The risk that remains after a control is applied, which is implicitly being accepted whether or not it is explicitly acknowledged. Every mitigated threat has residual risk; the question is whether that level is tolerable.
Retrofitting: Adding security to a system after it is built, which is far more expensive and often structurally impossible compared to designing it in. Retrofitting is the outcome threat modeling is designed to prevent.
Reversibility: Whether the harm from a successful attack can be undone, leaked credentials cannot be un leaked; a deleted then restored record may be recoverable. Lower reversibility increases impact.
Review template: A screen sized form for capturing a feature threat review consistently, a few fields for scope, a table for threats and dispositions. Templates lower the barrier for engineers who do not run reviews regularly.
Right sizing: Matching the depth of a review to the risk of the change, heavy scrutiny for a new external input or auth redesign, a glance for a trivial internal refactor. Right sizing is what makes the practice sustainable.
Risk: A threat weighted by how likely it is and how much it would cost if it materialized; informally likelihood times impact. Risk is the unit of prioritization, threats are the raw material, risk is what gets ranked.
Risk owner: The named person accountable for an accepted risk and its revisit schedule. Without a named owner, accepted risks evaporate from organizational memory.
SAST (static application security testing): Automated source code scanning for security flaws, wired into CI as a guardrail. SAST catches a useful subset of implementation level issues but cannot find architectural threats.
Scaffolding: Reusable artifacts, diagram conventions, prompt sheets, templates, libraries, that make a practice cheap and consistent to repeat across a team. Good scaffolding is the difference between a practice that lives and one that dies after the person who cared leaves.
Scope (of a model): The deliberate limits of what a threat model covers, which feature, which adversaries, which surfaces, which time horizon. A model is only as good as its scope and its honesty about what is out of scope.
Scope statement: An explicit declaration of which adversaries, surfaces, assumptions, and time horizon a threat model covered and what it deliberately left out. A scope statement makes gaps visible rather than hiding them.
Secure by design: Building security in as a property of the architecture from the start rather than adding it later as a layer or an afterthought. Secure by design is the outcome the whole practice aims at.
Secure default: A configuration or library where the safe behavior is the out of the box behavior, removing a class of threat from most features without requiring any engineer to remember to apply it.
Secure SDLC: A software development lifecycle with security activities, including threat modeling, integrated throughout, rather than bolted on at the end or left to a separate team.
Security property: A desirable guarantee whose violation corresponds to a STRIDE category, authentication (spoofing), integrity (tampering), non repudiation (repudiation), confidentiality (information disclosure), availability (denial of service), authorization (elevation of privilege).
Security theater: Security activity that produces reassurance and artifacts but changes no real decision and reduces no real risk. A threat model run to generate a document for a compliance checkbox without influencing any design decision is security theater.
Self service: Enabling engineers to run lightweight reviews and apply secure defaults themselves rather than routing every question through a security bottleneck. Self service is how a small security team achieves leverage across a large engineering organization.
Shift left: Moving security activity and controls earlier in the lifecycle, ideally into defaults and scaffolding, so most work is handled before code is written rather than discovered in production.
Spoofing: Pretending to be a user, system, or component you are not; violates authentication. Spoofing is often the first step in a multi stage attack, enabling subsequent tampering or privilege escalation.
STRIDE: A mnemonic prompt set of six threat categories, Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege, developed at Microsoft to generate threats systematically. STRIDE works best when applied per element rather than to a vague system as a whole.
STRIDE per element: The technique of applying the STRIDE categories to each element of a DFD in turn, generating candidate threats for that element before moving to the next. It turns a potentially overwhelming exercise into a mechanical, completable checklist.
Structural control: A control that makes a threat impossible by construction, parameterized queries for SQL injection, TLS for in transit eavesdropping, an append only store for repudiation. Structural controls are preferred because they have no configuration surface to misconfigure.
Supply chain attacker: An adversary who compromises a dependency, build tool, or upstream component to reach you indirectly, without ever touching your codebase. Supply chain attacks have grown more common as open source dependency trees have become deeper.
System of systems: An architecture of interacting components and services whose combined attack surface includes the assumptions and trust relationships between them, not just the internals of each part. Modeling a system of systems requires explicit scope statements about which boundaries are in view.
Tampering: Modifying data or code you should not be able to; violates integrity. Tampering threats apply to data in transit, data at rest, configuration, and code itself.
Threat: A potential bad outcome someone could cause, often by exploiting a vulnerability; phrased best as a concrete attacker action against a specific element. A threat without a concrete phrasing cannot be meaningfully ranked or mitigated.
Threat actor: A person or group who might attack the system, an external criminal, a nation state, a disgruntled employee, a curious teenager. Naming threat actors prevents the mistake of designing only against the most sophisticated adversary.
Threat model: A structured analysis of what can go wrong with a system and what to do about it, produced before or alongside building rather than after. Its real output is decisions, about design, about controls, about what to accept, not a document.
Threat Modeling Manifesto: A community statement of values and principles for the practice, and the source most commonly cited for the four anchor questions. It emphasizes that the goal is better decisions, not better artifacts.
Threat to decision: The capture format of a lightweight review, recording each identified threat alongside the disposition chosen for it. A threat without a decision attached is a gap waiting to be forgotten.
Timebox: A fixed time limit, such as 30 minutes, that keeps a review fast and forces prioritization. A timebox makes the practice sustainable by bounding the cost per feature.
Transfer: To move a risk to a party better positioned to hold it, a managed provider, an insurer, a compliance framework. Transfer is legitimate when the receiving party genuinely absorbs the risk, not as a paper exercise.
Trust boundary: A line marking where data or control crosses from one zone of trust into another, from the internet into your API, from a user session into an admin function. Nearly every interesting threat lives at a trust boundary, and nearly every control belongs there.
User story: A statement of a capability from a legitimate user's perspective, "as a user, I can reset my password." User stories are inverted into abuse cases to generate threats from an adversarial perspective.
Verifiable control: A mitigation tied to something testable, an exploit test that now flips to passing, a CI assertion, rather than living as an intention or a comment. Verifiable controls have regression guards; intentions do not.
Vulnerability: A flaw or weakness in a system that could be exploited. A vulnerability is the precondition; a threat is what happens when an attacker finds it and acts on it.
Zone of control: A region of a system under one party's trust or authority, separated from other zones by trust boundaries. What is inside your zone is trusted; what crosses a boundary into it must be treated as potentially attacker controlled.
