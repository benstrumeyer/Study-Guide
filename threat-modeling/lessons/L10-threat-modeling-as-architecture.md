# Threat Modeling as Architecture

> **The model is the blueprint, not the inspection report**: at the master level, you do not threat-model the architecture after it is drawn — you draw the architecture by threat-modeling first.

**Tier:** Master  ·  **Lesson handle:** A threat-model-as-architecture memo for one real system: trust boundaries designed in (with at least one minimized or relocated and justified), two threat classes eliminated by construction, residual risks prioritized by exploitability × blast radius, and an explicit scope statement of what was modeled and what was deliberately left out and why.

---

## Intuition

Picture a medieval castle — not the romantic Hollywood kind, but a working military machine designed by engineers who understood violence. The architects did not build the castle first and then add security afterward. The security *was* the architecture. Every decision — where to put the gatehouse, how wide to make the drawbridge, where to cut the murder-holes in the passage ceiling, how high to build the curtain wall, where to dig the moat — was a security decision dressed up as a building decision. The castle had exactly one controlled entry point. All traffic, friend and foe alike, had to pass through that single chokepoint. The garrison could concentrate its force there. Every defensive resource — archers, boiling oil, a portcullis, a drawbridge — was positioned to bear on that single funnel. You could not sneak in through a side window, because the side windows did not exist yet until the castle had already choked the threat.

Contrast that with a large manor house that grew room by room over two centuries. Each owner added a wing, a door, a servant's entrance, a coal hatch, a back garden gate. By the time the final owner arrived, the house had nineteen points of entry. The owner — sensibly alarmed — added a lock to each one. There were nineteen locks of varying quality, seventeen of which the owner could not remember existed. The weakest lock, predictably, was on the coal hatch. The house had not been designed; it had accumulated. Security had been bolted on, room by room, lock by lock, long after the floor plan made the problem structurally inevitable.

Now think about a bank vault inside a retail branch. The branch has doors that the public walks through. But the vault exists in its own layer of trust. To reach the vault you must pass through the public area, through a staff-only door, through another keyed door, through a time-lock door, and finally through the vault mechanism itself. Each layer narrows who can be present. The designers did not add locks to an existing room; they designed the concentric structure so that each layer was itself a chokepoint. Compromising the outer layer — propping open the public entrance — does not compromise the vault, because the vault's protection does not depend on the outer layer's integrity. The architectural decision about where to put walls and doors was the security decision. Every other control (cameras, alarms, guards) is a compensating layer around an already strong structural spine.

That is what it means to threat-model as architecture. The threat model is not a checklist you run over a finished design. It is the lens through which you make design decisions in the first place — where to put the boundaries, how many to have, what shape to give each one, and which threats to make structurally impossible rather than merely guarded against.

---

## What's actually happening

### Threat model as a primary input to architecture, not a review stage after it

Everything in the earlier rungs of this ladder prepared you to do one thing well: look at a system and find what can go wrong. That is genuinely valuable. But there is a ceiling to what retrospective analysis can achieve. When you receive a finished architecture and run STRIDE over its data-flow diagram, you are finding flaws in decisions that were already made. Some of those decisions are cheap to reverse. Many are not. A data store that sits in the wrong trust zone, a service that has two callers from two different trust levels, a queue that is accessible from both an internal worker and an external endpoint — these are not bugs you fix with a line of code. They are structural decisions that require structural changes: moving services, rewriting interfaces, redesigning the communication topology.

The architectural shift is this: you bring the threat-modeling lens to the whiteboard session, not to the code review afterward. Before any box appears on the diagram, you ask the trust-boundary questions. Before you decide which service calls which other service, you ask what the blast radius is if one of them is compromised. Before you choose a communication mechanism, you ask whether it introduces a threat class you could have avoided. The threat model stops being an output — a document produced from the architecture — and becomes an input — a constraint that shapes the architecture as it forms.

This requires a specific habit of mind. Engineers designing systems naturally think about functionality: what does each component do, how do they communicate, where does data live. The architectural threat modeler asks a second set of questions simultaneously: who must be able to cross which boundary, what happens if this assumption is false, and is this threat class something I am mitigating or something I can eliminate altogether. Those questions belong in the earliest conversations, not in a review meeting three sprints later.

