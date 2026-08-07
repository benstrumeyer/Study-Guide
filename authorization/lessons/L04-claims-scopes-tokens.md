# L04 — Claims, Scopes, and What a Token Can't Promise

> **A token is a photograph of your permissions at one moment — accurate when taken, possibly out of date when shown.**

**Tier:** Novice  ·  **Lesson handle:** A decoded sample token with every claim annotated (origin + staleness risk) for at least two claims, plus a written embed-vs-fresh-lookup decision with stated rationale.

---

## Intuition

Picture a hotel. You arrive at the front desk, hand over your ID, and the system confirms who you are. Then it hands you a keycard. That keycard does not know who you are — it carries a short list of encoded instructions: *floors 3–7, gym, pool, no executive lounge.* Every door reader trusts the card without calling the front desk. The system is fast and distributed. Hundreds of doors can make decisions in milliseconds without any network round-trip.

Now imagine the front desk upgrades you to a suite on the executive floor after you've already gone upstairs. Your old keycard still opens floors 3–7. The executive lounge door still refuses you. The card was accurate when it was made. The hotel's database now says something different. Until you go back to the desk and get a new card — or until the old card's encoded expiry time passes and you're forced to re-authenticate — the card is lying about what you're entitled to.

This is the central tension of token-based authorization. The token is a signed, portable, self-contained claim about who you are and what you've been granted. That's what makes it powerful: any service holding the token can verify it without calling anyone. That's also what makes it dangerous: a token is a *snapshot*, and snapshots go stale.

Every decision you make about tokens — how long to make them live, what to put inside them, whether to trust the embedded grants or always call back to the source of truth — is a tradeoff between that speed and that staleness. This lesson is about understanding what's inside the photograph, learning to read it critically, and making deliberate decisions about when to trust it.

---

## What's Actually Happening

### The structure of an access token

Access tokens used in modern systems are often JSON Web Tokens (JWTs), though the concepts here apply to any signed, structured token format. A JWT is three base64url-encoded segments separated by dots: a header, a payload, and a signature. You can decode the header and payload without any secret — they are not encrypted, only signed. The signature is what makes tampering detectable.

The payload is a JSON object containing *claims* — key-value pairs that assert facts about the token's subject and context. Some claims are registered (standardized across implementations), others are private (defined by the issuer for their own purposes).

Common registered claims include:

- **`sub` (subject):** The identifier for the entity the token is about — typically a user ID or service account ID. This is who the token speaks for.
- **`iss` (issuer):** Who created and signed the token — your auth server, an identity provider, a cloud platform's STS.
- **`aud` (audience):** Who the token is intended for — which service or API should accept it. A token issued for your payments API should be rejected by your messaging API.
- **`exp` (expiry):** Unix timestamp after which the token must not be accepted.
- **`iat` (issued at):** When the token was created.
- **`nbf` (not before):** Earliest time at which the token is valid (less commonly used).

Common private/application claims include:

- **`roles`** or **`groups`:** A list of roles assigned to the subject at issuance time.
- **`scope`:** A space-separated string (or array) of OAuth scopes — the permissions delegated to the requesting application.
- **`email`, `name`, `org_id`, `tenant_id`:** Profile and context data baked in for convenience.
- **`jti` (JWT ID):** A unique identifier for this specific token, used in revocation schemes.

### Trusting a token means trusting the issuer and the signature

When a service receives a token, the first thing it must do — before reading a single claim — is verify the signature. The issuer signs the token with a private key; the service verifies it using the corresponding public key (for asymmetric signing, the common case). If the signature doesn't verify, the token was tampered with or forged and must be rejected outright.

After signature verification, the service must check:

1. **Issuer (`iss`):** Is this token from an issuer I trust? A token from an unexpected issuer could be from an attacker's auth server.
2. **Audience (`aud`):** Is this token addressed to me? A token meant for service A should not be accepted by service B.
3. **Expiry (`exp`):** Has the token expired? An expired token must be refused regardless of what else it says.

