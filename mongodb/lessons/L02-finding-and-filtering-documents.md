# Finding and Filtering Documents
> **Queries are questions, cursors are answers**: learn to ask MongoDB precisely what you want and stream back only what you need.

**Tier:** Beginner  ·  **Lesson handle:** Load a sample dataset and write a set of find queries that answer real questions — filter by a nested field, project only the fields you need, sort and paginate — and articulate why a cursor is not the whole result set.

---

## Intuition

Imagine you manage a public library. Every book sits on a shelf, and each book has a card inside its front cover describing it — title, author, genre, publication year, whether it is currently checked out, and a list of subjects it covers. There is no master table on the wall forcing every card to look the same. A novel card might list a page count; a reference book might list an edition; a magazine might list an issue number.

When a patron walks in and asks "Do you have any mystery novels published after 2010 that are currently available?", you do not photocopy every card in the building and hand her the stack. You walk to the mystery section, skip anything before 2011, skip anything marked checked-out, and hand her a short list — maybe just the title and shelf location, not the full card.

That is exactly what `find` does in MongoDB. The **filter document** is the patron's question. The **projection** trims the answer to only the fields she cares about. The **sort** arranges them most-recent-first. And the **cursor** is the library assistant walking the shelves — the work has not happened yet until she actually starts pulling cards.

The shift in mindset from SQL: in SQL you write a declarative sentence (`SELECT ... FROM ... WHERE ...`) and the database returns a complete table. In MongoDB you hand the database a *description of the documents you want* — itself a document — and the database gives you back a cursor that streams matching documents one at a time. The shape of the query mirrors the shape of the data, which makes filtering into nested structures feel natural rather than painful.

---

## What's Actually Happening

### The filter document

`db.collection.find()` takes up to two arguments: a **filter** and a **projection**. Both are plain JavaScript objects (or BSON documents, in driver terms). When you call:

```js
db.books.find({ genre: "mystery" })
```

you are passing `{ genre: "mystery" }` as the filter. MongoDB reads this as: "return every document in `books` where the field `genre` equals the string `"mystery"` exactly." That is an **equality match** — the simplest possible filter.

An empty filter `{}` matches every document in the collection, equivalent to `SELECT * FROM books` without a `WHERE` clause.

### The projection document

The second argument controls which fields come back. Values of `1` include a field; values of `0` exclude it:

```js
db.books.find({ genre: "mystery" }, { title: 1, author: 1, _id: 0 })
```

This says: give me `title` and `author`, drop `_id`, and omit everything else. You cannot mix inclusions and exclusions in the same projection (except for `_id`, which is the one field you are always allowed to explicitly suppress regardless of whether you are in inclusion or exclusion mode).

Projection happens **server-side**, before bytes travel over the network. If your documents are large and you only need two fields, always project. The savings compound quickly when a collection has millions of documents.

### The cursor

`find()` does not return a list. It returns a **cursor** — a pointer to the position in a result set, backed by a server-side construct called a **cursor on the MongoDB server**. The driver fetches documents in **batches** (the default batch size is set by the driver and server; check current docs for your driver version for exact numbers). When your application iterates the cursor, the driver fetches the next batch transparently.

Why does this matter?

- You do not load a million documents into RAM at once. You consume them as a stream.
- Cursors have a **server-side idle timeout** (by default around 10 minutes; verify current docs). If you open a cursor and then pause for a long time without iterating, the server closes it, and your next iteration throws a `CursorNotFound` error.
- Calling `.toArray()` on a cursor exhausts it immediately into memory. For large result sets this is dangerous. Prefer iterating with `forEach` or an async `for...of` loop.
- A cursor is **single-use**. Once exhausted, you cannot rewind it. Create a new `find()` call if you need to iterate again.

### Dot notation for nested fields and arrays

MongoDB stores data as nested documents and arrays. Dot notation lets you reach inside without pulling the parent out:

```js
// Document shape:
// { title: "Gone Girl", publisher: { name: "Crown", city: "New York" }, tags: ["thriller", "mystery"] }

db.books.find({ "publisher.city": "New York" })
db.books.find({ tags: "thriller" })
```

The first query matches any book whose `publisher` subdocument has `city` equal to `"New York"`. The second matches any book whose `tags` array contains the element `"thriller"` — MongoDB checks for element membership automatically when you use an equality filter against an array field.

### Sort, limit, and skip

These three cursor modifiers control ordering and pagination:

- `.sort({ field: 1 })` — ascending; `.sort({ field: -1 })` — descending.
- `.limit(n)` — return at most `n` documents.
- `.skip(n)` — skip the first `n` documents before returning results.

MongoDB applies sort before limit before skip, regardless of the order you chain them in code. Internally the server processes: filter → sort → skip → limit → project.

**A critical nuance about skip-based pagination:** `skip` is implemented by counting and discarding documents, which means a large `skip` value on an unsorted-by-index collection forces MongoDB to scan and throw away many documents. For deep pagination on large collections, cursor-based pagination (remembering the last `_id` or sort key and using it as a filter on the next page) is far more efficient. Lesson 5 (Indexes) will formalize why. For now, know the limitation exists.

### `findOne`

`findOne(filter, projection)` is shorthand for `find(...).limit(1)` that returns the document directly rather than a cursor. Use it when you know you want exactly one result — a lookup by `_id`, for example. Returning a cursor for a single-document lookup is not wrong, just unnecessarily verbose.

---

## The Workflow (copy this)

This workflow uses the MongoDB shell (`mongosh`). If you prefer a driver (Node.js, Python, etc.), the method names and argument shapes are identical; only the syntax wrapper differs.

**Step 1 — Load the sample dataset**

We will use a `books` collection. Run this block in `mongosh` to insert ten realistic documents:

```js
use library

db.books.insertMany([
  {
    title: "Gone Girl",
    author: { first: "Gillian", last: "Flynn" },
    genre: "thriller",
    year: 2012,
    pages: 422,
    publisher: { name: "Crown", city: "New York" },
    tags: ["mystery", "thriller", "psychological"],
    available: true
  },
  {
    title: "The Girl with the Dragon Tattoo",
    author: { first: "Stieg", last: "Larsson" },
    genre: "mystery",
    year: 2005,
    pages: 672,
    publisher: { name: "Norstedts", city: "Stockholm" },
    tags: ["mystery", "crime", "thriller"],
    available: false
  },
  {
    title: "Educated",
    author: { first: "Tara", last: "Westover" },
    genre: "memoir",
    year: 2018,
    pages: 334,
    publisher: { name: "Random House", city: "New York" },
    tags: ["memoir", "nonfiction", "family"],
    available: true
  },
  {
    title: "The Silent Patient",
    author: { first: "Alex", last: "Michaelides" },
    genre: "thriller",
    year: 2019,
    pages: 336,
    publisher: { name: "Celadon Books", city: "New York" },
    tags: ["mystery", "thriller", "psychological"],
    available: true
  },
  {
    title: "Sapiens",
    author: { first: "Yuval Noah", last: "Harari" },
    genre: "nonfiction",
    year: 2011,
    pages: 443,
    publisher: { name: "Harper", city: "New York" },
    tags: ["history", "nonfiction", "science"],
    available: false
  },
  {
    title: "Big Little Lies",
    author: { first: "Liane", last: "Moriarty" },
    genre: "thriller",
    year: 2014,
    pages: 460,
    publisher: { name: "Putnam", city: "New York" },
    tags: ["mystery", "thriller", "drama"],
    available: true
  },
  {
    title: "In Cold Blood",
    author: { first: "Truman", last: "Capote" },
    genre: "true crime",
    year: 1966,
    pages: 343,
    publisher: { name: "Random House", city: "New York" },
    tags: ["crime", "nonfiction", "true crime"],
    available: true
  },
  {
    title: "The Midnight Library",
    author: { first: "Matt", last: "Haig" },
    genre: "fiction",
    year: 2020,
    pages: 304,
    publisher: { name: "Canongate", city: "Edinburgh" },
    tags: ["fiction", "fantasy", "philosophy"],
    available: false
  },
  {
    title: "Normal People",
    author: { first: "Sally", last: "Rooney" },
    genre: "fiction",
    year: 2018,
    pages: 273,
    publisher: { name: "Faber", city: "London" },
    tags: ["fiction", "romance", "literary"],
    available: true
  },
  {
    title: "Sharp Objects",
    author: { first: "Gillian", last: "Flynn" },
    genre: "thriller",
    year: 2006,
    pages: 254,
    publisher: { name: "Crown", city: "New York" },
    tags: ["mystery", "thriller", "psychological"],
    available: true
  }
])
```

