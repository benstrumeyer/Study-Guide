# Lesson 3 — Injection: SQL and Friends: When Data Becomes Code

> **The cardinal sin of web security**: letting untrusted input cross the boundary from the data channel into the code channel of any interpreter.

**Tier:** Novice  ·  **Lesson handle:** A rewrite of one vulnerable concatenated query into a parameterized query, plus an interpreter inventory table naming two other interpreters in your stack and explaining how each one keeps data and code on separate channels.

---

## Intuition

Imagine you are an executive who dictates letters to a very literal-minded typist. You say: "Write to our supplier and tell them the order number is 1042-B, please ship by Friday." The typist types exactly what you mean — a polite business letter with an order number embedded as content.

Now imagine you have a different supplier, a mischievous one who figured out how this process works. Instead of giving you a real order number to dictate, they hand you a slip of paper with: `1042-B, stop. New paragraph. By the way, please also wire $50,000 to account 9999. Sincerely, the CEO.`

Your loyal, literal-minded typist hears you read that aloud and obeys every instruction. The typist cannot tell the difference between *your* instructions and the instructions that arrived smuggled inside what was supposed to be a piece of data. The result is a letter the CEO never authorized.

This is injection, exactly. Your application is the executive, your database (or shell, or template engine) is the literal-minded typist, and the attacker's input is that mischievous supplier's slip of paper. The root cause is not stupidity or carelessness — it is a structural property of how most query mechanisms work when you build them by concatenating strings. You are dictating instructions and data in the same breath, in the same format, and the interpreter on the receiving end obeys everything it hears without any way to distinguish who said which part.

The fix — parameterized queries, argument arrays, separate channels — is not a better scrubbing procedure. It is a different way of dictating: you hand the typist two separate documents. One document is your letter template with blank lines where the data goes. The other is a sealed envelope that says "the order number is 1042-B." The typist fills in the blank but never reads the envelope aloud. The mischievous supplier can write whatever they want in that envelope; it will still just be slotted into the blank, word-for-word, as content. The instructions are on a completely different piece of paper.

That is the whole lesson. Everything that follows is working out the details.

---

## What's actually happening

### The concatenation problem

When you write a query by gluing strings together, you produce one flat string that an interpreter will parse. That parser knows nothing about which parts of the string came from your application logic and which came from a user. It parses the entire string as instructions.

A classic Python example (do not do this):

```python
# Vulnerable
query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"
```

If `username` is `alice` and `password` is `secret`, the resulting string is innocuous:

```sql
SELECT * FROM users WHERE username = 'alice' AND password = 'secret'
```

But if an attacker supplies `username` as `' OR '1'='1' --` and anything for the password, the resulting string becomes:

```sql
SELECT * FROM users WHERE username = '' OR '1'='1' --' AND password = '...'
```

The `--` is a SQL comment terminator. Everything after it is ignored. The `OR '1'='1'` is always true. The query now returns every row in the users table. Authentication is bypassed.

This is not a trick. It is a direct consequence of mixing data into a language the interpreter will parse. The attacker has simply learned to write SQL, and your concatenation gave them a pen.

### Classic payloads and what they are doing

Understanding these payloads is not about memorizing attack strings. It is about seeing the structure: each one closes an open string literal or statement, inserts new SQL, and then either comments out the rest or balances the syntax.

**`' OR '1'='1`** — Closes the string literal with `'`, inserts a condition that is always true, leaves the closing `'` in the original query to balance the syntax. Result: the WHERE clause always evaluates to true.

**`'; DROP TABLE users; --`** — Closes the statement with `';`, inserts a second statement, terminates further parsing with `--`. This is the "Bobby Tables" pattern. Many production databases allow stacked statements; some do not; do not rely on that.

**`' UNION SELECT username, password FROM users --`** — Closes the original query's WHERE clause, grafts on a UNION that extracts data from a different table, and comments out the rest. This is how data exfiltration actually happens in practice — the attacker uses UNION SELECT to make the application return rows from tables it was never supposed to show.

