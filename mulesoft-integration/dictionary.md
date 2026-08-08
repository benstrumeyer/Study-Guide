# MuleSoft & API-Led Integration — Dictionary

> Every term you'll meet in this guide, defined plainly, grouped by the part of the stack it lives in.

**Tier:** Reference
**Lesson handle:** dictionary

## Intuition

Think of this like the glossary in the back of a thick manual — you don't read it front to back, you land on it from a lesson when a word goes by that you half-recognize, and you want the plain-English version without wading back through prose. Everything here is grounded against verified MuleSoft docs as of August 2026; where the source material itself was uncertain about a fact, that uncertainty is preserved rather than smoothed over.

## What's actually happening

Terms are grouped under headings that mirror how the pieces of the platform relate to each other: the architectural pattern first, then the runtime and tooling, then the Mule event model, then DataWeave, then contracts, then connectors, then reliability, then security/governance, then deploy/operate, then the emerging agentic layer. Within each heading, terms are alphabetical.

## Produce the artifact

### API-led connectivity and architecture

**API-led connectivity** — An architectural pattern for building integrations as purposeful, reusable APIs organized into layers, instead of point-to-point connections between systems. See System API, Process API, Experience API.

**Canonical data model** — A single, system-agnostic shape for a business concept (like "Customer" or "Order") that integration layers translate to and from, so that N systems don't need N² custom mappings between each other.

**Distributed monolith** — An anti-pattern where a set of services is deployed and versioned independently but is so tightly coupled in practice (shared databases, synchronous chains, lockstep releases) that it behaves like a single monolith while carrying all the operational cost of being distributed.

**ESB (Enterprise Service Bus)** — An older architectural style where a central middleware layer routes, transforms, and mediates all messages between systems. Mule began life as an ESB; API-led connectivity is MuleSoft's evolution away from a single central bus toward independently deployable, purpose-built APIs.

**Experience API** — The outermost API-led layer. Reshapes data from Process APIs for a specific consuming channel or client (a mobile app, a web front end, a partner), so each channel gets exactly the shape it needs without touching the layers underneath.

**Integration layer** — The general term for any software sitting between two or more systems that don't talk to each other natively, translating protocols, data shapes, or timing so they can exchange information.

**Point-to-point integration** — Connecting two systems directly, with logic specific to that one pairing. Cheap for one connection, but the cost compounds: N systems integrated point-to-point need up to N(N-1)/2 custom connections, each fragile to either side changing.

**Process API** — The middle API-led layer. Orchestrates and combines data from one or more System APIs into a business process or capability, independent of how any consuming channel will use it.

**System API** — The innermost API-led layer. Unlocks data from a single system of record (a database, SaaS product, mainframe) behind a stable interface, hiding that system's native protocol and quirks from everything above it.

### Runtime and tooling

**Anypoint Code Builder (ACB)** — MuleSoft's newer, VS Code–based IDE for building Mule applications, delivered as the Anypoint Extension Pack. Positioned by MuleSoft as the go-forward primary IDE alongside Anypoint Studio, which continues to ship and is not announced as retired.

**Anypoint Extension Pack** — The VS Code extension bundle that delivers Anypoint Code Builder's functionality.

**Anypoint Platform** — MuleSoft's overall product family name, encompassing the design, build, deploy, manage, and monitor tooling (Design Center, Anypoint Studio/ACB, Runtime Manager, API Manager, Exchange, Anypoint Monitoring, and more) built around the Mule runtime.

**Anypoint Studio** — The original, Eclipse-based desktop IDE for building Mule applications. Still actively shipping (version 7.27.0 as of July 2026, requiring JDK 17) and bundling a current Mule runtime.

**Edge release channel** — A Mule runtime release track shipping up to three times a year, each version carrying Standard Support only until roughly one month after the next Edge release, then a short Extended Support tail. Used to get newer features faster, at the cost of a shorter support window than LTS.

**LTS release channel** — A Mule runtime release track shipping about once a year, each version carrying a minimum 18 months of Standard Support plus a minimum 6 months of Extended Support. Used where stability and support duration matter more than having the newest features immediately.

**Mule 4 vs Mule 3** — Mule 3 is end-of-life and no longer a supported target; Mule 4 is the current major version line. The two differ substantially under the hood: Mule 4 replaced Mule 3's MEL expression language with DataWeave 2.0 as the single expression language everywhere, and replaced Mule 3's exception-strategy error handling with typed error handlers.

