# Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix

> Connecting SPA, web, and mobile clients with MSAL v5.x, and knowing exactly which OAuth2 grants an external tenant honors.

**Tier:** Novice  ·  **Lesson handle:** Wire a client against `<tenant>.ciamlogin.com` using MSAL v5.x, know the external-tenant grant matrix cold (including ROPC's absence), register redirect URIs correctly, and triage redirect failures by reading the request URL before touching your own code.

---

## Intuition

Picture a hotel with a single front desk that issues room key cards. Every guest — whether they walked in off the street, arrived through a travel agency, or are a robot vacuum contracted to clean rooms overnight — has to go through that one front desk to get a key. But not every guest presents the same credentials in the same way. A walk-in guest shows a passport at the counter (a browser redirect, a human present). A guest checking in through the hotel's own app on their phone might type a room-service code directly into a kiosk without ever seeing the front desk clerk (a decoupled or native flow). The robot vacuum has no face and no passport — it presents a service contract signed in advance and gets a key card mailed to its dock, no human interaction at all (a service-to-service credential).

What the hotel will *never* do — no matter how well you know the guest — is hand out a key card because someone whispered the guest's name and room number to the clerk over a payphone. That used to be allowed at some hotels (a shortcut called "just tell us the guest's username and password and we'll trust you"), and it was retired because it meant every app in the building needed to be handed raw guest credentials, which is exactly the kind of thing you don't want spreading around a building full of apps you don't personally audit. If your app is the kind of app that only knows a room number and a passphrase and expects a key card in return, this hotel tells you: build a real kiosk experience instead, or use the front desk properly.

This is the shape of what you are about to learn: a fixed front desk (one authority host), a fixed set of ways guests are allowed to identify themselves (the grant matrix), and a very short list of ways registered guests are allowed to receive their card (redirect URIs). Almost every "my login doesn't work" bug in this system traces back to getting one of those three things wrong — the desk you rang up, the exact door your card was supposed to be delivered to, or asking for a check-in method the hotel doesn't offer. This lesson teaches you to recognize all three failure shapes on sight, using MSAL as the toolkit that talks to the front desk on your app's behalf.

One thing this lesson deliberately does not re-teach: what a PKCE code verifier actually is, how the authorization-code redirect dance works step by step, or what an `id_token` contains versus an access token. Those are protocol-level mechanics that are identical whether you are talking to this platform or any other OAuth2/OIDC provider, and the `web-auth` guide already covers them in full — see its [OAuth2 roles and grants lesson](../../web-auth/lessons/L06-oauth2-roles-and-grants.md) and [PKCE and OIDC lesson](../../web-auth/lessons/L07-pkce-and-oidc.md). What belongs here, and only here, is what is specific to wiring a client against *this* platform: which authority host to point at, which of those generic grants this particular front desk actually honors, how MSAL packages the mechanics for you, and how to register the exact doors tokens are allowed to be delivered through.

---

## What's actually happening

### MSAL is the client library layer, not the protocol layer

MSAL — the Microsoft Authentication Library — is Microsoft's client SDK family for talking to Microsoft's identity platform (workforce tenants, external tenants, and the old B2C tenants alike). It exists so that application developers do not hand-roll authorization-code construction, PKCE verifier generation, token caching, silent token renewal, and redirect/popup window management themselves. You configure it with an authority, a client ID, and a set of scopes, and it drives the OAuth2/OIDC exchange underneath.

As of this writing, the JavaScript line of MSAL — `@azure/msal-browser` for vanilla JS/SPA apps and `@azure/msal-react` for React — is on the **v5.x major version line**. Treat "v5.x" as the answer to "what version am I on," not a specific patch number; patch releases ship frequently and pinning an exact number in a guide like this one would go stale within weeks. There is an older package, plain `msal` (MSAL.js v1), which predates the current architecture and is legacy — if you find it in a codebase you are maintaining, that is a signal the app predates the current SDK generation and a migration is worth scheduling, not a sign that v1 is a valid new-project choice.

MSAL exists for other platforms too — MSAL for Android (Kotlin), MSAL for iOS/macOS (Swift), MSAL.NET, MSAL for Python, and so on — and the concepts in this lesson (authority, client ID, scopes, redirect URI) carry across all of them even though the exact configuration object shape differs per platform. This lesson uses the JavaScript SDKs as the running example because that is where SPA and web-app wiring most commonly happens, but a mobile team reading this should map "authority + client ID + redirect URI" onto whichever MSAL flavor they're using and expect the same three failure shapes described in the triage section below.

### The one authority host: `<tenant-name>.ciamlogin.com`

Every MSAL client configuration needs an *authority* — the base URL MSAL will construct authorization and token requests against. For an external tenant, that authority is always built on the `ciamlogin.com` host, in the form `https://<tenant-name>.ciamlogin.com/<tenant-name>.onmicrosoft.com` or the tenant-ID equivalent, depending on how you've configured the tenant subdomain. This was covered as a discovery-and-validation detail in the tokens lesson; here the point is narrower and purely practical: **when you configure MSAL for an external tenant, the authority string you hand it must point at `ciamlogin.com`, never at `login.microsoftonline.com` and never at a `b2clogin.com` host from an old B2C project you copy-pasted from.**

This matters more than it sounds like it should, because copy-paste is exactly how this mistake happens. A developer who has wired up workforce-tenant auth before, or who is migrating a B2C app, has `login.microsoftonline.com` or `<tenant>.b2clogin.com` muscle memory. MSAL will not necessarily error immediately if you get this wrong — depending on exactly what's misconfigured, you can get partway into a flow before something fails, which is worse than an immediate hard error because it wastes debugging time looking in the wrong place. Section "The workflow" below gives you the habit that catches this in seconds instead of an hour.

### The grant matrix: what this front desk actually honors

OAuth2 defines several different *grants* — different shapes of "prove who you are and get a token" exchange, each suited to a different kind of client. The web-auth guide teaches what a grant is and how each one mechanically works. What you need here is the external-tenant-specific answer to "which of these does this platform actually support," because the answer is not "all of them," and getting this wrong wastes real engineering time chasing an error from a grant the platform will never honor.

Here is the confirmed support matrix for external tenants:

| Grant | Supported in external tenants? |
|---|---|
| OpenID Connect (identity layer on top of OAuth2) | Yes |
| Authorization code | Yes |
| Authorization code + PKCE | Yes |
| Device authorization (device code flow) | Yes |
| On-behalf-of (token exchange for downstream APIs) | Yes |
| Implicit grant | Yes |
| Client credentials | Yes — **v2.0 applications only** |
| Resource Owner Password Credentials (ROPC) | **No — not supported** |

The one line to memorize is the last one. **ROPC is not supported in external tenants**, and this is a genuine, deliberate break from Azure AD B2C, which did support it. ROPC is the grant where a client collects a username and password directly (in its own UI, not the identity provider's) and exchanges them for a token in one server-to-server call — no redirect, no browser, no hosted login page. It is convenient for certain trusted first-party or headless scenarios, which is exactly why it is dangerous: it trains users and client apps to hand raw credentials to something other than the identity provider's own surface, and it makes phishing, credential harvesting, and MFA bypass trivially easy to build by accident. Modern OAuth2 guidance across the industry has been moving away from ROPC for years, and this platform simply does not offer it as an option in external tenants.

The documented redirect for teams reaching for ROPC — most often mobile teams who want a fully custom in-app login screen without a browser redirect — is **native authentication**, covered in depth in the extensibility lesson later in this ladder. Native authentication gives you the fully custom in-app UI you were hoping ROPC would give you, but it does so through a purpose-built API surface designed for that use case, rather than by asking your app to become a trusted middleman for raw passwords.

The other row worth calling out explicitly: **client credentials only works for v2.0 applications.** Client credentials is the grant a daemon or backend service uses to get a token on its own behalf (no user involved at all) — think a scheduled job calling an API. If you register an app and configure it in a way that produces a v1.0-style application (an older configuration surface that still exists for compatibility in some tooling), client credentials will not work against it in an external tenant. When you are building a service-to-service caller, confirm your app registration is a v2.0 application before you spend time debugging a client-credentials failure that is actually an app-registration-generation problem.

### Mapping client type to grant

The practical question an engineer actually asks is not "which grants exist" but "which grant do I use for the client I'm building." Here is the mapping, and it holds for external tenants specifically:

- **Single-page application (SPA)** — authorization code + PKCE. This is the only grant SPAs should use today; the implicit grant exists and is technically supported, but it returns tokens directly in the URL fragment with no client authentication step, which is weaker than PKCE and is legacy guidance industry-wide, not specific to this platform.
- **Web application with a server-side backend** — authorization code (with or without PKCE; PKCE is good practice even for confidential clients, as the web-auth guide explains).
- **Native mobile or desktop app** — authorization code + PKCE, or native authentication if you want a fully custom in-app UI instead of a browser redirect. Never ROPC — it is not offered.
- **Daemon / backend service with no user present** — client credentials, and only against a v2.0 application registration.
- **A device with no browser at all** (a smart TV, a CLI tool, an IoT device) — device authorization: the device displays a code, the user enters it on a second device with a browser, and the first device polls for the resulting token.
- **A backend API that needs to call a further downstream API on behalf of the signed-in user** — on-behalf-of.

Notice what is conspicuously missing from this list: there is no client type for which the right answer is ROPC. If you find yourself reaching for it — usually because a design doc says something like "the mobile app collects username and password and calls the token endpoint directly" — that is the signal to redirect the design toward native authentication instead, before any code gets written against a grant the tenant will simply reject.

### Redirect URIs: the exact doors tokens are allowed through

An OAuth2 redirect flow ends with the identity provider sending the user's browser (or app) back to a URL your application controls, carrying either an authorization code or, for implicit-style flows, tokens directly. That URL — the redirect URI — is not something you can supply freely at request time; it has to be pre-registered on the app registration, and the identity provider checks the value in the request against the registered list, rejecting anything that doesn't match exactly.

For app registrations serving external tenants, the concrete limits are: **up to 100 redirect URIs per app registration**, and **exactly one sign-out URL per app**. The redirect-URI ceiling of 100 is generous enough that you're unlikely to hit it in practice — it accommodates things like separate URIs per environment (local dev, staging, production), per platform (web callback vs. mobile custom scheme vs. desktop loopback), and per app variant. The sign-out URL limit is stricter and easy to trip over without realizing it: an app can declare only **one** URL that the identity provider will redirect to after a sign-out (front-channel logout) completes. If your app has multiple front-ends (say, a marketing site and an authenticated app on different subdomains) that both want their own custom "you've been signed out" landing page, you cannot register two sign-out URLs and pick per-flow — you get one, and your app's own logic has to route from there if you need different post-logout destinations for different entry points.

Redirect URI matching is exact-string matching, not prefix or pattern matching. `https://app.example.com/callback` and `https://app.example.com/callback/` are different strings as far as this check is concerned. This single fact accounts for a disproportionate share of "my login just silently doesn't come back" bugs, and it is the first thing to check in the triage workflow below.

### What MSAL is actually doing under the hood, briefly

You do not need to hand-construct the PKCE `code_verifier`/`code_challenge` pair or manage the redirect window yourself — MSAL does this for you once it is configured with the right authority, client ID, and redirect URI. What is worth knowing at a glance, without re-deriving the whole protocol (again, that's the web-auth guide's job), is the shape of the round trip your configuration produces: your app calls something like a login-redirect or login-popup method, MSAL builds the authorization request (including the PKCE challenge) and sends the browser to the `ciamlogin.com` authorization endpoint, the user authenticates there, the browser is redirected back to your registered redirect URI with a code, and MSAL exchanges that code for tokens at the token endpoint — again using the PKCE verifier it generated and cached at the start, invisibly to your application code. Your application's job is to hand MSAL the right *configuration*; MSAL's job is the mechanics. Most of the debugging value in this lesson lives in getting that configuration exactly right, because MSAL cannot compensate for an authority pointed at the wrong host or a redirect URI that isn't registered.

### The sequence, end to end

The diagram below traces authorization code + PKCE from a SPA through to an authenticated API call. Two details worth watching for as you read it: the `id_token` and the `access_token` are minted by the same token-endpoint response but are used for entirely different purposes — the `access_token` goes to your API, the `id_token` never does — and the SPA never has to construct or check a PKCE value by hand; MSAL owns that box in the diagram.

```mermaid
sequenceDiagram
    participant User
    participant SPA as SPA (MSAL v5.x)
    participant Auth as tenant.ciamlogin.com
    participant API as Your API

    SPA->>SPA: Generate code_verifier, derive code_challenge
    SPA->>Auth: GET /authorize, redirect with code_challenge, client_id, redirect_uri
    Auth->>User: Show sign-in page
    User->>Auth: Authenticate
    Auth->>SPA: Redirect to registered redirect_uri, with authorization code
    SPA->>Auth: POST /token, code + code_verifier (proves possession)
    Auth->>SPA: Respond with id_token and access_token
    Note over SPA: id_token establishes who signed in,<br/>it is never sent onward
    SPA->>API: Call API with access_token as Bearer credential
    API->>API: Validate access_token, issuer, audience, signature
    API->>SPA: Respond with data
```

### Choosing a grant by client type

```mermaid
flowchart TD
    Start["What kind of client are you building?"] --> SPA["Single-page app<br/>(browser JS)"]
    Start --> Web["Server-rendered web app<br/>(confidential backend)"]
    Start --> Mobile["Native mobile / desktop app"]
    Start --> Daemon["Backend service,<br/>no user present"]
    Start --> Device["No browser at all<br/>(TV, CLI, IoT)"]
    Start --> API["API calling a<br/>downstream API"]

    SPA --> AuthCodePKCE["Authorization code + PKCE"]
    Web --> AuthCode["Authorization code<br/>(PKCE recommended too)"]
    Mobile --> MobileChoice{"Want a browser redirect<br/>or fully custom in-app UI?"}
    MobileChoice -->|"Browser redirect"| AuthCodePKCE
    MobileChoice -->|"Custom in-app UI"| NativeAuth["Native authentication"]
    Daemon --> ClientCreds["Client credentials<br/>(v2.0 app registration only)"]
    Device --> DeviceCode["Device authorization"]
    API --> OBO["On-behalf-of"]

    Mobile -.->|"Tempting shortcut, not offered"| ROPC["ROPC: NOT SUPPORTED<br/>in external tenants"]
    ROPC -.-> NativeAuth

    classDef unsupported fill:#5c1a1a,stroke:#c0392b,color:#fff
    class ROPC unsupported
```

---

## The workflow (copy this)

This is the sequence to follow when wiring a new client, and the sequence to fall back to when an existing client stops authenticating.

**1. Confirm the app registration is configured for the grant you intend to use.**
Check the platform type registered (SPA, Web, public client/mobile-desktop) and, if you're using client credentials, confirm the app is a v2.0 application. A grant that's technically supported tenant-wide can still fail for a specific app if the app registration's platform configuration doesn't match — e.g., a client-credentials call against an app registered only as a SPA platform.

**2. Configure MSAL's authority against `ciamlogin.com`, not any other host.**
Double-check the string. If you are working from a copied config (another project, a tutorial, an old B2C setup), assume the authority is wrong until you've verified it yourself against your tenant's actual `ciamlogin.com` subdomain.

**3. Register every redirect URI you will actually use, as an exact string.**
Include local dev, staging, and production if they differ. Remember the one-sign-out-URL constraint and plan your post-logout routing around it rather than assuming you can register two.

**4. Choose the grant from the client-type mapping above — do not default to what a tutorial or an old B2C project used.**
If the design calls for a client collecting a password directly, stop and route the design toward native authentication instead of trying to force ROPC through.

**5. Let MSAL manage the PKCE and redirect mechanics; your job is configuration, not protocol implementation.**
Do not hand-construct code verifiers, challenge hashes, or manage the redirect window state yourself unless you have a specific reason MSAL cannot do it for you.

**6. When something fails, read the request URL before reading your own code.**
This is the single highest-leverage debugging habit for this whole area, and it's worth stating as its own numbered step because skipping it is where most debugging time gets wasted. Open your browser's network tab (or intercept the redirect on mobile), find the request MSAL sent to the authorization endpoint, and read it literally:
   - What host is in the URL? If it's not `<your-tenant>.ciamlogin.com`, your authority is misconfigured — stop debugging anything else and fix that first.
   - What redirect URI is in the URL? Compare it character-for-character against what's registered on the app. A trailing slash, an `http` vs `https` mismatch, or a wrong port in local dev will all produce a mismatch that looks, from inside your app, like the flow silently died.
   - What grant-shaped request is being made (response_type, grant_type in the token request)? If you're attempting something the matrix above marks unsupported, that's your answer — the platform is not going to start supporting it because your code asks nicely.

Only after ruling out all three of these should you suspect your own application code — token storage, event handling, React re-render timing, and so on. In practice, wrong authority host, unregistered redirect URI, and attempting an unsupported grant account for the overwhelming majority of "auth doesn't work" reports at this stage of building a client, and all three are visible directly in the request URL without a debugger.

```mermaid
flowchart TD
    Fail["Login/redirect isn't working"] --> Q1{"Open the actual request URL.<br/>What host is it hitting?"}
    Q1 -->|"login.microsoftonline.com<br/>or b2clogin.com"| WrongHost["Wrong authority host.<br/>Fix MSAL authority config<br/>to tenant.ciamlogin.com"]
    Q1 -->|"tenant.ciamlogin.com, correct"| Q2{"Compare redirect_uri in the<br/>request, exact string, against<br/>the app registration"}
    Q2 -->|"Mismatch<br/>(trailing slash, http/https, port)"| WrongRedirect["Unregistered redirect URI.<br/>Add the exact string to the<br/>app registration"]
    Q2 -->|"Matches exactly"| Q3{"What grant is being<br/>requested?"}
    Q3 -->|"ROPC, or any grant<br/>not in the support matrix"| WrongGrant["Unsupported grant.<br/>Switch to a supported grant<br/>or native authentication"]
    Q3 -->|"Supported grant,<br/>correctly formed"| AppCode["Now, and only now,<br/>suspect your own app code:<br/>token storage, event handlers,<br/>render timing"]
```

---

## Produce the artifact

This is the spec you hand a teammate (or your future self) when wiring a new client. Fill in the tenant- and app-specific values.

```
CLIENT WIRING SPEC
===================

CLIENT TYPE
  [ ] SPA           [ ] Web (server-rendered)     [ ] Mobile/desktop native
  [ ] Daemon/service [ ] Device (no browser)       [ ] API-to-API (OBO)

MSAL PACKAGE
  Library    : @azure/msal-browser | @azure/msal-react | platform-specific MSAL
  Major line : v5.x  (do not pin an exact patch in docs; let the lockfile hold it)

AUTHORITY
  Host       : <tenant-name>.ciamlogin.com
  Full authority string : https://<tenant-name>.ciamlogin.com/<tenant-identifier>
  Verified against tenant, NOT copied from a login.microsoftonline.com
  or b2clogin.com example : [ ]

APP REGISTRATION
  client_id        : <app client id>
  Account type      : Accounts in this organizational directory only (forced)
  Platform configured : SPA | Web | Public client (mobile/desktop)
  App version (for client credentials only) : v2.0 confirmed [ ]

GRANT SELECTED
  Grant           : ________________________
  Justification   : matches client-type mapping table, not copied from
                     an old B2C or workforce-tenant project
  ROPC considered and rejected because unsupported : [ ] n/a  [ ] yes

REDIRECT URIS  (exact strings, one per environment/platform)
  Dev      : ________________________
  Staging  : ________________________
  Prod     : ________________________
  (up to 100 total per app registration)

SIGN-OUT URL  (exactly one per app)
  URL : ________________________
  If multiple post-logout destinations are needed, note the in-app
  routing logic that handles it downstream of this single URL.

DEBUGGING CHECKLIST (read the request URL first)
  [ ] Authorization request host is tenant.ciamlogin.com
  [ ] redirect_uri in the request matches an app-registration entry
      character-for-character
  [ ] Grant/response_type requested is on the supported list
  [ ] Only after the above three are confirmed clean, debug app code
```

---

## Pitfalls

**Pitfall 1: Copying an authority string from a B2C or workforce-tenant example**
The tell: the authorization request in your network tab is hitting `login.microsoftonline.com` or `<tenant>.b2clogin.com` instead of `<tenant>.ciamlogin.com`.
Fix: External tenants use one, single, dedicated host. Grep your MSAL configuration for any hardcoded authority string and replace it with your tenant's `ciamlogin.com` value. Do this before touching anything else in the flow — nothing downstream will behave correctly against the wrong front desk.

**Pitfall 2: Reaching for ROPC because a mobile team wants a custom login screen**
The tell: a design doc or a ticket describes the mobile app collecting username and password in its own UI and posting them directly to the token endpoint.
Fix: ROPC is not offered in external tenants — this isn't a temporary gap, it's a deliberate omission carried forward as a security posture. Redirect the design to native authentication, which delivers the same "no browser hand-off, fully custom UI" outcome through a supported mechanism instead.

**Pitfall 3: Assuming client credentials will work against any app registration**
The tell: a daemon's client-credentials token request fails with an error that doesn't obviously say "wrong grant," and the app registration was created a while ago or via older tooling.
Fix: Confirm the app registration is a v2.0 application before debugging anything else about the request. Client credentials is only supported against v2.0 applications in external tenants.

**Pitfall 4: Registering a redirect URI with a trailing slash mismatch**
The tell: the login redirect appears to complete (you can see the browser land back on your app in dev tools) but MSAL never resolves the pending flow, or you get a generic "redirect URI mismatch" error from the identity provider before the redirect even happens.
Fix: Redirect URI matching is exact-string, not prefix-based. Compare the `redirect_uri` parameter in the actual outgoing authorization request against the app registration's list, character for character, including trailing slashes and the `http`/`https` scheme.

**Pitfall 5: Trying to register a second sign-out URL for a second front-end**
The tell: an app serves two distinct user-facing surfaces (say, a marketing shell and an authenticated app) and a ticket asks for each to redirect to its own page after sign-out.
Fix: An app registration supports exactly one sign-out URL. Route both surfaces through that single URL and let your own application logic decide the final destination from there — don't spend time hunting for a second sign-out-URL field, it does not exist.

**Pitfall 6: Debugging application code before reading the request URL**
The tell: hours spent stepping through React re-renders, token-cache logic, or event handlers when the login flow "just doesn't work," before ever opening the network tab to see what was actually sent to the identity provider.
Fix: Make reading the literal authorization request URL — host, redirect_uri, grant/response_type — the very first triage step, every time. The overwhelming majority of early client-wiring failures are one of the three things in that URL, not a bug in your application's own code.

**Pitfall 7: Pinning an exact MSAL patch version in internal docs or onboarding guides**
The tell: a wiki page or README that says "we use `@azure/msal-browser` 5.x.y" with a specific patch pinned as though it were meaningful guidance.
Fix: Reference the major line (v5.x) in guidance documents and let the actual dependency lockfile be the source of truth for the exact installed patch. Patch versions ship frequently enough that a hardcoded number in a doc goes stale fast and misleads whoever reads it next.

---

## Terms used

- **MSAL (Microsoft Authentication Library)** — the client SDK family for talking to Microsoft's identity platform (workforce tenants, external tenants, and B2C). It packages authorization-code + PKCE construction, redirect/popup handling, and token caching so application code doesn't implement the protocol by hand. Available per-platform: `@azure/msal-browser`/`@azure/msal-react` for JS, plus native SDKs for Android, iOS/macOS, .NET, Python, and others.

- **Authority** — the base URL an MSAL client is configured against for authorization and token requests. For external tenants this is always built on the `ciamlogin.com` host; it is never `login.microsoftonline.com` or a `b2clogin.com` host.

- **Grant** — a defined OAuth2 exchange shape (authorization code, client credentials, device code, etc.) suited to a particular kind of client. The web-auth guide teaches the mechanics of each grant; this lesson teaches which ones an external tenant actually honors.

- **ROPC (Resource Owner Password Credentials)** — the grant where a client collects a username/password directly and exchanges them for a token without a browser redirect. Not supported in external tenants, a deliberate break from Azure AD B2C. The documented alternative for mobile teams is native authentication.

- **Client credentials grant** — the grant a backend service uses to obtain a token on its own behalf, with no user present. Supported in external tenants only against **v2.0 applications**.

- **Redirect URI** — the pre-registered URL the identity provider is allowed to send an authorization code (or tokens, for implicit-style flows) back to. Matching is exact-string, not prefix-based. Up to 100 may be registered per app.

- **Sign-out URL** — the single URL an app can register for the identity provider to redirect to after a front-channel sign-out completes. Exactly one per app registration; multiple post-logout destinations must be handled by application routing downstream of that one URL.

- **Native authentication** — an external-tenant-only mechanism giving fully custom in-app sign-in UI (no browser redirect) via dedicated MSAL SDK support and a native REST API, covered in depth in the extensibility lesson. It is the supported path for the "custom in-app credential collection" use case that ROPC would otherwise have served.

- **App registration platform type** — the configuration on an app registration describing what kind of client it is (SPA, Web, public client for mobile/desktop). It constrains which grants and redirect-URI shapes are valid for that specific app, independent of what the tenant supports in general.

---

## Going deeper

**Read:**
- The `web-auth` guide's [OAuth2 roles and grants lesson](../../web-auth/lessons/L06-oauth2-roles-and-grants.md) for what each grant in the matrix above actually does mechanically, and its [PKCE and OIDC lesson](../../web-auth/lessons/L07-pkce-and-oidc.md) for the full authorization-code + PKCE + `id_token` validation walkthrough this lesson deliberately did not repeat.
- [L02 — The External Tenant and the App Registration](./L02-external-tenant-and-app-registration.md) for how the `ciamlogin.com` authority and the forced single-tenant account type were established in the first place, and why the API-permission surface is restricted the way it is.
- [L05 — Tokens and API-Side Validation](./L05-tokens-and-api-validation.md) for what happens on the receiving end once your client has a token — pointing an API's validator at the ciamlogin discovery document instead of a hardcoded issuer string.

**Practice:**
- Take an existing MSAL configuration (yours, a tutorial's, or a scaffold) and audit it line by line against this lesson: is the authority actually `ciamlogin.com`, is every redirect URI registered as an exact string, and does the configured grant match the client-type mapping table.
- Deliberately misconfigure a test app's redirect URI by one character (add a trailing slash) and watch what the failure actually looks like in the network tab and in MSAL's own error surface. Recognizing this failure signature on sight is the whole point of the triage workflow.
- Deliberately attempt a client-credentials call against an app registration you know isn't v2.0, and note what the error looks like, so you recognize it instantly instead of re-deriving the diagnosis from scratch next time.

**Bridge to L05:**
Wiring the client gets you tokens in hand. The next lesson picks up on the other side of that boundary: what an API does when a request arrives carrying one of those tokens — how to validate it without hardcoding assumptions about the issuer string, and the specific failure mode ("signature key was not found") that shows up when a validator is still pointed at the workforce discovery document instead of the ciamlogin one.
