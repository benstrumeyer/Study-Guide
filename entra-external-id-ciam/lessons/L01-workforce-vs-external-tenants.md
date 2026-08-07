# Two Products, One Platform: Workforce vs External Identity

> Microsoft Entra External ID is an umbrella term covering two different tenant configurations chosen at creation time — a workforce tenant and an external tenant — plus the real, widely mis-stated status of Azure AD B2C, which is not retiring in March 2026.

**Tier:** Beginner  ·  **Lesson handle:** A one-page decision memo: given a described project (who are the users — employees, partners, or the public — and what do they need to do), state which tenant configuration you would create, and list the four or five downstream consequences that follow from that choice.

---

## Intuition

Picture a company that owns two buildings on the same street.

The first building is the headquarters. Employees badge in every morning. Contractors and partner-company staff sometimes visit, and when they do, reception issues them a temporary visitor badge tied to their own company's ID — someone from the partner firm doesn't get a brand-new headquarters employee badge made from scratch; the front desk recognizes their existing credential and lets them through with visitor-level access. The building's security policies are written for a known, enumerable population: people on the payroll, plus a manageable list of known partner organizations. The security desk can say "let anyone from Accounting into the server room" or "this specific external auditor gets access to the finance floor only, and only this week."

The second building, a few blocks down, is a retail storefront. Anyone walking in off the street is a potential customer. The business has no idea in advance who these people are, how many will show up, or what company (if any) they belong to. The storefront doesn't ask visitors to prove they work for a partner organization — it asks them to open an account, right there at the counter, in under a minute, so they can start buying things. The storefront's security posture is built around a completely different problem: not "let known people through," but "let a self-service crowd sign up quickly and safely, at whatever volume shows up today."

You would never run the headquarters and the storefront out of the same front desk, using the same badge system, governed by the same policies. The badge that makes sense for a payroll employee (deep internal access, provisioned by IT, revoked the day someone quits) makes no sense issued to a random shopper. The self-service signup flow that makes sense for a shopper (email, password, done) makes no sense as the front door to a server room. The *populations* are different, the *trust models* are different, and so the buildings — separately staffed, separately configured — exist side by side under the same company.

This is the picture to hold for Microsoft Entra External ID. "External ID" is not one building; it's the company that owns both buildings. Underneath that umbrella sit two genuinely different tenant configurations:

- A **workforce tenant** — the headquarters. It's built for employees and internal apps, and it lets outside partners in through a visitor-badge mechanism called **B2B collaboration**, where a partner's existing identity is trusted and given a scoped, often temporary badge into your building.
- An **external tenant** — the storefront. It exists, in Microsoft's own words, "exclusively for External ID scenarios where you want to publish apps to consumers or business customers." This is the tenant configuration commonly called **CIAM** (Customer Identity and Access Management).

You decide which building you're constructing when you create the tenant. It is not a setting you flip later. Get this decision right at the start, and every downstream choice in this guide — which authority host you point your app at, which Conditional Access controls are even available to you, how billing works, whether ID Protection exists at all — falls out of it automatically.

---

## What's actually happening

### External ID is a product name, not a single tenant type

**Microsoft Entra External ID** reached General Availability on May 15, 2024 (public preview had run since May 2023). It is Microsoft's current identity platform for anything involving people outside your own workforce — partners, vendors, and the general public — and it is the product Microsoft now points new customers toward, superseding Azure AD B2C for anyone starting fresh.

But "External ID" is not itself a single kind of tenant. It's an umbrella term over two scenarios, and the thing that distinguishes them is **tenant configuration**, decided when the tenant is created:

1. **Workforce tenant.** This is the traditional Entra tenant type: your organization's employees and internal applications live here. When people from *outside* your organization need access — a contractor, a partner company's staff, an auditor — they come in through **B2B collaboration**, where the external tenant's own identity (their own company's Entra tenant, or a personal account) is federated in and granted scoped access to specific resources. The external party is a guest in your house; they keep their own front door.

2. **External tenant.** This tenant type exists, per Microsoft's own documentation, "exclusively for External ID scenarios where you want to publish apps to consumers or business customers." There's no "employee" concept here in the workforce sense — the population is whoever discovers your app and signs up. This is the CIAM tenant: the storefront.

The word "External" appears in both the umbrella product name and the specific "external tenant" configuration, which is a genuine source of confusion worth naming explicitly. When someone says "we're using External ID," you have to ask which tenant type they mean, because the answer changes almost everything else in this guide.

