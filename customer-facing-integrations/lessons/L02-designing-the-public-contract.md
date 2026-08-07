# The Public Contract
> Designing an API surface strangers can use without asking you questions — resources, identifiers, pagination, and what to hide.

**Tier:** 2/10 - The Public Contract | **Lesson handle:** `designing-the-public-contract`

## Intuition

Think about the difference between a conversation and a contract. A conversation tolerates ambiguity — you can say "the recent ones" and the other person asks "recent as in today, or this week?" A contract can't do that. It has to spell out exactly what "recent" means, in writing, in advance, because nobody's going to be in the room when it's read.

Your internal endpoints are conversations. You and the frontend team share a Slack channel. When something's unclear, someone asks, someone answers, the code changes by Thursday. Your public API is a contract. The people reading it are integrators you'll never meet, writing code you'll never review, deploying it to production on a timeline you don't control. If the contract is ambiguous, they will each resolve the ambiguity differently, and you will find out about it eighteen months later when you try to change something and three of them break in three different ways.

This lesson is about the actual clauses of that contract: how you name things (resources), how you let people point at things (identifiers), how you hand back more things than fit in one response (pagination), and — just as important — what you refuse to put in the contract at all (what to hide). Get the shape right here and every later rung — auth, scopes, limits, versioning — has something solid to hang off of. Get it wrong and you're versioning your way out of a hole for years.

## What's actually happening

A public API surface is a promise about *shape*, not just behavior. When a stranger reads your docs and writes code against `GET /v1/invoices/{id}`, they are not just calling a function — they are encoding assumptions into their own codebase: that invoices have IDs, that IDs look a certain way, that fetching one returns a certain set of fields, that a list of invoices arrives in a certain envelope, that fields they don't recognize are safe to ignore. Every one of those assumptions is something you either deliberately designed or accidentally implied. Strangers can't ask you which one it was.

Three design choices carry almost all of that weight.

**Resources over actions.** Internal APIs often grow around procedures — `POST /doThing`, `POST /processOrder`, `POST /recalculatePricing`. That's fine when the caller is your own frontend, which was written by someone who can read the backend source or walk over and ask. It's not fine for a stranger, because a verb-shaped API has no consistent grammar — every endpoint is its own dialect, and the integrator has to learn each one from scratch. A resource-shaped API — nouns, not verbs, with a small fixed set of things you do to any noun (list, fetch, create, update, delete) — means an integrator who has read *one* endpoint's docs already has a strong guess about how every other endpoint behaves. That guessability is the entire point. It's what lets someone build against your API from the docs alone, without a support ticket.

**Identifiers as promises.** An ID is the one piece of data a caller is guaranteed to store somewhere outside your system — in their database, their logs, their support tickets, sometimes hard-coded in a script that runs unattended for years. That means an ID format is one of the most durable commitments you will ever make. If you hand out sequential integers (`/orders/4821`), you've told the world three things you probably didn't mean to: roughly how many orders you have, that order 4820 exists and can probably be enumerated, and that IDs are guessable well enough to be worth trying. Opaque, prefixed, random identifiers (`ord_9f8c2a...`) leak none of that, and the prefix is free documentation — anyone staring at a raw ID in a log file instantly knows what kind of object it names. The other identifier promise is permanence: once an ID is issued, it must keep resolving to the same object forever, or to a clear "gone" response, because you cannot reach into a stranger's codebase and change what they persisted.

**Pagination as the shape of "many."** Every "list" endpoint eventually returns more than fits in one response, and how you communicate "there's more" is a contract decision, not an implementation detail. Offset-based pagination (`?page=3&per_page=50`) is intuitive but silently corrupts under concurrent writes — insert a row while someone's paging through and they'll either see an item twice or miss one, and they'll never know it happened. Cursor-based pagination (`?after=ord_9f8c2a...`) is stable under mutation because the cursor points at a specific item's position rather than a numeric offset, at the cost of being less convenient for "jump to page 7." For a public API where you don't control the client and can't guarantee they'll notice silent data corruption, cursors are almost always the right default.

Underneath all three of these sits the same discipline: **decide what's part of the contract and what's an implementation detail, and make the line visible in the response itself.** Fields you return are contract. Fields you don't return are free to change. The trap is the middle ground — internal fields that leak into responses "just because the object had them" — because once a field is visible, some integrator, somewhere, will start depending on it, whether you documented it or not. This is sometimes called Hyrum's Law: with enough users of an API, every observable behavior of your system will be depended on by somebody, regardless of what your contract promises. Hiding a field is cheap. Un-hiding a field you shipped by accident is not.

