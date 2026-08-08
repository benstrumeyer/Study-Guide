# Security and Governance as a Policy Layer

> API Manager applies policy to an API *instance*, not to code — the included policy set, the OAuth/JWT distinctions that matter, and the three coexisting gateway flavors.

**Tier:** Advanced
**Lesson handle:** Name the exact policy that enforces consumer identity, rate limiting, and token validation for a given API — and say, without hedging, who issues the token versus who merely checks it.

---

## Intuition

Picture an office building with one lobby and many tenants. Every tenant used to run its own front door: its own buzzer system, its own visitor sign-in sheet, its own improvised rule about how many deliveries a courier could make per hour before someone got annoyed and turned them away by hand. Every door worked slightly differently, every rule lived in someone's head, and when the landlord wanted to tighten security for one tenant during a renovation, they had to walk upstairs and personally rewire that tenant's buzzer.

Now picture the building after it gets a real lobby. One turnstile. Every visitor badges in through the same checkpoint, and what happens at that checkpoint — who gets past, how many trips per hour a courier is allowed, whether the badge itself is even valid — is decided by a policy the building manager sets from a console downstairs, not by anything the tenant behind the door had to build. Change the policy for one tenant during a sensitive week, and nobody touches a wire. The tenant's office is completely unaware the rule changed.

That console is API Manager. The turnstile is a gateway. And the tenant's office — the thing that never had to know any of this happened — is your flow, your DataWeave, your connectors: the implementation. This lesson is about the checkpoint, not the office.

## What's actually happening

### Policy attaches to the instance, not the artifact

Here is the sentence to hold onto through everything else in this lesson: **API Manager applies policy to an API instance, not to code.** You build one Mule application — the artifact. You register it as an **API instance** in a specific environment (sandbox, production), and it is that registered instance, not the underlying jar or the flows inside it, that policies attach to. The same artifact can be promoted from sandbox to production and picked up an entirely different policy set on the way, without a single line of the implementation changing. A sandbox instance might run wide open, unauthenticated, generously rate-limited, so developers can iterate fast. The production instance of the exact same deployable might carry Client ID Enforcement, strict rate limiting, and full JSON threat protection — and the flow that receives the request never had to be told any of that exists.

This is also what kills the instinct to hand-roll a rate limiter inside a flow. A developer who doesn't know this model reaches for a Choice router and an Object Store counter to reject the 101st request in a minute, and now that logic lives inside the artifact, has to be redeployed to change, and has to be reimplemented in every other API that needs the same protection. The policy layer exists precisely so that "how many requests per minute" is a governance decision made once, applied consistently across every API an organization runs, and changeable without touching a flow.

```mermaid
flowchart LR
  subgraph Sandbox["Sandbox API instance"]
    S1["Same artifact"] --> SP["Policies: none, or lenient"]
  end
  subgraph Prod["Production API instance"]
    P1["Same artifact"] --> PP["Policies: Client ID Enforcement<br/>+ JWT Validation<br/>+ Rate Limiting<br/>+ Threat Protection"]
  end
  ART["One Mule application (artifact)"] --> S1
  ART --> P1
  MGR["API Manager console"] -.->|"configures, per instance,<br/>no redeploy"| SP
  MGR -.->|"configures, per instance,<br/>no redeploy"| PP
```

### The included policy set

MuleSoft ships a standard library of policies you attach rather than build. Knowing the set by name — and by what problem each one actually solves — is most of what separates someone who can operate an API estate from someone who can only write flows.