### The decision is made once, at tenant creation — not a toggle

This is the detail that trips people up most: you do not create a tenant and later flip a setting to turn it from "workforce" into "external" or back. The tenant configuration is chosen when the tenant is created and shapes the tenant from that point forward. If you build for the wrong population, the fix is not a settings change — it's standing up a new tenant of the correct type and moving your app registrations, users, and configuration over to it.

This is exactly like the two-buildings picture: you don't renovate the headquarters into a storefront over a weekend by moving some furniture. You decide, at the moment you sign the lease, which kind of building you're building, because the wiring, the security systems, and the staffing are different from the foundation up.

### Why one tenant can't serve both audiences well

It's tempting to ask: why not just use one tenant for everything and sort out access with permissions? The two-buildings analogy again explains why not. A workforce tenant is optimized for a known, governed population — IT provisions accounts, Conditional Access can target specific named groups, sign-in risk and identity protection tooling assume you can reason about "this specific employee's" baseline behavior. An external tenant is optimized for an unknown, self-service, high-volume population — sign-up flows have to work for a stranger who has never touched your systems before, at whatever scale shows up, with billing and rate limits built around that assumption.

Trying to force one tenant to do both jobs means every feature has to compromise for the other audience. That's why Microsoft split them at the tenant level instead of trying to build one configuration flexible enough for both — and why the practical engineering advice is simple: figure out who your users actually are (employees and known partners, versus an open public or business-customer signup base) before you create anything.

Here's that audience question laid out as a routing decision, with the concrete consequences attached to each branch:

```mermaid
flowchart TD
    Q{"Who are the people<br/>signing in?"}
    Q -->|"Employees, plus known<br/>partner orgs as guests"| WF["Workforce tenant"]
    Q -->|"Public consumers or<br/>unknown business customers"| EXT["External tenant"]

    WF --> WF1["Authority host:<br/>login.microsoftonline.com"]
    WF --> WF2["External access via<br/>B2B collaboration<br/>(guest's own identity, scoped)"]
    WF --> WF3["Conditional Access: full surface<br/>(sign-in risk, user risk,<br/>positive group targeting)"]
    WF --> WF4["ID Protection: available"]
    WF --> WF5["MAU billing: guests only<br/>(UserType=Guest)"]

    EXT --> EXT1["Authority host:<br/>&lt;tenant-name&gt;.ciamlogin.com"]
    EXT --> EXT2["Access via self-service<br/>sign-up user flows"]
    EXT --> EXT3["Conditional Access: strict subset<br/>(device platform, location only,<br/>no positive group targeting)"]
    EXT --> EXT4["ID Protection: not available"]
    EXT --> EXT5["MAU billing: all users,<br/>regardless of role"]

    style WF fill:#2b6cb0,color:#fff
    style EXT fill:#276749,color:#fff
```

A few of these deserve a plain-language gloss before the later lessons dig into each one individually:

- **Authority host** is the URL your application actually talks to for sign-in. Workforce tenants use the familiar `login.microsoftonline.com`. External tenants use a distinct host built from your tenant's name — this is covered properly in Lesson 2 and Lesson 4, but the short version is: these are not interchangeable, and pointing an external-tenant app at the workforce host (or vice versa) will not work.
- **Conditional Access** is Entra's policy engine for "require MFA here," "block sign-in from this location," and similar rules. In a workforce tenant you get the full feature surface, including targeting specific named groups and reacting to calculated sign-in/user risk. In an external tenant, that surface is deliberately narrowed — you can include all users and exclude specific users or groups, but you cannot positively target a group, and risk-based conditions aren't available because ID Protection itself isn't available in external tenants.
- **MAU billing** (monthly active users) works differently by design: a workforce tenant only counts guest users (B2B collaboration accounts) toward CIAM-style billing, while an external tenant counts every user who signs in, regardless of what role they hold. This makes sense once you remember the external tenant's whole premise is an unbounded public signup base — there's no "employee" carve-out to exclude from the count.

None of this is exhaustive at this point in the guide — it's meant to make the shape of the decision concrete, not to be the final word on Conditional Access or billing. Those get their own lessons later on this ladder.

### The umbrella, drawn as an umbrella

It helps to see the naming relationship as a picture, because the terminology genuinely overloads the word "External":

