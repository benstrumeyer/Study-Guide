# User Flows: Sign-Up and Sign-In You Configure, Not Code

> The configured journey model, and the disappearance of the Identity Experience Framework and XML custom policies.

**Tier:** Novice
**Lesson handle:** Build a sign-up/sign-in user flow, associate an app with it, run sign-up, sign-in, and password reset end to end, and classify every screen element as configurable, brandable, or fixed.

---

## Intuition

Picture two different jobs: an architect designing a building, and a tenant fitting out a rented office suite.

The architect gets a blank lot. She decides where the load-bearing walls go, how the plumbing routes through the floors, how the electrical panel connects to every outlet, how the stairwells are laid out. If she wants a new door where there wasn't one, she can put it there — she is authoring the structure itself, down to the framing.

The tenant gets a suite that already has walls, plumbing, wiring, and a fixed set of possible door locations chosen by the building's original architect. The tenant picks paint colors, furniture, where the reception desk sits, which of the pre-cut door openings gets a door installed and which stays a wall. The tenant *cannot* move a load-bearing wall, no matter how much the layout would improve with one moved. If the suite's structure genuinely does not support what the tenant wants, the tenant's options are: live with it, ask the building for an addition (if the building offers one), or find a different building.

Azure AD B2C put you in the architect's position. It gave you the **Identity Experience Framework (IEF)** — an XML-based orchestration engine where you wrote out, step by step, exactly what happens during sign-up or sign-in: which claims get collected, in what order, which external system gets called to validate an email, what transformation happens to a claim before it's stored, which alternate path fires if a user chooses "forgot password" instead of "sign in." You were authoring the structure. If you wanted a step nobody had thought to expose in the UI, you wrote the orchestration step yourself.

An external tenant in Microsoft Entra External ID puts you in the tenant's position. You get **user flows** — pre-built, wizard-configured sign-up, sign-in, and password-reset journeys where you choose from a fixed menu of options: which identity providers appear on the sign-in page, which attributes get collected during sign-up, what the pages look like, and which applications are allowed to use this flow. You are decorating and configuring a structure Microsoft already built and already tested. You cannot see the framing, and you cannot add a room the floor plan doesn't have.

This lesson has one central job: get you comfortable living in the tenant's position instead of the architect's, because that shift in what's possible — and where you go when something isn't possible — governs everything from here forward in this guide. If you keep reaching for "I'll just edit the orchestration XML" and that door doesn't exist, you'll spend hours looking for it. Better to know now: it isn't there, on purpose, and the replacement mechanism (a very different one, covered at rung 8) exists for the narrow set of cases the menu genuinely can't cover.

---

## What's actually happening

### The user flow as the entire authoring surface

A **user flow** is a single configured object that defines one journey type — most commonly a combined **sign-up and sign-in** flow, sometimes a separate **password reset** flow. When you create one, you make four kinds of choices, and only four:

1. **Identity providers.** Which ways can someone prove who they are on this flow's page? Local email/password, email one-time passcode, or a federated identity provider (Google, Facebook, Apple, another Microsoft Entra tenant, a generic OIDC or SAML provider you've wired up separately). You check boxes; you do not write sign-in logic.

2. **Attributes collected at sign-up.** Which fields does the sign-up form ask for — display name, a custom attribute like "company size," a required terms-of-use checkbox? You pick from your tenant's defined attributes (built-in ones plus any custom directory extension attributes you've created) and mark each as required or optional on this flow.

3. **Branding.** Background image, logo, background color, and layout choices for the pages this flow renders — sign-in, sign-up, password reset, and related screens. This is company-identification work, not interaction-design work: you are skinning fixed page templates, not laying out new ones.

4. **Application association.** Which app registrations are allowed to send users through this particular flow. A tenant can have more than one user flow — for instance, a consumer-facing flow with social login and a business-customer flow with only email/password — and each app registration points at exactly the flow it should use.

That's the whole surface. There is no fifth category where you write a step. If a requirement doesn't map onto providers, attributes, branding, or app association, it does not belong to the user flow — it belongs somewhere else in the platform (a Conditional Access policy, a custom authentication extension, your own application code) or it is not currently possible in an external tenant at all. Learning to sort a requirement into the right bucket immediately, instead of hunting through the user-flow UI for a setting that isn't there, is the actual skill this lesson is teaching.

