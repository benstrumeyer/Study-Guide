# Dual-Write and Dual-Read: Proving the New Path in the Shadow of the Old
> Before you let the new shape carry real traffic alone, make it carry fake traffic alongside the old one and catch it lying.

**Tier:** 7/10 - Dual-Write, Dual-Read | **Lesson handle:** `dual-write-dual-read`

## Intuition

You've expanded the schema (Tier 5). You've backfilled the old data into the new shape (Tier 6). Every existing row now has both `full_name` and the new `first_name` / `last_name` columns populated. You are, on paper, ready to flip reads over to the new columns and be done.

Stop. You have proven the new shape holds *yesterday's* data correctly. You have not proven it holds *today's* data correctly — because nothing is writing to it yet under real production conditions: concurrent requests, weird unicode names, half-finished transactions, retried requests, the client library someone forgot updates a stale cache. The backfill was a one-time, controlled, batch process. Production write traffic is none of those things.

Dual-write and dual-read is the phase where you stop trusting your migration in theory and start proving it in practice — with the old path still fully in charge, so a bug in the new path costs you nothing. You write to both shapes on every request. You read from the old shape (still the source of truth) but *also* read from the new shape in the shadows, compare the two, and log every disagreement. Only when the diffs go quiet do you trust the new path enough to let it answer for real.

This is the most emotionally uncomfortable rung in the ladder, because it means shipping code that appears to do nothing — extra writes nobody asked for, extra reads nobody uses, extra CPU and I/O spent proving a negative. Teams under deadline pressure skip it constantly. It is also the rung that catches the bugs that would otherwise surface as corrupted customer data three weeks after cutover, when nobody remembers this migration was even in flight.

## What's actually happening

Three overlapping techniques, often used together, sometimes staged separately:

**Dual-write.** Every write operation (create, update, delete) that touches the entity is modified to write to *both* the old shape and the new shape, in the same logical operation. The old shape remains authoritative — if the new-shape write fails, you either roll back the whole operation or you log-and-continue (a choice with real consequences, covered in Pitfalls). The application code, for this window, is deliberately doing double the write work.

**Shadow-read (or dual-read with compare).** On read paths, you keep serving the response from the old shape — nothing about what the user sees changes. But behind that response, you *also* read from the new shape, compare the two results field by field, and emit a metric or log line when they disagree. The user never sees the new-shape result. It's a shadow: present, measured, invisible.

**Reconciliation.** Dual-writes will drift. A write to the old shape can succeed while the paired write to the new shape fails (network blip, contention, a bug). A backfill job can miss rows created in a race with the backfill's own read (Tier 6 covered the checkpointing; this is the residual gap dual-write closes on the *going-forward* side, not the historical side). A periodic reconciliation job — same batch/idempotent shape as the backfill — walks recent rows, compares old vs. new, and repairs the new shape to match the old (never the other way, while old is still authoritative).

The point of running all three together for a real window of time — days, sometimes weeks, proportional to how much you distrust your own new-path code — is that dual-write alone tells you "did the write path work," and shadow-read alone tells you "does existing data agree," but only running both concurrently against live traffic tells you the thing you actually need to know: *does the new shape, kept live by the new write path, agree with the old shape under real production conditions, continuously, with no human curating the traffic.*

```mermaid
sequenceDiagram
    participant Client
    participant App as App (dual-write/read code)
    participant Old as Old shape (source of truth)
    participant New as New shape (shadow)
    participant Diff as Diff logger/metrics

    Client->>App: Write request
    App->>Old: write (authoritative)
    App->>New: write (shadow)
    Old-->>App: ack
    New-->>App: ack or error (logged, not surfaced)
    App-->>Client: response (based on Old)

    Client->>App: Read request
    App->>Old: read (authoritative)
    App->>New: read (shadow, async/non-blocking)
    Old-->>App: result A
    New-->>App: result B
    App->>Diff: compare A vs B, record mismatch if any
    App-->>Client: response (always A, never B)
```
**Caption: the user's response always comes from the old shape — the new shape is written and read only to be checked against it, never to be trusted yet.**

The reason this is a distinct rung from expand (Tier 5) and backfill (Tier 6), and not just "the rest of the migration," is that it's the only phase where you are running two live, independently-evolving copies of the truth and *actively measuring their divergence* rather than assuming convergence. Expand and backfill get you to a plausible starting position. Dual-write/dual-read is where you earn the right to believe it.

## The workflow (copy this)