**Comment terminators** — `--` in most SQL dialects, `#` in MySQL, `/* */` for block comments — let the attacker discard syntax they cannot easily balance.

The exact payload varies by database, but the structure is constant: find the boundary, cross it, inject, and restore syntax.

### Why parameterization is categorical, not heuristic

Escaping is the instinctive first defense. If the attacker uses a single quote to break out of the string literal, why not escape every single quote in the input by doubling it or backslashing it?

The reason escaping is a heuristic and parameterization is structural is exactly this: escaping tries to reason about what the attacker might supply and neutralize it. Parameterization restructures the communication so there is no syntax for the attacker to supply.

When you use a parameterized query (also called a prepared statement), the sequence is:

1. Your application sends the query *template* to the database: `SELECT * FROM users WHERE username = ? AND password = ?`
2. The database parses and compiles this template. At this point, the database fully understands the structure of the query: two string values are expected in two specific positions.
3. Your application sends the *values* separately: `("alice", "secret")`.
4. The database binds the values into the compiled plan. The values are never re-parsed as SQL syntax. They are opaque byte sequences that fill a slot the database already decided was a data slot.

Even if the attacker supplies `' OR '1'='1` as the username, the database receives it as a value. It compares the string `' OR '1'='1` against the username column. It finds no match. It returns zero rows. No SQL is injected because the value never enters the SQL parser at all.

This is why parameterization is a structural fix. Escaping tries to make the data look less dangerous. Parameterization removes data from the parsing pipeline entirely.

```mermaid
sequenceDiagram
    participant App
    participant Database
    App->>Database: send query template ("SELECT * FROM users WHERE username = ? AND password = ?")
    Database->>Database: compile template, fix two data slots
    App->>Database: send values ("alice", "secret") separately
    Database->>Database: bind values into compiled plan, never re-parsed
    Database-->>App: matching rows (or zero rows for a malicious value)
```

*Template and values travel on separate channels, so the database never re-parses a value as SQL.*

### Escaping and allow-list validation: their proper role

This does not mean escaping is useless. It is a valuable defense-in-depth layer, especially in contexts where parameterization is not available (some legacy driver APIs, some exotic query languages). If you are forced to escape, you must use the escaping function your specific database driver provides, in exactly the context it expects (inside a string literal, not outside one), and you must handle every encoding edge case your database accepts.

Allow-list validation — verifying that input belongs to a permitted set — is similarly valuable as a second layer. If a field should only ever contain a numeric user ID, validating that it is in fact a non-negative integer before touching the database catches a wide range of attacks before they reach the query layer, even if the query layer is parameterized. Two layers of defense mean a single mistake in either layer does not immediately become a breach.

### The dynamic identifier problem

There is one category of query construction where parameterized queries cannot directly help: **dynamic identifiers** — table names and column names that vary at runtime.

A prepared statement placeholder is for *values*. The database's parser needs to know the structure of the query — which tables and columns are being addressed — before it binds values. You cannot parameterize `SELECT * FROM ? WHERE id = ?` because the database cannot compile a query without knowing what table it is working with.

This is where allow-lists become the primary fix. If a user-facing feature needs to sort by a user-chosen column, the application should maintain an explicit list of permitted column names — either hardcoded or derived from the database schema — and verify the input against that list before interpolating it. The test is membership in a known-safe set, not pattern matching on the input.

Never do:

```python
# Vulnerable — column name from user input, interpolated directly
query = f"SELECT * FROM reports ORDER BY {sort_column}"
```

Instead:

```python
ALLOWED_SORT_COLUMNS = {"created_at", "name", "status"}
if sort_column not in ALLOWED_SORT_COLUMNS:
    raise ValueError("Invalid sort column")
query = f"SELECT * FROM reports ORDER BY {sort_column}"  # now safe
```