### The discontinuity: there is no Identity Experience Framework here

This is worth stating as bluntly as the grounding material states it, because it is the single biggest architectural break between Azure AD B2C and Entra External ID, and getting it wrong costs the most time.

**The Identity Experience Framework and its XML custom policies do not exist in external tenants.** Concretely, that means none of the following are present, findable, or reachable in any menu, no matter how long you look:

- No `TrustFrameworkBase.xml` or `TrustFrameworkExtensions.xml` to upload, inherit from, or edit.
- No **orchestration steps** — the ordered list of "do this, then this, then this" that a B2C custom policy strings together.
- No **claims-transformation DSL** — the declarative language B2C used to reshape a claim (splitting a full name into first/last, normalizing a phone number, computing a derived value) before it landed in a token or the directory.
- No **technical profiles** — B2C's reusable building blocks that described how to talk to a claims provider, a REST API, or a claims exchange, chained together into a policy.

If your prior experience is B2C, this is the point where your reflex — "I'll open the policy XML and add a step" — needs to be retired entirely, not adapted. There is no XML to open. The mental model to replace it with is: **the journey is a fixed, Microsoft-authored flow through a small number of well-tested screens, and the only things you control are which screens/providers are turned on, which fields those screens ask for, and how they're skinned.** Anything beyond that fixed shape is not a "harder version of configuring a user flow" — it's a different kind of work entirely, using **custom authentication extensions**, which hook into specific *events* in the flow (like "right before the token is issued") with a REST call rather than reshaping the flow's internal steps. That mechanism has real teeth — hard timeouts, retry limits, a shared rate budget across the whole tenant — and it's the subject of a later rung in this guide. The reason to plant this fact now, at the very first lesson that touches the login journey, is that every later idea about extending or customizing behavior needs to route through "is this an event I can hook" rather than "is this a step I can insert," and that reflex only forms if you retire the XML mental model here, before you've built habits around it.

One consequence worth internalizing early: because there's no orchestration DSL, there's also no place to chain together an arbitrary sequence of external validation calls, claims exchanges, and conditional branches the way a sprawling B2C policy could. If a requirement genuinely needs that kind of multi-step orchestration — "call system A, transform the result, conditionally call system B, merge the claims, then continue" — that is very likely a requirement an external tenant's user flow cannot satisfy on its own, and it belongs on the list of things to escalate to a product conversation, not something to solve by digging deeper into flow configuration.

### The "Stay signed in?" prompt — a small case study in where knobs live now

Here's a concrete, easy-to-verify example of the same lesson at smaller scale, and it's worth internalizing early because it trips people up in QA constantly.

When a user signs in through an external tenant, they will — by default — see a **"Stay signed in?"** prompt after entering credentials, asking whether to keep them signed in on that device. If you come from a workforce-tenant background, you may recall a tenant-level toggle that turns this kind of prompt on or off directly. That toggle's equivalent does not exist for external tenants. The only lever you have is the **persistent browser session** Conditional Access session control. Turning that control on or off (as part of a Conditional Access policy scoped to your external-tenant apps) is what changes or suppresses the prompt — not a setting inside the user flow itself, and not a tenant-wide switch.

This is a miniature version of the whole lesson: fewer knobs exist than you might expect from prior experience, and the knobs that do exist often live in a different subsystem than the one you'd instinctively check first (Conditional Access, not the user flow editor). Get used to asking "which subsystem actually owns this" before you go looking for the setting.

### Configurable, brandable, and fixed — the three buckets

To make "sort the requirement" concrete, use three buckets when you look at any element on a sign-up, sign-in, or password-reset screen:

- **Configurable** — you turn it on or off, or set its value, through the user flow's settings. Examples: whether Google appears as a sign-in option, whether "company name" is collected at sign-up and whether it's required, which attributes flow into the token.
- **Brandable** — the element exists in every flow and you cannot remove it or change its behavior, but you can restyle its appearance. Examples: the logo in the header, the background image, the button color scheme.
- **Fixed** — present, laid out, and worded by Microsoft, with no configuration or branding surface exposed at all. Examples: the wording and layout of the "Stay signed in?" prompt itself (its *appearance* is fixed even though whether it appears is configurable elsewhere via Conditional Access), the general page structure and field-ordering conventions, the underlying validation error messages for things like "password too short."

Every element you encounter on these screens sorts cleanly into one of the three. Getting fast at this sort is exactly what turns "I want to change X" into either a five-minute settings change or an immediate, correct escalation instead of an hour of searching.

```mermaid
flowchart TD
    A["I want to change X<br/>in the login journey"] --> B{"Is X a provider,<br/>a collected attribute,<br/>or which app uses this flow?"}
    B -->|Yes| C["User flow setting<br/>— configure it directly"]
    B -->|No| D{"Is X a visual element<br/>— logo, color, background?"}
    D -->|Yes| E["Branding setting<br/>on the user flow"]
    D -->|No| F{"Is X a security/session<br/>behavior like the<br/>Stay-signed-in prompt?"}
    F -->|Yes| G["Conditional Access<br/>session control<br/>— not the user flow"]
    F -->|No| H{"Is X logic tied to a<br/>specific event, e.g.<br/>right before token issuance?"}
    H -->|Yes| I["Custom authentication<br/>extension — later rung,<br/>hard timeout + rate limits"]
    H -->|No| J["Not currently expressible<br/>as a step or orchestration —<br/>this is not a 'dig deeper' problem,<br/>there is no XML to open"]
```

### Walking the actual journey

A user flow, once built and associated with an app, produces a real end-to-end journey a real person walks through. Concretely, for a combined sign-up/sign-in flow:

1. The user lands on the sign-in page (branded, with whichever providers you enabled visible as buttons or a local email/password form).
2. If they're new, they choose "sign up" (or, in a fully unified flow, the same entry point detects a new email and routes them into sign-up automatically).
3. Sign-up collects whichever attributes you configured as required or optional, in the fixed layout the flow provides.
4. The account is created, and the user is signed in — receiving tokens back at their application's redirect URI.
5. On a later visit, the same user enters credentials (or picks a federated provider), and — depending on your Conditional Access configuration — sees the "Stay signed in?" prompt.
6. If they've forgotten their password, "forgot password" routes them into a separate password-reset journey: verify identity via email OTP or SMS, set a new password, and return to sign-in.

Every one of those steps is a screen Microsoft built, tested, and maintains. Your entire job as the flow's author is deciding which providers are present at step 1, which fields appear at step 3, whether step 5's prompt shows given your Conditional Access policy, and how every one of these screens is skinned. None of it is a step you wrote.

```mermaid
stateDiagram-v2
    [*] --> SignInPage
    SignInPage: Sign-in page (branded)
    SignInPage --> SignUp: user selects "sign up"
    SignInPage --> Credentials: existing user enters credentials<br/>or picks federated provider
    SignInPage --> ForgotPassword: user selects "forgot password"

    SignUp: Sign-up form
    SignUp --> AttributeCollection: configured attributes,<br/>required/optional per flow
    AttributeCollection --> AccountCreated
    AccountCreated --> TokensIssued

    Credentials --> StaySignedIn: shown by default
    StaySignedIn: "Stay signed in?" prompt
    StaySignedIn --> TokensIssued: only suppressed by<br/>Persistent browser session<br/>Conditional Access control

    ForgotPassword: Password reset flow
    ForgotPassword --> VerifyIdentity
    VerifyIdentity: verify via email OTP or SMS
    VerifyIdentity --> SetNewPassword
    SetNewPassword --> SignInPage

    TokensIssued --> [*]
```

### Side by side: what actually changed from B2C

It helps to see the two models next to each other rather than as a list of missing features, because the external-tenant model is not "B2C with pieces removed" — it's a different shape of system with a different, narrower extensibility mechanism bolted onto it.

