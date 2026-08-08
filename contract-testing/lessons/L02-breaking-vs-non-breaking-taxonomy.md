# L02 — Breaking vs. Non-Breaking — A Taxonomy for Change

## Intuition

You've felt this before, even if nobody called it "contract testing." You add a field to an API response. Ship it Friday. Monday, a downstream team's dashboard is blank because their deserializer throws on unknown fields. You didn't remove anything, didn't rename anything — you *added* something, and it still broke a consumer.

Meanwhile, the same week, someone else removes a field nobody reads, ships it with zero warning, and nothing breaks.

Same category of action — "change a schema" — wildly different outcomes. The instinct to treat "breaking change" as a synonym for "field removal" is the single most common source of production incidents in this space, because it's wrong on both ends: some removals are safe, some additions are not.

L01 established that the contract is defined by what a real consumer depends on, not by what the provider intended. This lesson turns that idea into something you can actually *run against a diff*. A taxonomy isn't a philosophy — it's a lookup table. Given a diff to a schema, you should be able to classify it in under a minute, without guessing, and increasingly, without a human at all.

The goal of this lesson is to build that lookup table for real, stress-test it against real PRs, and then hand the same PRs to a schema-diff tool to see where the machine agrees with you and where it doesn't. Disagreement is the interesting part — it tells you exactly where "safe by the schema" and "safe for the actual consumer" diverge.

## What's actually happening

There are three axes of change, and conflating them is why "breaking change" discussions go in circles.

**1. Shape changes** — the structure of the data itself: fields, types, required-ness, nesting, enum values, array vs. scalar.

**2. Behavior changes** — what the endpoint *does*: status codes, error conditions, idempotency, side effects, rate limits, ordering guarantees.

**3. Semantic changes** — the *meaning* of a field or operation stays structurally identical but the interpretation shifts: `amount` was in dollars, now it's in cents; `status: "active"` used to include trialing accounts, now it doesn't.

A schema diff tool can only ever see axis 1, and sometimes fragments of axis 2 (status codes are usually declared in OpenAPI). It is structurally blind to axis 3. This is the load-bearing fact of this whole lesson: **automated tools catch shape regressions; they cannot catch semantic regressions.** Any taxonomy that pretends otherwise will give you false confidence exactly where you need caution most.

The second thing actually happening is directionality. Every shape change has two people who can be affected — the producer (serializing) and the consumer (deserializing) — and "breaking" only means something once you say *for whom*. A field becoming optional-to-required is safe for whoever's producing it (they were already sending it) and breaking for whoever's consuming it if their deserializer enforces the schema strictly. Flip it: required-to-optional is safe for lenient consumers and breaking for consumers who assume presence and dereference without a null check. This is why the taxonomy below has a "depends on the consumer" column that isn't a cop-out — it's the honest answer for a meaningful fraction of real diffs.

The third thing: **breaking-ness is a function of consumer behavior, not schema syntax.** Two consumers reading the identical diff can have opposite outcomes. A Go client with a struct tag `json:"-"` for unknown fields silently drops additions. A strict Pydantic model with `extra="forbid"` throws on the same addition. The schema didn't change meaning between those two calls — the blast radius did. This is exactly why L05's consumer-driven contracts exist: they let you stop guessing about consumer behavior and instead assert it directly, per real consumer. But you don't need CDC to build a first-pass taxonomy — you need it to know that a manual taxonomy will always have an irreducible "depends" bucket, and that's the honest state of the world, not a tooling gap you can spec your way out of.

## The workflow

Here's the taxonomy, built as a decision table. This is the artifact you'll actually use — pin it somewhere your team can see it.