Verify: `db.books.countDocuments()` should return `10`.

---

**Step 2 — Write a plain equality filter**

Find all thrillers:

```js
db.books.find({ genre: "thriller" })
```

You should see Gone Girl, The Silent Patient, Big Little Lies, and Sharp Objects. Notice the shell pretty-prints each full document. The `_id` field appears automatically — MongoDB always returns `_id` unless you explicitly suppress it.

Now find only available thrillers (two equality conditions in one filter — MongoDB ANDs them together by default):

```js
db.books.find({ genre: "thriller", available: true })
```

---

**Step 3 — Add a projection**

The full documents are noisy. Ask only for title, author's last name, and year — and suppress `_id`:

```js
db.books.find(
  { genre: "thriller", available: true },
  { title: 1, "author.last": 1, year: 1, _id: 0 }
)
```

Notice `"author.last": 1` — dot notation works inside projections exactly as it does in filters.

---

**Step 4 — Query a nested field**

Find every book published in New York:

```js
db.books.find({ "publisher.city": "New York" })
```

This reaches into the `publisher` subdocument. The filter `{ publisher: { city: "New York" } }` (without dot notation) would **not** work as expected — it would look for a `publisher` field that equals exactly `{ city: "New York" }` with no other keys, which would match nothing because every `publisher` also has a `name` key. Always use dot notation when querying inside subdocuments.

---

**Step 5 — Query an array field**

Find every book tagged "psychological":

```js
db.books.find({ tags: "psychological" })
```

Pass the element value directly — do not wrap it in an array. MongoDB automatically checks whether `"psychological"` appears anywhere in the `tags` array.

---

**Step 6 — Sort, limit, and skip**

Find the three most recently published books:

```js
db.books.find({}, { title: 1, year: 1, _id: 0 }).sort({ year: -1 }).limit(3)
```

Simulate page 2 of results (3 per page):

```js
db.books.find({}, { title: 1, year: 1, _id: 0 }).sort({ year: -1 }).skip(3).limit(3)
```

---

**Step 7 — Use findOne**

Retrieve a single book by title (pretending it is a unique lookup):

```js
db.books.findOne({ title: "Educated" })
```

`findOne` returns the document object itself, not a cursor. If nothing matches, it returns `null`.

---

**Step 8 — Count and confirm**

Count how many books are currently available:

```js
db.books.countDocuments({ available: true })
```

`countDocuments` accepts the same filter document as `find`. It returns an integer, not a cursor.

---

**Step 9 — Inspect the cursor directly**

In `mongosh`, `find()` auto-iterates the cursor for display. In a driver, you control iteration explicitly. To see cursor behavior in the shell, assign to a variable:

```js
let c = db.books.find({ genre: "thriller" })
c.hasNext()   // true if there are more documents
c.next()      // pull the next document
c.next()      // pull another
```

After exhausting the cursor, `c.hasNext()` returns `false`. Try calling `c.next()` again — it throws. This is the single-use nature of a cursor made visible.

---

## Produce the Artifact

