# Handling Duplicates
> At-least-once delivery guarantees duplicates; dedupe on event ID and make downstream writes idempotent.

**Tier:** 5/10 - Handling Duplicates | **Lesson handle:** `handling-duplicates`

## Intuition

You already rejected replays in the last lesson — an attacker resending a captured, signed request. This lesson is about something different and much more common: the *provider itself* sending you the same legitimate event more than once, on purpose, because that's the deal you signed up for.

Think of it like a certified letter. The postal carrier doesn't consider their job done just because they dropped it in your mailbox once — if they don't get a signature back, they try again tomorrow. From their side, "did you get it?" is answered by your acknowledgment, not by their delivery attempt. If the acknowledgment gets lost, they'll assume it failed and send it again. You might end up with two identical letters in your hand. The letter itself isn't fraudulent — it's the same message, delivered twice, because confirmation of receipt is unreliable over any network.

That's at-least-once delivery. Every serious webhook provider (Stripe, GitHub, Shopify, Twilio) picks it deliberately, because the alternative — at-most-once, "send it and forget it" — silently loses events whenever a request times out, a server restarts mid-processing, or a network blip eats the response. Losing a `payment.succeeded` event is a business incident. Processing it twice, if you're not ready for it, is merely annoying. So providers optimize for the failure mode you can defend against.

Your job as a consumer isn't to stop duplicates from arriving — you can't, and you shouldn't want to, because trying would mean risking dropped events instead. Your job is to make duplicates harmless. That's two separable problems: *detecting* that you've seen an event before (dedupe), and *making it safe even if detection fails* (idempotency). Most tutorials only teach the first and quietly assume the second, which is how "deduped" systems still double-charge customers.

## What's actually happening

**Why at-least-once is the default, not a bug.** A provider fires a webhook, waits for your response, and has to make a decision under uncertainty: your server got the request and its 200 response got lost on the way back; or your server crashed before doing anything; or your server did the work but died before responding; or the request never arrived at all. From the provider's vantage point, all four look identical — a request that didn't complete cleanly. The only safe assumption is "maybe it didn't happen," and the only safe action is "retry." A provider that assumed the opposite — "no response probably means it worked" — would silently drop events on every transient network hiccup, which is worse for basically every downstream system than getting an occasional duplicate.

**The retry surface is bigger than you think.** Duplicates don't only come from your endpoint timing out. Common sources:
- Your process returns 200, but the connection drops before the provider reads the response (classic TCP RST during deploys).
- Your load balancer routes the request to an instance that's mid-restart; it never reaches your handler, provider retries.
- The provider's own delivery worker crashes after sending but before recording "delivered," and its supervisor redelivers on restart.
- A human clicks "resend this event" in the provider's dashboard — same event ID, brand new HTTP request.
- You subscribed to overlapping event types (e.g., both `charge.succeeded` and a broader `*.succeeded` wildcard) and the same underlying charge triggers two deliveries with two different event IDs but the same business meaning — this one dedup-by-event-ID *won't* catch, and it's worth knowing the limit of your defense.

**Event ID vs. business key.** Every well-designed webhook payload carries a unique event ID (Stripe calls it `id`, e.g. `evt_1N...`; GitHub uses a `X-GitHub-Delivery` header). This ID identifies *the delivery attempt's underlying event*, not the HTTP request — redeliveries of the same event carry the same ID. That's your dedup key. It is not the same as a business key like `charge_id` or `order_id`: one business object can legitimately generate many distinct events over its lifetime (`charge.created`, then `charge.succeeded`, then `charge.refunded`), each with its own event ID. Dedupe on the event ID, never on the business ID — deduping on the business ID would make you drop legitimate follow-on events.

