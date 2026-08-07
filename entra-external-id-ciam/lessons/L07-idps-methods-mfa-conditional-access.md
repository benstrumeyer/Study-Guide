# Identity Providers, Authentication Methods, MFA, and Conditional Access

> The real external-tenant methods matrix, the shortened federation list, and the strict Conditional Access subset.

**Tier:** Advanced
**Lesson handle:** Write the security design for a real product — primary sign-in methods, MFA trigger, password reset, and federation list — using only what an external tenant actually supports, and name every requirement that has to move into application code because Conditional Access cannot express it.

## Intuition

Picture the security posture of an external tenant as a hotel front desk, not a corporate badge office. A corporate badge office (workforce Entra ID) knows every employee by name, checks their risk score against yesterday's threat feed, and can say "let Alice in, but only from the finance floor, and only if her device passed a health check this morning." A hotel front desk does something narrower and, honestly, more honest about what it can actually verify: it checks a photo ID or a claimed identity from a small trusted list of issuers (your passport, your driver's license, your corporate travel agency's booking confirmation), it can ask for a second form of verification if the first one looks thin, and it can restrict which doors your key card opens. It cannot run a background check on you mid-stay. It cannot say "let this guest in only if they're a member of the loyalty program's gold tier" as a check-in rule — that's a business decision the concierge handles after you're already in the building.

That is the shape of authentication and Conditional Access in an external tenant, and the shape is deliberate, not a missing feature. Consumers and business customers are not employees; there is no HR system asserting their risk profile, no device-management agent phoning home, no meaningful concept of "this guest belongs to the finance group." So the platform gives you a smaller, sharper toolkit: a short, well-defined list of ways someone can prove who they are (password, one-time code, passkey, or a trusted federated identity), and a Conditional Access surface that can react to *where* and *what device* someone is signing in from, but not to *who they are as an organizational entity* or *how risky Microsoft's threat intelligence thinks they are today*. The front desk checks the ID and the room key. It does not run a credit check at the door.

The engineering discipline this lesson teaches is refusing to project workforce assumptions — or Azure AD B2C's much longer feature list — onto this smaller surface. Every promise you make to a product owner or a compliance reviewer ("we'll require MFA for premium customers," "we'll block access if the sign-in looks risky," "users can link their GitHub account") has to be checked against the actual matrix before it's said out loud, because several of the assumptions a workforce-trained engineer reaches for by habit are simply not available here, and the fix is not a workaround inside Entra — it's application code.

```mermaid
flowchart TD
    A["Someone claims to be a customer.<br/>How do they prove it?"] --> B{"Password they set<br/>at sign-up?"}
    B -->|Yes| C["Email + password<br/>sign-in AND sign-up"]
    A --> D{"A code sent<br/>to their email?"}
    D -->|Yes| E["Email OTP<br/>sign-in, sign-up,<br/>password reset, MFA"]
    A --> F{"A code sent<br/>to their phone?"}
    F -->|Yes| G["SMS<br/>MFA only —<br/>never primary sign-in or sign-up"]
    A --> H{"A device-bound key<br/>(fingerprint, security key)?"}
    H -->|Yes| I["Passkey / FIDO2<br/>sign-in and MFA —<br/>never sign-up"]
    A --> J{"An account they already<br/>hold elsewhere?"}
    J -->|Yes| K["Federation:<br/>Google, Facebook, Apple,<br/>MS personal (OIDC),<br/>Entra ID federation,<br/>generic OIDC, SAML/WS-Fed"]
```
*Caption: five doors in, and only five. Notice the asymmetry — SMS and passkeys each cover only part of the lifecycle, never sign-up.*

## What's actually happening

**The methods matrix, and why the asymmetry matters.** Four primitives are confirmed for external tenants, and each one is scoped to specific stages of the user's lifecycle rather than being a blanket "authentication method" you flip on everywhere:

- **Email + password** works for both **sign-in** and **sign-up**. This is the default most teams reach for first because it needs no external dependency.
- **Email one-time passcode (OTP)** is the most versatile primitive in the list — it covers **sign-in, sign-up, password reset, and MFA**. A product that wants to avoid passwords entirely (a real, common design choice for consumer apps) can build its whole lifecycle on email OTP alone.
- **SMS** is **MFA only**. It cannot be a primary sign-in method and it cannot be used for sign-up. If a design doc says "users sign up with just their phone number," that is not what this platform does — SMS only ever shows up as a *second* factor layered on top of another primary method.
- **Passkey/FIDO2** covers **sign-in and MFA**, but not **sign-up**. A user has to already exist — created through one of the other methods — before they can register a passkey and use it to come back in.