```mermaid
flowchart LR
    subgraph B2C["Azure AD B2C — Identity Experience Framework"]
        direction TB
        B1["TrustFrameworkBase.xml +<br/>TrustFrameworkExtensions.xml"]
        B2["Orchestration steps<br/>— you author the sequence"]
        B3["Technical profiles<br/>— reusable claims-exchange blocks"]
        B4["Claims-transformation DSL"]
        B1 --> B2 --> B3 --> B4
        B4 --> B5["Arbitrary custom journeys,<br/>high complexity ceiling,<br/>high authoring burden"]
    end

    subgraph EXT["External tenant — User flows + extensions"]
        direction TB
        E1["User flow: pick providers,<br/>attributes, branding, app association"]
        E2["Fixed, Microsoft-authored<br/>screen sequence"]
        E3["Custom authentication extensions<br/>— REST hooks at specific events only"]
        E1 --> E2 --> E3
        E3 --> E4["Low authoring burden,<br/>hard limits on the escape hatch<br/>— 2000ms timeout, 1 retry,<br/>50 req/sec tenant-wide"]
    end
```

The right-hand box is not a subset of the left-hand box with a few boxes crossed out — it is a genuinely different architecture: configuration over a fixed shape, plus a narrow, budgeted event-hook escape valve, instead of a general-purpose orchestration engine you author from scratch. That's the trade Microsoft made in the redesign, and it's worth naming as a trade rather than a regression: it also means far less can go wrong inside the journey itself, because you're not authoring orchestration logic that can have bugs.

### What this means for how you'll work

Because the authoring surface is this narrow, the practical workflow for "customizing login" in an external tenant almost never looks like writing code. It looks like:

- Opening the user flow's settings and toggling providers or attributes.
- Opening the branding settings and uploading assets or setting colors.
- Deciding, for a genuinely novel requirement, whether it's a Conditional Access concern, a custom authentication extension concern (covered later), or something to push into your own application after the user already has a token.

The engineers who get frustrated fastest in this product are the ones still hunting for step 5 of a policy that no longer exists. The engineers who move fastest are the ones who, on hitting a wall, immediately ask "which of the four buckets — provider, attribute, branding, app association — does this belong to, and if none, which other subsystem owns it" rather than continuing to search the user-flow UI for a setting that was never going to be there.

---

## The workflow (copy this)

Use this sequence any time you stand up a new sign-up/sign-in experience, or extend an existing one.

1. **Decide how many flows you actually need.** One combined sign-up/sign-in flow per distinct audience (consumer vs. business customer, for example) is typical. Don't build more flows than you have genuinely distinct journeys — each flow is a separate thing to configure, brand, and keep in sync.

2. **Create the user flow and pick its identity providers.** Enable local email/password and/or email one-time passcode for a baseline. Add federated providers only for the ones you've actually set up (Google, Facebook, Apple, another Entra tenant, or a generic OIDC/SAML connection). Don't enable a provider you haven't wired up — it'll show a button that fails.

3. **Configure the attributes collected at sign-up.** Start minimal. Add only what you actually need at account-creation time; anything else belongs in your own application's profile data, not the directory (this becomes important at the token/claims rung later in the ladder). Mark each attribute required or optional deliberately — every required field is friction at sign-up.

4. **Apply branding.** Logo, background, colors. This is the "decorate the office suite" step — treat it as a checklist, not a design project, at this stage of the guide.

5. **Associate your application(s).** Point each app registration at the correct flow. If you have more than one flow (consumer vs. business), double-check each app points at the right one — this is an easy misconfiguration to miss because both flows will "work," just for the wrong audience.

6. **Check the Conditional Access policy governing this app for session behavior.** If you need to suppress or force the "Stay signed in?" prompt, this is done here — via the persistent browser session control — not in the user flow.

7. **Run all three journeys end to end, in a private/incognito browser window**, exactly as a real user would:
   - **Sign-up**: create a brand-new account through every provider you enabled.
   - **Sign-in**: sign out and sign back in with the account you just created.
   - **Password reset**: trigger "forgot password" and complete a full reset.

8. **Classify every screen element you saw.** For each element on each screen, write down whether it's configurable (you set this), brandable (you styled this), or fixed (Microsoft owns this, unconditionally). This is the actual deliverable of this lesson — see below.