Only after all three pass is it reasonable to read the claims inside and act on them. This order matters: skipping signature verification and going straight to the payload is one of the most consequential mistakes in access-control implementation. Never read claims from an unverified token.

```mermaid
flowchart TD
    A[Token received] --> B{Signature valid?}
    B -- No --> R1[Reject: forged or tampered]
    B -- Yes --> C{Issuer trusted?}
    C -- No --> R2[Reject: untrusted issuer]
    C -- Yes --> D{Audience matches this service?}
    D -- No --> R3[Reject: wrong audience]
    D -- Yes --> E{Not expired?}
    E -- No --> R4[Reject: expired]
    E -- Yes --> F[Read and trust claims]
```

**Every check must pass, in order, before a single claim is trusted — skipping any step reopens the door to forged, misdirected, or expired tokens.**

> **Note:** The specifics of token validation — which libraries to use, how public keys are fetched or cached, how clock skew is handled — vary by ecosystem and change over time. Always check the current documentation for the JWT library you are using. The logical steps above (verify signature, check issuer, check audience, check expiry) are stable; the implementation details are not.

### Scopes and permissions are not the same thing

This is one of the most widely confused distinctions in auth, and getting it wrong leads to real security holes.

**Permissions** are properties of the *user* (or subject). They express what that user is allowed to do on the system: `invoices:read`, `users:admin`, `reports:export`. They come from your authorization model — roles, groups, direct grants — and they live in your database or policy store.

**Scopes** are properties of the *delegation*. When a user authorizes an OAuth client application to act on their behalf, they grant that application a scope: a ceiling on what that application may do using the user's identity. Scopes are the mechanism by which users delegate subsets of their own access to third-party or first-party apps.

The key insight is that scopes can only *narrow* what an application can do, never widen it. If a user has permission to `invoices:read` and `invoices:write`, but they authorize an app with only the `invoices:read` scope, that app can only read invoices even though the user could write them. The scope restricts the delegation.

Conversely: if a user only has `invoices:read` permission, no amount of requesting a broader scope like `invoices:write` will give the application write access. The user cannot delegate authority they don't have. Scopes are a ceiling that sits *under* the user's own permission ceiling.

This means that in a properly designed system, the effective access of a request is:

```
effective_access = intersection(user_permissions, requested_scopes)
```

Both must be checked. Checking only scopes misses the case where a user's permissions have been revoked but a previously issued token still carries a wide scope. Checking only permissions misses the case where a user authorized only a narrow delegation.

In practice, many internal applications don't use OAuth delegation at all — the user's session token or service credential carries the user's full permissions, and there is no separate scope layer. In those cases, the distinction collapses: the token carries permissions directly. But in any system involving third-party integrations, OAuth flows, or fine-grained app-level access control, the distinction is critical.

### The snapshot problem: claims go stale

Here is the trap. Baking roles, permissions, and group memberships into a token is convenient: any service can make authorization decisions without a database call. But the moment you issue that token, it begins to diverge from reality.

Scenarios that produce stale claims:

- **Role revocation:** A user is removed from the `admin` role because they changed jobs or were found to be misusing privileges. Their existing token still carries `"roles": ["admin"]` until it expires.
- **Account suspension:** A user is suspended for policy violations. Their token is still valid; expiry could be hours away.
- **Organization changes:** A user moves from team A to team B. The `team_id` claim in their token still says team A.
- **Permission model changes:** Your system adds a new sensitive permission to a role that was previously harmless. Every existing token carrying that role was issued before the change.
- **Data sensitivity reclassification:** A resource that was broadly readable is reclassified as restricted. Tokens issued before the reclassification still imply broad access.

