# Microsoft Entra External ID & CIAM — Concepts

## The route up

Most engineers arrive at Entra External ID from one of two directions, and both directions mislead. If you come from workforce Entra ID, you assume the familiar host, the familiar Conditional Access, the familiar Graph permissions — and every one of those assumptions is subtly wrong in an external tenant. If you come from Azure AD B2C, you assume custom policies, a long list of social identity providers, and ROPC for your mobile app — and none of those exist here. The fastest way up is therefore to learn this product **as its own thing**, anchored on the small set of facts that differ, rather than as a delta from something you already know.

The ladder below is ordered by dependency, not by the shape of the docs. You start with the product/tenant distinction because everything downstream is a consequence of it. You get an app registration right before you touch a user flow, because a wrong authority host makes every later symptom unreadable. You wire a client before you customize claims, because you cannot see a claim you cannot obtain. You reach the security posture (methods, MFA, Conditional Access) before extensibility, because most of what people try to build with extensions is either already a setting or genuinely impossible. Scale and cost come late but not last — they are what turn a working integration into a system. And the top rung is judgment: coexistence with B2C, the migration call, and knowing which parts of this documentation set are still unsettled.

One boundary is deliberate throughout: **OAuth2, OIDC, PKCE, and JWT verification mechanics live in [web-auth](../web-auth/_index.md)**. This guide never re-teaches what a `code_verifier` is. It teaches which grants Entra will honor, what host it lives on, and what its tokens actually contain.

---

## 1. [Beginner] Two Products, One Platform: Workforce vs External Identity

**Cluster: "External ID" is an umbrella over two tenant configurations, and B2C's real status.**

**Handle: The tenant type is a birth decision, not a setting.**

Microsoft Entra External ID went generally available on **May 15, 2024** as Microsoft's customer identity (CIAM) offering, superseding Azure AD B2C for new customers. But the name covers two genuinely different scenarios, separated by *tenant configuration*: a **workforce tenant** holds employees and internal apps and admits external partners as guests through B2B collaboration; an **external tenant** exists "exclusively for External ID scenarios where you want to publish apps to consumers or business customers." That choice is made when the tenant is created. There is no switch that converts one into the other, and there is no clever way to make one tenant serve both audiences well. Understanding this single fork prevents the most expensive early mistake in the whole domain — building your customer app in the wrong tenant and discovering it three sprints later.

The second thing to lock down at this rung is Azure AD B2C's actual status, because the internet is loudly wrong about it. Secondary sources — blogs, aggregators, AI summaries — widely assert that "B2C tenants retire March 15, 2026." **That is false.** The official B2C FAQ says: **May 1, 2025** was end of *sale* (no new customers; existing customers continue using the product); **March 15, 2026** discontinued only the **Premium P2 tier**, with P2 tenants auto-switching to P1 and ID Protection going away in B2C tenants; and Microsoft will "continue supporting Azure AD B2C **until at least May 2030**." The P2 retirement and the end of sale are officially separate topics, and the P2 retirement does not touch workforce tenants at all. Getting this right is not pedantry — it is the difference between a calm migration plan and a panic project.

```mermaid
flowchart TD
    A["Who signs in to this app?"] --> B{"Employees and<br/>internal partners?"}
    B -->|Yes| C["Workforce tenant<br/>(B2B collaboration for guests)"]
    B -->|No| D{"Consumers or<br/>business customers?"}
    D -->|Yes| E["External tenant<br/>(the CIAM case)"]
    C --> F["login.microsoftonline.com<br/>Full Conditional Access<br/>ID Protection available<br/>MAU billed for guests only"]
    E --> G["&lt;tenant&gt;.ciamlogin.com<br/>CA subset only<br/>No ID Protection<br/>MAU billed for all users"]
    E --> H["Chosen at tenant creation<br/>— not a toggle"]
    I["Existing Azure AD B2C estate?"] --> J["Still supported<br/>until at least May 2030"]
    J --> K["End of sale: May 1, 2025<br/>P2 tier discontinued: Mar 15, 2026<br/>NOT a tenant retirement"]
```

**Do this:** Write two paragraphs from memory — one describing what an external tenant is for, one stating B2C's three dates and what each actually means. Then find one blog post claiming B2C retires in March 2026 and write the correction.

---

