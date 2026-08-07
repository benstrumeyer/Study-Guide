# Dictionary

> Every term you'll meet across this guide, defined plainly, alphabetical within groups.

## Products and tenant types

**Microsoft Entra External ID** — Microsoft's current customer identity and access management (CIAM) product name. Reached General Availability on May 15, 2024, and supersedes Azure AD B2C for new customers. It is an umbrella term covering two different tenant configurations (workforce and external), not a single toggle.

**Workforce tenant** — The traditional Entra tenant type used for employees and internal apps. It can also host external partners and guests through B2B collaboration, but it is not built for publishing consumer-facing apps.

**External tenant** — A tenant configuration chosen at creation time, used exclusively for CIAM scenarios: publishing apps to consumers or business customers. This is where user flows, native authentication, and the `ciamlogin.com` endpoint live. "External ID" without qualification usually means this tenant type.

**Azure AD B2C** — Microsoft's prior-generation CIAM product. Not retiring in March 2026 (a commonly repeated error). End of sale to new customers was May 1, 2025; only the Premium P2 tier (and with it ID Protection in B2C) was discontinued March 15, 2026, with P2 tenants auto-switching to P1. Microsoft states it will continue supporting B2C "until at least May 2030." Existing customers are not being forced off a fixed date.

**CIAM** — Customer Identity and Access Management. The category of identity system built for consumer- or business-customer-facing apps (sign-up, sign-in, self-service, scale), as distinct from workforce identity built for employees.

**B2B collaboration** — The mechanism by which a workforce tenant invites external partner or guest users, using guest accounts rather than a separate customer-facing tenant.

**Trial tenant** — A time/scale-limited external tenant used for evaluation, with lower request-rate and object-count ceilings than a production tenant (see Scale section).

**Coexistence period** — The open-ended stretch, per the B2C support timeline, during which Azure AD B2C and Entra External ID both remain viable, supported platforms — not a hard cutover window with a known end date.

## Endpoints and domains

**ciamlogin.com** — The authority host for external tenants, in the form `<tenant-name>.ciamlogin.com`. Docs specify apps in external tenants must always use this format rather than `login.microsoftonline.com`.

**b2clogin.com** — The authority host used by Azure AD B2C tenants (`<tenant>.b2clogin.com`). Not used by external tenants; the two products have separate endpoint families.

**Custom URL domain** — An optional feature letting an external tenant present its own domain instead of the default `ciamlogin.com` host. Confirmed to exist; cost, certificate management, and CDN/Front Door requirements are not verified here.

**SSO session cookie** — The cookie that carries single sign-on state, set on the `ciamlogin.com` host (or the custom URL domain, if configured). Docs warn to use a single URL domain consistently, or SSO breaks because the cookie ends up scoped to the wrong host.

## App registration and roles

**App registration** — The directory object representing a client application in the tenant: its identifiers, redirect URIs, supported account types, and permissions.

**Single-tenant account type** — The only supported account-type setting for app registrations in an external tenant: "Accounts in this organizational directory only." Multi-tenant and personal Microsoft account types are not offered.

**Cloud Application Administrator** — The only Entra role documented as usable for managing apps in external tenants.

## User flows vs. the old B2C model

**User flow** — A configuration-driven (not code-driven) definition of a sign-up or sign-in experience in an external tenant: which identity providers, which fields, which verification steps, assembled through settings rather than an orchestration script.

**Identity Experience Framework (IEF)** — Azure AD B2C's XML-based policy engine for defining custom authentication journeys. It does not exist in external tenants; this is the single biggest architectural break from B2C.

**Custom policy (TrustFrameworkBase.xml)** — A B2C-specific IEF artifact: a hand-authored XML orchestration policy built on a base trust framework file, defining claims transformations and orchestration steps. There is no equivalent construct in external tenants.

