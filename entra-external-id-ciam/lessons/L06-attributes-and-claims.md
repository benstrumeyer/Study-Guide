# Attributes, Claims, and What Ends Up in the Token

> Directory extension attributes and their hard limits, plus the two claim-customization deltas from workforce.

**Tier:** Intermediate
**Lesson handle:** L06-attributes-and-claims

## Intuition

Think of the directory as a passport office, not a filing cabinet. A passport holds a small, fixed set of facts about you — name, date of birth, a photo, a document number — because a passport's job is to be checked quickly at a border and trusted without a phone call back to your government. It does not hold your medical history, your loyalty-card points, or your last twelve addresses. Those live in other systems that a border agent never needs to see.

Your external tenant's directory is the passport office for your customers. Every user object in it holds a handful of built-in fields (display name, email, object ID) plus whatever **custom attributes** you deliberately add — and those custom attributes are meant to be passport-grade facts: things worth stamping into a token and checking at every "border crossing" your app makes into a protected API. The directory is not, and was never designed to be, the place where you store a customer's order history, their notification preferences, or a running log of every support ticket they've filed. That's a growing, sprawling, relational dataset, and it belongs in your own application database — the equivalent of the loyalty program's membership system, which knows your passport number but keeps its own much richer file on you.

This lesson is about learning to sort every piece of data you might want to know about a user into one of those two buckets, and about what happens to the passport-grade facts once they're stamped: how they travel from a sign-up form, through a configuration step, into the token your API reads.

## What's actually happening

### Custom attributes are directory extension attributes

When you add a "favorite color" or "company size" or "loyalty tier" field to your sign-up form, you are not writing to some generic free-form profile blob. Under the hood, External ID represents these as **directory extension attributes** attached to the user object itself. You define the attribute (give it a name and a type), and then you explicitly add it to a **sign-up user flow** so it actually gets collected and populated when someone registers.

That two-step shape — define the attribute, then wire it into the flow that collects it — matters because it means custom attributes aren't automatic. Defining an attribute doesn't make every sign-up flow ask for it; each flow has to opt in. This is a deliberate control point: it stops attribute sprawl from silently appearing on every registration form in the tenant.

### The two hard limits, and why they exist

Two numbers govern this system, and they are not arbitrary:

- **100 custom attributes per user.** The directory will not let a single user object grow an unbounded number of extension fields.
- **250-character limit per string attribute.** Each individual attribute is capped at a size appropriate for a discrete fact — a plan name, a country code, a tier label — not a paragraph.

Neither limit is generous by application-database standards, and that's the point. A relational or document database is happy to hold a user record with two hundred columns and megabytes of text across them. A directory that has to authenticate millions of sign-ins per second, replicate globally, and answer "who is this and what are they allowed to do" in milliseconds is not built for that shape of data. The 100/250 pair is Microsoft telling you, structurally, "this is for identity facts, not for your business's growing knowledge about the customer."

### The data-placement rule

This gives you a concrete rule for every new field a product manager asks you to "add to the user":

**Ask: is this fact identity-critical and claim-worthy — something an API needs to check on every request, that changes rarely, and that fits in a short string? If yes, it's a directory extension attribute. If it's part of a growing, relational, business-specific profile — anything that accumulates over time, references other records, or just doesn't need to ride along in every token — it belongs in your own application database.**

The join between the two worlds is the user's **immutable user identifier** — the subject/object ID that the directory issues once at account creation and never changes. Your application database keys its customer-profile table on that same identifier. The token carries the ID (and whatever directory-side claims you've configured); your API uses that ID to look up everything else in your own store. The directory never needs to know about your order history table, and your order history table never needs to duplicate the user's email or password.

Concretely: a subscription tier that gates API access belongs in the directory as an extension attribute, because it's exactly the kind of fact an API checks on every call and that's cheap to represent as a short string. A customer's full order history, their saved payment methods, their support ticket thread, their notification preferences, their uploaded documents — none of that belongs anywhere near the directory. It lives in your database, keyed by the same immutable ID the token hands you.

### Token customization: mostly workforce parity, with two deltas

If you've worked with Microsoft Entra ID in a workforce tenant, most of what you know about shaping tokens carries over directly to external tenants:

- **Claims mapping** — associating a directory attribute with a claim name — works the same way.
- **Claims transformation** — deriving a claim's value from other data — works the same way.
- **Custom claims provider** — pulling claim values from an external source at token-issuance time — works the same way.
- **Configurable token lifetimes** — works the same way.
- **Session and token revocation via `revokeSignInSessions`** — works the same way, letting you force a user's existing sessions to end.