## 2. [Beginner] The External Tenant and the App Registration

**Cluster: The authority host, the single-tenant constraint, and the restricted permission surface.**

**Handle: Get the host right and half the future bugs never happen.**

The authority for an external tenant is **`<tenant-name>.ciamlogin.com`** — not workforce's `login.microsoftonline.com`, and not B2C's `<tenant>.b2clogin.com`. Microsoft's docs say apps in external tenants must *always* use that format. This matters beyond aesthetics: the SSO session cookie is set on that host (or on your custom URL domain), so mixing hosts across your apps silently breaks single sign-on. Use exactly one URL domain across the estate.

App registration in an external tenant is deliberately narrow, and the narrowness is the lesson. Supported account type is **always** "Accounts in this organizational directory only (single tenant)" — multi-tenant and personal-MSA options simply are not offered, which surprises anyone porting a workforce app registration mentally. Platforms available are public client (mobile/desktop), Web, SPA, plus native authentication for mobile and SPA. API permissions are restricted to Microsoft Graph **`offline_access`, `openid`, and `User.Read`**, plus delegated permissions on your own **My APIs** — so a customer-facing app registration is not the place to accumulate Graph scopes, and only an admin can consent on behalf of the org. The role that administers apps here is **Cloud Application Administrator**. Redirect URIs cap at 100 per app; sign-out URLs cap at exactly one. None of this is arbitrary — it is Microsoft narrowing the blast radius of an app registration that faces the public internet.

**Do this:** Create an external tenant, register a SPA, and record in a file: the exact authority URL you will use, the account type you were *forced* to pick, every API permission available to you, and your one sign-out URL. Then deliberately point a test client at `login.microsoftonline.com` and write down the exact error, so you recognize it forever.

---

## 3. [Novice] User Flows: Sign-Up and Sign-In You Configure, Not Code

**Cluster: The configured journey, and the disappearance of the Identity Experience Framework.**

**Handle: There is no orchestration engine here — and that is the design.**

An external tenant gives you **user flows**: wizard-driven sign-up, sign-in, and password-reset journeys where you choose the identity providers, the attributes collected at sign-up, and the branding, then associate applications with the flow. That is the whole authoring surface for the journey itself. This is the single biggest architectural discontinuity from Azure AD B2C, and it deserves to be learned as a fact about the product rather than discovered as a missing feature: **the Identity Experience Framework and its XML custom policies do not exist in external tenants.** There is no `TrustFrameworkBase.xml`, no orchestration steps, no claims-transformation DSL, no technical profiles to chain. If your mental model of "customizing login" is "edit the policy XML," you must replace it now, because everything at rung 8 depends on you having internalized that extensibility is now event-driven REST rather than declarative orchestration.

A related default to learn early because it confuses people in QA: the **"Stay signed in?"** prompt appears by default in external tenants, and the only way to change or suppress it is the **persistent browser session** Conditional Access control — not the workforce-style tenant toggle you may have used before. This is a small thing that previews the shape of the whole product: fewer knobs, and the ones that remain live in different places than you expect.

**Do this:** Build a sign-up/sign-in user flow, associate your app, and run through sign-up, sign-in, and password reset end to end in a private window. Write down every screen the user saw and mark each element as *configurable*, *brandable*, or *fixed*.

---

## 4. [Novice] Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix

**Cluster: Which grants exist here, which do not, and how MSAL is configured against ciamlogin.**

**Handle: The grant matrix is short — know it cold instead of guessing.**

With a working user flow, you connect real clients. **MSAL.js is on the v5.x major line** (`@azure/msal-browser`, `@azure/msal-react`); say "v5.x" rather than pinning patch versions, and treat MSAL.js v1 (`msal`) as legacy with a published migration path. The protocol mechanics — how authorization code + PKCE works, why `state` exists, what a public client is — are [web-auth](../web-auth/_index.md)'s job. What belongs *here* is the matrix of what an external tenant will actually honor: OpenID Connect ✅, authorization code ✅, **authorization code + PKCE ✅**, device authorization ✅, on-behalf-of ✅, implicit ✅, client credentials ✅ (**v2.0 applications only**), and **ROPC ❌ — not supported**.