- **Client ID Enforcement** — the API consumer presents a client ID and secret (issued through Exchange when they request access to the API, often gated by an SLA tier), and the policy rejects requests that don't carry a valid pair. This is *consumer identity*, not end-user identity — it answers "which registered application is calling," not "which human is behind it."
- **Rate Limiting** — caps the number of requests a consumer can make in a given window, protecting the backend from being overwhelmed and giving every consumer a predictable, fair slice of capacity.
- **Rate Limiting – SLA-based** — the same idea, but the limit is not one flat number for everyone; it varies by which SLA tier the consumer was approved for (a partner on a gold tier gets a higher ceiling than one on a free tier).
- **Spike Control** — a close cousin of rate limiting with a different job: it smooths out sudden bursts even when the consumer is under their overall quota, protecting the backend from a thundering-herd spike rather than from sustained overuse.
- **HTTP Caching** — caches responses at the gateway so repeated identical requests don't have to reach the implementation at all, cutting both latency and backend load.
- **CORS** — controls which browser-based origins are allowed to call the API from client-side JavaScript, enforced the way any CORS policy is: preflight handling and response headers.
- **IP allowlist / blocklist** — restricts (or excludes) callers by source IP or IP range, a coarse but often necessary control for partner integrations that call from known, fixed egress addresses.
- **JSON and XML Threat Protection** — inspects request bodies for payload-based attacks — the kinds of deeply nested or oversized structures designed to exhaust a parser — before the payload ever reaches the implementation's own parsing.
- **Header injection / removal** — adds or strips specific headers on the way through, useful for injecting a correlation ID the backend expects or scrubbing an internal header before a response leaves the building.
- **Message logging** — logs configurable parts of the request or response at the gateway, independent of whatever logging the flow itself does, which matters when you need an audit trail that exists even if the implementation's own logging is misconfigured or disabled.
- **Tokenization / detokenization** — replaces sensitive data with a token on the way in (or reverses it on the way out), a pattern for keeping sensitive values out of downstream systems that don't need to see the real value.

Each of these is a policy you *attach and configure*, not a component you write. The workflow described later in this lesson treats "which policies does this API need" as a design question with a right answer per API, not a checklist you apply uniformly everywhere.

### JWT Validation versus OAuth 2.0 Access Token Enforcement — the distinction that causes outages

This is the part of the policy layer where imprecision is expensive, so it deserves to be stated plainly and then repeated.

**JWT Validation** verifies a token's **signature**, plus its **audience**, **expiry**, and any **custom claims** you configure it to check. It does not care who issued the token, as long as the signature checks out against the key material you've configured and the claims match what you expect. This makes it the general-purpose choice whenever tokens are issued by an external identity provider that speaks JWT — which is most of them. If your organization already has an identity provider minting signed JWTs for its users or services, JWT Validation is very often the correct policy to reach for at the gateway.

**OAuth 2.0 Access Token Enforcement Using Mule OAuth Provider** does something narrower and easy to misread from the name alone: it **validates tokens, it does not issue them**. The name says "OAuth 2.0 Access Token Enforcement," and it is tempting to read that as "the thing that does OAuth for me, end to end." It doesn't. This policy is designed to pair specifically with the **Mule OAuth Provider** — MuleSoft's own token-issuing component — checking that a token presented at the gateway was legitimately issued by that provider and hasn't expired or been revoked. If your tokens are minted somewhere else — a third-party identity provider, a customer's own auth server — this policy is the wrong tool, because it has nothing to say about a token it didn't issue.

For third-party-issued OAuth tokens, the included variants are the **OpenID Connect Access Token Enforcement**, **PingFederate Access Token Enforcement**, and **OpenAM Access Token Enforcement** policies — each built to validate tokens against that specific external provider — or, again, **JWT Validation**, if the third-party provider's tokens are plain signed JWTs and you don't need provider-specific introspection.

The one-sentence version worth memorizing: **know who issues the token before you pick the policy that checks it.** A token issued by the Mule OAuth Provider gets the OAuth 2.0 Access Token Enforcement policy. A token issued by an external IdP gets OpenID Connect, PingFederate, or OpenAM enforcement — or JWT Validation if it's a general signed JWT. Reaching for the OAuth 2.0 Access Token Enforcement policy against a third-party-issued token is a real, documented category of production outage: the policy has no way to validate a token it didn't issue, and every request fails.

```mermaid
flowchart TD
  Q{"Who issued the token<br/>the caller is presenting?"}
  Q -->|"Mule OAuth Provider<br/>(MuleSoft's own issuer)"| A["OAuth 2.0 Access Token Enforcement<br/>Using Mule OAuth Provider<br/>(validates, does not issue)"]
  Q -->|"A third-party IdP:<br/>an OpenID Connect provider"| B["OpenID Connect<br/>Access Token Enforcement"]
  Q -->|"A third-party IdP:<br/>PingFederate"| C["PingFederate<br/>Access Token Enforcement"]
  Q -->|"A third-party IdP:<br/>OpenAM"| D["OpenAM<br/>Access Token Enforcement"]
  Q -->|"Plain signed JWT,<br/>any issuer, general case"| E["JWT Validation<br/>(signature + audience<br/>+ expiry + custom claims)"]

  A -.->|"wrong choice if the token<br/>came from elsewhere:<br/>every request fails"| X["Outage"]
```