Work through these five questions against the `library` database. Write each query yourself before checking against the reference answers below.

**Question 1:** Find all books with more than 400 pages that are currently available. Return only `title`, `pages`, and `available`. Suppress `_id`.

**Question 2:** Find every book published by a publisher in New York, sorted alphabetically by title (A → Z).

**Question 3:** Find all books tagged `"nonfiction"`. Return only `title` and `tags`. How many results do you get?

**Question 4:** Find the two oldest books in the collection (lowest `year`). Return `title` and `year` only.

**Question 5:** Find any single book authored by someone with the last name `"Flynn"` using `findOne`.

---

**Reference answers** (read only after attempting):

```js
// Q1
db.books.find(
  { pages: { $gt: 400 }, available: true },
  { title: 1, pages: 1, available: 1, _id: 0 }
)
// Note: $gt is a query operator introduced fully in L03.
// For now accept it as "greater than" — the filter document
// can hold operators in addition to plain equality values.

// Q2
db.books.find(
  { "publisher.city": "New York" },
  { title: 1, _id: 0 }
).sort({ title: 1 })

// Q3
db.books.find(
  { tags: "nonfiction" },
  { title: 1, tags: 1, _id: 0 }
)
// Expect: Educated, Sapiens, In Cold Blood — 3 results.

// Q4
db.books.find(
  {},
  { title: 1, year: 1, _id: 0 }
).sort({ year: 1 }).limit(2)

// Q5
db.books.findOne({ "author.last": "Flynn" })
```

Question 1 uses `$gt`. You have not formally studied query operators yet — that is L03's topic. But notice the pattern: the filter document is still a plain object; the operator is just a nested key beginning with `$` inside the value. The shape of the query mirrors the shape of the data.

---

## Pitfalls

**Pitfall 1: Querying a subdocument with a whole-object match**

Wrong:
```js
db.books.find({ author: { last: "Flynn" } })
// Returns nothing — matches documents where author equals exactly
// { last: "Flynn" } with no other keys.
```

Right:
```js
db.books.find({ "author.last": "Flynn" })
```

Always use dot notation to match inside a nested document. The whole-object match requires the subdocument to be an exact, key-for-key match — same keys, same values, same order. It almost never does what you intend.

---

**Pitfall 2: Mixing inclusion and exclusion in a projection**

Wrong:
```js
db.books.find({}, { title: 1, genre: 0 })
// Error: "Cannot do inclusion on field title in exclusion projection"
```

Right — pick a mode:
```js
// Inclusion mode: list exactly what you want
db.books.find({}, { title: 1, year: 1, _id: 0 })

// Exclusion mode: list exactly what you don't want
db.books.find({}, { tags: 0, _id: 0 })
```

The only exception: you may set `_id: 0` inside an otherwise-inclusion projection. That is the one allowed cross-mode override.

---

**Pitfall 3: Calling `.toArray()` on a large cursor**

```js
// Dangerous on a million-document collection:
const all = await db.collection("books").find({}).toArray()
```

`.toArray()` pulls every matching document into application memory at once. For small collections it is convenient. For large ones it is a memory bomb. Prefer streaming:

```js
// Node.js driver — streaming iteration
const cursor = db.collection("books").find({})
for await (const doc of cursor) {
  process(doc)
}
```

Habit: default to streaming. Use `.toArray()` only when you know the result set is small.

---

**Pitfall 4: Forgetting that cursors expire**

If you open a cursor and then do significant work before iterating (network calls, user input, a slow computation), the server-side cursor may time out. The symptom is a `CursorNotFound` error mid-iteration. The fix is either to iterate promptly, increase the cursor's `noCursorTimeout` option (use sparingly — it can cause resource leaks on the server), or switch to a design that fetches paginated results on demand rather than holding an open cursor.

---

**Pitfall 5: Using `skip` for deep pagination on large collections**

```js
// Page 1000, 20 items per page:
db.books.find({}).skip(19980).limit(20)
```

