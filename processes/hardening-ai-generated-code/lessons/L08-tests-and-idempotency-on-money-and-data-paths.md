# Tests and Idempotency on the Money and Data Paths

> Test where failure is expensive and make every write safe to retry — because webhooks retry and AI glue double-pays.

**Tier:** Advanced · **Lesson handle:** A dangerous-case test suite (duplicate webhook, partial failure, malformed input) plus an idempotency key on one write endpoint in the GEG incentives or profile-mutation flow.

---

## Intuition

Imagine you've just shipped an incentives integration: a webhook from your payments SaaS fires when a participant completes a survey, your AI-generated handler processes it and issues a $15 gift card via the incentives API, and then the record gets written to Supabase. It works perfectly in staging. You ship it on a Tuesday.

On Thursday, the payments SaaS retries a webhook that timed out. Your handler fires again. The participant's account now shows a $30 payout for a $15 survey. You don't know until a researcher notices the budget variance two weeks later — by which time hundreds of retries may have fired.

This is not a theoretical risk. Webhook retry is the default behavior of every SaaS integration platform in existence. Stripe retries up to 36 hours. Segment retries with exponential backoff. Zapier retries three times. The system the AI generated assumes the webhook arrives exactly once. The real world delivers it one-to-many times. **The gap between those two assumptions is where money goes wrong.**

The AI's testing instinct, if it has one, is to verify the happy path: "send a valid webhook, confirm the gift card was issued." That test will pass every time and never catch the duplicate-fire problem, the partial-failure problem (card issued but Supabase write failed — so the card gets issued again on retry), or the malformed-payload problem (a new field from the SaaS breaks your schema assumption and the handler throws silently). Risk-weighting your test effort means building tests that encode the expensive failures, not just the successful ones.

---

## What's actually happening

### AI ships either no tests or happy-path-only tests

When you ask an AI to generate a webhook handler, it will produce a working function. It will often produce a test alongside it that calls the function with a well-formed payload and asserts the expected output. What it almost never produces: a test for what happens when the same payload arrives twice. A test for what happens when the downstream call succeeds but the database write fails. A test for what happens when the payload is missing a required field, or when a field changed type because the SaaS vendor updated their schema.

This is not a flaw in the AI's code generation — it's a flaw in the AI's risk model. It knows what success looks like. It doesn't know which failure modes are expensive for your specific system. Only you know that issuing a duplicate gift card to a GEG participant has both a financial cost and a trust cost that a failed login attempt does not.

### Treat tests as executable specifications of correct behavior

The dangerous-case test suite is not a quality-assurance checkbox. It is a specification written in code. When you write `test('duplicate webhook: second delivery is a no-op')`, you are documenting a behavioral contract: the system must absorb duplicate deliveries without side effects. That contract lives in the repo, runs in CI, and will catch the next engineer's accidental regression.

Senior engineers write tests that describe what the system must never do, not only what it should do. "Should issue one gift card" is a positive spec. "Must not issue two gift cards for the same completion event" is the dangerous-case spec. The second one is what catches the real outage.

### Idempotency: the property that makes retries safe

A function or endpoint is idempotent when calling it multiple times with the same input produces the same outcome as calling it once. HTTP GET is idempotent by definition. HTTP POST to "create a payment" is not — unless you build it to be.

The mechanism is an idempotency key: a stable, unique identifier for this specific logical event. For a webhook from a payments SaaS, that identifier is usually a field the SaaS provides (`event_id`, `delivery_id`, `idempotency_key`). Your handler must:

1. Extract the key from the payload.
2. Check a deduplication store (a database table, Redis, or a Supabase row) for that key.
3. If the key already exists and the previous attempt succeeded, return 200 immediately without re-executing any side effects.
4. If the key does not exist, execute the handler, record the key on success.

This is the idempotency key pattern. It transforms a retry-dangerous endpoint into a retry-safe one. The external system can retry as aggressively as it wants; your system absorbs the duplicates silently.

### Upserts instead of inserts