| Change type | Producer→Consumer effect | Default classification | Why |
|---|---|---|---|
| Add optional field to response | New field appears | **Safe** (unless consumer uses strict/closed schema validation, e.g. `additionalProperties: false`) | Existing consumers that ignore unknown fields are unaffected |
| Add required field to response | New field always present | **Safe for reads** | Adding a guarantee doesn't remove one; nothing was relying on absence |
| Remove field from response | Field disappears | **Breaking** | Any consumer reading that field now gets `undefined`/`null`/KeyError |
| Add optional field to request | Consumer may now send it | **Safe** | Old requests without it still validate |
| Add required field to request | Old requests now invalid | **Breaking** | Every existing consumer's request payload fails validation |
| Remove field from request (was optional) | Consumers sending it get ignored/error | **Depends** | Safe if provider silently ignores extra fields; breaking if provider does strict validation and rejects unknown fields |
| Field required → optional | Consumers can omit it now | **Safe** | Strictly loosens a constraint |
| Field optional → required | Old omitting requests fail | **Breaking** | Strictly tightens a constraint |
| Type widening (int → number, string → string\|null) | Value space grows | **Depends** | Safe for consumers that don't assert exact type; breaking for statically-typed deserializers expecting the old narrower type |
| Type narrowing (string → int) | Value space shrinks | **Breaking** | Existing valid values may no longer parse |
| Enum: add new value | New value appears in a field | **Depends** | Breaking for consumers with an exhaustive `switch`/`match` with no default arm; safe for consumers with a default/fallback case |
| Enum: remove a value | A value disappears | **Breaking** | Consumers with logic branching on that value now hit dead code paths, or worse, silently fall into wrong branches |
| Field rename | Old name gone, new name added | **Breaking** | Functionally identical to simultaneous remove + add — every consumer reading the old name breaks |
| Nesting change (flatten or deepen a structure) | Path to a value changes | **Breaking** | Any dotted-path or destructuring access breaks even though the data is "the same" |
| Status code: add a new success code (e.g. 200 → 200 or 202) | New code appears | **Depends** | Breaking for consumers that only branch on `=== 200`; safe for consumers checking `res.ok`/2xx range |
| Status code: change existing code (e.g. 200 → 201) | Old code no longer returned | **Breaking** | Same reasoning as field rename — consumers keyed to the specific code miss it |
| Status code: add new error code (e.g. new 409) | New failure mode surfaces | **Depends** | Breaking if consumer has no default error handler and only catches known codes; safe if they have a generic fallback |
| Pagination default change (page size, cursor format) | Response shape same, volume/semantics differ | **Semantic — always audit manually** | Schema diff sees nothing; consumers assuming old page size miscalculate loops |
| Idempotency guarantee removed | Retried calls now double-execute | **Semantic — always audit manually** | Not visible in any schema; only visible in behavior/doc changes |
| Unit or precision change (dollars→cents, timestamp precision) | Same type, different meaning | **Semantic — always audit manually** | The single most dangerous silent-breaking category — passes every automated check |
| Ordering guarantee removed (list was sorted, now isn't) | Same shape, different guarantee | **Semantic — always audit manually** | Consumers relying on implicit order silently get wrong results, no error thrown |

Two columns matter more than the "default": the **"Depends"** rows and the **semantic** rows, because those are where a taxonomy stops being a spreadsheet and starts requiring judgment — or requires you to go find out what consumers actually do (L05 territory).

**Step-by-step process for classifying a real diff:**

1. **Separate the diff into shape / behavior / semantic buckets.** A single PR often mixes all three — e.g., "add `refund_status` field (shape) + change the meaning of `status: 'closed'` to now exclude disputed refunds (semantic)."
2. **For each shape change, look it up in the table above.** Most land in Safe or Breaking immediately.
3. **For every row that lands in "Depends," go find the actual consumers.** Not hypothetically — grep their code, check their deserialization mode, or ask them. This is the manual labor the taxonomy can't remove; it can only tell you *where* the labor is required.
4. **For every semantic change, assume Breaking until proven otherwise, and document it separately from the shape diff** — because no tool will catch it and the changelog is the only artifact that will.
5. **Run the same diff through an automated schema-diff tool** and record where it agrees/disagrees with your manual call. Disagreement in the "tool says safe, I say breaking" direction is your semantic blind spot. Disagreement in the "tool says breaking, I say safe" direction usually means the tool is conservative by design (e.g., flags *any* enum addition as breaking regardless of consumer exhaustiveness) — useful to know, but not a reason to override it silently.

```mermaid
flowchart TD
  A["Diff to a schema"] --> B{"Shape, behavior,<br/>or semantic change?"}
  B -->|Shape| C{"Lookup in taxonomy table"}
  C -->|"Safe / Breaking"| D["Classify directly"]
  C -->|Depends| E["Grep real consumer code<br/>to resolve it"]
  B -->|Behavior| F{"Status code, or<br/>side effect/idempotency?"}
  F -->|Status code| C
  F -->|Side effect| G["Assume Breaking,<br/>document separately"]
  B -->|Semantic| G
  D --> H["Run schema-diff tool,<br/>compare verdicts"]
  E --> H
  G --> H
```
*Classifying one diff: shape/behavior land in the taxonomy table, semantic changes are assumed breaking until proven otherwise.*

## Produce the artifact

The artifact is two parts: a **classification worksheet** run against 8-10 real historical PRs to a shared API/schema, and the **same diffs run through a schema-diff tool** for comparison.

**Part A — the worksheet.** One row per PR. Use your actual git history — pick a schema/API that has real consumers (internal service boundary, public API, whatever you have). If you don't have 8-10 PRs with obvious contract changes, look at PRs that touched `openapi.yaml`, `*.proto`, `schema.graphql`, or a serializer/DTO file.

| PR | Change (1-line) | Category (shape/behavior/semantic) | Classification | Consumer affected | Specific behavior broken (or "none") |
|---|---|---|---|---|---|
| #1421 | Removed `legacy_id` from `GET /orders/:id` | Shape | Breaking | billing-service | `billing-service` reads `order.legacy_id` for invoice reconciliation; NPE on deploy |
| #1438 | Added `discount_code` (optional) to order response | Shape | Safe | none | Confirmed both known consumers ignore unknown fields (loose JSON parsing) |
| #1450 | Changed `total_cents` rounding from banker's to floor | Semantic | Breaking | checkout-web | totals off by 1 cent on ~4% of orders; caught in support tickets, not CI |
| #1462 | Added `"partially_refunded"` enum value to `order.status` | Shape | Depends → Breaking | reporting-service | Go `switch` on `OrderStatus` has no `default`, panics via `exhaustive` build tag being ignored at runtime data level (compiles fine, wrong branch at runtime) |
| #1470 | `GET /orders` default page size 50→20 | Behavior/Semantic | Breaking | data-sync job | job assumed 50, hardcoded loop count, silently dropped last 30 orders per sync — no error, just data loss |
| #1488 | Renamed `customer_email` → `customer_contact_email` | Shape | Breaking | 3 consumers | classic rename; each did direct field access |
| #1495 | Made `shipping_address` required on create | Shape | Breaking | mobile-app (old version still in stores) | old app version's create requests fail validation post-deploy |
| #1502 | Added `202 Accepted` alongside existing `200 OK` for async order creation | Behavior | Depends → Safe | none found | both consumers check `res.status < 300` |
| #1510 | Widened `quantity` from `integer` to `number` (fractional units support) | Shape | Depends → Breaking | inventory-service | Java client deserializes into `int`, throws `JsonMappingException` on `2.5` |
| #1519 | Removed unused `internal_notes` field (never public in docs) | Shape | Safe | none | field was undocumented and grep across all 6 known consumers confirmed zero reads |

For each row, the "specific consumer behavior affected" column is the whole point — it's what turns this from an abstract taxonomy exercise into evidence you can bring to a design review. "This is breaking" is an opinion. "This is breaking because `billing-service`'s reconciliation job dereferences `order.legacy_id` at `invoice_sync.go:214`" is a fact someone can verify or refute in thirty seconds.

**Part B — run it through automation.** Pick a schema-diff tool matching your artifact type and run it against the same diffs:

- REST/OpenAPI: `oasdiff` or `openapi-diff`
- protobuf/gRPC: `buf breaking`
- GraphQL SDL: `graphql-inspector diff`
- JSON Schema: `json-schema-diff` or a custom Ajv-based comparator

Example — `buf breaking` config, since it's the cleanest illustration of automated enforcement:

```yaml
# buf.yaml
version: v2
breaking:
  use:
    - WIRE_JSON
  except:
    - FIELD_SAME_DEFAULT   # allow default value changes, common false positive
```

```
$ buf breaking --against '.git#branch=main'
order.proto:42:3: Field "5" with name "legacy_id" on message "Order" was deleted.
order.proto:58:3: Field "7" on message "Order" changed type from "int32" to "double".
```

Example — `oasdiff` for an OpenAPI diff, run in breaking-only mode:

```
$ oasdiff breaking old-openapi.yaml new-openapi.yaml
1 breaking changes:
1. [400] response property removed: 'legacy_id' in response body
```

Now fill a third table — the reconciliation:

| PR | Manual classification | Tool classification | Agree? | Why (if not) |
|---|---|---|---|---|
| #1421 (remove `legacy_id`) | Breaking | Breaking | Yes | — |
| #1438 (add `discount_code`) | Safe | Safe | Yes | — |
| #1450 (rounding change) | Breaking | **Not flagged** | **No** | Semantic — schema unchanged, tool structurally cannot see it |
| #1462 (new enum value) | Depends→Breaking | Breaking (tool default) | Partial | Tool is conservative-by-default on all enum additions; manual call required tool + consumer code check to confirm |
| #1470 (page size default) | Breaking | **Not flagged** | **No** | Behavioral default, not in the schema at all |
| #1510 (int→number widen) | Depends→Breaking | Breaking | Yes | Tool correctly flags type widening as breaking by default (many tools do, conservatively) |

The rows where the tool says "not flagged" and you say "breaking" are the artifact's real payoff. They map exactly onto the semantic-change rows in the taxonomy table — proving, with your own data, that "the CI check passed" and "nothing broke" are different claims. Keep this reconciliation table; it's the single best piece of evidence for justifying investment in consumer-driven contracts (L05) later, because it shows precisely what schema-diffing can't reach.

## Pitfalls

**Treating "the schema-diff tool passed" as proof of safety.** It proves shape-safety. It says nothing about the rounding change, the removed idempotency guarantee, or the pagination default. Teams that lean on automated gates without a semantic-review step get burned by exactly this category, repeatedly, because each incident *feels* like a one-off until you see five of them in the reconciliation table.

**Classifying by syntax instead of by real consumer behavior.** "Adding a field is always safe" is a rule of thumb, not a law. It's false for any consumer using closed/strict schema validation (`additionalProperties: false` in JSON Schema, `extra="forbid"` in Pydantic, protobuf's stricter reflection-based deserializers in some languages). Always check what your actual consumers do before defaulting to "safe."