### Designing trust boundaries deliberately — minimizing count and concentrating chokepoints

A trust boundary, at the master level, is not just a line on a diagram. It is a design primitive, like a function signature or a data type. You choose how many of them to have, where they go, and what shape they take. These choices have profound consequences for the threat surface of the finished system.

The first principle is minimization. Every trust boundary is a place where trust can be abused. An attacker who can influence data on one side of a boundary and induce a component on the other side to act on it has found a threat. The more boundaries you have, the more attack opportunities you have created. This does not mean you should try to have zero boundaries — trust boundaries exist because you genuinely have zones of different trust, and pretending otherwise is its own kind of vulnerability. But when you have a choice between a design that creates three new boundaries and one that creates one, you choose one, unless there is a strong functional reason not to.

The second principle is concentration. Not all trust boundaries are equally manageable. A boundary that is crossed by many different callers through many different code paths is hard to reason about and hard to control. A boundary that is crossed by exactly one path — one authorization layer, one ingress validator, one egress point — is a chokepoint. A chokepoint is valuable not because it is more secure in isolation but because it is the natural home for a control. If all inbound requests from external callers must pass through a single API gateway, you place your authentication and authorization logic there once, and you are done. If external calls can reach your services through eleven different paths, you need eleven copies of that logic, and any one of them that is wrong or missing is the castle's coal hatch.

Designing for chokepoints means thinking about the topology of your trust boundaries, not just their existence. You want ingress boundaries that funnel all external input through one narrow path. You want egress boundaries that collect all outbound requests through one controlled exit. You want data-store boundaries that interpose one ORM or query layer between application logic and persistence. You want service-to-service boundaries where each service has a single defined interface and callers cannot reach its internal implementation. The goal is a diagram where you can point to each trust boundary and name exactly one place in the code where it is enforced.

### Concentrating boundaries concentrates controls so threat classes have nowhere to hatch

There is a multiplicative payoff to chokepoint design that is easy to miss. When you concentrate all inbound external input through one boundary, and you place a consistent input validation layer at that boundary, you have not just reduced the risk of injection attacks — you have created a structural condition where injection attacks require the attacker to bypass a layer that every single request passes through. The threat class does not disappear entirely; you still need to write the validation correctly. But the attack surface for that class is now exactly one point in the system rather than every place any service reads a request field.

The same logic applies to authorization. If every request that touches a protected resource must pass through one authorization layer, then elevation-of-privilege attacks must bypass that layer. If protected resources are scattered across services each implementing their own authorization, then elevation-of-privilege attacks have many independent targets of varying quality, and the weakest one defines the system's security. Concentration makes the system's security posture as strong as its strongest chokepoint rather than as weak as its weakest isolated check.

This is why the master-level threat modeler cares about architectural decisions that seem purely organizational — microservice topology, API gateway configuration, data-layer patterns — far more than about any individual control. Getting the topology right means every control you place is load-bearing. Getting the topology wrong means some fraction of your controls are always guarding the wrong door.

```mermaid
flowchart TD
    subgraph Scattered["Scattered: many independent checks"]
        U1["External caller"] --> S1["Service A<br/>own auth check"]
        U2["External caller"] --> S2["Service B<br/>own auth check"]
        U3["External caller"] --> S3["Service C<br/>own auth check"]
    end
    subgraph Concentrated["Concentrated: one chokepoint"]
        V1["External caller"] --> GW["Single gateway<br/>authn + authz"]
        V2["External caller"] --> GW
        V3["External caller"] --> GW
        GW --> SA["Service A"]
        GW --> SB["Service B"]
        GW --> SC["Service C"]
    end
```
*Security is only as strong as the weakest of the scattered checks — the concentrated design has exactly one place to get it right.*

### Eliminating threat classes by construction

Mitigation says: this threat can happen; here is a control that reduces the probability or limits the damage. Elimination says: this threat cannot happen here, because of how the system is built. Elimination is categorically stronger. A control can be misconfigured, bypassed, or forgotten in a code change three years from now. A structural property that makes a threat impossible is not eroded by an engineer who does not know it was protecting something.

