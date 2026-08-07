# Clients, Accounts, and Ownership: The Model That Gets Rewritten

> The relationship between a person and a pile of money is not "belongs to." It's a set of roles, each with a start date, an end date, and a specific set of things it authorizes.

**Tier:** Novice
**Lesson handle:** model it correctly.

## TL;DR

- "One client, one account" is the schema every new engineer in this domain writes first, and it is wrong within a year — real households have joint accounts, trusts, custodial accounts for kids, and multiple advisors.
- The durable shape separates three concerns: **Party** (a person or legal entity), **Account** (a registration with a custodian, holding assets), and **AccountParty** (a temporal join table carrying a *role* — owner, trustee, beneficiary, custodian, authorized agent).
- **Household** is not a table you join accounts to by a foreign key and forget — it's a mutable, effective-dated grouping that changes when people marry, divorce, or a kid turns 18.
- Registration type (individual, joint tenants, IRA, trust, custodial/UTMA, corporate) determines which roles are even legal on an account, and drives tax treatment downstream.
- Ownership in this domain is not a description field — it's an **authorization surface**: it answers "who is allowed to see this, instruct on this, and be paid from this," and it changes over time without ever losing the old answer.
- The single most common new-engineer mistake is modeling roles as columns (`owner_id`, `trustee_id`) instead of rows in a temporal relationship table — it works for the demo and breaks the first time a trustee changes.
- Every role assignment needs a start date and often an end date; "who was the trustee of this account on March 3, 2023" is a real question auditors and compliance ask.

## Intuition

Picture a house. Naively you'd model it as `house.owner_id = person_id` — one house, one owner, done. But real houses have a deed with multiple names on it, a mortgage lender with a lien, a property manager who can authorize repairs but doesn't own it, and maybe a trust that technically holds title while a family member lives there. The deed office doesn't store "owner" as a single field — it stores a **registry of interests**, each with its own legal character, and that registry changes over time (someone refinances, someone dies, someone is added to the deed).

A wealth management account is the financial version of that house. It is never just "Bob's account." It might be:

- Bob and his wife Carol's joint brokerage account (both can trade, both own the assets).
- An IRA legally owned solely by Bob (Carol has no ownership interest, even though they're married and it shows up on the same household statement).
- A trust account where Bob is the *trustee* — he can instruct trades and is legally responsible for it — but the *beneficiaries* are his kids, who own the economic benefit but can't touch the account.
- A custodial account (UTMA) where Bob is the custodian for his minor daughter, who is the actual owner, until she turns 18 or 21 depending on the state, at which point the account's whole registration changes character.

Every one of these is a different *shape* of "who's involved and what can they do," and your schema needs to represent all of them without a special case per registration type. That's the whole lesson: stop modeling "who owns this" as an attribute, and start modeling it as a set of time-boxed relationships.

## What's actually happening

### The four building blocks

**Party.** In industry vocabulary a "party" is any legal person who can be a party to a relationship — an individual human, or a legal entity (a trust, a corporation, an estate). This is a standard modeling pattern borrowed from broader business systems (see [Party modeling in relational-databases](../../relational-databases/_index.md) if that pattern is new to you) and it matters here because a trust is not a person but needs to be addressed, mailed statements, and screened for KYC/AML just like one. Treat "individual" and "legal entity" as two subtypes of the same superclass, because both can hold roles on an account.

**Account.** The account is the actual container of assets held at a custodian — it has a custodian account number, a **registration type**, and eventually positions, transactions, and a cash balance. The registration type is not cosmetic — it is the legal character of the account and it determines what's even possible. Common registration types you'll see on a whiteboard:

| Registration type | What it means | Who can legally hold what role |
|---|---|---|
| Individual | One natural person owns it outright | One owner; optional authorized agent |
| Joint Tenants (JTWROS) | Two or more owners, each with full rights, survivorship on death | Two or more co-owners |
| IRA (Traditional/Roth/SEP/etc.) | Tax-advantaged retirement account, always single-owner by law | Exactly one owner; a named beneficiary for death |
| Trust | Assets legally titled to a trust, administered per a trust document | Trustee(s) (control), beneficiary/beneficiaries (economic interest), sometimes a grantor |
| Custodial (UTMA/UGMA) | Assets owned by a minor, managed by an adult until majority | Custodian (control), minor (owner) — role set changes at majority |
| Corporate/Entity | Owned by a business entity, not a person | Authorized signer(s) acting on the entity's behalf |

**AccountParty (the relationship).** This is the join between Party and Account, and it is the piece almost every new engineer underbuilds. It is not a foreign key on the account row — it's its own table, with a **role** (owner, trustee, beneficiary, custodian, authorized agent, power of attorney) and **effective dates**. The same person can hold different roles on different accounts, and different roles on the *same* account over time (a successor trustee steps in after the original trustee dies; the account doesn't get recreated, the relationship changes).