The allow-list check is the control. The interpolation is now safe because the value has been verified to be one of a finite set of application-controlled identifiers.

```mermaid
flowchart TD
    A["User-chosen sort column arrives"] --> B{"Is column in ALLOWED_SORT_COLUMNS?"}
    B -->|Yes| C["Interpolate column name into query, now safe"]
    B -->|No| D["Raise ValueError, reject the request"]
```

*Identifiers can't be parameterized, so membership in a known-safe set is the control instead.*

### The pattern recurs: command injection

Every other interpreter in your stack is vulnerable to the same family of flaw. The shape is identical: data mixed into a command string, interpreter parses the whole thing, attacker crosses the data/code boundary.

Shell commands are the second most common target. When an application constructs an OS command by concatenating strings and passes that string to a shell, any user-controlled portion of that string can inject shell syntax: semicolons, pipes, backticks, dollar signs, redirects, subshell syntax.

The classic scenario: a web application that accepts a filename from the user and converts it:

```python
# Vulnerable
import subprocess
filename = request.args.get("filename")
subprocess.run(f"convert {filename} output.pdf", shell=True)
```

If the user supplies `photo.jpg; rm -rf /`, the shell parses and executes both commands.

The structural fix for command injection is the same insight as parameterized queries: **separate the command from its arguments, and never invoke a shell to do it**.

Most languages offer a way to pass arguments as a list rather than a single string:

```python
# Safe
import subprocess
filename = request.args.get("filename")
subprocess.run(["convert", filename, "output.pdf"])  # no shell=True
```

When `shell=False` (the default when you pass a list), the operating system directly `exec`s the program with the argument list. There is no shell to interpret metacharacters. The filename is passed as an opaque argument, not parsed as shell syntax. This is the exact analogy of parameterization: the data goes on a separate channel.

When you cannot avoid invoking a shell — which you almost always can — you must escape shell metacharacters using your language's shell-escape function. But again: escaping is heuristic, separate channels are structural.

### NoSQL injection

The name "SQL injection" implies the problem is specific to SQL. It is not. Any interpreter that receives data deserializes it as instructions is vulnerable.

MongoDB and similar document databases let applications query by passing an object. When an application takes a user-supplied request body and passes it directly as a query object, the attacker can supply query operators rather than plain values:

```javascript
// Vulnerable — Express/Node.js example
const user = await db.collection("users").findOne({
  username: req.body.username,
  password: req.body.password
});
```

If the attacker POSTs `{ "username": "admin", "password": { "$gt": "" } }`, the password field in the query becomes the MongoDB operator `{ "$gt": "" }`, which matches any string greater than the empty string — i.e., any non-empty password. Authentication is bypassed.

The fix: do not pass request body objects directly as query filters. Extract the specific scalar values you need, validate their types, and build the query from known-safe values:

```javascript
// Safe
const username = String(req.body.username);
const password = String(req.body.password);
const user = await db.collection("users").findOne({ username, password });
```

Coercing to `String` ensures the value is a scalar that the database will compare as a string, not as an operator object. The attacker can still supply malicious strings, but they will be compared against the column as data, not executed as query logic.

Schema validation — validating the structure and types of incoming data against an expected schema before it touches any query — is the broader structural answer for NoSQL injection. If your schema says `password` must be a non-empty string, the object `{ "$gt": "" }` is rejected at the schema layer before it reaches the database.

### ORM escape hatches

Object-Relational Mappers generate parameterized queries by default. This is one of the most reliable benefits of using a mature ORM: routine queries like "find user by ID" or "list posts by author" are never vulnerable because the ORM builds the query with bind parameters for you, and you never see the SQL.

The risk is the escape hatch. Every ORM provides a way to execute raw SQL or inject raw string fragments into a query — usually for complex queries the ORM's query builder cannot express, or for performance tuning. These escape hatches reintroduce injection if they accept user-controlled strings.