That last one is a real break from B2C and it changes mobile architecture. Teams that used resource-owner-password to build a fully in-app login screen cannot do that here; Microsoft directs them to **native authentication** instead (rung 8). Accept the browser-delegated redirect flow as the default and treat in-app UI as a deliberate, cost-bearing choice rather than the obvious one. When something fails at this rung, read the request URL before you read your code: nearly every early failure is a wrong authority host, an unregistered redirect URI, or a grant the tenant does not support.

```mermaid
sequenceDiagram
    participant U as User agent
    participant C as Client app (SPA or mobile)
    participant E as tenant.ciamlogin.com
    participant A as Your API

    C->>U: Start auth code + PKCE, send code_challenge
    U->>E: /authorize on ciamlogin host
    E->>U: User flow renders sign-up or sign-in
    U->>E: Credentials, federated IdP, or OTP
    E->>U: Redirect back with authorization code
    U->>C: Deliver code to registered redirect URI
    C->>E: /token with code and code_verifier
    E->>C: id_token, access_token, refresh_token
    Note over C,A: id_token is for the client only,<br/>never send it to the API
    C->>A: Call API with access_token in Authorization header
    A->>E: Fetch discovery document once, cache JWKS
    E->>A: issuer and jwks_uri, then signing keys
    A->>A: Validate signature, iss, aud, exp, scopes
    A->>C: 200 with resource
```

**Do this:** Wire one SPA and one confidential web app to the same tenant. In a table, list all eight grants above, mark supported/unsupported, and for each supported one write the single sentence describing when you would choose it. Then attempt ROPC and record the failure so it is memory rather than trivia.

---

## 5. [Intermediate] Tokens and API-Side Validation

**Cluster: Three token types with three jobs, and pointing the validator at the right metadata.**

**Handle: Read `issuer` and `jwks_uri` from the discovery document — never hardcode them.**

Three tokens come back and they are not interchangeable. The **ID token** is proof of authentication *for your client*: its audience is your client ID, and sending it to your API is a category error. The **access token** is a bearer credential minted for a specific API audience with specific scopes — that is the one your API validates. The **refresh token** exists only to obtain new tokens and must never reach your API. Half the 401s in this stack come from sending the wrong one of the three.

On the API side, the correct engineering instruction is precise: point your validator's metadata/authority at the external tenant's discovery document —
`https://<tenant>.ciamlogin.com/<tenant-id>/v2.0/.well-known/openid-configuration`, with keys at `https://<tenant>.ciamlogin.com/<tenant-id>/discovery/v2.0/keys` — and let it read `issuer` and `jwks_uri` from there. Do **not** paste a literal issuer string into config: first-party sources disagree on the exact form (subdomain vs GUID in the host, trailing slash or not), so a hardcoded issuer is a bug waiting for a docs update. The signature failure mode to memorize is a validator still pointed at `login.microsoftonline.com`, which produces "signature key was not found" or missing-`kid` errors — the token is fine, the metadata is wrong. One more hard rule with no exceptions: **validate only tokens minted for your own API; never validate or introspect Microsoft Graph tokens.** Finally, do not port B2C's token-lifetime folklore (rolling refresh tokens, revocation skew) into External ID — those behaviors are documented for B2C specifically and are not confirmed to carry over.

**Do this:** Fetch the discovery document for your tenant with `curl` and read out `issuer`, `jwks_uri`, and the supported response types. Configure an API to validate access tokens using only that URL, then break it on purpose by swapping the authority to `login.microsoftonline.com` and record the exact error text.

---

## 6. [Intermediate] Attributes, Claims, and What Ends Up in the Token

**Cluster: Directory extension attributes, their limits, and the two claim deltas from workforce.**

**Handle: The directory holds identity; your database holds the profile.**

Now that you can obtain and validate a token, you can shape what is in it. External tenants model custom user data as **directory extension attributes**: you define a custom user attribute and add it to the sign-up user flow so it is collected at registration. The limits are the design constraint — **100 custom attributes per user** and a **250-character string limit per attribute**. Those numbers are small on purpose. They are a signal that the directory is for identity-critical, claim-worthy facts, and that your product's actual customer profile (preferences, addresses, order history, anything that grows) belongs in your own database keyed by the immutable user identifier from the token. Engineers who miss this signal end up trying to serialize JSON into a 250-character extension.

