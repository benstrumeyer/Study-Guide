# L04 — The API Boundary: Re-Checking Everything at Every Hop

One-line: Enforce authn, authz, and schema validation at the API boundary itself, treating even internal service calls as untrusted.

## Intuition

A building lobby checks your badge at the front door. A well-run building *also* checks your badge at the elevator, and again at the floor, and again at the server room. Not because the lobby guard is incompetent — because the lobby guard can be tricked, can be off duty, can be looking at their phone, and because there's a loading dock around back that doesn't go through the lobby at all.

In a distributed system, the "loading dock" is real and it's bigger than people think: internal VPC traffic, service-mesh east-west calls, a debug port someone opened during an incident and forgot to close, a batch job that calls the order service directly instead of going through the gateway, a new microservice a different team stood up last sprint that nobody told the gateway team about, and — the one that actually shows up in breach reports — an attacker who already popped one low-value service and is now pivoting laterally, making requests that look "internal" by every network signal you have.

If your orders service's authorization logic is "trust whatever the gateway already checked," then the orders service's real security boundary isn't the orders service. It's whatever the *weakest* thing that can reach it enforces. Usually that's nothing, because nothing else in the path was built to be a security boundary — it was built to route traffic fast.

This lesson is about killing the phrase "the gateway already checked that" as a justification for skipping checks anywhere else. Every service, at every hop, re-authenticates who's calling, re-authorizes what they're allowed to do to the specific resource in front of it, and re-validates that the payload is shaped like what it expects — regardless of what already happened upstream.

## What's actually happening

A **trust boundary** is not a place on a network diagram. It's the exact point where a request crosses from one party's control into another's — where the receiving code can no longer *verify by construction* that the necessary checks already happened, happened correctly, and are still true right now. Every one of these is a trust boundary:

- Browser → edge (covered in L02, L03)
- Edge/gateway → first internal service
- Service A → Service B (even in the same VPC, same cluster, same team)
- Service → shared database, queue, or cache
- CI runner → deployed artifact (covered in L08)
- Human operator → admin API

The mistake this lesson targets is believing that network position substitutes for one of these checks. "It's inside our VPC" tells you *where a packet came from topologically*. It tells you nothing about *who is asking* or *what they're allowed to do*. VPCs, subnets, and security groups are useful — they're part of `blast-radius-and-network-segmentation` (L07) — but segmentation limits what can *reach* a service; it does not decide what a request is *allowed to do* once it arrives. Those are different jobs, done by different code, and conflating them is how "internal-only" services end up with zero authorization logic.

Here's the concrete failure this produces. A gateway authenticates a user, resolves their identity, and forwards the request to `orders-service` with a header like `X-User-Id: 4821` and `X-Roles: customer`. `orders-service` trusts those headers because "only the gateway can set them." But:

- Any pod inside the same cluster can send a request directly to `orders-service`'s ClusterIP and set that header itself — nothing enforces that the header can *only* originate from the gateway unless the service explicitly checks the calling identity (mTLS cert, signed token) rather than the header's mere presence.
- A misconfigured ingress rule, a leftover NodePort, or a debug tunnel opened during an incident can expose `orders-service` directly to traffic that never touched the gateway at all.
- A compromised adjacent service (say, `recommendations-service`, which nobody thought was security-sensitive) can now forge any header it wants to any service that trusts headers over cryptographic identity.

This is `no-single-point-of-trust` in its purest form: the moment exactly one layer's check is load-bearing for the entire system's authorization, that layer *is* the system's actual security boundary, whether or not anyone designed it to be. `boundary-enforcement-at-every-hop` means the same three checks — **who is this** (authn), **are they allowed to do this specific thing** (authz), **is the payload well-formed** (schema) — are repeated, independently, at every hop that receives a request, including hops that "shouldn't" need it because they're internal.

```mermaid
sequenceDiagram
    participant Browser
    participant Gateway
    participant Orders as Orders Service
    participant Billing as Billing Service

    Browser->>Gateway: POST /orders/42/refund, user JWT
    Gateway->>Orders: forward, user JWT attached
    Orders->>Orders: authenticate, authorize ownership, validate schema
    Orders-->>Gateway: 200 refund processed
    Gateway-->>Browser: 200 refund processed

    Billing->>Orders: direct call, service JWT attached
    Orders->>Orders: authenticate, authorize scope, validate schema
    Orders-->>Billing: 200 eligibility response
    Note over Orders: same three checks run on both paths,<br/>regardless of which hop the request took to arrive
```