```mermaid
sequenceDiagram
    participant U as User
    participant Auth as Auth Service
    participant DB as Roles DB
    participant API as Resource Service

    U->>Auth: Log in
    Auth->>DB: Look up roles
    DB-->>Auth: roles: [admin]
    Auth-->>U: Token (roles: [admin], exp: +1h)
    Note over DB: Admin role revoked
    U->>API: Request with token (roles: [admin])
    API->>API: Verify signature, iss, aud, exp — all pass
    API-->>U: Admin action allowed (stale!)
```

**The token still says "admin" for up to an hour after the database says otherwise — embedded claims trust the snapshot, not the present.**

The snapshot problem does not mean you should never embed claims. It means you need to be deliberate about *which* claims you embed and *how long* tokens live.

### The embed-vs-fresh-lookup tradeoff

There are two poles:

**Embed authorization data in the token.** The token carries roles, scopes, maybe even full permission lists. Services make decisions entirely from the token payload. This is fast (no extra network call), resilient (works even if the auth service is down), and simple (one artifact carries everything). The cost is staleness: changes in the auth model take effect only when tokens are reissued.

**Look up authorization data fresh on every request.** The token carries only a stable identifier — the subject's ID. The service calls an authoritative store (database, policy service, cache) to get current roles and permissions at decision time. This is current (revocation takes effect immediately), but adds latency, creates a dependency on the lookup service, and is more complex to operate.

Between these poles is a continuous spectrum:

```
Long-lived tokens          Short-lived tokens         Always-fresh lookup
with embedded grants    +  with embedded grants     +  (token = identity only)
     |                            |                           |
 Fast, simple            Staleness window             Current, adds latency
 Stale for hours         shrinks to minutes           and dependency
 Hard to revoke          Frequent reissuance          Instant revocation
```

The right position on this spectrum depends on the system's requirements:

- **How fast must revocation take effect?** If you fire an employee, how long is acceptable for their access to linger? Minutes is often fine for low-stakes systems. Seconds or instant matters for privileged or high-security contexts.
- **What is the cost of a stale decision?** A stale `theme_preference` claim is harmless. A stale `billing_admin` claim is not.
- **What is the cost of a lookup?** A lookup at every request adds latency and creates a dependency. If the lookup store goes down, do you fail open or closed? What does that mean for availability?
- **Can you use short-lived tokens with refresh?** A common middle ground: access tokens expire quickly (minutes to a short number of hours), refresh tokens are longer-lived but opaque and stored server-side. When the access token expires, the refresh token is used to get a new access token — which gets fresh claims. This shrinks the staleness window without requiring a per-request lookup.

Neither pole is universally correct. The choice is an engineering decision that should be made explicitly, documented, and revisited when requirements change.

### What must never go in a token

Because tokens are base64url-encoded and can be decoded by anyone holding them, they are not confidential. They are *integrity-protected* (the signature prevents tampering) but not *secret* (anyone can read the payload).

Never put in a token:
- **Secrets:** Private keys, API credentials, passwords. If a token is logged or leaked, these are exposed.
- **Large data blobs:** Tokens are transmitted in HTTP headers with every request. Large tokens inflate every request. Keep them small.
- **Sensitive PII that doesn't need to be there:** Only include the fields services actually need to make decisions.
- **Mutable state you'll need to revoke quickly:** If you embed a user's current subscription tier, you own the staleness problem for that field.

A good mental model: a token should carry just enough identity and context for the verifying service to make a fast, safe authorization decision — and no more.

---

## The Workflow (Copy This)

Use this procedure every time you need to understand and reason about a token used in a system you're building or reviewing.

**Step 1: Decode the token.**
Take a sample token from a real or test issuance. Using your ecosystem's JWT library (or a local decode tool in a safe environment — never paste real tokens into public web tools), decode the header and payload. Write out every field.

**Step 2: Annotate each claim.**
For each claim in the payload, record:
- What type is it? (Registered standard claim, private application claim, scope string, role/group list, profile data)
- Where does it come from? (Looked up from DB at issuance time? Passed in by the client? Static config?)
- Is it mutable after issuance? (Can this value change while the token lives?)

