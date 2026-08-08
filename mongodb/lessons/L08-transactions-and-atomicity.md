# Atomicity and Multi-Document Transactions
> **Free atomicity, expensive atomicity**: MongoDB gives you document-level atomicity at no cost — reach for multi-document transactions only when the problem truly demands them, then redesign to avoid needing them.

**Tier:** Advanced  ·  **Lesson handle:** Identify an operation that genuinely spans documents/collections, implement it as a multi-document transaction with proper commit/abort, then redesign at least one case to use single-document atomicity instead — and explain why the redesign is usually better.

---

## Intuition

Picture a physical ledger book at an old-fashioned bank. The teller writes a single entry — "Customer 42 deposited $500" — in one stroke of the pen. That entry is either fully there or not there at all; the pen never gets stuck halfway through. That is single-document atomicity, and MongoDB gives it to you for free, always, on every write to a single document.

Now picture a wire transfer: the teller must cross out $500 in one account register, flip to another register, and add $500 there. Two books, two entries. If the branch catches fire between the first write and the second, one book shows the money gone and the other shows it never arrived. To prevent that, the bank assigns a supervisor to watch both steps together, log the intent in advance, confirm both succeed, and only then stamp it official. That supervisor's process is a multi-document transaction.

MongoDB's design philosophy is: **keep your data together so you almost never need the supervisor**. A bank account balance, recent transaction history, and overdraft status can live in a single document. A single `$inc` on that document is always atomic. The transaction mechanism exists for the genuine edge cases — the rare times two truly separate entities must change in lockstep — but reaching for it as a default is a smell that your schema is fighting the database.

This lesson is about developing that judgment: when does your problem genuinely need the supervisor, and when can a clever schema put everything under one pen stroke?

---

## What's Actually Happening

### Single-Document Atomicity: The Default Contract

Every write that touches exactly one document in MongoDB is atomic by the database's fundamental storage design. This is not a feature you turn on; it is a property of how the storage engine (WiredTiger) applies changes. When you run:

```js
db.accounts.updateOne(
  { _id: "acc_42" },
  { $inc: { balance: 500 }, $push: { txHistory: { type: "deposit", amount: 500, ts: new Date() } } }
)
```

Both the `balance` increment and the `txHistory` push either both happen or neither happens. A reader will never see a document in a half-updated state. No session, no transaction, no extra code required.

This is powerful precisely because MongoDB documents can be rich, nested objects. The "row" in a relational system only holds flat scalars, so related data gets split into multiple rows and multiple tables — which is why relational databases need transactions for almost everything. A MongoDB document can hold the entire logical entity, so the free atomic unit is much larger.

### Multi-Document ACID Transactions

When you genuinely need to change more than one document atomically — potentially across multiple collections or even multiple sharded clusters — MongoDB provides multi-document transactions with full ACID guarantees:

- **Atomicity**: all changes commit or all are rolled back together.
- **Consistency**: committed data satisfies all constraints defined by your application (MongoDB has no declarative FK constraints, so consistency is application-enforced).
- **Isolation**: the transaction operates on a consistent snapshot of the data; other concurrent operations neither see uncommitted changes nor can corrupt the transaction's view.
- **Durability**: once committed with an appropriate write concern, changes survive crashes.

The implementation uses **snapshot isolation with multi-version concurrency control (MVCC)**. When a session starts a transaction, it pins a read timestamp — a point-in-time snapshot of the data. All reads within the transaction see data as it existed at that timestamp. When the transaction commits, WiredTiger checks whether any documents it touched were modified by a concurrent committed transaction since the snapshot was taken. If so, the transaction aborts with a write conflict error, and the application must retry from scratch.

### Sessions

Transactions live inside **sessions**. A session is a stateful client handle that carries causal consistency context and, when a transaction is active, the transaction's read snapshot and write set. You start a session on the client, call `startTransaction()` on it, do your work using that session, then call `commitTransaction()` or `abortTransaction()`.

