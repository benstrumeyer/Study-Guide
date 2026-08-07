# The Instrument Panel: Tools for Building on Entra External ID

> A working CIAM build touches roughly eight distinct surfaces — an admin console, a policy-free flow builder, a client SDK, a server-side validator, an extensibility hook, a mobile-native SDK, a legacy migration scanner, and a logging pane. This is the toolbox laid out on the bench: what each tool is actually for, the one thing it's great at, and the thing it will quietly fail to do if you don't know to check.

## Toolbox at a glance

| Tool | What it is | Reach for it when | Don't reach for it when |
|---|---|---|---|
| **Microsoft Entra admin center** | The web console for the whole tenant — creating the external tenant, wiring user flows, registering apps, setting Conditional Access | You're doing anything configuration-shaped, from tenant creation to reading sign-in logs | You need programmatic/CI-driven changes at scale (there's a Graph/ARM path for that, not covered here) |
| **User flows** | A config-driven wizard for sign-up and sign-in — no code, no XML | Standard email/password or federated sign-up and sign-in, with light attribute collection | You need XML-level orchestration-step control (that model doesn't exist in external tenants — see custom authentication extensions instead) |
| **App registration blade** | Where a client application gets a client ID, redirect URIs, platform type, and (restricted) API permissions | Every single client — web, SPA, mobile, native — needs exactly one of these before it can authenticate | You're trying to register a multi-tenant or personal-account app (external tenants only allow single-tenant registrations) |
| **MSAL (browser-redirect flavor)** | The client library that drives the OAuth2/OIDC code+PKCE dance against `ciamlogin.com` | Any web or SPA client, and any mobile/desktop client that's fine using a system browser or embedded webview redirect | You need fully custom in-app sign-in screens with no browser hop (that's native authentication, a different SDK surface) |
| **Custom authentication extensions** | REST-API webhooks fired at specific points in the sign-up/sign-in pipeline (`TokenIssuanceStart`, `OnAttributeCollectionStart`, `OnAttributeCollectionSubmit`, `OnOtpSend`) | You need to inject business logic — pull a value from your own system, block a sign-up, add a claim — that a user flow's checkboxes can't express | You're trying to replicate B2C's full claims-transformation DSL; the extension model is a set of narrow hooks, not a general orchestration engine |
| **Native authentication SDKs** | Mobile/SPA-native libraries (Android/Kotlin, iOS/Swift, macOS/Swift, React/Next.js, Angular) plus a raw REST API, for building your own sign-in UI instead of using a browser redirect | Consumer-facing mobile apps where a browser hop would look and feel wrong | You need SSO to carry across other apps via the system browser — native auth does not support that |
| **Migration Policy Analyzer** | A read-only scanner that lives inside an existing Azure AD B2C tenant and classifies each custom-policy feature as portable, needs-custom-dev, unsupported, or architecturally incompatible | You're staring at an existing B2C tenant built on XML custom policies and need an honest inventory before committing to a rebuild | Your B2C tenant only uses built-in user flows (nothing to analyze — those map over directly) or you're building fresh with no B2C history |
| **Token validator + OIDC discovery document** | Server-side JWT validation logic pointed at the `ciamlogin.com` discovery endpoint, which supplies `issuer` and `jwks_uri` | Any API that accepts tokens minted by your external tenant | Validating a Microsoft Graph token — never validate or introspect those; they aren't yours to inspect |
| **Conditional Access (external-tenant subset)** | Policy engine for gating access by device platform, location, and requiring MFA/password reset/sign-in frequency limits | You need coarse, tenant-wide guardrails on top of the sign-in experience | You want risk-based access (sign-in risk, user risk) or positive group targeting — neither exists in the external-tenant subset |
| **Azure Monitor for external tenants (preview)** | Log export/analysis surface, since in-portal retention is only seven days | You need durable sign-in/sign-up history beyond a week, or you're debugging something that happened last month | You're relying on "User Insights" for long-term reporting — that feature is retiring August 31, 2026 |

## The core tools, one at a time

### The Entra admin center — the workbench itself

**What it is.** The single web console where the external tenant gets created, user flows get built, apps get registered, and Conditional Access gets configured. Everything else in this list is either accessed through it or configured by it.

**The power move.** It is the one place you can see the whole tenant at once — every app registration, every user flow, every policy — which makes it the right first stop whenever something behaves unexpectedly. If a client's token has the wrong claims, or sign-up is rejecting valid users, the admin center is where you go to check what's actually configured rather than what you assume is configured.

**Its blind spot.** It's a UI for a system with hard numeric ceilings that the UI itself won't warn you about until you hit them — 100 custom attributes per user, 1000 scopes per app, 100 redirect URIs per app, exactly one sign-out URL per app, 300,000 objects per tenant by default. None of these show up as a progress bar. You find out by hitting the wall. Treat the service-limits numbers as a design input from day one, not a thing to look up when something breaks.

