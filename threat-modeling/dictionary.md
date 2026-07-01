# Threat Modeling as a Practice — Designing Security In — Dictionary

Every term used across all ten lessons, defined in plain English and listed roughly alphabetically.

---

- **Abuse case**: The inverse of a user story — a description of how an attacker bends a legitimate feature to a malicious end. Writing abuse cases forces you to ask what a feature does in adversarial hands, not just in cooperative ones.

- **Accept**: A conscious decision that a residual risk is tolerable, recorded with an owner and rationale rather than silently ignored. Accepting a risk is a legitimate outcome; failing to notice it is not.

- **Accepted-risk library**: A record of prior accepted-risk decisions that can be reused across similar features, so teams do not re-argue the same ground repeatedly.

- **Anchor questions**: The four questions that frame the practice — what are we building, what can go wrong, what are we going to do about it, did we do a good enough job — associated with the Threat Modeling Manifesto. They are a complete loop from context through discovery to decision to verification.

- **Append-only log**: An immutable record that, once written, cannot be altered back-dated or deleted, used to make repudiation structurally impossible. If every significant action is appended and never modified, denying that an action occurred becomes provably false.

- **Assumption**: A belief the design relies on — such as trusting a third-party API to return well-formed data — that is itself part of the attack surface. Unexamined assumptions are among the most common sources of architectural surprises.

- **Attacker mindset**: The habit of looking at any feature and asking what someone could make it do that was not intended. Developing this habit is the core cognitive shift the practice demands.

- **Attacker persona**: A named, characterized adversary used to scope and reason about realistic threats, defined by motivation, capability, and access. Personas prevent the common mistake of imagining only a generic "hacker."

- **Attacker-controlled**: Any data or behavior an adversary can influence, including everything that crosses an inbound trust boundary regardless of UI constraints. A carefully built UI does not make attacker-controlled data safe.

- **Attack surface**: The sum of all points where an attacker can interact with or affect a system, including inputs, API endpoints, dependencies, and the assumptions baked into the design. Reducing attack surface is one of the most reliable security improvements available.

- **Availability**: The guarantee that a system or resource is accessible to legitimate users when needed; the property whose violation corresponds to Denial of service in STRIDE.

- **Blast radius**: How far the damage from a successful attack spreads — one record versus an entire dataset, one service versus the whole system. Blast radius is a key input to impact estimation.

- **Change trigger**: A kind of change — new external input, auth change, new data store, new integration, new trust boundary — that warrants a fresh threat review. Triggers let teams gate reviews on what actually moves the threat picture rather than reviewing every commit.

- **CI (continuous integration)**: The automated build-and-check pipeline where security tests and scans can enforce mitigations and act as regression guards. CI is the natural home for SAST, dependency scanning, and exploit tests.

- **Chokepoint**: A deliberately concentrated trust boundary every relevant request must cross, where a single control can be placed — one authorization layer, one egress point. Chokepoints allow defense in depth without duplicating the same control in dozens of places.

- **Compensating control**: A control that assumes a threat may occur and limits its damage rather than making it impossible — for example, rate limiting or monitoring. Compensating controls are valuable but weaker than structural ones because they can be bypassed or misconfigured.

- **Concrete threat**: A threat phrased as a specific attacker action against a specific element, so it can be ranked and mitigated, as opposed to a vague worry. "An unauthenticated caller can replay a signed request token after the user logs out" is concrete; "authentication issues" is not.

- **Data flow**: A DFD element representing data moving between other elements, drawn as an arrow. Every arrow is a candidate for threats around what is carried, who authorized it, and whether it can be observed or modified in transit.

- **Data sensitivity**: How damaging the exposure of given data would be, ranging from public metadata to credentials or personal data to regulated health or financial records. Sensitivity is a key input to impact estimation.

- **Data store**: A DFD element representing where data rests — a database, cache, file, queue, or session store. Data stores are common targets for information disclosure and tampering threats.

- **Data-flow diagram (DFD)**: A simple picture of how data moves through a system, built from four element types — external entity, process, data store, data flow — used as the shared notation of threat modeling. A DFD does not need to be precise engineering art; it needs to be accurate enough that threats found on it trace to real code.

- **Decision record**: A written note capturing a risk decision — what was decided, why, who owns it, and when it gets revisited. Decision records transform threat modeling from a review that fades from memory into a durable audit trail.

- **Defense in depth**: Layering controls so that a single bypass does not equal compromise, with structural controls at the core and compensating ones around them. Defense in depth is not the same as adding redundant controls of the same kind; each layer should address a different failure mode.

