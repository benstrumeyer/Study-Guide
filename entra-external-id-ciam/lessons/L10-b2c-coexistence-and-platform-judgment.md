# Coexistence, Migration, and the Platform Call

> Reading the Migration Policy Analyzer as a scoping instrument, designing coexistence, and marking the edges of the map honestly.

**Tier:** Master  ·  **Lesson handle:** Make and defend the two decisions this whole ladder has been building toward — greenfield platform selection (External ID vs. a third-party CIAM product) and existing-estate migration strategy (stay on B2C, coexist, or cut over) — using the concrete criteria from rungs 7 through 9, the Migration Policy Analyzer's verdicts read as scope rather than a verdict on go/no-go, and an explicit, honest boundary between what is documented and what is not.

---

## Intuition

Picture two different jobs a contractor gets called for.

Job one: a client is building a new house on an empty lot. There's no existing structure, no legacy wiring, no plumbing to work around. The only question is which foundation, framing system, and materials to commit to, given the site, the budget, and what the client already owns (a truck full of one brand's tools, say, because that's what the rest of their crew uses). This is the **greenfield decision**. You're picking a platform with no sunk cost pulling you one direction.

Job two: a client already has a fifty-year-old house wired for knob-and-tube, and they want modern electrical, but they can't just cut the power for six months while you rebuild. Someone still has to be able to turn on the lights every single night during construction. You don't rip out the old wiring and the new wiring at the same time — you run both, room by room, verify each new circuit works before you kill the corresponding old one, and you keep a path to flip back if a new circuit turns out to be wrong. This is the **existing-estate migration decision**. The constraint isn't "which system is better" — it's "how do I get from the old system to the new one without ever leaving the house dark."

Both jobs need an inspector's report before anything else. In job two, that's what the Migration Policy Analyzer is: someone walks the existing B2C tenant, feature by feature, and tells you what's already up to code, what needs custom work, what code doesn't exist yet for, and what's structurally incompatible with the new panel. That report does not tell you whether to do the renovation. It tells you what the renovation *costs*, room by room. The decision to renovate — or to leave the old wiring alone because it works fine and the client isn't selling the house — is still yours to make, informed by that report but not dictated by it.

This lesson is about being the contractor who can run both jobs: picking the right platform when there's no legacy to work around, and running a live-wire migration when there is, without ever asserting a fact about either system that you can't trace to a source.

---

## What's actually happening

### Decision one: the greenfield platform call

If there is no existing B2C tenant, no legacy IEF custom policies, nothing to migrate — the question is simply: External ID, or a third-party CIAM product (Auth0, Okta, Cognito, and so on)? This is not a question this ladder can answer in the abstract, because the right answer depends on facts specific to the org that this guide has no access to. But the ladder has built four real, non-marketing criteria across rungs 7 through 9 that belong in that decision, and a documented list of gaps that belong in it too.

**Criterion 1 — Microsoft-stack gravity.** If the org already runs its workforce identity, its app registrations, its Conditional Access policies, and its engineering team's day-to-day tooling inside Entra ID, an External ID external tenant shares infrastructure, IAM concepts, and often engineering muscle memory with what the team already operates. A third-party CIAM product is a second identity system to learn, secure, and keep in sync with the first — a second console, a second set of admin roles, a second incident-response runbook. This isn't automatically decisive (a team with zero Microsoft-stack investment gains nothing from this pull), but where the gravity exists, it's real and it compounds over the life of the system.

**Criterion 2 — the extensibility ceiling (from rung 8).** External ID's extensibility model is custom authentication extensions: REST-API event listeners bound to a small, fixed set of events (`TokenIssuanceStart` everywhere; `OnAttributeCollectionStart`, `OnAttributeCollectionSubmit`, and `OnOtpSend` in external tenants only), under hard limits — 2,000 ms timeout, 1 retry, 50 requests/sec combined across every extension in the tenant, a cap on the number of extensions and event listener policies. That's a fixed ceiling, not a tunable one. If the authentication flow the org needs requires arbitrary custom orchestration steps — the kind of thing B2C's XML custom policies (Identity Experience Framework) allowed — External ID's extension model does not offer that; the orchestration-step DSL doesn't exist in external tenants at all. A greenfield team should honestly ask: does our sign-up/sign-in flow fit inside a handful of well-defined extension points under those limits, or does it need arbitrary custom logic woven through the orchestration itself? If it's the latter, that's a real strike against External ID, not a detail to gloss over.