The session handle must be threaded explicitly through every operation that belongs to the transaction. An operation run without the session is not part of the transaction and commits immediately, which is a common and painful bug.

### The Real Cost of Transactions

Multi-document transactions are not free. The costs are real and compounding:

**Latency**: the client makes at least three round trips that single-document writes avoid — start, work, commit — plus the coordination work inside the server.

**Lock contention**: while a transaction is open, it holds document-level locks on everything it has written. Concurrent writers to the same documents must wait. Long-running transactions become traffic jams.

**Abort overhead**: when a transaction conflicts and aborts, all the work is thrown away and must be redone. In high-contention workloads, retry loops can spin repeatedly.

**Oplog amplification**: on replica sets, all changes in the transaction are written to the oplog as a single large entry at commit time. Very large transactions can produce oplog entries that exceed the maximum BSON document size, causing the transaction to fail entirely.

**No crossing certain boundaries**: transactions have limits on how many documents they can touch and how long they can run before the server forcibly aborts them. Check the current documentation for specific limits — they have evolved across versions.

The mental model to carry forward: use a transaction when the correctness cost of not using one (a ghost debit, a stranded reservation, a double-count) exceeds the performance cost of using one. Then, after the transaction works, ask whether a schema redesign eliminates the need.

---

## The Workflow (Copy This)

### Part A: Identify a Genuinely Multi-Document Problem

**Scenario**: an e-commerce platform processes an order. When an order is placed, two things must happen atomically:

1. Decrement the `stock` field on the `inventory` collection for each product ordered.
2. Insert a new document into the `orders` collection recording the sale.

If the inventory decrement succeeds but the order insert fails (or vice versa), the data is corrupt. This is a genuine cross-collection atomic requirement.

Set up the collections:

```js
// In mongosh
use ecommerce

db.inventory.insertMany([
  { _id: "sku_001", name: "Mechanical Keyboard", stock: 10, reserved: 0 },
  { _id: "sku_002", name: "USB-C Hub", stock: 5, reserved: 0 },
])
```

### Part B: Implement the Transaction

```js
// Start a session
const session = db.getMongo().startSession()

// Define the operation — wrap it so you can retry on transient errors
function placeOrder(session, customerId, items) {
  session.startTransaction({
    readConcern:  { level: "snapshot" },
    writeConcern: { w: "majority" }
  })

  try {
    // Step 1: Decrement stock for each item, fail if insufficient
    for (const item of items) {
      const result = db.inventory.updateOne(
        { _id: item.sku, stock: { $gte: item.qty } },  // guard: don't go negative
        { $inc: { stock: -item.qty } },
        { session }
      )

      if (result.matchedCount === 0) {
        // Stock insufficient — abort explicitly
        session.abortTransaction()
        throw new Error(`Insufficient stock for ${item.sku}`)
      }
    }

    // Step 2: Insert the order record
    const total = items.reduce((sum, i) => sum + i.price * i.qty, 0)
    db.orders.insertOne(
      {
        customerId,
        items,
        total,
        status: "confirmed",
        placedAt: new Date(),
      },
      { session }
    )

    // Step 3: Commit
    session.commitTransaction()
    print("Order placed successfully")

  } catch (err) {
    // If we haven't already aborted, abort now
    if (session.getTransaction && session.getTransaction().state !== "ABORTED") {
      session.abortTransaction()
    }
    throw err
  }
}

// Retry wrapper for transient errors (write conflicts, network blips)
function placeOrderWithRetry(customerId, items) {
  const session = db.getMongo().startSession()
  let attempts = 0

  while (attempts < 3) {
    try {
      placeOrder(session, customerId, items)
      session.endSession()
      return
    } catch (err) {
      // TransientTransactionError = safe to retry the whole transaction
      if (
        err.errorLabels &&
        err.errorLabels.includes("TransientTransactionError") &&
        attempts < 2
      ) {
        attempts++
        print(`Retrying transaction, attempt ${attempts + 1}`)
        continue
      }
      session.endSession()
      throw err
    }
  }
}

// Run it
placeOrderWithRetry("customer_99", [
  { sku: "sku_001", qty: 2, price: 149.99 },
  { sku: "sku_002", qty: 1, price: 39.99 },
])

// Verify
db.inventory.find()
db.orders.find()
```

