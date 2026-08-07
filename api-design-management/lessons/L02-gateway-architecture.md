# Gateway architecture

> A gateway is the single reverse-proxy door every request walks through, so auth, rate-limiting, and logging happen once at the door instead of N times inside N services.

## Intuition

A building lobby has one reception desk. Every visitor signs in (auth), wears a badge (identity), follows the visitor policy (style/validation), and a guard notices anyone making too many trips upstairs (rate limits). The offices upstairs don't each hire a receptionist — they trust the lobby to enforce the baseline and only do their own work. The gateway is that lobby: all traffic enters through one choke point, and services behind it see only pre-vetted, pre-stamped requests.

## What's actually happening

The gateway is a **reverse proxy** running an **ordered pipeline**. The order is a security-and-efficiency gradient: reject the cheapest-to-reject, most-dangerous requests first, and only spend a backend call on requests that survive every gate.

```mermaid
flowchart TD
  C[Client] --> T[1. Terminate TLS]
  T --> R[2. Match route]
  R --> AN[3. Authenticate]
  AN -->|fail| E401[401]
  AN --> AZ[4. Authorize]
  AZ -->|fail| E403[403]
  AZ --> RL[5. Rate limit / quota]
  RL -->|fail| E429[429]
  RL --> TxR[6. Transform request]
  TxR --> U[7. Proxy to upstream]
  U --> TxS[8. Transform response]
  TxS --> Log[9. Log / meter]
  Log --> C
```

```
Client
 |(1) terminate TLS
 |(2) match route
 |(3) authenticate  --fail--> 401
 |(4) authorize     --fail--> 403
 |(5) rate limit    --fail--> 429
 |(6) transform request (add headers, strip secrets)
 |(7) proxy to upstream service
 |(8) transform response (strip internal headers)
 |(9) log / meter outcome
 v
Client
```

Why this exact order:
- **Authenticate before rate-limit** — per-client quotas need a client identity, so you must know *who* before you can count *their* requests. Flip these and an anonymous flood eats a real client's quota.
- **Rate-limit before proxy** — the whole point is shielding the upstream from load; checking after you've already called it defeats the purpose.
- **Log last** — so the record includes the real status code and latency, not a guess made before the upstream answered.

**Traffic taxonomy** decides the gateway's *shape*:

```mermaid
flowchart LR
  Out[Outside clients] -->|north-south: crosses trust boundary| GW[Central API gateway]
  GW --> S1[Service A]
  S1 <-->|east-west: inside boundary| S2[Service B]
  S2 <-->|via sidecars| S3[Service C]
```

```
North-south: outside client ---> [API gateway] ---> service   (crosses trust boundary)
East-west:   service A <---> service B <---> service C          (inside the boundary)
             governed by a SERVICE MESH: a proxy sidecar beside each instance
```

North-south traffic (outside clients hitting your edge) is what a classic central gateway guards. East-west traffic (service-to-service inside the boundary) at scale is governed by a **service mesh** — an Envoy sidecar riding alongside every service instance, applying the same pipeline concepts (auth, retries, tracing) but as distributed sidecars rather than one central door. Same ideas, opposite topology: one lobby vs a guard on every floor.

**Fail-open vs fail-closed** is a per-stage decision made under dependency failure:

```
Auth stage   -> FAIL CLOSED. Never admit unauthenticated traffic because a dep is down.
Quota stage  -> FAIL OPEN.   Better to serve briefly unmetered than to take the whole
                             API down because Redis blipped.
```

Getting this per-stage instead of one blanket policy is the mark of a mature gateway.

## Walkthrough

A concrete Fastify-shaped gateway (this is the L09 design-course PoC, seen through a management lens):

- `GET /proxy?upstream=...` runs the pipeline: lint/validate -> authenticate -> quota check -> proxy to one of several upstreams, adding `X-RateLimit-Remaining` and a client-identity header on the way out.
- Auth failures short-circuit to `401`/`403` *before* any quota work; quota exhaustion returns `429` + `Retry-After` *before* any upstream call.
- `GET /rules` exposes the enforced policy as data (the control-plane registry in miniature) so a caller or CI job can read the rulebook before sending anything.
- `GET /health` reports upstream + dependency status and returns `503` when a critical dependency is down — the exact signal a load balancer uses to pull an unhealthy instance out of rotation.
- **Graceful degradation**: if the quota store (Redis) is unreachable, the quota stage fails *open* (allow) while the auth and lint stages keep failing *closed* (enforce) — availability preserved without dropping the security floor.

Map each of those to a pipeline stage and you've internalized the architecture: routing, authN, authZ, rate-limit, transform, proxy, observe — in that order, every request.

## Tools

- **Fastify** — the HTTP/routing layer; its plugin scoping lets you register the whole gateway as a sub-application at a path prefix, mirroring production gateway structure.
- **Envoy** — the industry-standard data-plane proxy; the pipeline concepts here are literally its filter chain.
- **Istio / Linkerd** — service-mesh control planes for the east-west sidecar topology.
- **Kong / AWS API Gateway / Apigee** — managed north-south gateways; know that each is a control plane configuring a proxy.
- **NGINX / HAProxy** — the classic reverse proxies many gateways are built on or around.
- **Chrome DevTools -> Network** — inspect the headers the gateway adds/strips (`X-RateLimit-Remaining`, correlation ID) on real traffic.