**Mule runtime** — The engine that actually executes a deployed Mule application: reads its configuration, runs its flows, and manages the Mule event as it moves through them.

### The Mule event model

**Attributes** — Metadata about the current payload carried alongside it in the Mule event — for example HTTP headers, status code, or query parameters on an inbound HTTP request. Distinct from the payload itself.

**Flow** — The top-level unit of processing logic in a Mule application: a named, ordered sequence of message processors starting from a source, through which a Mule event travels.

**Flow Reference** — A message processor that invokes another flow or subflow by name, passing the current Mule event into it and (for a synchronous reference) receiving the result back.

**Message processor** — Any single step inside a flow that acts on the Mule event as it passes through — a connector operation, a router, a Transform Message component, and so on. Flows are built by chaining message processors.

**Mule event** — The unit of data that flows through a Mule application as it's processed: a payload, attributes, and variables, all traveling together through a flow's message processors.

**Payload** — The main body of data in the Mule event — the thing being transformed, routed, and ultimately sent onward. Most message processors read and/or replace the payload.

**Private flow** — A flow that can only be invoked from within the same Mule application (typically via Flow Reference), not exposed as its own externally reachable entry point.

**Source (HTTP Listener)** — The message processor that starts a flow by receiving an external trigger. The HTTP Listener is the most common source: it opens an HTTP endpoint and starts the flow whenever a request arrives.

**Subflow** — Like a private flow, but without its own error handling scope — errors inside a subflow propagate to whatever flow invoked it. Used to factor out reusable logic that should share its caller's error handling.

**Variables (vars)** — Named values attached to the Mule event that a flow author sets explicitly to carry state between message processors, distinct from the payload and attributes that arrive with the event.

### Routing and control flow

**Choice router** — A message processor that evaluates conditions in order and sends the Mule event down exactly one of several branches, like an if/else-if/else chain, based on the first matching condition (or a default branch if none match).

**For Each / Parallel For Each** — Routers that split a collection payload into individual items and process each one through an inner set of message processors — For Each does this sequentially, Parallel For Each concurrently — then recombine the results.

**Scatter-Gather** — A router that sends a copy of the same Mule event down multiple parallel routes simultaneously, waits for all of them to complete, and aggregates their results into a single outgoing event.

### DataWeave

**DataWeave 2.x** — Mule 4's data transformation and expression language: a full functional language with its own syntax, functions, modules, and types — not a drag-and-drop mapping GUI. Used both for the dedicated Transform Message component and inline anywhere an expression is needed in a flow.

**DataWeave function (fun)** — A named, reusable block of DataWeave logic defined with the `fun` keyword, callable elsewhere in the same script or module much like a function in any general-purpose language.

**DataWeave header and body** — The two parts of a DataWeave script: the header (starting with `%dw` and declaring the language version, input/output directives, imports, and variable/function declarations) and the body (the expression that produces the actual output).

**DataWeave module and import** — A DataWeave module is a `.dwl` file of reusable functions, variables, or types; `import` brings a module's contents into another script so its logic can be reused instead of duplicated.

**distinctBy** — A DataWeave function that removes duplicate elements from a collection based on a key expression you supply, keeping only the first element for each distinct key value.

**groupBy** — A DataWeave function that partitions a collection into an object, bucketing elements under keys produced by an expression you supply — for example, grouping orders by customer ID.

**map / filter / reduce** — Core DataWeave higher-order functions for working with collections: `map` transforms every element into a new value, `filter` keeps only elements matching a condition, `reduce` folds a collection down to a single accumulated value.

**pluck** — A DataWeave function that extracts one part of every key/value pair in an object into a collection — commonly used to pull out just the keys, just the values, or a transformation of one of them.

**Transform Message component** — The dedicated message processor most commonly used to run a DataWeave transformation in a flow. Its editor is a view onto DataWeave source code, not a separate mapping tool.

### Spec-first development

**Anypoint Exchange** — MuleSoft's catalog for discovering and reusing assets — API specifications, connectors, templates, and (in the newer agentic layer) MCP servers and agent definitions — across an organization.

**API Designer** — The design-time tool (part of Design Center) for authoring API specifications. Supports RAML 0.8, RAML 1.0, OAS 2.0, OAS 3.0, and AsyncAPI 2.0/2.6.