### Part C: Observe the Abort Path

Force an abort by ordering more than is in stock:

```js
placeOrderWithRetry("customer_99", [
  { sku: "sku_001", qty: 999, price: 149.99 },  // way more than stock of 8 remaining
])
// Should throw: Insufficient stock for sku_001

// Verify inventory was NOT changed
db.inventory.findOne({ _id: "sku_001" })  // stock should still be 8
```

### Part D: Redesign to Use Single-Document Atomicity

Now ask the key question: **does this problem actually require two documents?**

Consider an alternative schema where the order is embedded inside the inventory change is tracked differently. But the real insight is subtler: for many e-commerce systems, the critical atomic operation is **reserving stock**, not the order record itself. An order can be written first (as "pending"), and stock reserved as part of the same order document:

**Redesigned schema — everything moves together:**

```js
// Instead of two separate collections with a transaction,
// model the reservation as part of the order document,
// and use a single-document atomic operation on inventory
// only after the order is already durably written.

// Step 1: Insert the order as "pending" — single write, no transaction needed
const orderId = new ObjectId()
db.orders.insertOne({
  _id: orderId,
  customerId: "customer_99",
  items: [
    { sku: "sku_001", qty: 2, price: 149.99 },
    { sku: "sku_002", qty: 1, price: 39.99 },
  ],
  total: 339.97,
  status: "pending",
  placedAt: new Date(),
})

// Step 2: Atomically decrement stock and record the reservation in inventory
// This is a single-document write — always atomic, no transaction needed
const result = db.inventory.updateOne(
  { _id: "sku_001", stock: { $gte: 2 } },
  {
    $inc: { stock: -2 },
    $push: { reservations: { orderId, qty: 2, ts: new Date() } }
  }
)

if (result.matchedCount === 0) {
  // Mark order as failed — again a single-document write
  db.orders.updateOne({ _id: orderId }, { $set: { status: "failed", reason: "out_of_stock" } })
} else {
  // Confirm the order
  db.orders.updateOne({ _id: orderId }, { $set: { status: "confirmed" } })
}
```

```mermaid
stateDiagram-v2
    [*] --> pending: order inserted
    pending --> confirmed: stock reservation succeeds
    pending --> failed: insufficient stock
    confirmed --> [*]
    failed --> [*]
```
*The single-document redesign trades a two-phase transaction for an explicit, recoverable order status.*

**Why is this usually better?**

The redesign decomposes the two-phase atomicity need into a sequence of individually atomic single-document writes connected by the `orderId`. At worst, a crash leaves an order in "pending" state — a status a background reconciliation job can inspect and resolve. No locks held across two collections. No retry loop for write conflicts. No transaction overhead on every order.

This is the pattern real high-throughput e-commerce systems use at scale: **outbox pattern**, **saga pattern**, **status machines**. The transaction is replaced by durable intermediate state and idempotent reconciliation. The design accepts that the system may be transiently inconsistent but will converge to correctness.

### Part E: When the Redesign Does NOT Work

To build honest judgment, name a case where embedding genuinely cannot solve the problem:

**Double-entry accounting across accounts owned by different entities.** A wire transfer deducts from Alice's account and credits Bob's account. Neither account belongs to the same logical entity. Embedding is not possible — you cannot put Alice's balance inside Bob's document or vice versa. The atomicity requirement is genuine and unavoidable. A transaction is the right tool. The cost is worth paying.

The test: if you can describe a valid intermediate state (e.g., "order is pending, stock debit will be confirmed momentarily") that your application can handle gracefully, you probably don't need a transaction. If no valid intermediate state exists (money is neither in Alice's account nor Bob's account), you need a transaction.

---

## Produce the Artifact

Implement the following and observe each result:

**Artifact checklist:**

1. Insert two collections that have a genuine cross-document atomic need (use the inventory/orders scenario or invent your own — a seat reservation system works well).

