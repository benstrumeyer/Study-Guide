# Documents, Collections, and Talking to the Database
> **The document model**: data lives as self-describing documents in collections, not as rows in rigid tables.

**Tier:** Beginner  ·  **Lesson handle:** Spin up a local MongoDB (or free Atlas tier), connect with mongosh, create a database and a collection, and insert a handful of documents by hand — then explain in your own words why each got an `_id` and what type it is.

---

## Intuition

Imagine you are running a used bookshop. Every book that comes through the door is a bit different. One might have a handwritten dedication on the inside cover. Another might be a box set of three volumes shrink-wrapped together. A third might be a signed limited edition with provenance notes. If you were keeping records in a spreadsheet, you would agonize over the column headers: do you add a "dedication" column that is blank for 98% of books? Do you add a "volume_count" column that is always 1 except for box sets? Every time something unusual shows up you have to either distort the record to fit existing columns or go add a new column — which means every existing row now has a gap in it.

MongoDB throws out the spreadsheet entirely. Instead of rows in a table, you keep **documents** — one per book, each shaped however that specific book demands.

```
// A simple paperback
{
  "_id": ObjectId("..."),
  "title": "The Name of the Wind",
  "author": "Patrick Rothfuss",
  "price": 12.99,
  "condition": "good"
}

// A signed limited edition — extra fields, no problem
{
  "_id": ObjectId("..."),
  "title": "Dune",
  "author": "Frank Herbert",
  "price": 350.00,
  "condition": "fine",
  "signed": true,
  "edition": "first",
  "provenance": "purchased from author estate, 1998"
}

// A box set — a nested array, no problem
{
  "_id": ObjectId("..."),
  "title": "The Lord of the Rings",
  "author": "J.R.R. Tolkien",
  "price": 45.00,
  "condition": "good",
  "volumes": ["The Fellowship of the Ring", "The Two Towers", "The Return of the King"]
}
```

All three live together in one **collection** called `books`. MongoDB does not complain that "signed" is missing from the paperback or that "volumes" only appears on one record. Each document is self-describing: the field names travel with the data.

This is the single biggest mental shift coming from a relational database. In SQL you design a table first, then you pour data into its shape. In MongoDB, the data describes its own shape, and you decide how to organize it after you understand your access patterns. That reversal is not chaos — it is a deliberate trade-off that makes some workloads dramatically simpler and some other workloads harder (you will explore that trade-off in depth in L04).

For now, internalize the bookshelf image: a **collection** is the shelf, a **document** is a single book on that shelf, and MongoDB is the room that holds many shelves.

---

## What's actually happening

### BSON: JSON with superpowers

When you type a document in the MongoDB shell, you write something that looks like JSON. But what MongoDB actually stores on disk is **BSON** — Binary JSON. BSON extends JSON in two important directions:

1. **Richer types.** JSON only knows strings, numbers, booleans, arrays, objects, and null. BSON adds types that real applications need: `Date`, `ObjectId`, `Int32`, `Int64`, `Decimal128`, `Binary`, `Regex`, and more. This matters because a JSON number could be a 32-bit integer, a 64-bit integer, or a 64-bit float — BSON tracks the distinction so you do not lose precision.

2. **Length-prefixed encoding.** BSON stores the byte-length of each field and each document at the front. This lets MongoDB skip over large documents or large nested objects without parsing every byte — an important performance property.

From your perspective as a developer, you rarely interact with BSON directly. The driver or the shell translates between BSON on the wire and native language objects (Python dicts, JavaScript objects, Java POJOs, etc.) for you. What you do interact with are the **extended JSON** representations of BSON-specific types — for example, `ObjectId("507f1f77bcf86cd799439011")` is how `mongosh` prints an ObjectId.

### Documents and fields

A BSON document is an **ordered** set of key-value pairs. Keys are strings (with a few naming rules: they cannot start with `$`, cannot contain `.`, and `_id` is reserved). Values can be any BSON type, including nested documents and arrays.

Nesting is first-class. A value can itself be a full document:

```js
{
  "title": "Dune",
  "publisher": {
    "name": "Chilton Books",
    "city": "Philadelphia",
    "year": 1965
  }
}
```

Or an array of documents:

```js
{
  "title": "Dune",
  "reviews": [
    { "reviewer": "Alice", "stars": 5, "body": "A masterpiece." },
    { "reviewer": "Bob",   "stars": 4, "body": "Dense but rewarding." }
  ]
}
```

This ability to embed related data directly inside a document — instead of normalizing it into a separate table and joining at query time — is one of MongoDB's defining strengths. You will study exactly when to embed versus when to keep a reference in L04.

### The `_id` field and ObjectId

Every document in MongoDB must have an `_id` field, and it must be unique within its collection. If you do not provide one, MongoDB generates one for you automatically. The auto-generated value is an **ObjectId** — a 12-byte BSON type that encodes:

- A 4-byte Unix timestamp (seconds since the epoch)
- A 5-byte random value seeded per process
- A 3-byte incrementing counter, initialized to a random value

This design means ObjectIds are:

- **Globally unique** (the random seed makes collision essentially impossible across machines)
- **Roughly time-ordered** (because the timestamp occupies the most-significant bytes, ObjectIds sort approximately in insertion order)
- **Generatable client-side** (your application can create the ObjectId before inserting the document, which simplifies certain patterns)

You are not required to use ObjectId for `_id`. You can use any value you want — a string, an integer, a UUID — as long as it is unique within the collection. A common pattern is to use a natural business key: `{ "_id": "isbn:978-0-441-17271-9" }`. The trade-off is that you take on responsibility for ensuring uniqueness yourself.

To inspect the timestamp baked into an ObjectId in `mongosh`:

```js
const id = ObjectId("507f1f77bcf86cd799439011")
id.getTimestamp()   // ISODate("2012-10-15T21:26:47.000Z")
```

### Databases and collections

MongoDB organizes data in three tiers:

```
MongoDB server
└── database  (e.g., "bookshop")
    └── collection  (e.g., "books")
        └── document  (e.g., one book record)
```

A single MongoDB server can host many databases. Each database is an isolated namespace with its own collections and its own file allocation. A collection is analogous to a SQL table in shape but not in constraint: it imposes no schema on the documents it holds. Two documents in the same collection can have completely different fields.

Collections do not need to be explicitly created before you use them. The moment you insert a document into `db.books`, if `books` does not exist, MongoDB creates it. Same with databases: `use bookshop` does not create the database immediately; the database springs into existence when the first document is written.

This laziness is convenient during development and surprising to SQL veterans. It also means a typo in a collection name (`db.bokks.insertOne(...)`) silently creates a new empty collection and inserts there, leaving your intended collection untouched. Spelling matters — you will see this in the Pitfalls section.

### mongosh: the interactive shell

`mongosh` (MongoDB Shell) is the official interactive JavaScript REPL for MongoDB. It replaces the older `mongo` shell. You use it to explore data, run ad-hoc queries, administer the server, and prototype commands before putting them in application code.

`mongosh` speaks JavaScript. That means you can declare variables, write loops, call functions, and use modern JS syntax (`const`, arrow functions, template literals). The shell automatically makes the current database available as `db`, and collections are accessible as properties: `db.books` refers to the `books` collection.

Connection string format:

```
mongodb://localhost:27017          # local default
mongodb+srv://user:pass@cluster.mongodb.net/dbname   # Atlas
```

### The driver layer

In production, your application code does not use `mongosh`. It uses a **driver** — a language-specific library that speaks the MongoDB wire protocol. Official drivers exist for Node.js, Python, Java, Go, C#, Rust, and others. The driver handles connection pooling, retry logic, serialization of your language's native objects to BSON, and deserialization of responses back.

The operations you learn in `mongosh` map directly to driver method calls. `db.books.insertOne({...})` in the shell becomes `collection.insertOne({...})` in Node.js, `collection.insert_one({...})` in Python (PyMongo), `collection.InsertOne(ctx, doc)` in Go. The concepts and the BSON document shape are the same; only the syntax shifts.

For this lesson, you work exclusively in `mongosh`. The driver patterns will land in later lessons once you have the core model in your hands.

---

## The workflow (copy this)

Work through every step in order. Do not skip ahead.

### Step 1 — Get a running MongoDB instance

You need exactly one of these:

**Option A: Docker (fastest, no install)**
```bash
docker run -d --name mongo-learn -p 27017:27017 mongo
```
This pulls the official MongoDB image and starts it on the default port. Stop it later with `docker stop mongo-learn`.