**API specification fragment** — A reusable, named piece of an API specification (a data type, a trait, a security scheme) that can be referenced from multiple specifications instead of being redefined in each one.

**APIkit** — Tooling that scaffolds a runnable Mule application directly from an API contract, generating a flow per operation defined in the spec. Covers RAML, OAS, AsyncAPI, GraphQL, gRPC, OData, and SOAP/WSDL contracts.

**APIkit for SOAP** — The APIkit variant that scaffolds a Mule application from a WSDL contract instead of a RAML/OAS contract, versioned separately from the main Mule 4 APIkit.

**AsyncAPI** — A specification language, parallel to OAS/RAML, purpose-built for describing event-driven and asynchronous APIs (message-based rather than request/response). Supported in API Designer and by APIkit.

**Mocking service** — A capability that serves fake responses matching an API specification's examples before any real implementation exists, letting consumers start integrating against the contract immediately.

**OAS 3.0** — The OpenAPI Specification, version 3.0: a widely used, JSON/YAML-based language for describing REST APIs. Fully supported end-to-end in the MuleSoft toolchain alongside RAML — uploading an OAS 3.0 spec to Anypoint Exchange auto-generates a RAML rendering of it.

**RAML** — RESTful API Modeling Language: MuleSoft's original API specification language. Still first-class and supported (0.8 and 1.0), not deprecated, but no longer the only spec-first option now that OAS 3.0 is fully supported.

### Connectors and the system layer

**Connector** — A prebuilt module that lets a Mule flow talk to a specific external system or protocol (a database, a SaaS API, a message queue) through operations tailored to that system, instead of hand-rolling the underlying protocol calls.

**Database Connector** — The connector for executing operations (queries, stored procedures, bulk operations) against relational databases from a Mule flow.

**IBM MQ Connector** — The connector for producing and consuming messages from IBM MQ queues.

**JMS Connector** — The connector for producing and consuming messages using the Java Message Service API, against JMS-compliant brokers.

**Salesforce Connector** — The connector for interacting with Salesforce objects and APIs (queries, DML, streaming events) from a Mule flow.

**SOAP envelope** — The XML wrapper structure that a SOAP message is built from — a root `Envelope` element containing an optional `Header` and a required `Body` carrying the actual message content.

**Web Service Consumer connector** — The connector that acts as a SOAP client from within a Mule flow, generated from and driven by a WSDL contract.

**WSDL** — Web Services Description Language: an XML-based contract format that describes a SOAP web service's operations, message shapes, and endpoint location, analogous to what RAML/OAS do for REST.

**XML namespace** — A mechanism in XML (and so in WSDL/XSD/SOAP) for qualifying element and attribute names with a URI, so that elements from different vocabularies can be mixed in one document without name collisions.

**XSD** — XML Schema Definition: a language for defining the structure and data types of XML documents, commonly used to define the message shapes referenced inside a WSDL contract.

### Reliability

**At-least-once delivery** — A messaging guarantee that a message will be delivered one or more times, but never zero times — the tradeoff being that a consumer may see the same message more than once and must be able to tolerate that, often via idempotency.

**Error type** — Mule 4's typed classification of a failure (for example `HTTP:CONNECTIVITY` or `DB:QUERY_EXECUTION`), replacing Mule 3's untyped exceptions. Error handling logic in Mule 4 matches on these types.

**Error type group** — A broader category that several related error types belong to, letting an error handler match a whole family of failures (for example, anything under `HTTP:*`) with one clause instead of enumerating each specific type.

**Idempotency** — The property that performing an operation more than once has the same effect as performing it exactly once — critical when a system offers at-least-once delivery, since retries or duplicate messages must not cause duplicate side effects (like double-charging a payment).

**Idempotency key** — A value attached to a request or message that a consumer uses to recognize and discard duplicates of an operation it has already processed, enabling idempotent behavior even when the underlying delivery isn't exactly-once.

**Object Store** — A key-value storage mechanism available to Mule flows for persisting small amounts of state between events — commonly used to track which idempotency keys have already been seen.

**on-error-continue** — An error handler clause that, on catching a matching error, treats the enclosing scope as having completed successfully and lets flow execution continue with whatever comes next.

**on-error-propagate** — An error handler clause that, on catching a matching error, rolls back any transaction in progress and rethrows the error — the enclosing scope is considered to have failed.

**Reconnection strategy** — Connector-level configuration that automatically retries establishing connectivity to an external system (for example, reconnecting a database connection). It retries the connection itself, not the business request that was in flight — that's a separate concern.