The master question to ask about any threat class is: is there a design choice that would make this class structurally impossible, and can I afford it? Often the answer is yes, and the cost is lower than it appears, because you are trading future mitigation work and future incidents for a one-time architectural decision.

Some examples of this pattern, described qualitatively — always verify specifics against current authoritative sources before implementing:

**Server-side request forgery** is a class of attack where an attacker causes your server to make an outbound HTTP request to a destination of the attacker's choosing, typically to reach internal infrastructure. One structural response is an egress proxy: route all outbound HTTP requests through a single controlled exit that maintains an allow-list of permitted destinations.

```json
{
  "egressAllowList": [
    "api.stripe.com",
    "hooks.slack.com",
    "sso.internal-idp.example.com"
  ]
}
```
*Any outbound request whose destination isn't on this list never leaves the proxy — SSRF has nowhere to go, regardless of what the attacker put in the URL.*

If the system cannot make an outbound request to an arbitrary destination by construction — because there is no code path that bypasses the proxy — then SSRF becomes structurally far harder. The threat class is not eliminated in the logical sense (an attacker could still attempt to inject a request), but the impact is bounded by what the allow-list permits. The design decision about the egress proxy eliminates the blast radius of the class, not just individual instances.

**Repudiation** is the threat that someone performs an action and later credibly denies it, with no reliable way to prove otherwise. The structural response is an append-only log — a write-once, never-delete audit record. If the architecture makes it impossible for any actor, including administrators, to delete or alter audit entries, then the repudiation threat class is structurally addressed. The design of the log's storage (write-once media, cryptographic chaining, replication to a secondary system the application cannot write to) is what does the work, not a policy that says "don't delete logs." Policies are not controls. Structure is a control.

**Token spoofing** — the threat that an attacker forges an authentication token — is made structurally harder by the choice of token format and the design of the verification path. A token whose authenticity can be verified cryptographically without a round-trip to a central store, where the signing key is never transmitted and the verification logic runs at the chokepoint, is structurally more resistant than a token whose validity is checked by an opaque lookup in a shared cache. This does not eliminate spoofing entirely — it depends on key management being sound — but it changes the structural attack requirements dramatically.

In each case, the elimination is a design decision, not a control added to an existing design. It requires asking, at the architecture whiteboard: what is the simplest design that makes this class impossible here?

### Modeling systems of systems — attack surface includes assumptions and dependencies

Individual service threat models have a natural horizon: the boundary of the service. At the master level, that horizon is not enough. Real attacks routinely exploit not the service you modeled but the assumptions your model silently made — the third-party API you trust, the shared queue you and another service both consume, the dependency whose credentials live in an environment variable, the certificate authority that your TLS trust chains through.

A system of systems has an attack surface that is larger than the union of its components' attack surfaces, because it includes the trust relationships between them. When service A trusts service B, and service B trusts service C, a compromise of service C may be sufficient to manipulate service A, depending on how that trust propagates. If you only model each service in isolation, you will find all the threats that live inside each box and miss all the threats that live in the connective tissue between them.

Modeling systems of systems means making your assumptions explicit and treating them as part of the attack surface. Every time the model relies on a belief — "this third-party API will only return well-formed data," "this shared queue is only written to by our own services," "this CDN does not modify response bodies" — that belief is an assumption, and an assumption is a potential attack vector. A sophisticated attacker who can compromise any part of the system you assumed was trustworthy inherits all the trust you placed in it.

The practical step is an explicit assumption inventory: a list of every external component, service, or system the design relies on, annotated with what you are trusting it to do and what the blast radius is if that trust is violated. This inventory is part of the threat model, not a footnote to it. It surfaces questions like: if this third-party authentication provider is compromised, what can an attacker do in our system? If this shared message queue is poisoned with malformed messages, what happens to our consumer? If this managed database service has an outage, what is our consistency model?

