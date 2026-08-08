---
title: "L09 — The GraphQL API, SDK, and Webhooks"
tier: Expert
lesson_handle: "Using the API or the TypeScript SDK, authenticate, resolve a team, create an issue programmatically, then update its state by passing a stateId. Separately, stand up a webhook endpoint that verifies the Linear-Signature with a timing-safe comparison and reacts to one issue event in real time — and explain why you filtered/paginated server-side rather than in code."
tags: [linear, project-management, expert, graphql, api, sdk, webhooks]
series: linear-product-issue-management
rung: 9
---

# The GraphQL API, SDK, and Webhooks

> **The same API Linear uses**: everything the UI does, you can do programmatically — and mutations are seen in real time by every client, because there's no second-class integration API.

**Tier:** Expert · **Lesson handle:** Using the API or the TypeScript SDK, authenticate, resolve a team, create an issue programmatically, then update its state by passing a stateId. Separately, stand up a webhook endpoint that verifies the Linear-Signature with a timing-safe comparison and reacts to one issue event in real time — and explain why you filtered/paginated server-side rather than in code.

---

## Intuition

Some products give partners a stripped-down "public API" that's a pale shadow of what the real app can do — a few endpoints, missing features, different behavior, always a step behind. You build on it and constantly hit walls where the app can do something your integration can't.

Linear took the opposite stance: the public **GraphQL API is the same API Linear's own clients use.** There's no first-class internal API and a second-class public one — there's one API, and mutations you make through it are observed in real time by every connected client exactly as if a person had performed them in the app. That single fact is what makes the programmable layer trustworthy: if the app can do it, you can do it, and it'll behave identically. This lesson is where Linear stops being an app you click and becomes a system you drive.

---

## What's Actually Happening

### GraphQL, and why it's the same API

Linear's public API is **GraphQL** — you send queries (reads) and mutations (writes) to a single endpoint, asking for exactly the fields you want. It's the identical API powering Linear's applications, so there's no feature gap and no behavioral drift, and any change you make propagates to all clients live. The schema is fully explorable in Apollo Studio without logging in, which is the fastest way to learn what's available.

### The idiomatic ladder: viewer → team → issues

API work has a small, repeatable shape. Start with the **`viewer`** query to establish who you're authenticated as. Because most objects are **team-scoped**, resolve the **team** you want to operate on next (get its `id`). Then read or create issues under it. In practice:

- `viewer { id name }` — confirm auth.
- `teams { nodes { id name key } }` — find the team id/key.
- `team(id: "…") { issues { nodes { id title state { name type } } } }` — read its issues.

### The two mutations you'll live in

**`issueCreate`** and **`issueUpdate`** are the workhorses. When you set status you pass a **`stateId`** (the id of a workflow state). Two behaviors to commit to memory:

- If you create an issue **without** specifying a state, it defaults to the team's first **Backlog** state — or the **Triage** state if that team has triage enabled. So "where did my API-created issue go?" is answered by the team's triage setting.
- Property changes in roughly the **first 3 minutes** after creation are treated as part of the creation event and won't clutter the activity log as separate changes — which keeps programmatic setup from spamming issue history.

You can address an issue in a mutation by either its UUID or its human **identifier** (`ENG-123`), which is convenient when you're scripting against issues you can see in the UI.

```graphql
mutation {
  issueCreate(input: {
    teamId: "9f1e2c9a-4b7e-4d3a-8e2f-1a2b3c4d5e6f"
    title: "Add retry to the payments webhook"
    stateId: "state-in-progress"
  }) {
    success
    issue { identifier title state { name type } }
  }
}
```

*Omit `stateId` entirely and the issue lands in the team's first Backlog state — or Triage, if that team has it enabled.*

### Server-side filtering and pagination (the discipline that avoids rate limits)

The difference between a robust integration and one that gets throttled is doing work **server-side**. Filter *in the GraphQL query* rather than fetching everything and filtering in code — the API supports rich filter arguments, and pushing the predicate to the server means you transfer only what you need. **Paginate** properly with cursors (order by most-recently-updated and page forward), which is also how you implement "poll for recent changes" correctly if you must poll at all. And never poll each issue individually — there's essentially never a good reason to, and it's the fastest route to a rate limit. When you need near-real-time updates, the right answer is a webhook, not a polling loop.

### The TypeScript SDK

The recommended client is the official **TypeScript SDK**, which exposes the full GraphQL schema with strong typing so reads and mutations are checked at compile time. It handles the GraphQL plumbing, so you write `linearClient.createIssue({ teamId, title })` instead of hand-assembling query strings. Prefer it unless you have a specific reason to hit GraphQL raw (in which case Apollo Studio is your reference).

### Webhooks: react, don't poll

To stay current, register a **webhook**. Linear pushes an HTTP(S) POST the moment an issue, comment, project, or other resource is created or updated — often within milliseconds — and the payload includes the changed object *and the previous values* of changed properties, so you can diff without a second fetch. Two operational must-knows:

- Creating and managing webhooks requires **admin** permissions (Settings → Administration → API, or via the API for OAuth apps).
- Every payload is signed with **HMAC-SHA256**, delivered lowercase-hex in the **`Linear-Signature`** header, computed over the raw request body. You **must verify** it, and you must use a **timing-safe comparison** — ordinary `===` short-circuits on the first differing byte and leaks signature information through timing, a real vulnerability. Verify against the secret Linear gave you at webhook creation, stored in an env var.