A complementary pattern at the database layer is the upsert: `INSERT ... ON CONFLICT (key) DO UPDATE`. Where an insert would create a duplicate row, an upsert merges. This is particularly useful when you are syncing records from a SaaS source of truth into Supabase — the sync job may run multiple times, and each run must produce the same final state, not accumulate duplicate records. AI-generated sync jobs almost always use inserts. Your job is to flip them to upserts on any table where the natural key already uniquely identifies the record.

### The partial-failure problem

Idempotency keys only protect you if you record them at the right moment. If your handler does this:

1. Issue gift card via incentives API — success
2. Write participant record to Supabase — fails (timeout, constraint violation, network blip)
3. Return 500

The SaaS retries. The handler fires again. Step 1 runs again. The participant now has two gift cards. This is the partial-failure trap: the side effect that cannot be rolled back (the external API call) succeeded, but the side effect that records completion (the database write) failed.

The correct sequence is:
1. Check idempotency key — not present, proceed
2. Issue gift card — success
3. Write participant record AND idempotency key in a single database transaction
4. Return 200

If step 3 fails, the handler returns 500, the SaaS retries, and this time the gift card API may be called again — but now you need to check whether the gift card was already issued. Some payment APIs support their own idempotency key parameter exactly for this reason. You pass the same key on every attempt, and the API deduplicates on its side. When both sides are idempotent, partial failure becomes safe to retry.

### Non-idempotent retry in the incentives flow: the concrete risk

In the GEG context, the incentives flow is the highest-risk path: it involves real money going to real participants whose PII lives in the system. A non-idempotent retry means:

- A participant gets paid twice for one survey completion. Budget overrun.
- The audit log shows one completion but two payments. Reconciliation breaks.
- If the participant is a minor with a parent-managed account, the double-payment creates a support ticket and a compliance paper trail.
- If this happens at scale — say, the SaaS has an outage and retries 500 pending webhooks when it recovers — the overpayment could be significant before anyone notices.

The fix is not complicated. The risk of not fixing it is not theoretical. The AI generated the code without the fix because it assumed the happy path. You ship the fix because you know what the retry looks like in production.

---

## The workflow (copy this)

### Step 1: Risk-map the codebase

Before writing a single test, identify the paths where failure is expensive. In the GEG glue stack, these are:

- **Incentives/payment writes**: anything that issues money or modifies a payment record
- **Participant PII mutations**: updates to participant profiles, consent records, status flags
- **Survey completion records**: the canonical source of truth for whether a participant has done work
- **Sync jobs that feed downstream SaaS tools**: if the sync double-writes, downstream reports are corrupted

Mark these paths. They are where you spend your hardening test budget.

### Step 2: Audit the existing tests

For each high-risk path, ask: does the existing test suite cover these cases?

- [ ] Duplicate delivery (same event fired twice)
- [ ] Partial failure (first downstream call succeeds, second fails)
- [ ] Malformed input (required field missing, field changed type)
- [ ] Out-of-order delivery (completion arrives before registration)
- [ ] Boundary values (zero-dollar incentive, empty participant ID)

If the answer is "no" or "no tests at all," that is your backlog.

### Step 3: Write the dangerous-case test suite

For a webhook handler, the test suite should include at minimum:

```typescript
// Test: happy path (the AI already wrote this one — confirm it exists)
test('valid completion webhook issues one gift card and writes record', async () => { ... })

// Test: duplicate webhook is a no-op
test('duplicate completion webhook: second delivery issues no additional gift card', async () => {
  const payload = buildWebhookPayload({ eventId: 'evt_abc123' })
  await handleCompletionWebhook(payload)  // first delivery
  await handleCompletionWebhook(payload)  // duplicate delivery
  expect(giftCardIssueCalls).toHaveBeenCalledTimes(1)
  expect(participantPaymentRecords).toHaveLength(1)
})

// Test: partial failure — external call succeeds, DB write fails
test('DB failure after gift card issue: retry does not double-pay', async () => {
  simulateDbFailureOnFirstCall()
  const payload = buildWebhookPayload({ eventId: 'evt_xyz789' })
  await expect(handleCompletionWebhook(payload)).rejects.toThrow()
  // Retry
  clearDbFailureSimulation()
  await handleCompletionWebhook(payload)
  expect(giftCardIssueCalls).toHaveBeenCalledTimes(1)  // NOT 2
})

// Test: malformed input does not corrupt state
test('webhook with missing participantId returns 400 and writes nothing', async () => {
  const payload = buildWebhookPayload({ participantId: undefined })
  const result = await handleCompletionWebhook(payload)
  expect(result.status).toBe(400)
  expect(participantPaymentRecords).toHaveLength(0)
})
```