Dependency modeling is the same exercise applied to software libraries and build tooling. A supply-chain attacker who can modify a widely-used dependency reaches every system that depends on it. At the architectural level, the question is: which of our dependencies are critical-path, and what is the blast radius of one of them being malicious? That question informs decisions about which dependencies to vendor, which to pin, and which access to restrict even from your own build pipeline.

### Portfolio prioritization by real exploitability × blast radius, not tool severity labels

When you are responsible for multiple systems — or when you are advising a team that owns many — you inevitably face a prioritization problem that transcends any single model. You cannot fix everything everywhere at once. You need a way to compare residual risks across different systems and make a defensible judgment about where to invest next.

The temptation is to use the severity labels that automated scanners assign. This is a mistake, not because the scanners are wrong, but because scanner severity is an assessment of a vulnerability in isolation, divorced from context. A critical-severity finding in a system that is not externally reachable, handles no sensitive data, and has a one-record blast radius may be less urgent than a medium-severity finding in an internet-facing service that handles credentials and can affect every user in the system.

Portfolio prioritization requires two axes: real exploitability and blast radius. Exploitability asks: given this finding in this actual system, how readily can an attacker reach it and trigger it? What access do they need? Is there automation for this class of exploit? Is the path clearly accessible or does it require multiple chained conditions? Blast radius asks: if this succeeds, how much does it damage? One record or all records? One session or all sessions? One service or the entire platform? Reversible or irreversible? Regulated data or not?

A qualitative two-by-two — high/low exploitability on one axis, high/low blast radius on the other — is usually sufficient for portfolio decisions. The upper-right quadrant (high exploitability, high blast radius) is your fix-now list. The lower-left (low exploitability, low blast radius) is your accept-with-documentation list. The others require judgment. The key discipline is doing this assessment with people who know the actual systems, not by sorting a spreadsheet of scanner output.

### Honesty about limits — a model is only as good as its scope and candor

Every threat model has a scope: what it covered, which adversaries it considered, which surfaces it examined, which time horizon it assumed. Scope is not a weakness to apologize for; it is a necessary feature. You cannot model everything. The problem is when the scope is implicit, unstated, or invisible — when the model feels complete but is actually riddled with silent assumptions about what was excluded.

At the master level, the scope statement is not a paragraph at the end of the document. It is a primary artifact, written with as much care as the threat analysis itself. It names the adversaries the model considered and the ones it did not (a nation-state adversary with zero-day capabilities? a rogue employee with DBA access?). It names the surfaces it covered (the public API, yes; the internal admin tooling, no — and here is why that was a deliberate choice). It names the assumptions it made that were not verified (we assumed the third-party identity provider is not itself compromised). It names the time horizon (this model reflects the system as designed for launch; it will be revisited before the first major integration is added).

A scope statement written this honestly does two things. First, it makes the model useful: a reader can tell immediately whether the model's conclusions apply to a new threat they are worried about, or whether that threat falls outside the model's coverage and requires fresh analysis. Second, it surfaces the model's gaps as explicit risks rather than buried assumptions. If the admin tooling was out of scope, someone now owns the question of when it will be in scope. The gap is visible. Invisible gaps are not risks you can manage; they are risks that manage you.

The scope statement is also a check against security theater — the production of impressive-looking threat-model documents that reassure stakeholders without actually reducing risk. A model that honestly declares "we did not model the supply chain" or "we did not consider a compromised cloud provider" is more valuable than one that implies it covered everything by never specifying what it did not. Honesty about limits is not a sign of a weak model. It is the signature of a mature one.

A final note on methodology: the specific tools, frameworks, taxonomies, and technique details cited in any threat-modeling methodology evolve over time. Before treating remembered specifics — version numbers, tool APIs, precise CVSS scoring mechanisms, exact STRIDE subcategories as defined in a current standard — as authoritative, verify against current sources. The structural principles in this lesson are durable; the implementation details of any specific tool or framework should always be confirmed against its current documentation.

---

## The workflow (copy this)

This workflow produces the lesson's artifact — a threat-model-as-architecture memo for one real system. Work through it on an actual system you own or are designing. Do not use a toy; the value is in the real friction.

**Step 1 — Inventory existing trust boundaries.**

