# The In-App Inbox
> The in-app feed is not a leftover pile of toasts — it's a queryable, syncable record of everything the system has told the user, with its own state machine.

**Tier:** 6/10 - The In-App Inbox | **Lesson handle:** `in-app-inbox-and-read-state`

## Intuition

Picture the difference between a doorbell and a mailbox. A doorbell (push, toast, banner) fires once, demands attention now, and if you miss it, it's gone — nobody remembers the doorbell rang. A mailbox holds everything that arrived, in order, whether or not you were home. You can check it whenever you want, see what's unread at a glance, and nothing gets lost because you happened to be in the shower.

Most teams build the doorbell first — a toast pops up, maybe a push notification fires — and treat "the inbox" as an afterthought: just log the same events to a table and slap a bell icon with a count on it. That's how you end up with an unread badge that shows "47" forever, notifications that don't match what actually happened, and a feed that shows different things on your phone than on your laptop because nothing synced.

The in-app inbox deserves the same design rigor as email or push: it is a channel, with its own delivery guarantees, its own state model, and its own failure modes. The core insight this lesson turns on is that "read" is not one bit — it's a **sequence of states** (created, delivered, seen, read, and often archived/actioned), each with a different trigger, and the unread count is a **derived, cacheable value**, not something you compute by scanning every notification in the table every time someone loads the page.

## What's actually happening

An in-app notification's life is a small state machine, not a flag flip. Understand it as: **created → delivered → seen → read**, with a branch to **actioned** and an end state of **archived/dismissed**.

- **Created**: the notification record exists (an event happened and a notification was generated for this recipient — tying back to the "event to delivery" pipeline from lesson 4).
- **Delivered**: the record has reached a client — realtime push over a websocket/SSE connection, or the client fetched it on next page load. Delivery is about the system doing its job, not the user's attention.
- **Seen**: the user's eyes plausibly passed over it — the bell icon was opened, the feed was rendered, the item scrolled into view. This is a weaker signal than read; it's "surfaced," not "consumed."
- **Read**: the user opened/clicked/expanded the specific item, or explicitly marked it read. This is the strong signal — it's what drives the unread count down.
- **Actioned**: the user took the notification's call-to-action (approved a request, replied to a comment) — this is a separate, richer signal than "read," and matters a lot for notifications that exist specifically to prompt a decision.
- **Archived/dismissed**: removed from the active feed, but not necessarily deleted — still queryable in a history view.

Why bother with this many states instead of a boolean `is_read`? Because different parts of the product need different signals. Analytics wants to know if notifications are even being *seen* (are people opening the bell at all?), the badge count wants *read* state specifically, and a "did they act on this?" report — critical for time-sensitive approvals — wants *actioned* state. Collapse them into one flag and you lose the ability to answer any of those questions distinctly.

```mermaid
stateDiagram-v2
    [*] --> Created: event triggers notification
    Created --> Delivered: pushed to client / fetched on load
    Delivered --> Seen: feed rendered / bell opened
    Seen --> Read: item opened or explicitly marked read
    Read --> Actioned: user takes the CTA
    Read --> Archived: user dismisses / time passes
    Actioned --> Archived
    Archived --> [*]
```
**Takeaway: read state is a progression with distinct triggers, not a single boolean — each transition answers a different product question.**

### Cheap unread counts

The naive unread count is `SELECT COUNT(*) FROM notifications WHERE user_id = ? AND read_at IS NULL`. That works at small scale and gets slow as the table grows — and it's run on *every page load, every tab, every poll*. There are two standard fixes, and they compose:

1. **Denormalize a counter.** Keep `unread_count` on the user's row (or a small per-user summary row), incremented when a notification is created for them and decremented when marked read. This turns an O(n) scan into an O(1) read. The tradeoff is you now have a value that can drift from truth if an increment/decrement is missed — so you need an occasional reconciliation job that recomputes from source and corrects drift, or you use an atomic increment (`UPDATE ... SET unread_count = unread_count + 1`) so the two never really can drift under normal operation, only under bugs or crashes mid-write.
2. **Cap what you count.** Rather than an exact count past some threshold, cursor/watermark: store `last_read_notification_id` (or timestamp) per user, and unread count is "how many notifications exist with id > watermark" — still requires a count, but on a narrow, indexed range, and many products just show "9+" past a threshold instead of paying for exact counts at all. Capping the *displayed* number (the classic "99+") is a legitimate product decision, not just an optimization shortcut — nobody needs to know it's exactly 214.

The mistake to avoid is recomputing the exact count with an unindexed scan on every request "because it's simple" — it's simple until the table has millions of rows and the badge is the single most-requested endpoint in your system, because every client polls it constantly.