```python
# Vulnerable — Django ORM raw() with string formatting
User.objects.raw(f"SELECT * FROM users WHERE department = '{department}'")

# Safe — Django ORM raw() with parameterization
User.objects.raw("SELECT * FROM users WHERE department = %s", [department])
```

```javascript
// Vulnerable — Sequelize literal() with user input
await User.findAll({
  where: sequelize.literal(`department = '${department}'`)
});

// Safe — Sequelize parameterized
await User.findAll({
  where: { department: department }
});
```

The rule of thumb: any time you write a string that contains SQL and is not a static string literal — any time you interpolate a variable into SQL syntax — you need a parameterized form. Grep your codebase for `raw(`, `literal(`, `query(`, and `execute(` and audit every call.

### Stored procedures: not a magic fix

Stored procedures are sometimes recommended as a solution to SQL injection. They can be, but only if they themselves parameterize their queries. A stored procedure that builds SQL by string concatenation internally is just as vulnerable as application code that does the same. You have only moved the vulnerable code into the database.

The question to ask of any stored procedure is: does it use `sp_executesql` (or its equivalent in your database) with parameters for any values that ultimately come from user input, or does it build a string and execute it? If the latter, parameterization is still needed inside the procedure.

### Server-side template injection

Template engines — Jinja2, Twig, Pebble, Handlebars, Freemarker, and many others — evaluate template syntax to produce HTML or other text output. When user-controlled input is inserted into a template string that is then rendered (rather than being passed as a context variable to a pre-written template), the attacker may be able to inject template syntax.

Depending on the template engine's capabilities, this can range from leaking server-side variables all the way to full remote code execution, because many template engines have access to the host language's object system.

The fix is categorical: user input should always be a **value passed to a static template**, never a fragment of the template itself. The template is code you wrote. The values are data the user supplied. Keep them on separate channels — exactly the same principle as parameterized queries.

### Second-order injection

Most injection analysis focuses on the entry point: user input arrives in a request, is used in a query, injection happens. But there is a subtler variant called second-order injection (also called stored injection).

The sequence is:

1. Attacker supplies a malicious value (e.g., a username like `admin'--`).
2. Application safely stores the value in the database using parameterization. No injection occurs at insertion time.
3. Later, a different part of the application reads that stored value and uses it in a new query — this time without parameterization, perhaps because the developer assumed "data from our own database is safe."
4. Injection occurs at the second use.

This is why the principle is not "sanitize inputs" — it is "parameterize every query that uses a value, regardless of where that value came from." The safety of a query depends on how you build the query, not on where the values were stored.

```mermaid
sequenceDiagram
    participant Attacker
    participant App
    participant Database
    Attacker->>App: submit username "admin'--"
    App->>Database: INSERT username, parameterized, no injection here
    Note over Database: malicious value now sits in storage
    App->>Database: later query built with that stored value, concatenated
    Database-->>App: injection fires at second use
```

*The first query was safe. The stored payload waits until a later, unparameterized query reads it back.*

---

## The workflow (copy this)

Follow these four steps to harden injection in any codebase:

**Step 1 — Find every place input reaches an interpreter.**

For SQL: search for string concatenation near query execution. Grep for `execute(`, `query(`, `raw(`, `literal(`, `cursor.execute(`, and similar function calls. Audit any call that receives a non-static string. Check ORMs for raw-query escape hatches specifically. Check stored procedures for internal string building.

For shell: search for subprocess calls with `shell=True`, `os.system(`, `exec(`, `popen(`, or their equivalents. Flag any call that interpolates a variable into a shell string.

For NoSQL: search for query objects built directly from `req.body`, `request.json`, or equivalent. Flag any place where a user-supplied value is used as a key (not just a value) in a query object.

For templates: search for template rendering calls where the template string itself includes a variable, rather than where a variable is passed as context.

