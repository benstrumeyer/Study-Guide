# Extensibility: Custom Authentication Extensions and Native Auth

> Event-driven REST hooks with hard latency and rate budgets, and the in-app UI escape hatch that costs you browser SSO.

**Tier:** Advanced
**Lesson handle:** L08-extensibility-and-native-auth

## Intuition

Picture the old B2C custom-policy model as a factory floor you were handed the blueprints to. You could rewire the conveyor belt itself — reroute a user mid-signup through three extra verification stations, splice in a claims-transformation step between any two machines, rebuild the whole assembly line in XML if you wanted to. It was total control, and it was also why B2C custom policies had a reputation as a multi-week specialty skill: you owned every wire.

External tenants replace that factory floor with something closer to a modern assembly line that has a fixed set of **inspection windows** built into the wall. At specific, named points in the process — right before a token gets minted, right before the sign-up form is shown, right after the user submits it, right when a one-time passcode is about to go out — there's a little door in the wall. You can staple a webhook to that door. When the process reaches that point, your service gets a knock, has a very short window to hand back an answer, and the line resumes. You cannot rewire the belt. You can only intercept it at the doors that exist.

This is the trade IEF made for you, whether you wanted it or not: less power, but power that is bounded, testable, and — crucially — governed by a published performance contract instead of an open-ended orchestration graph. The rest of this lesson is about living inside that contract, and about the second, separate escape hatch — native authentication — which throws out the "browser redirects to a hosted page" model entirely and lets you build the sign-in screen yourself, at the cost of a real architectural trade-off you need to make with eyes open.

## What's actually happening

### The four doors: custom authentication extensions

A **custom authentication extension** is a REST API endpoint you register with the tenant and bind to one **event**. When a user's journey through sign-up or sign-in reaches that event, the tenant calls your endpoint, waits for a response, and uses that response to decide what happens next (add a claim, block the submission, show a validation error, and so on — the specific response shapes are Microsoft's to document; the important thing here is the architecture, not the payload schema).

The confirmed events, and where each one is legal:

| Event | External tenant | Workforce tenant |
|---|---|---|
| `TokenIssuanceStart` | Yes | Yes |
| `OnAttributeCollectionStart` | Yes | No |
| `OnAttributeCollectionSubmit` | Yes | No |
| `OnOtpSend` | Yes | No |

Notice the shape of that table. Only one event — `TokenIssuanceStart` — crosses over into workforce tenants at all. The other three are about the *consumer sign-up experience*: showing the attribute-collection form, validating what the user typed into it, and sending a one-time passcode. Those don't exist as concepts in a workforce tenant, because workforce tenants don't have a self-service consumer sign-up flow to hook into in the first place. If you've built a `TokenIssuanceStart` extension for a workforce app before, that experience transfers. If you're reaching for `OnAttributeCollectionSubmit` to do custom validation on a sign-up form, that's an external-tenant-only move.

Think of `TokenIssuanceStart` as the universal door — it exists on every floor of the building — while the other three are doors that only exist on the "consumer sign-up" floor.

### The doors have a contract, and it's strict

Here is the part that must be treated as a design constraint from day one, not a footnote you read once and forget:

- **Timeout: 2,000 ms.** Your endpoint has two seconds to respond.
- **Max retries: 1.** If the first call fails or times out, the tenant tries exactly once more. Not three times, not with backoff — once.
- **50 requests/sec, combined across all extensions in the tenant.** This is not per-extension. If you have five extensions registered and your tenant is doing 60 sign-ins a second, you are over budget in aggregate, not per-endpoint.
- **Max 100 extensions, 249 event listener policies** per tenant.

Sit with the 2-second, 1-retry number for a moment, because it changes how you're allowed to build. A `TokenIssuanceStart` extension that calls out to your own database to check an account-status flag is fine — that's a fast, in-house round trip. A `TokenIssuanceStart` extension that calls a third-party fraud-scoring API, which itself sometimes takes 3 seconds under load, is not fine — you have just made every login on your platform dependent on a vendor's p99 latency, with a total budget across both the original call and the single retry that still has to land inside whatever the tenant's overall request handling allows. You did not sign up to make your sign-in page as reliable as your slowest downstream dependency, but architecturally, that is exactly what you did the moment you wired that call into a synchronous auth-path extension.

### Forcing the timeout-path answer

This is the question a design review has to be able to answer out loud, not gesture at: **what does the user see when your extension endpoint is slow or down?**

