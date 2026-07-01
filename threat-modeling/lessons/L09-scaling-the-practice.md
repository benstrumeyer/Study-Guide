# Scaling the Practice Across a Team

> **The practice only survives if it costs less than it earns**: building reusable scaffolding, teaching the attacker mindset by example, shifting recurring controls left into defaults, and knowing the difference between a real model and a tidy diagram that changed nothing.

**Tier:** Expert  ·  **Lesson handle:** A reusable team kit — one-page diagram convention, STRIDE-per-boundary prompt sheet, feature-review template, and a starter known-threats/accepted-risk library — plus a half-page on teaching the mindset, a shift-left plan for one recurring threat class, and a concrete theater-detection test for any model the team produces.

---

## Intuition

Walk into a professional kitchen at 10 a.m., two hours before service. The work that is happening is not cooking. No one is improvising. The cooks are doing *mise en place* — the French phrase for "everything in its place." Chicken is broken down in a uniform cut so it cooks in a predictable time. Sauces are reduced and portioned into squeeze bottles so a line cook can plate in thirty seconds rather than searching for a pan. Every station has the same label convention, so the weekend crew can take over from the weekday crew without a briefing. The head chef is not in the back inventing a new dish every night. She is making it possible for seven other people to produce the same dish, at the same quality, under pressure, reliably.

That is exactly the problem you face when threat modeling at scale. You can be an excellent threat modeler yourself. You can sit in any design meeting and find the three threats that matter. But if the practice only happens when you are in the room, it is not a practice — it is a personal habit. The moment you go on vacation, or move to another team, or get pulled into an incident, the team stops doing threat modeling. Or worse, they do it anyway without you and produce models that are theater: tidy diagrams that consumed hours and changed nothing.

The mise en place insight has two parts. The first is the *prep station* insight: standard artifacts (diagram conventions, STRIDE prompt sheets, review templates, known-threats libraries) make the practice cheap and consistent because they do the cognitive prep work in advance. The second part is the *teaching someone to fish* insight: you do not want a team that needs you to hand them a finding. You want a team that has internalized the attacker mindset well enough that they catch most things themselves, and come to you only at the edges of their capability. Those are different goals and require different interventions.

The mise en place also reveals a trap: you can spend all your time building the kitchen and never cook. A team that has a beautiful template nobody fills out, a known-threats library nobody reads, and a diagram convention so elaborate it takes three hours to follow — that team has done mise en place theater. The standard cuts exist to serve the dish, not to justify the prep. Everything in this lesson is filtered through that constraint: does this artifact make the practice faster and more consistent, or does it just make the team feel like they are doing the practice?

---

## What's actually happening

### Why the practice dies the moment it feels like a tax

A threat modeling practice can survive exactly one thing reliably: perceived value exceeding perceived cost. The moment a review feels like a compliance checkbox — something you do to satisfy the security team before you can ship — engineers start pattern-matching on what a "passing" model looks like, and the model they produce is optimized for that aesthetic rather than for finding real problems. The practice becomes security theater before anyone consciously decides to make it theater.

This happens faster than you expect, and it happens for mundane reasons. A review runs long because there was no time limit and no constraint on what to discuss. A finding gets logged in a document nobody reads and nothing changes. The same CSRF threat is discussed from scratch in eight consecutive payment feature reviews because there is no known-threats library. A diagram takes two hours to draw because the team has no agreed convention, so the engineer spends forty minutes deciding whether to use rectangles or cylinders for databases. In each case, the overhead is real and the output is thin. The rational response — from a busy engineer with a deadline — is to do the minimum that satisfies the gate.

The fix is not to make the gate easier to pass. The fix is to reduce the real overhead (scaffolding) and increase the real output (decisions changed, threats actually addressed). If a feature threat review consistently takes thirty minutes, produces two actionable decisions, and prevents a class of bug the team has actually shipped before, engineers will protect the time for it. If it takes three hours and produces a document that nobody reads, engineers will route around it.

### Scaffolding that makes it cheap and consistent

Scaffolding is the set of reusable artifacts that do the cognitive prep work so the team can focus on the domain-specific reasoning during a review, rather than re-deriving the mechanics each time.