- **Denial of service**: Making a system or resource unavailable to legitimate users; violates availability. DoS threats span from bandwidth exhaustion to algorithmic complexity attacks that consume CPU without network floods.

- **Dependency**: An external component or service the system relies on, whose compromise or failure becomes part of the system's attack surface. Every dependency is an implicit trust assumption.

- **Dependency scanning**: Automated checking of third-party components for known vulnerabilities, run in CI. It is the primary guardrail against supply-chain attackers reaching your users through a compromised library.

- **Design doc**: A written feature design to which a lightweight threat model is attached so threats sit next to what they govern. Co-locating the model with the design keeps both alive and mutually honest.

- **Design phase**: The point in development, before code is written, where threat-model decisions are cheapest to act on. Findings at design phase cost an afternoon; the same findings found in production cost weeks or quarters.

- **Diagram convention**: An agreed, shared style for drawing DFDs so everyone's models are legible and comparable without translation effort. Conventions are the cheapest form of scaffolding.

- **Disposition**: The chosen response to a ranked threat — mitigate, eliminate, transfer, or accept. Every threat that reaches a decision stage needs an explicit disposition; leaving one blank is an implicit accept without rationale.

- **Egress proxy**: A single controlled outbound path that allow-lists destinations, used to make server-side request forgery structurally impossible. If code cannot reach arbitrary external hosts, SSRF attacks have nowhere to send the data.

- **Elevation of privilege**: Gaining capabilities or access beyond what you are permitted; violates authorization. It is both a category of threat on its own and often the final step in multi-stage attacks that begin with other STRIDE categories.

- **Eliminate**: To redesign so a threat cannot occur at all, generally preferred over mitigation when it is affordable. Elimination is a structural change; a class of attack disappears rather than being resisted.

- **Eliminate by construction**: Designing a system so an entire threat class cannot occur — parameterized queries that make SQL injection impossible, an append-only log that makes repudiation impossible. Elimination by construction is the highest form of security control.

- **Exploitability**: How readily a vulnerability can actually be exploited in practice, considering required skill, available tooling, and degree of access needed. High-severity theoretical vulnerabilities with low exploitability should rank below medium-severity but trivially exploitable ones.

- **External entity**: A DFD element representing a person or system outside your control — a user's browser, a third-party API, a partner service. External entities are not trusted, and every arrow from them into a trust boundary is a candidate attack path.

- **False precision**: Assigning exact numeric scores to estimates that were never measured, implying more rigor than exists. A CVSS score carried to two decimal places from qualitative inputs is false precision; a three-band rating (high/medium/low) is honest.

- **Feature threat review**: A lightweight, time-boxed threat-modeling session run on a single feature as part of normal design work, producing decisions rather than a report. It is the format most teams can actually sustain at scale.

- **Finding home**: The concrete place a threat-model finding lives so it is acted on — a ticket with an owner, a test, or a CI rule. A finding without a home is a finding that will not be fixed.

- **Fix-now / fix-later / accept**: The three-way disposition of a ranked threat list deciding what to address immediately, defer to a later sprint, or consciously tolerate. The split forces explicit prioritization rather than vague intentions.

- **Gating**: Requiring a threat review for changes that move the threat picture while explicitly exempting those that do not. Gating prevents both rubber-stamping everything and reviewing everything, striking a sustainable balance.

- **Guardrail**: An automated or built-in constraint that makes the unsafe path the hard path — a library that escapes output by default, a linter rule that flags raw SQL string concatenation. Guardrails work at scale because they do not require each engineer to remember.

- **Impact**: A qualitative estimate of how much harm a threat would cause, considering blast radius, data sensitivity, reversibility, and regulatory weight. Impact combined with likelihood produces a risk ranking.

- **Information disclosure**: Exposing data to parties who should not see it; violates confidentiality. It ranges from verbose error messages leaking stack traces to credential exposure in logs.

- **Insider threat**: An adversary with legitimate access — a malicious or careless employee, a contractor, a compromised service account — who causes a large share of real-world damage and is often under-modeled because teams focus on external attackers.

- **Known-threats library**: A curated, domain-specific catalog of recurring threats so similar features do not have to re-derive them from first principles each time. A library accelerates reviews and improves consistency.

- **Likelihood**: A qualitative estimate of how probable a threat is, considering exposure, required attacker skill, and whether the attack is already automated or tooled. Likelihood combined with impact produces a risk ranking.

