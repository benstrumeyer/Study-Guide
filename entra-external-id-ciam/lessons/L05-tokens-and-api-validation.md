# Tokens and API-Side Validation

> ID vs access vs refresh tokens, and pointing the API validator at the ciamlogin discovery document instead of hardcoding an issuer.

**Tier:** Intermediate
**Lesson handle:** A validator wiring diagram that points at the ciamlogin discovery document (not a hardcoded issuer string) plus a 401-triage flowchart for the four most common ways token validation breaks.

---

## Intuition

Think about a corporate building with three different pieces of paper that all look vaguely official.

The first is your **visitor badge** — it proves to the front-desk security guard that you are who you say you are, and it was printed specifically for the front desk. Nobody upstairs cares about your visitor badge. It exists for exactly one purpose: prove identity to the party that issued the check-in. Once you've shown it at the desk, its job is done.

The second is a **keycard for the third-floor server room**. This one wasn't printed for the front desk — it was printed for the server room's badge reader, and it carries specific permissions ("can open cabinet 4, cannot open cabinet 7"). The front desk doesn't need to see it. The server room reader absolutely does, and it will reject any keycard that wasn't cut for its own lock, no matter how official-looking.

The third is a **claim ticket** you hand to the front desk any time your visitor badge or keycard expires, so they can print you a new one without making you go through the whole sign-in process again. It doesn't open any doors. It doesn't prove anything to anyone except the desk that issued it. If a stranger found your claim ticket lying on the floor, they could walk up and get themselves a fresh badge and keycard — which is exactly why you don't leave it lying around, and why the server room reader would never accept a claim ticket as a keycard even if it tried.

That's the ID token, the access token, and the refresh token. They look similar — all three are usually JWTs, all three come out of the same sign-in flow — and that similarity is exactly what causes the most common mistake in this lesson: **sending the wrong one to the wrong place.** A client that hands its ID token to an API as if it were a bearer credential, or an API that tries to validate a refresh token, is trying to open the server room with a visitor badge. It fails, and the failure mode is a 401 that looks identical to a dozen other unrelated problems unless you know which token you're holding and why it doesn't work here.