**The diagram convention.** A data-flow diagram that uses a shared notation means anyone on the team can read anyone else's model without a briefing. The convention does not need to be elaborate. One page is the right length. It specifies: what the four element types look like (external entity, process, data store, data flow), how to draw trust boundaries (dashed line, labeled with what changes across it — authentication, authorization level, network zone), what level of granularity is appropriate (one process per service, not one process per function), and where the diagram lives (attached to the design doc, committed to the repo, or linked from the ticket). The point is that "how do I draw this" is a solved question before the review starts, so the thirty minutes gets spent on "what can go wrong" rather than "what shape should I use for a queue."

**The STRIDE-per-boundary prompt sheet.** STRIDE-per-element is the right technique for thorough analysis. But for a time-boxed feature review, the most productive application is STRIDE-per-boundary: for each trust boundary in the diagram, ask all six STRIDE questions about data and control crossing that line. This is a one-page cue card. It lists the six categories with a one-sentence description and one warm-up example from the team's domain. It lives in the repo alongside the diagram convention. Before a review, the engineer prints it or opens it in a second tab. The blank-page paralysis problem disappears because the starting point is always "pick a boundary, ask all six questions."

**The review template.** A screen-sized form that captures a feature threat review consistently. It has exactly what is needed and nothing more: the feature name, the date, who was in the room, a link to the diagram, a table with columns for Threat / STRIDE Category / Disposition / Owner / Due / Test. That last column — Test — is the most important and the most commonly omitted. A finding without a test is an intention, not a commitment. The template fits in a single view in a browser or editor so the engineer does not have to scroll during the review. When it is done, it gets attached to the design doc or committed to the repo. The total writing time should be under fifteen minutes.

**The known-threats library and accepted-risk library.** These are the two most underinvested artifacts in almost every team's security practice, and the ones that compound the most value over time. The known-threats library is a curated, domain-specific catalog of recurring threats. When your team builds payment features, authentication flows, file-upload endpoints, or webhook receivers for the fifth time, the first four reviews produced real threat analysis. That analysis should not be re-derived from scratch on the fifth feature. The library captures each recurring threat in a two-to-four-sentence entry: what the threat is, which STRIDE category it falls under, which element types it typically applies to, and a pointer to the canonical mitigation or the prior decision. It is not a vulnerability database — it is the team's accumulated domain memory, organized so it can be consulted in under five minutes. The accepted-risk library is its complement: a record of prior accepted-risk decisions, with the rationale and the owner, so that when the tenth payment feature inherits the same residual risk that was consciously accepted on the third payment feature, the team knows it was considered and does not re-litigate it from zero. Together these two libraries mean that a mature team can walk into a feature review for a familiar domain, consult the library for ten minutes, and focus the remaining time on what is genuinely new about this feature.

### Teaching the attacker mindset by example

You cannot install the attacker mindset in a team by writing a document about it. You install it by example, in real reviews, over time. This means how you run a review matters as much as whether you run one.

The attacker mindset is the habit of looking at any feature and immediately asking: "What is this not supposed to do? What can someone make it do that was not intended?" A senior engineer with this habit will, in the middle of a design discussion about a webhook receiver, pause and say "what stops someone from pointing this at an internal IP?" — not because they read a playbook about SSRF, but because they have a trained reflex to look for the gap between intended and actual behavior. Building that reflex in a team requires repeated, low-stakes practice where the question "what could go wrong here?" is normalized rather than treated as an interruption.

The most effective teaching mechanism is the *teaching review*. Rather than running a review yourself and handing the team findings, you run a review where the team does the analysis and you play the role of guided questioner. You look at a trust boundary and say "walk me through what an attacker could do with this." When they miss something, you do not announce the finding — you ask a question that makes the finding visible. "What if the caller's identity claim came from a header they set themselves? What would change?" Over time, the team learns not just the specific threats but the shape of the questions that find threats. They start asking those questions without prompting. That is the goal.

What kills teaching reviews is the culture of scold. If a review is an occasion to enumerate all the things the engineer missed, and the engineer leaves feeling embarrassed, they will route around future reviews or produce models pre-optimized to avoid criticism rather than pre-optimized to find problems. The review should leave people sharper and more capable, not more defensive. That requires reframing: the goal is not to catch everything the engineer missed. The goal is to leave the room with two more good questions the engineer will ask next time by default.