**Migration Policy Analyzer** — A free, read-only tool inside the Azure AD B2C tenant (Identity Experience Framework blade) that scans custom policies and classifies each detected feature as Available, Custom Development Required, Not Currently Supported, or Architecture Incompatible. It does not analyze user flows, since those map directly. Runs one tenant at a time, English-only, and requires B2C IEF Policy Administrator or Global Administrator rights.

**Architecture Incompatible** — A Migration Policy Analyzer classification meaning the detected B2C feature has no path onto the external-tenant model at all, not even with custom code.

**Custom Development Required** — A Migration Policy Analyzer classification meaning the detected feature can be rebuilt in an external tenant, but only via custom extension code, not native configuration.

## Extensibility

**Custom authentication extension** — The external-tenant replacement for IEF: a REST API your app hosts that Entra calls at defined points in the auth journey (an "event"), which can inspect or modify the flow.

**Event listener policy** — The tenant-side configuration object that wires a specific event (like `TokenIssuanceStart`) to a specific custom authentication extension endpoint.

**TokenIssuanceStart** — An extension event fired just before a token is issued, allowing claims to be added or modified. The only one of the four documented events also available in workforce tenants.

**OnAttributeCollectionStart** — An external-tenant-only extension event fired before the attribute-collection page is shown during sign-up, allowing the extension to pre-populate or adjust the form.

**OnAttributeCollectionSubmit** — An external-tenant-only extension event fired when the user submits the attribute-collection form, allowing validation or modification before the account is created.

**OnOtpSend** — An external-tenant-only extension event fired around one-time-passcode delivery, allowing custom handling of that step.

**Native authentication** — An external-tenant-only capability letting a mobile or SPA app build fully custom in-app sign-in UI, calling Entra APIs directly instead of redirecting to a browser. Not available in workforce tenants. Supported via MSAL for Android (Kotlin), iOS (Swift), macOS (Swift), React/Next.js, and Angular, plus a raw REST API.

**Challenge types** — A declared setting in the app registration/config for native authentication specifying which authentication methods (e.g., password, OTP) the app is prepared to handle. Native auth will not function correctly if challenge types aren't declared alongside enabling the feature.

**Embedded web view SSO** — The form of single sign-on native authentication does support: injecting the access token into the `Authorization` header of requests made from an embedded web view inside the app. Distinct from and narrower than cross-app SSO through the system browser, which native authentication does not support.

## Protocols and grants

**MSAL.js v5.x** — The current major version line of Microsoft's JavaScript auth library (`@azure/msal-browser`, `@azure/msal-react`) as of this writing. Exact patch versions are not pinned here; MSAL.js v1 (`msal`) is legacy with its own migration guide.

**Authorization code + PKCE** — The OAuth 2.0 authorization code grant extended with Proof Key for Code Exchange, used to secure public clients (SPAs, mobile apps) that cannot hold a client secret. Supported in external tenants.

**ROPC (resource owner password credentials)** — An OAuth grant where the app collects the user's username and password directly and exchanges them for a token. Not supported in external tenants; docs direct mobile apps toward native authentication instead. This is a real capability gap versus B2C, not an oversight to route around casually.

**Device authorization grant** — An OAuth flow for input-constrained devices (e.g., a TV) where the user authenticates on a second device using a displayed code. Supported in external tenants.

**On-behalf-of flow** — An OAuth flow where a middle-tier API exchanges a token it received from a client for a new token to call a downstream API, on behalf of the same user. Supported in external tenants.

**Client credentials grant** — An OAuth flow for app-only (no user) access, using the app's own credentials. Supported in external tenants, but only for v2.0 applications.

## Tokens

**ID token** — A token (JWT) asserting who the user is, intended for the client application to read, not for calling APIs.