The exact assertion style depends on your framework. The shape of the tests — duplicate, partial failure, malformed input — is what matters.

### Step 4: Add the idempotency key to the write endpoint

In the handler implementation, add the deduplication check:

```typescript
async function handleCompletionWebhook(payload: WebhookPayload) {
  const eventId = payload.event_id  // the stable, SaaS-provided key

  if (!eventId) {
    return { status: 400, body: 'Missing event_id' }
  }

  // Check dedup store
  const existing = await db
    .from('webhook_deliveries')
    .select('id, status')
    .eq('event_id', eventId)
    .single()

  if (existing?.status === 'success') {
    // Already processed — idempotent return
    return { status: 200, body: 'Already processed' }
  }

  // Issue gift card (use the event_id as the idempotency key with the payments API too)
  await incentivesApi.issueGiftCard({
    participantId: payload.participant_id,
    amount: payload.amount,
    idempotencyKey: eventId,  // idempotent at the API layer too
  })

  // Write completion record AND dedup key in one transaction
  await db.rpc('record_completion_and_dedup', {
    event_id: eventId,
    participant_id: payload.participant_id,
    amount: payload.amount,
  })

  return { status: 200, body: 'OK' }
}
```

The `webhook_deliveries` table is your deduplication store. The `record_completion_and_dedup` stored procedure writes both rows atomically — so you never have one without the other.

### Step 5: Verify the tests pass against the hardened implementation

Run the dangerous-case suite. The happy path should still pass. The duplicate-delivery test should now pass. The partial-failure test requires the stored procedure approach to pass — that is the point. If it doesn't, the implementation is not yet safe.

---

## Produce the artifact

A two-part deliverable:

**Part A — Dangerous-case test suite**: For one high-risk path in the GEG glue stack (incentives webhook handler or participant profile mutation endpoint), write a test file that covers: (1) the happy path, (2) duplicate delivery is a no-op, (3) partial failure does not double-mutate, (4) malformed input returns an error and writes nothing. Use real test syntax for your stack (Vitest, Jest, pytest — pick one).

**Part B — Idempotency key on one write endpoint**: Add idempotency key handling to the same handler. Show: (1) extraction of the key from the payload, (2) the deduplication check against a store, (3) the early return if already processed, (4) the atomic write of the record and the dedup key. If the payments API supports its own idempotency key parameter, pass the same key there too.

Together, these two artifacts demonstrate that you understand where the expensive failures live and that you've made the system structurally incapable of producing them on retry.

---

## Pitfalls

**Choosing the wrong idempotency key.** The key must be stable across retries and unique per logical event. A timestamp is not a valid key — the retry arrives at a different time. The SaaS-provided event ID is the right key. If the SaaS doesn't provide one, use a hash of the immutable fields that define the event (participant ID + survey ID + completion timestamp).

**Checking the dedup key but not recording it atomically.** If you check the key, execute the handler, and then write the key as a separate step, you have a race condition: two concurrent deliveries both pass the check, both execute, both write the key. Use a database unique constraint on the event ID column so the second write fails at the DB level. The combination of application-level check and DB-level constraint is belt-and-suspenders.

**Testing against mocks that don't reflect real SaaS retry behavior.** Your mock webhook caller should fire the same payload twice in the duplicate-delivery test. If your mock is too simple to support that, the test is testing the mock, not the handler.

