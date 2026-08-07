# Build vs Buy
> The admin panel decision isn't "custom code or low-code" — it's "who holds the production credentials, and do they inherit your controls or bypass them."

**Tier:** 9/10 - Build vs Buy | **Lesson handle:** `build-vs-buy`

## Intuition

Every team eventually asks the same question about internal tools: do we write this ourselves, or do we plug in Retool, Forest Admin, or one of their cousins? The instinct is to frame it as a build-effort tradeoff — weeks of engineering time versus a credit card. That framing is incomplete in a way that gets dangerous once you remember what an admin panel actually is: a privileged window into production (Lesson 1), wired to a system that can read unmasked PII, refund money, impersonate users, and flip entitlements.

The real question is narrower and sharper: **whichever tool you choose, does it hold your production connection *inside* your control plane, or does it become a second, uncontrolled path into production that sits next to the one you spent nine lessons building?**

A low-code platform that connects directly to your production database with a superuser credential, authenticates users with its own login system, and logs actions in a vendor dashboard you don't own has just become a competing admin surface — one with none of the identity binding, guardrails, audit trail, or least-privilege scoping you built in Lessons 2 through 6. It doesn't matter how fast it was to set up. It matters what it's connected to and what happens when someone's platform account is phished.

This lesson is about making the build-vs-buy decision on that basis: fit, first, then blast radius — sized and controlled the same way as anything you'd build yourself.

## What's actually happening

### The two axes that actually matter

Most teams evaluate Retool-class tools on developer experience: how fast can we ship a CRUD screen, how good are the pre-built components, how much do non-engineers need to lean on us. Those are real considerations, but they're second-order. The two axes that determine whether a low-code platform is safe to plug into your production admin surface are:

1. **Where does authentication happen, and does it terminate in your identity provider?** If the platform has its own login, its own user directory, and its own session model that's separate from the SSO you use for every other internal tool, you have re-created the "who did this" problem from Lesson 2 in a system you don't control. If it federates through your SSO/SAML/OIDC provider, actions still trace to a specific human the same way they do everywhere else.

2. **How does the platform reach your database, and what can that connection do?** This is the blast-radius question. A platform that gets a read-write credential with full schema access, held in the vendor's cloud, usable by anyone who can author a query in the tool, is a bigger attack surface than your entire application stack — because it bypasses your domain logic, your validation, your masking, and your audit hooks (Lessons 3-5) entirely. A platform that only ever calls your own internal APIs — the same audited, guardrailed endpoints your bespoke admin panel would call — inherits your controls instead of routing around them.

These two axes are mostly independent of vendor, price, and feature set, which is why they belong at the top of the decision instead of buried in a security review after the tool is already in production.

### Fit: what kind of internal tool are you actually building

Before the blast-radius conversation, there's a simpler filter: does the shape of what you need match what a low-code platform is good at?

Low-code admin platforms are built around one core competency: generating CRUD-shaped UI over a data source fast. Point them at a database or an API, and you get tables, forms, filters, and basic workflows in hours instead of weeks. They are extremely good at this, and it is genuinely wasteful to hand-roll a bespoke React app for "let support look up an order and see its status" when a low-code tool does it in an afternoon.

They get progressively worse fits as the internal tool moves away from that shape:

- **Simple data browsing, simple CRUD, simple approval workflows** — strong fit. This is the platform's home turf.
- **Support actions with domain logic** (a refund that has to check refund windows, subscription state, prior refund history, and route through the same code path the customer-facing cancel flow uses) — weaker fit, unless the platform is calling *your* API that encapsulates that logic, not writing directly to tables.
- **Safe impersonation with session issuance, banner injection, and time-boxing** (Lesson 7) — usually a poor fit for the platform's native capabilities; this tends to want custom-built glue even inside a low-code tool.
- **Anything the platform's plugin/scripting layer would need to reach outside its sandboxed environment to do safely** — treat as a signal to build, or to build the sensitive slice and buy the rest.

A useful mental model: low-code platforms are good at *rendering* internal tools and *orchestrating* calls to logic you already trust. They are a poor place to *put* logic you haven't already built and secured elsewhere. The fit question is really: "is the hard part of this feature the UI, or the logic?" If it's the UI, buy. If it's the logic — a refund policy, an impersonation session, an entitlement reconciliation job — build that logic behind an API first, regardless of what renders on top of it.

### Blast radius: what the tool holds, and what it can do with it

Once you've decided a use case fits a low-code platform, the security question is entirely about the connection.