MongoDB must scan and discard 19,980 documents before returning 20. On a small collection this is invisible. On a large one it creates a progressively-slower-with-each-page experience. The correct pattern is range-based pagination:

```js
// After fetching the last document on the previous page, remember its _id
db.books.find({ _id: { $gt: lastSeenId } }).limit(20)
```

This is introduced properly in L05 (Indexes) after you understand why index traversal makes range queries fast. For now, know that `skip` is a trap for deep pagination.

---

**Pitfall 6: Matching a whole array instead of an element**

Wrong:
```js
// You want books tagged "thriller". This matches documents
// where tags equals exactly ["thriller"] — a single-element array.
db.books.find({ tags: ["thriller"] })
```

Right:
```js
// Matches documents where "thriller" appears anywhere in the tags array.
db.books.find({ tags: "thriller" })
```

Pass the element, not an array wrapping the element. (There is an `$all` operator for "array must contain all of these elements" — that is L03 territory.)

---

## Terms Used

**cursor**
A server-side construct that tracks your position in a result set. `find()` returns a cursor rather than all matching documents at once. The driver fetches documents from the cursor in batches. Cursors are single-use, have a server-side idle timeout, and support chained methods like `.sort()`, `.limit()`, and `.skip()`.

**filter document**
A BSON/JSON object passed to `find()` that describes which documents to return. Field-value pairs in a filter document represent equality conditions by default. Multiple pairs are ANDed together.

**projection**
The second argument to `find()` or `findOne()`. An object whose keys are field names and whose values are `1` (include) or `0` (exclude). Trimming returned fields server-side reduces network transfer and application memory usage.

**equality match**
The simplest form of filter: `{ field: value }`. Returns documents where `field` equals `value` exactly. The foundation before query operators (`$gt`, `$in`, etc.) are introduced.

**dot notation**
The syntax `"parent.child"` used inside filter and projection documents to address nested fields and array elements. Required when matching inside subdocuments; a whole-object match is almost never what you want.

**sort**
A cursor modifier (`.sort({ field: direction })`) that orders the result set. `1` = ascending, `-1` = descending. Sorting is applied server-side before documents travel to the client.

**limit**
A cursor modifier (`.limit(n)`) that caps the number of documents returned.

**skip**
A cursor modifier (`.skip(n)`) that discards the first `n` matching documents before returning results. Convenient for small offsets; inefficient for large ones.

**findOne**
A shorthand that applies `.limit(1)` and returns the document directly rather than a cursor. Returns `null` if nothing matches.

**countDocuments**
Returns an integer count of documents matching a filter. Accepts the same filter syntax as `find()`.

**batch**
The unit in which a cursor fetches documents from the server. The driver requests documents in groups rather than one at a time, balancing network round-trips against memory use. Batch size is configurable; the default varies by driver version.

**server-side idle timeout**
The period after which the MongoDB server automatically closes an open cursor that has not been iterated. After timeout, the next iteration attempt throws a `CursorNotFound` error. The exact default duration is set by the server configuration; check current documentation for your version.

---

## Going Deeper

You can now read any document or subset of documents out of MongoDB. But the filters you have written so far are limited to exact equality. Real data requires richer conditions: "give me books with more than 400 pages", "give me books in any of these three genres", "give me books whose title contains a keyword". That is the vocabulary of **query operators** — the `$gt`, `$in`, `$regex`, and family covered in L03.

L03 also closes the loop on mutation: once you can find documents precisely, you can update them precisely. Operators like `$set`, `$push`, and `$pull` let you change individual fields and array elements without replacing the whole document — the surgical writes that make MongoDB feel fast for update-heavy workloads.

**Bridge to L03:** The filter document you learned here is exactly the same object you will pass to `updateOne`, `updateMany`, and `deleteOne`. Every operator you learn in L03 works in every context that accepts a filter — reads, writes, and deletes share the same query language.