### Shifting left — recurring threat classes into defaults

The highest-leverage move in scaling threat modeling is not running more reviews. It is running fewer reviews by eliminating the need for them. When a threat class recurs in review after review — the same CSRF pattern, the same lack of rate limiting, the same insecure direct object reference structure, the same missing output encoding — the right response is not to model it again. The right response is to ask: "Can we fix this threat class once, with a secure default or guardrail, so that most features that touch this area are protected without needing a full review?"

A secure default is a configuration, library, or framework behavior where the safe option is the out-of-the-box option. A CSRF token middleware that is on by default and requires explicit opt-out means engineers do not have to remember to add CSRF protection — they have to actively remove it. An ORM that uses parameterized queries by default means SQL injection is not a threat for features that use the ORM correctly. An authorization framework that denies access unless explicitly granted means that authorization checks are the default path, not the remembered path. These shift an entire threat class from "something threat models find and mitigations address" to "something the stack handles for you."

A guardrail is the complement: an automated or built-in constraint that makes the unsafe path the hard path. A linter rule that fails the build when raw SQL string interpolation is used. A CI check that flags endpoints missing authentication annotations. A self-service checklist (a short form that asks three questions and gives a disposition in under five minutes) that lets engineers handle a well-understood threat class without routing through a security review bottleneck. Guardrails and defaults together implement the shift-left principle in its purest form: security activity moves earlier in the lifecycle, and most features skip the manual review for the classes that are structurally handled.

The process for shifting a class left has three steps. First, identify a recurring class: look at your review history and find the threat that shows up in more than half of reviews for a domain. Second, design the structural fix: what default, library choice, or guardrail would make this threat not apply to features in this domain? Third, ship the fix and update the review template to reflect that this class is now covered structurally — the template notes it as "handled by default, confirm the default is in use" rather than "generate mitigations from scratch."

This process has a ceiling. Some threats are inherently contextual and cannot be addressed by a default — the specific business logic of a feature, the specific data it touches, the specific trust relationships it creates. For those, the manual review remains valuable. The point of shifting recurring classes left is not to eliminate threat modeling; it is to narrow the review to what is genuinely novel, which makes the review shorter, sharper, and more likely to happen consistently.

### Detecting security theater

Security theater is a specific failure mode, distinct from a bad threat model or an incomplete threat model. A bad model is one where the analysis is shallow or the findings are wrong. An incomplete model is one where the scope was too narrow. Theater is something more insidious: it is a model that looks complete, that took real effort to produce, and that changed no real decision and reduced no real risk. The artifact satisfies whatever gate it was meant to satisfy. The risk picture is exactly what it would have been if no model had been run.

Theater happens for several reasons. It happens when the incentive is to produce a model rather than to improve a system — a team measured on "threat models completed" rather than "threats addressed" will produce complete-looking models regardless of their quality. It happens when the review is run after the design is final and the code is nearly done, so any finding that requires architectural change is practically impossible to act on, and the list of findings is thin for that structural reason. It happens when there is no one in the room with the authority or the relationship to change the design — the review produces findings and the findings go into a document that the design team never reads. It happens when the review is conducted by people who are not genuinely trying to break the feature, but are performing the ritual of trying to break the feature.

The concrete theater test is this: after the review, take the threat-to-decision list and ask one question per entry — "What would have been different if we had not run this review?" For each finding, either (a) a decision was changed that would not have been changed otherwise, or (b) a risk was consciously accepted with a named owner and a rationale, which constitutes a decision. If neither is true for a finding, that finding is theater. If most findings are theater, the model is theater. The artifact might look impressive. The diagram might be beautiful. The prose might be thorough. But if no decision changed, no risk reduced, the time was spent on aesthetics rather than security.

The fix for theater is not to produce a better-looking artifact. It is to fix the incentive. When reviews are run early enough that architectural findings are actionable, when the people in the room have the authority to change the design, when the measure of success is "what decisions changed" rather than "was a document filed" — theater becomes expensive to produce, because it requires doing all the work of a real review without getting any of the value.