### A request's trip through the gateway

Policies stack, and order matters: cheap, coarse checks run before expensive or identity-dependent ones, so a request that's going to be rejected anyway is rejected as early as possible. A typical ordering puts client identity first, then token validation, then rate limiting — reject an unrecognized consumer before you bother checking their token, and reject an invalid token before you bother tracking their rate-limit usage.

```mermaid
sequenceDiagram
  participant C as Caller
  participant G as Gateway
  participant CE as Client ID Enforcement
  participant JW as JWT Validation
  participant RL as Rate Limiting
  participant I as Implementation (Mule flow)

  C->>G: Request + client ID + JWT
  G->>CE: Check client ID
  alt Unknown or missing client ID
    CE-->>C: 401 Unauthorized
  else Client ID valid
    CE->>JW: Continue
    JW->>JW: Verify signature, audience, expiry, claims
    alt Token invalid or expired
      JW-->>C: 401 Unauthorized
    else Token valid
      JW->>RL: Continue
      RL->>RL: Check consumer's request count in window
      alt Over limit
        RL-->>C: 429 Too Many Requests
      else Under limit
        RL->>I: Forward request
        I-->>C: 200 with response
      end
    end
  end
```

### Three gateway flavors, one policy model

Policies are a consistent concept across the platform, but *where* they physically execute depends on which gateway flavor is fronting the API, and three coexist in a real estate.

The **embedded Mule Gateway** runs policies inside the Mule runtime itself, as part of the deployed application's own process. This is the default and most direct path for a Mule application: no separate proxy, the runtime enforces its own policies at the edge of the flow.

**MuleSoft Omni Gateway (formerly Anypoint Flex Gateway)** is a standalone, Envoy-based gateway that can front *any* API, regardless of what implements it — a Mule app, a service written in something else entirely, a legacy system with no gateway awareness of its own. It runs in one of two modes: **Connected mode**, where it's registered with and managed from the control plane, with policies configured through API Manager the same way you'd configure them for a Mule Gateway-fronted API; or **Local mode**, where policy is declared in local configuration files rather than pushed from the control plane — a shape that fits a GitOps workflow, where the policy configuration lives in version control and is deployed the same way application config is.

A note on the name: MuleSoft states this rename — Flex Gateway to Omni Gateway — is cosmetic and non-breaking, describing the same underlying runtime and configuration model under a new name. This lesson will not go further than that and will not assert that specific policy identifiers or Exchange asset coordinates are unchanged; if you're working against a specific asset reference, confirm it against current documentation rather than assuming continuity. What's safe to say is only: expect to see both names, "Flex Gateway" in older material and "Omni Gateway" going forward, referring to the same product.

**Runtime-Fabric-hosted gateways** are the third flavor — gateways running as workloads inside a customer-hosted Runtime Fabric Kubernetes environment, giving the same policy enforcement model to APIs deployed onto that infrastructure.

The practical consequence: the same policy — Rate Limiting, JWT Validation, whichever — can be enforced by any of the three, and the choice of *which* gateway flavor fronts a given API is a deployment and infrastructure decision, not a policy-design decision. Policy documentation is split by flavor because the enforcement point differs even when the policy's effect doesn't, which is a common source of confusion when a policy page you find doesn't match the gateway you're actually running.

```mermaid
flowchart TD
  subgraph Mule["Mule Gateway (embedded)"]
    MG["Runs inside the Mule runtime process"]
  end
  subgraph Omni["MuleSoft Omni Gateway (formerly Flex Gateway)"]
    OGC["Connected mode:<br/>managed from API Manager"]
    OGL["Local mode:<br/>declarative config files, GitOps-friendly"]
  end
  subgraph RTF["Runtime-Fabric-hosted gateway"]
    RG["Runs as a workload on<br/>customer-hosted Kubernetes (RTF)"]
  end

  MG -->|"fronts"| MA["Mule applications"]
  OGC -->|"fronts"| ANY1["Any API:<br/>Mule or non-Mule"]
  OGL -->|"fronts"| ANY2["Any API:<br/>Mule or non-Mule"]
  RG -->|"fronts"| RTFA["Workloads deployed<br/>onto Runtime Fabric"]

  APIM["API Manager<br/>(policy configuration)"] -.->|"configures"| MG
  APIM -.->|"configures"| OGC
  GIT["Version-controlled<br/>config files"] -.->|"declares"| OGL
```