**Household.** A household is a business-defined grouping of accounts and parties for reporting, billing, and advisory purposes — not a legal or custodial concept at all (the custodian doesn't know or care about your household grouping; it's internal to the advisory firm's books). It is deliberately loose: a household might include a married couple's joint account, each spouse's individual IRA, a trust they set up, and their college-age kid's custodial account, all billed and reported together even though legally they're unrelated registrations. Households are also mutable and effective-dated — a divorce splits a household into two, a re-marriage merges two into one, and every one of those transitions has a date, because the firm needs to answer "what was in the Smith household as of last quarter's statement" even after the split.

**What this means for the schema:** if you take away one sentence from this lesson, it's this — *ownership is a relationship with a lifespan, not an attribute with a value.* Every place you're tempted to write `owner_id` on the account table, stop and ask "could there be more than one, could it change, and will someone need to ask who it was as of a past date?" In this domain the answer is almost always yes.

### Why "one client, one account" dies

New engineers (and no shame in this — it's the obvious first cut) usually start with:

```
Client (id, name, email, ...)
Account (id, client_id, balance, ...)
```

This survives approximately the first sprint. Then someone asks for a joint account (two clients, one account — foreign key breaks), then a trust account (the trustee isn't the "client" in any normal sense, and the beneficiaries need to show up on statements even though they don't have login credentials), then a household rollup for billing (a fee schedule that spans five accounts owned by three different legal parties), then a change of trustee mid-year (the old model has no way to say "who was the trustee before June" without destroying history), then a custodial account transitioning to adult ownership at age 18 without ever closing and reopening the account (the underlying account number and its transaction history must persist, only the roles change).

Every one of these forces a migration if you started with `owner_id`. If you start with Party / Account / AccountParty(role, effective dates) / Household, all of them are just new rows, not new columns or new tables.

### Roles as an authorization surface, not a description

The reason this matters more here than in, say, a typical CRUD app is that in wealth management, a role isn't just informational — it directly gates what the system will *let happen*. An "owner" role authorizes withdrawals and trade instructions and receiving 1099 tax forms. A "trustee" role authorizes trading and distributions per the trust document, but the trustee is not the tax owner — the beneficiaries usually are, for tax purposes, depending on trust type. A "beneficiary" role, before the owner's death, typically authorizes *nothing* operationally — they may not even be able to see the account — but it matters enormously for what happens on a death event. An "authorized agent" or "power of attorney" role lets someone instruct trades on an account they don't own at all.

If your system encodes ownership only as a description (a name printed on a statement) rather than as an actual authorization check ("does this party, in this role, on this date, have the right to do X"), you will eventually build a feature — trade entry, document access, a client portal login — that either lets the wrong person do something or blocks the right person. This is exactly the kind of thing that shows up as a finding in an internal audit, not a runtime crash — it fails silently until someone reviews access.

## What this means for the schema

Here is the shape that survives, as an illustrative entity sketch — column names and types are illustrative, not a spec:

```
Party
  party_id           PK
  party_type         'individual' | 'trust' | 'corporation' | 'estate'
  legal_name
  tax_id             (SSN or EIN, encrypted at rest)
  date_of_birth      (individuals only, nullable)
  ... KYC/AML fields, address, etc.

Account
  account_id         PK
  custodian_account_number
  registration_type   'individual' | 'joint_twros' | 'ira_traditional' | 'ira_roth'
                       | 'trust' | 'custodial_utma' | 'corporate' | ...
  custodian_id        FK -> Custodian
  opened_date
  closed_date         nullable

AccountParty
  account_party_id   PK
  account_id         FK -> Account
  party_id           FK -> Party
  role               'owner' | 'joint_owner' | 'trustee' | 'beneficiary'
                       | 'custodian' | 'authorized_agent' | 'power_of_attorney'
  effective_date
  end_date           nullable  -- null means "currently in effect"
  ownership_pct      nullable  -- relevant for joint/trust economic splits

Household
  household_id       PK
  household_name

HouseholdAccount
  household_id       FK -> Household
  account_id         FK -> Account
  effective_date
  end_date           nullable

HouseholdParty
  household_id       FK -> Household
  party_id           FK -> Party
  effective_date
  end_date           nullable
```

A few design decisions in this sketch worth calling out explicitly:

**AccountParty rows are never updated in place, they're closed and a new one is opened.** When a trustee changes, you don't `UPDATE AccountParty SET party_id = new_trustee`. You set `end_date` on the old trustee's row and insert a new row for the new trustee with its own `effective_date`. This is the same append-preserving discipline you'll see for tax lots and transactions elsewhere in this guide — see [Positions, Lots, and Cost Basis](./L04-positions-lots-cost-basis.md) — the domain-wide instinct is: don't destroy the historical answer to "what was true on date X."

**Registration type constrains which roles are legal, and that's a business rule, not just documentation.** An IRA cannot have a `joint_owner` role — the tax code doesn't allow joint IRA ownership — so if your validation layer doesn't enforce that, someone will eventually create a joint IRA in the UI and it'll be a mess to unwind. This is exactly the kind of domain invariant that belongs in the write path, not just in a training doc — see [Authorization](../../authorization/_index.md) for how to structure "this role is invalid on this entity type" checks generally.

**Household membership is many-to-many and time-boxed, not a foreign key on Account.** An account can move between households (a divorce splits a joint household into two individual ones; the joint account itself might get split too, into two new accounts, or retitled). If Household were a single `household_id` column on Account, you'd lose the ability to answer "which household was this account in when the Q2 statement was generated."

**Ownership percentage matters for economics, role does not imply percentage.** A joint account is often 50/50, but not always — some joint registrations allow unequal ownership splits for tax purposes, and beneficiary designations on a trust can be unequal (60% to one child, 40% to another). Don't assume `role = owner` means "100% of one owner" — model the percentage as a separate field, and validate that the percentages of parties in an economic-ownership role sum to 100% as of any given date.

## The workflow (copy this)

When you're in a requirements meeting and someone starts describing "the client" or "the account owner," here's the order of questions that will make you sound like you've done this before:

1. **"Is this a person or a legal entity?"** — establishes whether you're dealing with a Party that's an individual or a trust/corporation, which changes what fields even apply (date of birth vs. formation date, SSN vs. EIN).
2. **"What's the registration type?"** — this single answer tells you the legal shape of the account and which roles are even possible. Ask it before you ask who the owner is.
3. **"Who holds which role, and since when?"** — don't accept "the owner is Bob" as a complete answer. Ask whether there are joint owners, trustees, beneficiaries, or an authorized agent, and whether any of those relationships have an end date already on the books (a scheduled trustee succession, a beneficiary who turns 18 next year).
4. **"Does this account belong to a household, and could that household change?"** — surfaces whether you need household-level billing/reporting logic, and whether the household grouping itself needs its own history.
5. **"What does this role authorize, specifically?"** — for any new feature (trade entry, statement access, a portal login), ask explicitly which roles are allowed to trigger it. Don't infer from "they're on the account."
6. **"If this role changes, what happens to history?"** — ask whether past statements, past authorizations, and past reports need to reflect the *old* role-holder as of their date, or whether it's acceptable to only ever show current state. In this domain, it's almost never acceptable to only show current state.

## Produce the artifact

Two artifacts worth having in your back pocket for this rung:

**1. An ER sketch** (Mermaid) of the core shape, to sanity-check against whatever the firm's actual platform does:

```mermaid
erDiagram
    PARTY ||--o{ ACCOUNTPARTY : "holds role via"
    ACCOUNT ||--o{ ACCOUNTPARTY : "has roles held via"
    ACCOUNT }o--o{ HOUSEHOLD : "grouped into (time-boxed)"
    PARTY }o--o{ HOUSEHOLD : "belongs to (time-boxed)"

    PARTY {
        string party_id PK
        string party_type
        string legal_name
    }
    ACCOUNT {
        string account_id PK
        string registration_type
        string custodian_account_number
    }
    ACCOUNTPARTY {
        string account_id FK
        string party_id FK
        string role
        date effective_date
        date end_date
    }
    HOUSEHOLD {
        string household_id PK
        string household_name
    }
```
*Caption: Party and Account never touch directly — every ownership fact is a time-boxed AccountParty row, and Household is a separate time-boxed grouping over both.*

**2. A glossary of the roles**, worth keeping next to your desk in month one, because the same word means different things in different mouths (a "client" to a rep of record may mean "whoever I talk to," which is not the same as "party with an owner role"):

- **Owner** — legal and economic title-holder; authorizes trading, withdrawals, receives tax documents.
- **Joint owner** — co-owner with full rights (commonly with rights of survivorship); each joint owner can typically act unilaterally.
- **Trustee** — controls a trust account per the trust document; authorizes trades and distributions; not usually the tax owner.
- **Beneficiary** — has an economic interest (present, in a trust, or contingent, on death of an owner); typically no operational authority while the owner/trustee is active.
- **Custodian** (of a custodial account) — controls the account on behalf of a minor owner until majority; distinct from *the* custodian (the bank/broker holding the assets) — same word, two meanings, always disambiguate in conversation.
- **Authorized agent / power of attorney** — granted operational authority (trading, sometimes withdrawals) without ownership.
- **Advisor / rep of record** — not a Party role at all in the ownership sense; a separate relationship (Account-to-Employee) recording who at the firm services the account, used for billing/payout, not for asset ownership.

## Pitfalls

- **Modeling roles as columns.** `owner_id`, `trustee_id`, `beneficiary_id` on the account row. Works for the demo, breaks the moment there are two joint owners or a role change, and forces a schema migration under pressure instead of an INSERT.
- **Forgetting effective dating on the relationship, not just the account.** Even engineers who correctly build an AccountParty join table often skip `effective_date`/`end_date` on it, because it "isn't needed yet." It's needed the first time compliance asks "who was authorized on this account on the date of this disputed trade."
- **Treating Household as a single foreign key.** This silently prevents an account from ever changing households and destroys the ability to reconstruct a past household's composition — a real problem when a prior quarter's consolidated statement gets questioned.
- **Conflating "custodian" (a role on a custodial account) with "the custodian" (the bank/broker holding assets, discussed in [L01](./L01-industry-map.md)).** The word overloads in normal conversation constantly; disambiguate explicitly in your data model with distinct table/field names.
- **Assuming registration type is static.** A custodial account transitions to full individual ownership at majority; a revocable trust can become irrevocable at the grantor's death; these are real, scheduled or event-driven registration changes, not edge cases to punt on.
- **Skipping validation that role sets match registration type.** If your write path lets someone attach a `joint_owner` role to an IRA account, you've modeled the tables right but not the invariant, and the invariant is the part compliance actually cares about.
- **Assuming ownership percentages always sum cleanly.** Rounding a set of unequal trust beneficiary percentages can itself produce a reconciliation-style break if the stored percentages don't sum to exactly 100.000% — the same largest-remainder discipline used in fee proration (see [Fees, Billing, and Revenue](./L08-fees-billing-revenue.md)) applies here too.

## Common misconception

> "The account has one owner, and everyone else listed on it (trustee, beneficiary, joint holder) is just extra info I can bolt on as nullable columns."

This is the single most common wrong belief new engineers bring in, and it's understandable — most consumer apps really do have one owner per resource. In wealth management, the roles aren't extra info; they are independently meaningful legal facts, each authorizing different things, each with its own timeline, and the account can easily have zero, one, or several parties in the *same* role simultaneously (multiple co-trustees, multiple joint owners, multiple beneficiaries with unequal splits).

> "Household is just a way to group accounts by last name for a prettier statement."

Household is a business grouping used for real operational purposes — aggregated billing (see [L08](./L08-fees-billing-revenue.md)), consolidated reporting, and advisor assignment — and because it drives *money calculations* (fee proration across a household), getting its membership and its history wrong isn't a cosmetic bug, it's a billing bug.

## Check yourself

<details><summary>Why does "one client, one account" reliably break within a year of a real implementation?</summary>
Because real accounts have joint owners, trusts with trustees and beneficiaries, custodial accounts with a custodian and a minor owner, and roles that change over time (trustee succession, a minor reaching majority). A single `owner_id` foreign key can express none of these without either losing history or forcing a schema migration each time a new case shows up.
</details>

<details><summary>What's the difference between a trustee and a beneficiary, in terms of what each role authorizes?</summary>
A trustee has operational control — they can authorize trades and distributions per the trust document — but is typically not the tax owner. A beneficiary has an economic interest in the account's assets but typically no operational authority while the trust is active; their role becomes operationally relevant mainly at a triggering event like the grantor's death.
</details>

<details><summary>Why does the AccountParty relationship need effective_date and end_date, rather than just being updated in place when a role changes?</summary>
Because the firm needs to be able to answer "who was authorized on this account as of a specific past date" — for audit, dispute resolution, and compliance purposes. Updating the row in place destroys that historical answer; closing the old row and opening a new one preserves it.
</details>

<details><summary>Why is Household modeled as its own time-boxed many-to-many relationship rather than a foreign key on Account?</summary>
Because household membership changes over time (divorce splits a household, remarriage merges two) and because Households need to be reconstructable as of a past date for statement or billing questions. A single foreign key on Account can only represent the current household, permanently losing prior composition.
</details>

<details><summary>Why can't an IRA have a joint_owner role, and what does that imply for your validation layer?</summary>
IRAs are single-owner by law (a tax-code constraint on retirement accounts), so a joint owner is legally impossible regardless of what the UI allows. This means registration type must actively constrain which roles are valid on an account — that constraint belongs in the write-path validation, not just in documentation, or the system will let someone create an invalid registration.
</details>

<details><summary>Why does an unequal split of ownership or beneficiary percentages (e.g., 60/40) need the same rounding discipline discussed elsewhere in this guide for fee billing?</summary>
Because stored percentages that don't sum to exactly 100.000% (due to rounding) can themselves become a reconciliation-style break — the same largest-remainder-style discipline used to make prorated fees sum exactly to the total applies to ownership/beneficiary splits, so the parts add up to the whole.
</details>

## Terms used

- Party — see [../dictionary.md](../dictionary.md)
- Account / registration type — see [../dictionary.md](../dictionary.md)
- AccountParty / role (owner, trustee, beneficiary, custodian, authorized agent) — see [../dictionary.md](../dictionary.md)
- Household — see [../dictionary.md](../dictionary.md)
- JTWROS (joint tenants with rights of survivorship) — see [../dictionary.md](../dictionary.md)
- UTMA/UGMA (custodial account) — see [../dictionary.md](../dictionary.md)
- Rep of record / advisor of record — see [../dictionary.md](../dictionary.md)
- Effective-dated / temporal relationship — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L01 — The Industry Map](./L01-industry-map.md): who holds accounts (custodians) versus who advises on them, and why that separation matters for who even gets to record an AccountParty role.
- [L03 — Securities, Identifiers, and Corporate Actions](./L03-securities-and-identifiers.md): the next layer down — what the account actually holds, and its own identity problem.
- [L04 — Positions, Lots, and Cost Basis](./L04-positions-lots-cost-basis.md): the same append-only, never-overwrite discipline applied to tax lots instead of ownership roles.
- [L08 — Fees, Billing, and Revenue](./L08-fees-billing-revenue.md): why household composition and effective-dated advisor assignment directly drive fee proration correctness.
- [L10 — Engineering Judgment in a Regulated Shop](./L10-engineering-judgment.md): PII discipline and information barriers, which build directly on knowing exactly who is authorized to see what.
- [../../data-modeling/_index.md](../../data-modeling/_index.md): the general Party/Role/Relationship pattern this lesson specializes, if you want the underlying pattern in the abstract.
- [../../domain-driven-design/_index.md](../../domain-driven-design/_index.md): modeling roles and relationships as first-class domain concepts rather than incidental columns.