**Option B: Local install**
Download MongoDB Community Server from the official MongoDB site. Follow the instructions for your OS. After installation, start the server with:
```bash
# macOS/Linux (if installed as a service)
brew services start mongodb-community   # macOS with Homebrew
sudo systemctl start mongod             # Linux with systemd

# Or start manually
mongod --dbpath /path/to/your/data/dir
```

**Option C: MongoDB Atlas free tier**
Create an account at mongodb.com/atlas, spin up a free shared cluster (no credit card required at the time of writing — verify current offer), and use the connection string it provides. You will connect with `mongosh "mongodb+srv://..."`.

### Step 2 — Launch mongosh and connect

```bash
mongosh                          # connects to localhost:27017 by default
# or
mongosh "mongodb+srv://user:pass@your-cluster.mongodb.net/"
```

You should see a prompt like:
```
Current Mongosh Log ID: ...
Connecting to: mongodb://127.0.0.1:27017/...
test>
```

The `test>` prompt means you are in the `test` database. That is fine; you will switch.

### Step 3 — Switch to your working database

```js
use bookshop
```

Output: `switched to db bookshop`

The database does not exist yet on disk. That is fine — it will be created when you write the first document.

### Step 4 — Insert your first document

```js
db.books.insertOne({
  title: "The Name of the Wind",
  author: "Patrick Rothfuss",
  genre: "fantasy",
  price: 12.99,
  inStock: true,
  publishedYear: 2007
})
```

MongoDB responds with something like:
```
{
  acknowledged: true,
  insertedId: ObjectId('6849a1f2c3d4e5f607080910')
}
```

Look at that `insertedId`. It is an ObjectId — auto-generated because you did not supply `_id`. The `acknowledged: true` means the server confirmed the write was received and stored (you will learn about write concern levels in L07; for now, the default is what you want).

### Step 5 — Confirm the document is there

```js
db.books.findOne()
```

Output:
```js
{
  _id: ObjectId('6849a1f2c3d4e5f607080910'),
  title: 'The Name of the Wind',
  author: 'Patrick Rothfuss',
  genre: 'fantasy',
  price: 12.99,
  inStock: true,
  publishedYear: 2007
}
```

Notice: `_id` is present even though you never typed it. MongoDB inserted it automatically.

### Step 6 — Insert multiple documents at once

```js
db.books.insertMany([
  {
    title: "Dune",
    author: "Frank Herbert",
    genre: "sci-fi",
    price: 14.99,
    inStock: true,
    publishedYear: 1965,
    awards: ["Hugo", "Nebula"]
  },
  {
    title: "The Left Hand of Darkness",
    author: "Ursula K. Le Guin",
    genre: "sci-fi",
    price: 11.50,
    inStock: false,
    publishedYear: 1969
  },
  {
    title: "Blood Meridian",
    author: "Cormac McCarthy",
    genre: "western",
    price: 13.00,
    inStock: true,
    publishedYear: 1985,
    notes: "Difficult. Rewarding. Not for the faint-hearted."
  }
])
```

Output:
```js
{
  acknowledged: true,
  insertedIds: {
    '0': ObjectId('...'),
    '1': ObjectId('...'),
    '2': ObjectId('...')
  }
}
```

Three documents, three auto-generated `_id`s.

### Step 7 — Provide your own `_id`

```js
db.books.insertOne({
  _id: "isbn:978-0-14-028329-7",
  title: "Invisible Man",
  author: "Ralph Ellison",
  genre: "literary-fiction",
  price: 16.00,
  inStock: true,
  publishedYear: 1952
})
```

Now `_id` is a plain string, not an ObjectId. MongoDB accepts this. Retrieve it:

```js
db.books.findOne({ _id: "isbn:978-0-14-028329-7" })
```

### Step 8 — Count and inspect the collection

```js
db.books.countDocuments()   // should return 5
db.books.find()             // returns a cursor; mongosh auto-iterates it
```

`find()` returns a **cursor** — a lazy pointer to the result set on the server. `mongosh` automatically fetches the first batch and displays it. You will learn everything about cursors, filters, projections, and sorts in L02.

### Step 9 — Inspect what databases and collections exist

```js
show dbs          // lists all databases on this server
show collections  // lists collections in the current database
```

Notice `bookshop` now appears under `show dbs` — because you wrote data.

