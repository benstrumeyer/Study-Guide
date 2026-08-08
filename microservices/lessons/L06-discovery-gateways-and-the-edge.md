# L06 — Discovery, Gateways, and the Edge

> **The hardcoded IP that worked until 3am**: The moment a container is rescheduled, that address is wrong — discovery and a stable gateway are how distributed systems stop breaking silently at the worst time.

**Tier:** Intermediate  ·  **Lesson handle:** An edge-and-discovery diagram for the sample system: the gateway with its cross-cutting concerns listed, north-south vs east-west paths marked, the internal discovery mechanism described, and one thing deliberately kept out of the gateway.

---

## Intuition

Picture a large company that has moved offices three times in the last two years. Every time someone in another building tries to call a colleague, they look up the number in the company directory. That directory doesn't care which floor Sarah sits on today — it just knows her name and whatever current extension the IT team assigned her this morning. The directory is always fresh because when Sarah's desk moves, her extension is updated automatically. Nobody rewrites their personal notebook of phone numbers every time the floor plan changes.

The building's front desk is a different thing. It sits at the main entrance, checks visitor badges, knows how to route someone to the right department without knowing the internal layout in detail, and is the only address published to the outside world. Couriers bring packages there. External guests sign in there. The receptionist handles the formality of first contact — identity check, access check, direction — so that the employees inside don't each have to deal with every stranger who walks in. What the front desk emphatically does not do is write code for the accounting team or approve purchase orders. It is thin and operational, not strategic.

Service discovery is the company directory. The API gateway is the front desk.

Your services are like employees who change desks whenever a new server starts or a container is rescheduled. Hardcoding an IP address is like writing Sarah's old extension in permanent marker. It works until it doesn't — and in a production environment that's autoscaling or doing rolling deployments, "doesn't" can happen at 3am without warning.

---

## What's actually happening

### The problem with hardcoded addresses

When you write a microservice that calls another service, you need an address. In the earliest stage of a system that has maybe two services and one developer, you set an environment variable to `http://localhost:8081` and move on. That works. What breaks it is reality: the target service starts running on multiple instances for load, it gets moved to a different host by a scheduler, it crashes and restarts on a new IP, or it undergoes a rolling deployment that brings instances up and down in sequence.

This is not a hypothetical edge case. In any container-orchestrated environment, the IP of a given container is an implementation detail of that specific run of that container. The next time it starts — even if nothing changed in the code — the IP is potentially different. Any service that hardcoded the old IP is now broken until someone manually updates a config value. At scale, "someone manually updates a config value" is a fire drill, not a workflow.

The fallacy at play here is one of the eight fallacies of distributed computing: the assumption that topology doesn't change. Topology changes constantly. Discovery is the mechanism that absorbs those changes automatically so that neither service developers nor operations teams have to track them by hand.

### Service discovery: the mechanism

Service discovery has two sides: registration and lookup.

**Registration** means that when a service instance starts, it announces itself — its name, its current address, and its health status — to a central registry or to a platform-level naming system. When the instance shuts down cleanly, it deregisters. When it crashes, a health check timeout causes the registry to deregister it automatically.

**Lookup** means that when service A wants to call service B, it asks the registry "give me a healthy instance of service B" rather than reading a hardcoded address. The registry returns a current address. The connection proceeds.

In practice, registration and lookup are often provided by the deployment platform itself rather than a separate piece of infrastructure you operate. In a Kubernetes environment, for example, every service gets a stable DNS name tied to a logical service object, and the platform manages which pods are currently healthy and should receive traffic. You call `http://payment-service/` and the platform resolves that to a healthy pod. You didn't hardcode anything, and when pods are rescheduled, the DNS entry stays stable.

In environments without that level of platform support, teams use purpose-built service registries. Services register on startup and send periodic heartbeats; the registry tracks health; clients query the registry at call time.

### Health information feeding discovery

Discovery without health awareness is dangerous. A registry that includes unhealthy instances is actively harmful — your client will try to connect to an instance that can't handle requests, the call will fail or time out, and you'll get errors that look like a bug in your service but are actually a routing problem.