**try scope** — A message processor that wraps other message processors and gives them their own local error handler, similar to a try/catch block, letting errors be caught and handled close to where they occur rather than only at the flow level.

**Until Successful** — An in-flow scope that retries the message processors inside it a configured number of times (with a configurable delay) until they succeed or the retry attempts are exhausted — the general-purpose retry mechanism for business logic, distinct from a connector's reconnection strategy.

### Security and governance

**API instance** — A specific deployment of an API version registered in API Manager, against which policies are applied and traffic is governed.

**API Manager** — The Anypoint Platform component for applying governance policies to an API instance after it's built — a layer of configuration on top of the running API, not code inside it.

**Client ID Enforcement** — A policy that requires callers to present a valid client ID (and typically client secret) issued through Anypoint Platform, rejecting requests that don't include one.

**JWT Validation** — A policy that verifies an incoming JSON Web Token's signature along with claims like audience and expiry, plus custom claims you configure — without itself issuing tokens.

**Mule Gateway (embedded)** — The policy enforcement mode where governance policies execute inside the Mule runtime itself, alongside the application's own flows.

**Mule OAuth Provider** — Mule's own OAuth 2.0 token-issuing capability, which the OAuth 2.0 Access Token Enforcement policy is designed to validate tokens against.

**MuleSoft Omni Gateway (formerly Flex Gateway)** — A standalone, Envoy-based API gateway for enforcing policies on any API, including non-Mule ones. Renamed from "Flex Gateway" in a change MuleSoft describes as cosmetic and non-breaking — same runtime, configs, and policies, no migration required. Current version line is 1.13.x as of mid-2026.

**OAuth 2.0 Access Token Enforcement** — A policy that validates OAuth 2.0 access tokens on incoming requests. It validates tokens rather than issuing them, and is designed for use with the Mule OAuth Provider; third-party identity providers instead use the OpenID Connect, PingFederate, or OpenAM variants, or JWT Validation.

**OpenID Connect Access Token Enforcement** — A policy that validates access tokens issued by a third-party OpenID Connect–compliant identity provider.

**Policy** — A unit of governance behavior — security, traffic control, or transformation — applied to an API instance in API Manager, without modifying the underlying application's code.

**Rate Limiting** — A policy that caps the number of requests an API instance will accept within a time window, rejecting requests over the limit.

**Rate Limiting – SLA-based** — A variant of Rate Limiting where the allowed request volume depends on which SLA tier the calling application has been granted, rather than a single limit for everyone.

**Spike Control** — A policy that smooths out bursts of traffic by throttling requests that exceed a configured rate, rather than rejecting them outright the way Rate Limiting does.

**Threat Protection policy** — A policy family (JSON and XML Threat Protection) that inspects incoming payloads for structures known to enable denial-of-service or injection-style attacks and rejects requests that match.

### Deploy and operate

**Anypoint CLI** — A command-line tool for interacting with Anypoint Platform — deploying applications, managing environments, and other operations that would otherwise require the web UI.

**Anypoint Monitoring** — The current metrics/logs/traces observability product for Mule applications, which replaced the discontinued Insights product on CloudHub 2.0.

**CloudHub 1.0** — MuleSoft's original managed cloud deployment target for Mule applications. Still exists alongside CloudHub 2.0, with MuleSoft providing an in-app upgrade tool toward CH2, though no formal end-of-life date has been published.

**CloudHub 2.0** — The current managed, container/Kubernetes-based deployment target for Mule applications and the default for new apps. Differs from CloudHub 1.0 in several confirmed ways: private spaces replace VPCs, replicas with fractional vCore sizing replace workers, there's no support for Mule versions before 4.3.0, no persistent queues (Anypoint MQ is used instead), and Insights is replaced by Anypoint Monitoring.

**Contract (Exchange consumer contract)** — A record in Anypoint Exchange representing a specific application's approved access to an API, typically tied to an SLA tier, used to control and track who is consuming an API.

**Direct Telemetry Stream** — A mechanism for streaming Mule runtime telemetry (Mule 4.12 added OpenTelemetry metrics to it) for consumption by observability tooling.

**Environment promotion** — Moving a deployed application (and its configuration) from one environment to the next in a pipeline — for example, from a test environment to production — typically re-deploying the same artifact with environment-specific settings.