```mermaid
flowchart TD
    A[Low-code platform] -->|Option A: raw DB credential| B[(Production database)]
    A -->|Option B: internal API calls| C[Your API layer]
    C --> D[Domain logic: refund window checks,<br/>idempotency, masking, audit writes]
    D --> B
    B -.bypassed.-> E[No masking, no idempotency,<br/>no attribution, no audit trail]
    A -.Option A.-> E
```
**Direct database access lets the low-code tool skip every control you built; routing through your own API forces it to inherit them.**

Concretely, that means:

- **No raw production credentials handed to the platform.** If the platform needs data, it should call an internal API — the same one a bespoke tool would call — that enforces masking (Lesson 3), scoping, and rate limits. If a "quick" integration starts with "just give it a read replica connection string," that's the moment to stop and route it through an API instead, even if it takes another day.
- **Writes always go through domain logic, never through generated SQL.** A refund issued by a low-code tool's auto-generated "update row" action skips the reason capture, confirmation, idempotency key, and attribution that Lesson 4 established as non-negotiable. A refund issued by a low-code tool calling `POST /internal/refunds` with a reason field and an idempotency key gets all of that for free, because the logic lives in your service, not in the platform's query.
- **The platform's own audit log is not your audit trail.** Vendor dashboards showing "who ran what query" are useful for platform administration, but they are not the append-only, tamper-evident ledger Lesson 5 requires, and they typically aren't reachable by your SIEM or retained under your policy. If the action matters, it needs to write to *your* audit trail via the API it called — which is another reason writes should go through your endpoints rather than direct table access.
- **Authentication and authorization still flow through your identity and RBAC systems.** SSO federation (Lesson 2) and role scoping (Lesson 6) shouldn't be reimplemented inside the platform's own permission model as a parallel system that can drift out of sync with who actually still works at the company.
- **The platform account itself is a high-value target.** A compromised low-code platform login with a stored production database credential is equivalent to a compromised root credential — worse, because it may also expose every other data source connected to the same workspace. Treat platform admin accounts with the same rigor as infrastructure credentials: hardware-key MFA, no shared logins, prompt deprovisioning.

> **Common misconception:** "We bought Retool/Forest so it's secure by default." The platform vendor secures the *platform* — its own infrastructure, its own auth, its own SOC 2 report. It does not, and cannot, secure the *connection you choose to give it*. A platform with excellent security practices is still a hole in your admin surface if you hand it an unrestricted database credential and skip your own domain logic. The vendor's security posture and your blast-radius exposure are almost entirely separate questions.

### The middle path: buy the shell, build the sensitive slice

The build-vs-buy decision doesn't have to be all-or-nothing per tool, and shouldn't be. The most common real-world pattern is a hybrid:

- Use the low-code platform for the 80% of screens that are genuinely CRUD-shaped: order lookup, basic account editing, simple approval queues. Point it at your internal API layer, not raw tables.
- Build bespoke, tightly-scoped tooling — potentially even a small custom app, or a custom component embedded in the low-code platform — for the narrow set of actions that carry the most blast radius: impersonation session issuance, irreversible financial actions above a threshold, entitlement overrides with wide reach, anything requiring break-glass elevation (Lesson 10).
- Gate the sensitive slice with its own approval, its own logging, its own review — regardless of which UI surface calls into it.

This isn't a compromise driven by platform limitations; it's the right shape even for a 100% bespoke admin panel. The lesson generalizes: wherever the tool sits, put the sensitive logic in one well-guarded place, and let every UI — low-code or custom — call *into* that place rather than reimplementing it.

### A decision walkthrough

```mermaid
flowchart TD
    Start[New internal tool need] --> Q1{Is it CRUD-shaped<br/>data browsing or simple workflow?}
    Q1 -->|No, has real domain logic| Build[Build bespoke,<br/>or build API + thin low-code UI]
    Q1 -->|Yes| Q2{Can it call your existing<br/>internal API instead of raw DB?}
    Q2 -->|No API exists yet| Q3{Worth building one<br/>for reuse/safety?}
    Q3 -->|Yes| BuildAPI[Build the API first,<br/>then point low-code tool at it]
    Q3 -->|No, truly one-off & low-risk| Buy[Buy: low-code tool,<br/>scoped read-only credential]
    Q2 -->|Yes, API exists| BuyAPI[Buy: low-code tool<br/>calling your API]
    Build --> Gov[Apply full admin-surface<br/>governance: Lessons 2-6]
    BuyAPI --> Gov
    BuildAPI --> Gov
```
**The default path routes even bought tools through your own API layer; only genuinely low-risk, one-off cases get a direct scoped credential.**

Note the "worth building one for reuse/safety" branch — sometimes a single low-risk, read-only, narrowly-scoped credential handed to the platform is the pragmatic answer (e.g., a reporting dashboard pulling anonymized aggregate metrics). The point isn't "never give a low-code tool direct database access," it's "make that decision deliberately, per use case, weighing the blast radius, instead of defaulting to it because it's the fastest way to a demo."