```mermaid
flowchart TD
    A["New field or endpoint you're about to ship"] --> B{"Does a stranger need this\nto complete a task from the docs alone?"}
    B -- No --> C["Leave it out of the response /\nmark it private"]
    B -- Yes --> D{"Could the exact shape\nchange later for internal reasons?"}
    D -- Yes --> E["Wrap it: return a stable derived\nfield, hide the volatile internals"]
    D -- No --> F["Publish it as a committed\ncontract field"]
    C --> G["Not a compatibility promise"]
    E --> G
    F --> H["A promise you now keep forever\n(or until a major version bump)"]
```
**Every field you expose is a decision between "free to change" and "promised forever" — there is no unmarked middle ground.**

> **Common misconception:** "We'll just document which fields are internal and integrators will know not to rely on them." They won't. If a field is present in the JSON response, some fraction of integrators will read it, build logic on it, and never look at the docs again. The only reliable way to keep a field non-contractual is to not send it.

## The workflow (copy this)

A repeatable sequence for designing (or auditing) any resource before it goes public.

1. **Name the resource as a noun, plural, lowercase, stable.** `/invoices`, not `/getInvoices` or `/invoice`. If you're tempted to add a verb to the path, you probably have a sub-resource or an action that belongs as a POST to a nested collection (`/invoices/{id}/void`), not a new top-level verb endpoint.

2. **Pick the identifier format before you pick the database key.** Decide: opaque and random, or does this resource genuinely need to be human-typeable (rare)? Add a type prefix (`inv_`, `cus_`, `sub_`). Never expose your database's auto-increment primary key directly — generate or wrap it.

3. **Draw the line between contract fields and internal fields for this resource, explicitly, in writing, before the first response goes out.** Two columns: "returned and promised" vs. "not returned." Nothing lives in a third, undocumented column.

4. **Decide the list shape once, for every collection endpoint, not per-endpoint.** Pick cursor-based pagination as your house style. Every list response gets the same envelope: an array of items plus a cursor for "more," regardless of which resource it's listing. Consistency here is what lets an integrator write one pagination helper and reuse it against your whole API.

5. **Decide your error shape once, for every endpoint.** A stranger's error handling code should not need to branch on which resource failed. One consistent error envelope (a machine-readable code, a human-readable message, ideally a field pointing at what was wrong) applied everywhere.

6. **Write the one example that a stranger will actually copy-paste** — a full request and full response, with real-looking (not "foo"/"bar") field values — before you consider the resource done. If you can't write a clean example, the shape isn't finished.

7. **Ask "what happens when this list is empty, when this ID doesn't exist, when this field is null?"** for every resource. These edge cases are exactly what strangers hit first, because they're integrating against a sandbox with almost no data in it (more on sandboxes in a later lesson).

## Produce the artifact

Design one resource end to end using the workflow above. Use a resource from your own product if you have one in mind; otherwise use `invoices` as a stand-in — the shape transfers directly.

**1. Resource and identifier decision**

```
Resource: invoices
Path: /v1/invoices
ID format: inv_ + 24 random base62 chars (opaque, unguessable, type-prefixed)
Rejected: sequential integer (leaks volume, enumerable)
Rejected: UUID with no prefix (valid, but harder to eyeball in logs)
```

**2. Contract fields vs. internal fields**

| Field | Returned? | Notes |
|---|---|---|
| `id` | Yes | `inv_...`, permanent |
| `status` | Yes | enum: `draft`, `open`, `paid`, `void` — closed set, documented |
| `amount_due` | Yes | integer, minor units (cents), never a float |
| `currency` | Yes | ISO 4217 lowercase |
| `customer_id` | Yes | `cus_...` |
| `created_at` | Yes | ISO 8601, UTC |
| `internal_risk_score` | No | fraud-model output, changes shape whenever the model changes |
| `billing_engine_batch_id` | No | implementation detail of the job that generated the invoice |
| `legacy_v1_amount_cents` | No | migration artifact, must never leak |

**3. Single canonical example** (this is what goes in the docs verbatim)

```http
GET /v1/invoices/inv_7f3c9a2b8e1d4f6a9c0b3e5d HTTP/1.1
Authorization: Bearer sk_live_...
```

