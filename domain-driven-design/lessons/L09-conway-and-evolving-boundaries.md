# Lesson 9 — Conway, Team Topology, and Evolving Boundaries

> **The diagram always loses to the org chart**: if you don't align context ownership with team structure, your organization will silently reassemble the architecture it was always going to build anyway.

**Tier:** Advanced  ·  **Lesson handle:** A monolith decomposition plan: bounded contexts identified, each assigned to a team, the first context to extract justified from coupling and ownership analysis, the anti-corruption layer protecting it during transition, and one tempting "distributed folder structure" split called out as a fake boundary.

---

## Intuition

Picture a new office building designed around open collaboration. The architects drew the floor plan with wide corridors, cluster seating, and common spaces everywhere — the intent was to break down silos and encourage spontaneous cross-team communication. Then the company moved in. Within six months, the sales team had quietly rearranged their cluster into a ring with their backs to everyone else. The ops team commandeered the largest common space for their daily standups and stopped leaving it. The engineers wired their cluster into a private Slack channel and largely stopped walking to anyone else's desk.

Six months after that, the CEO stood in the middle of a noisy open-plan floor and wondered why cross-team collaboration had not improved. The building had not changed. The people had not changed. But communication still flowed through pre-existing channels, along pre-existing trust lines, according to pre-existing incentive structures. The architectural intent was irrelevant. The communication structure that already existed in people's heads was the one that governed.

Software architecture is the building. Teams are the people. And Conway's Law is the observation that the people always win.

Now flip the analogy. A different approach: instead of designing the building you wish you had and hoping the teams adapt, you start by watching where people naturally cluster — who talks to whom, who trusts whom, who has the shared vocabulary to work together — and then you draw the walls to match. You make the building a faithful record of the communication structure, not a wishful override of it. The building becomes honest. It does what it will actually do, not what you hoped it would do.

That is the prescriptive use of Conway's Law in DDD. You observe where the real seams in your organization are — where different vocabularies exist, where ownership clusters, where teams have different release cadences and different change reasons — and you draw context boundaries to match those seams. Then you assign ownership so that the resulting architecture is the one you wanted, rather than fighting the one your org will produce anyway.

The water-finding-cracks version: communication is a fluid. It flows where the channels already exist. It does not flow where there is friction, distance, or unfamiliarity. Software structure is what solidifies when the fluid settles. If you want the solidified structure to look a particular way, you have to shape the channels — the teams, their ownership, their interfaces — before the fluid sets. Architecture diagrams drawn without regard for the communication channels are just wishes. Wishes do not stop water.

---

## What's actually happening

### Conway's Law stated plainly

Melvin Conway's original observation, roughly: any organization that designs a system will inevitably produce a design whose structure is a copy of the organization's communication structure. He offered it as a constraint, not a criticism. You are not failing when this happens. You are obeying physics.

The implication that often goes unstated is the negative: if you design a system structure that does not match your communication structure, the mismatch will be resolved — and it will be resolved by the system moving toward the org, not by the org moving toward the system. People will add integration points where they naturally communicate. They will let interfaces fray where they do not communicate. Over time, the system will look more and more like the conversation graph.

This is not a character flaw. It is an information problem. A developer can only keep a piece of a system coherent to the extent they understand the neighboring pieces. They understand their teammates' pieces. They do not understand the stranger's pieces. So boundaries form at the edges of shared understanding, regardless of where the architecture diagram drew them.

### Using the law prescriptively

The inverse Conway maneuver is the technique of deliberately designing team ownership to produce the system architecture you want, exploiting the law rather than suffering it. If you want a clean boundary between two contexts, put two teams on it — one owns each side, with an agreed interface between them. The interface will stay clean because there is no shared code review, no casual coupling, no "let me just reach over here for a minute" refactoring that crosses it.

If you want two things to be a single coherent context, put one team on it. They will keep it coherent because they understand it whole. They will notice when it starts to fracture and fix it, because they own everything that breaks.

This is why team topology is not a soft organizational concern sitting adjacent to technical architecture. It is the architecture. The org chart is an architectural diagram with different labels.

### Two corollaries you must internalize

**Corollary one: a context owned by two teams fractures along the team seam.**