Token customization itself is largely at parity with workforce: claims mapping, claims transformation, custom claims provider, configurable token lifetimes, and session/token revocation via `revokeSignInSessions` all behave the same. Two deltas are worth memorizing. Optional claims must be configured through **Attributes & Claims** rather than the workforce path, and **group claims carry only the group object ID** — no group names, no sAMAccountName — so any authorization logic that pattern-matches on group *names* must be rewritten to resolve GUIDs. Two more practical notes: terms-of-use consent is implemented as a **required single-select checkbox attribute** on the sign-up page, because there is no ToU policy feature and no ToU Conditional Access policy; and **groups and application-role support in external tenants is documented as still being phased in**, so treat it as partial and verify current status before designing authorization around it. If your authorization model is nontrivial, pair this rung with [authorization](../authorization/_index.md) and keep the token claims thin.

**Do this:** Define one custom attribute, collect it at sign-up, and get it into an access token. Then write a one-page data-placement memo: which fields live in the directory, which live in your database, and the rule you will apply to future requests.

---

## 7. [Advanced] Identity Providers, Authentication Methods, MFA, and Conditional Access

**Cluster: The real methods matrix, the shortened IdP list, and the Conditional Access subset.**

**Handle: Write the security design from the external-tenant matrix, never from workforce or B2C memory.**

This is where promises get made to stakeholders, so it is where accuracy pays most. The confirmed authentication methods in external tenants: **email + password** (sign-in and sign-up); **email one-time passcode** (sign-in, sign-up, password reset, and MFA); **SMS — MFA only**, not a primary sign-in or sign-up method; and **passkey/FIDO2 — sign-in and MFA**, not sign-up. Federation for both sign-in and sign-up covers **Google, Facebook, Apple, Microsoft personal account (via OIDC), Microsoft Entra ID federation, generic OIDC, and SAML/WS-Fed**. Notice what is absent: B2C's long built-in social list — Amazon, GitHub, LinkedIn, X, QQ, WeChat, Weibo — **does not carry over**. Generic OIDC or SAML federation is the path if you need one of those, and that is engineering work, not a checkbox. Self-service password reset is likewise narrower: **email OTP or SMS only**, where workforce allows two methods from the full set.

Conditional Access in external tenants is a strict subset and each restriction changes designs. Assignments are **include all users, exclude users and groups** — there is no positive group targeting, so "require MFA for premium customers only" is not directly expressible. Conditions are limited to **device platforms and locations**; there is no sign-in risk or user risk, because **Microsoft Entra ID Protection is not available in external tenants** (nor is ID Governance). Grant controls are **block access, require MFA, require password reset**. Session controls are **sign-in frequency and persistent browser session** — the latter being the only lever on the "Stay signed in?" prompt from rung 3. Terms-of-use Conditional Access policies are not available, which is why ToU is a sign-up checkbox attribute. Design within this envelope, and where the envelope does not reach, push the control into your application rather than pretending the platform has it.

```mermaid
flowchart TD
    A["Need to change login behavior"] --> B{"Is it a user flow<br/>setting or an IdP?"}
    B -->|Yes| C["Configure it — no code<br/>(attributes, branding, federation)"]
    B -->|No| D{"Is it a security<br/>control?"}
    D -->|Yes| E{"Expressible in the CA subset?<br/>device platform, location,<br/>block, MFA, password reset,<br/>sign-in frequency, persistence"}
    E -->|Yes| F["Conditional Access policy"]
    E -->|No| G["Enforce in your application<br/>(no positive group targeting,<br/>no risk conditions, no ToU policy)"]
    D -->|No| H{"Needs logic at a<br/>specific auth event?"}
    H -->|Yes| I["Custom authentication extension<br/>2000 ms, 1 retry, 50 rps tenant-wide"]
    H -->|No| J{"Needs fully custom<br/>in-app UI?"}
    J -->|Yes| K["Native authentication<br/>— loses cross-app browser SSO"]
    J -->|No| L["Reconsider: it may be<br/>Architecture Incompatible here"]
```

**Do this:** Write the authentication policy for a real product — primary sign-in methods, MFA trigger, password reset, and federation list — using only what the external-tenant matrix supports. Then list every requirement you had to push into application code because Conditional Access cannot express it.

---

## 8. [Advanced] Extensibility: Custom Authentication Extensions and Native Auth