Draw the current data-flow diagram for the system. Mark every trust boundary. For each boundary, write one sentence: what crosses it, from which direction, and what trust decision is made there. Count the boundaries. Ask for each one: does this boundary need to exist, or did it accumulate? Is it enforced by one code path or many?

**Step 2 — Minimize and relocate where possible; justify each decision.**

For each boundary, consider: can I eliminate it by merging trust zones where the functional difference does not justify a boundary? Can I concentrate it from many crossing points to one? Can I relocate it closer to the actual risk (earlier in the request path, tighter around the sensitive data)? Write one sentence of justification for each boundary you keep, each you eliminate, and each you reshape. The justification forces you to think, not just draw.

**Step 3 — Identify two threat classes and find the construction that eliminates each.**

Choose two threat classes that appear in this system's threat picture — not the easiest ones, but the ones with the highest residual risk if they land. For each, ask: is there a design choice — a structural property of the system — that makes this class impossible here? Describe that design choice. Evaluate its cost. If you adopt it, write what changes in the architecture. If you reject it, write why and what mitigation you adopt instead.

**Step 4 — Map assumptions and dependencies as attack surface.**

Write an explicit assumption inventory. For each external system, third-party service, shared component, and major dependency: what does this model trust it to do? What is the blast radius if that trust is violated? Which of these are verified by construction or by monitoring, and which are taken on faith?

**Step 5 — Prioritize residual risk across the portfolio.**

List the remaining threats after the structural decisions in steps 2 and 3. For each, assign qualitative exploitability (high / medium / low) and blast radius (high / medium / low) based on real context, not scanner labels. Sort by the combination. The top of the list is your fix-now work. The bottom is your accept-with-documentation list.

**Step 6 — Write the explicit scope statement.**

Write a paragraph covering: which adversaries this model considered and which it deliberately excluded (and why); which surfaces were in scope and which were out of scope (and why); which assumptions the model made and did not verify; and what the time horizon of the model is (when it should be revisited).

---

## Produce the artifact

The threat-model-as-architecture memo. Copy this template and fill every section with specifics for your system. A memo with blanks left in is not yet the artifact.

```
# Threat-Model-as-Architecture Memo
System: [name and brief description]
Author: [name]
Date: [date]
Version: [version or commit reference]

---

## Trust Boundary Inventory

| Boundary ID | What crosses it | Direction | Enforced at | Crossing points (code paths) |
|-------------|-----------------|-----------|-------------|------------------------------|
| B1          |                 |           |             |                              |
| B2          |                 |           |             |                              |
| ...         |                 |           |             |                              |

## Boundary Design Decisions

For each boundary: kept / eliminated / reshaped — and one sentence of justification.

- B1: [kept / eliminated / reshaped] — [justification]
- B2: [kept / eliminated / reshaped] — [justification]
- ...

Chokepoints created or confirmed:
- [Describe each chokepoint: what it is, where it lives, what single control it carries]

---

## Threat Classes Eliminated by Construction

### Class 1: [Name of threat class]
Design choice that eliminates it: [describe the structural property]
Architectural change required: [what changes in the diagram / code / config]
What this does NOT cover: [be honest about the class boundary — what form of this threat still requires mitigation]
Verification: [how will you confirm the structural property holds in practice]

### Class 2: [Name of threat class]
Design choice that eliminates it:
Architectural change required:
What this does NOT cover:
Verification:

---

## Assumption and Dependency Inventory

| Component / Dependency | What this model trusts it to do | Blast radius if trust is violated | Verified how (or: taken on faith) |
|------------------------|----------------------------------|-----------------------------------|-----------------------------------|
|                        |                                  |                                   |                                   |

---

## Residual Risk Prioritization

| Threat | Exploitability (H/M/L) | Blast Radius (H/M/L) | Priority | Disposition | Owner |
|--------|------------------------|----------------------|----------|-------------|-------|
|        |                        |                      |          |             |       |

Disposition values: fix-now / fix-later / accept (with rationale and revisit date)

---

## Explicit Scope Statement

**Adversaries considered:**
[List: e.g., external unauthenticated attacker, authenticated user attempting privilege escalation, compromised dependency]

**Adversaries deliberately excluded:**
[List with rationale: e.g., nation-state with zero-day capability — outside our threat model given asset value and cost of defending against it; insider threat with DBA access — modeled separately in the data-access policy review]

**Surfaces in scope:**
[List: e.g., public REST API, webhook ingestion endpoint, admin UI]

**Surfaces out of scope:**
[List with rationale: e.g., internal CI/CD pipeline — separate threat model owned by platform team, scheduled for Q3; build tooling supply chain — accepted risk pending dedicated review]

**Assumptions not verified in this model:**
[List: e.g., third-party identity provider is not compromised; cloud provider's managed key service behaves as documented]

**Time horizon:**
[e.g., This model covers the system as designed for v1.0 launch. It should be revisited before any new external integration is added, and no later than [date].]

---

## Decisions and Owners

| Decision | Rationale | Owner | Revisit date |
|----------|-----------|-------|--------------|
|          |           |       |              |
```