1. **Confirm expand and backfill are done and stable.** New columns/tables exist, historical data is backfilled and reconciled once. Don't start dual-write on top of an in-flight backfill — you'll be diffing against a moving target.

2. **Instrument dual-write on every write path first, deployed alone.** Find every code path that creates, updates, or deletes the entity (this is often more paths than people expect — admin tools, batch jobs, event consumers, not just the main API). Add the write to the new shape alongside the existing write to the old shape. Deploy this by itself and watch write-side error rates before adding anything else.

3. **Decide and implement the failure policy for the shadow write.** If the new-shape write fails, does the whole operation fail (strict dual-write, keeps shapes provably in sync but couples your new code's reliability to your live write path) or does it log-and-continue (keeps the old path bulletproof but requires reconciliation to catch drift)? Write this down explicitly — don't let it be an accident of exception-handling style. Most teams choose log-and-continue plus reconciliation, because coupling a proven write path's success to unproven new code is exactly the risk you're trying to avoid at this stage.

4. **Add shadow-read with comparison, off the hot path.** Read from the new shape asynchronously (fire-and-forget, or on a sampled percentage of traffic if the entity is high-volume) and diff it against what was actually served from the old shape. Never let the shadow read add latency or fail the request — wrap it so its own errors can't touch the response.

5. **Emit a diff signal you can actually watch.** A counter of mismatches by field, a sampled log of the actual mismatched records, or both. You need this to be boring to check daily, not an archaeology exercise.

6. **Run it and watch, don't just deploy and forget.** Set an explicit bar for what "clean" means before you move on — e.g., zero mismatches over N days of full production traffic, or mismatches below some rate you've explicitly decided is acceptable-and-explained (timing-window mismatches on fast-changing rows are common and often fine; content mismatches are not).

7. **Run reconciliation on a schedule during the whole window.** Same idempotent, batched, checkpointed shape as the Tier 6 backfill job — because it *is* a backfill job, just a recurring one scoped to "rows touched since last run." Every mismatch it finds and fixes is also a data point: what's causing them?

8. **Investigate every non-trivial mismatch category before moving to cutover.** Don't wave off unmatched diffs as noise. Each category is either a bug in your dual-write code, a bug in your comparison logic, or — the one that surprises people — a bug in the *old* system you're about to make official by copying it forward. Any of the three needs a decision, not a shrug.

9. **Exit condition: the diff rate has been at your accepted bar for your whole agreed observation window, under real traffic, with reconciliation closing the small residual gap continuously.** That's your green light for Tier 8 (flagged cutover) — not before.

```mermaid
flowchart TD
    A[Write occurs] --> B[Write old shape]
    B --> C{Old write succeeded?}
    C -->|No| D[Fail whole operation]
    C -->|Yes| E[Write new shape]
    E --> F{New write succeeded?}
    F -->|Yes| G[Respond to client from Old]
    F -->|No, policy=strict| D
    F -->|No, policy=log-and-continue| H[Log failure, respond from Old]
    G --> I[Reconciliation job later confirms match]
    H --> I
    I --> J{Match?}
    J -->|Yes| K[No action]
    J -->|No| L[Repair new shape from old, record mismatch category]
```
**Caption: the client's outcome is decided entirely by the old shape — every branch involving the new shape only feeds logging, metrics, or repair, never the response.**

## Produce the artifact

Ship the dual-write/shadow-read/reconciliation code for the zero-downtime column rename you're carrying through this guide: `users.full_name` (old) being replaced by `users.first_name` + `users.last_name` (new, already expanded and backfilled per Tiers 5-6).

**Dual-write, wrapped around the existing write path:**

```python
def update_user_name(user_id: str, full_name: str) -> None:
    first_name, last_name = split_name(full_name)  # same logic the backfill used

    with db.transaction() as tx:
        tx.execute(
            "UPDATE users SET full_name = %s WHERE id = %s",
            (full_name, user_id),
        )
        try:
            tx.execute(
                "UPDATE users SET first_name = %s, last_name = %s WHERE id = %s",
                (first_name, last_name, user_id),
            )
        except Exception as e:
            # log-and-continue policy: new-shape write failure never
            # blocks the authoritative write. Reconciliation will repair it.
            metrics.increment("dualwrite.new_shape_failure", tags={"entity": "user"})
            log.warning("dual-write to first_name/last_name failed for %s: %s", user_id, e)
```

**Shadow-read, off the hot path of a normal read:**

```python
def get_user(user_id: str) -> User:
    row = db.query_one("SELECT full_name FROM users WHERE id = %s", (user_id,))
    result = User(id=user_id, full_name=row["full_name"])

    # shadow comparison — never affects `result`, never raises to the caller
    try:
        shadow_row = db.query_one(
            "SELECT first_name, last_name FROM users WHERE id = %s", (user_id,)
        )
        reconstructed = f"{shadow_row['first_name']} {shadow_row['last_name']}".strip()
        if reconstructed != row["full_name"]:
            metrics.increment("shadowread.mismatch", tags={"entity": "user"})
            log.info(
                "shadow mismatch user=%s old=%r new_reconstructed=%r",
                user_id, row["full_name"], reconstructed,
            )
    except Exception:
        metrics.increment("shadowread.compare_error", tags={"entity": "user"})
        # swallow — shadow-read must never break a real request

    return result
```

**Reconciliation job, run on a schedule against recently-touched rows:**

```python
def reconcile_recent_users(since: datetime, batch_size: int = 500) -> None:
    last_id = None
    while True:
        rows = db.query(
            """
            SELECT id, full_name, first_name, last_name
            FROM users
            WHERE updated_at >= %s AND id > COALESCE(%s, '')
            ORDER BY id
            LIMIT %s
            """,
            (since, last_id, batch_size),
        )
        if not rows:
            break

        for row in rows:
            expected_first, expected_last = split_name(row["full_name"])
            if (row["first_name"], row["last_name"]) != (expected_first, expected_last):
                db.execute(
                    "UPDATE users SET first_name = %s, last_name = %s WHERE id = %s",
                    (expected_first, expected_last, row["id"]),
                )
                metrics.increment("reconcile.repaired", tags={"entity": "user"})

        last_id = rows[-1]["id"]
        time.sleep(0.05)  # throttle, same discipline as the Tier 6 backfill
```

The three snippets are deliberately small and unglamorous — that's the point. The value isn't in clever code; it's in running this exact shape against real traffic long enough for `shadowread.mismatch` and `reconcile.repaired` to tell you the truth about your migration before you bet the user-facing response on it.

## Pitfalls

- **Letting the shadow read affect the response, even accidentally.** If a shadow-read exception isn't fully swallowed, or a shadow-read call isn't truly non-blocking, you've turned a safety mechanism into a new failure mode for real traffic. Test the failure path of your shadow read, not just its happy path.
- **Choosing strict dual-write (fail the whole operation if the new write fails) without meaning to.** This silently makes your unproven new code a dependency of your proven old code's uptime. It's sometimes the right call for entities where drift is unacceptable even briefly — but it should be a decision, not a default from wrapping both writes in one `try` block.
- **Diffing at the wrong granularity.** Comparing whole objects when only one field matters (or vice versa) either drowns you in noise from irrelevant fields or hides a real bug behind a passing aggregate check. Diff at the field level that actually maps to the migration.
- **Treating "no mismatches logged" as proof when the shadow-read code path is barely exercised.** If shadow-read is sampled at 1% of traffic, or gated behind a flag nobody enabled in the environment that matters, silence isn't validation — it's absence of measurement. Check your own instrumentation's coverage before trusting its quiet.
- **Skipping reconciliation because dual-write "should" keep things in sync.** Dual-write reduces drift; it does not eliminate it. Partial failures, retries that only retry one side, and bugs in the new-write code path all create drift that only a recurring reconciliation job catches and fixes.
- **Running this phase for a fixed calendar time instead of until a real bar is met.** "We'll dual-write for a week" is not a validation criterion — it's a calendar. Decide what "clean" means (Step 6 above) before you start the clock, or you'll cut over on vibes.
- **Forgetting a write path.** Admin panels, internal scripts, batch jobs, and event consumers that mutate the entity are exactly as capable of writing only the old shape as the main API is — and exactly as capable of quietly breaking your dual-write guarantee if missed.

> **Common misconception:** "Dual-write means the new shape is now correct, so I can read from it whenever I want." No — dual-write only means *new* writes, from this point forward, attempt to reach both shapes. It says nothing about correctness under failure, nothing about the historical data (that's the backfill's job), and nothing about whether your dual-write code itself has bugs. Shadow-read and reconciliation exist precisely because dual-write's promise and dual-write's reality are two different things until you've measured the gap.

## Terms used

- **Dual-write** — writing every change to both the old and new data shapes during the transition window, with the old shape remaining authoritative.
- **Shadow-read** — reading from the new shape in parallel with the authoritative read, purely to compare and measure, never to answer the actual request.
- **Diff / mismatch** — a detected disagreement between what the old shape says and what the new shape says for the same logical data.
- **Reconciliation** — a recurring, idempotent job that finds and repairs drift between the two shapes, keeping the new shape converging toward the old while old is still source of truth.
- **Source of truth** — whichever shape's data is actually used to answer real requests and is trusted if the two disagree; during this phase, always the old shape.
- **Log-and-continue** — a failure policy where a failed shadow/new-shape write is recorded but does not block or roll back the authoritative operation.
- **Drift** — the accumulated set of small disagreements between old and new shapes caused by partial failures, races, or bugs, rather than a single catastrophic divergence.

## Going deeper

- Look at how your database or ORM exposes transactional guarantees across two tables/columns in the same transaction versus two entirely different data stores — dual-write across a single database is a very different reliability problem than dual-write across, say, Postgres and a search index or cache. The workflow above assumes same-database dual-write, which is the easy case; cross-store dual-write needs its own consistency strategy (often an outbox pattern) that this rung only gestures at.
- Read about the "outbox pattern" if your dual-write target is a different system than your primary database (e.g., dual-writing to a new service, not just new columns) — it turns "write to two places and hope" into "write to one place transactionally, then reliably propagate," which sidesteps a lot of what this lesson's log-and-continue policy has to work around.
- Practice writing a diff function that reports *which* fields mismatched, not just *that* a mismatch occurred — the difference matters enormously when you're triaging real production diffs at 2am and need to know if it's a formatting bug or a real data problem.

## Check yourself

<details><summary>Answers</summary>

1. **Why is shadow-read valuable even after dual-write has been running cleanly for a while?** Because dual-write only proves new writes are attempted on both shapes going forward — it says nothing about whether older backfilled data, or data affected by races/partial failures, actually matches. Shadow-read continuously checks the *readable result*, catching drift dual-write's write-time success/failure logging can't see.

2. **You choose log-and-continue for a failed new-shape write. What mechanism is now doing the work of eventually making the new shape correct?** The reconciliation job — it's the only thing that will find and repair that specific gap, since log-and-continue by design lets the operation succeed without the new shape being updated.

3. **A shadow-read comparison throws an exception on some requests. What's the correct behavior, and why?** Swallow the exception entirely and never let it affect the real response — the shadow-read exists to measure the new path safely, and any leakage into the response path defeats the entire safety purpose of running it in shadow in the first place.

4. **Your reconciliation job and your backfill job (Tier 6) look almost identical in code shape. What's actually different about what they're doing?** The backfill runs once over historical data that predates the new write path; reconciliation runs repeatedly over recently-touched rows to catch ongoing drift introduced by dual-write's imperfections (partial failures, races) after the write path has gone live.

5. **What's the exit criterion for this phase, and why isn't "we dual-wrote for two weeks" sufficient on its own?** The exit criterion is diff/mismatch rate at or below an explicitly agreed bar, sustained over a real observation window under full production traffic, with reconciliation actively closing residual gaps. A fixed time period alone says nothing about whether the new path is actually correct — it only says time passed; you need the *measurement* to have stayed clean, not just the clock.

</details>

## TL;DR

- Dual-write: every write goes to both old (authoritative) and new (shadow) shapes; decide explicitly whether new-shape failure blocks the operation (strict) or just gets logged (log-and-continue + reconciliation).
- Shadow-read: read from the new shape in parallel with the real read, compare, log mismatches — but never let it affect the response or add latency/failure risk to the request.
- Reconciliation: a recurring, idempotent, batched job (same shape as the Tier 6 backfill) that finds and repairs drift between old and new shapes on an ongoing basis.
- The user always gets the answer from the old shape during this entire phase — the new shape is being proven, not yet trusted.
- Diff at the field level that maps to your actual migration; whole-object diffs hide or manufacture noise.
- Don't forget non-obvious write paths: admin tools, batch jobs, event consumers — anything that mutates the entity needs the dual-write too.
- Investigate every non-trivial mismatch category — it's a bug in your new code, a bug in your comparison, or a bug in the old system you're about to make official.
- Set an explicit, measured exit bar (mismatch rate over an observation window) before you start the clock — calendar time alone isn't validation.
- This phase's entire payoff is catching correctness bugs while they're still free to fix, before Tier 8's cutover makes the new shape's correctness everyone's problem.