### User flows — the flow builder

**What it is.** A configuration-driven way to define sign-up and sign-in without writing orchestration code. You pick identity providers, pick which attributes to collect, and the flow enforces the sequence.

**The power move.** For the overwhelming majority of consumer-facing sign-up/sign-in needs — email+password, email OTP, a federated social login, collecting a few custom attributes, a terms-of-use checkbox — a user flow is the entire solution. No code, no policy XML, no deployment pipeline. Someone who has never touched the Identity Experience Framework can stand up a working sign-in experience in an afternoon.

**Its blind spot.** User flows are the direct architectural replacement for B2C's *user flows* — they are not a re-implementation of B2C's *custom policies*. If your mental model of "flexible identity flow" was built on years of XML orchestration steps, claims transformations, and technical profiles, that entire toolkit is gone in external tenants. There is no `TrustFrameworkBase.xml` equivalent. What replaces missing flexibility is the narrower custom authentication extensions hook system — a set of specific event listeners, not a general-purpose DSL. Anyone migrating from B2C who assumes "surely there's an equivalent knob somewhere" for a complex custom policy will spend real time hunting for something that isn't there.

### App registration — the credential and contract

**What it is.** The object that gives a client application its identity: a client ID, allowed redirect URIs, platform type (web, SPA, public client, or native-auth-enabled), and a constrained set of API permissions.

**The power move.** It is also where the account-type constraint gets enforced for you: external-tenant app registrations can only be "single tenant." That's not a checkbox you might get wrong — it's the only option, which removes an entire category of misconfiguration that exists in workforce tenants (accidentally leaving an app multi-tenant or open to personal Microsoft accounts).

**Its blind spot.** API permissions are locked down to Microsoft Graph's `offline_access`, `openid`, `User.Read`, plus your own declared "My APIs" scopes — and only an admin can consent on the tenant's behalf. If your instinct, carried over from workforce-tenant habits, is to add arbitrary Graph scopes to a customer-facing app registration, that instinct doesn't transfer here; the whole surface is deliberately narrow because these are customer identities, not employee identities with broad organizational access needs.

### MSAL (browser-redirect) — the client-side handshake

**What it is.** The client library family that implements the OAuth2 authorization-code-with-PKCE flow against the `<tenant-name>.ciamlogin.com` authority.

**The power move.** It handles the entire redirect-and-token-exchange dance for you, including PKCE, and it is the flow with the broadest grant support in external tenants: authorization code, authorization code + PKCE, device code, on-behalf-of, implicit, client credentials (v2.0 apps only). If you're not sure which client-auth approach to reach for, browser-redirect MSAL is the default, not the exception.

**Its blind spot.** Two things trip people up. First, ROPC (resource owner password credentials — the pattern where your own app collects a username and password and exchanges them directly for a token) is not supported in external tenants at all; docs point you at native authentication instead. Second, the authority host is easy to get wrong by muscle memory: it's `<tenant-name>.ciamlogin.com`, not `login.microsoftonline.com` (workforce) and not `<tenant>.b2clogin.com` (B2C). Point MSAL at the wrong host and you get authentication failures that look like a client-config bug when they're actually an authority-string bug. Docs also warn to standardize on a single URL domain (the ciamlogin host or one custom domain, not a mix) — splitting across domains breaks single sign-on.

### Custom authentication extensions — the escape hatch

**What it is.** REST API webhooks the platform calls at specific moments: `TokenIssuanceStart` (right before a token is minted), `OnAttributeCollectionStart` and `OnAttributeCollectionSubmit` (around the sign-up attribute-collection step), and `OnOtpSend` (around one-time-passcode delivery). Your own API responds with data that gets folded back into the flow.

**The power move.** This is how you inject real business logic into an otherwise declarative flow — look up a value in your own system and stamp it into a claim, reject a sign-up based on a rule the built-in flow can't express, customize how an OTP gets delivered. It's genuinely powerful for the narrow set of moments it exposes.

**Its blind spot.** It's a set of hooks, not a general orchestration engine, and it runs under real constraints that will bite a design that doesn't account for them up front: a 2,000 millisecond timeout, a maximum of one retry, and a combined budget of 50 requests per second across every extension in the tenant. That last number matters especially — it's not 50 requests/sec *per extension*, it's a shared tenant-wide ceiling. A design that assumes each extension gets its own throughput budget will start failing silently under load. Also worth knowing precisely: only `TokenIssuanceStart` is available in workforce tenants at all; the other three are external-tenant-only, so an extension pattern that works in one tenant type may not port to the other.

### Native authentication SDKs — the browser-free path

