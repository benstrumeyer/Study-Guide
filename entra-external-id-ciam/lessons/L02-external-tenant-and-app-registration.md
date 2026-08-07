# The External Tenant and the App Registration

> Getting the ciamlogin authority, the forced single-tenant account type, and the restricted permission surface right before anything else.

**Tier:** Beginner  ·  **Lesson handle:** Deliberately mis-point a client at the wrong authority host, capture the exact failure, then register a real app the right way and write down every constraint the portal forces on you.

---

## Intuition

Think about a hotel with two separate front desks in the same building. One desk is for employees checking into the staff wing — badge readers, internal directories, the works. The other desk, in a completely different wing with its own street entrance, is for hotel guests. Guests never see the staff badge system. They check in with a name and a credit card, and the desk clerk who serves them has a much shorter list of things they're allowed to do: check a guest in, hand over a room key, take a payment. That clerk cannot look up an employee's payroll record, cannot issue a master key, and cannot let a guest wander into the staff-only areas. The narrowness isn't a bug in the guest desk's design — it's the entire point of having a separate desk. A guest-facing desk with the same privileges as the staff desk would be a security incident waiting to happen.

An **external tenant** in Microsoft Entra External ID is that guest wing. It has its own address — literally a different hostname than the one you'd use for employee sign-in — and everything you register inside it inherits a narrower, guest-appropriate set of defaults. In the previous lesson you learned that choosing "external tenant" versus "workforce tenant" is a decision made once, at creation time, like deciding which wing of the building you're building. This lesson is about what happens once you're standing in that wing and you want to register an application: which door it can use, what identity it's allowed to claim, and what it's allowed to ask for.

The single most consequential fact in this lesson is the address of the front desk itself — the **authority host**. Get this wrong and nothing else in the chapter matters, because every symptom downstream (failed logins, confusing token errors, broken single sign-on) traces back to a client that walked up to the wrong door.

---

## What's actually happening

### The authority host: `<tenant-name>.ciamlogin.com`

Every OAuth2/OIDC client needs to know one thing before it can do anything else: where to send the user to sign in, and where to exchange a code for tokens afterward. That location is the **authority** — the base URL the client is configured to trust.

For an external tenant, the authority is always of the form:

```
https://<tenant-name>.ciamlogin.com/<tenant-id>/
```

This is a distinct host from the two other Microsoft identity authorities you may already know or discover while reading around this topic:

- **`login.microsoftonline.com`** — the workforce authority. This is what employee-facing, internal-app sign-in uses. It is *not* the external tenant's authority, even though it is often the first thing people paste in out of habit because it's the one they've used before.
- **`<tenant>.b2clogin.com`** — the old Azure AD B2C authority. If you or a teammate has prior B2C experience, this is the host your fingers will type by muscle memory. It is a different product, and it is not the host an external tenant uses.

Microsoft's documentation is explicit that apps in external tenants must **always** use the `ciamlogin.com` form — not "usually," not "unless you have a reason." There is no supported configuration where an external tenant's app is meant to authenticate against `login.microsoftonline.com` or `b2clogin.com`.