*Orders-service re-checks identity, authorization, and schema at its own boundary whether the caller came through the gateway or reached it directly.*

## The workflow

1. **Map every entry point into the service.** Not just the route through the gateway — also service-mesh calls, queue consumers, cron/batch jobs, admin CLIs, and debug endpoints. If you can't list them, you can't secure them.
2. **Name the trust boundary at each entry point.** Who is the caller, what identity do they present (JWT? mTLS cert? nothing?), and what network zone are they coming from. Write this down; it's the input to a threat model (see `threat-modeling` in Going Deeper).
3. **Pick an authentication mechanism that isn't network position.** JWT verified against the issuer's public key (not just "a JWT-shaped string is present"), mTLS with a SPIFFE/SPIRE workload identity, or a short-lived signed service token minted per-call. A header set by an upstream proxy is not authentication unless the receiving service can *cryptographically* prove the header could only have come from that proxy (e.g., the gateway signs the forwarded identity, and the service verifies the signature).
4. **Define authorization per route AND per resource.** "This route requires a valid token" is necessary but not sufficient. "This user is allowed to refund *this specific order*, which they own" is the check that actually stops IDOR (Insecure Direct Object Reference) and horizontal privilege escalation. Route-level authz alone lets Alice, authenticated with her own valid token, refund Bob's order by changing an ID in the URL.
5. **Attach and enforce a schema per route.** Every field, every nesting level, every array element — not just the top-level envelope. Reject unknown fields by default (`additionalProperties: false`) so you're not silently trusting fields your business logic wasn't built to expect.
6. **Implement this as middleware owned by the service itself**, not only as shared logic at the gateway. The gateway's copy is a UX/perf optimization (fail fast, don't waste a hop) — the service's copy is the actual control.
7. **Write the bypass test.** Prove that a request sent directly to the service, skipping the gateway/edge entirely, is still rejected under the same rules. This is the artifact for this lesson — see below.
8. **Log and alert on rejections at the service boundary**, not just at the gateway. A spike in service-level 401/403s that don't correlate with gateway-level rejections is a strong signal something is bypassing the front door (feeds into `assume-breach-and-observability`, L09).

## Produce the artifact

The scenario: `orders-service` sits behind an API gateway. `billing-service` also calls `orders-service` directly (service-to-service, inside the cluster) to check refund eligibility. Both paths — through the gateway, and internal service-to-service — must be independently authenticated, authorized, and schema-validated by `orders-service` itself.

**`orders-service/middleware/boundary.js`** — the reusable authn/authz/schema chain, applied at the service's own boundary:

```javascript
// orders-service/middleware/boundary.js
const jwt = require('jsonwebtoken');
const Ajv = require('ajv');
const ajv = new Ajv({ allErrors: true, removeAdditional: false });

const JWKS_ISSUER = process.env.AUTH_ISSUER; // e.g. https://auth.internal/orders
const JWKS_CLIENT = require('./jwks-client'); // fetches + caches issuer's public keys

// 1. AUTHENTICATE — verify identity cryptographically, never trust a header
// because "only the gateway sets it." Accepts either a user JWT (gateway
// path) or a service JWT (internal service-to-service path) — both are
// verified the same way, against the same issuer.
async function authenticate(req, res, next) {
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'missing_token' });
  }
  const token = authHeader.slice('Bearer '.length);
  try {
    const key = await JWKS_CLIENT.getSigningKey(token);
    const claims = jwt.verify(token, key, {
      issuer: JWKS_ISSUER,
      algorithms: ['RS256'],
    });
    // req.principal is derived ONLY from the verified token, never from
    // caller-supplied headers like X-User-Id or X-Roles.
    req.principal = {
      id: claims.sub,
      type: claims.type,      // 'user' | 'service'
      scopes: claims.scopes ?? [],
    };
    next();
  } catch (err) {
    return res.status(401).json({ error: 'invalid_token', detail: err.message });
  }
}

// 2. AUTHORIZE — route-level scope check AND resource-level ownership check.
// Takes the resource loader so it can compare the caller against the
// actual entity being touched, not just the route pattern.
function authorize(requiredScope, loadResourceOwner) {
  return async (req, res, next) => {
    if (!req.principal.scopes.includes(requiredScope)) {
      return res.status(403).json({ error: 'insufficient_scope' });
    }
    if (loadResourceOwner) {
      const ownerId = await loadResourceOwner(req.params);
      const isSelf = req.principal.type === 'user' && req.principal.id === ownerId;
      const isTrustedService = req.principal.type === 'service'
        && req.principal.scopes.includes('orders:read-any');
      if (!isSelf && !isTrustedService) {
        return res.status(403).json({ error: 'not_resource_owner' });
      }
    }
    next();
  };
}

// 3. VALIDATE SCHEMA — strict, per-route, rejects unknown fields.
function validateBody(schema) {
  const validate = ajv.compile({ ...schema, additionalProperties: false });
  return (req, res, next) => {
    if (!validate(req.body)) {
      return res.status(400).json({ error: 'invalid_payload', details: validate.errors });
    }
    next();
  };
}

module.exports = { authenticate, authorize, validateBody };
```

