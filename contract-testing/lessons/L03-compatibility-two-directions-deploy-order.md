# L03 — Compatibility Has Two Directions — And an Order to Deploy In

## Intuition

L02 gave you a taxonomy for sorting a single diff into "safe" or "breaking." That's necessary but not sufficient. The moment you have two independently-deployed services, you have two independently-moving deploy pipelines, and at almost every point in time there is some version of the provider running next to some version of a consumer that isn't the version it was tested against. "Is this change breaking?" is really shorthand for a sharper question: *breaking for which combination of versions, running in which order?*

Compatibility isn't one property, it's two, and they point in opposite directions:

- **Backward compatible**: the new provider still keeps old consumers happy. This is what lets you ship the provider *first* and leave consumers alone.
- **Forward compatible**: the old provider still keeps a new consumer happy. This is what lets you ship a consumer *first*, ahead of the provider catching up.

Most real schema changes — a rename, a type change, a field split — aren't cleanly one or the other in a single deploy. So you don't do them in one deploy. You break the change into a sequence of deploys, each of which is a *pure* backward-compatible or forward-compatible step on its own, and the sequence as a whole gets you from old shape to new shape without ever landing on an unsafe version combination. That sequencing pattern has a name: **expand-contract**.

## What's actually happening

### Precise definitions, from both sides

Take a provider `P` and a consumer `C`. In a rolling deploy, at any instant you might have `P_old` talking to `C_new`, or `P_new` talking to `C_old` — every combination that can coexist during the rollout window *will* happen, even if only for seconds.