Why does this matter so much for a "beginner" lesson? Because the failure mode when you get it wrong is *not* a clean, obvious error like "wrong hostname, please fix." Depending on exactly how you got it wrong, you can get anything from a generic sign-in page that looks plausible but belongs to the wrong product, to a redirect mismatch, to a token that validates against the wrong metadata later on (a problem you'll meet properly in the tokens lesson). The authority host is the root of the whole trust chain. If the root is wrong, everything built on it is unreliable in ways that are easy to misdiagnose as some other bug.

### Why the SSO cookie makes this worse than a typo

There's a second reason the authority host deserves this much attention: **the single sign-on session cookie is set on the authority host itself** — either the default `ciamlogin.com` host or, if you've configured one, a **custom URL domain** you own. That cookie is what lets a user who already signed into App A skip re-entering credentials when they open App B, as long as both apps point at the same authority.

If your apps don't consistently point at the exact same URL domain — say, one app uses the default `ciamlogin.com` host and another was configured (correctly, for its own purposes) against a custom domain you set up later — the SSO cookie set by one authority is invisible to the other. The user gets prompted to sign in again, and it looks like a broken feature rather than what it actually is: two apps quietly talking to two different front doors that don't share a cookie jar. The documentation's warning here is blunt: use a **single** URL domain across your app estate, or SSO breaks. This isn't a performance optimization you can defer — it's a decision that has to be made consistently across every app you register in this tenant, from day one.

### The forced account type: single-tenant, no exceptions

When you register an app in a workforce tenant, the portal offers you a menu of account-type choices: single tenant, multi-tenant, multi-tenant plus personal Microsoft accounts, personal accounts only. That menu is a real decision workforce developers make, because a workforce app might genuinely need to accept sign-ins from other organizations' Entra tenants.

In an external tenant, that menu effectively collapses to one option: **"Accounts in this organizational directory only (single tenant)."** Multi-tenant and personal-Microsoft-account options are not offered as choices for apps registered in an external tenant. If you've registered apps in a workforce tenant before, this is the moment that catches people off guard — they go looking for the multi-tenant checkbox out of habit and it simply isn't there for this scenario.

The reason this makes sense once you think about it: an external tenant already *is* the "let outsiders in" scenario. Its entire purpose is publishing apps to consumers or business customers who have no organizational relationship with you at all — they're not "another tenant's employees," they're the general public or your business customers, and they get there through the user flows and identity providers you configure (covered in the next lesson), not through the multi-tenant federation mechanism workforce apps use. Multi-tenant account types solve a *different* problem — one org's app accepting sign-in from another org's directory — and that problem doesn't exist in the external-tenant world, so the option isn't there to select.

### The platforms you can register

An app registration in an external tenant supports these platform types:

- **Public client (mobile/desktop)** — apps that cannot securely hold a secret, like a native mobile app or desktop app.
- **Web** — traditional server-rendered or confidential web apps that can hold a client secret or certificate.
- **SPA (single-page application)** — browser-based JavaScript apps using authorization code with PKCE.
- **Native authentication** — a mobile- and SPA-specific configuration that lets the app build fully custom in-app sign-in UI instead of redirecting to a browser. You'll meet this properly in the extensibility lesson later in the ladder; for now, just know it's a platform option that exists specifically for external tenants and has its own extra configuration switches beyond picking the platform.

There's no "desktop app with implicit grant" surprise menu, no exotic platform types left over from older product generations. The list is short and each entry maps to a real client shape you're likely to actually be building.

### The permission surface: deliberately starved, on purpose

This is the part that trips up engineers coming from workforce Entra ID the hardest, because workforce habits train you to reach for Microsoft Graph scopes freely — `Directory.Read.All`, `User.ReadWrite.All`, whatever the feature seems to need — and consent your way through it.

In an external tenant, the available API permissions for an app registration are restricted to:

- Microsoft Graph **`offline_access`**
- Microsoft Graph **`openid`**
- Microsoft Graph **`User.Read`**
- Delegated permissions you've defined on your **own APIs** ("My APIs" — the custom scopes you expose from your own backend's app registration)

That's the entire menu. You cannot add arbitrary Microsoft Graph scopes to a customer-facing app registration in an external tenant, because the whole point of an external tenant is that the people signing in are not organizational members whose directory data you have any business reading. A consumer signing up for your product has no "manager," no "department," no group memberships in *your* org's sense — pulling broad Graph scopes for that identity doesn't make sense architecturally, and the portal doesn't offer you the option to try.

There's a consent detail worth internalizing here too: only an **admin** can consent to permissions on behalf of the organization for these apps — there's no path where an individual signing-in consumer grants your app broad directory access the way a workforce user might consent to a scope for themselves. This closes off a whole category of accidental over-permissioning that's common in workforce app registrations.