If you have drawn a single "Order Management" context but divided ownership between a team in Berlin that owns order creation and a team in Singapore that owns order fulfillment, you do not have one context. You have two contexts with the seam drawn in the wrong place and no ACL between them. Over time you will see: inconsistent naming where the two teams' vocabularies diverge; implicit coupling at the handoff that nobody fully understands; deployments that require coordination across time zones; PRs that nobody on the other team wants to review because the code is in alien territory. The seam is real. It is just undeclared.

The fix is not better cross-team process. The fix is drawing the context boundary at the team boundary, making the seam explicit, and putting a proper integration contract on it. The context boundary and the team boundary should be the same boundary.

**Corollary two: two contexts owned by one team will fuse.**

Conversely, if you have carefully separated "Catalog" from "Pricing" as distinct bounded contexts with distinct models and languages, but one team owns both — you will find that over time, the boundary blurs. Catalog objects start carrying pricing hints "just for convenience." Pricing service queries Catalog's database directly because the developer who wrote it also owns Catalog and just knows where the data is. The boundary exists in the diagram and not in the code.

This is not malice. It is efficiency. The team has no incentive to pay the overhead of a formal interface to themselves. And since there is no Conway pressure maintaining the boundary — no communication gap enforcing the seam — the seam evaporates.

Neither of these corollaries is a moral argument. They are predictions. If you violate the alignment, these are the outcomes you will observe. If you observe these outcomes, this is the alignment violation to look for.

### The default heuristic

One team, one context. One context, one team.

This is not a law. There are legitimate exceptions. A small startup team might own two or three contexts and deliberately keep them integrated in a modular monolith until the company grows. A platform team might own an internal developer platform that spans several generic subdomains. But these should be deliberate exceptions with a known cost. The default — one team, one context — is the position from which you deviate when you have a specific reason, not the position you end up in by accident.

### Bounded contexts as the natural decomposition unit

When you decide to split a monolith into services — or a frontend application into micro-frontends — the bounded context is the right unit to split along. Not technical layers. Not data entities. Not team sizes. The bounded context.

Why? Because a bounded context is defined by the properties that make a good service boundary:

**Low coupling across.** A bounded context, if drawn correctly, has minimal dependencies on other contexts. Other contexts are reached through published interfaces — domain events, APIs, query contracts — not through shared object graphs or shared databases. Cross-context coupling exists, but it is narrow and explicit. When you turn a context into a service, that narrow coupling becomes a network call, which is more expensive but also more honest. The narrowness is what makes the cost bearable.

**High cohesion within.** Everything inside a bounded context changes for the same reason: the model of this part of the domain is evolving. There is a single team that understands why changes happen here and can reason about them together. When you make that context a service, you have a team that can own, reason about, and deploy that service end-to-end without coordinating with other teams for every change.

**An independent model and language.** A bounded context has its own ubiquitous language. "Customer" in the Sales context is a different thing from "Customer" in the Support context, even though both use the word. If the two contexts are separate services, those different meanings coexist naturally — each service's model is internally consistent, and the translation happens at the integration boundary exactly as it should. If the two contexts are merged into one service that tries to hold both meanings, you get exactly the canonical model problem DDD is designed to prevent, now running inside a service boundary instead of a namespace.

**Independent deployability.** This is the operational payoff of a real context boundary. When you deploy a change to the Sales context, you should not have to coordinate with, or worry about, the Support context. The contexts are semantically isolated. That semantic isolation — which you earned by drawing the boundary correctly — translates directly into deployment isolation.

If you draw the service boundary on a real context boundary, you get all four of these for free. If you draw the service boundary elsewhere, you get none of them.

### The central warning: distributed folder structure

There is a precise and important name for a service or micro-frontend split that does not land on a real bounded context boundary: distributed folder structure.

The name is meant to sting a little, and the sting is earned. Here is what you have built:

You have taken things that belong together — things that were previously in the same module, with shared understanding, shared schema, shared deployment — and you have physically separated them. You have put them behind separate network calls, given them separate CI/CD pipelines, separate on-call rotations, separate deployment artifacts. You are now paying the full operational tax of distributed systems: network latency and failure modes, partial failure handling, distributed tracing, operational complexity.

And you have kept every bit of the coupling. The reason the things were in the same module is that they change together, they share concepts, they depend on each other's data. When you separated them without crossing a real context boundary, you did not eliminate that coupling. You just made it a network call. Now a change that would have been a local refactoring is a coordinated multi-service deployment. Now a query that would have been a join is a remote call with a retry budget and a potential timeout. Now a transactional operation that would have been a database transaction is an eventually consistent distributed saga requiring compensation logic.