### Fan-out: who gets a copy, and when is it written

When an event affects many recipients — a comment on a popular post, an announcement to a whole team — you face the same **fan-out-on-write vs fan-out-on-read** choice that shows up in any feed system:

- **Fan-out on write**: at creation time, insert one notification row per recipient. Reads are then trivially "select my rows" — cheap and simple. The cost is at write time: notifying 10,000 people means 10,000 inserts (usually batched), and if the audience is unbounded (e.g., "all users of the platform"), this gets expensive and slow to fan out.
- **Fan-out on read**: store the notification once, keyed to the *audience* (a team, a topic, "everyone"), and at read time compute "what applies to me" by joining against membership. Writes are cheap and instant; reads do more work, but reads are naturally rate-limited by how many people are actually looking.

Most systems land on a hybrid: fan-out on write for normal-sized, human-scale audiences (a handful to a few thousand recipients, where the write cost is bounded and predictable), and fan-out on read (or write to a small number of broadcast/topic rows) for very large or unbounded audiences, precisely because writing millions of rows for a single system announcement is wasteful when most recipients will never open the app to see it.

```mermaid
flowchart TD
    A[Event needs to notify recipients] --> B{How many recipients?}
    B -->|"Small/bounded (comment thread, team)"| C[Fan-out on write: insert one row per recipient]
    B -->|"Large/unbounded (org-wide, all users)"| D[Fan-out on read: store once, join against membership at query time]
    C --> E[Read = simple SELECT my rows]
    D --> F[Read = join broadcast row against my membership]
```
**Takeaway: pick fan-out-on-write for small audiences where reads must be cheap, fan-out-on-read for huge audiences where writes must be cheap.**

> **Common misconception:** "Unread count" and "number of unread rows in the notifications table" are the same thing. They're not, once you have digests (lesson 8) or fan-out-on-read broadcasts — a single row can represent many logical notifications, or a logical notification may never materialize a row per user at all until read. Design the count as its own derived concept, not a literal row count.

### Cross-device sync