The practical rule this produces: **if a feature idea requires more than `offline_access`, `openid`, `User.Read`, and your own API's scopes, the feature needs to be built as your own API with your own delegated scopes — not solved by reaching for more Graph.** That's not a limitation to work around; it's the platform telling you where the boundary of "identity platform" ends and "your product's backend" begins.

### The administrative role: Cloud Application Administrator

The role used to administer apps in external tenants is **Cloud Application Administrator**. If you're setting up who on your team is allowed to create and manage these app registrations, that's the role to reach for — not Global Administrator by default, and not the Application Administrator role you might expect by analogy if you've only worked in workforce tenants before.

### Hard numeric caps worth memorizing now

Two limits are small enough, and common enough to bump into, that they're worth knowing before you start clicking around the portal rather than discovering them mid-project:

- **100 redirect URIs per app** — plenty for normal use (dev, staging, prod, a few preview environments), but if your team is dynamically registering a redirect URI per feature-branch preview deployment, you will eventually hit this ceiling and need a different strategy (a single shared redirect URI with app-side routing, for instance).
- **Exactly 1 sign-out URL per app** — not "up to N," exactly one. If your app has multiple front-end surfaces (say, a marketing site and a logged-in app on different origins) and each wants its own post-logout destination, you cannot register a URL per surface. You register one app-registration-level sign-out URL and your own app logic has to route from there if needed.

Both of these are the kind of limit that's invisible until the day it isn't, and by then it's a mid-project surprise instead of a design input.

### Putting the whole picture together

Here's the shape of the decision path you actually walk through when registering an app in an external tenant. Notice how few real forks there are — most of the "decisions" are actually just facts you record, because the portal has already made the choice for you.

```mermaid
flowchart TD
    A["Register a new app in the external tenant"] --> B{"What kind of client is this?"}
    B -->|"Mobile / desktop"| C["Platform: Public client"]
    B -->|"Server-rendered / confidential"| D["Platform: Web"]
    B -->|"Browser-based JS app"| E["Platform: SPA"]
    B -->|"Wants fully custom in-app UI"| F["Platform: Native authentication<br/>(mobile or SPA only)"]

    C --> G["Account type"]
    D --> G
    E --> G
    F --> G

    G["Account type offered:"] --> H["Accounts in this organizational<br/>directory only (single tenant)<br/><i>the only option — no multi-tenant,<br/>no personal MSA</i>"]

    H --> I{"What API permissions<br/>does this app need?"}
    I -->|"Sign the user in, read basic profile"| J["Microsoft Graph:<br/>offline_access, openid, User.Read"]
    I -->|"Call your own backend"| K["Delegated scopes on<br/>your own 'My APIs'"]
    I -->|"Broad directory data<br/>(users, groups, tenant admin)"| L["Not available here —<br/>this belongs to a workforce tenant,<br/>not this app registration"]

    J --> M["Admin consent required"]
    K --> M
    M --> N["App registered:<br/>up to 100 redirect URIs,<br/>exactly 1 sign-out URL,<br/>managed by Cloud Application Administrator"]
```

The takeaway from this diagram isn't the branches — it's the destination. No matter which platform you started from, you land on the same forced single-tenant account type and the same starved permission menu. That convergence is the design: the platform is telling you, structurally, that this is not the place to build anything that behaves like a workforce integration.

### Watching the wrong-authority failure happen

The other diagram worth internalizing is what happens when a client is configured against the wrong authority host — because you will, at some point, either do this by accident or (better) do it on purpose as an exercise, and it helps enormously to have already pictured where in the flow it breaks.

