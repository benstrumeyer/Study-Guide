# API lifecycle overview

> API management is the practice of running an API as a *product* through its whole life — design, publish, secure, observe, version, deprecate — not shipping it once and walking away.

## Intuition

Think about the difference between *building* a house and *running an apartment building*. Design is the blueprint: rooms, plumbing, load-bearing walls. Management is the twenty years afterward with tenants inside — leasing units (publishing), locking the front door (securing), watching the utility meters (observing), renovating occupied floors without evicting anyone (versioning), and eventually condemning the old wing on a posted schedule (deprecating). The blueprint is done in a month; running the building never stops.

An API is the same. The endpoint you designed is the blueprint. Everything other people depend on afterward — finding it, trusting it, not getting crushed by it, surviving your changes — is management.

## What's actually happening

The lifecycle has **six stages that form a loop**, because you re-enter design every time you cut a new version.

```mermaid
flowchart LR
  D[Design: shape the contract] --> P[Publish: make it findable]
  P --> S[Secure: guard the door]
  S --> O[Observe: watch it run]
  O --> V[Version: evolve safely]
  V --> Dep[Deprecate: retire on a runway]
  V -.new contract.-> D
  O -.usage feedback.-> D
```

```
 Design --> Publish --> Secure --> Observe --> Version --> Deprecate
   ^                                   |           |
   |------------- feedback ------------|           |
   |------------- new contract --------------------|
```

**Design** — shape the contract (covered fully in the `api-design` course). Management picks up at the moment that contract meets real consumers.

**Publish** — make the API discoverable and self-serve: a spec, reference docs, a portal, a key-issuance flow. An API nobody can find is functionally unshipped (Level 7).

**Secure** — every request proves who it is and what it may do before touching a service: authentication, authorization, and the credential mechanisms behind them (Level 3).

**Observe** — see what the API is actually doing in production: metrics, logs, traces, usage analytics, SLOs. You can't manage what you can't see (Level 6).

**Version** — evolve the contract without breaking existing clients, running old and new side by side behind a version boundary (Level 5).

**Deprecate** — retire an old version on a dated, machine-actionable runway, confirming via analytics that the last consumer migrated before you pull it (Level 5).

The structural idea underneath all six is the **control plane / data plane split**.

```mermaid
flowchart TD
  subgraph CP[Control plane: management brain, changed rarely]
    Reg[Route registry]
    Pol[Policies: auth, rate limits]
    Spec[Published specs]
  end
  subgraph DP[Data plane: hot path, millions of req/s]
    GW[Gateway proxy]
  end
  CP -->|configures| DP
  Client[Clients] --> GW --> Services[Backend services]
```

```
Control plane (slow, human/CI-driven):  route registry | policies | specs
        |  configures
        v
Data plane (fast, per-request):         gateway proxy --> services
```

The data plane is the gateway proxying live traffic — latency-critical, touched every request. The control plane is the registry of routes, policies, and specs — updated rarely, by humans or CI. Every commercial platform (Kong, Apigee, AWS API Gateway, Istio) is architecturally a control plane that *configures* a fast data plane. This split is why you can change a rate-limit policy without redeploying the proxy, and why the proxy stays fast by never running management logic inline.

## Walkthrough

Trace one request through the lifecycle stages, which is also a preview of the whole course:

1. A developer finds your API in the **portal** (publish), reads the spec, and self-serves a key.
2. Their client sends a request; it hits the **gateway** (the data plane).
3. The gateway **authenticates** the key and **authorizes** the scope (secure).
4. It **rate-limits** against the client's plan (secure/protect).
5. It **proxies** to the service, then **logs and meters** the outcome (observe).
6. Months later you ship **v2**; the gateway routes `/v1` and `/v2` in parallel via the translation layer (version).
7. Analytics show only two clients still on v1; you set a **Sunset** date, notify them, and remove v1 once they migrate (deprecate).

Each numbered step is one leaf file in this folder. Read them in order for the arc, or jump to the stage you're weakest on.

**Ownership map** — "who owns API management" is partly an org-design answer, and naming it is a staff-level move:

```
Platform / infra team   -> gateway + portal + catalog (the control plane)
Service teams           -> their own routes, specs, SLOs
Security team           -> the auth policy the gateway enforces
```

The gateway is the one place those three responsibilities physically meet and are enforced together — which is exactly why it's the center of gravity for the rest of this course.

## Tools

- **The `api-design` course (sibling folder)** — the design half of the lifecycle; this course assumes it. L09 there (the gateway PoC) is the seed L02 here grows from.
- **Kong / Apigee / AWS API Gateway / Azure APIM** — full commercial management platforms; each is a control plane configuring a data-plane proxy. Worth naming in an interview even if you've used a hand-rolled gateway.
- **Envoy / Istio** — the data-plane proxy and service-mesh control plane behind most modern east-west setups.
- **OpenAPI / AsyncAPI** — the spec formats that anchor publish, and feed docs/SDKs/gateway config (Level 7).
- **Fastify** — the framework your own gateway/services run on; its plugin scoping mirrors how production gateways register policy pipelines at a path prefix.