**Idempotency keys with a TTL that's too short.** Some dedup stores expire keys after 24 hours to keep the table small. If the SaaS retries after a week (rare but possible), the key is gone and the handler re-executes. For financial records, keep dedup keys permanently or for at least 90 days.

**Writing idempotency keys for read endpoints.** Idempotency is a write concern. GET requests are already idempotent by definition. Don't add overhead to reads; spend the complexity budget on the mutation paths.

**Confusing idempotency with exactly-once delivery.** Idempotency makes your handler safe under at-least-once delivery. It does not give you exactly-once delivery — that's a stronger (and generally impossible) guarantee in distributed systems. You're not aiming for exactly-once; you're aiming for at-most-one-effect.

---

## Terms used

**Idempotency** — The property of an operation where applying it multiple times produces the same result as applying it once. A safe-to-retry endpoint is idempotent.

**Idempotency key** — A stable, unique identifier for a logical event, passed by the caller and used by the handler to detect duplicate deliveries. Often provided by the SaaS vendor as `event_id` or `idempotency_key`.

**Deduplication store** — The persistence layer (database table, Redis key) where the handler records successfully processed idempotency keys, so future duplicates can be detected and short-circuited.

**Webhook retry** — The behavior of a SaaS platform to re-deliver an event when the original delivery did not receive a 2xx response within a timeout window. This is the normal behavior of all major SaaS integration platforms.

**Partial failure** — A scenario where some steps in a multi-step transaction succeed and others fail, leaving the system in an inconsistent intermediate state. Dangerous when the failed step is the one that records what the successful step did.

**Upsert** — A database operation that inserts a row if it does not exist, or updates it if it does, based on a conflict on a unique key. `INSERT ... ON CONFLICT DO UPDATE` in SQL. The safe alternative to plain insert in sync jobs that may run multiple times.

**Dangerous-case test** — A test that encodes a scenario where failure would be expensive: a duplicate event, a partial failure, a malformed payload. Contrasted with a happy-path test, which only verifies the expected success scenario.

**Happy-path test** — A test that verifies the system behaves correctly when all inputs are valid and all downstream dependencies succeed. Necessary but insufficient for high-risk paths.

**At-least-once delivery** — A delivery guarantee common in SaaS event systems: the platform guarantees the event will be delivered at least once, but may deliver it more than once. Your handler must be idempotent to be safe under this guarantee.

**Atomic transaction** — A set of database operations that either all succeed or all fail together, with no intermediate state visible to other processes. Essential for writing the completion record and the idempotency key in a single operation.

---

## Going deeper

**The idempotency key standard** — Stripe's API documentation on idempotency keys is the clearest public reference for how to implement this pattern correctly, including what to do when the key exists but the previous attempt failed mid-way. Read it even if you're not using Stripe; the principles transfer to any payments integration.

**Database unique constraints as the last line of defense** — Application-level dedup checks are subject to race conditions under concurrent load. A unique constraint on the `webhook_deliveries.event_id` column means the database will reject the second insert at the engine level, no matter how concurrent the application is. This is not an optimization — it is required for correctness.

**The outbox pattern** — For the partial-failure problem specifically, the outbox pattern is a deeper solution: instead of calling the external API directly, your handler writes an "intent" record to a local outbox table in the same transaction as the business record. A separate process reads the outbox and makes the external call. This decouples the database commit (durable) from the external call (not durable). Worth understanding for any integration where the external call cannot be made idempotent.

**Property-based testing for boundary cases** — Tools like fast-check (TypeScript) or Hypothesis (Python) generate random inputs and find edge cases you wouldn't think to write manually. For schema validation tests in particular, they are effective at finding the malformed-input cases that manual tests miss.

**PanelOps approval gate and idempotency** — In the PanelOps model, participant-facing writes that require human approval before execution are themselves idempotent by design: the approval request is keyed on the action being proposed, and a duplicate approval request returns the existing pending action rather than creating a new one. This means the approval gate does not add a new source of duplicate-execution risk — it absorbs the retry safely, just like the webhook handler.