### Step 10 — Reflect (do not skip this)

Look at your five documents. Ask yourself:

1. Which `_id` values are ObjectIds, and which are strings? How can you tell from the `mongosh` output?
2. The Dune document has an `awards` array. The Blood Meridian document has a `notes` field. Neither of the others has those. Did MongoDB complain? What does that tell you about schema enforcement at the storage layer?
3. Try to insert a second document with `_id: "isbn:978-0-14-028329-7"`. What happens?

```js
// Try this — it will fail
db.books.insertOne({
  _id: "isbn:978-0-14-028329-7",
  title: "Duplicate Test"
})
```

You should see a `MongoServerError: E11000 duplicate key error`. The one thing MongoDB enforces without you asking is `_id` uniqueness. Everything else is up to you.

---

## Produce the artifact

Open `mongosh`, switch to a database called `library`, and produce a collection called `catalog` with at least six documents that satisfy all of the following:

- At least two documents must have a field the others do not (demonstrates schemaless storage).
- At least one document must have an array-valued field.
- At least one document must have a nested document as a field value.
- At least one document must use a custom `_id` (a string or integer you choose, not an auto-generated ObjectId).
- The remaining documents must use auto-generated ObjectIds.

After inserting, run the following and paste the output into your notes:

```js
db.catalog.find().toArray()
```

Then answer these questions in your own words (no more than two or three sentences each):

1. Why does every document have an `_id`, even the ones where you did not type it?
2. What is the type of the auto-generated `_id`s, and what information is encoded inside them?
3. You inserted documents with different shapes into the same collection. Why did MongoDB not reject the ones that were "missing" fields compared to the others?
4. What would happen if you tried to insert two documents with the same custom `_id`?

There is no automated grader. The act of writing out the answers cements the mental model. If you struggle on any question, re-read the relevant section above before moving on.

---

## Pitfalls

### 1. Typos in collection names silently create a new collection

```js
// You meant db.books — but you typed:
db.bokks.insertOne({ title: "Oops" })
```

MongoDB happily creates a `bokks` collection. Your `books` collection is untouched. Later, `db.books.find()` returns nothing and you spend ten minutes wondering why. **Fix:** After every insert, run `show collections` to confirm the target collection exists, and `db.books.countDocuments()` to confirm the count went up.

### 2. Forgetting that `use dbname` is lazy

`use bookshop` does not create the database. If you call `show dbs` immediately after, `bookshop` will not appear. It appears only after you write at least one document. **Fix:** Do not rely on `show dbs` to confirm a database switch worked — rely on the prompt changing to `bookshop>`.

### 3. Attempting to re-insert with a duplicate `_id`

```js
db.books.insertOne({ _id: 1, title: "A" })
db.books.insertOne({ _id: 1, title: "B" })  // E11000 duplicate key error
```

The second insert throws and does nothing. Your first document with `_id: 1` is safe. **Fix:** If you are generating custom `_id`s, ensure they are unique before inserting. If you want to insert-or-update, use `replaceOne` with `upsert: true` (covered in L03).

### 4. Confusing `insertOne` and `insertMany`

`insertOne` takes a single document object. `insertMany` takes an array. Passing an array to `insertOne` will not do what you expect:

```js
// Wrong — this inserts ONE document whose only field is an array
db.books.insertOne([{ title: "A" }, { title: "B" }])

// Right
db.books.insertMany([{ title: "A" }, { title: "B" }])
```

**Fix:** Always use `insertMany` when you have multiple documents.

### 5. Treating `_id` as a string when it is an ObjectId

A common source of confusion in application code:

```js
// This works
db.books.findOne({ _id: ObjectId("6849a1f2c3d4e5f607080910") })

// This finds nothing — the string "6849a1..." is not an ObjectId
db.books.findOne({ _id: "6849a1f2c3d4e5f607080910" })
```

**Fix:** When querying by ObjectId, always wrap the hex string in `ObjectId(...)`. Drivers typically handle this automatically when you pass the ID in the right type, but be aware of it when constructing queries manually.

### 6. Field names with dots or leading dollar signs

```js
// Both of these will error or behave unexpectedly
db.books.insertOne({ "price.usd": 12.99 })   // dot is a path separator
db.books.insertOne({ "$special": "value" })   // $ is an operator prefix
```