Walk it through concretely. A user is signing in. The tenant reaches `TokenIssuanceStart` and calls your endpoint to fetch, say, a custom "subscription tier" claim from your billing system. Your billing system is having a bad afternoon and takes 4 seconds to respond.

- The tenant does not wait 4 seconds. It hits the 2,000 ms timeout, retries once (also bound by the same overall constraints), and if that also fails or times out, your extension has failed to respond in time.
- What happens to the sign-in *itself* in that case — whether the token issues anyway without your custom claim, whether the failure is surfaced to the user as a login error, whether it's configurable per-extension — is exactly the kind of implementation detail that belongs in Microsoft's own reference docs and platform-behavior notes, not asserted here from memory. Don't guess at it and don't let a design proceed on an assumed default; go read the current extension-configuration reference for the failure-handling behavior before you ship anything that gates login on an extension call.
- What *is* certain, and is the actual lesson, is this: **you have coupled the availability of your login page to the availability of whatever your extension endpoint calls out to.** If your `TokenIssuanceStart` extension enriches every token by querying a downstream service, that downstream service's uptime is now a de facto dependency of your authentication path — for every single login, whether or not that particular login actually needed the enrichment.

The design consequence: treat every custom authentication extension as if it sits directly in the critical path of every sign-in it's bound to, because it does. That means:
- Keep the logic inside the extension itself fast and close to the data it needs — a local cache, a fast internal service, not a call chain through three systems.
- Decide in advance, and test, what should happen to a login when the extension is unreachable — degraded-but-successful sign-in, or a hard failure. Don't let that decision be made by accident on the day your extension's dependency has an outage.
- Remember the aggregate 50 req/sec ceiling applies across every extension in the tenant. A second extension you bolt on later shares that budget with the first one; a traffic spike that saturates it doesn't fail gracefully per-extension, it starts constraining every registered extension in the tenant.

## The workflow (copy this)

1. **Identify the exact moment you need to intercept**, and name it as one of the four events, not as a vague "I need to customize sign-up." "I need to reject a sign-up if the email domain is on a blocklist" is `OnAttributeCollectionSubmit`. "I need to add a claim to the token based on account state in my own system" is `TokenIssuanceStart`. "I need to override how the OTP is delivered" is `OnOtpSend`. If what you want doesn't map cleanly to one of these four, it's very likely not supported the way it would have been under a custom-policy orchestration step in B2C — don't assume you can chain multiple doors into one custom flow.

2. **Check whether the event exists in your tenant type.** If you're extending a workforce tenant, you only get `TokenIssuanceStart`. Don't design a workforce-tenant feature around `OnAttributeCollectionStart` — it isn't there.

3. **Build the endpoint to the latency budget, not to "reasonably fast."** Load-test it under the 2,000 ms ceiling with the 1-retry behavior in mind. If any call it makes to a third party can realistically exceed a fraction of that budget under load, that's a design problem to solve now (cache the result, make it async and non-blocking to the token, or drop the dependency), not a production incident to solve later.

4. **Decide and document the failure mode.** Before this ships: what happens to a user's sign-in when your extension times out or errors, twice in a row? Get the actual current platform behavior from the reference docs rather than assuming, and make sure your own endpoint's error responses are deliberate rather than whatever an unhandled exception happens to produce.