## The workflow (copy this)

When you're deciding how to secure and govern a given API instance, work it in this order:

1. **Identify the consumer identity mechanism first.** Will callers present a client ID/secret (Client ID Enforcement), or does the API not need consumer-level identity at all? Decide this before touching token validation — an unrecognized consumer should be rejected before you spend effort validating their token.
2. **Find out who issues the token**, if the API requires one, before picking a policy. Ask specifically: is it the Mule OAuth Provider, or a named third-party IdP, or a general signed-JWT issuer? Do not guess. Write the answer down.
3. **Pick the matching enforcement policy**: OAuth 2.0 Access Token Enforcement Using Mule OAuth Provider only if the Mule OAuth Provider issued the token; OpenID Connect, PingFederate, or OpenAM enforcement for those specific third-party IdPs; JWT Validation for the general case of externally issued signed JWTs.
4. **Decide the traffic-shaping policies**: does this API need Rate Limiting, SLA-based Rate Limiting, or Spike Control — or some combination, since they solve different problems (sustained overuse versus tier-based fairness versus burst smoothing)?
5. **Decide the payload and edge policies**: does the API need JSON/XML Threat Protection, CORS (if browser clients call it directly), HTTP Caching, header injection/removal, IP allowlisting, message logging, or tokenization? Each is a yes/no decision per API, not a blanket default.
6. **Choose the gateway flavor last**, once the policy set is known: embedded Mule Gateway for a straightforward Mule-app deployment, Omni Gateway in Connected or Local mode when the API isn't a Mule app or when a GitOps-declared policy workflow is wanted, or a Runtime-Fabric-hosted gateway when the deployment target is customer-hosted Kubernetes.
7. **Confirm the policy is attached to the instance, in the right environment**, and verify sandbox and production can legitimately diverge — that's the point of the model, not an inconsistency to fix.

## Produce the artifact

Take one Experience API from your own decomposition (or from rung 2 of this ladder). Write its **policy manifest** as a short table with one row per policy, three columns: **policy name**, **what problem it solves for this specific API** (not the generic description — the actual reason this API needs it), and **which gateway flavor enforces it and why that flavor was chosen** for this API's deployment context.

The row that matters most is whichever authentication policy you chose. For that row, write one extra sentence naming exactly who issues the token this API expects, and confirm in writing that the policy you picked validates tokens from that specific issuer — not a plausible-sounding neighbor. If you can't answer "who issues the token" with a real answer, that gap is the artifact's actual finding: go find out before you attach a policy that will silently reject every legitimate caller.

## Pitfalls

- **Hand-rolling rate limiting or auth checks inside a flow.** If it's a cross-cutting concern that could apply to any API, it belongs in the policy layer, attached to the instance — not coded into the implementation, where it can't be changed without a redeploy and can't be reused across APIs.
- **Reaching for OAuth 2.0 Access Token Enforcement Using Mule OAuth Provider against a third-party-issued token.** This policy validates tokens from the Mule OAuth Provider specifically; pointed at a token from any other issuer, it has nothing to check against and every request fails. This is the single most common authentication-policy mistake in this material.
- **Assuming JWT Validation is a like-for-like substitute for provider-specific enforcement when provider-specific behavior (introspection, revocation checks) is actually required.** JWT Validation checks signature, audience, expiry, and configured claims — it is the general case, but if a design specifically needs the third-party IdP's own token lifecycle behavior, the named provider-specific policy (OpenID Connect, PingFederate, OpenAM) is the more precise choice.
- **Calling the current gateway "Flex Gateway" without noting the rename**, or conversely treating "Omni Gateway" as an unfamiliar new product rather than the same thing under its current name. Say "Omni Gateway (formerly Flex Gateway)" and expect to encounter both names in the wild.
- **Asserting that the Flex-to-Omni rename left specific policy IDs or Exchange asset coordinates unchanged.** MuleSoft states the change is cosmetic and non-breaking at the product level; going further and naming exact unchanged identifiers is not something this lesson — or you, without checking current documentation — should assert.
- **Treating one gateway version as "the" supported version.** More than one release line has taken patches recently; don't present a single version number as the only supported line.
- **Confusing Spike Control with Rate Limiting.** They solve adjacent but different problems — sustained-usage caps versus burst smoothing — and an API can legitimately need both at once.
- **Forgetting that sandbox and production divergence is the feature, not a bug to fix.** An API instance in sandbox with no auth policy and the same artifact in production with full enforcement is the policy model working as designed. Don't "fix" it by trying to make policy identical across environments.

