# API-Led Connectivity: System, Process, Experience

> The organising spine — decomposing the integration layer by rate of change and audience so reuse becomes structurally possible.

**Tier:** Beginner
**Lesson handle:** For one real requirement, decompose it into named Experience, Process and System APIs, and for each System API name the second consumer. If you can't name one, say so — that finding is the whole point.

---

## Intuition

Picture a hospital. Patients don't walk into a lab and demand blood work directly from the technician running the centrifuge — there's a chain. A nurse draws the sample and hands it to the lab. The lab produces a raw result: a number, a unit, a reference range, nothing more. That raw result then goes to different destinations depending on who's asking. The attending physician gets it folded into the patient's full chart alongside vitals and history, because she's making a treatment decision. The patient portal gets a simplified version with a plain-language flag ("normal" / "see your doctor"), because a patient doesn't need clinical jargon. A research study pulling anonymized data across a thousand patients gets yet another shape — stripped of identity, bucketed into ranges.

Notice what's stable here and what isn't. The lab's raw result — the actual chemistry of the blood — barely changes. The machine that measures it might get replaced every five years; the measurement itself, the truth about what's in the vial, is the same regardless of who wants to know. But the *presentations* of that result change constantly and independently: the doctor's chart UI gets redesigned every year, the patient portal ships a new mobile app every quarter, the research study's format is whatever the current grant requires. If the lab tried to bake "what the patient portal wants to show" into its raw result — say, by having the centrifuge literally output the word "normal" instead of a number — it would break the moment the portal's threshold logic changed, and it would be useless to the doctor and the researcher who need the actual number.