The second half of this lesson is about the API side of that server-room reader: how it decides which keys are allowed to cut valid badges. In an external tenant, that reader must be told to trust a specific address — `https://<tenant-name>.ciamlogin.com/<tenant-id>/v2.0/.well-known/openid-configuration` — and to read the actual trust rules (who's the issuer, where are the keys) from a document fetched at that address, rather than having those rules baked into the reader's code. A reader that's still pointed at the workforce address (`login.microsoftonline.com`) is like a badge reader wired to phone the wrong building's security office — it will never find the right keys, and it will fail in a way that gives you almost no useful information unless you already know to suspect the address.

---

## What's actually happening

### Three tokens, three jobs, three audiences

When a user signs in through your external tenant, the token endpoint can hand your client up to three separate tokens in a single response. They are not three formats of the same thing — they are three different objects with different audiences, different consumers, and different lifetimes.

**The ID token** exists to answer one question for your client application: *who just signed in?* Its audience (the `aud` claim) is your client's application (client) ID — meaning it was minted specifically for your client to read. It's a JWT, your client decodes it, pulls out claims like the user's name or object ID, and uses that to render "Welcome, Alex" or to know which account is now signed in. That's the entire job. The ID token is not a credential you present to anything else. It should never be sent to your API in an `Authorization` header, and your API should never be asked to validate one — an ID token minted for your client's `aud` will (correctly) fail validation against an API that expects its own audience, because the whole point of the `aud` check is to reject tokens that weren't minted for you.

**The access token** exists to answer a different question, this time for your API: *is this bearer allowed to call me, and with what permissions?* Its audience is not your client — it's the API (or a specific scope on that API) that the client requested access to. This is the token your client attaches as a bearer credential (`Authorization: Bearer <token>`) on calls to your backend, and it's the only one of the three your API should ever be asked to validate. It carries the scopes the client was granted, and your API's authorization logic reads those scopes to decide what the caller can do.

**The refresh token** exists to answer neither of those questions — it exists purely so the client can go back to the token endpoint later and get a fresh ID token and access token without forcing the user through an interactive sign-in again. It is opaque from your API's point of view (and usually opaque from the client's point of view too — you don't decode it, you just hold onto it and present it back to the token endpoint). A refresh token must never reach your API. It isn't a bearer credential for calling anything except the token endpoint itself, and if it leaked into API request logs or was accidentally sent as if it were an access token, the party holding it could mint themselves fresh tokens indefinitely.

The recurring shape here: **each token has exactly one intended reader, and validating the wrong token at the wrong reader is not a rare misconfiguration — it's the single most common cause of "why is my API rejecting a token that looks completely valid."** The token is valid. It's valid for someone else.

### Why the audience check is the whole point

It's worth sitting with why `aud` matters so much, because it's easy to treat it as one checkbox among several rather than the mechanism that makes the whole three-token split meaningful.

If your API validated any correctly-signed token regardless of audience, then an ID token — which the client already possesses, already has in memory, and might carelessly forward — would work just as well as a properly scoped access token. The entire separation between "proof of sign-in for my client" and "bearer credential for my API" would collapse, because nothing would be enforcing which token belongs where. The `aud` check is what makes that separation real rather than a naming convention. Your API must confirm the incoming token's `aud` matches its own registered identifier (or the specific scope it expects), and reject anything else — including a token that's otherwise perfectly signed by the tenant, unexpired, and issued to a legitimate signed-in user.

### The validation pipeline, and why the discovery document matters

Validating an access token at your API is a sequence of checks, and the mechanically interesting part — the part where External ID differs meaningfully from what you might remember or assume from other setups — is where the trust material comes from.

Your API needs two pieces of trust material before it can check anything: it needs to know **who the legitimate issuer is** (so it can check the `iss` claim) and **which public keys are valid for verifying signatures** (so it can check the token's signature against the right key, selected by the token's `kid` header). Rather than hardcoding either of those, the correct approach is to point your validator's configuration at the tenant's OIDC discovery document:

```
https://<tenant-name>.ciamlogin.com/<tenant-id>/v2.0/.well-known/openid-configuration
```

That document is JSON, and among its fields are `issuer` and `jwks_uri`. The `jwks_uri` for an external tenant resolves to something under `.../discovery/v2.0/keys` — the JSON Web Key Set, the actual list of public keys (each tagged with a `kid`) that the tenant currently signs tokens with. Your validator (whatever library or middleware you're using) is meant to be configured with the *discovery document URL*, not with a literal issuer string and not with a literal keys URL typed in by hand. The validator fetches the discovery document, reads `issuer` and `jwks_uri` out of it, fetches the JWKS, and uses both to do its job.

This matters for a specific, documented reason: **first-party sources are not consistent about the exact literal form of the `iss` claim** — whether the tenant subdomain or the tenant GUID appears in the host portion, and whether there's a trailing slash. Rather than guess and hardcode a string that might be wrong for your tenant or might change, the discoverable, robust approach is to let the discovery document be the source of truth and read `issuer` out of it at runtime (or at validator-configuration time), instead of typing an `iss` string into your code from memory or from an example you found somewhere. If you ever catch yourself about to paste a literal `https://something.ciamlogin.com/.../v2.0/` string into a config file as the expected issuer, stop and ask whether your library instead accepts a discovery/metadata URL — almost every mainstream JWT/OIDC validation library does, and that's the form you want.

### Where JWKS caching fits

JWKS fetching is not something you want happening on every single request — that would mean every API call triggers an outbound HTTP request to the identity provider before your API can even check a signature, which is slow and needlessly chatty. The normal pattern (and the one virtually every OIDC validation library implements for you) is: fetch the discovery document once, fetch the JWKS once, and cache the key set — keyed by `kid` — for some interval. When a token arrives, the validator looks at the token's `kid` header, checks whether that `kid` is in the cached key set, and if it is, verifies the signature using that key without any network call at all.

The one moment this caching strategy needs a fallback is **key rotation**. Identity providers periodically rotate their signing keys, which means a `kid` your cache has never seen before can show up in a legitimate, correctly-signed token. A well-behaved validator, on seeing an unrecognized `kid`, will refresh the JWKS once (not on every miss — that would allow trivial cache-busting requests to hammer the discovery endpoint) and check again. If the `kid` still isn't found after a refresh, that's a genuine problem worth failing on, not a poorly implemented retry loop.

---

## The workflow (copy this)

1. **Identify which token you're holding, before you do anything else with it.**
   If it came out of the ID-token slot of the authentication response and your code is about to decode it to render a name in the UI — that's expected use. If it's about to be attached to an `Authorization` header on an API call, it must be the access token minted for that API's audience, never the ID token, and never the refresh token.

2. **On the API side, configure your validator with the discovery document URL, not a hardcoded issuer or key.**
   `https://<tenant-name>.ciamlogin.com/<tenant-id>/v2.0/.well-known/openid-configuration`
   Let the library fetch it, read `issuer` and `jwks_uri` from it, and fetch the JWKS from there.

3. **Confirm the validator checks signature, expiry, issuer, and audience — all four, not a subset.**
   A validator that only checks the signature and skips `aud` will accept a token minted for a completely different API, as long as it was signed by the same tenant. Confirm your library's configuration actually wires up the audience it should be checking — this is usually your own API's registered application ID or a specific scope identifier, not something the library infers on its own.

4. **If you get an unexpected authentication failure, work through it as an ordered elimination, not a guess.**
   See the 401-triage diagram below — the four usual suspects are wrong token type, wrong audience, wrong authority, and stale JWKS cache, and they produce different enough symptoms that you can usually tell which one you're looking at from the error text alone.

5. **Never attempt to validate, decode-and-trust, or introspect a Microsoft Graph token at your API.**
   A Graph access token is minted for Graph's audience, not yours, and your API has no business being handed one in the first place. If a Graph token shows up in a request to your API, that's a client-side bug (probably a mixed-up token variable), not something your API should try to make sense of.

6. **Resist the urge to import B2C token-lifetime folklore.**
   If you or a teammate has prior Azure AD B2C experience, you may remember specific rules about refresh-token rolling behavior or a five-minute revocation skew window. Those rules were documented for B2C specifically. There is no first-party confirmation they carry over unchanged to External ID's external tenants — treat that prior knowledge as *not applicable* here until you find it stated for External ID directly, rather than assuming continuity.

---

## Produce the artifact

Two things to actually build from this lesson, not just read.

**1. A one-page "which token, which reader" reference for your own project.** For each of the three token types, write down: what your client code does with it, where it is allowed to travel (which network boundary it's allowed to cross), and what happens if it's sent to the wrong place. This is worth doing concretely with your own client-side variable names — if your codebase has a variable called `idToken` and another called `accessToken`, trace every place each one is read and confirm the ID token variable never touches an `Authorization` header.

**2. A validator configuration checklist**, filled in for your actual API:
   - Discovery document URL configured: `https://<tenant-name>.ciamlogin.com/<tenant-id>/v2.0/.well-known/openid-configuration` — is your library pointed at this, or at something hardcoded?
   - Issuer check: is it sourced from the discovery document's `issuer` field at runtime, or is there a literal string sitting in a config file that someone typed by hand?
   - Audience check: what value is your validator comparing the token's `aud` against, and does that value actually match your API's registered identifier?
   - JWKS source: is it `jwks_uri` read from the discovery document, or a hardcoded key or key-fetch URL?
   - Expiry check: confirmed enabled (this is usually on by default in mainstream libraries, but confirm rather than assume).

If any of those four boxes point at something hardcoded rather than something sourced from the discovery document at configuration time, that's the fix to make before shipping.

---

## Pitfalls

**Sending the ID token to the API instead of the access token.** This is the single most common mistake, and it usually happens because both tokens are just JWTs sitting in the same auth response object, and it's easy to grab the wrong property name. The symptom is a 401 with an audience mismatch, because the ID token's `aud` is your client's application ID, not your API's.

**Validator still pointed at `login.microsoftonline.com`.** If your codebase or a copy-pasted example was written against a workforce tenant, or against generic "Azure AD" documentation, the authority might still be set to the workforce endpoint. Tokens issued by an external tenant's ciamlogin authority won't match keys published under the workforce authority's discovery document, and the failure typically surfaces as something like "signature key was not found" or a missing/unrecognized `kid` — because the validator is looking for the token's `kid` in entirely the wrong key set. This is worth checking first whenever you see a signature-related error that doesn't make sense given that you're confident the token itself is legitimate.

**Hardcoding a literal `iss` string instead of reading it from the discovery document.** Because first-party documentation is not consistent on whether the tenant subdomain or the tenant GUID appears in the issuer host, or whether there's a trailing slash, a hand-typed issuer string is a good way to introduce a validation failure that only shows up for some tenants or some token variants and not others. Configure your validator with the discovery URL and let it read `issuer` at runtime instead.

**Trying to validate or introspect a Microsoft Graph access token at your own API.** Your API was never the intended audience for a Graph token, and Graph tokens are not something your API's identity library is meant to parse for authorization purposes. If a Graph token appears where an access token for your own API was expected, treat that as evidence of a client-side bug — most likely the client is holding onto the wrong token variable — not as something for your API's validation logic to special-case.

**Stale JWKS cache after a key rotation.** If your tenant's signing keys rotate and your API's cached key set hasn't refreshed, tokens signed with the new key will fail with an unrecognized `kid`. Confirm your validation library actually implements the "unrecognized kid → refresh once → retry" behavior rather than only fetching JWKS once at startup and never again.

**Porting B2C refresh-token and revocation-skew assumptions into External ID.** The rolling-refresh-token behavior and revocation-skew windows documented for Azure AD B2C are B2C-specific facts. Assuming they apply unchanged to an external tenant is not a safe inference — treat this as an open question to verify against External ID's own documentation for your scenario rather than something you already know the answer to.

**Skipping the `aud` check because "the signature is valid, that's good enough."** A valid signature only proves the tenant issued the token — it says nothing about which audience it was issued for. Skipping `aud` means any token from your tenant, including one minted for a different API entirely, would pass your validator.

---

## Terms used

**ID token** — a JWT whose audience is your client application; proves authentication to the client, used to populate "who is signed in," never sent to an API as a bearer credential.

**Access token** — a JWT (or opaque token, depending on the target) whose audience is a specific API/scope; the bearer credential your client attaches to API calls, the only one of the three tokens your API should ever validate.

**Refresh token** — an opaque credential used only to obtain new ID and access tokens from the token endpoint without an interactive sign-in; must never be sent to or accepted by an API.

**`aud` (audience) claim** — the claim identifying who a token was minted for; the check that enforces the separation between ID token, access token, and any other API's access token.

**`iss` (issuer) claim** — the claim identifying which authority issued the token; validated against the value read from the tenant's discovery document, not a hardcoded string.

**OIDC discovery document** — the JSON document at `.well-known/openid-configuration` that publishes an authority's `issuer`, `jwks_uri`, and other metadata, fetched by validators instead of hardcoding those values.

**JWKS (JSON Web Key Set)** — the published set of public keys, each tagged with a `kid`, used to verify token signatures; located via `jwks_uri` from the discovery document.

**`kid` (key ID)** — the header field on a token identifying which key in the JWKS was used to sign it; used by the validator to select the right key without trying all of them.

**ciamlogin.com authority** — the authority host format used for external tenants (`<tenant-name>.ciamlogin.com`), distinct from the workforce authority (`login.microsoftonline.com`).

---

## Going deeper

The grant-support matrix that determines which flows even produce these three tokens in the first place, the `ciamlogin.com` authority format, and why ROPC isn't an option here, are covered in L04. Where specific claims come from and how you extend or shape what ends up in the ID and access tokens is covered in L06. Protocol-level mechanics of OAuth2/OIDC/PKCE — the handshake that produces these tokens to begin with — live in the companion `web-auth` guide, not here; this lesson assumes that handshake has already happened and focuses on what to do with its output.

If you want to go further than this lesson on your own: read your chosen validation library's documentation specifically for how it accepts a discovery/metadata URL versus a literal issuer string, and confirm which one you're actually using in your own configuration today. That single check — discovery URL versus hardcoded string — is worth doing even if everything currently appears to work, because a hardcoded literal that happens to match today is a landmine for the day the exact issuer format is confirmed to be something slightly different than what you typed.

---

## Diagrams

### Sequence: API validating an incoming access token

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Discovery as ciamlogin Discovery Document
    participant JWKS as JWKS Endpoint

    Note over API,JWKS: Startup or first request (cache empty)
    API->>Discovery: GET .well-known/openid-configuration
    Discovery-->>API: issuer, jwks_uri
    API->>JWKS: GET jwks_uri
    JWKS-->>API: keys, each tagged with kid
    Note over API: cache key set by kid

    Client->>API: request with Authorization, Bearer access token
    API->>API: read kid from token header
    alt kid found in cache
        API->>API: verify signature using cached key
    else kid not in cache
        API->>JWKS: refresh JWKS once
        JWKS-->>API: updated keys
        API->>API: retry signature check
    end
    API->>API: check exp, check iss against discovery issuer, check aud against own identifier
    alt all checks pass
        API-->>Client: 200, request processed
    else any check fails
        API-->>Client: 401
    end
```

### Flowchart: 401 triage

```mermaid
flowchart TD
    A["API returned 401 on a token that looks valid"] --> B{"Which claim/property is actually wrong?"}

    B --> C{"Is aud your client's app ID<br/>instead of your API's identifier?"}
    C -->|Yes| C1["Wrong token type sent:<br/>client attached the ID token,<br/>not the access token"]
    C -->|No| D

    D{"Is aud some other API's identifier?"} -->|Yes| D1["Wrong audience:<br/>access token was requested<br/>for a different API/scope"]
    D -->|No| E

    E{"Error mentions signature key not found,<br/>or unrecognized kid?"} -->|Yes| F{"Is the validator authority<br/>login.microsoftonline.com?"}
    F -->|Yes| F1["Validator pointed at wrong authority:<br/>repoint at the tenant's<br/>ciamlogin.com discovery document"]
    F -->|No| G["Stale JWKS cache:<br/>tenant rotated signing keys,<br/>force one JWKS refresh and retry"]

    E -->|No| H{"Token is a Microsoft Graph token?"}
    H -->|Yes| H1["Not your API's token to validate:<br/>fix the client-side bug<br/>sending the wrong token variable"]
    H -->|No| I["Check exp, iss string match,<br/>and confirm discovery document<br/>is actually reachable"]
```