2. Write a transaction that:
   - Opens a session with explicit `readConcern: { level: "snapshot" }` and `writeConcern: { w: "majority" }`
   - Performs at least two writes across two collections or documents
   - Has an explicit abort path when a business invariant fails (e.g., stock = 0)
   - Has a retry wrapper that handles `TransientTransactionError`

3. Trigger the abort path deliberately and verify that neither write persisted.

4. Write a redesigned version that handles at least one of the two atomic steps as a plain single-document write instead, and add a comment block explaining what intermediate state is now possible and why that is acceptable.

5. Write two sentences: when would you reach for a transaction here, and when would you use the redesign?

**Skeleton to fill in:**

```js
// ── ARTIFACT: L08 Atomicity ──────────────────────────────────────────────

// 1. SETUP
use <your_db>
db.<collectionA>.insertMany([/* ... */])
db.<collectionB>.insertMany([/* ... */])

// 2. TRANSACTION IMPLEMENTATION
function atomicOperation(session, /* params */) {
  session.startTransaction({
    readConcern:  { level: "snapshot" },
    writeConcern: { w: "majority" },
  })
  try {
    // Write A
    const r1 = db.<collectionA>.updateOne(/* filter */, /* update */, { session })
    if (r1.matchedCount === 0) { session.abortTransaction(); throw new Error("...") }

    // Write B
    db.<collectionB>.insertOne(/* doc */, { session })

    session.commitTransaction()
  } catch (err) {
    session.abortTransaction()
    throw err
  }
}

// 3. RETRY WRAPPER
function withRetry(fn, maxAttempts = 3) {
  const session = db.getMongo().startSession()
  for (let i = 0; i < maxAttempts; i++) {
    try {
      fn(session)
      session.endSession()
      return
    } catch (err) {
      if (err.errorLabels?.includes("TransientTransactionError") && i < maxAttempts - 1) continue
      session.endSession()
      throw err
    }
  }
}

// 4. ABORT PATH TEST
// Call with parameters that trigger the abort branch.
// Then verify: db.<collectionA>.find() and db.<collectionB>.find() show no change.

// 5. SINGLE-DOCUMENT REDESIGN
// Rewrite ONE of the two steps as a plain updateOne/insertOne without a session.
// Comment: "The intermediate state is ____. This is acceptable because ____."
```

---

## Pitfalls

### Forgetting to pass `{ session }` to every operation

The most common transaction bug. If you omit `{ session }` from any read or write inside the try block, that operation executes outside the transaction and commits immediately. If the transaction later aborts, that orphaned write is not rolled back. The fix: write a helper or middleware layer that always attaches the session, or use an ORM/driver-level transaction API that threads the session for you.

### Not retrying `TransientTransactionError`

The driver labels certain errors as `TransientTransactionError` — write conflicts, network blips, primary elections — meaning the entire transaction is safe to retry from scratch. If you do not retry, you silently drop valid operations that would have succeeded on a second attempt. The fix: always wrap transactions in a retry loop that checks `err.errorLabels` before giving up.

### Retrying `UnknownTransactionCommitResult`

This is distinct from `TransientTransactionError`. It means the commit was sent to the server but the driver cannot confirm whether it succeeded. Retrying the commit (not the whole transaction) is safe — commits are idempotent once the transaction is open. Retrying the whole transaction from scratch risks double-applying the work. The fix: retry only `commitTransaction()`, not the full operation, when this label appears.

### Long-running transactions causing lock contention

A transaction that stays open for seconds (or minutes in a test environment) holds locks on every document it has written. Other writers pile up waiting. In production this shows up as latency spikes across seemingly unrelated operations. The fix: keep transactions short — do all preparation outside the transaction (fetch data, validate, compute values), then open the transaction only for the actual writes, and commit immediately.

### Exceeding the transaction size limit