**Criterion 3 — the Conditional Access subset (from rung 7).** External tenants get a real but narrowed slice of Conditional Access: assignment is "include all users, exclude users and groups" only (no positive group targeting); conditions are limited to device platform and location (no sign-in risk or user risk, because Entra ID Protection isn't available in external tenants); grant controls are limited to block access, require MFA, require password reset; session controls are limited to sign-in frequency and persistent browser session; terms-of-use Conditional Access policies aren't available at all. If the org's security posture depends on risk-based Conditional Access, ID Protection, or Governance features for its customer-facing identity, those are workforce-tenant capabilities that do not currently exist in an external tenant, full stop.

**Criterion 4 — MAU economics (from rung 9).** External tenants bill monthly active users for *all* users regardless of role or `UserType`. That's a different cost shape than a workforce tenant, where only B2B guest users count toward MAU billing. Whether that's cheaper or more expensive than a third-party CIAM product's pricing model depends on numbers this guide doesn't have — but the shape of the bill (every consumer or business-customer identity counts) is a documented fact worth putting in front of whoever owns the budget, rather than assuming CIAM pricing models are roughly interchangeable.

**The documented gap list — the concrete no-equivalent-yet items.** Beyond the shape-level criteria above, there is a specific, named list of features that exist in the wider CIAM feature space (and, in most cases, exist in B2C) that do **not** currently have an equivalent in External ID:

- QR code authentication
- WS-Federation
- SAML artifact binding
- Inbound SAML encryption
- CAPTCHA on sign-in

If any of those five is a hard requirement — a customer contractually requires WS-Federation, or the org's bot-mitigation strategy for sign-in specifically depends on CAPTCHA — that's a documented, unambiguous blocker for External ID today, and worth surfacing early rather than discovering it mid-build. One item is worth flagging by its *absence* from that list: **passkeys (FIDO2) are supported** in external tenants, for both sign-in and MFA. Passkey support does not belong on a "gaps" list — don't let it drift onto one by association with the other missing federation protocols.

### Decision two: the existing-B2C-estate migration call

If a B2C tenant already exists — with real custom policies, a real user base, and real production traffic — the question changes shape entirely. It's no longer "which platform is better" in the abstract; it's "how much does moving this specific tenant cost, and is that cost worth paying, and how do we do it without an outage." The tool built specifically for the first half of that question is the **Migration Policy Analyzer**.

**What the Migration Policy Analyzer actually is, precisely:**

- It lives **inside the Azure AD B2C tenant**, under **Identity Experience Framework → Migration Policy Analyzer**. It is not a separate product or a standalone download — it's a feature of the B2C admin surface itself.
- It is **read-only**. Running it makes no changes to the tenant, the policies, or any user data.
- It is **free**.
- It analyzes **custom policies only**. B2C **user flows are not analyzed** by the tool — the documentation's rationale is that user flows map directly onto External ID's own user-flow model, so there's nothing ambiguous to classify. If the estate is user-flow-only with no custom policies, the analyzer has nothing to tell you.
- It runs **single-tenant-per-run** — one B2C tenant's policies per analysis pass, not a fleet scan across multiple tenants.
- Its output is **English-only**.
- Running it requires the **B2C IEF Policy Administrator** role or **Global Administrator** — an ordinary contributor role isn't sufficient.

**What it outputs: four verdicts, not a score.** For each feature it detects in the custom policy set, the analyzer classifies it into one of four buckets:

1. **Available** — the feature has a direct equivalent in External ID and should transfer with reasonable, mostly-configuration effort.
2. **Custom Development Required** — the feature exists conceptually but needs new engineering work to reproduce, most often as a custom authentication extension (rung 8), because the old orchestration-step mechanism it depended on doesn't exist in the new model.
3. **Not Currently Supported** — the feature isn't available in External ID today, but nothing in the documentation says it never will be; this is a present-tense gap, not a permanent one.
4. **Architecture Incompatible** — the feature depends on something structurally foreign to the external-tenant model itself (the IEF orchestration-step model, for instance), not just a missing config option. This is the strongest of the four verdicts and usually means the feature has to be redesigned around External ID's actual primitives, not ported.

**The critical interpretive move: these verdicts are a scoping instrument, not a go/no-go gate.** It is tempting to read "Architecture Incompatible" on a feature as "External ID can't do what we need, stop the migration." That's the wrong read. The four verdicts are answering a narrower, more useful question: *for this specific piece of policy logic, how much work and what kind of work does moving it cost?* "Available" answers scope with "configuration effort." "Custom Development Required" answers scope with "an engineering project, likely a custom authentication extension." "Not Currently Supported" answers scope with "wait, work around it, or don't migrate this flow yet." "Architecture Incompatible" answers scope with "redesign this piece from first principles in the new model — it will not port." Every one of those is a scope statement about a *piece* of the estate, not a verdict about the *whole* migration. A tenant with one Architecture Incompatible feature among fifty flows is a very different situation from a tenant whose core sign-in flow is entirely built on it — but in both cases, the right next step is the same: turn the verdict into a backlog item and estimate it, not treat it as an automatic stop sign.

Here is the shape of that whole migration lifecycle, from first assessment through the eventual B2C decommission — including the branch where the honest answer is to stay on B2C:

```mermaid
stateDiagram-v2
    [*] --> Assess: existing B2C estate found
    Assess --> RunAnalyzer: get IEF Policy Administrator<br/>or Global Administrator role
    RunAnalyzer --> Triage: read four verdicts per feature
    Triage --> SizeBacklog: convert verdicts into<br/>sized engineering tasks
    SizeBacklog --> Decide: weigh sized backlog<br/>against business drivers

    Decide --> StayOnB2C: cost outweighs benefit<br/>right now
    StayOnB2C --> [*]: supported "at least<br/>May 2030" (a floor, not a deadline)

    Decide --> BuildExtensions: cost justified,<br/>proceed
    BuildExtensions --> Coexistence: both authorities<br/>live simultaneously
    Coexistence --> MigrateFlow: move one flow,<br/>verify under real traffic
    MigrateFlow --> Coexistence: rollback window open,<br/>next flow queued
    MigrateFlow --> AllFlowsVerified: rollback window<br/>closed, flow stable
    AllFlowsVerified --> Coexistence: more flows remain
    AllFlowsVerified --> Cutover: every flow moved<br/>and verified
    Cutover --> DecommissionB2C: separate, later decision
    DecommissionB2C --> [*]
```

### Coexistence, not a flag day

Once the scope is known, the migration itself should not be designed as a single cutover event — "we flip a switch on a Tuesday night and everyone is on External ID by Wednesday morning." That's the equivalent of cutting all the power to rewire the whole house at once: it maximizes blast radius and gives you no way back if something's wrong that the analyzer (which only reads *policy*, not runtime behavior) didn't catch.

The safer shape is **coexistence with two live authorities**, run for a bounded but real window:

- Both the B2C tenant and the External ID external tenant are live, issuing tokens, and accepting sign-ins **simultaneously**, for some period of time.
- Traffic — whole flows, whole client applications, or whole cohorts of users — moves from the B2C authority to the external-tenant authority incrementally, not all at once. A common shape is flow-by-flow: migrate the lowest-risk sign-in flow first, verify it in production against real traffic, then move the next one.
- Each moved piece needs a **rollback path** back to the B2C authority for a defined window, in case something the analyzer's read-only policy scan couldn't see (a runtime edge case, a claims-mapping subtlety, a downstream API's assumption about token shape) surfaces only under real traffic.
- Only once every flow has been moved and verified — and the rollback window for the last one has closed — does the B2C tenant actually get decommissioned, and that decommissioning is a separate, later decision from "the migration is functionally complete."

This is more operational overhead than a flag day, and it's supposed to be. The point of running two authorities at once is that a mistake in the new one has a working fallback, instead of an outage.

That topology, drawn as traffic flow rather than as a timeline, looks like this — two authorities live at once, with the client-routing layer as the only thing that knows which flows have moved:

```mermaid
flowchart LR
    Clients["Client apps<br/>(web / mobile / SPA)"] --> Router{"Flow routing layer<br/>(feature flag / proxy /<br/>client-side logic)"}

    Router -- "flows not yet migrated" --> B2C["Azure AD B2C tenant<br/>(custom policies, IEF)"]
    Router -- "flows migrated<br/>and verified" --> EID["External ID<br/>external tenant<br/>(ciamlogin.com authority)"]

    B2C -. "rollback path,<br/>bounded window" .-> Router
    EID -. "verified stable,<br/>rollback window closed" .-> Decommission["B2C decommission<br/>(separate later decision)"]

    style B2C fill:#f5deb3,stroke:#8b7355
    style EID fill:#cde7d8,stroke:#3a7a5d
```

And the analyzer's four verdicts feed a decision the same way every time — into a sized backlog item, never straight into a stop/go call:

```mermaid
flowchart TD
    V["Analyzer verdict<br/>on one detected feature"] --> Q1{"Which of the<br/>four verdicts?"}

    Q1 -- Available --> A1["Engineering task:<br/>configuration only"]
    Q1 -- "Custom Development<br/>Required" --> A2["Engineering task:<br/>build a custom auth extension<br/>(rung 8 limits apply)"]
    Q1 -- "Not Currently<br/>Supported" --> A3["Product decision:<br/>defer this flow, or<br/>workaround, or wait"]
    Q1 -- "Architecture<br/>Incompatible" --> A4["Product + engineering decision:<br/>redesign from External ID<br/>primitives, no direct port"]

    A1 --> Backlog["Sized backlog item"]
    A2 --> Backlog
    A3 --> Backlog
    A4 --> Backlog

    Backlog --> Decide["Migration go/no-go decision<br/>(Step 5) — made from the<br/>whole sized backlog,<br/>never from one verdict alone"]
```

---

## The workflow (copy this)

**Step 1 — Determine which decision you're actually making.** Is there an existing B2C tenant with real production traffic, or is this genuinely greenfield? This changes everything downstream — don't run a migration-scoping process on a greenfield decision, and don't run a platform-comparison process on an estate that already has committed infrastructure and users.

**Step 2 (greenfield) — Score the four criteria against your org's actual facts.** For each of Microsoft-stack gravity, the extensibility ceiling, the Conditional Access subset, and MAU economics, write down what's actually true for this org — not a generic assumption. Then check the five-item gap list (QR auth, WS-Federation, SAML artifact binding, inbound SAML encryption, CAPTCHA-on-sign-in) against hard requirements. Any hit there is a documented blocker today, not a maybe.

**Step 3 (existing estate) — Get the right role and run the analyzer.** Confirm B2C IEF Policy Administrator or Global Administrator access, go to Identity Experience Framework → Migration Policy Analyzer inside the B2C tenant, and run it. Remember it only sees custom policies — separately inventory any user-flow-based flows, since the analyzer will skip them (correctly — they map directly).

**Step 4 — Convert every verdict into a backlog item, not a scorecard.** For each feature the analyzer flags, write down: which verdict, what the concrete engineering task is (nothing for Available beyond configuration; a scoped extension-build project for Custom Development Required; a wait-or-workaround decision for Not Currently Supported; a from-scratch redesign for Architecture Incompatible), and a rough size. This turns the analyzer's report into something a team can actually plan against.

**Step 5 — Decide, with the backlog in hand, whether migration is worth it right now.** This is the actual go/no-go moment, and it happens *after* Step 4, using the sized backlog as input — not at Step 3 by eyeballing the verdict colors. A tenant that comes back mostly Available is cheap to move. A tenant with its core sign-in flow marked Architecture Incompatible might be a multi-quarter project, or might be a reason to defer migration and keep operating on B2C, which remains supported.

**Step 6 — If proceeding, design the coexistence topology before writing any migration code.** Decide which flows move first (lowest risk, easiest to verify, ideally lowest traffic), what the rollback trigger and window look like per flow, and how you'll route users to the correct authority during the transition (client-side routing logic, a feature flag, a proxy — the mechanism is org-specific and not something this guide asserts a specific tool for).

**Step 7 — Migrate flow by flow, verify each in production, then decommission last.** Move one flow, watch it under real traffic for the agreed window, only then move the next. Don't decommission the B2C tenant until every flow has been moved and its rollback window has closed.

**Step 8 — Write down, in the same document, what you don't know.** Every claim in this decision should be traceable to a source. Where the source is silent, say so explicitly rather than filling the gap with a plausible-sounding assumption. See the honesty section below for the specific list of things not to assert.

---

## Produce the artifact

A **platform-and-migration decision memo** — the artifact that makes the call defensible, in the same spirit as the architecture dossier at the end of the backend-architecture-tradeoffs ladder, but scoped to this specific decision.

```markdown
# Platform Decision: External ID vs. [alternative] — [org/system name]

## Situation
- Greenfield or existing B2C estate? [state which]
- If existing estate: tenant size, roughly how many custom policies, roughly how
  many active users, current pain points with B2C (if any).

## Greenfield criteria (skip if migrating an existing estate)
| Criterion                     | Finding for this org                         | Weight   |
|--------------------------------|-----------------------------------------------|----------|
| Microsoft-stack gravity        | [what's actually true here]                   | [H/M/L]  |
| Extensibility ceiling fit      | [does our flow fit the extension model?]      | [H/M/L]  |
| Conditional Access subset fit  | [do we need risk-based CA or ID Protection?]  | [H/M/L]  |
| MAU economics                  | [rough user count x billing shape]            | [H/M/L]  |
| Gap-list hard blockers         | [any of: QR / WS-Fed / SAML artifact /        | [Y/N]    |
|                                 |  SAML encryption / sign-in CAPTCHA required?] |          |

## Migration Policy Analyzer results (skip if greenfield)
Run date: [date]. Run by: [role used — IEF Policy Administrator / Global Admin].

| Feature/flow            | Verdict                      | Concrete task                        | Rough size |
|--------------------------|-------------------------------|----------------------------------------|------------|
| [feature]                | Available                     | Configuration only                     | [S]        |
| [feature]                | Custom Development Required   | Build [X] as a custom auth extension   | [M/L]      |
| [feature]                | Not Currently Supported       | Defer / workaround: [describe]         | [—]        |
| [feature]                | Architecture Incompatible     | Redesign from primitives: [describe]   | [L/XL]     |

User-flow-based flows not covered by the analyzer (map directly, verify manually):
- [list]

## Coexistence plan (if migrating)
- Flow migration order: [1, 2, 3, ...] with rationale for the order
- Rollback trigger and window per flow: [describe]
- Decommission gate: only after [all flows verified + last rollback window closed]

## Decision
[External ID / stay on B2C / third-party CIAM], and the one paragraph that
states the primary reason, in the spirit of a defense narrative — not a
diagram, a case.

## What we don't know (see honesty checklist)
[explicit list — see below]
```

Fill every row with a real finding, not a placeholder. A memo with blank rows is not a decision — it's a template someone was supposed to fill in later and didn't.

---

## Pitfalls

**Pitfall 1: Reading an analyzer verdict as a go/no-go answer.** "It said Architecture Incompatible, so migration is off the table" skips the actual work of finding out how big and how central that one piece is. Fix: always convert verdicts to a sized backlog (Step 4) before deciding anything.

**Pitfall 2: Assuming the analyzer saw your whole estate.** It only reads custom policies; user flows are silently excluded (correctly, per its own logic) but that means a B2C estate that's mostly user-flow-based will get a nearly-empty analyzer report that looks reassuring but tells you almost nothing. Fix: separately inventory user-flow-based flows and manually confirm they map the way the documentation says they do.

**Pitfall 3: Running the analyzer without the right role and concluding the tool doesn't exist or doesn't work.** It requires B2C IEF Policy Administrator or Global Administrator specifically. Fix: confirm role assignment before troubleshooting the tool itself.

**Pitfall 4: Designing a flag-day cutover.** Moving every flow and every user in one event maximizes the blast radius of anything the read-only, policy-only analyzer couldn't see — runtime edge cases, claims subtleties, downstream API assumptions. Fix: coexistence with two live authorities, flow-by-flow migration, and a real rollback window per flow (Steps 6-7).

**Pitfall 5: Treating passkeys as a gap because they're near the gap list.** The five documented no-equivalent-yet items are QR code auth, WS-Federation, SAML artifact binding, inbound SAML encryption, and CAPTCHA-on-sign-in. Passkeys/FIDO2 are supported for sign-in and MFA in external tenants and do not belong on that list. Fix: check the actual named list, not a fuzzy memory of "auth stuff that might be missing."

**Pitfall 6: Inventing a forced-migration deadline to create urgency.** No first-party source states that existing B2C tenants must migrate by any date. B2C is supported until at least May 2030, and that's a floor, not an end date. Fix: if you need urgency for a decision memo, base it on real business drivers (a specific unsupported feature that's blocking a current requirement, real operational pain with the current tenant), not a fabricated compliance clock.

**Pitfall 7: Filling in uncertain facts with plausible-sounding specifics.** The exact `iss` claim format, exact SDK patch versions, whether Enterprise Applications/SSO are GA or preview in external tenants, the free MAU allowance, and group/app-role parity are all things the grounding for this guide explicitly could not confirm. A decision memo that states any of these as fact is less trustworthy than one that says "unconfirmed — verify against current docs before depending on this." Fix: keep an explicit "what we don't know" section (Step 8) and populate it honestly rather than leaving it blank out of a desire to look complete.

---

## Terms used

- **Migration Policy Analyzer**: A read-only, free tool inside the Azure AD B2C tenant admin surface (Identity Experience Framework → Migration Policy Analyzer) that inspects a tenant's custom policies (not user flows) and classifies each detected feature into one of four verdicts. Runs single-tenant-per-run, English-only, and requires B2C IEF Policy Administrator or Global Administrator.
- **Verdict (analyzer)**: One of four classifications the Migration Policy Analyzer assigns per detected feature — Available, Custom Development Required, Not Currently Supported, or Architecture Incompatible. A scope statement about that one feature, not a judgment on the whole migration.
- **Coexistence**: Running the B2C tenant and the External ID external tenant as two simultaneously live authentication authorities during a migration, so that traffic can move incrementally and a rollback path exists at every step.
- **Flag day**: A cutover strategy where an entire system switches from an old authority to a new one at a single point in time, with no coexistence period. Contrasted throughout this lesson with the recommended flow-by-flow coexistence approach.
- **Rollback window**: The bounded period after a given flow is moved to the new authority during which it can still be reverted to the old authority if a problem surfaces under real traffic that the (policy-only, read-only) analyzer could not have detected.
- **Gap list (no-equivalent-yet)**: The specific, documented set of features with no current External ID equivalent — QR code authentication, WS-Federation, SAML artifact binding, inbound SAML encryption, and CAPTCHA on sign-in. Passkeys are explicitly not on this list.
- **Floor date**: A stated minimum support commitment ("at least May 2030" for B2C) that is not itself an end date or deadline. Distinguished from a forced-migration deadline, which no first-party source currently states for B2C.

---

## Going deeper

Everything asserted in this lesson traces back to the grounding sources cited across this guide — the External ID feature-comparison page, the Azure AD B2C FAQ, the service limits reference, and the Migration Policy Analyzer how-to page, all fetched from Microsoft Learn. Because Microsoft actively develops both products, the concrete facts in the "gap list" and the analyzer's four-verdict scheme are exactly the kind of thing that changes on a timescale of months, not years — re-check the current documentation before treating anything numeric or list-shaped in this lesson (the five gap-list items, the extension limits from rung 8, the Conditional Access subset from rung 7) as still accurate at the time you're using it.

The honest-uncertainty discipline this lesson closes on — stating known dates plainly, refusing to invent unconfirmed ones, and marking exactly where a first-party source goes quiet — is not specific to identity platforms. It's the same discipline the backend-architecture-tradeoffs ladder ends on with its accepted-risks register: a defensible technical decision names what it knows, names what it doesn't, and never lets the two blur together to look more certain than the sources support.

This is the end of this ladder. Rungs 1 through 9 built the vocabulary and the mechanics — tenant types, user flows, MSAL wiring, token validation, claims, identity providers and Conditional Access, extensibility, and scale. This rung is where all of it gets used to make one real, defensible call, and to know exactly where that call's evidence runs out.