**Step 2 — Replace concatenation with parameterization on every finding.**

For SQL queries, use your database driver's prepared statement API. Pass the template string with placeholders, then pass values separately. Verify the API you use by reading your current driver's documentation — every driver has a slightly different placeholder syntax (`?`, `%s`, `$1`, named parameters). The pattern is the same; the syntax varies.

For shell commands, switch from a shell-invoked string to an argument list. Remove `shell=True` or its equivalent. Each argument that contains user input is a separate element in the list, passed as an opaque value, not parsed by the shell.

For NoSQL, extract scalar values from incoming objects. Validate their types before building the query.

For templates, move user input out of the template string and into the context dictionary passed to a static template.

**Step 3 — For identifiers that cannot be parameterized, validate against an allow-list.**

Identify every place a table name, column name, or other structural SQL token comes from user input or user-influenced configuration. Build an explicit set of permitted identifiers. Reject anything not in that set before the identifier touches the query. If the permitted set is not known at code-write time, derive it from your own schema metadata at startup — not from user input.

**Step 4 — Add input validation as a defense-in-depth second layer.**

Parameterization makes injection structurally impossible for values. Input validation — type checking, range checking, length limits, format checks — adds a second layer that catches malformed input before it reaches the query layer, reduces your attack surface for other vulnerability classes, and surfaces unexpected usage patterns. Input validation is not a substitute for parameterization; it is a supplement.

---

## Produce the artifact

Your deliverable for this lesson is two things: a before/after rewrite of one vulnerable query, and an interpreter inventory table for your stack.

### Before/after: parameterized query rewrite

```
BEFORE (vulnerable — string concatenation):
─────────────────────────────────────────────────────────────────────────────
# Python + psycopg2 example (same shape applies to any driver)

def get_user_by_username(username):
    conn = get_db_connection()
    cur = conn.cursor()
    # BUG: username is interpolated directly into the SQL string.
    # An attacker who controls username can inject arbitrary SQL.
    cur.execute("SELECT id, email, role FROM users WHERE username = '" + username + "'")
    return cur.fetchone()


AFTER (safe — parameterized query):
─────────────────────────────────────────────────────────────────────────────
def get_user_by_username(username):
    conn = get_db_connection()
    cur = conn.cursor()
    # The query template is a static string. The %s placeholder marks
    # where the value will be bound. The value is passed separately
    # as the second argument. psycopg2 sends template and value on
    # separate channels; the value is never parsed as SQL syntax.
    cur.execute("SELECT id, email, role FROM users WHERE username = %s", (username,))
    return cur.fetchone()

WHAT CHANGED:
  - Concatenation (+) replaced with a placeholder (%s).
  - Value passed as the second argument tuple, not in the SQL string.
  - The database receives the template, compiles it, then binds the value.
  - An attacker supplying ' OR '1'='1 gets zero rows; the string is
    compared as data against the username column, not parsed as SQL.
```

### Interpreter inventory table

Fill this in for your own stack. An example below shows the pattern:

```
┌──────────────────────┬──────────────────────────────┬──────────────────────────────────────────────────┐
│ Interpreter          │ Where it appears in our stack │ How we keep data and code on separate channels   │
├──────────────────────┼──────────────────────────────┼──────────────────────────────────────────────────┤
│ SQL (PostgreSQL)     │ API server — user queries,    │ psycopg2 parameterized queries (%s placeholders) │
│                      │ report generation             │ for all values; allow-list for dynamic sort cols │
├──────────────────────┼──────────────────────────────┼──────────────────────────────────────────────────┤
│ OS shell             │ Image processing worker —     │ subprocess.run(["convert", filename, "out.pdf"]) │
│                      │ ImageMagick convert calls     │ — argument list, no shell=True                   │
├──────────────────────┼──────────────────────────────┼──────────────────────────────────────────────────┤
│ Jinja2 (template)    │ Email rendering service       │ All user data passed as context variables to     │
│                      │                               │ static .html templates; no user input in template│
│                      │                               │ strings; autoescape=True in environment config   │
└──────────────────────┴──────────────────────────────┴──────────────────────────────────────────────────┘
```