```mermaid
flowchart LR
    subgraph Umbrella["Microsoft Entra External ID (product, GA May 15 2024)"]
        direction TB
        WF["Workforce tenant<br/>Employees + internal apps<br/>Partners via B2B collaboration"]
        EXT["External tenant<br/>Consumers & business customers<br/>= the CIAM scenario"]
    end

    Umbrella -.->|supersedes for new customers| B2C["Azure AD B2C<br/>(older, separate product)"]

    style Umbrella fill:#4a5568,color:#fff
    style WF fill:#2b6cb0,color:#fff
    style EXT fill:#276749,color:#fff
    style B2C fill:#742a2a,color:#fff
```

Read this diagram as: "External ID" the product sits over both tenant configurations. The external *tenant* configuration is the one that does the job Azure AD B2C used to do — publishing customer-facing apps — which is why External ID is described as superseding B2C for new customers. It does not mean B2C stopped working, which is the subject of the next section, because that specific mix-up is the most common factual error people repeat about this whole space.

### Correcting the dominant myth: B2C is not retiring in March 2026

If you search around this topic, you will run into a claim — repeated across blog posts, secondary "CIAM comparison" pages, and AI-generated summaries — that says something like "Azure AD B2C tenants retire on March 15, 2026." **This claim is false, and it should not be repeated.**

Here is what Microsoft's own Azure AD B2C FAQ actually states, and the three real dates are genuinely different things:

- **May 1, 2025 — end of sale.** From this date, Azure AD B2C is no longer available to purchase for *new* customers. If you already had Azure AD B2C, this date does not affect you; you continue using the product.
- **March 15, 2026 — Premium P2 tier discontinued, not the whole product.** Only the Premium P2 pricing tier stopped being offered. Tenants on P2 automatically switch to P1. The practical consequence of losing P2 is that **ID Protection leaves B2C tenants** — that specific capability, which lived in the P2 tier, is no longer available there. Nothing else about B2C stops on this date.
- **"At least May 2030" — Microsoft's stated support floor.** Microsoft's own language commits to continuing to support Azure AD B2C "until at least May 2030." Read that phrase carefully: it is a floor, not an end date. It tells you support will not end *before* May 2030; it does not tell you support ends *at* May 2030, and it should never be presented as a retirement date.

Two more details worth being precise about, because they're exactly the kind of thing that gets flattened in a re-telling:

- The P2 discontinuation and the end-of-sale are **officially treated as separate topics** in Microsoft's own FAQ — they are not the same event described twice, and conflating them is part of how the "March 2026 retirement" myth gets constructed.
- The P2 retirement **does not touch workforce tenants at all.** ID Protection continues to be available for business guests in a workforce tenant; what changed is specific to B2C tenants running the P2 tier.

Nowhere in any of this is there a forced-migration deadline for existing B2C customers. If you hear someone assert one, ask for the specific first-party source, because the widely-repeated "March 2026" claim traces back to secondary sources conflating the P2 tier change with a full-product retirement that Microsoft has not announced.

Here is the same information laid out as a timeline, with the false claim marked explicitly as false rather than silently omitted — because if a reader has already absorbed the myth, correcting it requires naming it directly:

```mermaid
flowchart TD
    T0["May 1, 2025<br/>End of sale<br/>B2C no longer purchasable by new customers.<br/>Existing customers: unaffected, continue using it."]
    T1["March 15, 2026<br/>Premium P2 tier discontinued<br/>P2 tenants auto-switch to P1.<br/>ID Protection leaves B2C tenants.<br/>Workforce tenants: unaffected."]
    T2["At least May 2030<br/>Microsoft's stated support floor<br/>A floor, not an end date.<br/>No forced-migration deadline exists."]
    MYTH["WRONG: 'B2C tenants retire<br/>March 15, 2026'<br/>Widely repeated in secondary sources.<br/>Conflates P2 tier loss with full retirement.<br/>Not what the first-party FAQ says."]

    T0 --> T1 --> T2
    T1 -.->|commonly mis-stated as| MYTH

    style T0 fill:#2b6cb0,color:#fff
    style T1 fill:#2b6cb0,color:#fff
    style T2 fill:#276749,color:#fff
    style MYTH fill:#742a2a,color:#fff
```