**What it is.** A separate SDK surface (Android/Kotlin, iOS/Swift, macOS/Swift, React/Next.js, Angular, plus a raw REST API) that lets a mobile or SPA client render its own sign-in screens and talk to the identity platform directly, with no browser redirect at all.

**The power move.** For a consumer mobile app where a browser hop breaks the illusion of a native experience, this is the tool that removes it entirely — the sign-in form is your own UI, styled however you want, with no context switch to a system browser.

**Its blind spot.** The tradeoff is explicit and easy to miss until it matters: native authentication supports single sign-on into *embedded web views within the same app* (by injecting the access token into the request header yourself), but it does **not** support cross-app SSO through the system browser. If a product's roadmap includes "sign in once, stay signed in across our other apps," native authentication quietly forecloses that unless you also keep a browser-redirect path available. It's also a registration-time commitment, not a runtime toggle — the app registration needs public client flows allowed, "Enable native authentication" turned on, and declared challenge types, or the SDK simply won't work.

### Migration Policy Analyzer — the honesty check

**What it is.** A free, read-only tool that runs inside an existing Azure AD B2C tenant (under Identity Experience Framework) and reads your custom policies, classifying each detected feature as Available, Custom Development Required, Not Currently Supported, or Architecture Incompatible in external tenants.

**The power move.** It replaces guesswork with an inventory. Before committing engineering time to a B2C-to-External-ID migration, this tool tells you — feature by feature — which parts of your existing setup have a straightforward home in the new model and which parts will need to be rebuilt from scratch or simply can't come along. That's the difference between a scoped migration plan and an open-ended one.

**Its blind spot.** It only analyzes XML custom policies — built-in user flows aren't scanned because they map over directly, so a B2C tenant that never touched custom policies gets nothing useful from this tool (there's nothing to analyze). It's also single-tenant-per-run and English-only, and it requires B2C IEF Policy Administrator or Global Administrator rights to run at all — so it's a planning-phase tool for the tenant owner, not something a downstream engineer can casually kick off.

### Token validator + OIDC discovery — the API's front door

**What it is.** Whatever server-side JWT validation logic your API runs, configured to pull its signing keys and issuer from the external tenant's OIDC discovery document at `https://<tenant>.ciamlogin.com/<tenant-id>/v2.0/.well-known/openid-configuration`, with keys served from a matching `discovery/v2.0/keys` JWKS endpoint.

**The power move.** Point the validator's metadata/authority setting at the ciamlogin discovery document and let it read `issuer` and `jwks_uri` from there dynamically, rather than hardcoding either value. That single habit sidesteps the most common external-tenant integration bug.

**Its blind spot.** That bug, spelled out: a validator left pointed at `login.microsoftonline.com` — the workforce-tenant host, often still there from a copy-pasted config template — will fail with errors like "signature key was not found" or a missing `kid`, because it's fetching the wrong tenant's keys entirely. The fix is almost always "point the authority at the right host," but the error message doesn't say that; it just looks like a broken signature. Separately: never point this same validation logic at a Microsoft Graph token. Graph tokens aren't yours to validate or introspect — only validate tokens minted for your own registered API.

## Choosing under pressure

```mermaid
flowchart TD
    Start(["What are you trying to do right now?"]) --> Q1{"Standard sign-up/sign-in,<br/>no custom logic needed?"}
    Q1 -->|Yes| UF["Use a user flow.<br/>No code, no extensions."]
    Q1 -->|No, need custom logic| Q2{"Does it need to run<br/>during sign-up/token issuance,<br/>reachable in under 2 seconds?"}
    Q2 -->|Yes| CAE["Custom authentication extension.<br/>Mind the 50 req/sec tenant-wide cap."]
    Q2 -->|No, it's a bigger rebuild| Q3{"Coming from B2C<br/>custom policies?"}
    Q3 -->|Yes| MPA["Run Migration Policy Analyzer first.<br/>Get the honest inventory before estimating."]
    Q3 -->|No, greenfield| Design["Redesign the requirement<br/>around what user flows +<br/>extensions can actually do."]

    Start --> Q4{"Building the client app?"}
    Q4 -->|Web or SPA| MSALWeb["Browser-redirect MSAL<br/>against ciamlogin.com"]
    Q4 -->|Mobile, needs custom in-app UI| NativeAuth["Native authentication SDK.<br/>Accept: no cross-app SSO."]
    Q4 -->|Mobile, browser redirect is fine| MSALWeb

    Start --> Q5{"API rejecting valid tokens?"}
    Q5 -->|Yes| Validator["Check the validator's authority/issuer.<br/>Should read from the ciamlogin discovery doc,<br/>not login.microsoftonline.com"]

    classDef tool fill:#2d5f4f,color:#fff,stroke:#1a3d32
    class UF,CAE,MPA,MSALWeb,NativeAuth,Validator tool
```

