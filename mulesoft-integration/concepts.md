# MuleSoft & API-Led Integration — Concepts

This is the route up. The order is not arbitrary: you cannot judge an integration architecture until you can build one, you cannot build one until you can transform data and talk to a legacy endpoint, and you cannot do any of it usefully until you understand *why* an integration layer exists at all. So the ladder starts with the problem (sprawl), installs the organizing model (API-led), then works down into mechanism (flows, DataWeave, contracts, connectors), then up through the things that separate a demo from production (reliability, policy, operations), and ends at the judgment call — including the judgment to not use this at all.

Two things are deliberately *not* taught here. REST fundamentals and alternative contract paradigms live in [../api-design-beyond-rest/_index.md](../api-design-beyond-rest/_index.md). The partner-facing side of integration — webhooks, third-party API consumption, customer onboarding — lives in [../customer-facing-integrations/_index.md](../customer-facing-integrations/_index.md). This guide is about the internal enterprise layer: your systems of record, your legacy, your platform.

A version note that saves you months: **Mule 4 is the current line and Mule 3 is end of life.** Roughly half of the MuleSoft material on the open internet is Mule 3 — MEL expressions, inbound/outbound properties, `exception-strategy` — and none of it applies. Mule 4 replaced MEL with DataWeave as the single expression language and replaced exception strategies with typed error handlers. If a tutorial mentions inbound properties, close the tab.

---

## 1. [Beginner] The Integration Problem and Why a Layer Appears

**Cluster: Point-to-point sprawl, and the tier that forms in response.**

Start with the arithmetic, because it is the whole argument. Wire systems directly to each other and the number of connections trends toward N(N−1)/2. Six systems is fifteen links. But the count understates the damage: each link is a *private contract* — its own authentication, its own payload format, its own retry semantics, its own undocumented assumption about what happens at 2am when the mainframe batch window opens. Nobody owns the set. Nothing is reusable, because each link was shaped for exactly one consumer. And every link is a change-coupling: touch the order schema and you have to find every one of the seven consumers who parse it, none of whom are listed anywhere.

The response is a deliberate **integration layer**: a tier whose job is connectivity, transformation, routing and governance, so that endpoints stop knowing about each other. That is a structural claim, not a product claim — the layer can be an ESB, a set of APIs, an event backbone, or a mesh. MuleSoft is one opinionated implementation of it: a **runtime** (Mule) that executes integration applications, plus **Anypoint Platform**, which is where those applications are designed, catalogued, governed, deployed and monitored. Hold both halves in mind. Most of the value people attribute to "MuleSoft" is the platform's discovery, policy and operations story, not the runtime's ability to move bytes.

```mermaid
flowchart LR
  subgraph P2P["Point-to-point sprawl"]
    A1["CRM"] --- B1["ERP"]
    A1 --- C1["Billing"]
    A1 --- D1["Mobile app"]
    B1 --- C1
    B1 --- D1
    C1 --- D1
    B1 --- E1["Mainframe (SOAP)"]
    A1 --- E1
    C1 --- E1
  end

  subgraph LAYER["With an integration layer"]
    A2["CRM"] --> L["Integration layer<br/>(connect, transform, route, govern)"]
    B2["ERP"] --> L
    C2["Billing"] --> L
    E2["Mainframe (SOAP)"] --> L
    L --> D2["Mobile app"]
    L --> F2["Partner"]
  end

  P2P -.->|"the cost that forces the change"| LAYER
```

**Handle:** Draw your own organisation's real connections — every system, every direct link you know about, including the cron job that SFTPs a CSV. Count the edges. For three of them, write down who owns the contract and what would break if the source schema changed. The discomfort you feel doing this is the entire motivation for the rest of the ladder.

---

## 2. [Beginner] API-Led Connectivity: System, Process, Experience

**Cluster: The organising spine — decomposition by rate of change and audience.**

An integration layer without an organising principle just relocates the spaghetti. **API-led connectivity** is MuleSoft's principle, and it partitions the layer into three named tiers.

**System APIs** unlock data from a system of record and hide its native reality — the Oracle schema, the Salesforce object model, the SOAP envelope — behind a stable, clean contract. They are canonical and boring on purpose, and they change at the rate the underlying system changes, which is slowly. **Process APIs** orchestrate across multiple System APIs to express a business process: "onboard a customer" touches CRM, billing and identity, and that composition is the Process API's whole reason to exist. They are deliberately channel-agnostic — a Process API must not know whether the caller is a phone or a partner. **Experience APIs** reshape a process for exactly one consumer: the mobile app's chatty-network-friendly aggregate, the partner's flat CSV-ish contract, the web front end's exact screen payload. They change fastest, because channels change fastest.

