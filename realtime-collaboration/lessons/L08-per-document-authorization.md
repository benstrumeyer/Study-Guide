# Per-Document Authorization
> A permission check is not a gate you pass once — in a long-lived session it's a claim that decays the instant anything about the world changes.

**Tier:** 8/10 - Live Authorization | **Lesson handle:** `per-document-authorization`

## Intuition

In a normal REST API, authorization is a doorman. A request arrives, the doorman checks the badge, the request either enters or gets turned away. The check and the access happen at the same instant, so a badge that was valid when checked is still valid for the ten milliseconds it takes to serve the response. Request/response authorization can afford to be lazy about time because there isn't much time involved.

A realtime collaborative session breaks that assumption completely. A client doesn't make one request — it opens a subscription and then sits inside it for minutes or hours, receiving a stream of pushes it never explicitly asked for one at a time. The "badge check" at connect time tells you nothing about whether that badge is still valid five minutes later when the document owner revokes the collaborator's access, or the workspace admin removes them from the team, or their share link expires. The doorman checked the badge at the door, but the badge holder is still in the building, and the building keeps whispering everything that happens inside it directly into their ear via the fan-out mechanism from Tier 4.

So per-document authorization in a realtime system is really two different problems wearing one name:

1. **Gate-checking** — the ordinary thing: does this actor have permission to do this action right now? Checked on subscribe, checked on every mutation.
2. **Revocation** — the thing REST never has to think hard about: when permission that was granted is taken away mid-session, how does the system notice, and how does it unwind everything that permission already caused — the open subscription, the presence entry, the cursor broadcasts, the pending optimistic edits sitting in someone's buffer?

Get only the first one right and you've built a system that's secure at the door and leaky forever after — a fired employee can keep watching the confidential doc update in realtime for as long as their tab stays open, because nobody ever told the socket that the person on the other end lost their badge.

## What's actually happening

### Two checkpoints, not one

Every mutating action in a collaborative session actually needs an authorization check at two distinct checkpoints, and conflating them is the single most common mistake:

- **On subscribe** — when the client asks to join the room / open the channel for a document. This is a coarse check: can this identity see this document at all? It gates whether the subscription is created and whether the server starts fanning updates to this socket.
- **On every mutation** — when a specific write arrives over that already-open channel. This is a fine-grained check, and it has to be repeated per-write because the subscribe-time check is now stale the moment it finishes running. A viewer-only collaborator might be subscribed (they can see the doc) but not authorized to mutate it (they can't edit it). If you only check at subscribe time, every read-only guest becomes a de facto editor the instant they send a manufactured edit message.

This is different from stateless APIs specifically because the subscription is long-lived and the mutation is not the same event as the connection. In REST, "can this token GET /doc/42" and "can this token PATCH /doc/42" are usually two separate HTTP requests, each carrying its own auth header, so you'd never think to skip the check on one of them. In a socket-based session, the connection itself often carries the auth context (a cookie or token exchanged once at handshake), and it's tempting to treat that handshake as authorization for everything that flows over the pipe afterward. That temptation is the vulnerability. The pipe is authenticated (you know who is talking) but each message still needs to be independently authorized (you know what they're allowed to do).

> **Common misconception:** "I checked permissions when the socket connected, so everything sent over that socket afterward is already authorized." Connection-time auth proves identity, not standing authorization for every subsequent action — and it definitely doesn't survive a permission change that happens after the handshake.

### Mid-session revocation: the part REST doesn't have

The harder half of this lesson is what happens when authorization that was valid becomes invalid while the session is still open. Concretely: Alice shares a document with Bob. Bob subscribes, joins presence, starts editing. Thirty seconds later Alice removes Bob's access. What is supposed to happen to:

- Bob's open subscription (should it keep receiving updates)?
- Bob's presence entry (should other viewers still see "Bob is here")?
- Bob's cursor broadcasts (should they still show up for other editors)?
- Bob's in-flight optimistic edits (the ones from Tier 5, sitting in his local pending buffer, sent but not yet acknowledged)?

None of this resolves itself. A permission revocation is a row changing in a permissions table somewhere; it has zero natural connection to a socket sitting in a connection pool three services away. Something has to actively notice the revocation and go find every live session that depended on it, then tear each one down. This is fundamentally a fan-out problem in reverse: instead of fanning a document change out to N subscribers, you're fanning an authorization change out to find and kill N sessions.

The mechanism is usually: authorization changes get published to the same kind of pub/sub backplane used for document fan-out (Tier 9), tagged by document ID and possibly by user ID. Every server process holding a live connection for that document listens for revocation events the same way it listens for content changes. When one arrives, it doesn't apply it as a document edit — it walks its local connection table, finds any socket belonging to the now-unauthorized user for that document, and forcibly closes it (or downgrades it, if the new permission is "was editor, now viewer" rather than "no access at all").

```mermaid
sequenceDiagram
    participant Owner as Alice (owner)
    participant AuthDB as Permissions store
    participant Bus as Pub/Sub backplane
    participant Server as Doc server (holds Bob's socket)
    participant Bob as Bob (revoked collaborator)

    Owner->>AuthDB: revoke Bob's access to Doc 42
    AuthDB->>Bus: publish revocation(doc=42, user=Bob)
    Bus->>Server: revocation event
    Server->>Server: find Bob's socket subscribed to Doc 42
    Server->>Server: drop presence entry, stop cursor fan-out
    Server->>Bob: close subscription (reason: access_revoked)
    Bob->>Bob: client shows "access removed", discards pending edits
```
**A revocation is a second fan-out event — it has to reach every server holding a live connection for that user and document, not just the database row.**

Three things have to unwind together, and it's easy to handle one and forget the others:

- **The subscription itself.** Stop pushing document changes to this socket. This is the headline item and the one everyone remembers.
- **Presence.** Tier 2 established presence as soft, expiring, approximately-true state. A revoked user's presence entry is now actively wrong, not just stale — other clients think Bob is watching a document he can no longer see. The presence entry needs to be explicitly removed, not left to expire on its normal heartbeat timeout, because "eventually wrong" is a worse property here than usual — you're leaking the fact that a specific document exists and that Bob was looking at it, to everyone still in the room.
- **In-flight optimistic edits.** If Bob had pending edits in his local buffer when revocation landed, the server must reject them (not silently drop — the client needs to know why its edit vanished) rather than half-applying them because the reconciliation logic in Tier 5 doesn't know anything about authorization state.

Forgetting any one of these is what "authorization leak" means in practice for this tier: not a broken door, but a door that closes while a window stays open.

### Where the check actually has to live

A design smell to watch for: authorization logic that lives only in the API layer that handles the initial subscribe request, with the actual mutation-handling code (often deep in whatever module applies operations to documents) trusting that "if a message got this far, it must be fine." In a realtime system the mutation handler is usually the most performance-sensitive, most frequently executed piece of code in the whole system — every single keystroke or cursor move passes through it — which makes it exactly the place engineers are tempted to skip a permission check to save a database round trip. That temptation has to be resisted, or the check needs to be made cheap enough that skipping it is never worth it (cached permission lookups scoped to the room, invalidated on the same revocation event described above, rather than a live query per keystroke).

```mermaid
flowchart TD
    A[Message arrives on socket] --> B{Type?}
    B -->|Subscribe request| C{Authorized to view doc?}
    C -->|No| D[Reject subscribe, no room entry created]
    C -->|Yes| E[Create subscription, add presence]
    B -->|Mutation| F{Authorized to write doc, right now?}
    F -->|No| G[Reject mutation, tell client why]
    F -->|Yes| H[Apply, fan out to subscribers]
    I[Revocation event from backplane] --> J{Any live sockets for this user+doc?}
    J -->|Yes| K[Close subscription, drop presence, reject pending edits]
    J -->|No| L[Nothing to do]
```
**Subscribe-time and mutation-time checks are separate gates; revocation is a third path that reaches in and tears down state the first two already created.**

### Cost of getting this right

None of this is free, and the judgment call every architect faces is how paranoid to be about it:

| Approach | What it catches | What it costs | When it's enough |
|---|---|---|---|
| Check only on subscribe | Casual unauthorized access at join time | Cheapest — one check per session | Low-stakes shared docs, small trusted teams, revocation is rare and "eventually" is fine |
| Check on subscribe + every mutation, no revocation push | Mid-session privilege abuse (viewer trying to edit) | One cached lookup per mutation | Read-vs-write distinctions matter but access removal is rare or low-risk if delayed |
| Check on subscribe + mutation + active revocation fan-out | Everything above, plus "fired employee still watching" and "removed collaborator still editing" | Extra backplane topic, teardown logic across presence/fan-out/pending-edits | Regulated data, anything where "this person should no longer be able to see this" needs to be true within seconds, not until their session naturally ends |

There's no universally correct row to pick — a two-person personal project tool can reasonably skip active revocation and rely on "close the tab and it eventually times out." A tool handling legal documents, health records, or anything where "who could see this and when" matters for compliance cannot skip it. The mistake is not choosing deliberately — building subscribe-time-only auth by default because it's what a request/response mental model produces naturally, without ever asking whether mid-session revocation matters for this product.

## The workflow (copy this)

1. **Identify every mutation path into the document**, not just the obvious "edit" message type. Comments, reactions, metadata changes, permission changes themselves — anything that writes.
2. **Add a subscribe-time check**: on join, look up the caller's permission level for this document; if none, refuse the subscription outright (no room entry, no presence entry created).
3. **Add a mutation-time check on every write path**, keyed off the same permission lookup, cached per (user, document) pair for the life of the session and invalidated by the revocation event in step 5 — never trust "they already subscribed" as proof of write access.
4. **Distinguish permission levels explicitly** (e.g., viewer vs. editor vs. owner) rather than a single boolean, since the subscribe check and mutation check often need different answers for the same user.
5. **Publish authorization changes onto the fan-out backplane**, tagged by document and user, the same infrastructure used for content changes (Tier 9), so every server holding a relevant connection hears about it without polling.
6. **On receiving a revocation event**, walk local connections for that (user, document) pair and: close or downgrade the subscription, remove the presence entry explicitly (don't wait for heartbeat timeout), and reject any pending optimistic edits from that user with an explicit reason.
7. **Tell the client why**, not just that the connection dropped — a client that can't distinguish "network blip, please reconnect" from "you no longer have access, don't reconnect" will loop forever trying to rejoin a room it's banned from.

## Produce the artifact

Sketch, for one real document type in your system, the authorization matrix and the teardown checklist:

**Permission matrix** — one row per permission level, one column per action:

| Level | Subscribe (view) | Send cursor/presence | Mutate content | Change permissions |
|---|---|---|---|---|
| Owner | yes | yes | yes | yes |
| Editor | yes | yes | yes | no |
| Viewer | yes | yes | no | no |
| (revoked) | no | no | no | no |

**Revocation teardown checklist** — for your actual system, list every piece of state a session accumulates that has to be found and removed when access is pulled: subscription entry, presence entry, cursor broadcast eligibility, pending edit buffer, any cached permission entry itself (so a stale cache doesn't keep granting access after the source of truth changed). If you can't name where each of these lives in your architecture, that's the gap this lesson is pointing at.

## Pitfalls

- **Checking only at subscribe time.** The single most common gap — treats a long-lived session like a one-shot request and lets any subscribed socket send arbitrary mutations.
- **Trusting the socket's original auth forever.** Connection-time authentication proves who is talking, not that their permissions are still current five minutes into the session.
- **Revoking access in the database without telling any live session about it.** The permission row is correct; every open socket is now lying about it until it happens to reconnect.
- **Killing the subscription but leaving the presence entry.** Other clients keep seeing "Bob is here" for a document Bob can no longer open — a quiet information leak about who had access and when.
- **Killing the subscription but not rejecting pending optimistic edits.** The client's local reconciliation logic (Tier 5) doesn't know about the revocation and may retry the edit, or worse, silently apply it locally with no server ever confirming or denying it.
- **Re-checking permissions on every mutation with a live database query.** Correct in principle, ruinous for latency at keystroke frequency — cache the permission per session and invalidate the cache via the same revocation event, don't query fresh every time.
- **No reason code on forced disconnect.** A client that sees a closed socket and doesn't know whether to reconnect will either loop forever against a room it's banned from, or give up on a connection that was just a transient drop.
- **Downgrade treated the same as revoke.** Editor demoted to viewer isn't "kick them out" — it's "keep the subscription, stop accepting their mutations, tell the client its permission level changed." Handling every permission change as a hard disconnect is simpler to write and worse for the user.

## Terms used

- **Gate-checking** — an authorization check performed at a specific checkpoint (subscribe or mutation) to decide whether to allow an action.
- **Revocation** — the act of removing a previously granted permission while a session that depended on it may still be open.
- **Forced teardown** — the process of actively closing a subscription and cleaning up its associated state (presence, cursor eligibility, pending edits) in response to a revocation, rather than waiting for the client to disconnect naturally.
- **Fan-out leak** — a case where a subscription, presence entry, or broadcast channel keeps delivering data to a recipient whose authorization to receive it has already been withdrawn.
- **Permission cache invalidation** — refreshing a per-session cached permission lookup in response to an authorization-change event, instead of querying the source of truth on every action.
- **Reason code** — a machine-readable explanation attached to a forced disconnect (e.g., `access_revoked` vs. `network_error`) telling the client whether reconnecting makes sense.

## Going deeper

- Look at how your subscription/fan-out backplane (Tier 9's pub/sub layer) can be reused for authorization-change events, so revocation doesn't need a separate delivery mechanism.
- Consider how permission downgrades (editor to viewer) should be represented differently from full revocation in your protocol — a single `access_denied` message conflates two situations with different client-side responses.
- Think about the audit trail: for regulated data, "who could see this document and for how long after their access was removed" is often a compliance question, not just a technical one — the gap between revocation-in-the-database and teardown-on-every-socket is exactly the window an audit will ask about.

## Check yourself

1. Why is checking authorization only at subscribe time insufficient for a long-lived collaborative session, even though it would be sufficient for a single REST request?
2. A collaborator's access is revoked while they have unsent optimistic edits sitting in their local pending buffer. What should happen to those edits, and why can't the reconciliation logic from Tier 5 handle this on its own?
3. Name three distinct pieces of session state (beyond the subscription itself) that a revocation needs to tear down, and explain what goes wrong if each is left standing.
4. Why does forcibly closing a socket on revocation need a reason code, rather than just closing it?
5. What's the tradeoff between checking permissions with a live database query on every mutation versus a cached per-session permission that's invalidated by revocation events?

<details><summary>Answers</summary>

1. A REST request's auth check and the action happen at essentially the same instant, so a valid-at-check-time badge is still valid when it's used. A subscription is long-lived — the permission checked at subscribe time can become stale seconds or hours later if access is revoked, while the session and its fan-out keep running as if nothing changed.
2. The server should reject them explicitly and tell the client why, rather than silently dropping or half-applying them. Tier 5's reconciliation logic assumes edits will eventually be confirmed or rejected on content grounds (conflicts, stale versions) — it has no concept of "the author is no longer allowed to write here," so authorization has to intercept the edit before it reaches ordinary reconciliation.
3. Presence entry (leaving it up shows a revoked user as still present, leaking who had access), cursor/awareness broadcast eligibility (keeps showing their live cursor to others), and cached permission entries (a stale cache can keep granting access to future mutations after the source of truth changed). Each one left standing is a form of continued access or information leak despite the "official" revocation.
4. Without a reason code the client can't distinguish a transient network drop (where reconnecting is the right move) from an intentional access revocation (where reconnecting will just get refused again, or worse, loop forever hammering a room it's banned from).
5. A live query per mutation is always correct but adds a database round trip at keystroke frequency, which is too slow for high-frequency collaborative editing. A cached per-session permission is fast but can go stale — it's only safe if it's actively invalidated by the same revocation event used for forced teardown, not left to expire on its own schedule.

</details>

## TL;DR

- Authorization in a realtime session needs two checkpoints: on subscribe (coarse — can they see it) and on every mutation (fine-grained — can they write it right now).
- Connection-time authentication proves identity, not standing authorization for everything sent over that connection afterward.
- Revocation is authorization's version of fan-out: a permission change has to actively reach every live session that depended on it, usually via the same pub/sub backplane used for content updates.
- Forced teardown on revocation means closing the subscription, dropping the presence entry, stopping cursor broadcasts, and rejecting pending optimistic edits — all four, not just the subscription.
- Presence left standing after revocation is an information leak: it shows a revoked user is still "here" on a document they can no longer see.
- Cache permission checks per session for mutation-time speed, and invalidate that cache via the revocation event — don't hit the database on every keystroke.
- Always attach a reason code to a forced disconnect so the client knows whether to reconnect or give up.
- Downgrades (editor to viewer) aren't the same as revocation — decide deliberately whether to keep the subscription alive with reduced rights or tear it down entirely.
- How aggressively you implement mid-session revocation is a real judgment call tied to the sensitivity of the data — casual shared docs can tolerate "eventually," regulated data usually can't.