**`orders-service/routes/orders.js`** — wiring it onto the refund route, applied at the *service*, independent of whatever the gateway already did:

```javascript
// orders-service/routes/orders.js
const express = require('express');
const router = express.Router();
const { authenticate, authorize, validateBody } = require('../middleware/boundary');
const { getOrderOwnerId, refundOrder } = require('../repo/orders');

const refundSchema = {
  type: 'object',
  required: ['amountCents', 'reason'],
  properties: {
    amountCents: { type: 'integer', minimum: 1, maximum: 100000 },
    reason: { type: 'string', enum: ['customer_request', 'fraud', 'duplicate'] },
  },
};

router.post(
  '/orders/:orderId/refund',
  authenticate,
  authorize('orders:refund', (params) => getOrderOwnerId(params.orderId)),
  validateBody(refundSchema),
  async (req, res) => {
    const result = await refundOrder(req.params.orderId, req.body);
    res.status(200).json(result);
  }
);

module.exports = router;
```

**`orders-service/test/boundary.bypass.test.js`** — the proof artifact: hits `orders-service` *directly on its own port*, never through the gateway, and shows every check still holds.

```javascript
// orders-service/test/boundary.bypass.test.js
const request = require('supertest');
const jwt = require('jsonwebtoken');
const app = require('../app'); // orders-service's own express app, port 4001,
                                // reachable directly inside the cluster —
                                // this test never touches the gateway on :443.

const { testSigningKey, otherOrderOwnerId } = require('./fixtures');

describe('orders-service boundary — direct calls bypassing the gateway', () => {
  test('rejects request with no token at all', async () => {
    const res = await request(app)
      .post('/orders/ord_123/refund')
      .send({ amountCents: 500, reason: 'customer_request' });
    expect(res.status).toBe(401);
  });

  test('rejects a spoofed "trusted internal" header with no valid token', async () => {
    // Simulates a compromised adjacent pod that knows the gateway sets
    // X-User-Id / X-Internal-Request and tries to forge them directly.
    const res = await request(app)
      .post('/orders/ord_123/refund')
      .set('X-Internal-Request', 'true')
      .set('X-User-Id', 'ord_123_owner')
      .set('X-Roles', 'admin')
      .send({ amountCents: 500, reason: 'customer_request' });
    expect(res.status).toBe(401); // headers alone are never trusted
  });

  test('rejects a validly signed token that lacks the required scope', async () => {
    const token = jwt.sign(
      { sub: 'user_42', type: 'user', scopes: ['orders:read'] },
      testSigningKey,
      { algorithm: 'RS256', issuer: process.env.AUTH_ISSUER }
    );
    const res = await request(app)
      .post('/orders/ord_123/refund')
      .set('Authorization', `Bearer ${token}`)
      .send({ amountCents: 500, reason: 'customer_request' });
    expect(res.status).toBe(403);
    expect(res.body.error).toBe('insufficient_scope');
  });

  test('rejects an authenticated, correctly scoped user refunding someone else\'s order', async () => {
    const token = jwt.sign(
      { sub: 'user_42', type: 'user', scopes: ['orders:refund'] },
      testSigningKey,
      { algorithm: 'RS256', issuer: process.env.AUTH_ISSUER }
    );
    // ord_123 is owned by otherOrderOwnerId, not user_42 — resource-level
    // authz must catch this even though the route-level scope check passed.
    const res = await request(app)
      .post('/orders/ord_123/refund')
      .set('Authorization', `Bearer ${token}`)
      .send({ amountCents: 500, reason: 'customer_request' });
    expect(res.status).toBe(403);
    expect(res.body.error).toBe('not_resource_owner');
  });

  test('rejects a well-authorized request with a malformed body', async () => {
    const token = jwt.sign(
      { sub: otherOrderOwnerId, type: 'user', scopes: ['orders:refund'] },
      testSigningKey,
      { algorithm: 'RS256', issuer: process.env.AUTH_ISSUER }
    );
    const res = await request(app)
      .post('/orders/ord_123/refund')
      .set('Authorization', `Bearer ${token}`)
      .send({ amountCents: -50, reason: 'because_i_said_so' }); // fails schema
    expect(res.status).toBe(400);
  });

  test('accepts a fully valid direct call — no gateway involved', async () => {
    const token = jwt.sign(
      { sub: otherOrderOwnerId, type: 'user', scopes: ['orders:refund'] },
      testSigningKey,
      { algorithm: 'RS256', issuer: process.env.AUTH_ISSUER }
    );
    const res = await request(app)
      .post('/orders/ord_123/refund')
      .set('Authorization', `Bearer ${token}`)
      .send({ amountCents: 500, reason: 'customer_request' });
    expect(res.status).toBe(200);
  });
});
```