**Access token** — A token (JWT) the client presents to an API to prove it's authorized to call it on the user's (or app's) behalf.

**Refresh token** — A long-lived credential used to obtain new access/ID tokens without the user re-authenticating. B2C-specific refresh-token lifetime and rotation behavior is not confirmed to carry over to external tenants; don't assume parity.

**Audience (aud)** — The token claim identifying which API or app the token was minted for. An API must verify this matches itself before trusting the token.

**Scope** — A string identifying a unit of permission being requested or granted (e.g., access to a particular API capability).

**OIDC discovery document** — The well-known JSON metadata document (`/.well-known/openid-configuration`) an OpenID Connect provider publishes, listing its endpoints, supported claims, and signing-key location. For an external tenant it lives under the `ciamlogin.com` host.

**jwks_uri** — The URL, found in the discovery document, where the provider publishes its current signing keys (as a JWKS) so token signatures can be verified.

**kid (key ID)** — A header field on a signed token identifying which key (from the JWKS) was used to sign it. A validator pointed at the wrong discovery document typically fails here with a "signature key was not found" error.

**issuer (iss)** — The token claim naming the authority that issued it. The exact literal format for external tenants is not settled in first-party docs here (subdomain vs. tenant-ID form, trailing slash); the safe engineering instruction is to read `issuer` from the discovery document rather than hardcode a string.

## Claims and attributes

**Claims mapping** — Configuring which underlying user or directory attributes get surfaced as which named claims in an issued token.

**Claims transformation** — Applying a transformation (formatting, combining, deriving) to a value before it appears as a claim.

**Custom claims provider** — A mechanism for sourcing a claim's value from an external system rather than the directory itself.

**Attributes & Claims** — The external-tenant configuration surface (part of a user flow) where optional claims and custom attribute inclusion are set up.

**Optional claims** — Additional claims an app can request be included in its tokens beyond the default set, configured through Attributes & Claims in external tenants.

**Group claim (object ID only)** — In external tenants, a token's group membership claim is limited to group object IDs; group names and `sAMAccountName`-style values are not available, unlike some workforce scenarios.

**Directory extension attribute** — The underlying mechanism external tenants use to store custom, non-default properties on a user object.

**Custom user attribute** — A directory extension attribute exposed and collected through a sign-up user flow. Limits: 100 custom attributes per user, 250-character limit per attribute value.

**revokeSignInSessions** — An operation that invalidates a user's existing sign-in sessions/refresh tokens, forcing re-authentication. Works the same in external tenants as in workforce tenants.

**Terms-of-use checkbox attribute** — How ToU consent is implemented in external tenants: a required single-select checkbox custom attribute on the sign-up page. There is no separate ToU-policy feature like B2C's.

## Authentication methods, federation, and access control

**Email one-time passcode (OTP)** — A code emailed to the user for sign-in, sign-up, password reset, or as an MFA factor. Confirmed for all of those uses in external tenants.

**Passkey / FIDO2** — A phishing-resistant, device-bound credential. Available in external tenants for sign-in and MFA, but not for sign-up.

**Self-service password reset (SSPR)** — User-initiated password reset without help-desk involvement. In external tenants, limited to email OTP or SMS as the verification method (workforce tenants allow choosing up to two methods from a broader set).

**Federated identity provider** — An external identity system a user can sign in with instead of a local password. Confirmed built-in options for external tenants: Google, Facebook, Apple, Microsoft personal account (via OIDC), and Microsoft Entra ID federation. The much longer B2C social-provider list (Amazon, GitHub, LinkedIn, X, WeChat, Weibo, etc.) does not carry over to external tenants as built-in connectors.

**Generic OIDC federation** — Connecting an arbitrary OpenID Connect-compliant provider as a federated identity source, used as the path for providers external tenants don't have a built-in connector for.

**SAML / WS-Fed federation** — Federating with a SAML or WS-Federation identity provider. SAML/WS-Fed federation is supported for sign-in and sign-up in external tenants, but SAML artifact binding and inbound SAML encryption specifically are documented as not yet available, and WS-Federation as a full protocol has no external-tenant equivalent yet.

**Conditional Access** — Policy-based access control (require MFA, block access, etc.) based on signals like device or location. In external tenants it's a strict subset of the workforce version: assignment can only include-all/exclude specific users or groups (no positive group targeting); conditions are limited to device platform and location (no sign-in or user risk); grant controls are limited to block, require MFA, require password reset; session controls are limited to sign-in frequency and persistent browser session; terms-of-use CA policies aren't available.

**Persistent browser session** — A Conditional Access session control governing whether the browser stays signed in across sessions. In external tenants this is also the only way to change the default "Stay signed in?" prompt behavior — there's no separate workforce-style tenant toggle for it.

**Sign-in frequency** — A Conditional Access session control setting how often a user must re-authenticate, one of the two session controls available in external tenants.

**Microsoft Entra ID Protection** — Risk-based sign-in and user-risk detection and remediation. Not available in external tenants at all (this is also why Conditional Access there has no risk-based conditions).

**Microsoft Entra ID Governance** — Identity governance capabilities (access reviews, entitlement management, lifecycle workflows). Not available in external tenants.

## Migration and comparison vocabulary

**Migration Policy Analyzer** — see Extensibility/User-flows section above.

**Architecture Incompatible / Custom Development Required** — see above.

## Scale, cost, and operations

**Monthly active user (MAU) billing** — The External ID/B2C pricing model, billed per unique active user per month. Workforce tenants bill MAU only for B2B guest users (`UserType=Guest`); external tenants bill MAU for all users regardless of role or type — a materially different cost shape.

**HSC (high-scale) mode** — An external-tenant deployment mode built for very large directories. It trades away capability: advanced Microsoft Graph directory queries (filter, sort, count, search, transitive membership), delta queries, and SCIM outbound provisioning are all unsupported in HSC mode regardless of directory size. Standard mode supports these up to 15 million directory objects.

**Delta query** — A Graph API pattern for retrieving only the objects that changed since a prior query, instead of a full re-read. Unsupported in HSC mode.

**SCIM outbound provisioning** — Automatically provisioning/deprovisioning accounts in downstream systems using the SCIM protocol. Unsupported in HSC mode.

**Service limits** — The documented hard ceilings governing an external tenant's operation (see next several entries).

**Tokens-per-second budget** — The effective token-issuance rate an external tenant can sustain, computed as `200 / requests-consumed`, where sign-up consumes 6 request-units, sign-in 4, password reset 4, and email OTP adds 2. Derived from the flat 200 requests/sec per-tenant ceiling.

**Trial tenant** — see Products section above; carries lower rate (20 req/sec) and object (10,000, non-extendable) limits than production.

**Azure Monitor for external tenants** — The (preview) mechanism for exporting external-tenant logs to Azure Monitor for longer retention and analysis, given the short native log retention window.

**Sign-up logs (preview)** — A log category that exists only in external tenants, capturing sign-up events specifically.

**User Insights retirement** — "Reports for application user activity" (User Insights) is retiring August 31, 2026, with documented migration guidance; it should not be presented as a durable long-term monitoring solution.

## Definitions carried in but belonging to protocol-level material

Note: general OAuth2/OIDC/PKCE mechanics (the protocol itself, independent of Entra) belong to the companion `web-auth` guide, not repeated in full here. The Entra-specific facts that matter for this guide are the grant-support matrix, the `ciamlogin.com` authority, ROPC's absence in external tenants, and the discovery/JWKS wiring described above.

## Going deeper

- [L01 Two Products, One Platform: Workforce vs External Identity](./lessons/L01-workforce-vs-external-tenants.md)
- [L02 The External Tenant and the App Registration](./lessons/L02-external-tenant-and-app-registration.md)
- [L03 User Flows: Sign-Up and Sign-In You Configure, Not Code](./lessons/L03-user-flows-signup-signin.md)
- [L05 Tokens and API-Side Validation](./lessons/L05-tokens-and-api-validation.md)
- [L08 Extensibility: Custom Authentication Extensions and Native Auth](./lessons/L08-extensibility-and-native-auth.md)
- [L09 Scale, Limits, Cost, and Operating the Tenant](./lessons/L09-scale-limits-and-operations.md)
- [L10 Coexistence, Migration, and the Platform Call](./lessons/L10-b2c-coexistence-and-platform-judgment.md)
