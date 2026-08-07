# Threat Modeling as a Practice — Designing Security In

Threat modeling is usually taught as a compliance ceremony: a template, a meeting, a document filed and never reopened. This lesson teaches it as the opposite — a cheap, repeatable design reflex that the engineers who actually prevent breaches apply to every feature before code is written: "what is this trusting, who could abuse that trust, and what would it cost us if they did?"

By the end you will be able to: draw a scoped picture of any feature, generate concrete attacker threats against it with a structured vocabulary, name realistic adversaries instead of imaginary ones, run a real 30-minute review that produces decisions instead of a report, rank threats honestly, choose a deliberate response to each one, wire the whole practice into how your team actually ships software, scale it beyond yourself, and eventually use it to shape architecture itself rather than critique it after the fact.

The ten levels build strictly on each other. You cannot rank risk (6) until you can name threats (3). You cannot run a fast review (5) until you can draw the system (2) and have STRIDE and personas in hand (3–4). You cannot scale the practice (9) or make it architectural (10) until you can do it well yourself and choose dispositions deliberately (7). Climb in order.

**How to use this lesson:** Read it top to bottom once for the whole arc, then treat each level as a reference to return to when you're actually doing the work — sketching a diagram, running a review, writing an accept decision. Ask questions aloud as you go; this is meant to be talked through, not silently read.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why design-time security is cheap and post-incident security is expensive; state the four anchor questions; distinguish vulnerability/threat/risk |
| 2 | Beginner | Draw a scoped data-flow diagram with trust boundaries overlaid |
| 3 | Novice | Apply STRIDE per-element to generate concrete attacker-action threats |
| 4 | Novice | Name realistic attacker personas and convert user stories into abuse cases |
| 5 | Intermediate | Run a time-boxed 30-minute feature threat review that produces decisions |
| 6 | Intermediate | Rank threats by qualitative likelihood × impact and sort fix-now/fix-later/accept |
| 7 | Advanced | Choose mitigate/eliminate/transfer/accept deliberately, with residual risk and verifiable checks |
| 8 | Advanced | Wire threat models into the design doc, PR, tickets, tests, and CI as living artifacts |
| 9 | Expert | Build team scaffolding, teach the mindset, shift threat classes left, detect security theater |
| 10 | Master | Design trust boundaries deliberately and eliminate threat classes by construction |

---

## Level 1 — Why Design Security In

**Capability:** Explain the cost asymmetry of finding flaws early versus late, state the four anchor questions, and distinguish vulnerability from threat from risk.

**Cluster:** The economics of early security and the four anchor questions.

**Teaching**

Imagine a structural engineer standing at a building site before any concrete is poured, asking "how does this fail?" She's not being pessimistic — she's being cheap. The answer costs a conversation now; it costs a re-pour after the foundation sets; it costs lives and litigation after a collapse. Software security has the same asymmetry. A flaw caught at the design stage costs a conversation. Caught in production, it means surgically removing a load-bearing assumption from a system that has already grown around it — every team that integrated with the flawed interface now has to accept a change. Caught after an attacker finds it first, you additionally pay for incident response, forensics, customer notification, and reputational damage. This is not a novel observation but a widely-observed directional pattern: cost grows substantially the later a flaw is discovered, because each phase buries the flaw under layers built assuming it doesn't exist.