The point of the last three tests together: the service enforces the *same* rules whether the caller is a browser that went through TLS, WAF, and the gateway, or a raw `supertest` client hitting port 4001 directly. Nothing in `orders-service`'s own code path is conditional on "did this arrive via the gateway." That's what makes this a boundary check rather than a perimeter check — it holds regardless of which hop the request took to get here.

## Pitfalls

| Failure mode | What it looks like | Why it happens |
|---|---|---|
| **"Gateway already checked it" header trust** | Service reads `X-User-Id`/`X-Roles` and treats presence as proof | Header can be set by anyone who can reach the service directly; nothing binds it cryptographically to the gateway |
| **Network zone mistaken for authorization** | "It's inside the VPC, so it's trusted" | Segmentation answers *where from*, not *who* or *allowed to do what* — different questions, different code |
| **Envelope validated, payload not** | Schema checks top-level shape (`{orderId, body}`) but not nested fields or array elements inside `body` | Validation added once at the route, never extended as the payload grew |
| **Route-level authz standing in for resource-level authz** | Any authenticated user with `orders:refund` scope can refund *any* order, not just their own | Easier to write "has scope X" than "has scope X for entity Y"; ships fine until someone changes an ID in the URL |
| **"Internal-only" endpoints left unauthenticated** | A service-to-service route skips auth "because only other services call it" | True on day one; false the day a debug script, migration job, or attacker-controlled pod also calls it |
| **Gateway and service schemas drift** | Gateway validates against an OpenAPI spec that's stale relative to what the service actually accepts/rejects | Two copies of the same contract, updated independently, nobody owns keeping them in sync |
| **mTLS used only for encryption** | Service terminates mTLS but never inspects the client cert's identity against a policy | Treated as "TLS but internal," not as an authn signal — same bug as JWT-shaped-string trust |
| **Service mesh assumed to enforce authz** | "We have Istio/Linkerd, so this is handled" | Mesh AuthorizationPolicies are frequently left in audit/permissive mode, or default to allow-all until someone explicitly locks them down |
| **Batch jobs and queue consumers skip HTTP middleware** | A cron job or SQS consumer calls the domain function directly (`refundOrder()`), bypassing the boundary middleware entirely because it never goes through Express routing | The check lived in HTTP middleware instead of the domain layer, so any non-HTTP entry point gets none of it — this is exactly why L05 pushes authz into the application logic itself, not just the route |
| **Rejections invisible** | 401/403/400 at the service level aren't logged with enough context to tell "expected client bug" from "someone probing a bypassed boundary" | Boundary enforcement without observability just produces silent drops nobody investigates |

