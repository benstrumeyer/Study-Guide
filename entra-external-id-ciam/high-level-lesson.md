# Microsoft Entra External ID & CIAM

> A standalone mini-course on Microsoft's customer-identity platform: what it is, how it differs from workforce identity and from its predecessor Azure AD B2C, how to wire a client and validate tokens, and how to reason about its limits.

**Tier:** Reference / applied
**Lesson handle:** entra-external-id-ciam/high-level-lesson

---

## Part 1 — Two Products, One Platform: Workforce vs External Identity

### Intuition

Think of a large office building with two separate entrances. One entrance is for employees — badge readers, HR-managed accounts, a security desk that already knows everyone's name because IT typed it in. The other entrance is for the public — a lobby designed for millions of strangers to walk in, register themselves, prove who they are with a driver's license or a passkey, and get a visitor badge that lets them use exactly the services they signed up for.

Both entrances lead into the same building — the same underlying Microsoft Entra platform, the same directory technology, largely the same protocols (OpenID Connect, OAuth 2.0). But the lobby experience, the badge-issuing rules, and even which doors are unlocked once you're inside are configured completely differently depending on which entrance you walked through. That configuration choice is made once, at the front door, when the building (tenant) is built. You don't retrofit an employee lobby into a public one.

### What's actually happening

Microsoft Entra External ID is the current name for Microsoft's customer identity and access management (CIAM) product. It reached General Availability on May 15, 2024, after a public preview that began in May 2023. It is the modern replacement for Azure AD B2C when you're building a new customer-facing identity system today.

"External ID" is not itself a single product mode — it's an umbrella term covering two genuinely different scenarios, and the thing that distinguishes them is **tenant configuration**, decided at tenant-creation time, not a runtime toggle you flip later:

- **Workforce tenant** — this is the traditional Entra ID tenant used for employees and internal applications. When a workforce tenant needs to let external partners, vendors, or contractors in, it uses **B2B collaboration** — guest accounts layered onto the same employee directory.
- **External tenant** — a tenant created specifically and exclusively for CIAM scenarios: publishing applications to consumers or business customers who are not part of your organization. This is the tenant type this guide is mostly about, because it's the one that replaces Azure AD B2C.

Why does this distinction matter so much? Because almost every fact in this guide — which authentication methods are available, which grants work, what Conditional Access can do, whether Identity Protection exists, how attributes work — depends on *which* of these two tenant types you're standing in. A feature can be fully supported in a workforce tenant and simply not exist in an external tenant, or vice versa (native authentication, covered in Part 8, is external-tenant-only). Treating "Entra External ID" as one feature list is the single most common source of confusion — it's actually two feature lists that happen to share a brand name and a lot of underlying plumbing.

```mermaid
flowchart TD
    Start(["Building a new tenant"]) --> Q1{"Who are the accounts for?"}
    Q1 -->|"Employees, internal apps"| WF["Workforce tenant"]
    Q1 -->|"Consumers or business customers,<br/>outside your org"| EXT["External tenant"]

    WF --> WF1["Guests via B2B collaboration"]
    WF --> WF2["Full Conditional Access,<br/>Identity Protection, ID Governance"]
    WF --> WF3["Only TokenIssuanceStart<br/>custom auth extension"]

    EXT --> EXT1["User flows, not XML custom policies"]
    EXT --> EXT2["Trimmed Conditional Access,<br/>no Identity Protection"]
    EXT --> EXT3["4 custom auth extension events<br/>+ native authentication"]

    classDef wf fill:#e0f2fe,stroke:#0369a1
    classDef ext fill:#fef3c7,stroke:#b45309
    class WF,WF1,WF2,WF3 wf
    class EXT,EXT1,EXT2,EXT3 ext
```

### The workflow (copy this)

When you're deciding which tenant type a new project needs, ask in this order:

1. **Who logs in?** If the answer is "our employees, plus maybe some external partners who need access to internal tools," that's workforce + B2B. If the answer is "the public, or our business customers," that's an external tenant.
2. **Do you need XML custom policies / Identity Experience Framework?** If yes, you are not going to get that in an external tenant — that architecture doesn't exist there at all (see Part 3). That's a hard constraint, not a preference.
3. **Do you need Conditional Access features like sign-in risk, user risk, or positive group targeting?** Those live only in workforce tenants with Identity Protection. External tenants have a deliberately trimmed Conditional Access surface.
4. **Do you need native, fully custom in-app sign-in UI on mobile or SPA, without a browser redirect?** That's native authentication, and it's external-tenant-only.

Once you know the tenant type, everything downstream — app registration options, available grants, attribute model, extensibility model — follows from that choice.

### Produce the artifact

Nothing to build yet in Part 1 — this is the map, not the territory. The artifact you should have in your head by the end of this section is a two-column mental table: "workforce tenant can do X" vs "external tenant can do Y," which the rest of this guide fills in column by column.

### Pitfalls

- Assuming External ID is "B2C but renamed." It shares lineage and some concepts, but the external tenant has a materially different architecture (no IEF), a different endpoint host, a different grant matrix, and a different Conditional Access surface. Treat it as a related but distinct product.
- Assuming you can convert a workforce tenant into an external tenant later, or vice versa. The tenant type is set at creation and the feature surfaces diverge too much to bolt one onto the other after the fact — plan the tenant type up front.
- Reading a feature in Microsoft's docs and not checking which tenant type the page is scoped to. Many docs pages explicitly say "in external tenants" or "in workforce tenants" — that qualifier is not filler, it's the whole point.

### Terms used

- **CIAM** — Customer Identity and Access Management; identity systems built for external end users (consumers or business customers) rather than employees.
- **Workforce tenant** — an Entra tenant configured for employees and internal apps, with guest access handled through B2B collaboration.
- **External tenant** — an Entra tenant configured exclusively for CIAM: publishing apps to consumers or business customers.
- **B2B collaboration** — the workforce-tenant mechanism for inviting external users in as guest accounts within the same directory.
- **General Availability (GA)** — Microsoft's designation that a product has exited preview and is fully supported for production use; External ID reached GA May 15, 2024.

### Going deeper