9. **When you hit something you can't configure or brand,** route it through the flowchart above before assuming it's a bug or a hidden setting. Most of the time the honest answer is "not expressible here," and that's useful information, not a failure to find the right menu.

---

## Produce the artifact

Build one combined sign-up/sign-in user flow and one password-reset flow (or a unified flow that covers both, depending on what your tenant offers), associate a test application with it, and walk all three journeys — sign-up, sign-in, password reset — end to end in a private browser window.

Produce a written table with one row per distinct screen element you encountered. Example rows:

| Screen | Element | Bucket | Notes |
|---|---|---|---|
| Sign-in | Logo/background | Brandable | Set via branding settings |
| Sign-in | Google button | Configurable | Enabled as a federated provider |
| Sign-in | "Stay signed in?" prompt | Fixed wording, configurable presence | Presence controlled by Conditional Access, not the flow |
| Sign-up | "Company name" field | Configurable | Custom attribute, marked required |
| Sign-up | Password complexity rule text | Fixed | No setting found; standard platform copy |
| Password reset | OTP delivery choice | Configurable (within a fixed set) | Email OTP or SMS only — no other options exist |

The table should have at least one entry per screen for each journey (sign-up, sign-in, password reset), and at least one entry landing in each of the three buckets. If every row you write is "configurable," you have not looked hard enough at the fixed platform chrome around the flow; if every row is "fixed," you have not actually opened the flow's settings.

Finish with two or three sentences stating, in your own words, why there is no orchestration-step equivalent to add here — not "because it's missing," but *what specifically replaced it* and *where* multi-step, arbitrary custom logic would have to live instead if a real requirement needed it.

---

## Pitfalls

**1. Hunting for the policy XML.**
Searching tenant settings, app registration blades, or documentation for something resembling `TrustFrameworkExtensions.xml` or an orchestration-step editor.
*Fix:* Stop searching. It is not there by design. Reframe the requirement as provider/attribute/branding/app-association, or as a candidate for a custom authentication extension (later rung), or as something to solve in your own application after the token is issued.

**2. Assuming a workforce-tenant toggle exists for the "Stay signed in?" prompt.**
Looking for a simple on/off switch on the tenant or the user flow.
*Fix:* It's governed by the persistent browser session Conditional Access session control, scoped to your app. Configure it there.