- **Living artifact**: A threat model kept up to date as the system changes, rather than a one-off document filed at launch and never opened again. A stale model is worse than no model because it gives false confidence.

- **Misuse case**: A model of how a system can be deliberately misused; closely related to an abuse case and sometimes used interchangeably, though misuse cases can include non-adversarial accidental misuse as well.

- **Mitigate**: To add a control that reduces a threat's likelihood or impact without eliminating the threat entirely. Mitigation is often the only practical response for threats that cannot be eliminated by redesign.

- **Motivation**: What a threat actor wants — money, data, disruption, curiosity, ideology — one of the three axes used to characterize an attacker persona. Motivation shapes which assets are targets and how persistent the attacker will be.

- **Pen test (penetration test)**: An authorized simulated attack intended to find exploitable flaws; valuable but, when done only late in a lifecycle, finds problems when they are most expensive to fix and misses architectural issues that only a design-phase review can catch.

- **Portfolio prioritization**: Ranking residual risks across many systems or features by real exploitability and blast radius rather than by tool-assigned severity labels. At scale, portfolio prioritization is what prevents teams from drowning in scanner output.

- **Process**: A DFD element representing your code that does something — a service, a function, a background job. Processes transform data and are the elements most often subject to tampering and elevation-of-privilege threats.

- **Prompt sheet**: A reusable cue list — such as STRIDE-per-boundary applied to each arrow crossing a trust boundary — that breaks blank-page paralysis during a review session. A good prompt sheet fits on one screen and can be used by a developer without a security background.

- **Qualitative banding**: Rating risk in coarse ordinal levels — high, medium, low — rather than invented precise numbers. Coarse bands are honest about the limits of estimation and are faster to produce and easier to act on.

- **Regression guard**: A test or check that fails if a previously fixed issue is reintroduced, turning a one-time fix into a permanent constraint. Without a regression guard, a mitigation lives only as a comment or memory.

- **Repudiation**: Denying you performed an action with no reliable way to prove otherwise; violates non-repudiation. Repudiation threats matter wherever accountability is important — financial transactions, administrative actions, compliance-sensitive operations.

- **Residual risk**: The risk that remains after a control is applied, which is implicitly being accepted whether or not it is explicitly acknowledged. Every mitigated threat has residual risk; the question is whether that level is tolerable.

- **Retrofitting**: Adding security to a system after it is built, which is far more expensive and often structurally impossible compared to designing it in. Retrofitting is the outcome threat modeling is designed to prevent.

- **Reversibility**: Whether the harm from a successful attack can be undone — leaked credentials cannot be un-leaked; a deleted-then-restored record may be recoverable. Lower reversibility increases impact.

- **Review template**: A screen-sized form for capturing a feature threat review consistently — a few fields for scope, a table for threats and dispositions. Templates lower the barrier for engineers who do not run reviews regularly.

- **Right-sizing**: Matching the depth of a review to the risk of the change — heavy scrutiny for a new external input or auth redesign, a glance for a trivial internal refactor. Right-sizing is what makes the practice sustainable.

- **Risk**: A threat weighted by how likely it is and how much it would cost if it materialized; informally likelihood times impact. Risk is the unit of prioritization — threats are the raw material, risk is what gets ranked.

- **Risk owner**: The named person accountable for an accepted risk and its revisit schedule. Without a named owner, accepted risks evaporate from organizational memory.

- **SAST (static application security testing)**: Automated source-code scanning for security flaws, wired into CI as a guardrail. SAST catches a useful subset of implementation-level issues but cannot find architectural threats.

- **Scaffolding**: Reusable artifacts — diagram conventions, prompt sheets, templates, libraries — that make a practice cheap and consistent to repeat across a team. Good scaffolding is the difference between a practice that lives and one that dies after the person who cared leaves.

- **Scope (of a model)**: The deliberate limits of what a threat model covers — which feature, which adversaries, which surfaces, which time horizon. A model is only as good as its scope and its honesty about what is out of scope.

- **Scope statement**: An explicit declaration of which adversaries, surfaces, assumptions, and time horizon a threat model covered and what it deliberately left out. A scope statement makes gaps visible rather than hiding them.

- **Secure by design**: Building security in as a property of the architecture from the start rather than adding it later as a layer or an afterthought. Secure by design is the outcome the whole practice aims at.

- **Secure default**: A configuration or library where the safe behavior is the out-of-the-box behavior, removing a class of threat from most features without requiring any engineer to remember to apply it.