Very large transactions — touching many thousands of documents or accumulating a very large total write payload — can be aborted by the server because the resulting oplog entry would exceed limits. This is especially relevant for batch migrations wrapped in a single transaction. The fix: break large batch operations into smaller transactions, or abandon transactions entirely in favor of idempotent, resumable batch writes.

### Using transactions to work around bad schema design

If every write to your application needs a transaction because your entities are always spread across multiple documents, that is a schema design signal, not a transaction use case. The fix: revisit the schema. Ask what data is always read and written together; embed it. Reserve transactions for the genuinely un-embeddable.

### Assuming transactions work on standalone instances (older versions)

Multi-document transactions require a replica set. A standalone `mongod` did not support them in earlier versions; some educational and local setups run standalone. The fix: use a replica set locally via `--replSet` in development, or use MongoDB Atlas free tier, which always runs replica sets.

---

## Terms Used

**Atomicity**
The property that a group of operations either all succeed together or all fail together, with no partial outcome visible to any observer.

**Single-document atomicity**
MongoDB's built-in guarantee that any write to a single document (however complex — nested fields, array pushes, multiple `$set` operators) is atomic. No transaction or session required.

**Multi-document transaction**
An explicit, application-initiated unit of work spanning multiple documents, collections, or databases that provides full ACID guarantees. Requires a session.

**Session**
A stateful client-side object that carries causal consistency context and, when active, the transaction's read snapshot and pending write set. Every operation in a transaction must be associated with the same session.

**Snapshot isolation**
The isolation model used by MongoDB transactions. When a transaction starts, it pins a read timestamp and sees data exactly as it was at that moment. Concurrent committed changes do not affect the transaction's view.

**MVCC (Multi-Version Concurrency Control)**
The underlying mechanism that implements snapshot isolation. WiredTiger keeps multiple versions of each document and serves each reader the version appropriate to its snapshot timestamp.

**Write conflict**
An abort condition that occurs when two concurrent transactions attempt to write the same document. MongoDB detects this at commit time and aborts one of the transactions with a `TransientTransactionError` label.

**TransientTransactionError**
An error label indicating that the entire transaction is safe to retry from scratch. Includes write conflicts and certain network/election errors.

**UnknownTransactionCommitResult**
An error label indicating the commit was sent but the driver cannot confirm receipt. The correct recovery is to retry the commit only, not restart the whole transaction.

**Outbox pattern / saga pattern**
Application-level patterns for achieving eventual consistency across services or documents without distributed transactions. Changes are written as durable intermediate state and reconciled asynchronously.

**Oplog**
The replica set's operation log. On transaction commit, all changes are written as a single oplog entry. Very large transactions can exceed document size limits on this entry.

**WiredTiger**
MongoDB's default storage engine, responsible for MVCC, document-level locking, compression, and the application of single-document atomic writes.

---

## Going Deeper

**Explore next:**

- **Causal consistency and read-your-own-writes across sessions**: once you understand how sessions carry transaction state, the next layer is how sessions provide causal consistency even outside transactions — ensuring a read after a write always sees that write, even on secondaries.

- **Retry logic in the official drivers**: each language driver (Node.js, Python, Java, Go) provides a `withTransaction()` helper that handles `TransientTransactionError` and `UnknownTransactionCommitResult` retries automatically. Prefer it over hand-rolling retry loops.

- **The saga pattern in depth**: for operations that span microservices (not just collections), distributed transactions are almost never the answer. Study sagas — compensating transactions, forward-recovery, and durable outbox tables — as the production-grade alternative.

- **Benchmark transactions vs. single-document writes**: run `mongosh` timing or a load generator against both patterns on your hardware. The performance gap makes the design choice viscerally concrete.

**Bridge to the next rung:**

The next lesson — **Sharding and Horizontal Scale** — raises the stakes on every design decision covered so far. Transactions across shards (distributed transactions) carry even higher costs than replica-set transactions, and a poorly chosen shard key can make cross-shard transactions unavoidable. The judgment you built here — "can a schema redesign dissolve the need for coordination?" — applies in full force at sharding scale, where the cost of getting it wrong is measured in entire machine fleets waiting on each other.