```typescript
import { createHmac, timingSafeEqual } from "crypto";

function verifyWebhook(rawBody: string, signature: string, secret: string) {
  const expected = createHmac("sha256", secret).update(rawBody).digest("hex");
  return timingSafeEqual(Buffer.from(expected), Buffer.from(signature));
}
```

*`rawBody` must be the untouched request body — parsing it to JSON and re-serializing before hashing produces a mismatch.*

Webhooks are how you trigger CI, sync to another system, or (next lesson) wake an agent, without hammering the API. A common robust pattern is: webhook → verify signature → enqueue to a durable work queue → process — so a burst of events never overwhelms you and nothing is lost on a crash.

---

## The Workflow (Copy This)

Driving Linear programmatically:

**1. Authenticate and orient.** `viewer` to confirm identity; list teams to get the id/key you'll operate on.

**2. Prefer the SDK.** Reach for the TypeScript SDK for typed reads/mutations; drop to raw GraphQL only when needed, using Apollo Studio as reference.

**3. Create, then set state deliberately.** `issueCreate`; if you care where it lands, pass a `stateId` — remember the Backlog/Triage default otherwise.

**4. Push work to the server.** Filter and paginate in the query; never fetch-then-filter, never poll per issue.

**5. React with webhooks.** Register a webhook (admin), verify `Linear-Signature` with a timing-safe compare, enqueue, then process.

**6. Respect rate limits.** Order by updated-at and cursor-paginate for "what changed"; let webhooks handle real-time so you're not polling.

---

## Produce the Artifact

Drive the API and stand up a verified webhook.

```
# Programmatic Linear

## Mutation flow (SDK or raw)
1. viewer → authenticated as: ______
2. resolved team: [key/id]
3. issueCreate → created [ENG-__] (landed in state: ______ — because [Backlog default /
   Triage enabled / I passed a stateId])
4. issueUpdate → moved to stateId for "[status name]"

## Webhook endpoint
Event handled: [Issue create/update]
Signature verification: HMAC-SHA256 over raw body vs. Linear-Signature header, using a
timing-safe compare — snippet/notes: ______
Reaction taken on the event: ______

## Why server-side
I filtered/paginated in the query rather than in code because ______ (transfer less,
avoid rate limits, correct 'recent changes' via updated-at + cursors).
```

---

## Pitfalls

**Pitfall 1: Assuming a stateId is always needed.** Forgetting the default-state behavior and being surprised where issues land.

*Fix*: Remember: no state → first Backlog state, or Triage if enabled. Pass a `stateId` when you care.

**Pitfall 2: Fetch-then-filter.** Pulling all issues and filtering in code wastes transfer and invites rate limits.

*Fix*: Filter in the GraphQL query; select only the fields you need.

**Pitfall 3: Per-issue polling.** Looping over issues to check for changes is the classic rate-limit trigger.

*Fix*: Cursor-paginate ordered by updated-at for batch "what changed," and use webhooks for real-time.

**Pitfall 4: Unverified or unsafely-verified webhooks.** Skipping signature verification, or using `===`, is a security hole.

*Fix*: Verify HMAC-SHA256 against `Linear-Signature` with a timing-safe comparison, secret in an env var.

**Pitfall 5: Processing webhooks inline under load.** Doing heavy work synchronously in the webhook handler drops events during bursts.

*Fix*: Verify → enqueue to a durable queue → process; reset in-flight items on crash recovery.

**Pitfall 6: Hand-writing GraphQL when the SDK exists.** More error-prone and untyped.

*Fix*: Use the TypeScript SDK for typed operations; raw GraphQL only when necessary.

---

## Terms Used

**GraphQL API**: Linear's public API — the same one its clients use; single endpoint, typed queries/mutations; mutations seen live by all clients.

**viewer**: The GraphQL query returning the authenticated user; the standard entry point.

**issueCreate / issueUpdate**: The primary mutations for creating and modifying issues; status is set via `stateId`.

**stateId**: The id of a workflow state, passed to set an issue's status.

**Default-state behavior**: An issue created without a state goes to the team's first Backlog state, or Triage if enabled.

**3-minute creation window**: Property changes within ~3 minutes of creation count as part of creation and don't appear as separate history entries.

**TypeScript SDK**: Linear's official typed client wrapping the GraphQL schema; the recommended integration path.

**Webhook**: A signed HTTP push on create/update (HMAC-SHA256 in `Linear-Signature`); admin-only; the alternative to polling.

**Timing-safe comparison**: A constant-time equality check used to verify signatures without leaking information through timing.

---

## Going Deeper

**To solidify this lesson:**
- Work through Linear's "Getting started" GraphQL guide and browse the schema in Apollo Studio.
- Read Linear's webhooks documentation and implement signature verification end to end.

**What you're not ready for yet:**
- The MCP server and agents (L10) — which sit on top of exactly this API layer.

**Bridge to L10:** You can now drive Linear programmatically and react to it in real time. The final lesson puts an agent in that seat: the official **MCP server** (built on this same API), **Linear Agent**, agent **sessions** and **bot actors**, and — most importantly — how to design the *model* so agents reason well over it, and how to *govern* their access. This is the rung you actually operate at when you drive Linear through MCP.
