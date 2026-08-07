# Auth Helpers and the OAuth 2.0 Grant Map

> Collection-level auth inheritance, the five OAuth 2.0 grant types including PKCE, and where auto-refresh does not run.

**Tier:** Intermediate
**Lesson handle:** Configure a collection-level OAuth 2.0 helper with Authorization Code + PKCE, then reproduce the token fetch by hand with `pm.sendRequest()` so it survives CI.

---

## Intuition

Think about how you actually get into a building you work in. On day one you don't get handed a fresh key for every door — you get one badge, provisioned once at the front desk, and every door in the building reads that same badge and decides whether to let you through. If IT had to hand you a separate key per door, you'd lose half of them, half would go stale, and nobody would know which key opened what six months later.

Postman's **auth helper** is that badge system for a collection. You configure "how do we authenticate" in exactly one place — the collection — and every folder and request underneath it reads from that same configuration by default. The alternative, pasting a bearer token into each request's Authorization header one at a time, is handing out a separate key per door: it works today, and it is guaranteed to be wrong in an hour, because tokens expire and secrets need to change in one place, not forty.

The second thing this lesson teaches is a map, not a mechanism: which *kind* of front-desk process you're running. A badge issued to an employee who walks up and shows ID is a different process than a badge issued to a delivery truck that never has a human in it. OAuth 2.0 has five named grant types, and each one encodes an assumption about *who* is proving they deserve access — a person in a browser, a server with no human anywhere in the loop, or something older that predates the safer patterns. Picking the wrong one isn't a style choice; it's picking the wrong front-desk process for who's actually standing there.

And the last piece is the one that quietly costs teams the most time: the badge system in this analogy has a receptionist who renews your badge for you before it expires — but only while you're standing at the desk. The moment the process runs somewhere the receptionist isn't watching (a script that runs at 3 a.m., a CI pipeline, a scheduled health check), nobody renews anything. The badge just expires, and the door just says no, and nothing in the room tells you why it worked yesterday.

## What's actually happening

**Auth is a declarative attachment, not a header you type.** When you open the Authorization section of a collection, a folder, or a request, you're not writing a header string — you're selecting an auth *type* (OAuth 2.0, Basic, Bearer Token, API Key, and others) and filling in the fields that type needs. Postman computes the actual `Authorization` header (or wherever that credential belongs — some auth types go in a header, some in query params) at request-send time, after resolving whatever variables you referenced. This matters because it means the same auth configuration can point at different environments' variables without you touching the auth setup itself.

**Inheritance flows down, and "Inherit auth from parent" is the default state you want to preserve.** A request's Authorization tab can be set to "Inherit auth from parent," which walks up to its folder, and if the folder is also set to inherit, up to the collection. Configure the OAuth 2.0 helper once at the collection level, leave every folder and request on "Inherit auth from parent," and you have exactly one place to update when a secret rotates or a token endpoint changes. This is the highest-leverage hygiene move in the entire tool, on par with normalizing a database instead of duplicating columns everywhere: not because it's clever, but because it eliminates an entire category of future bugs (the request someone forgot to update) before it can exist.

**An override at any level breaks the chain from that point down.** If you explicitly set auth on one specific request — even to the exact same OAuth 2.0 configuration, retyped — that request no longer inherits. It has its own copy. When the collection-level credential rotates, that one request silently keeps using the stale one until someone notices a 401 that "shouldn't be happening" and goes hunting. The fix is almost always to change the override back to "Inherit auth from parent" rather than to keep two copies in sync by hand.

**OAuth 2.0 itself is a family of grant types (flows), each fitting a different situation.** Postman's OAuth 2.0 helper supports five: Authorization Code, Authorization Code with PKCE, Implicit, Password Credentials, and Client Credentials. They all end with the same shape of result — an access token you attach as a bearer credential — but they get there through structurally different conversations with the authorization server, and those differences are not interchangeable.