**Backward compatibility** (stated from the provider's obligation):
> A new provider version `P_new` is backward compatible with respect to a given consumer if `C_old` — unmodified, unaware anything changed — continues to get correct behavior when calling `P_new`.

Mirror it from the consumer's side, because the same property has a consumer-facing failure mode: a consumer instance that hasn't rolled forward yet (`C_old` still running during *its own* rolling deploy) must keep working against whatever provider version is live. Backward compatibility is what makes it safe for **the provider to deploy without waiting for consumers.**

**Forward compatibility** (stated from the consumer's obligation):
> A new consumer version `C_new` is forward compatible with respect to a given provider if it continues to get correct behavior when calling `P_old` — the provider version that hasn't shipped the change yet.

Mirrored from the provider's side: `P_old`, never having been told a new consumer shape exists, must not choke when it receives a call from `C_new`. Forward compatibility is what makes it safe for **a consumer to deploy without waiting for the provider.**

Put the two side by side:

| | Backward compatible | Forward compatible |
|---|---|---|
| Who is allowed to deploy first | Provider | Consumer |
| Who must tolerate the other's old version | `C_old` must work against `P_new` | `P_old` must work against `C_new` |
| Direction of the "surprise" | New provider surprises an old consumer | New consumer surprises an old provider |
| Governed by | L02's breaking/non-breaking rules, applied to the *response* shape (provider is the writer, consumer is the reader) | L02's rules, applied to the *request* shape (consumer is the writer, provider is the reader) |

That last row matters more than it looks. For a response field, the provider produces the data and the consumer reads it — additive changes (new optional field) are backward compatible almost for free, because a reasonable consumer ignores fields it doesn't recognize. For a request field, the roles of writer and reader flip: the *consumer* produces the data and the *provider* reads it. So making a request field newly required is a change the provider makes to what it *accepts*, but it breaks old consumers who never learned to send it — that's a backward-compatibility violation on the request side, using the exact same reasoning, just with the writer/reader roles swapped. If you only ever reason about "provider vs. consumer" and forget "who's writing, who's reading," you'll misclassify request-shape changes.

### Why a single deploy usually can't do both

A rename is the clean illustration: `customer_name` → `customer_first_name` + `customer_last_name`.

- Deploy the provider with the field renamed, nothing else changed: `C_old` reads `customer_name`, gets `null` or a KeyError. **Not backward compatible.**
- Deploy a new consumer that reads the new field names first, provider hasn't caught up: `C_new` reads `customer_first_name` from `P_old`'s response, gets nothing. **Not forward compatible either.**

There is no ordering of "just ship it" that avoids breaking someone. The fix isn't a smarter single deploy — it's refusing to make the atomic move at all, and instead moving through an intermediate state where both shapes are simultaneously valid.

## The workflow

**Expand → Migrate consumers → Contract.**

1. **Expand.** The provider adds the new shape *alongside* the old one. Nothing is removed. This step, by construction, is purely additive — which by L02's taxonomy is the textbook backward-compatible change. The provider can deploy it unilaterally; no consumer has to move, act, or even know yet.
2. **Migrate.** Each consumer, independently, on its own schedule, switches its reads (or writes) from the old shape to the new one. Because the provider has already been serving both shapes since step 1, there's no ordering constraint *between* consumers — Consumer A can migrate this week and Consumer C next quarter, and no combination of migrated/unmigrated consumers is unsafe, because the old shape is still being served throughout.
3. **Contract.** Once every consumer has been verified as migrated — not assumed, *verified* — the provider removes the old shape. This step is the one that's actually breaking, by definition (L02: field removal). It's only safe because, at the point it ships, there is no longer any real consumer depending on what's being removed. Recall L01: the contract is defined by what a real consumer depends on — the contract step is exactly "delete what's no longer part of anyone's contract."

The critical rule that makes step 1 actually deliver on its promise: **the expand step must be fully rolled out across every provider instance before any consumer begins migrating.** During the provider's own rolling deploy, old and new provider pods sit behind the same load balancer. If a consumer starts reading the new fields the moment it sees them from *one* instance, the next request that happens to land on a not-yet-updated pod gets nulls. Expand isn't "safe to build on" until it's *fully* live, not just started.

## Produce the artifact

**Schema change:** `Orders` service response field `customer_name: string` is being split into `customer_first_name: string` and `customer_last_name: string`, to support proper sort-by-last-name in downstream reporting.

**Consumers:** `checkout-web`, `warehouse-fulfillment`, `billing-service`.

### Step 1 — Expand (provider only)

OpenAPI diff — purely additive:

```yaml
Order:
  type: object
  properties:
    customer_name:
      type: string
      deprecated: true          # signal added now, removed later
    customer_first_name:        # new
      type: string
    customer_last_name:         # new
      type: string
  required: [customer_name, customer_first_name, customer_last_name]
```

Provider populates all three fields on every response during this phase:

```json
{
  "order_id": "ord_9182",
  "customer_name": "Ada Lovelace",
  "customer_first_name": "Ada",
  "customer_last_name": "Lovelace"
}
```

- **Compatibility direction required: backward.** `checkout-web`, `warehouse-fulfillment`, and `billing-service` — all still on old code, all still reading only `customer_name` — see no change in behavior.
- **Deploy order:** provider deploys alone. No consumer deploy required or expected. Rollout must reach 100% of provider instances (verified via deploy dashboard / canary completion, not assumed) before step 2 begins.
- **HTTP signal:** add a `Deprecation` header (RFC 8594) on responses, or a changelog/Slack note, giving consumers a heads-up and a target contract date — this is the seed of the deprecation timeline that L10 formalizes org-wide.

### Step 2 — Migrate consumers (each consumer, independently)

| Consumer | Change | Deploys when | Depends on |
|---|---|---|---|
| `checkout-web` | Read `customer_first_name`/`customer_last_name` instead of `customer_name` | Any time after step 1 is fully live | Provider already serving both shapes — no provider deploy needed at this point |
| `warehouse-fulfillment` | Same | Independently, different week is fine | Same |
| `billing-service` | Same | Independently, can be last | Same |

- **Compatibility direction required: none new is introduced** — this step is safe precisely *because* step 1 already made the provider backward compatible with both old and new consumer expectations. A migrated consumer isn't relying on anything the provider doesn't already serve, so there's no forward-compatibility gap to worry about here, and no dependency between consumers.
- **Deploy order:** consumers deploy in any order, any pace, fully decoupled from each other and from the provider.
- **Verification gate before moving to step 3:** each consumer's contract-test pact (L05/L06) must show it no longer asserts on `customer_name`. Confirm via the broker's `can-i-deploy` matrix (L08) or, lacking that, via provider-side field-access logging/telemetry on `customer_name`, not tribal memory.

### Step 3 — Contract (provider only, gated)

```yaml
Order:
  type: object
  properties:
    customer_first_name:
      type: string
    customer_last_name:
      type: string
  required: [customer_first_name, customer_last_name]
  # customer_name removed entirely
```

- **Compatibility direction required: backward compatibility is *intentionally* broken relative to `customer_name` readers** — that's fine, because the gate condition for entering this step is "there are no remaining real readers of `customer_name` left to break." The step is a controlled, verified breaking change, not an accidental one.
- **Deploy order:** provider deploys alone, but only after all three consumers have confirmed migration. If even one consumer (including an undocumented internal one — a nightly reconciliation job, an analytics export, anything reading the API that never got a pact written for it) still reads `customer_name`, this step must not ship. This is L01's lesson resurfacing at deploy-gate time: an unverified assumption that "everyone's off the old field" is exactly the kind of implicit contract that bites.
- **Rollback constraint worth stating explicitly:** once any consumer has migrated (step 2), the provider can no longer safely roll back *past* step 1 — a rollback that removes the new fields would break the already-migrated consumers, inverting the whole point of the exercise. Practically: don't let "roll back the provider" become the default incident response once step 2 has started; the safe rollback target is the *expand* state, not pre-expand.

### The sequence, end to end

```
 time ─────────────────────────────────────────────────────────▶

 Provider:   [-- deploy: EXPAND --]                    [-- deploy: CONTRACT --]
                        │                                        ▲
                        │  (must be 100% live)                   │ (gated: all
                        ▼                                        │  consumers verified
 checkout-web:          [-- deploy: migrate --]                  │  off old field)
                              │
 warehouse-fulfillment:       [------ deploy: migrate ------]
                                              │
 billing-service:                            [-- deploy: migrate --]
```

## Pitfalls

| Failure mode | What happens | Fix |
|---|---|---|
| **The one-step rename** | Old field removed and new field added in the same provider deploy. Every consumer breaks the instant it rolls out, no warning window. | Never combine expand and contract in one deploy. If it feels atomic, it's two deploys wearing a trenchcoat. |
| **Contracting on faith** | Provider removes the old field because "I'm pretty sure everyone migrated" — no broker check, no telemetry, no pact re-verification. A batch job nobody thought of as a "real consumer" breaks silently overnight. | Gate the contract step on a verifiable signal (L08's `can-i-deploy`, or field-access telemetry), not on memory or a Slack thread. |
| **Partial-rollout race** | A consumer starts reading new fields the moment it sees them from *one* provider pod, while the provider's own rolling deploy is still in progress; requests landing on older pods return nulls for the new fields. | Treat "expand fully live" as a hard prerequisite gate for step 2, not a soft signal — wait for 100% rollout confirmation. |
| **Forward-compat blind spot on defaults** | A migrated consumer assumes the new field is always present and doesn't null-check. An emergency provider rollback (back past expand) removes it, and the "already migrated" consumer now crashes on the very code path that was supposed to be done. | Code the migration defensively (null-check / fallback to the old field) for the duration of the deprecation window, even after "migrating" — don't fully trust the new shape until contract has actually shipped. |
| **The forever field** | Expand ships, most consumers migrate, but nobody owns tracking the stragglers, so contract never happens. The old field lives for years; two representations of the same data quietly drift out of sync. | Assign an owner and a deadline to the contract step at expand time — this is exactly the deprecation-SLA machinery L10 covers at org scale. |
| **Required-field-in-expand trap** | "Expand" is assumed to always be safe, so a new *required* request field gets added in what's labeled an expand step. Since request fields are consumer-written, this breaks every old consumer that doesn't yet send it. | Apply L02's taxonomy per direction: additive is only automatically safe on the *response* side. On the *request* side, new fields must launch optional-with-a-default to actually be additive. |
| **Confusing registry-speak with API-speak** | Schema-registry tooling (e.g., Confluent) defines BACKWARD/FORWARD in terms of *reader schema vs. writer schema*, which is a different — and confusingly inverted-feeling — framing from "provider deploys first" / "consumer deploys first" REST reasoning. Picking the wrong compatibility mode in the registry because you reasoned about it like a REST deploy order. | Keep the two mental models separate; the request/response framing here is about *deploy order*, the registry framing is about *reader/writer schema pairs*. Async/event nuances are covered in full in L09 — don't port REST intuition there uncritically. |

## Terms used

- **Backward compatibility** — a new provider version continues to satisfy consumers still running old code; lets the provider deploy without waiting for consumers.
- **Forward compatibility** — a new consumer version continues to work against a provider still running an old version; lets a consumer deploy without waiting for the provider.
- **Writer / reader roles** — whoever produces a piece of data (provider for responses, consumer for requests) is the writer; compatibility rules for a field depend on which side is writing it, not just which side is "the provider."
- **Expand-contract pattern** — a three-phase migration sequence (expand: add new shape alongside old; migrate: consumers switch over independently; contract: remove old shape) that turns one unsafe atomic change into a sequence of individually-safe deploys.
- **Deprecation window** — the period between marking a field/endpoint deprecated (expand) and actually removing it (contract), during which consumers are expected to migrate; formalized org-wide as an SLA in L10.
- **Version skew** — the fact that, during any rolling deploy, multiple versions of a service (or of provider and consumer) are live simultaneously; the reason compatibility has to be reasoned about pairwise, not "old vs. new" as a single global state.
- **Rolling deploy** — a deploy strategy that replaces instances gradually rather than all at once, which is precisely what creates the mixed-version windows that backward/forward compatibility rules exist to protect.
- **Dual-write / dual-read** — the expand-phase technique of a provider populating (writing) both old and new field shapes at once, so consumers can read either one during migration.

## Going deeper

- **L02 — Breaking vs. Non-Breaking Taxonomy** (`./L02-breaking-vs-non-breaking-taxonomy.md`) supplies the per-field classification (safe/breaking) that this lesson sequences into deploy steps — read it first if a specific change's classification is unclear.
- **L04 — Schemas Are the Artifact, Not the Contract** (`./L04-schemas-are-the-artifact-not-the-contract.md`) covers how the `deprecated: true` markers and versioning scheme used in the expand step get tracked formally.
- **L08 — The Broker and Can-I-Deploy** (`./L08-the-broker-and-can-i-deploy.md`) is the tooling that answers "has everyone actually migrated?" instead of trusting memory — the exact gate the contract step needs.
- **L09 — Contracts Beyond Request/Response** (`./L09-contracts-beyond-request-response.md`) redoes this same expand-contract logic for event/message schemas, where "consumer" can mean an unknown number of subscribers and the registry's BACKWARD/FORWARD terminology inverts the framing used here.
- **L10 — Architecting Contract Testing Across an Organization** (`./L10-org-wide-contract-governance.md`) turns the ad hoc "someone remembers to do the contract step" into a mandatory deprecation SLA with an owner and a deadline.
- **../release-management/_index.md** — canary and blue-green deploy strategies are the mechanics underneath "the provider's rollout must be 100% complete before consumers migrate."
- **../distributed-systems/_index.md** — version skew as a general distributed-systems concern (Kubernetes' own API deprecation policy, which guarantees N-2 version support, is a well-documented real-world instance of exactly this pattern).
- **../api-design/_index.md** — the `Deprecation` and `Sunset` HTTP headers (RFC 8594) used to formally signal the deprecation window to consumers.