The health signal that feeds discovery is a **health check** — a lightweight endpoint on each service instance that the registry (or platform) polls regularly. If the health check stops responding, or responds with an error code, the registry stops routing new traffic to that instance. It is effectively removed from the pool while it recovers. This is the mechanism that makes rolling deployments safe: new instances are only admitted to the pool when they pass health checks, and old instances are drained before being removed.

This connects health checks to two distinct concepts: **liveness** (is the process alive at all?) and **readiness** (is this instance ready to serve traffic?). A service can be alive — the process is running — but not ready — perhaps it's still loading a large cache or waiting for a database connection to establish. Discovery should only route traffic to instances that are both alive and ready.

```mermaid
sequenceDiagram
    participant B as InventoryService instance
    participant Reg as Service Registry
    participant A as OrderService
    B->>Reg: Register, name=inventory-service
    loop Every 10s
        Reg->>B: Health check GET /health/ready
        B-->>Reg: 200 OK
    end
    A->>Reg: Lookup healthy instance of inventory-service
    Reg-->>A: 10.0.4.12:8080
    A->>B: GET /stock/SKU-991
```
*Registration, health polling, and lookup — the mechanics behind "call the service by its logical name."*

A readiness response is small and specific — it says whether the instance is fit for traffic, not whether the process is merely running:

```json
GET /health/ready
200 OK
{ "status": "ready", "dependencies": { "database": "ok", "cache": "ok" } }
```

### Client-side vs server-side load balancing

Once the registry can return multiple healthy instances for a service, someone has to decide which one a given request goes to. That decision is load balancing, and it happens in one of two places.

**Client-side load balancing** means the calling service itself holds the list of healthy instances (retrieved from the registry) and picks one using a load-balancing algorithm — round-robin being the simplest, with variations that account for latency or current load. The caller makes the choice and connects directly to the chosen instance.

The tradeoff: client-side balancing is simpler in terms of infrastructure (no extra hop) and gives the client low-latency control over its routing decisions. The cost is that every client needs to implement balancing logic, every client needs to talk to the registry, and the registry client library needs to be updated and maintained across multiple services in potentially multiple languages.

**Server-side load balancing** means the caller connects to a single stable address — typically a load balancer or platform-managed VIP — and that intermediary makes the routing decision. The caller doesn't know how many instances exist or which one it hit. The platform handles instance selection.

The tradeoff: simpler callers (they just make an HTTP call to a stable address), but an extra network hop, and the load balancer itself becomes infrastructure you have to operate and scale.

In modern containerized environments, server-side load balancing is the dominant approach for service-to-service communication because the platform provides it for free via DNS and virtual IPs. Client-side balancing is more common in environments where the team is managing their own infrastructure and wants precise control over routing.

Neither is inherently better. The choice follows your operational context.

### The API gateway: one stable front door

Discovery solves the problem of services finding each other inside the system. It does not solve a different problem: how should the outside world reach your system at all?

If you expose your internal services directly to the internet, several things go wrong. Every service needs to terminate TLS. Every service needs to authenticate incoming requests. Every service needs to rate-limit callers to prevent abuse. Every service needs to handle CORS if it's being called from a browser. Every service needs to deal with the impedance mismatch between your internal API design (optimized for service-to-service communication) and what your external clients actually want. You end up with a large amount of duplicated cross-cutting logic spread across every service, implemented slightly differently each time, with inconsistent behavior.

The API gateway is the solution. It is the single address that external clients connect to. It is the only surface your system exposes publicly. Everything behind it is, from the outside world's perspective, an implementation detail.

The gateway handles cross-cutting concerns that apply to all incoming traffic:

- **TLS termination**: inbound connections are HTTPS; the gateway terminates TLS at the edge and may communicate internally over unencrypted channels within the trust boundary (with the appropriate network security controls in place)
- **Authentication**: the gateway verifies the identity of the caller — validating a token, calling an auth service, checking an API key — before routing the request downstream
- **Rate limiting**: the gateway enforces limits on how many requests a given client can make in a time window, protecting backend services from overload
- **Request routing**: the gateway maps an external path like `/v1/orders` to an internal service's address
- **Response aggregation** (in some implementations): a single external call can fan out to multiple internal services and the results composed before returning to the caller — reducing round trips for the client

