Entra External Id Ciam. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/high-level-lesson.md)
5. [Workforce Vs External Tenants](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/lessons/L01-workforce-vs-external-tenants.md)
6. [External Tenant And App Registration](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/lessons/L02-external-tenant-and-app-registration.md)
7. [User Flows Signup Signin](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/lessons/L03-user-flows-signup-signin.md)
8. [Client Wiring Msal Pkce](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/lessons/L04-client-wiring-msal-pkce.md)
9. [Tokens And Api Validation](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/lessons/L05-tokens-and-api-validation.md)
10. [Attributes And Claims](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/lessons/L06-attributes-and-claims.md)
11. [Idps Methods Mfa Conditional Access](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/lessons/L07-idps-methods-mfa-conditional-access.md)
12. [Extensibility And Native Auth](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/lessons/L08-extensibility-and-native-auth.md)
13. [Scale Limits And Operations](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/lessons/L09-scale-limits-and-operations.md)
14. [B2c Coexistence And Platform Judgment](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/lessons/L10-b2c-coexistence-and-platform-judgment.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/entra-external-id-ciam/dictionary.md)


Part 1. Index.

Microsoft Entra External ID & CIAM.
Customer identity (CIAM) on Microsoft Entra External ID, and its relationship to the older Azure AD B2C.

The ladder.
Two Products, One Platform: Workforce vs External Identity, External ID is an umbrella over two tenant configurations chosen at creation time; plus Azure AD B2C's real, widely mis stated status.
The External Tenant and the App Registration, Getting the ciamlogin authority, the forced single tenant account type, and the restricted permission surface right before anything else.
User Flows: Sign Up and Sign In You Configure, Not Code, The configured journey model, and the disappearance of the Identity Experience Framework and XML custom policies.
Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix, Connecting SPA, web, and mobile clients with MSAL v5.x, and knowing exactly which OAuth2 grants an external tenant honors.
Tokens and API Side Validation, ID vs access vs refresh tokens, and pointing the API validator at the ciamlogin discovery document instead of hardcoding an issuer.
Attributes, Claims, and What Ends Up in the Token, Directory extension attributes and their hard limits, plus the two claim customization deltas from workforce.
Identity Providers, Authentication Methods, MFA, and Conditional Access, The real external tenant methods matrix, the shortened federation list, and the strict Conditional Access subset.
Extensibility: Custom Authentication Extensions and Native Auth, Event driven REST hooks with hard latency and rate budgets, and the in app UI escape hatch that costs you browser SSO.
Scale, Limits, Cost, and Operating the Tenant, Throughput arithmetic, object ceilings, HSC mode's capability tradeoff, seven day logs, and all users MAU billing.
Coexistence, Migration, and the Platform Call, Reading the Migration Policy Analyzer as a scoping instrument, designing coexistence, and marking the edges of the map honestly.

Reference.
Rubric, rate yourself 1 10
Concepts, the route up
Dictionary, every term
Tools, the instrument panel
Debug, the debugging playbook
High level lesson, the whole guide as one standalone file


Part 2. Rubric.

Microsoft Entra External ID & CIAM, Rubric.

Customer identity is not "the same login you built for employees, pointed at the public." It is a different product surface with a different tenant type, a different authority host, a different extensibility model, a different pricing meter, and a different set of things it flatly cannot do. Microsoft Entra External ID reached general availability on May 15, 2024 and supersedes Azure AD B2C for new customers, but the two are not the same system with a new logo, and the gap between them is where most engineering time goes.

This rubric maps the climb from "I got a sign in button to work" to "I can choose the platform, size it, secure it, and defend the choice to an architecture review." Rate yourself on what you can do reliably against a real tenant under real constraints, not on what you have read once. Two rules run through every level: the protocol mechanics (OAuth2, OIDC, PKCE, JWT verification) belong to web auth, this guide teaches what Entra does with them, and check current limits and preview status against Microsoft Learn before you commit a design, because this product surface is still moving.

Honest signals you are stuck between levels.

Stuck between 1 and 2, You can define "external tenant" but you created your app in the workforce tenant anyway, or you are trying to make one tenant serve both employees and customers. Signal: you keep asking "how do I switch this tenant to external?"

Stuck between 2 and 3, Your app registration exists but sign in never completes, and your first instinct is to change code rather than read the authority host in the request URL. Signal: login.microsoftonline.com appears anywhere in your config.

Stuck between 3 and 4, The hosted user flow works in a browser but you cannot get MSAL to complete a flow in your own app, and you are experimenting with grant types semi randomly. Signal: you tried ROPC "just to test the credentials" and are confused that it fails.

Stuck between 4 and 5, Login works, the API returns 401, and you are inspecting the token payload in jwt.io looking for something wrong with the token rather than something wrong with the validator's metadata endpoint. Signal: you sent the ID token to your API, or you sent a Graph token to your API.

Stuck between 5 and 6, You can validate tokens but every new product requirement ("store their plan tier", "show their org name") turns into a custom attribute, and you are approaching the 100 attribute or 250 character wall. Signal: you are trying to put a JSON blob in a directory extension.

Stuck between 6 and 7, You promise a stakeholder a login method or a Conditional Access rule that turns out not to exist in external tenants, SMS sign in, LinkedIn login, group targeted policies, risk based MFA. Signal: your security design was written from workforce or B2C documentation.

Stuck between 7 and 8, You reach for a custom authentication extension for everything, and your endpoint occasionally takes 3 seconds. Signal: you cannot state your extension's p99 latency, or you did not know the tenant wide 50 req/sec ceiling is shared across all extensions.

Stuck between 8 and 9, The system works beautifully in dev and falls over in a launch spike, or an incident happens and the logs you need aged out. Signal: you cannot do the tokens/sec arithmetic without looking it up, or you discovered the seven day retention during an investigation.

Stuck between 9 and 10, You can operate the platform but the platform choice was made for you, and when asked "should we migrate from B2C?" you answer with a feature list rather than a scoped plan with an interpretation of the analyzer output, a coexistence design, and an honest statement of what is unresolved. Signal: you have repeated a retirement date you did not verify.

See also: Concepts, the route up web auth for OAuth2/OIDC/PKCE/JWT mechanics authorization multi tenancy azure


Part 3. Concepts.

Microsoft Entra External ID & CIAM, Concepts.

The route up.

Most engineers arrive at Entra External ID from one of two directions, and both directions mislead. If you come from workforce Entra ID, you assume the familiar host, the familiar Conditional Access, the familiar Graph permissions, and every one of those assumptions is subtly wrong in an external tenant. If you come from Azure AD B2C, you assume custom policies, a long list of social identity providers, and ROPC for your mobile app, and none of those exist here. The fastest way up is therefore to learn this product as its own thing, anchored on the small set of facts that differ, rather than as a delta from something you already know.

The ladder below is ordered by dependency, not by the shape of the docs. You start with the product/tenant distinction because everything downstream is a consequence of it. You get an app registration right before you touch a user flow, because a wrong authority host makes every later symptom unreadable. You wire a client before you customize claims, because you cannot see a claim you cannot obtain. You reach the security posture (methods, MFA, Conditional Access) before extensibility, because most of what people try to build with extensions is either already a setting or genuinely impossible. Scale and cost come late but not last, they are what turn a working integration into a system. And the top rung is judgment: coexistence with B2C, the migration call, and knowing which parts of this documentation set are still unsettled.

One boundary is deliberate throughout: OAuth2, OIDC, PKCE, and JWT verification mechanics live in web auth. This guide never re teaches what a code verifier is. It teaches which grants Entra will honor, what host it lives on, and what its tokens actually contain.
Beginner Two Products, One Platform: Workforce vs External Identity.

Cluster: "External ID" is an umbrella over two tenant configurations, and B2C's real status.

Handle: The tenant type is a birth decision, not a setting.

Microsoft Entra External ID went generally available on May 15, 2024 as Microsoft's customer identity (CIAM) offering, superseding Azure AD B2C for new customers. But the name covers two genuinely different scenarios, separated by tenant configuration: a workforce tenant holds employees and internal apps and admits external partners as guests through B2B collaboration; an external tenant exists "exclusively for External ID scenarios where you want to publish apps to consumers or business customers." That choice is made when the tenant is created. There is no switch that converts one into the other, and there is no clever way to make one tenant serve both audiences well. Understanding this single fork prevents the most expensive early mistake in the whole domain, building your customer app in the wrong tenant and discovering it three sprints later.

The second thing to lock down at this rung is Azure AD B2C's actual status, because the internet is loudly wrong about it. Secondary sources, blogs, aggregators, AI summaries, widely assert that "B2C tenants retire March 15, 2026." That is false. The official B2C FAQ says: May 1, 2025 was end of sale (no new customers; existing customers continue using the product); March 15, 2026 discontinued only the Premium P2 tier, with P2 tenants auto switching to P1 and ID Protection going away in B2C tenants; and Microsoft will "continue supporting Azure AD B2C until at least May 2030." The P2 retirement and the end of sale are officially separate topics, and the P2 retirement does not touch workforce tenants at all. Getting this right is not pedantry, it is the difference between a calm migration plan and a panic project.

Do this: Write two paragraphs from memory, one describing what an external tenant is for, one stating B2C's three dates and what each actually means. Then find one blog post claiming B2C retires in March 2026 and write the correction.
Beginner The External Tenant and the App Registration.

Cluster: The authority host, the single tenant constraint, and the restricted permission surface.

Handle: Get the host right and half the future bugs never happen.

The authority for an external tenant is, not workforce's login.microsoftonline.com, and not B2C's. Microsoft's docs say apps in external tenants must always use that format. This matters beyond aesthetics: the SSO session cookie is set on that host (or on your custom URL domain), so mixing hosts across your apps silently breaks single sign on. Use exactly one URL domain across the estate.

App registration in an external tenant is deliberately narrow, and the narrowness is the lesson. Supported account type is always "Accounts in this organizational directory only (single tenant)", multi tenant and personal MSA options simply are not offered, which surprises anyone porting a workforce app registration mentally. Platforms available are public client (mobile/desktop), Web, SPA, plus native authentication for mobile and SPA. API permissions are restricted to Microsoft Graph offline access, openid, and User.Read, plus delegated permissions on your own My APIs, so a customer facing app registration is not the place to accumulate Graph scopes, and only an admin can consent on behalf of the org. The role that administers apps here is Cloud Application Administrator. Redirect URIs cap at 100 per app; sign out URLs cap at exactly one. None of this is arbitrary, it is Microsoft narrowing the blast radius of an app registration that faces the public internet.

Do this: Create an external tenant, register a SPA, and record in a file: the exact authority URL you will use, the account type you were forced to pick, every API permission available to you, and your one sign out URL. Then deliberately point a test client at login.microsoftonline.com and write down the exact error, so you recognize it forever.
Novice User Flows: Sign Up and Sign In You Configure, Not Code.

Cluster: The configured journey, and the disappearance of the Identity Experience Framework.

Handle: There is no orchestration engine here, and that is the design.

An external tenant gives you user flows: wizard driven sign up, sign in, and password reset journeys where you choose the identity providers, the attributes collected at sign up, and the branding, then associate applications with the flow. That is the whole authoring surface for the journey itself. This is the single biggest architectural discontinuity from Azure AD B2C, and it deserves to be learned as a fact about the product rather than discovered as a missing feature: the Identity Experience Framework and its XML custom policies do not exist in external tenants. There is no TrustFrameworkBase.xml, no orchestration steps, no claims transformation DSL, no technical profiles to chain. If your mental model of "customizing login" is "edit the policy XML," you must replace it now, because everything at rung 8 depends on you having internalized that extensibility is now event driven REST rather than declarative orchestration.

A related default to learn early because it confuses people in QA: the "Stay signed in?" prompt appears by default in external tenants, and the only way to change or suppress it is the persistent browser session Conditional Access control, not the workforce style tenant toggle you may have used before. This is a small thing that previews the shape of the whole product: fewer knobs, and the ones that remain live in different places than you expect.

Do this: Build a sign up/sign in user flow, associate your app, and run through sign up, sign in, and password reset end to end in a private window. Write down every screen the user saw and mark each element as configurable, brandable, or fixed.
Novice Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix.

Cluster: Which grants exist here, which do not, and how MSAL is configured against ciamlogin.

Handle: The grant matrix is short, know it cold instead of guessing.

With a working user flow, you connect real clients. MSAL.js is on the v5.x major line; say "v5.x" rather than pinning patch versions, and treat MSAL.js v1 (msal) as legacy with a published migration path. The protocol mechanics, how authorization code + PKCE works, why state exists, what a public client is, are web auth's job. What belongs here is the matrix of what an external tenant will actually honor: OpenID Connect ✅, authorization code ✅, authorization code + PKCE ✅, device authorization ✅, on behalf of ✅, implicit ✅, client credentials ✅ (v2.0 applications only), and ROPC ❌, not supported.

That last one is a real break from B2C and it changes mobile architecture. Teams that used resource owner password to build a fully in app login screen cannot do that here; Microsoft directs them to native authentication instead (rung 8). Accept the browser delegated redirect flow as the default and treat in app UI as a deliberate, cost bearing choice rather than the obvious one. When something fails at this rung, read the request URL before you read your code: nearly every early failure is a wrong authority host, an unregistered redirect URI, or a grant the tenant does not support.

Do this: Wire one SPA and one confidential web app to the same tenant. In a table, list all eight grants above, mark supported/unsupported, and for each supported one write the single sentence describing when you would choose it. Then attempt ROPC and record the failure so it is memory rather than trivia.
Intermediate Tokens and API Side Validation.

Cluster: Three token types with three jobs, and pointing the validator at the right metadata.

Handle: Read issuer and jwks uri from the discovery document, never hardcode them.

Three tokens come back and they are not interchangeable. The ID token is proof of authentication for your client: its audience is your client ID, and sending it to your API is a category error. The access token is a bearer credential minted for a specific API audience with specific scopes, that is the one your API validates. The refresh token exists only to obtain new tokens and must never reach your API. Half the 401s in this stack come from sending the wrong one of the three.

On the API side, the correct engineering instruction is precise: point your validator's metadata/authority at the external tenant's discovery document, with keys at, and let it read issuer and jwks uri from there. Do not paste a literal issuer string into config: first party sources disagree on the exact form (subdomain vs GUID in the host, trailing slash or not), so a hardcoded issuer is a bug waiting for a docs update. The signature failure mode to memorize is a validator still pointed at login.microsoftonline.com, which produces "signature key was not found" or missing kid errors, the token is fine, the metadata is wrong. One more hard rule with no exceptions: validate only tokens minted for your own API; never validate or introspect Microsoft Graph tokens. Finally, do not port B2C's token lifetime folklore (rolling refresh tokens, revocation skew) into External ID, those behaviors are documented for B2C specifically and are not confirmed to carry over.

Do this: Fetch the discovery document for your tenant with curl and read out issuer, jwks uri, and the supported response types. Configure an API to validate access tokens using only that URL, then break it on purpose by swapping the authority to login.microsoftonline.com and record the exact error text.
Intermediate Attributes, Claims, and What Ends Up in the Token.

Cluster: Directory extension attributes, their limits, and the two claim deltas from workforce.

Handle: The directory holds identity; your database holds the profile.

Now that you can obtain and validate a token, you can shape what is in it. External tenants model custom user data as directory extension attributes: you define a custom user attribute and add it to the sign up user flow so it is collected at registration. The limits are the design constraint, 100 custom attributes per user and a 250 character string limit per attribute. Those numbers are small on purpose. They are a signal that the directory is for identity critical, claim worthy facts, and that your product's actual customer profile (preferences, addresses, order history, anything that grows) belongs in your own database keyed by the immutable user identifier from the token. Engineers who miss this signal end up trying to serialize JSON into a 250 character extension.

Token customization itself is largely at parity with workforce: claims mapping, claims transformation, custom claims provider, configurable token lifetimes, and session/token revocation via revokeSignInSessions all behave the same. Two deltas are worth memorizing. Optional claims must be configured through Attributes & Claims rather than the workforce path, and group claims carry only the group object ID, no group names, no sAMAccountName, so any authorization logic that pattern matches on group names must be rewritten to resolve GUIDs. Two more practical notes: terms of use consent is implemented as a required single select checkbox attribute on the sign up page, because there is no ToU policy feature and no ToU Conditional Access policy; and groups and application role support in external tenants is documented as still being phased in, so treat it as partial and verify current status before designing authorization around it. If your authorization model is nontrivial, pair this rung with authorization and keep the token claims thin.

Do this: Define one custom attribute, collect it at sign up, and get it into an access token. Then write a one page data placement memo: which fields live in the directory, which live in your database, and the rule you will apply to future requests.
Advanced Identity Providers, Authentication Methods, MFA, and Conditional Access.

Cluster: The real methods matrix, the shortened IdP list, and the Conditional Access subset.

Handle: Write the security design from the external tenant matrix, never from workforce or B2C memory.

This is where promises get made to stakeholders, so it is where accuracy pays most. The confirmed authentication methods in external tenants: email + password (sign in and sign up); email one time passcode (sign in, sign up, password reset, and MFA); SMS, MFA only, not a primary sign in or sign up method; and passkey/FIDO2, sign in and MFA, not sign up. Federation for both sign in and sign up covers Google, Facebook, Apple, Microsoft personal account (via OIDC), Microsoft Entra ID federation, generic OIDC, and SAML/WS Fed. Notice what is absent: B2C's long built in social list, Amazon, GitHub, LinkedIn, X, QQ, WeChat, Weibo, does not carry over. Generic OIDC or SAML federation is the path if you need one of those, and that is engineering work, not a checkbox. Self service password reset is likewise narrower: email OTP or SMS only, where workforce allows two methods from the full set.

Conditional Access in external tenants is a strict subset and each restriction changes designs. Assignments are include all users, exclude users and groups, there is no positive group targeting, so "require MFA for premium customers only" is not directly expressible. Conditions are limited to device platforms and locations; there is no sign in risk or user risk, because Microsoft Entra ID Protection is not available in external tenants (nor is ID Governance). Grant controls are block access, require MFA, require password reset. Session controls are sign in frequency and persistent browser session, the latter being the only lever on the "Stay signed in?" prompt from rung 3. Terms of use Conditional Access policies are not available, which is why ToU is a sign up checkbox attribute. Design within this envelope, and where the envelope does not reach, push the control into your application rather than pretending the platform has it.

Do this: Write the authentication policy for a real product, primary sign in methods, MFA trigger, password reset, and federation list, using only what the external tenant matrix supports. Then list every requirement you had to push into application code because Conditional Access cannot express it.
Advanced Extensibility: Custom Authentication Extensions and Native Auth.

Cluster: Event driven REST hooks with hard budgets, and the in app UI tradeoff.

Handle: Both escape hatches cost something; name the cost before you use them.

With no IEF, extensibility is custom authentication extensions, REST endpoints Entra calls at specific events. In external tenants the confirmed events are TokenIssuanceStart, OnAttributeCollectionStart, OnAttributeCollectionSubmit, and OnOtpSend; of these only TokenIssuanceStart also exists in workforce tenants, the other three being external tenant only. The limits are not fine print, they are the design: 2,000 ms timeout, maximum 1 retry, 50 requests/sec combined across every extension in the tenant, up to 100 extensions and 249 event listener policies. A 50 req/sec tenant wide ceiling means your extension is a shared resource, and a 2 second timeout means any dependency your endpoint calls (a database, a partner API, a cold serverless function) is inside your budget. Design the timeout path explicitly: what does the user experience when your endpoint is slow? If the answer is "sign in fails," you have coupled your login availability to your slowest downstream service.

The client side escape hatch is native authentication, which is external tenant only and gives fully custom in app sign in UI instead of a browser redirect. It is supported through MSAL for Android (Kotlin), iOS (Swift), macOS (Swift), React/Next.js, and Angular, plus a raw native authentication REST API, and it has two configuration gates people miss: the app registration must have public client flows allowed and "Enable native authentication" set to Yes, and the app config must declare challenge types or the SDK simply will not work. Its decisive tradeoff is SSO: native auth supports SSO into embedded web views (inject the access token via the Authorization header) but does not support cross app SSO through system browsers. That is the reason browser delegated auth stays the default and native auth is the exception you justify, usually because the brand demands a seamless first run screen and the app has no sibling apps to share a session with. Note also that native auth for mobile went GA around October 2024, while the SPA/web variant's GA vs preview status is not confirmed, check before shipping it on the web.

Do this: Build a TokenIssuanceStart extension that adds one claim from your own database. Measure its p99 latency and compare it to the 2,000 ms budget. Then write the failure path answer: what happens to sign in when your endpoint is down, and what you will do about it.
Expert Scale, Limits, Cost, and Operating the Tenant.

Cluster: Throughput arithmetic, object ceilings, HSC mode's tradeoff, and thin observability.

Handle: You can compute whether your launch fits, so compute it.

Customer identity has a load shape workforce identity never sees: a marketing push produces a sign up spike that hits the identity platform before it hits anything else. The numbers are published, so size it with arithmetic. 200 requests/sec per external tenant (20/sec per IP; 20/sec on trial tenants), and token issuance is derived as, where sign up consumes 6, sign in 4, password reset 4, and email OTP adds 2. A launch that is mostly sign ups with email OTP consumes 8 per user, roughly 25 sign ups per second, tenant wide. That is a number you can compare to a marketing forecast in a meeting.

Object limits shape the other axis: 300,000 objects per tenant by default (raisable through support), 10,000 for trial tenants and not extendable, 20 external tenants per subscription, 1000 scopes per app, 100 redirect URIs per app, exactly one sign out URL. HSC (high scale) mode exists for very large directories and trades capability for capacity: advanced Graph directory queries, filter, sort, count, search, transitive membership, plus delta queries and outbound SCIM provisioning are unsupported in HSC mode regardless of directory size, whereas standard mode supports them up to 15 million objects. If your back office depends on Graph queries or SCIM sync, HSC mode is a decision with teeth.

Operationally, plan for less telemetry than you are used to. Log retention in external tenants is seven days; sign up logs (preview) exist only here; provisioning logs are not available; and export runs through Azure Monitor for external tenants (preview). Do not build a monitoring story on User Insights / "Reports for application user activity", it retires August 31, 2026 with documented migration guidance. Finally, the money: workforce tenants bill MAU only for B2B guests, but external tenants bill MAU for every user regardless of role or UserType. Model that against your growth curve. (The 50,000 free MAU figure you may have seen is confirmed for Azure AD B2C only, do not assume it applies to External ID.) Pair this rung with slos and alerting and rate limiting and quotas.

Do this: Take your product's launch forecast and compute peak sign ups/sec and sign ins/sec against the 200 req/sec budget. Then write the observability plan given seven day retention: what you export, where, and how fast you must notice an incident.
Master Coexistence, Migration, and the Platform Call.

Cluster: Reading the Migration Policy Analyzer, designing coexistence, and choosing the platform honestly.

Handle: Judgment here is mostly about scoping unknowns and refusing to invent deadlines.

Two decisions live at the top. The first is greenfield: should this product use External ID at all? Argue it on the real criteria, Microsoft stack gravity and existing Azure spend, the extensibility ceiling you now understand from rung 8, the Conditional Access subset from rung 7, MAU economics from rung 9, and the concrete features documented as having no External ID equivalent yet: QR code authentication, WS Federation, SAML artifact binding, inbound SAML encryption, and CAPTCHA on sign in. Passkeys are not on that list, they are available for sign in and MFA, and repeating that stale claim damages your credibility. Against Auth0, Okta CIC, Cognito, or Firebase, External ID wins on integration and loses on journey customization; say that plainly.

The second decision is an existing B2C estate. Microsoft ships a Migration Policy Analyzer, found inside the B2C tenant under Identity Experience Framework. It is read only, free, custom policies only (user flows are not analyzed because they map directly), single tenant per run and English only, and requires B2C IEF Policy Administrator or Global Administrator. It classifies each detected feature as Available, Custom Development Required, Not Currently Supported, or Architecture Incompatible. Treat it as a scoping instrument, not a verdict: Custom Development Required is your rung 8 extension backlog, and Architecture Incompatible is where a product conversation replaces an engineering one. Then design coexistence, two authorities live at once, a user and credential migration path, and a cutover with a rollback, rather than a flag day.

The final piece of judgment is epistemic. Say what is known: end of sale May 1, 2025; P2 discontinued March 15, 2026; support "until at least May 2030." Say what is not known and refuse to fill it in: no first party source states a forced migration deadline for existing B2C tenants, "at least May 2030" is a floor rather than an end date, the exact iss claim string is unresolved across sources, Enterprise Applications/SSO in external tenants may still carry preview labels, the free MAU allowance for External ID is unconfirmed, group and app role parity is in flux, and refresh token lifetime behavior is documented for B2C rather than for external tenants. An architect who marks the boundary of the map is more trustworthy than one who draws coastline from memory.

Do this: For a real or imagined B2C estate, run (or simulate) the analyzer and produce a three page memo: the four verdict buckets with items in each, a coexistence design, a cost model using external tenant MAU billing, and an explicit "what we do not know and how we will find out" section.

See also: Rubric web auth (OAuth2/OIDC/PKCE/JWT mechanics) authorization multi tenancy azure threat modeling


Part 4. High Level Lesson.

Microsoft Entra External ID & CIAM.
A standalone mini course on Microsoft's customer identity platform: what it is, how it differs from workforce identity and from its predecessor Azure AD B2C, how to wire a client and validate tokens, and how to reason about its limits.

Tier: Reference / applied
Lesson handle: entra external id ciam/high level lesson

Part 1, Two Products, One Platform: Workforce vs External Identity.

Intuition.

Think of a large office building with two separate entrances. One entrance is for employees, badge readers, HR managed accounts, a security desk that already knows everyone's name because IT typed it in. The other entrance is for the public, a lobby designed for millions of strangers to walk in, register themselves, prove who they are with a driver's license or a passkey, and get a visitor badge that lets them use exactly the services they signed up for.

Both entrances lead into the same building, the same underlying Microsoft Entra platform, the same directory technology, largely the same protocols (OpenID Connect, OAuth 2.0). But the lobby experience, the badge issuing rules, and even which doors are unlocked once you're inside are configured completely differently depending on which entrance you walked through. That configuration choice is made once, at the front door, when the building (tenant) is built. You don't retrofit an employee lobby into a public one.

What's actually happening.

Microsoft Entra External ID is the current name for Microsoft's customer identity and access management (CIAM) product. It reached General Availability on May 15, 2024, after a public preview that began in May 2023. It is the modern replacement for Azure AD B2C when you're building a new customer facing identity system today.

"External ID" is not itself a single product mode, it's an umbrella term covering two genuinely different scenarios, and the thing that distinguishes them is tenant configuration, decided at tenant creation time, not a runtime toggle you flip later:
Workforce tenant, this is the traditional Entra ID tenant used for employees and internal applications. When a workforce tenant needs to let external partners, vendors, or contractors in, it uses B2B collaboration, guest accounts layered onto the same employee directory.
External tenant, a tenant created specifically and exclusively for CIAM scenarios: publishing applications to consumers or business customers who are not part of your organization. This is the tenant type this guide is mostly about, because it's the one that replaces Azure AD B2C.

Why does this distinction matter so much? Because almost every fact in this guide, which authentication methods are available, which grants work, what Conditional Access can do, whether Identity Protection exists, how attributes work, depends on which of these two tenant types you're standing in. A feature can be fully supported in a workforce tenant and simply not exist in an external tenant, or vice versa (native authentication, covered in Part 8, is external tenant only). Treating "Entra External ID" as one feature list is the single most common source of confusion, it's actually two feature lists that happen to share a brand name and a lot of underlying plumbing.

The workflow (copy this).

When you're deciding which tenant type a new project needs, ask in this order:
Who logs in? If the answer is "our employees, plus maybe some external partners who need access to internal tools," that's workforce + B2B. If the answer is "the public, or our business customers," that's an external tenant.
Do you need XML custom policies / Identity Experience Framework? If yes, you are not going to get that in an external tenant, that architecture doesn't exist there at all (see Part 3). That's a hard constraint, not a preference.
Do you need Conditional Access features like sign in risk, user risk, or positive group targeting? Those live only in workforce tenants with Identity Protection. External tenants have a deliberately trimmed Conditional Access surface.
Do you need native, fully custom in app sign in UI on mobile or SPA, without a browser redirect? That's native authentication, and it's external tenant only.

Once you know the tenant type, everything downstream, app registration options, available grants, attribute model, extensibility model, follows from that choice.

Produce the artifact.

Nothing to build yet in Part 1, this is the map, not the territory. The artifact you should have in your head by the end of this section is a two column mental table: "workforce tenant can do X" vs "external tenant can do Y," which the rest of this guide fills in column by column.

Pitfalls.
Assuming External ID is "B2C but renamed." It shares lineage and some concepts, but the external tenant has a materially different architecture (no IEF), a different endpoint host, a different grant matrix, and a different Conditional Access surface. Treat it as a related but distinct product.
Assuming you can convert a workforce tenant into an external tenant later, or vice versa. The tenant type is set at creation and the feature surfaces diverge too much to bolt one onto the other after the fact, plan the tenant type up front.
Reading a feature in Microsoft's docs and not checking which tenant type the page is scoped to. Many docs pages explicitly say "in external tenants" or "in workforce tenants", that qualifier is not filler, it's the whole point.

Terms used.
CIAM, Customer Identity and Access Management; identity systems built for external end users (consumers or business customers) rather than employees.
Workforce tenant, an Entra tenant configured for employees and internal apps, with guest access handled through B2B collaboration.
External tenant, an Entra tenant configured exclusively for CIAM: publishing apps to consumers or business customers.
B2B collaboration, the workforce tenant mechanism for inviting external users in as guest accounts within the same directory.
General Availability (GA), Microsoft's designation that a product has exited preview and is fully supported for production use; External ID reached GA May 15, 2024.

Going deeper.

Continue to Part 2 for how an external tenant and its app registrations are actually structured, or jump to Part 10 if you're deciding whether to build new on External ID or keep an existing Azure AD B2C system running.

Part 2, The External Tenant and the App Registration.

Intuition.

An external tenant is like a standalone retail storefront your company opens specifically to serve the public, separate books, separate staff badges, separate rules about who's allowed behind the counter, even though it's owned by the same parent company as the corporate headquarters (your workforce tenant). Inside that storefront, every "till" (application) you register has to follow the storefront's rules, not headquarters' rules. You can't register a till that also serves headquarters transactions, this storefront model is retail only.

What's actually happening.

Once you've decided you need an external tenant (Part 1), two structural facts define how you build inside it.

First, app registrations in external tenants are constrained. Every app registration must use the account type "Accounts in this organizational directory only (single tenant)." There is no multi tenant option and no personal Microsoft account option inside an external tenant app registration, those are simply not available choices. Supported platform types are public client (mobile/desktop), Web, SPA, plus native authentication configurations for mobile and SPA apps.

