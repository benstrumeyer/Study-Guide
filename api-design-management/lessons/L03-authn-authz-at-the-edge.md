# AuthN & AuthZ at the edge

> Authentication proves *who is calling*; authorization decides *what they may do*. A valid token is identity, not permission — and conflating the two is the classic edge-security bug.

## Intuition

A badge at a building proves you're *you* (authentication). It does not, by itself, open the server room — that door checks whether your badge is on the server-room *access list* (authorization). Everyone confuses these until they've shipped the bug where a logged-in user could read someone else's data because the code checked "are you authenticated?" and forgot "are you authorized for *this* record?"

## What's actually happening

Two distinct questions, answered in order at the gateway:

```mermaid
flowchart LR
  Req[Request + credential] --> AN{AuthN: who are you?}
  AN -->|invalid| E401[401 Unauthorized]
  AN -->|valid identity| AZ{AuthZ: may you do THIS?}
  AZ -->|no| E403[403 Forbidden]
  AZ -->|yes| Proceed[proceed to service]
```

```
request -> AuthN: who are you?  --invalid--> 401 Unauthorized
                 |valid
                 v
           AuthZ: may you do THIS specific thing? --no--> 403 Forbidden
                 |yes
                 v
           proceed to the service
```

Note the status codes carry the distinction: **401** means "I don't know who you are" (authentication failed); **403** means "I know who you are and you're not allowed" (authorization failed). Returning the wrong one leaks information or confuses clients.

**Credential mechanisms**, weakest to strongest:

```mermaid
flowchart TD
  K[API key: static shared secret] --> J[OAuth2 / JWT: signed, scoped, expiring]
  J --> C[Capability token: unforgeable grant to ONE action]
  C --> M[mTLS: both sides present certs]
```

```
API key        : one static secret string. Simple. Revoke = rotate the key. Good for
                 server-to-server, low-sensitivity, or a first onboarding step.
OAuth2 / JWT   : a signed token carrying identity + scopes + expiry. The gateway verifies
                 it locally against the issuer's public key. The workhorse of public APIs.
Capability tok : an unforgeable reference granting exactly ONE action on ONE resource.
                 The token IS the authority; no ambient permission beyond it.
mTLS           : both client AND server present certificates. Strongest mutual proof,
                 ops-heavy (cert issuance/rotation). Common service-to-service.
```

**JWT validation at the gateway is four checks, not one** — and every one stops a specific attack:

```
1. Signature  -> verify against issuer's public key   [stops: forged tokens]
2. exp        -> token not past its expiry            [stops: replay of old tokens]
3. aud        -> token was minted for THIS API         [stops: a token stolen from
                                                         service A replayed at service B]
4. iss        -> issued by a trusted authority         [stops: tokens from a rogue issuer]
```

The `aud` (audience) check is the one people skip and regret: without it, a token legitimately issued for one service is happily accepted by another, so a leak anywhere becomes a leak everywhere.

The validation *strategy* is a real tradeoff:

```
Local verification (verify signature with cached public key):
  + one CPU check, no network call per request -> fast, scales trivially
  - a token stays valid until exp; you can't instantly revoke it
Introspection (call the auth server to validate each token):
  + instant revocation (auth server is the live source of truth)
  - a network round trip on every request -> slower, a dependency on the hot path
Common middle ground: local verify + short expiry (5-15 min) + a revocation list for
  the rare emergency. Fast by default, revocable when it matters.
```

**Capability tokens** are worth their own beat because they invert the model. Instead of "here's who I am, now go check a permissions table," the capability token *carries* the permission: an unforgeable grant to one action on one resource, with no authority beyond it.

```mermaid
flowchart LR
  Auth[Auth service] -->|mints token scoped to ROOM 42 only| Client
  Client -->|token| GW[Gateway]
  GW -->|token authorizes room 42| R42[Room 42 stream]
  GW -.token cannot reach.-x R43[Room 43 stream]
```

```
Auth service --mints capability scoped to ROOM 42--> client
client --token--> gateway --> room 42 stream   (authorized: the token says so)
                          -x-> room 43 stream   (impossible: the token grants only 42)
```

This sidesteps the **confused-deputy problem** — where a privileged middleman is tricked into misusing its authority for a caller — because the token holds only the narrow authority the caller was actually granted. Even a fully compromised client can't reach room 43, because it never held authority for it. This is exactly the model behind per-room live-session access and sandboxed-iframe designs: hand out the smallest possible grant.

**Authorization at the edge** is usually **scope checking** kept coarse: the JWT carries `scope: ["results:read", "session:write"]`, and the gateway rejects a write route if the write scope is absent. Fine-grained, row-level checks ("is this *your* session?") stay in the service that owns the data — the gateway does the cheap coarse gate, the service does the expensive specific one.

## Walkthrough

Securing a live dial-testing session end to end:

1. A moderator authenticates once and receives a JWT with `scope: ["session:create"]`.
2. Creating session `S` mints **capability tokens** — one per participant, each scoped to room `S` only.
3. A participant connects to the SSE results stream presenting their capability token.
4. The gateway validates it: signature (unforged), `exp` (fresh), `aud` (this streaming API), and that the capability names room `S`.
5. A leaked token from room `S` is worthless against room `T` — it grants no authority there. Contrast a naive broad JWT with `scope: ["session:*"]`, where the same leak exposes *every* session. That contrast — narrow capability vs broad scope — is the whole argument for capability tokens in one picture.

## Tools

- **jsonwebtoken / jose** — JWT signing and verification libraries; `jose` is the modern choice for the four-check validation at the edge.
- **OAuth2 / OIDC providers (Auth0, Okta, Cognito, Keycloak)** — issue the tokens the gateway verifies; the issuer's JWKS endpoint publishes the public keys for local verification.
- **Capability-token pattern** — hand-rolled: a signed, opaque grant to one resource; the model behind sandboxed-iframe and per-room access designs.
- **mTLS via the reverse proxy / service mesh** — Envoy or NGINX handles cert-based mutual auth for east-west traffic.
- **Zod** — validate the decoded token's claim shape before trusting any field.
- **curl -H "Authorization: Bearer ..."** — probe each check in isolation: send an expired token, a wrong-`aud` token, a missing-scope token, and confirm the exact 401/403 each produces.