**Step 3: Identify the staleness candidates.**
For every mutable claim, ask: what breaks if this claim is wrong? A stale `sub` (subject ID) would be catastrophic and should never happen. A stale `roles` list could allow or deny actions incorrectly. A stale `email` might just mean a display glitch. Rank them by the severity of a stale value.

**Step 4: Check validation coverage.**
Confirm that your service's token-handling code verifies: signature, issuer, audience, and expiry — in that order, before trusting any claim. If any of these checks are missing or skipped conditionally, flag it immediately.

**Step 5: Identify the scope vs. permission boundary.**
Does your system use OAuth delegation? If so, locate where in the request-handling path the intersection of user permissions and delegated scopes is computed. If only one side is being checked, document the gap.

**Step 6: Make the embed-vs-lookup decision.**
For each mutable, security-relevant claim in your token, decide: should this be embedded (fast, potentially stale) or looked up fresh (current, more expensive)? Write down your reasoning, including the acceptable staleness window and the consequences of getting a stale value.

**Step 7: Verify the revocation story.**
For embedded claims, what is the maximum time a revoked grant can still be honored? Is that acceptable? Is there a mechanism (short expiry, token blacklist, opaque token introspection) that brings revocation time within your requirement?

---

## Produce the Artifact

Your deliverable is a claim inventory document. One per token type in your system. Fill in this template:

```
# Claim Inventory: [Token Type Name]
# System: [System Name]  |  Issuer: [Issuer URL or name]  |  Token lifetime: [e.g. 1 hour]

## Claim Inventory

| Claim      | Type                  | Value (sample/masked)  | Source at issuance       | Mutable? | Staleness severity |
|------------|-----------------------|------------------------|--------------------------|----------|--------------------|
| sub        | Registered            | user_abc123            | User DB (primary key)    | No       | N/A — stable ID    |
| iss        | Registered            | https://auth.example   | Auth service config      | No       | N/A — static       |
| aud        | Registered            | https://api.example    | Auth service config      | No       | N/A — static       |
| exp        | Registered            | [Unix timestamp]       | Computed at issuance     | No       | N/A — temporal     |
| iat        | Registered            | [Unix timestamp]       | Computed at issuance     | No       | N/A — temporal     |
| roles      | Private (application) | ["editor","viewer"]    | Roles DB at issuance     | Yes      | HIGH — wrong roles = wrong access |
| scope      | OAuth scope string    | "invoices:read"        | User consent at auth     | Yes      | MEDIUM — narrow only, but stale consent |
| org_id     | Private (application) | org_xyz789             | User-org mapping DB      | Rarely   | HIGH if user moves orgs |
| email      | Profile               | user@example.com       | User profile DB          | Rarely   | LOW — display only |

## Staleness Analysis: Two Critical Claims

### Claim: roles
- **Origin:** Loaded from the roles assignment table at token issuance.
- **What breaks if stale:** A user whose admin role was revoked can still perform admin actions until the token expires. A user promoted to a new role after issuance cannot exercise that role until the token is refreshed.
- **Acceptable staleness window:** [State your requirement here, e.g., "up to 1 hour acceptable for this system because role changes are non-urgent and go through approval workflows"]
- **Mitigation in place:** [e.g., "token lifetime set to 15 minutes; refresh token flow re-fetches roles from DB on every refresh"]

### Claim: org_id
- **Origin:** Loaded from user-organization membership table at issuance.
- **What breaks if stale:** User moves from org A to org B; old token still carries org A's ID; data-scoping logic routes them to org A's data, causing cross-org data leakage.
- **Acceptable staleness window:** [State your requirement here]
- **Mitigation in place:** [e.g., "treated as high-severity; always validated against DB on requests that access org-scoped resources"]

## Embed vs. Fresh-Lookup Decision

| Claim   | Decision     | Rationale                                                                 |
|---------|--------------|---------------------------------------------------------------------------|
| roles   | Fresh lookup | Role changes (especially revocations) must take effect within [X minutes]. Latency cost acceptable; auth service is high-availability. |
| org_id  | Fresh lookup | Cross-org leakage is a multi-tenant isolation risk. Always re-validate.   |
| email   | Embedded     | Display-only, not used in authorization decisions. Staleness risk is low. |
| scope   | Embedded     | Represents the delegation at consent time. Re-verified against permissions on enforcement path. |

## Validation Checklist

- [ ] Signature verified before any claim is read
- [ ] Issuer (`iss`) checked against allowlist
- [ ] Audience (`aud`) checked against this service's identifier
- [ ] Expiry (`exp`) checked; token refused if expired
- [ ] Effective access = intersection(user_permissions, scope) — both sides checked
- [ ] No secrets or large blobs in payload
- [ ] Revocation story documented and within acceptable window
```