You paid the full price of distribution and bought none of the isolation.

This is why "split into microservices" is not an architecture strategy. It is a packaging decision. The architecture decision is "find the real context boundaries." The packaging decision — monolith, modular monolith, microservices — follows from that, and any packaging decision that does not respect those boundaries is harmful regardless of what packaging style it is using.

Microservices aligned to real context boundaries work. Microservices misaligned to fake boundaries are a distributed monolith: the worst of both worlds.

### What makes a split more than folder structure

Four properties, already gestured at above, worth stating as a checklist:

1. **An independent model.** The service has its own concepts, its own way of representing shared domain entities, its own schema. It does not share objects or tables with other services. When the Sales context calls an Order an "Opportunity" and the Fulfillment context calls it a "Shipment Request," those are not accidents — they are the model speaking.

2. **An independent language.** The team that owns this service uses vocabulary that may differ from the vocabulary in adjacent services, because those services model different subdomains. There is a translation at the boundary, and the translation is expected and documented.

3. **Low cross-seam coupling.** Events published, APIs offered, queries answered — these are the only channels. There are no shared libraries that hold business logic. There are no direct cross-service database reads. There is no implicit ordering dependency except through the declared contract.

4. **Independent deployability and ownership.** One team can push a change to this service, test it, and deploy it without convening a cross-team meeting. Other services do not break because the deployment respects the contract. This property flows from the previous three — it is the reward for having earned a real boundary.

A split that achieves all four is a real architectural improvement. A split that achieves none of them is distributed folder structure. A split that achieves one or two is a partial step — useful as a waypoint, but not done.

### Sequencing a real decomposition

The classic mistake in decomposing a monolith is to do it all at once, or to start with the wrong piece. Both mistakes are expensive.

**Step one: map contexts first, before splitting anything.**

Before any service is created, do the context-mapping work. Identify the bounded contexts in the existing monolith. Draw the context map. Assign each context to a team as its primary owner. Only now do you have the information you need to sequence a decomposition.

**Step two: pick the first extraction candidate by two criteria — high cohesion and clear ownership.**

High cohesion means: the things in this candidate context really do change together for the same reason, by the same team, under the same ubiquitous language. The coupling out of this context into the rest of the monolith is narrow. If you extracted this context, the remaining monolith would not notice much.

Clear ownership means: one team already knows this context better than any other team. They could own a service here without learning anything new about organizational responsibility. There is no ambiguity about who gets paged when it breaks.

Do not start with the "most important" context, or the "hardest" one, or the one with the most business value. Start with the one that is easiest to extract cleanly, because you will learn from the first extraction and you want the learning to be cheap.

**Step three: stand up an anti-corruption layer before splitting.**

The transitional ACL is one of the most underused tools in decomposition projects. The pattern: before you extract a context into its own service, introduce a translation layer inside the monolith that isolates the candidate context from the rest of the monolith's model. All data flowing in from the rest of the monolith passes through the ACL and is translated into the candidate context's model. All data flowing out passes through the ACL and is translated into whatever the monolith expects.

This has two effects. First, it forces you to discover and make explicit all the coupling between the candidate context and the rest of the monolith — and some of it will surprise you. Second, it gives the candidate context a clean, stable interface to the monolith that will survive the extraction. When you eventually pull the context out into its own service, you replace the in-process ACL with an over-the-wire ACL, and the candidate context's code does not change.

Doing the extraction without this step means you discover the coupling only after you have already separated the deployment, which is the most expensive time to discover it.

**Step four: split the shared database last, and carefully.**

The database is almost always the final coupling that survives longest. Even after the code has been separated, two contexts often still share tables, share schemas, or worse, share tables that each context writes to. This is the re-coupling that undermines every benefit of the service split.

The sequencing: first own the table (the candidate context is the only code that writes to its tables; everyone else reads via API). Then own the schema (move the tables to a separate database or schema boundary). Then own the deployment. This is a multi-sprint or multi-quarter process, not a single migration.

Skipping this and splitting the code while keeping the shared database is a very common mistake. It leaves you with a distributed monolith: services that are physically separate but share a coordination point (the database) that couples their deployments, their schemas, and their failure modes.