The engineering takeaway from all of this is not "don't worry about migration" — it's "don't let a false deadline drive your planning." If you're running Azure AD B2C today, you have a real, supported product with a documented multi-year runway. Whether and when to move to External ID's external tenant is a genuine architectural decision, covered properly in Lesson 10 of this guide — but it is a decision you get to make deliberately, not one forced on you by a March 2026 date that does not exist in Microsoft's own documentation.

### Putting the two threads together

By the end of this lesson, you should be able to hold two separate but related facts at once:

1. **External ID's two tenant configurations are a fork made at creation time.** Ask "who are my users" first — employees plus known partner organizations point you to a workforce tenant with B2B collaboration; an open public or business-customer signup base points you to an external tenant. That choice then determines your authority host, your Conditional Access surface, your ID Protection availability, and your billing model, all of which are covered in depth later in this guide.

2. **Azure AD B2C is a real, separate, still-supported product**, not a doomed one. It reached end of sale in May 2025 for new customers, lost only its Premium P2 tier (and, with it, ID Protection) in March 2026, and carries a support commitment running to at least May 2030. If you inherit a B2C environment, you are not on a forced clock — you are choosing when, or whether, to move to an external tenant on External ID.

Everything else in this ladder — app registration, user flows, MSAL wiring, token validation, claims, identity providers, extensibility, scale limits, and the eventual migration/coexistence decision — assumes you've made the tenant-configuration call correctly here in Lesson 1. Get this fork right, and the rest of the guide builds cleanly on top of it.

---

## The workflow (copy this)

Use this checklist any time you're starting a new project that touches Entra identity, or auditing an existing one:

**Step 1 — Name the actual population.**
Write down, in plain language, who signs in. Not "users" — be specific: "employees of our company," "staff at three named partner firms," "anyone who downloads our consumer app," "any business that wants to sign up as a customer." If the list includes both an internal, known population *and* an open public population, that's a signal you may need two separate tenants for two separate apps, not one tenant trying to do both jobs.

**Step 2 — Route the population through the audience question.**
Apply the flowchart above. Known employees plus a manageable list of partner organizations → workforce tenant, external access via B2B collaboration. Consumers or an open business-customer base → external tenant.

**Step 3 — Write down the downstream consequences you're accepting.**
For whichever branch you land on, list at minimum: which authority host your apps will point to, what the Conditional Access surface looks like, whether ID Protection is available, and how MAU billing will count your users. You don't need to master any of these yet — later lessons cover each in depth — but naming them now catches a wrong turn before you've built anything on top of it.

**Step 4 — If Azure AD B2C is already in the picture, get the dates straight before deciding anything.**
If an existing system already runs on Azure AD B2C, resist the urge to panic-migrate off a rumored March 2026 deadline. Confirm your actual constraint: are you on the P2 tier and relying on ID Protection (which is what actually changes in March 2026)? Are you a net-new customer who can no longer purchase B2C (the May 2025 change)? Or are you an existing B2C customer under no forced deadline at all, free to plan migration on your own timeline within the "at least May 2030" support floor?

**Step 5 — Confirm the choice is a creation-time decision, not a later toggle.**
Before creating any tenant, double-check that everyone involved understands this is not reversible with a settings change. If there's real uncertainty about the audience, that uncertainty needs to be resolved before tenant creation, not worked around afterward.

---

## Produce the artifact

The artifact for this lesson is a one-page decision memo. Use this template:

```markdown
# Tenant Configuration Decision Memo — [Project Name]

## Who are the users?
[Plain-language description of the actual population signing in.]

## Routing decision
[ ] Workforce tenant (employees + known partners via B2B collaboration)
[ ] External tenant (consumers or open business-customer signup)

Reasoning: [1-2 sentences on why this population fits this branch]

## Downstream consequences accepted
- Authority host: [login.microsoftonline.com] or [<tenant-name>.ciamlogin.com]
- Conditional Access surface: [full] or [strict subset — device platform/location only, no positive group targeting]
- ID Protection available: [yes] or [no]
- MAU billing model: [guests only] or [all users regardless of role]

## Azure AD B2C status check (if applicable)
- Is an existing system already on Azure AD B2C? [yes/no]
- If yes, which real constraint applies?
  [ ] On P2 tier — losing ID Protection as of March 15, 2026
  [ ] Net-new customer — cannot purchase B2C (end of sale May 1, 2025)
  [ ] Existing customer, no forced deadline — supported to at least May 2030
- Any deadline being assumed that is NOT sourced from Microsoft's own FAQ? [state it and verify before acting on it]
```