That's a lot of surface area carrying straight over, which is good news if you're coming from workforce experience — you are not relearning claims mechanics from scratch. But there are two documented differences worth knowing cold, because they're exactly the kind of thing that trips someone up mid-implementation:

1. **Optional claims are configured through Attributes & Claims**, rather than through whatever separate optional-claims manifest mechanism you might be used to. If you go looking for optional claims configuration in an external tenant, it lives inside the Attributes & Claims experience for the flow, not somewhere else.
2. **Group claims are limited to the group object ID.** In a workforce tenant you may be used to group claims carrying names or a sAMAccountName-style identifier. In an external tenant, if a group claim is present at all, it is the bare object ID — no human-readable name comes along for the ride. Anything downstream that wants to display "member of Acme Admins" rather than a GUID has to resolve that GUID itself, typically against your own application data.

### Groups and app roles: partial, and moving

Beyond that group-claim-format delta, be conservative about what you assume works with groups and app roles in external tenants generally. Support here is documented as being phased in and is not yet at full workforce parity. Don't design a permissions model on the assumption that every group and app-role feature you know from workforce tenants is available; verify against current documentation for the specific capability you need before you build on it.

### Terms of use: a checkbox, not a policy engine

If you've configured terms-of-use consent in a workforce tenant, you may be expecting a dedicated terms-of-use policy object with acceptance tracking as a first-class governance feature. External tenants don't have that. Instead, **terms-of-use consent is implemented as a required single-select checkbox custom attribute on the sign-up page** — an "I agree to the Terms of Service" checkbox that the user must check before sign-up can proceed. It is, structurally, no different from any other required attribute you've added to the flow; it just happens to represent legal consent rather than a business fact. If your product needs auditable, versioned terms-of-use acceptance tracking beyond "the checkbox was checked at sign-up," that tracking is something you build yourself — most naturally in your own application database, keyed on the same immutable user ID as everything else, since it's exactly the kind of accumulating record that doesn't belong in the directory.

## The workflow (copy this)

1. **Write down the fact you want to know about the user.** One sentence: what is it, and why do you want it?
2. **Run it through the placement question:** does an API need to check this on every request, does it change rarely, and does it fit in a short string (well under 250 characters)? If yes to all three, it's a directory extension attribute candidate. If any answer is no, it belongs in your application database.
3. **If it's a directory attribute:** define the custom attribute, then explicitly add it to the sign-up user flow(s) that should collect it. Remember it won't appear on any flow you don't add it to.
4. **Decide if it needs to be a claim.** Not every directory attribute needs to ride into every token. Only wire it through Attributes & Claims into the token if your API or client actually needs to read it at request time without a lookup.
5. **If it's an application-database field:** design the table keyed on the user's immutable identifier (the subject/object ID your token carries), not on email or username, since those can change.
6. **For terms-of-use consent specifically:** add it as a required single-select checkbox attribute on the sign-up flow. If you need durable, auditable acceptance records beyond that checkbox, log the acceptance event yourself in your application database.
7. **For group-based authorization:** confirm what your current directory tenant actually returns before assuming names are present — expect only the group object ID in the claim, and check current documentation before relying on any deeper group/app-role behavior, since that area is still being phased in.

## Produce the artifact

Sketch a two-column table for your own app, right now, with the columns "Directory extension attribute (token-worthy)" and "Application database field (grows over time)." Populate each column with at least five real fields your product needs to know about a user. For each directory-column entry, note whether it also needs to be wired into the token via Attributes & Claims, or whether it only needs to exist for the sign-up flow to collect it. This table is the artifact — it's the concrete output of applying the placement rule to your actual system, and it's the thing you'll want to revisit every time a new "let's just add a field to the user" request comes in.

## Pitfalls

- **Treating the directory as a general-purpose user-profile store.** The 100-attribute and 250-character limits are not suggestions; a design that assumes the directory can hold an ever-growing customer profile will hit a wall, and even before it hits the numeric wall it will be fighting the grain of a system built for fast, small, identity-critical lookups.
- **Forgetting that defining an attribute doesn't add it to a flow.** If a custom attribute isn't showing up during sign-up, the likely cause is that it was defined but never added to that specific user flow.
- **Assuming group claims carry a name.** Code that tries to display a group's name straight from the token claim will get a GUID instead. If you need a human-readable group name, resolve it yourself against data you control.
- **Looking for optional-claims configuration in the wrong place.** In an external tenant it lives in Attributes & Claims, not in whatever separate location workforce-tenant muscle memory points to.
- **Expecting a terms-of-use policy engine.** There isn't one. If your legal or compliance requirements need more than "a checkbox was checked once at sign-up" — versioned terms, re-consent on updated terms, audit trails — you are responsible for building that logic and storage yourself.
- **Over-trusting group and app-role parity with workforce tenants.** This area is explicitly documented as partial and evolving; don't architect a permissions system around workforce-tenant group behavior you haven't verified still holds for external tenants.
- **Keying your application database on email instead of the immutable user ID.** Email addresses can change; the user identifier carried in the token is the stable join key. Building your schema around email will eventually orphan records when a user updates their address.