---

## Pitfalls

**Pitfall 1: Treating the model as a post-architecture review**

The tell: the threat-modeling conversation happens after the architecture diagram is already drawn, sequence diagrams already exist, and someone has already started writing code. The model finds problems that the team addresses by adding controls to an existing design.

Fix: Make the threat-modeling session a prerequisite for the architecture diagram, not a successor to it. Before the first whiteboard session, state explicitly: trust-boundary placement and threat-class elimination decisions must be made here, not retrofitted later. Put the threat modeler in the design conversation, not in the review meeting.

---

**Pitfall 2: Proliferating boundaries instead of concentrating them**

The tell: every new service, feature, or integration adds new trust boundaries, and the diagram accumulates lines until no one can articulate where controls live. Engineers add access checks at each new boundary independently. The system has many boundaries, each weakly enforced, with no chokepoints.

Fix: At the start of each architecture conversation, count existing boundaries and ask whether this new component requires a new one or can be brought inside an existing zone. When a new boundary is unavoidable, immediately ask: what is the one crossing point, and what single control will live there? Resist the instinct to say "each service will enforce its own authorization" when there is a structural alternative.

---

**Pitfall 3: Mitigating a class you could eliminate**

The tell: the team adds rate limiting, anomaly detection, and a WAF rule to defend against a class of attack — a multi-layer compensating approach — when a single architectural decision would have made the attack structurally impossible. The controls are not wrong, but they have been applied to a problem that had a cheaper, more durable solution.

Fix: Before accepting any mitigation plan for a threat class, ask: is there a design choice that removes this class entirely? Add a column to the residual risk table: "elimination possible? (yes / no / unknown)." For every "yes," the team must make a deliberate choice to eliminate or mitigate, and write down why.

---

**Pitfall 4: Ignoring assumptions and dependencies as attack surface**

The tell: the threat model covers all the services the team built and none of the third-party services, managed infrastructure, or open-source libraries they rely on. When an incident occurs via a compromised dependency, the post-mortem reveals that the threat model's diagram did not contain the attack path at all.

Fix: The assumption and dependency inventory is a required section of the memo, not optional. Every external trust — "we trust this library to be what it says it is," "we trust this API to return well-formed data," "we trust this provider not to be compromised" — is a row in that table. The section is reviewed and updated whenever a new dependency is added.

---

**Pitfall 5: Prioritizing by scanner label rather than exploitability**

The tell: the team's fix-now list is determined by sorting a scanner's output by severity, and the team works through CRITICAL → HIGH → MEDIUM in order, regardless of whether the findings are exploitable, externally reachable, or high blast-radius in context. A theoretical critical finding in an isolated internal tool is fixed before a medium finding in an externally-reachable service handling credentials.

Fix: Scanner output is input to the prioritization conversation, not the output. For every finding on the candidate fix-now list, require two annotations: real exploitability in this deployment context, and blast radius if exploited. Findings that are critical in isolation but low on both axes move down. Findings that are medium severity but high on both axes move up.

---

**Pitfall 6: A model that feels complete but hides its scope gaps**