To use this template on a real project:

1. Fill in "Who are the users?" with a specific, named description — not a placeholder word like "users."
2. Walk the routing flowchart from this lesson and check the correct box.
3. List the consequences you know today; leave a note next to anything you don't yet understand well enough to state confidently (later lessons will fill these in).
4. If B2C is anywhere in the picture, fill out the status-check section explicitly rather than assuming a deadline.

This memo is meant to be short enough to write in ten minutes and durable enough to catch a wrong tenant-type decision before any code exists.

---

## Pitfalls

**Pitfall 1: Trying to serve both audiences from one tenant.**
The tell: A project has both "internal employee dashboard" and "public customer signup" requirements, and someone proposes building both against a single tenant to "keep things simple."

Fix: Split them. The tenant configuration is chosen once at creation and is optimized for one population's trust model. Build the internal dashboard against a workforce tenant (with B2B collaboration for any partner access) and the public-facing app against a separate external tenant. This isn't extra complexity for its own sake — it's the platform matching two genuinely different security and scale problems to two genuinely different tools.

---

**Pitfall 2: Assuming the tenant type can be changed later with a setting.**
The tell: A team creates a tenant to get started quickly, planning to "figure out the workforce-vs-external question later" or assuming there's a toggle to flip once requirements firm up.

Fix: There isn't one. The configuration is set at tenant creation. If the wrong type gets built out, the correction is standing up a new tenant of the right type and migrating configuration, app registrations, and users — not a settings change. Resolve the audience question (Step 1 and Step 2 of the workflow above) before creating the tenant, even if that means a short delay.

---

**Pitfall 3: Repeating "B2C retires March 15, 2026" without checking the source.**
The tell: A team decides to rush a B2C migration, or writes it into a roadmap as a hard deadline, based on a blog post, a "CIAM comparison" article, or an AI-generated summary rather than Microsoft's own FAQ.

Fix: Go to the source. Microsoft's Azure AD B2C FAQ states three distinct things — end of sale (May 1, 2025), Premium P2 tier discontinuation (March 15, 2026, affecting only P2 tenants and only removing ID Protection from them), and a support commitment to "at least May 2030." None of these is a forced-migration deadline for existing B2C customers. If a document or a person asserts a hard retirement date, ask them to point to the specific first-party sentence — the myth does not survive that request.

---

**Pitfall 4: Confusing "External ID" the product with "external tenant" the configuration.**
The tell: Someone says "we're on External ID" as if that alone tells you which tenant type — and therefore which authority host, which Conditional Access surface, which billing model — is in play.

Fix: Always ask the follow-up question: workforce tenant or external tenant? "External ID" names the umbrella product; it does not, by itself, specify the tenant configuration. Get in the habit of stating the tenant type explicitly in documentation and conversation rather than relying on the ambiguous shorthand.

---

**Pitfall 5: Treating B2B collaboration and external-tenant CIAM sign-up as interchangeable.**
The tell: A design proposes using B2B collaboration (the workforce-tenant mechanism for inviting known outside parties) to onboard an open public signup base, or conversely proposes standing up an external tenant just to grant a handful of named partner-company employees access to an internal tool.