Fill this out for real tokens in your system. Where you write "fresh lookup" in the decision column, trace the code path to confirm the lookup actually happens and cannot be bypassed.

---

## Pitfalls

**Pitfall 1: Trusting an unverified token.**
*The tell:* Code that decodes the token payload and reads claims before calling the signature verification step, or that skips verification for tokens from "internal" services. Sometimes hidden in middleware that passes a decoded payload object downstream without the verification status being visible to downstream handlers.
*Fix:* Verification must happen at the boundary where the token enters the system, and the result must be unambiguous — the claim object should be unavailable if verification failed. Use a library function that both verifies and decodes in one step, returning the verified payload or throwing. Never decode first, verify later.

**Pitfall 2: Treating scopes as permissions.**
*The tell:* Authorization checks that ask only "does this token have scope `invoices:write`?" without also checking whether the user whose token this is actually holds `invoices:write` permission. An application that requests a broad scope from an unsuspecting user gains more access than the user intended — or more than the user should be able to delegate.
*Fix:* Authorization checks must compute the intersection of user permissions and delegated scopes. Neither alone is sufficient. If your system doesn't use OAuth delegation at all, document that explicitly so future maintainers don't add a scope check in isolation.

**Pitfall 3: Assuming claims are current.**
*The tell:* Authorization code that makes critical, irreversible, or high-privilege decisions based solely on embedded role or permission claims, without considering when the token was issued or whether the underlying data could have changed. Often described as "fast path" authorization that skips the database.
*Fix:* For high-stakes decisions — administrative actions, financial operations, access to sensitive data — use fresh lookup or very short token lifetimes. Document explicitly which claims are authoritative-at-issuance versus must-be-fresh-verified. Don't leave this implicit.

**Pitfall 4: Putting secrets or sensitive data in tokens.**
*The tell:* Token payloads containing API keys, database connection strings, hashed passwords, or fields like `ssn`, `credit_card_number`, `health_record`. Since tokens are passed around in headers and commonly appear in logs, request traces, and browser storage, anything in the payload should be treated as readable by anyone who handles the token.
*Fix:* Tokens carry identity and authorization context only. If a service needs a secret, deliver it through a secrets management channel — not the token. If downstream services need profile data, use the subject ID as a key and look it up from a controlled service.

**Pitfall 5: No revocation story.**
*The tell:* Long-lived tokens (days, weeks) with no mechanism to invalidate them before expiry. If a credential is compromised or a user's access is revoked, the only protection is waiting for expiry. When asked "how quickly can we revoke access?" the answer is "we have to wait for the token to expire."
*Fix:* Every token-based system needs a revocation story. Options include: short token lifetimes (minutes to one hour), opaque access tokens that can be invalidated via introspection, a token blacklist keyed on `jti`, or a combination. The right answer depends on the threat model and availability requirements. The wrong answer is having no answer.