## Terms used

- **no-single-point-of-trust** — design stance that every layer must assume every other layer can fail, be bypassed, or be wrong; no single check is allowed to be load-bearing for the whole system.
- **trust-boundary** — the exact point a request crosses from one party's control (network zone, team, pipeline) into another's, where the receiver can't verify by construction that upstream checks already ran correctly.
- **client-side-controls-are-ux-not-security** — anything enforced in a browser or app is convenience for honest users, never a guarantee against a motivated one (L02).
- **perimeter-controls-edge-and-transport** — TLS, WAF, CDN, rate limiting: the first gate a request passes through, necessary but bypassable by anyone already inside (L03).
- **boundary-enforcement-at-every-hop** — this lesson's core idea: authn, authz, and schema checks repeated independently at every service boundary a request crosses, including internal, "trusted" calls.
- **structural-vs-compensating-controls** — a structural control makes a failure impossible by construction (e.g., resource-scoped authz that can't be satisfied by any token not owning the resource); a compensating control limits damage after the fact (e.g., rate limiting, alerting). Boundary enforcement is structural; logging the rejection is compensating.
- **in-depth-app-logic-checks** — authorization and business-rule enforcement living inside the domain code path itself, not only in HTTP middleware — so non-HTTP entry points (queues, batch jobs) inherit it too (L05).
- **data-at-rest-as-last-line** — encryption and least-privilege data access as the backstop if every check above the database fails (L06).
- **blast-radius-and-network-segmentation** — containing what a single compromised credential, pod, or service can reach; answers *where a request can come from*, distinct from *what it's allowed to do* once it arrives (L07).
- **supply-chain-and-pipeline-integrity** — treating CI/CD, dependencies, and build artifacts as attack surface that can also cross trust boundaries (L08).
- **assume-breach-and-observability** — logging and alerting so a boundary's silent bypass or misconfiguration becomes a visible signal instead of quiet data exposure (L09).
- **risk-based-layer-budgeting** — deciding, deliberately, how many genuinely independent checks a given service/endpoint gets, sized to its blast radius rather than applied uniformly everywhere (L10).

## Going deeper

Sibling lessons in this guide:
- L01 One Control, One Breach: Why Defense in Depth Exists → ./L01-one-control-one-breach.md
- L02 Never Trust the Client → ./L02-never-trust-the-client.md
- L03 The Perimeter: TLS, Edge, and the First Gate → ./L03-the-perimeter-tls-edge.md
- L05 Application Logic Doesn't Trust Its Own Frontdoor → ./L05-app-logic-doesnt-trust-frontdoor.md
- L06 Data at Rest: The Last Line → ./L06-data-at-rest-last-line.md
- L07 Infra and the Network: Containing the Blast Radius → ./L07-infra-network-blast-radius.md
- L08 The Pipeline and the Supply Chain Are Attack Surface Too → ./L08-pipeline-supply-chain-attack-surface.md
- L09 Assume Breach: Making Every Layer's Failure Visible → ./L09-assume-breach-observability.md
- L10 The Architect: Budgeting Layers by Risk Across the Org → ./L10-architect-budgeting-layers-by-risk.md

Existing corpus guides worth pulling on:
- API contracts and route design → ../api-design/_index.md, ../rest/_index.md
- Authn/authz mechanics in depth (JWT, OAuth, sessions) → ../web-auth/_index.md, ../authorization/_index.md
- Broken Object Level Authorization, injection, and the rest of the checklist this lesson's tests defend against → ../owasp-top-10/_index.md
- Why service-to-service calls are trust boundaries even inside one cluster → ../microservices/_index.md, ../distributed-systems/_index.md
- Structuring the threat model before picking which hops need which checks → ../threat-modeling/_index.md
- Fitting boundary enforcement into a broader system design → ../system-design/_index.md
- Service identity via mTLS/SPIFFE, secret rotation for service tokens → ../secrets-management/_index.md
- Enforcing this at the platform level (service mesh AuthorizationPolicies, network policies) → ../kubernetes/_index.md, ../aws/_index.md
