# Developer portal & catalog

> An API nobody can find or figure out is functionally unshipped. The portal is your API's product surface, and the thing that keeps it truthful is generating it all from one spec.

## Intuition

Imagine a library with no catalog and no signs. The books exist, but finding one means asking a librarian who may or may not remember where it is — and if the shelves get rearranged, every remembered location is now wrong. A developer portal is the catalog *and* the signage: it lets people find the API, understand it, and try it without asking a human. The catch that ruins most portals is drift — the signage says shelf 3 but the book moved to shelf 7. The fix is to generate every sign from one authoritative map.

## What's actually happening

The load-bearing idea is **the spec as single source of truth**. One OpenAPI (for REST) or AsyncAPI (for event/streaming) file describes every path, parameter, and response shape — and *everything else regenerates from it*:

```mermaid
flowchart TD
  Spec[OpenAPI / AsyncAPI spec: the ONE source of truth]
  Spec --> Docs[Reference docs]
  Spec --> Console[Try-it console]
  Spec --> SDK[Generated client SDKs]
  Spec --> Mock[Mock server]
  Spec --> GW[Gateway route + request validation]
  Spec --> Lint[CI contract lint]
```

```
            OpenAPI / AsyncAPI spec   (the ONE source of truth)
   ________________|_______|_______|________|_________|__________
  |            |         |         |          |            |
 docs       try-it     client    mock       gateway      CI
            console     SDKs     server   validation    contract
                                                          lint

  Change the spec ONCE -> every artifact regenerates. Nothing drifts.
```

The payoff is **no drift**: the single most trust-destroying API defect is docs that say one thing while the API does another, and generating docs from the same spec the gateway validates against makes that defect structurally impossible.

This forces a workflow choice:

```
Design-first : write the spec BEFORE any code; review the contract with consumers;
               generate server stubs from it. Best for public/partner APIs, because
               the contract review IS the governance gate.
Code-first   : generate the spec FROM annotated code. Faster for internal APIs where
               you own both ends and the contract isn't a negotiated commitment.
```

Governance-heavy orgs lean design-first because reviewing the spec is where breaking changes get caught *before* code exists.

The **portal** and the **catalog** are twins with different jobs:

```mermaid
flowchart LR
  subgraph Portal[Developer portal: consumer-facing]
    P1[Reference docs]
    P2[Try-it console]
    P3[Self-serve keys]
    P4[Onboarding guides]
  end
  subgraph Catalog[API catalog: governance-facing]
    C1[Every API in the org]
    C2[Owner + version state]
    C3[SLOs + dependencies]
  end
  Portal -->|optimizes| Conv[onboarding conversion]
  Catalog -->|answers| Gov[does this exist? who depends on it?]
```

```
Developer portal (consumer-facing): docs, try-it console, self-serve keys, guides.
  Optimizes for: time-to-first-successful-call. This is your API's storefront.
API catalog / registry (governance-facing): a searchable inventory of EVERY API --
  owner, version state, SLOs, dependencies, spec.
  Answers: "does an API for this already exist?" (kills duplicate builds) and
           "what breaks if I change this?" (impact analysis).
```

**Onboarding is a funnel** you can measure and optimize:

```
land on portal -> read overview -> get a key -> FIRST successful call -> integrated
      |______________|______________|______________|__________________|
       measure the drop-off at each step; the north-star metric is
       TIME-TO-FIRST-SUCCESSFUL-CALL. Every step of friction loses developers.
```

**Internal vs external** portals differ mostly in what they optimize: internal catalogs optimize for discovery and clear ownership (so forty teams don't build forty user services); external portals optimize for onboarding conversion and legal/rate-limit clarity, because there the consumers are customers.

## Walkthrough

Standing up the publish stage for one endpoint:

1. Write (or generate) its **OpenAPI spec** — the contract.
2. From that one file, generate: **reference docs**, an interactive **try-it console**, a typed **client SDK**, a **mock server** for consumers to build against before you're done, and the **gateway's request-validation config**.
3. Add a **CI lint** that diffs any spec change against the published version (the L05 breaking-change gate).
4. Register the API in the **catalog** with owner, version state, and SLO — so it's discoverable and its blast radius is knowable.
5. Instrument the **onboarding funnel**; watch time-to-first-successful-call and remove the highest-friction step first (usually key issuance or a confusing first example).

## Tools

- **OpenAPI** (REST) / **AsyncAPI** (events, SSE, WebSockets) — the spec formats; AsyncAPI is the right one for your dial-testing streaming surface.
- **Swagger UI / Redoc / Scalar** — render the spec into browsable docs + a try-it console.
- **openapi-typescript / openapi-generator** — generate typed clients and server stubs from the spec.
- **Prism / Microcks** — spin up a mock server from the spec so consumers integrate before the real API is finished.
- **Backstage** — Spotify's open-source developer portal + service catalog; the reference implementation of the catalog half.
- **Spectral** — lint OpenAPI specs in CI against org style rules and breaking-change checks.