```json
{
  "id": "inv_7f3c9a2b8e1d4f6a9c0b3e5d",
  "status": "open",
  "amount_due": 24900,
  "currency": "usd",
  "customer_id": "cus_4a8e1f2b9c3d",
  "created_at": "2026-06-02T14:31:07Z"
}
```

**4. List endpoint with cursor pagination**

```http
GET /v1/invoices?limit=25&after=inv_7f3c9a2b8e1d4f6a9c0b3e5d HTTP/1.1
```

```json
{
  "data": [
    { "id": "inv_9b1e4c7a2f8d3e6b0a1c4f7e", "status": "paid", "...": "..." }
  ],
  "has_more": true,
  "next_cursor": "inv_9b1e4c7a2f8d3e6b0a1c4f7e"
}
```

**5. Error envelope, used identically everywhere**

```json
{
  "error": {
    "code": "resource_not_found",
    "message": "No invoice found with id 'inv_bad000000000000000000000'.",
    "param": "id"
  }
}
```

If you did this exercise for real, you now have a decision record you can point future-you (or a teammate) at instead of re-litigating "wait, why do we prefix IDs like that?" six months from now.

```mermaid
sequenceDiagram
    participant Dev as Integrator (stranger)
    participant Docs as Your public docs
    participant API as Your API

    Dev->>Docs: Read one endpoint's shape
    Dev->>API: GET /v1/customers/{id} (guessing the pattern holds)
    API-->>Dev: 200, same envelope shape as invoices
    Dev->>API: GET /v1/customers?after=cus_...
    API-->>Dev: 200, same pagination envelope
    Note over Dev,API: No support ticket filed —<br/>consistency let them guess correctly
```
**A consistent contract lets integrators generalize from one endpoint to the whole API without ever contacting you.**

## Pitfalls

- **Leaking your database schema through your response shape.** If your public JSON has the same field names, nesting, and nullability quirks as your internal ORM models, you've made your database schema part of your public contract. Now every internal migration is a potential breaking change.
- **Sequential or otherwise guessable IDs.** Beyond the enumeration/privacy risk, sequential IDs invite integrators to do arithmetic on them ("the next one is probably N+1"), which is exactly the kind of undocumented behavior that becomes load-bearing and then breaks.
- **Offset pagination on a frequently-mutated collection.** It looks done in a demo with static seed data and then silently drops or duplicates rows in production the moment two operations interleave — and because it's silent, nobody notices until a customer complains their totals are wrong.
- **Returning fields "because the object already has them."** The cheapest way to accidentally make a promise you didn't mean to make. Every field is a design decision, not a side effect of serialization.
- **Inconsistent pagination or error shapes across endpoints.** If `/invoices` paginates with cursors and `/customers` paginates with page numbers, or if one endpoint's errors are `{"error": "..."}` (a string) and another's are `{"error": {"code": ...}}` (an object), integrators can't write one client — they have to special-case your own API against itself.
- **Designing the happy path only.** The empty list, the missing ID, the null optional field — these are not edge cases for someone building a sandbox integration with a handful of test records. For them, that's the main path.
- **No versioning story before the first breaking mistake.** You don't need to design the full versioning policy yet (that's rung 10), but every resource decision here should assume that *if* you got it wrong, the fix is a new version, not a silent change — so get it as right as you reasonably can now.

## Terms used

- **Resource** — a noun-shaped thing your API exposes (an invoice, a customer), addressed by a stable path and identifier, as opposed to a verb-shaped remote procedure call.
- **Identifier (ID)** — the string a caller uses to refer to a specific resource; in a public API, ideally opaque, type-prefixed, and permanent.
- **Pagination** — the mechanism for returning a subset of a large collection along with a way to fetch the rest.
- **Cursor-based pagination** — pagination where "the next page" is defined relative to a specific item (a cursor), not a numeric offset, making it stable under concurrent inserts/deletes.
- **Offset-based pagination** — pagination using a numeric page number or skip count; simple but unstable if the underlying collection changes between requests.
- **Envelope** — the consistent outer wrapper around a response (e.g., `{"data": [...], "has_more": ..., "next_cursor": ...}`) that stays the same shape across every endpoint of a given kind.
- **Contract field** — a field in a response that you are committing to keep returning, with a stable meaning, as part of the public API.
- **Hyrum's Law** — the observation that with enough users of an API, every observable behavior (documented or not) will eventually be depended on by someone.
- **Breaking change** — any change to a public contract that could cause correctly-written existing integrations to fail or misbehave.

