# L05 — Spec-First Development: Contracts Before Flows

> Designing and publishing the API contract before implementing it — RAML and OAS both first-class, Exchange for discovery and reuse, APIkit for scaffolding.

**Tier:** Intermediate  ·  **Lesson handle:** A published API specification (RAML or OAS) for one resource, with a fragment reused from Exchange, a mock consumers could hit, and an APIkit-scaffolded router generated from that spec.

---

## Intuition

Picture two ways a house gets built. In the first, the electrician, the plumber, and the framer show up on day one with no blueprint. Each starts working from what they assume the finished house looks like. Three weeks in, the electrician has run wiring through a wall the plumber was planning to demolish for a pipe run. Nobody is wrong, exactly — they just never agreed on the shape of the thing before they started cutting into it. The argument that should have happened over a two-page drawing instead happens over a torn-open wall.

In the second way, an architect draws the blueprint first. Every trade reviews it before touching a tool. The electrician can point at a wall on paper and say "that's load-bearing, I can't run conduit there" — a five-minute conversation instead of a week of rework. Once everyone signs off, each trade can start immediately, in parallel, because the blueprint tells each of them exactly what to expect from the others: where the walls will be, where the outlets go, what the plumber is going to leave behind for the electrician to route around.

Spec-first API development is the blueprint. The specification — written in RAML or OAS, it does not matter which for the argument — is drawn before a single flow is built. Consumer teams review it, argue over field names and error shapes, and reach agreement while the cost of changing their mind is still "edit a YAML file," not "redeploy a shipped service that three other teams already call." Once the spec is settled, it becomes the seed the actual implementation grows from, not a description written afterward to match whatever got built.

This lesson is about the three concrete things that process buys you, and about a piece of outdated folklore worth correcting early: that MuleSoft requires RAML. It doesn't. It never required only RAML, and today it explicitly supports both major spec languages plus AsyncAPI, with a discovery layer (Exchange) that makes the specs findable and reusable, and a scaffolding tool (APIkit) that turns the spec into working, request-validating code.

---

## What's actually happening

### The three payoffs, stated as claims you can test

Spec-first is not a stylistic preference — it is a process claim with three testable payoffs. Naming them precisely is what separates "we write specs because we're supposed to" from actually getting the benefit.

**Payoff 1 — consumers mock and start work immediately.** Once a spec is published, a consumer team does not have to wait for the provider team to finish implementing anything. They can point their client code at a mock that returns responses shaped exactly like the spec says, and start writing and testing their integration in parallel with the provider's implementation work. The provider being three sprints behind schedule no longer blocks the consumer's development.

**Payoff 2 — stakeholders argue over a cheap document, not shipped code.** A spec is cheap to change: it's a YAML or JSON file, reviewed in a pull request, no deployment involved. A shipped, integrated API is expensive to change: other teams have already built against it, and every field rename or restructuring is now a breaking-change negotiation with real coordination cost. Spec-first moves the disagreement — "should this field be called `customerId` or `custId`," "should this be one endpoint with a filter or two endpoints" — to the moment when changing your mind costs nothing, instead of the moment when changing your mind costs a migration plan.

**Payoff 3 — the implementation is scaffolded from the contract, not drifted from it.** When a tool generates the routing skeleton directly from the spec, the code's structure and the spec's structure cannot silently diverge, because the code came from the spec. Contrast this with a code-first process: someone writes the Mule flows, then writes documentation describing what they built, and over months the documentation and the actual behavior quietly drift apart because nothing forces them to stay in sync. Spec-first flips the direction of authority: the spec is the source of truth, and the code is regenerated or reconciled against it, not the other way around.

These three payoffs compound. A cheap-to-argue-over document (payoff 2) is exactly what makes early parallel work (payoff 1) safe — you're mocking against something that's already been through the fight, not something likely to change out from under you next week. And a scaffolding tool that regenerates routing from the spec (payoff 3) is what keeps the implementation honest to the document everyone agreed to, long after the original argument is forgotten.

### Correcting the RAML-is-mandatory belief

Older MuleSoft material, and a fair amount of folklore that outlived it, treats RAML as the required spec language — as if writing an OAS document instead were somehow off the golden path. That is not accurate today. **API Designer**, the spec-authoring tool inside Design Center, supports RAML 0.8, RAML 1.0, OAS 2.0, OAS 3.0, and AsyncAPI 2.0/2.6 as first-class formats. None of them is a second-class citizen bolted on for compatibility.

