# L04 — Parameterization Beyond SQL

## Intuition

Every engineer who has sat through a security training knows the slogan: "use prepared statements to stop SQL injection." Fewer can say *why it works* in a way that transfers to the next interpreter they meet — a Mongo filter, an LDAP search, a GraphQL document, a Redis command. They memorized the SQL-shaped answer instead of learning the shape of the problem, so the first time they hit an injection bug that isn't SQL, they reach for escaping — the compensating fix — instead of recognizing the structural one that was sitting right there.

Here's the shape of the problem, stripped of SQL entirely. Picture a customs shipping manifest: a preprinted form with fixed fields — "Destination," "Contents," "Weight" — and blank lines under each. You fill in the blanks. No matter what you write in the "Contents" blank — even if you write `Destination: Antarctica` in block letters — it does not become a new field on the form. The form's structure was fixed and printed before you picked up a pen. Your handwriting can only ever be *data in a blank*; it can never become *new print on the form*.

That is what a prepared statement is. The database receives the query's structure — `SELECT * FROM users WHERE email = $1` — and parses it, in full, *before* it ever sees your value. Then your value arrives on a separate channel and fills exactly one blank, as a value, never as text to be re-parsed. It cannot add a `UNION SELECT`, cannot close a quote early, cannot comment out the rest of the query, because by the time it arrives the form is already printed.

```mermaid
sequenceDiagram
    participant App
    participant Driver
    participant DB as Database

    App->>Driver: query text, "$1" placeholder
    Driver->>DB: send query structure
    DB-->>Driver: parsed, plan cached
    App->>Driver: value, email
    Driver->>DB: bind value on separate message
    Note over DB: value fills the blank as data,<br/>never reparsed as syntax
    DB-->>Driver: execute, return rows
```

*The value arrives only after the structure is already parsed and fixed.*

The generalization this lesson asks you to make: **every interpreter that turns a string into instructions has a "form" and has "blanks," whether or not its client library calls that a prepared statement.** A MongoDB filter object has a shape your code writes and leaf values that fill it. A GraphQL document has fixed structure and a `variables` payload that fills it. An LDAP filter, expressed as an AST instead of a hand-built string, has the same split. Redis and the shell have it too (their full treatment lives in L06). Once you can see "structure channel" and "data channel" as two separate wires into every interpreter, you stop asking "does this ORM escape properly?" and start asking "can user input ever land on the structure wire?" — which is the only question that actually matters.

## What's actually happening

An **interpreter**, for this lesson's purposes, is any component that takes a string (or a string-shaped structure) and turns it into executable instructions or a query plan: a SQL engine, a NoSQL query planner, an LDAP directory, a GraphQL document parser, a shell, a template engine. Every one of them has to answer the same question for every byte it receives: *is this structure, or is this data?* Injection is what happens when an attacker gets to answer that question instead of you.

There are exactly two ways to make that answer safe, and they are not the same fix wearing different clothes:

**Structural fix — parameterization.** Structure and data travel on physically or protocol-level separate channels, so the interpreter's parser never sees untrusted bytes as candidate syntax in the first place. The value cannot be misinterpreted as structure because it was never eligible to be interpreted as structure. This eliminates the vulnerability class by construction — there is no version of the attacker's input that breaks out, because "breaking out" requires the parser to have looked at it as code, and it never did.

**Compensating fix — escaping.** Structure and data still travel on the same channel (the same string), but every character with special meaning in that destination's grammar gets neutralized — quotes doubled, backslashes escaped, control characters encoded — so the parser reads the data as an inert literal instead of syntax. This *can* work, but only if the escaping function is exactly correct for that destination's grammar, applied at every single call site, forever, including edge cases the author didn't think of (charset mismatches, multi-byte sequences, dialect-specific quoting rules, context differences between a quoted string and a numeric literal). One wrong call site, one dialect quirk, one library upgrade that changes escaping behavior, and the fix silently stops working. Escaping is real defense, but it is defense that has to be re-proven correct forever; parameterization is defense that's proven once, structurally, and stays proven.

The table below is the generalization move — the same structure/data split, named per interpreter:

| Interpreter | Structure channel | Data channel | Native parameterization? |
|---|---|---|---|
| SQL (Postgres, MySQL, etc.) | query text with placeholders (`$1`, `?`) | bound parameter array, sent on a separate protocol message in true server-side prepare | **Yes** — prepared statements / bind parameters |
| MongoDB / document NoSQL | the filter/update *object shape* your code writes | primitive leaf values (string, number, bool) that fill that shape | **Partial** — there's no query string to inject, but the filter *object itself* can carry operators (`$gt`, `$where`) if untyped input is spread directly into it |
| LDAP | filter/DN structure (attributes, operators, boolean logic) | attribute values | **No** standard bind-parameter API in most client libraries — filter-builder ASTs that escape leaf values at serialize time are the structural substitute |
| GraphQL (as the interpreter of the query document) | the query/mutation document text, with `$var` declarations | the `variables` JSON payload, sent alongside the document, never inside it | **Yes** — the variables channel is the native mechanism, and it's underused |
| Redis | command name + argv array | argument values as separate array elements | **Yes**, if the client sends argv-style, not string-built `EVAL` scripts or hand-assembled command strings |
| Shell | argv array passed to `execFile`/`spawn` | argument values as separate array elements | **Yes**, if the shell is never invoked at all — full treatment in L06 |

Worked contrast, SQL, to anchor the vocabulary before generalizing further:

```js
// unsafe — concatenation: the value can rewrite the query's structure
const rows = await db.query(`SELECT * FROM users WHERE email = '${email}'`);

// compensating — escaping: safe only if escape() is correct for every case,
// every time, at every call site that touches this driver
const rows = await db.query(`SELECT * FROM users WHERE email = '${db.escape(email)}'`);

// structural — parameterization: the value can never be parsed as SQL syntax,
// because the query was already parsed before the value arrived
const rows = await db.query('SELECT * FROM users WHERE email = $1', [email]);
```

One boundary case worth naming now because it trips people up later: placeholders only work for *value* positions in a grammar — they cannot stand in for identifiers (table names, column names) or keywords (`ASC`/`DESC`, operator choice). `ORDER BY $1` is not valid parameterized SQL in most drivers because the database needs to know the column name at parse time, not at bind time. When a value needs to select an identifier or a keyword, the fix isn't escaping harder — it's an allowlist that maps the user's choice to a fixed, code-owned identifier (see L02). Keep this in your pocket; it resurfaces in the pitfalls below and again for every interpreter in this table.

There's also a strength gradient inside "parameterized" that's worth knowing before you check a box and move on. Postgres's *extended query protocol* genuinely separates parse and bind into two protocol messages — the server parses the query text once, caches the plan, and receives values on a later, distinct message. That's channel separation enforced by the wire protocol itself. Some drivers and ORMs, though, implement "parameterization" client-side: they still build one final string, but they do it with a rigorous, purpose-built quoting routine instead of naive concatenation, and call the result a parameterized query. Functionally this usually behaves the same for injection purposes, but it's structurally closer to "escaping done correctly and consistently by a trusted library" than to true channel separation — worth knowing the difference exists so "the driver says it's parameterized" doesn't become a claim you take entirely on faith when auditing a call site that looks unusual.

## The workflow

**1. Enumerate the interpreters actually present in the service.** Don't work from a generic checklist — walk the service's real dependency list and call graph. A typical mid-size service touching this lesson's scope: a relational database, a document store, maybe an LDAP directory for corporate auth, maybe an internal GraphQL API it calls as a client, maybe a Redis cache reached with hand-built commands. (Shell, filesystem, template engines, log formatters, and XML are real interpreters too, but they get their own structural treatment in L06 and L07 — this lesson stays on SQL, NoSQL, LDAP, and GraphQL specifically.) Worth a beat on Redis, since it's a common fifth: `client.set(key, value)` on an argv-style client is already structural — the command name and each argument are separate array elements the client library sends as distinct protocol frames. The unsafe version is building a single command string by hand (`client.sendCommand(\`SET ${key} ${value}\`)`) or writing untrusted input into an `EVAL` Lua script body. Same pattern, same fix: keep the command's structure fixed in code and let values ride as separate argv elements.

**2. Grep every call site that reaches each interpreter.** Cast a wide net per interpreter type rather than trusting memory:

```
SQL:      \.query\(|\.raw\(|sequelize\.literal|\$queryRawUnsafe|knex\.raw
Mongo:    \.find\(|\.findOne\(|\.updateOne\(|\$where|\.aggregate\(
LDAP:     \.search\(|filter\s*[:=]\s*`|filter\s*[:=]\s*['"]
GraphQL:  query\s*{|mutation\s*{|`query|`mutation      (look for template
          literals building a document, especially ones with ${} inside them)
```

**3. Classify every call site into one of four buckets.** (a) already structurally parameterized — verify it, don't just trust the library name; (b) escaping-only — a compensating fix that needs auditing for correctness and coverage; (c) raw string/object concatenation — unsafe, rewrite now; (d) the interpreter has no parameterized API available in this ecosystem — needs a documented structural substitute, not ad hoc escaping.

```mermaid
flowchart TD
    A["Call site reaching an interpreter"] --> B{"Structure and data<br/>on separate channels?"}
    B -->|Yes| C["Bucket a<br/>verify, don't just trust the library name"]
    B -->|No| D{"Special characters<br/>escaped correctly?"}
    D -->|Yes| E["Bucket b<br/>escaping-only, audit coverage"]
    D -->|No| F{"Parameterized API<br/>exists for this interpreter?"}
    F -->|No| G["Bucket d<br/>needs a structural substitute"]
    F -->|Yes, unused| H["Bucket c<br/>raw concatenation, rewrite now"]
```

*Every call site lands in exactly one bucket, and the bucket determines the fix.*

**4. Rewrite (b) and (c) using each interpreter's structural mechanism.**

*NoSQL — MongoDB.* The failure mode isn't a query string; it's an untyped object handed straight to the query planner, which lets an attacker inject *operators*, not syntax:

```js
// unsafe: request body spread directly into the filter — operator injection.
// POST /login  { "username": "admin", "password": { "$gt": "" } }
// $gt against any non-empty string matches almost every stored hash.
const user = await db.collection('users').findOne(req.body);

// still unsafe: $where takes a JS string and executes it server-side —
// this is string-concatenation into a script interpreter, Mongo's SQLi analog
await db.collection('users').findOne({
  $where: `this.username == '${req.body.username}'`,
});

// structural: code owns the shape of the filter (fixed fields, zero operators);
// only typed, validated primitive leaves come from user input
const { username, password } = loginSchema.parse(req.body); // zod: both must be `string`
const user = await db.collection('users').findOne({
  username, // guaranteed string — can never itself be `{ "$gt": "" }`
  password,
});
```

The "form" here is the object literal your code writes — fixed shape, fixed key set, zero operators. The "blank" is only the leaf value, and it's type-checked to a primitive *before* it's allowed to fill the blank, so it can never become `{ $gt: "" }` no matter what the client sends. `$where` deserves special mention: its entire contract is "execute this as JavaScript," so there's no safe way to let user input anywhere near it — the structural fix for `$where` is deletion, not encoding.

*LDAP.* Most LDAP client libraries never grew a bind-parameter API, so the naive fallback is string interpolation into a filter — classic LDAP filter injection, where a username like `*)(uid=*))(|(uid=*` reshapes the boolean logic of the search:

```js
// unsafe: string-built filter
const filter = `(&(uid=${username})(objectClass=person))`;
client.search('ou=users,dc=example,dc=com', { filter }, callback);

// structural: filter AST — the library escapes leaf values per RFC 4515
// at serialization time, so no attribute value can inject filter syntax
const { EqualityFilter, AndFilter } = require('ldapjs').filters;
const filter = new AndFilter({
  filters: [
    new EqualityFilter({ attribute: 'uid', value: username }),
    new EqualityFilter({ attribute: 'objectClass', value: 'person' }),
  ],
});
client.search('ou=users,dc=example,dc=com', { filter }, callback);
```

This is the (d)-bucket case worth naming explicitly: LDAP has no native parameterized-query protocol the way SQL does, so the structural substitute is a filter-builder AST — your code assembles the *shape* (attributes, boolean operators) programmatically, and the library, not each call site by hand, owns escaping the leaf values at the point it serializes the AST to wire format. That's the load-bearing difference from "we call an escape function ourselves": the escaping lives in one audited place, applied uniformly, instead of being something every engineer has to remember to do correctly at every call site.

*GraphQL.* GraphQL actually ships a native parameterization mechanism that gets skipped surprisingly often: query **variables**. Building a document by string-interpolating values into the query text reintroduces exactly the SQL-shaped risk into a system that already has the fix built in and unused:

```js
// unsafe: value interpolated straight into the query document text
const query = `query { pricing(sku: "${sku}") { amount } }`;
const res = await fetch(gatewayUrl, { method: 'POST', body: JSON.stringify({ query }) });

// structural: value travels on the variables channel, never touching
// the document text — the document's structure is fixed at write time
const query = `query($sku: String!) { pricing(sku: $sku) { amount } }`;
const res = await fetch(gatewayUrl, {
  method: 'POST',
  body: JSON.stringify({ query, variables: { sku } }),
});
```

Say this part out loud because it's the point of the whole lesson: fixing this stops injection *into the GraphQL document*. It does nothing for what the `pricing` resolver on the other end does with `sku` once it has it. If that resolver drops `sku` straight into a raw SQL string or a Mongo `$where`, that's a brand-new sink with its own unmet obligation — parameterizing one interpreter boundary never parameterizes the next one downstream. This is L01's sink model showing up concretely: the value's journey doesn't end at the first fix.

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Resolver
    participant SQLDB as SQL Database

    Client->>Gateway: query document + variables, sku
    Gateway->>Gateway: parse document structure, fixed
    Gateway->>Resolver: sku value
    Resolver->>SQLDB: raw SQL string with sku concatenated
    Note over SQLDB: a new, unparameterized sink,<br/>the GraphQL fix never reached it
```

*Parameterizing the GraphQL document says nothing about what the resolver does with the value next.*

**5. For true (d) cases with no library-level substitute,** centralize the escaping into one shared, tested, reviewed function — never let each call site hand-roll its own — and treat that function as security-critical code with its own test suite (L09), because it is now carrying the entire weight the structural fix would otherwise have carried for free.

**6. Record the inventory as the artifact** (next section), and for every sink you rewrote, add or flag the need for an injection-attempt regression test so the fix is *proven*, not just believed (L09 covers the harness).

## Produce the artifact

Pick one real service and inventory every place a string reaches a query or command interpreter. Use this table shape — file:line, interpreter, the call itself, its current treatment, the fix, and whether a test backs it:

| Sink (file:line) | Interpreter | Call | Before | Fix applied | Test added? |
|---|---|---|---|---|---|
| `db/orders.ts:41` | Postgres | `db.query(\`...${status}\`)` | Concatenated | Rewrote to `$1` bind param | Yes — L09 |
| `db/reports.ts:88` | Postgres | dynamic `ORDER BY ${col}` | Concatenated (identifier, can't bind) | Allowlist map `col → fixed identifier` | Yes |
| `models/order.ts:15` | MongoDB | `find(req.query)` | Concatenated (object spread) | Typed filter object + Zod schema | Yes |
| `models/order.ts:52` | MongoDB | `$where` on user note text | Concatenated (script interpreter) | Removed `$where`; rewrote as indexed field query | Yes |
| `auth/directory.ts:23` | LDAP | filter template string | Concatenated | `ldapjs` `AndFilter`/`EqualityFilter` AST | Yes |
| `auth/directory.ts:31` | LDAP | bind DN template string | Concatenated (DN, separate RFC) | Allowlisted username charset before DN build | Planned |
| `pricing/client.ts:19` | GraphQL | interpolated query doc | Concatenated | `variables` payload | Yes |

Close the artifact with a short written note — this is the deliverable's second half, and it's the part teams skip: **which interpreters in this service have no native parameterized API, and what structural substitute was adopted instead.** For the table above, that note reads something like: *"LDAP has no bind-parameter API in `ldapjs`; filter construction now goes through the `filters` AST module exclusively, and bind-DN construction is gated by a username allowlist (`^[a-zA-Z0-9._-]{1,64}$`) applied before string interpolation, since `ldapjs` has no DN builder."* Writing this down means the next engineer who touches LDAP code inherits the decision instead of re-litigating it, and a reviewer has something concrete to check a new PR against.

## Pitfalls

**Parameterized until it isn't.** ORMs that parameterize everything by default (Sequelize, Prisma, TypeORM, Knex) all ship an escape hatch for "one complex query" — `sequelize.literal()`, `prisma.$queryRawUnsafe()`, `knex.raw()`, `.where(rawString)`. One of these, reached for under deadline pressure to handle a query the ORM's builder couldn't express cleanly, reintroduces the exact vulnerability the rest of the stack eliminated. Grep for these names specifically during the inventory pass — they're the highest-value thing to check first.

**Identifiers and keywords can't be bound.** Bind parameters only work in value positions. Dynamic column names, table names, sort direction, and operator choice all need an allowlist mapping user input to a fixed, code-owned identifier — not a parameter, and not escaping either (see L02). Treating a dynamic `ORDER BY` clause as "just needs `db.escape()`" is a common, specific way this pitfall shows up.

**Second-order injection.** A value stored safely via a parameterized `INSERT` doesn't stay safe forever — if it's later read back out and concatenated unsafely into a *different* query (a dynamic report builder, an admin search feature), the earlier safe write doesn't protect the later unsafe read. Inventory sinks, not sources; the same string can be a "data" leaf in one query and get concatenated as "structure" in another one three files away.

**Believing escaping equals parameterization.** "We escape all the quotes" sounds like the same guarantee as bind parameters, but it isn't — it depends on the escaping function matching the destination's exact grammar and the connection's exact charset. The classic version of this bug: MySQL clients escaping with the wrong connection charset (GBK-family multi-byte sequences that can absorb an escaping backslash as part of a two-byte character) let attackers smuggle an unescaped quote through anyway. Escaping can be made correct; it just isn't correct *by default* the way parameterization is.

**`$where` and friends treated as "just another filter."** MongoDB's `$where` and `mapReduce` execute arbitrary JavaScript server-side. That's not a value that needs stricter validation — it's a feature whose entire contract is "run this as code," and any request-influenced value reaching it is a code-execution sink, full stop. The structural fix is removing the feature from the request's reach, not encoding harder.

**Filter injection fixed, DN injection left open.** LDAP filter syntax (RFC 4515) and LDAP distinguished-name syntax (RFC 4514) are different grammars with different escaping rules. A filter-builder AST closes filter injection but says nothing about a bind DN assembled by string interpolation (`cn=${username},ou=users,...`) elsewhere in the same auth flow — that's a separate sink needing its own allowlist or escaping, and it's easy to consider the LDAP work "done" after fixing only the filter.

**Fixing the GraphQL layer and stopping there.** Moving to the `variables` channel stops injection into the query document. It does not parameterize whatever the resolver on the other end does with that variable. Every downstream interpreter the value reaches — a SQL query, a Mongo filter, a shell command — needs its own independent fix; parameterization at one hop doesn't propagate.

**Confusing injection safety with authorization correctness.** A perfectly parameterized query with no injection risk can still leak data across tenants if its `WHERE` clause is missing a `tenant_id` filter — that's an authorization bug, not an injection bug, and fixing one doesn't touch the other. Keep the two failure modes separate in your head and in your inventory; conflating them under "security" makes both harder to actually verify.

**Bulk/batch APIs quietly falling back to string building.** Single-row inserts through an ORM are almost always parameterized; the same ORM's bulk-insert or upsert-with-conflict-handling path sometimes generates one large raw SQL string under the hood for performance reasons, and not every ORM parameterizes every value in that generated string with the same rigor. This is easy to miss because the call site (`Model.bulkCreate(rows)`) looks identical in shape to the safe single-row call — the inventory pass has to check bulk/batch code paths specifically, not assume they inherit the same guarantee.

**`LIKE` patterns treated as ordinary values.** A parameterized value dropped into a `LIKE` clause (`WHERE name LIKE $1` with `$1 = '%' + input + '%'`) is safe from SQL injection — the bind parameter still holds — but `%` and `_` inside the *value itself* are wildcard metacharacters in the `LIKE` grammar, so unescaped user input can still turn "search for literal underscore" into "match any character," causing incorrect results even though there's no security bypass. It's a correctness bug wearing an injection-shaped disguise, and worth distinguishing from the failures above during review so the two don't get conflated.

## Terms used

- **Interpreter (in this lesson's sense):** any component that turns a string, or a string-shaped structure, into executable instructions or a query plan — a SQL engine, a NoSQL query planner, an LDAP directory, a GraphQL document parser.
- **Structural fix:** a fix that separates the data channel from the structure channel at the protocol or API level, so untrusted input is never eligible to be parsed as syntax — eliminates a vulnerability class by construction.
- **Compensating fix (escaping):** a fix that keeps data and structure on the same channel but neutralizes special characters so the parser reads the data as an inert literal — works only if applied correctly, for the exact grammar, at every call site.
- **Parameterized query / prepared statement:** the SQL-specific instance of a structural fix — the query's structure is parsed before bound parameter values are supplied on a separate channel.
- **Bind parameter / placeholder:** the "blank" in a parameterized query (`$1`, `?`, `:name`) that a value fills without being reparsed as syntax.
- **Operator injection (NoSQL):** an attacker supplying a query operator (`$gt`, `$ne`, `$where`) where a plain value was expected, because an untyped object was passed straight into a query filter.
- **LDAP filter injection / DN injection:** two related but distinct LDAP injection surfaces governed by different escaping specs — search filter syntax (RFC 4515) versus distinguished-name syntax (RFC 4514).
- **Filter-builder AST:** a library API that lets code construct a query's structure as objects (equality filters, boolean combinators) rather than a string, with leaf values escaped automatically at serialization time.
- **GraphQL variables:** the JSON payload sent alongside a GraphQL query document that supplies argument values without altering the document's parsed structure — GraphQL's native parameterization mechanism.
- **Allowlist for identifiers:** mapping a user's choice (sort column, table name) to a fixed, code-owned identifier, used where bind parameters can't apply because the grammar position is structural, not a value (see L02).
- **Second-order injection:** an injection that occurs when previously-stored, safely-written data is later read and unsafely concatenated into a different interpreter call.
- **Extended query protocol:** Postgres's wire-level split of query parsing (structure) and value binding (data) into separate protocol messages — the strongest form of true server-side parameterization.
- **Argv-style API:** a client API that accepts a command or program name plus its arguments as separate array elements, rather than one string to be parsed — the same structural pattern applied to Redis commands and shell execution (L06).

## Going deeper

- Sibling **[L01 — One String, Many Destinations](./L01-one-string-many-destinations.md)** — the sink model this lesson leans on directly: parameterizing one interpreter boundary never parameterizes the next one the value reaches downstream.
- Sibling **[L02 — Allowlists: Designing What's Permitted, Not What's Forbidden](./L02-designing-allowlists.md)** — the identifier/keyword problem (can't bind a column name) resolves to an allowlist, not a parameter; that design discipline lives there.
- Sibling **[L06 — The Shell and the Filesystem: Argv Arrays and Path Containment](./L06-shell-and-filesystem-hardening.md)** — the same structure/data channel split applied to `execFile`/`spawn` argv arrays instead of never invoking a shell at all.
- Sibling **[L07 — The Long Tail of Interpreters: Templates, Logs, and Structured Queries](./L07-long-tail-of-interpreters.md)** — extends this lesson's method to template engines (SSTI), XML, and log formatters, which this lesson deliberately left out of scope.
- Sibling **[L09 — Proving the Boundary Holds: Fuzzing and Exploit-Then-Fix Tests](./L09-fuzzing-and-exploit-then-fix.md)** — how to write the regression test that proves each rewritten sink in the inventory actually closed, instead of trusting it by inspection.
- The existing **[relational-databases](../../relational-databases/_index.md)** guide covers prepared-statement mechanics, connection pooling, and driver-level behavior in more depth than this lesson's SQL example needs.
- The existing **[express](../../express/_index.md)** and **[nodejs](../../nodejs/_index.md)** guides cover the request-handling context (`req.body`, `req.query`) that most of this lesson's unsafe examples pull untrusted input from.
- The existing **[owasp-top-10](../../owasp-top-10/_index.md)** guide places this lesson's material under A03:2021 Injection — worth reading for the broader taxonomy this one lesson only samples.
- For LDAP specifically: RFC 4515 (search filter string representation) and RFC 4514 (distinguished name string representation) are the two source documents behind the filter-injection/DN-injection distinction raised in the pitfalls — worth skimming once so the escaping rules aren't cargo-culted from a blog post.