### The honest metric

The honest metric for a threat modeling practice is not the number of models produced, the number of findings documented, or the coverage rate across features. Those are proxy metrics, and they are the metrics that most naturally incentivize theater. The honest metric is two things: classes of bug prevented (threats that were found in the design phase and fixed before they became vulnerabilities in production) and decisions changed (design choices, control choices, scope choices that were different because of the review). Both of these require tracking over time — a before and after. They require a team that is willing to look honestly at what its reviews actually produce, rather than what its review artifacts look like.

A team that has been doing this practice seriously for a year should be able to point to specific incidents that did not happen, or specific vulnerability classes that are no longer present, or specific architectural patterns that were adopted because the reviews consistently identified a class of risk. If none of those stories exist, the practice is not producing the value it should, and the right response is to diagnose whether the problem is scaffolding (too heavy, not adopted), teaching (mindset not built), defaults (recurring classes not shifted left), theater (incentives misaligned), or bottleneck (practice depends too heavily on one person).

---

## The workflow (copy this)

**Step 1 — Standardize the diagram convention.**
Write a one-page document. Define the four element types (with shapes), how to draw trust boundaries (dashed line, labeled), what level of granularity to use (service-level processes, not function-level), and where diagrams live (design doc attachment, repo path, or ticket link). Post it in the team wiki. Add a pointer to it in the PR template for design-significant changes.

**Step 2 — Build the STRIDE-per-boundary prompt sheet.**
One page. List all six STRIDE categories with a one-sentence description each. Add one warm-up example per category drawn from your team's actual domain (not a generic textbook example). The examples do two things: they make the categories concrete for your domain, and they signal that the team takes domain specificity seriously. Print or pin the sheet where reviews happen.

**Step 3 — Build the review template.**
One screen, no scrolling during a review. Fields: feature name, date, participants, diagram link. Then a table: Threat | STRIDE Category | Disposition | Owner | Due | Test. Add a "revisit items" section for threats deliberately deferred. Add a "library hits" row at the top of the table for threats pulled directly from the known-threats library (so the review record shows what was consulted, not just what was discussed). The template should be in a format the team actually uses (Markdown in a repo, a Notion template, a Google Doc template — whichever has zero friction for the team).

**Step 4 — Seed the known-threats and accepted-risk libraries.**
Go back through the last six to twelve months of design docs, incident reports, or prior review artifacts. Identify threats that appeared in more than one review. Write each as a two-to-four-sentence library entry: name, STRIDE category, element types it applies to, canonical mitigation pointer or prior decision. Aim for twenty to thirty entries for a mature team with a defined domain. Then capture the five to ten accepted-risk decisions that recur — those are the seed of the accepted-risk library. Both libraries live in the repo alongside the diagram convention and prompt sheet.

**Step 5 — Run a teaching review.**
Pick a real feature currently in design. Run the review with the team, but do not lead the analysis — ask questions. When a boundary appears in the diagram, say "walk me through what crosses this boundary and what an attacker could do with it." When a STRIDE category is missed, ask a question that points toward it rather than announcing the gap. At the end, spend five minutes as a group discussing: "What did we find that we would not have found without the prompt sheet? What did we miss that we should add to the library?" The debrief is as important as the review.

**Step 6 — Pick one recurring class and shift it left.**
Look at the last four to eight reviews in a single domain. Identify the threat that appeared in more than half of them. Design a default or guardrail that handles this class structurally: a middleware setting, a library choice, a linter rule, a CI check, a self-service checklist for features in this domain. Ship it. Update the review template to note that this class is covered by the default (confirm-at-review, not re-derive-at-review). Document the shift in the known-threats library entry for that class.

**Step 7 — Audit a recent model for theater.**
Take any model the team produced in the last ninety days. Go through the threat-to-decision list entry by entry. For each finding, ask: "What decision would have been different if this review had not happened?" Tally how many entries can answer that question. If fewer than half can, the review produced theater. Identify the structural reason (too late in the design cycle? wrong people in the room? findings not tracked to tickets or tests? incentive mismatch?) and fix that one thing before the next review cycle.

---

## Produce the artifact