Continue to [Part 2](#part-2--the-external-tenant-and-the-app-registration) for how an external tenant and its app registrations are actually structured, or jump to [Part 10](#part-10--coexistence-migration-and-the-platform-call) if you're deciding whether to build new on External ID or keep an existing Azure AD B2C system running.

---

## Part 2 — The External Tenant and the App Registration

### Intuition

An external tenant is like a standalone retail storefront your company opens specifically to serve the public — separate books, separate staff badges, separate rules about who's allowed behind the counter — even though it's owned by the same parent company as the corporate headquarters (your workforce tenant). Inside that storefront, every "till" (application) you register has to follow the storefront's rules, not headquarters' rules. You can't register a till that also serves headquarters transactions — this storefront model is retail-only.

### What's actually happening

Once you've decided you need an external tenant (Part 1), two structural facts define how you build inside it.

**First, app registrations in external tenants are constrained.** Every app registration must use the account type "Accounts in this organizational directory only (single tenant)." There is no multi-tenant option and no personal Microsoft account option inside an external tenant app registration — those are simply not available choices. Supported platform types are public client (mobile/desktop), Web, SPA, plus native authentication configurations for mobile and SPA apps.

**Second, API permissions are restricted.** An app registered in an external tenant can only request Microsoft Graph's `offline_access`, `openid`, and `User.Read` scopes, plus delegated permissions you've defined yourself under "My APIs" (your own registered API's exposed scopes). You cannot go add arbitrary Microsoft Graph scopes — like broad directory read or mail scopes — to a customer-facing app the way you might in a workforce tenant. And only an administrator can consent to permissions on behalf of the organization; there's no end-user "keep clicking accept" pattern for expanding what an app can touch. This is a deliberate narrowing: external tenants assume the app is customer-facing, so the blast radius of what it can request is kept small by design.

**Third, only one Entra role is relevant for managing these apps**: Cloud Application Administrator is the role documented for managing applications in external tenants.

Put together, an external tenant app registration is a much smaller, more constrained object than a workforce app registration. You're not going to accidentally grant it `Directory.ReadWrite.All` — that's not on the menu.

```mermaid
flowchart TD
    A["Register an app in an external tenant"] --> B["Account type:<br/>single-tenant only<br/>(forced, no other choice)"]
    A --> C["Platform: public client,<br/>Web, SPA, or native auth"]
    A --> D["API permissions available:<br/>offline_access, openid, User.Read,<br/>+ your own My APIs scopes"]
    A --> E["Managed via<br/>Cloud Application Administrator role"]

    D --> F{"Need broader Graph scopes<br/>like Directory.Read.All?"}
    F -->|"Not available here"| G["Wrong tenant type —<br/>that's a workforce-tenant pattern"]
```

### The workflow (copy this)

When registering a new customer-facing application in an external tenant:

1. Create the app registration; confirm the account type defaults (and is locked) to single-tenant-only.
2. Pick the correct platform type for the client you're building — Web for a server-rendered app using auth code flow, SPA for a browser JS app using auth code + PKCE, public client for a mobile/desktop app, or the native-authentication platform config if you're doing fully in-app sign-in UI (Part 8).
3. Under API permissions, add only what you actually need — `openid` and `User.Read` typically get you what a login flow needs; add `offline_access` if you need refresh tokens; add your own API's exposed scopes if the app calls your backend.
4. Get an administrator to grant consent for those permissions at the org level — don't design a flow that expects a first-time consent prompt from a random customer for elevated Graph scopes, because those scopes aren't grantable to begin with.
5. Confirm redirect URIs, and remember the sign-out URL limit: exactly one sign-out URL per app (Part 9 covers the full limits table).

### Produce the artifact

By the end of registering an app, you should have: an App ID (client ID), a confirmed single-tenant account type, a platform configuration matching your client type, and a permissions list that contains only `openid`/`User.Read`/`offline_access` and your own API scopes — nothing broader. That short, auditable permissions list is itself a useful artifact — it's evidence the app can't do more than it should.

### Pitfalls

- Trying to register a multi-tenant or "personal Microsoft accounts" app inside an external tenant. It's not offered — if you need that, you're describing a workforce-tenant, consumer-Microsoft-account scenario, which is a different product shape entirely.
- Requesting Graph scopes beyond `offline_access`/`openid`/`User.Read` for a customer app and being surprised when the option isn't there or consent fails. The restriction is intentional, not a bug.
- Forgetting that only Cloud Application Administrator (not some broader admin role you're used to from workforce contexts) is the documented role for this job.

### Terms used

- **App registration** — the Entra object representing a client application, holding its client ID, redirect URIs, platform config, and permission requests.
- **Single-tenant account type** — an app registration restricted to accounts in one specific tenant; the only option inside external tenants.
- **My APIs** — the section of app registration where you expose your own backend's scopes so client apps can request delegated access to your API.
- **Admin consent** — an administrator approving, on behalf of the whole organization, that an app may use a given permission — required for permissions beyond the basic set.

### Going deeper

Continue to [Part 3](#part-3--user-flows-sign-up-and-sign-in-you-configure-not-code) for how sign-up and sign-in actually get built without writing an orchestration engine, or see [Part 9](#part-9--scale-limits-cost-and-operating-the-tenant) for the full numeric limits on apps, scopes, and redirect URIs.

---

## Part 3 — User Flows: Sign-Up and Sign-In You Configure, Not Code

### Intuition

Picture two ways to build a hotel check-in desk. The old way (Azure AD B2C's custom policies) hands you a box of electrical parts, wiring diagrams, and a soldering iron — you wire together every step of the check-in process yourself: ask for ID, verify it, ask for payment, issue the key card, log the stay. Enormously flexible, but you're now responsible for maintaining that wiring for years, and a lot of hotels ended up building near-identical wiring from scratch because there was no simpler option.

The new way (external tenant user flows) hands you a well-designed hotel check-in kiosk with a configuration screen: turn on "ask for ID," turn on "collect loyalty number," pick which payment methods to accept. You don't wire anything — you configure a small number of well-tested switches. It's less flexible than the soldering iron, but it's also not something you can set on fire by wiring it wrong, and Microsoft maintains the kiosk's internals for you.

### What's actually happening

This is the single biggest architectural discontinuity between Azure AD B2C and Entra External ID external tenants: **the Identity Experience Framework (IEF) and its XML custom policies do not exist in external tenants.** No `TrustFrameworkBase.xml`, no orchestration steps defined in XML, no custom claims-transformation DSL, none of it. If you've worked with B2C's custom policies, that entire mental model and skill set does not transfer directly.

In its place, external tenants offer **user flows** — configuration-driven, wizard-style setup for sign-up and sign-in. You pick identity providers, pick which attributes to collect, pick which authentication methods are allowed, and Microsoft's hosted flow handles the actual UI and orchestration. Where you need behavior beyond what the configuration surface offers, the extensibility point is **custom authentication extensions** — REST API callbacks fired at specific, named moments in the flow, covered fully in Part 8. This is a fundamentally different extensibility philosophy: instead of "define the whole flow yourself," it's "the flow is fixed and well-tested, but you can hook a few named moments in it."

Microsoft explicitly acknowledges this gap for anyone migrating off B2C. They ship a **Migration Policy Analyzer** — read-only, free, runs against custom-policies specifically (not needed for user flows, since those map over directly) — that scans your B2C tenant's Identity Experience Framework and classifies each feature it finds into one of four buckets: **Available**, **Custom Development Required**, **Not Currently Supported**, or **Architecture Incompatible**. It requires B2C IEF Policy Administrator or Global Administrator rights to run, works on one tenant per run, and outputs in English only.

That analyzer's four-bucket output is the honest way to think about any B2C-to-External-ID migration: some things map cleanly, some things need you to write a custom authentication extension to replicate, some things aren't supported yet at all, and some things are architecturally impossible because the IEF concept they depended on simply isn't there anymore.

A few concrete features are documented as having no External ID equivalent yet: QR code authentication, WS-Federation, SAML artifact binding, inbound SAML encryption, and CAPTCHA on sign-in. On the other hand, passkeys (FIDO2) are available for sign-in and MFA in external tenants — don't assume passkeys are missing just because they're newer than the rest of the list.

```mermaid
flowchart LR
    subgraph B2C["Azure AD B2C"]
        direction TB
        B1["Identity Experience Framework"]
        B2["XML custom policies<br/>TrustFrameworkBase.xml"]
        B3["Orchestration steps you write"]
        B1 --> B2 --> B3
    end

    subgraph EXT["External tenant"]
        direction TB
        E1["User flows<br/>(config wizard)"]
        E2["Custom authentication extensions<br/>(REST callbacks at named events)"]
        E1 -.->|"hook a specific moment"| E2
    end

    B2 -.->|"does NOT carry over"| E1
    MPA["Migration Policy Analyzer"] -->|"classifies each custom-policy feature"| Classes["Available / Custom Dev Required /<br/>Not Supported / Architecture Incompatible"]
    B2 --> MPA
```

### The workflow (copy this)

Building sign-up/sign-in for a new external-tenant app:

1. Create a user flow, choosing sign-up and sign-in together (the common pattern) or sign-in only if you're managing account creation elsewhere.
2. Select identity providers to offer — local email/password or email OTP at minimum, plus any federated providers you've configured (Part 7).
3. Select which attributes to collect at sign-up (Part 6) and mark required vs optional.
4. Associate the user flow with the specific app registration(s) that should use it.
5. If you need behavior the wizard doesn't expose — custom validation, blocking sign-up based on an external check, enriching the token with data from your own system — implement a custom authentication extension hooked to the relevant event (`OnAttributeCollectionStart`, `OnAttributeCollectionSubmit`, `OnOtpSend`, or `TokenIssuanceStart`) rather than looking for an XML policy escape hatch, because there isn't one.
6. If you're migrating an existing B2C custom-policy tenant, run the Migration Policy Analyzer first and use its four-bucket classification to scope the actual migration work before writing anything.

### Produce the artifact

The artifact here is the user flow itself plus, if needed, one or more custom authentication extension registrations. Document which named event each extension hooks and why — that mapping (event → business rule it enforces) is what a future engineer needs to understand your customization without re-deriving it from the extension's code.

### Pitfalls

- Going looking for `TrustFrameworkBase.xml` or an orchestration-step editor in an external tenant. It's not hidden somewhere — it genuinely doesn't exist in this tenant type.
- Assuming every B2C custom policy feature has a 1:1 user-flow equivalent. Some do; some require a custom authentication extension to replicate; a few have no equivalent at all (see the "no equivalent" list above). Run the Migration Policy Analyzer rather than guessing.
- Treating the Migration Policy Analyzer as something you run against user flows — it's scoped to custom policies specifically, because user flows already map over directly and don't need analysis.
- Assuming CAPTCHA, QR-code sign-in, or WS-Federation are just "somewhere else in the settings." They're documented as not currently available.

### Terms used

- **Identity Experience Framework (IEF)** — B2C's XML-policy-based orchestration engine; does not exist in external tenants.
- **Custom policy** — an XML document defining a B2C identity flow's steps, claims, and transformations.
- **User flow** — the configuration-driven sign-up/sign-in setup mechanism in external tenants (and also available, in a more limited form, in workforce tenants for B2B scenarios).
- **Custom authentication extension** — a REST API callback fired at a specific named event during an external-tenant auth flow; the primary extensibility mechanism (Part 8).
- **Migration Policy Analyzer** — Microsoft's read-only tool for classifying B2C custom-policy features by External ID migration difficulty.

### Going deeper

Continue to [Part 4](#part-4--wiring-a-client-msal-redirect-flows-and-the-grant-matrix) to wire an actual client against a user flow, or jump to [Part 8](#part-8--extensibility-custom-authentication-extensions-and-native-auth) for the full detail on custom authentication extension limits and events.

---

## Part 4 — Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix

### Intuition

Imagine every OAuth grant type as a different kind of ticket-checking mechanism at a venue. Some venues hand you a physical ticket you scan at the door once (authorization code) — and the modern, safer version staples a torn receipt stub to it that only you could have generated (PKCE), so a stolen ticket alone isn't enough. Some venues let staff walk in with a badge that never expires until revoked (client credentials, machine-to-machine). One old mechanism — handing your username and password directly to the door scanner (Resource Owner Password Credentials, ROPC) — this venue flatly refuses to support, because it trains customers to type passwords into things that aren't the actual front door, and that's a habit worth breaking, not encoding into the building's official design.

### What's actually happening

External tenants have a defined, documented grant-support matrix, and it differs from workforce in one especially important way. Confirmed support in external tenants:

- OpenID Connect — supported
- Authorization code flow — supported
- Authorization code + PKCE — supported (this is the recommended flow for browser and mobile clients)
- Device authorization grant — supported
- On-behalf-of flow — supported
- Implicit grant — supported (legacy; auth code + PKCE is the modern recommendation)
- Client credentials — supported, but **only for v2.0 applications**
- **Resource Owner Password Credentials (ROPC) — not supported.** Microsoft's documentation directs mobile apps toward native authentication (Part 8) instead of ROPC.

The ROPC gap is a real, meaningful difference from Azure AD B2C, and it's also arguably a feature: ROPC (collecting the raw password in your own app and forwarding it) is broadly discouraged across the identity industry because it defeats the purpose of federated auth — the app becomes a place users are trained to type credentials, and you lose phishing resistance, MFA prompts, and consent screens. If your migration plan assumed ROPC would carry over, it won't; the documented path forward is native authentication for mobile apps that want an in-app-feeling sign-in without a browser redirect.

**Endpoint difference.** For apps in external tenants, the authority host is always `<tenant-name>.ciamlogin.com` — never `login.microsoftonline.com` (the workforce default) and never `<tenant>.b2clogin.com` (the B2C-specific host). Docs are explicit that this is a hard rule, not a preference, phrased as "always use the following format" for apps in external tenants. The SSO session cookie itself is set on that `ciamlogin.com` host (or on a custom URL domain if you've configured one) — and Microsoft warns that if your app mixes URL domains, single sign-on breaks, because the browser is tracking session state per-host.

**Client library.** MSAL (Microsoft Authentication Library) is the supported client SDK family across platforms. As of August 2026, MSAL.js — covering `@azure/msal-browser` and `@azure/msal-react` — is on its v5.x major line. MSAL.js v1 (the `msal` package) is legacy, with Microsoft's own migration guide pointing off it; anything referencing MSAL.js v3 in a blog post is describing a now-historical version. Don't pin to a specific patch version from memory — check the current one when you're actually implementing, because exact patch numbers move fast and are not something to assert from a static guide.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Client app (SPA/mobile)
    participant Host as tenant-name.ciamlogin.com
    participant API as Your API

    U->>App: Clicks sign in
    App->>Host: Redirect, authorization code + PKCE request
    Host->>U: Hosted sign-in UI (user flow)
    U->>Host: Completes sign-in
    Host->>App: Redirect back with authorization code
    App->>Host: Exchange code + PKCE verifier for tokens
    Host->>App: ID token, access token, refresh token
    App->>API: Call API with access token, Authorization header
    API->>API: Validate token against ciamlogin discovery doc
    API->>App: Response
```

### The workflow (copy this)

Wiring a browser-based (SPA) or mobile client:

1. Configure MSAL with the authority set to `https://<tenant-name>.ciamlogin.com/<tenant-id>` (or your custom URL domain, consistently — pick one and don't mix).
2. Use authorization code + PKCE — this is the recommended, modern flow for both SPA and mobile/public clients. Don't reach for implicit grant unless you have a specific legacy reason.
3. Register the redirect URI(s) your MSAL config uses in the app registration (Part 2), remembering the redirect URI count limit (Part 9).
4. If the app calls your own backend API, request your API's exposed scope (from "My APIs") alongside `openid`/`offline_access` so MSAL acquires an access token your API can validate.
5. If a machine-to-machine scenario needs no user present, use client credentials — but confirm the app registration is a v2.0 application, since client credentials support is scoped to that.
6. Do not implement ROPC. If the goal was "avoid a browser redirect for a more native feel," evaluate native authentication (Part 8) instead.

### Produce the artifact

The artifact is a working MSAL client configuration: authority URL, client ID, redirect URI(s), and requested scopes, plus a short note on which grant you chose and why (almost always: auth code + PKCE, for the reasons above). That note matters later — someone reading this in a year should not have to rediscover that ROPC isn't an option.

### Pitfalls

- Pointing MSAL at `login.microsoftonline.com` out of habit from workforce-tenant work. External tenant apps must use the `ciamlogin.com` host.
- Reaching for ROPC because it's what an older tutorial or a B2C-era project used. It's not supported in external tenants at all.
- Mixing a custom URL domain and the default `ciamlogin.com` host across different parts of the same app's flow — Microsoft's docs specifically warn this breaks SSO because the session cookie is host-scoped.
- Using client credentials from a v1.0-style app registration and being confused when it doesn't work — that grant is scoped to v2.0 applications in external tenants.
- Citing an exact MSAL.js patch version as if it were a stable fact. State the major line (v5.x) and check current numbers when actually implementing.

### Terms used

- **PKCE (Proof Key for Code Exchange)** — an extension to authorization code flow that binds the code exchange to a secret only the requesting client holds, preventing interception attacks; the modern default for public clients.
- **ROPC (Resource Owner Password Credentials)** — a grant where the client collects the user's password directly and forwards it; not supported in external tenants.
- **Client credentials grant** — a grant for machine-to-machine auth with no user present, using the app's own identity.
- **MSAL** — Microsoft Authentication Library, the supported client SDK family for acquiring tokens against Entra.
- **Authority** — the base URL an MSAL client is configured to trust and request tokens from; must be the `ciamlogin.com` host for external tenants.

### Going deeper

Continue to [Part 5](#part-5--tokens-and-api-side-validation) for what happens once your API receives that access token, or see [Part 9](#part-9--scale-limits-cost-and-operations) for redirect URI and scope count limits.

---

## Part 5 — Tokens and API-Side Validation

### Intuition

A token is a sealed, signed envelope. Your API's job when it receives one isn't to trust the label on the outside — it's to check the wax seal against a key it fetched from a trusted source, confirm the envelope was addressed to *it specifically* (not some other recipient who happens to also trust the same postal service), and confirm the envelope hasn't expired. The single most common mistake here is checking the seal using the wrong trusted-source list — like verifying a letter's seal against the wrong post office's registry, which makes a perfectly valid letter look like a forgery.

### What's actually happening

For an external tenant, the OIDC discovery document lives at:

```
https://<tenant>.ciamlogin.com/<tenant-id>/v2.0/.well-known/openid-configuration
```

with the JSON Web Key Set (the public keys used to verify token signatures) at:

```
https://<tenant>.ciamlogin.com/<tenant-id>/discovery/v2.0/keys
```

The correct engineering instruction is: **point your token validator's metadata/authority configuration at the ciamlogin discovery document, and let it read `issuer` and `jwks_uri` from that document** — don't hand-construct or hardcode those values. This matters because a very common real-world failure mode is a validator that's still configured against `login.microsoftonline.com` (the workforce host) from a copy-pasted config — it will produce errors like "signature key was not found" or a missing/invalid `kid` (key ID), because it's checking the signature against the wrong key set entirely. The fix is almost always "point discovery at the right host," not "something is wrong with the token."

One deliberately unresolved detail worth flagging honestly: the exact literal string of the `iss` (issuer) claim — whether it's built from the tenant subdomain or the tenant GUID, and whether it has a trailing slash — is not something to hardcode from memory or from a guide like this one. Different sources present it differently, and no first-party page nailed it down cleanly enough to print as fact here. The safe, correct pattern is: **read `issuer` out of the discovery document at runtime and validate against that**, rather than typing a literal issuer string into your validator's config. Most standard OIDC/JWT validation libraries support "validate against a discovery document" natively — use that mode rather than manually specifying `issuer`.

**Token customization has strong parity with workforce tenants.** Claims mapping, claims transformation, a custom claims provider, configurable token lifetimes, and session/token revocation (revoking a user's active sign-in sessions) all work the same way in external tenants as in workforce tenants. Two documented deltas to know:

- Optional claims must be configured through the **Attributes & Claims** area of the user flow (Part 6), rather than however you might be used to configuring them in a workforce context.
- **Group claims are limited to the group object ID only** — no group names, no `sAMAccountName`-style resolved names in the token. If your API needs a human-readable group name, it has to look that up separately (subject to the group/app-role support caveats noted in Part 6).

**One rule to hold onto even where details are uncertain**: validate only tokens that were minted for your own API — never attempt to validate or introspect a Microsoft Graph access token as if it were meant for your service. Graph tokens and your API's tokens are different audiences; conflating them is a category error regardless of the finer mechanics of either.

```mermaid
sequenceDiagram
    participant App as Client app
    participant API as Your API
    participant Disc as ciamlogin discovery doc
    participant JWKS as JWKS endpoint

    App->>API: Request with Authorization Bearer token
    API->>Disc: Fetch /.well-known/openid-configuration
    Disc-->>API: Returns issuer, jwks_uri
    API->>JWKS: Fetch public signing keys
    JWKS-->>API: Keys, matched by kid
    API->>API: Verify signature, check issuer,<br/>audience, expiry
    alt Valid
        API-->>App: 200, process request
    else Invalid signature or wrong issuer
        API-->>App: 401, likely pointed at wrong host
    end
```

### The workflow (copy this)

Setting up API-side token validation for an external tenant:

1. Configure your validation library's metadata address (or "authority"/"discovery URL," depending on the library) to the ciamlogin `.well-known/openid-configuration` URL for your tenant — never `login.microsoftonline.com`.
2. Let the library fetch `issuer` and `jwks_uri` from that document rather than hardcoding either value.
3. Confirm audience validation checks against your own API's registered identifier, not a Graph resource ID.
4. If you see "signing key not found" or "kid not recognized" errors, the first thing to check is whether the validator's discovery URL still points at the workforce host from a copy-pasted config — that's the most common real-world cause.
5. If you need session/token revocation, use the documented mechanism for revoking sign-in sessions rather than trying to build your own token blocklist — this is one of the parity features that behaves the same as workforce.
6. If your API needs a readable group name rather than just an object ID, plan a separate lookup — the token itself won't carry it.

### Produce the artifact

The artifact is your API's validated token-checking configuration — discovery URL, audience check, and (if used) claims mapping for custom attributes — plus, ideally, a one-line comment or note in the config explaining *why* it points at `ciamlogin.com` rather than the more commonly-copied `login.microsoftonline.com`, since that's exactly the kind of thing someone "fixes" incorrectly later without context.

### Pitfalls

- Hardcoding a literal issuer string instead of reading it from discovery. Even setting aside the unresolved exact-format question, this is generally bad practice — discovery documents exist so you don't have to hand-maintain this.
- Leaving a validator pointed at `login.microsoftonline.com` after migrating from workforce-style code — this is the single most common real-world validation failure for this product, per Microsoft's own troubleshooting guidance patterns.
- Attempting to validate a Microsoft Graph token against your API's audience expectations, or vice versa — they're minted for different resources and neither is interchangeable with the other.
- Expecting group names in token claims and being surprised when only an object ID shows up — that's documented, expected behavior, not a bug.

### Terms used

- **Discovery document** — the `.well-known/openid-configuration` JSON document describing an OIDC provider's endpoints, issuer, and key location.
- **JWKS (JSON Web Key Set)** — the published set of public keys used to verify a token's signature.
- **`kid` (key ID)** — an identifier in a token's header pointing to which key in the JWKS was used to sign it.
- **Issuer (`iss`)** — the claim identifying who minted the token; must match what your validator expects.
- **Audience (`aud`)** — the claim identifying who the token was minted for; your API should only accept tokens whose audience is itself.
- **Session/token revocation** — invalidating a user's currently active sign-in sessions and issued tokens.

### Going deeper

Continue to [Part 6](#part-6--attributes-claims-and-what-ends-up-in-the-token) for how custom data gets into the token in the first place, or see [Part 8](#part-8--extensibility-custom-authentication-extensions-and-native-auth) for `TokenIssuanceStart`, the extension event that lets you inject additional claims at issuance time.

---

## Part 6 — Attributes, Claims, and What Ends Up in the Token

### Intuition

Think of a customer's user profile as an intake form at a clinic. The clinic has a standard form (name, email — the built-in attributes) and can also print custom fields onto it (insurance ID, referring physician — your custom attributes). What actually gets handed to the doctor in the exam room (the token's claims) is a curated subset of that form, not the whole file — and one field on the form is a signed consent checkbox (terms of use), because the clinic doesn't have a separate consent-tracking system bolted on; the checkbox *is* the mechanism.

### What's actually happening

External tenants represent custom user data as **directory extension attributes** on the user object. You define a custom attribute, then explicitly add it to the sign-up user flow so it's actually collected (defining an attribute and having a flow collect it are two separate steps). There are hard numeric limits: **up to 100 custom attributes per user**, and each attribute has a **250-character limit** as a string value.

**Terms of use has no dedicated policy feature in external tenants** the way it might in other identity products. Instead, it's implemented as a **required single-select checkbox custom attribute** placed on the sign-up page — the consent record *is* a completed attribute value, not a separate audit subsystem.

Getting a custom attribute into the issued token is a separate configuration step from collecting it: attributes collected at sign-up need to be explicitly wired through **Attributes & Claims** to actually appear as optional claims in the token (this was flagged in Part 5 as one of the two documented deltas from workforce-tenant claims configuration). Beyond that wiring step, the deeper claims machinery — claims mapping, claims transformation policies, a custom claims provider, configurable token lifetimes — works the same as it does in workforce tenants; this is a genuine area of parity, not a place External ID cuts corners.

**Groups are the one area to treat as unsettled.** Two separate facts point the same direction here: token claims for group membership are limited to the group's object ID (no name), and — more fundamentally — Microsoft's own documentation for groups and app roles in external tenants defers to a live "being phased into customer tenants" status page that describes the feature as still rolling out. The honest framing: treat group and app-role support in external tenants as **partial and still in flux**, and don't design a system that assumes full group-claims parity with workforce tenants exists today. Verify current status against Microsoft's live docs before committing to a group-based authorization design.

```mermaid
flowchart TD
    A["Define custom attribute<br/>(directory extension attribute)"] --> B["Add attribute to<br/>sign-up user flow"]
    B --> C["User completes sign-up,<br/>attribute value stored"]
    C --> D{"Need it in the token?"}
    D -->|"Yes"| E["Wire via Attributes & Claims<br/>as an optional claim"]
    D -->|"No, API-side lookup is fine"| F["Leave off the token,<br/>query it via Graph when needed"]
    E --> G["Appears as a claim<br/>in issued tokens"]

    H["Terms of use consent"] --> I["Required single-select<br/>checkbox attribute<br/>(not a separate ToU feature)"]

    classDef caution fill:#fef3c7,stroke:#b45309
    class D,F caution
```

### The workflow (copy this)

Adding a piece of custom customer data that needs to influence app behavior:

1. Define the directory extension attribute — check you're under the 100-attributes-per-user ceiling and the 250-character value limit fits your data (this is not a place to store long free text).
2. Add the attribute to the relevant sign-up user flow so it's actually collected — defining it alone does nothing.
3. Decide whether the attribute needs to be *in the token* (fast, no extra round trip, but bloats every token) or whether your API can look it up on demand (slower per-request but keeps tokens lean). If it needs to be in the token, wire it through Attributes & Claims as an optional claim.
4. If you need a consent/terms-of-use gate, implement it as a required single-select checkbox custom attribute on sign-up — there's no separate terms-of-use policy object to configure instead.
5. If your design leans on group membership for authorization, treat that as an area to verify against current documentation before committing — it's explicitly called out as partial/in-flux, not a settled feature.

### Produce the artifact

The artifact is your attribute schema: attribute names, whether each is required or optional at sign-up, whether each is wired into the token or left for on-demand lookup, and — if applicable — which attribute serves as the terms-of-use consent checkbox. Keep this as a living document; it's the thing a new engineer needs to understand what's actually being collected and why.

### Pitfalls

- Defining a custom attribute and being confused it never gets collected — it has to be separately added to the sign-up user flow.
- Assuming a collected attribute automatically shows up in the token — it needs the separate Attributes & Claims wiring step.
- Trying to store something longer than 250 characters in a custom attribute value.
- Looking for a dedicated "terms of use" policy feature the way workforce Conditional Access has one — external tenants don't have that; it's a checkbox attribute.
- Building an authorization model that assumes group claims will carry names or that group/app-role support is fully baked — both are documented as limited or in-flux; check current status rather than assuming parity with workforce tenants.

### Terms used

- **Directory extension attribute** — the mechanism for adding custom fields to a user object in Entra.
- **Optional claim** — a claim not included in a token by default, explicitly configured (via Attributes & Claims) to be added.
- **Claims transformation** — logic that derives or reshapes a claim's value before it's issued in a token.
- **Custom claims provider** — an extensibility point for sourcing claim values from outside the directory.

### Going deeper

Continue to [Part 7](#part-7--identity-providers-authentication-methods-mfa-and-conditional-access) for what actually happens at the sign-in screen your custom attributes are collected around, or revisit [Part 5](#part-5--tokens-and-api-side-validation) for how the token carrying these claims gets validated.

---

## Part 7 — Identity Providers, Authentication Methods, MFA, and Conditional Access

### Intuition

Picture the sign-in screen as the front desk of a members' club with a shorter, curated list of accepted ID than the DMV keeps. The DMV (B2C) accepted a long list of ID types built up over a decade — driver's licenses from every state, several kinds of passports, even some expired-but-grandfathered documents (the long list of social identity providers B2C supported). The new members' club (external tenant) accepts a shorter, deliberately curated list — the major forms of ID people actually carry today — and if you show up with something off that list, the club's answer isn't "no," it's "bring a notarized letter instead" (generic OIDC/SAML federation), which works but takes more setup than a pre-built connector would.

### What's actually happening

**Confirmed built-in authentication methods for external tenants**, per Microsoft's official matrix:

- **Email + password** — supported for both sign-in and sign-up.
- **Email one-time passcode (OTP)** — supported for sign-in, sign-up, password reset, and as an MFA method. This is notably versatile — it covers four different roles in the flow.
- **SMS** — supported as an **MFA method only**. It is *not* available as a primary sign-in or sign-up method.
- **Passkey (FIDO2)** — supported for sign-in and as an MFA method, but **not** for sign-up.

**Federated identity providers** available for both sign-in and sign-up: Google, Facebook, Apple, a Microsoft personal account (via OIDC), Microsoft Entra ID federation (letting another Entra tenant's users in), generic OIDC, and SAML/WS-Fed federation.

That list is meaningfully shorter than Azure AD B2C's, which is worth stating plainly because it's a common surprise for anyone migrating: B2C supports a long tail of social identity providers — Amazon, GitHub, LinkedIn, QQ, X (Twitter), WeChat, Weibo, and more — through built-in connectors. **External tenants do not have built-in connectors for that longer list.** If you need one of those specific providers, the path is generic OIDC or SAML federation, configuring it yourself against that provider's federation endpoints, rather than picking it from a pre-built dropdown.

**Self-service password reset (SSPR)** in external tenants is limited to email OTP or SMS as the reset method. (Workforce tenants allow choosing from up to two methods across a fuller method set — external tenants' reset surface is narrower by design.)

**Conditional Access** in external tenants is a real but strict subset of the workforce version:

- Assignment targeting is limited to "include all users, exclude users and groups" — there's no positive/inclusive group targeting the way workforce Conditional Access allows.
- Conditions are limited to **device platforms and locations only**. Sign-in risk and user risk conditions are not available, because those depend on Identity Protection, which does not exist in external tenants at all.
- Grant controls are limited to: block access, require MFA, require password reset.
- Session controls are limited to: sign-in frequency, and persistent browser session.
- Terms-of-use Conditional Access policies are not available (consistent with Part 6's point that ToU is instead a checkbox attribute).

Two related absences worth stating directly: **Microsoft Entra ID Protection is not available in external tenants**, and **ID Governance is not available in external tenants**. Both are workforce-tenant-only capabilities.

The **"Stay signed in?" prompt** appears by default in external tenants. If you want to change or suppress it, the mechanism is the **Persistent browser session** Conditional Access session control — not a simple tenant-wide toggle the way some workforce contexts offer.

```mermaid
flowchart TD
    subgraph Methods["Authentication methods, external tenant"]
        M1["Email + password<br/>sign-in & sign-up"]
        M2["Email OTP<br/>sign-in, sign-up,<br/>reset, MFA"]
        M3["SMS<br/>MFA only"]
        M4["Passkey/FIDO2<br/>sign-in & MFA,<br/>not sign-up"]
    end

    subgraph CA["Conditional Access, external tenant"]
        C1["Assignment: include all,<br/>exclude users/groups"]
        C2["Conditions: device platform,<br/>location only"]
        C3["No sign-in/user risk —<br/>Identity Protection absent"]
        C4["Grant: block, require MFA,<br/>require password reset"]
        C5["Session: sign-in frequency,<br/>persistent browser session"]
    end

    Methods -.->|"feeds into"| CA
```

### The workflow (copy this)

Designing the sign-in surface for a new external-tenant app:

1. Start from the confirmed built-in method list — decide whether email+password, email OTP, SMS-as-MFA, and passkey cover your requirements.
2. For social login, check whether the specific provider you want is on the built-in federated list (Google, Facebook, Apple, Microsoft personal, Microsoft Entra federation) — if it's one of B2C's longer-tail providers (GitHub, LinkedIn, X, etc.), plan for generic OIDC/SAML federation setup instead of a pre-built connector.
3. If you need MFA, remember SMS only works as a second factor, not a first — don't design a flow that offers SMS as the primary sign-in method.
4. If you need passkeys, plan for a separate sign-up method (password or OTP) since passkey isn't a sign-up method itself — users register a passkey after they already have an account.
5. Design your Conditional Access policies against the actual available surface: platform/location conditions, block/MFA/password-reset grants, sign-in-frequency/persistent-session controls. Don't plan around sign-in risk or positive group targeting — they're not there.
6. If you want to change the "stay signed in?" prompt's behavior, configure it through the Persistent browser session session control.

### Produce the artifact

The artifact is a sign-in method matrix for your app: which methods are enabled for sign-up, which for sign-in, which serve as MFA, and which federated providers are wired up (built-in vs. custom OIDC/SAML). Pair it with your Conditional Access policy list, scoped honestly to what's actually available in an external tenant.

### Pitfalls

- Trying to offer SMS as a primary sign-in method — it's MFA-only in external tenants.
- Trying to offer passkey as a sign-up method — it's sign-in/MFA only; users need an existing account first.
- Assuming a B2C-era social provider (GitHub, LinkedIn, X, etc.) has a built-in connector in external tenants — it doesn't; that requires generic OIDC/SAML setup.
- Designing Conditional Access policies around sign-in risk, user risk, or positive group inclusion — none of those exist in external tenants, because Identity Protection isn't available there.
- Looking for a tenant-wide toggle to suppress "stay signed in?" — the actual mechanism is the Persistent browser session Conditional Access control.

### Terms used

- **MFA (multi-factor authentication)** — requiring a second proof of identity beyond the primary sign-in method.
- **Federated identity provider** — an external identity system (Google, a SAML IdP, etc.) that a tenant trusts to authenticate users, rather than managing the credential itself.
- **SSPR (self-service password reset)** — letting users reset their own password without administrator involvement.
- **Conditional Access** — policy engine that grants, blocks, or adds requirements to access based on conditions like device, location, or risk.
- **Identity Protection** — Entra's risk-detection system (sign-in risk, user risk); not available in external tenants.

### Going deeper

Continue to [Part 8](#part-8--extensibility-custom-authentication-extensions-and-native-auth) for how to hook custom logic into these flows, or revisit [Part 3](#part-3--user-flows-sign-up-and-sign-in-you-configure-not-code) for how these methods get assembled into an actual user flow.

---

## Part 8 — Extensibility: Custom Authentication Extensions and Native Auth

### Intuition

A custom authentication extension is like a brief, tightly-timed phone call the venue's front desk makes to your office at a few specific, predetermined moments during check-in — "someone's collecting their attributes now, any objection?" — and if your office doesn't pick up fast enough (2 seconds), or tries to have a long conversation, the front desk moves on without you rather than leaving the whole line waiting. It's powerful, but it's a narrow, rate-limited hook, not an open invitation to rebuild the front desk's whole process.

Native authentication is a different kind of extensibility: instead of the front desk handling check-in and you occasionally getting a phone call, native auth lets *your own app* run the entire check-in conversation in its own UI — like a hotel giving a corporate client a private check-in kiosk they brand and run themselves, while the hotel's back-end systems still actually verify identity and issue the room key. The trade-off: that private kiosk doesn't automatically recognize a guest who already checked in at a *different* hotel property using the shared system — cross-property recognition (SSO across apps via the system browser) is the thing you give up by going private.

### What's actually happening

**Custom authentication extensions** are REST API event listeners invoked at specific moments during authentication. The confirmed events available in **external tenants** are: `TokenIssuanceStart`, `OnAttributeCollectionStart`, `OnAttributeCollectionSubmit`, and `OnOtpSend`. Of these four, **only `TokenIssuanceStart` is available in workforce tenants** — the other three (`OnAttributeCollectionStart`, `OnAttributeCollectionSubmit`, `OnOtpSend`) are external-tenant-only, which makes sense given they're tied to the sign-up/attribute-collection experience that's central to CIAM scenarios and largely absent from workforce flows.

The hard limits on these extensions are load-bearing for design — they're not soft guidance, they shape what kind of logic you can safely put behind one:

- **Timeout: 2,000 milliseconds.** Your endpoint has two seconds to respond, full stop.
- **Max retries: 1.** If your endpoint fails or times out, it gets one retry, not several.
- **50 requests per second, combined across all extensions in the tenant.** This is a tenant-wide ceiling, not per-extension — if you have several extensions firing at once at scale, they share this budget.
- **Maximum 100 extensions**, and **249 event listener policies**, per tenant.

The practical consequence: a custom authentication extension should call something fast and simple — a lookup, a validation check, a fraud-signal query — not a slow downstream workflow, a long-running approval process, or anything that could plausibly exceed 2 seconds under load. If your business logic genuinely needs more time than that, the extension needs to kick off that work asynchronously and respond immediately with whatever it can determine within budget — the extension itself can't be the place where the slow work happens synchronously.

**Native authentication** is a separate, additional extensibility concept, and it's explicitly **external-tenant-only** — Microsoft's own comparison lists it as "Not available" for workforce tenants. Where a normal client wiring (Part 4) redirects the user's browser out to the ciamlogin hosted sign-in page and back, native authentication lets the client render its own fully custom sign-in UI and talk to Entra directly through MSAL — no browser redirect at all. It's supported through MSAL for Android (Kotlin), iOS (Swift), macOS (Swift), React, and Angular, plus a raw REST API for native authentication if you're not using one of those MSAL surfaces.

Two setup requirements are easy to miss and will silently break the SDK if skipped: native authentication must be **enabled in the app registration** — under Authentication, both "allow public client flows" and "Enable native authentication" need to be set to Yes — **and** the app's client-side configuration must declare its supported **challenge types**. Skip either one and the SDK won't function correctly, generally without an obvious error pointing at the missing setting.

**The core trade-off to hold onto when choosing native auth**: it supports SSO into **embedded web views** within your own app (you inject the access token into the `Authorization` header yourself), but it does **not** support cross-app SSO through the system browser — the mechanism that normally lets a user who's already signed into one app skip re-authenticating in a second app on the same device, because the system browser remembers the session. That's the real reason to prefer standard browser-delegated auth (Part 4) as your default, and reach for native authentication specifically when the fully custom in-app UI is worth giving up that cross-app SSO behavior.

One more status note to hold loosely rather than assert confidently: native authentication for mobile reached general availability around October 2024, but the SPA/web variant's GA-vs-preview status is not clearly confirmed — one Microsoft doc references CORS-solution guidance for "production environment" use in a way that suggests there may still be caveats there. Verify current status before committing a production SPA to native auth.

```mermaid
sequenceDiagram
    participant U as User
    participant App as Native-auth mobile app
    participant Ext as Entra native auth API

    Note over App: No browser redirect —<br/>app renders its own UI
    U->>App: Enters email in app's own screen
    App->>Ext: Native auth request, email
    Ext->>App: Challenge, e.g. OTP required
    App->>U: App's own OTP entry screen
    U->>App: Enters code
    App->>Ext: Submits code
    Ext->>App: Tokens issued
    Note over App: SSO works into embedded web views<br/>via injected Authorization header,<br/>but NOT across apps via system browser
```

```mermaid
flowchart TD
    A["Auth flow event fires"] --> B{"Which event?"}
    B -->|"TokenIssuanceStart"| C["Available in BOTH<br/>workforce and external"]
    B -->|"OnAttributeCollectionStart /<br/>OnAttributeCollectionSubmit /<br/>OnOtpSend"| D["External tenant ONLY"]

    C --> E["Call your REST endpoint"]
    D --> E
    E --> F{"Responds within 2000ms?"}
    F -->|"Yes"| G["Extension result used"]
    F -->|"No, 1 retry allowed"| H["Retry once"]
    H --> I{"Responds now?"}
    I -->|"Yes"| G
    I -->|"No"| J["Flow proceeds without<br/>extension's input"]

    K["Tenant-wide: 50 req/sec<br/>across ALL extensions"] -.->|"shared budget"| E
```

### The workflow (copy this)

Adding a custom authentication extension:

1. Identify the specific moment you need to hook — collecting attributes, submitting attributes, an OTP being sent, or token issuance — and pick the matching event. Remember only `TokenIssuanceStart` works if you're also targeting a workforce tenant scenario.
2. Build the REST endpoint to respond well within 2,000 ms under realistic load, not just in a local test — account for cold starts if it's on serverless infrastructure.
3. Design for the single-retry behavior: your endpoint should be safe to call twice for the same event (idempotent), since a timeout triggers exactly one retry.
4. If your tenant will have several extensions firing during peak traffic, budget against the tenant-wide 50 requests/sec ceiling, not just your own extension's expected volume.
5. Register the extension and its event listener policy, staying under the 100-extensions / 249-event-listener-policy ceilings.

Adding native authentication to a mobile or SPA client:

1. Confirm the target platform is on the supported native-auth SDK list (Android/Kotlin, iOS/Swift, macOS/Swift, React, Angular) or plan against the raw REST API.
2. In the app registration, set both "allow public client flows" and "Enable native authentication" to Yes — both are required, and there's no error message pointing you back here if you miss one.
3. Declare the supported challenge types in the client configuration.
4. Design the in-app UI for each challenge type your flow needs (password, OTP, etc.) since you now own that UI entirely.
5. Explicitly decide whether losing cross-app SSO through the system browser is acceptable for this app — if the app needs to hand off sessions to other apps on the device via the browser, native auth is the wrong choice; use standard browser-delegated auth (Part 4) instead.
6. If targeting SPA/web specifically, verify current GA/preview status before committing to it in production, since that status isn't firmly confirmed as of this writing.

### Produce the artifact

For extensions: the REST endpoint itself, plus its measured p99 response time under load and a note on which event it's hooked to and why. For native auth: the app registration's two required toggles set correctly, the declared challenge types, and an explicit written decision about the cross-app-SSO trade-off — that decision is exactly the kind of thing that gets second-guessed later without a record of why it was made.

### Pitfalls

- Writing extension logic that calls a slow downstream service synchronously — it will time out under real load even if it looks fine in a quick local test, because 2,000 ms is not a generous budget once network latency and downstream load are in the mix.
- Writing non-idempotent extension logic that breaks if the single automatic retry actually fires.
- Forgetting the tenant-wide (not per-extension) 50 req/sec ceiling when reasoning about capacity at scale.
- Enabling native authentication in code without also flipping both required app-registration toggles — the SDK fails in ways that don't obviously point back to that missing configuration.
- Choosing native authentication for the "custom UI" appeal without registering that you're giving up cross-app SSO through the system browser — that's a real product trade-off, not a minor technical footnote.
- Assuming `OnAttributeCollectionStart`, `OnAttributeCollectionSubmit`, or `OnOtpSend` will work in a workforce tenant — only `TokenIssuanceStart` does.

### Terms used

- **Custom authentication extension** — a REST API callback invoked at a specific named event during authentication.
- **`TokenIssuanceStart`** — an event fired just before token issuance, available in both workforce and external tenants.
- **`OnAttributeCollectionStart` / `OnAttributeCollectionSubmit` / `OnOtpSend`** — external-tenant-only events tied to sign-up/attribute-collection and OTP delivery.
- **Native authentication** — an external-tenant-only mechanism letting a client app render its own sign-in UI and talk to Entra directly, without a browser redirect.
- **Challenge type** — a declared authentication step (e.g., password, OTP) a native-auth client is configured to support.
- **Embedded web view SSO** — single sign-on into a web view rendered inside your own app, achieved by manually injecting the access token; distinct from and more limited than system-browser SSO.

### Going deeper

Continue to [Part 9](#part-9--scale-limits-cost-and-operations) for how these extension and request limits fit into the tenant's broader capacity picture, or revisit [Part 4](#part-4--wiring-a-client-msal-redirect-flows-and-the-grant-matrix) to compare native auth against standard browser-delegated wiring.

---

## Part 9 — Scale, Limits, Cost, and Operating the Tenant

### Intuition

Running an external tenant at scale is like running a busy toll plaza: there's a per-lane speed limit (per-IP rate limit), a total-plaza-throughput limit (per-tenant rate limit), a maximum number of cars the parking structure can hold before you need to call the landlord for more space (object limits), and a billing meter that counts every car that comes through, not just the ones with a special pass (MAU billing scope). Knowing these limits before you're at capacity is the difference between a planned capacity conversation and a 2am outage.

### What's actually happening

**Request-rate limits:**
- 20 requests/sec per IP address, per external tenant.
- 200 requests/sec per external tenant, total.
- 20 requests/sec for trial tenants specifically (a lower ceiling than production tenants).

**Token issuance throughput** is computed from that 200 req/sec tenant budget, because different operations consume different amounts of that budget: `Tokens/sec = 200 / requests-consumed-per-operation`, where **sign-up consumes 6** units, **sign-in consumes 4**, **password reset consumes 4**, and **email OTP adds 2** on top of whichever operation it's part of. In practice this means a burst of new sign-ups costs more of your rate budget per user than an equivalent burst of returning-user sign-ins — worth remembering if you're modeling a launch-day spike where new-account creation dominates.

**Object limits:**
- 300,000 objects per tenant by default (this ceiling can be raised via a support request).
- 10,000 objects for trial tenants specifically, and that trial ceiling is **not extendable**.
- 20 external tenants allowed per Azure subscription.
- 1,000 scopes per app.
- 100 redirect URIs per app.
- **Exactly 1 sign-out URL per app** — not a list, a single value.

**Logging and monitoring:**
- Log retention in external tenants is **seven days** — notably shorter than typical workforce-tenant retention expectations, so don't assume you can query 30- or 90-day-old sign-in logs without having exported them somewhere first.
- Sign-up logs (currently in preview) exist only in external tenants — there's no equivalent workforce concept, since workforce tenants don't have a comparable self-service sign-up flow.
- **Provisioning logs are not available** in external tenants.
- Export is handled via **Azure Monitor for external tenants**, itself noted as being in preview.
- **User Insights** ("Reports for application user activity") is being retired **August 31, 2026**, with Microsoft providing documented migration guidance. Don't build a long-term monitoring strategy around it — treat it as a feature on its way out, not a durable foundation.

**High-Scale/Capacity (HSC) mode** is an operating mode that trades away some capability for scale characteristics. In HSC mode, several things become unsupported **regardless of directory size**: advanced Microsoft Graph directory queries (filter, sort, count, search, and transitive membership queries), delta queries, and SCIM outbound provisioning. Standard (non-HSC) mode supports all of those up to 15 million directory objects. The decision to go into HSC mode is therefore a real architectural trade-off, not a free scaling lever — if your app depends on filtering/searching the directory via Graph, or on delta queries, or on outbound SCIM provisioning to another system, HSC mode is incompatible with that dependency no matter how much headroom it buys you elsewhere.

**Pricing model — a genuinely different billing scope from workforce.** Workforce tenants bill monthly active users (MAU) only for B2B guest accounts (`UserType=Guest`) — regular employee accounts aren't metered that way. **External tenants bill MAU for all users, regardless of role or UserType.** This is worth stating clearly because it's an easy assumption to get backwards if you're used to workforce billing: in an external tenant, every active consumer or business-customer account counts toward MAU billing, not just some subset of them. (This guide does not have a confirmed free-tier MAU allowance number for External ID specifically — a commonly cited "50,000 free MAU" figure is confirmed only for Azure AD B2C, not confirmed to carry over to External ID external tenants, so don't quote that number as an External ID fact without checking current pricing directly.)

```mermaid
flowchart TD
    A["External tenant capacity planning"] --> B["Request rate:<br/>200/sec tenant-wide,<br/>20/sec per IP"]
    A --> C["Object limits:<br/>300k default, extendable<br/>(10k trial, NOT extendable)"]
    A --> D{"Need advanced Graph queries,<br/>delta queries, or SCIM<br/>outbound provisioning?"}
    D -->|"Yes"| E["Stay in Standard mode<br/>(supports up to 15M objects)"]
    D -->|"No, pure scale is priority"| F["HSC mode available,<br/>but those features drop away<br/>regardless of directory size"]

    B --> G["Sign-up costs 6 units,<br/>sign-in costs 4,<br/>password reset 4,<br/>+2 if email OTP involved"]

    H["Billing"] --> I["MAU billed for ALL users<br/>in external tenant<br/>(not just guests, unlike workforce)"]
```

### The workflow (copy this)

Before launch, or before a known traffic spike (a marketing push, a migration cutover):

1. Model expected peak requests/sec against the 200/sec tenant ceiling and 20/sec per-IP ceiling — remember a shared corporate NAT or a mobile carrier's IP pooling can put many real users behind one IP, so the per-IP limit can bite sooner than "20 concurrent users" suggests.
2. Convert expected operation mix (sign-ups vs sign-ins vs password resets, and how many involve email OTP) into the weighted token-issuance formula to sanity-check you're not near the effective token/sec ceiling during a launch spike.
3. Check current object count against the 300,000 default ceiling, and file a support request to raise it well before you're close, since that's not an instant self-service change.
4. If you're on a trial tenant, remember the 10,000-object ceiling is a hard, non-extendable wall — don't build a production-scale pilot on a trial tenant.
5. Decide Standard vs HSC mode based on whether you actually need advanced Graph queries, delta queries, or SCIM outbound provisioning — don't pick HSC purely for headroom without checking that dependency list first.
6. Set up log export via Azure Monitor for external tenants if you need retention beyond seven days — don't discover the seven-day window during an incident investigation.
7. If you currently rely on User Insights for application user activity reporting, plan its replacement before August 31, 2026.
8. Confirm your billing model accounts for MAU across the entire user base, not just a guest subset — this is a common source of cost surprises when teams carry workforce-tenant billing intuition into an external tenant.

### Produce the artifact

A capacity and cost sheet: expected peak req/sec against the two rate ceilings, expected token/sec against the weighted formula, current and projected object counts against the 300k ceiling, a Standard-vs-HSC decision with the reason written down, and a log-retention/export plan. This is the document you pull out when someone asks "will this survive launch day," and it should already have the answer.

### Pitfalls

- Building a production pilot on a trial tenant and hitting the non-extendable 10,000-object wall mid-project.
- Forgetting that email OTP adds its own +2 to the request-cost formula on top of whatever operation it's part of, and under-forecasting token throughput during a high-OTP-usage period.
- Choosing HSC mode for scale without checking whether the app depends on advanced Graph filtering, delta queries, or SCIM outbound provisioning — those don't come back once you're in HSC mode, at any directory size.
- Relying on default seven-day log retention for any investigation or compliance need that requires looking further back — export is required for that.
- Continuing to build reporting around User Insights without a migration plan for its August 31, 2026 retirement.
- Assuming external-tenant billing only counts a "guest" subset the way workforce billing does — it counts everyone.
- Quoting a specific free-MAU number for External ID from memory — the confirmed number in Microsoft's docs is for Azure AD B2C, not confirmed to be the same for External ID.

### Terms used

- **MAU (monthly active user)** — the billing unit counting distinct users active in a given month.
- **HSC (High-Scale/Capacity) mode** — an operating mode trading some Graph query and provisioning capability for scale characteristics, supported regardless of directory size, versus Standard mode's support up to 15 million objects.
- **Delta query** — a Graph query pattern for fetching only changes since a prior sync point, used heavily in provisioning/sync integrations.
- **SCIM outbound provisioning** — automatically pushing user account changes from Entra out to another connected system.
- **Trial tenant** — a non-production tenant type with lower, non-extendable object and rate limits.

### Going deeper

Continue to [Part 10](#part-10--coexistence-migration-and-the-platform-call) for how these limits and trade-offs feed into the decision of whether and how to move off Azure AD B2C.

---

## Part 10 — Coexistence, Migration, and the Platform Call

### Intuition

Deciding whether to migrate an existing Azure AD B2C system, or to keep it running while building new work on External ID, is like deciding what to do with a reliable older building that a landlord has clearly told you they'll maintain for years, while a nicer new building next door is open for move-in but has different room shapes that some of your furniture won't fit through without modification. The landlord isn't evicting anyone by a fixed date — but new tenants can't sign a fresh lease in the old building anymore, and a couple of premium amenities in the old building quietly stopped being offered.

### What's actually happening

Let's establish the timeline precisely, because this is the area where secondhand summaries most often get it wrong.

**May 1, 2025 — end of sale.** Azure AD B2C is no longer available to purchase for new customers. If you don't already have a B2C tenant, you cannot start one now — new B2C projects are not possible; new work in this product family means an External ID external tenant.

**March 15, 2026 — Premium P2 tier discontinued.** This is the fact most often garbled into "B2C tenants retire March 2026," which is false. What actually happened on that date is narrower: only the **Premium P2 tier** of B2C was discontinued, and with it, Identity Protection *within B2C tenants specifically* went away. Existing P2 tenants were automatically switched down to **P1**. This did **not** affect workforce tenants — Identity Protection remains available there for business guests, untouched by this change.

**"We'll continue supporting Azure AD B2C until at least May 2030."** This is Microsoft's own verbatim commitment in the current B2C FAQ. Two things to hold onto about that sentence: first, it is explicitly a **floor, not an end date** — "at least" means May 2030 is not a scheduled retirement, it's the earliest point support is guaranteed to still be in effect, and no forced-migration deadline for existing B2C tenants exists in any first-party source as of this writing. Second, existing B2C customers can keep using the product they already have — the end-of-sale in 2025 blocked *new* customers, not existing ones.

Put together as a single accurate sentence: **existing B2C tenants keep working and keep being supported for years to come; new B2C tenants can't be created at all since May 2025; and the March 2026 change only removed one premium tier's feature (Identity Protection in B2C) rather than shutting anything down.**

```mermaid
flowchart LR
    A["May 2023<br/>External ID<br/>public preview"] --> B["May 15, 2024<br/>External ID GA"]
    B --> C["May 1, 2025<br/>B2C end of sale<br/>(no NEW B2C tenants)"]
    C --> D["March 15, 2026<br/>B2C Premium P2 discontinued<br/>(ID Protection in B2C gone,<br/>P2 tenants auto-switch to P1)"]
    D --> E["May 2030<br/>B2C supported<br/>AT LEAST until here<br/>(floor, not a deadline)"]

    style C fill:#fef3c7,stroke:#b45309
    style D fill:#fef3c7,stroke:#b45309
    style E fill:#dcfce7,stroke:#15803d
```

### Making the platform call

Given all ten parts of this guide, here's how to actually reason about the decision in front of you:

**If you're starting something new today**, the choice is largely made for you: B2C is closed to new customers, so a new CIAM project means an external tenant. The open question becomes whether the External ID feature set (Parts 1–9) covers your requirements — and specifically whether you depend on anything from the "no equivalent yet" list (QR code auth, WS-Federation, SAML artifact binding, inbound SAML encryption, CAPTCHA on sign-in) or on IEF-level custom-policy flexibility that user flows plus custom authentication extensions genuinely can't replicate.

**If you're running an existing B2C tenant**, there is no forced deadline pushing you off it. The decision is a genuine cost/benefit call, not a compliance deadline:
- Run the Migration Policy Analyzer (Part 3) against your actual custom policies first — it gives you real data (Available / Custom Development Required / Not Currently Supported / Architecture Incompatible) instead of a guess.
- Weigh what "Custom Development Required" items would cost to rebuild as custom authentication extensions against the value of migrating.
- Weigh what "Not Currently Supported" or "Architecture Incompatible" items mean for your specific product — sometimes a missing feature is core to what you built; sometimes it's incidental and the product works fine without it.
- Remember the P2/Identity-Protection-in-B2C change (March 2026) only matters to you if you were actually using Identity Protection features inside your B2C tenant specifically — check whether that applies before treating it as a forcing function.
- Remember "at least May 2030" is a floor. Don't let a false "March 2026 shutdown" narrative (which is not true) or an overread of "May 2030" as a hard deadline (which it also isn't, precisely) rush a migration decision that doesn't otherwise need to happen yet.

**Coexistence is a legitimate strategy, not just a stopgap.** Nothing in the documented facts here requires an all-or-nothing cutover. A B2C tenant can keep serving an existing product while new products or new customer-facing surfaces get built directly on External ID external tenants. The two systems are separate tenants with separate user bases unless you deliberately build a bridge between them — there's no automatic data sharing.

### The workflow (copy this)

When someone asks "should we migrate off B2C," work through this in order rather than reaching for a gut answer:

1. Confirm what's actually true: no forced deadline exists; end-of-sale (new customers only) was May 2025; only Premium P2/Identity-Protection-in-B2C was discontinued March 2026; support continues at least through May 2030. Correct any "B2C is being shut down" framing immediately — it's the most common wrong premise driving urgency that isn't real.
2. Run the Migration Policy Analyzer against the actual B2C tenant's custom policies and get the real four-bucket breakdown rather than estimating from memory.
3. For anything landing in "Custom Development Required," scope what a custom authentication extension replacement would actually take, respecting the 2,000 ms / 1-retry / 50 req-sec limits from Part 8.
4. For anything landing in "Not Currently Supported" or "Architecture Incompatible," determine whether your product actually depends on that specific capability or whether it's incidental.
5. Separately, evaluate new work on its own merits — new products don't need to wait for an old-product migration decision, since B2C being closed to new customers only affects genuinely new tenants, not ongoing use of an existing one.
6. Make the call as a cost/benefit decision with a stated timeline you chose, not one imposed by a deadline that doesn't exist.

### Produce the artifact

A short migration decision memo: current state (B2C tenant, what it depends on), Migration Policy Analyzer results summarized by bucket, an honest cost estimate for the "Custom Development Required" bucket, an explicit list of anything in "Not Supported"/"Incompatible" and whether your product actually needs it, and a recommendation with a chosen timeline — explicitly noting that the timeline is a business choice, not a response to a Microsoft-imposed deadline.

### Pitfalls

- Repeating "B2C retires March 2026" — this is the single most common misstatement in circulation about this product and it is not true; only the Premium P2 tier was discontinued that date.
- Treating "at least May 2030" as if it were a scheduled shutdown date rather than a floor commitment.
- Panicking about the March 2026 P2 change if your B2C tenant was never using Identity Protection features to begin with — the change doesn't affect you.
- Blocking new, unrelated product work on an old B2C tenant's migration timeline — they're independent decisions unless you've deliberately coupled them.
- Estimating migration cost without running the Migration Policy Analyzer first — guessing at custom-policy complexity from memory is exactly the kind of mistake this tool exists to prevent.
- Assuming coexistence requires some special dual-tenant feature — it doesn't; it's just operating two separate tenants and deliberately choosing not to force a cutover.

### Terms used

- **End of sale** — the point after which new customers cannot purchase/create a product; existing customers are unaffected.
- **Deprecation / discontinuation** — Microsoft's terminology for a specific tier or feature being removed, distinct from the whole product being retired.
- **Coexistence** — running two identity systems (e.g., an existing B2C tenant and a new External ID tenant) in parallel, serving different products or surfaces, without a forced cutover.
- **Migration Policy Analyzer** — the tool (introduced in Part 3) used to assess custom-policy migration difficulty before committing to a timeline.

### Going deeper

This closes the ladder. For protocol-level mechanics that sit underneath everything in this guide — how OAuth 2.0, OIDC, and PKCE actually work at the wire level, independent of any specific vendor — see the companion `web-auth` guide, since those mechanics aren't Entra-specific and are worth understanding on their own terms. For the tenant-type decision this whole guide builds from, revisit [Part 1](#part-1--two-products-one-platform-workforce-vs-external-identity).