```mermaid
sequenceDiagram
    participant U as User's browser
    participant C as Your client app
    participant W as login.microsoftonline.com<br/>(workforce authority — wrong)
    participant X as tenant-name.ciamlogin.com<br/>(external tenant authority — right)

    Note over C: Misconfigured authority,<br/>points at the workforce host
    C->>U: Redirect to /authorize on W
    U->>W: GET /authorize with your tenant/app IDs
    W-->>U: Error — app or tenant not found here,<br/>or an unfamiliar sign-in surface
    Note over U,W: The failure looks like a tenant<br/>or app-registration problem,<br/>not "wrong host"

    Note over C: Corrected authority,<br/>points at the ciamlogin host
    C->>U: Redirect to /authorize on X
    U->>X: GET /authorize with your tenant/app IDs
    X-->>U: Correct user flow renders,<br/>configured sign-in experience appears
    U->>X: Credentials or federated sign-in
    X-->>U: Redirect back with authorization code
    U->>C: Delivers code to your registered redirect URI
```

The point this diagram is trying to make visible: the failure from a wrong authority doesn't announce itself as "you typed the wrong hostname." It shows up as something that *looks* like it could be a dozen other problems — an app-not-found error, a tenant mismatch, a sign-in page that doesn't match what you configured. That's exactly why the workflow below has you deliberately break this on purpose: so the error text is something you *recognize* on sight the first time it happens for real, instead of something you spend an hour debugging from the wrong end.

### The shape of what you're creating

One more way to see the same set of constraints: as a data model. A tenant has app registrations; each app registration has redirect URIs, a set of exposed/consumed scopes, and — the cardinality that trips people up — exactly one sign-out URL, not a collection of them.

```mermaid
erDiagram
    EXTERNAL_TENANT ||--o{ APP_REGISTRATION : "contains"
    APP_REGISTRATION ||--|{ REDIRECT_URI : "up to 100"
    APP_REGISTRATION ||--o{ API_PERMISSION : "openid, offline_access,<br/>User.Read, or own API scopes"
    APP_REGISTRATION ||--|| SIGN_OUT_URL : "exactly 1"
    APP_REGISTRATION }o--|| ACCOUNT_TYPE : "forced to<br/>single-tenant"
    APP_REGISTRATION ||--o| NATIVE_AUTH_CONFIG : "optional, mobile/SPA only"

    EXTERNAL_TENANT {
        string authorityHost "tenant-name.ciamlogin.com"
        string tenantId
    }
    APP_REGISTRATION {
        string platform "public client, web, SPA"
        string adminRole "Cloud Application Administrator"
    }
    REDIRECT_URI {
        string url
    }
    API_PERMISSION {
        string scope
        string consentType "admin only"
    }
    SIGN_OUT_URL {
        string url
    }
    ACCOUNT_TYPE {
        string value "single-tenant only"
    }
```

The `||--||` on `SIGN_OUT_URL` versus the `||--|{` on `REDIRECT_URI` is doing real work in that diagram — it's the same distinction the numeric caps above are making in prose: one of these things is a small bounded collection you get some room to work with, and the other is a single fixed slot with no plural form.

---

## The workflow (copy this)

This is a hands-on sequence. Follow it in order — the deliberate-failure step in the middle is not optional filler, it's the part of the lesson that makes the authority-host fact permanent rather than something you'll forget under pressure three weeks from now.

### Step 1 — locate your external tenant and its authority host

