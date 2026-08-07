# Versioning & deprecation

> You cannot un-ship a contract. Once a client reads a field, its shape is a promise — so evolution means running old and new side by side behind a version boundary and retiring the old on a dated runway.

## Intuition

A coffee shop renames "small / medium / large" to "8oz / 12oz / 16oz." It can't force every regular to relearn the menu overnight, so for a while it honors *both* — "give me a small" still works while the new names take hold. Eventually it posts a sign: "as of March 1, we'll only use ounces." That's the entire versioning-and-deprecation discipline: keep the old promise alive during a transition, then end it on a *posted, dated* schedule so nobody is surprised.

## What's actually happening

Every version walks the same **state machine**, and management is largely about moving versions through it deliberately:

```mermaid
stateDiagram-v2
  [*] --> Preview: publish
  Preview --> Active: promote to GA
  Active --> Deprecated: announce successor
  Deprecated --> Sunset: date arrives
  Sunset --> [*]: removed
```

```
 Preview  ->  Active  ->  Deprecated  ->  Sunset  ->  (removed)
 early       GA,         announced,       stops
 adopters,   stable,     still works,     responding
 may change  supported   Sunset date set  on the date
```

**Three ways to express the version boundary**, each a real tradeoff, viewed through the *management* lens of "how easily can the gateway route on it":

```
URL prefix          /v1/users, /v2/users
  + unambiguous on every request, trivial to route at the gateway on PATH alone,
    easy to grep in logs. Most common choice for exactly this reason.
  - a purist says a URL should identify a resource, not a representation.

Version header      Accept-Version: 2
  + keeps URLs clean and stable.
  - every client must remember the header; the router must inspect headers, not just path.

Content negotiation Accept: application/vnd.company.user.v2+json
  + reuses HTTP's real negotiation machinery (what GitHub's API does).
  - verbose to construct; most work for clients and routers.
```

From a management standpoint URL-prefix usually wins because the gateway routes on path without parsing anything.

Underneath any boundary is the **translation layer** — the thing that stops "we versioned" from rotting into "we run two databases":

```mermaid
flowchart TD
  V1[POST /v1/users: name Ben Smith] --> Tx1[v1 adapter]
  V2[POST /v2/users: firstName/lastName] --> Tx2[v2 passthrough]
  Tx1 --> Canon[Canonical model: firstName + lastName]
  Tx2 --> Canon
  Canon --> Store[(single data store)]
```

```
 POST /v1/users {name}        POST /v2/users {firstName,lastName}
        |  v1 adapter splits name         |  canonical shape
        v                                 v
           ---> canonical model {firstName,lastName} ---> ONE data store
Reads run the reverse: canonical model -> re-joined into {name} for v1 responses.
```

The discipline that makes this survivable is knowing **breaking vs non-breaking** cold:

```
BREAKING (needs a new version + runway):
  - remove a field        - rename a field       - narrow a type (object -> {x:number})
  - add a REQUIRED input   - tighten validation   - change an error code's meaning

SAFE (ship in place, no new version):
  - add an OPTIONAL field  - add a new endpoint   - widen a type (enum -> string)
  - add an optional query param
```

A contract test in CI diffs the proposed schema against the published one and **blocks the deploy** if any breaking rule matches — the automated gate that lets an API evolve for years without breaking a client that worked last year.

**Deprecation becomes machine-actionable** through three headers on every deprecated-version response:

```
Deprecation: Wed, 01 Jan 2025 00:00:00 GMT   <- when it was deprecated
Sunset:      Wed, 01 Jul 2025 00:00:00 GMT   <- when it STOPS responding (RFC 8594);
                                                monitoring can parse this and auto-alert
Link: </v2/users>; rel="successor-version"   <- machine-readable pointer to the replacement
```

These turn "we'll remove this someday" into a dated runway a client's own tooling can act on, instead of a note in a changelog nobody reads.

The final management piece is **consumer migration tracking**: the gateway's analytics (Level 6) tell you *exactly who is still calling v1*. That converts the scary question "is it safe to remove v1?" into a concrete one — "these three integrations still call it; email them" — so you retire on evidence, not hope.

## Walkthrough

A full v1 sunset, start to finish:

1. **Ship v2** alongside v1; both route through the gateway, both hit the shared store via the translation layer.
2. **Deprecate v1**: every v1 response now carries `Deprecation`, `Sunset` (say, 6 months out), and `Link` to v2.
3. **Announce**: changelog, email to known consumers, portal banner. The runway length matches your consumers' release cadence — longer for mobile apps and third parties you don't control.
4. **Track**: gateway analytics show v1 call volume by client, trending toward zero.
5. **Confirm**: two weeks before Sunset, only one client remains on v1; reach out by name.
6. **Remove**: on the Sunset date, v1 returns `410 Gone` with a pointer to v2, then is retired. No surprises, because the date was posted and enforced from the moment of deprecation.

## Tools

- **URL-prefix routing at the gateway** — the simplest boundary to operate; route `/v1/*` and `/v2/*` to the right handler set.
- **The translation-layer pattern** — adapters mapping each version's shape to one canonical model; hand-rolled, the heart of multi-version support.
- **Contract testing (from `api-design` L08 / `contract-testing` folder)** — the CI gate diffing proposed vs published schema against the breaking-rule table.
- **RFC 8594 (`Deprecation` / `Sunset` headers)** — the standard for machine-actionable retirement signals.
- **Gateway analytics** — the migration-tracking source of truth for who's still on the old version.
- **OpenAPI diff tools (oasdiff)** — automatically classify a spec change as breaking or non-breaking in CI.