A user reads a notification on their phone; it should show as read when they open the laptop five minutes later. This is the same "read state must be shared, not per-device" problem as email (IMAP's whole reason for existing over POP3), and it means:

- Read/seen state lives **server-side**, keyed to the notification and the user — never purely client-local storage (no `localStorage` flag as the source of truth).
- Clients **push mutations** (mark-as-read) to the server immediately, and **pull/subscribe** for changes made elsewhere (another device, a bulk "mark all read" action) — typically via a realtime channel (websocket/SSE) for the badge count and feed, falling back to poll-on-focus for clients that can't hold a persistent connection.
- **Idempotent mark-as-read**: marking something read twice, or marking it read on two devices near-simultaneously, must be safe — the operation should be "set read_at to now if it's currently null" (or "if it's null or later than this timestamp"), not an unconditional overwrite that could stomp a more authoritative state, and definitely not something that errors or double-decrements the unread counter on a retry.

```mermaid
sequenceDiagram
    participant Phone
    participant Server
    participant Laptop
    Phone->>Server: mark notification #482 read
    Server->>Server: set read_at = now() (if null)
    Server->>Server: decrement unread_count (atomic)
    Server-->>Phone: ack, new unread_count
    Server-->>Laptop: push read-state update (websocket)
    Laptop->>Laptop: update badge + feed locally
```
**Takeaway: read state is server-owned and pushed to every connected client — a device that doesn't hear about it will show stale state until it re-syncs.**

### Actionable items

Some in-app notifications are pure information ("your export is ready"); others exist to get a decision out of the user ("Sam wants to join your team — approve/deny"). Actionable items need:

- Buttons/CTAs rendered directly in the feed item, not just a link that dumps the user elsewhere and hopes they find the action.
- A **terminal state for the action itself** (approved/denied/expired), separate from read state — an actioned item should visually differ from a merely-read one, and once actioned, the CTA should disappear or show its outcome ("Approved") rather than staying clickable forever.
- Expiry handling — if the underlying thing (the team invite, the request) is no longer actionable because it expired or was resolved elsewhere (approved via email instead of the app), the in-app item must reflect that on next load, not present a dead button that errors when clicked. This is a good place to reuse the transactional pipeline's idempotency thinking from lesson 4: the action endpoint should be safe to call once, safe to call twice, and safe to call after the thing already happened elsewhere.

## The workflow (copy this)

1. **Model the notification and its state as separate concerns.** One table/entity for the notification content (what happened, template, data), one row per recipient for delivery/read state (or a computed join for fan-out-on-read audiences). Don't conflate "the event" with "my copy of the event."
2. **Define your state machine explicitly**: created → delivered → seen → read → (actioned) → archived. Decide which transitions you actually need to track — not every product needs "seen" as distinct from "read," but decide on purpose, not by accident.
3. **Choose fan-out strategy per notification type** based on expected audience size: write-time fan-out for bounded/human-scale audiences, read-time join for broadcast-scale.
4. **Denormalize the unread count** with an atomic increment/decrement, and add a periodic reconciliation job that recomputes-and-corrects drift, so a missed decrement doesn't leave a phantom badge count forever.
5. **Make mark-as-read idempotent and conditional** (`SET read_at = COALESCE(read_at, now())`, decrement only if it transitioned from unread), and expose both "mark one" and "mark all as read" as first-class, retry-safe operations.
6. **Push read-state changes to all connected clients** for the same user via realtime channel; fall back to poll-on-focus/poll-on-open for clients without a live connection.
7. **Design actionable items with a terminal action-state**, separate from read-state, and make the action endpoint idempotent and expiry-aware.
8. **Paginate and cap what you display** — an infinite feed still needs pagination/cursoring for the list, and the badge count should cap the *display* ("99+") even if you keep an exact number internally.

## Produce the artifact

Sketch the minimum data model for an in-app inbox that supports everything above. This is a design artifact — the point is to see how state, count, and fan-out choices show up as concrete columns, not to hand you production schema.

```mermaid
erDiagram
    NOTIFICATION {
        uuid id PK
        string type
        string template_key
        jsonb data
        uuid audience_id "team/topic id, null if per-user fan-out"
        timestamp created_at
    }
    NOTIFICATION_RECIPIENT {
        uuid id PK
        uuid notification_id FK
        uuid user_id FK
        timestamp delivered_at
        timestamp seen_at
        timestamp read_at
        timestamp actioned_at
        string action_result "approved / denied / expired, nullable"
        timestamp archived_at
    }
    USER_NOTIFICATION_SUMMARY {
        uuid user_id PK
        int unread_count
        timestamp last_read_watermark
    }
    NOTIFICATION ||--o{ NOTIFICATION_RECIPIENT : "fans out to (write-time)"
    NOTIFICATION_RECIPIENT }o--|| USER_NOTIFICATION_SUMMARY : "read/unread rolls up into"
```

Note what's deliberately absent: for fan-out-on-read broadcasts (huge audiences), you would *not* pre-create `NOTIFICATION_RECIPIENT` rows for everyone — instead the client queries `NOTIFICATION` rows for its audience memberships directly and a lightweight per-user "read up to" table tracks state without a row-per-recipient explosion. Sketching both shapes side by side is the exercise: it makes the write-cost-vs-read-cost tradeoff tangible instead of abstract.

## Pitfalls

- **Treating "read" as a single boolean.** You lose the ability to distinguish "surfaced but ignored" from "genuinely read," and you can't answer "are people even opening the bell icon" as a separate question from "are they reading items."
- **Computing unread count with a live COUNT query on every request.** Fine at low scale, a real bottleneck once the notifications table grows and the badge endpoint is hit constantly — denormalize it.
- **Letting the denormalized counter drift silently.** If you increment/decrement without an atomic operation, or you have a code path that creates notifications without going through the counter update, the badge count rots and eventually shows a stale "3" the user can never clear. Add reconciliation.
- **Storing read state client-side only.** Breaks cross-device sync immediately — the whole point of the inbox is that it's the same mailbox from any door.
- **Non-idempotent mark-as-read.** A retried request (flaky network, double-tap) that unconditionally decrements the counter will under-count reads; always gate the decrement on an actual state transition.
- **Fan-out on write for unbounded audiences.** "Notify all users" as a per-user insert loop for a platform with millions of users is a self-inflicted scaling wound — use read-time fan-out or a broadcast row for anything audience-unbounded.
- **Dead action buttons.** Rendering an "Approve" button for a request that already expired or was resolved elsewhere, without checking current status, produces a confusing error on click. Refresh actionability state, don't just trust the notification's original snapshot.
- **No pagination on the feed.** An inbox that tries to render "all notifications ever" in one query/DOM tree degrades badly for power users and long-lived accounts — cursor-paginate like any other feed.

## Terms used

- **Delivered / seen / read / actioned** — the distinct state-machine stages of a notification's lifecycle, each with its own trigger and product meaning.
- **Denormalized counter** — a precomputed, stored value (like `unread_count`) maintained incrementally so reads don't require a live aggregate query.
- **Fan-out on write** — materializing one row per recipient at creation time, trading write cost for cheap reads.
- **Fan-out on read** — storing a notification once and computing per-user applicability at query time, trading read cost for cheap writes.
- **Watermark** — a stored cursor (id or timestamp) marking "everything up to here has been read," used to compute unread counts over a range instead of scanning individual rows.
- **Idempotent mutation** — an operation safe to retry or repeat without changing the outcome beyond the first successful application (e.g., "set read_at to now only if currently null").
- **Reconciliation job** — a periodic background process that recomputes a derived value from source data and corrects any drift in the cached/denormalized version.

## Going deeper

- Compare this state machine to email's read receipts and IMAP's `\Seen`/`\Answered` flags — the in-app inbox is solving a near-identical cross-client sync problem, just without the SMTP transport in between.
- Look at how chat products (which have the same "unread count per conversation, synced across devices" problem at much higher volume) handle it — the watermark/cursor approach described here is the same technique behind "mark all read up to message N" in most messaging systems.
- Once you've internalized fan-out on write vs read here, notice it's the same tradeoff underlying "push" vs "pull" social feeds — the in-app inbox is a small, bounded instance of a much bigger distributed-systems pattern.

## Check yourself

1. Why isn't a single `is_read` boolean sufficient for most in-app inbox designs? What does splitting into delivered/seen/read/actioned let you answer that a boolean can't?
2. You denormalize `unread_count` on the user row for performance. What two things do you need to make sure that value never permanently drifts from the truth?
3. A team-wide announcement needs to reach 200,000 users. Would you fan out on write or on read, and why? What changes if the audience were a 12-person project team instead?
4. What does "idempotent mark-as-read" actually mean in terms of the SQL/logic it implies, and what breaks if mark-as-read is a plain unconditional `UPDATE ... SET read_at = now()` run twice?
5. A user approves a teammate's request from their phone. Thirty seconds later they open their laptop, where the same request notification is still sitting there with an "Approve" button. What two mechanisms (from this lesson) would each independently prevent that broken state?

<details><summary>Answers</summary>

1. A boolean collapses distinct signals into one bit. Splitting them lets you separately measure "are people opening the feed at all" (seen) vs "are they actually engaging with specific items" (read) vs "are they completing the intended outcome" (actioned) — each answers a different product/analytics question and drives different UI (e.g., actioned items should look different from merely-read ones).
2. (a) Use an atomic increment/decrement (or a transition-gated update) so normal operation can't drift the counter away from truth, and (b) run a periodic reconciliation job that recomputes the true count from source rows and corrects the stored value, catching drift from bugs, crashes mid-write, or code paths that bypass the counter update.
3. Fan out on read (or a single broadcast row joined against membership) for the 200,000-user case — writing 200,000 rows for an announcement most people will never open wastes write capacity. For a 12-person team, fan out on write is fine and simpler — the audience is small and bounded, so materializing a row per recipient costs nothing and keeps reads trivially simple.
4. It means the mutation only takes effect if the record is currently in the "unread" state — e.g., `UPDATE ... SET read_at = now() WHERE read_at IS NULL`, and the unread-count decrement only fires if that row actually transitioned (i.e., the WHERE clause matched). Run twice, a naive unconditional update would just overwrite `read_at` harmlessly, but if the decrement isn't gated the same way, the second call double-decrements the counter, causing it to under-count or go negative.
5. (1) Server-side read/action state pushed to all connected clients via a realtime channel (websocket/SSE) so the laptop hears about the phone's action live; and (2) refreshing actionability on load/render rather than trusting a stale snapshot — the action endpoint/UI should check current status and hide or gray out the CTA if it's already been resolved, even if the push update was missed.

</details>

## TL;DR

- The in-app inbox is a first-class channel with its own delivery guarantees, not a byproduct of showing toasts.
- Read state is a progression — created → delivered → seen → read → (actioned) → archived — not a single boolean; each transition answers a different question.
- Unread counts must be denormalized (atomic increment/decrement) with periodic reconciliation, never computed by scanning the table on every request.
- Choose fan-out on write for small/bounded audiences (cheap reads, bounded write cost) and fan-out on read for large/unbounded audiences (cheap writes, bounded read cost per active user).
- Read/seen/action state must live server-side and sync to every connected client in real time — no per-device local truth.
- Mark-as-read (and any action endpoint) must be idempotent: safe to retry, gated on an actual state transition, never an unconditional overwrite.
- Actionable items need a distinct terminal action-state, expiry awareness, and a UI that reflects current reality rather than a stale snapshot.
- Paginate the feed and cap the *displayed* count ("99+") even if the underlying data is exact.