Second, API permissions are restricted. An app registered in an external tenant can only request Microsoft Graph's offline access, openid, and User.Read scopes, plus delegated permissions you've defined yourself under "My APIs" (your own registered API's exposed scopes). You cannot go add arbitrary Microsoft Graph scopes, like broad directory read or mail scopes, to a customer facing app the way you might in a workforce tenant. And only an administrator can consent to permissions on behalf of the organization; there's no end user "keep clicking accept" pattern for expanding what an app can touch. This is a deliberate narrowing: external tenants assume the app is customer facing, so the blast radius of what it can request is kept small by design.

Third, only one Entra role is relevant for managing these apps: Cloud Application Administrator is the role documented for managing applications in external tenants.

Put together, an external tenant app registration is a much smaller, more constrained object than a workforce app registration. You're not going to accidentally grant it Directory.ReadWrite.All, that's not on the menu.

The workflow (copy this).

When registering a new customer facing application in an external tenant:
Create the app registration; confirm the account type defaults (and is locked) to single tenant only.
Pick the correct platform type for the client you're building, Web for a server rendered app using auth code flow, SPA for a browser JS app using auth code + PKCE, public client for a mobile/desktop app, or the native authentication platform config if you're doing fully in app sign in UI (Part 8).
Under API permissions, add only what you actually need, openid and User.Read typically get you what a login flow needs; add offline access if you need refresh tokens; add your own API's exposed scopes if the app calls your backend.
Get an administrator to grant consent for those permissions at the org level, don't design a flow that expects a first time consent prompt from a random customer for elevated Graph scopes, because those scopes aren't grantable to begin with.
Confirm redirect URIs, and remember the sign out URL limit: exactly one sign out URL per app (Part 9 covers the full limits table).

Produce the artifact.

By the end of registering an app, you should have: an App ID (client ID), a confirmed single tenant account type, a platform configuration matching your client type, and a permissions list that contains only openid/User.Read/offline access and your own API scopes, nothing broader. That short, auditable permissions list is itself a useful artifact, it's evidence the app can't do more than it should.

Pitfalls.
Trying to register a multi tenant or "personal Microsoft accounts" app inside an external tenant. It's not offered, if you need that, you're describing a workforce tenant, consumer Microsoft account scenario, which is a different product shape entirely.
Requesting Graph scopes beyond offline access/openid/User.Read for a customer app and being surprised when the option isn't there or consent fails. The restriction is intentional, not a bug.
Forgetting that only Cloud Application Administrator (not some broader admin role you're used to from workforce contexts) is the documented role for this job.

Terms used.
App registration, the Entra object representing a client application, holding its client ID, redirect URIs, platform config, and permission requests.
Single tenant account type, an app registration restricted to accounts in one specific tenant; the only option inside external tenants.
My APIs, the section of app registration where you expose your own backend's scopes so client apps can request delegated access to your API.
Admin consent, an administrator approving, on behalf of the whole organization, that an app may use a given permission, required for permissions beyond the basic set.

Going deeper.

Continue to Part 3 for how sign up and sign in actually get built without writing an orchestration engine, or see Part 9 for the full numeric limits on apps, scopes, and redirect URIs.

Part 3, User Flows: Sign Up and Sign In You Configure, Not Code.

Intuition.

Picture two ways to build a hotel check in desk. The old way (Azure AD B2C's custom policies) hands you a box of electrical parts, wiring diagrams, and a soldering iron, you wire together every step of the check in process yourself: ask for ID, verify it, ask for payment, issue the key card, log the stay. Enormously flexible, but you're now responsible for maintaining that wiring for years, and a lot of hotels ended up building near identical wiring from scratch because there was no simpler option.

The new way (external tenant user flows) hands you a well designed hotel check in kiosk with a configuration screen: turn on "ask for ID," turn on "collect loyalty number," pick which payment methods to accept. You don't wire anything, you configure a small number of well tested switches. It's less flexible than the soldering iron, but it's also not something you can set on fire by wiring it wrong, and Microsoft maintains the kiosk's internals for you.

What's actually happening.

This is the single biggest architectural discontinuity between Azure AD B2C and Entra External ID external tenants: the Identity Experience Framework (IEF) and its XML custom policies do not exist in external tenants. No TrustFrameworkBase.xml, no orchestration steps defined in XML, no custom claims transformation DSL, none of it. If you've worked with B2C's custom policies, that entire mental model and skill set does not transfer directly.

In its place, external tenants offer user flows, configuration driven, wizard style setup for sign up and sign in. You pick identity providers, pick which attributes to collect, pick which authentication methods are allowed, and Microsoft's hosted flow handles the actual UI and orchestration. Where you need behavior beyond what the configuration surface offers, the extensibility point is custom authentication extensions, REST API callbacks fired at specific, named moments in the flow, covered fully in Part 8. This is a fundamentally different extensibility philosophy: instead of "define the whole flow yourself," it's "the flow is fixed and well tested, but you can hook a few named moments in it."

Microsoft explicitly acknowledges this gap for anyone migrating off B2C. They ship a Migration Policy Analyzer, read only, free, runs against custom policies specifically (not needed for user flows, since those map over directly), that scans your B2C tenant's Identity Experience Framework and classifies each feature it finds into one of four buckets: Available, Custom Development Required, Not Currently Supported, or Architecture Incompatible. It requires B2C IEF Policy Administrator or Global Administrator rights to run, works on one tenant per run, and outputs in English only.

That analyzer's four bucket output is the honest way to think about any B2C to External ID migration: some things map cleanly, some things need you to write a custom authentication extension to replicate, some things aren't supported yet at all, and some things are architecturally impossible because the IEF concept they depended on simply isn't there anymore.

A few concrete features are documented as having no External ID equivalent yet: QR code authentication, WS Federation, SAML artifact binding, inbound SAML encryption, and CAPTCHA on sign in. On the other hand, passkeys (FIDO2) are available for sign in and MFA in external tenants, don't assume passkeys are missing just because they're newer than the rest of the list.

The workflow (copy this).

Building sign up/sign in for a new external tenant app:
Create a user flow, choosing sign up and sign in together (the common pattern) or sign in only if you're managing account creation elsewhere.
Select identity providers to offer, local email/password or email OTP at minimum, plus any federated providers you've configured (Part 7).
Select which attributes to collect at sign up (Part 6) and mark required vs optional.
Associate the user flow with the specific app registration(s) that should use it.
If you need behavior the wizard doesn't expose, custom validation, blocking sign up based on an external check, enriching the token with data from your own system, implement a custom authentication extension hooked to the relevant event (OnAttributeCollectionStart, OnAttributeCollectionSubmit, OnOtpSend, or TokenIssuanceStart) rather than looking for an XML policy escape hatch, because there isn't one.
If you're migrating an existing B2C custom policy tenant, run the Migration Policy Analyzer first and use its four bucket classification to scope the actual migration work before writing anything.

Produce the artifact.

The artifact here is the user flow itself plus, if needed, one or more custom authentication extension registrations. Document which named event each extension hooks and why, that mapping (event becomes business rule it enforces) is what a future engineer needs to understand your customization without re deriving it from the extension's code.

Pitfalls.
Going looking for TrustFrameworkBase.xml or an orchestration step editor in an external tenant. It's not hidden somewhere, it genuinely doesn't exist in this tenant type.
Assuming every B2C custom policy feature has a 1:1 user flow equivalent. Some do; some require a custom authentication extension to replicate; a few have no equivalent at all (see the "no equivalent" list above). Run the Migration Policy Analyzer rather than guessing.
Treating the Migration Policy Analyzer as something you run against user flows, it's scoped to custom policies specifically, because user flows already map over directly and don't need analysis.
Assuming CAPTCHA, QR code sign in, or WS Federation are just "somewhere else in the settings." They're documented as not currently available.

Terms used.
Identity Experience Framework (IEF), B2C's XML policy based orchestration engine; does not exist in external tenants.
Custom policy, an XML document defining a B2C identity flow's steps, claims, and transformations.
User flow, the configuration driven sign up/sign in setup mechanism in external tenants (and also available, in a more limited form, in workforce tenants for B2B scenarios).
Custom authentication extension, a REST API callback fired at a specific named event during an external tenant auth flow; the primary extensibility mechanism (Part 8).
Migration Policy Analyzer, Microsoft's read only tool for classifying B2C custom policy features by External ID migration difficulty.

Going deeper.

Continue to Part 4 to wire an actual client against a user flow, or jump to Part 8 for the full detail on custom authentication extension limits and events.

Part 4, Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix.

Intuition.

Imagine every OAuth grant type as a different kind of ticket checking mechanism at a venue. Some venues hand you a physical ticket you scan at the door once (authorization code), and the modern, safer version staples a torn receipt stub to it that only you could have generated (PKCE), so a stolen ticket alone isn't enough. Some venues let staff walk in with a badge that never expires until revoked (client credentials, machine to machine). One old mechanism, handing your username and password directly to the door scanner (Resource Owner Password Credentials, ROPC), this venue flatly refuses to support, because it trains customers to type passwords into things that aren't the actual front door, and that's a habit worth breaking, not encoding into the building's official design.

What's actually happening.

External tenants have a defined, documented grant support matrix, and it differs from workforce in one especially important way. Confirmed support in external tenants:
OpenID Connect, supported
Authorization code flow, supported
Authorization code + PKCE, supported (this is the recommended flow for browser and mobile clients)
Device authorization grant, supported
On behalf of flow, supported
Implicit grant, supported (legacy; auth code + PKCE is the modern recommendation)
Client credentials, supported, but only for v2.0 applications
Resource Owner Password Credentials (ROPC), not supported. Microsoft's documentation directs mobile apps toward native authentication (Part 8) instead of ROPC.

The ROPC gap is a real, meaningful difference from Azure AD B2C, and it's also arguably a feature: ROPC (collecting the raw password in your own app and forwarding it) is broadly discouraged across the identity industry because it defeats the purpose of federated auth, the app becomes a place users are trained to type credentials, and you lose phishing resistance, MFA prompts, and consent screens. If your migration plan assumed ROPC would carry over, it won't; the documented path forward is native authentication for mobile apps that want an in app feeling sign in without a browser redirect.

Endpoint difference. For apps in external tenants, the authority host is always, never login.microsoftonline.com (the workforce default) and never (the B2C specific host). Docs are explicit that this is a hard rule, not a preference, phrased as "always use the following format" for apps in external tenants. The SSO session cookie itself is set on that ciamlogin.com host (or on a custom URL domain if you've configured one), and Microsoft warns that if your app mixes URL domains, single sign on breaks, because the browser is tracking session state per host.

Client library. MSAL (Microsoft Authentication Library) is the supported client SDK family across platforms. As of August 2026, MSAL.js, covering and, is on its v5.x major line. MSAL.js v1 (the msal package) is legacy, with Microsoft's own migration guide pointing off it; anything referencing MSAL.js v3 in a blog post is describing a now historical version. Don't pin to a specific patch version from memory, check the current one when you're actually implementing, because exact patch numbers move fast and are not something to assert from a static guide.

The workflow (copy this).

Wiring a browser based (SPA) or mobile client:
Configure MSAL with the authority set to (or your custom URL domain, consistently, pick one and don't mix).
Use authorization code + PKCE, this is the recommended, modern flow for both SPA and mobile/public clients. Don't reach for implicit grant unless you have a specific legacy reason.
Register the redirect URI(s) your MSAL config uses in the app registration (Part 2), remembering the redirect URI count limit (Part 9).
If the app calls your own backend API, request your API's exposed scope (from "My APIs") alongside openid/offline access so MSAL acquires an access token your API can validate.
If a machine to machine scenario needs no user present, use client credentials, but confirm the app registration is a v2.0 application, since client credentials support is scoped to that.
Do not implement ROPC. If the goal was "avoid a browser redirect for a more native feel," evaluate native authentication (Part 8) instead.

Produce the artifact.

The artifact is a working MSAL client configuration: authority URL, client ID, redirect URI(s), and requested scopes, plus a short note on which grant you chose and why (almost always: auth code + PKCE, for the reasons above). That note matters later, someone reading this in a year should not have to rediscover that ROPC isn't an option.

Pitfalls.
Pointing MSAL at login.microsoftonline.com out of habit from workforce tenant work. External tenant apps must use the ciamlogin.com host.
Reaching for ROPC because it's what an older tutorial or a B2C era project used. It's not supported in external tenants at all.
Mixing a custom URL domain and the default ciamlogin.com host across different parts of the same app's flow, Microsoft's docs specifically warn this breaks SSO because the session cookie is host scoped.
Using client credentials from a v1.0 style app registration and being confused when it doesn't work, that grant is scoped to v2.0 applications in external tenants.
Citing an exact MSAL.js patch version as if it were a stable fact. State the major line (v5.x) and check current numbers when actually implementing.

Terms used.
PKCE (Proof Key for Code Exchange), an extension to authorization code flow that binds the code exchange to a secret only the requesting client holds, preventing interception attacks; the modern default for public clients.
ROPC (Resource Owner Password Credentials), a grant where the client collects the user's password directly and forwards it; not supported in external tenants.
Client credentials grant, a grant for machine to machine auth with no user present, using the app's own identity.
MSAL, Microsoft Authentication Library, the supported client SDK family for acquiring tokens against Entra.
Authority, the base URL an MSAL client is configured to trust and request tokens from; must be the ciamlogin.com host for external tenants.

Going deeper.

Continue to Part 5 for what happens once your API receives that access token, or see Part 9 for redirect URI and scope count limits.

Part 5, Tokens and API Side Validation.

Intuition.

A token is a sealed, signed envelope. Your API's job when it receives one isn't to trust the label on the outside, it's to check the wax seal against a key it fetched from a trusted source, confirm the envelope was addressed to it specifically (not some other recipient who happens to also trust the same postal service), and confirm the envelope hasn't expired. The single most common mistake here is checking the seal using the wrong trusted source list, like verifying a letter's seal against the wrong post office's registry, which makes a perfectly valid letter look like a forgery.

What's actually happening.

For an external tenant, the OIDC discovery document lives at:

with the JSON Web Key Set (the public keys used to verify token signatures) at:

The correct engineering instruction is: point your token validator's metadata/authority configuration at the ciamlogin discovery document, and let it read issuer and jwks uri from that document, don't hand construct or hardcode those values. This matters because a very common real world failure mode is a validator that's still configured against login.microsoftonline.com (the workforce host) from a copy pasted config, it will produce errors like "signature key was not found" or a missing/invalid kid (key ID), because it's checking the signature against the wrong key set entirely. The fix is almost always "point discovery at the right host," not "something is wrong with the token."

One deliberately unresolved detail worth flagging honestly: the exact literal string of the iss (issuer) claim, whether it's built from the tenant subdomain or the tenant GUID, and whether it has a trailing slash, is not something to hardcode from memory or from a guide like this one. Different sources present it differently, and no first party page nailed it down cleanly enough to print as fact here. The safe, correct pattern is: read issuer out of the discovery document at runtime and validate against that, rather than typing a literal issuer string into your validator's config. Most standard OIDC/JWT validation libraries support "validate against a discovery document" natively, use that mode rather than manually specifying issuer.

Token customization has strong parity with workforce tenants. Claims mapping, claims transformation, a custom claims provider, configurable token lifetimes, and session/token revocation (revoking a user's active sign in sessions) all work the same way in external tenants as in workforce tenants. Two documented deltas to know:
Optional claims must be configured through the Attributes & Claims area of the user flow (Part 6), rather than however you might be used to configuring them in a workforce context.
Group claims are limited to the group object ID only, no group names, no sAMAccountName style resolved names in the token. If your API needs a human readable group name, it has to look that up separately (subject to the group/app role support caveats noted in Part 6).

One rule to hold onto even where details are uncertain: validate only tokens that were minted for your own API, never attempt to validate or introspect a Microsoft Graph access token as if it were meant for your service. Graph tokens and your API's tokens are different audiences; conflating them is a category error regardless of the finer mechanics of either.

The workflow (copy this).

Setting up API side token validation for an external tenant:
Configure your validation library's metadata address (or "authority"/"discovery URL," depending on the library) to the ciamlogin URL for your tenant, never login.microsoftonline.com.
Let the library fetch issuer and jwks uri from that document rather than hardcoding either value.
Confirm audience validation checks against your own API's registered identifier, not a Graph resource ID.
If you see "signing key not found" or "kid not recognized" errors, the first thing to check is whether the validator's discovery URL still points at the workforce host from a copy pasted config, that's the most common real world cause.
If you need session/token revocation, use the documented mechanism for revoking sign in sessions rather than trying to build your own token blocklist, this is one of the parity features that behaves the same as workforce.
If your API needs a readable group name rather than just an object ID, plan a separate lookup, the token itself won't carry it.

Produce the artifact.

The artifact is your API's validated token checking configuration, discovery URL, audience check, and (if used) claims mapping for custom attributes, plus, ideally, a one line comment or note in the config explaining why it points at ciamlogin.com rather than the more commonly copied login.microsoftonline.com, since that's exactly the kind of thing someone "fixes" incorrectly later without context.

Pitfalls.
Hardcoding a literal issuer string instead of reading it from discovery. Even setting aside the unresolved exact format question, this is generally bad practice, discovery documents exist so you don't have to hand maintain this.
Leaving a validator pointed at login.microsoftonline.com after migrating from workforce style code, this is the single most common real world validation failure for this product, per Microsoft's own troubleshooting guidance patterns.
Attempting to validate a Microsoft Graph token against your API's audience expectations, or vice versa, they're minted for different resources and neither is interchangeable with the other.
Expecting group names in token claims and being surprised when only an object ID shows up, that's documented, expected behavior, not a bug.

Terms used.
Discovery document, the JSON document describing an OIDC provider's endpoints, issuer, and key location.
JWKS (JSON Web Key Set), the published set of public keys used to verify a token's signature.
kid (key ID), an identifier in a token's header pointing to which key in the JWKS was used to sign it.
Issuer (iss), the claim identifying who minted the token; must match what your validator expects.
Audience (aud), the claim identifying who the token was minted for; your API should only accept tokens whose audience is itself.
Session/token revocation, invalidating a user's currently active sign in sessions and issued tokens.

Going deeper.

Continue to Part 6 for how custom data gets into the token in the first place, or see Part 8 for TokenIssuanceStart, the extension event that lets you inject additional claims at issuance time.

Part 6, Attributes, Claims, and What Ends Up in the Token.

Intuition.

Think of a customer's user profile as an intake form at a clinic. The clinic has a standard form (name, email, the built in attributes) and can also print custom fields onto it (insurance ID, referring physician, your custom attributes). What actually gets handed to the doctor in the exam room (the token's claims) is a curated subset of that form, not the whole file, and one field on the form is a signed consent checkbox (terms of use), because the clinic doesn't have a separate consent tracking system bolted on; the checkbox is the mechanism.

What's actually happening.

External tenants represent custom user data as directory extension attributes on the user object. You define a custom attribute, then explicitly add it to the sign up user flow so it's actually collected (defining an attribute and having a flow collect it are two separate steps). There are hard numeric limits: up to 100 custom attributes per user, and each attribute has a 250 character limit as a string value.

Terms of use has no dedicated policy feature in external tenants the way it might in other identity products. Instead, it's implemented as a required single select checkbox custom attribute placed on the sign up page, the consent record is a completed attribute value, not a separate audit subsystem.

Getting a custom attribute into the issued token is a separate configuration step from collecting it: attributes collected at sign up need to be explicitly wired through Attributes & Claims to actually appear as optional claims in the token (this was flagged in Part 5 as one of the two documented deltas from workforce tenant claims configuration). Beyond that wiring step, the deeper claims machinery, claims mapping, claims transformation policies, a custom claims provider, configurable token lifetimes, works the same as it does in workforce tenants; this is a genuine area of parity, not a place External ID cuts corners.

Groups are the one area to treat as unsettled. Two separate facts point the same direction here: token claims for group membership are limited to the group's object ID (no name), and, more fundamentally, Microsoft's own documentation for groups and app roles in external tenants defers to a live "being phased into customer tenants" status page that describes the feature as still rolling out. The honest framing: treat group and app role support in external tenants as partial and still in flux, and don't design a system that assumes full group claims parity with workforce tenants exists today. Verify current status against Microsoft's live docs before committing to a group based authorization design.

The workflow (copy this).

Adding a piece of custom customer data that needs to influence app behavior:
Define the directory extension attribute, check you're under the 100 attributes per user ceiling and the 250 character value limit fits your data (this is not a place to store long free text).
Add the attribute to the relevant sign up user flow so it's actually collected, defining it alone does nothing.
Decide whether the attribute needs to be in the token (fast, no extra round trip, but bloats every token) or whether your API can look it up on demand (slower per request but keeps tokens lean). If it needs to be in the token, wire it through Attributes & Claims as an optional claim.
If you need a consent/terms of use gate, implement it as a required single select checkbox custom attribute on sign up, there's no separate terms of use policy object to configure instead.
If your design leans on group membership for authorization, treat that as an area to verify against current documentation before committing, it's explicitly called out as partial/in flux, not a settled feature.

Produce the artifact.

The artifact is your attribute schema: attribute names, whether each is required or optional at sign up, whether each is wired into the token or left for on demand lookup, and, if applicable, which attribute serves as the terms of use consent checkbox. Keep this as a living document; it's the thing a new engineer needs to understand what's actually being collected and why.

Pitfalls.
Defining a custom attribute and being confused it never gets collected, it has to be separately added to the sign up user flow.
Assuming a collected attribute automatically shows up in the token, it needs the separate Attributes & Claims wiring step.
Trying to store something longer than 250 characters in a custom attribute value.
Looking for a dedicated "terms of use" policy feature the way workforce Conditional Access has one, external tenants don't have that; it's a checkbox attribute.
Building an authorization model that assumes group claims will carry names or that group/app role support is fully baked, both are documented as limited or in flux; check current status rather than assuming parity with workforce tenants.

Terms used.
Directory extension attribute, the mechanism for adding custom fields to a user object in Entra.
Optional claim, a claim not included in a token by default, explicitly configured (via Attributes & Claims) to be added.
Claims transformation, logic that derives or reshapes a claim's value before it's issued in a token.
Custom claims provider, an extensibility point for sourcing claim values from outside the directory.

Going deeper.

Continue to Part 7 for what actually happens at the sign in screen your custom attributes are collected around, or revisit Part 5 for how the token carrying these claims gets validated.

Part 7, Identity Providers, Authentication Methods, MFA, and Conditional Access.

Intuition.

Picture the sign in screen as the front desk of a members' club with a shorter, curated list of accepted ID than the DMV keeps. The DMV (B2C) accepted a long list of ID types built up over a decade, driver's licenses from every state, several kinds of passports, even some expired but grandfathered documents (the long list of social identity providers B2C supported). The new members' club (external tenant) accepts a shorter, deliberately curated list, the major forms of ID people actually carry today, and if you show up with something off that list, the club's answer isn't "no," it's "bring a notarized letter instead" (generic OIDC/SAML federation), which works but takes more setup than a pre built connector would.

What's actually happening.

Confirmed built in authentication methods for external tenants, per Microsoft's official matrix:
Email + password, supported for both sign in and sign up.
Email one time passcode (OTP), supported for sign in, sign up, password reset, and as an MFA method. This is notably versatile, it covers four different roles in the flow.
SMS, supported as an MFA method only. It is not available as a primary sign in or sign up method.
Passkey (FIDO2), supported for sign in and as an MFA method, but not for sign up.

Federated identity providers available for both sign in and sign up: Google, Facebook, Apple, a Microsoft personal account (via OIDC), Microsoft Entra ID federation (letting another Entra tenant's users in), generic OIDC, and SAML/WS Fed federation.

That list is meaningfully shorter than Azure AD B2C's, which is worth stating plainly because it's a common surprise for anyone migrating: B2C supports a long tail of social identity providers, Amazon, GitHub, LinkedIn, QQ, X (Twitter), WeChat, Weibo, and more, through built in connectors. External tenants do not have built in connectors for that longer list. If you need one of those specific providers, the path is generic OIDC or SAML federation, configuring it yourself against that provider's federation endpoints, rather than picking it from a pre built dropdown.

Self service password reset (SSPR) in external tenants is limited to email OTP or SMS as the reset method. (Workforce tenants allow choosing from up to two methods across a fuller method set, external tenants' reset surface is narrower by design.)

Conditional Access in external tenants is a real but strict subset of the workforce version:
Assignment targeting is limited to "include all users, exclude users and groups", there's no positive/inclusive group targeting the way workforce Conditional Access allows.
Conditions are limited to device platforms and locations only. Sign in risk and user risk conditions are not available, because those depend on Identity Protection, which does not exist in external tenants at all.
Grant controls are limited to: block access, require MFA, require password reset.
Session controls are limited to: sign in frequency, and persistent browser session.
Terms of use Conditional Access policies are not available (consistent with Part 6's point that ToU is instead a checkbox attribute).

Two related absences worth stating directly: Microsoft Entra ID Protection is not available in external tenants, and ID Governance is not available in external tenants. Both are workforce tenant only capabilities.

The "Stay signed in?" prompt appears by default in external tenants. If you want to change or suppress it, the mechanism is the Persistent browser session Conditional Access session control, not a simple tenant wide toggle the way some workforce contexts offer.

The workflow (copy this).

Designing the sign in surface for a new external tenant app:
Start from the confirmed built in method list, decide whether email+password, email OTP, SMS as MFA, and passkey cover your requirements.
For social login, check whether the specific provider you want is on the built in federated list (Google, Facebook, Apple, Microsoft personal, Microsoft Entra federation), if it's one of B2C's longer tail providers (GitHub, LinkedIn, X, etc.), plan for generic OIDC/SAML federation setup instead of a pre built connector.
If you need MFA, remember SMS only works as a second factor, not a first, don't design a flow that offers SMS as the primary sign in method.
If you need passkeys, plan for a separate sign up method (password or OTP) since passkey isn't a sign up method itself, users register a passkey after they already have an account.
Design your Conditional Access policies against the actual available surface: platform/location conditions, block/MFA/password reset grants, sign in frequency/persistent session controls. Don't plan around sign in risk or positive group targeting, they're not there.
If you want to change the "stay signed in?" prompt's behavior, configure it through the Persistent browser session session control.

Produce the artifact.

The artifact is a sign in method matrix for your app: which methods are enabled for sign up, which for sign in, which serve as MFA, and which federated providers are wired up (built in vs. custom OIDC/SAML). Pair it with your Conditional Access policy list, scoped honestly to what's actually available in an external tenant.

Pitfalls.
Trying to offer SMS as a primary sign in method, it's MFA only in external tenants.
Trying to offer passkey as a sign up method, it's sign in/MFA only; users need an existing account first.
Assuming a B2C era social provider (GitHub, LinkedIn, X, etc.) has a built in connector in external tenants, it doesn't; that requires generic OIDC/SAML setup.
Designing Conditional Access policies around sign in risk, user risk, or positive group inclusion, none of those exist in external tenants, because Identity Protection isn't available there.
Looking for a tenant wide toggle to suppress "stay signed in?", the actual mechanism is the Persistent browser session Conditional Access control.

Terms used.
MFA (multi factor authentication), requiring a second proof of identity beyond the primary sign in method.
Federated identity provider, an external identity system (Google, a SAML IdP, etc.) that a tenant trusts to authenticate users, rather than managing the credential itself.
SSPR (self service password reset), letting users reset their own password without administrator involvement.
Conditional Access, policy engine that grants, blocks, or adds requirements to access based on conditions like device, location, or risk.
Identity Protection, Entra's risk detection system (sign in risk, user risk); not available in external tenants.

Going deeper.

Continue to Part 8 for how to hook custom logic into these flows, or revisit Part 3 for how these methods get assembled into an actual user flow.

Part 8, Extensibility: Custom Authentication Extensions and Native Auth.

Intuition.

A custom authentication extension is like a brief, tightly timed phone call the venue's front desk makes to your office at a few specific, predetermined moments during check in, "someone's collecting their attributes now, any objection?", and if your office doesn't pick up fast enough (2 seconds), or tries to have a long conversation, the front desk moves on without you rather than leaving the whole line waiting. It's powerful, but it's a narrow, rate limited hook, not an open invitation to rebuild the front desk's whole process.

Native authentication is a different kind of extensibility: instead of the front desk handling check in and you occasionally getting a phone call, native auth lets your own app run the entire check in conversation in its own UI, like a hotel giving a corporate client a private check in kiosk they brand and run themselves, while the hotel's back end systems still actually verify identity and issue the room key. The trade off: that private kiosk doesn't automatically recognize a guest who already checked in at a different hotel property using the shared system, cross property recognition (SSO across apps via the system browser) is the thing you give up by going private.

What's actually happening.

Custom authentication extensions are REST API event listeners invoked at specific moments during authentication. The confirmed events available in external tenants are: TokenIssuanceStart, OnAttributeCollectionStart, OnAttributeCollectionSubmit, and OnOtpSend. Of these four, only TokenIssuanceStart is available in workforce tenants, the other three (OnAttributeCollectionStart, OnAttributeCollectionSubmit, OnOtpSend) are external tenant only, which makes sense given they're tied to the sign up/attribute collection experience that's central to CIAM scenarios and largely absent from workforce flows.

The hard limits on these extensions are load bearing for design, they're not soft guidance, they shape what kind of logic you can safely put behind one:
Timeout: 2,000 milliseconds. Your endpoint has two seconds to respond, full stop.
Max retries: 1. If your endpoint fails or times out, it gets one retry, not several.
50 requests per second, combined across all extensions in the tenant. This is a tenant wide ceiling, not per extension, if you have several extensions firing at once at scale, they share this budget.
Maximum 100 extensions, and 249 event listener policies, per tenant.

The practical consequence: a custom authentication extension should call something fast and simple, a lookup, a validation check, a fraud signal query, not a slow downstream workflow, a long running approval process, or anything that could plausibly exceed 2 seconds under load. If your business logic genuinely needs more time than that, the extension needs to kick off that work asynchronously and respond immediately with whatever it can determine within budget, the extension itself can't be the place where the slow work happens synchronously.

Native authentication is a separate, additional extensibility concept, and it's explicitly external tenant only, Microsoft's own comparison lists it as "Not available" for workforce tenants. Where a normal client wiring (Part 4) redirects the user's browser out to the ciamlogin hosted sign in page and back, native authentication lets the client render its own fully custom sign in UI and talk to Entra directly through MSAL, no browser redirect at all. It's supported through MSAL for Android (Kotlin), iOS (Swift), macOS (Swift), React, and Angular, plus a raw REST API for native authentication if you're not using one of those MSAL surfaces.

Two setup requirements are easy to miss and will silently break the SDK if skipped: native authentication must be enabled in the app registration, under Authentication, both "allow public client flows" and "Enable native authentication" need to be set to Yes, and the app's client side configuration must declare its supported challenge types. Skip either one and the SDK won't function correctly, generally without an obvious error pointing at the missing setting.

The core trade off to hold onto when choosing native auth: it supports SSO into embedded web views within your own app (you inject the access token into the Authorization header yourself), but it does not support cross app SSO through the system browser, the mechanism that normally lets a user who's already signed into one app skip re authenticating in a second app on the same device, because the system browser remembers the session. That's the real reason to prefer standard browser delegated auth (Part 4) as your default, and reach for native authentication specifically when the fully custom in app UI is worth giving up that cross app SSO behavior.

One more status note to hold loosely rather than assert confidently: native authentication for mobile reached general availability around October 2024, but the SPA/web variant's GA vs preview status is not clearly confirmed, one Microsoft doc references CORS solution guidance for "production environment" use in a way that suggests there may still be caveats there. Verify current status before committing a production SPA to native auth.

The workflow (copy this).

Adding a custom authentication extension:
Identify the specific moment you need to hook, collecting attributes, submitting attributes, an OTP being sent, or token issuance, and pick the matching event. Remember only TokenIssuanceStart works if you're also targeting a workforce tenant scenario.
Build the REST endpoint to respond well within 2,000 ms under realistic load, not just in a local test, account for cold starts if it's on serverless infrastructure.
Design for the single retry behavior: your endpoint should be safe to call twice for the same event (idempotent), since a timeout triggers exactly one retry.
If your tenant will have several extensions firing during peak traffic, budget against the tenant wide 50 requests/sec ceiling, not just your own extension's expected volume.
Register the extension and its event listener policy, staying under the 100 extensions / 249 event listener policy ceilings.

Adding native authentication to a mobile or SPA client:
Confirm the target platform is on the supported native auth SDK list (Android/Kotlin, iOS/Swift, macOS/Swift, React, Angular) or plan against the raw REST API.
In the app registration, set both "allow public client flows" and "Enable native authentication" to Yes, both are required, and there's no error message pointing you back here if you miss one.
Declare the supported challenge types in the client configuration.
Design the in app UI for each challenge type your flow needs (password, OTP, etc.) since you now own that UI entirely.
Explicitly decide whether losing cross app SSO through the system browser is acceptable for this app, if the app needs to hand off sessions to other apps on the device via the browser, native auth is the wrong choice; use standard browser delegated auth (Part 4) instead.
If targeting SPA/web specifically, verify current GA/preview status before committing to it in production, since that status isn't firmly confirmed as of this writing.

Produce the artifact.

For extensions: the REST endpoint itself, plus its measured p99 response time under load and a note on which event it's hooked to and why. For native auth: the app registration's two required toggles set correctly, the declared challenge types, and an explicit written decision about the cross app SSO trade off, that decision is exactly the kind of thing that gets second guessed later without a record of why it was made.

Pitfalls.
Writing extension logic that calls a slow downstream service synchronously, it will time out under real load even if it looks fine in a quick local test, because 2,000 ms is not a generous budget once network latency and downstream load are in the mix.
Writing non idempotent extension logic that breaks if the single automatic retry actually fires.
Forgetting the tenant wide (not per extension) 50 req/sec ceiling when reasoning about capacity at scale.
Enabling native authentication in code without also flipping both required app registration toggles, the SDK fails in ways that don't obviously point back to that missing configuration.
Choosing native authentication for the "custom UI" appeal without registering that you're giving up cross app SSO through the system browser, that's a real product trade off, not a minor technical footnote.
Assuming OnAttributeCollectionStart, OnAttributeCollectionSubmit, or OnOtpSend will work in a workforce tenant, only TokenIssuanceStart does.

Terms used.
Custom authentication extension, a REST API callback invoked at a specific named event during authentication.
TokenIssuanceStart, an event fired just before token issuance, available in both workforce and external tenants.
OnAttributeCollectionStart / OnAttributeCollectionSubmit / OnOtpSend, external tenant only events tied to sign up/attribute collection and OTP delivery.
Native authentication, an external tenant only mechanism letting a client app render its own sign in UI and talk to Entra directly, without a browser redirect.
Challenge type, a declared authentication step (e.g., password, OTP) a native auth client is configured to support.
Embedded web view SSO, single sign on into a web view rendered inside your own app, achieved by manually injecting the access token; distinct from and more limited than system browser SSO.

Going deeper.

Continue to Part 9 for how these extension and request limits fit into the tenant's broader capacity picture, or revisit Part 4 to compare native auth against standard browser delegated wiring.

Part 9, Scale, Limits, Cost, and Operating the Tenant.

Intuition.

Running an external tenant at scale is like running a busy toll plaza: there's a per lane speed limit (per IP rate limit), a total plaza throughput limit (per tenant rate limit), a maximum number of cars the parking structure can hold before you need to call the landlord for more space (object limits), and a billing meter that counts every car that comes through, not just the ones with a special pass (MAU billing scope). Knowing these limits before you're at capacity is the difference between a planned capacity conversation and a 2am outage.

What's actually happening.

Request rate limits:
20 requests/sec per IP address, per external tenant.
200 requests/sec per external tenant, total.
20 requests/sec for trial tenants specifically (a lower ceiling than production tenants).

Token issuance throughput is computed from that 200 req/sec tenant budget, because different operations consume different amounts of that budget, where sign up consumes 6 units, sign in consumes 4, password reset consumes 4, and email OTP adds 2 on top of whichever operation it's part of. In practice this means a burst of new sign ups costs more of your rate budget per user than an equivalent burst of returning user sign ins, worth remembering if you're modeling a launch day spike where new account creation dominates.

Object limits:
300,000 objects per tenant by default (this ceiling can be raised via a support request).
10,000 objects for trial tenants specifically, and that trial ceiling is not extendable.
20 external tenants allowed per Azure subscription.
1,000 scopes per app.
100 redirect URIs per app.
Exactly 1 sign out URL per app, not a list, a single value.

Logging and monitoring:
Log retention in external tenants is seven days, notably shorter than typical workforce tenant retention expectations, so don't assume you can query 30 or 90 day old sign in logs without having exported them somewhere first.
Sign up logs (currently in preview) exist only in external tenants, there's no equivalent workforce concept, since workforce tenants don't have a comparable self service sign up flow.
Provisioning logs are not available in external tenants.
Export is handled via Azure Monitor for external tenants, itself noted as being in preview.
User Insights ("Reports for application user activity") is being retired August 31, 2026, with Microsoft providing documented migration guidance. Don't build a long term monitoring strategy around it, treat it as a feature on its way out, not a durable foundation.

High Scale/Capacity (HSC) mode is an operating mode that trades away some capability for scale characteristics. In HSC mode, several things become unsupported regardless of directory size: advanced Microsoft Graph directory queries (filter, sort, count, search, and transitive membership queries), delta queries, and SCIM outbound provisioning. Standard (non HSC) mode supports all of those up to 15 million directory objects. The decision to go into HSC mode is therefore a real architectural trade off, not a free scaling lever, if your app depends on filtering/searching the directory via Graph, or on delta queries, or on outbound SCIM provisioning to another system, HSC mode is incompatible with that dependency no matter how much headroom it buys you elsewhere.

Pricing model, a genuinely different billing scope from workforce. Workforce tenants bill monthly active users (MAU) only for B2B guest accounts, regular employee accounts aren't metered that way. External tenants bill MAU for all users, regardless of role or UserType. This is worth stating clearly because it's an easy assumption to get backwards if you're used to workforce billing: in an external tenant, every active consumer or business customer account counts toward MAU billing, not just some subset of them. (This guide does not have a confirmed free tier MAU allowance number for External ID specifically, a commonly cited "50,000 free MAU" figure is confirmed only for Azure AD B2C, not confirmed to carry over to External ID external tenants, so don't quote that number as an External ID fact without checking current pricing directly.)

The workflow (copy this).

Before launch, or before a known traffic spike (a marketing push, a migration cutover):
Model expected peak requests/sec against the 200/sec tenant ceiling and 20/sec per IP ceiling, remember a shared corporate NAT or a mobile carrier's IP pooling can put many real users behind one IP, so the per IP limit can bite sooner than "20 concurrent users" suggests.
Convert expected operation mix (sign ups vs sign ins vs password resets, and how many involve email OTP) into the weighted token issuance formula to sanity check you're not near the effective token/sec ceiling during a launch spike.
Check current object count against the 300,000 default ceiling, and file a support request to raise it well before you're close, since that's not an instant self service change.
If you're on a trial tenant, remember the 10,000 object ceiling is a hard, non extendable wall, don't build a production scale pilot on a trial tenant.
Decide Standard vs HSC mode based on whether you actually need advanced Graph queries, delta queries, or SCIM outbound provisioning, don't pick HSC purely for headroom without checking that dependency list first.
Set up log export via Azure Monitor for external tenants if you need retention beyond seven days, don't discover the seven day window during an incident investigation.
If you currently rely on User Insights for application user activity reporting, plan its replacement before August 31, 2026.
Confirm your billing model accounts for MAU across the entire user base, not just a guest subset, this is a common source of cost surprises when teams carry workforce tenant billing intuition into an external tenant.

Produce the artifact.

A capacity and cost sheet: expected peak req/sec against the two rate ceilings, expected token/sec against the weighted formula, current and projected object counts against the 300k ceiling, a Standard vs HSC decision with the reason written down, and a log retention/export plan. This is the document you pull out when someone asks "will this survive launch day," and it should already have the answer.

Pitfalls.
Building a production pilot on a trial tenant and hitting the non extendable 10,000 object wall mid project.
Forgetting that email OTP adds its own +2 to the request cost formula on top of whatever operation it's part of, and under forecasting token throughput during a high OTP usage period.
Choosing HSC mode for scale without checking whether the app depends on advanced Graph filtering, delta queries, or SCIM outbound provisioning, those don't come back once you're in HSC mode, at any directory size.
Relying on default seven day log retention for any investigation or compliance need that requires looking further back, export is required for that.
Continuing to build reporting around User Insights without a migration plan for its August 31, 2026 retirement.
Assuming external tenant billing only counts a "guest" subset the way workforce billing does, it counts everyone.
Quoting a specific free MAU number for External ID from memory, the confirmed number in Microsoft's docs is for Azure AD B2C, not confirmed to be the same for External ID.

Terms used.
MAU (monthly active user), the billing unit counting distinct users active in a given month.
HSC (High Scale/Capacity) mode, an operating mode trading some Graph query and provisioning capability for scale characteristics, supported regardless of directory size, versus Standard mode's support up to 15 million objects.
Delta query, a Graph query pattern for fetching only changes since a prior sync point, used heavily in provisioning/sync integrations.
SCIM outbound provisioning, automatically pushing user account changes from Entra out to another connected system.
Trial tenant, a non production tenant type with lower, non extendable object and rate limits.

Going deeper.

Continue to Part 10 for how these limits and trade offs feed into the decision of whether and how to move off Azure AD B2C.

Part 10, Coexistence, Migration, and the Platform Call.

Intuition.

Deciding whether to migrate an existing Azure AD B2C system, or to keep it running while building new work on External ID, is like deciding what to do with a reliable older building that a landlord has clearly told you they'll maintain for years, while a nicer new building next door is open for move in but has different room shapes that some of your furniture won't fit through without modification. The landlord isn't evicting anyone by a fixed date, but new tenants can't sign a fresh lease in the old building anymore, and a couple of premium amenities in the old building quietly stopped being offered.

What's actually happening.

Let's establish the timeline precisely, because this is the area where secondhand summaries most often get it wrong.

May 1, 2025, end of sale. Azure AD B2C is no longer available to purchase for new customers. If you don't already have a B2C tenant, you cannot start one now, new B2C projects are not possible; new work in this product family means an External ID external tenant.

March 15, 2026, Premium P2 tier discontinued. This is the fact most often garbled into "B2C tenants retire March 2026," which is false. What actually happened on that date is narrower: only the Premium P2 tier of B2C was discontinued, and with it, Identity Protection within B2C tenants specifically went away. Existing P2 tenants were automatically switched down to P1. This did not affect workforce tenants, Identity Protection remains available there for business guests, untouched by this change.

"We'll continue supporting Azure AD B2C until at least May 2030." This is Microsoft's own verbatim commitment in the current B2C FAQ. Two things to hold onto about that sentence: first, it is explicitly a floor, not an end date, "at least" means May 2030 is not a scheduled retirement, it's the earliest point support is guaranteed to still be in effect, and no forced migration deadline for existing B2C tenants exists in any first party source as of this writing. Second, existing B2C customers can keep using the product they already have, the end of sale in 2025 blocked new customers, not existing ones.

Put together as a single accurate sentence: existing B2C tenants keep working and keep being supported for years to come; new B2C tenants can't be created at all since May 2025; and the March 2026 change only removed one premium tier's feature (Identity Protection in B2C) rather than shutting anything down.

Making the platform call.

Given all ten parts of this guide, here's how to actually reason about the decision in front of you:

If you're starting something new today, the choice is largely made for you: B2C is closed to new customers, so a new CIAM project means an external tenant. The open question becomes whether the External ID feature set (Parts 1, 9) covers your requirements, and specifically whether you depend on anything from the "no equivalent yet" list (QR code auth, WS Federation, SAML artifact binding, inbound SAML encryption, CAPTCHA on sign in) or on IEF level custom policy flexibility that user flows plus custom authentication extensions genuinely can't replicate.

If you're running an existing B2C tenant, there is no forced deadline pushing you off it. The decision is a genuine cost/benefit call, not a compliance deadline:
Run the Migration Policy Analyzer (Part 3) against your actual custom policies first, it gives you real data (Available / Custom Development Required / Not Currently Supported / Architecture Incompatible) instead of a guess.
Weigh what "Custom Development Required" items would cost to rebuild as custom authentication extensions against the value of migrating.
Weigh what "Not Currently Supported" or "Architecture Incompatible" items mean for your specific product, sometimes a missing feature is core to what you built; sometimes it's incidental and the product works fine without it.
Remember the P2/Identity Protection in B2C change (March 2026) only matters to you if you were actually using Identity Protection features inside your B2C tenant specifically, check whether that applies before treating it as a forcing function.
Remember "at least May 2030" is a floor. Don't let a false "March 2026 shutdown" narrative (which is not true) or an overread of "May 2030" as a hard deadline (which it also isn't, precisely) rush a migration decision that doesn't otherwise need to happen yet.

Coexistence is a legitimate strategy, not just a stopgap. Nothing in the documented facts here requires an all or nothing cutover. A B2C tenant can keep serving an existing product while new products or new customer facing surfaces get built directly on External ID external tenants. The two systems are separate tenants with separate user bases unless you deliberately build a bridge between them, there's no automatic data sharing.

The workflow (copy this).

When someone asks "should we migrate off B2C," work through this in order rather than reaching for a gut answer:
Confirm what's actually true: no forced deadline exists; end of sale (new customers only) was May 2025; only Premium P2/Identity Protection in B2C was discontinued March 2026; support continues at least through May 2030. Correct any "B2C is being shut down" framing immediately, it's the most common wrong premise driving urgency that isn't real.
Run the Migration Policy Analyzer against the actual B2C tenant's custom policies and get the real four bucket breakdown rather than estimating from memory.
For anything landing in "Custom Development Required," scope what a custom authentication extension replacement would actually take, respecting the 2,000 ms / 1 retry / 50 req sec limits from Part 8.
For anything landing in "Not Currently Supported" or "Architecture Incompatible," determine whether your product actually depends on that specific capability or whether it's incidental.
Separately, evaluate new work on its own merits, new products don't need to wait for an old product migration decision, since B2C being closed to new customers only affects genuinely new tenants, not ongoing use of an existing one.
Make the call as a cost/benefit decision with a stated timeline you chose, not one imposed by a deadline that doesn't exist.

Produce the artifact.

A short migration decision memo: current state (B2C tenant, what it depends on), Migration Policy Analyzer results summarized by bucket, an honest cost estimate for the "Custom Development Required" bucket, an explicit list of anything in "Not Supported"/"Incompatible" and whether your product actually needs it, and a recommendation with a chosen timeline, explicitly noting that the timeline is a business choice, not a response to a Microsoft imposed deadline.

Pitfalls.
Repeating "B2C retires March 2026", this is the single most common misstatement in circulation about this product and it is not true; only the Premium P2 tier was discontinued that date.
Treating "at least May 2030" as if it were a scheduled shutdown date rather than a floor commitment.
Panicking about the March 2026 P2 change if your B2C tenant was never using Identity Protection features to begin with, the change doesn't affect you.
Blocking new, unrelated product work on an old B2C tenant's migration timeline, they're independent decisions unless you've deliberately coupled them.
Estimating migration cost without running the Migration Policy Analyzer first, guessing at custom policy complexity from memory is exactly the kind of mistake this tool exists to prevent.
Assuming coexistence requires some special dual tenant feature, it doesn't; it's just operating two separate tenants and deliberately choosing not to force a cutover.

Terms used.
End of sale, the point after which new customers cannot purchase/create a product; existing customers are unaffected.
Deprecation / discontinuation, Microsoft's terminology for a specific tier or feature being removed, distinct from the whole product being retired.
Coexistence, running two identity systems (e.g., an existing B2C tenant and a new External ID tenant) in parallel, serving different products or surfaces, without a forced cutover.
Migration Policy Analyzer, the tool (introduced in Part 3) used to assess custom policy migration difficulty before committing to a timeline.

Going deeper.

This closes the ladder. For protocol level mechanics that sit underneath everything in this guide, how OAuth 2.0, OIDC, and PKCE actually work at the wire level, independent of any specific vendor, see the companion guide, since those mechanics aren't Entra specific and are worth understanding on their own terms. For the tenant type decision this whole guide builds from, revisit Part 1.


Part 5. Workforce Vs External Tenants.

Two Products, One Platform: Workforce vs External Identity.
Microsoft Entra External ID is an umbrella term covering two different tenant configurations chosen at creation time, a workforce tenant and an external tenant, plus the real, widely mis stated status of Azure AD B2C, which is not retiring in March 2026.

Tier: Beginner Lesson handle: A one page decision memo: given a described project (who are the users, employees, partners, or the public, and what do they need to do), state which tenant configuration you would create, and list the four or five downstream consequences that follow from that choice.

Intuition.

Picture a company that owns two buildings on the same street.

The first building is the headquarters. Employees badge in every morning. Contractors and partner company staff sometimes visit, and when they do, reception issues them a temporary visitor badge tied to their own company's ID, someone from the partner firm doesn't get a brand new headquarters employee badge made from scratch; the front desk recognizes their existing credential and lets them through with visitor level access. The building's security policies are written for a known, enumerable population: people on the payroll, plus a manageable list of known partner organizations. The security desk can say "let anyone from Accounting into the server room" or "this specific external auditor gets access to the finance floor only, and only this week."

The second building, a few blocks down, is a retail storefront. Anyone walking in off the street is a potential customer. The business has no idea in advance who these people are, how many will show up, or what company (if any) they belong to. The storefront doesn't ask visitors to prove they work for a partner organization, it asks them to open an account, right there at the counter, in under a minute, so they can start buying things. The storefront's security posture is built around a completely different problem: not "let known people through," but "let a self service crowd sign up quickly and safely, at whatever volume shows up today."

You would never run the headquarters and the storefront out of the same front desk, using the same badge system, governed by the same policies. The badge that makes sense for a payroll employee (deep internal access, provisioned by IT, revoked the day someone quits) makes no sense issued to a random shopper. The self service signup flow that makes sense for a shopper (email, password, done) makes no sense as the front door to a server room. The populations are different, the trust models are different, and so the buildings, separately staffed, separately configured, exist side by side under the same company.

This is the picture to hold for Microsoft Entra External ID. "External ID" is not one building; it's the company that owns both buildings. Underneath that umbrella sit two genuinely different tenant configurations:
A workforce tenant, the headquarters. It's built for employees and internal apps, and it lets outside partners in through a visitor badge mechanism called B2B collaboration, where a partner's existing identity is trusted and given a scoped, often temporary badge into your building.
An external tenant, the storefront. It exists, in Microsoft's own words, "exclusively for External ID scenarios where you want to publish apps to consumers or business customers." This is the tenant configuration commonly called CIAM (Customer Identity and Access Management).

You decide which building you're constructing when you create the tenant. It is not a setting you flip later. Get this decision right at the start, and every downstream choice in this guide, which authority host you point your app at, which Conditional Access controls are even available to you, how billing works, whether ID Protection exists at all, falls out of it automatically.

What's actually happening.

External ID is a product name, not a single tenant type.

Microsoft Entra External ID reached General Availability on May 15, 2024 (public preview had run since May 2023). It is Microsoft's current identity platform for anything involving people outside your own workforce, partners, vendors, and the general public, and it is the product Microsoft now points new customers toward, superseding Azure AD B2C for anyone starting fresh.

But "External ID" is not itself a single kind of tenant. It's an umbrella term over two scenarios, and the thing that distinguishes them is tenant configuration, decided when the tenant is created:
Workforce tenant. This is the traditional Entra tenant type: your organization's employees and internal applications live here. When people from outside your organization need access, a contractor, a partner company's staff, an auditor, they come in through B2B collaboration, where the external tenant's own identity (their own company's Entra tenant, or a personal account) is federated in and granted scoped access to specific resources. The external party is a guest in your house; they keep their own front door.
External tenant. This tenant type exists, per Microsoft's own documentation, "exclusively for External ID scenarios where you want to publish apps to consumers or business customers." There's no "employee" concept here in the workforce sense, the population is whoever discovers your app and signs up. This is the CIAM tenant: the storefront.

The word "External" appears in both the umbrella product name and the specific "external tenant" configuration, which is a genuine source of confusion worth naming explicitly. When someone says "we're using External ID," you have to ask which tenant type they mean, because the answer changes almost everything else in this guide.

The decision is made once, at tenant creation, not a toggle.

This is the detail that trips people up most: you do not create a tenant and later flip a setting to turn it from "workforce" into "external" or back. The tenant configuration is chosen when the tenant is created and shapes the tenant from that point forward. If you build for the wrong population, the fix is not a settings change, it's standing up a new tenant of the correct type and moving your app registrations, users, and configuration over to it.

This is exactly like the two buildings picture: you don't renovate the headquarters into a storefront over a weekend by moving some furniture. You decide, at the moment you sign the lease, which kind of building you're building, because the wiring, the security systems, and the staffing are different from the foundation up.

Why one tenant can't serve both audiences well.

It's tempting to ask: why not just use one tenant for everything and sort out access with permissions? The two buildings analogy again explains why not. A workforce tenant is optimized for a known, governed population, IT provisions accounts, Conditional Access can target specific named groups, sign in risk and identity protection tooling assume you can reason about "this specific employee's" baseline behavior. An external tenant is optimized for an unknown, self service, high volume population, sign up flows have to work for a stranger who has never touched your systems before, at whatever scale shows up, with billing and rate limits built around that assumption.

Trying to force one tenant to do both jobs means every feature has to compromise for the other audience. That's why Microsoft split them at the tenant level instead of trying to build one configuration flexible enough for both, and why the practical engineering advice is simple: figure out who your users actually are (employees and known partners, versus an open public or business customer signup base) before you create anything.

Here's that audience question laid out as a routing decision, with the concrete consequences attached to each branch:

A few of these deserve a plain language gloss before the later lessons dig into each one individually:
Authority host is the URL your application actually talks to for sign in. Workforce tenants use the familiar login.microsoftonline.com. External tenants use a distinct host built from your tenant's name, this is covered properly in Lesson 2 and Lesson 4, but the short version is: these are not interchangeable, and pointing an external tenant app at the workforce host (or vice versa) will not work.
Conditional Access is Entra's policy engine for "require MFA here," "block sign in from this location," and similar rules. In a workforce tenant you get the full feature surface, including targeting specific named groups and reacting to calculated sign in/user risk. In an external tenant, that surface is deliberately narrowed, you can include all users and exclude specific users or groups, but you cannot positively target a group, and risk based conditions aren't available because ID Protection itself isn't available in external tenants.
MAU billing (monthly active users) works differently by design: a workforce tenant only counts guest users (B2B collaboration accounts) toward CIAM style billing, while an external tenant counts every user who signs in, regardless of what role they hold. This makes sense once you remember the external tenant's whole premise is an unbounded public signup base, there's no "employee" carve out to exclude from the count.

None of this is exhaustive at this point in the guide, it's meant to make the shape of the decision concrete, not to be the final word on Conditional Access or billing. Those get their own lessons later on this ladder.

The umbrella, drawn as an umbrella.

It helps to see the naming relationship as a picture, because the terminology genuinely overloads the word "External":

Read this diagram as: "External ID" the product sits over both tenant configurations. The external tenant configuration is the one that does the job Azure AD B2C used to do, publishing customer facing apps, which is why External ID is described as superseding B2C for new customers. It does not mean B2C stopped working, which is the subject of the next section, because that specific mix up is the most common factual error people repeat about this whole space.

Correcting the dominant myth: B2C is not retiring in March 2026.

If you search around this topic, you will run into a claim, repeated across blog posts, secondary "CIAM comparison" pages, and AI generated summaries, that says something like "Azure AD B2C tenants retire on March 15, 2026." This claim is false, and it should not be repeated.

Here is what Microsoft's own Azure AD B2C FAQ actually states, and the three real dates are genuinely different things:
May 1, 2025, end of sale. From this date, Azure AD B2C is no longer available to purchase for new customers. If you already had Azure AD B2C, this date does not affect you; you continue using the product.
March 15, 2026, Premium P2 tier discontinued, not the whole product. Only the Premium P2 pricing tier stopped being offered. Tenants on P2 automatically switch to P1. The practical consequence of losing P2 is that ID Protection leaves B2C tenants, that specific capability, which lived in the P2 tier, is no longer available there. Nothing else about B2C stops on this date.
"At least May 2030", Microsoft's stated support floor. Microsoft's own language commits to continuing to support Azure AD B2C "until at least May 2030." Read that phrase carefully: it is a floor, not an end date. It tells you support will not end before May 2030; it does not tell you support ends at May 2030, and it should never be presented as a retirement date.

Two more details worth being precise about, because they're exactly the kind of thing that gets flattened in a re telling:
The P2 discontinuation and the end of sale are officially treated as separate topics in Microsoft's own FAQ, they are not the same event described twice, and conflating them is part of how the "March 2026 retirement" myth gets constructed.
The P2 retirement does not touch workforce tenants at all. ID Protection continues to be available for business guests in a workforce tenant; what changed is specific to B2C tenants running the P2 tier.

Nowhere in any of this is there a forced migration deadline for existing B2C customers. If you hear someone assert one, ask for the specific first party source, because the widely repeated "March 2026" claim traces back to secondary sources conflating the P2 tier change with a full product retirement that Microsoft has not announced.

Here is the same information laid out as a timeline, with the false claim marked explicitly as false rather than silently omitted, because if a reader has already absorbed the myth, correcting it requires naming it directly:

The engineering takeaway from all of this is not "don't worry about migration", it's "don't let a false deadline drive your planning." If you're running Azure AD B2C today, you have a real, supported product with a documented multi year runway. Whether and when to move to External ID's external tenant is a genuine architectural decision, covered properly in Lesson 10 of this guide, but it is a decision you get to make deliberately, not one forced on you by a March 2026 date that does not exist in Microsoft's own documentation.

Putting the two threads together.

By the end of this lesson, you should be able to hold two separate but related facts at once:
External ID's two tenant configurations are a fork made at creation time. Ask "who are my users" first, employees plus known partner organizations point you to a workforce tenant with B2B collaboration; an open public or business customer signup base points you to an external tenant. That choice then determines your authority host, your Conditional Access surface, your ID Protection availability, and your billing model, all of which are covered in depth later in this guide.
Azure AD B2C is a real, separate, still supported product, not a doomed one. It reached end of sale in May 2025 for new customers, lost only its Premium P2 tier (and, with it, ID Protection) in March 2026, and carries a support commitment running to at least May 2030. If you inherit a B2C environment, you are not on a forced clock, you are choosing when, or whether, to move to an external tenant on External ID.

Everything else in this ladder, app registration, user flows, MSAL wiring, token validation, claims, identity providers, extensibility, scale limits, and the eventual migration/coexistence decision, assumes you've made the tenant configuration call correctly here in Lesson 1. Get this fork right, and the rest of the guide builds cleanly on top of it.

The workflow (copy this).

Use this checklist any time you're starting a new project that touches Entra identity, or auditing an existing one:

Step 1, Name the actual population.
Write down, in plain language, who signs in. Not "users", be specific: "employees of our company," "staff at three named partner firms," "anyone who downloads our consumer app," "any business that wants to sign up as a customer." If the list includes both an internal, known population and an open public population, that's a signal you may need two separate tenants for two separate apps, not one tenant trying to do both jobs.

Step 2, Route the population through the audience question.
Apply the flowchart above. Known employees plus a manageable list of partner organizations becomes workforce tenant, external access via B2B collaboration. Consumers or an open business customer base becomes external tenant.

Step 3, Write down the downstream consequences you're accepting.
For whichever branch you land on, list at minimum: which authority host your apps will point to, what the Conditional Access surface looks like, whether ID Protection is available, and how MAU billing will count your users. You don't need to master any of these yet, later lessons cover each in depth, but naming them now catches a wrong turn before you've built anything on top of it.

Step 4, If Azure AD B2C is already in the picture, get the dates straight before deciding anything.
If an existing system already runs on Azure AD B2C, resist the urge to panic migrate off a rumored March 2026 deadline. Confirm your actual constraint: are you on the P2 tier and relying on ID Protection (which is what actually changes in March 2026)? Are you a net new customer who can no longer purchase B2C (the May 2025 change)? Or are you an existing B2C customer under no forced deadline at all, free to plan migration on your own timeline within the "at least May 2030" support floor?

Step 5, Confirm the choice is a creation time decision, not a later toggle.
Before creating any tenant, double check that everyone involved understands this is not reversible with a settings change. If there's real uncertainty about the audience, that uncertainty needs to be resolved before tenant creation, not worked around afterward.

Produce the artifact.

The artifact for this lesson is a one page decision memo. Use this template:

To use this template on a real project:
Fill in "Who are the users?" with a specific, named description, not a placeholder word like "users."
Walk the routing flowchart from this lesson and check the correct box.
List the consequences you know today; leave a note next to anything you don't yet understand well enough to state confidently (later lessons will fill these in).
If B2C is anywhere in the picture, fill out the status check section explicitly rather than assuming a deadline.

This memo is meant to be short enough to write in ten minutes and durable enough to catch a wrong tenant type decision before any code exists.

Pitfalls.

Pitfall 1: Trying to serve both audiences from one tenant.
The tell: A project has both "internal employee dashboard" and "public customer signup" requirements, and someone proposes building both against a single tenant to "keep things simple."

Fix: Split them. The tenant configuration is chosen once at creation and is optimized for one population's trust model. Build the internal dashboard against a workforce tenant (with B2B collaboration for any partner access) and the public facing app against a separate external tenant. This isn't extra complexity for its own sake, it's the platform matching two genuinely different security and scale problems to two genuinely different tools.

Pitfall 2: Assuming the tenant type can be changed later with a setting.
The tell: A team creates a tenant to get started quickly, planning to "figure out the workforce vs external question later" or assuming there's a toggle to flip once requirements firm up.

Fix: There isn't one. The configuration is set at tenant creation. If the wrong type gets built out, the correction is standing up a new tenant of the right type and migrating configuration, app registrations, and users, not a settings change. Resolve the audience question (Step 1 and Step 2 of the workflow above) before creating the tenant, even if that means a short delay.

Pitfall 3: Repeating "B2C retires March 15, 2026" without checking the source.
The tell: A team decides to rush a B2C migration, or writes it into a roadmap as a hard deadline, based on a blog post, a "CIAM comparison" article, or an AI generated summary rather than Microsoft's own FAQ.

Fix: Go to the source. Microsoft's Azure AD B2C FAQ states three distinct things, end of sale (May 1, 2025), Premium P2 tier discontinuation (March 15, 2026, affecting only P2 tenants and only removing ID Protection from them), and a support commitment to "at least May 2030." None of these is a forced migration deadline for existing B2C customers. If a document or a person asserts a hard retirement date, ask them to point to the specific first party sentence, the myth does not survive that request.

Pitfall 4: Confusing "External ID" the product with "external tenant" the configuration.
The tell: Someone says "we're on External ID" as if that alone tells you which tenant type, and therefore which authority host, which Conditional Access surface, which billing model, is in play.

Fix: Always ask the follow up question: workforce tenant or external tenant? "External ID" names the umbrella product; it does not, by itself, specify the tenant configuration. Get in the habit of stating the tenant type explicitly in documentation and conversation rather than relying on the ambiguous shorthand.

Pitfall 5: Treating B2B collaboration and external tenant CIAM sign up as interchangeable.
The tell: A design proposes using B2B collaboration (the workforce tenant mechanism for inviting known outside parties) to onboard an open public signup base, or conversely proposes standing up an external tenant just to grant a handful of named partner company employees access to an internal tool.

Fix: Match the mechanism to the population. B2B collaboration assumes a bounded, identifiable set of outside organizations you're inviting in with their own existing credentials, it is not a self service signup flow for strangers. An external tenant's user flows assume the opposite: an unbounded population signing themselves up. Using the wrong mechanism for the wrong population either breaks down at scale (B2B collaboration wasn't built for open public signup) or adds unnecessary overhead (standing up a full external tenant for a handful of known partner staff who could simply be invited as B2B guests).

Terms used.

Microsoft Entra External ID: Microsoft's current identity platform product for handling anyone outside the core employee population, partners and the general public. Reached General Availability on May 15, 2024. Supersedes Azure AD B2C for new customers. An umbrella term covering two distinct tenant configurations: workforce and external.

Workforce tenant: The traditional Entra tenant type, built for an organization's own employees and internal applications. External parties, partner company staff, contractors, auditors, are granted access through B2B collaboration rather than through self service signup.

External tenant: A tenant configuration that exists, in Microsoft's own description, "exclusively for External ID scenarios where you want to publish apps to consumers or business customers." This is the CIAM tenant type, the one built for self service public or business customer signup at scale.

CIAM (Customer Identity and Access Management): The general industry term for identity systems designed around consumer or business customer facing signup and sign in, as opposed to internal workforce identity. In this platform, the external tenant is the configuration that implements CIAM.

B2B collaboration: The mechanism by which a workforce tenant grants scoped access to people from outside the organization, using their own existing identity (their employer's tenant, or a personal account) rather than issuing them a brand new internal account. The "visitor badge" mechanism in the two buildings analogy.

Azure AD B2C: Microsoft's older customer identity product, predating External ID. Still a real, supported product as of this writing, not retiring on any announced date. Reached end of sale for new customers on May 1, 2025; its Premium P2 tier was discontinued on March 15, 2026 (P2 tenants auto switch to P1, and ID Protection leaves B2C tenants as a result); Microsoft has committed to supporting it until at least May 2030.

End of sale: The date after which a product can no longer be purchased by new customers, while existing customers continue to use it unaffected. For Azure AD B2C, this was May 1, 2025.

Premium P2 tier: A pricing tier that, among other things, included ID Protection for B2C tenants. Discontinued March 15, 2026; P2 tenants were automatically switched to P1, and ID Protection is no longer available in B2C tenants as a consequence. Does not affect workforce tenants.

ID Protection: A Microsoft Entra capability that evaluates sign in and user risk (for example, detecting anomalous sign in patterns) and feeds that risk signal into Conditional Access policies. Available in workforce tenants; not available in external tenants; was available in B2C tenants only under the Premium P2 tier, and left B2C tenants when P2 was discontinued.

Conditional Access: Entra's policy engine for enforcing access rules, requiring MFA, blocking sign in from certain locations or device types, and similar controls, based on conditions evaluated at sign in time. The available surface differs meaningfully between workforce and external tenants, covered in depth in Lesson 7.

MAU (Monthly Active Users): The billing unit for CIAM style tenants, counting distinct users who authenticate within a given month. Workforce tenants bill MAU only for guest users (B2B collaboration accounts); external tenants bill MAU for all users, regardless of role or account type.

Authority host: The URL an application is configured to use for authentication requests. Workforce tenants use login.microsoftonline.com; external tenants use a tenant specific host. The two are not interchangeable, and this distinction is covered in full in Lesson 2 and Lesson 4.

Going deeper.

Read:
Microsoft's official comparison of supported features between workforce and external tenant configurations lays out, side by side, exactly which capabilities exist in each. Reading it after this lesson turns the abstract "two buildings" picture into a concrete feature checklist.
The Azure AD B2C FAQ, read directly rather than through a secondary summary, is the single best antidote to the March 2026 myth, it states the three real dates in Microsoft's own words, in one place.
The External ID GA announcement is worth reading once for the framing Microsoft itself uses to describe why the product exists and what problem it solves relative to B2C.

Practice:
Take three real or hypothetical projects, an internal HR tool, a partner facing vendor portal, and a consumer mobile app, and run each one through the Step 1/Step 2 workflow in this lesson. Notice that the vendor portal is the interesting case: partner staff are "external" in a colloquial sense but usually belong in a workforce tenant via B2B collaboration, not an external tenant, because they're a bounded, known population rather than an open public signup base.
If you have access to any existing Entra tenant (workforce or B2C), find where its tenant type or configuration is stated, and confirm you can point to the specific setting or documentation that tells you which kind it is. Getting comfortable identifying "which building am I in" on a real tenant is more useful than memorizing the distinction in the abstract.
Write out, from memory, the three real B2C dates and what each one does and does not mean. Then check yourself against the FAQ. This lesson is unusually vulnerable to the "I read it once, then repeated the myth anyway" failure mode, the check yourself exercise is worth doing deliberately.

Bridge to Lesson 2:
You now know which building you're constructing and why the choice is made once, at creation time, rather than toggled later. Lesson 2 takes the external tenant specifically, since that's the CIAM path this guide focuses on, and walks through what actually gets created inside it: the tenant itself, the app registration constraints that are forced on you (single tenant only, a restricted permission surface, only one role that can manage apps), and the ciamlogin.com authority host that Lesson 1 mentioned but didn't yet explain. That's where the abstract "external tenant" branch of this lesson's flowchart turns into something you can actually build against.


Part 6. External Tenant And App Registration.

The External Tenant and the App Registration.
Getting the ciamlogin authority, the forced single tenant account type, and the restricted permission surface right before anything else.

Tier: Beginner Lesson handle: Deliberately mis point a client at the wrong authority host, capture the exact failure, then register a real app the right way and write down every constraint the portal forces on you.

Intuition.

Think about a hotel with two separate front desks in the same building. One desk is for employees checking into the staff wing, badge readers, internal directories, the works. The other desk, in a completely different wing with its own street entrance, is for hotel guests. Guests never see the staff badge system. They check in with a name and a credit card, and the desk clerk who serves them has a much shorter list of things they're allowed to do: check a guest in, hand over a room key, take a payment. That clerk cannot look up an employee's payroll record, cannot issue a master key, and cannot let a guest wander into the staff only areas. The narrowness isn't a bug in the guest desk's design, it's the entire point of having a separate desk. A guest facing desk with the same privileges as the staff desk would be a security incident waiting to happen.

An external tenant in Microsoft Entra External ID is that guest wing. It has its own address, literally a different hostname than the one you'd use for employee sign in, and everything you register inside it inherits a narrower, guest appropriate set of defaults. In the previous lesson you learned that choosing "external tenant" versus "workforce tenant" is a decision made once, at creation time, like deciding which wing of the building you're building. This lesson is about what happens once you're standing in that wing and you want to register an application: which door it can use, what identity it's allowed to claim, and what it's allowed to ask for.

The single most consequential fact in this lesson is the address of the front desk itself, the authority host. Get this wrong and nothing else in the chapter matters, because every symptom downstream (failed logins, confusing token errors, broken single sign on) traces back to a client that walked up to the wrong door.

What's actually happening.

The authority host.

Every OAuth2/OIDC client needs to know one thing before it can do anything else: where to send the user to sign in, and where to exchange a code for tokens afterward. That location is the authority, the base URL the client is configured to trust.

For an external tenant, the authority is always of the form:

This is a distinct host from the two other Microsoft identity authorities you may already know or discover while reading around this topic:
login.microsoftonline.com, the workforce authority. This is what employee facing, internal app sign in uses. It is not the external tenant's authority, even though it is often the first thing people paste in out of habit because it's the one they've used before., the old Azure AD B2C authority. If you or a teammate has prior B2C experience, this is the host your fingers will type by muscle memory. It is a different product, and it is not the host an external tenant uses.

Microsoft's documentation is explicit that apps in external tenants must always use the ciamlogin.com form, not "usually," not "unless you have a reason." There is no supported configuration where an external tenant's app is meant to authenticate against login.microsoftonline.com or b2clogin.com.

Why does this matter so much for a "beginner" lesson? Because the failure mode when you get it wrong is not a clean, obvious error like "wrong hostname, please fix." Depending on exactly how you got it wrong, you can get anything from a generic sign in page that looks plausible but belongs to the wrong product, to a redirect mismatch, to a token that validates against the wrong metadata later on (a problem you'll meet properly in the tokens lesson). The authority host is the root of the whole trust chain. If the root is wrong, everything built on it is unreliable in ways that are easy to misdiagnose as some other bug.

Why the SSO cookie makes this worse than a typo.

There's a second reason the authority host deserves this much attention: the single sign on session cookie is set on the authority host itself, either the default ciamlogin.com host or, if you've configured one, a custom URL domain you own. That cookie is what lets a user who already signed into App A skip re entering credentials when they open App B, as long as both apps point at the same authority.

If your apps don't consistently point at the exact same URL domain, say, one app uses the default ciamlogin.com host and another was configured (correctly, for its own purposes) against a custom domain you set up later, the SSO cookie set by one authority is invisible to the other. The user gets prompted to sign in again, and it looks like a broken feature rather than what it actually is: two apps quietly talking to two different front doors that don't share a cookie jar. The documentation's warning here is blunt: use a single URL domain across your app estate, or SSO breaks. This isn't a performance optimization you can defer, it's a decision that has to be made consistently across every app you register in this tenant, from day one.

The forced account type: single tenant, no exceptions.

When you register an app in a workforce tenant, the portal offers you a menu of account type choices: single tenant, multi tenant, multi tenant plus personal Microsoft accounts, personal accounts only. That menu is a real decision workforce developers make, because a workforce app might genuinely need to accept sign ins from other organizations' Entra tenants.

In an external tenant, that menu effectively collapses to one option: "Accounts in this organizational directory only (single tenant)." Multi tenant and personal Microsoft account options are not offered as choices for apps registered in an external tenant. If you've registered apps in a workforce tenant before, this is the moment that catches people off guard, they go looking for the multi tenant checkbox out of habit and it simply isn't there for this scenario.

The reason this makes sense once you think about it: an external tenant already is the "let outsiders in" scenario. Its entire purpose is publishing apps to consumers or business customers who have no organizational relationship with you at all, they're not "another tenant's employees," they're the general public or your business customers, and they get there through the user flows and identity providers you configure (covered in the next lesson), not through the multi tenant federation mechanism workforce apps use. Multi tenant account types solve a different problem, one org's app accepting sign in from another org's directory, and that problem doesn't exist in the external tenant world, so the option isn't there to select.

The platforms you can register.

An app registration in an external tenant supports these platform types:
Public client (mobile/desktop), apps that cannot securely hold a secret, like a native mobile app or desktop app.
Web, traditional server rendered or confidential web apps that can hold a client secret or certificate.
SPA (single page application), browser based JavaScript apps using authorization code with PKCE.
Native authentication, a mobile and SPA specific configuration that lets the app build fully custom in app sign in UI instead of redirecting to a browser. You'll meet this properly in the extensibility lesson later in the ladder; for now, just know it's a platform option that exists specifically for external tenants and has its own extra configuration switches beyond picking the platform.

There's no "desktop app with implicit grant" surprise menu, no exotic platform types left over from older product generations. The list is short and each entry maps to a real client shape you're likely to actually be building.

The permission surface: deliberately starved, on purpose.

This is the part that trips up engineers coming from workforce Entra ID the hardest, because workforce habits train you to reach for Microsoft Graph scopes freely, Directory.Read.All, User.ReadWrite.All, whatever the feature seems to need, and consent your way through it.

In an external tenant, the available API permissions for an app registration are restricted to:
Microsoft Graph offline access
Microsoft Graph openid
Microsoft Graph User.Read
Delegated permissions you've defined on your own APIs ("My APIs", the custom scopes you expose from your own backend's app registration)

That's the entire menu. You cannot add arbitrary Microsoft Graph scopes to a customer facing app registration in an external tenant, because the whole point of an external tenant is that the people signing in are not organizational members whose directory data you have any business reading. A consumer signing up for your product has no "manager," no "department," no group memberships in your org's sense, pulling broad Graph scopes for that identity doesn't make sense architecturally, and the portal doesn't offer you the option to try.

There's a consent detail worth internalizing here too: only an admin can consent to permissions on behalf of the organization for these apps, there's no path where an individual signing in consumer grants your app broad directory access the way a workforce user might consent to a scope for themselves. This closes off a whole category of accidental over permissioning that's common in workforce app registrations.

The practical rule this produces: if a feature idea requires more than offline access, openid, User.Read, and your own API's scopes, the feature needs to be built as your own API with your own delegated scopes, not solved by reaching for more Graph. That's not a limitation to work around; it's the platform telling you where the boundary of "identity platform" ends and "your product's backend" begins.

The administrative role: Cloud Application Administrator.

The role used to administer apps in external tenants is Cloud Application Administrator. If you're setting up who on your team is allowed to create and manage these app registrations, that's the role to reach for, not Global Administrator by default, and not the Application Administrator role you might expect by analogy if you've only worked in workforce tenants before.

Hard numeric caps worth memorizing now.

Two limits are small enough, and common enough to bump into, that they're worth knowing before you start clicking around the portal rather than discovering them mid project:
100 redirect URIs per app, plenty for normal use (dev, staging, prod, a few preview environments), but if your team is dynamically registering a redirect URI per feature branch preview deployment, you will eventually hit this ceiling and need a different strategy (a single shared redirect URI with app side routing, for instance).
Exactly 1 sign out URL per app, not "up to N," exactly one. If your app has multiple front end surfaces (say, a marketing site and a logged in app on different origins) and each wants its own post logout destination, you cannot register a URL per surface. You register one app registration level sign out URL and your own app logic has to route from there if needed.

Both of these are the kind of limit that's invisible until the day it isn't, and by then it's a mid project surprise instead of a design input.

Putting the whole picture together.

Here's the shape of the decision path you actually walk through when registering an app in an external tenant. Notice how few real forks there are, most of the "decisions" are actually just facts you record, because the portal has already made the choice for you.

The takeaway from this diagram isn't the branches, it's the destination. No matter which platform you started from, you land on the same forced single tenant account type and the same starved permission menu. That convergence is the design: the platform is telling you, structurally, that this is not the place to build anything that behaves like a workforce integration.

Watching the wrong authority failure happen.

The other diagram worth internalizing is what happens when a client is configured against the wrong authority host, because you will, at some point, either do this by accident or (better) do it on purpose as an exercise, and it helps enormously to have already pictured where in the flow it breaks.

The point this diagram is trying to make visible: the failure from a wrong authority doesn't announce itself as "you typed the wrong hostname." It shows up as something that looks like it could be a dozen other problems, an app not found error, a tenant mismatch, a sign in page that doesn't match what you configured. That's exactly why the workflow below has you deliberately break this on purpose: so the error text is something you recognize on sight the first time it happens for real, instead of something you spend an hour debugging from the wrong end.

The shape of what you're creating.

One more way to see the same set of constraints: as a data model. A tenant has app registrations; each app registration has redirect URIs, a set of exposed/consumed scopes, and, the cardinality that trips people up, exactly one sign out URL, not a collection of them.

The on SIGN OUT URL versus the on REDIRECT URI is doing real work in that diagram, it's the same distinction the numeric caps above are making in prose: one of these things is a small bounded collection you get some room to work with, and the other is a single fixed slot with no plural form.

The workflow (copy this).

This is a hands on sequence. Follow it in order, the deliberate failure step in the middle is not optional filler, it's the part of the lesson that makes the authority host fact permanent rather than something you'll forget under pressure three weeks from now.

Step 1, locate your external tenant and its authority host.

In the Entra admin portal, switch into (or create, if you haven't already from the previous lesson) your external tenant. Find the tenant's domain name, this is the portion of the authority. Write down the full authority you expect to use:

Confirm the tenant ID (a GUID) from the tenant's overview page. Keep both values somewhere you'll paste them from, you're about to use them twice, once wrong and once right.

Step 2, register the app registration.

Create a new app registration inside the external tenant. Choose the platform that matches something you'd actually build, SPA is a reasonable default for this exercise since it's easy to test in a browser.

Notice, and write down, what the portal does not offer you:
No multi tenant account type option. Confirm the account type is fixed to "Accounts in this organizational directory only (single tenant)."
No broad Graph permission picker. Look at the API permissions blade and confirm the available Microsoft Graph scopes are limited to offline access, openid, and User.Read, plus anything you've exposed yourself under "My APIs."

Step 3, configure a redirect URI and confirm the sign out URL is singular.

Add a redirect URI appropriate to your platform (for a SPA, typically a value for local testing, or your real app's callback path). Then find the sign out URL field and confirm there is exactly one slot for it, not a list.

Step 4, build a minimal client pointed at the correct authority.

Using whatever client library or even a raw browser URL you're comfortable with, construct an authorization request against:

(This lesson is not teaching PKCE or the full authorization code mechanics, that's web auth's job. The goal here is just to see the correct authority successfully hand you a sign in surface.)

Confirm you land on a sign in experience that belongs to your tenant.

Step 5, deliberately break it: point at the wrong authority.

Now take the exact same request and change only the host, swapping in the workforce authority:

Run it. Record, verbatim, exactly what you see, the error text, the URL you land on, whatever page or message appears. Do not paraphrase it from memory later; copy the actual text now, because the value of this step is having a real specimen of the failure to compare against next time something breaks and you're not sure if it's an authority problem.

Step 6, repeat with the B2C style host, if you have one to test against.

If you have (or can construct) a style URL, try the same substitution there too. You're building a small personal library of "this is what the wrong door error looks like" so that the next time a teammate pastes a stack trace at you, you recognize the shape immediately instead of starting a debugging session from zero.

Step 7, write down the constraint summary.

Before moving to the next lesson, write out, in your own words, the full list of things this tenant forced on you: the authority host format, the account type, the platform you chose, the exact permission list you were offered, the redirect URI cap, and the sign out URL cardinality. You'll want this list fresh in your head for the user flow lesson next, where you'll associate this app registration with an actual sign up/sign in journey.

Produce the artifact.

Write a short reference card, a single page you'd actually pin above your desk or paste into your team's wiki, titled "External Tenant App Registration: What's Fixed vs What You Choose."

Split it into two columns:

Fixed by the platform (no choice offered):
Account type
Available Graph permissions
Sign out URL cardinality (exactly one)
Admin only consent

You choose, within bounds:
Platform type (public client / Web / SPA / native auth)
Redirect URIs (up to 100)
Your own API's delegated scopes

Below the table, in your own words and without looking back at this lesson, write the one paragraph answer to: "Why does an external tenant's app registration have fewer options than a workforce tenant's, and why is that a feature rather than a limitation?"

Then paste in the verbatim error text you captured in Step 5 of the workflow, labeled clearly as "what the wrong authority looks like." This is the part of the artifact that pays for itself the first time a real bug looks like it.

Pitfalls.

Pitfall 1: Pasting login.microsoftonline.com out of muscle memory.

Symptom: You've configured workforce apps before, your fingers type login.microsoftonline.com without thinking, and the failure you get back doesn't obviously say "wrong host", it can look like an app not found error, a tenant mismatch, or an unfamiliar sign in page.

Fix: Make the authority a named constant in your codebase, set once, computed from, and never typed inline at each call site. If you did the deliberate failure exercise above, you now have your own reference specimen of this error to compare against.

Pitfall 2: Bringing B2C authority habits into an external tenant.

Symptom: You or a teammate has prior Azure AD B2C experience and reaches for, or goes looking for a custom policy style host pattern. External ID is a different product from B2C even though both are Microsoft CIAM offerings, see the previous lesson for the full contrast.

Fix: Treat the two products as having genuinely separate authority conventions, not variations on a theme. If your team is running both an old B2C tenant and a new external tenant during a migration, keep the two authority hosts in clearly separately named config, not as two values of the "same" setting.

Pitfall 3: Mixing the default ciamlogin.com host with a custom URL domain across apps.

Symptom: SSO silently fails between two of your own apps, a user who's already signed into App A gets prompted to sign in again on App B, even though both apps are in the same tenant and both work fine individually.

Fix: Confirm every app in your estate points at the exact same URL domain, either all on the default ciamlogin.com host, or all on the same custom URL domain if you've configured one. This is a cross app configuration discipline, not a per app setting you can decide independently each time.

Pitfall 4: Looking for a multi tenant checkbox that isn't there.

Symptom: You go into the account type selector expecting the familiar workforce menu (single tenant / multi tenant / multi tenant plus personal accounts) and can't find the option you want, and start wondering if you're missing a permission or a preview feature toggle.

Fix: There's nothing to find, external tenant app registrations are always single tenant, full stop. If your product genuinely needs to accept sign ins from other organizations' directories, that's a workforce tenant B2B scenario, not something you solve inside an external tenant's app registration.

Pitfall 5: Reaching for broad Graph scopes because that's the workforce habit.

Symptom: A feature seems to call for a Graph permission beyond offline access, openid, or User.Read, say, something that sounds like it needs directory read access, and the portal simply doesn't offer it as an option, or an admin consent request goes nowhere because there's no matching permission to grant.

Fix: Recognize this as a signal, not a bug to route around. The feature almost certainly belongs in your own backend, exposed as a delegated scope under "My APIs," rather than as a Graph permission on the customer facing app. Redesign the feature around your own API surface.

Pitfall 6: Registering a redirect URI per ephemeral environment until you hit 100.

Symptom: A CI/CD pipeline that spins up a preview deployment per pull request, each with its own redirect URI, works fine for months and then starts failing registration calls once the count creeps toward the 100 cap, often because old, unused preview URIs were never cleaned up.

Fix: Either prune stale redirect URIs as part of your pipeline's teardown step, or (more robust) use a single stable redirect URI with app side routing/state to distinguish environments, rather than registering a new one per ephemeral deployment.

Pitfall 7: Assuming each front end surface can have its own sign out URL.

Symptom: You have, say, a marketing site and a logged in dashboard on different origins, and you try to configure a sign out URL for each, only to find the field accepts a single value.

Fix: Register the one sign out URL the app registration allows, and if you need different post logout destinations for different surfaces, handle that branching in your own app logic downstream of that single URL, not in the app registration.

Terms used.

Authority (authority host)
The base URL an OAuth2/OIDC client is configured to trust for authentication, where it sends the user to sign in and where it exchanges codes for tokens. For an external tenant this is always.

External tenant
The Microsoft Entra External ID tenant configuration used exclusively for publishing apps to consumers or business customers, the CIAM scenario. Chosen at tenant creation and not a later toggle (covered in the previous lesson).

Workforce tenant
The tenant configuration for employees and internal apps, admitting external partners as guests via B2B collaboration. Its authority is login.microsoftonline.com, distinct from an external tenant's.

Azure AD B2C
Microsoft's older CIAM product, still supported (see the previous lesson for its real support timeline), with its own distinct authority host.

SSO session cookie
The cookie that lets a user skip re authenticating across apps that share the same trusted session. In an external tenant it is set on the ciamlogin.com host or on a configured custom URL domain, and only apps consistently pointed at that same host benefit from it.

Custom URL domain
An alternative hostname you configure and control, used in place of the default ciamlogin.com host, so that the authority (and its SSO cookie) lives under your own domain. Mechanics not covered in depth here; treat as a known feature whose specifics are out of scope for this lesson.

Account type (single tenant)
The scope of who can sign into an app registration. External tenant app registrations are always fixed to "Accounts in this organizational directory only (single tenant)", multi tenant and personal Microsoft account options are not offered.

Platform (app registration platform type)
The client shape you're registering: public client (mobile/desktop), Web, SPA, or native authentication (mobile/SPA only). Determines which authentication flows and configuration options apply to the registration.

Native authentication
A platform option, available only in external tenants, letting mobile and SPA apps build fully custom in app sign in UI instead of redirecting to a browser hosted sign in page. Covered in depth in the extensibility lesson later in the ladder.

API permission (scope)
A specific capability an app requests consent for. In an external tenant, limited to Microsoft Graph's offline access, openid, and User.Read, plus delegated scopes you define on your own APIs ("My APIs").

Admin consent
Approval granted by an administrator on behalf of the organization for an app's requested permissions. In external tenants, only admins, not individual signing in users, grant this consent.

Cloud Application Administrator
The Entra role used to administer app registrations in external tenants.

Redirect URI
A URL the authorization server is permitted to send the user back to after sign in, carrying the authorization code. External tenant app registrations support up to 100 per app.

Sign out URL
The URL the app registration is configured to redirect to after sign out. External tenant app registrations support exactly one per app.

Going deeper.

On this rung's mechanics:
Once you've done the deliberate wrong authority exercise, do it again but this time vary only the tenant ID (leave the host correct). Compare the resulting error text to the wrong host error from Step 5 of the workflow. Learning to distinguish "wrong host" errors from "wrong tenant ID, right host" errors by eye is a genuinely useful diagnostic skill, and the two failure shapes are not identical.
Look at the app registration's manifest/JSON view in the portal (if available in your tenant) after you've created it. Seeing the account type and platform fields represented as raw configuration values, rather than just portal checkboxes, makes the "there is no multi tenant option" fact concrete rather than something you take on faith.
If your organization has both a workforce tenant and an external tenant, register a trivial test app in each and place the two authority URLs side by side. The visual contrast between and is worth having burned into memory before you're debugging a real incident at 11pm.

On the permission surface boundary:
If you're not yet sure where the line between "identity platform's job" and "your product's backend's job" falls, sketch your product's feature list and mark each feature as either "needs a claim in the token" or "needs data from somewhere else." Features in the second bucket are exactly the ones that belong behind your own API's delegated scopes rather than behind an expanded Graph permission request that the external tenant won't offer you anyway.

Bridge to rung 3:
The app registration you built here has no sign in experience attached to it yet, you exercised the endpoint directly in the workflow above, but a real user needs an actual sign up/sign in journey: what identity providers appear, what fields are collected, how branding looks. That journey is a user flow, and the next lesson teaches how you configure one, and, just as importantly, why there is no XML policy engine underneath it to hand author instead. Keep the constraint list you wrote in Step 7 close by; you'll be associating this exact app registration with the user flow you build next.

See also: L01, Two Products, One Platform L03, User Flows Concepts web auth


Part 7. User Flows Signup Signin.

User Flows: Sign Up and Sign In You Configure, Not Code.
The configured journey model, and the disappearance of the Identity Experience Framework and XML custom policies.

Tier: Novice
Lesson handle: Build a sign up/sign in user flow, associate an app with it, run sign up, sign in, and password reset end to end, and classify every screen element as configurable, brandable, or fixed.

Intuition.

Picture two different jobs: an architect designing a building, and a tenant fitting out a rented office suite.

The architect gets a blank lot. She decides where the load bearing walls go, how the plumbing routes through the floors, how the electrical panel connects to every outlet, how the stairwells are laid out. If she wants a new door where there wasn't one, she can put it there, she is authoring the structure itself, down to the framing.

The tenant gets a suite that already has walls, plumbing, wiring, and a fixed set of possible door locations chosen by the building's original architect. The tenant picks paint colors, furniture, where the reception desk sits, which of the pre cut door openings gets a door installed and which stays a wall. The tenant cannot move a load bearing wall, no matter how much the layout would improve with one moved. If the suite's structure genuinely does not support what the tenant wants, the tenant's options are: live with it, ask the building for an addition (if the building offers one), or find a different building.

Azure AD B2C put you in the architect's position. It gave you the Identity Experience Framework (IEF), an XML based orchestration engine where you wrote out, step by step, exactly what happens during sign up or sign in: which claims get collected, in what order, which external system gets called to validate an email, what transformation happens to a claim before it's stored, which alternate path fires if a user chooses "forgot password" instead of "sign in." You were authoring the structure. If you wanted a step nobody had thought to expose in the UI, you wrote the orchestration step yourself.

An external tenant in Microsoft Entra External ID puts you in the tenant's position. You get user flows, pre built, wizard configured sign up, sign in, and password reset journeys where you choose from a fixed menu of options: which identity providers appear on the sign in page, which attributes get collected during sign up, what the pages look like, and which applications are allowed to use this flow. You are decorating and configuring a structure Microsoft already built and already tested. You cannot see the framing, and you cannot add a room the floor plan doesn't have.

This lesson has one central job: get you comfortable living in the tenant's position instead of the architect's, because that shift in what's possible, and where you go when something isn't possible, governs everything from here forward in this guide. If you keep reaching for "I'll just edit the orchestration XML" and that door doesn't exist, you'll spend hours looking for it. Better to know now: it isn't there, on purpose, and the replacement mechanism (a very different one, covered at rung 8) exists for the narrow set of cases the menu genuinely can't cover.

What's actually happening.

The user flow as the entire authoring surface.

A user flow is a single configured object that defines one journey type, most commonly a combined sign up and sign in flow, sometimes a separate password reset flow. When you create one, you make four kinds of choices, and only four:
Identity providers. Which ways can someone prove who they are on this flow's page? Local email/password, email one time passcode, or a federated identity provider (Google, Facebook, Apple, another Microsoft Entra tenant, a generic OIDC or SAML provider you've wired up separately). You check boxes; you do not write sign in logic.
Attributes collected at sign up. Which fields does the sign up form ask for, display name, a custom attribute like "company size," a required terms of use checkbox? You pick from your tenant's defined attributes (built in ones plus any custom directory extension attributes you've created) and mark each as required or optional on this flow.
Branding. Background image, logo, background color, and layout choices for the pages this flow renders, sign in, sign up, password reset, and related screens. This is company identification work, not interaction design work: you are skinning fixed page templates, not laying out new ones.
Application association. Which app registrations are allowed to send users through this particular flow. A tenant can have more than one user flow, for instance, a consumer facing flow with social login and a business customer flow with only email/password, and each app registration points at exactly the flow it should use.

That's the whole surface. There is no fifth category where you write a step. If a requirement doesn't map onto providers, attributes, branding, or app association, it does not belong to the user flow, it belongs somewhere else in the platform (a Conditional Access policy, a custom authentication extension, your own application code) or it is not currently possible in an external tenant at all. Learning to sort a requirement into the right bucket immediately, instead of hunting through the user flow UI for a setting that isn't there, is the actual skill this lesson is teaching.

The discontinuity: there is no Identity Experience Framework here.

This is worth stating as bluntly as the grounding material states it, because it is the single biggest architectural break between Azure AD B2C and Entra External ID, and getting it wrong costs the most time.

The Identity Experience Framework and its XML custom policies do not exist in external tenants. Concretely, that means none of the following are present, findable, or reachable in any menu, no matter how long you look:
No TrustFrameworkBase.xml or TrustFrameworkExtensions.xml to upload, inherit from, or edit.
No orchestration steps, the ordered list of "do this, then this, then this" that a B2C custom policy strings together.
No claims transformation DSL, the declarative language B2C used to reshape a claim (splitting a full name into first/last, normalizing a phone number, computing a derived value) before it landed in a token or the directory.
No technical profiles, B2C's reusable building blocks that described how to talk to a claims provider, a REST API, or a claims exchange, chained together into a policy.

If your prior experience is B2C, this is the point where your reflex, "I'll open the policy XML and add a step", needs to be retired entirely, not adapted. There is no XML to open. The mental model to replace it with is: the journey is a fixed, Microsoft authored flow through a small number of well tested screens, and the only things you control are which screens/providers are turned on, which fields those screens ask for, and how they're skinned. Anything beyond that fixed shape is not a "harder version of configuring a user flow", it's a different kind of work entirely, using custom authentication extensions, which hook into specific events in the flow (like "right before the token is issued") with a REST call rather than reshaping the flow's internal steps. That mechanism has real teeth, hard timeouts, retry limits, a shared rate budget across the whole tenant, and it's the subject of a later rung in this guide. The reason to plant this fact now, at the very first lesson that touches the login journey, is that every later idea about extending or customizing behavior needs to route through "is this an event I can hook" rather than "is this a step I can insert," and that reflex only forms if you retire the XML mental model here, before you've built habits around it.

One consequence worth internalizing early: because there's no orchestration DSL, there's also no place to chain together an arbitrary sequence of external validation calls, claims exchanges, and conditional branches the way a sprawling B2C policy could. If a requirement genuinely needs that kind of multi step orchestration, "call system A, transform the result, conditionally call system B, merge the claims, then continue", that is very likely a requirement an external tenant's user flow cannot satisfy on its own, and it belongs on the list of things to escalate to a product conversation, not something to solve by digging deeper into flow configuration.

The "Stay signed in?" prompt, a small case study in where knobs live now.

Here's a concrete, easy to verify example of the same lesson at smaller scale, and it's worth internalizing early because it trips people up in QA constantly.

When a user signs in through an external tenant, they will, by default, see a "Stay signed in?" prompt after entering credentials, asking whether to keep them signed in on that device. If you come from a workforce tenant background, you may recall a tenant level toggle that turns this kind of prompt on or off directly. That toggle's equivalent does not exist for external tenants. The only lever you have is the persistent browser session Conditional Access session control. Turning that control on or off (as part of a Conditional Access policy scoped to your external tenant apps) is what changes or suppresses the prompt, not a setting inside the user flow itself, and not a tenant wide switch.

This is a miniature version of the whole lesson: fewer knobs exist than you might expect from prior experience, and the knobs that do exist often live in a different subsystem than the one you'd instinctively check first (Conditional Access, not the user flow editor). Get used to asking "which subsystem actually owns this" before you go looking for the setting.

Configurable, brandable, and fixed, the three buckets.

To make "sort the requirement" concrete, use three buckets when you look at any element on a sign up, sign in, or password reset screen:
Configurable, you turn it on or off, or set its value, through the user flow's settings. Examples: whether Google appears as a sign in option, whether "company name" is collected at sign up and whether it's required, which attributes flow into the token.
Brandable, the element exists in every flow and you cannot remove it or change its behavior, but you can restyle its appearance. Examples: the logo in the header, the background image, the button color scheme.
Fixed, present, laid out, and worded by Microsoft, with no configuration or branding surface exposed at all. Examples: the wording and layout of the "Stay signed in?" prompt itself (its appearance is fixed even though whether it appears is configurable elsewhere via Conditional Access), the general page structure and field ordering conventions, the underlying validation error messages for things like "password too short."

Every element you encounter on these screens sorts cleanly into one of the three. Getting fast at this sort is exactly what turns "I want to change X" into either a five minute settings change or an immediate, correct escalation instead of an hour of searching.

Walking the actual journey.

A user flow, once built and associated with an app, produces a real end to end journey a real person walks through. Concretely, for a combined sign up/sign in flow:
The user lands on the sign in page (branded, with whichever providers you enabled visible as buttons or a local email/password form).
If they're new, they choose "sign up" (or, in a fully unified flow, the same entry point detects a new email and routes them into sign up automatically).
Sign up collects whichever attributes you configured as required or optional, in the fixed layout the flow provides.
The account is created, and the user is signed in, receiving tokens back at their application's redirect URI.
On a later visit, the same user enters credentials (or picks a federated provider), and, depending on your Conditional Access configuration, sees the "Stay signed in?" prompt.
If they've forgotten their password, "forgot password" routes them into a separate password reset journey: verify identity via email OTP or SMS, set a new password, and return to sign in.

Every one of those steps is a screen Microsoft built, tested, and maintains. Your entire job as the flow's author is deciding which providers are present at step 1, which fields appear at step 3, whether step 5's prompt shows given your Conditional Access policy, and how every one of these screens is skinned. None of it is a step you wrote.

Side by side: what actually changed from B2C.

It helps to see the two models next to each other rather than as a list of missing features, because the external tenant model is not "B2C with pieces removed", it's a different shape of system with a different, narrower extensibility mechanism bolted onto it.

The right hand box is not a subset of the left hand box with a few boxes crossed out, it is a genuinely different architecture: configuration over a fixed shape, plus a narrow, budgeted event hook escape valve, instead of a general purpose orchestration engine you author from scratch. That's the trade Microsoft made in the redesign, and it's worth naming as a trade rather than a regression: it also means far less can go wrong inside the journey itself, because you're not authoring orchestration logic that can have bugs.

What this means for how you'll work.

Because the authoring surface is this narrow, the practical workflow for "customizing login" in an external tenant almost never looks like writing code. It looks like:
Opening the user flow's settings and toggling providers or attributes.
Opening the branding settings and uploading assets or setting colors.
Deciding, for a genuinely novel requirement, whether it's a Conditional Access concern, a custom authentication extension concern (covered later), or something to push into your own application after the user already has a token.

The engineers who get frustrated fastest in this product are the ones still hunting for step 5 of a policy that no longer exists. The engineers who move fastest are the ones who, on hitting a wall, immediately ask "which of the four buckets, provider, attribute, branding, app association, does this belong to, and if none, which other subsystem owns it" rather than continuing to search the user flow UI for a setting that was never going to be there.

The workflow (copy this).

Use this sequence any time you stand up a new sign up/sign in experience, or extend an existing one.
Decide how many flows you actually need. One combined sign up/sign in flow per distinct audience (consumer vs. business customer, for example) is typical. Don't build more flows than you have genuinely distinct journeys, each flow is a separate thing to configure, brand, and keep in sync.
Create the user flow and pick its identity providers. Enable local email/password and/or email one time passcode for a baseline. Add federated providers only for the ones you've actually set up (Google, Facebook, Apple, another Entra tenant, or a generic OIDC/SAML connection). Don't enable a provider you haven't wired up, it'll show a button that fails.
Configure the attributes collected at sign up. Start minimal. Add only what you actually need at account creation time; anything else belongs in your own application's profile data, not the directory (this becomes important at the token/claims rung later in the ladder). Mark each attribute required or optional deliberately, every required field is friction at sign up.
Apply branding. Logo, background, colors. This is the "decorate the office suite" step, treat it as a checklist, not a design project, at this stage of the guide.
Associate your application(s). Point each app registration at the correct flow. If you have more than one flow (consumer vs. business), double check each app points at the right one, this is an easy misconfiguration to miss because both flows will "work," just for the wrong audience.
Check the Conditional Access policy governing this app for session behavior. If you need to suppress or force the "Stay signed in?" prompt, this is done here, via the persistent browser session control, not in the user flow.
Run all three journeys end to end, in a private/incognito browser window, exactly as a real user would:
Sign up: create a brand new account through every provider you enabled.
Sign in: sign out and sign back in with the account you just created.
Password reset: trigger "forgot password" and complete a full reset.
Classify every screen element you saw. For each element on each screen, write down whether it's configurable (you set this), brandable (you styled this), or fixed (Microsoft owns this, unconditionally). This is the actual deliverable of this lesson, see below.
When you hit something you can't configure or brand, route it through the flowchart above before assuming it's a bug or a hidden setting. Most of the time the honest answer is "not expressible here," and that's useful information, not a failure to find the right menu.

Produce the artifact.

Build one combined sign up/sign in user flow and one password reset flow (or a unified flow that covers both, depending on what your tenant offers), associate a test application with it, and walk all three journeys, sign up, sign in, password reset, end to end in a private browser window.

Produce a written table with one row per distinct screen element you encountered. Example rows:

The table should have at least one entry per screen for each journey (sign up, sign in, password reset), and at least one entry landing in each of the three buckets. If every row you write is "configurable," you have not looked hard enough at the fixed platform chrome around the flow; if every row is "fixed," you have not actually opened the flow's settings.

Finish with two or three sentences stating, in your own words, why there is no orchestration step equivalent to add here, not "because it's missing," but what specifically replaced it and where multi step, arbitrary custom logic would have to live instead if a real requirement needed it.

Pitfalls.

1. Hunting for the policy XML.
Searching tenant settings, app registration blades, or documentation for something resembling TrustFrameworkExtensions.xml or an orchestration step editor.
Fix: Stop searching. It is not there by design. Reframe the requirement as provider/attribute/branding/app association, or as a candidate for a custom authentication extension (later rung), or as something to solve in your own application after the token is issued.

2. Assuming a workforce tenant toggle exists for the "Stay signed in?" prompt.
Looking for a simple on/off switch on the tenant or the user flow.
Fix: It's governed by the persistent browser session Conditional Access session control, scoped to your app. Configure it there.

3. Treating branding settings as a place to add new fields or logic.
Branding controls appearance only, logo, colors, background. It cannot add a field, reorder the form, or change validation behavior.
Fix: If the need is behavioral, it belongs in attribute configuration (for what's collected) or is genuinely not possible from the user flow at all.

4. Building one giant user flow to serve every audience.
Cramming every possible provider and attribute into a single flow "to be safe" produces a cluttered sign up form and a sign in page with too many options for any individual user's actual context.
Fix: Build one flow per genuinely distinct audience or product surface, and associate the right app registrations to each.

5. Forgetting to associate the app with the flow, or associating it with the wrong one.
The app will still authenticate against whatever flow it happens to be associated with, silently, there's no runtime error that says "wrong flow."
Fix: Verify the association explicitly after creating or changing a flow, and re verify after adding a second flow to the tenant.

6. Over collecting attributes at sign up "in case we need them later."
Every required field is measurable sign up friction, and the directory's per attribute size limits (covered at a later rung) make it a poor place for anything beyond identity relevant facts.
Fix: Collect only what you need at account creation time. Everything else lives in your own application's data store, associated by the user's stable identifier.

7. Testing only in an already authenticated browser session.
Testing sign up in a tab where you're already signed in to a federated provider (Google, Microsoft) can mask real first time user friction and consent screens.
Fix: Always run the end to end walk in a fresh private/incognito window with no existing sessions.

8. Concluding "not possible" too quickly, without checking Conditional Access or the extensibility mechanism.
Some requirements that look impossible from inside the user flow editor are actually solvable elsewhere in the platform, session behavior in Conditional Access, event scoped logic in a custom authentication extension.
Fix: Run the requirement through all four buckets (provider/attribute, branding, Conditional Access, extension) before declaring it genuinely unsupported.

Terms used.
User flow, The configured object in an external tenant that defines a sign up, sign in, or password reset journey: which identity providers appear, which attributes are collected, how pages are branded, and which applications may use it. The entire authoring surface for the login journey.
Identity Experience Framework (IEF), Azure AD B2C's XML based orchestration engine for custom policies. Does not exist in external tenants.
Custom policy, An Azure AD B2C artifact written as XML that defines orchestration steps, technical profiles, and claims transformations. Has no equivalent object in external tenants.
Orchestration step, A single ordered step in a B2C custom policy's journey definition. External tenants have no concept of an orchestration step; the journey shape is fixed.
Technical profile, A reusable B2C building block describing how to talk to a claims provider, REST API, or claims exchange, chained together inside a custom policy. No equivalent in external tenants.
Claims transformation DSL, B2C's declarative language for reshaping claims (splitting, normalizing, computing derived values) mid journey. No equivalent in external tenants; any claim shaping happens through the more limited attributes and claims mechanism covered at a later rung.
Identity provider (IdP), A system a user can authenticate with on a sign in page: local email/password, email one time passcode, or a federated provider like Google or a generic OIDC/SAML connection.
Attribute, A field collected about a user, either built in or a custom directory extension attribute you've defined, configurable as required or optional per user flow.
Branding, The visual customization surface on a user flow: logo, background image, colors, and layout choices for its fixed page templates.
App association, The link between an app registration and the specific user flow it uses for authentication. A tenant can host multiple flows, each associated with different apps.
Persistent browser session (Conditional Access control), The session control that governs whether the "Stay signed in?" prompt appears and whether the resulting session persists across browser restarts. The only lever on that prompt's behavior in an external tenant.
Custom authentication extension, An event scoped REST hook (covered in depth at a later rung) that is the replacement extensibility mechanism for IEF: narrow, budgeted, and triggered at specific events rather than authoring an arbitrary orchestration sequence.

Going deeper.

Once the artifact above is done and you can sort any screen element into configurable/brandable/fixed without hesitation, push a little further before moving to the next rung:

Build a second user flow deliberately. Give it a different provider mix and a different set of required attributes than your first one, and associate a second test app with it. This makes the "one flow per audience" idea concrete instead of abstract, and it's the fastest way to catch yourself if you ever associate an app with the wrong flow later.

Deliberately try to do something the flow can't do. Try to make sign up ask for two different pieces of information depending on which identity provider the user chose, a genuinely orchestration shaped requirement. Confirm for yourself, hands on, that there's no setting for it, and write one sentence on where that requirement would actually have to live (an event scoped extension, or your own app after the token lands).

Trace the "Stay signed in?" prompt to its actual control. Find the persistent browser session setting in your Conditional Access policy, toggle it, and rerun sign in to see the prompt's behavior change. This is the cheapest possible way to build the reflex of "session behavior lives in Conditional Access, not the flow" before you need it under pressure.

Read the four question routing flowchart out loud, from memory, using a requirement you invent yourself, not one from this lesson. If you can route an arbitrary made up requirement to the right bucket without looking at the diagram, you've internalized the model this lesson exists to teach.

The next rung, L04, takes the flow you just built and connects a real client to it, MSAL, redirect URIs, and the actual grant matrix an external tenant will honor. Everything you just classified as "fixed" is what a real client will see rendered back to it during that flow; everything you classified as "configurable" is what changes the shape of the tokens and screens that client receives.

See also: Concepts overview Rubric L02, The External Tenant and the App Registration L04, Wiring a Client L08, Extensibility and Native Auth


Part 8. Client Wiring Msal Pkce.

Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix.
Connecting SPA, web, and mobile clients with MSAL v5.x, and knowing exactly which OAuth2 grants an external tenant honors.

Tier: Novice Lesson handle: Wire a client against using MSAL v5.x, know the external tenant grant matrix cold (including ROPC's absence), register redirect URIs correctly, and triage redirect failures by reading the request URL before touching your own code.

Intuition.

Picture a hotel with a single front desk that issues room key cards. Every guest, whether they walked in off the street, arrived through a travel agency, or are a robot vacuum contracted to clean rooms overnight, has to go through that one front desk to get a key. But not every guest presents the same credentials in the same way. A walk in guest shows a passport at the counter (a browser redirect, a human present). A guest checking in through the hotel's own app on their phone might type a room service code directly into a kiosk without ever seeing the front desk clerk (a decoupled or native flow). The robot vacuum has no face and no passport, it presents a service contract signed in advance and gets a key card mailed to its dock, no human interaction at all (a service to service credential).

What the hotel will never do, no matter how well you know the guest, is hand out a key card because someone whispered the guest's name and room number to the clerk over a payphone. That used to be allowed at some hotels (a shortcut called "just tell us the guest's username and password and we'll trust you"), and it was retired because it meant every app in the building needed to be handed raw guest credentials, which is exactly the kind of thing you don't want spreading around a building full of apps you don't personally audit. If your app is the kind of app that only knows a room number and a passphrase and expects a key card in return, this hotel tells you: build a real kiosk experience instead, or use the front desk properly.

This is the shape of what you are about to learn: a fixed front desk (one authority host), a fixed set of ways guests are allowed to identify themselves (the grant matrix), and a very short list of ways registered guests are allowed to receive their card (redirect URIs). Almost every "my login doesn't work" bug in this system traces back to getting one of those three things wrong, the desk you rang up, the exact door your card was supposed to be delivered to, or asking for a check in method the hotel doesn't offer. This lesson teaches you to recognize all three failure shapes on sight, using MSAL as the toolkit that talks to the front desk on your app's behalf.

One thing this lesson deliberately does not re teach: what a PKCE code verifier actually is, how the authorization code redirect dance works step by step, or what an id token contains versus an access token. Those are protocol level mechanics that are identical whether you are talking to this platform or any other OAuth2/OIDC provider, and the guide already covers them in full, see its OAuth2 roles and grants lesson and PKCE and OIDC lesson. What belongs here, and only here, is what is specific to wiring a client against this platform: which authority host to point at, which of those generic grants this particular front desk actually honors, how MSAL packages the mechanics for you, and how to register the exact doors tokens are allowed to be delivered through.

What's actually happening.

MSAL is the client library layer, not the protocol layer.

MSAL, the Microsoft Authentication Library, is Microsoft's client SDK family for talking to Microsoft's identity platform (workforce tenants, external tenants, and the old B2C tenants alike). It exists so that application developers do not hand roll authorization code construction, PKCE verifier generation, token caching, silent token renewal, and redirect/popup window management themselves. You configure it with an authority, a client ID, and a set of scopes, and it drives the OAuth2/OIDC exchange underneath.

As of this writing, the JavaScript line of MSAL, for vanilla JS/SPA apps and for React, is on the v5.x major version line. Treat "v5.x" as the answer to "what version am I on," not a specific patch number; patch releases ship frequently and pinning an exact number in a guide like this one would go stale within weeks. There is an older package, plain msal (MSAL.js v1), which predates the current architecture and is legacy, if you find it in a codebase you are maintaining, that is a signal the app predates the current SDK generation and a migration is worth scheduling, not a sign that v1 is a valid new project choice.

MSAL exists for other platforms too, MSAL for Android (Kotlin), MSAL for iOS/macOS (Swift), MSAL.NET, MSAL for Python, and so on, and the concepts in this lesson (authority, client ID, scopes, redirect URI) carry across all of them even though the exact configuration object shape differs per platform. This lesson uses the JavaScript SDKs as the running example because that is where SPA and web app wiring most commonly happens, but a mobile team reading this should map "authority + client ID + redirect URI" onto whichever MSAL flavor they're using and expect the same three failure shapes described in the triage section below.

The one authority host.

Every MSAL client configuration needs an authority, the base URL MSAL will construct authorization and token requests against. For an external tenant, that authority is always built on the ciamlogin.com host, in the form or the tenant ID equivalent, depending on how you've configured the tenant subdomain. This was covered as a discovery and validation detail in the tokens lesson; here the point is narrower and purely practical: when you configure MSAL for an external tenant, the authority string you hand it must point at ciamlogin.com, never at login.microsoftonline.com and never at a b2clogin.com host from an old B2C project you copy pasted from.

This matters more than it sounds like it should, because copy paste is exactly how this mistake happens. A developer who has wired up workforce tenant auth before, or who is migrating a B2C app, has login.microsoftonline.com or muscle memory. MSAL will not necessarily error immediately if you get this wrong, depending on exactly what's misconfigured, you can get partway into a flow before something fails, which is worse than an immediate hard error because it wastes debugging time looking in the wrong place. Section "The workflow" below gives you the habit that catches this in seconds instead of an hour.

The grant matrix: what this front desk actually honors.

OAuth2 defines several different grants, different shapes of "prove who you are and get a token" exchange, each suited to a different kind of client. The web auth guide teaches what a grant is and how each one mechanically works. What you need here is the external tenant specific answer to "which of these does this platform actually support," because the answer is not "all of them," and getting this wrong wastes real engineering time chasing an error from a grant the platform will never honor.

Here is the confirmed support matrix for external tenants:

The one line to memorize is the last one. ROPC is not supported in external tenants, and this is a genuine, deliberate break from Azure AD B2C, which did support it. ROPC is the grant where a client collects a username and password directly (in its own UI, not the identity provider's) and exchanges them for a token in one server to server call, no redirect, no browser, no hosted login page. It is convenient for certain trusted first party or headless scenarios, which is exactly why it is dangerous: it trains users and client apps to hand raw credentials to something other than the identity provider's own surface, and it makes phishing, credential harvesting, and MFA bypass trivially easy to build by accident. Modern OAuth2 guidance across the industry has been moving away from ROPC for years, and this platform simply does not offer it as an option in external tenants.

The documented redirect for teams reaching for ROPC, most often mobile teams who want a fully custom in app login screen without a browser redirect, is native authentication, covered in depth in the extensibility lesson later in this ladder. Native authentication gives you the fully custom in app UI you were hoping ROPC would give you, but it does so through a purpose built API surface designed for that use case, rather than by asking your app to become a trusted middleman for raw passwords.

The other row worth calling out explicitly: client credentials only works for v2.0 applications. Client credentials is the grant a daemon or backend service uses to get a token on its own behalf (no user involved at all), think a scheduled job calling an API. If you register an app and configure it in a way that produces a v1.0 style application (an older configuration surface that still exists for compatibility in some tooling), client credentials will not work against it in an external tenant. When you are building a service to service caller, confirm your app registration is a v2.0 application before you spend time debugging a client credentials failure that is actually an app registration generation problem.

Mapping client type to grant.

The practical question an engineer actually asks is not "which grants exist" but "which grant do I use for the client I'm building." Here is the mapping, and it holds for external tenants specifically:
Single page application (SPA), authorization code + PKCE. This is the only grant SPAs should use today; the implicit grant exists and is technically supported, but it returns tokens directly in the URL fragment with no client authentication step, which is weaker than PKCE and is legacy guidance industry wide, not specific to this platform.
Web application with a server side backend, authorization code (with or without PKCE; PKCE is good practice even for confidential clients, as the web auth guide explains).
Native mobile or desktop app, authorization code + PKCE, or native authentication if you want a fully custom in app UI instead of a browser redirect. Never ROPC, it is not offered.
Daemon / backend service with no user present, client credentials, and only against a v2.0 application registration.
A device with no browser at all (a smart TV, a CLI tool, an IoT device), device authorization: the device displays a code, the user enters it on a second device with a browser, and the first device polls for the resulting token.
A backend API that needs to call a further downstream API on behalf of the signed in user, on behalf of.

Notice what is conspicuously missing from this list: there is no client type for which the right answer is ROPC. If you find yourself reaching for it, usually because a design doc says something like "the mobile app collects username and password and calls the token endpoint directly", that is the signal to redirect the design toward native authentication instead, before any code gets written against a grant the tenant will simply reject.

Redirect URIs: the exact doors tokens are allowed through.

An OAuth2 redirect flow ends with the identity provider sending the user's browser (or app) back to a URL your application controls, carrying either an authorization code or, for implicit style flows, tokens directly. That URL, the redirect URI, is not something you can supply freely at request time; it has to be pre registered on the app registration, and the identity provider checks the value in the request against the registered list, rejecting anything that doesn't match exactly.

For app registrations serving external tenants, the concrete limits are: up to 100 redirect URIs per app registration, and exactly one sign out URL per app. The redirect URI ceiling of 100 is generous enough that you're unlikely to hit it in practice, it accommodates things like separate URIs per environment (local dev, staging, production), per platform (web callback vs. mobile custom scheme vs. desktop loopback), and per app variant. The sign out URL limit is stricter and easy to trip over without realizing it: an app can declare only one URL that the identity provider will redirect to after a sign out (front channel logout) completes. If your app has multiple front ends (say, a marketing site and an authenticated app on different subdomains) that both want their own custom "you've been signed out" landing page, you cannot register two sign out URLs and pick per flow, you get one, and your app's own logic has to route from there if you need different post logout destinations for different entry points.

Redirect URI matching is exact string matching, not prefix or pattern matching. and are different strings as far as this check is concerned. This single fact accounts for a disproportionate share of "my login just silently doesn't come back" bugs, and it is the first thing to check in the triage workflow below.

What MSAL is actually doing under the hood, briefly.

You do not need to hand construct the PKCE code verifier/code challenge pair or manage the redirect window yourself, MSAL does this for you once it is configured with the right authority, client ID, and redirect URI. What is worth knowing at a glance, without re deriving the whole protocol (again, that's the web auth guide's job), is the shape of the round trip your configuration produces: your app calls something like a login redirect or login popup method, MSAL builds the authorization request (including the PKCE challenge) and sends the browser to the ciamlogin.com authorization endpoint, the user authenticates there, the browser is redirected back to your registered redirect URI with a code, and MSAL exchanges that code for tokens at the token endpoint, again using the PKCE verifier it generated and cached at the start, invisibly to your application code. Your application's job is to hand MSAL the right configuration; MSAL's job is the mechanics. Most of the debugging value in this lesson lives in getting that configuration exactly right, because MSAL cannot compensate for an authority pointed at the wrong host or a redirect URI that isn't registered.

The sequence, end to end.

The diagram below traces authorization code + PKCE from a SPA through to an authenticated API call. Two details worth watching for as you read it: the id token and the access token are minted by the same token endpoint response but are used for entirely different purposes, the access token goes to your API, the id token never does, and the SPA never has to construct or check a PKCE value by hand; MSAL owns that box in the diagram.

Choosing a grant by client type.

The workflow (copy this).

This is the sequence to follow when wiring a new client, and the sequence to fall back to when an existing client stops authenticating.

1. Confirm the app registration is configured for the grant you intend to use.
Check the platform type registered (SPA, Web, public client/mobile desktop) and, if you're using client credentials, confirm the app is a v2.0 application. A grant that's technically supported tenant wide can still fail for a specific app if the app registration's platform configuration doesn't match, e.g., a client credentials call against an app registered only as a SPA platform.

2. Configure MSAL's authority against ciamlogin.com, not any other host.
Double check the string. If you are working from a copied config (another project, a tutorial, an old B2C setup), assume the authority is wrong until you've verified it yourself against your tenant's actual ciamlogin.com subdomain.

3. Register every redirect URI you will actually use, as an exact string.
Include local dev, staging, and production if they differ. Remember the one sign out URL constraint and plan your post logout routing around it rather than assuming you can register two.

4. Choose the grant from the client type mapping above, do not default to what a tutorial or an old B2C project used.
If the design calls for a client collecting a password directly, stop and route the design toward native authentication instead of trying to force ROPC through.

5. Let MSAL manage the PKCE and redirect mechanics; your job is configuration, not protocol implementation.
Do not hand construct code verifiers, challenge hashes, or manage the redirect window state yourself unless you have a specific reason MSAL cannot do it for you.

6. When something fails, read the request URL before reading your own code.
This is the single highest leverage debugging habit for this whole area, and it's worth stating as its own numbered step because skipping it is where most debugging time gets wasted. Open your browser's network tab (or intercept the redirect on mobile), find the request MSAL sent to the authorization endpoint, and read it literally:
What host is in the URL? If it's not, your authority is misconfigured, stop debugging anything else and fix that first.
What redirect URI is in the URL? Compare it character for character against what's registered on the app. A trailing slash, an http vs https mismatch, or a wrong port in local dev will all produce a mismatch that looks, from inside your app, like the flow silently died.
What grant shaped request is being made (response type, grant type in the token request)? If you're attempting something the matrix above marks unsupported, that's your answer, the platform is not going to start supporting it because your code asks nicely.

Only after ruling out all three of these should you suspect your own application code, token storage, event handling, React re render timing, and so on. In practice, wrong authority host, unregistered redirect URI, and attempting an unsupported grant account for the overwhelming majority of "auth doesn't work" reports at this stage of building a client, and all three are visible directly in the request URL without a debugger.

Produce the artifact.

This is the spec you hand a teammate (or your future self) when wiring a new client. Fill in the tenant and app specific values.

Pitfalls.

Pitfall 1: Copying an authority string from a B2C or workforce tenant example
The tell: the authorization request in your network tab is hitting login.microsoftonline.com or instead of.
Fix: External tenants use one, single, dedicated host. Grep your MSAL configuration for any hardcoded authority string and replace it with your tenant's ciamlogin.com value. Do this before touching anything else in the flow, nothing downstream will behave correctly against the wrong front desk.

Pitfall 2: Reaching for ROPC because a mobile team wants a custom login screen
The tell: a design doc or a ticket describes the mobile app collecting username and password in its own UI and posting them directly to the token endpoint.
Fix: ROPC is not offered in external tenants, this isn't a temporary gap, it's a deliberate omission carried forward as a security posture. Redirect the design to native authentication, which delivers the same "no browser hand off, fully custom UI" outcome through a supported mechanism instead.

Pitfall 3: Assuming client credentials will work against any app registration
The tell: a daemon's client credentials token request fails with an error that doesn't obviously say "wrong grant," and the app registration was created a while ago or via older tooling.
Fix: Confirm the app registration is a v2.0 application before debugging anything else about the request. Client credentials is only supported against v2.0 applications in external tenants.

Pitfall 4: Registering a redirect URI with a trailing slash mismatch
The tell: the login redirect appears to complete (you can see the browser land back on your app in dev tools) but MSAL never resolves the pending flow, or you get a generic "redirect URI mismatch" error from the identity provider before the redirect even happens.
Fix: Redirect URI matching is exact string, not prefix based. Compare the redirect uri parameter in the actual outgoing authorization request against the app registration's list, character for character, including trailing slashes and the http/https scheme.

Pitfall 5: Trying to register a second sign out URL for a second front end
The tell: an app serves two distinct user facing surfaces (say, a marketing shell and an authenticated app) and a ticket asks for each to redirect to its own page after sign out.
Fix: An app registration supports exactly one sign out URL. Route both surfaces through that single URL and let your own application logic decide the final destination from there, don't spend time hunting for a second sign out URL field, it does not exist.

Pitfall 6: Debugging application code before reading the request URL
The tell: hours spent stepping through React re renders, token cache logic, or event handlers when the login flow "just doesn't work," before ever opening the network tab to see what was actually sent to the identity provider.
Fix: Make reading the literal authorization request URL, host, redirect uri, grant/response type, the very first triage step, every time. The overwhelming majority of early client wiring failures are one of the three things in that URL, not a bug in your application's own code.

Pitfall 7: Pinning an exact MSAL patch version in internal docs or onboarding guides
The tell: a wiki page or README that says "we use 5.x.y" with a specific patch pinned as though it were meaningful guidance.
Fix: Reference the major line (v5.x) in guidance documents and let the actual dependency lockfile be the source of truth for the exact installed patch. Patch versions ship frequently enough that a hardcoded number in a doc goes stale fast and misleads whoever reads it next.

Terms used.
MSAL (Microsoft Authentication Library), the client SDK family for talking to Microsoft's identity platform (workforce tenants, external tenants, and B2C). It packages authorization code + PKCE construction, redirect/popup handling, and token caching so application code doesn't implement the protocol by hand. Available per platform: / for JS, plus native SDKs for Android, iOS/macOS.NET, Python, and others.
Authority, the base URL an MSAL client is configured against for authorization and token requests. For external tenants this is always built on the ciamlogin.com host; it is never login.microsoftonline.com or a b2clogin.com host.
Grant, a defined OAuth2 exchange shape (authorization code, client credentials, device code, etc.) suited to a particular kind of client. The web auth guide teaches the mechanics of each grant; this lesson teaches which ones an external tenant actually honors.
ROPC (Resource Owner Password Credentials), the grant where a client collects a username/password directly and exchanges them for a token without a browser redirect. Not supported in external tenants, a deliberate break from Azure AD B2C. The documented alternative for mobile teams is native authentication.
Client credentials grant, the grant a backend service uses to obtain a token on its own behalf, with no user present. Supported in external tenants only against v2.0 applications.
Redirect URI, the pre registered URL the identity provider is allowed to send an authorization code (or tokens, for implicit style flows) back to. Matching is exact string, not prefix based. Up to 100 may be registered per app.
Sign out URL, the single URL an app can register for the identity provider to redirect to after a front channel sign out completes. Exactly one per app registration; multiple post logout destinations must be handled by application routing downstream of that one URL.
Native authentication, an external tenant only mechanism giving fully custom in app sign in UI (no browser redirect) via dedicated MSAL SDK support and a native REST API, covered in depth in the extensibility lesson. It is the supported path for the "custom in app credential collection" use case that ROPC would otherwise have served.
App registration platform type, the configuration on an app registration describing what kind of client it is (SPA, Web, public client for mobile/desktop). It constrains which grants and redirect URI shapes are valid for that specific app, independent of what the tenant supports in general.

Going deeper.

Read:
The guide's OAuth2 roles and grants lesson for what each grant in the matrix above actually does mechanically, and its PKCE and OIDC lesson for the full authorization code + PKCE + id token validation walkthrough this lesson deliberately did not repeat.
L02, The External Tenant and the App Registration for how the ciamlogin.com authority and the forced single tenant account type were established in the first place, and why the API permission surface is restricted the way it is.
L05, Tokens and API Side Validation for what happens on the receiving end once your client has a token, pointing an API's validator at the ciamlogin discovery document instead of a hardcoded issuer string.

Practice:
Take an existing MSAL configuration (yours, a tutorial's, or a scaffold) and audit it line by line against this lesson: is the authority actually ciamlogin.com, is every redirect URI registered as an exact string, and does the configured grant match the client type mapping table.
Deliberately misconfigure a test app's redirect URI by one character (add a trailing slash) and watch what the failure actually looks like in the network tab and in MSAL's own error surface. Recognizing this failure signature on sight is the whole point of the triage workflow.
Deliberately attempt a client credentials call against an app registration you know isn't v2.0, and note what the error looks like, so you recognize it instantly instead of re deriving the diagnosis from scratch next time.

Bridge to L05:
Wiring the client gets you tokens in hand. The next lesson picks up on the other side of that boundary: what an API does when a request arrives carrying one of those tokens, how to validate it without hardcoding assumptions about the issuer string, and the specific failure mode ("signature key was not found") that shows up when a validator is still pointed at the workforce discovery document instead of the ciamlogin one.


Part 9. Tokens And Api Validation.

Tokens and API Side Validation.
ID vs access vs refresh tokens, and pointing the API validator at the ciamlogin discovery document instead of hardcoding an issuer.

Tier: Intermediate
Lesson handle: A validator wiring diagram that points at the ciamlogin discovery document (not a hardcoded issuer string) plus a 401 triage flowchart for the four most common ways token validation breaks.

Intuition.

Think about a corporate building with three different pieces of paper that all look vaguely official.

The first is your visitor badge, it proves to the front desk security guard that you are who you say you are, and it was printed specifically for the front desk. Nobody upstairs cares about your visitor badge. It exists for exactly one purpose: prove identity to the party that issued the check in. Once you've shown it at the desk, its job is done.

The second is a keycard for the third floor server room. This one wasn't printed for the front desk, it was printed for the server room's badge reader, and it carries specific permissions ("can open cabinet 4, cannot open cabinet 7"). The front desk doesn't need to see it. The server room reader absolutely does, and it will reject any keycard that wasn't cut for its own lock, no matter how official looking.

The third is a claim ticket you hand to the front desk any time your visitor badge or keycard expires, so they can print you a new one without making you go through the whole sign in process again. It doesn't open any doors. It doesn't prove anything to anyone except the desk that issued it. If a stranger found your claim ticket lying on the floor, they could walk up and get themselves a fresh badge and keycard, which is exactly why you don't leave it lying around, and why the server room reader would never accept a claim ticket as a keycard even if it tried.

That's the ID token, the access token, and the refresh token. They look similar, all three are usually JWTs, all three come out of the same sign in flow, and that similarity is exactly what causes the most common mistake in this lesson: sending the wrong one to the wrong place. A client that hands its ID token to an API as if it were a bearer credential, or an API that tries to validate a refresh token, is trying to open the server room with a visitor badge. It fails, and the failure mode is a 401 that looks identical to a dozen other unrelated problems unless you know which token you're holding and why it doesn't work here.

The second half of this lesson is about the API side of that server room reader: how it decides which keys are allowed to cut valid badges. In an external tenant, that reader must be told to trust a specific address, and to read the actual trust rules (who's the issuer, where are the keys) from a document fetched at that address, rather than having those rules baked into the reader's code. A reader that's still pointed at the workforce address (login.microsoftonline.com) is like a badge reader wired to phone the wrong building's security office, it will never find the right keys, and it will fail in a way that gives you almost no useful information unless you already know to suspect the address.

What's actually happening.

Three tokens, three jobs, three audiences.

When a user signs in through your external tenant, the token endpoint can hand your client up to three separate tokens in a single response. They are not three formats of the same thing, they are three different objects with different audiences, different consumers, and different lifetimes.

The ID token exists to answer one question for your client application: who just signed in? Its audience (the aud claim) is your client's application (client) ID, meaning it was minted specifically for your client to read. It's a JWT, your client decodes it, pulls out claims like the user's name or object ID, and uses that to render "Welcome, Alex" or to know which account is now signed in. That's the entire job. The ID token is not a credential you present to anything else. It should never be sent to your API in an Authorization header, and your API should never be asked to validate one, an ID token minted for your client's aud will (correctly) fail validation against an API that expects its own audience, because the whole point of the aud check is to reject tokens that weren't minted for you.

The access token exists to answer a different question, this time for your API: is this bearer allowed to call me, and with what permissions? Its audience is not your client, it's the API (or a specific scope on that API) that the client requested access to. This is the token your client attaches as a bearer credential  on calls to your backend, and it's the only one of the three your API should ever be asked to validate. It carries the scopes the client was granted, and your API's authorization logic reads those scopes to decide what the caller can do.

The refresh token exists to answer neither of those questions, it exists purely so the client can go back to the token endpoint later and get a fresh ID token and access token without forcing the user through an interactive sign in again. It is opaque from your API's point of view (and usually opaque from the client's point of view too, you don't decode it, you just hold onto it and present it back to the token endpoint). A refresh token must never reach your API. It isn't a bearer credential for calling anything except the token endpoint itself, and if it leaked into API request logs or was accidentally sent as if it were an access token, the party holding it could mint themselves fresh tokens indefinitely.

The recurring shape here: each token has exactly one intended reader, and validating the wrong token at the wrong reader is not a rare misconfiguration, it's the single most common cause of "why is my API rejecting a token that looks completely valid." The token is valid. It's valid for someone else.

Why the audience check is the whole point.

It's worth sitting with why aud matters so much, because it's easy to treat it as one checkbox among several rather than the mechanism that makes the whole three token split meaningful.

If your API validated any correctly signed token regardless of audience, then an ID token, which the client already possesses, already has in memory, and might carelessly forward, would work just as well as a properly scoped access token. The entire separation between "proof of sign in for my client" and "bearer credential for my API" would collapse, because nothing would be enforcing which token belongs where. The aud check is what makes that separation real rather than a naming convention. Your API must confirm the incoming token's aud matches its own registered identifier (or the specific scope it expects), and reject anything else, including a token that's otherwise perfectly signed by the tenant, unexpired, and issued to a legitimate signed in user.

The validation pipeline, and why the discovery document matters.

Validating an access token at your API is a sequence of checks, and the mechanically interesting part, the part where External ID differs meaningfully from what you might remember or assume from other setups, is where the trust material comes from.

Your API needs two pieces of trust material before it can check anything: it needs to know who the legitimate issuer is (so it can check the iss claim) and which public keys are valid for verifying signatures (so it can check the token's signature against the right key, selected by the token's kid header). Rather than hardcoding either of those, the correct approach is to point your validator's configuration at the tenant's OIDC discovery document:

That document is JSON, and among its fields are issuer and jwks uri. The jwks uri for an external tenant resolves to something under, the JSON Web Key Set, the actual list of public keys (each tagged with a kid) that the tenant currently signs tokens with. Your validator (whatever library or middleware you're using) is meant to be configured with the discovery document URL, not with a literal issuer string and not with a literal keys URL typed in by hand. The validator fetches the discovery document, reads issuer and jwks uri out of it, fetches the JWKS, and uses both to do its job.

This matters for a specific, documented reason: first party sources are not consistent about the exact literal form of the iss claim, whether the tenant subdomain or the tenant GUID appears in the host portion, and whether there's a trailing slash. Rather than guess and hardcode a string that might be wrong for your tenant or might change, the discoverable, robust approach is to let the discovery document be the source of truth and read issuer out of it at runtime (or at validator configuration time), instead of typing an iss string into your code from memory or from an example you found somewhere. If you ever catch yourself about to paste a literal string into a config file as the expected issuer, stop and ask whether your library instead accepts a discovery/metadata URL, almost every mainstream JWT/OIDC validation library does, and that's the form you want.

Where JWKS caching fits.

JWKS fetching is not something you want happening on every single request, that would mean every API call triggers an outbound HTTP request to the identity provider before your API can even check a signature, which is slow and needlessly chatty. The normal pattern (and the one virtually every OIDC validation library implements for you) is: fetch the discovery document once, fetch the JWKS once, and cache the key set, keyed by kid, for some interval. When a token arrives, the validator looks at the token's kid header, checks whether that kid is in the cached key set, and if it is, verifies the signature using that key without any network call at all.

The one moment this caching strategy needs a fallback is key rotation. Identity providers periodically rotate their signing keys, which means a kid your cache has never seen before can show up in a legitimate, correctly signed token. A well behaved validator, on seeing an unrecognized kid, will refresh the JWKS once (not on every miss, that would allow trivial cache busting requests to hammer the discovery endpoint) and check again. If the kid still isn't found after a refresh, that's a genuine problem worth failing on, not a poorly implemented retry loop.

The workflow (copy this).
Identify which token you're holding, before you do anything else with it.
If it came out of the ID token slot of the authentication response and your code is about to decode it to render a name in the UI, that's expected use. If it's about to be attached to an Authorization header on an API call, it must be the access token minted for that API's audience, never the ID token, and never the refresh token.
On the API side, configure your validator with the discovery document URL, not a hardcoded issuer or key.

Let the library fetch it, read issuer and jwks uri from it, and fetch the JWKS from there.
Confirm the validator checks signature, expiry, issuer, and audience, all four, not a subset.
A validator that only checks the signature and skips aud will accept a token minted for a completely different API, as long as it was signed by the same tenant. Confirm your library's configuration actually wires up the audience it should be checking, this is usually your own API's registered application ID or a specific scope identifier, not something the library infers on its own.
If you get an unexpected authentication failure, work through it as an ordered elimination, not a guess.
See the 401 triage diagram below, the four usual suspects are wrong token type, wrong audience, wrong authority, and stale JWKS cache, and they produce different enough symptoms that you can usually tell which one you're looking at from the error text alone.
Never attempt to validate, decode and trust, or introspect a Microsoft Graph token at your API.
A Graph access token is minted for Graph's audience, not yours, and your API has no business being handed one in the first place. If a Graph token shows up in a request to your API, that's a client side bug (probably a mixed up token variable), not something your API should try to make sense of.
Resist the urge to import B2C token lifetime folklore.
If you or a teammate has prior Azure AD B2C experience, you may remember specific rules about refresh token rolling behavior or a five minute revocation skew window. Those rules were documented for B2C specifically. There is no first party confirmation they carry over unchanged to External ID's external tenants, treat that prior knowledge as not applicable here until you find it stated for External ID directly, rather than assuming continuity.

Produce the artifact.

Two things to actually build from this lesson, not just read.

1. A one page "which token, which reader" reference for your own project. For each of the three token types, write down: what your client code does with it, where it is allowed to travel (which network boundary it's allowed to cross), and what happens if it's sent to the wrong place. This is worth doing concretely with your own client side variable names, if your codebase has a variable called idToken and another called accessToken, trace every place each one is read and confirm the ID token variable never touches an Authorization header.

2. A validator configuration checklist, filled in for your actual API:
Discovery document URL configured, is your library pointed at this, or at something hardcoded?
Issuer check: is it sourced from the discovery document's issuer field at runtime, or is there a literal string sitting in a config file that someone typed by hand?
Audience check: what value is your validator comparing the token's aud against, and does that value actually match your API's registered identifier?
JWKS source: is it jwks uri read from the discovery document, or a hardcoded key or key fetch URL?
Expiry check: confirmed enabled (this is usually on by default in mainstream libraries, but confirm rather than assume).

If any of those four boxes point at something hardcoded rather than something sourced from the discovery document at configuration time, that's the fix to make before shipping.

Pitfalls.

Sending the ID token to the API instead of the access token. This is the single most common mistake, and it usually happens because both tokens are just JWTs sitting in the same auth response object, and it's easy to grab the wrong property name. The symptom is a 401 with an audience mismatch, because the ID token's aud is your client's application ID, not your API's.

Validator still pointed at login.microsoftonline.com. If your codebase or a copy pasted example was written against a workforce tenant, or against generic "Azure AD" documentation, the authority might still be set to the workforce endpoint. Tokens issued by an external tenant's ciamlogin authority won't match keys published under the workforce authority's discovery document, and the failure typically surfaces as something like "signature key was not found" or a missing/unrecognized kid, because the validator is looking for the token's kid in entirely the wrong key set. This is worth checking first whenever you see a signature related error that doesn't make sense given that you're confident the token itself is legitimate.

Hardcoding a literal iss string instead of reading it from the discovery document. Because first party documentation is not consistent on whether the tenant subdomain or the tenant GUID appears in the issuer host, or whether there's a trailing slash, a hand typed issuer string is a good way to introduce a validation failure that only shows up for some tenants or some token variants and not others. Configure your validator with the discovery URL and let it read issuer at runtime instead.

Trying to validate or introspect a Microsoft Graph access token at your own API. Your API was never the intended audience for a Graph token, and Graph tokens are not something your API's identity library is meant to parse for authorization purposes. If a Graph token appears where an access token for your own API was expected, treat that as evidence of a client side bug, most likely the client is holding onto the wrong token variable, not as something for your API's validation logic to special case.

Stale JWKS cache after a key rotation. If your tenant's signing keys rotate and your API's cached key set hasn't refreshed, tokens signed with the new key will fail with an unrecognized kid. Confirm your validation library actually implements the "unrecognized kid becomes refresh once becomes retry" behavior rather than only fetching JWKS once at startup and never again.

Porting B2C refresh token and revocation skew assumptions into External ID. The rolling refresh token behavior and revocation skew windows documented for Azure AD B2C are B2C specific facts. Assuming they apply unchanged to an external tenant is not a safe inference, treat this as an open question to verify against External ID's own documentation for your scenario rather than something you already know the answer to.

Skipping the aud check because "the signature is valid, that's good enough." A valid signature only proves the tenant issued the token, it says nothing about which audience it was issued for. Skipping aud means any token from your tenant, including one minted for a different API entirely, would pass your validator.

Terms used.

ID token, a JWT whose audience is your client application; proves authentication to the client, used to populate "who is signed in," never sent to an API as a bearer credential.

Access token, a JWT (or opaque token, depending on the target) whose audience is a specific API/scope; the bearer credential your client attaches to API calls, the only one of the three tokens your API should ever validate.

Refresh token, an opaque credential used only to obtain new ID and access tokens from the token endpoint without an interactive sign in; must never be sent to or accepted by an API.

aud (audience) claim, the claim identifying who a token was minted for; the check that enforces the separation between ID token, access token, and any other API's access token.

iss (issuer) claim, the claim identifying which authority issued the token; validated against the value read from the tenant's discovery document, not a hardcoded string.

OIDC discovery document, the JSON document at that publishes an authority's issuer, jwks uri, and other metadata, fetched by validators instead of hardcoding those values.

JWKS (JSON Web Key Set), the published set of public keys, each tagged with a kid, used to verify token signatures; located via jwks uri from the discovery document.

kid (key ID), the header field on a token identifying which key in the JWKS was used to sign it; used by the validator to select the right key without trying all of them.

ciamlogin.com authority, the authority host format used for external tenants, distinct from the workforce authority (login.microsoftonline.com).

Going deeper.

The grant support matrix that determines which flows even produce these three tokens in the first place, the ciamlogin.com authority format, and why ROPC isn't an option here, are covered in L04. Where specific claims come from and how you extend or shape what ends up in the ID and access tokens is covered in L06. Protocol level mechanics of OAuth2/OIDC/PKCE, the handshake that produces these tokens to begin with, live in the companion guide, not here; this lesson assumes that handshake has already happened and focuses on what to do with its output.

If you want to go further than this lesson on your own: read your chosen validation library's documentation specifically for how it accepts a discovery/metadata URL versus a literal issuer string, and confirm which one you're actually using in your own configuration today. That single check, discovery URL versus hardcoded string, is worth doing even if everything currently appears to work, because a hardcoded literal that happens to match today is a landmine for the day the exact issuer format is confirmed to be something slightly different than what you typed.

Diagrams.

Sequence: API validating an incoming access token.

Flowchart: 401 triage.


Part 10. Attributes And Claims.

Attributes, Claims, and What Ends Up in the Token.
Directory extension attributes and their hard limits, plus the two claim customization deltas from workforce.

Tier: Intermediate
Lesson handle: L06 attributes and claims

Intuition.

Think of the directory as a passport office, not a filing cabinet. A passport holds a small, fixed set of facts about you, name, date of birth, a photo, a document number, because a passport's job is to be checked quickly at a border and trusted without a phone call back to your government. It does not hold your medical history, your loyalty card points, or your last twelve addresses. Those live in other systems that a border agent never needs to see.

Your external tenant's directory is the passport office for your customers. Every user object in it holds a handful of built in fields (display name, email, object ID) plus whatever custom attributes you deliberately add, and those custom attributes are meant to be passport grade facts: things worth stamping into a token and checking at every "border crossing" your app makes into a protected API. The directory is not, and was never designed to be, the place where you store a customer's order history, their notification preferences, or a running log of every support ticket they've filed. That's a growing, sprawling, relational dataset, and it belongs in your own application database, the equivalent of the loyalty program's membership system, which knows your passport number but keeps its own much richer file on you.

This lesson is about learning to sort every piece of data you might want to know about a user into one of those two buckets, and about what happens to the passport grade facts once they're stamped: how they travel from a sign up form, through a configuration step, into the token your API reads.

What's actually happening.

Custom attributes are directory extension attributes.

When you add a "favorite color" or "company size" or "loyalty tier" field to your sign up form, you are not writing to some generic free form profile blob. Under the hood, External ID represents these as directory extension attributes attached to the user object itself. You define the attribute (give it a name and a type), and then you explicitly add it to a sign up user flow so it actually gets collected and populated when someone registers.

That two step shape, define the attribute, then wire it into the flow that collects it, matters because it means custom attributes aren't automatic. Defining an attribute doesn't make every sign up flow ask for it; each flow has to opt in. This is a deliberate control point: it stops attribute sprawl from silently appearing on every registration form in the tenant.

The two hard limits, and why they exist.

Two numbers govern this system, and they are not arbitrary:
100 custom attributes per user. The directory will not let a single user object grow an unbounded number of extension fields.
250 character limit per string attribute. Each individual attribute is capped at a size appropriate for a discrete fact, a plan name, a country code, a tier label, not a paragraph.

Neither limit is generous by application database standards, and that's the point. A relational or document database is happy to hold a user record with two hundred columns and megabytes of text across them. A directory that has to authenticate millions of sign ins per second, replicate globally, and answer "who is this and what are they allowed to do" in milliseconds is not built for that shape of data. The 100/250 pair is Microsoft telling you, structurally, "this is for identity facts, not for your business's growing knowledge about the customer."

The data placement rule.

This gives you a concrete rule for every new field a product manager asks you to "add to the user":

Ask: is this fact identity critical and claim worthy, something an API needs to check on every request, that changes rarely, and that fits in a short string? If yes, it's a directory extension attribute. If it's part of a growing, relational, business specific profile, anything that accumulates over time, references other records, or just doesn't need to ride along in every token, it belongs in your own application database.

The join between the two worlds is the user's immutable user identifier, the subject/object ID that the directory issues once at account creation and never changes. Your application database keys its customer profile table on that same identifier. The token carries the ID (and whatever directory side claims you've configured); your API uses that ID to look up everything else in your own store. The directory never needs to know about your order history table, and your order history table never needs to duplicate the user's email or password.

Concretely: a subscription tier that gates API access belongs in the directory as an extension attribute, because it's exactly the kind of fact an API checks on every call and that's cheap to represent as a short string. A customer's full order history, their saved payment methods, their support ticket thread, their notification preferences, their uploaded documents, none of that belongs anywhere near the directory. It lives in your database, keyed by the same immutable ID the token hands you.

Token customization: mostly workforce parity, with two deltas.

If you've worked with Microsoft Entra ID in a workforce tenant, most of what you know about shaping tokens carries over directly to external tenants:
Claims mapping, associating a directory attribute with a claim name, works the same way.
Claims transformation, deriving a claim's value from other data, works the same way.
Custom claims provider, pulling claim values from an external source at token issuance time, works the same way.
Configurable token lifetimes, works the same way.
Session and token revocation via revokeSignInSessions, works the same way, letting you force a user's existing sessions to end.

That's a lot of surface area carrying straight over, which is good news if you're coming from workforce experience, you are not relearning claims mechanics from scratch. But there are two documented differences worth knowing cold, because they're exactly the kind of thing that trips someone up mid implementation:
Optional claims are configured through Attributes & Claims, rather than through whatever separate optional claims manifest mechanism you might be used to. If you go looking for optional claims configuration in an external tenant, it lives inside the Attributes & Claims experience for the flow, not somewhere else.
Group claims are limited to the group object ID. In a workforce tenant you may be used to group claims carrying names or a sAMAccountName style identifier. In an external tenant, if a group claim is present at all, it is the bare object ID, no human readable name comes along for the ride. Anything downstream that wants to display "member of Acme Admins" rather than a GUID has to resolve that GUID itself, typically against your own application data.

Groups and app roles: partial, and moving.

Beyond that group claim format delta, be conservative about what you assume works with groups and app roles in external tenants generally. Support here is documented as being phased in and is not yet at full workforce parity. Don't design a permissions model on the assumption that every group and app role feature you know from workforce tenants is available; verify against current documentation for the specific capability you need before you build on it.

Terms of use: a checkbox, not a policy engine.

If you've configured terms of use consent in a workforce tenant, you may be expecting a dedicated terms of use policy object with acceptance tracking as a first class governance feature. External tenants don't have that. Instead, terms of use consent is implemented as a required single select checkbox custom attribute on the sign up page, an "I agree to the Terms of Service" checkbox that the user must check before sign up can proceed. It is, structurally, no different from any other required attribute you've added to the flow; it just happens to represent legal consent rather than a business fact. If your product needs auditable, versioned terms of use acceptance tracking beyond "the checkbox was checked at sign up," that tracking is something you build yourself, most naturally in your own application database, keyed on the same immutable user ID as everything else, since it's exactly the kind of accumulating record that doesn't belong in the directory.

The workflow (copy this).
Write down the fact you want to know about the user. One sentence: what is it, and why do you want it?
Run it through the placement question: does an API need to check this on every request, does it change rarely, and does it fit in a short string (well under 250 characters)? If yes to all three, it's a directory extension attribute candidate. If any answer is no, it belongs in your application database.
If it's a directory attribute: define the custom attribute, then explicitly add it to the sign up user flow(s) that should collect it. Remember it won't appear on any flow you don't add it to.
Decide if it needs to be a claim. Not every directory attribute needs to ride into every token. Only wire it through Attributes & Claims into the token if your API or client actually needs to read it at request time without a lookup.
If it's an application database field: design the table keyed on the user's immutable identifier (the subject/object ID your token carries), not on email or username, since those can change.
For terms of use consent specifically: add it as a required single select checkbox attribute on the sign up flow. If you need durable, auditable acceptance records beyond that checkbox, log the acceptance event yourself in your application database.
For group based authorization: confirm what your current directory tenant actually returns before assuming names are present, expect only the group object ID in the claim, and check current documentation before relying on any deeper group/app role behavior, since that area is still being phased in.

Produce the artifact.

Sketch a two column table for your own app, right now, with the columns "Directory extension attribute (token worthy)" and "Application database field (grows over time)." Populate each column with at least five real fields your product needs to know about a user. For each directory column entry, note whether it also needs to be wired into the token via Attributes & Claims, or whether it only needs to exist for the sign up flow to collect it. This table is the artifact, it's the concrete output of applying the placement rule to your actual system, and it's the thing you'll want to revisit every time a new "let's just add a field to the user" request comes in.

Pitfalls.
Treating the directory as a general purpose user profile store. The 100 attribute and 250 character limits are not suggestions; a design that assumes the directory can hold an ever growing customer profile will hit a wall, and even before it hits the numeric wall it will be fighting the grain of a system built for fast, small, identity critical lookups.
Forgetting that defining an attribute doesn't add it to a flow. If a custom attribute isn't showing up during sign up, the likely cause is that it was defined but never added to that specific user flow.
Assuming group claims carry a name. Code that tries to display a group's name straight from the token claim will get a GUID instead. If you need a human readable group name, resolve it yourself against data you control.
Looking for optional claims configuration in the wrong place. In an external tenant it lives in Attributes & Claims, not in whatever separate location workforce tenant muscle memory points to.
Expecting a terms of use policy engine. There isn't one. If your legal or compliance requirements need more than "a checkbox was checked once at sign up", versioned terms, re consent on updated terms, audit trails, you are responsible for building that logic and storage yourself.
Over trusting group and app role parity with workforce tenants. This area is explicitly documented as partial and evolving; don't architect a permissions system around workforce tenant group behavior you haven't verified still holds for external tenants.
Keying your application database on email instead of the immutable user ID. Email addresses can change; the user identifier carried in the token is the stable join key. Building your schema around email will eventually orphan records when a user updates their address.

Terms used.
Directory extension attribute, a custom field attached to a user object in the directory, defined by you and then added to a sign up user flow to actually be collected.
Custom attribute, the tenant facing name for a directory extension attribute you define for your sign up flow.
Claims mapping, associating a directory attribute (or other source of data) with the name of a claim that appears in an issued token.
Claims transformation, deriving or reshaping a claim's value from one or more source values before it's issued in a token.
Custom claims provider, a mechanism for sourcing a claim's value from an external system at the moment a token is issued.
Attributes & Claims, the configuration surface in an external tenant where optional claims and claim mappings are set up.
revokeSignInSessions, the operation that invalidates a user's existing sign in sessions and refresh tokens, forcing reauthentication.
Immutable user identifier, the stable, unchanging identifier (subject/object ID) assigned to a user at account creation, used as the join key between the directory and any external system tracking that user.
Terms of use checkbox attribute, the mechanism for terms of use consent in external tenants: a required single select checkbox added as a custom attribute on the sign up page, in place of a dedicated terms of use policy feature.

Going deeper.
L03, User Flows: Sign Up and Sign In You Configure, Not Code covers how the sign up flow that collects your custom attributes is itself built.
L05, Tokens and API Side Validation covers what happens to a token, including the claims this lesson configures, once it reaches your API.
L07, Identity Providers, Authentication Methods, MFA, and Conditional Access covers group and Conditional Access behavior adjacent to the group claim limitation noted here.
concepts.md and dictionary.md hold the guide wide definitions this lesson draws on.


Part 11. Idps Methods Mfa Conditional Access.

Identity Providers, Authentication Methods, MFA, and Conditional Access.
The real external tenant methods matrix, the shortened federation list, and the strict Conditional Access subset.

Tier: Advanced
Lesson handle: Write the security design for a real product, primary sign in methods, MFA trigger, password reset, and federation list, using only what an external tenant actually supports, and name every requirement that has to move into application code because Conditional Access cannot express it.

Intuition.

Picture the security posture of an external tenant as a hotel front desk, not a corporate badge office. A corporate badge office (workforce Entra ID) knows every employee by name, checks their risk score against yesterday's threat feed, and can say "let Alice in, but only from the finance floor, and only if her device passed a health check this morning." A hotel front desk does something narrower and, honestly, more honest about what it can actually verify: it checks a photo ID or a claimed identity from a small trusted list of issuers (your passport, your driver's license, your corporate travel agency's booking confirmation), it can ask for a second form of verification if the first one looks thin, and it can restrict which doors your key card opens. It cannot run a background check on you mid stay. It cannot say "let this guest in only if they're a member of the loyalty program's gold tier" as a check in rule, that's a business decision the concierge handles after you're already in the building.

That is the shape of authentication and Conditional Access in an external tenant, and the shape is deliberate, not a missing feature. Consumers and business customers are not employees; there is no HR system asserting their risk profile, no device management agent phoning home, no meaningful concept of "this guest belongs to the finance group." So the platform gives you a smaller, sharper toolkit: a short, well defined list of ways someone can prove who they are (password, one time code, passkey, or a trusted federated identity), and a Conditional Access surface that can react to where and what device someone is signing in from, but not to who they are as an organizational entity or how risky Microsoft's threat intelligence thinks they are today. The front desk checks the ID and the room key. It does not run a credit check at the door.

The engineering discipline this lesson teaches is refusing to project workforce assumptions, or Azure AD B2C's much longer feature list, onto this smaller surface. Every promise you make to a product owner or a compliance reviewer ("we'll require MFA for premium customers," "we'll block access if the sign in looks risky," "users can link their GitHub account") has to be checked against the actual matrix before it's said out loud, because several of the assumptions a workforce trained engineer reaches for by habit are simply not available here, and the fix is not a workaround inside Entra, it's application code.

Caption: five doors in, and only five. Notice the asymmetry, SMS and passkeys each cover only part of the lifecycle, never sign up.

What's actually happening.

The methods matrix, and why the asymmetry matters. Four primitives are confirmed for external tenants, and each one is scoped to specific stages of the user's lifecycle rather than being a blanket "authentication method" you flip on everywhere:
Email + password works for both sign in and sign up. This is the default most teams reach for first because it needs no external dependency.
Email one time passcode (OTP) is the most versatile primitive in the list, it covers sign in, sign up, password reset, and MFA. A product that wants to avoid passwords entirely (a real, common design choice for consumer apps) can build its whole lifecycle on email OTP alone.
SMS is MFA only. It cannot be a primary sign in method and it cannot be used for sign up. If a design doc says "users sign up with just their phone number," that is not what this platform does, SMS only ever shows up as a second factor layered on top of another primary method.
Passkey/FIDO2 covers sign in and MFA, but not sign up. A user has to already exist, created through one of the other methods, before they can register a passkey and use it to come back in.

The pattern worth memorizing is not the list itself but the shape of the list: only email + password and email OTP can originate an account. SMS and passkeys are both "you already exist, now prove it again" methods. If a stakeholder asks for phone number only or passkey only onboarding, the honest answer is that the platform does not support it, the workaround, if one is needed, requires layering your own logic on top (for example, collecting a phone number during an email OTP sign up and treating SMS purely as a later MFA factor), not looking for a hidden toggle.

Self service password reset (SSPR) is narrower than workforce. Workforce tenants let you configure up to two methods from a broad set for password reset. External tenants restrict SSPR to email OTP or SMS, nothing else. This is a smaller decision than it looks: because SMS can't be a sign up method but can be used for reset, a product that never collects a phone number at sign up has effectively pre committed to email OTP only password reset, and that's worth stating explicitly in a design doc rather than discovering it during a password reset flow review.

Federation, and the list that got shorter. External tenants support identity federation, for both sign in and sign up, through Google, Facebook, Apple, Microsoft personal account (via OIDC), Microsoft Entra ID federation (letting another organization's Entra tenant vouch for its users, the CIAM analog of B2B, useful for business customer scenarios), and generic OIDC and SAML/WS Fed connectors you configure yourself against any compliant identity provider.

What is conspicuously absent is Azure AD B2C's much longer built in social connector catalog. B2C ships purpose built connectors for Amazon, GitHub, LinkedIn, X (Twitter), QQ, WeChat, and Weibo, among others, pick and configure integrations with a wizard for each. None of those specific connectors carry over into external tenants. If your product needs "sign in with GitHub" or "sign in with LinkedIn," there is no dedicated button to enable, you build it as a generic OIDC or SAML connection against that provider's own OIDC/SAML endpoint, which is real integration work: registering an app with the provider, mapping claims, and testing the handshake yourself, rather than filling in a pre built form. Generic OIDC/SAML is the bridge for every social IdP that isn't on the short built in list, and budgeting time for that bridge is part of an honest project estimate the moment a product spec mentions a social login the built in list doesn't cover.

Caption: only Google, Facebook, Apple, MS personal, and Entra ID federation ship pre built. Everything B2C had beyond that is a generic OIDC/SAML integration you build yourself.

Conditional Access, read the subset as a boundary, not a limitation to route around. Conditional Access (CA) in an external tenant is real and useful, but it is a strict, enumerated subset of what a workforce tenant offers, and every one of its four dimensions is narrower:
Assignments, who a policy applies to, support include all users, with exclude users and groups. There is no positive group targeting. You cannot write a policy that says "apply this only to members of the Premium Tier group"; you can only say "apply to everyone" and then optionally carve out named exclusions. A tiered MFA by subscription level design is therefore not expressible as a CA policy at all, it has to be enforced by your application checking the user's tier and challenging for a second factor itself.
Conditions, the "when does this policy fire" logic, are limited to device platforms and locations. There is no sign in risk condition and no user risk condition, because those conditions are powered by Microsoft Entra ID Protection, which is not available in external tenants at all (nor is ID Governance). A policy that says "require MFA when the sign in looks anomalous" simply cannot exist here; risk based conditional logic is off the table structurally, not as a configuration you forgot to enable.
Grant controls, what a matching sign in is forced to do, are block access, require MFA, require password reset. That's the complete list; there is no "require compliant device," "require hybrid Azure AD joined device," or "require approved client app," because those all depend on device management signals that don't exist for a consumer's own phone or laptop.
Session controls are sign in frequency and persistent browser session. The latter is the only lever on the "stay signed in?" prompt covered in the user flows lesson, there is no separate workforce style tenant setting for it here.

One more absence worth naming directly: terms of use Conditional Access policies are not available in external tenants. Workforce tenants can gate access behind a ToU document acceptance enforced as a CA policy; external tenants cannot. The replacement, covered in the attributes lesson, is a required single select checkbox custom attribute collected at sign up, a data model solution to what would otherwise be a policy layer feature.

Where the boundary actually falls, and what "push it into application code" means concretely. The pattern to internalize is a decision, not a lament: for any security requirement, ask whether it maps onto device platform, location no block, MFA, password reset no sign in frequency, persistent session, scoped only by all users minus exclusions. If it does, it's a CA policy, cheap, centrally managed, auditable in one place. If it doesn't, because it needs positive group targeting, risk signals, device compliance, or a ToU gate, the enforcement point moves to your application: check the claim or attribute after the token comes back, and deny, challenge, or redirect from your own code. This is not a workaround you're forced into reluctantly; it's the intended architecture. A custom authentication extension (covered in the next lesson) is the other lever available at the platform boundary itself, for logic that needs to run during the auth event rather than after the token is issued, but extensions don't add new CA condition types or grant controls; they run custom logic within the existing token issuance pipeline. Positive group targeted MFA, risk based challenges, and device compliance gates are unavailable at the platform layer through any door.

The workflow (copy this).

There is no CLI driven "provision the security posture" script for this rung, authentication methods, federation, and Conditional Access in external tenants are configured through the Microsoft Entra admin center. The workflow below is the sequence of configuration decisions, in the order that avoids rework, not a set of commands to run.

Produce the artifact.

Build the security design document for a real (or realistic) external tenant product, and make every claim in it traceable to this lesson's matrix rather than to habit.
Pick a product with at least two customer tiers (for example, "free" and "premium") and at least one third party login requirement that is not on the built in federation list (GitHub, LinkedIn, or similar).
Write the authentication methods section: which primary sign in method(s), whether MFA is offered and on what factor, and the SSPR method, all drawn only from the confirmed matrix (email + password, email OTP, SMS for MFA only, passkey for sign in and MFA only).
Write the federation section: which IdPs are built in connectors, and for the one that isn't, a short scope of the generic OIDC/SAML integration work required, what you'll need from that provider (client ID/secret or metadata URL, redirect URI registration, claim mapping) before it can be added.
Write the Conditional Access section as a table: one row per security requirement you can think of for this product (block sign in from unexpected countries, require MFA on unmanaged devices, require MFA only for premium tier users, gate access behind a signed ToU, shorten session lifetime on shared devices). For each row, mark it "CA policy" or "application code," and if it's application code, name the mechanism (attribute check, custom extension, ToU checkbox).
Count the "application code" rows. If more than half your security requirements ended up there, that's a legitimate finding to surface to a reviewer, not a mistake in the exercise, but a real signal about how much of this product's security posture the platform can and cannot own.

Pitfalls.
Assuming SMS can be a sign up or primary sign in method because it is in workforce or in other CIAM products. In an external tenant, SMS is MFA only. The tell: you configure it as a sign up method and it either isn't offered as an option in the user flow builder, or your design doc promises "sign up with your phone number" and no such flow exists to build.
Reaching for a "premium users only" Conditional Access policy. Assignments only support all users minus exclusions; there is no positive group condition. The tell: you go looking for a group inclusion picker on the assignment blade and can't find one, because it isn't there, not because you're misconfiguring it.
Designing a risk based "step up to MFA if this sign in looks weird" policy. Sign in risk and user risk conditions require Microsoft Entra ID Protection, which is not available in external tenants at all. The tell: the risk based condition options that exist in a workforce tenant's Conditional Access UI simply aren't present when you're configuring a policy against an external tenant.
Assuming B2C's social connector list (GitHub, LinkedIn, X, Amazon, QQ, WeChat, Weibo) carries over because "it's basically B2C's successor." None of those are built in in external tenants. The tell: you look for a one click GitHub connector, find none, and either burn time hunting for a hidden setting or, worse, tell a stakeholder it's supported before checking, the fix is scoping a generic OIDC/SAML integration up front.
Trying to gate access behind a terms of use document with a Conditional Access policy, out of workforce habit. ToU CA policies don't exist in external tenants. The tell: no "Terms of use" option appears under grant controls; the actual mechanism is a required checkbox custom attribute at sign up.
Forgetting that passkeys can't be a sign up method. A user must already exist before registering a passkey. The tell: a design that treats passkey registration as day one onboarding rather than a post account creation step will hit a wall the first time an unauthenticated visitor tries to register one.
Confusing "persistent browser session" with a separate "stay signed in" toggle. There is no workforce style tenant setting for that prompt in external tenants, the persistent browser session session control in Conditional Access is the only lever. The tell: searching the tenant's general settings for a "keep me signed in" toggle and finding nothing, because the control lives in CA instead.

Terms used.
Conditional Access (assignments, conditions, grant controls, session controls), see./dictionary.md
Multi factor authentication (MFA), see./dictionary.md
Self service password reset (SSPR), see./dictionary.md
Passkey / FIDO2, see./dictionary.md
Federation (OIDC, SAML/WS Fed), see./dictionary.md
Microsoft Entra ID Protection, see./dictionary.md
Custom authentication extension, see./dictionary.md
Terms of use (ToU), see./dictionary.md

Going deeper.
Previous: L06, Attributes, Claims, and What Ends Up in the Token covers the ToU as checkbox attribute pattern this lesson references, and the directory extension limits that shape what a custom attribute can hold.
Next: L08, Extensibility: Custom Authentication Extensions and Native Auth goes deeper on the custom authentication extension events named here, their hard latency and rate budgets, and the native authentication in app UI escape hatch.
L10, Coexistence, Migration, and the Platform Call revisits the B2C social connector gap and the missing feature list (QR sign in, WS Federation as a relying protocol elsewhere, SAML artifact binding, inbound SAML encryption, CAPTCHA) as inputs to the platform fit decision.
For the general (non Entra specific) mechanics of OIDC federation, SAML assertions, and how a generic connector actually validates a third party IdP's response, see the companion web auth guide.
For designing authorization logic that has to live in application code because Conditional Access can't express it, see authorization.


Part 12. Extensibility And Native Auth.

Extensibility: Custom Authentication Extensions and Native Auth.
Event driven REST hooks with hard latency and rate budgets, and the in app UI escape hatch that costs you browser SSO.

Tier: Advanced
Lesson handle: L08 extensibility and native auth

Intuition.

Picture the old B2C custom policy model as a factory floor you were handed the blueprints to. You could rewire the conveyor belt itself, reroute a user mid signup through three extra verification stations, splice in a claims transformation step between any two machines, rebuild the whole assembly line in XML if you wanted to. It was total control, and it was also why B2C custom policies had a reputation as a multi week specialty skill: you owned every wire.

External tenants replace that factory floor with something closer to a modern assembly line that has a fixed set of inspection windows built into the wall. At specific, named points in the process, right before a token gets minted, right before the sign up form is shown, right after the user submits it, right when a one time passcode is about to go out, there's a little door in the wall. You can staple a webhook to that door. When the process reaches that point, your service gets a knock, has a very short window to hand back an answer, and the line resumes. You cannot rewire the belt. You can only intercept it at the doors that exist.

This is the trade IEF made for you, whether you wanted it or not: less power, but power that is bounded, testable, and, crucially, governed by a published performance contract instead of an open ended orchestration graph. The rest of this lesson is about living inside that contract, and about the second, separate escape hatch, native authentication, which throws out the "browser redirects to a hosted page" model entirely and lets you build the sign in screen yourself, at the cost of a real architectural trade off you need to make with eyes open.

What's actually happening.

The four doors: custom authentication extensions.

A custom authentication extension is a REST API endpoint you register with the tenant and bind to one event. When a user's journey through sign up or sign in reaches that event, the tenant calls your endpoint, waits for a response, and uses that response to decide what happens next (add a claim, block the submission, show a validation error, and so on, the specific response shapes are Microsoft's to document; the important thing here is the architecture, not the payload schema).

The confirmed events, and where each one is legal:

Notice the shape of that table. Only one event, TokenIssuanceStart, crosses over into workforce tenants at all. The other three are about the consumer sign up experience: showing the attribute collection form, validating what the user typed into it, and sending a one time passcode. Those don't exist as concepts in a workforce tenant, because workforce tenants don't have a self service consumer sign up flow to hook into in the first place. If you've built a TokenIssuanceStart extension for a workforce app before, that experience transfers. If you're reaching for OnAttributeCollectionSubmit to do custom validation on a sign up form, that's an external tenant only move.

Think of TokenIssuanceStart as the universal door, it exists on every floor of the building, while the other three are doors that only exist on the "consumer sign up" floor.

The doors have a contract, and it's strict.

Here is the part that must be treated as a design constraint from day one, not a footnote you read once and forget:
Timeout: 2,000 ms. Your endpoint has two seconds to respond.
Max retries: 1. If the first call fails or times out, the tenant tries exactly once more. Not three times, not with backoff, once.
50 requests/sec, combined across all extensions in the tenant. This is not per extension. If you have five extensions registered and your tenant is doing 60 sign ins a second, you are over budget in aggregate, not per endpoint.
Max 100 extensions, 249 event listener policies per tenant.

Sit with the 2 second, 1 retry number for a moment, because it changes how you're allowed to build. A TokenIssuanceStart extension that calls out to your own database to check an account status flag is fine, that's a fast, in house round trip. A TokenIssuanceStart extension that calls a third party fraud scoring API, which itself sometimes takes 3 seconds under load, is not fine, you have just made every login on your platform dependent on a vendor's p99 latency, with a total budget across both the original call and the single retry that still has to land inside whatever the tenant's overall request handling allows. You did not sign up to make your sign in page as reliable as your slowest downstream dependency, but architecturally, that is exactly what you did the moment you wired that call into a synchronous auth path extension.

Forcing the timeout path answer.

This is the question a design review has to be able to answer out loud, not gesture at: what does the user see when your extension endpoint is slow or down?

Walk it through concretely. A user is signing in. The tenant reaches TokenIssuanceStart and calls your endpoint to fetch, say, a custom "subscription tier" claim from your billing system. Your billing system is having a bad afternoon and takes 4 seconds to respond.
The tenant does not wait 4 seconds. It hits the 2,000 ms timeout, retries once (also bound by the same overall constraints), and if that also fails or times out, your extension has failed to respond in time.
What happens to the sign in itself in that case, whether the token issues anyway without your custom claim, whether the failure is surfaced to the user as a login error, whether it's configurable per extension, is exactly the kind of implementation detail that belongs in Microsoft's own reference docs and platform behavior notes, not asserted here from memory. Don't guess at it and don't let a design proceed on an assumed default; go read the current extension configuration reference for the failure handling behavior before you ship anything that gates login on an extension call.
What is certain, and is the actual lesson, is this: you have coupled the availability of your login page to the availability of whatever your extension endpoint calls out to. If your TokenIssuanceStart extension enriches every token by querying a downstream service, that downstream service's uptime is now a de facto dependency of your authentication path, for every single login, whether or not that particular login actually needed the enrichment.

The design consequence: treat every custom authentication extension as if it sits directly in the critical path of every sign in it's bound to, because it does. That means:
Keep the logic inside the extension itself fast and close to the data it needs, a local cache, a fast internal service, not a call chain through three systems.
Decide in advance, and test, what should happen to a login when the extension is unreachable, degraded but successful sign in, or a hard failure. Don't let that decision be made by accident on the day your extension's dependency has an outage.
Remember the aggregate 50 req/sec ceiling applies across every extension in the tenant. A second extension you bolt on later shares that budget with the first one; a traffic spike that saturates it doesn't fail gracefully per extension, it starts constraining every registered extension in the tenant.

The workflow (copy this).
Identify the exact moment you need to intercept, and name it as one of the four events, not as a vague "I need to customize sign up." "I need to reject a sign up if the email domain is on a blocklist" is OnAttributeCollectionSubmit. "I need to add a claim to the token based on account state in my own system" is TokenIssuanceStart. "I need to override how the OTP is delivered" is OnOtpSend. If what you want doesn't map cleanly to one of these four, it's very likely not supported the way it would have been under a custom policy orchestration step in B2C, don't assume you can chain multiple doors into one custom flow.
Check whether the event exists in your tenant type. If you're extending a workforce tenant, you only get TokenIssuanceStart. Don't design a workforce tenant feature around OnAttributeCollectionStart, it isn't there.
Build the endpoint to the latency budget, not to "reasonably fast." Load test it under the 2,000 ms ceiling with the 1 retry behavior in mind. If any call it makes to a third party can realistically exceed a fraction of that budget under load, that's a design problem to solve now (cache the result, make it async and non blocking to the token, or drop the dependency), not a production incident to solve later.
Decide and document the failure mode. Before this ships: what happens to a user's sign in when your extension times out or errors, twice in a row? Get the actual current platform behavior from the reference docs rather than assuming, and make sure your own endpoint's error responses are deliberate rather than whatever an unhandled exception happens to produce.
Register the extension and bind it to the event in the tenant/app registration configuration. (The specific portal steps and request/response payload shapes are Microsoft's documented surface, verify against current docs rather than relying on a remembered shape, since this is exactly the kind of API surface detail that shifts between preview and GA and across GA revisions.)
Separately, decide whether you need native authentication at all. This is not a "level up" from custom authentication extensions, it is a different tool solving a different problem (custom in app UI, not a mid flow webhook). Don't reach for it just because you're already deep in extensibility mode.
If you do need native authentication: confirm it's for an external tenant (it does not exist for workforce), confirm your target platform is one of the supported native auth SDK targets, Android (Kotlin), iOS (Swift), macOS (Swift), React/Next.js, Angular, or that you're prepared to talk to the raw native authentication REST API directly for something else.
Turn on both required switches in the app registration, not just one: allow public client flows, and Enable native authentication. Missing either one leaves the SDK non functional even though the code looks correct.
Declare challenge types in app configuration. Native authentication requires the app to state up front which challenge types (the specific mechanisms it will present to the user, the exact set is Microsoft's documented enum, don't invent one) it supports. Skipping this is a documented way to get an SDK that silently doesn't work.
Make the SSO trade off decision explicitly, in writing, before building the UI. If any part of your product needs a user who's signed into App A to be silently recognized when they open App B via a normal browser flow, cross app SSO through the system browser, native authentication cannot deliver that. Decide now whether that matters for your product, because it's not a bug to fix later; it's the architecture.

Produce the artifact.

Two diagrams: the request/timeout mechanics of a single extension call, and the three way decision between "user flow setting," "custom authentication extension," and "native authentication," since these get reached for interchangeably by people newer to the platform and they solve different problems at different costs.

Pitfalls.
Treating the extension endpoint like an ordinary internal API. It isn't. It's on the critical path of every login it's bound to, with a hard 2 second, 1 retry budget shared with every other extension in the tenant. Code that would be perfectly fine as a leisurely background job is not fine here.
Chaining a slow third party call into TokenIssuanceStart without a fallback. If the vendor's API is even occasionally slow, you've made your login page occasionally slow, or occasionally broken, depending on the failure behavior you didn't verify.
Assuming custom policy patterns port over. There is no orchestration step model, no arbitrary claims transformation chain, no XML journey to modify. If your mental model is "I'll just add another step to the user's journey the way I did in B2C," stop, that capability doesn't exist here. You get four fixed doors, not an editable hallway.
Reaching for OnAttributeCollectionStart or OnAttributeCollectionSubmit in a workforce tenant. They aren't there. Only TokenIssuanceStart crosses over.
Ignoring the combined 50 req/sec ceiling because your one extension is well under it. The limit is tenant wide across all extensions, not per extension. A second team registering a second extension on the same tenant shares your budget.
Enabling native authentication in the SDK without both app registration switches. "Allow public client flows" and "Enable native authentication" are two separate settings; missing either produces a broken client with no obvious error pointing at the missing setting.
Skipping challenge type declaration in app config. The SDK depends on the app knowing, ahead of time, which challenge types it's allowed to present. Omitting this is a known way to end up with an SDK that doesn't function even though the registration otherwise looks complete.
Choosing native authentication for the SSO win, then discovering the SSO loss. Native auth improves in app UX by removing the browser redirect, but it does not carry sign in state across apps through the system browser the way browser delegated auth does. If your product has multiple apps that need to feel like one signed in experience, native auth is very likely the wrong default, not an upgrade.
Asserting SPA/web native authentication is GA. Mobile native authentication (Android, iOS) reached general availability; the React/Next.js and Angular (SPA/web) surface's GA versus preview status was not confirmed at last check. Don't build a production commitment on an assumption there, verify current status before treating it as a stable, supported surface.
Building embedded web view SSO by manually crafting cookies instead of the documented token injection pattern. The supported approach for SSO into embedded web views is injecting the access token via the Authorization header, not attempting to replicate the browser session cookie that cross app SSO would normally rely on.

Terms used.
Custom authentication extension, a REST endpoint you register and bind to one of the four supported events (TokenIssuanceStart, OnAttributeCollectionStart, OnAttributeCollectionSubmit, OnOtpSend); the External ID replacement for IEF custom policy orchestration steps.
Event listener, the binding between a tenant event and your extension endpoint; tenants support up to 249 of these.
TokenIssuanceStart, the one event available in both workforce and external tenants; fires just before a token is issued, letting you add or modify claims or block issuance.
OnAttributeCollectionStart / OnAttributeCollectionSubmit, external tenant only events around the sign up attribute collection form: before it's shown, and after the user submits it.
OnOtpSend, external tenant only event that fires when a one time passcode is about to be sent.
Native authentication, an external tenant only capability that replaces the hosted browser sign in page with a fully custom, in app UI, built via MSAL SDKs for specific platforms or a raw REST API.
Challenge type, a declared mechanism (part of a documented enum) that a native authentication enabled app states it supports; must be configured in app config or the SDK will not function correctly.
Cross app SSO through the system browser, the behavior where signing into one app in the device's system browser lets a second app recognize that session without re prompting; supported under browser delegated auth, not supported under native authentication.
Embedded web view SSO, a narrower form of SSO supported under native authentication, where the app injects its own access token into the Authorization header of requests made inside a web view it controls.

Going deeper.
L02, The External Tenant and the App Registration for the "allow public client flows" setting in its non native auth context, and the single tenant only app registration constraint that native authentication also lives under.
L03, User Flows: Sign Up and Sign In You Configure, Not Code for the boundary between what a user flow setting already covers and what actually requires an extension.
L04, Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix for the browser redirect / PKCE path that native authentication is the alternative to, and the grant support matrix native auth partially sidesteps.
L05, Tokens and API Side Validation for what a TokenIssuanceStart extension is actually allowed to influence once the token reaches your API.
L10, Coexistence, Migration, and the Platform Call for why the loss of arbitrary IEF orchestration is often the single biggest reason a B2C to External ID migration requires a redesign rather than a lift and shift.


Part 13. Scale Limits And Operations.

L09, Scale, Limits, Cost, and Operating the Tenant.
Throughput arithmetic, object ceilings, HSC mode's capability tradeoff, seven day logs, and all users MAU billing.

Tier: Expert
Lesson handle: Sizing an external tenant from arithmetic (200 req/sec ceiling, per flow request consumption weights), the object and app registration ceilings that shape how many tenants and clients you provision, the HSC mode tradeoff between raw scale and directory query capability, the thin native observability story, and the MAU billing rule that catches teams who assume B2B guest only pricing.

Intuition.

Picture a small toll bridge with exactly 200 booths that can process a car per second, combined, across every lane. Some cars are quick, a returning commuter who taps a pass and rolls through in one booth second. Some cars are slow, a first time visitor who has to pull over, fill out a form, get a temporary badge printed, and get waved through, consuming six booth seconds before they're on the bridge. The bridge doesn't care how many cars want to cross per second. It cares how many booth seconds get consumed per second, because that's the resource that's actually capped.

This is exactly how an external tenant's throughput limit works, and it is the single most common sizing mistake: people ask "how many users per second can we support?" as if it were one number. It isn't. It's 200 divided by however many booth seconds your busiest flow costs. A tenant doing nothing but returning user sign ins can process far more people per second than the same tenant during a launch day dominated by new sign ups with email verification. Sizing this tenant is arithmetic, not vibes, and the formula is short enough to do on a whiteboard before you commit to a launch date.

The rest of this lesson is the same idea applied to other resources that look infinite until they aren't: how many objects (mostly user accounts) a tenant can hold before you need to call support, how many tenants you're allowed to spin up under one subscription, and the sharpest tradeoff in the whole platform, a "high scale" mode that buys you enormous headroom on user count by removing entire categories of directory query you might be relying on without realizing it. Layered on top of all of that is an operational reality that's easy to miss until an incident: the platform keeps very little history. Logs age out in a week. There's no provisioning log at all. If you don't actively export data somewhere durable, your forensic window for "what happened to this user's account three weeks ago" is simply gone.

What's actually happening.

The 200 requests/second ceiling, and why "requests" isn't "users".

An external tenant is rate limited at three layers simultaneously: 20 requests/sec per IP address, 200 requests/sec for the whole tenant, and, for trial tenants specifically, a lower 20 requests/sec tenant wide ceiling regardless of IP distribution. The per IP limit exists to blunt a single bad actor or a misconfigured client hammering the endpoint from one address; the per tenant limit is the real capacity planning number for anyone forecasting a launch.

The critical detail is what counts as a "request" here isn't one HTTP call, it's the whole authentication ceremony a user goes through, and different ceremonies cost different amounts. The platform expresses this as a documented request consumption weight per flow:
Sign up consumes 6 requests worth of budget.
Sign in consumes 4.
Password reset consumes 4.
Email one time passcode (OTP) adds 2 on top of whichever flow it's attached to.

From this, the platform derives a simple formula: Tokens/sec = 200 / requests consumed. Plug in a flow's weight and you get the maximum steady state rate at which that flow alone can complete, tenant wide, before you're rate limited.

Work the arithmetic for a concrete, easy to get wrong scenario: a launch day where every new customer is signing up for the first time, and, because you (reasonably) want to verify the email address is real, sign up includes email OTP. That's 6 (sign up) + 2 (OTP) = 8 requests consumed per user. Tokens/sec = 200 / 8 = 25 sign ups per second, tenant wide, sustained. That's roughly 90,000 new accounts an hour if the rate held constant, which sounds like a lot, until you remember that launch traffic doesn't arrive as a smooth rate, it arrives as a spike right when a marketing email goes out or a product gets featured somewhere. A spike that exceeds the sustained ceiling doesn't queue politely; it starts getting rate limited, and users see failures at the worst possible moment, their first impression of the product.

Compare that to a mature product a year post launch, where the overwhelming majority of traffic is returning users signing in, no OTP: 200 / 4 = 50 sign ins per second, double the launch day OTP heavy sign up rate. Same tenant, same 200 req/sec ceiling, very different practical capacity, because the mix of flows changed, not the platform.

This is why sizing has to happen per scenario, not once. A team that computes "our tenant supports 50 users/sec" from the sign in weight and then gets surprised on launch day, when the mix is sign up heavy with OTP, has done the arithmetic against the wrong flow.

Object limits: the ceiling on how many users a tenant can hold.

Separate from throughput (how fast) is capacity (how many, total). An external tenant defaults to 300,000 objects, this includes user accounts and other directory objects, not just "customers" in some narrower sense, and that default is raisable via a support request if a product's user base is going to exceed it. This is not a hard platform ceiling; it's a starting quota, and the practical lesson is to request the increase before you're within striking distance of it, not when you hit the wall in production.

Trial tenants are different in kind, not just degree: they're capped at 10,000 objects, and that cap is non extendable, no support request raises it. A trial tenant is for evaluation and prototyping, not for a product that's about to onboard its first 15,000 users. Building a real launch on a trial tenant and discovering the hard 10,000 ceiling mid rollout is an entirely avoidable failure mode; the fix is knowing at design time that trial and production tenants have structurally different capacity, not just different price tags.

A subscription is further limited to 20 external tenants. This matters for teams that reach for "spin up a separate tenant per environment" or "per customer" as an isolation strategy, the ceiling on tenant count means that pattern doesn't scale indefinitely under one subscription, and a multi tenant per customer architecture needs to be evaluated against this number early, not assumed to be unlimited.

At the application registration level, three limits shape how many clients and redirect targets one app can have: 1,000 scopes per app, 100 redirect URIs per app, and, worth calling out because it surprises people coming from more permissive platforms, exactly one sign out URL per app. That last one is a real design constraint: if a single app registration needs to serve multiple client surfaces that each want to redirect somewhere different after sign out, one app registration can't do it. The options are to register separate apps per surface or to route all sign out redirects through a single URL that then internally dispatches to the right destination.

HSC mode: trading directory query capability for user count headroom.

Standard mode supports the directory features people expect, filtering, sorting, counting, full text search, and transitive group membership queries via Graph, up to 15 million directory objects. That's a large number, comfortably past what most products will ever reach, and standard mode is the right default.

High scale (HSC) mode exists for the products that genuinely will blow past that, and it buys headroom the hard way, by removing capability rather than adding hardware. In HSC mode, the following are unsupported, regardless of how large the directory actually is: advanced Graph directory queries (filter, sort, count, search, transitive membership), delta queries, and outbound SCIM provisioning. These aren't temporarily degraded or rate limited differently, they don't work in HSC mode at all.

The reason this is the sharpest tradeoff in the whole platform, not just another limit to note, is that these are exactly the capabilities an admin console, an analytics pipeline, or a provisioning integration is built on. "Show me all users who signed up last week" is a filtered/sorted query. "Sync group membership changes into our downstream HR adjacent system" is a delta query. "Push new hires from our directory into a third party SaaS tool automatically" is outbound SCIM. A team that flips into HSC mode to handle directory size, without first inventorying what their admin tooling and integrations actually query for, can find that the feature that unblocked their scale problem quietly broke their internal admin dashboard.

The decision trigger, put plainly: stay on standard mode unless you have a directory that will exceed roughly 15 million objects, or a documented, hard requirement to operate past that scale, and if you do cross into HSC mode, audit every consumer of Graph directory queries, delta queries, and SCIM provisioning first, because those consumers will break, not degrade gracefully.

The observability story: short retention, thin coverage, one durable export path.

Native logging in an external tenant is intentionally minimal, and treating it as a durable audit trail is a mistake. Log retention is seven days. Whatever happened to a user's account, a sign in attempt, or a token issuance eight days ago is gone from native storage, there's no native archive to page back into.

Two gaps compound the short window. First, sign up logs are a preview feature that exists only in external tenants, workforce tenants don't have an equivalent, and even in external tenants it's explicitly a preview capability, not a mature guarantee. Second, there are no provisioning logs at all in external tenants, if something goes wrong in how an account got created or attributes got populated, there's no dedicated log stream to trace it through natively.

The durable path is Azure Monitor for external tenants, itself still marked preview, which is the mechanism for exporting logs somewhere with retention you control before the native seven day window closes them off. The operational conclusion is unambiguous: if a team needs more than a week of look back, for compliance, for incident response, for basic "what happened to this account" support tickets, Azure Monitor export has to be wired up proactively. It is not something you reach for after an incident, because by the time the incident is noticed, the native seven day window may have already closed over the relevant events.

One more piece worth flagging precisely because it's tempting to lean on: "User Insights" (reports for application user activity) is retiring August 31, 2026, with documented migration guidance already published. Any monitoring plan built today that treats User Insights as its dashboard of record is building on a feature with a public expiration date. It should not anchor a durable monitoring story, Azure Monitor export is the piece to build the durable story around instead.

The billing asymmetry: workforce bills guests, external bills everyone.

Both tenant types bill on monthly active users (MAU), but the definition of a billable user differs in a way that has caught teams off guard when they carried a workforce tenant mental model into an external tenant. Workforce tenants bill MAU only for B2B guest users, internal employee accounts (UserType other than Guest) aren't counted toward the MAU bill in that model. External tenants bill MAU for every user, regardless of role or UserType. There's no internal/external distinction to exploit in an external tenant, every consumer or business customer account that authenticates in a given month counts.

This guide does not state a specific free MAU allowance for External ID, because that number wasn't verified against a first party source for this product; do not plan a budget around an assumed free tier without confirming the current figure directly. What's confirmed and safe to build a mental model on is the rule, all users count, not just guests, and that rule alone is often what changes a rough cost estimate by an order of magnitude if a team quietly assumed the workforce tenant guest only billing carried over.

The workflow (copy this).

Run this sequence whenever you're sizing a new external tenant for a launch, or re sizing an existing one ahead of a growth event.

Step 1, Enumerate the flow mix for the scenario you're sizing.
Don't compute one number for the tenant. Compute it per scenario: launch day (sign up heavy), steady state (sign in heavy), a password reset campaign, whatever the actual traffic shape will be. For each scenario, estimate the percentage of traffic in each flow (sign up, sign in, password reset) and whether OTP is attached.

Step 2, Compute requests consumed per user for the dominant flow in each scenario.
Use the weights: sign up 6, sign in 4, password reset 4, +2 if OTP is involved. If a scenario blends flows, compute a weighted average requests consumed per user across the mix, not just the worst case single flow, unless you specifically want the worst case number for a stress test.

Step 3, Apply Tokens/sec = 200 / requests consumed to get the ceiling for each scenario.
This gives you the sustained tenant wide max for that scenario. Compare it against your traffic forecast, remembering that marketing spikes and press moments don't arrive as smooth averages, build headroom, don't size to the exact forecasted peak.

Step 4, Check the object count trajectory against the 300,000 default and the 20 tenant subscription ceiling.
Project user growth for the next 12 18 months. If you'll approach 300,000 objects, file the support request to raise it well before you're close, not when you hit it. If your architecture is heading toward per customer or per environment tenants, check that plan against the 20 tenants per subscription ceiling now.

Step 5, Decide standard vs. HSC mode, and if HSC, audit the query dependents first.
Standard mode is the default. Only consider HSC if the directory will genuinely exceed the 15 million object range standard mode supports, or there's a hard documented requirement to operate past that scale. Before switching, list every consumer of Graph filter/sort/count/search/transitive membership queries, delta queries, and outbound SCIM provisioning, admin dashboards, analytics jobs, HR adjacent sync integrations, and confirm each one either doesn't apply here or has an alternative path that doesn't depend on the unsupported query types.

Step 6, Wire up Azure Monitor export before you need more than seven days of history.
Treat this as a launch blocking task, not a post incident scramble. Confirm what retention window your compliance, support, and incident response needs actually require, and configure export to cover that window durably. Do not build a monitoring plan around User Insights, given its documented retirement date.

Step 7, Confirm the MAU billing model matches your budget assumptions.
If anyone on the team previously worked with a workforce tenant, explicitly state in the design doc: "this external tenant bills MAU for all users, not just guests." Re derive the cost forecast under that rule rather than carrying over a workforce tenant assumption.

Produce the artifact.

The artifact for this lesson is a tenant sizing worksheet, one page per tenant, filled out before launch and revisited at each significant growth milestone.

Fill every field before a launch or a scale milestone. A blank field in the throughput or object capacity sections is a number you'll otherwise discover the hard way, in production, at the worst possible moment.

Pitfalls.

Pitfall 1: Sizing throughput from the sign in weight and launching with sign up heavy, OTP heavy traffic.

The tell: a capacity estimate that says "we support 50 requests/sec" with no scenario attached. Someone computed 200/4 (the sign in weight) and stopped there. Launch day is a wall of new sign ups with email verification, which costs 8 requests consumed per user, not 4, half the assumed capacity.

Fix: always compute throughput per scenario, using the flow mix that scenario will actually have, per Step 1 3 of the workflow. A single "requests/sec" number without a named scenario attached is not a capacity estimate, it's a guess.

Pitfall 2: Building a real launch on a trial tenant.

The tell: prototyping happens in a trial tenant because it's the path of least resistance, and nobody revisits the tenant type before go live. The team hits the 10,000 object ceiling mid rollout and discovers, mid incident, that it's non extendable, there's no support request that raises it.

Fix: confirm tenant type (trial vs. production) explicitly before committing a launch date, and provision a real tenant with the 300,000 default (raisable) well ahead of any onboarding push that could approach 10,000 users.

Pitfall 3: Flipping to HSC mode to solve a scale problem without auditing what breaks.

The tell: directory size is approaching the standard mode ceiling, someone flips HSC mode on as the fix, and two weeks later the admin dashboard's "search users" box silently stops returning results, or a SCIM based provisioning integration to a downstream tool goes quiet with no obvious error.

Fix: before enabling HSC mode, inventory every consumer of Graph filter/sort/count/search/transitive membership, delta queries, and outbound SCIM, per Step 5, and confirm each has a plan. HSC mode is a capability trade, not a free scale dial.

Pitfall 4: Treating native logs as an audit trail.

The tell: a support or compliance request comes in asking "what happened to this account two weeks ago," and the answer is "we don't have that anymore", because native retention is seven days and nobody configured export.

Fix: configure Azure Monitor export (preview) before it's needed, sized to the actual compliance or incident response retention requirement, not the platform's native default. Treat this as a pre launch task, per Step 6.

Pitfall 5: Anchoring a monitoring plan on User Insights.

The tell: a monitoring or reporting plan references "reports for application user activity" as the dashboard of record, with no fallback noted, despite its documented August 31, 2026 retirement.

Fix: build the durable monitoring story around Azure Monitor export instead, and treat User Insights (where still available pre retirement) as a convenience view at most, never the system of record.

Pitfall 6: Assuming external tenant billing follows the workforce guest only MAU rule.

The tell: a cost forecast for an external tenant is built by someone who previously worked with workforce tenants, and it only counts a subset of users as billable, mirroring the workforce rule where only B2B guests count toward MAU.

Fix: state explicitly, for every external tenant, that MAU billing covers all users regardless of role or UserType, and re derive any cost forecast under that rule rather than carrying over a workforce tenant assumption. Per Step 7, this belongs in the design doc as an explicit line, not an implicit assumption.

Pitfall 7: Not planning around the one sign out URL per app limit until multiple client surfaces need different post sign out destinations.

The tell: a second client surface (a new mobile app, a partner facing web portal) gets added to the same app registration late in a project, and the team discovers there's no way to configure a second sign out redirect target on that registration.

Fix: decide early, per Step 4, whether multiple client surfaces will share one app registration or need separate registrations, or a single shared sign out URL that internally dispatches to the right destination, rather than discovering the exactly one URL constraint after the fact.

Terms used.
Requests consumed weight, The documented cost, in request budget units, of a single completed authentication flow: 6 for sign up, 4 for sign in, 4 for password reset, +2 if email OTP is involved. The unit the 200 req/sec ceiling is actually measured against, not raw HTTP calls or raw users.
Tokens/sec, The derived sustained throughput ceiling for a given flow, computed as 200 divided by that flow's requests consumed weight. A per scenario number, not a single tenant wide constant.
Object, A directory entry counted against the tenant's object ceiling; primarily user accounts, but not exclusively. The unit the 300,000 default (raisable) and 10,000 trial (non extendable) limits are measured in.
HSC (high scale) mode, A tenant configuration that supports directory sizes beyond standard mode's 15 million object range, at the cost of unsupporting advanced Graph directory queries (filter, sort, count, search, transitive membership), delta queries, and outbound SCIM provisioning, regardless of actual directory size once HSC is enabled.
Delta query, A Graph query pattern for retrieving only what changed since a prior sync point, used by integrations that keep a downstream copy of directory state current without re reading everything each time. Unsupported in HSC mode.
Outbound SCIM provisioning, Automated push of account/attribute changes from the tenant to a downstream system using the SCIM protocol. Unsupported in HSC mode.
Sign up logs (preview), A log stream covering account creation events, available only in external tenants and explicitly a preview capability, not a mature guarantee.
Provisioning logs, Logs tracing how accounts and attributes were provisioned. Not available at all in external tenants, there is no native stream to consult here.
Azure Monitor for external tenants (preview), The export mechanism for moving tenant log data into durable, externally controlled storage before the native seven day retention window closes it off. The recommended path for any retention requirement longer than a week.
User Insights, The "reports for application user activity" feature, scheduled to retire August 31, 2026 with published migration guidance. Not a durable component to anchor a monitoring plan on.
MAU (monthly active users), The billing unit for both workforce and external tenants, with a rule that differs by tenant type: workforce tenants bill only B2B guest users; external tenants bill all users regardless of role or UserType.

Going deeper.

Read:
The official service limits reference page is the primary source for every number in this lesson, request consumption weights, object ceilings, app registration limits, and the HSC mode capability list. Numbers on this class of platform are revised over time; treat any figure quoted here as a snapshot and re check the live reference page before committing a capacity plan to a launch date.
The external tenant features comparison page is where the HSC mode capability list and the standard mode 15 million object figure are documented side by side, read it directly rather than relying on secondhand summaries, since the exact boundary of what's unsupported in HSC mode is the single most consequential fact in this lesson.
Look specifically for the current documentation on Azure Monitor for external tenants before wiring up export, as a preview feature, its configuration surface is more likely to have changed since this lesson was written than the throughput and object limit numbers, which are more stable reference facts.

Practice:
Take a real or hypothetical product and run the full Step 1 7 workflow against it: compute throughput ceilings for a launch day scenario and a steady state scenario, project the object count trajectory against the 300,000/10,000 ceilings, and make an explicit standard vs HSC call with a written justification.
If your organization has an admin dashboard or a downstream sync integration that depends on Graph directory queries, list every specific query type it uses (filter, sort, count, search, transitive membership, delta) and check each against the HSC mode unsupported list, this is the audit Step 5 asks for, done for real rather than hypothetically.
Compute your own tenant's Tokens/sec ceiling under a worst case flow mix (100% sign up with OTP) and compare it to your actual observed peak requests/sec from production metrics, if you have them. The gap between "worst case ceiling" and "observed peak" is your real headroom.

Bridge to L10:

L09 gave you the arithmetic and the operational facts for running a tenant at scale: throughput sizing, object ceilings, the HSC tradeoff, the short native log window, and the MAU billing rule. L10 asks a different kind of question, not "how do I operate this platform correctly" but "when is this platform the right call at all, versus staying on Azure AD B2C or reconsidering the split between workforce and external tenants." That's a judgment call built on everything from L01 through L09, including the operational realities this lesson covered: a team weighing platform choice needs to know that HSC mode trades away directory query capability, that logs don't persist past a week without proactive export, and that external tenant billing counts every user, because those operational facts are inputs to the platform decision, not just implementation details to handle after the decision is made.


Part 14. B2c Coexistence And Platform Judgment.

Coexistence, Migration, and the Platform Call.
Reading the Migration Policy Analyzer as a scoping instrument, designing coexistence, and marking the edges of the map honestly.

Tier: Master Lesson handle: Make and defend the two decisions this whole ladder has been building toward, greenfield platform selection (External ID vs. a third party CIAM product) and existing estate migration strategy (stay on B2C, coexist, or cut over), using the concrete criteria from rungs 7 through 9, the Migration Policy Analyzer's verdicts read as scope rather than a verdict on go/no go, and an explicit, honest boundary between what is documented and what is not.

Intuition.

Picture two different jobs a contractor gets called for.

Job one: a client is building a new house on an empty lot. There's no existing structure, no legacy wiring, no plumbing to work around. The only question is which foundation, framing system, and materials to commit to, given the site, the budget, and what the client already owns (a truck full of one brand's tools, say, because that's what the rest of their crew uses). This is the greenfield decision. You're picking a platform with no sunk cost pulling you one direction.

Job two: a client already has a fifty year old house wired for knob and tube, and they want modern electrical, but they can't just cut the power for six months while you rebuild. Someone still has to be able to turn on the lights every single night during construction. You don't rip out the old wiring and the new wiring at the same time, you run both, room by room, verify each new circuit works before you kill the corresponding old one, and you keep a path to flip back if a new circuit turns out to be wrong. This is the existing estate migration decision. The constraint isn't "which system is better", it's "how do I get from the old system to the new one without ever leaving the house dark."

Both jobs need an inspector's report before anything else. In job two, that's what the Migration Policy Analyzer is: someone walks the existing B2C tenant, feature by feature, and tells you what's already up to code, what needs custom work, what code doesn't exist yet for, and what's structurally incompatible with the new panel. That report does not tell you whether to do the renovation. It tells you what the renovation costs, room by room. The decision to renovate, or to leave the old wiring alone because it works fine and the client isn't selling the house, is still yours to make, informed by that report but not dictated by it.

This lesson is about being the contractor who can run both jobs: picking the right platform when there's no legacy to work around, and running a live wire migration when there is, without ever asserting a fact about either system that you can't trace to a source.

What's actually happening.

Decision one: the greenfield platform call.

If there is no existing B2C tenant, no legacy IEF custom policies, nothing to migrate, the question is simply: External ID, or a third party CIAM product (Auth0, Okta, Cognito, and so on)? This is not a question this ladder can answer in the abstract, because the right answer depends on facts specific to the org that this guide has no access to. But the ladder has built four real, non marketing criteria across rungs 7 through 9 that belong in that decision, and a documented list of gaps that belong in it too.

Criterion 1, Microsoft stack gravity. If the org already runs its workforce identity, its app registrations, its Conditional Access policies, and its engineering team's day to day tooling inside Entra ID, an External ID external tenant shares infrastructure, IAM concepts, and often engineering muscle memory with what the team already operates. A third party CIAM product is a second identity system to learn, secure, and keep in sync with the first, a second console, a second set of admin roles, a second incident response runbook. This isn't automatically decisive (a team with zero Microsoft stack investment gains nothing from this pull), but where the gravity exists, it's real and it compounds over the life of the system.

Criterion 2, the extensibility ceiling (from rung 8). External ID's extensibility model is custom authentication extensions: REST API event listeners bound to a small, fixed set of events (TokenIssuanceStart everywhere; OnAttributeCollectionStart, OnAttributeCollectionSubmit, and OnOtpSend in external tenants only), under hard limits, 2,000 ms timeout, 1 retry, 50 requests/sec combined across every extension in the tenant, a cap on the number of extensions and event listener policies. That's a fixed ceiling, not a tunable one. If the authentication flow the org needs requires arbitrary custom orchestration steps, the kind of thing B2C's XML custom policies (Identity Experience Framework) allowed, External ID's extension model does not offer that; the orchestration step DSL doesn't exist in external tenants at all. A greenfield team should honestly ask: does our sign up/sign in flow fit inside a handful of well defined extension points under those limits, or does it need arbitrary custom logic woven through the orchestration itself? If it's the latter, that's a real strike against External ID, not a detail to gloss over.

Criterion 3, the Conditional Access subset (from rung 7). External tenants get a real but narrowed slice of Conditional Access: assignment is "include all users, exclude users and groups" only (no positive group targeting); conditions are limited to device platform and location (no sign in risk or user risk, because Entra ID Protection isn't available in external tenants); grant controls are limited to block access, require MFA, require password reset; session controls are limited to sign in frequency and persistent browser session; terms of use Conditional Access policies aren't available at all. If the org's security posture depends on risk based Conditional Access, ID Protection, or Governance features for its customer facing identity, those are workforce tenant capabilities that do not currently exist in an external tenant, full stop.

Criterion 4, MAU economics (from rung 9). External tenants bill monthly active users for all users regardless of role or UserType. That's a different cost shape than a workforce tenant, where only B2B guest users count toward MAU billing. Whether that's cheaper or more expensive than a third party CIAM product's pricing model depends on numbers this guide doesn't have, but the shape of the bill (every consumer or business customer identity counts) is a documented fact worth putting in front of whoever owns the budget, rather than assuming CIAM pricing models are roughly interchangeable.

The documented gap list, the concrete no equivalent yet items. Beyond the shape level criteria above, there is a specific, named list of features that exist in the wider CIAM feature space (and, in most cases, exist in B2C) that do not currently have an equivalent in External ID:
QR code authentication
WS Federation
SAML artifact binding
Inbound SAML encryption
CAPTCHA on sign in

If any of those five is a hard requirement, a customer contractually requires WS Federation, or the org's bot mitigation strategy for sign in specifically depends on CAPTCHA, that's a documented, unambiguous blocker for External ID today, and worth surfacing early rather than discovering it mid build. One item is worth flagging by its absence from that list: passkeys (FIDO2) are supported in external tenants, for both sign in and MFA. Passkey support does not belong on a "gaps" list, don't let it drift onto one by association with the other missing federation protocols.

Decision two: the existing B2C estate migration call.

If a B2C tenant already exists, with real custom policies, a real user base, and real production traffic, the question changes shape entirely. It's no longer "which platform is better" in the abstract; it's "how much does moving this specific tenant cost, and is that cost worth paying, and how do we do it without an outage." The tool built specifically for the first half of that question is the Migration Policy Analyzer.

What the Migration Policy Analyzer actually is, precisely:
It lives inside the Azure AD B2C tenant, under Identity Experience Framework becomes Migration Policy Analyzer. It is not a separate product or a standalone download, it's a feature of the B2C admin surface itself.
It is read only. Running it makes no changes to the tenant, the policies, or any user data.
It is free.
It analyzes custom policies only. B2C user flows are not analyzed by the tool, the documentation's rationale is that user flows map directly onto External ID's own user flow model, so there's nothing ambiguous to classify. If the estate is user flow only with no custom policies, the analyzer has nothing to tell you.
It runs single tenant per run, one B2C tenant's policies per analysis pass, not a fleet scan across multiple tenants.
Its output is English only.
Running it requires the B2C IEF Policy Administrator role or Global Administrator, an ordinary contributor role isn't sufficient.

What it outputs: four verdicts, not a score. For each feature it detects in the custom policy set, the analyzer classifies it into one of four buckets:
Available, the feature has a direct equivalent in External ID and should transfer with reasonable, mostly configuration effort.
Custom Development Required, the feature exists conceptually but needs new engineering work to reproduce, most often as a custom authentication extension (rung 8), because the old orchestration step mechanism it depended on doesn't exist in the new model.
Not Currently Supported, the feature isn't available in External ID today, but nothing in the documentation says it never will be; this is a present tense gap, not a permanent one.
Architecture Incompatible, the feature depends on something structurally foreign to the external tenant model itself (the IEF orchestration step model, for instance), not just a missing config option. This is the strongest of the four verdicts and usually means the feature has to be redesigned around External ID's actual primitives, not ported.

The critical interpretive move: these verdicts are a scoping instrument, not a go/no go gate. It is tempting to read "Architecture Incompatible" on a feature as "External ID can't do what we need, stop the migration." That's the wrong read. The four verdicts are answering a narrower, more useful question: for this specific piece of policy logic, how much work and what kind of work does moving it cost? "Available" answers scope with "configuration effort." "Custom Development Required" answers scope with "an engineering project, likely a custom authentication extension." "Not Currently Supported" answers scope with "wait, work around it, or don't migrate this flow yet." "Architecture Incompatible" answers scope with "redesign this piece from first principles in the new model, it will not port." Every one of those is a scope statement about a piece of the estate, not a verdict about the whole migration. A tenant with one Architecture Incompatible feature among fifty flows is a very different situation from a tenant whose core sign in flow is entirely built on it, but in both cases, the right next step is the same: turn the verdict into a backlog item and estimate it, not treat it as an automatic stop sign.

Here is the shape of that whole migration lifecycle, from first assessment through the eventual B2C decommission, including the branch where the honest answer is to stay on B2C:

Coexistence, not a flag day.

Once the scope is known, the migration itself should not be designed as a single cutover event, "we flip a switch on a Tuesday night and everyone is on External ID by Wednesday morning." That's the equivalent of cutting all the power to rewire the whole house at once: it maximizes blast radius and gives you no way back if something's wrong that the analyzer (which only reads policy, not runtime behavior) didn't catch.

The safer shape is coexistence with two live authorities, run for a bounded but real window:
Both the B2C tenant and the External ID external tenant are live, issuing tokens, and accepting sign ins simultaneously, for some period of time.
Traffic, whole flows, whole client applications, or whole cohorts of users, moves from the B2C authority to the external tenant authority incrementally, not all at once. A common shape is flow by flow: migrate the lowest risk sign in flow first, verify it in production against real traffic, then move the next one.
Each moved piece needs a rollback path back to the B2C authority for a defined window, in case something the analyzer's read only policy scan couldn't see (a runtime edge case, a claims mapping subtlety, a downstream API's assumption about token shape) surfaces only under real traffic.
Only once every flow has been moved and verified, and the rollback window for the last one has closed, does the B2C tenant actually get decommissioned, and that decommissioning is a separate, later decision from "the migration is functionally complete."

This is more operational overhead than a flag day, and it's supposed to be. The point of running two authorities at once is that a mistake in the new one has a working fallback, instead of an outage.

That topology, drawn as traffic flow rather than as a timeline, looks like this, two authorities live at once, with the client routing layer as the only thing that knows which flows have moved:

And the analyzer's four verdicts feed a decision the same way every time, into a sized backlog item, never straight into a stop/go call:

The workflow (copy this).

Step 1, Determine which decision you're actually making. Is there an existing B2C tenant with real production traffic, or is this genuinely greenfield? This changes everything downstream, don't run a migration scoping process on a greenfield decision, and don't run a platform comparison process on an estate that already has committed infrastructure and users.

Step 2 (greenfield), Score the four criteria against your org's actual facts. For each of Microsoft stack gravity, the extensibility ceiling, the Conditional Access subset, and MAU economics, write down what's actually true for this org, not a generic assumption. Then check the five item gap list (QR auth, WS Federation, SAML artifact binding, inbound SAML encryption, CAPTCHA on sign in) against hard requirements. Any hit there is a documented blocker today, not a maybe.

Step 3 (existing estate), Get the right role and run the analyzer. Confirm B2C IEF Policy Administrator or Global Administrator access, go to Identity Experience Framework becomes Migration Policy Analyzer inside the B2C tenant, and run it. Remember it only sees custom policies, separately inventory any user flow based flows, since the analyzer will skip them (correctly, they map directly).

Step 4, Convert every verdict into a backlog item, not a scorecard. For each feature the analyzer flags, write down: which verdict, what the concrete engineering task is (nothing for Available beyond configuration; a scoped extension build project for Custom Development Required; a wait or workaround decision for Not Currently Supported; a from scratch redesign for Architecture Incompatible), and a rough size. This turns the analyzer's report into something a team can actually plan against.

Step 5, Decide, with the backlog in hand, whether migration is worth it right now. This is the actual go/no go moment, and it happens after Step 4, using the sized backlog as input, not at Step 3 by eyeballing the verdict colors. A tenant that comes back mostly Available is cheap to move. A tenant with its core sign in flow marked Architecture Incompatible might be a multi quarter project, or might be a reason to defer migration and keep operating on B2C, which remains supported.

Step 6, If proceeding, design the coexistence topology before writing any migration code. Decide which flows move first (lowest risk, easiest to verify, ideally lowest traffic), what the rollback trigger and window look like per flow, and how you'll route users to the correct authority during the transition (client side routing logic, a feature flag, a proxy, the mechanism is org specific and not something this guide asserts a specific tool for).

Step 7, Migrate flow by flow, verify each in production, then decommission last. Move one flow, watch it under real traffic for the agreed window, only then move the next. Don't decommission the B2C tenant until every flow has been moved and its rollback window has closed.

Step 8, Write down, in the same document, what you don't know. Every claim in this decision should be traceable to a source. Where the source is silent, say so explicitly rather than filling the gap with a plausible sounding assumption. See the honesty section below for the specific list of things not to assert.

Produce the artifact.

A platform and migration decision memo, the artifact that makes the call defensible, in the same spirit as the architecture dossier at the end of the backend architecture tradeoffs ladder, but scoped to this specific decision.

Fill every row with a real finding, not a placeholder. A memo with blank rows is not a decision, it's a template someone was supposed to fill in later and didn't.

Pitfalls.

Pitfall 1: Reading an analyzer verdict as a go/no go answer. "It said Architecture Incompatible, so migration is off the table" skips the actual work of finding out how big and how central that one piece is. Fix: always convert verdicts to a sized backlog (Step 4) before deciding anything.

Pitfall 2: Assuming the analyzer saw your whole estate. It only reads custom policies; user flows are silently excluded (correctly, per its own logic) but that means a B2C estate that's mostly user flow based will get a nearly empty analyzer report that looks reassuring but tells you almost nothing. Fix: separately inventory user flow based flows and manually confirm they map the way the documentation says they do.

Pitfall 3: Running the analyzer without the right role and concluding the tool doesn't exist or doesn't work. It requires B2C IEF Policy Administrator or Global Administrator specifically. Fix: confirm role assignment before troubleshooting the tool itself.

Pitfall 4: Designing a flag day cutover. Moving every flow and every user in one event maximizes the blast radius of anything the read only, policy only analyzer couldn't see, runtime edge cases, claims subtleties, downstream API assumptions. Fix: coexistence with two live authorities, flow by flow migration, and a real rollback window per flow (Steps 6 7).

Pitfall 5: Treating passkeys as a gap because they're near the gap list. The five documented no equivalent yet items are QR code auth, WS Federation, SAML artifact binding, inbound SAML encryption, and CAPTCHA on sign in. Passkeys/FIDO2 are supported for sign in and MFA in external tenants and do not belong on that list. Fix: check the actual named list, not a fuzzy memory of "auth stuff that might be missing."

Pitfall 6: Inventing a forced migration deadline to create urgency. No first party source states that existing B2C tenants must migrate by any date. B2C is supported until at least May 2030, and that's a floor, not an end date. Fix: if you need urgency for a decision memo, base it on real business drivers (a specific unsupported feature that's blocking a current requirement, real operational pain with the current tenant), not a fabricated compliance clock.

Pitfall 7: Filling in uncertain facts with plausible sounding specifics. The exact iss claim format, exact SDK patch versions, whether Enterprise Applications/SSO are GA or preview in external tenants, the free MAU allowance, and group/app role parity are all things the grounding for this guide explicitly could not confirm. A decision memo that states any of these as fact is less trustworthy than one that says "unconfirmed, verify against current docs before depending on this." Fix: keep an explicit "what we don't know" section (Step 8) and populate it honestly rather than leaving it blank out of a desire to look complete.

Terms used.
Migration Policy Analyzer: A read only, free tool inside the Azure AD B2C tenant admin surface (Identity Experience Framework becomes Migration Policy Analyzer) that inspects a tenant's custom policies (not user flows) and classifies each detected feature into one of four verdicts. Runs single tenant per run, English only, and requires B2C IEF Policy Administrator or Global Administrator.
Verdict (analyzer): One of four classifications the Migration Policy Analyzer assigns per detected feature, Available, Custom Development Required, Not Currently Supported, or Architecture Incompatible. A scope statement about that one feature, not a judgment on the whole migration.
Coexistence: Running the B2C tenant and the External ID external tenant as two simultaneously live authentication authorities during a migration, so that traffic can move incrementally and a rollback path exists at every step.
Flag day: A cutover strategy where an entire system switches from an old authority to a new one at a single point in time, with no coexistence period. Contrasted throughout this lesson with the recommended flow by flow coexistence approach.
Rollback window: The bounded period after a given flow is moved to the new authority during which it can still be reverted to the old authority if a problem surfaces under real traffic that the (policy only, read only) analyzer could not have detected.
Gap list (no equivalent yet): The specific, documented set of features with no current External ID equivalent, QR code authentication, WS Federation, SAML artifact binding, inbound SAML encryption, and CAPTCHA on sign in. Passkeys are explicitly not on this list.
Floor date: A stated minimum support commitment ("at least May 2030" for B2C) that is not itself an end date or deadline. Distinguished from a forced migration deadline, which no first party source currently states for B2C.

Going deeper.

Everything asserted in this lesson traces back to the grounding sources cited across this guide, the External ID feature comparison page, the Azure AD B2C FAQ, the service limits reference, and the Migration Policy Analyzer how to page, all fetched from Microsoft Learn. Because Microsoft actively develops both products, the concrete facts in the "gap list" and the analyzer's four verdict scheme are exactly the kind of thing that changes on a timescale of months, not years, re check the current documentation before treating anything numeric or list shaped in this lesson (the five gap list items, the extension limits from rung 8, the Conditional Access subset from rung 7) as still accurate at the time you're using it.

The honest uncertainty discipline this lesson closes on, stating known dates plainly, refusing to invent unconfirmed ones, and marking exactly where a first party source goes quiet, is not specific to identity platforms. It's the same discipline the backend architecture tradeoffs ladder ends on with its accepted risks register: a defensible technical decision names what it knows, names what it doesn't, and never lets the two blur together to look more certain than the sources support.

This is the end of this ladder. Rungs 1 through 9 built the vocabulary and the mechanics, tenant types, user flows, MSAL wiring, token validation, claims, identity providers and Conditional Access, extensibility, and scale. This rung is where all of it gets used to make one real, defensible call, and to know exactly where that call's evidence runs out.


Part 15. Debug.

Entra External ID: Debugging at Staff Level.
Failure taxonomy for external tenants, the first 15 minutes triage sequence, how to bisect the ciamlogin/extension/token chain, the genuinely hard bugs (issuer confusion, extension timeout cascades, HSC surprises, MAU billing shocks), the false trails ported over from B2C that no longer apply, and when to stop debugging and stabilize the tenant.

External tenant debugging has a specific flavor that trips up engineers who learned auth on Azure AD B2C or on a hand rolled OIDC stack: a large share of the surface is configuration you clicked through in a portal, not code you wrote and can grep. When something breaks, there is often no stack trace pointing at the fault, there's a user flow, an app registration, a Conditional Access policy, and a custom authentication extension, and the failure lives in how those four things disagree with each other. Your job is less "find the bug" and more "find which configured surface stopped matching what the client, the token validator, or the extension endpoint assumed was true." That reframing is the single most useful thing to bring into an incident: you are hunting a mismatch between configured surfaces, not a defect in a function body.

How this layer fails.

Naming the failure modes precisely is most of the work, because each one sends you to a completely different place.
The authority mismatch. The client or the API token validator is still pointed at login.microsoftonline.com (workforce endpoint) instead of (L02, L05). Symptoms range from "sign in never redirects to the right place" to "signature key was not found" on the API side, because the validator fetched the wrong discovery document and cached the wrong JWKS.
The grant that isn't supported. Code that assumes ROPC (resource owner password credentials) will work, or a multi tenant app registration, silently fails in an external tenant because neither is available there (L02, L04). The failure often looks like a generic "unauthorized client" or "invalid request" with no obvious cause until you check the grant support matrix.
The extension that times out or throttles. A custom authentication extension (L08) exceeds its response budget, or the tenant crosses the combined request rate ceiling across all extensions, and sign up/sign in starts failing intermittently for a subset of users, the ones whose request happened to land during the throttled or timed out window.
The attribute that never made it into the token. A directory extension attribute was defined but never added to the sign up user flow (L06), or it was added to the flow but never added to the app's claims configuration, so the API reads a claim that simply isn't there. This is not a validation failure, it's a silent null, so it surfaces downstream as a business logic bug, not an auth error.
The Conditional Access policy nobody remembered. A grant control (require MFA, require password reset) or session control (sign in frequency) fires and produces a challenge the client doesn't handle, and it reads as "login broken" when it's actually "login working exactly as configured" (L07).
The federation that behaves differently than B2C's did. A generic OIDC/SAML federated IdP configured the way its B2C custom policy equivalent worked, but external tenants have no Identity Experience Framework (L03), there's no orchestration step to lean on for a claims transform the old system did implicitly, and the federated claim just doesn't map the way it used to.
The HSC mode query that used to work. A directory query using filter, sort, count, search, or transitive membership (or a delta query, or SCIM outbound provisioning) that worked fine at small scale suddenly fails once the tenant is running in HSC (high scale/capacity) mode, those capabilities are unsupported in HSC mode regardless of directory size (L09).
The native auth session that isn't shared. An app relying on native authentication's in app UI expects SSO into another app the way a browser redirect flow would provide it, but native auth's SSO story only covers embedded web views, not cross app SSO through the system browser (L08). The "bug report" is really a documented architectural boundary.
The MAU bill that jumped. Nothing in the app changed, but the invoice did, because external tenants bill MAU for all users regardless of role, unlike workforce tenants which only bill guests (L09). This isn't a defect, but it lands on an engineer's desk looking like one.

The triage sequence, the first 15 minutes.

The order matters because each step is cheap and rules out a whole branch of the taxonomy before you touch anything expensive.
Get the exact symptom, not the user's summary. "Sign in is broken" spans nearly every item in the taxonomy above. Pin down: rejected outright, or logged out later? A challenge/loop, or a hard error? One user, a subset, or everyone? One environment or all? This single distinction routes everything that follows.
Everyone at once, no deploy, or one user? A sudden everyone fails at once pattern with nothing shipped points outward: a key rotation the validator's cache missed, an extension outage, a Conditional Access policy change, or the tenant crossing a rate limit (L09). A single affected user points inward: that user's attributes, that user's app registration state, that user's flow assignment.
New, or newly noticed? "Started at a specific timestamp with no deploy" is often a time triggered failure, a rate threshold, an expiring credential, a policy schedule. "Started when we shipped" is a code or configuration change. Keep these investigations separate; conflating them wastes time chasing the wrong clock.
Read the discovery document the validator is actually using, the cheap, high information check. Fetch yourself and compare its issuer and jwks uri against what the API's validator is configured to trust (L05). A validator still pointed at login.microsoftonline.com, or one with a stale cached JWKS, announces itself right here, before you've read a line of your own code.
Isolate client side from server side. Replay the failing exchange directly against the token endpoint (no browser, no auto redirects) if the grant allows it. If it fails identically outside the browser, the fault is in validation or in tenant/extension configuration, keep going down. If it only fails in a real browser, the fault lives in the client wiring: MSAL configuration, redirect URI registration, or a Conditional Access challenge the client isn't handling (L04, L07).

Only after these five do you start reading extension code or claims mapping configuration line by line. Steps 1, 3 cost seconds and eliminate most of the taxonomy; steps 4, 5 localize what's left to either token validation and tenant configuration or client wiring, two different investigations with almost no overlap.

Localizing the fault, cutting the search space in half.

External tenant flows are chains of configured surfaces, and each link bisects cleanly if you know where the links are.
Bisect the authorization chain. App registration becomes user flow becomes (optional) custom authentication extension calls becomes token issuance becomes API validation. At each hop, ask "did this stage receive what it expected, and did it hand off what the next stage expects?" A sign up that silently drops a custom attribute is a break specifically between "user flow collected it" and "claims configuration exposed it" (L06), not a general "attributes are broken" problem.
Bisect shared infrastructure vs per principal. This is the same everyone vs one user question from triage step 2, but as a search strategy: never investigate a tenant wide theory and a single user theory in the same pass. If it's one user, look at that user's object, their assigned flow, their app's registration, not the JWKS or the extension's health.
Bisect the extension boundary. If a custom authentication extension is in the picture (L08), the question is not "is the extension broken" but "did it respond within budget, and did it respond with a payload the pipeline accepted." The documented limits, a hard timeout, a capped retry count, a combined per tenant request rate ceiling, mean an extension can be correct and still cause failures purely by being slow or by sharing its rate budget with other extensions on the same tenant. Check timing and throttling before you check logic.
Bisect by environment or tenant. Works in one external tenant, fails in another, diff the small, well known surface that actually varies: the app registration's redirect URIs, the user flow assignment, the Conditional Access policies attached, and (increasingly relevant at scale) whether one tenant is running in standard mode and the other in HSC mode (L09). That last one is easy to miss because it isn't visible from the app's code at all.
Bisect the claim, not the token. "The token is wrong" is not a diagnosis. Decode it and ask which specific claim is missing, wrong, or unexpected, a missing custom attribute, a group claim that's only an object ID when the caller expected a name (L06), an aud that doesn't match the API. Each specific claim failure has a distinct, separate root cause.

The hard bugs.

Issuer/authority drift (the outage that looks like everyone got logged out at once). A validator configured against the wrong host, login.microsoftonline.com instead of the tenant's ciamlogin.com discovery document, either never worked (caught immediately) or worked until something about the cached metadata went stale, and then fails for every caller simultaneously with no deploy on your side. How you corner it: don't trust a hardcoded issuer string anywhere in the codebase, the exact literal form of the iss claim varies enough between sources that hardcoding it is itself a bug waiting to happen. Fetch the discovery document live, compare issuer and jwks uri against what the validator is actually configured with, and treat any mismatch as the finding, full stop.

Extension timeout cascades (the sign up funnel that degrades under load, not under a change). A custom authentication extension that's normally fast starts approaching its response time budget under peak traffic; requests near the edge start timing out, and because the combined request budget is shared across all extensions in the tenant, a slow extension can also start starving other, unrelated extensions of their share of throughput. The result looks like random, load correlated sign up failures with no code change and no obvious single cause. How you corner it: correlate failure rate against traffic volume, not against deploys. If failures rise with load and fall with load, look at extension response time percentiles against the documented timeout and retry limits (L08) before looking anywhere else, this is capacity behavior, not logic.

HSC mode capability loss (the query that "used to work"). A directory query using filtering, sorting, counting, search, or transitive membership resolution, or delta queries, or SCIM outbound provisioning, worked in development and then stops working once the tenant is running in high scale/capacity mode, independent of how many objects the directory actually holds (L09). This is disorienting because nothing about the query changed and the failure isn't dose dependent on data size the way most scale problems are. How you corner it: the first question for any "this Graph query used to work and now returns an error/empty result" report should be "is this tenant in HSC mode," checked directly rather than inferred from symptoms, the capability gap is binary, not gradual.

Group claim shape mismatch (the authorization check that silently passes the wrong thing). Code that expects a group name or sAMAccountName style claim, because that's what a workforce tenant or an on prem adjacent system would provide, instead receives only a group object ID in an external tenant (L06). This rarely throws, it just fails an equality or a lookup silently, so a user is authorized against the wrong bucket or denied access that should have been granted, with no error anywhere in the chain. How you corner it: when an authorization decision looks wrong but the token itself validates cleanly, decode the group claim specifically and check its shape, not just its presence, a GUID where a name was expected is easy to miss by eye if you're skimming.

MAU billing surprises (the incident that isn't in any log). Because external tenants bill monthly active users across all users regardless of role, unlike workforce tenants, which only bill B2B guests, a spike in unique sign ins (a marketing push, a bot driven credential stuffing attempt that still completes MFA, a test suite hitting the tenant with unique accounts) shows up on an invoice weeks later with no corresponding entry in any error log, because nothing failed. How you corner it: this isn't a debugging problem in the traditional sense, there's no stack trace, so the trigger is a billing anomaly, and the investigation is retracing unique user volume over the billing period against known traffic sources (including automated test runs that mint new customer accounts on every run, a common self inflicted cause).

False trails.
"It's a B2C custom policy problem, let me find the orchestration step." External tenants have no Identity Experience Framework, no TrustFrameworkBase.xml, no XML orchestration steps (L03). If a teammate with B2C background starts reasoning about "which orchestration step" is misbehaving, redirect them immediately, the debugging model is user flow plus extension, not custom policy, and time spent looking for IEF constructs in an external tenant is time spent looking for something that structurally cannot exist there.
"Add the social login the way we did in B2C." B2C's social identity provider list is long, Amazon, GitHub, LinkedIn, and others with dedicated connectors. External tenants don't carry that list forward (L07); a report that "the GitHub login button doesn't work" in an external tenant is not a bug to fix, it's a feature gap to route around with generic OIDC/SAML federation.
"The token decodes fine, so it must be a downstream bug." Decoding a JWT reads the claims without checking the signature. A token that decodes to something sensible can still fail signature verification, audience checks, or issuer checks, "the payload looks right" tells you nothing about whether the API should trust it (L05). Chasing "why does the API reject a token that looks fine" without first confirming it passed validation is chasing the wrong layer.
"It's throttling, just add a retry." A blanket retry against a custom authentication extension or the tenant's request rate ceiling can make things worse, not better, because the combined per tenant budget (L08) is shared, an aggressive retry policy from one caller can push the whole tenant over the ceiling and start throttling everyone else. Confirm which limit was actually hit before reaching for retries as the fix.
"Just widen the Conditional Access exclusion to make the error go away." A grant control firing (require MFA, require password reset) that looks like a bug is very often the policy doing exactly what it was configured to do (L07). Loosening a Conditional Access policy to suppress an error removes the control that was working as intended; confirm the policy's actual intent before treating its enforcement as the defect.
"It must be a forced migration deadline we missed." No first party source states a forced migration deadline for existing Azure AD B2C tenants, and B2C support is stated to run at least through May 2030. If an incident review starts from "we're being forced off B2C by date X," that premise itself needs correcting before the investigation proceeds, chasing a deadline that isn't documented anywhere wastes the meeting.

When to stop debugging.

External tenant incidents share the property that the mitigation is frequently simpler and safer than the fix, because so much of the failure surface is configuration and cached state rather than code:
It's an all users, no deploy outage. This is the strongest signal to stabilize immediately: refetch the JWKS if the discovery document has genuinely rotated, or roll back the most recent configuration or code change touching the validator, extension, or app registration. Restoring sign in comes first; root causing the exact trigger comes after.
An extension is timing out or throttling under load. The safe stabilization is to disable or bypass the specific extension (accepting the reduced functionality it provided) rather than tuning timeouts under pressure, a rushed timeout increase can convert a partial outage into a slower, still broken one. Restore the sign up/sign in path first; tune the extension's performance separately, off the incident clock.
A Conditional Access policy is blocking legitimate users and it's clearly a policy authoring mistake, not a real risk signal. Adjust the policy narrowly and immediately rather than debugging the "why" at length, a live access denial affecting real users is a business emergency, not a puzzle to savor.
You suspect a credential stuffing or bot campaign completing MFA and inflating MAU/traffic. Here "stabilize" means containment: tighten the authentication methods available, add or lower a rate limiting front door if you have one, and flag the accounts for review, not immediately deleting the accounts, which destroys the evidence trail.

Capture state before you rotate, roll back, or widen a policy. Snapshot the current discovery document and JWKS, the exact Conditional Access policy configuration you're about to loosen, the extension's recent response time and error data, and the affected user/tenant scope with timestamps, before you touch any of it. Because so many of these fixes are cache refreshes or config reverts, the evidence that explains why the incident happened is often the first thing destroyed by the fix itself. Stabilize the tenant fast; capture the state that caused the problem before you erase it.

See also.
Tools, the instruments this playbook reaches for at each step
Concepts ladder (the route up), the terminology and rungs every failure mode here builds on
Dictionary, every term used above, defined plainly
Web Auth, the protocol level auth debugging playbook this one specializes for Entra External ID
PKI & Certificate Management, the certificate/TLS layer underneath the ciamlogin authority
Incident Response, the mitigate first, preserve evidence discipline generalized beyond auth


Part 16. Tools.

The Instrument Panel: Tools for Building on Entra External ID.
A working CIAM build touches roughly eight distinct surfaces, an admin console, a policy free flow builder, a client SDK, a server side validator, an extensibility hook, a mobile native SDK, a legacy migration scanner, and a logging pane. This is the toolbox laid out on the bench: what each tool is actually for, the one thing it's great at, and the thing it will quietly fail to do if you don't know to check.

Toolbox at a glance.

The core tools, one at a time.

The Entra admin center, the workbench itself.

What it is. The single web console where the external tenant gets created, user flows get built, apps get registered, and Conditional Access gets configured. Everything else in this list is either accessed through it or configured by it.

The power move. It is the one place you can see the whole tenant at once, every app registration, every user flow, every policy, which makes it the right first stop whenever something behaves unexpectedly. If a client's token has the wrong claims, or sign up is rejecting valid users, the admin center is where you go to check what's actually configured rather than what you assume is configured.

Its blind spot. It's a UI for a system with hard numeric ceilings that the UI itself won't warn you about until you hit them, 100 custom attributes per user, 1000 scopes per app, 100 redirect URIs per app, exactly one sign out URL per app, 300,000 objects per tenant by default. None of these show up as a progress bar. You find out by hitting the wall. Treat the service limits numbers as a design input from day one, not a thing to look up when something breaks.

User flows, the flow builder.

What it is. A configuration driven way to define sign up and sign in without writing orchestration code. You pick identity providers, pick which attributes to collect, and the flow enforces the sequence.

The power move. For the overwhelming majority of consumer facing sign up/sign in needs, email+password, email OTP, a federated social login, collecting a few custom attributes, a terms of use checkbox, a user flow is the entire solution. No code, no policy XML, no deployment pipeline. Someone who has never touched the Identity Experience Framework can stand up a working sign in experience in an afternoon.

Its blind spot. User flows are the direct architectural replacement for B2C's user flows, they are not a re implementation of B2C's custom policies. If your mental model of "flexible identity flow" was built on years of XML orchestration steps, claims transformations, and technical profiles, that entire toolkit is gone in external tenants. There is no TrustFrameworkBase.xml equivalent. What replaces missing flexibility is the narrower custom authentication extensions hook system, a set of specific event listeners, not a general purpose DSL. Anyone migrating from B2C who assumes "surely there's an equivalent knob somewhere" for a complex custom policy will spend real time hunting for something that isn't there.

App registration, the credential and contract.

What it is. The object that gives a client application its identity: a client ID, allowed redirect URIs, platform type (web, SPA, public client, or native auth enabled), and a constrained set of API permissions.

The power move. It is also where the account type constraint gets enforced for you: external tenant app registrations can only be "single tenant." That's not a checkbox you might get wrong, it's the only option, which removes an entire category of misconfiguration that exists in workforce tenants (accidentally leaving an app multi tenant or open to personal Microsoft accounts).

Its blind spot. API permissions are locked down to Microsoft Graph's offline access, openid, User.Read, plus your own declared "My APIs" scopes, and only an admin can consent on the tenant's behalf. If your instinct, carried over from workforce tenant habits, is to add arbitrary Graph scopes to a customer facing app registration, that instinct doesn't transfer here; the whole surface is deliberately narrow because these are customer identities, not employee identities with broad organizational access needs.

MSAL (browser redirect), the client side handshake.

What it is. The client library family that implements the OAuth2 authorization code with PKCE flow against the authority.

The power move. It handles the entire redirect and token exchange dance for you, including PKCE, and it is the flow with the broadest grant support in external tenants: authorization code, authorization code + PKCE, device code, on behalf of, implicit, client credentials (v2.0 apps only). If you're not sure which client auth approach to reach for, browser redirect MSAL is the default, not the exception.

Its blind spot. Two things trip people up. First, ROPC (resource owner password credentials, the pattern where your own app collects a username and password and exchanges them directly for a token) is not supported in external tenants at all; docs point you at native authentication instead. Second, the authority host is easy to get wrong by muscle memory: it's, not login.microsoftonline.com (workforce) and not (B2C). Point MSAL at the wrong host and you get authentication failures that look like a client config bug when they're actually an authority string bug. Docs also warn to standardize on a single URL domain (the ciamlogin host or one custom domain, not a mix), splitting across domains breaks single sign on.

Custom authentication extensions, the escape hatch.

What it is. REST API webhooks the platform calls at specific moments: TokenIssuanceStart (right before a token is minted), OnAttributeCollectionStart and OnAttributeCollectionSubmit (around the sign up attribute collection step), and OnOtpSend (around one time passcode delivery). Your own API responds with data that gets folded back into the flow.

The power move. This is how you inject real business logic into an otherwise declarative flow, look up a value in your own system and stamp it into a claim, reject a sign up based on a rule the built in flow can't express, customize how an OTP gets delivered. It's genuinely powerful for the narrow set of moments it exposes.

Its blind spot. It's a set of hooks, not a general orchestration engine, and it runs under real constraints that will bite a design that doesn't account for them up front: a 2,000 millisecond timeout, a maximum of one retry, and a combined budget of 50 requests per second across every extension in the tenant. That last number matters especially, it's not 50 requests/sec per extension, it's a shared tenant wide ceiling. A design that assumes each extension gets its own throughput budget will start failing silently under load. Also worth knowing precisely: only TokenIssuanceStart is available in workforce tenants at all; the other three are external tenant only, so an extension pattern that works in one tenant type may not port to the other.

Native authentication SDKs, the browser free path.

What it is. A separate SDK surface (Android/Kotlin, iOS/Swift, macOS/Swift, React/Next.js, Angular, plus a raw REST API) that lets a mobile or SPA client render its own sign in screens and talk to the identity platform directly, with no browser redirect at all.

The power move. For a consumer mobile app where a browser hop breaks the illusion of a native experience, this is the tool that removes it entirely, the sign in form is your own UI, styled however you want, with no context switch to a system browser.

Its blind spot. The tradeoff is explicit and easy to miss until it matters: native authentication supports single sign on into embedded web views within the same app (by injecting the access token into the request header yourself), but it does not support cross app SSO through the system browser. If a product's roadmap includes "sign in once, stay signed in across our other apps," native authentication quietly forecloses that unless you also keep a browser redirect path available. It's also a registration time commitment, not a runtime toggle, the app registration needs public client flows allowed, "Enable native authentication" turned on, and declared challenge types, or the SDK simply won't work.

Migration Policy Analyzer, the honesty check.

What it is. A free, read only tool that runs inside an existing Azure AD B2C tenant (under Identity Experience Framework) and reads your custom policies, classifying each detected feature as Available, Custom Development Required, Not Currently Supported, or Architecture Incompatible in external tenants.

The power move. It replaces guesswork with an inventory. Before committing engineering time to a B2C to External ID migration, this tool tells you, feature by feature, which parts of your existing setup have a straightforward home in the new model and which parts will need to be rebuilt from scratch or simply can't come along. That's the difference between a scoped migration plan and an open ended one.

Its blind spot. It only analyzes XML custom policies, built in user flows aren't scanned because they map over directly, so a B2C tenant that never touched custom policies gets nothing useful from this tool (there's nothing to analyze). It's also single tenant per run and English only, and it requires B2C IEF Policy Administrator or Global Administrator rights to run at all, so it's a planning phase tool for the tenant owner, not something a downstream engineer can casually kick off.

Token validator + OIDC discovery, the API's front door.

What it is. Whatever server side JWT validation logic your API runs, configured to pull its signing keys and issuer from the external tenant's OIDC discovery document at, with keys served from a matching JWKS endpoint.

The power move. Point the validator's metadata/authority setting at the ciamlogin discovery document and let it read issuer and jwks uri from there dynamically, rather than hardcoding either value. That single habit sidesteps the most common external tenant integration bug.

Its blind spot. That bug, spelled out: a validator left pointed at login.microsoftonline.com, the workforce tenant host, often still there from a copy pasted config template, will fail with errors like "signature key was not found" or a missing kid, because it's fetching the wrong tenant's keys entirely. The fix is almost always "point the authority at the right host," but the error message doesn't say that; it just looks like a broken signature. Separately: never point this same validation logic at a Microsoft Graph token. Graph tokens aren't yours to validate or introspect, only validate tokens minted for your own registered API.

Choosing under pressure.

The single most expensive mistake under pressure is treating this like B2C with a new hostname. If a requirement seems to demand XML style orchestration, don't go looking for where Microsoft hid the equivalent knob, it isn't hidden, it's gone. The two real levers are user flows (declarative, most cases) and custom authentication extensions (narrow, code backed hooks at four specific moments). If neither covers the requirement, the requirement needs to change, not the search.

The second most expensive mistake is picking native authentication for its polish and only discovering the cross app SSO gap after the product roadmap already promised seamless sign in across a family of apps. Decide the SSO requirement before picking the client SDK, not after.

The setup that pays rent.

A few small habits, established once, keep paying off for the life of the build:

Point every server side validator at the discovery document, never at a hardcoded issuer string. Configure the metadata/authority URL and let the library resolve issuer and jwks uri dynamically. This survives tenant reconfiguration and sidesteps the exact host confusion bug (ciamlogin.com vs. login.microsoftonline.com) that produces the most common "signature key was not found" support ticket.

Decide your SSO requirement before you pick a client SDK, and write it down. "Does this product need sign in to carry across multiple apps via the system browser?" is a yes/no question with a real architectural consequence: yes means browser redirect MSAL somewhere in the stack; no means native authentication is safely on the table. Answering it after the SDK is chosen means re litigating a decision that's already shipped.

If there's an existing B2C tenant anywhere in the picture, run the Migration Policy Analyzer before you scope anything. It costs nothing, it's read only, and it turns "how much work is this migration" from a guess into a feature by feature list. Skipping it means the first real estimate happens after someone has already started porting policies by hand and hit a wall.

Treat the numeric limits as design constraints, not trivia. The 50 requests/sec tenant wide cap on custom authentication extensions, the 2,000 ms extension timeout, the 100 custom attribute and 250 character per attribute ceilings, the exactly one sign out URL per app rule, none of these are edge cases you'll discover gracefully. Read the service limits reference once, during design, and keep it in view while sketching the extension architecture and the attribute schema.

Export logs somewhere durable early, don't wait until you need history that's already gone. The in portal retention window is seven days, and the older "User Insights" reporting feature is retiring August 31, 2026. If there's any chance of needing sign in or sign up history older than a week, for debugging, for compliance, for a post incident review, wire up log export (Azure Monitor for external tenants) before the day you need it, not after.

Terms used.
User flow, a configuration driven sign up/sign in experience built through the admin UI, with no custom orchestration code.
Custom authentication extension, a REST API webhook the platform calls at a fixed event point (TokenIssuanceStart, OnAttributeCollectionStart, OnAttributeCollectionSubmit, OnOtpSend) so your own service can inject logic or data into the flow.
Native authentication, an SDK model that lets a mobile or SPA client render its own sign in UI and talk to the identity platform directly, without a browser redirect.
PKCE, Proof Key for Code Exchange, an OAuth2 extension that protects the authorization code flow on clients that can't safely hold a secret (mobile apps, SPAs); mechanics live in the companion web auth guide, not here.
ROPC, Resource Owner Password Credentials, an OAuth2 grant where the client collects a username/password directly and exchanges them for a token; not supported in external tenants.
OIDC discovery document, the well known JSON metadata endpoint that publishes an identity provider's issuer, jwks uri, and other configuration, so clients and validators don't have to hardcode them.
JWKS, JSON Web Key Set, the published set of public signing keys a token validator uses to verify a JWT's signature.
Migration Policy Analyzer, a read only tool inside an Azure AD B2C tenant that classifies each custom policy feature's portability to external tenants.

Going deeper.
L02 The External Tenant and the App Registration, how the tenant and its app registrations actually get built, in order.
L04 Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix, the full grant support matrix and PKCE mechanics behind the browser redirect MSAL entry above.
L05 Tokens and API Side Validation, the discovery document and JWKS wiring in full, including the exact failure modes when it's misconfigured.
L08 Extensibility: Custom Authentication Extensions and Native Auth, the deep dive on the two escape hatch tools covered above, including the event listener contract and native auth's SSO tradeoff.
L10 Coexistence, Migration, and the Platform Call, where the Migration Policy Analyzer fits into an actual B2C to External ID decision.


Part 17. Dictionary.

Dictionary.
Every term you'll meet across this guide, defined plainly, alphabetical within groups.

Products and tenant types.

Microsoft Entra External ID, Microsoft's current customer identity and access management (CIAM) product name. Reached General Availability on May 15, 2024, and supersedes Azure AD B2C for new customers. It is an umbrella term covering two different tenant configurations (workforce and external), not a single toggle.

Workforce tenant, The traditional Entra tenant type used for employees and internal apps. It can also host external partners and guests through B2B collaboration, but it is not built for publishing consumer facing apps.

External tenant, A tenant configuration chosen at creation time, used exclusively for CIAM scenarios: publishing apps to consumers or business customers. This is where user flows, native authentication, and the ciamlogin.com endpoint live. "External ID" without qualification usually means this tenant type.

Azure AD B2C, Microsoft's prior generation CIAM product. Not retiring in March 2026 (a commonly repeated error). End of sale to new customers was May 1, 2025; only the Premium P2 tier (and with it ID Protection in B2C) was discontinued March 15, 2026, with P2 tenants auto switching to P1. Microsoft states it will continue supporting B2C "until at least May 2030." Existing customers are not being forced off a fixed date.

CIAM, Customer Identity and Access Management. The category of identity system built for consumer or business customer facing apps (sign up, sign in, self service, scale), as distinct from workforce identity built for employees.

B2B collaboration, The mechanism by which a workforce tenant invites external partner or guest users, using guest accounts rather than a separate customer facing tenant.

Trial tenant, A time/scale limited external tenant used for evaluation, with lower request rate and object count ceilings than a production tenant (see Scale section).

Coexistence period, The open ended stretch, per the B2C support timeline, during which Azure AD B2C and Entra External ID both remain viable, supported platforms, not a hard cutover window with a known end date.

Endpoints and domains.

ciamlogin.com, The authority host for external tenants, in the form. Docs specify apps in external tenants must always use this format rather than login.microsoftonline.com.

b2clogin.com, The authority host used by Azure AD B2C tenants. Not used by external tenants; the two products have separate endpoint families.

Custom URL domain, An optional feature letting an external tenant present its own domain instead of the default ciamlogin.com host. Confirmed to exist; cost, certificate management, and CDN/Front Door requirements are not verified here.

SSO session cookie, The cookie that carries single sign on state, set on the ciamlogin.com host (or the custom URL domain, if configured). Docs warn to use a single URL domain consistently, or SSO breaks because the cookie ends up scoped to the wrong host.

App registration and roles.

App registration, The directory object representing a client application in the tenant: its identifiers, redirect URIs, supported account types, and permissions.

Single tenant account type, The only supported account type setting for app registrations in an external tenant: "Accounts in this organizational directory only." Multi tenant and personal Microsoft account types are not offered.

Cloud Application Administrator, The only Entra role documented as usable for managing apps in external tenants.

User flows vs. the old B2C model.

User flow, A configuration driven (not code driven) definition of a sign up or sign in experience in an external tenant: which identity providers, which fields, which verification steps, assembled through settings rather than an orchestration script.

Identity Experience Framework (IEF), Azure AD B2C's XML based policy engine for defining custom authentication journeys. It does not exist in external tenants; this is the single biggest architectural break from B2C.

Custom policy (TrustFrameworkBase.xml), A B2C specific IEF artifact: a hand authored XML orchestration policy built on a base trust framework file, defining claims transformations and orchestration steps. There is no equivalent construct in external tenants.

Migration Policy Analyzer, A free, read only tool inside the Azure AD B2C tenant (Identity Experience Framework blade) that scans custom policies and classifies each detected feature as Available, Custom Development Required, Not Currently Supported, or Architecture Incompatible. It does not analyze user flows, since those map directly. Runs one tenant at a time, English only, and requires B2C IEF Policy Administrator or Global Administrator rights.

Architecture Incompatible, A Migration Policy Analyzer classification meaning the detected B2C feature has no path onto the external tenant model at all, not even with custom code.

Custom Development Required, A Migration Policy Analyzer classification meaning the detected feature can be rebuilt in an external tenant, but only via custom extension code, not native configuration.

Extensibility.

Custom authentication extension, The external tenant replacement for IEF: a REST API your app hosts that Entra calls at defined points in the auth journey (an "event"), which can inspect or modify the flow.

Event listener policy, The tenant side configuration object that wires a specific event (like TokenIssuanceStart) to a specific custom authentication extension endpoint.

TokenIssuanceStart, An extension event fired just before a token is issued, allowing claims to be added or modified. The only one of the four documented events also available in workforce tenants.

OnAttributeCollectionStart, An external tenant only extension event fired before the attribute collection page is shown during sign up, allowing the extension to pre populate or adjust the form.

OnAttributeCollectionSubmit, An external tenant only extension event fired when the user submits the attribute collection form, allowing validation or modification before the account is created.

OnOtpSend, An external tenant only extension event fired around one time passcode delivery, allowing custom handling of that step.

Native authentication, An external tenant only capability letting a mobile or SPA app build fully custom in app sign in UI, calling Entra APIs directly instead of redirecting to a browser. Not available in workforce tenants. Supported via MSAL for Android (Kotlin), iOS (Swift), macOS (Swift), React/Next.js, and Angular, plus a raw REST API.

Challenge types, A declared setting in the app registration/config for native authentication specifying which authentication methods (e.g., password, OTP) the app is prepared to handle. Native auth will not function correctly if challenge types aren't declared alongside enabling the feature.

Embedded web view SSO, The form of single sign on native authentication does support: injecting the access token into the Authorization header of requests made from an embedded web view inside the app. Distinct from and narrower than cross app SSO through the system browser, which native authentication does not support.

Protocols and grants.

MSAL.js v5.x, The current major version line of Microsoft's JavaScript auth library  as of this writing. Exact patch versions are not pinned here; MSAL.js v1 (msal) is legacy with its own migration guide.

Authorization code + PKCE, The OAuth 2.0 authorization code grant extended with Proof Key for Code Exchange, used to secure public clients (SPAs, mobile apps) that cannot hold a client secret. Supported in external tenants.

ROPC (resource owner password credentials), An OAuth grant where the app collects the user's username and password directly and exchanges them for a token. Not supported in external tenants; docs direct mobile apps toward native authentication instead. This is a real capability gap versus B2C, not an oversight to route around casually.

Device authorization grant, An OAuth flow for input constrained devices (e.g., a TV) where the user authenticates on a second device using a displayed code. Supported in external tenants.

On behalf of flow, An OAuth flow where a middle tier API exchanges a token it received from a client for a new token to call a downstream API, on behalf of the same user. Supported in external tenants.

Client credentials grant, An OAuth flow for app only (no user) access, using the app's own credentials. Supported in external tenants, but only for v2.0 applications.

Tokens.

ID token, A token (JWT) asserting who the user is, intended for the client application to read, not for calling APIs.

Access token, A token (JWT) the client presents to an API to prove it's authorized to call it on the user's (or app's) behalf.

Refresh token, A long lived credential used to obtain new access/ID tokens without the user re authenticating. B2C specific refresh token lifetime and rotation behavior is not confirmed to carry over to external tenants; don't assume parity.

Audience (aud), The token claim identifying which API or app the token was minted for. An API must verify this matches itself before trusting the token.

Scope, A string identifying a unit of permission being requested or granted (e.g., access to a particular API capability).

OIDC discovery document, The well known JSON metadata document  an OpenID Connect provider publishes, listing its endpoints, supported claims, and signing key location. For an external tenant it lives under the ciamlogin.com host.

jwks uri, The URL, found in the discovery document, where the provider publishes its current signing keys (as a JWKS) so token signatures can be verified.

kid (key ID), A header field on a signed token identifying which key (from the JWKS) was used to sign it. A validator pointed at the wrong discovery document typically fails here with a "signature key was not found" error.

issuer (iss), The token claim naming the authority that issued it. The exact literal format for external tenants is not settled in first party docs here (subdomain vs. tenant ID form, trailing slash); the safe engineering instruction is to read issuer from the discovery document rather than hardcode a string.

Claims and attributes.

Claims mapping, Configuring which underlying user or directory attributes get surfaced as which named claims in an issued token.

Claims transformation, Applying a transformation (formatting, combining, deriving) to a value before it appears as a claim.

Custom claims provider, A mechanism for sourcing a claim's value from an external system rather than the directory itself.

Attributes & Claims, The external tenant configuration surface (part of a user flow) where optional claims and custom attribute inclusion are set up.

Optional claims, Additional claims an app can request be included in its tokens beyond the default set, configured through Attributes & Claims in external tenants.

Group claim (object ID only), In external tenants, a token's group membership claim is limited to group object IDs; group names and sAMAccountName style values are not available, unlike some workforce scenarios.

Directory extension attribute, The underlying mechanism external tenants use to store custom, non default properties on a user object.

Custom user attribute, A directory extension attribute exposed and collected through a sign up user flow. Limits: 100 custom attributes per user, 250 character limit per attribute value.

revokeSignInSessions, An operation that invalidates a user's existing sign in sessions/refresh tokens, forcing re authentication. Works the same in external tenants as in workforce tenants.

Terms of use checkbox attribute, How ToU consent is implemented in external tenants: a required single select checkbox custom attribute on the sign up page. There is no separate ToU policy feature like B2C's.

Authentication methods, federation, and access control.

Email one time passcode (OTP), A code emailed to the user for sign in, sign up, password reset, or as an MFA factor. Confirmed for all of those uses in external tenants.

Passkey / FIDO2, A phishing resistant, device bound credential. Available in external tenants for sign in and MFA, but not for sign up.

Self service password reset (SSPR), User initiated password reset without help desk involvement. In external tenants, limited to email OTP or SMS as the verification method (workforce tenants allow choosing up to two methods from a broader set).

Federated identity provider, An external identity system a user can sign in with instead of a local password. Confirmed built in options for external tenants: Google, Facebook, Apple, Microsoft personal account (via OIDC), and Microsoft Entra ID federation. The much longer B2C social provider list (Amazon, GitHub, LinkedIn, X, WeChat, Weibo, etc.) does not carry over to external tenants as built in connectors.

Generic OIDC federation, Connecting an arbitrary OpenID Connect compliant provider as a federated identity source, used as the path for providers external tenants don't have a built in connector for.

SAML / WS Fed federation, Federating with a SAML or WS Federation identity provider. SAML/WS Fed federation is supported for sign in and sign up in external tenants, but SAML artifact binding and inbound SAML encryption specifically are documented as not yet available, and WS Federation as a full protocol has no external tenant equivalent yet.

Conditional Access, Policy based access control (require MFA, block access, etc.) based on signals like device or location. In external tenants it's a strict subset of the workforce version: assignment can only include all/exclude specific users or groups (no positive group targeting); conditions are limited to device platform and location (no sign in or user risk); grant controls are limited to block, require MFA, require password reset; session controls are limited to sign in frequency and persistent browser session; terms of use CA policies aren't available.

Persistent browser session, A Conditional Access session control governing whether the browser stays signed in across sessions. In external tenants this is also the only way to change the default "Stay signed in?" prompt behavior, there's no separate workforce style tenant toggle for it.

Sign in frequency, A Conditional Access session control setting how often a user must re authenticate, one of the two session controls available in external tenants.

Microsoft Entra ID Protection, Risk based sign in and user risk detection and remediation. Not available in external tenants at all (this is also why Conditional Access there has no risk based conditions).

Microsoft Entra ID Governance, Identity governance capabilities (access reviews, entitlement management, lifecycle workflows). Not available in external tenants.

Migration and comparison vocabulary.

Migration Policy Analyzer, see Extensibility/User flows section above.

Architecture Incompatible / Custom Development Required, see above.

Scale, cost, and operations.

Monthly active user (MAU) billing, The External ID/B2C pricing model, billed per unique active user per month. Workforce tenants bill MAU only for B2B guest users; external tenants bill MAU for all users regardless of role or type, a materially different cost shape.

HSC (high scale) mode, An external tenant deployment mode built for very large directories. It trades away capability: advanced Microsoft Graph directory queries (filter, sort, count, search, transitive membership), delta queries, and SCIM outbound provisioning are all unsupported in HSC mode regardless of directory size. Standard mode supports these up to 15 million directory objects.

Delta query, A Graph API pattern for retrieving only the objects that changed since a prior query, instead of a full re read. Unsupported in HSC mode.

SCIM outbound provisioning, Automatically provisioning/deprovisioning accounts in downstream systems using the SCIM protocol. Unsupported in HSC mode.

Service limits, The documented hard ceilings governing an external tenant's operation (see next several entries).

Tokens per second budget, The effective token issuance rate an external tenant can sustain, computed as, where sign up consumes 6 request units, sign in 4, password reset 4, and email OTP adds 2. Derived from the flat 200 requests/sec per tenant ceiling.

Trial tenant, see Products section above; carries lower rate (20 req/sec) and object (10,000, non extendable) limits than production.

Azure Monitor for external tenants, The (preview) mechanism for exporting external tenant logs to Azure Monitor for longer retention and analysis, given the short native log retention window.

Sign up logs (preview), A log category that exists only in external tenants, capturing sign up events specifically.

User Insights retirement, "Reports for application user activity" (User Insights) is retiring August 31, 2026, with documented migration guidance; it should not be presented as a durable long term monitoring solution.

Definitions carried in but belonging to protocol level material.

Note: general OAuth2/OIDC/PKCE mechanics (the protocol itself, independent of Entra) belong to the companion guide, not repeated in full here. The Entra specific facts that matter for this guide are the grant support matrix, the ciamlogin.com authority, ROPC's absence in external tenants, and the discovery/JWKS wiring described above.

Going deeper.
L01 Two Products, One Platform: Workforce vs External Identity
L02 The External Tenant and the App Registration
L03 User Flows: Sign Up and Sign In You Configure, Not Code
L05 Tokens and API Side Validation
L08 Extensibility: Custom Authentication Extensions and Native Auth
L09 Scale, Limits, Cost, and Operating the Tenant
L10 Coexistence, Migration, and the Platform Call