## The workflow (copy this)

Use this checklist when a new internal-tool request comes in, or when auditing an existing low-code platform connection:

1. **Classify the shape.** Is this CRUD-ish data browsing/simple workflow, or does it involve domain logic (refund policy, impersonation, entitlement rules)? Domain logic belongs behind an API regardless of what renders the UI.
2. **Check for an existing API.** If your product already has (or should have) an internal API endpoint for this action, require the tool — bought or built — to call it. Never let a low-code tool query tables directly for anything that has, or should have, a governed endpoint.
3. **If no API exists, decide whether to build one.** Ask: will this data/action be needed by more than one internal tool? Does it carry meaningful blast radius (money, PII, account state)? If yes to either, build the API first — even if it delays the low-code screen by a few days.
4. **If direct data access is truly warranted**, scope the credential to the minimum: read-only where possible, narrowest schema/table grant possible, no PII columns unless masked at the source (view, not raw table).
5. **Wire authentication through your SSO**, not the platform's native login, so every action still traces to a real identity (Lesson 2).
6. **Confirm write actions carry reason capture, confirmation, and idempotency** the same way a bespoke tool would (Lesson 4) — verify this is true of the API being called, not assumed because "the platform has an audit feature."
7. **Confirm the audit trail lands in your system, not just the vendor's dashboard** (Lesson 5) — again, this should fall out naturally if writes go through your API.
8. **Treat the platform admin account as an infrastructure credential**: hardware-key MFA, no shared logins, included in offboarding/deprovisioning review (Lesson 6).
9. **Document the decision** — one paragraph, in the tool's config or a linked doc, on what data source it touches, what credential it holds, and why that scope was chosen. Future audits (and Lesson 10's threat modeling) need this without re-deriving it.

## Produce the artifact

Write a one-page **Admin Tool Intake Decision** for a hypothetical new internal tool request: *"Support wants a screen to view a customer's subscription history and manually extend a trial by up to 14 days."*

Cover, in your own words:

- **Shape classification**: is this CRUD-ish, or does "extend a trial" carry domain logic (does it need to check for abuse, prior extensions, entitlement conflicts)?
- **Build vs buy call**: low-code platform, bespoke, or hybrid — and why.
- **Connection design**: does the tool call an existing/new internal API, or get direct data access? If direct access, what's the exact scope of the credential (tables, read/write, row filters)?
- **What it inherits**: name specifically how this design inherits SSO-based identity (Lesson 2), reason capture and idempotency for the extend-trial write (Lesson 4), and the audit trail (Lesson 5) rather than bypassing them.
- **One blast-radius sentence**: if the platform account or credential were fully compromised tomorrow, what's the worst single action an attacker could take — and is that worst case acceptable given the scoping you chose?

This mirrors the actual conversation a team should have before the first Retool app gets built for a new feature — it should take fifteen minutes, not a security committee meeting, but it should happen every time.

## Pitfalls

- **Treating "we bought a vendor tool" as equivalent to "we built the control."** The vendor secures their platform. You still own the decision about what that platform can reach and do — that ownership doesn't transfer with the subscription.
- **Handing over a superuser or full-schema credential "to get started," then never revisiting it.** The credential scoped for a Friday-afternoon demo is often still live a year later, now touching tables the original tool never needed.
- **Letting the platform's built-in login replace SSO** because it's the path of least resistance during setup. This quietly breaks the "every actor has a name" guarantee (Lesson 2) for every action taken through that tool.
- **Writing domain logic (refund eligibility, extension caps, abuse checks) as a script inside the low-code platform** instead of in your own service layer. It works fine until someone builds a second tool that needs the same logic and either duplicates it (drift) or bypasses it (bug).
- **Assuming the platform's activity log satisfies your audit requirements.** Check retention, tamper-evidence, SIEM export, and whether it captures the *subject* of the action (which customer), not just the actor and the query text.
- **Skipping the fit assessment and buying by default** because low-code is fast, then discovering six months in that half the "quick screens" have grown bespoke scripting logic that would have been safer, clearer, and no slower to build directly.
- **Skipping the buy option out of security purism** and hand-building a mediocre CRUD screen that takes three sprints and gets less usage-driven polish than a low-code tool would have delivered in a day — the risk-driven decision cuts both ways.

## Terms used