**3. Treating branding settings as a place to add new fields or logic.**
Branding controls appearance only — logo, colors, background. It cannot add a field, reorder the form, or change validation behavior.
*Fix:* If the need is behavioral, it belongs in attribute configuration (for what's collected) or is genuinely not possible from the user flow at all.

**4. Building one giant user flow to serve every audience.**
Cramming every possible provider and attribute into a single flow "to be safe" produces a cluttered sign-up form and a sign-in page with too many options for any individual user's actual context.
*Fix:* Build one flow per genuinely distinct audience or product surface, and associate the right app registrations to each.

**5. Forgetting to associate the app with the flow, or associating it with the wrong one.**
The app will still authenticate against whatever flow it happens to be associated with, silently — there's no runtime error that says "wrong flow."
*Fix:* Verify the association explicitly after creating or changing a flow, and re-verify after adding a second flow to the tenant.

**6. Over-collecting attributes at sign-up "in case we need them later."**
Every required field is measurable sign-up friction, and the directory's per-attribute size limits (covered at a later rung) make it a poor place for anything beyond identity-relevant facts.
*Fix:* Collect only what you need at account-creation time. Everything else lives in your own application's data store, associated by the user's stable identifier.

**7. Testing only in an already-authenticated browser session.**
Testing sign-up in a tab where you're already signed in to a federated provider (Google, Microsoft) can mask real first-time-user friction and consent screens.
*Fix:* Always run the end-to-end walk in a fresh private/incognito window with no existing sessions.

**8. Concluding "not possible" too quickly, without checking Conditional Access or the extensibility mechanism.**
Some requirements that look impossible from inside the user flow editor are actually solvable elsewhere in the platform — session behavior in Conditional Access, event-scoped logic in a custom authentication extension.
*Fix:* Run the requirement through all four buckets (provider/attribute, branding, Conditional Access, extension) before declaring it genuinely unsupported.

---

## Terms used

- **User flow** — The configured object in an external tenant that defines a sign-up, sign-in, or password-reset journey: which identity providers appear, which attributes are collected, how pages are branded, and which applications may use it. The entire authoring surface for the login journey.

- **Identity Experience Framework (IEF)** — Azure AD B2C's XML-based orchestration engine for custom policies. Does not exist in external tenants.

- **Custom policy** — An Azure AD B2C artifact written as XML that defines orchestration steps, technical profiles, and claims transformations. Has no equivalent object in external tenants.

- **Orchestration step** — A single ordered step in a B2C custom policy's journey definition. External tenants have no concept of an orchestration step; the journey shape is fixed.

- **Technical profile** — A reusable B2C building block describing how to talk to a claims provider, REST API, or claims exchange, chained together inside a custom policy. No equivalent in external tenants.

- **Claims-transformation DSL** — B2C's declarative language for reshaping claims (splitting, normalizing, computing derived values) mid-journey. No equivalent in external tenants; any claim shaping happens through the more limited attributes-and-claims mechanism covered at a later rung.

- **Identity provider (IdP)** — A system a user can authenticate with on a sign-in page: local email/password, email one-time passcode, or a federated provider like Google or a generic OIDC/SAML connection.

- **Attribute** — A field collected about a user, either built-in or a custom directory extension attribute you've defined, configurable as required or optional per user flow.

- **Branding** — The visual customization surface on a user flow: logo, background image, colors, and layout choices for its fixed page templates.

- **App association** — The link between an app registration and the specific user flow it uses for authentication. A tenant can host multiple flows, each associated with different apps.

- **Persistent browser session (Conditional Access control)** — The session control that governs whether the "Stay signed in?" prompt appears and whether the resulting session persists across browser restarts. The only lever on that prompt's behavior in an external tenant.

- **Custom authentication extension** — An event-scoped REST hook (covered in depth at a later rung) that is the replacement extensibility mechanism for IEF: narrow, budgeted, and triggered at specific events rather than authoring an arbitrary orchestration sequence.

---

## Going deeper

Once the artifact above is done and you can sort any screen element into configurable/brandable/fixed without hesitation, push a little further before moving to the next rung:

**Build a second user flow deliberately.** Give it a different provider mix and a different set of required attributes than your first one, and associate a second test app with it. This makes the "one flow per audience" idea concrete instead of abstract, and it's the fastest way to catch yourself if you ever associate an app with the wrong flow later.

**Deliberately try to do something the flow can't do.** Try to make sign-up ask for two different pieces of information depending on which identity provider the user chose — a genuinely orchestration-shaped requirement. Confirm for yourself, hands-on, that there's no setting for it, and write one sentence on where that requirement would actually have to live (an event-scoped extension, or your own app after the token lands).

**Trace the "Stay signed in?" prompt to its actual control.** Find the persistent browser session setting in your Conditional Access policy, toggle it, and rerun sign-in to see the prompt's behavior change. This is the cheapest possible way to build the reflex of "session behavior lives in Conditional Access, not the flow" before you need it under pressure.

**Read the four-question routing flowchart out loud, from memory, using a requirement you invent yourself** — not one from this lesson. If you can route an arbitrary made-up requirement to the right bucket without looking at the diagram, you've internalized the model this lesson exists to teach.

The next rung, [L04](./L04-client-wiring-msal-pkce.md), takes the flow you just built and connects a real client to it — MSAL, redirect URIs, and the actual grant matrix an external tenant will honor. Everything you just classified as "fixed" is what a real client will see rendered back to it during that flow; everything you classified as "configurable" is what changes the shape of the tokens and screens that client receives.

---

**See also:** [Concepts overview](../concepts.md) · [Rubric](../rubric.md) · [L02 — The External Tenant and the App Registration](./L02-external-tenant-and-app-registration.md) · [L04 — Wiring a Client](./L04-client-wiring-msal-pkce.md) · [L08 — Extensibility and Native Auth](./L08-extensibility-and-native-auth.md)