- **Authorization Code** is the classic flow for a server-side application: redirect a user to the authorization server, they authenticate and consent, the server redirects back with a short-lived authorization *code*, and your backend exchanges that code for a token in a separate, confidential back-channel call (using a client secret to prove who it is).
- **Authorization Code with PKCE** (Proof Key for Code Exchange) is the same shape, hardened for clients that can't safely hold a secret — single-page apps, mobile apps, and honestly anything you're testing from a desktop tool like Postman. Instead of a client secret, the client generates a random **verifier**, derives a **challenge** from it (using **SHA-256**, or in weaker setups **Plain** where the challenge just equals the verifier), and sends the challenge at authorization time. The verifier itself — Postman lets it run **43 to 128 characters**, and it's optional to hand-specify since Postman can generate one — is only revealed at the final token exchange, so even if the authorization code leaks in transit, nobody without the verifier can redeem it.
- **Implicit** returns the access token directly in the redirect URL fragment, skipping the code-exchange step entirely. It exists for browser-only apps that historically couldn't make a confidential back-channel call. Postman's own documentation describes it as **less secure** than the alternatives — say exactly that, not "deprecated," because it isn't formally deprecated in the UI.
- **Password Credentials** (Resource Owner Password Credentials) has the client collect the user's actual username and password and trade them directly for a token, no redirect at all. Postman's documentation calls this flow **not recommended** — again, the precise wording, not a stronger claim. It survives mostly in legacy first-party systems where the client is trusted enough to touch the password directly, which is a narrowing set of situations.
- **Client Credentials** has no user in the flow whatsoever: the client authenticates as *itself* — an app, a service, a machine — using its own client ID and secret, and gets back a token scoped to that service's own permissions. This is the one for machine-to-machine calls where there's no human to redirect anywhere.

**Client authentication placement is a real, silent source of 401s.** Once a grant type is chosen, there's a second decision buried inside it: when the client proves its own identity (its client ID and secret), does that go as an HTTP **Basic** header, or as fields **in the request body**? The OAuth 2.0 spec allows both, and identity providers disagree on which one they expect, and some accept both while others are strict about exactly one. Postman's OAuth 2.0 helper exposes this as a setting you choose, not something it infers — which means it is entirely possible to have a correct client ID, a correct secret, a correct grant type, and still get a 401 back from the token endpoint because you sent the client credentials in the wrong place for that particular provider. This is one of the least intuitive failure modes in the whole auth surface, precisely because everything about the request *looks* right when you eyeball it.

**Automatic refresh is an app-only convenience, not a property of the token.** Inside the Postman desktop app, when a request is about to go out and its OAuth 2.0 token is expired or close to it, Postman quietly fetches a new one in the background before sending your request — you generally never notice this happening. It feels like the token "just works." But that refresh behavior lives in the app's runtime, not in the token or in the collection. **Scheduled collection runs, monitors, the Postman CLI, and Newman do not support automatic token refresh.** Nothing about the collection you built changes when you move it to one of those runtimes — the OAuth helper configuration travels with it — but the background renewal service that made it feel automatic does not travel with it. This single fact is the reason "it's green when I run it locally and it 401s in CI" is the most common headless-Postman bug, and it's the fact Lesson 09 is built around.

## The workflow (copy this)