The single most expensive mistake under pressure is treating this like B2C with a new hostname. If a requirement seems to demand XML-style orchestration, don't go looking for where Microsoft hid the equivalent knob — it isn't hidden, it's gone. The two real levers are user flows (declarative, most cases) and custom authentication extensions (narrow, code-backed hooks at four specific moments). If neither covers the requirement, the requirement needs to change, not the search.

The second most expensive mistake is picking native authentication for its polish and only discovering the cross-app-SSO gap after the product roadmap already promised seamless sign-in across a family of apps. Decide the SSO requirement before picking the client SDK, not after.

## The setup that pays rent

A few small habits, established once, keep paying off for the life of the build:

**Point every server-side validator at the discovery document, never at a hardcoded issuer string.** Configure the metadata/authority URL and let the library resolve `issuer` and `jwks_uri` dynamically. This survives tenant reconfiguration and sidesteps the exact host-confusion bug (`ciamlogin.com` vs. `login.microsoftonline.com`) that produces the most common "signature key was not found" support ticket.

**Decide your SSO requirement before you pick a client SDK, and write it down.** "Does this product need sign-in to carry across multiple apps via the system browser?" is a yes/no question with a real architectural consequence: yes means browser-redirect MSAL somewhere in the stack; no means native authentication is safely on the table. Answering it after the SDK is chosen means re-litigating a decision that's already shipped.

**If there's an existing B2C tenant anywhere in the picture, run the Migration Policy Analyzer before you scope anything.** It costs nothing, it's read-only, and it turns "how much work is this migration" from a guess into a feature-by-feature list. Skipping it means the first real estimate happens after someone has already started porting policies by hand and hit a wall.

**Treat the numeric limits as design constraints, not trivia.** The 50 requests/sec tenant-wide cap on custom authentication extensions, the 2,000 ms extension timeout, the 100-custom-attribute and 250-character-per-attribute ceilings, the exactly-one-sign-out-URL-per-app rule — none of these are edge cases you'll discover gracefully. Read the service-limits reference once, during design, and keep it in view while sketching the extension architecture and the attribute schema.

**Export logs somewhere durable early, don't wait until you need history that's already gone.** The in-portal retention window is seven days, and the older "User Insights" reporting feature is retiring August 31, 2026. If there's any chance of needing sign-in or sign-up history older than a week — for debugging, for compliance, for a post-incident review — wire up log export (Azure Monitor for external tenants) before the day you need it, not after.

## Terms used

- **User flow** — a configuration-driven sign-up/sign-in experience built through the admin UI, with no custom orchestration code.
- **Custom authentication extension** — a REST API webhook the platform calls at a fixed event point (`TokenIssuanceStart`, `OnAttributeCollectionStart`, `OnAttributeCollectionSubmit`, `OnOtpSend`) so your own service can inject logic or data into the flow.
- **Native authentication** — an SDK model that lets a mobile or SPA client render its own sign-in UI and talk to the identity platform directly, without a browser redirect.
- **PKCE** — Proof Key for Code Exchange, an OAuth2 extension that protects the authorization-code flow on clients that can't safely hold a secret (mobile apps, SPAs); mechanics live in the companion web-auth guide, not here.
- **ROPC** — Resource Owner Password Credentials, an OAuth2 grant where the client collects a username/password directly and exchanges them for a token; not supported in external tenants.
- **OIDC discovery document** — the well-known JSON metadata endpoint that publishes an identity provider's `issuer`, `jwks_uri`, and other configuration, so clients and validators don't have to hardcode them.
- **JWKS** — JSON Web Key Set, the published set of public signing keys a token validator uses to verify a JWT's signature.
- **Migration Policy Analyzer** — a read-only tool inside an Azure AD B2C tenant that classifies each custom-policy feature's portability to external tenants.

## Going deeper

- [L02 The External Tenant and the App Registration](./lessons/L02-external-tenant-and-app-registration.md) — how the tenant and its app registrations actually get built, in order.
- [L04 Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix](./lessons/L04-client-wiring-msal-pkce.md) — the full grant-support matrix and PKCE mechanics behind the browser-redirect MSAL entry above.
- [L05 Tokens and API-Side Validation](./lessons/L05-tokens-and-api-validation.md) — the discovery-document and JWKS wiring in full, including the exact failure modes when it's misconfigured.
- [L08 Extensibility: Custom Authentication Extensions and Native Auth](./lessons/L08-extensibility-and-native-auth.md) — the deep dive on the two escape-hatch tools covered above, including the event-listener contract and native auth's SSO tradeoff.
- [L10 Coexistence, Migration, and the Platform Call](./lessons/L10-b2c-coexistence-and-platform-judgment.md) — where the Migration Policy Analyzer fits into an actual B2C-to-External-ID decision.