**Fix:** Use underscores or camelCase for field names: `price_usd`, `priceUsd`. Avoid dots and leading dollar signs entirely.

### 7. Assuming insertMany is all-or-nothing by default

By default, `insertMany` uses **ordered** mode: it processes documents in array order and stops at the first error. Documents before the error are inserted; documents after are not.

```js
db.books.insertMany([
  { _id: 1, title: "A" },   // succeeds
  { _id: 1, title: "B" },   // fails — duplicate key
  { _id: 2, title: "C" }    // never attempted
])
```

**Fix:** If you want MongoDB to attempt all documents regardless of individual failures, pass `{ ordered: false }`:

```js
db.books.insertMany([...], { ordered: false })
```

In unordered mode, all non-failing documents are inserted and errors are reported in aggregate.

---

## Terms used

**BSON (Binary JSON)**
The binary-encoded serialization format MongoDB uses on disk and over the wire. A superset of JSON with additional types including `ObjectId`, `Date`, `Int32`, `Int64`, `Decimal128`, `Binary`, and `Regex`.

**Document**
The fundamental unit of data in MongoDB. An ordered set of BSON key-value pairs. Analogous to a row in a relational table, except documents within a collection can have different shapes.

**Collection**
A grouping of documents within a database. Analogous to a table, except it enforces no schema on documents. Created implicitly on first write.

**Database**
A namespace that groups related collections. Created implicitly when the first document is written. A single MongoDB server can host many databases.

**`_id`**
The required primary key field of every MongoDB document. Must be unique within a collection. Automatically generated as an ObjectId if not supplied.

**ObjectId**
A 12-byte BSON type used as the default `_id` value. Encodes a Unix timestamp, a per-process random value, and an incrementing counter. Approximately time-ordered and globally unique.

**`mongosh`**
The official MongoDB Shell — an interactive JavaScript REPL for running commands against a MongoDB server.

**Driver**
A language-specific library (Node.js, Python, Java, Go, etc.) that speaks the MongoDB wire protocol, handles connection pooling, and serializes/deserializes BSON. The production-code counterpart to `mongosh`.

**Cursor**
The object returned by `find()`. It is a lazy, server-side pointer to a result set. Documents are transferred in batches as the cursor is iterated.

**Schemaless (schema-flexible)**
Documents in a collection do not need to conform to a shared set of fields. MongoDB does not reject documents for having extra fields or missing fields that other documents have. Schema validation can be added optionally — it is not the default.

**`insertOne(doc)`**
Shell and driver method to insert a single document into a collection.

**`insertMany([doc, ...])`**
Shell and driver method to insert an array of documents in a single operation.

**`findOne(filter)`**
Returns the first document matching the filter, or `null` if none match.

**`countDocuments(filter)`**
Returns the count of documents matching a filter (or the total count if no filter is passed).

**Ordered vs. unordered insertMany**
In ordered mode (default), `insertMany` stops at the first write error. In unordered mode (`{ ordered: false }`), it attempts all documents and reports errors in aggregate.

---

## Going deeper

You now have the core mental model: documents are self-describing, collections are schema-flexible, `_id` is always present and usually an ObjectId, and the shell is your live REPL for talking to the server.

The natural next question is: now that data is in there, how do I get exactly the documents I want back out? In **L02 — Finding and Filtering Documents**, you will write filter objects, projections that trim fields from results, sort specifications, and understand why `find()` returns a cursor rather than an array — a design decision with real performance consequences. Every read you write for the rest of the curriculum builds on what L02 covers.

If you want to deepen your understanding of what you just did before moving on, explore:

- **MongoDB's BSON specification** — the official site has a readable overview of all BSON types. Understanding the full type system prevents surprises when you move from `mongosh` to a driver.
- **The `explain()` method** — try `db.books.find({ genre: "sci-fi" }).explain()`. You cannot fully read the output yet (that is L05 material), but seeing that MongoDB *has* this introspection tool plants a seed.
- **Atlas UI** — if you are on Atlas, open the Data Explorer in your browser. You will see your documents rendered as a visual tree. It is a useful sanity-check tool and good for exploring unknown collections.
- **Schema validation** — MongoDB does support optional schema validation via `$jsonSchema`. You will not use it in this curriculum, but knowing it exists corrects the misconception that "schemaless" means "no rules are possible."