```mermaid
flowchart TD
    A["Map contexts from<br/>domain analysis first"] --> B["Assign each context<br/>to one owning team"]
    B --> C{"Any context with<br/>split or unclear ownership?"}
    C -->|yes| D["Redraw the boundary<br/>before extracting anything"]
    D --> B
    C -->|no| E["Pick extraction candidate:<br/>high cohesion + clear ownership"]
    E --> F["Stand up transitional ACL<br/>inside the monolith"]
    F --> G["Own the tables<br/>(this context is sole writer)"]
    G --> H["Separate the schema"]
    H --> I["Extract to its own service,<br/>ACL becomes over-the-wire"]
```
*The sequencing from "Sequencing a real decomposition" — misownership gets resolved before any code is split, not after.*

**Step five: recognize and redraw wrong boundaries before hardening them.**

Sometimes you will discover, partway through an extraction, that the boundary you drew was wrong. Two things you thought were one context turn out to be two. Or two contexts you thought were separate turn out to share invariants so tightly they must be one. This is normal. Context boundaries are modeling hypotheses, and hypotheses need to be tested.

The critical lesson: it is far cheaper to redraw a context boundary while the contexts still live in a monolith than after they have been extracted into separate services. Once a context is a service with its own database, its own deployment pipeline, and its own team, redrawing the boundary requires merging services or splitting them — major operations. While it is still a module in a monolith, redrawing the boundary is a refactoring.

This is a strong argument for the modular monolith as a deliberate phase in decomposition. Get the boundaries right first — enforce them as module boundaries with dependency rules, with separate packages, with explicit interfaces — and only extract into services when the boundaries have proven themselves stable.

### The modular monolith: the honest middle

The spectrum of deployment granularity runs from a single monolith, through a modular monolith, to fully separated services. Most architecture conversations treat "monolith" and "microservices" as the only two options and ask which one you should migrate toward. This is a false binary that skips the most valuable waypoint.

A modular monolith is a single deployable artifact — one process, one database — that is cleanly organized into modules along bounded-context lines. Each module enforces its own encapsulation: no cross-module database reads, no cross-module object references, only explicit interfaces between modules. The bounded context model is fully in place. The ubiquitous languages are separate. The team ownership is clear.

It does not pay distribution costs. It does not have network calls between contexts, partial failure modes between contexts, separate deployment pipelines per context. It operates with the simplicity of a monolith. But it has drawn and enforced the boundaries that make future extraction possible, safe, and incrementally testable.

This is not a concession. For many systems at many points in their growth, the modular monolith is the correct architecture — not a waypoint toward microservices, but the destination. The decision to add distribution costs should be driven by an actual need — a context that must scale independently, a context with security requirements demanding process isolation, a team that needs deployment autonomy because their release cadence is genuinely incompatible with the rest of the system. "We want the architecture to feel modern" is not a need.

The modular monolith says: we have done the hard intellectual work of finding the real boundaries, and we are not going to pay distribution costs until we have a concrete reason to.

---

## The workflow (copy this)

Follow these steps when you are planning a decomposition — or auditing whether a proposed split is real.

**Step 1: map contexts from the domain, not from the code.**

Before looking at the existing monolith's folder structure, draw the bounded contexts from domain analysis. What are the distinct subdomains? Where does the ubiquitous language shift? Where do different teams or groups of experts already have different vocabularies? Produce a context map with integration patterns labeled.

Do not start from the folder structure — you will map the existing coupling and call it the architecture.

**Step 2: assign ownership.**

For each context on your map, assign one team as the primary owner. If you cannot assign a single team — if two teams both have strong claims — that is a signal the boundary is wrong. Either the boundary needs to move, or one of those teams' responsibilities needs to be clarified first.

Flag every context with ambiguous or split ownership. These are your highest-risk contexts for the corollaries described above.

**Step 3: find misownership in the existing code.**

Now look at the existing monolith. For each module or major component, ask: which context does this belong to? Who currently maintains it? Does the current maintainership match the ownership you assigned in Step 2?

Mismatches are seam candidates — places where the actual work is already split by context boundary even though the code has not been.

**Step 4: score contexts for extraction readiness.**