**Ignoring enum growth as a breaking-change category.** This is the most underrated entry in the table. Adding a value to an enum feels additive and harmless, and it *is* harmless — until you hit a consumer with an exhaustive switch statement, a database CHECK constraint mirroring the enum, or a UI dropdown that silently omits the new value from a filter, causing data to become invisible rather than erroring. Always ask: does any consumer branch exhaustively on this enum?

**Confusing "required" at the schema level with "always present" at the data level.** A field can be schema-required and still functionally absent for the class of records that existed before the migration that added it. Old rows in the database may not have a value, even if new writes are enforced going forward — this is a versioning/backfill problem, not a pure schema problem, and the taxonomy above assumes a clean cutover, which is rarely how migrations actually happen (see L11's expand-contract pattern for the real sequencing).

**Trusting the tool's default severity without reading its assumptions.** Every schema-diff tool ships opinionated defaults — some treat all enum additions as breaking, some don't; some treat response-field additions as breaking if `additionalProperties: false` is set anywhere in the spec, some ignore it. Read the tool's breaking-change rule list once, in full, before trusting its verdict as ground truth. Silent disagreement between your manual taxonomy and the tool's defaults is a sign the config needs tuning, not that one of you is simply wrong.

**Building the taxonomy once and never revisiting it.** New change types show up as your API grows (webhooks, streaming responses, GraphQL directives, gRPC streaming semantics). The table above is a starting taxonomy for request/response REST and RPC shapes — extend it explicitly when you hit a new category rather than force-fitting it into an existing row.

## Terms used

- **Breaking change** — a change that causes at least one real, currently-deployed consumer to fail, error, or silently produce a wrong result, without that consumer changing its own code.
- **Non-breaking (safe) change** — a change that no currently-deployed consumer's behavior is affected by, verified rather than assumed.
- **Shape change** — a structural difference in the data contract: fields added/removed/renamed, types changed, required-ness flipped, nesting altered.
- **Behavior change** — a difference in what an operation does at runtime that isn't captured purely in data shape: status codes, side effects, idempotency, rate limits, ordering.
- **Semantic change** — the shape and declared type are unchanged, but the meaning of the value changes (units, precision, rounding rule, inclusion criteria for a status).
- **Widening / narrowing (type change)** — widening enlarges the set of valid values a field can take (int→number); narrowing shrinks it (string→enum). Widening is usually safer than narrowing, but "usually" is doing real work in that sentence — see the type-widening row above.
- **Exhaustive matching** — consumer code (a `switch`/`match` with no default arm, or equivalent) that assumes it has enumerated every possible value of a field; the classic failure mode for enum-growth breaking changes.
- **Schema-diff tool** — automated tooling (`buf breaking`, `oasdiff`, `graphql-inspector`, `json-schema-diff`) that statically compares two versions of a schema artifact and flags differences classified as breaking by configurable rules.
- **Depends-on-the-consumer** — the classification bucket for changes whose breaking-ness is determined by how a specific consumer parses/validates/branches on the data, not by the schema diff alone.

## Going deeper

This lesson gave you a taxonomy you can run by hand and a first pass at automating the shape-level portion of it. Two directions from here:

- **L03 (Compatibility Has Two Directions)** takes the "Safe" and "Breaking" verdicts from this lesson and asks the next question: given this classification, in what *order* can the provider and its consumers actually deploy relative to each other? A breaking change to the request isn't automatically a "never ship it" — it might just mean "ship the provider only after every consumer has migrated," which is a backward/forward-compatibility question, not a taxonomy question.
- **L05 (Consumer-Driven Contracts)** is the direct answer to this lesson's biggest limitation: the "Depends" bucket. Instead of manually grepping consumer code or guessing at deserialization strictness, CDC has each consumer record its actual expectations as executable assertions, so "depends on the consumer" becomes "here's exactly what each consumer asserts, checked automatically" rather than an educated guess.
- The semantic-change blind spot doesn't fully close until you pair this lesson with rigorous **[[../writing-good-tests/_index.md|writing-good-tests]]** discipline on the producer side (unit/property tests that pin down units, rounding, and ordering guarantees as explicit, documented behavior) and **[[../api-design/_index.md|api-design]]** conventions that make semantic meaning explicit in the schema itself where possible (e.g., naming a field `total_cents` instead of `total`, so the unit is part of the contract, not tribal knowledge).
- For the automation half specifically, see **[[../cicd-pipelines/_index.md|cicd-pipelines]]** for how a schema-diff tool becomes a hard CI gate (L09 covers this in more depth for the async/event case) rather than a report someone reads after the fact.

Sibling lessons in this guide:
- Previous: [L01 — The Contract You Never Signed](./L01-the-contract-you-never-signed.md)
- Next: [L03 — Compatibility Has Two Directions — And an Order to Deploy In](./L03-compatibility-two-directions-deploy-order.md)
- [L04 — Schemas Are the Artifact, Not the Contract](./L04-schemas-are-the-artifact-not-the-contract.md)
- [L05 — Consumer-Driven Contracts — Let the Consumer Write the Spec](./L05-consumer-driven-contracts.md)
- [L09 — Contracts Beyond Request/Response](./L09-contracts-beyond-request-response.md)