## Terms used

- **Directory extension attribute** — a custom field attached to a user object in the directory, defined by you and then added to a sign-up user flow to actually be collected.
- **Custom attribute** — the tenant-facing name for a directory extension attribute you define for your sign-up flow.
- **Claims mapping** — associating a directory attribute (or other source of data) with the name of a claim that appears in an issued token.
- **Claims transformation** — deriving or reshaping a claim's value from one or more source values before it's issued in a token.
- **Custom claims provider** — a mechanism for sourcing a claim's value from an external system at the moment a token is issued.
- **Attributes & Claims** — the configuration surface in an external tenant where optional claims and claim mappings are set up.
- **`revokeSignInSessions`** — the operation that invalidates a user's existing sign-in sessions and refresh tokens, forcing reauthentication.
- **Immutable user identifier** — the stable, unchanging identifier (subject/object ID) assigned to a user at account creation, used as the join key between the directory and any external system tracking that user.
- **Terms-of-use checkbox attribute** — the mechanism for terms-of-use consent in external tenants: a required single-select checkbox added as a custom attribute on the sign-up page, in place of a dedicated terms-of-use policy feature.

## Going deeper

- [L03 — User Flows: Sign-Up and Sign-In You Configure, Not Code](./L03-user-flows-signup-signin.md) covers how the sign-up flow that collects your custom attributes is itself built.
- [L05 — Tokens and API-Side Validation](./L05-tokens-and-api-validation.md) covers what happens to a token — including the claims this lesson configures — once it reaches your API.
- [L07 — Identity Providers, Authentication Methods, MFA, and Conditional Access](./L07-idps-methods-mfa-conditional-access.md) covers group and Conditional Access behavior adjacent to the group-claim limitation noted here.
- [concepts.md](../concepts.md) and [dictionary.md](../dictionary.md) hold the guide-wide definitions this lesson draws on.

```mermaid
erDiagram
    DIRECTORY_USER {
        string objectId PK "immutable user id"
        string displayName
        string email
        string extAttr_planTier "custom attribute, <=250 chars"
        string extAttr_companySize "custom attribute, <=250 chars"
        bool extAttr_tosAccepted "checkbox attribute"
    }
    APP_CUSTOMER_PROFILE {
        string userId PK "matches objectId"
        string[] orderHistory
        string[] supportTickets
        json notificationPrefs
        datetime lastLoginSeen
    }
    DIRECTORY_USER ||--|| APP_CUSTOMER_PROFILE : "joined on immutable user id"
```

```mermaid
flowchart TD
    A["New field requested:<br/>'add X to the user'"] --> B{"Does an API need<br/>to check this on<br/>every request?"}
    B -- No --> D["Application database<br/>(your own store)"]
    B -- Yes --> C{"Fits in ~250 chars<br/>and changes rarely?"}
    C -- No --> D
    C -- Yes --> E{"Tenant already has<br/>fewer than 100 custom<br/>attributes on this user?"}
    E -- No, at limit --> D
    E -- Yes --> F["Directory extension attribute<br/>added to sign-up user flow"]
    F --> G{"Does an API/client need<br/>this at request time<br/>without a lookup?"}
    G -- Yes --> H["Wire through Attributes & Claims<br/>into the issued token"]
    G -- No --> I["Leave as directory attribute only,<br/>not surfaced as a token claim"]
    D --> J["Key the row on the<br/>immutable user id from the token"]
```

```mermaid
flowchart LR
    A["User fills sign-up form<br/>(includes custom attribute field,<br/>e.g. company size)"] --> B["Sign-up user flow<br/>collects the value"]
    B --> C["Value stored as directory<br/>extension attribute on<br/>the user object"]
    C --> D["Attributes & Claims<br/>configuration maps attribute<br/>to a claim name"]
    D --> E["Token issued at sign-in<br/>includes the claim"]
    E --> F["API reads claim from<br/>validated token, no directory<br/>round-trip needed"]
```