**Cluster: Event-driven REST hooks with hard budgets, and the in-app UI tradeoff.**

**Handle: Both escape hatches cost something; name the cost before you use them.**

With no IEF, extensibility is **custom authentication extensions** — REST endpoints Entra calls at specific events. In external tenants the confirmed events are **`TokenIssuanceStart`, `OnAttributeCollectionStart`, `OnAttributeCollectionSubmit`, and `OnOtpSend`**; of these only `TokenIssuanceStart` also exists in workforce tenants, the other three being external-tenant-only. The limits are not fine print — they are the design: **2,000 ms timeout, maximum 1 retry, 50 requests/sec combined across every extension in the tenant**, up to 100 extensions and 249 event listener policies. A 50 req/sec tenant-wide ceiling means your extension is a shared resource, and a 2-second timeout means any dependency your endpoint calls (a database, a partner API, a cold serverless function) is inside your budget. Design the timeout path explicitly: what does the user experience when your endpoint is slow? If the answer is "sign-in fails," you have coupled your login availability to your slowest downstream service.

The client-side escape hatch is **native authentication**, which is external-tenant-only and gives fully custom in-app sign-in UI instead of a browser redirect. It is supported through MSAL for Android (Kotlin), iOS (Swift), macOS (Swift), React/Next.js, and Angular, plus a raw native authentication REST API, and it has two configuration gates people miss: the app registration must have public client flows allowed **and** "Enable native authentication" set to Yes, **and** the app config must declare **challenge types** or the SDK simply will not work. Its decisive tradeoff is SSO: native auth supports SSO into **embedded web views** (inject the access token via the `Authorization` header) but **does not support cross-app SSO through system browsers**. That is the reason browser-delegated auth stays the default and native auth is the exception you justify — usually because the brand demands a seamless first-run screen and the app has no sibling apps to share a session with. Note also that native auth for mobile went GA around October 2024, while the SPA/web variant's GA-vs-preview status is not confirmed — check before shipping it on the web.

**Do this:** Build a `TokenIssuanceStart` extension that adds one claim from your own database. Measure its p99 latency and compare it to the 2,000 ms budget. Then write the failure-path answer: what happens to sign-in when your endpoint is down, and what you will do about it.

---

## 9. [Expert] Scale, Limits, Cost, and Operating the Tenant

**Cluster: Throughput arithmetic, object ceilings, HSC mode's tradeoff, and thin observability.**

**Handle: You can compute whether your launch fits — so compute it.**

Customer identity has a load shape workforce identity never sees: a marketing push produces a sign-up spike that hits the identity platform before it hits anything else. The numbers are published, so size it with arithmetic. **200 requests/sec per external tenant** (20/sec per IP; 20/sec on trial tenants), and token issuance is derived as `Tokens/sec = 200 / requests-consumed`, where **sign-up consumes 6, sign-in 4, password reset 4, and email OTP adds 2**. A launch that is mostly sign-ups with email OTP consumes 8 per user — roughly 25 sign-ups per second, tenant-wide. That is a number you can compare to a marketing forecast in a meeting.

Object limits shape the other axis: **300,000 objects per tenant by default** (raisable through support), **10,000 for trial tenants and not extendable**, 20 external tenants per subscription, 1000 scopes per app, 100 redirect URIs per app, exactly one sign-out URL. **HSC (high-scale) mode** exists for very large directories and trades capability for capacity: **advanced Graph directory queries — filter, sort, count, search, transitive membership — plus delta queries and outbound SCIM provisioning are unsupported in HSC mode regardless of directory size**, whereas standard mode supports them up to 15 million objects. If your back office depends on Graph queries or SCIM sync, HSC mode is a decision with teeth.

Operationally, plan for less telemetry than you are used to. **Log retention in external tenants is seven days**; sign-up logs (preview) exist only here; **provisioning logs are not available**; and export runs through **Azure Monitor for external tenants (preview)**. Do not build a monitoring story on **User Insights / "Reports for application user activity" — it retires August 31, 2026** with documented migration guidance. Finally, the money: workforce tenants bill MAU only for B2B guests (`UserType=Guest`), but **external tenants bill MAU for every user regardless of role or UserType**. Model that against your growth curve. (The 50,000-free-MAU figure you may have seen is confirmed for *Azure AD B2C* only — do not assume it applies to External ID.) Pair this rung with [slos-and-alerting](../slos-and-alerting/_index.md) and [rate-limiting-and-quotas](../rate-limiting-and-quotas/_index.md).

