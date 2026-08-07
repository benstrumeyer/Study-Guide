# KYC, KYB and Identity Verification
> A platform cannot legally or safely pay money to a seller it can't identify — verification is the gate that stands between "connected account created" and "payout allowed."

**Tier:** 4/10 - Identity Verifier | **Lesson handle:** `kyc-kyb-identity`

## Intuition

Picture a marketplace at 2am, three days after launch. A buyer just paid $400 for a used guitar. The seller who listed it typed a name, an email, and a bank routing number into a form. Nothing else. Should the platform release that $400 to the bank account right now?

Every instinct says no, and the instinct is correct, but it's worth being precise about *why*. It isn't only "what if the seller is a scammer" — although that's part of it. It's that the platform, by routing this money, has stepped into a role that regulators, banks, and card networks all treat as sensitive: it is moving funds on behalf of someone it doesn't actually know. Financial institutions are required to know who they're moving money for and where that money is going. A marketplace platform built on Connect-shaped infrastructure inherits a slice of that obligation the moment it lets a seller receive payouts, even though the platform itself usually isn't the regulated financial institution — the payments provider underneath it is.

This is the shift the previous lesson (Account Modeler) set up: connected accounts exist as a legal and financial identity distinct from the platform's own account. But creating a connected account object in an API is trivial — a POST request with a country code. The account existing in your database is not the same as the account being *allowed to receive money*. Between those two states sits identity verification: proving the human or business behind the account is who they claim to be, isn't on a sanctions list, and can be held accountable if something goes wrong.

The mental model for this whole lesson: **verification is a gate, not a form.** The form is just how data gets collected. The gate is a live status — verified or not, for specific capabilities — that the payments infrastructure checks before it lets a single dollar move outbound. Your job as the platform is less "build a KYC form" and more "understand what the gate requires, and get out of the way of it as much as possible."

## What's actually happening

### Two different questions: KYC and KYB

"Know Your Customer" (KYC) applies when the connected account is an individual person — a freelancer, a solo seller, a driver. The payments provider needs to confirm a real person exists behind the account: legal name, date of birth, address, and a government-issued ID number (or an actual ID document, depending on risk level and jurisdiction).

"Know Your Business" (KYB) applies when the connected account is a registered business entity — an LLC, a corporation, a partnership. This is a heavier lift conceptually, because a business isn't a single verifiable human — it's a legal fiction with humans behind it. KYB typically needs to establish: the business is legally registered (tax ID / registration number), what it actually does, and — critically — who the *beneficial owners* are. A beneficial owner is a real person who owns or controls a meaningful share of the business (commonly a threshold like 25%+ ownership, though exact thresholds are jurisdiction- and provider-defined and you should not hardcode a number in your product logic without checking current requirements). Regulators care about beneficial ownership because it's how shell companies and money laundering get uncovered — you can't hide behind "the LLC did it" if the LLC's real owners are on file.

A single marketplace usually needs to support both shapes, because sellers show up as both individuals and registered businesses, sometimes switching from one to the other as they grow (a hobbyist seller incorporates once volume picks up).

> **Common misconception:** "KYC/KYB is a one-time signup step, like email verification." It isn't. Verification is a *standing state* that can be re-triggered — a large volume spike, a change in payout country, an expired ID, or a regulatory rule change can all cause the payments provider to demand new information from an already-verified account before it will keep paying out. Treat verification as something you monitor continuously, not something you check off once.

### Requirements are conditional, not fixed

Here's the part that surprises people building their first Connect-shaped integration: there is no single fixed checklist of "the fields we need." What's required depends on:

- **The account's country.** A US individual seller and a German individual seller are asked for different documents, because the underlying regulatory regime (and the payments provider's read of it) differs by jurisdiction.
- **The account's business type.** Individual vs. sole proprietor vs. company vs. non-profit each carry different required fields.
- **What the account is trying to do.** This is the *capabilities* concept — an account might request the ability to receive card payments, hold a balance, or receive payouts to a bank account, and each capability can carry its own verification requirement. An account might be fully able to receive charges but still blocked from payouts specifically, because payout is the higher-risk capability (it's money actually leaving the regulated system into the outside world).
- **Volume and risk signals.** An account processing $200/month and one suddenly processing $50,000/month may face different scrutiny even with identical business types, because risk scales with exposure.

This is why you should think of requirements as something the payments provider *tells you*, dynamically, per account — not something you can bake into a static onboarding form and forget. A well-built integration treats "what does this account still need" as a value to fetch and react to, not a constant.

### Capabilities and requirements as the payout gate

The concrete mechanic: a connected account has one or more **capabilities** (e.g., the ability to receive transfers, the ability to be charged directly). Each capability has a status — something like inactive, pending, or active — and each capability that isn't active yet has an associated set of **requirements**: specific pieces of information still missing. Some requirements are `currently_due` (needed now, often before the account can transact at all, or before a deadline), and some are `eventually_due` (needed before some future threshold, like a volume cap, is crossed).

The payout capability specifically is the one that matters most for this lesson's promise: *you cannot pay out to an account until its payout-relevant capability is active*, which means until its requirements are satisfied. This is the literal mechanism behind "you can't pay an unverified seller" — it isn't a policy the platform enforces by choice, it's a hard gate enforced by the infrastructure underneath, because the infrastructure is the one carrying the regulatory obligation.

```mermaid
stateDiagram-v2
    [*] --> AccountCreated: platform creates connected account
    AccountCreated --> InfoSubmitted: seller completes onboarding
    InfoSubmitted --> UnderReview: identity data sent for verification
    UnderReview --> Verified: checks pass
    UnderReview --> RequirementsAdded: checks fail or more info needed
    RequirementsAdded --> InfoSubmitted: seller resubmits
    Verified --> PayoutsEnabled: payout capability active
    Verified --> ReVerificationTriggered: risk signal, expired doc, volume spike
    ReVerificationTriggered --> InfoSubmitted
    PayoutsEnabled --> ReVerificationTriggered: later trigger
```
**A connected account cycles between "verified" and "needs more" for its whole lifetime — payout access is only ever a snapshot of that cycle, never a permanent unlock.**

### Hosted onboarding: keeping the data off your servers

The naive design is to build your own form: collect the seller's legal name, SSN or tax ID, date of birth, address, and bank account number, and submit that to the payments API yourself. This is legal and supported in many cases, but it comes with a heavy cost the ladder up to now hasn't required you to think about: **you are now handling sensitive personal and financial identity data**, which pulls your own servers into a much larger compliance surface — secure storage, breach liability, retention rules, and (for anything card-data-adjacent) PCI scope, which is its own topic later in this ladder.

The alternative — and the default recommendation from every Connect-shaped provider — is **hosted onboarding**: the platform redirects the seller to a page hosted by the payments provider (or embeds a provider-hosted component), the seller fills in their own identity information directly into the provider's systems, and the platform never touches the raw values. The platform gets back an account ID and a stream of status/requirement updates — never the SSN, never the ID scan.

This is the identity-verification equivalent of a hosted checkout page for buyers: instead of building the trust-critical, liability-heavy surface yourself, you redirect to infrastructure that specializes in it and only handle the *result*.

```mermaid
sequenceDiagram
    participant Seller
    participant Platform
    participant Provider as Payments Provider (Connect)

    Platform->>Provider: create connected account (country, type)
    Provider-->>Platform: account ID, capability=inactive, requirements=[...]
    Platform->>Provider: request hosted onboarding link for account ID
    Provider-->>Platform: one-time onboarding URL
    Platform->>Seller: redirect to onboarding URL
    Seller->>Provider: submits legal name, ID, bank details directly
    Provider->>Provider: run identity checks
    Provider-->>Platform: webhook — account.updated (capability status, remaining requirements)
    Platform->>Platform: gate payout eligibility on capability=active
```
**The seller's sensitive identity data flows to the provider directly — the platform only ever sees status updates, never the raw values.**

Two things fall out of this pattern that are worth naming explicitly:

1. **The platform's job shifts from "collect and validate identity data" to "orchestrate and react to status."** You create the account, generate onboarding links, and listen for webhook events telling you the account's capability/requirement state changed. Your UI work is showing the seller "here's what's still missing" and re-generating a fresh onboarding link when they need to add more — not building form validation for tax ID formats across 40 countries.
2. **Re-verification and expiring links are normal, not edge cases.** Onboarding links are typically short-lived and single-use for security reasons. Requirements can reappear (a document expires, a regulatory refresh happens, a volume threshold is crossed). Build the "requirements changed, seller needs to go back through onboarding" path as a first-class flow, not a rare exception handler.

### Why this gate exists (the honest version)

It's worth being blunt about the two reasons this exists, because conflating them leads to bad product decisions:

- **Regulatory reason:** the payments provider, and by extension anyone routing money through it, operates under anti-money-laundering (AML) and counter-terrorist-financing obligations in the jurisdictions it serves. Knowing who receives funds is a legal requirement on the provider, not a nice-to-have.
- **Risk reason, independent of regulation:** even if there were zero regulatory requirement, paying out to an unverified party is just bad risk management. An unverified seller who takes a buyer's money and vanishes leaves the platform holding the reputational and often financial fallout (this connects directly to the fraud/reserves lesson later in this ladder).

Both reasons point the same direction — verify before you pay — but only the first one is a hard legal gate enforced by infrastructure. The second is a judgment call the platform can tune (e.g., choosing to hold payouts longer, or requiring verification earlier in the seller lifecycle than the legal minimum requires) if its risk tolerance calls for it.

## The workflow (copy this)

A concrete sequence for adding identity verification to a Connect-shaped marketplace:

1. **Decide account types you support.** Individuals only, businesses only, or both. This determines whether you need to handle both KYC and KYB flows.
2. **At seller signup, create the connected account object** via API, specifying country and (if known) business type. Do not attempt to collect identity fields yourself at this stage — just create the shell account.
3. **Immediately check the account's capability/requirement state.** It will come back with payout-related capabilities inactive and a list of currently-due requirements.
4. **Generate a hosted onboarding link and redirect the seller.** Let the provider's hosted flow collect legal name, ID, address, bank details, and (for businesses) beneficial ownership info.
5. **Register a webhook handler for account update events.** This is your source of truth for "did this account's status change" — don't poll, and don't assume onboarding completion means verification passed; those are separate events.
6. **Store only the status, not the underlying data.** Persist capability states and a boolean-ish "is this seller payout-eligible" flag in your own database for fast UI checks. Do not persist SSNs, ID images, or raw bank account numbers on your own systems if the hosted flow kept them off your servers — reintroducing them defeats the purpose.
7. **Gate every payout-triggering action on current capability status**, not on a cached "verified" flag from account creation time. Re-check (or trust a fresh webhook-driven status) at the moment of payout, since status can regress.
8. **Build a "requirements outstanding" UI state for sellers.** When webhooks report new or still-pending requirements, show the seller exactly what's missing and link them back into a fresh hosted onboarding session — don't leave them in a silent "still pending" limbo.
9. **Handle re-verification triggers as a normal lifecycle event**, not a bug: volume spikes, country changes, and document expiry can all move a previously-active capability back to inactive.

## Produce the artifact

Write a one-page **Verification Gate Map** for a hypothetical marketplace of your choosing (e.g., a freelance-services marketplace, a handmade-goods marketplace, a local-services marketplace). Include:

1. **Account types you'll support** — individual sellers, business sellers, or both — and one sentence on why.
2. **A capability table**: for each capability your sellers need (e.g., "receive transfers," "hold balance," "receive card payments"), note whether it's required for your marketplace and roughly when in the seller lifecycle it needs to become active (at signup? before first sale? before first payout?).
3. **A sequence sketch** (reuse the shape of the sequence diagram above) showing where hosted onboarding sits relative to your own signup flow — specifically, what your platform's database stores immediately after onboarding versus what only the provider holds.
4. **Three re-verification triggers** you'd expect for your specific marketplace, and for each, one sentence on what the seller-facing UI should say when it happens.

This isn't a coding exercise — it's a design artifact that forces you to separate "what my platform touches" from "what the payments provider touches," which is the core discipline this lesson is teaching.

## Pitfalls

- **Building your own identity-collection form "to keep it simple."** It looks simpler upfront and is dramatically more complex downstream — you inherit secure-storage, retention, and compliance burdens that hosted onboarding exists specifically to avoid. Default to hosted flows unless you have a specific, well-understood reason not to.
- **Treating "onboarding complete" as "verified."** The seller finishing the hosted form and the payments provider actually approving the identity checks are two different moments, often separated by an asynchronous review window. Gate payouts on capability status, not on form completion.
- **Caching a "verified" flag once and never re-checking it.** Verification can regress. An account that was payout-eligible last month can lose that status due to an expired document or a new regulatory requirement. Read status fresh (via webhook-driven updates), don't treat it as a permanent unlock.
- **Assuming KYC and KYB need the same fields.** Business accounts need beneficial-ownership data individuals never provide, and individual accounts need personal ID data a business entity doesn't have. Building one generic "identity form" for both leads to a broken experience for whichever type you didn't design for.
- **Assuming requirements are the same across every country.** Hardcoding a US-shaped requirement list (SSN, US bank routing/account number) breaks the moment you onboard a seller from another jurisdiction. Let the provider's dynamic requirements response drive your UI instead of hardcoding fields.
- **Leaving sellers in silent limbo when requirements reappear.** If a webhook reports new outstanding requirements and your platform doesn't surface that to the seller with a clear next step, you get a seller who can't understand why their payouts stopped and a support ticket that's expensive to unwind.
- **Confusing "capable of being charged" with "capable of being paid out."** These are often separate capabilities with separate, independently-gated requirements. An account can legitimately be able to receive orders (charge capability active) while still blocked from being paid (payout capability inactive) — that gap is exactly where the "hold" step from the Flow Tracer lesson often has to widen.

## Terms used

- **KYC (Know Your Customer):** identity verification process for individual persons — confirming a real, specific human exists behind an account.
- **KYB (Know Your Business):** identity verification process for registered business entities — confirming legal registration and identifying beneficial owners.
- **Beneficial owner:** a real person who owns or controls a significant share of a business account, and who must be identified as part of KYB.
- **Capability:** a specific power a connected account can be granted (e.g., receiving transfers, receiving card charges), each with its own active/inactive status.
- **Requirement:** a specific piece of missing information or documentation blocking a capability from becoming active; may be currently due or eventually due.
- **Hosted onboarding:** an identity-collection flow hosted by the payments provider itself, so sensitive personal/financial data never touches the platform's own servers.
- **AML (Anti-Money-Laundering):** the category of regulation that motivates identity verification before money is allowed to move to a new party.
- **Payout gate:** the informal term this lesson uses for the mechanism by which an inactive payout capability blocks any transfer of funds to a connected account, regardless of the platform's own intentions.

## Going deeper

- Read your chosen payments provider's current documentation on account capabilities and requirements directly before implementing anything — the specific field names, thresholds, and country-by-country requirement sets change over time and are exactly the kind of detail this lesson deliberately keeps qualitative rather than fabricating specifics.
- Look at how your provider represents "eventually due" vs "currently due" requirements, and think through what UI treatment each deserves — a seller shouldn't be alarmed by a requirement that only matters once they hit a future volume threshold.
- Consider reading up on the general shape of AML/KYC regulation (e.g., how "beneficial ownership" thresholds are typically defined) at a conceptual level, understanding that exact thresholds are jurisdiction-specific and something to verify against current sources rather than memorize.
- The next lesson (Split Router) assumes every connected account you're routing money to is already past this gate — worth sitting with how much of the "split payment" logic silently depends on identity verification having already happened.

## Check yourself

<details>
<summary>Answers</summary>

1. **Why can't a platform simply pay out to a connected account the moment it's created in the API?**
   Because creating the account object is just a database-level shell — the payout capability starts inactive with outstanding requirements, and the underlying payments infrastructure won't move funds to an account until identity verification satisfies those requirements. This is a hard technical/regulatory gate, not a platform policy choice.

2. **What's the core difference between KYC and KYB, and why does a marketplace often need both?**
   KYC verifies an individual person's identity; KYB verifies a registered business's legal existence and identifies its beneficial owners. A marketplace needs both because sellers show up as both individuals and businesses, sometimes switching from one to the other over time.

3. **Why is hosted onboarding the recommended default over building your own identity-collection form?**
   Hosted onboarding keeps sensitive identity and financial data (SSNs, ID documents, bank details) off the platform's own servers, avoiding the compliance, secure-storage, and liability burden of handling that data directly — the platform only receives status updates, not raw values.

4. **A seller was verified and receiving payouts fine for six months, then payouts suddenly stopped. What's likely happening, and what's the wrong way to have built the system such that this surprises you?**
   A re-verification trigger likely fired — an expired document, a volume spike, a country/entity change, or a regulatory update — moving a capability back to inactive with new requirements. It's a surprise only if the platform cached a one-time "verified" flag instead of treating verification status as a continuously-monitored, webhook-driven state.

5. **What's the difference between a capability being "inactive" and having "requirements," and why does the distinction matter for UI design?**
   A capability's status (active/inactive) tells you *whether* an account can currently do something (like receive payouts); its requirements tell you *what specific thing* is blocking it. UI needs both — a status to gate the action, and requirement details to tell the seller exactly what to go fix.

</details>

## TL;DR

- Creating a connected account is not the same as that account being allowed to receive money — a **payout gate**, enforced by the underlying payments infrastructure, sits between the two.
- **KYC** verifies individuals; **KYB** verifies businesses and their beneficial owners. Marketplaces with mixed seller types need both.
- Verification requirements are **dynamic, not fixed** — they vary by country, business type, requested capability, and risk/volume signals, and can change over an account's lifetime.
- **Capabilities** (e.g., receive transfers, receive charges) each carry their own active/inactive status and their own outstanding **requirements** — an account can be able to receive orders while still blocked from being paid.
- **Hosted onboarding** lets the payments provider collect sensitive identity data directly from the seller, keeping the platform out of that compliance surface — the platform only ever sees status, not raw values.
- Gate payout-triggering logic on **live capability status**, not a cached "verified" flag from signup time — verification can regress.
- Build "requirements outstanding" and "re-verification needed" as first-class, expected UI states, not rare exceptions.
- This gate exists for two overlapping but distinct reasons: legal AML obligation on the payments provider, and independent risk management for the platform — both point the same direction, but only one is a hard rule.