The real content of the model is that **it separates things by rate of change and by audience**, which is what makes reuse possible: many Experience APIs can sit on one Process API, and many Process APIs on one System API. The classic failure is contamination — pushing a mobile-specific field into a System API — which silently converts your reusable asset back into a point-to-point link with more steps. MuleSoft's own material is explicit that three layers is a starting point, not a law; a two-layer or even one-layer design is legitimate when it's honest.

```mermaid
flowchart TD
  M["Mobile app"] --> EA1["Experience API<br/>mobile-customer-360"]
  W["Web portal"] --> EA2["Experience API<br/>web-account"]
  PT["Partner"] --> EA3["Experience API<br/>partner-orders"]

  EA1 --> PA1["Process API<br/>customer-onboarding"]
  EA2 --> PA1
  EA3 --> PA2["Process API<br/>order-fulfilment"]
  EA1 --> PA2

  PA1 --> SA1["System API<br/>salesforce-accounts"]
  PA1 --> SA2["System API<br/>billing-db"]
  PA2 --> SA2
  PA2 --> SA3["System API<br/>legacy-inventory (SOAP)"]

  SA1 --> S1[("Salesforce")]
  SA2 --> S2[("Billing DB")]
  SA3 --> S3[("Mainframe WSDL")]

  classDef exp fill:#e8f0fe,stroke:#4285f4
  classDef proc fill:#fef7e0,stroke:#f9ab00
  classDef sys fill:#e6f4ea,stroke:#34a853
  class EA1,EA2,EA3 exp
  class PA1,PA2 proc
  class SA1,SA2,SA3 sys
```

**WHY this order:** you meet the layers before you meet the tooling because every subsequent decision — where a transformation lives, which flow owns a retry, which API gets a rate-limit policy — is answered by "which layer is this?" Learning Studio first produces engineers who build one enormous flow and label it API-led afterwards.

**Handle:** Take one real requirement ("the app should show a customer's open orders and outstanding balance"). Decompose it into named Experience, Process and System APIs. Then, for each System API, write the second consumer you'd expect. If you can't name one, say so honestly — that's a real finding, and rung 10 comes back to it.

---

## 3. [Novice] Anatomy of a Mule 4 Application

**Cluster: The event, the processors, and the two IDEs.**

Now the mechanism. A Mule application is a set of **flows**. A flow begins with a **source** — most often an HTTP Listener, sometimes a scheduler, a JMS consumer, or a file watcher — and the source creates a **Mule event**. That event is the single thing that travels through the flow, and it has three parts you must be able to name cold: the **payload** (the data), **attributes** (metadata about it — HTTP method, headers, query params, filename, record count), and **variables** (values you set yourself and carry along). Every processor takes an event and returns an event; most replace the payload. That is why "where did my data go?" is the beginner's constant question and why `vars` exist: if you'll need a value after the next processor overwrites the payload, put it in a variable.