**Pitfall 6: Conflating audience with authorization.**
*The tell:* Services that check only that the token is valid and not that they are the intended audience. A token issued for Service A is valid and signed — but if Service B also accepts it, an attacker who obtains a token from the less-sensitive Service A context can replay it against Service B.
*Fix:* Always check the `aud` claim against the service's own identifier. Tokens intended for one service must not be accepted by another. This is standard in any audience-aware JWT validation flow but is sometimes omitted or misconfigured when services are deployed in haste.

---

## Terms Used

- **Access token:** A short-lived, signed credential that a client presents to a service to demonstrate authorization. Carries claims about the subject and their granted access.
- **Audience:** The service or resource that a token is intended for. Encoded in the `aud` claim; tokens must be rejected if their audience doesn't match the receiving service.
- **Authentication:** The process of verifying who a principal is. Distinct from authorization (what they may do).
- **Authorization:** The process of deciding what an authenticated principal is permitted to do.
- **Claim:** A key-value assertion in a token's payload — for example, `"sub": "user_123"` or `"roles": ["editor"]`.
- **Delegation:** The act of granting an application the ability to act on a user's behalf within specified limits (scopes).
- **Issuer:** The authority that created and signed the token. Encoded in the `iss` claim.
- **OAuth:** An authorization framework that enables delegated access — allowing an application to request limited access to a resource on behalf of a user without the user sharing their credentials.
- **Permission:** A right belonging to a user or subject — what they are allowed to do in the system, as defined by the authorization model (roles, groups, grants).
- **Refresh token:** A longer-lived, opaque credential used to obtain a new access token after the current one expires. Unlike access tokens, refresh tokens are typically stored server-side and can be revoked.
- **Role:** A named collection of permissions. Users are assigned roles; roles bundle permissions.
- **Scope:** An authorization parameter in an OAuth delegation that constrains what an application may do on the user's behalf. Scopes narrow but never widen the user's own permissions.
- **Signature verification:** Cryptographically checking that a token was created by the expected issuer and has not been tampered with. Must happen before any claim is read.
- **Snapshot (token snapshot):** A token is a snapshot of authorization state at the moment of issuance. It does not update if the underlying state changes.
- **Stale claim:** A claim whose value no longer matches the current state of the system — for example, a `roles` claim carrying a role that has since been revoked.
- **Subject:** The entity a token is about — typically a user or service account, identified by the `sub` claim.
- **Token validation:** The full set of checks a service performs on a received token: signature, issuer, audience, expiry — in that order, before trusting claims.

---

## Going Deeper

**Read:** Look up the RFC 7519 (JWT) specification for the standardized claim names. Read the OAuth 2.0 RFC (RFC 6749) for the formal definition of scopes and how delegation is structured. For any JWT library in your stack, read its current documentation on validation — specifically, what it validates by default and what must be configured explicitly.

**Practice:** Take a real token from a test environment (never production) and walk through the claim inventory template above. Fill it out completely. For each mutable claim, trace the code that uses it in an authorization decision and identify whether it is being used embedded or fresh-looked-up. If embedded, calculate the maximum staleness window and determine whether it's within your system's acceptable range.

**Practice:** Write a small test that issues a token, changes a role assignment in the database, and then attempts to perform an action authorized by the old role — with and without the embedded-vs-fresh paths. Observe whether the system correctly denies the stale claim or incorrectly honors it.

**Bridge to Rung 5:** This lesson has established that tokens carry identity and coarse-grained access context — roles, scopes, claims about what *types* of actions you may perform. But a critical dimension is entirely missing: even if your token says you have the `invoices:read` permission, the question of whether you may read *invoice 8847* — a specific object belonging to a specific account — is not answered by the token at all. That is the problem of resource-level authorization and Insecure Direct Object References, which is exactly what Rung 5 covers. Roles and scopes tell you what action types a user may perform in the abstract. They say nothing about which specific objects that user owns or is permitted to touch. Missing that distinction is one of the most common exploitable vulnerabilities in APIs.