Fix: Match the mechanism to the population. B2B collaboration assumes a bounded, identifiable set of outside organizations you're inviting in with their own existing credentials — it is not a self-service signup flow for strangers. An external tenant's user flows assume the opposite: an unbounded population signing themselves up. Using the wrong mechanism for the wrong population either breaks down at scale (B2B collaboration wasn't built for open public signup) or adds unnecessary overhead (standing up a full external tenant for a handful of known partner staff who could simply be invited as B2B guests).

---

## Terms used

**Microsoft Entra External ID:** Microsoft's current identity platform product for handling anyone outside the core employee population — partners and the general public. Reached General Availability on May 15, 2024. Supersedes Azure AD B2C for new customers. An umbrella term covering two distinct tenant configurations: workforce and external.

**Workforce tenant:** The traditional Entra tenant type, built for an organization's own employees and internal applications. External parties — partner-company staff, contractors, auditors — are granted access through B2B collaboration rather than through self-service signup.

**External tenant:** A tenant configuration that exists, in Microsoft's own description, "exclusively for External ID scenarios where you want to publish apps to consumers or business customers." This is the CIAM tenant type — the one built for self-service public or business-customer signup at scale.

**CIAM (Customer Identity and Access Management):** The general industry term for identity systems designed around consumer- or business-customer-facing signup and sign-in, as opposed to internal workforce identity. In this platform, the external tenant is the configuration that implements CIAM.

**B2B collaboration:** The mechanism by which a workforce tenant grants scoped access to people from outside the organization, using their own existing identity (their employer's tenant, or a personal account) rather than issuing them a brand-new internal account. The "visitor badge" mechanism in the two-buildings analogy.

**Azure AD B2C:** Microsoft's older customer identity product, predating External ID. Still a real, supported product as of this writing — not retiring on any announced date. Reached end of sale for new customers on May 1, 2025; its Premium P2 tier was discontinued on March 15, 2026 (P2 tenants auto-switch to P1, and ID Protection leaves B2C tenants as a result); Microsoft has committed to supporting it until at least May 2030.

**End of sale:** The date after which a product can no longer be purchased by new customers, while existing customers continue to use it unaffected. For Azure AD B2C, this was May 1, 2025.

**Premium P2 tier:** A pricing tier that, among other things, included ID Protection for B2C tenants. Discontinued March 15, 2026; P2 tenants were automatically switched to P1, and ID Protection is no longer available in B2C tenants as a consequence. Does not affect workforce tenants.

**ID Protection:** A Microsoft Entra capability that evaluates sign-in and user risk (for example, detecting anomalous sign-in patterns) and feeds that risk signal into Conditional Access policies. Available in workforce tenants; not available in external tenants; was available in B2C tenants only under the Premium P2 tier, and left B2C tenants when P2 was discontinued.

**Conditional Access:** Entra's policy engine for enforcing access rules — requiring MFA, blocking sign-in from certain locations or device types, and similar controls — based on conditions evaluated at sign-in time. The available surface differs meaningfully between workforce and external tenants, covered in depth in Lesson 7.

**MAU (Monthly Active Users):** The billing unit for CIAM-style tenants, counting distinct users who authenticate within a given month. Workforce tenants bill MAU only for guest users (B2B collaboration accounts); external tenants bill MAU for all users, regardless of role or account type.

**Authority host:** The URL an application is configured to use for authentication requests. Workforce tenants use `login.microsoftonline.com`; external tenants use a tenant-specific `<tenant-name>.ciamlogin.com` host. The two are not interchangeable, and this distinction is covered in full in Lesson 2 and Lesson 4.

---

## Going deeper

**Read:**
- Microsoft's official comparison of supported features between workforce and external tenant configurations lays out, side by side, exactly which capabilities exist in each. Reading it after this lesson turns the abstract "two buildings" picture into a concrete feature checklist.
- The Azure AD B2C FAQ, read directly rather than through a secondary summary, is the single best antidote to the March 2026 myth — it states the three real dates in Microsoft's own words, in one place.
- The External ID GA announcement is worth reading once for the framing Microsoft itself uses to describe why the product exists and what problem it solves relative to B2C.

**Practice:**
- Take three real or hypothetical projects — an internal HR tool, a partner-facing vendor portal, and a consumer mobile app — and run each one through the Step 1/Step 2 workflow in this lesson. Notice that the vendor portal is the interesting case: partner staff are "external" in a colloquial sense but usually belong in a workforce tenant via B2B collaboration, not an external tenant, because they're a bounded, known population rather than an open public signup base.
- If you have access to any existing Entra tenant (workforce or B2C), find where its tenant type or configuration is stated, and confirm you can point to the specific setting or documentation that tells you which kind it is. Getting comfortable identifying "which building am I in" on a real tenant is more useful than memorizing the distinction in the abstract.
- Write out, from memory, the three real B2C dates and what each one does and does not mean. Then check yourself against the FAQ. This lesson is unusually vulnerable to the "I read it once, then repeated the myth anyway" failure mode — the check-yourself exercise is worth doing deliberately.

**Bridge to Lesson 2:**
You now know which building you're constructing and why the choice is made once, at creation time, rather than toggled later. Lesson 2 takes the external tenant specifically — since that's the CIAM path this guide focuses on — and walks through what actually gets created inside it: the tenant itself, the app registration constraints that are forced on you (single-tenant only, a restricted permission surface, only one role that can manage apps), and the `ciamlogin.com` authority host that Lesson 1 mentioned but didn't yet explain. That's where the abstract "external tenant" branch of this lesson's flowchart turns into something you can actually build against.