**Do this:** Take your product's launch forecast and compute peak sign-ups/sec and sign-ins/sec against the 200 req/sec budget. Then write the observability plan given seven-day retention: what you export, where, and how fast you must notice an incident.

---

## 10. [Master] Coexistence, Migration, and the Platform Call

**Cluster: Reading the Migration Policy Analyzer, designing coexistence, and choosing the platform honestly.**

**Handle: Judgment here is mostly about scoping unknowns and refusing to invent deadlines.**

Two decisions live at the top. The first is greenfield: should this product use External ID at all? Argue it on the real criteria — Microsoft-stack gravity and existing Azure spend, the extensibility ceiling you now understand from rung 8, the Conditional Access subset from rung 7, MAU economics from rung 9, and the concrete features documented as having **no External ID equivalent yet: QR code authentication, WS-Federation, SAML artifact binding, inbound SAML encryption, and CAPTCHA on sign-in**. Passkeys are *not* on that list — they are available for sign-in and MFA — and repeating that stale claim damages your credibility. Against Auth0, Okta CIC, Cognito, or Firebase, External ID wins on integration and loses on journey customization; say that plainly.

The second decision is an existing B2C estate. Microsoft ships a **Migration Policy Analyzer**, found inside the B2C tenant under Identity Experience Framework. It is read-only, free, **custom-policies-only** (user flows are not analyzed because they map directly), single-tenant-per-run and English-only, and requires B2C IEF Policy Administrator or Global Administrator. It classifies each detected feature as **Available**, **Custom Development Required**, **Not Currently Supported**, or **Architecture Incompatible**. Treat it as a scoping instrument, not a verdict: *Custom Development Required* is your rung-8 extension backlog, and *Architecture Incompatible* is where a product conversation replaces an engineering one. Then design coexistence — two authorities live at once, a user-and-credential migration path, and a cutover with a rollback — rather than a flag-day.

The final piece of judgment is epistemic. Say what is known: end of sale May 1, 2025; P2 discontinued March 15, 2026; support "until at least May 2030." Say what is *not* known and refuse to fill it in: **no first-party source states a forced-migration deadline for existing B2C tenants**, "at least May 2030" is a floor rather than an end date, the exact `iss` claim string is unresolved across sources, Enterprise Applications/SSO in external tenants may still carry preview labels, the free MAU allowance for External ID is unconfirmed, group and app-role parity is in flux, and refresh-token lifetime behavior is documented for B2C rather than for external tenants. An architect who marks the boundary of the map is more trustworthy than one who draws coastline from memory.

```mermaid
stateDiagram-v2
    [*] --> Assess
    Assess: Assess the estate
    Assess --> Analyze: B2C custom policies exist
    Assess --> Design: user flows only, or greenfield
    Analyze: Run Migration Policy Analyzer
    Analyze --> Triage
    Triage: Sort the four verdicts
    Triage --> Design: Available
    Triage --> BuildExt: Custom Development Required
    Triage --> Product: Not Supported or Architecture Incompatible
    BuildExt: Build custom auth extensions
    BuildExt --> Design
    Product: Product decision, not an engineering one
    Product --> Design: scope changed
    Product --> Stay: stay on B2C for now
    Design: Design external tenant and coexistence
    Design --> Coexist
    Coexist: Two authorities live, migrate users
    Coexist --> Cutover
    Cutover: Cut over with rollback path
    Cutover --> [*]
    Stay: Supported until at least May 2030<br/>no forced deadline exists
    Stay --> [*]
```

**Do this:** For a real or imagined B2C estate, run (or simulate) the analyzer and produce a three-page memo: the four verdict buckets with items in each, a coexistence design, a cost model using external-tenant MAU billing, and an explicit "what we do not know and how we will find out" section.

---

**See also:** [Rubric](./rubric.md) · [web-auth](../web-auth/_index.md) (OAuth2/OIDC/PKCE/JWT mechanics) · [authorization](../authorization/_index.md) · [multi-tenancy](../multi-tenancy/_index.md) · [azure](../azure/_index.md) · [threat-modeling](../threat-modeling/_index.md)