The pattern worth memorizing is not the list itself but the *shape* of the list: only email + password and email OTP can originate an account. SMS and passkeys are both "you already exist, now prove it again" methods. If a stakeholder asks for phone-number-only or passkey-only onboarding, the honest answer is that the platform does not support it — the workaround, if one is needed, requires layering your own logic on top (for example, collecting a phone number during an email-OTP sign-up and treating SMS purely as a later MFA factor), not looking for a hidden toggle.

**Self-service password reset (SSPR) is narrower than workforce.** Workforce tenants let you configure up to two methods from a broad set for password reset. External tenants restrict SSPR to **email OTP or SMS** — nothing else. This is a smaller decision than it looks: because SMS can't be a sign-up method but *can* be used for reset, a product that never collects a phone number at sign-up has effectively pre-committed to email-OTP-only password reset, and that's worth stating explicitly in a design doc rather than discovering it during a password-reset flow review.

**Federation, and the list that got shorter.** External tenants support identity federation, for both sign-in and sign-up, through **Google, Facebook, Apple, Microsoft personal account (via OIDC), Microsoft Entra ID federation** (letting another organization's Entra tenant vouch for its users — the CIAM analog of B2B, useful for business-customer scenarios), and generic **OIDC** and **SAML/WS-Fed** connectors you configure yourself against any compliant identity provider.

What is conspicuously absent is Azure AD B2C's much longer built-in social-connector catalog. B2C ships purpose-built connectors for **Amazon, GitHub, LinkedIn, X (Twitter), QQ, WeChat, and Weibo**, among others — pick-and-configure integrations with a wizard for each. None of those specific connectors carry over into external tenants. If your product needs "sign in with GitHub" or "sign in with LinkedIn," there is no dedicated button to enable — you build it as a **generic OIDC or SAML connection** against that provider's own OIDC/SAML endpoint, which is real integration work: registering an app with the provider, mapping claims, and testing the handshake yourself, rather than filling in a pre-built form. Generic OIDC/SAML is the bridge for every social IdP that isn't on the short built-in list, and budgeting time for that bridge is part of an honest project estimate the moment a product spec mentions a social login the built-in list doesn't cover.

```mermaid
flowchart LR
    subgraph B2C["Azure AD B2C — built-in social connectors"]
        direction TB
        B1["Google"]
        B2["Facebook"]
        B3["Amazon"]
        B4["GitHub"]
        B5["LinkedIn"]
        B6["X (Twitter)"]
        B7["QQ"]
        B8["WeChat"]
        B9["Weibo"]
    end
    subgraph EXT["External tenant — built-in list"]
        direction TB
        E1["Google"]
        E2["Facebook"]
        E3["Apple"]
        E4["MS personal (OIDC)"]
        E5["Entra ID federation"]
    end
    Bridge{{"Generic OIDC / SAML-WS-Fed<br/>connector — you configure it"}}
    B3 -.not built-in in external.-> Bridge
    B4 -.not built-in in external.-> Bridge
    B5 -.not built-in in external.-> Bridge
    B6 -.not built-in in external.-> Bridge
    B7 -.not built-in in external.-> Bridge
    B8 -.not built-in in external.-> Bridge
    B9 -.not built-in in external.-> Bridge
    Bridge --> EXT
```
*Caption: only Google, Facebook, Apple, MS personal, and Entra ID federation ship pre-built. Everything B2C had beyond that is a generic OIDC/SAML integration you build yourself.*

**Conditional Access — read the subset as a boundary, not a limitation to route around.** Conditional Access (CA) in an external tenant is real and useful, but it is a strict, enumerated subset of what a workforce tenant offers, and every one of its four dimensions is narrower:

- **Assignments** — who a policy applies to — support **include all users**, with **exclude users and groups**. There is no *positive* group targeting. You cannot write a policy that says "apply this only to members of the Premium Tier group"; you can only say "apply to everyone" and then optionally carve out named exclusions. A tiered-MFA-by-subscription-level design is therefore not expressible as a CA policy at all — it has to be enforced by your application checking the user's tier and challenging for a second factor itself.
- **Conditions** — the "when does this policy fire" logic — are limited to **device platforms and locations**. There is no sign-in risk condition and no user risk condition, because those conditions are powered by **Microsoft Entra ID Protection, which is not available in external tenants** at all (nor is ID Governance). A policy that says "require MFA when the sign-in looks anomalous" simply cannot exist here; risk-based conditional logic is off the table structurally, not as a configuration you forgot to enable.
- **Grant controls** — what a matching sign-in is forced to do — are **block access, require MFA, require password reset**. That's the complete list; there is no "require compliant device," "require hybrid Azure AD joined device," or "require approved client app," because those all depend on device-management signals that don't exist for a consumer's own phone or laptop.
- **Session controls** are **sign-in frequency** and **persistent browser session**. The latter is the *only* lever on the "stay signed in?" prompt covered in the user-flows lesson — there is no separate workforce-style tenant setting for it here.

One more absence worth naming directly: **terms-of-use Conditional Access policies are not available** in external tenants. Workforce tenants can gate access behind a ToU document acceptance enforced as a CA policy; external tenants cannot. The replacement, covered in the attributes lesson, is a required single-select checkbox custom attribute collected at sign-up — a data-model solution to what would otherwise be a policy-layer feature.

**Where the boundary actually falls, and what "push it into application code" means concretely.** The pattern to internalize is a decision, not a lament: for any security requirement, ask whether it maps onto {device platform, location} × {block, MFA, password reset} × {sign-in frequency, persistent session}, scoped only by all-users-minus-exclusions. If it does, it's a CA policy — cheap, centrally managed, auditable in one place. If it doesn't — because it needs positive group targeting, risk signals, device compliance, or a ToU gate — the enforcement point moves to your application: check the claim or attribute after the token comes back, and deny, challenge, or redirect from your own code. This is not a workaround you're forced into reluctantly; it's the intended architecture. A custom authentication extension (covered in the next lesson) is the other lever available at the platform boundary itself, for logic that needs to run *during* the auth event rather than after the token is issued — but extensions don't add new CA condition types or grant controls; they run custom logic within the existing token-issuance pipeline. Positive-group-targeted MFA, risk-based challenges, and device-compliance gates are unavailable at the platform layer through any door.

## The workflow (copy this)

There is no CLI-driven "provision the security posture" script for this rung — authentication methods, federation, and Conditional Access in external tenants are configured through the Microsoft Entra admin center. The workflow below is the sequence of configuration decisions, in the order that avoids rework, not a set of commands to run.

```text
1. Decide the primary sign-in method(s) for sign-up and sign-in.
   -> Email + password, and/or email OTP. (SMS and passkeys cannot originate here.)
   -> Configure under: Entra admin center > External Identities > All identity
      providers / Authentication methods policy, associated to your user flow.

2. Decide the MFA story.
   -> Which of {email OTP, SMS, passkey} will you allow as a second factor,
      and under what condition does it trigger?
   -> If the trigger is "for everyone" or "for everyone except named exclusions,"
      it's a Conditional Access grant control (Require MFA).
   -> If the trigger depends on user tier, purchase history, or anything your
      app knows that Entra doesn't, MFA has to be *invoked* by your app logic
      (step-up authentication request), not by a CA policy.

3. Decide the SSPR method(s).
   -> Only email OTP or SMS are available. If you never collect a phone
      number at sign-up, you have implicitly chosen email-OTP-only reset —
      write that down as a design decision, not a surprise.

4. List every external identity provider the product needs.
   -> For each: is it on the built-in list (Google, Facebook, Apple,
      MS personal via OIDC, Entra ID federation)?
      - Yes -> configure the built-in connector.
      - No (GitHub, LinkedIn, X, Amazon, or anything else B2C used to offer
        for free) -> budget real integration time for a generic OIDC or
        SAML/WS-Fed connection against that provider's own endpoints.

5. Walk every security requirement through the CA-subset test:
   Assignment    -> all users, optionally minus named exclusions?
                    (no positive group targeting exists)
   Condition     -> device platform and/or location only?
                    (no risk signals — ID Protection isn't present)
   Grant control -> block, require MFA, or require password reset?
   Session       -> sign-in frequency or persistent browser session?
   -> All four map cleanly?  Write it as a Conditional Access policy.
   -> Any one doesn't map?   It becomes application-side enforcement:
        - tiered/group-based rules -> check the claim/attribute in your app
        - risk-based challenges    -> not available at all; if genuinely
          required, this is a platform-fit conversation, not a config task
        - ToU gating               -> required checkbox attribute at sign-up
                                       (see the attributes lesson), not a CA
                                       ToU policy (which doesn't exist here)

6. Document the resulting split in one place: which controls live in
   Conditional Access, and which live in application code, so a future
   security review doesn't go looking for a group-scoped MFA policy that
   was never possible to create.
```

## Produce the artifact

Build the security design document for a real (or realistic) external-tenant product, and make every claim in it traceable to this lesson's matrix rather than to habit.

1. Pick a product with at least two customer tiers (for example, "free" and "premium") and at least one third-party login requirement that is *not* on the built-in federation list (GitHub, LinkedIn, or similar).
2. Write the **authentication methods section**: which primary sign-in method(s), whether MFA is offered and on what factor, and the SSPR method — all drawn only from the confirmed matrix (email + password, email OTP, SMS-for-MFA-only, passkey-for-sign-in-and-MFA-only).
3. Write the **federation section**: which IdPs are built-in connectors, and for the one that isn't, a short scope of the generic OIDC/SAML integration work required — what you'll need from that provider (client ID/secret or metadata URL, redirect URI registration, claim mapping) before it can be added.
4. Write the **Conditional Access section** as a table: one row per security requirement you can think of for this product (block sign-in from unexpected countries, require MFA on unmanaged devices, require MFA only for premium-tier users, gate access behind a signed ToU, shorten session lifetime on shared devices). For each row, mark it "CA policy" or "application code," and if it's application code, name the mechanism (attribute check, custom extension, ToU checkbox).
5. Count the "application code" rows. If more than half your security requirements ended up there, that's a legitimate finding to surface to a reviewer — not a mistake in the exercise, but a real signal about how much of this product's security posture the platform can and cannot own.

## Pitfalls

- **Assuming SMS can be a sign-up or primary sign-in method because it is in workforce or in other CIAM products.** In an external tenant, SMS is MFA-only. The tell: you configure it as a sign-up method and it either isn't offered as an option in the user-flow builder, or your design doc promises "sign up with your phone number" and no such flow exists to build.
- **Reaching for a "premium users only" Conditional Access policy.** Assignments only support all-users-minus-exclusions; there is no positive group condition. The tell: you go looking for a group-inclusion picker on the assignment blade and can't find one — because it isn't there, not because you're misconfiguring it.
- **Designing a risk-based "step up to MFA if this sign-in looks weird" policy.** Sign-in risk and user risk conditions require Microsoft Entra ID Protection, which is not available in external tenants at all. The tell: the risk-based condition options that exist in a workforce tenant's Conditional Access UI simply aren't present when you're configuring a policy against an external tenant.
- **Assuming B2C's social connector list (GitHub, LinkedIn, X, Amazon, QQ, WeChat, Weibo) carries over because "it's basically B2C's successor."** None of those are built-in in external tenants. The tell: you look for a one-click GitHub connector, find none, and either burn time hunting for a hidden setting or, worse, tell a stakeholder it's supported before checking — the fix is scoping a generic OIDC/SAML integration up front.
- **Trying to gate access behind a terms-of-use document with a Conditional Access policy, out of workforce habit.** ToU CA policies don't exist in external tenants. The tell: no "Terms of use" option appears under grant controls; the actual mechanism is a required checkbox custom attribute at sign-up.
- **Forgetting that passkeys can't be a sign-up method.** A user must already exist before registering a passkey. The tell: a design that treats passkey registration as day-one onboarding rather than a post-account-creation step will hit a wall the first time an unauthenticated visitor tries to register one.
- **Confusing "persistent browser session" with a separate "stay signed in" toggle.** There is no workforce-style tenant setting for that prompt in external tenants — the persistent browser session session control in Conditional Access is the only lever. The tell: searching the tenant's general settings for a "keep me signed in" toggle and finding nothing, because the control lives in CA instead.

## Terms used

- Conditional Access (assignments, conditions, grant controls, session controls) — see [../dictionary.md](../dictionary.md)
- Multi-factor authentication (MFA) — see [../dictionary.md](../dictionary.md)
- Self-service password reset (SSPR) — see [../dictionary.md](../dictionary.md)
- Passkey / FIDO2 — see [../dictionary.md](../dictionary.md)
- Federation (OIDC, SAML/WS-Fed) — see [../dictionary.md](../dictionary.md)
- Microsoft Entra ID Protection — see [../dictionary.md](../dictionary.md)
- Custom authentication extension — see [../dictionary.md](../dictionary.md)
- Terms of use (ToU) — see [../dictionary.md](../dictionary.md)

## Going deeper

- Previous: [L06 — Attributes, Claims, and What Ends Up in the Token](./L06-attributes-and-claims.md) covers the ToU-as-checkbox-attribute pattern this lesson references, and the directory-extension limits that shape what a custom attribute can hold.
- Next: [L08 — Extensibility: Custom Authentication Extensions and Native Auth](./L08-extensibility-and-native-auth.md) goes deeper on the custom-authentication-extension events named here, their hard latency and rate budgets, and the native-authentication in-app-UI escape hatch.
- [L10 — Coexistence, Migration, and the Platform Call](./L10-b2c-coexistence-and-platform-judgment.md) revisits the B2C social-connector gap and the missing-feature list (QR sign-in, WS-Federation as a *relying* protocol elsewhere, SAML artifact binding, inbound SAML encryption, CAPTCHA) as inputs to the platform-fit decision.
- For the general (non-Entra-specific) mechanics of OIDC federation, SAML assertions, and how a generic connector actually validates a third-party IdP's response, see the companion [web-auth](../../web-auth/_index.md) guide.
- For designing authorization logic that has to live in application code because Conditional Access can't express it, see [authorization](../../authorization/_index.md).