For each context, score it on:
- Outbound coupling: how many cross-context dependencies does it have?
- Inbound coupling: how many other contexts depend on it?
- Clarity of ubiquitous language: does it have a distinct, non-overlapping vocabulary?
- Team ownership clarity: does one team clearly own it?
- Shared database tables: how many tables does it share with other contexts?

Contexts with low outbound/inbound coupling, clear language, clear ownership, and minimal shared tables are ready to extract. Contexts with high shared-table counts or split ownership are not — they need remediation first.

**Step 5: design the transitional ACL for the first extraction.**

For the first extraction candidate, map every inbound and outbound data flow. For each one, define:
- What data flows?
- What translation is needed between the candidate's model and the monolith's model?
- Who owns the translation?

Write the ACL interface explicitly. This is the contract the extracted service will eventually expose. Implementing it inside the monolith first proves the interface is workable before any deployment separation happens.

**Step 6: plan the database separation.**

For the first extraction candidate, identify every table it currently touches. For tables it shares with other contexts:
- Which context should own the table (i.e., be the only writer)?
- What read interface does the non-owner need?
- Can the non-owner be moved to read-via-API before extraction?

This is almost always more work than expected. Build the database separation plan before committing to the extraction timeline.

**Step 7: call out fake boundaries explicitly.**

Review the decomposition plan and explicitly name any proposed service split that does not correspond to a real context boundary. For each one, state: what coupling survives this split? What would the result look like after a year of operation? Is this distributed folder structure?

If yes: either identify the real context boundary the split should land on, or recommend keeping this in the monolith.

---

## Produce the artifact

The decomposition plan is the lesson's handle. Use this template:

```
BOUNDED CONTEXT DECOMPOSITION PLAN
===================================

## 1. Context Map Summary

| Context          | Subdomain Type | Owning Team     | Integration Patterns In         | Integration Patterns Out        |
|------------------|----------------|-----------------|----------------------------------|---------------------------------|
| [ContextA]       | Core           | Team Foo        | ACL from [ContextC]              | OHS + PL to [ContextB]          |
| [ContextB]       | Supporting     | Team Bar        | Conformist to [ContextA]         | Domain events to [ContextC]     |
| [ContextC]       | Generic        | Platform Team   | OHS + PL to [ContextA]           | —                               |

## 2. Team-to-Context Ownership Assignments

| Team        | Owns               | Corollary Risk                          |
|-------------|--------------------|-----------------------------------------|
| Team Foo    | [ContextA]         | None — single owner                     |
| Team Bar    | [ContextB]         | None — single owner                     |
| Platform    | [ContextC]         | Low — generic, stable                   |
| [TBD]       | [ContextD]         | HIGH — currently split across Foo & Bar |

Misownership flags:
- [ContextD] is owned by two teams. Boundary must be redrawn before extraction.

## 3. Extraction Candidate: [ContextA]

Justification:
- Outbound coupling: 1 narrow API call to [ContextC] (auth check)
- Inbound coupling: [ContextB] receives events only — no synchronous dependency on our internals
- Language: distinct, non-overlapping vocabulary confirmed in domain workshop
- Team ownership: Team Foo, unambiguous
- Shared tables: 2 tables shared with monolith core; both can be owned by [ContextA] post-extraction

Extraction is viable. [ContextD] is not viable until misownership is resolved.

## 4. Transitional ACL Design

Inbound translations (monolith → [ContextA]):
- monolith.Customer → [ContextA].Applicant (translate ID, name, risk tier)
- monolith.Product → [ContextA].LoanProduct (translate product code to internal product type)

Outbound translations ([ContextA] → monolith):
- [ContextA].DecisionResult → monolith.ApplicationStatus (map decision enum to legacy status code)

ACL implemented in-process first at: [package/path]. Replaced with over-the-wire call on extraction.

## 5. Database Separation Plan

Shared tables owned by [ContextA] post-extraction:
- applications (write: [ContextA] only; consumers: [ContextB] read-via-event)
- loan_decisions (write: [ContextA] only; consumers: none currently)

Tables to migrate off shared schema:
- customer_profiles — owned by monolith; [ContextA] to read via Customer ACL, not direct query

Timeline: own tables (sprint N) → schema separate (sprint N+2) → service extract (sprint N+4)

## 6. Fake Boundary Call-Out

Proposed split: "extract NotificationService as a separate microservice"

Analysis:
- Notifications are triggered by events from 4 different contexts
- Notification logic (templates, delivery rules) is tightly coupled to business rules in [ContextA] and [ContextB]
- There is no distinct ubiquitous language — "notification" is a technical concept, not a domain concept
- Extracting this would produce a service that [ContextA] and [ContextB] call synchronously for every operation

Verdict: Distributed folder structure. Notifications should be an internal module of each owning context, or a simple generic subdomain kept in the monolith. Do not extract.
```