**Mule Maven Plugin** — The Maven plugin used to build, package, and deploy Mule applications as part of a Maven-based build pipeline.

**MUnit** — MuleSoft's testing framework for writing automated unit and integration tests against Mule flows.

**Private space** — A CloudHub 2.0 networking construct that replaces the CloudHub 1.0 VPC, providing an isolated network boundary for a group of deployed applications.

**Replica** — A CloudHub 2.0 deployment unit that replaces the CloudHub 1.0 "worker" — a running instance of an application, sized in fractional vCores rather than fixed worker sizes.

**Runtime Fabric (RTF)** — A customer-hosted Kubernetes-based deployment option for Mule applications, distinct from both CloudHub and standalone/on-prem Mule. MuleSoft has stated it is ceasing investment in the RTF appliance model on VMs/bare metal, steering customers toward managed Kubernetes (EKS/AKS/GKE) or self-managed OpenShift instead; a formal end-of-life date for the appliance model has not been published.

**Runtime Manager** — The Anypoint Platform control plane for deploying, monitoring, and alerting on Mule applications across CloudHub, Runtime Fabric, and standalone runtimes.

**Secure property encryption** — A mechanism for encrypting sensitive configuration values (credentials, keys) in a Mule application's properties so they aren't stored in plain text.

**SLA tier** — A named tier of service (defining things like rate limits) that an API provider offers, which consuming applications request access to via a contract.

**Streaming (repeatable streams)** — Mule 4's approach to handling payloads that are read more than once during processing (for example, logged and then transformed) without requiring the entire payload to be loaded into memory at once — the stream is made repeatable rather than simply buffered in full.

**vCore** — The unit of compute sizing for a CloudHub 2.0 replica, allocated in fractional amounts rather than the fixed worker sizes used in CloudHub 1.0.

### API lifecycle

**API ownership** — The practice of assigning a clear owning team or individual to an API for its lifetime, responsible for its versioning, deprecation, and support — a governance concept rather than a specific tool feature.

**API versioning and deprecation** — The practice of evolving an API over time (via version numbers) while giving consumers advance notice and a transition window before an old version is retired, rather than breaking them without warning.

### The agentic layer

**A2A Connector** — A connector for agent-to-agent communication, part of MuleSoft's agentic tooling (version 2.0.0 as of August 2026).

**MCP Connector** — A connector for interacting with Model Context Protocol servers from a Mule flow, part of MuleSoft's agentic tooling (version 1.6.0 as of June 2026).

**MuleSoft Agent Fabric** — A platform layer, introduced September 2025, for registering, orchestrating, and governing AI agents and MCP servers, using Anypoint Exchange as the catalog, Omni Gateway to enforce policies over MCP and A2A traffic, and Agent Visualizer plus Anypoint Monitoring for observability.

## Pitfalls

- Don't call the current gateway product "Flex Gateway" without noting the rename — docs and UI now say "Omni Gateway (formerly Flex Gateway)," and the two names refer to the same product, not a fork.
- Don't treat RAML as deprecated or as the only spec-first option — OAS 3.0 is fully supported end-to-end alongside it.
- Don't confuse a reconnection strategy (connector-level, retries connectivity only) with Until Successful (in-flow, retries business logic) — they solve different problems and aren't interchangeable.
- Don't assume Anypoint Studio is being retired just because ACB exists — no retirement has been announced for Studio; only the browser-hosted ACB Cloud IDE (Beta) has a stated retirement date (August 31, 2026).
- Don't describe on-error-continue and on-error-propagate as roughly the same thing with different names — propagate rolls back and rethrows (the scope failed); continue treats the scope as succeeded and moves on.

## Terms used

This file *is* the terms list — see the grouped definitions above.

## Going deeper

- [MuleSoft & API-Led Integration overview](./_index.md)
- [L02 — API-Led Connectivity: System, Process, Experience](./lessons/L02-api-led-connectivity-three-layers.md)
- [L04 — DataWeave as a Language, Not a Mapping GUI](./lessons/L04-dataweave-as-a-language.md)
- [L07 — Reliability: Typed Errors, Retries and Idempotency](./lessons/L07-reliability-errors-retries-idempotency.md)
- [L08 — Security and Governance as a Policy Layer](./lessons/L08-security-policies-and-gateways.md)
- [L09 — Deploy and Operate: Runtime, Pipeline, Observability](./lessons/L09-deploy-and-operate.md)