The team kit lives in the repo (or wherever the team's design docs live) at a path like `security/threat-modeling/`. It has four files. Below is a condensed template for each, plus the theater-detection test.

```
## threat-modeling/diagram-convention.md  (one page)

# Diagram Convention

**Elements**
- External entity: rectangle with double border. Label: actor name or external system name.
- Process:         circle or rounded rectangle. Label: service or component name.
- Data store:      two horizontal lines (open rectangle bottom). Label: store name (db, cache, queue, file).
- Data flow:       directed arrow. Label: protocol and payload type (e.g., HTTPS / JSON JWT).

**Trust boundaries**
- Drawn as: dashed closed shape, labeled with what changes across it.
- Label examples: "Internet → authenticated user", "App tier → database tier",
  "Our service → third-party API".

**Granularity**
- One process per deployable service or major component. Not one per function.
- One data store per distinct persistence layer. Not one per table.
- Draw at the level where a threat can be meaningfully assigned an owner.

**Where diagrams live**
- Attached to the design doc (link in the PR description).
- Committed to `security/threat-modeling/diagrams/<feature>.md` for long-lived features.

---

## threat-modeling/stride-prompt-sheet.md  (one page)

# STRIDE-per-Boundary Prompt Sheet

For each trust boundary in the diagram, ask all six questions about data and control crossing that line.

| Category              | Question to ask                                               | Domain example                                      |
|-----------------------|---------------------------------------------------------------|-----------------------------------------------------|
| Spoofing              | Can an attacker impersonate a legitimate sender?              | Can a caller forge the user ID in our internal RPC header? |
| Tampering             | Can an attacker modify data in transit or at rest?            | Can a client alter the amount field in a payment request? |
| Repudiation           | Can an actor deny performing an action?                       | Can a user deny initiating a withdrawal if logs are mutable? |
| Information disclosure| Can an attacker read data they should not see?                | Does an error response include a stack trace with DB schema? |
| Denial of service     | Can an attacker exhaust a resource?                          | Can an unauthenticated caller flood the webhook endpoint? |
| Elevation of privilege| Can an attacker gain capabilities beyond their role?          | Can a free-tier user reach a paid-tier API path? |

---

## threat-modeling/review-template.md  (one screen)

# Feature Threat Review

**Feature:** ___________  **Date:** ___________  **Participants:** ___________  **Diagram:** [link]

### Library hits (consulted before generating new threats)
| Library threat                  | Applies here? | Decision |
|---------------------------------|---------------|----------|
| [paste known-threat name]       | yes / no      |          |

### Threats

| Threat (attacker action + target element)  | STRIDE | Disposition       | Owner | Due  | Test |
|--------------------------------------------|--------|-------------------|-------|------|------|
|                                            |        | Mitigate/Accept/  |       |      |      |
|                                            |        | Transfer/Eliminate|       |      |      |

### Revisit items
| Deferred threat                | Reason deferred  | Revisit trigger  |
|--------------------------------|------------------|------------------|
|                                |                  |                  |

---

## threat-modeling/known-threats-library.md  (grows over time)

# Known-Threats Library

Each entry: name, STRIDE category, element types, mitigation pointer or prior decision.

**CSRF on state-changing endpoints**
Category: Spoofing / Tampering. Applies to: process elements accepting requests from browser clients.
Mitigation: SameSite cookie attribute + CSRF token middleware (see `auth/csrf-config.md`).
Status: Handled by default — confirm middleware is active and explicit opt-out is absent.

**Insecure direct object reference on resource IDs**
Category: Elevation of privilege. Applies to: processes that accept resource IDs from external entities.
Mitigation: authorization check on every resource read/write using ownership table lookup, not just ID validity.
Review trigger: any endpoint that accepts a resource ID from an authenticated but not necessarily authorized caller.

**Missing rate limit on unauthenticated endpoints**
Category: Denial of service. Applies to: processes reachable from the internet without authentication.
Mitigation: rate limiter middleware at the API gateway layer (see `infra/rate-limiting.md`).
Status: Handled by default for all paths behind the gateway — confirm for any path that bypasses gateway.

[... add entries from your review history ...]

---

## threat-modeling/accepted-risk-library.md  (grows over time)

# Accepted-Risk Library

Each entry: threat, rationale, owner, revisit trigger.

**Accepted: Timing side-channel on login endpoint**
Rationale: Constant-time comparison is in place for password hashes. Sub-millisecond jitter from network
variability makes timing attacks impractical without co-location. Accepted at current threat actor capability level.
Owner: [name]. Revisit: if attacker profile changes to include network co-location capability.

[... add entries from prior reviews ...]

---

## Theater-Detection Test

After any review, apply this test to each entry in the threat-to-decision table:

  "What decision would have been different if this review had not happened?"

For a finding to pass:
  (a) A design or implementation decision changed as a result, OR
  (b) A risk was consciously accepted with a named owner and a recorded rationale.

If neither (a) nor (b) is true: the finding is theater.
Count the ratio. If fewer than half of findings pass: the model is theater.
Identify and fix the structural cause before the next review cycle.
```

---

## Pitfalls

**Pitfall 1: Scaffolding nobody adopts because it's too heavy.**
The tell: the diagram convention runs four pages; the review template has twelve sections; the STRIDE prompt sheet includes a three-paragraph background on each category. Engineers look at the kit and immediately feel that using it correctly will take longer than the feature itself.
Fix: cut each artifact to the minimum that works. One page for the convention. One screen for the template. If an engineer can read the prompt sheet in ninety seconds, they will. If it takes fifteen minutes to understand, they will skip it. Build the lightest version that produces a meaningful improvement over blank paper, ship it, and add complexity only when a specific gap appears in reviews.

**Pitfall 2: Reviews that shame engineers and get abandoned.**
The tell: the security person runs the review and announces findings one by one. The engineer is quiet. After the meeting they describe it to a colleague as "getting grilled." They find reasons to skip the next one.
Fix: run teaching reviews where the engineer does the analysis and you guide with questions. Make the debrief forward-looking ("what question would we want to ask next time?") rather than backward-looking ("here is what you missed"). The measure of a good review is whether the engineer is more capable afterward, not whether you found more threats than they did.

**Pitfall 3: Measuring models produced instead of decisions changed.**
The tell: the team tracks a dashboard of "threat models completed this quarter." Everyone makes sure their feature has a completed model. The models are thin, the findings are generic, the decisions section is blank.
Fix: change the metric. The question you ask after every review cycle is: "What decisions changed because of a review this quarter?" Track that. A team that produced three models and changed six real decisions is doing better than a team that produced thirty models and changed two.

**Pitfall 4: Never shifting recurring classes into defaults.**
The tell: the same two threats appear in every review for the domain. The team knows them by heart. They are dutifully re-derived and re-mitigated every time.
Fix: the moment a threat appears in the majority of reviews for a domain, treat it as an engineering debt item, not a security review item. Design the default or guardrail, ship it, and retire the threat from the review template's active analysis section into a "verify default is active" row.

**Pitfall 5: Tolerating theater because the diagram looks done.**
The tell: the design doc has a polished diagram with color-coded trust boundaries. The threat-to-decision table has seven findings. None of the findings has an owner, a due date, or a test. The design shipped unchanged from what it was before the review.
Fix: apply the theater-detection test explicitly at the end of every review. Ask "what changed?" out loud in the room. If the answer is "nothing yet, but we documented the risks," decide immediately whether that is a conscious acceptance (record it as such, with an owner) or a finding that needs to become a ticket with a due date and a test. Documentation without decision is theater.

**Pitfall 6: Making yourself the bottleneck instead of enabling self-service.**
The tell: engineers know a security review is required, and they schedule it by getting your calendar time. If you are unavailable for two weeks, nothing gets reviewed. The practice does not function without you physically present.
Fix: the goal is self-service at the common case. The kit (diagram convention, prompt sheet, template, library) should be complete enough that a senior engineer can run a review for a familiar domain without you in the room. Reserve your direct involvement for novel threat classes, architectural pivots, and edge cases the library does not cover. If you are the bottleneck, the practice is not a team practice — it is a personal service you provide.

---

## Terms used

- **Scaffolding** — reusable artifacts (diagram conventions, prompt sheets, templates, libraries) that make a practice cheap and consistent to repeat, by doing the cognitive prep work in advance.
- **Diagram convention** — an agreed, shared style for drawing DFDs so everyone's models are legible and comparable without a briefing.
- **Prompt sheet** — a reusable cue list (such as STRIDE-per-boundary) that breaks blank-page paralysis during reviews by giving a structured starting point.
- **Review template** — a screen-sized form for capturing a feature threat review consistently, including a Test column so every finding has a regression guard, not just an intention.
- **Known-threats library** — a curated, domain-specific catalog of recurring threats so similar features need not re-derive them from scratch.
- **Accepted-risk library** — a record of prior accepted-risk decisions with rationale and owner, reused across similar features to avoid re-litigating consciously held positions.
- **Shift left** — moving security activity and controls earlier in the lifecycle, ideally into defaults so most features do not require a full manual review for well-understood threat classes.
- **Secure default** — a configuration or library where the safe behavior is the out-of-the-box behavior, removing a class of threat from most features that use the stack correctly.
- **Guardrail** — an automated or built-in constraint that makes the unsafe path the hard path (a linter rule, a CI check, a mandatory annotation), complementing secure defaults.
- **Security theater** — security activity that produces reassurance and artifacts but changes no real decision and reduces no real risk; detectable by asking "what would have been different without this review?"
- **Attacker mindset** — the habit of looking at any feature and asking what someone could make it do that was not intended; installed by repeated practice in teaching reviews, not by reading documents.
- **Self-service** — enabling engineers to run lightweight reviews and apply defaults themselves rather than routing through a security bottleneck; the goal of a scaled practice.
- **STRIDE** — the six-category mnemonic (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) used as the prompt structure for each boundary in a review.
- **Trust boundary** — the line marking where data or control crosses from one zone of trust into another; the unit of analysis in STRIDE-per-boundary reviews.
- **Disposition** — the chosen response to a ranked threat: mitigate, eliminate, transfer, or accept; every finding must have one.
- **Decision record** — a written note capturing what was decided about a risk, why, who owns it, and when it gets revisited; the real output of a review.
- **Verifiable control** — a mitigation tied to something testable so it has a regression guard rather than living as an intention.
- **Feature threat review** — a lightweight, time-boxed threat-modeling session run on a single feature as part of normal design work, producing decisions rather than a report.
- **Risk owner** — the named person accountable for an accepted risk and its revisit trigger.

---

## Going deeper

**Read:**
- The Threat Modeling Manifesto (threatmodelingmanifesto.org) — the values and principles framing the practice; its section on anti-patterns is a direct account of how theater forms.
- Adam Shostack's *Threat Modeling: Designing for Security* — Part III covers organizational adoption; the specific chapters on teaching and scaling are worth reading at this rung.
- Efforts by teams at large organizations on "scaling threat modeling" or "threat modeling at scale" — these case studies consistently surface the scaffolding-theater-bottleneck triad identified in this lesson, and their solutions converge on the same kit structure.

**Practice:**
- Build the four-file kit for your own team's domain. Start with the known-threats library: go back through the last six months of incidents, review notes, or design docs and extract the twenty recurring threats. The library becomes immediately useful the first time a new feature review pulls from it.
- Run one teaching review this sprint. Before the review, tell the team that you will not announce findings — you will ask questions. Debrief afterward on what questions were the most useful.
- Pick the one threat that appears in the most reviews for your domain and scope out the default or guardrail that would eliminate it. Write the one-paragraph technical spec for that default, even if you do not ship it immediately.
- Apply the theater-detection test to a review you ran in the last ninety days. Be honest about the ratio.

**Bridge to Rung 10:**
Everything in this lesson is about making the practice sustainable and consistent across a team. Rung 10 asks a harder question: what if the right answer is not to model a threat better, but to design the architecture so that entire threat classes cannot exist? At the architecture level, the shift-left principle reaches its logical conclusion — instead of shifting controls earlier in the development cycle, you shift them into the structure of the system itself. A system with a single authenticated egress proxy cannot have most SSRF variants by construction. A system built on append-only logs cannot have most repudiation variants by construction. Rung 10 is about designing those properties in deliberately, at the trust-boundary level, across systems of systems — and about knowing when a threat model has done everything it can do, and the right next move is an architectural redesign.