## Terms used

- **API instance** — a specific registered deployment of an API in API Manager, within a specific environment (e.g., sandbox, production); the thing policies attach to, distinct from the underlying deployable artifact.
- **Client ID Enforcement** — a policy requiring a valid client ID/secret pair, establishing consumer (application) identity rather than end-user identity.
- **Rate Limiting / Rate Limiting – SLA-based** — policies capping request volume per consumer over a window, the SLA-based variant varying the cap by the consumer's approved SLA tier.
- **Spike Control** — a policy that smooths sudden traffic bursts, distinct from and complementary to Rate Limiting.
- **HTTP Caching** — a gateway-level policy that caches responses to avoid repeat hits to the implementation.
- **CORS** — a policy controlling which browser origins may call the API from client-side script.
- **IP allowlist / blocklist** — a policy restricting or excluding callers by source IP or range.
- **JSON and XML Threat Protection** — a policy inspecting request bodies for payload-based attacks before they reach the implementation.
- **Header injection / removal** — a policy that adds or strips specific headers on the way through the gateway.
- **Message logging** — a gateway-level logging policy, independent of any logging the implementation performs itself.
- **Tokenization / detokenization** — a policy that replaces sensitive values with tokens on the way in, or reverses the substitution on the way out.
- **JWT Validation** — a policy that verifies a token's signature, audience, expiry, and configured custom claims; the general-purpose choice for externally issued JWTs.
- **OAuth 2.0 Access Token Enforcement Using Mule OAuth Provider** — a policy that validates (does not issue) tokens, designed specifically to pair with the Mule OAuth Provider.
- **OpenID Connect / PingFederate / OpenAM Access Token Enforcement** — policy variants for validating tokens issued by those specific third-party identity providers.
- **Mule Gateway** — the embedded policy-enforcement point running inside the Mule runtime process itself.
- **MuleSoft Omni Gateway (formerly Anypoint Flex Gateway)** — the standalone, Envoy-based gateway that fronts APIs regardless of what implements them; MuleSoft states the rename is cosmetic and non-breaking.
- **Connected mode** — an Omni Gateway operating mode managed from the control plane, with policy configured through API Manager.
- **Local mode** — an Omni Gateway operating mode using declarative local configuration files, suited to a GitOps workflow.
- **Runtime-Fabric-hosted gateway** — a gateway running as a workload inside a customer-hosted Runtime Fabric Kubernetes environment.

## Going deeper

- The reliability layer this rung sits after — typed errors, retries, and idempotency — is [./L07-reliability-errors-retries-idempotency.md](./L07-reliability-errors-retries-idempotency.md); a flow that isn't correct under failure isn't worth policy-protecting.
- The deployment and operations layer this rung feeds into — CloudHub 2.0, Runtime Fabric, Runtime Manager, and the pipeline — is [./L09-deploy-and-operate.md](./L09-deploy-and-operate.md).
- The System/Process/Experience decomposition that determines which API even needs which policy set is [./L02-api-led-connectivity-three-layers.md](./L02-api-led-connectivity-three-layers.md).
- For the judgment call of when policy governance is worth the overhead at all — and when a thinner, unmanaged integration is honest — see [./L10-integration-architecture-judgment.md](./L10-integration-architecture-judgment.md).
- For the route-up summary of this rung alongside the whole ladder, see [../concepts.md](../concepts.md).
