# Security: Antiforgery and Auth Integration

> CSRF and how the framework defends against it by default, the three antiforgery filters and their distinct semantics, the AddControllers vs AddControllersWithViews difference, and cookie auth in a mixed pages-plus-API app.

**Tier:** Advanced
**Lesson handle:** L08-antiforgery-and-auth-integration

## Intuition

Picture a bank teller window. You walk up, sign a withdrawal slip, and hand it over. The teller doesn't just check that the slip has your account number on it — anyone can copy an account number off a check lying on your desk. The teller checks for something that couldn't have been forged by a stranger: your signature matched against the specimen card on file, or a PIN only you could have typed at that counter, moments ago, in person. That second check is the whole point. The account number alone proves nothing about *who* is standing at the window; the signature proves *you* are.

A cookie is the account number. Once you log into a site, your browser carries a session cookie on every request to that site — automatically, silently, on every single request, whether you typed the URL yourself or a malicious page you never meant to visit made your browser send it for you. That's the attack: a page on `evil.example` can contain an invisible form that auto-submits a POST to `yourbank.example/transfer`, and your browser will happily attach your `yourbank.example` cookie to that request, because that's just what cookies do — they ride along with every request to their domain, no matter which tab or which page triggered it. The bank's server sees a request with a valid session cookie and, if that's the only thing it checks, processes the transfer. You never clicked anything on the bank's site. You never even meant to visit it. This is Cross-Site Request Forgery — CSRF — and it works precisely *because* cookies are automatic.

The fix is the signature-on-the-slip trick. Alongside the cookie, the server also hands the browser a second, unpredictable value — a token — but critically, this one is *not* automatically attached to cross-site requests the way a cookie is. It has to be read out of the page you're actually on and deliberately placed into the request, typically as a hidden form field or a request header. A form on `evil.example` has no way to read that token off a page it doesn't control — the browser's same-origin policy prevents one site's script from reading another site's DOM. So the forged request can carry your cookie (automatic) but not your token (requires reading the real page). The server checks both: cookie says who claims to be asking, token proves the request actually originated from a page the server itself rendered. Miss the token, get rejected. That's antiforgery in one sentence: a second secret that can't hitch a free ride the way a cookie can.

The rest of this lesson is about *where* that check happens by default, how tightly it's applied, and what happens to a JSON API that never renders a form to carry a token in the first place — because you're about to send a `fetch` POST with a cookie and no token, and the framework is about to say no.

## What's actually happening

**Why the token has to live outside the cookie.** It's worth sitting with why a *second* cookie wouldn't solve this. If the antiforgery secret were delivered as its own cookie, it would suffer the exact same automatic-attachment problem as the session cookie — the forged cross-site request would carry it right along, and the whole defense would do nothing. The token has to be something the attacker's page cannot get its hands on without already having same-origin access to your site, which a malicious third-party page does not have. So the protection is really a *pair*: a copy of the secret sits in a cookie (so the server has something to compare against), and a second copy is embedded in the page markup itself, delivered only to someone who actually loaded that page from that origin. A forged request can supply the cookie half automatically. It cannot supply the markup half, because it never received the markup.

**The default you already have without asking for it.** Razor Pages forms are antiforgery-protected out of the box, and this is easy to not notice precisely because it requires no action from you. `FormTagHelper` — the tag helper behind the `<form>` tag whenever the tag helpers are in scope via `_ViewImports.cshtml` — automatically injects a hidden input into every `<form method="post">` it renders:

```html
<input name="__RequestVerificationToken" type="hidden" value="...long opaque string...">
```

You never wrote that input. You never asked for it. It's just there, every time, because emitting it is the tag helper's job whenever it sees a POST form. That's the "signature half" of the pair, baked into the page. The cookie half is set automatically too, the first time a page that needs one is rendered. When the form later posts back, the framework compares the token in the submitted form field against the secret in the cookie; if they don't match — or the field is simply missing — the request is rejected. This is why hand-built Razor Pages forms "just work" for CSRF protection without anyone on the team ever having thought about CSRF: the tag helper is doing it for them, silently, on every form, every time.

You can opt a specific form out with `asp-antiforgery="false"` on the `<form>` tag. That's a deliberate escape hatch for the rare case where a form genuinely shouldn't carry the token — not something to reach for casually, since it's removing the exact protection this lesson is about.