This is also why "we'll get a pen test before we ship" is not a security strategy. A pen test has two structural flaws: timing (it happens when the system is nearly done, so every finding is at peak cost to fix) and scope (testers find exploitable vulnerabilities in a running system, but rarely surface architectural decisions that are not themselves exploitable in isolation yet create systemic risk — like putting all tenants' data in one undifferentiated store with no isolation). Pen tests are valuable for what they're good at. They cannot substitute for design-time thinking, and they represent only a snapshot, not a living practice.

The whole discipline compresses into four anchor questions, from the Threat Modeling Manifesto: **What are we building?** (the grounding question — usually best answered with a diagram, not prose, because prose lets ambiguity hide) **What can go wrong?** (the adversarial question — this rung just asks it explicitly; later rungs give you structured techniques) **What are we going to do about it?** (the decision question — "we will address security" is not an answer; "we will parameterize queries and accept this low-likelihood scenario" is) **Did we do a good enough job?** (the retrospective check against going-through-the-motions — did the review actually change a decision?).

To answer these you need three words kept rigorously distinct, because confusing them poisons prioritization. A **vulnerability** is a property of your system — a flaw you own, can fix or accept, that exists whether or not anyone exploits it ("our reset endpoint doesn't rate-limit requests"). A **threat** is a potential bad outcome caused by an attacker, phrased as a specific action against a specific target ("an attacker sends thousands of reset requests to exhaust tokens and lock out legitimate users"). A **risk** is that threat weighted by likelihood and cost — the actual decision input. The same threat can be high-risk on a consumer login and low-risk on a rarely-used enterprise portal. Treat these as a pipeline: name the vulnerability, then the threat, then the risk, then decide — don't collapse them into one vague "security issue."

Finally: the output of all of this is decisions, not a document. A threat model that gets filed and never changes a design choice, changes no code, and gets read by no one is security theater — the appearance of rigor without the substance. A useful session ends with at least one design decision changed, one risk explicitly accepted with an owner, or one mitigation now on someone's work list.

**Prove it:** Write a one-page "why" memo for one feature you've built — the design-time versus post-incident cost of its worst plausible flaw, the four anchor questions answered at a high level, and plain-English definitions of vulnerability, threat, and risk with one concrete example of each from that feature.

---

## Level 2 — Drawing the System

**Capability:** Take one feature and draw a scoped data-flow diagram with trust boundaries overlaid.

**Cluster:** Data-flow diagrams, the four element types, and trust boundaries.

**Teaching**

A data-flow diagram (DFD) is a subway map for your software, not a satellite photo. It deliberately distorts and simplifies to answer one question well: how does data move, and where does it cross from one zone of trust into another? You are not drawing the org chart or the Kubernetes topology — both drown the one question that matters in operational detail that doesn't help you find threats.

There are exactly four element types, and every notation you'll ever encounter builds on these. An **external entity** is a person or system outside your control — a user's browser, a third-party API, even your own mobile app once it's running on someone's device you don't control. The test: if an attacker took it over and sent you anything they wanted, would you notice? If yes, it's external. Draw it as a rectangle. A **process** is your code doing something — a service, function, or job; draw as a circle, label with a verb phrase ("validate payment"). A **data store** is anywhere data rests — a database, cache, queue, file; draw as an open-ended rectangle. A **data flow** is the labeled arrow between any two elements — and the label matters enormously: writing "reset token (plaintext, in URL)" on an arrow already surfaces a finding before you've formally analyzed anything.

Scope ruthlessly: one feature per diagram, fitting on one page. A diagram of the whole company reasons about nothing; a diagram of one feature is a tool people will actually use. Write an explicit one-sentence scope statement, including what you're deliberately excluding — that sentence does real work later when someone assumes the model covers something it doesn't.

The high-value overlay is the **trust boundary** — a dashed line marking where data or control crosses from one zone of trust into another. This is the single most important thing you add. Canonical boundaries: browser-to-server (everything crossing from the browser is attacker-controlled no matter how careful the UI was — this is the original meaning of "attacker-controlled"); service-to-external-API (the response coming back is attacker-influenced the moment you consider a compromised or misbehaving third party); application-to-database (data written months ago by an attacker sits in a row waiting to be read back and trusted); service-to-service (if Service A is compromised, can it make Service B do anything it wants? if so, you have no real boundary there); and even a privilege change *within* a single process (reading a config file is low-privilege; using its contents to run a shell command is a boundary crossing).

Here's the key insight the whole practice rests on: nearly every real-world exploit anatomy — SQL injection, XSS, broken auth, SSRF — is data under attacker influence crossing a boundary without adequate validation on the receiving side. Boundaries are not coincidentally dangerous; they are structurally the places where assumptions about data's trustworthiness change hands. This is why you draw the boundaries *before* hunting for threats: they are your checklist. A boundary is a location where controls belong, not a wall in itself — writing "auth here" on a boundary is a reminder, not evidence anything is enforced.

**Prove it:** Draw a data-flow diagram for one feature using only the four element types, then overlay every trust boundary. For each boundary, write one sentence naming what's trusted on each side and which direction data crosses. Confirm you scoped to the feature (not the whole system) by checking it fits on one page.

---

## Level 3 — STRIDE: A Vocabulary for What Can Go Wrong

**Capability:** Apply STRIDE per-element to generate concrete, rankable attacker-action threats.

**Cluster:** The six STRIDE categories and which elements they attach to.

**Teaching**

Facing a diagram and asking "what can go wrong?" produces blank-page paralysis — like a safecracker staring at a vault with no starting point. STRIDE, developed at Microsoft by Loren Kohnfelder and Praerit Garg and popularized by Adam Shostack, is the laminated card of six questions that breaks the paralysis. Each letter names an attack category *and* the security property its violation breaks:

**Spoofing** (violates *authentication*) — pretending to be someone or something you're not: forging a cookie, one service impersonating another, a phishing page harvesting credentials. The core question is always: what does the target use to verify identity, and can it be forged, stolen, or replayed?

**Tampering** (violates *integrity*) — modifying data or code you shouldn't: altering a price in transit, injecting log content to mislead an audit trail, flipping a bit in a JWT before the signature check. Tampered data is insidious because it often looks completely legitimate downstream.

**Repudiation** (violates *non-repudiation*) — denying you did something with no way to prove otherwise: an attacker performs an action under someone else's credentials, or deletes records along with the audit log that would have proven it. This category gets skipped because it feels legal rather than technical — that's a mistake; in financial or compliance-sensitive systems it's one of the costliest categories to have missed.

**Information disclosure** (violates *confidentiality*) — exposing data to those who shouldn't see it: verbose error messages leaking stack traces, missing authorization checks exposing another tenant's data. The richness here is in the spectrum of sensitivity — a public product ID leaking is irrelevant; a session token leaking is catastrophic. Name the data and its sensitivity, not just "data could leak."

**Denial of service** (violates *availability*) — making a system unavailable: exhausting a connection pool, triggering catastrophic regex backtracking, repeatedly locking accounts. This is underweighted because engineers associate it only with volumetric DDoS (someone else's problem); application-layer DoS from a missing rate limit or an expensive query is a real design concern.

**Elevation of privilege** (violates *authorization*) — gaining capabilities beyond what you're permitted: manipulating a parameter to act as admin, chaining a lower-severity bug into a higher one. This is in some sense the capstone category — full privilege elevation collapses all the other properties at once (you can now read everything, change everything, act as anyone).

The technique that makes this practical is **STRIDE-per-element**: apply the six categories to each element of your diagram in turn, not to "the system" as a vague whole. "Can our system be tampered with?" has no actionable answer. "Can the payment amount on the checkout flow between browser and API gateway be tampered with?" is specific, rankable, and points directly at a control (verify price server-side). Different element types have natural affinities: external entities mostly attract Spoofing; data flows attract Tampering and Information Disclosure; data stores attract Tampering, Information Disclosure, and Repudiation (because audit logs are themselves data stores); processes are the richest, subject to all six. Where a category genuinely doesn't apply, write an explicit N/A with a reason — that's more useful than a blank cell, because it proves you asked rather than forgot.

Critically, STRIDE is a **creativity aid, not a completeness checklist**. Finishing a STRIDE pass does not certify you found every threat — business-logic abuse, supply-chain compromise, and insider misconfiguration often fall outside any clean STRIDE bucket. The goal of a pass is not "did I complete the checklist" but "have I found threats that matter enough to decide something about."

The craft discipline throughout is phrasing every finding as a **concrete threat**, not a vague worry. The formula: "[actor] can [action] the [element] by [mechanism] because [missing control], resulting in [consequence]." "The API could be tampered with" is an anxiety. "An attacker who intercepts mobile-to-gateway traffic can modify the quantity field because the gateway trusts the client-provided total" is a threat — you can immediately decide whether to fix it.

**Prove it:** Take one trust boundary from your rung-2 diagram and run STRIDE against the elements it touches: for each applicable category, write one concrete attacker-action threat, and explicitly note any category judged not applicable and why. Produce at least one threat in each of at least four categories.

---

## Level 4 — Attacker Personas and Abuse Cases

**Capability:** Name realistic adversaries along three axes and invert user stories into abuse cases.

**Cluster:** Realistic adversaries, motivation/capability/access, and turning user stories into abuse cases.

**Teaching**

A threat is only meaningful relative to who would carry it out. "Spoofing is possible" means almost nothing until you ask: spoofing by whom — an anonymous script-kiddie, a disgruntled employee with database access, a nation-state? The technical finding is identical; the urgency and the right mitigation are not. Threat modeling without named adversaries produces one of two failure modes: assuming a maximally sophisticated attacker (everything looks critical, the model gets shelved as unworkable), or assuming a low-skill opportunist (most threats get dismissed, and the insider walks out with the data anyway). Naming personas forces the team's assumptions into the open and makes them revisable.

Every persona lives on three axes. **Motivation** — money (the most common external driver — fraud, credential theft, ransomware), disruption or reputational damage (competitors, hacktivists, ex-employees), data theft (industrial espionage, some insiders), curiosity (hobbyists who may escalate). **Capability** — a rough spectrum from "can paste a script from a forum" through "comfortable with Burp Suite and the OWASP Top 10" through "writes custom exploits and runs persistent infrastructure" to nation-state resourcing. Most real attackers hitting most real applications sit in the lower half of this spectrum. **Access** — where the attacker starts, and the axis teams most often skip: anonymous internet user (outside every boundary), authenticated user (past login, nothing more), employee/contractor (inside the network and possibly several data boundaries), compromised dependency (inside your build pipeline or runtime, potentially with your application's own privileges). Access interacts with capability — a low-skill insider with DB read access can do damage that would require extreme skill for an outsider to replicate.

A recurring, reusable roster: the **opportunistic external scanner** (low-medium capability, no access, running broad automated scans for the path of least resistance — unpatched CVEs, default credentials — the most common attacker most applications face); the **curious authenticated user** (low-medium capability but a legitimate account — dramatically undermodeled, because teams conflate "user" with "trusted" and forget users can have adversarial intent); the **malicious insider** (legitimate, often extensive access, motivation that has turned adversarial — responsible for a disproportionate share of serious breaches, and the most systematically undermodeled persona because imagining colleagues as adversaries is uncomfortable); the **automated bot** (a process, not a person — scrapes, stuffs credentials, abuses promo codes at a scale no human matches; the question is always "is this scalable enough to automate?"); and the **supply-chain attacker** (the most sophisticated common persona — compromises a dependency or build tool and reaches you with your own application's privileges).

Scoping fails in two directions. **Over-modeling** — imagining every persona at nation-state sophistication — feels responsible but produces a model where everything is "critical" and nothing is actionable, so the exercise gets skipped next time. **Under-modeling** is the dangerous one because it's silent: treating "user" as synonymous with "trusted," or assuming every attacker is low-capability so every threat can be waved off as "hard to exploit." The discipline is explicit honesty in both directions — record who's in scope, who's out, and why, so a future reviewer can challenge a specific reason rather than inherit an unexamined assumption.

The companion technique is the **abuse case** — the dark mirror of a user story. "As a subscriber, I can export my data as CSV" becomes "as a malicious insider with a legitimate account, I export every user's data to sell the list," or "as an automated bot, I trigger thousands of export jobs in parallel to exhaust CPU," or "as a curious authenticated user, I increment the user_id parameter to pull someone else's export." Same feature, three abuse cases, three different personas, three different controls (access scoping, rate limiting, authorization checks). The mechanical process is pure inversion: for each user story, ask which in-scope persona could bend it to harm someone, and write down what that bending looks like — cataloging now, solving in later rungs.

Personas and abuse cases are your first prioritization cut. If you've scoped out nation-states, you can drop any threat requiring zero-day chains or telecom-provider compromise — not forever, but recorded as out-of-scope with a rationale a future review can revisit.

**Prove it:** For one feature, write an attacker-persona table naming three realistic adversaries with motivation, capability, and starting access, marking each in/out of scope with a reason. Convert at least three of the feature's user stories into abuse cases, noting which persona could execute each.

---

## Level 5 — The 30-Minute Feature Threat Review

**Capability:** Run a time-boxed, right-sized review on a real feature that produces decisions, not a report.

**Cluster:** A time-boxed, lightweight review that produces decisions, not a report.

**Teaching**

Think of a pilot's pre-flight checklist, not an annual airworthiness audit — a focused, disciplined sweep of what matters for *this* flight, taking minutes, run every single time, not once at the aircraft's birth. That is the register this review lives in: light like a code review, not heavy like a compliance gate. The two are complementary, not substitutable — a pen test or full architectural review is the once-a-year audit; this is the daily checklist. Confusing the two (trying to make every feature review exhaustive, or skipping reviews because an audit is scheduled) is the central failure this rung guards against.

The repeatable skeleton, which you run in the same order every time so you stop having to think about *what* to do and can focus on *finding* things: **sketch the flow** (rung 2, quickly, feature-scoped) → **mark the boundaries that matter** → **STRIDE those boundaries with your personas in mind** (rungs 3–4) → **write a threat-to-decision line for each finding** → **flag revisit items** → **stop at the buzzer**. The output is a short table — threat, rough severity (high/medium/low, not yet the systematic banding of rung 6), decision. Every threat resolves to fix-now, fix-later, accept, or N/A (meaning it doesn't actually apply once reasoned through). If a row has no decision, it's still open — fine, as long as it's flagged as a revisit with an owner and a reason.

You can run this solo (which still forces you to articulate assumptions you'd otherwise leave implicit) or with one or two colleagues (better, because a colleague notices the boundary you glossed over — but keep it to one or two; five-plus people becomes a meeting with status dynamics and drift toward whoever's most senior). The output lives wherever your team's work already lives — a ticket, a PR description, a design-doc section — never as a standalone filed report requiring sign-off. The practical test: if you cannot point to a line of code, a ticket, or a conscious decision the review influenced, it produced no value regardless of thoroughness.

Timing matters structurally: run this in the design phase, before code exists, because that is when changes are cheap. Running it on an already-written PR is better than nothing, but the author now has psychological resistance to unwinding sunk work if a structural problem surfaces.

**Right-sizing** is the core sustainability skill. Ask four questions of any change: does it introduce a new external input? Does it touch authentication or authorization? Does it introduce a new data store or external integration? Does it cross a trust boundary in a new way? If yes to any, run the full review. If no to all — internal refactor, copy edit, dependency bump with no API change — an explicit "reviewed, N/A" is the complete and correct review. Applying full scrutiny to trivial changes teaches your team that the practice is a tax, and they will route around it — which is worse than not having the practice.

The discipline is mostly about what *not* to do. **Exhaustiveness creep** — "let me just check one more thing" once the timer's gone off — breaks the timebox that makes this repeatable. **Rat-holing** on one exotic threat for twenty minutes produces no more decision quality than writing it down as a revisit item and moving on. **Ceremony accumulation** — turning this into a standing meeting with minutes and a fixed attendee list — imports every dysfunction of meetings (attendance theater, decisions to satisfy process) into what should be a lightweight, work-triggered motion. **Producing a report instead of decisions** — writing prose about "the threat landscape" instead of filling in a decision column — is the single most common failure; force the table format because a table demands you commit to a decision per row.

**Prove it:** Run an actual timed 30-minute review on a feature you're about to build or recently built. Produce a one-page sketch plus a threat-to-decision list (threat, rough severity, decision: fix now / fix later / accept / N/A). Note how you right-sized the review and what you deliberately skipped.

---

## Level 6 — Ranking Risk: Likelihood × Impact

**Capability:** Rank a raw threat list with honest qualitative bands and split it into fix-now / fix-later / accept.

**Cluster:** Qualitative likelihood and impact, coarse bands over false precision, and deciding what to fix.

**Teaching**

Think of an ER triage nurse on a busy night: she doesn't treat patients in arrival order, or by who's loudest, or by whose injury sounds scariest described aloud. She sorts by severity and urgency and makes a call — resuscitation now, ten minutes, an hour — knowing she'll re-triage if something changes. That's risk ranking: not a scientific measurement, but disciplined, revisable, current-best judgment that lets the whole system function instead of freezing under a pile of undifferentiated "concerns."

**Risk is informally likelihood × impact.** Neither factor is measured; both are estimated. The multiplication metaphor illuminates two things: either factor can dominate on its own (a near-certain but trivially reversible leak of public metadata may rank below an unlikely-but-catastrophic credential compromise), and a genuinely negligible likelihood (a threat behind three working, verified controls) effectively removes a threat from urgent consideration regardless of theoretical severity.

**Likelihood** has three dials: *surface exposure* (internet-facing beats internal-only beats admin-only — the more restricted the starting position, the lower the likelihood), *required attacker skill* (commodity/off-the-shelf beats bespoke exploit research), and *whether it's already automated* (brute-force login attempts and dependency scans are ambient, not hypothetical — if your surface is exposed and the attack is automated, your likelihood is high by default). **Impact** has four dials: *blast radius* (one record versus the whole table versus the whole system), *data sensitivity* (public metadata → PII → credentials/regulated data), *reversibility* (a leaked credential cannot be un-leaked; a corrupted-then-restored record can be bounded), and *regulatory/reputational weight* (breach notification laws, contractual penalties, press).

**Use coarse bands, resist false precision.** A score of 7.4 implies a measurement you never made. Multiplying two guesses produces a precise-*looking* guess, not a more rigorous one — and worse, it invites people to argue over whether something is 6.9 or 7.4 instead of interrogating the reasoning where the actual insight lives. High/medium/low crossed with high/medium/low gives nine cells; High/High is unambiguously top priority, Low/Low is unambiguously bottom, and the honest judgment calls cluster in the middle — exactly where you want the conversation focused.

The payoff is the **three-way split**: **fix-now** (threats you'd have no defensible answer for if exploited the day after ship — usually high-impact crossed with at least medium likelihood), **fix-later** (real, warrants a control, doesn't block the current sprint — gets a ticket, an owner, a revisit date), and **accept** (after honest scrutiny, tolerable in current form — but *recorded*, with an owner and rationale; "accept" without a written record is just "ignore" wearing a professional costume).

The canonical tie-breaker when two threats are close: **exploitability beats theoretical severity**. A scary-sounding "privilege escalation" that requires first compromising an admin account, then a race condition, then a correctly-formatted internal RPC, is operationally remote. A mild-sounding "information disclosure" that any anonymous caller triggers by incrementing a sequential ID is near-certain to be found and exploited. Rank by what will actually happen to you, not by the category name's connotation.

A ranking is an **argument, not a verdict**. You should be able to defend the top and bottom items in two or three sentences of concrete reasoning ("it involves the database so it must be high" is pattern-matching, not reasoning). When challenged, ask what new information changes the likelihood or impact estimate — if there's substance, re-rank; if the objection is just "but that sounds serious," ask for evidence. Two failure modes to actively watch for: **gold-plating low risks** (spending effort on the threat that's technically interesting rather than the one that matters, because it's psychologically easier) and **waving away hard high risks** (finding reasons a genuinely high risk is actually lower because the real fix is expensive or politically hard — the tell is a ranking that conveniently routes every hard-to-fix item into accept or fix-later).

**Prove it:** Take your rung-5 threat list and rank it using coarse likelihood/impact bands (no invented decimals). Sort into fix-now / fix-later / accept. Write a one-paragraph defense of your top-ranked and lowest-ranked threats, and include one threat you re-ranked after reconsidering, with the reason.

---

## Level 7 — Mitigate, Accept, Transfer, Eliminate

**Capability:** Choose a deliberate disposition for each ranked threat, classify controls, name residual risk, and tie mitigations to verifiable checks.

**Cluster:** The four risk dispositions, structural vs compensating controls, and writing the decision down with an owner.

**Teaching**

A homeowner in a flood plain has four real options: raise the house onto a new foundation (expensive, but the water physically cannot enter anymore — **eliminate**); install a sump pump and reinforce door seals (the water can still arrive, but its impact is reduced — **mitigate**, implicitly accepting whatever residual chance the pump fails or the storm exceeds capacity); buy flood insurance (the house is just as vulnerable, but the *financial consequence* moves to a party built to absorb it — **transfer**); or decide the historical flood record makes this a low enough concern, and — critically — *write that down* rather than deciding over coffee and forgetting (**accept**). That last option only counts as a legitimate disposition when it's explicit, written, owned, and dated for review; decided silently, it's not acceptance, it's neglect wearing acceptance's clothes.

The four dispositions, precisely: **Mitigate** — add a control that lowers likelihood or impact without removing the threat class; always leaves residual risk. **Eliminate** — redesign so the threat cannot occur at all (parameterized queries removing the injection class entirely, an egress proxy removing SSRF's destination reachability); generally preferred when affordable because there's no ongoing maintenance surface to keep calibrated. **Transfer** — move the risk to a party structurally better positioned to hold it (a managed identity provider, insurance); be precise about what actually transfers — an identity provider absorbing credential-management risk does not transfer your own authorization logic or session handling, and "we transferred that to our cloud provider" is often a comfortable fiction that leaves most real exposure with you. **Accept** — decide the residual is tolerable given cost of treatment and risk appetite, and write it down.

Why the ordering (eliminate > mitigate > transfer/accept as defaults, though all four are legitimate tools): controls have maintenance surfaces. A rate limit adequate two years ago may not be adequate today; an input-validation rule covering known attack patterns may miss new ones. Elimination has no such decay — the threat class is gone, not suppressed. This doesn't make elimination always right (sometimes it means rebuilding core architecture for a threat that a cheap mitigation handles fine) — it means the choice should be *deliberate* across all four options, not a reflex default to "we'll add a control."

The distinction you owe for every mitigation is **structural versus compensating**. A structural control makes a threat impossible by construction — parameterized queries for injection, an append-only log for repudiation, an egress allow-list for SSRF — and works independent of whether an attacker tries hard or whether one engineer forgets to apply it somewhere. A compensating control assumes the threat may occur and limits blast radius or aids detection — rate limiting, anomaly monitoring, encryption at rest. Both are genuinely valuable (defense in depth needs both), but compensating controls can be misconfigured, tuned wrong, or bypassed — a danger arises specifically when a team believes a compensating control is structural ("we have monitoring" is not "this cannot succeed quietly") and under-invests in the real structural fix as a result. Pressure-test any "structural" claim: is there any realistic scenario where an attacker still succeeds despite this control? If yes, it's compensating.

Every control leaves **residual risk** — an implicit acceptance you should make explicit. Rate limiting implicitly accepts that a sufficiently slow, patient attacker under the threshold might still succeed. Naming the residual scenario in one sentence ("we accept that a patient attacker staying under the rate limit may still succeed") turns an invisible gap into a visible, ownable one.

Controls also have real **costs** — complexity, latency, developer friction — and a control too expensive to operate gets quietly disabled, bypassed, or routed around, often without anyone updating the threat model. A control that adds two seconds to every API call, or a second factor on every single action, will face enormous pressure to be removed. The best controls are the ones requiring the least ongoing human attention to stay effective — another argument for structural over compensating.

Finally, a mitigation that exists only as an intention — a line in a design doc, a comment in review — is not a mitigation. It's an unexecuted plan. A **verifiable control** is tied to something testable: a linter rule flagging raw SQL interpolation, an integration test that attempts the injection and asserts it's rejected, a CI assertion that a specific header is present. This is what turns a decision into a fact about the system, and what catches the regression automatically when someone unknowingly removes the protection two years later.

**Prove it:** Take your top three ranked threats. Assign each a disposition with a one-line justification. For each mitigation, state structural or compensating, the residual risk, and a verifiable check. For any accepted risk, write the decision record: what, why, who owns it, when it's revisited.

---

## Level 8 — Integrating Models into the Lifecycle

**Capability:** Attach threat models to real artifacts (design docs, PRs, tickets, tests, CI), gate the right changes, keep the model living, and review a peer's model well.

**Cluster:** Living artifacts, change-triggered reviews, and connecting findings to tickets/tests/CI.

**Teaching**

Original architectural blueprints, framed and hung in a lobby, are accurate as of the year the building opened and actively misleading for anyone who needs to know what the building actually is today after twelve renovations. Most threat models suffer the same fate — accurate at launch, silently divorced from reality after a dozen feature releases. Compare a smoke detector: wired into the house, tested quarterly, screaming the instant conditions change — not a note on a fridge saying "remember to check for smoke." This rung is about wiring your model into the house rather than framing it for the lobby.

The first integration move is embarrassingly simple and easy to skip: put the threat-decision list **inside** the design doc or PR description, not linked from it. Physical distance between the model and the decision point is a structural guarantee it will be ignored. When an engineer reads the design doc to understand the feature, they read the threat model too; when a reviewer comments, they can comment on both together.

The strongest objection to any integration is the tax argument — mandatory review on every change grinds engineering to a halt. The answer is **gating by change type, not change existence**. A defined, explicit list of changes that move the threat picture and warrant a fresh review: new external input (new endpoint, upload field, webhook receiver); authentication or authorization changes; a new data store; a new integration or third-party dependency; a new trust boundary; any change to how secrets or credentials are handled. Equally important — and the move most teams skip — is writing down what does *not* need review: CSS changes, pure refactors with no behavioral change, dependency bumps that only patch a CVE already in your tracker, documentation changes. The exemption list is what makes the trigger list credible; a gate that admits everything provides no signal, and a gate that visibly exempts the easy things earns the trust to actually be followed for the hard ones.

A **living artifact** carries three explicit revisit triggers: whenever a change-trigger item fires for this system, whenever an accepted risk reaches its scheduled review date, and whenever an incident occurs the model didn't anticipate (which is free information about exactly what the model missed — a missing persona, a missing boundary, a wrong assumption — use it).

Every non-accepted finding needs a **home** — the concrete place it lives so it actually gets acted on. A **ticket with an owner** is how a finding survives past the sprint it was created in. A **test in the suite** is the most durable home for a mitigated threat — a test asserting "unauthenticated requests to /admin return 403" checks that forever, automatically, with every build, and will catch a regression two years from now when someone touches that code without remembering why. A **CI rule** (a SAST pattern, a dependency-scanning policy) is a guardrail rather than a single-instance test — it prevents the *class* of threat from being reintroduced anywhere in the codebase, not just the one place it was found. Accepted risks get the fourth kind of home: the decision record itself, with rationale, owner, and revisit date. A finding without a home will not be fixed — the mapping should be mechanical: after every review, walk every non-accepted finding and confirm its home exists before calling the session complete.

Reviewing a **peer's model** is high-leverage work with its own discipline. Look for five specific failure patterns: the **missed boundary** (a data flow leaves the diagram unmarked — an admin API used by the deploy pipeline, a third-party analytics call); the **ignored persona** (only external anonymous attackers were considered — no malicious authenticated user, no insider, no supply-chain angle); the **fake accept** (a disposition of "accept" with no rationale, owner, or revisit trigger — ask what would have to be true for this to become unacceptable, and if the owner can't answer, it's fake); the **unverifiable mitigation** ("we will validate all input" with no test — ask how you'd know if this stopped being true; "we'd notice in code review" is not a regression guard); and **scope that quietly excludes the hard part** (a scope statement that's technically honest but conveniently avoids the difficult conversation). Produce three to five specific, actionable improvements — additive comments on the existing model, not a wholesale rewrite that discards the original author's context and reasoning.

**Prove it:** Take one earlier model and integrate it: write the change-trigger checklist (what requires a fresh review, what doesn't), attach the threat-decision list to a design doc or PR, convert at least two findings into concrete homes (ticket + owner, test, or CI rule). Then review one threat model that isn't yours and write three specific improvements.

---

## Level 9 — Scaling the Practice Across a Team

**Capability:** Build reusable scaffolding, teach the mindset by example, shift recurring threat classes into defaults, and detect security theater.

**Cluster:** Reusable scaffolding, teaching the mindset, shifting left into defaults, and detecting security theater.

**Teaching**

A professional kitchen at 10 a.m., two hours before service, is doing *mise en place* — "everything in its place." Chicken is broken down uniformly so it cooks predictably; sauces are pre-portioned into squeeze bottles so a line cook plates in thirty seconds instead of hunting for a pan; every station shares one label convention so a new shift can take over without a briefing. The head chef is not inventing a new dish nightly — she's making it possible for seven other people to produce the same quality under pressure, reliably, without her. Doing threat modeling well *yourself* is a personal skill; making a *team* do it consistently is a harder, different one, because the practice dies the instant it feels like a tax people route around.

**Scaffolding** is the set of reusable artifacts that do the cognitive prep work in advance, so review time gets spent on the domain-specific reasoning rather than re-deriving mechanics. A **diagram convention** (one page: what the four elements look like, how boundaries are drawn and labeled, what granularity to use, where diagrams live) means anyone can read anyone else's model without a briefing. A **STRIDE-per-boundary prompt sheet** (one page, six categories, one domain-specific warm-up example each) eliminates blank-page paralysis at the start of every review. A **review template** (one screen, no scrolling: feature, date, participants, a table of Threat / STRIDE category / Disposition / Owner / Due / **Test**) makes the output consistent — the Test column is the most commonly omitted and most important, because a finding without a test is an intention, not a commitment. The **known-threats library** and **accepted-risk library** compound the most value over time: a curated, domain-specific catalog of recurring threats (with STRIDE category, applicable element types, and a pointer to the canonical mitigation) means the tenth payment feature doesn't re-derive the same nine threats from scratch, and prior accepted-risk decisions don't get silently re-litigated feature by feature.

You cannot install the **attacker mindset** — the habit of asking "what can someone make this do that wasn't intended?" — by writing a document about it. You install it by example, over time, through repeated low-stakes practice. The most effective mechanism is the **teaching review**: instead of running the analysis yourself and handing over findings, you play guided questioner. "Walk me through what an attacker could do with this." When something's missed, you ask a question that makes it visible rather than announcing the gap. What kills this is a culture of scold — a review that leaves an engineer feeling grilled gets routed around next time, or produces models pre-optimized to avoid criticism instead of pre-optimized to find real problems. The measure of a good teaching review is whether the engineer leaves with two sharper questions they'll ask by default next time, not how many things you caught that they missed.

The single highest-leverage move at scale is not running more reviews — it's **shifting left**: eliminating the need for a review at all for threat classes that recur constantly. When the same CSRF pattern, the same missing rate limit, the same IDOR structure keeps showing up review after review, the answer is not to re-model it — it's a **secure default** (a CSRF-protection middleware that's on unless explicitly disabled; an ORM that parameterizes queries by default; an authorization framework that denies unless explicitly granted) or a **guardrail** (a linter rule that fails the build on raw SQL interpolation; a CI check flagging endpoints missing auth annotations; a self-service checklist that resolves a well-understood class in five minutes without a security bottleneck). The three-step process: find the class appearing in over half your reviews for a domain, design the structural fix, ship it and update the review template to say "confirm default is active" instead of "re-derive mitigation." Some threats are inherently contextual and can't be defaulted away — the point isn't to eliminate review entirely, but to narrow it to what's genuinely novel, so it stays short, sharp, and consistently happens.

**Security theater** is a distinct failure mode from a bad or incomplete model — it's a model that *looks* complete, took real effort, and changed no real decision and reduced no real risk. It happens when teams are measured on models-produced rather than threats-addressed, when reviews run too late for architectural findings to be actionable, or when no one in the room has authority to change the design. The concrete detection test: for every entry in the threat-to-decision list, ask "what would have been different if this review had not happened?" A finding passes only if (a) a real decision changed, or (b) a risk was consciously accepted with a named owner and rationale. If fewer than half the findings on a given model pass, that model was theater — and the fix is not a better-looking artifact, it's fixing the underlying incentive (timing, authority in the room, or the success metric itself).

The **honest metric** for the whole practice is not models produced or coverage percentage — both incentivize theater. It's *classes of bug prevented* and *decisions changed before code was written*, tracked as a before-and-after over time.

**Prove it:** Build a reusable team kit: a one-page diagram convention, a STRIDE-per-boundary prompt sheet, a feature-review template, and a starter known-threats/accepted-risk library for your domain. Write a half-page on how you'd teach the mindset and shift one recurring threat class left into a secure default. Include one concrete test to detect whether a given threat model is theater.

---

## Level 10 — Threat Modeling as Architecture

**Capability:** Design trust boundaries deliberately, eliminate threat classes by construction, model systems of systems, and state the model's scope with full honesty.

**Cluster:** Designing trust boundaries deliberately, eliminating threat classes by construction, and modeling at system-of-systems scale.

**Teaching**

Picture a medieval castle designed by engineers who understood violence: not a building with security bolted on afterward, but a structure where security *was* the architecture from the first line drawn. One controlled gatehouse, one drawbridge, murder-holes positioned to bear on the single funnel every attacker or friend alike must pass through. Contrast a manor house grown room by room over two centuries — nineteen points of entry, seventeen forgotten, the weakest lock predictably on the coal hatch nobody remembers exists. That is the difference between designing trust boundaries and letting them accumulate.

At the master level, the threat model stops being a review stage that follows the architecture and becomes a **primary input to it**. Retrospective analysis has a ceiling: STRIDE-ing a finished data-flow diagram finds flaws in decisions already made, and some of those decisions — a data store in the wrong trust zone, a service with two callers at two different trust levels — aren't bugs you fix with a line of code; they're structural and require structural changes. The shift is bringing the threat lens to the whiteboard *before* any box appears on the diagram: what's the blast radius if this service is compromised, before you decide which service calls which.

A trust boundary at this level is a **design primitive**, like a function signature — you choose how many to have, where, and what shape. Two governing principles. **Minimization**: every boundary is a place trust can be abused, so between a design that creates three new boundaries and one that creates one, you choose one absent a strong functional reason not to (this doesn't mean zero boundaries — pretending zones of different trust don't exist is its own vulnerability). **Concentration**: a boundary crossed by many independent code paths is unmanageable; a boundary crossed by exactly one path — a **chokepoint** — is where a control naturally lives once, correctly, instead of eleven times with eleven chances to get it wrong. The payoff compounds: concentrating all inbound external input through one ingress with one validation layer means the whole injection threat class now has exactly one point to defend, rather than every place any service happens to read a request field. Your system's security posture becomes as strong as its strongest chokepoint, rather than as weak as its weakest isolated check scattered across services each implementing their own logic.

**Eliminating threat classes by construction** is categorically stronger than mitigating them — a control can be misconfigured or forgotten by an engineer three years from now; a structural property isn't eroded by anyone's ignorance. The master question for any threat class: is there a design choice that makes this impossible *here*, and can we afford it? (Always verify implementation specifics against current authoritative sources — the principle is durable, the tool details are not.) Qualitative illustrations: **server-side request forgery** structurally bounded by an **egress proxy** with an allow-list, so there's no code path capable of reaching an arbitrary destination — the blast radius of the whole class shrinks to whatever the allow-list permits. **Repudiation** structurally addressed by an **append-only log** — if no actor, including admins, can alter or delete audit entries by construction, "I never did that" becomes provably false; a policy saying "don't delete logs" is not a control, structure is. **Token spoofing** made structurally harder by a token format that's cryptographically self-verifying at the chokepoint without a round-trip to a central store, versus one checked by an opaque shared-cache lookup.

Real systems are **systems of systems** — the combined attack surface includes not just each component's internals but the trust relationships between them. If service A trusts B, and B trusts C, a compromise of C may be sufficient to manipulate A. Modeling only each service in isolation finds all the threats living inside boxes and misses everything living in the connective tissue between them. The practical discipline is an explicit **assumption inventory**: for every external system, third-party API, shared queue, or critical dependency, write down what you're trusting it to do and the blast radius if that trust is violated. This includes the software supply chain — which dependencies are critical-path, and what happens if one turns malicious.

When prioritizing across many systems, resist scanner-assigned severity labels — they assess a finding in isolation, divorced from context. **Portfolio prioritization** uses two axes instead: real **exploitability** (given this finding in this actual deployment, how readily can an attacker reach and trigger it?) and **blast radius** (how far does the damage spread if it succeeds?). A critical-severity finding in an unreachable internal tool with a one-record blast radius may matter less than a medium-severity finding in an internet-facing service handling credentials for everyone.

Finally, honesty about limits is the signature of a mature model, not a weakness to hide. Every model has a **scope**: which adversaries, which surfaces, which assumptions, which time horizon. The danger is an implicit, unstated scope that makes a model feel complete while quietly excluding the hard part. A rigorous **scope statement** names adversaries considered and deliberately excluded (and why); surfaces in scope and out (and why, with an owner for revisiting); assumptions taken on faith rather than verified; and a time horizon for when the model should be revisited. A model that says "we did not model the supply chain" is more valuable than one that implies completeness by never specifying what it left out — an invisible gap manages you; a visible, owned gap you can manage.

**Prove it:** For one real system, produce a threat-model-as-architecture memo: name the trust boundaries you'd design in, justify minimizing or relocating at least one, and for two threat classes show the architectural choice that eliminates them by construction. Prioritize residual risks by exploitability × blast radius. Conclude with an explicit scope statement — what adversaries, surfaces, and assumptions you modeled, and what you deliberately left out and why that's acceptable.

---

## Glossary

- **Abuse case** — the inverse of a user story: how an attacker bends a legitimate feature to a malicious end.
- **Accept** — a conscious, written decision that a residual risk is tolerable, with an owner and rationale.
- **Accepted-risk library** — a record of prior accepted-risk decisions reused across similar features.
- **Anchor questions** — the four framing questions: what are we building, what can go wrong, what are we going to do about it, did we do a good enough job.
- **Append-only log** — an immutable record that cannot be altered or deleted, used to make repudiation structurally impossible.
- **Assumption** — a belief the design relies on (e.g., trusting a third-party API's output) that is itself part of the attack surface.
- **Attacker mindset** — the habit of asking what a feature could be made to do that wasn't intended.
- **Attacker persona** — a named adversary defined by motivation, capability, and access.
- **Attacker-controlled** — any data or behavior an adversary can influence, including everything crossing an inbound trust boundary.
- **Attack surface** — the sum of all points where an attacker can interact with or affect a system, including assumptions and dependencies.
- **Availability** — the property violated by Denial of Service.
- **Blast radius** — how far damage from a successful attack spreads.
- **Change trigger** — a kind of change (new input, auth change, new store, new integration, new boundary) warranting a fresh review.
- **CI (continuous integration)** — the automated pipeline where security tests and scans enforce mitigations.
- **Chokepoint** — a deliberately concentrated trust boundary every relevant request must cross, where one control can live.
- **Compensating control** — a control that assumes a threat may occur and limits damage (rate limiting, monitoring), rather than making it impossible.
- **Concrete threat** — a threat phrased as a specific attacker action against a specific element, actionable and rankable.
- **Data flow** — a DFD element: data moving between other elements, drawn as a labeled arrow.
- **Data sensitivity** — how damaging exposure of given data would be.
- **Data store** — a DFD element representing where data rests (database, cache, file, queue).
- **Data-flow diagram (DFD)** — a scoped picture of data movement, built from four element types.
- **Decision record** — a written note: what was decided, why, who owns it, when it's revisited.
- **Defense in depth** — layering structural and compensating controls so a single bypass doesn't equal compromise.
- **Denial of service** — making a system unavailable; violates availability.
- **Dependency** — an external component whose compromise or failure becomes part of the attack surface.
- **Dependency scanning** — automated checking of third-party components for known vulnerabilities.
- **Design doc** — a written feature design to which a threat model is attached.
- **Design phase** — the point before code is written, where decisions are cheapest.
- **Diagram convention** — a shared style for drawing DFDs so models are legible without translation.
- **Disposition** — the chosen response to a threat: mitigate, eliminate, transfer, or accept.
- **Egress proxy** — a single controlled outbound path with an allow-list, making SSRF structurally hard.
- **Elevation of privilege** — gaining capabilities beyond what's permitted; violates authorization.
- **Eliminate** — redesigning so a threat cannot occur at all.
- **Eliminate by construction** — designing so an entire threat class cannot occur, the strongest form of control.
- **Exploitability** — how readily a vulnerability can actually be exploited in practice.
- **External entity** — a DFD element representing a person or system outside your control.
- **False precision** — assigning exact numeric scores to estimates that were never measured.
- **Feature threat review** — a lightweight, time-boxed review producing decisions, not a report.
- **Finding home** — the concrete place a finding lives so it's acted on: a ticket, a test, or a CI rule.
- **Fix-now / fix-later / accept** — the three-way disposition split of a ranked threat list.
- **Gating** — requiring review for changes that move the threat picture, exempting those that don't.
- **Guardrail** — an automated constraint making the unsafe path the hard path.
- **Impact** — a qualitative estimate of harm: blast radius, sensitivity, reversibility, regulatory weight.
- **Information disclosure** — exposing data to those who shouldn't see it; violates confidentiality.
- **Insider threat** — an adversary with legitimate access, often undermodeled.
- **Known-threats library** — a curated catalog of recurring domain threats.
- **Likelihood** — a qualitative estimate of how probable a threat is.
- **Living artifact** — a threat model kept current as the system changes.
- **Misuse case** — a model of deliberate (or accidental) misuse, closely related to abuse case.
- **Mitigate** — adding a control that reduces likelihood or impact without eliminating the threat.
- **Motivation** — what a threat actor wants; one of the three persona axes.
- **Pen test** — an authorized simulated attack; valuable but not a substitute for design-time review.
- **Portfolio prioritization** — ranking residual risks across systems by real exploitability and blast radius.
- **Process** — a DFD element representing your code that does something.
- **Prompt sheet** — a reusable cue list (e.g., STRIDE-per-boundary) breaking blank-page paralysis.
- **Qualitative banding** — rating risk in coarse ordinal levels rather than invented numbers.
- **Regression guard** — a test or check that fails if a fixed issue is reintroduced.
- **Repudiation** — denying you performed an action with no way to prove otherwise; violates non-repudiation.
- **Residual risk** — the risk remaining after a control is applied, implicitly accepted.
- **Retrofitting** — adding security after the system is built, far more expensive than designing it in.
- **Reversibility** — whether harm from an attack can be undone.
- **Review template** — a screen-sized form for capturing a review consistently.
- **Right-sizing** — matching review depth to the risk of the change.
- **Risk** — a threat weighted by likelihood and cost; the unit of prioritization.
- **Risk owner** — the named person accountable for an accepted risk and its revisit.
- **SAST** — automated source-code scanning for security flaws, wired into CI.
- **Scaffolding** — reusable artifacts making a practice cheap and consistent to repeat.
- **Scope (of a model)** — the deliberate limits of what a threat model covers.
- **Scope statement** — an explicit declaration of adversaries, surfaces, assumptions, and time horizon covered and excluded.
- **Secure by design** — building security in as a property of architecture from the start.
- **Secure default** — a configuration where the safe behavior is the out-of-the-box behavior.
- **Secure SDLC** — a development lifecycle with security integrated throughout.
- **Security property** — a guarantee (authentication, integrity, non-repudiation, confidentiality, availability, authorization) whose violation is a STRIDE category.
- **Security theater** — security activity that changes no real decision and reduces no real risk.
- **Self-service** — enabling engineers to run reviews and apply defaults without a security bottleneck.
- **Shift left** — moving security activity earlier in the lifecycle, ideally into defaults.
- **Spoofing** — pretending to be someone or something you're not; violates authentication.
- **STRIDE** — the six-category mnemonic: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
- **STRIDE-per-element** — applying STRIDE to each diagram element in turn, not the system as a whole.
- **Structural control** — a control that makes a threat impossible by construction.
- **Supply-chain attacker** — an adversary who compromises a dependency or build tool to reach you indirectly.
- **System of systems** — an architecture whose combined attack surface includes the trust relationships between components.
- **Tampering** — modifying data or code you shouldn't; violates integrity.
- **Threat** — a potential bad outcome someone could cause, phrased as a concrete attacker action.
- **Threat actor** — a person or group who might attack the system.
- **Threat model** — a structured analysis of what can go wrong and what to do about it, whose real output is decisions.
- **Threat Modeling Manifesto** — the community statement of values and principles, source of the four anchor questions.
- **Threat-to-decision** — the capture format of a lightweight review: each threat with its disposition.
- **Timebox** — a fixed time limit keeping a review fast and forcing prioritization.
- **Transfer** — moving a risk's consequences to a party better positioned to hold them.
- **Trust boundary** — a line marking where data or control crosses from one zone of trust into another.
- **User story** — a statement of a capability from a legitimate user's perspective, inverted into an abuse case.
- **Verifiable control** — a mitigation tied to something testable, with a regression guard.
- **Vulnerability** — a flaw or weakness in a system that could be exploited.
- **Zone of control** — a region of a system under one party's trust or authority.