- **Secure SDLC**: A software development lifecycle with security activities — including threat modeling — integrated throughout, rather than bolted on at the end or left to a separate team.

- **Security property**: A desirable guarantee whose violation corresponds to a STRIDE category — authentication (spoofing), integrity (tampering), non-repudiation (repudiation), confidentiality (information disclosure), availability (denial of service), authorization (elevation of privilege).

- **Security theater**: Security activity that produces reassurance and artifacts but changes no real decision and reduces no real risk. A threat model run to generate a document for a compliance checkbox without influencing any design decision is security theater.

- **Self-service**: Enabling engineers to run lightweight reviews and apply secure defaults themselves rather than routing every question through a security bottleneck. Self-service is how a small security team achieves leverage across a large engineering organization.

- **Shift left**: Moving security activity and controls earlier in the lifecycle — ideally into defaults and scaffolding — so most work is handled before code is written rather than discovered in production.

- **Spoofing**: Pretending to be a user, system, or component you are not; violates authentication. Spoofing is often the first step in a multi-stage attack, enabling subsequent tampering or privilege escalation.

- **STRIDE**: A mnemonic prompt set of six threat categories — Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege — developed at Microsoft to generate threats systematically. STRIDE works best when applied per element rather than to a vague system as a whole.

- **STRIDE-per-element**: The technique of applying the STRIDE categories to each element of a DFD in turn, generating candidate threats for that element before moving to the next. It turns a potentially overwhelming exercise into a mechanical, completable checklist.

- **Structural control**: A control that makes a threat impossible by construction — parameterized queries for SQL injection, TLS for in-transit eavesdropping, an append-only store for repudiation. Structural controls are preferred because they have no configuration surface to misconfigure.

- **Supply-chain attacker**: An adversary who compromises a dependency, build tool, or upstream component to reach you indirectly, without ever touching your codebase. Supply-chain attacks have grown more common as open-source dependency trees have become deeper.

- **System of systems**: An architecture of interacting components and services whose combined attack surface includes the assumptions and trust relationships between them, not just the internals of each part. Modeling a system of systems requires explicit scope statements about which boundaries are in view.

- **Tampering**: Modifying data or code you should not be able to; violates integrity. Tampering threats apply to data in transit, data at rest, configuration, and code itself.

- **Threat**: A potential bad outcome someone could cause, often by exploiting a vulnerability; phrased best as a concrete attacker action against a specific element. A threat without a concrete phrasing cannot be meaningfully ranked or mitigated.

- **Threat actor**: A person or group who might attack the system — an external criminal, a nation state, a disgruntled employee, a curious teenager. Naming threat actors prevents the mistake of designing only against the most sophisticated adversary.

- **Threat model**: A structured analysis of what can go wrong with a system and what to do about it, produced before or alongside building rather than after. Its real output is decisions — about design, about controls, about what to accept — not a document.

- **Threat Modeling Manifesto**: A community statement of values and principles for the practice, and the source most commonly cited for the four anchor questions. It emphasizes that the goal is better decisions, not better artifacts.

- **Threat-to-decision**: The capture format of a lightweight review, recording each identified threat alongside the disposition chosen for it. A threat without a decision attached is a gap waiting to be forgotten.

- **Timebox**: A fixed time limit — such as 30 minutes — that keeps a review fast and forces prioritization. A timebox makes the practice sustainable by bounding the cost per feature.

- **Transfer**: To move a risk to a party better positioned to hold it — a managed provider, an insurer, a compliance framework. Transfer is legitimate when the receiving party genuinely absorbs the risk, not as a paper exercise.

- **Trust boundary**: A line marking where data or control crosses from one zone of trust into another — from the internet into your API, from a user session into an admin function. Nearly every interesting threat lives at a trust boundary, and nearly every control belongs there.

- **User story**: A statement of a capability from a legitimate user's perspective — "as a user, I can reset my password." User stories are inverted into abuse cases to generate threats from an adversarial perspective.

- **Verifiable control**: A mitigation tied to something testable — an exploit test that now flips to passing, a CI assertion — rather than living as an intention or a comment. Verifiable controls have regression guards; intentions do not.

- **Vulnerability**: A flaw or weakness in a system that could be exploited. A vulnerability is the precondition; a threat is what happens when an attacker finds it and acts on it.

- **Zone of control**: A region of a system under one party's trust or authority, separated from other zones by trust boundaries. What is inside your zone is trusted; what crosses a boundary into it must be treated as potentially attacker-controlled.