RAML is not deprecated. It remains genuinely strong at one thing in particular: reusable fragments — shared data types, traits, security schemes, and examples that get written once and imported into many specs (more on this in the Exchange section below). RAML was designed from the start as a modular, fragment-friendly format, and that design choice still pays off inside MuleSoft's tooling.

OAS 3.0, meanwhile, is fully supported end to end, and it is what most non-MuleSoft consumers speak. If a consuming team is not itself running Mule, OAS is the format their tools, code generators, and API clients already expect natively — it is the de facto industry-wide spec language outside the MuleSoft ecosystem. A concrete interoperability detail worth remembering: uploading an OAS 3.0 spec to Anypoint Exchange also produces a RAML rendering of it automatically. You are not choosing one format at the cost of permanently losing access to the other's tooling — publish in OAS, and a RAML view exists too.

The practical guidance, then, is not "always use RAML" or "always use OAS." It's: know what your specific consumers and your team's existing fragment library actually need, and pick accordingly. A team building for a broad audience of external, non-Mule API consumers leans OAS. A team building deeply MuleSoft-native internal APIs with a large shared fragment library already invested in RAML has a real reason to stay there. Both are supported, correct, current choices.

### Exchange as the discovery half that makes API-led real

A spec sitting in a file on someone's laptop delivers none of the three payoffs above. Nobody can review it, nobody can mock against it, and nobody downstream can find it exists. **Anypoint Exchange** is what turns a written spec into something the rest of the organization can actually use.

Exchange is a catalog of versioned, searchable assets — API specifications, connectors, templates, and fragments — each with documentation attached. Two capabilities matter most for the spec-first workflow specifically:

**A mocking service.** Once a spec is published to Exchange, Exchange can serve mock responses that match the spec's defined shapes, without any backend implementation existing yet. This is the literal mechanism behind payoff 1 — a consumer team points their code at the mock endpoint and gets back data shaped like the real thing will eventually be shaped, months before the real thing exists.

**Reusable fragments.** This is the piece that makes API-led connectivity work as an organizing discipline rather than just a naming convention across independently-drifting projects. A data type like `Customer`, a security scheme, a common error trait, an example payload — each of these can be published to Exchange once, as its own versioned asset, and then imported by reference into any number of other specs across different projects and different teams. Without this, every team that needs a `Customer` type writes its own, and six months later there are eleven different shapes of `Customer` scattered across eleven different specs, each one accurate for the project that wrote it and inconsistent with everyone else's. With shared fragments published to Exchange, there is one `Customer` definition, one team owns it, and every spec that imports it changes in lockstep when that owning team updates the definition and republishes.

```mermaid
erDiagram
    SPEC ||--o{ DATA_TYPE : imports
    SPEC ||--o{ TRAIT : imports
    SPEC ||--o{ SECURITY_SCHEME : imports
    SPEC ||--o{ EXAMPLE : imports
    SPEC }o--|| EXCHANGE_ASSET : "published as"
    DATA_TYPE }o--|| EXCHANGE_ASSET : "published as"
    TRAIT }o--|| EXCHANGE_ASSET : "published as"
    SECURITY_SCHEME }o--|| EXCHANGE_ASSET : "published as"
    EXAMPLE }o--|| EXCHANGE_ASSET : "published as"
    SPEC ||--o{ SPEC : "reused across projects"
```

Every box on the right side of that diagram — `DATA_TYPE`, `TRAIT`, `SECURITY_SCHEME`, `EXAMPLE` — is itself a versioned Exchange asset, owned by one team, imported by reference from any number of other specs. The last relationship, a spec being reused across projects, is the payoff: a `Customer` data type published once does not get copied, it gets imported, so the System API's spec, the Process API's spec, and the Experience API's spec can all point at the same versioned definition instead of each maintaining a private, slowly diverging copy.

Picture a specific case: the System API for the orders database defines a `LineItem` fragment. The Process API that assembles a customer's order history imports that same `LineItem` fragment rather than redefining it. The Experience API that shapes data for the mobile app also imports it. If a business rule changes — say, a new required `taxCategory` field — the fragment is updated once at its source, republished as a new version, and every dependent spec picks up the change deliberately, by bumping which version of the fragment it imports, rather than by someone manually hunting down every place `LineItem` got copy-pasted.

This is what "API-led connectivity" actually buys an organization beyond the three-layer diagram: not just that System, Process, and Experience APIs exist as separate deployable things, but that the vocabulary they use to describe data is shared and versioned rather than independently reinvented at each layer.

### APIkit as the loop-closer

A spec is a document. APIkit is what turns that document into a running Mule application skeleton, and — just as importantly — keeps the running application honest to the document afterward.