These are all operational and cross-cutting. None of them are domain logic. The gateway doesn't know what an order is, doesn't calculate prices, doesn't apply business rules. It moves traffic and enforces policies.

### North-south vs east-west traffic

The distinction that makes the gateway's role clearer is the direction of traffic.

**North-south traffic** is the traffic that crosses the perimeter of your system: external clients calling into the system, and the system responding. "North" is conventionally the outside world; "south" is your services. This traffic is untrusted by definition. You don't know who the caller is, you can't assume they have good intentions, and you have to apply the full weight of authentication, authorization, rate limiting, and input validation. This is where the API gateway lives.

**East-west traffic** is service-to-service communication inside the system. Service A calling service B. This traffic stays inside the perimeter — on your internal network or within your cluster. The trust model is different. The services know each other. The traffic is generally considered trusted from a network standpoint (though defense in depth suggests you still verify service identity, which is what a service mesh handles).

Because the trust models are different, the infrastructure handling them is different. The gateway is heavy and security-conscious because north-south traffic needs it to be. East-west traffic generally does not go through the API gateway — routing every internal call through the gateway would add latency, create a bottleneck, and couple services that should communicate directly.

This is a critical distinction that gets blurred in practice. If you route east-west traffic through the API gateway, you've made the gateway a hub for internal communication, which means every service-to-service failure now routes through (and potentially involves) the gateway. You've also introduced unnecessary latency and a very large blast radius if the gateway has a problem. Keep the gateway at the edge where it belongs.

East-west traffic is instead handled by the service mesh (Linkerd, Istio, and similar tools), which operates at a lower level — typically as a sidecar proxy alongside each service instance — and provides service-to-service reliability, observability, and mutual TLS without requiring services to implement those concerns themselves. The mesh is a more advanced topic, but the key mental model is: gateway handles the boundary, mesh handles the interior.

### The gateway must stay thin

The most dangerous thing you can do with a gateway is put business logic in it. It starts small: a field that one client needs transformed, a response that needs a minor filter, a routing rule that depends on a business concept. The next week, another transformation goes in. A month later, the gateway has accumulated enough conditional logic that deploying a new external API feature requires changing the gateway.

You have now built a monolith at the worst possible place: the single entry point to your entire system. Every deployment is a risk. Every change to a business rule touches the thing that handles all external traffic.

The rule is simple: if the logic is in terms of business concepts — orders, customers, products, rules — it belongs in a service. If the logic is purely operational — routing, authentication policy, rate limits, protocol translation — it belongs in the gateway. When you feel the pull to add business logic to the gateway, the right answer is almost always to push that logic into the appropriate service and have the gateway route to it.

A corollary: when different external clients (a mobile app, a web frontend, a third-party API consumer) need meaningfully different views of the same underlying data, the right pattern is often a **Backend for Frontend** (BFF) — a thin service that composes responses for a specific client type — rather than piling client-specific logic into the gateway. The gateway routes to the BFF; the BFF knows what the mobile app needs and calls the relevant internal services.

### The gateway as a single point of failure

The flip side of having one stable front door is that if the door is locked, nothing gets in. An API gateway that goes down takes your entire externally visible system down with it, regardless of whether all your services are healthy and running.

The mitigation is obvious but must be stated: the gateway must be highly available. In practice this means running multiple instances of the gateway, with a load balancer in front of them, across multiple availability zones. The gateway must be stateless (or minimize state) so that any instance can handle any request. Its configuration must be deployable without downtime.

This is not a reason to avoid a gateway — it's a reason to treat the gateway as critical infrastructure and invest in its reliability from the start. The same argument applies to any system boundary: the front door of your house needs a good lock and a spare key, not just one lock.

### The spectrum: no gateway to mesh

It helps to think of this as a spectrum rather than a binary choice.