In the Entra admin portal, switch into (or create, if you haven't already from the previous lesson) your external tenant. Find the tenant's domain name — this is the `<tenant-name>` portion of the authority. Write down the full authority you expect to use:

```
https://<tenant-name>.ciamlogin.com/<tenant-id>/
```

Confirm the tenant ID (a GUID) from the tenant's overview page. Keep both values somewhere you'll paste them from — you're about to use them twice, once wrong and once right.

### Step 2 — register the app registration

Create a new app registration inside the external tenant. Choose the platform that matches something you'd actually build — SPA is a reasonable default for this exercise since it's easy to test in a browser.

Notice, and write down, what the portal does *not* offer you:

- No multi-tenant account-type option. Confirm the account type is fixed to "Accounts in this organizational directory only (single tenant)."
- No broad Graph permission picker. Look at the API permissions blade and confirm the available Microsoft Graph scopes are limited to `offline_access`, `openid`, and `User.Read`, plus anything you've exposed yourself under "My APIs."

### Step 3 — configure a redirect URI and confirm the sign-out URL is singular

Add a redirect URI appropriate to your platform (for a SPA, typically a `http://localhost:<port>` value for local testing, or your real app's callback path). Then find the sign-out URL field and confirm there is exactly one slot for it — not a list.

### Step 4 — build a minimal client pointed at the correct authority

Using whatever client library or even a raw browser URL you're comfortable with, construct an authorization request against:

```
https://<tenant-name>.ciamlogin.com/<tenant-id>/oauth2/v2.0/authorize
    ?client_id=<your app's client ID>
    &response_type=code
    &redirect_uri=<the redirect URI you registered>
    &scope=openid offline_access
```

(This lesson is not teaching PKCE or the full authorization-code mechanics — that's [web-auth](../../web-auth/_index.md)'s job. The goal here is just to see the correct authority successfully hand you a sign-in surface.)

Confirm you land on a sign-in experience that belongs to your tenant.

### Step 5 — deliberately break it: point at the wrong authority

Now take the *exact same request* and change only the host, swapping in the workforce authority:

```
https://login.microsoftonline.com/<tenant-id>/oauth2/v2.0/authorize
    ?client_id=<your app's client ID>
    &response_type=code
    &redirect_uri=<the redirect URI you registered>
    &scope=openid offline_access
```

Run it. Record, verbatim, exactly what you see — the error text, the URL you land on, whatever page or message appears. Do not paraphrase it from memory later; copy the actual text now, because the value of this step is having a real specimen of the failure to compare against next time something breaks and you're not sure if it's an authority problem.

### Step 6 — repeat with the B2C-style host, if you have one to test against

If you have (or can construct) a `<tenant>.b2clogin.com`-style URL, try the same substitution there too. You're building a small personal library of "this is what the wrong-door error looks like" so that the next time a teammate pastes a stack trace at you, you recognize the shape immediately instead of starting a debugging session from zero.

### Step 7 — write down the constraint summary

Before moving to the next lesson, write out, in your own words, the full list of things this tenant forced on you: the authority host format, the account type, the platform you chose, the exact permission list you were offered, the redirect URI cap, and the sign-out URL cardinality. You'll want this list fresh in your head for the user-flow lesson next, where you'll associate this app registration with an actual sign-up/sign-in journey.

---

## Produce the artifact

Write a short reference card — a single page you'd actually pin above your desk or paste into your team's wiki — titled **"External Tenant App Registration: What's Fixed vs What You Choose."**

Split it into two columns:

**Fixed by the platform (no choice offered):**
- Account type
- Available Graph permissions
- Sign-out URL cardinality (exactly one)
- Admin-only consent

**You choose, within bounds:**
- Platform type (public client / Web / SPA / native auth)
- Redirect URIs (up to 100)
- Your own API's delegated scopes

Below the table, in your own words and without looking back at this lesson, write the one-paragraph answer to: *"Why does an external tenant's app registration have fewer options than a workforce tenant's, and why is that a feature rather than a limitation?"*

Then paste in the verbatim error text you captured in Step 5 of the workflow, labeled clearly as "what the wrong authority looks like." This is the part of the artifact that pays for itself the first time a real bug looks like it.

---

## Pitfalls

### Pitfall 1: Pasting `login.microsoftonline.com` out of muscle memory

**Symptom:** You've configured workforce apps before, your fingers type `login.microsoftonline.com` without thinking, and the failure you get back doesn't obviously say "wrong host" — it can look like an app-not-found error, a tenant mismatch, or an unfamiliar sign-in page.

**Fix:** Make the authority a named constant in your codebase, set once, computed from `<tenant-name>.ciamlogin.com`, and never typed inline at each call site. If you did the deliberate-failure exercise above, you now have your own reference specimen of this error to compare against.

### Pitfall 2: Bringing B2C authority habits into an external tenant

**Symptom:** You or a teammate has prior Azure AD B2C experience and reaches for `<tenant>.b2clogin.com`, or goes looking for a custom-policy-style host pattern. External ID is a different product from B2C even though both are Microsoft CIAM offerings — see the previous lesson for the full contrast.

**Fix:** Treat the two products as having genuinely separate authority conventions, not variations on a theme. If your team is running both an old B2C tenant and a new external tenant during a migration, keep the two authority hosts in clearly separately named config, not as two values of the "same" setting.

### Pitfall 3: Mixing the default `ciamlogin.com` host with a custom URL domain across apps

**Symptom:** SSO silently fails between two of your own apps — a user who's already signed into App A gets prompted to sign in again on App B, even though both apps are in the same tenant and both work fine individually.

**Fix:** Confirm every app in your estate points at the *exact same* URL domain — either all on the default `ciamlogin.com` host, or all on the same custom URL domain if you've configured one. This is a cross-app configuration discipline, not a per-app setting you can decide independently each time.

### Pitfall 4: Looking for a multi-tenant checkbox that isn't there

**Symptom:** You go into the account-type selector expecting the familiar workforce menu (single tenant / multi-tenant / multi-tenant plus personal accounts) and can't find the option you want, and start wondering if you're missing a permission or a preview feature toggle.

**Fix:** There's nothing to find — external-tenant app registrations are always single-tenant, full stop. If your product genuinely needs to accept sign-ins from other organizations' directories, that's a workforce-tenant B2B scenario, not something you solve inside an external tenant's app registration.

### Pitfall 5: Reaching for broad Graph scopes because that's the workforce habit

**Symptom:** A feature seems to call for a Graph permission beyond `offline_access`, `openid`, or `User.Read` — say, something that sounds like it needs directory read access — and the portal simply doesn't offer it as an option, or an admin-consent request goes nowhere because there's no matching permission to grant.

**Fix:** Recognize this as a signal, not a bug to route around. The feature almost certainly belongs in your own backend, exposed as a delegated scope under "My APIs," rather than as a Graph permission on the customer-facing app. Redesign the feature around your own API surface.

### Pitfall 6: Registering a redirect URI per ephemeral environment until you hit 100

**Symptom:** A CI/CD pipeline that spins up a preview deployment per pull request, each with its own redirect URI, works fine for months and then starts failing registration calls once the count creeps toward the 100 cap — often because old, unused preview URIs were never cleaned up.

**Fix:** Either prune stale redirect URIs as part of your pipeline's teardown step, or (more robust) use a single stable redirect URI with app-side routing/state to distinguish environments, rather than registering a new one per ephemeral deployment.

### Pitfall 7: Assuming each front-end surface can have its own sign-out URL

**Symptom:** You have, say, a marketing site and a logged-in dashboard on different origins, and you try to configure a sign-out URL for each — only to find the field accepts a single value.

**Fix:** Register the one sign-out URL the app registration allows, and if you need different post-logout destinations for different surfaces, handle that branching in your own app logic downstream of that single URL, not in the app registration.

---

## Terms used

**Authority (authority host)**
The base URL an OAuth2/OIDC client is configured to trust for authentication — where it sends the user to sign in and where it exchanges codes for tokens. For an external tenant this is always `<tenant-name>.ciamlogin.com`.

**External tenant**
The Microsoft Entra External ID tenant configuration used exclusively for publishing apps to consumers or business customers — the CIAM scenario. Chosen at tenant creation and not a later toggle (covered in the previous lesson).

**Workforce tenant**
The tenant configuration for employees and internal apps, admitting external partners as guests via B2B collaboration. Its authority is `login.microsoftonline.com`, distinct from an external tenant's.

**Azure AD B2C**
Microsoft's older CIAM product, still supported (see the previous lesson for its real support timeline), with its own distinct authority host, `<tenant>.b2clogin.com`.

**SSO session cookie**
The cookie that lets a user skip re-authenticating across apps that share the same trusted session. In an external tenant it is set on the `ciamlogin.com` host or on a configured custom URL domain — and only apps consistently pointed at that same host benefit from it.

**Custom URL domain**
An alternative hostname you configure and control, used in place of the default `ciamlogin.com` host, so that the authority (and its SSO cookie) lives under your own domain. Mechanics not covered in depth here; treat as a known feature whose specifics are out of scope for this lesson.

**Account type (single-tenant)**
The scope of who can sign into an app registration. External-tenant app registrations are always fixed to "Accounts in this organizational directory only (single tenant)" — multi-tenant and personal-Microsoft-account options are not offered.

**Platform (app registration platform type)**
The client shape you're registering: public client (mobile/desktop), Web, SPA, or native authentication (mobile/SPA only). Determines which authentication flows and configuration options apply to the registration.

**Native authentication**
A platform option, available only in external tenants, letting mobile and SPA apps build fully custom in-app sign-in UI instead of redirecting to a browser-hosted sign-in page. Covered in depth in the extensibility lesson later in the ladder.

**API permission (scope)**
A specific capability an app requests consent for. In an external tenant, limited to Microsoft Graph's `offline_access`, `openid`, and `User.Read`, plus delegated scopes you define on your own APIs ("My APIs").

**Admin consent**
Approval granted by an administrator on behalf of the organization for an app's requested permissions. In external tenants, only admins — not individual signing-in users — grant this consent.

**Cloud Application Administrator**
The Entra role used to administer app registrations in external tenants.

**Redirect URI**
A URL the authorization server is permitted to send the user back to after sign-in, carrying the authorization code. External-tenant app registrations support up to 100 per app.

**Sign-out URL**
The URL the app registration is configured to redirect to after sign-out. External-tenant app registrations support exactly one per app.

---

## Going deeper

**On this rung's mechanics:**
- Once you've done the deliberate wrong-authority exercise, do it again but this time vary only the tenant ID (leave the host correct). Compare the resulting error text to the wrong-host error from Step 5 of the workflow. Learning to distinguish "wrong host" errors from "wrong tenant ID, right host" errors by eye is a genuinely useful diagnostic skill, and the two failure shapes are not identical.
- Look at the app registration's manifest/JSON view in the portal (if available in your tenant) after you've created it. Seeing the account-type and platform fields represented as raw configuration values — rather than just portal checkboxes — makes the "there is no multi-tenant option" fact concrete rather than something you take on faith.
- If your organization has both a workforce tenant and an external tenant, register a trivial test app in each and place the two authority URLs side by side. The visual contrast between `login.microsoftonline.com/<tenant-id>` and `<tenant-name>.ciamlogin.com/<tenant-id>` is worth having burned into memory before you're debugging a real incident at 11pm.

**On the permission-surface boundary:**
- If you're not yet sure where the line between "identity platform's job" and "your product's backend's job" falls, sketch your product's feature list and mark each feature as either "needs a claim in the token" or "needs data from somewhere else." Features in the second bucket are exactly the ones that belong behind your own API's delegated scopes rather than behind an expanded Graph permission request that the external tenant won't offer you anyway.

**Bridge to rung 3:**
The app registration you built here has no sign-in experience attached to it yet — you exercised the `/authorize` endpoint directly in the workflow above, but a real user needs an actual sign-up/sign-in journey: what identity providers appear, what fields are collected, how branding looks. That journey is a **user flow**, and the next lesson teaches how you configure one — and, just as importantly, why there is no XML policy engine underneath it to hand-author instead. Keep the constraint list you wrote in Step 7 close by; you'll be associating this exact app registration with the user flow you build next.

---

**See also:** [L01 — Two Products, One Platform](./L01-workforce-vs-external-tenants.md) · [L03 — User Flows](./L03-user-flows-signup-signin.md) · [Concepts](../concepts.md) · [web-auth](../../web-auth/_index.md)