**The middleware that actually performs the check.** Emitting the token is only half the machinery; something also has to *validate* it when a request arrives. That's `app.UseAntiforgery()` in the middleware pipeline. You will very often never write this line yourself, because it's auto-registered by the higher-level calls that set up routing for you — `MapRazorPages()`, `MapControllerRoute()`, `AddMvc()`, and `AddRazorComponents()` all wire it in. Where this bites people is Minimal APIs: if you're binding form data in a Minimal API endpoint and want antiforgery validation applied there too, you have to add `app.UseAntiforgery()` explicitly, because none of the Minimal API mapping calls register it for you the way the MVC/Pages calls do.

**The three filters, and why conflating them causes outages.** Emitting a token and running the middleware check covers the common form-post case. But sometimes you want to state the requirement explicitly on a controller or action — and this is where most of the damage in this area actually happens, because the three available filters look similar and are not:

| Filter | Validates | Use |
|---|---|---|
| `[ValidateAntiForgeryToken]` | **all** verbs, including GET | targeted, rarely the right global default |
| `[AutoValidateAntiforgeryToken]` | unsafe verbs only (POST/PUT/PATCH…); skips GET/HEAD/OPTIONS/TRACE | the recommended controller-wide or global default |
| `[IgnoreAntiforgeryToken]` | nothing — overrides either of the above | deliberate, narrow exceptions |

Read `[ValidateAntiForgeryToken]` literally: it validates *all* verbs it's applied to, GET included. GET requests are supposed to be safe — they read, they don't change state, and by convention they never carry a form-post-style token because there's usually no form submitting them. Slap `[ValidateAntiForgeryToken]` on a controller as a blanket global filter and every GET action under it now demands a token that was never sent, because nothing about a normal GET request generates one. Every link, every page load, every innocuous read starts failing. This is a specific, well-known, entirely self-inflicted way to take down a working app — the fix looks like "we added CSRF protection" and reads in the incident report as "we broke every GET request in the application."