---

## Pitfalls

**Pitfall 1: Splitting off a fake boundary**

The tell: the proposed service boundary maps to a technical concern (notifications, file storage, emails) or a folder in the existing repo, not to a distinct domain concept with its own ubiquitous language. The split is motivated by "this feels too big" or "we want to use a different tech stack here," not by a distinct model and team ownership. After extraction, every change to the service requires touching two or three other services in the same PR.

Fix: Before committing to a service split, run the four-property check — independent model, independent language, low cross-seam coupling, independent deployability. If it fails two or more, it is not a real boundary. Find the real boundary first, or stay in the monolith.

**Pitfall 2: One context, two owners**

The tell: two teams both have "ownership" of a context, usually inherited from a reorg or a handoff that nobody completed. You see inconsistent naming conventions in the same codebase, PRs that sit in review because the reviewer does not recognize the code, integration bugs at the implicit handoff point, and nobody who can answer questions about the context as a whole.

Fix: The boundary is drawn wrong. Identify where the team seam actually is and draw the context boundary there. What looked like one context is two contexts with an undeclared seam. Make the seam explicit, put an integration contract on it, and give each team unambiguous ownership of one side.

**Pitfall 3: Distributed monolith (sync chatter across every service)**

The tell: you have extracted N services but every user-facing request results in synchronous calls across five of them. Latency is worse than the monolith. A single service going down takes the whole request path with it. Deployments still require careful coordination because the call graph is deeply interconnected. You have the operational complexity of microservices and the coupling of a monolith.

Fix: Audit the call graph. Every synchronous cross-service call that is not at a real context boundary is a symptom. Choices: collapse the coupling back into one service (if the boundary is fake), convert synchronous calls to asynchronous events (if the coupling is real but temporal), or redesign the interaction pattern so the caller has what it needs locally (read model materialization, event-sourced projections). The distributed monolith is usually a sign that the decomposition happened before the context map was drawn.

**Pitfall 4: Shared database re-coupling split services**

The tell: two services were extracted, but they both still read and write from the same database schema — either the same tables, or tables that enforce cross-service integrity constraints via foreign keys. One service's schema migration breaks the other. A DBA has to coordinate every schema change across both teams. Queries in service B reach directly into service A's tables "just for reporting."

Fix: Database ownership is non-negotiable. Each service must own its tables exclusively. Other services read through events, published APIs, or read models — never through direct database queries. If you cannot achieve this, you have not completed the decomposition. Plan the database separation explicitly, as a multi-step operation with its own timeline.

**Pitfall 5: Big-bang extraction with no ACL**

The tell: the team announces a single large extraction effort that will pull a major context out of the monolith in one sprint. There is no ACL in place. The coupling is undiscovered. Halfway through the sprint the team realizes the context has fifteen inbound dependencies they did not know about, and the extraction is abandoned or rushed into a broken state.

Fix: Always stand up the transitional ACL inside the monolith first. The ACL makes all coupling visible and testable before any deployment change happens. With the ACL in place, the actual extraction is mostly replacing an in-process call with an over-the-wire call — a bounded, testable change. Without the ACL, the extraction is an exploration into unknown coupling territory.

**Pitfall 6: Chasing microservices for resume reasons**

The tell: the argument for extraction is "this is how modern companies do it" or "we want experience with service meshes" or "the engineering blog posts all say microservices." There is no concrete operational need (independent scaling, team deployment autonomy, genuine context boundary) driving the split. The team spends two quarters on infrastructure and deploys the same features they were deploying before, more slowly and with more incidents.

Fix: The question is never "monolith or microservices." The question is "have we found and honored the real context boundaries, and do we have a concrete need for deployment separation?" If the answer to the first part is yes and the second part is no, a well-structured modular monolith is the right answer — for now, and possibly indefinitely.

---

## Terms used

- **Conway's Law** — the observation that an organization produces software whose structure mirrors its communication structure; used prescriptively to align contexts with teams.

