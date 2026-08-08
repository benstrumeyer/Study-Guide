# MuleSoft & API-Led Integration

> Enterprise integration with MuleSoft.

## The ladder

1. [The Integration Problem and Why a Layer Appears](./lessons/L01-integration-problem-and-the-layer.md) — Point-to-point sprawl, its real costs, and the integration layer that forms in response — plus what MuleSoft actually is (runtime + platform).
2. [API-Led Connectivity: System, Process, Experience](./lessons/L02-api-led-connectivity-three-layers.md) — The organising spine — decomposing the integration layer by rate of change and audience so reuse becomes structurally possible.
3. [Anatomy of a Mule 4 Application](./lessons/L03-anatomy-of-a-mule-4-flow.md) — Sources, the Mule event (payload, attributes, variables), processors, flow structure and routers — plus the two current first-party IDEs.
4. [DataWeave as a Language, Not a Mapping GUI](./lessons/L04-dataweave-as-a-language.md) — DataWeave 2.x as a functional transformation language — header and body, selectors, higher-order functions, user functions, modules, and the canonical model that makes format conversion one skill.
5. [Spec-First Development: Contracts Before Flows](./lessons/L05-spec-first-raml-oas-apikit.md) — Designing and publishing the API contract before implementing it — RAML and OAS both first-class, Exchange for discovery and reuse, APIkit for scaffolding.
6. [Connectors and the System Layer, Including Legacy SOAP](./lessons/L06-connectors-and-the-system-layer.md) — Building System APIs against real systems of record — databases, SaaS, files, messaging — and the SOAP/SOA reality most modern curricula skip.
7. [Reliability: Typed Errors, Retries and Idempotency](./lessons/L07-reliability-errors-retries-idempotency.md) — Mule 4's typed error system, the propagate-versus-continue decision, try scopes, the two distinct retry mechanisms, and idempotency as a design property.
8. [Security and Governance as a Policy Layer](./lessons/L08-security-policies-and-gateways.md) — API Manager applying policy to an API instance rather than to code — the included policy set, the OAuth/JWT distinctions that matter, and the three coexisting gateway flavors.
9. [Deploy and Operate: Runtime, Pipeline, Observability](./lessons/L09-deploy-and-operate.md) — CloudHub 2.0 and its real constraints, Runtime Fabric and on-prem, Runtime Manager and Anypoint Monitoring, and the MUnit/Maven/properties pipeline — plus LTS versus Edge support awareness.
10. [Integration Architecture Judgment](./lessons/L10-integration-architecture-judgment.md) — Deciding what belongs in the integration layer at all — reuse claims, ownership, the ESB anti-pattern, when MuleSoft is the wrong answer, and where the agentic layer fits.

## Reference

- [Rubric](./rubric.md) — rate yourself 1-10
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
- [Tools](./tools.md) — the instrument panel
- [Debug](./debug.md) — the debugging playbook
- [High-level lesson](./high-level-lesson.md) — the whole guide as one standalone file