- **Low-code admin platform** — A tool (Retool, Forest Admin, and similar) that generates UI (tables, forms, workflows) over a connected data source or API with minimal custom code, aimed at building internal tools fast.
- **Blast radius** — The scope of damage possible if a given credential, account, or connection is compromised or misused; the central lens for evaluating any internal tool's production access.
- **Direct data access** — A platform connecting straight to a database or data warehouse with its own held credential, bypassing the application's API and domain logic layer.
- **API-mediated access** — A platform calling an application's own internal API endpoints instead of touching the database directly, so it inherits whatever validation, masking, and logging that API already enforces.
- **Fit** — Whether a use case matches what a low-code platform is naturally good at (CRUD, simple workflows) versus needing custom domain logic or session handling that the platform can't safely encapsulate.
- **Federated authentication** — Login that terminates in the organization's own identity provider (SSO/SAML/OIDC) rather than a separate, platform-native account system.
- **Hybrid model** — Using a low-code platform for the majority of low-risk screens while building bespoke tooling or hardened API endpoints for the narrow set of high-blast-radius actions.

## Going deeper

- Compare how your organization's existing bespoke internal tools authenticate and log actions — use that as the baseline any low-code platform must match, not a lower bar.
- If a low-code platform is already in use, do the intake exercise above retroactively for each connected data source, and note which ones hold direct credentials versus API-mediated access. That inventory is a natural input to Lesson 10's threat model.
- Look into whatever query/scripting sandboxing your specific low-code platform offers (row-level security passthrough, per-user credential scoping, parameterized queries) — capabilities vary significantly by vendor and change over versions, so verify current behavior rather than assuming.
- Consider how offboarding works for the platform itself: when someone leaves, does their platform account get deprovisioned on the same cadence as their SSO account (Lesson 6), or is it a separate manual step that gets forgotten?

## Check yourself

1. Why is "how fast can we ship the screen" the wrong first question when evaluating a low-code admin platform?
2. What's the difference between "the vendor secures the platform" and "you secure the connection," and why does that distinction matter?
3. Give an example of a support action that is a poor fit for a low-code platform's native capabilities, and explain why.
4. Why should write actions from a low-code platform call an internal API rather than use the platform's built-in "update row" feature?
5. What does the "hybrid model" recommend, and why isn't it a compromise?

<details>
<summary>Answers</summary>

1. Because speed of UI generation says nothing about the two things that actually determine risk: whether authentication is federated through your identity provider, and whether the platform's data access routes through your governed API or reaches the database directly. A fast, insecure connection is worse than a slower, safe one — the fit/speed question should come after the blast-radius question, not before it.

2. The vendor is responsible for their own infrastructure, their login system's integrity, their SOC-type compliance. You are responsible for what credential you hand the platform and what that credential can reach. A perfectly secure vendor platform holding an over-scoped production credential is still your risk, fully within your control to have prevented.

3. Safe impersonation (Lesson 7) — it requires issuing a real, time-boxed session, injecting a visible banner into the customer-facing app, and recording start/end with the real actor recoverable. That's session-management and cross-app plumbing a low-code platform's generated CRUD screens aren't built to do safely; it needs custom-built logic behind an API, even if a low-code UI later triggers it.

4. Because the API is where reason capture, confirmation, idempotency, domain validation (e.g., refund window checks), and audit-trail writes live (Lesson 4 and 5). A generated "update row" action writes directly to the table and skips all of that — it's functionally a raw SQL UPDATE with a UI on top.

5. Buy/low-code for the CRUD-shaped majority of screens, build bespoke (or build a hardened API called by any UI) for the narrow set of high-blast-radius actions. It isn't a compromise because this is the correct shape even for a fully bespoke admin panel — sensitive logic belongs in one well-guarded place regardless of which UI calls into it.

</details>

## TL;DR

- Build-vs-buy for admin tools is not primarily a speed/cost decision — it's a decision about who holds the production connection and whether that connection inherits your controls.
- Assess **fit** first: low-code platforms excel at CRUD-shaped data browsing and simple workflows; they're a poor place to put domain logic (refund rules, impersonation sessions, entitlement caps).
- Assess **blast radius** second: does the tool call your governed internal API (inheriting masking, idempotency, audit), or does it hold a raw database credential that bypasses all of it?
- Federate the platform's authentication through your SSO — never let it become a second identity system.
- Route writes through domain logic and your API, not generated SQL, so reason capture, confirmation, and idempotency (Lesson 4) still apply.
- The vendor's audit log is not your audit trail (Lesson 5) — actions need to land in your own ledger.
- Treat the platform's own admin account as an infrastructure credential: strong MFA, no sharing, included in offboarding review (Lesson 6).
- The hybrid pattern — buy for the low-risk majority, build (or build a hardened API for) the sensitive slice — is usually the right shape, not a compromise forced by platform limits.
- A bought tool that bypasses your controls is strictly worse than a built tool that respects them — "we didn't write the code" is not a security boundary.