5. **Register the extension and bind it to the event** in the tenant/app registration configuration. (The specific portal steps and request/response payload shapes are Microsoft's documented surface — verify against current docs rather than relying on a remembered shape, since this is exactly the kind of API surface detail that shifts between preview and GA and across GA revisions.)

6. **Separately, decide whether you need native authentication at all.** This is not a "level up" from custom authentication extensions — it is a different tool solving a different problem (custom in-app UI, not a mid-flow webhook). Don't reach for it just because you're already deep in extensibility mode.

7. **If you do need native authentication:** confirm it's for an external tenant (it does not exist for workforce), confirm your target platform is one of the supported native-auth SDK targets — Android (Kotlin), iOS (Swift), macOS (Swift), React/Next.js, Angular — or that you're prepared to talk to the raw native authentication REST API directly for something else.

8. **Turn on both required switches in the app registration**, not just one: **allow public client flows**, and **Enable native authentication**. Missing either one leaves the SDK non-functional even though the code looks correct.

9. **Declare challenge types in app configuration.** Native authentication requires the app to state up front which challenge types (the specific mechanisms it will present to the user — the exact set is Microsoft's documented enum, don't invent one) it supports. Skipping this is a documented way to get an SDK that silently doesn't work.

10. **Make the SSO trade-off decision explicitly, in writing, before building the UI.** If any part of your product needs a user who's signed into App A to be silently recognized when they open App B via a normal browser flow — cross-app SSO through the system browser — native authentication cannot deliver that. Decide now whether that matters for your product, because it's not a bug to fix later; it's the architecture.

## Produce the artifact

Two diagrams: the request/timeout mechanics of a single extension call, and the three-way decision between "user flow setting," "custom authentication extension," and "native authentication," since these get reached for interchangeably by people newer to the platform and they solve different problems at different costs.

```mermaid
sequenceDiagram
    participant U as User
    participant T as External tenant (sign-in flow)
    participant E as Your extension endpoint

    U->>T: Submits credentials
    T->>T: Reaches TokenIssuanceStart event
    T->>E: POST event payload (start 2000 ms budget)
    alt Extension responds in time
        E-->>T: Response with custom claims/decision
        T->>T: Continue token issuance
        T-->>U: Token issued, sign-in completes
    else Extension times out at 2000 ms
        T->>E: Retry, single attempt only
        alt Retry succeeds
            E-->>T: Response with custom claims/decision
            T-->>U: Token issued, sign-in completes
        else Retry also fails or times out
            T->>T: No further retries, extension marked failed
            T-->>U: Outcome depends on documented failure behavior, verify current docs
        end
    end
```

```mermaid
flowchart TD
    Start(["Need to customize sign-up or sign-in"]) --> Q1{"Does a built-in user flow<br/>setting already cover it?<br/>(fields, IdPs, MFA method)"}
    Q1 -- "Yes" --> A1["Use the user flow setting<br/>Cost: none, config-only, no code to run or maintain"]
    Q1 -- "No" --> Q2{"Is the need a mid-process hook<br/>at token issuance, attribute<br/>collection, or OTP send?"}
    Q2 -- "Yes" --> A2["Custom authentication extension<br/>Cost: you own an endpoint bound by<br/>2000 ms timeout, 1 retry, 50 req/s shared<br/>tenant budget, becomes a login-path dependency"]
    Q2 -- "No" --> Q3{"Is the need a fully custom<br/>in-app sign-in UI instead of<br/>a hosted browser page?"}
    Q3 -- "Yes" --> A3["Native authentication<br/>Cost: external-tenant only, needs both app-reg<br/>switches plus declared challenge types,<br/>cross-app browser SSO is given up"]
    Q3 -- "No" --> A4["Re-scope the requirement,<br/>it may not map to a supported extensibility point"]
```

```mermaid
stateDiagram-v2
    [*] --> ChoosePath

    ChoosePath --> BrowserRedirect: Default, browser-delegated
    ChoosePath --> NativeAuthUI: Native authentication enabled

    state BrowserRedirect {
        [*] --> HostedSignInPage
        HostedSignInPage --> RedirectBackWithToken
        RedirectBackWithToken --> [*]
        note right of HostedSignInPage
            Session cookie set on the
            tenant host, cross-app SSO
            through the system browser works
        end note
    }

    state NativeAuthUI {
        [*] --> AppOwnedForm
        AppOwnedForm --> ChallengeTypeCheck: challenge types declared in app config
        ChallengeTypeCheck --> SignUpFlow: sign-up
        ChallengeTypeCheck --> SignInFlow: sign-in
        SignUpFlow --> TokenReturnedToApp
        SignInFlow --> TokenReturnedToApp
        TokenReturnedToApp --> EmbeddedWebViewSSO: token injected via Authorization header
        EmbeddedWebViewSSO --> [*]
        note right of TokenReturnedToApp
            No cross-app SSO through
            the system browser here,
            each app authenticates independently
        end note
    }

    BrowserRedirect --> [*]
    NativeAuthUI --> [*]
```

## Pitfalls

- **Treating the extension endpoint like an ordinary internal API.** It isn't. It's on the critical path of every login it's bound to, with a hard 2-second, 1-retry budget shared with every other extension in the tenant. Code that would be perfectly fine as a leisurely background job is not fine here.
- **Chaining a slow third-party call into `TokenIssuanceStart` without a fallback.** If the vendor's API is even occasionally slow, you've made your login page occasionally slow, or occasionally broken, depending on the failure behavior you didn't verify.
- **Assuming custom policy patterns port over.** There is no orchestration-step model, no arbitrary claims-transformation chain, no XML journey to modify. If your mental model is "I'll just add another step to the user's journey the way I did in B2C," stop — that capability doesn't exist here. You get four fixed doors, not an editable hallway.
- **Reaching for `OnAttributeCollectionStart` or `OnAttributeCollectionSubmit` in a workforce tenant.** They aren't there. Only `TokenIssuanceStart` crosses over.
- **Ignoring the combined 50 req/sec ceiling because your one extension is well under it.** The limit is tenant-wide across all extensions, not per-extension. A second team registering a second extension on the same tenant shares your budget.
- **Enabling native authentication in the SDK without both app-registration switches.** "Allow public client flows" and "Enable native authentication" are two separate settings; missing either produces a broken client with no obvious error pointing at the missing setting.
- **Skipping challenge-type declaration in app config.** The SDK depends on the app knowing, ahead of time, which challenge types it's allowed to present. Omitting this is a known way to end up with an SDK that doesn't function even though the registration otherwise looks complete.
- **Choosing native authentication for the SSO win, then discovering the SSO loss.** Native auth improves in-app UX by removing the browser redirect, but it does not carry sign-in state across apps through the system browser the way browser-delegated auth does. If your product has multiple apps that need to feel like one signed-in experience, native auth is very likely the wrong default, not an upgrade.
- **Asserting SPA/web native authentication is GA.** Mobile native authentication (Android, iOS) reached general availability; the React/Next.js and Angular (SPA/web) surface's GA-versus-preview status was not confirmed at last check. Don't build a production commitment on an assumption there — verify current status before treating it as a stable, supported surface.
- **Building embedded-web-view SSO by manually crafting cookies instead of the documented token-injection pattern.** The supported approach for SSO into embedded web views is injecting the access token via the `Authorization` header, not attempting to replicate the browser session cookie that cross-app SSO would normally rely on.

## Terms used

- **Custom authentication extension** — a REST endpoint you register and bind to one of the four supported events (`TokenIssuanceStart`, `OnAttributeCollectionStart`, `OnAttributeCollectionSubmit`, `OnOtpSend`); the External ID replacement for IEF custom-policy orchestration steps.
- **Event listener** — the binding between a tenant event and your extension endpoint; tenants support up to 249 of these.
- **`TokenIssuanceStart`** — the one event available in both workforce and external tenants; fires just before a token is issued, letting you add or modify claims or block issuance.
- **`OnAttributeCollectionStart` / `OnAttributeCollectionSubmit`** — external-tenant-only events around the sign-up attribute-collection form: before it's shown, and after the user submits it.
- **`OnOtpSend`** — external-tenant-only event that fires when a one-time passcode is about to be sent.
- **Native authentication** — an external-tenant-only capability that replaces the hosted browser sign-in page with a fully custom, in-app UI, built via MSAL SDKs for specific platforms or a raw REST API.
- **Challenge type** — a declared mechanism (part of a documented enum) that a native-authentication-enabled app states it supports; must be configured in app config or the SDK will not function correctly.
- **Cross-app SSO through the system browser** — the behavior where signing into one app in the device's system browser lets a second app recognize that session without re-prompting; supported under browser-delegated auth, not supported under native authentication.
- **Embedded web view SSO** — a narrower form of SSO supported under native authentication, where the app injects its own access token into the `Authorization` header of requests made inside a web view it controls.

## Going deeper

- [L02 — The External Tenant and the App Registration](./L02-external-tenant-and-app-registration.md) for the "allow public client flows" setting in its non-native-auth context, and the single-tenant-only app registration constraint that native authentication also lives under.
- [L03 — User Flows: Sign-Up and Sign-In You Configure, Not Code](./L03-user-flows-signup-signin.md) for the boundary between what a user flow setting already covers and what actually requires an extension.
- [L04 — Wiring a Client: MSAL, Redirect Flows, and the Grant Matrix](./L04-client-wiring-msal-pkce.md) for the browser-redirect / PKCE path that native authentication is the alternative to, and the grant-support matrix native auth partially sidesteps.
- [L05 — Tokens and API-Side Validation](./L05-tokens-and-api-validation.md) for what a `TokenIssuanceStart` extension is actually allowed to influence once the token reaches your API.
- [L10 — Coexistence, Migration, and the Platform Call](./L10-b2c-coexistence-and-platform-judgment.md) for why the loss of arbitrary IEF orchestration is often the single biggest reason a B2C-to-External-ID migration requires a redesign rather than a lift-and-shift.