**APIkit scaffolds a router** from a spec. Given a RAML or OAS file, it generates a flow that dispatches each resource and method combination — `GET /orders/{id}`, `POST /orders`, and so on — to its own individual flow, already wired up and named to match the spec's paths and operations. You are not starting from a blank canvas and manually wiring an HTTP listener to a chain of choice routers matching against URL patterns by hand; the router already exists, already matches every operation the spec defines, and each operation already has its own empty flow waiting for you to fill in the actual logic.

**APIkit also validates requests against the spec at runtime.** Incoming requests that do not conform to the spec — wrong types, missing required fields, malformed payloads — are rejected before they ever reach your implementation logic. This means the spec is not merely documentation the implementation happens to resemble; it is an enforced contract that the running application actively checks against on every request.

The detail that closes the loop described in payoff 3 is this: **when the spec changes, the scaffolding changes with it.** If a new operation is added to the spec, re-running the scaffolding step produces a new flow for that operation. If an operation is removed, the corresponding flow's routing disappears. This is what keeps implementation drift structurally difficult rather than merely discouraged by convention — the router's shape is a direct function of the spec's shape, not something a developer maintains by hand and might forget to update.

APIkit's coverage today is broader than the RAML-only tooling from the Mule 3 era. **APIkit for Mule 4 is at 1.12.x** and scaffolds from RAML, OAS, AsyncAPI, GraphQL, gRPC, OData, and SOAP/WSDL contracts. SOAP gets its own separately versioned line, **APIkit for SOAP 1.7.x**, reflecting that SOAP/WSDL scaffolding has different concerns (SOAP envelopes, WSDL operations, XML schemas) from the REST-shaped RAML/OAS path.

### Putting the pieces in order

Read top to bottom, the pattern is: author a spec, get it reviewed by the people who will consume it, publish it somewhere discoverable with a working mock, scaffold real code from it, implement the logic inside the generated skeleton, and register the finished API instance so policies and governance can be applied to it. Each step depends on the one before it existing in a durable, referenceable form — which is exactly what a document has and an unshipped conversation does not.

```mermaid
flowchart TD
    A["Author spec<br/>(RAML or OAS)"] --> B["Review with<br/>consumer teams"]
    B --> C["Publish to<br/>Anypoint Exchange"]
    C --> D["Enable mock"]
    D --> E["Scaffold router<br/>with APIkit"]
    E --> F["Implement logic<br/>inside generated flows"]
    F --> G["Register API instance<br/>in API Manager"]
    B -.->|"disagreement found,<br/>edit is cheap"| A
    G -.->|"contract changes"| A
```

This loop is why payoff 2 lands where it does: the only feedback edge that costs real rework is the dotted line back from B to A, and at that point nothing has been built yet — it's a document edit. Once you cross past scaffolding, changing your mind means re-scaffolding and re-implementing, which is still far cheaper than it would have been under a code-first process, but no longer free.

Meanwhile, the mock enabled at step D lets a consumer team's work start immediately, running in parallel with the provider's own path through steps E, F, and G rather than waiting for it:

```mermaid
sequenceDiagram
    participant Provider as Provider team
    participant Exchange as Anypoint Exchange
    participant Mock as Exchange mock
    participant Consumer as Consumer team

    Provider->>Exchange: Publish spec, enable mock
    Exchange-->>Consumer: Spec + mock URL discoverable
    par Provider implements
        Provider->>Provider: Scaffold with APIkit
        Provider->>Provider: Implement flow logic
        Provider->>Provider: Deploy and register in API Manager
    and Consumer builds against the mock
        Consumer->>Mock: Call operations defined in spec
        Mock-->>Consumer: Responses shaped per spec
        Consumer->>Consumer: Write and test integration code
    end
    Provider-->>Consumer: Real endpoint ready, swap mock URL for real URL
```

Both teams are working the entire time. The consumer is not blocked on the provider's deployment schedule, and the provider is not blocked on the consumer finishing review — the spec, published once, is what let the two timelines run side by side instead of end to end.

---

## The workflow (copy this)

1. **Author the spec.** Write the RAML or OAS document for the API you're building, choosing the format based on your consumers (external/non-Mule audience leans OAS; deep internal reuse of an existing RAML fragment library leans RAML). Define the resources, operations, request/response shapes, and error responses. Where a shape already exists as a published fragment in Exchange — a shared `Customer` type, a common error trait, a security scheme — import it rather than redefining it inline.

2. **Review the spec with consumers before writing any flow logic.** Walk the document with the teams who will actually call this API. This is the step where the field-name argument, the pagination-shape argument, and the error-format argument happen — while the cost of changing course is an edit, not a rework.