At one end: **direct exposure**. Each service is accessible from the internet on its own port. Clients know which service to call. There is no shared perimeter. This is only appropriate for very early internal tooling or development environments — it provides no security boundary and no unified surface.

The next step: **reverse proxy**. A single nginx or similar process sits in front and handles TLS termination and basic routing by hostname or path. No application-layer concerns like authentication. Suitable for simple systems where services handle their own auth.

Beyond that: **full API gateway**. A purpose-built gateway handles TLS, auth, rate limiting, routing, and potentially response aggregation. This is the standard choice for systems with real external traffic.

For complex frontend needs: **BFF per client**. Each major client type (mobile, web, third party) gets its own thin service that orchestrates calls to internal services and composes a response. The gateway routes to the correct BFF.

And for east-west traffic at scale: **service mesh**. The mesh handles mutual TLS between services, retry policies, circuit breaking, and observability at the network level, without requiring services to implement these concerns. This is additional infrastructure with its own operational cost — worth it when east-west reliability and observability have become genuine operational pain points.

Most systems don't need the full mesh. Most systems with real external traffic do need at least a gateway with auth and rate limiting.

---

## The workflow (copy this)

When designing the edge and discovery layer for a service system, follow these steps:

1. **List every external client type.** Mobile app, web frontend, third-party partners, internal tooling. For each, note what they need: which operations, what data shape, what auth mechanism.

2. **Identify cross-cutting concerns.** Walk through: TLS termination, authentication, authorization, rate limiting, CORS, request logging, request ID injection. For each: should this happen at the gateway once, or does each service need to do it? Everything that applies uniformly to all external traffic is a gateway concern.

3. **Identify north-south paths.** Draw the paths from each external client type to the internal services they ultimately need. These paths cross the gateway.

4. **Identify east-west paths.** Draw the paths between internal services. These paths do not go through the gateway. Mark them separately.

5. **Choose a discovery mechanism.** If you're in a container orchestration platform, identify what it provides: DNS-based service names, virtual IPs, health check integration. If you're operating your own infrastructure, specify how services register and look up each other. Document the health check contract: what endpoint, what it checks, what constitutes a healthy response.

6. **Decide on one thing deliberately excluded from the gateway.** This is the discipline check. Find something that might feel tempting to put there — a response transformation, a business rule, a routing condition that depends on domain concepts — and explicitly note that it belongs in a service, with a reason.

7. **Draw the diagram.** One box for the external world. One box for the gateway with its cross-cutting concerns listed inside. Arrows from the gateway to internal services (north-south). Arrows between internal services (east-west). The discovery mechanism labeled on east-west paths. The one excluded thing noted with where it actually lives.

8. **Check for gateway thickness.** If the gateway configuration has conditionals that reference business concepts (customer tier, order state, product type), move that logic into a service.

9. **Check for SPOF risk.** Is the gateway deployed as multiple instances? Is there a load balancer in front of it? Can it be deployed without downtime?

---

## Produce the artifact

This is the edge-and-discovery diagram for a sample e-commerce system with three services: Order Service, Inventory Service, and Notification Service.

```
┌──────────────────────────────────────────────────────────────────┐
│                        EXTERNAL WORLD                            │
│   Mobile App    Web Frontend    Partner API                      │
└───────────────────────────┬──────────────────────────────────────┘
                            │  NORTH-SOUTH (untrusted)
                            │  HTTPS
                            ▼
┌──────────────────────────────────────────────────────────────────┐
│                         API GATEWAY (HA, 2+ instances)           │
│                                                                  │
│  Cross-cutting concerns handled here:                            │
│  ✓ TLS termination                                               │
│  ✓ Authentication (token validation → Auth Service)              │
│  ✓ Rate limiting (per-client, per-endpoint)                      │
│  ✓ Request ID injection (correlation ID on every request)        │
│  ✓ Path-based routing (/orders → Order Service, etc.)            │
│  ✓ CORS policy                                                   │
│                                                                  │
│  Deliberately NOT here:                                          │
│  ✗ Order discount logic (belongs in Order Service)               │
└────────────┬───────────────────┬────────────────────────────────┘
             │                   │
             ▼                   ▼
  ┌──────────────────┐   ┌──────────────────┐
  │   Order Service  │   │Inventory Service │
  │  (3 instances)   │   │  (2 instances)   │
  └────────┬─────────┘   └──────────────────┘
           │                       ▲
           │  EAST-WEST            │
           │  (internal trust      │  Discovery: platform DNS
           │   boundary)           │  "inventory-service"
           │  via service name,    │  resolves to healthy
           │  not gateway          │  instances automatically
           └───────────────────────┘

  Notification Service: consumed via async events (message queue),
  not via direct HTTP call — no discovery entry needed for sync path.

Discovery mechanism: Kubernetes-style platform DNS.
Each service is addressable by logical name. Platform health checks
(readiness probe on /health/ready) gate traffic admission.
New instances receive traffic only after passing readiness check.
```