Structurally you have flows (with a source), **subflows** (inline, synchronous, inherit the caller's error handling), and **private flows** (no source, callable via Flow Reference, can have their own error handling). Routing comes from **Choice** (conditional branch), **Scatter-Gather** (parallel fan-out, joins all results), and **For Each** / **Parallel For Each** (iterate a collection). Every condition and expression in Mule 4 is DataWeave — there is exactly one expression language, which is the next rung.

On tooling, the landscape shifted and older curricula are wrong about it. **Anypoint Studio** is the Eclipse-based desktop IDE, still shipping and supported (7.27.0, July 2026, requires JDK 17, bundles a Mule 4.12.x runtime, builds apps targeting 4.6.x–4.12.x). **Anypoint Code Builder** is the VS Code–based IDE, delivered as the Anypoint Extension Pack, and MuleSoft positions it as the go-forward primary IDE. Both are first-party and current; Studio has not been announced as retiring. The browser-hosted Cloud IDE beta is being retired in August 2026, so ACB in practice means the desktop VS Code extension.

```mermaid
sequenceDiagram
  participant C as Client
  participant L as HTTP Listener (source)
  participant V as Set Variable
  participant T as Transform (DataWeave)
  participant DB as Database Connector
  participant R as Response

  C->>L: POST /orders with JSON body
  Note over L: creates Mule event<br/>payload = body<br/>attributes = headers, method, queryParams
  L->>V: event
  Note over V: vars.correlationId set<br/>payload unchanged
  V->>T: event
  Note over T: payload replaced by<br/>the DataWeave result
  T->>DB: event
  DB-->>T: payload replaced by query result
  Note over T,R: original body is gone unless<br/>you stored it in a var
  R-->>C: 201 with final payload
```

**WHY this order:** the event model has to land before DataWeave, because DataWeave expressions read `payload`, `attributes` and `vars` — if you don't know what those are or when they're overwritten, every transformation is guesswork.

**Handle:** Build a three-processor flow (listener → set variable → transform) and, at each step, write down what payload, attributes and vars contain. Then deliberately break it: reference the original request body *after* a Transform and observe the failure. Fix it with a variable.

---

## 4. [Novice] DataWeave as a Language, Not a Mapping GUI

**Cluster: A functional transformation language that happens to have a visual editor.**

This is the rung where MuleSoft engineers separate. The Transform Message component shows a drag-and-drop mapping surface, and it is a trap if you stop there: it is an *editor over DataWeave source*, and the source is a full functional language. Treat it as a language from day one.

Every script has a **header** (`%dw 2.0`, `output application/json`, plus `import`s, `var`s and `fun`s) and a **body** — a single expression that produces the output. The core is small and composable: selectors (`payload.customer.name`, `.*items`, `.."deep"`), the higher-order functions `map`, `filter`, `reduce`, `groupBy`, `orderBy`, `pluck`, `distinctBy`, conditional expressions (`if/else`, `match/case`), and coercion (`as Number`, `as Date {format: ...}`). Beyond that: user-defined functions with `fun`, custom types, modules in the standard library (`dw::core::Strings`, `dw::core::Arrays`, `dw::core::Binaries`), and `import` for your own reusable libraries.

The insight that makes format-conversion stop being a list of separate skills: DataWeave reads any supported format into a **canonical internal model**, and writes that model out in any supported format. JSON→XML, CSV→JSON, Java→JSON are not different techniques; they are the same transformation with a different `output` directive. Once you see that, XML namespaces and CSV headers become configuration, not obstacles.

DataWeave versions track the Mule minor version — DataWeave 2.12.0 ships with Mule 4.12.0, 2.11.x with Mule 4.11. Recent additions worth knowing: 2.12 introduced `private`, `internal` and `@VisibleTo` annotations so shared DataWeave libraries can have a real public surface instead of exposing everything; 2.11 made Base64 encode/decode stream in chunks rather than loading whole payloads into memory, which matters the moment your payloads are large.

**WHY this order:** DataWeave sits before contracts and connectors because it is the thing you will spend the most keystrokes on, and because a spec-first workflow (rung 5) only pays off if you can actually satisfy the contract's shape without fighting the tool.

**Handle:** Take one non-trivial mapping — nested arrays, a lookup, a conditional field, a date reformat — and implement it three times: once by dragging in the GUI, once by hand-writing the same script, once refactored so the repeated logic is a `fun` in the header. Then change the output to XML by editing only the `output` line. Time yourself; the third version is what fluency feels like.

---

## 5. [Intermediate] Spec-First Development: Contracts Before Flows

**Cluster: The specification is the artifact under review, not a byproduct.**

Spec-first means the API contract is written, reviewed and published *before* an implementation exists. That is a process claim with three concrete payoffs: consumers can mock and start building immediately, the contract is what stakeholders argue about (cheaply, in a document) instead of what they discover after the code ships, and the implementation can be generated from it rather than drifting from it.

MuleSoft supports both major spec languages as first-class citizens, and any curriculum telling you RAML is mandatory is out of date. **API Designer supports RAML 0.8, RAML 1.0, OAS 2.0, OAS 3.0, AsyncAPI 2.0 and 2.6.** RAML is not deprecated and remains excellent at reusable fragments; OAS 3.0 is fully supported end to end and is what most non-MuleSoft consumers already speak. Upload an OAS 3.0 spec to **Anypoint Exchange** and it gets a RAML rendering alongside it.

**Exchange** is the discovery half of the story and the part that makes API-led real rather than decorative. A published spec is a versioned, searchable asset with documentation and a mocking service; reusable **fragments** — data types, traits, security schemes, examples — are published once and imported across specs, which is what stops every project redefining `Customer` slightly differently.

**APIkit** closes the loop by scaffolding a Mule application from the contract: it generates a router that dispatches each resource/method to its own flow and validates requests against the spec, so a contract change surfaces as a scaffolding change rather than silent drift. APIkit for Mule 4 (1.12.x as of Aug 2026) covers RAML, OAS, AsyncAPI, GraphQL, gRPC, OData and SOAP/WSDL; **APIkit for SOAP** is separately versioned (1.7.x) and is how you expose a WSDL contract — which sets up the next rung.

```mermaid
flowchart TD
  A["Write spec<br/>RAML 1.0 or OAS 3.0"] --> B["Review with consumers<br/>(cheap, no code yet)"]
  B --> C{"Contract agreed?"}
  C -->|No| A
  C -->|Yes| D["Publish to Anypoint Exchange<br/>versioned, discoverable, mockable"]
  D --> E["Consumers build against the mock"]
  D --> F["APIkit scaffolds the Mule app<br/>router + one flow per resource"]
  F --> G["Implement flows<br/>DataWeave + connectors"]
  G --> H["Register API instance in API Manager<br/>(policies attach here, rung 8)"]
  E -.->|"feedback before code exists"| A
```

**WHY this order:** contracts come after DataWeave and before connectors because the contract determines the shape you must produce, and the connectors determine what you have to work with. Learning them in the reverse order produces APIs whose contract is an accident of the source system's schema — which is the exact leak API-led exists to prevent.

**Handle:** Write an OAS 3.0 spec for one System API from rung 2, including at least one reusable data type. Publish it to Exchange, scaffold it with APIkit, and confirm the generated flows match your resources. Then change one field name in the spec and re-scaffold; note precisely what the tooling does and does not do for you.

---

## 6. [Intermediate] Connectors and the System Layer — Including the Legacy You Inherited

**Cluster: Speaking every protocol the enterprise actually runs on.**

The System layer is where integration stops being elegant. Connectors are the mechanism: pre-built modules exposing a system's operations as processors. The ones you will actually use include the **Database Connector** (parameterized queries — never string-concatenated SQL — bulk operations, and streamed result sets), **Salesforce** and other SaaS connectors, file and FTP/SFTP sources, and messaging via **JMS**, **IBM MQ** or **Anypoint MQ**.

Then there is the part most modern curricula skip entirely, and it is the part that pays your salary in an enterprise: **SOAP and SOA**. Real integration work means WSDL files, XSD schemas, SOAP envelopes with headers, and namespaces that mismatch for reasons no living employee can explain. Two capabilities cover it. To *consume* a SOAP service you use the **Web Service Consumer** connector (1.12.0 / 2.2.3 lines as of Aug 2026), which reads the WSDL and exposes its operations. To *expose* a SOAP contract — because a partner or an old client can only call SOAP — you use **APIkit for SOAP**, which scaffolds from the WSDL exactly as APIkit scaffolds from RAML/OAS. DataWeave handles XML natively, namespaces included, so the transformation half is not a separate skill.

Two ideas make this layer competent rather than merely working. First, **abstraction is the deliverable**: a System API exists so that no Process or Experience API ever learns that inventory lives behind a SOAP service with a 1990s field naming convention. If your System API's response shape mirrors the source's quirks, you built a proxy, not an abstraction. Second, **size changes the design**. A connector that happily returns a 5,000-row result into memory will kill the runtime on 5,000,000. Streaming — streamed DB result sets, streaming file reads, chunked encode/decode — is a design decision you make at the connector, not a flag you flip after the OutOfMemoryError.

**Handle:** Point a flow at a public WSDL (or a local mock) with the Web Service Consumer connector, call one operation, and transform the SOAP response into clean JSON with DataWeave. Then design the System API contract that hides it: name the fields as your domain would name them, not as the WSDL does. Write down every source-system quirk your contract successfully conceals.

---

## 7. [Advanced] Reliability: Typed Errors, Retries and Idempotency

**Cluster: Designing for the far end being down, slow, or lying.**

Integration is distributed computing, so failure is the normal case, not the exception. Mule 4's error model is typed and stable, and learning it precisely is what turns flaky flows into predictable ones.

Errors carry **types** — `HTTP:CONNECTIVITY`, `DB:QUERY_EXECUTION`, and so on — organised into type-groups, and error handlers match on type, type-group, or an expression. The two handlers are the whole decision, and the distinction is load-bearing: **`on-error-propagate`** rolls back transactions and rethrows, so the owning scope or flow is considered *failed* and its caller sees the error. **`on-error-continue`** treats the owner as having *completed successfully*, execution resumes after the scope with whatever payload the handler produced, and the caller sees success. Choosing the wrong one is how a flow silently swallows a failed payment and returns 200. Use the **`try` scope** to bound failure around the specific processors that can fail, rather than wrapping an entire flow in one catch-all handler that can't tell a validation error from a dead database.

Retries have two distinct mechanisms and conflating them is a classic error. **Until Successful** is an in-flow retry scope: it re-executes its enclosed processors on failure, with a configured count and interval. **Reconnection strategies** are connector-level configuration that retry only the *establishment of connectivity* — they will not re-issue your business request. Reach for the right one deliberately.

And then the question that retries beg: **is this operation safe to repeat?** Idempotency is a design property, not a component you drop in. At-least-once delivery — which is what any retrying system gives you — pushes the burden onto the receiver: a natural or client-supplied key, a dedup record keyed on that identity, a check-then-act that is safe under concurrency. Mule offers object-store-backed deduplication building blocks, but the durable skill is reasoning about the pattern: what is the identity of this operation, where is that identity remembered, and for how long. Design that first, then pick a component.

```mermaid
flowchart TD
  S["Processor raises an error"] --> T{"Inside a try scope?"}
  T -->|Yes| H["Try scope's error handler matches on type"]
  T -->|No| FH["Flow-level error handler"]
  H --> D{"Which handler matched?"}
  FH --> D
  D -->|on-error-continue| C["Owner marked SUCCESSFUL<br/>flow resumes after the scope<br/>caller sees success"]
  D -->|on-error-propagate| P["Transaction rolled back<br/>error rethrown<br/>owner marked FAILED"]
  P --> UP["Caller's handler decides next"]

  S2["Error is transient<br/>(timeout, 503)"] --> Q{"Is the operation<br/>safe to repeat?"}
  Q -->|"Yes, idempotent"| R["Until Successful:<br/>retry the request"]
  Q -->|"No, has side effects"| K["Add an idempotency key<br/>+ dedup store, THEN retry"]
  Q -->|"Connectivity only"| RC["Reconnection strategy<br/>retries the connection, not the request"]
```

**WHY this order:** reliability comes after connectors because you cannot design failure handling for systems you have not yet had to talk to. It comes before security and operations because a flow that isn't correct under failure is not worth deploying, policy-protected or not.

**Handle:** Take one flow that writes to a downstream system. Enumerate its failure modes (connectivity, timeout, validation, downstream 500, partial write). For each, choose propagate vs continue and justify it in one line. Then answer, explicitly, whether a retry of the write can double-charge someone — and if it can, design the idempotency key and where it is remembered.

---

## 8. [Advanced] Security and Governance as a Policy Layer

**Cluster: Cross-cutting concerns belong to the platform, not to your flow.**

The central idea is one sentence: **API Manager applies policy to an API *instance*, not to code.** You register an API in API Manager, attach policies, and the runtime or gateway enforces them at the edge of your implementation. The same application can be fronted by lenient policy in a sandbox and strict policy in production without a code change, and rate limiting stops being something a developer hand-rolls badly in a flow.

The included policy set covers most needs: **Client ID Enforcement** (consumer identity via client ID/secret, backed by Exchange contracts and SLA tiers), **Rate Limiting**, **Rate Limiting – SLA-based**, **Spike Control**, **HTTP Caching**, **CORS**, **IP allowlist/blocklist**, **JSON and XML Threat Protection**, header injection/removal, message logging and tokenization.

The authentication policies deserve precision, because this is where interviews and outages happen. **JWT Validation** verifies a token's signature plus audience, expiry and custom claims — it is the general-purpose choice when an external identity provider issues JWTs. **OAuth 2.0 Access Token Enforcement Using Mule OAuth Provider validates tokens; it does not issue them**, and as its name says it is designed to pair with the Mule OAuth Provider. If your tokens come from a third-party IdP, you reach for the **OpenID Connect**, **PingFederate** or **OpenAM** access-token-enforcement variants, or for JWT Validation. Knowing who *issues* versus who *validates* is the whole distinction.

Where policy is enforced depends on the gateway flavor, and three coexist. The embedded **Mule Gateway** runs policies inside the Mule runtime itself — the default for Mule apps. **MuleSoft Omni Gateway (formerly Anypoint Flex Gateway)** is the standalone, Envoy-based gateway that fronts APIs regardless of what implements them, running in **Connected mode** (managed from the control plane, policies configured in API Manager) or **Local mode** (declarative local config files, GitOps-friendly). The rename to Omni Gateway is stated by MuleSoft to be cosmetic and non-breaking — same runtime, same policies, no migration — but you will see both names in docs, so recognise them as one product. Runtime-Fabric-hosted gateways are the third flavor. Policy documentation is split by flavor, which is why a policy page you find may not describe the enforcement point you're actually using.

**WHY this order:** policy comes after reliability and before operations because it is the first thing you can only do at the *platform* level — it is the conceptual bridge from "I write flows" to "I operate an API estate," which is what rung 9 is entirely about.

**Handle:** Take one Experience API. Write its policy set: which policy enforces consumer identity, which enforces rate limits and at what tier, and which validates the caller's token — naming the exact policy and saying who issues the token. Then say which gateway flavor enforces it and why that one.

---

## 9. [Expert] Deploy and Operate: Runtime, Pipeline, Observability

**Cluster: From repo to production, and knowing what's happening at 3am.**

Deployment targets are the first fork. **CloudHub 2.0** is the current managed target and the default for new applications: container/Kubernetes-based, where **private spaces replace VPCs** and **replicas with fractional vCore sizing replace workers**. Its constraints relative to CloudHub 1.0 are specific and you must design around them — no Mule versions before 4.3.0, **no persistent queues** (use Anypoint MQ instead), no VPC peering or Direct Connect (transit gateway attachments instead), no CloudHub Connector, no custom notifications, no JVM parameter overwriting, no TLS 1.0, and applications cannot change region after deployment. Insights is discontinued; **Anypoint Monitoring** is where you look now. CloudHub 1.0 still exists and MuleSoft ships an in-app upgrade tool toward CH2.

The alternatives: **Runtime Fabric** is the customer-hosted Kubernetes option (RTF 3.0.x as of July 2026) — note that MuleSoft has said it is ceasing investment in the RTF *appliance* model on VMs and bare metal, steering customers toward managed Kubernetes or self-managed OpenShift. And standalone on-prem Mule remains for the cases that demand it.

**Runtime Manager** is the control plane across all of these: deploy, configure, scale, restart, set alerts. **Anypoint Monitoring** supplies metrics, logs and traces; Mule 4.12 added OpenTelemetry metrics to the Direct Telemetry Stream, which matters if you want Mule telemetry inside the observability stack the rest of your company already uses.

The pipeline is what separates an engineer from a clicker. **MUnit** (3.7.x) is the test framework — flow-level tests with mocked connectors, which is the only way transformation and error-handling logic stays correct through change. The **Mule Maven Plugin** (4.10.x) packages and deploys from CI. Configuration lives in environment-specific property files with **secure property encryption** for secrets, never in the artifact. Promotion runs the same artifact through environments with different properties and different API Manager policies.

Finally, **version and support awareness** is an operational skill. Mule ships on two channels: **LTS** (one release per year around February, minimum 18 months standard support plus at least 6 months extended) and **Edge** (up to three per year, shorter windows). As of August 2026: **4.9 is the current LTS** (Feb 2025; standard support through Aug 2027), **4.12.0 is the newest Edge** (June 2026, latest patch line 4.12.2), 4.11 is an Edge release from Feb 2026, and **no new LTS shipped in 2026**. 4.6 LTS standard support ends August 2026. Choosing a channel is a real decision: LTS for stability and long support windows, Edge when you need recent capability and can absorb faster upgrades.

**WHY this order:** operations comes second-to-last because everything before it is what you are deploying. Reversing the order produces engineers who can push a button in Runtime Manager but cannot say what the artifact does under failure.

**Handle:** Take one application and write its full path to production: target (and why), replica sizing approach, how properties and secrets differ per environment, three MUnit tests that would catch a real regression, the Maven command CI runs, two Runtime Manager alerts you'd configure, and which runtime version you're targeting with its support end date.

---

## 10. [Master] Integration Architecture Judgment

**Cluster: Reuse, ownership, and knowing when the answer is "not here."**

Everything below this rung assumes MuleSoft is the answer. This rung is where you decide whether it is.

**When an ESB-shaped layer is the wrong answer.** Two systems that need to talk and will never have a third consumer do not need a three-layer stack; they need a call. A high-volume event backbone is usually better served by a broker with real streaming semantics than by request/response orchestration. A latency budget that cannot absorb an extra network hop plus transformation rules out the layer for that path. And an organisation with no team willing to own the platform will get an integration layer that decays into an unowned liability. Saying this out loud, early, is senior behaviour.

**The ESB anti-pattern, named precisely.** Business logic migrates into the middleware. It starts reasonably — a small enrichment, a validation, a routing rule that encodes a business decision — and ends with the integration layer holding rules no product team can find, owned by an integration team that lacks the domain knowledge to change them safely. The result is a distributed monolith with worse tooling than a monolith. The countermeasure is a standing rule about what may live in the layer: connectivity, transformation, routing, protocol translation, orchestration of *existing* capabilities — and not the definition of what the business does.

**Reuse is a claim that must be tested.** A System API pays for itself only if it is genuinely consumed more than once. Building a three-layer stack for a single consumer is pure overhead sold as strategy. The honest test is the one from rung 2: name the second consumer. If you cannot, either build thinner now and refactor when the second consumer appears, or admit the layer is aspirational.

**Ownership is the design decision most teams skip.** Every API needs a named owning team that holds the contract, the roadmap and the pager. Unowned System APIs are how an integration estate becomes archaeology. Ownership determines versioning discipline, deprecation policy, and whether consumers are discoverable — which is what Exchange is actually for. A contract migration is staged: publish the new version, run both, instrument consumption to find the real consumers, deprecate with a date, then remove.

**And the newest surface.** The platform now includes an agentic layer — **MuleSoft Agent Fabric** (introduced Sept 2025) for registering, orchestrating and governing AI agents and **MCP servers**, with Exchange as the catalog, Omni Gateway enforcing policy over **MCP and A2A** traffic, and Agent Visualizer plus Anypoint Monitoring for observability. There are MCP and A2A connectors. You do not need to build on it to be competent, but you must not describe MuleSoft as REST/SOAP-only — and the architect's contribution is the same as everywhere else: place it where it earns its cost, not where it is fashionable.

```mermaid
flowchart TD
  A["A new integration need arrives"] --> B{"More than one consumer,<br/>now or credibly soon?"}
  B -->|No| C{"Does it need protocol translation<br/>or governance we lack?"}
  C -->|No| D["Direct call or code in<br/>the consuming service"]
  C -->|Yes| E["Thin System API only<br/>skip Process and Experience layers"]
  B -->|Yes| F{"Request/response,<br/>or event stream?"}
  F -->|"High-volume events"| G["Broker / event backbone<br/>Mule participates, does not mediate"]
  F -->|Request/response| H{"Latency budget absorbs<br/>an extra hop plus transform?"}
  H -->|No| D
  H -->|Yes| I{"Is any BUSINESS RULE<br/>about to move into the layer?"}
  I -->|Yes| J["Stop. Push the rule back<br/>to the owning domain service"]
  I -->|No| K["Full API-led decomposition"]
  K --> L{"Named owning team<br/>for each API?"}
  L -->|No| M["Assign ownership first,<br/>or do not build it"]
  L -->|Yes| N["Build, publish to Exchange,<br/>attach policy, operate"]
```

**WHY this is last:** judgment is not a topic, it is what remains once the mechanics are automatic. You cannot credibly argue against building something in MuleSoft until you know exactly what building it would involve — the flows, the DataWeave, the error handling, the policy, the pipeline, the support window. Everything below this rung is the evidence base for the arguments made here.

**Handle:** Write two memos. The first recommends an API-led decomposition for a real requirement, naming layers, owners, reuse claims (with the named second consumer), policies and deployment target. The second is a "don't build this here" memo for a different requirement — with the alternative you'd recommend instead and the cost you're avoiding. The second one is harder and matters more.

---

## Related guides

- [../api-design-beyond-rest/_index.md](../api-design-beyond-rest/_index.md) — REST, GraphQL, gRPC and contract paradigms; this guide assumes it rather than repeating it.
- [../customer-facing-integrations/_index.md](../customer-facing-integrations/_index.md) — the partner/third-party side of integration: webhooks, consuming external APIs, onboarding.
- [./rubric.md](./rubric.md) — self-assessment for each rung, with signals of being stuck between levels.