The tell: the memo is thorough on the surfaces that were modeled and silent on what was left out. Readers come away with the impression that the model covered everything. Six months later, an attack path through admin tooling or a CI pipeline is exploited, and the post-mortem reveals it was never modeled — but also never declared out of scope.

Fix: Write the scope statement last, but treat it as seriously as the threat analysis. Every explicit out-of-scope surface and assumption is a gap that someone must own. If you choose not to model it now, name it, record who owns the question, and set a date to revisit. A gap that is visible and owned is manageable. A gap that is invisible is a liability.

---

## Terms used

- **Trust boundary** — a line marking where data or control crosses from one zone of trust into another; at the master level, treated as a design primitive that you choose deliberately, not a line you draw retrospectively.
- **Chokepoint** — a deliberately concentrated trust boundary that every relevant request must cross, where a single control can be placed (one authorization layer, one egress point, one ingress validator).
- **Eliminate by construction** — designing a system so an entire threat class cannot occur, rather than adding controls that mitigate instances of it after the fact.
- **Egress proxy** — a single controlled outbound path that allows only pre-approved destinations; used to make server-side request forgery structurally far harder by removing the ability to make arbitrary outbound requests.
- **Append-only log** — an immutable write-once record that cannot be altered after the fact; used to make repudiation structurally difficult by ensuring all actions have a durable, tamper-resistant record.
- **System of systems** — an architecture of interacting components and services whose combined attack surface includes the trust relationships, assumptions, and dependencies between them, not just the internals of each component.
- **Assumption** — a belief the design relies on (such as trusting a third-party API's behavior) that is itself part of the attack surface and should be made explicit.
- **Dependency** — an external component or service relied upon, whose compromise or failure is part of the system's attack surface and must be represented in the threat model.
- **Attack surface** — the sum of all points where an attacker can interact with or affect a system, including inputs, trust assumptions, and dependencies.
- **Exploitability** — how readily a vulnerability can actually be exploited in practice in this specific deployment context, as distinct from its theoretical or scanner-assigned severity.
- **Blast radius** — how far the damage from a successful attack spreads — one record versus all records, one session versus all users, one service versus the entire platform.
- **Portfolio prioritization** — ranking residual risks across many systems or features by real exploitability and blast radius, rather than by the severity labels automated tools assign.
- **Scope statement** — an explicit declaration of which adversaries, surfaces, assumptions, and time horizon a threat model covered and what it deliberately left out and why; the primary defense against a model that feels complete while hiding its gaps.
- **Security theater** — security activity that produces artifacts and reassurance but changes no real decision and reduces no real risk; honest scope statements are one of the primary defenses against it.
- **Secure by design** — building security in as a property of the architecture from the start, not adding it as a layer of controls over a finished design.

---

## Going deeper

**Read:**

Look for material on secure-by-design architecture principles — literature from organizations that publish guidance on building security in structurally rather than through compensating controls. The Threat Modeling Manifesto (threatmodelingmanifesto.org) remains a useful anchor for values and principles; read it with fresh eyes now that you are operating at the architectural level. Academic and practitioner literature on defense in depth, least privilege as an architectural property, and compartmentalization will extend what this lesson covers. Verify any specific framework or tool recommendations against their current documentation before applying them.

**Practice:**

Take the memo template and apply it to a second system — ideally one you did not design, where you are forced to reverse-engineer the trust-boundary topology. The friction of modeling a system you did not build is where the skill sharpens fastest. Then run the memo again on the same system six months from now; notice which assumptions have changed and which boundaries have drifted.

**Bridge to rung 10 (capstone synthesis):**

This is the top rung of the ladder. There is no rung 11. Instead, the bridge is backward: return to rung 1 with architectural eyes. Read the beginner lesson again and notice how the four anchor questions look different now. The question "what are we building" is now a structural question — which trust boundaries exist, which were designed, which accumulated. The question "what can go wrong" is now a class-elimination question before it is an enumeration question. The question "what are we going to do about it" is now "can we eliminate this, and if not, where is the chokepoint." The practice does not end at rung 10; it begins again, deeper.