**Reading this diagram:**
- The gateway box lists every cross-cutting concern it owns. If something isn't in that list, it lives in a service.
- North-south arrows cross the gateway. East-west arrows bypass it entirely.
- The "deliberately NOT here" note is the discipline check: discount logic is a business rule and belongs inside the Order Service, even if it was tempting to add a routing condition to the gateway.
- The discovery mechanism is named: platform DNS with readiness probes. Any engineer reading this knows how services find each other.

---

## Pitfalls

**Pitfall 1: The fat gateway**
The tell: the gateway configuration has `if` statements that reference concepts like "premium customer", "trial account", or "product category". Engineers start routing to different backends based on business rules, or the gateway is transforming response payloads to reshape domain objects for clients.
Fix: every piece of logic that refers to a domain concept belongs in a service. The gateway's routing rules should be structural — path prefix, hostname, method — not semantic. Move business logic to a BFF or to the relevant domain service, and keep the gateway purely operational.

**Pitfall 2: Gateway as single point of failure**
The tell: one gateway instance, no load balancer, a deployment that takes the gateway down for thirty seconds during updates. Everything fails whenever the gateway is touched.
Fix: treat the gateway as critical infrastructure from day one. Run multiple stateless instances, put a load balancer in front, deploy with rolling updates or blue-green. The gateway needs at least the same availability guarantees as the most critical service behind it.

**Pitfall 3: Each service re-implementing auth**
The tell: every service has its own token validation code, its own user lookup, its own permission check. When the auth scheme changes, ten services need updates. Auth bugs appear in unexpected places because implementations diverge.
Fix: authentication belongs at the gateway. The gateway validates the token, extracts the caller's identity, and passes it downstream as a trusted header (after verifying the token's signature — don't trust caller-supplied identity claims). Services trust that if a request reached them through the gateway, the identity header is authentic. They may still do fine-grained authorization ("does this user have permission to do this specific thing?") but the authentication step — verifying the caller is who they claim to be — happens once at the edge.

**Pitfall 4: Exposing internal services directly**
The tell: there's a gateway, but some services also have ports open to the internet for "convenience" during development, and those ports were never closed. Or: partner integrations were given direct URLs to internal services to avoid gateway configuration.
Fix: the gateway is the only public address. Internal services should not be reachable from outside the trust boundary. This is not only a routing concern — it's a security boundary. Remove direct exposure and route everything through the gateway, even if it requires gateway configuration work.

**Pitfall 5: Routing east-west traffic through the gateway**
The tell: service A calls service B by going out to the gateway's external address and back in. The gateway logs show internal service names as callers. Latency for internal calls is higher than expected and depends on gateway health.
Fix: east-west traffic should use the discovery mechanism directly — platform DNS or a service registry — and bypass the gateway entirely. The gateway is for the perimeter, not the interior. Internal calls should be direct service-to-service, using logical service names that resolve via discovery.

**Pitfall 6: Service mesh sprawl with no clear payoff**
The tell: a team adds a service mesh because it sounds like the right architecture, but east-west reliability isn't a genuine operational pain point. The mesh adds operational complexity, a new failure mode (the sidecar proxy), and a steep learning curve, but the actual benefit — automatic retries, mutual TLS, traffic splitting — isn't being used or isn't needed.
Fix: add the mesh when east-west observability or reliability has become a real operational problem, not as infrastructure-for-its-own-sake. Most systems can go a long way with application-level resilience patterns and good service discovery without a mesh. Choose infrastructure when the pain is real, not when the diagram looks sophisticated.