This is the whole idea behind **API-led connectivity**. It's not a diagram style or a naming convention for its own sake — it's a recognition that different parts of an integration change at wildly different speeds, for different reasons, driven by different people, and that pretending they're all one thing is what causes the pain. A system of record (the lab) changes slowly, on its own institutional timeline. A business process (interpreting the result in context) changes at a business's pace. A channel (the patient's phone screen) changes at the pace of product design, which is the fastest clock of the three. **API-led connectivity partitions the integration layer into three tiers — System, Process, Experience — precisely along those three different clocks.** Once you see that the layering is a change-rate argument and not a bureaucratic mandate, every rule that follows from it stops being arbitrary.

---

## What's actually happening

### The three layers, defined by what they actually do

**System APIs unlock data from a system of record.** A system of record is wherever the actual truth lives — a Salesforce org, an Oracle database, a mainframe that's been running since 1994, a SaaS billing platform. That system has its own native reality: its own schema, its own protocol (SOAP, a proprietary binary format, whatever), its own quirks that make sense only to the two people who set it up originally. A System API's entire job is to stand in front of that reality and expose a clean, stable, well-named contract that hides all of it. Call it `GET /accounts/{id}`, get back JSON with sensible field names — regardless of whether behind that endpoint is a REST-friendly modern database or a WSDL-speaking mainframe held together with duct tape. The System API is intentionally boring. It doesn't interpret, it doesn't combine, it doesn't reshape for a particular audience — it unlocks. And because it's tied to a system that itself changes slowly (nobody re-architects the billing mainframe every sprint), **the System API changes slowly too.** That slowness is not a limitation; it's the point. Stability is what makes it safe for many things to depend on it.

**Process APIs orchestrate across System APIs to express a business process.** A business process is a sequence of things that have to happen together to accomplish something the business cares about: "onboard a new customer" touches the CRM, the billing system, and identity/access management, in some order, with some rules about what happens if one step fails. None of those three systems know about each other, and none of them should have to. The Process API is the layer where that orchestration logic lives — it calls the CRM System API, then the billing System API, then the identity System API, and it owns the sequencing, the error handling for a mid-process failure, and the definition of what "onboarded" actually means as a composed outcome. Critically, a Process API is **deliberately channel-agnostic**. "Onboard a customer" means the same thing whether the request originated from a web signup form, a mobile app, or a partner's backend calling in on their behalf. The Process API must not know or care which one it is — the moment it starts making decisions based on "well, if it's the mobile app, do X," that channel-awareness has leaked into a layer that's supposed to be process-only, and channel changes will now force Process API changes too.

**Experience APIs reshape a process for exactly one consumer.** This is the layer that faces outward, and it exists because different consumers need genuinely different shapes of the same underlying capability. The mobile app wants a lean, chatty-network-friendly aggregate because cellular connections are slow and unreliable — one call that returns everything the home screen needs. The web portal wants something closer to what its component tree expects. A partner integration wants a flat, CSV-adjacent shape because that's what their legacy system can parse. Each of these is a separate Experience API, purpose-built for its one consumer, and — this is the important part — **it's supposed to change constantly**, because it's downstream of product design decisions, and product design is the fastest-moving part of any organization. A new screen ships, the Experience API for that screen ships with it. Nobody should flinch when an Experience API changes weekly; that's the layer doing its job.

### The real content: partition by rate of change and audience

Say the actual claim in plain words, because it's easy to let it slide into "three layers because MuleSoft says so": **the model exists to separate things by how fast they change and by who they're for, and that separation is what makes reuse structurally possible.** Reuse doesn't happen because someone drew a nice box diagram. It happens because the thing being reused is stable enough to sit still while other things move around it. A System API can be depended on by many Process APIs precisely because it changes slowly — if it moved as fast as the mobile app's screens do, nobody could safely build on it, and every consumer would end up coupling tightly to its current shape just to survive the next change.

That's what licenses the fan-out shape you'll see in real architectures: many Experience APIs sitting on top of one Process API, and many Process APIs sitting on top of one System API. The mobile Experience API and the web Experience API can both call the same "customer onboarding" Process API without either one polluting it, because the Process API was built to be channel-agnostic from the start. And that one Process API can call the same "salesforce-accounts" System API that a completely different Process API — say, "generate quarterly renewal report" — also calls, because the System API never took on any assumption about which business process was asking.

Layer by rate of change, and you get a stack where the fast-moving, cheap-to-change layer (Experience) sits on top, absorbing all the volatility, while the slow-moving, expensive-to-change layer (System) sits at the bottom, staying still. That's a deliberate shock absorber. Without it, every UI redesign would ripple all the way down into the mainframe integration, and every mainframe quirk would leak all the way up into the mobile app.

Here is the full shape, drawn out with concrete named APIs and the systems they back onto — including the SOAP mainframe every real enterprise integration eventually has to face:

```mermaid
flowchart TD
  M["Mobile app"] --> EA1["Experience API<br/>mobile-customer-360"]
  W["Web portal"] --> EA2["Experience API<br/>web-account-summary"]
  PT["Partner backend"] --> EA3["Experience API<br/>partner-order-status"]

  EA1 --> PA1["Process API<br/>customer-onboarding"]
  EA2 --> PA1
  EA1 --> PA2["Process API<br/>order-fulfillment"]
  EA3 --> PA2

  PA1 --> SA1["System API<br/>salesforce-accounts"]
  PA1 --> SA2["System API<br/>billing-ledger"]
  PA2 --> SA2
  PA2 --> SA3["System API<br/>legacy-inventory<br/>(SOAP mainframe)"]

  SA1 --> DB1[("Salesforce org")]
  SA2 --> DB2[("Billing database")]
  SA3 --> DB3[("Mainframe, WSDL contract")]

  classDef exp fill:#e8f0fe,stroke:#4285f4
  classDef proc fill:#fef7e0,stroke:#f9ab00
  classDef sys fill:#e6f4ea,stroke:#34a853
  class EA1,EA2,EA3 exp
  class PA1,PA2 proc
  class SA1,SA2,SA3 sys
```

Read this diagram for what it proves, not just what it shows: `billing-ledger` has two callers already (`customer-onboarding` and `order-fulfillment`), which is reuse actually happening, not claimed. `salesforce-accounts` has one caller so far — a legitimate state, but exactly the situation where you'd write down "no second consumer identified yet" rather than pretend otherwise. And `legacy-inventory` proves the point of the whole model: whatever WSDL horror lives behind that box, `order-fulfillment` only ever sees a clean System API contract. The mainframe could be replaced entirely and, as long as the System API's contract stays the same, nothing above it would need to change.

### A decision tree for placing a requirement

When a new requirement or a request for "just add this field" lands, use this to decide which layer it actually belongs to:

```mermaid
flowchart TD
  A["A requirement or field request arrives"] --> B{"Is this raw data<br/>or capability from a<br/>single system of record?"}
  B -->|Yes| C{"Does it only make sense<br/>for one specific consumer?"}
  C -->|Yes| D["STOP — this is Experience-layer logic.<br/>Do not add it to the System API."]
  C -->|No, general-purpose| E["System API concern<br/>name it the way your domain would,<br/>not the way the source system does"]

  B -->|No| F{"Does it require combining<br/>or sequencing more than<br/>one System API?"}
  F -->|Yes| G{"Does the logic depend on<br/>which channel/consumer is calling?"}
  G -->|Yes| H["STOP — channel-awareness<br/>does not belong in a Process API.<br/>Push it up to Experience."]
  G -->|No| I["Process API concern<br/>orchestration, business-process error handling"]

  F -->|No| J{"Is this about reshaping<br/>a response for one<br/>consumer's screen/format?"}
  J -->|Yes| K["Experience API concern"]
  J -->|No| L["Reconsider — this may not be<br/>an API-led concern at all"]
```

To make the rate-of-change argument concrete, here's what each layer's contract history actually looks like over time — the reason reuse becomes possible at all:

```mermaid
stateDiagram-v2
  [*] --> SystemStable
  SystemStable: System API contract<br/>stable for years<br/>changes only when the<br/>source system itself changes
  SystemStable --> SystemStable: many consumers build<br/>on this without fear

  [*] --> ProcessSteady
  ProcessSteady: Process API contract<br/>changes on a business-process cadence<br/>quarters, not days
  ProcessSteady --> ProcessSteady: several Experience APIs<br/>build on this safely

  [*] --> ExperienceVolatile
  ExperienceVolatile: Experience API contract<br/>changes on a product-release cadence<br/>weeks, sometimes days
  ExperienceVolatile --> ExperienceVolatile: absorbs the volatility<br/>so nothing below it has to
```

The three states aren't ranked by importance — they're ranked by how often they're allowed to move. A System API that changed as often as an Experience API would be unbuildable-on; nobody could depend on it. An Experience API that changed as rarely as a System API would mean the mobile team waiting months for a UI tweak. Layering by rate of change is what lets the slow thing stay still while the fast thing moves freely on top of it.

### The classic contamination failure

Here is the failure mode that every experienced MuleSoft engineer has either caused once or watched someone else cause: a deadline is looming, a consumer needs one specific field or one specific shape, and instead of adding it at the Experience layer where it belongs, someone pushes it down into the System API because "it's faster, we're already in that flow, just add the field there."

This feels harmless in the moment. It is not. The System API's entire value proposition was that it's a stable, general-purpose, consumer-agnostic contract. The instant it grows a field that only makes sense for one mobile screen — say, a pre-formatted display string that matches that screen's exact typography needs, or a boolean flag that only that one Experience API's business rule cares about — it has silently stopped being a System API and become a point-to-point link with extra hops in the middle. It still *looks* like API-led connectivity, because the diagram still has three boxes and arrows between them. But architecturally, you now have a direct coupling between one mobile screen and the mainframe's contract, wearing a disguise. The next team that tries to build a second consumer on that System API discovers a field that doesn't apply to them, has to guess whether it's safe to ignore, and eventually asks someone what it's for — and the honest answer is "the mobile team needed it in Q2 2024 and nobody moved it back out." Multiply that by a few years and a few teams, and the System API is a graveyard of one-off asks, none of them documented, none of them safe to remove because nobody's sure who still depends on them.

The fix is not clever. It's discipline: when a request for a shape or a field arrives, ask which layer actually owns that concern before writing any code. A display format is an Experience concern. A business rule about how two systems combine is a Process concern. Raw data straight from the system of record, named honestly, is a System concern. If the answer is "this only makes sense for one consumer," it does not belong below the Experience layer, full stop — no matter how much closer to done it would make you feel to add it there.

### Three layers is a starting point, not a law

It's worth saying honestly, the way MuleSoft's own material does, that the three-layer model is a *default*, not a mandate. Not every integration need earns the full stack. If a requirement has exactly one consumer and no credible second one on the horizon, and no meaningful protocol translation or governance need, building all three layers is pure ceremony — you're maintaining three deployable artifacts, three sets of tests, three things to version, for a chain that will only ever be called by the one thing it was built for. A thinner design — a System API alone, or even a direct integration with no API-led scaffolding at all — is the honest answer in that case, and it's a legitimate one. The discipline isn't "always build three layers." It's "know which layer any given piece of logic belongs to, and don't build layers you can't justify." A two-layer design (System + Experience, skipping Process because there's no real orchestration happening) is common and fine when the business process really is trivial. What's not fine is building three layers reflexively and then contaminating the System layer anyway because the process never actually got designed to be reusable.

---

## The workflow (copy this)

Use this whenever a new requirement arrives and you need to decide where each piece of logic lives.

1. **State the requirement in plain business language.** Not "call this endpoint" — what is the actual outcome someone wants? ("Show a customer their open orders and their current balance.")

2. **Identify the systems of record involved.** Which backend systems actually hold this data? List them by name (order system, billing system, whatever they are).

3. **For each system of record, ask: does a System API already exist that exposes this cleanly?** If yes, use it. If no, that's a System API you need to design — and design it as if you don't yet know who's asking, because eventually someone else will be.

4. **Ask whether any orchestration is needed across those systems.** If the requirement needs data or logic from more than one System API combined into one coherent outcome, that combination is a Process API's job. If it's genuinely a single System API's data with no combination logic, you may not need a Process layer at all — say so.

5. **Ask who's actually asking, and what shape they need.** This is the Experience layer. Name the specific consumer (mobile app, web portal, partner) and design the response shape for exactly that consumer's needs — not a generic "everything the process could produce."

6. **Before adding any field, ask which layer owns it.** Display formatting, consumer-specific booleans, and channel-aware branching belong at Experience. Cross-system business rules belong at Process. Anything that's really just "what does the source system say" belongs at System, named the way your domain would name it — not the way the source system happens to spell it.

7. **Name the second consumer of every System API you build.** If you can't name one — not vaguely, an actual second real or credible use — write that down honestly. It doesn't mean don't build it; it means you're choosing to build ahead of a reuse claim that hasn't materialized yet, and you should know that's what you're doing.

---

## Produce the artifact

Take one real requirement you understand well — from work, from a side project, or the hospital-style example above adapted to something concrete. Decompose it on paper using this shape:

```
Requirement: <plain-language description of what someone wants>

Experience API(s):
  - <name>, consumer: <who calls this>, shape: <what makes this shape specific to that consumer>

Process API(s):
  - <name>, orchestrates: <which System APIs, in what order>, owns: <what business rule or error handling lives here>
  (or: "no Process API — this Experience API calls a System API directly because there is no real orchestration")

System API(s):
  - <name>, backs onto: <actual system of record>, hides: <what native quirk/protocol/schema this contract conceals>
  - second consumer: <name it, or write "none identified — building ahead of reuse">
```

Fill this in honestly, including the uncomfortable blank. The value of the artifact isn't in producing three tidy boxes — it's in forcing the "second consumer" question onto paper where it can't be quietly skipped.

---

## Pitfalls

**Pitfall 1: Treating the three layers as mandatory ceremony.** The tell: every integration, no matter how small, gets a System API, a Process API, and an Experience API, even when there's exactly one consumer and no orchestration happening. This produces three deployable artifacts to maintain, version, and monitor for what could have been one thin API. The fix: apply the workflow above and let the actual shape of the requirement decide how many layers earn their keep. A single-consumer, no-orchestration need can legitimately be a System API alone, or not API-led at all.

**Pitfall 2: Contaminating a System API with a consumer-specific field.** Covered above in depth because it's the single most common real-world failure — but the tell to watch for specifically is a sentence like "we're already in that flow, let's just add it there" said about a System API. That sentence should trigger a stop, not a shrug.

**Pitfall 3: Letting a Process API become channel-aware.** The tell: a Process API's logic contains a branch like "if the caller is the mobile app, do X, otherwise do Y." The moment a Process API needs to know who's calling, it has absorbed an Experience-layer concern, and it will now need to change every time a new channel is added — defeating the entire reason orchestration logic was pulled out of the Experience layer in the first place. The fix: push channel-specific branching back up into the Experience layer, where each consumer's Experience API calls the same channel-agnostic Process API and does its own shaping on the response.

**Pitfall 4: Skipping the "second consumer" question because the deadline is tight.** The tell: a System API gets built, shipped, and nobody ever asks who else might call it — not because the answer was considered and found to be "nobody," but because the question never got asked. Months later a second team needs the same data, discovers the System API exists, and finds it's shaped so specifically around the first consumer's needs that reusing it means either fighting its contract or building a duplicate. The fix: ask the question every time, even under deadline pressure, and write the answer down — "none identified" is an acceptable, honest answer; "never asked" is not.

**Pitfall 5: Confusing "System API" with "thin wrapper over the source system's exact schema."** The tell: a System API's field names, nesting, and structure are just the source database's column names and table relationships with a REST wrapper slapped on. This isn't abstraction, it's a proxy — every quirk of the source system (its historical naming decisions, its normalization choices, its NULL-handling conventions) leaks straight through to every consumer. The fix: design the System API's contract the way your domain would name and shape things, and let the connector-level code (the part that actually talks to the source system) do the work of translating between that clean contract and the source's messy reality. That translation work is the abstraction — skipping it is skipping the actual job of the layer.

**Pitfall 6: Building the Process layer around one specific business process's edge case.** The tell: a Process API named `customer-onboarding` has a special branch for one particular partner's unusual onboarding flow, hardcoded by name. This is the Process-layer version of contamination — a single caller's specific need has leaked into logic meant to represent the general business process. The fix: the Process API should express the process in its general form; a partner-specific variation belongs either in that partner's own Experience API (shaping the request/response around the general process) or, if the variation is deep enough to be its own process, as its own named Process API rather than a branch bolted onto an existing one.

---

## Terms used

- **API-led connectivity**: MuleSoft's organizing principle for structuring an integration layer into System, Process, and Experience API tiers, partitioned by rate of change and by audience.

- **System API**: An API that unlocks data or capability from a single system of record and hides that system's native protocol, schema, and quirks behind a stable, consumer-agnostic contract. Changes at the rate the underlying system changes — typically slowly.

- **System of record**: The authoritative source where a given piece of data actually lives — a database, a SaaS platform, a mainframe. The "truth," as distinct from any presentation or copy of it.

- **Process API**: An API that orchestrates calls across one or more System APIs to express a business process. Deliberately channel-agnostic — it must not vary its behavior based on which consumer or channel originated the request.

- **Experience API**: An API that reshapes a Process API (or, in thinner designs, a System API) for exactly one specific consumer or channel — a mobile app, a web portal, a partner integration. Changes fastest, because the channels it serves change fastest.

- **Rate of change**: How frequently a given layer's contract needs to change, driven by how frequently the thing it represents changes — a system of record (slow), a business process (moderate), a UI or channel (fast). The organizing axis behind API-led connectivity.

- **Reuse**: The property of an API being genuinely called by more than one consumer. The core justification for building a System or Process API rather than a point-to-point integration; tested by naming the second consumer.

- **Contamination**: The failure of pushing a consumer-specific field, shape, or business rule down into a layer that's supposed to be general-purpose (most classically, into a System API), which silently converts a reusable asset back into a disguised point-to-point link.

- **Channel-agnostic**: A property of a Process API — its behavior and output must not depend on which channel or consumer originated the call. Any channel-specific logic belongs at the Experience layer instead.

- **Fan-in / fan-out**: The shape that results from correct layering — many Experience APIs fanning in to fewer Process APIs, and many Process APIs fanning in to fewer System APIs (fan-out when read top-down). This shape is what reuse looks like structurally.

---

## Going deeper

**Read:**
- MuleSoft's own API-led connectivity material is explicit that the three-layer model is a starting point, not a hard rule — worth reading directly for the nuance around when to deviate, rather than relying on secondhand summaries that flatten it into a mandate.
- Rung 5 of this guide picks up where the contract for each of these layers actually gets written and published (RAML/OAS, Anypoint Exchange). Rung 6 covers what a System API looks like when the system of record behind it speaks SOAP.

**Practice:**
- Take a real system you already know — from work or a side project — and do the decomposition exercise from "Produce the artifact" above for one real feature. Write down the second consumer of each System API you'd design. If the honest answer is "none," notice how that feels, and decide deliberately whether you'd still build the layer or build thinner.
- Find an existing API in any codebase you have access to (even one that has nothing to do with MuleSoft) and ask: which of the three layers does this actually belong to, based on what it does, not what it's named? Many APIs mix concerns across layers without anyone having noticed, and spotting that is the whole skill this lesson is teaching.

**Bridge to Rung 3:**
Once the three layers are a clear mental model, the next question is mechanical: what does building a Mule application to implement any one of these layers actually look like — what's a flow, what's the Mule event, what happens to your payload as it moves through processors. Rung 3 opens that up, using the same layered thinking as the backdrop for why a System API's flow looks different in intent (even if similar in mechanics) from an Experience API's flow.