1. **Configure OAuth 2.0 once, at the collection level.** Open the collection's Authorization tab, choose OAuth 2.0, and fill in the token endpoint, client ID, and whichever fields the chosen grant type needs. Reference variables (`{{tokenUrl}}`, `{{clientId}}`) rather than literal values, so the same auth config works across environments.
2. **Pick the grant type by asking who's actually authenticating.** No human anywhere in the call → Client Credentials. A human authenticating through a browser or app → Authorization Code with PKCE. Legacy first-party system that predates safer options and can't be changed yet → Password Credentials, with the "not recommended" caveat noted somewhere a future reader will see it. Browser-only app that genuinely cannot make a back-channel token exchange → Implicit, with the "less secure" caveat noted the same way.
3. **Set every folder and every request to "Inherit auth from parent."** Do not configure auth per-request as a default habit. If one request genuinely needs different credentials (a request that intentionally hits an endpoint as a different service account, say), override deliberately and leave a note in that request's description explaining why it diverges — a future reader (including you) needs to know the override was a decision, not an accident.
4. **If you're on Authorization Code with PKCE, verify the challenge method.** SHA-256 is what you want for anything real; Plain exists mostly for environments that can't compute SHA-256, and using it drops most of PKCE's protection since the "challenge" is then just the verifier in the open. Let Postman generate the verifier unless you have a specific reason to hand-supply one.
5. **When the token endpoint returns a 401 that makes no sense, check client-authentication placement before anything else.** Toggle between Basic-header and body-credential submission. This single toggle resolves a surprising fraction of "my client ID and secret are definitely right" tickets.
6. **Get the token once through the UI, confirm the protected call works**, then immediately do step 7 — don't stop here, because a working UI flow tells you nothing about whether the collection will work outside the app.
7. **Reproduce the token fetch manually with `pm.sendRequest()`.** In a pre-request script (on the collection, so it's inherited the same way the auth helper is), fire a request directly at the token endpoint with the same grant parameters, and store the resulting access token into a variable your requests read from — instead of relying on the auth helper's built-in "Get New Access Token" button. This is the version that has no dependency on the app's background refresh service, which means it is the version that will actually run correctly in CI.

## Produce the artifact

Configure a collection-level OAuth 2.0 auth helper against a real provider using **Authorization Code with PKCE**: SHA-256 challenge method, a generated verifier, variables for the token URL and client ID. Confirm every folder and request in the collection is set to "Inherit auth from parent," get a token through the normal UI flow, and successfully call one protected endpoint.

Then, in a separate scratch request in the same collection, write a pre-request script that uses `pm.sendRequest()` to hit the token endpoint directly with the same grant parameters, parses the token out of the response, and writes it into a variable. Point that scratch request's own Authorization header at the manually-fetched variable instead of the auth helper, and confirm it also succeeds. You now have two independently working paths to the same protected call — one that depends on the app's background refresh, and one that doesn't — and you can see exactly what the difference costs you in script complexity.

Write down, in one or two sentences: which grant type did you choose, and what would have to be true about the caller for a *different* grant type to be the right answer instead.

## Pitfalls

- **Overriding auth "just on this one request" and forgetting why.** Six months later nobody remembers whether that override was deliberate or an accident from someone testing something. If you must override, write the reason in the request's description, not just in your head.
- **Confusing "not recommended" with "won't work."** Password Credentials and Implicit still function in Postman and against providers that still support them. The caution is about the security posture of the flow itself, not a claim that Postman has disabled or is about to remove them.
- **Assuming a 401 from the token endpoint means the client ID or secret is wrong.** Check client-authentication placement (Basic header vs. body) before you start rotating credentials — rotating a secret that was never the problem just adds a second variable to your debugging.
- **Treating the verifier length as a detail you can ignore.** PKCE verifiers must fall in the 43–128 character range; a hand-typed or oddly-generated verifier outside that range will fail at providers that validate it strictly, even though the flow otherwise looks identical to a working one.
- **Trusting a green run in the Postman app as proof the collection is CI-ready.** The app's background token refresh masks exactly the gap this lesson is about. A collection that has never been run through Newman or the Postman CLI has not actually been tested for the failure mode that matters most.
- **Reaching for Implicit because it seems simpler.** It skips the code-exchange step because it has to, not because it's a shortcut you're allowed to prefer when a back-channel exchange is actually available. If your client *can* do Authorization Code (with PKCE if it can't hold a secret), that's the flow to use.
- **Putting a real secret into a collection-level variable's initial value** as part of wiring up the OAuth helper. That's the syncable, shared value — see Lesson 03 on the initial-value-vs-current-value distinction. Use a secret-typed variable or vault reference for the client secret, not a plain initial value.

## Terms used

- **Auth helper** — Postman's declarative authorization configuration attached to a collection, folder, or request, from which the actual outgoing credential (header, query param, etc.) is computed at send time.
- **Inherit auth from parent** — the setting that makes a folder or request read its auth configuration from whatever is set above it in the hierarchy, up to the collection.
- **Grant type** — the specific OAuth 2.0 flow (Authorization Code, Authorization Code with PKCE, Implicit, Password Credentials, Client Credentials) describing how a client proves it deserves a token.
- **PKCE (Proof Key for Code Exchange)** — the verifier/challenge mechanism added to Authorization Code so clients that cannot hold a secret can still prove, at token-exchange time, that they are the same client that started the flow.
- **Code challenge method** — how the verifier is transformed into the challenge sent at authorization time: SHA-256 (hashed) or Plain (unhashed, the challenge equals the verifier).
- **Client authentication** — how the client itself proves its identity to the token endpoint: as a Basic auth header, or as credentials included in the request body.
- **Client Credentials grant** — the machine-to-machine flow where the client authenticates as itself, with no user or redirect involved.
- **`pm.sendRequest()`** — the sandbox API for firing an HTTP request from a script, used here to fetch a token manually instead of relying on the auth helper's built-in token-fetch button.
- **Automatic token refresh** — the Postman desktop app's background behavior of fetching a fresh OAuth 2.0 token before it expires; explicitly not available in scheduled runs, monitors, the Postman CLI, or Newman.

## Going deeper

```mermaid
sequenceDiagram
    autonumber
    participant U as You (browser)
    participant P as Postman (client)
    participant A as Authorization server
    participant R as Protected API
    Note over P: Grant = Authorization Code with PKCE
    P->>P: Generate verifier (43-128 chars)<br/>derive challenge via SHA-256
    P->>U: Open authorize URL, include challenge + method
    U->>A: Authenticate, consent
    A-->>P: Redirect back with authorization code
    P->>A: Exchange code + verifier at token endpoint
    A-->>P: Access token (+ refresh token, expires_in)
    P->>R: Call with Authorization Bearer token
    R-->>P: 200 OK
    Note over P,A: In the Postman app, expiring tokens<br/>refresh automatically in the background
    Note over P,R: Headless (CLI, Newman, monitors,<br/>scheduled runs) has no auto-refresh —<br/>fetch the token yourself with pm.sendRequest()
```

```mermaid
flowchart TD
    Q["Who is actually authenticating<br/>with the token?"] --> S{"No human anywhere<br/>in the call — service<br/>talking to service?"}
    S -- Yes --> CC["Client Credentials<br/>client authenticates as itself"]
    S -- No --> B{"A human, through a<br/>real browser or app,<br/>with a back-channel<br/>the client can use?"}
    B -- Yes --> ACP["Authorization Code with PKCE<br/>(SPA, mobile, desktop tools)"]
    B -- "Server can hold<br/>a client secret" --> AC["Authorization Code<br/>(classic server-side app)"]
    B -- No --> BR{"Browser-only,<br/>genuinely cannot do<br/>a back-channel exchange?"}
    BR -- Yes --> IM["Implicit<br/>(Postman: 'less secure')"]
    BR -- No --> LG{"Legacy first-party system,<br/>client already fully trusted<br/>with the user's password?"}
    LG -- Yes --> PW["Password Credentials<br/>(Postman: 'not recommended')"]
    LG -- No --> ACP
```

```mermaid
flowchart TD
    C["Collection<br/>OAuth 2.0 helper configured once"] --> F1["Folder A<br/>Inherit auth from parent"]
    C --> F2["Folder B<br/>Inherit auth from parent"]
    F1 --> R1["Request 1<br/>Inherit auth from parent"]
    F1 --> R2["Request 2<br/>Inherit auth from parent"]
    F2 --> R3["Request 3<br/>Inherit auth from parent"]
    F2 --> R4["Request 4 — OVERRIDDEN<br/>own OAuth 2.0 copy pasted in"]
    C -. "credential rotates here" .-> R1
    C -. "propagates" .-> R2
    C -. "propagates" .-> R3
    R4 -. "does NOT see the rotation<br/>keeps using stale credential<br/>until someone notices the 401" .-> R4
```