3. **Publish the spec to Anypoint Exchange.** This makes the spec discoverable, versioned, and documented for anyone in the organization who needs to consume it, now or later — not just the team that happened to be in the review meeting.

4. **Turn on mocking and hand the mock URL to consumer teams.** Consumer teams start writing and testing their integration code against the mock immediately, in parallel with your implementation work, well before your backend logic exists.

5. **Scaffold the implementation with APIkit.** Run APIkit against the published spec to generate the router and the per-operation flow skeletons. Do this from the spec, not by hand-building a router that merely resembles it.

6. **Implement the logic inside each scaffolded flow.** Fill in the actual System-layer calls, transformations, and orchestration inside the flows APIkit generated. The routing and request validation are already handled for you.

7. **Register the finished API instance in API Manager.** Once the implementation is deployed, register it as a managed API instance so security and traffic policies (covered in L08) can be applied to it as a policy layer, without touching the flow logic itself.

8. **When the contract changes, change the spec first and re-scaffold.** A new field, a new operation, a deprecated resource — the spec is edited and republished first, consumers are notified through Exchange versioning, and the scaffolding is regenerated so the implementation's routing tracks the new contract rather than silently falling behind it.

---

## Produce the artifact

Complete this for one real or realistic resource — an `Orders`, `Customers`, or similar resource from a system you know.

```
# Spec-First Artifact — [Resource Name]

## Spec
Format chosen: [ ] RAML 1.0   [ ] OAS 3.0   [ ] Other: __________
Reason for choosing this format: _______________________________________________
Resources and operations defined:
  - ___________
  - ___________
  - ___________

## Reuse
Fragments imported from Exchange (or that should be published there):
  - Data type: _______________  Owned by: _______________
  - Trait / security scheme: _______________  Owned by: _______________
  - Example: _______________  Owned by: _______________
New fragment(s) this spec should publish for others to reuse:
  - _______________________________________________

## Exchange publication
Asset name: _______________________________________________
Version: _______________________________________________
Mock enabled: [ ] yes  [ ] no

## Consumer parallel-work check
Which consumer team(s) could start against the mock today: _______________________________________________
What they'd need to know from the spec to do so: _______________________________________________

## APIkit scaffold
Router generated from: [ ] RAML  [ ] OAS  [ ] AsyncAPI  [ ] GraphQL  [ ] gRPC  [ ] OData  [ ] SOAP/WSDL
One flow per operation, confirmed: [ ] yes
Request validation confirmed rejecting a malformed request: [ ] yes  [ ] not yet tested

## Change-control check
If this spec changes next month, what re-scaffolds automatically vs. what a human must manually redo:
Automatic: _______________________________________________
Manual: _______________________________________________
```

---

## Pitfalls

**Pitfall 1: Treating "spec-first" as "write documentation after you're done, but call it a spec."**
The tell: the "spec" gets written or finalized after the flows are already built and working, as a description of what was implemented. This produces documentation, not a contract — it captures whatever the implementation happened to do, including any accidental inconsistencies, rather than constraining what the implementation is allowed to do. It also throws away payoffs 1 and 2 entirely: nobody could mock against it early, and nobody argued over it while arguing was cheap.
Fix: The spec must exist, be reviewed, and be published before the first flow is scaffolded. If you catch yourself writing the spec to match code that already exists, you have inverted the process.

**Pitfall 2: Assuming RAML is mandatory or that OAS is a lesser-supported afterthought.**
The tell: choosing RAML by default "because that's the MuleSoft way," without considering that most external consumers, and most non-MuleSoft tooling, natively speak OAS. Both formats are first-class in API Designer; this is not a compatibility-mode situation.
Fix: Choose the format based on your actual consumers and your existing fragment investment, not based on outdated assumptions about which one MuleSoft "really" wants.

**Pitfall 3: Redefining shared types inline instead of importing Exchange fragments.**
The tell: a new spec defines its own `Customer` or `Order` shape from scratch, slightly different from the one three other teams already published, because nobody checked Exchange first. This is exactly the drift Exchange's fragment reuse exists to prevent, and it compounds — six months later nobody can say with confidence what a `Customer` object actually contains organization-wide.
Fix: Before defining a data type, trait, or security scheme, check whether one already exists in Exchange. Import it. If it needs to change, change it at the source and republish a new version rather than forking it silently inside your own spec.