**Detection: a seen-set with a race condition baked in.** The obvious approach — "check if I've seen this ID, if not process it, then mark it seen" — has a gap between the check and the mark. Two copies of the same webhook arriving concurrently (which happens more than you'd expect, since providers sometimes fire a retry before the timeout on the first attempt has even elapsed) can both pass the check before either has recorded the ID. This is a textbook check-then-act race. The fix is to make "record that I've seen this ID" and "claim the right to process it" the same atomic operation — an insert with a unique constraint on event ID, or an atomic `SETNX`-style claim in a cache — so that only one of the two concurrent copies wins the claim, and the other one can safely no-op.

**Idempotency: the real safety net.** Dedup tables catch the common case, but they're not infallible — they can be evicted (if you use a TTL cache instead of a permanent record), they can be bypassed if your dedup check itself fails open, and they don't help at all with the "different event ID, same business effect" case from a wildcard subscription. The layer that actually makes duplicates *harmless regardless of whether dedup caught them* is designing your downstream writes to be idempotent: applying the same operation twice produces the same result as applying it once. "Increment balance by $10" is not idempotent — run it twice and you've credited $20. "Set balance to $110" is idempotent in isolation, but it's the wrong tool if events can arrive out of order. The tool that actually works for money-shaped operations is an idempotency key on the write itself: "insert this ledger entry with ID `evt_1N...` if it doesn't already exist." That's a unique constraint doing the same job as the dedup table, but now it's enforced at the point of consequence — even if two workers both think they're processing this event for the first time, only one insert wins.

**Ordering makes this worse, not just duplicates.** At-least-once delivery is usually also *not* strictly ordered — retries can leapfrog fresh deliveries, and providers generally warn you not to assume events arrive in the sequence they were generated. So `charge.refunded` can physically arrive before `charge.succeeded` for the same charge. If your idempotent write is "set status to whatever this event says," an out-of-order duplicate can regress state. The robust pattern is to make writes conditional on the event's own timestamp or a monotonic sequence field the provider supplies, not just conditional on "have I seen this exact event ID" — dedupe protects against redelivery of the *same* event; a sequence check protects against *stale* events overwriting fresher ones.

```mermaid
flowchart TD
    A[Webhook POST arrives] --> B{Event ID already<br/>in dedup store?}
    B -- yes --> C[No-op: return 200<br/>skip processing]
    B -- no --> D[Atomically claim event ID<br/>unique constraint / SETNX]
    D --> E{Claim succeeded?}
    E -- no, lost race --> C
    E -- yes --> F[Process with idempotent write<br/>keyed on event ID]
    F --> G{Downstream write<br/>already exists?}
    G -- yes --> C
    G -- no --> H[Apply write, return 200]
```
**Takeaway: dedup and idempotency are two separate checkpoints — either one alone leaves a gap the other closes.**

**Two layers, one discipline.** Notice the diagram has two gates, not one: the dedup store (cheap, fast, catches the vast majority of redeliveries early) and the idempotent write itself (the actual safety net, slower to check but authoritative). Treat the dedup store as an optimization that lets you skip work, and the idempotent write as the thing you'd trust even if the dedup store were deleted tomorrow. If you only build the first, a bug in the dedup logic — a bad TTL, a race, a deploy that clears a cache — turns directly into double-processed events with nothing to catch them.

> **Common misconception:** "I return 200, so the provider won't retry, so I don't need to worry about duplicates." Providers retry on *anything* that isn't a clean success signal received in time — including your 200 arriving late, arriving truncated, or arriving after the provider's own timeout window closed even though your server did finish the work. You do not control the network between you and the provider. Assume duplicates will happen regardless of how reliably you think you respond.

## The workflow (copy this)

1. **Extract the event ID from the payload (not the HTTP request).** Use the field the provider designates as globally unique per event — read their docs, don't assume it's called `id`. This must survive redelivery unchanged; a request ID or trace ID generated per-HTTP-call is the wrong field.
2. **Atomically claim the event ID before doing any work.** Insert into a `processed_events` table with a unique constraint on event ID (or the provider + event ID pair, if you consume from multiple providers) inside the same transaction — or ahead of — your business write. If the insert fails on a duplicate-key violation, you've lost the race to an earlier copy: stop, return 200, done.
3. **Make every downstream write idempotent on the event ID, independent of step 2.** For ledger/state-changing writes, use `INSERT ... ON CONFLICT (event_id) DO NOTHING` (or your database's equivalent) rather than relying solely on the claim table — belt and suspenders, since the claim and the write should ideally be the same atomic transaction.
4. **Never use "increment" or "add" semantics for values a duplicate could double-apply.** Prefer "insert a row representing this event's effect" (append-only ledger) over "mutate a running total in place." If you must mutate a total, derive it by summing the append-only rows, not by incrementing in the handler.
5. **Add a sequence or timestamp check for order-sensitive state.** Before overwriting a status field, compare the incoming event's sequence number/timestamp to the last-applied one for that business object; skip if the incoming event is stale.
6. **Set a retention policy on the dedup store, and document it.** Providers retry for a bounded window (commonly days, not months) before giving up — check your specific provider's documented retry budget. Keep dedup records for at least that long, ideally longer, since it's cheap and the failure mode of expiring too early is silent double-processing.
7. **Log every duplicate you catch, with the event ID and which gate caught it.** This is your evidence that the system is working, and your early-warning signal if duplicate volume suddenly spikes (which usually means the provider or your endpoint is having a bad day).

## Produce the artifact

Take your webhook handler from Lessons 2-4 (parses the payload, verifies the signature, checks the timestamp/replay window) and add the dedup + idempotency layer.

```python
# Minimal illustrative shape — not tied to a specific framework or DB driver.
# Assumes signature verification and replay-window checks already ran (Lessons 3-4).

def handle_webhook(event: dict, db):
    event_id = event["id"]  # the provider's globally-unique event ID

    with db.transaction() as tx:
        # Gate 1: atomic claim. Unique constraint on event_id does the real work.
        claimed = tx.execute(
            """
            INSERT INTO processed_events (event_id, received_at)
            VALUES (%s, now())
            ON CONFLICT (event_id) DO NOTHING
            RETURNING event_id
            """,
            [event_id],
        )
        if claimed.rowcount == 0:
            # Lost the race, or this is a genuine redelivery we've already handled.
            log.info("duplicate_event_skipped", event_id=event_id, gate="claim")
            return 200

        # Gate 2: idempotent business write, same transaction.
        # Append-only ledger row keyed on event_id — never an in-place increment.
        tx.execute(
            """
            INSERT INTO ledger_entries (event_id, account_id, amount_cents, event_type)
            VALUES (%s, %s, %s, %s)
            ON CONFLICT (event_id) DO NOTHING
            """,
            [event_id, event["account_id"], event["amount_cents"], event["type"]],
        )

        # Order-sensitive state: only advance status forward, never backward.
        tx.execute(
            """
            UPDATE accounts
            SET status = %s, status_updated_at = %s
            WHERE id = %s AND status_updated_at < %s
            """,
            [event["status"], event["occurred_at"], event["account_id"], event["occurred_at"]],
        )

    return 200
```

Verify it does what it claims:
- Send the same payload (same event ID) to your endpoint twice in a row. Confirm the ledger has exactly one row, not two.
- Send two copies concurrently (fire both requests near-simultaneously, e.g. with two parallel curl processes). Confirm you still end up with exactly one ledger row — this is the test that actually exercises the race, not just sequential dedup.
- Send an older-timestamped status event *after* a newer one has already been applied. Confirm the account status doesn't regress.
- Check your logs: duplicates should show up as logged no-ops, not as silent successes indistinguishable from first-time processing.

## Pitfalls

- **Deduping on a business ID instead of the event ID.** Blocks legitimate follow-on events for the same object (e.g. a second, different event about the same order) because you conflated "same object" with "same event."
- **Check-then-act dedup instead of atomic claim.** `SELECT` to check, then `INSERT` if not found, as two separate steps — the classic race that lets concurrent duplicates both slip through.
- **Relying only on the dedup table, with no idempotent write underneath.** Any gap in the dedup layer (TTL eviction, a bug, a migration that clears the table) becomes an unguarded double-write with nothing left to catch it.
- **Using increment/decrement operations on values a duplicate could double-apply.** "Add $10 to balance" run twice is $20; there's no way to make an increment idempotent after the fact — you have to change the operation shape, not add a check around it.
- **No TTL policy on the dedup store, or one that's shorter than the provider's actual retry window.** Look up your specific provider's documented redelivery budget rather than guessing — expiring dedup records early silently reopens the door to double-processing on legitimate late retries.
- **Assuming order.** Applying every incoming event's fields directly ("set status to X") without checking it's newer than what's already stored, so a late-arriving stale duplicate or an out-of-order retry can regress state.
- **Dedup keyed per-consumer-instance instead of globally.** A dedup check backed by in-memory state on a single server silently stops working the moment you run more than one instance, or the instance restarts — this must live in shared, durable storage (a database or shared cache), not process memory.
- **Treating "not in my dedup table" as proof it's a first delivery.** It's proof you haven't recorded it *yet* — which is why the claim and the write need to be atomic, not "check, then trust."

## Terms used

- **At-least-once delivery** — a delivery guarantee where the sender retries until it gets confirmation, meaning the receiver may get the same event more than once but should never get zero.
- **At-most-once delivery** — the opposite guarantee: sent once, no retry, meaning the receiver might get zero deliveries but never a duplicate. Rarely chosen for webhooks because silent loss is worse than an occasional duplicate.
- **Event ID** — a unique identifier assigned by the provider to a specific event, stable across redeliveries of that same event; the correct key for dedup.
- **Idempotent operation** — an operation where applying it multiple times has the same effect as applying it once.
- **Idempotency key** — a value (typically the event ID) used to make a write idempotent, usually via a unique constraint or conditional insert.
- **Dedup store / seen-set** — durable, shared storage recording which event IDs have already been processed, checked before doing work.
- **Check-then-act race** — a bug pattern where checking a condition and acting on it are separate, non-atomic steps, allowing concurrent operations to both pass the check.
- **Append-only ledger** — a data model where state changes are recorded as new rows representing discrete events, rather than mutating a running value in place; naturally resistant to double-application bugs.
- **Out-of-order delivery** — when events arrive in a different sequence than they occurred, common under at-least-once delivery because retries and fresh deliveries race independently.

## Going deeper

- Read your specific webhook provider's documentation on delivery guarantees and retry windows (Stripe, GitHub, Shopify, and Twilio all publish this) — the exact retry budget and event ID field name vary and directly determine your dedup TTL and extraction logic.
- Look up "idempotency keys" as a concept beyond webhooks — the same pattern secures any retried write, including your own outbound API calls to third parties (this connects forward to Lesson 7, where you become the one making at-least-once promises).
- Research the "outbox pattern" if you want the claim-and-write transaction in this lesson to also reliably trigger further downstream side effects (like publishing to your own internal queue) without a separate consistency gap.

## Check yourself

<details><summary>Questions</summary>

1. Why do most serious webhook providers choose at-least-once delivery instead of at-most-once, given that at-least-once guarantees you'll eventually receive duplicates?
2. What's the difference between an event ID and a business ID (like an order ID), and why does deduping on the wrong one break things?
3. Why is "check if seen, then mark as seen" as two separate steps insufficient for correct dedup, even though it looks correct for a single request?
4. Why isn't a dedup table alone considered a complete solution — what does idempotent write design protect against that dedup alone doesn't?
5. Why can "increment balance by $10" never be made safe for duplicates just by adding a check, while "insert ledger row with event ID X" can be?

</summary>

<details><summary>Answers</summary>

1. Because the alternative failure mode — silently losing events on any transient network issue, server restart, or timeout — is worse for almost every downstream system than occasionally having to handle a duplicate. Providers can't distinguish "you didn't get it" from "you got it but I didn't hear back," so they default to retrying, which trades away exactly-once for never-lost.
2. The event ID identifies one specific event occurrence and stays the same only across redeliveries of that same event; the business ID identifies an object that can generate many different legitimate events over its lifetime. Deduping on the business ID would cause you to drop real, distinct events (like refund-after-charge) because they share a business ID.
3. Because the check and the mark aren't atomic — two concurrent copies of the same duplicate can both run the check before either has recorded the mark, so both pass and both get processed. Only making the claim itself atomic (e.g., a unique-constraint insert) closes the gap.
4. A dedup table is durable-storage bookkeeping that can be evicted, buggy, or bypassed (e.g., a TTL that expires before the provider's actual retry window ends, or a schema migration that clears it), and it can't catch semantically duplicate events that arrive under different event IDs. An idempotent write is enforced at the point of consequence, so even if the dedup layer fails, the write itself can't double-apply.
5. Because "increment by $10" is a relative operation — its effect literally depends on how many times it runs, so no amount of "have I seen this before" checking after the fact changes that running it twice equals +$20. "Insert row with ID X" is an absolute, keyed operation — a unique constraint makes the second attempt a guaranteed no-op regardless of timing, because the operation's shape itself doesn't stack.

</details>
</details>

## TL;DR

- At-least-once delivery is a deliberate provider choice: losing events is worse than duplicating them, so expect duplicates as normal, not exceptional.
- Dedupe on the event ID (stable across redeliveries), never on a business ID (which legitimately repeats across distinct events).
- "Check if seen, then mark seen" as two steps races under concurrent duplicates — use an atomic claim (unique constraint insert, `ON CONFLICT DO NOTHING`, or equivalent).
- A dedup store is an optimization; an idempotent downstream write is the real safety net — build both, don't rely on either alone.
- Never use increment/decrement-style writes for values a duplicate could double-apply; prefer keyed inserts or append-only ledger rows.
- At-least-once delivery is usually also not strictly ordered — guard state transitions with a timestamp/sequence check, not just an event-ID check.
- Dedup state must live in shared, durable storage, not per-instance memory — it has to survive restarts and work across multiple running instances.
- Set your dedup retention TTL to at least the provider's documented retry window, and log every duplicate you catch as evidence the system is working.