---

## Terms used

- **Service discovery**: the mechanism by which a service locates a healthy instance of another service at runtime, without relying on a hardcoded address.
- **Service registry**: the central store that holds the current set of healthy service instances, updated as instances start and stop.
- **Client-side load balancing**: the calling service retrieves a list of healthy instances from the registry and selects one itself, using a load-balancing algorithm.
- **Server-side load balancing**: the calling service connects to a stable address (a load balancer or platform VIP) and the intermediary selects the backend instance.
- **API gateway**: a single entry point for all external traffic into a system, responsible for TLS termination, authentication, rate limiting, routing, and other cross-cutting concerns.
- **Backend for Frontend (BFF)**: a thin service dedicated to a specific external client type (mobile, web, partner), composing responses from internal services to match what that client needs, sitting between the gateway and the domain services.
- **North-south traffic**: traffic that crosses the system's external perimeter — from external clients into the system and back out. Untrusted; handled by the gateway.
- **East-west traffic**: traffic between services inside the system's perimeter. Generally trusted from a network standpoint; should bypass the gateway and use discovery directly.
- **Service mesh**: infrastructure (typically sidecar proxies alongside each service instance) that handles east-west reliability, mutual TLS, observability, and traffic management at the network level, without requiring services to implement these concerns.
- **Cross-cutting concern**: a behavior that applies uniformly across multiple services and is best handled in one place rather than duplicated in each service — TLS termination, authentication, and rate limiting are examples.
- **TLS termination**: the process of decrypting inbound HTTPS traffic at the gateway so that internal services can communicate over unencrypted channels within the trust boundary.
- **Rate limiting**: enforcing a maximum number of requests a caller can make within a time window, protecting backend services from overload and abuse.
- **Single point of failure (SPOF)**: a component whose failure causes the entire system to fail. The gateway must be made highly available to avoid being a SPOF.
- **Health check**: a lightweight endpoint on a service instance that reports whether the instance is healthy and ready to serve traffic, used by discovery and load balancing to route only to healthy instances.
- **Liveness probe**: a health check that answers "is this process alive?" — used to decide whether to restart the instance.
- **Readiness probe**: a health check that answers "is this instance ready to serve traffic?" — used to gate traffic admission in rolling deployments.
- **Eight fallacies of distributed computing**: a classic list of false assumptions engineers make about distributed systems, including that the network is reliable and that topology doesn't change. Discovery directly addresses the topology fallacy.
- **Correlation ID**: a unique identifier injected at the gateway on every incoming request and propagated through all downstream service calls, allowing the full path of a request to be traced across services in logs.

---

## Going deeper

**Read:**
- The "strangler fig" literature discusses gateways in the context of migration: you can route some paths to a legacy system and others to new services, which makes the gateway central to incremental extraction. That's rung 10.
- The original "Release It!" by Michael Nygard covers stability patterns — circuit breakers, timeouts, bulkheads — in the context of the same distributed systems mindset this lesson covers.

**Practice:**
- Take your edge-and-discovery diagram and mark every east-west call. For each one, write down what happens if the target service is healthy but responding slowly — not down, just slow. Does your caller wait indefinitely? Does it have a timeout? What does the caller do when the timeout fires?
- This is the specific question that drives rung 7.

**Bridge to rung 7:**
This lesson assumed the services behind the gateway are responsive. Rung 7 removes that assumption. When service B is up and passing health checks but taking ten seconds to respond instead of one hundred milliseconds, discovery still routes traffic to it, the gateway still forwards the request, and now service A is blocked waiting for a response. That blocking propagates: A holds a connection, A's thread pool fills up, other callers of A start timing out too. A single slow dependency cascades into a system-wide slowdown. The patterns that prevent this — timeouts, retries with backoff and jitter, circuit breakers, bulkheads — are the subject of rung 7: resilience against partial failure.