## Going deeper

- This lesson deliberately stays inside "what does one resource look like." The next rungs build the credential and authorization layer on top of this surface: [L03 — API Keys](./L03-api-keys.md) issuing keys that call the resources you just designed, and [L06 — Scopes and Least Privilege](./L06-scopes-and-least-privilege.md) restricting what each caller can see or touch on them.
- The consistency principle here — one envelope shape, one error shape, applied everywhere — is what makes rung 9's SDKs and generated docs possible at all; a generator can't produce a clean SDK from an inconsistent surface.
- Rung 10, versioning, is the long-term consequence of every decision in this lesson: a field you exposed carelessly here is a field you'll be stuck maintaining, or breaking, under whatever versioning policy you eventually adopt.

## Check yourself

1. Why is a sequential integer ID a worse choice than an opaque, prefixed ID for a public API, even if your internal database uses sequential integers as primary keys?
2. What specifically goes wrong with offset-based pagination when the underlying collection is being written to concurrently, and why is cursor-based pagination immune to it?
3. A teammate says "let's just return the whole database row, it's easier, we'll tell people in the docs which fields to ignore." What's wrong with that plan?
4. What's the difference between an "internal field" and a "contract field," and where should that line be decided — before or after the first response ships?
5. Why does resource-shaped design (nouns + a small fixed verb set) make an API more guessable than an equivalent set of action-shaped endpoints?

<details><summary>Answers</summary>

1. Sequential IDs leak information you didn't intend to share (roughly how many records exist, that neighboring IDs probably exist) and invite guessing/enumeration. They also couple your public contract to your internal storage strategy — if you ever change your primary key scheme internally, an exposed sequential ID makes that change visible and painful. An opaque, prefixed, randomly-generated ID decouples the two and leaks nothing.
2. Offset pagination identifies "page 3" as "skip N, take M" by position. If a row is inserted or deleted before the current position while a client is paging through, every subsequent page shifts, causing the client to skip an item or see one twice — silently, with no error. Cursor pagination anchors "the next page" to a specific item's identity rather than a numeric position, so insertions/deletions elsewhere in the collection don't shift what the cursor points at.
3. Every field that appears in a response becomes something some integrator will build on, whether or not the docs say to ignore it (Hyrum's Law). "Ignore this field" is not an enforceable contract — the only reliable way to keep a field non-public is to not return it. It also silently couples your public API to your internal schema, so any internal refactor risks becoming a breaking change.
4. An internal field is something used by your own system that should never appear in a public response, because you want the freedom to change or remove it without notice. A contract field is something you're explicitly promising to keep returning with a stable meaning. The line must be decided before the first response ships — once a field is out in a live response, treating it as "not really contract" doesn't stop integrators from relying on it.
5. With a small, consistent set of nouns and a fixed set of verbs (list/fetch/create/update/delete) applied uniformly, an integrator who has read the docs for one resource can correctly predict the shape and behavior of every other resource without reading further docs or asking questions. Action-shaped endpoints have no shared grammar — each one is a one-off that has to be learned individually.

</details>

## TL;DR

- A public API is a contract with strangers you'll never talk to — ambiguity that a teammate would just ask about becomes a support ticket, or a silent breakage, for an integrator.
- Design resources as nouns with a small fixed set of verbs (list/fetch/create/update/delete), not one-off action endpoints — consistency is what makes an API guessable from a single example.
- Use opaque, type-prefixed, permanent identifiers. Never expose sequential database keys directly — they leak volume and invite guessing.
- Default to cursor-based pagination for public list endpoints; offset pagination silently corrupts under concurrent writes.
- Every field in a response is a decision: contract (promised forever) or excluded (free to change). There is no safe undocumented middle ground — once shipped, a field will be relied on regardless of what the docs say (Hyrum's Law).
- Apply one consistent envelope shape and one consistent error shape across every endpoint, so integrators can write one client instead of special-casing your API against itself.
- Design and document the empty-list, missing-ID, and null-field cases explicitly — for a sandbox integrator, those are the main path, not an edge case.
- Treat every exposed field, ID format, and response shape as a decision you'll eventually have to version around (rung 10) — get it as right as possible before it ships, because un-hiding is much harder than hiding.