- **Team topology** — the deliberate arrangement of team ownership so it produces the desired architecture, given Conway's Law.

- **Bounded context** — an explicit boundary within which a single model and its ubiquitous language are consistent and authoritative, and outside which they do not apply.

- **Modular monolith** — a single deployable that is cleanly separated into modules along bounded-context lines; the honest middle ground before paying distribution costs.

- **Distributed monolith** — the anti-pattern of services that are physically separate but still tightly coupled, paying the operational tax of distribution with none of the isolation.

- **Micro-frontend** — a frontend decomposed along bounded-context lines into independently owned and deployed pieces; a real split only if it lands on a true context boundary.

- **Decomposition seam** — the boundary along which a monolith is split into services or micro-frontends; should coincide with a real bounded context.

- **Distributed folder structure** — a derisive term for a service or micro-frontend split that does not fall on a real context boundary, keeping all coupling while adding network and deploy cost.

- **Anti-corruption layer (ACL)** — a translation shell a downstream context builds to keep an alien, legacy, or third-party model from leaking into its own clean model; used here as a transitional tool that lives inside the monolith before extraction and becomes an over-the-wire boundary after.

- **Cohesion** — the degree to which the parts inside a boundary belong together and change together; high cohesion within a context is the goal.

- **Coupling** — the degree to which things across a boundary depend on each other; low coupling across a context seam is what makes a split more than folder structure.

- **Context map** — a diagram and description of every integration relationship between bounded contexts, labeled with a pattern and a direction.

- **Upstream/downstream** — the direction of a context relationship: the upstream context sets the contract, the downstream context lives with it.

- **Canonical model (god-object)** — the anti-pattern of forcing one universal model of a shared concept across the whole company, coupling every team.

- **Ubiquitous language** — a single rigorous vocabulary shared by developers and domain experts, where each term has one agreed meaning and that exact term appears in the code; valid within one bounded context.

- **Integration event** — the published version of a domain event that crosses a context boundary, becoming a versioned contract; mentioned as the preferred cross-context communication channel over synchronous calls.

- **Temporal coupling** — the dependency created when one component must be available at the same moment as another; the failure mode of synchronous cross-service calls in a distributed monolith.

- **Eventual consistency** — the deliberate acceptance that data across context boundaries becomes consistent after a delay; the price of keeping contexts isolated and decoupled.

- **Semantic boundary** — a boundary defined by meaning and language rather than by deployment; a bounded context is a semantic boundary first, a deployment boundary second.

- **Redraw trigger** — an observable condition (recurring cross-team breakage, linguistic drift, misownership) that signals a context boundary should be redrawn.

- **Modeling-as-hypothesis** — treating discovered boundaries as hypotheses to validate against real change rather than fixed commandments.

---

## Going deeper

**Read:**

Evans's original *Domain-Driven Design* (the blue book), Part IV on Strategic Design — the context-mapping patterns are described with more nuance than most summaries give them, particularly the dynamics of upstream/downstream power relationships.

Vaughn Vernon's *Implementing Domain-Driven Design* (the red book) covers the practical mechanics of ACLs and context integration in more concrete code terms.

The Team Topologies book by Skelton and Pais applies Conway's Law systematically to team structure design; it is the most useful companion to this rung of DDD study because it treats team topology as architecture rather than HR.

**Practice:**

Take an existing codebase you know and draw a context map from scratch — not from the folder structure, but from domain analysis. Then draw the organizational communication map (who actually talks to whom). Overlay the two. The gaps are where the Conway pressure is unchecked.

Take one module in a monolith you work with and ask: does this module correspond to a real bounded context? Score it against the four-property checklist. What would the transitional ACL look like? What shared tables would need to be separated?

**Bridge to Rung 10:**

Rung 10 is where all the rungs compose. You have now worked through how to find contexts (Rung 5), map their relationships (Rung 6), design event flows across them (Rung 7), decide where to spend modeling rigor (Rung 8), and align them with teams for deployment (Rung 9). The master level asks: how do you hold all of that together in a single coherent architecture, defend the central tradeoffs it implies — the cost of deliberate duplication, the overhead of translation layers, the upfront modeling investment — and know when "just build CRUD" actually wins? The composed whole is not a sum of the individual patterns. It is a set of interlocking decisions that need to be internally consistent and externally defensible. Rung 10 is that composition.
