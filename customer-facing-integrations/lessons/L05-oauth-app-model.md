# The OAuth App Model
> Letting a third-party app act on a user's behalf, without ever handing that app your user's password.

**Tier:** 5/10 - The OAuth App Model | **Lesson handle:** `oauth-app-model`

## Intuition

Think about the difference between two ways of letting a guest into your house. Way one: you hand them your house key — the same key you use, no copy marked "guest," no way to know later which door they opened or when. If you want them out, you have to change your own lock. Way two: you go to a keypad by the door, punch in a code that only opens the front door between 9 and 5, and hand *that* to the guest. You can revoke it without touching your own key. You can see it was used at 2:14pm. And the guest never learns your actual combination.

API keys (Lesson 3) are the house key. They authenticate a *program* — your own program, or a trusted server-to-server integration — and whoever holds the key can do anything the key is scoped to do, forever, until you rotate it. That model breaks down the moment the actor isn't your own backend but a third-party app acting on behalf of *one of your individual users*. A user wants to connect "BudgetApp" to their bank data. BudgetApp is not your customer's employee, not a system you trust with unlimited access, and definitely not someone who should ever see the user's password. The user wants to grant BudgetApp a narrow, revocable, inspectable permission — read my transactions, nothing else — without BudgetApp ever holding a credential that could impersonate the user everywhere.

That's the problem OAuth's authorization code flow solves. It's not really "a login flow." It's a *delegation protocol*: a way for a resource owner (your user) to grant a specific, bounded capability to a specific, registered third party, mediated by you, without any secret ever passing through the third party's hands in a form that could be replayed as "I am this user."

## What's actually happening

Three actors, three trust levels. Get this taxonomy wrong and the rest of the lesson won't stick.

- **Resource owner** — your user. The person who owns the data (transactions, contacts, whatever your API exposes) and who alone can consent to sharing it.
- **Client** — the third-party application (BudgetApp). It wants access but is *not trusted* with the user's actual login credentials, and in the "public client" case (mobile app, SPA) can't even be trusted to keep a secret confidential.
- **Authorization server** — you. You authenticate the user, show them what BudgetApp is asking for, record their consent, and mint short-lived proof of that consent.
- **Resource server** — also you (often the same service, sometimes split out). It's the thing that actually holds the transactions and checks incoming requests for valid proof of authorization before returning data.

The core trick of the authorization code flow is that it never lets the client see anything long-lived until *after* an identity check has happened over a channel the client's front-end never touches. Walk it end to end:

1. **App registration, ahead of time.** Before any user is involved, BudgetApp's developer registers an "OAuth app" with you: a name, a redirect URI (the exact URL you're allowed to send users back to), and maybe a logo shown on your consent screen. You issue a `client_id` (public, safe to embed in the app) and, for confidential clients, a `client_secret` (private, lives only on BudgetApp's server). This registration step is what makes the whole system accountable — every access grant traces back to a named, revocable app, not an anonymous caller.
2. **Redirect to you, with intent.** When the user clicks "Connect to [Your API]" inside BudgetApp, BudgetApp redirects the user's browser to your `/authorize` endpoint, passing `client_id`, the `redirect_uri` it wants back, the `scope` it's requesting (Lesson 6), and a `state` value it generated for CSRF protection.
3. **You authenticate the user and ask for consent.** The user is now on *your* domain, logging in with *your* login form (or already logged in). Critically, BudgetApp's code never sees this login. You show a consent screen: "BudgetApp wants to: read your transactions. It will NOT be able to: move money." The user approves or denies.
4. **You redirect back with a code, not a token.** If approved, you redirect the browser back to BudgetApp's registered `redirect_uri` with a short-lived, single-use `authorization code` in the query string, plus the original `state` so BudgetApp can verify nothing was tampered with. This code is deliberately useless on its own — it's proof "the user said yes," not a credential.
5. **The client exchanges the code for tokens, server-to-server.** BudgetApp's *backend* — not the browser, not JavaScript the user can inspect — takes that code and calls your `/token` endpoint directly, authenticating itself with its `client_id` and `client_secret`. This hop never touches the user's browser, so the code (already single-use and short-lived) can't be intercepted and replayed by anyone watching browser traffic.
6. **You return an access token (and usually a refresh token).** The access token is what BudgetApp actually uses on subsequent API calls, in an `Authorization: Bearer` header. It's short-lived by design — often minutes to a couple hours — and scoped to exactly what the user approved. The refresh token is longer-lived and lets BudgetApp get a new access token without bothering the user again, until the user revokes access or the refresh token itself expires.

Why bother with this two-step "code then token" dance instead of just handing back a token directly in step 4? Because the redirect in step 4 travels through the user's browser — browser history, referrer headers, proxies, ISP logs, a nosy extension. Anything that lands in a redirect URL is exposed to that whole surface. A single-use code that's worthless without a `client_secret` only the legitimate backend holds limits the blast radius of that exposure. A raw access token in the same spot would be directly usable by whoever intercepted it.

```mermaid
sequenceDiagram
    participant U as User (browser)
    participant C as BudgetApp (client)
    participant A as Your Authorization Server
    participant R as Your Resource Server (API)

    C->>U: Redirect to /authorize?client_id&scope&redirect_uri&state
    U->>A: GET /authorize (user's browser)
    A->>U: Login + consent screen
    U->>A: Approves scope
    A->>U: Redirect to redirect_uri?code=...&state=...
    U->>C: Browser delivers code to client's redirect endpoint
    C->>A: POST /token (code, client_id, client_secret) [server-to-server]
    A->>C: access_token + refresh_token
    C->>R: GET /transactions (Authorization: Bearer access_token)
    R->>C: 200 + data (scoped to what user approved)
```
**The authorization code only ever crosses the user's browser; the token exchange happens server-to-server, out of the browser's reach.**

## The workflow (copy this)

Building the "let third-party apps connect" feature on your platform is an architecture decision, not a library import. Here's the sequence in the order you'll actually hit each piece:

1. **Build an OAuth app registry first.** A table of registered apps: `client_id`, hashed `client_secret`, allowed `redirect_uri`(s) (exact match, no wildcards you didn't explicitly design for), allowed scopes, app name, and owner contact. This is the accountability spine everything else hangs off — no anonymous callers, ever.
2. **Build `/authorize` as a user-facing, authenticated page.** It must (a) require the user to be logged in via your normal session, (b) validate `client_id` and `redirect_uri` against the registry — reject anything not an exact match, (c) render a real consent screen naming the app and the scopes in plain language, (d) on approval, generate a cryptographically random, single-use, short-expiry (minutes) authorization code tied to that user + client + scope + redirect_uri, and (e) redirect back with `code` and the echoed `state`.
3. **Build `/token` as a machine-facing, authenticated endpoint.** It must (a) require `client_id` + `client_secret` (or a PKCE code verifier for public clients — see Pitfalls), (b) look up the code, verify it hasn't been used or expired, verify the redirect_uri matches what was used at authorize time, (c) invalidate the code immediately so it can't be replayed, and (d) issue an access token and refresh token scoped to what was actually approved.
4. **Wire token validation into your resource server.** Every API call now needs to check: is this a valid, unexpired access token, and does its scope cover the endpoint being called? This is a new authorization layer distinct from your API-key checks — plan for both to coexist.
5. **Build a token refresh endpoint.** `/token` again, this time with `grant_type=refresh_token`, letting the client trade a refresh token for a new access token without re-prompting the user. Decide your refresh token lifetime and rotation policy now (see Pitfalls — refresh token rotation).
6. **Build user-facing "connected apps" management.** Your users need to see which third-party apps have access to their account and revoke any of them, instantly invalidating the associated tokens. Without this, "least privilege" is a slogan, not a control — users have no way to walk it back.
7. **Log every grant and revocation.** You will need this for support ("why does BudgetApp say it lost access?"), for security incident response, and for the developer-facing audit trail app owners expect.

## Produce the artifact

Draft the consent screen copy and the token response shape for one real scope on your platform — this is the artifact that turns "we support OAuth" into something a third-party developer can actually integrate against.

```
Consent screen (rendered to the user, on your domain):
------------------------------------------------------
  [Your Logo]                              [BudgetApp Logo]

  BudgetApp wants to connect to your account

  This will allow BudgetApp to:
    check Read your transaction history (read:transactions)

  This will NOT allow BudgetApp to:
    x Move money or make changes to your account
    x See your login password -- you're only signing in to us

  Connected by: you, right now.
  You can revoke this anytime from Settings > Connected Apps.

              [ Deny ]        [ Allow ]
```

```json
POST /oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=ac_9fK2...
&redirect_uri=https://budgetapp.example/oauth/callback
&client_id=budgetapp_prod_client
&client_secret=REDACTED

--- 200 OK ---
{
  "access_token": "at_live_3f8a9c...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "rt_live_92e0b1...",
  "scope": "read:transactions"
}
```

Notice what the response deliberately does *not* include: the user's password, an unscoped "do anything" token, or a refresh token with no expiry. Every field either states a limit (`expires_in`, `scope`) or is scoped to exactly the grant the user approved.

## Pitfalls

> **Common misconception:** "OAuth is how users log into my app." No — OAuth (as covered here) is how a *third-party app* gets delegated, scoped access to *your* API on a user's behalf. "Log in with Google" is a related but distinct use of the same authorization code flow, layered with OpenID Connect on top to also assert identity. If your product only needs "let users sign in," don't build this whole platform-integrator machinery — that's solving a much bigger problem than the one you have.

- **Treating the access token like an API key.** API keys (Lesson 3) are long-lived and identify a *program*. OAuth access tokens should be short-lived and identify "this app, acting for this user, with this scope." If your access tokens don't expire, you've quietly rebuilt API keys with extra steps and lost the main safety property.
- **Skipping PKCE for public clients.** Mobile apps and single-page apps can't keep a `client_secret` confidential — anyone can decompile the app or read the JS. For these "public clients," add PKCE (Proof Key for Code Exchange): the client generates a random secret, sends its hash at the `/authorize` step, and presents the original secret at `/token`. This closes the gap left by not having a real client secret. If you only support "confidential client" flow with a static secret, you'll push every mobile integrator toward embedding a secret they can't actually protect.
- **Loose redirect_uri matching.** Accepting wildcard or prefix-matched redirect URIs is one of the most common real-world OAuth implementation mistakes — it lets an attacker register a similar-looking redirect and harvest codes. Match exactly against what was registered.
- **Authorization codes that are reusable or long-lived.** A code should die the instant it's used, and expire in minutes if it's never used. A reusable code is a replayable credential wearing a disguise.
- **No revocation story.** If a user can grant access but never see or revoke it, you've built consent theater. The "connected apps" screen is not optional polish — without it, a stolen refresh token or a bad-actor app can hold access indefinitely.
- **Refresh tokens that never rotate.** If a refresh token leaks, an attacker with no other access can mint fresh access tokens forever. Rotating the refresh token on every use (issue a new one, invalidate the old) means a stolen-but-unused refresh token gets silently invalidated the next time the legitimate client uses its copy — that's your tripwire.
- **Conflating consent scope with what the resource server enforces.** It's not enough to *show* the user "read:transactions" on the consent screen — your resource server must actually reject calls for anything the granted token's scope doesn't cover. The consent screen is a promise; enforcement is what keeps it honest. Scopes get their own full treatment in Lesson 6.

## Terms used

- **Resource owner** — the user who owns the data and grants access to it.
- **Client** — the third-party application requesting access (confidential: can hold a secret server-side; public: cannot, e.g. mobile/SPA).
- **Authorization server** — the service that authenticates the user, obtains consent, and issues tokens (this is you).
- **Resource server** — the service that holds the protected data and validates tokens on incoming requests (often you too).
- **`client_id` / `client_secret`** — the credentials issued at app-registration time identifying and (for confidential clients) authenticating the third-party app itself.
- **Authorization code** — a short-lived, single-use code proving the user consented, exchanged server-to-server for tokens.
- **Access token** — the short-lived credential the client presents on API calls, scoped to the approved permissions.
- **Refresh token** — a longer-lived credential used to obtain new access tokens without re-prompting the user.
- **Redirect URI** — the exact, pre-registered URL the authorization server is allowed to send the user back to with a code.
- **PKCE (Proof Key for Code Exchange)** — an extension letting public clients (which can't hold a secret) prove they're the same client that started the flow.
- **Scope** — a named unit of permission (e.g. `read:transactions`) the user consents to and the resource server enforces. Full lesson: Scopes & Least Privilege (Tier 6).

## Going deeper

- This lesson covers the **authorization code flow**, the right choice for any client with a backend or that can perform a redirect — which is almost every real integrator. There are other OAuth grant types (client credentials, device code) suited to different actor shapes (a server-to-server integration with no human user present, a TV or CLI with no browser); they're a different lesson's worth of tradeoffs, not covered here.
- OpenID Connect (OIDC) layers an identity assertion (an ID token, who the user *is*) on top of this same flow — relevant if you ever let your OAuth system double as "sign in with [you]," but a distinct concern from delegated API access.
- Once a user has granted access, your platform still needs to *push* changes to that data out to the integrator instead of making them poll — that's the webhooks-out half of the platform, covered in its own lesson (cross-reference: Webhooks Out, Tier 8, and the dedicated webhooks guide for signing and delivery guarantees).
- Token introspection and revocation endpoints (letting a resource server or the client itself check "is this token still good?" or proactively kill one) are standardized (RFC 7662, RFC 7009) and worth adopting verbatim rather than inventing your own shapes — third-party developers will already expect the standard field names.

## Check yourself

1. Why does the authorization code flow hand back a *code* in the browser redirect instead of the access token itself?
2. What's the difference in trust level between a `client_id` and a `client_secret`, and why does that difference matter for mobile apps?
3. A user revokes BudgetApp's access from your "Connected Apps" settings page. What specifically needs to happen server-side for that revocation to actually take effect?
4. Why is a non-expiring access token a design smell, given that you already have API keys for long-lived program access?

<details><summary>Answers</summary>

1. The redirect happens through the user's browser, which is a comparatively exposed channel (history, referrer headers, proxies). A single-use, short-lived, otherwise-worthless code limits what an interceptor can do with it. The actual token exchange happens server-to-server (client backend to your `/token` endpoint), authenticated with the client_secret, out of the browser's reach — that's the channel that can safely carry a real, usable credential.
2. `client_id` is public — it identifies the app and is safe to embed anywhere, including client-side code. `client_secret` authenticates the app itself and must stay confidential. Mobile apps and SPAs can't actually keep a secret confidential (the binary/JS can be inspected), so they're "public clients" and need PKCE instead of relying on a `client_secret` to prove they're the legitimate app in the token exchange.
3. The access token(s) and refresh token(s) issued to that client for that user need to be invalidated (marked revoked in your token store, or short enough lived that they age out fast) so that subsequent API calls using them are rejected by the resource server, and the refresh flow can no longer mint new access tokens for that grant.
4. A non-expiring access token loses the main safety property that distinguishes OAuth tokens from API keys — narrow blast radius from a short lifetime. If it never expires, a leaked token is a standing, revocation-dependent liability indefinitely, just like an API key, except now it was minted through a flow designed to produce something safer.

</details>

## TL;DR

- OAuth's authorization code flow lets a third-party **client** act on a **resource owner**'s behalf without the client ever holding the user's password.
- Three actors: resource owner (user), client (third-party app), authorization/resource server (you). Apps must be **registered** ahead of time (`client_id`/`client_secret`, allowed redirect URI, allowed scopes) — no anonymous callers.
- Flow: browser redirect to `/authorize` -> user authenticates and consents on *your* domain -> short-lived single-use **code** redirected back -> client's *backend* exchanges the code for tokens at `/token`, authenticating with its secret -> **access token** (short-lived, scoped) + **refresh token** (longer-lived) returned.
- The code/token split exists because the code travels through the exposed browser channel; the real token exchange happens server-to-server.
- Public clients (mobile, SPA) can't hold a secret confidentially — use **PKCE** instead of a static `client_secret`.
- Match `redirect_uri` exactly; never wildcard or prefix-match it.
- Build a user-facing "connected apps" page with real, immediate revocation — consent without revocation is theater.
- Rotate refresh tokens on use as a leak tripwire; never issue non-expiring access tokens.
- Scopes are what turn "the app has access" into "the app has *this much* access" — full treatment in Lesson 6.
- This is the delegation front-door to your platform; pushing data changes back out to connected apps without polling is the webhooks-out lesson (Tier 8).