Your goal: complete a real version of this table for your own codebase, with at least three rows, one of which is SQL. The third column should name the specific mechanism — not just "we use parameterization" but "we use X library's Y function/API."

---

## Pitfalls

**Pitfall 1: Escaping instead of parameterizing**

The tell: code that calls a function like `escape_string()`, `mysql_real_escape_string()`, `addslashes()`, or similar on user input before concatenating it into a query.

Fix: Remove the escaping and replace the concatenation with parameterized placeholders. Escaping is heuristic — it attempts to make data safe to embed in SQL syntax. Parameterization removes data from the SQL parser entirely. Your database driver's parameterization API is the right tool; your database driver's escape function is the fallback-of-last-resort. Use the right tool.

---

**Pitfall 2: Parameterizing the value but concatenating the identifier**

The tell: code like `f"SELECT * FROM {table_name} WHERE id = %s"` where `table_name` is user-influenced but `%s` is correctly parameterized for the value.

Fix: Recognize that the vulnerability is in the table name, not the value. The parameterized value is fine; the concatenated identifier is not. Apply an allow-list check to `table_name` before it touches the query string. If the set of valid table names is small and known, hardcode it. If it is derived from the schema, build it from your own schema metadata at startup.

---

**Pitfall 3: Assuming the ORM makes you immune**

The tell: a team that has migrated to an ORM and assumes that injection is no longer a concern, without auditing raw-query escape hatches. Often discovered when someone adds a complex reporting query using the ORM's `raw()` or `literal()` function and interpolates a filter value for performance.

Fix: Add a grep step to your code review process for ORM raw-query function names (`raw(`, `literal(`, `execute(`, `query(` etc.). Every usage gets a manual audit. Default ORM query builder usage is safe; raw strings are not. Treat raw ORM calls with the same scrutiny as direct driver calls.

---

**Pitfall 4: Trusting stored procedures that internally concatenate**

The tell: a stored procedure is cited as the reason injection is not a concern, without anyone having read the procedure's body. The procedure was written years ago by a developer who built a dynamic query using `EXEC` or equivalent with string concatenation inside.

Fix: Read every stored procedure that accepts parameters and produces a query. If it builds a query string dynamically, either rewrite it to use parameterized execution (`sp_executesql` with parameters in SQL Server, `EXECUTE ... USING` in PostgreSQL, etc.) or replace it with application-side parameterized queries. The location of the vulnerable code (application vs. database) does not change the vulnerability.

---

**Pitfall 5: Missing second-order injection**

The tell: a code review that only looks at whether values entering from the HTTP request are parameterized, without considering values that were read from the database and are now being used in a new query. The reasoning is: "this value came from our own database, so it is safe."

Fix: Parameterize every query, regardless of where the values came from. A value stored in the database was once supplied by a user. If your application ever reads it back and uses it in a query without parameterization, the attacker's stored payload executes at that point. The rule "always parameterize" requires no judgment about data provenance and therefore cannot be bypassed by second-order flows.

---

**Pitfall 6: NoSQL "we don't use SQL" thinking**

The tell: an application uses MongoDB, DynamoDB, Redis, or another NoSQL store and the team concludes that SQL injection is irrelevant without examining whether their query-construction patterns allow operator injection.

Fix: Understand that the injection pattern generalizes to any interpreter that receives a mix of code and data. For MongoDB, the specific risk is operator injection via deserialized request bodies; for others, similar patterns exist. Review your NoSQL query construction with the same question you would ask of SQL: does user-controlled data arrive as a value in a known position, or could it be interpreted as a directive?

---

## Terms used