`[AutoValidateAntiforgeryToken]` is the filter that actually matches the mental model most people have of "protect my unsafe actions." It validates only the verbs that can change state — POST, PUT, PATCH, DELETE and friends — and quietly skips GET, HEAD, OPTIONS, and TRACE, which by HTTP convention aren't supposed to mutate anything anyway. Applied at the controller or global level, this is the filter that gives you blanket protection without the GET-request self-own. `[IgnoreAntiforgeryToken]` is the narrow escape hatch — a specific action that genuinely shouldn't be checked (a webhook endpoint that can't carry a browser-rendered token, say), applied deliberately and sparingly, and it overrides whichever of the other two would otherwise apply.

```mermaid
flowchart TD
    REQ["Incoming request"] --> Q1{"Which filter applies<br/>to this action?"}
    Q1 -->|"[ValidateAntiForgeryToken]"| V1{"Any verb, incl. GET"}
    Q1 -->|"[AutoValidateAntiforgeryToken]"| V2{"Unsafe verb?<br/>(POST/PUT/PATCH/DELETE)"}
    Q1 -->|"[IgnoreAntiforgeryToken]"| SKIP["Skip validation entirely"]
    V1 --> CHECK["Compare form/header token<br/>against cookie secret"]
    V2 -->|Yes| CHECK
    V2 -->|"No — GET/HEAD/OPTIONS/TRACE"| PASS["Pass through, no check"]
    CHECK -->|Match| OK["Request proceeds"]
    CHECK -->|"Missing or mismatched"| REJECT["400 — request rejected"]
    SKIP --> OK
    PASS --> OK
```

**`AddControllersWithViews()` versus `AddControllers()`.** These two calls register different slices of the MVC services, and the antiforgery-relevant difference is real: `AddControllersWithViews()` — which registers controllers *plus* views, tag helpers, and the rest of the Razor-rendering machinery an HTML-producing app needs — enables antiforgery support along with it. `AddControllers()` registers just the API-controller machinery, on the theory that a pure JSON API doesn't render HTML forms and so has no `FormTagHelper` to inject tokens into in the first place. If a project calls `AddControllers()` and later someone tries to layer antiforgery filters onto an action expecting the same behavior as a Razor Pages form, they'll find the supporting services simply weren't registered for that path. The practical takeaway: which `Add*` call an app uses is itself a signal about whether the app was built to render forms at all — and in a mixed app that does both, you reach for `AddControllersWithViews()`.

**Sending the token yourself: the `fetch` case.** A `FormTagHelper`-rendered `<form>` handles all of this invisibly. A hand-written `fetch` POST does not — there's no tag helper involved, so nobody injected a hidden field, and nobody read it back out for you either. If you fetch-POST to an antiforgery-protected endpoint with just a cookie and a JSON body, you'll get rejected — a 400, because the required token simply isn't present in the request. Fixing this properly means reading the token value the server rendered — the same way you would if you were writing the hidden-field markup yourself — and sending it back on the configured channel, most commonly a request header rather than a form field, since a `fetch` call built around a JSON body has no natural form field to put it in. The antiforgery options let you configure the exact channel names: `FormFieldName` for the field name a submitted form is expected to use, and `HeaderName` for the header name a script-driven request can use instead. Other options worth knowing exist without needing to memorize their exact defaults here: `SuppressXFrameOptionsHeader` (antiforgery setup adds an `X-Frame-Options` header as a side effect by default; this suppresses it if you have your own framing policy) and `Cookie.SecurePolicy` (controls whether the antiforgery cookie itself requires HTTPS). The mechanism is symmetric with the form case — read a token, send it back on the channel the server is configured to check — the only thing that changes is that a script has to do by hand what a tag helper did automatically.

**Where authentication fits into this same picture.** Antiforgery answers "was this request forged by a third-party page riding on a legitimate cookie." Authentication answers a different question — "who is this," and separately, "what happens when we don't know." Cookie authentication is the natural pairing with the forms-based apps this whole guide has been building: the server sets an authentication cookie on successful login, and every subsequent request carries it, the same automatic way any cookie rides along. `[Authorize]` on a controller, an action, or a Razor Page (via the page-authorization conventions configured at startup) gates access, and policies let you express more than a bare "must be logged in" — role checks, claim checks, custom requirements.

The interesting judgment call arrives when an unauthenticated request hits a protected endpoint. Historically, cookie authentication had exactly one response to that: redirect to a login page. That's correct behavior for a browser navigating to a protected page — send it somewhere it can present a login form. It's nonsense for a JSON API call: a `fetch` call expecting a JSON error body does not want a 302 to an HTML login page; it wants a 401, so client code can detect "not authenticated" and act on it programmatically. Historically this meant every mixed app had to hand-configure that split itself.

.NET 10 fixes this with `IApiEndpointMetadata`. Cookie authentication now inspects whether the endpoint that was hit is *known* to be an API endpoint — the marker shows up on `[ApiController]`-attributed controllers, JSON-bodied Minimal API endpoints, endpoints returning `TypedResults`, and SignalR endpoints. If the endpoint carries that metadata, an unauthenticated or unauthorized request gets the API-appropriate response — 401 for "who are you," 403 for "we know who you are and the answer is no." If the endpoint is a plain HTML page endpoint with no such metadata, the historical redirect-to-login behavior still applies. One cookie scheme, two response shapes, selected automatically by what kind of endpoint got hit — which is exactly the behavior a mixed pages-plus-API app wants without anyone having to hand-wire it. `CookieAuthenticationOptions.Events.OnRedirectToLogin` remains available if you need to override the decision for a specific case.

```mermaid
sequenceDiagram
    participant Browser
    participant Fetch as fetch() call
    participant CookieAuth as Cookie auth middleware
    participant HtmlEp as HTML page endpoint
    participant ApiEp as [ApiController] endpoint

    Browser->>CookieAuth: GET /Account/Profile (no auth cookie)
    CookieAuth->>HtmlEp: check endpoint metadata
    HtmlEp-->>CookieAuth: no IApiEndpointMetadata
    CookieAuth-->>Browser: 302 redirect to /Login

    Fetch->>CookieAuth: GET /api/profile (no auth cookie)
    CookieAuth->>ApiEp: check endpoint metadata
    ApiEp-->>CookieAuth: has IApiEndpointMetadata
    CookieAuth-->>Fetch: 401 Unauthorized
```

**ASP.NET Core Identity, briefly.** Everything above works with any cookie-authentication setup, hand-rolled or not. ASP.NET Core Identity is Microsoft's full membership system built on top of that — user storage, password hashing, external login providers, two-factor flows, and the scaffolded UI that wires it all to cookie auth for you. Recent additions worth knowing exist, without needing depth here: WebAuthn/FIDO2 **passkey** support (an alternative to password-based login using device-bound authenticators — biometrics, security keys), and built-in auth/identity metrics for observability into login success and failure rates. Deeper mechanics of cookies, sessions, tokens and Identity itself live outside this guide's scope — see [../web-auth/_index.md](../../web-auth/_index.md).

## The workflow (copy this)

1. Default assumption for any Razor Pages form: it is already antiforgery-protected. Verify by viewing source on a rendered `<form method="post">` and confirming `__RequestVerificationToken` is present as a hidden input.
2. For a controller-based app or a mixed app, decide the global filter posture. In almost every case that means `[AutoValidateAntiforgeryToken]` applied broadly (controller-level or via a global filter) — not `[ValidateAntiForgeryToken]`, which also checks GET and will break normal navigation.
3. Reserve `[IgnoreAntiforgeryToken]` for specific, deliberate exceptions — an endpoint that structurally cannot carry a browser-rendered token — and apply it only to that action, not broadly.
4. Confirm the app's DI registration matches what it needs: `AddControllersWithViews()` if it renders forms anywhere (Razor Pages, MVC views, or both), `AddControllers()` only if it's a pure API with no server-rendered forms.
5. For any script-driven POST (`fetch`, or any client-side code hitting the same endpoints a form would), read the antiforgery token the same way a form would receive it and attach it on the configured channel — typically a header, per `AntiforgeryOptions.HeaderName` — rather than assuming the cookie alone is sufficient.
6. If the app mixes HTML pages and JSON endpoints behind one cookie scheme, confirm the JSON endpoints are recognizably "API" to the framework — `[ApiController]`, a JSON-typed Minimal API, or `TypedResults` — so an unauthenticated call there returns 401/403 instead of a browser redirect.
7. Layer `[Authorize]` (with policies where the check is more than "must be logged in") on the endpoints that need it, and separately verify the antiforgery filter posture on the same endpoints — the two are independent controls and neither substitutes for the other.

## Produce the artifact

Do this against a real or realistic mixed app — one HTML-rendering surface and one JSON-returning surface, both behind the same cookie scheme:

- Post a form from a `fetch` call with only the cookie attached, no token. Observe and record the exact rejection (what status code, and what tells you it's the antiforgery check rather than something else). Then fix it: read the token the server rendered, attach it via the configured header, and confirm the same POST now succeeds.
- Send an unauthenticated request to the HTML page endpoint and to the JSON endpoint in turn. Write down the two different responses (redirect vs. 401/403) and name the specific piece of metadata that causes the framework to pick one over the other for each.
- Write, in one sentence each, what `[ValidateAntiForgeryToken]`, `[AutoValidateAntiforgeryToken]`, and `[IgnoreAntiforgeryToken]` would each do if applied globally to your app's controllers — and which one you actually chose, and why.

Writing the rejection down verbatim before fixing it is the point: it's the difference between "I fixed a bug" and "I understand what check failed and why the fix addresses it."

## Pitfalls

- **Applying `[ValidateAntiForgeryToken]` globally instead of `[AutoValidateAntiforgeryToken]`.** This validates GET too, and GET requests don't carry a token by convention — the result is every read in the application failing, which reads in production as an outage, not a security improvement.
- **Assuming a hand-written `fetch` POST inherits form-based protection.** `FormTagHelper` injects the hidden token field only for tags it renders. A script that builds its own request body has to fetch and attach the token itself; there's no ambient mechanism that does it for a request the tag helper never touched.
- **Calling `AddControllers()` in an app that also renders forms, then being confused when antiforgery behavior isn't what a Razor Pages project would give you.** `AddControllersWithViews()` is the call that pulls in the view-rendering and antiforgery-support machinery together; `AddControllers()` is deliberately the leaner, API-only slice.
- **Forgetting `app.UseAntiforgery()` on a Minimal API that binds form data.** The higher-level `MapRazorPages()` / `MapControllerRoute()` / `AddMvc()` / `AddRazorComponents()` calls register it for you; Minimal API form binding does not get it for free and needs the explicit call.
- **Treating a 401 on an HTML page as a bug instead of confirming it's actually the expected behavior for that endpoint's metadata.** Since .NET 10, whether an unauthenticated request redirects or returns 401/403 depends on whether the endpoint is recognized as an API endpoint (`IApiEndpointMetadata`) — a page that unexpectedly returns 401 instead of redirecting is worth checking for accidental `[ApiController]`-style metadata, not assumed to be a framework bug.
- **Reaching for `asp-antiforgery="false"` or `[IgnoreAntiforgeryToken]` to make an error go away rather than to solve a genuine structural case.** Both are real, supported escape hatches for endpoints that legitimately cannot carry a token — not a shortcut past a validation failure you don't yet understand. Fix the missing-token problem first; only bypass the check if the endpoint truly has no way to carry one.
- **Confusing antiforgery with authentication and assuming one covers the other.** A request can carry a perfectly valid antiforgery token from an authenticated attacker's own session and still be something they shouldn't be allowed to do — antiforgery proves the request came from your rendered page, `[Authorize]` and policies prove the caller is allowed to do the thing. Both checks are usually needed together, and neither substitutes for the other.

## Terms used

- **CSRF (Cross-Site Request Forgery)** — an attack where a malicious page causes a victim's browser to send a state-changing request to a site the victim is authenticated to, relying on cookies being attached automatically regardless of which page triggered the request.
- **Antiforgery token** — a second secret, distinct from the session cookie, delivered to the page's markup and required back on unsafe requests; because a cross-site attacker's page cannot read markup from a different origin, it cannot supply this value even though it can trigger the request itself.
- **`__RequestVerificationToken`** — the conventional hidden form field name `FormTagHelper` uses to carry the antiforgery token on a rendered `<form method="post">`.
- **`[ValidateAntiForgeryToken]`** — a filter that validates the antiforgery token on every verb it's applied to, including GET; rarely the right choice as a blanket default.
- **`[AutoValidateAntiforgeryToken]`** — a filter that validates the antiforgery token only on unsafe verbs (POST/PUT/PATCH/DELETE and similar), skipping GET/HEAD/OPTIONS/TRACE; the recommended default for controller-wide or global application.
- **`[IgnoreAntiforgeryToken]`** — a filter that disables antiforgery validation on the action it's applied to, overriding either of the other two; for deliberate, narrow exceptions only.
- **`app.UseAntiforgery()`** — the middleware registration that performs antiforgery validation; auto-registered by `MapRazorPages()`, `MapControllerRoute()`, `AddMvc()`, and `AddRazorComponents()`, but not by Minimal API mapping calls.
- **`AddControllersWithViews()`** — the DI registration for controllers plus view rendering, tag helpers, and antiforgery support; the call for an app that renders HTML.
- **`AddControllers()`** — the leaner DI registration for API-only controllers, without the view-rendering and antiforgery-support machinery `AddControllersWithViews()` includes.
- **`IApiEndpointMetadata`** — the .NET 10 endpoint metadata that lets cookie authentication distinguish an API endpoint from an HTML page endpoint, choosing a 401/403 response for the former and a login redirect for the latter.
- **Cookie authentication** — the authentication scheme where a server-issued cookie identifies the caller on every subsequent request, the natural pairing for a forms-based, server-rendered app.
- **Passkey (WebAuthn/FIDO2)** — a device-bound authenticator used as an alternative to password login, supported by ASP.NET Core Identity.

## Going deeper

- CSRF, XSS, and the HTML-encoding default introduced in L01, in their wider OWASP context: [../../owasp-top-10/_index.md](../../owasp-top-10/_index.md).
- Cookies, sessions, tokens, and Identity in depth, beyond what this lesson needed to name: [../../web-auth/_index.md](../../web-auth/_index.md).
- The MVC filter pipeline that antiforgery and authorization filters both run inside — authorization, resource, action, exception, result — is covered in L06.
- `TempData`'s own cookie mechanics (encryption, chunking, size ceiling) sit right next to this lesson's concerns and are covered in L07.
- Testing a POST that must carry a valid antiforgery token — fetching the page, extracting the token, and posting it back inside an integration test — is covered in L10.