**Pitfall 4: Hand-building the router instead of scaffolding it, "because it's basically the same thing."**
The tell: a developer writes the HTTP listener and dispatch logic by hand, referencing the spec as a guide rather than generating from it with APIkit. The router now merely resembles the spec at the moment it was written. Nothing forces it to stay that way when the spec next changes, and request validation against the spec is not automatically enforced either.
Fix: Scaffold with APIkit. If APIkit's generated structure feels wrong for your case, that's a signal the spec itself needs adjusting — fix the spec, then re-scaffold, rather than hand-diverging the code from the document.

**Pitfall 5: Publishing to Exchange without enabling the mock, and wondering why consumers "still can't start early."**
The tell: the spec is published and versioned, which is real progress, but the mocking service was never turned on, so payoff 1 — consumers building in parallel — doesn't actually materialize. Consumers are stuck reading the spec and imagining responses instead of hitting something that returns them.
Fix: Treat mock enablement as part of "publish," not an optional extra step someone can get to later.

**Pitfall 6: Skipping the consumer review because "the spec is obviously right."**
The tell: a spec is authored, published, and scaffolded without ever being reviewed by the teams who will actually call it. The disagreement that spec-first is supposed to surface cheaply — field names, pagination shape, error format — instead surfaces after implementation, at the expensive moment.
Fix: Build the review step into the process explicitly, before scaffolding. A spec nobody but its author has seen has not actually captured payoff 2.

---

## Terms used

- **Spec-first development**: Designing and agreeing on the API contract — as a written specification — before implementing the flows that fulfill it, so that review, mocking, and scaffolding all happen against the contract rather than after the fact.

- **RAML**: A spec language (currently at 1.0, with 0.8 also supported) for describing REST-shaped APIs, notably strong at reusable fragments — shared data types, traits, security schemes, and examples that can be imported across multiple specs.

- **OAS (OpenAPI Specification)**: A spec language, currently supported at 2.0 and 3.0, for describing REST-shaped APIs, and the format most widely spoken by non-MuleSoft API tooling and external consumers.

- **AsyncAPI**: A spec language (2.0 and 2.6 supported) for describing event-driven and asynchronous message-based APIs, distinct from the request/response shape RAML and OAS describe.

- **API Designer**: The spec-authoring tool inside Design Center, where RAML, OAS, and AsyncAPI documents are written and edited.

- **Anypoint Exchange**: The catalog of versioned, searchable API assets — specifications, connectors, templates, and fragments — with attached documentation, and the mechanism through which specs become discoverable and mockable across an organization.

- **Fragment**: A reusable piece of a spec — a data type, trait, security scheme, or example — published once to Exchange as its own versioned asset and imported by reference into other specs, so a shared concept like `Customer` has one canonical definition instead of being redefined independently in every project.

- **Mocking service**: A capability of Exchange that serves responses shaped according to a published spec's definitions, without any backend implementation existing, letting consumer teams build and test against realistic response shapes before the provider's implementation is done.

- **APIkit**: The MuleSoft tooling that scaffolds a Mule application — specifically, a router that dispatches each resource/method operation to its own flow, plus request validation against the spec — directly from a published RAML, OAS, AsyncAPI, GraphQL, gRPC, OData, or SOAP/WSDL contract.

- **Scaffolding**: The generation of application structure (here, the APIkit router and per-operation flows) directly from a specification, so that structural changes to the spec can be reflected in the generated code rather than relying on a developer to manually keep the two in sync.

---

## Going deeper

**Read:** L02 (API-Led Connectivity: System, Process, Experience) before or alongside this lesson if you haven't already — the three-layer model is what makes Exchange's fragment reuse meaningful in the first place. A shared `Customer` fragment matters precisely because System, Process, and Experience APIs all need to agree on what a customer looks like without redefining it independently at each layer.

**Practice:** Take one existing REST endpoint you have access to — in a personal project, a public API, or a work system — and write a RAML or OAS spec describing it as if it didn't exist yet. Notice which details you're forced to make explicit (error response shapes, required vs. optional fields, status codes for each failure mode) that were previously left as tribal knowledge or discovered only by reading the implementation.

**Compare formats deliberately:** Write the same small resource — three or four operations — once in RAML and once in OAS 3.0. Notice where RAML's fragment/trait mechanics feel more natural and where OAS's structure feels more natural. This is a better way to internalize the tradeoff than reading a feature comparison table.

**Bridge to L06:** Once a spec is published and scaffolded, the empty flows APIkit generated need real logic behind them — and that logic is where connectors, and specifically the System layer's job of unlocking data from systems of record, come in. L06 picks up exactly where the scaffolded-but-empty flow from this lesson's workflow leaves off, including the reality that some of those systems of record still only speak SOAP.