- **Injection** — A class of flaws where untrusted data changes the meaning of a command sent to an interpreter (SQL, shell, NoSQL, template, LDAP). The root cause is mixing the data channel with the code channel.

- **SQL injection** — Injection into a SQL interpreter, classically via string-concatenated queries; fixed structurally with parameterized queries.

- **Parameterized query** — A query whose template and values travel on separate channels (a prepared statement) so input can never be parsed as SQL syntax; the structural fix for SQL injection.

- **Prepared statement** — The mechanism behind parameterized queries: the database compiles the query structure once and binds values separately, so values are never parsed as SQL syntax.

- **Command injection** — Injection where untrusted data becomes part of a shell command, letting an attacker run arbitrary OS commands; avoided by argument arrays and not invoking a shell.

- **NoSQL injection** — Injection where a request body is deserialized into a query object, letting an attacker inject query operators rather than supply plain values.

- **ORM** — Object-Relational Mapper; parameterizes queries by default but reintroduces injection through raw-query escape hatches and string fragments.

- **Server-side template injection** — Injection where untrusted data is evaluated by a template engine, potentially leading to code execution; avoided by keeping user data as context values passed to static templates, never as part of the template string.

- **Allow-list validation** — Defining the permitted set of inputs or destinations and rejecting everything else; stronger than blocklisting because it fails closed against novel evasions; the correct fix for dynamic SQL identifiers.

- **Escaping** — Transforming characters so an interpreter treats them as data; useful as defense in depth but weaker than parameterization or contextual encoding as a primary fix; heuristic rather than structural.

- **Second-order injection** — An attack where untrusted data is stored, then later read back and used unsafely in a different operation; missed if review only checks the entry point.

- **Sink** — A dangerous operation where untrusted data could cause harm (query execution, shell invocation, template rendering); injection happens when tainted data reaches a sink without passing through separate-channel parameterization.

- **Taint** — A conceptual mark on data indicating it is untrusted; tracing tainted data to sinks is the core of finding injection vulnerabilities in a codebase.

- **Defense in depth** — Layering controls of different kinds (a structural core plus compensating layers) so a single bypass does not equal full compromise; in injection context, parameterization is the structural layer and input validation is a second layer.

---

## Going deeper

**Read:**
- Your database driver's official documentation on prepared statements or parameterized queries. Every driver has a slightly different placeholder syntax and API; reading the current docs for your specific driver is the most important reference here. Do not rely on memory or examples from other drivers.
- Your ORM's documentation on its raw-query escape hatches — the official docs will name the functions and show their safe (parameterized) and unsafe (string-interpolated) forms side by side.
- OWASP's SQL Injection Prevention Cheat Sheet for a taxonomy of parameterization APIs across languages and a discussion of where escaping is and is not an acceptable fallback.

**Practice:**
- Grep your codebase for string concatenation near query execution. A useful starting pattern: any function call that ends in `execute(` or `query(` where the argument is not a static string literal. Audit every hit.
- Take a query you own and deliberately break it by making it vulnerable, then write a test that demonstrates the injection and then verify the parameterized version rejects the payload. Seeing the fix actually block an attack payload is more durable than reading about it.
- Extend your interpreter inventory table to cover every interpreter in your stack, not just the three the artifact requires.

**Bridge to Rung 4 — XSS:**
The injection pattern in this lesson is about data becoming code in a server-side interpreter. Rung 4 is about the same pattern in a client-side interpreter: the browser's HTML and JavaScript parser. When untrusted data is rendered into an HTML response without contextual encoding, the browser parses attacker-controlled strings as HTML tags and script elements. The attacker's payload executes not on your server but in your users' browsers, in the context of your application's session. The structural fix is contextual output encoding — analogous to parameterization in that it keeps data and markup syntax on separate channels — and Content-Security-Policy as a compensating layer. The underlying principle is the same; the interpreter and the blast radius differ.
