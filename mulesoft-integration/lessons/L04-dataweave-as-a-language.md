# L04 — DataWeave as a Language, Not a Mapping GUI

> **The drag-and-drop surface is not the skill**: the Transform Message component is just an editor with a preview pane wrapped around DataWeave source code, and the engineers who stall out mid-career are the ones who never learned to read and write that source directly.

**Tier:** Novice  ·  **Lesson handle:** Write, read, and modify a DataWeave 2.0 script by hand — header directives, selectors, higher-order functions, a user-defined function, and a format change — without ever touching the graphical mapping tree.

---

## Intuition

Picture two translators. The first one only works with a very specific kind of phrasebook — point at a phrase in column A, a line connects it to the matching phrase in column B, and if the sentence you need isn't already printed in the book, you're stuck. The second translator actually speaks both languages. They can hear an idea in one language, understand what it *means*, and construct a brand-new sentence in the other language that expresses it — including sentences nobody wrote down in advance, including sentences that require rearranging clauses, dropping some words, computing a total, or reformatting a date along the way.

The Transform Message component in Mule 4, viewed casually, looks like the phrasebook: a left-hand tree of input fields, a right-hand tree of output fields, and lines you drag between them. Plenty of people build entire careers pointing at that view and never look past it. But that view is not the tool — it is a rendering of the tool. Underneath every one of those drag-and-drop mappings is a script, written in a real language called DataWeave, and that script is what actually executes. The visual mapper is a convenience layer that writes DataWeave source code on your behalf, the same way a form builder writes HTML on your behalf. It's fine for simple, literal field-to-field copies. It falls apart the instant you need a computed value, a conditional, a loop, a lookup against a second payload, or literally any transformation that isn't a straight line from one box to another.

This is the single biggest ceiling separating a MuleSoft developer who can maintain existing integrations from one who can build anything asked of them. If your only skill is dragging lines in the visual mapper, you are permanently capped at "simple renames." The moment a requirement says "sum these line items and add tax," or "only include orders placed in the last 30 days," or "flatten this nested array into a comma-separated string," the visual mapper cannot express it — and you either bail out to hand-write DataWeave, or you don't, and the integration doesn't ship. Learning to read and write DataWeave source directly is not an advanced, optional skill layered on top of Mule development. It is the actual skill. Everything else in a Mule application — the flow, the connectors, the error handlers — exists to get bytes into and out of a DataWeave transformation.

The good news is that DataWeave, once you stop thinking of it as "the Transform Message thing" and start thinking of it as a small functional programming language, is genuinely learnable in an afternoon at the level this lesson covers. It has a predictable two-part structure, a manageable vocabulary of selectors and functions, and — this is the part that makes it worth learning properly instead of copy-pasting — a single unifying idea that explains why it can convert JSON to XML as easily as it sums a list of numbers.

---

## What's actually happening

### The script has exactly two parts: header, then body

Every DataWeave script, no matter how simple or complex, has the same two-part shape. First comes a **header**, a block of directives that set up the environment for the script — what version of the language you're using, what format you're producing, what libraries you're importing, and what named values or functions you want available. Then comes a **body**, which is a single DataWeave expression. Not a sequence of statements, not a series of assignments — one expression, whose evaluated value becomes the transformation's output.

That "one expression" framing is worth sitting with, because it's the part that trips up people arriving from imperative languages. In JavaScript or C#, you're used to writing a sequence of instructions: declare a variable, mutate it, loop, declare another variable, return something at the end. DataWeave's body isn't that. The body is a single expression tree — it might be a big, deeply nested expression full of function calls and conditionals, but conceptually it's one thing: describe the shape of the output, and the engine builds it.

Here is the shape of a header:

```
%dw 2.0
output application/json
import * from dw::core::Strings
var taxRate = 0.08
fun withTax(amount) = amount * (1 + taxRate)
---
```

Reading each directive in order:

- `%dw 2.0` — the version pragma. This line is mandatory and must be the first line of every script; it tells the engine which DataWeave language version to parse the rest of the file as.
- `output application/json` — the **output directive**. It declares the MIME type (and therefore the serialization format) the body's result should be written out as. There is a matching but optional `input <variable> <mimetype>` directive for cases where Mule can't infer the shape of an incoming payload on its own.
- `import * from dw::core::Strings` — pulls functions from a standard-library module into scope, covered in more depth below.
- `var taxRate = 0.08` — a **variable declaration**. Vars in the header are named values, computed once, available anywhere in the body.
- `fun withTax(amount) = amount * (1 + taxRate)` — a **user-defined function**, also covered below.
- `---` — the divider. Everything above this line is header; everything below it is the body, the single expression that produces the output.

That triple-dash is not decorative. It's the literal syntactic boundary the parser uses to know where setup ends and the actual transformation begins.

### Selectors: how you reach into data

Before you can transform data you have to be able to point at pieces of it. DataWeave calls this **selection**, and it has a small family of selector operators that all read left to right, like a path.

The single-dot selector reaches one level down: `payload.customer.name` walks from the payload into a `customer` object, then into its `name` field. This is the selector you'll use the overwhelming majority of the time, and it should feel unremarkable — it's the same mental model as dotted property access in almost any language.

The **descendant selector**, written as two dots (`..`), does something a single dot can't: it searches at *any* depth below the starting point, not just one level down. `payload..price` finds every field named `price` anywhere underneath `payload`, no matter how deeply nested, and returns them as an array. This is useful and also a little dangerous — it's convenient when you genuinely don't know or don't care about the exact path, but it can silently sweep up a field you didn't intend to match if two different objects happen to share a field name. Reach for the explicit single-dot path when you know the shape of your data; reach for the descendant selector when you're deliberately searching.

There is also a **multi-value selector**, written with a double dot immediately followed by brackets in some contexts, and more commonly encountered as the array-index and range selectors: `payload.items[0]` gets the first item of an array (DataWeave arrays are zero-indexed), and `payload.items[0 to 2]` gets a range of items. A closely related idea is selecting multiple keys out of an object at once by naming them together, which is how you'd pull a handful of specific fields out of a wide object without listing every unrelated field.

One more selector worth knowing by sight even though this lesson won't lean on it heavily: the **attribute selector**, written with an `@` — `payload.order.@id` reaches an XML attribute rather than a child element, which matters constantly once you're working with XML input, since XML distinguishes between child elements and attributes in a way JSON simply doesn't have a concept for.

### The core function vocabulary: map, filter, reduce, groupBy, orderBy, pluck, distinctBy

Selectors get you *to* data. This next set of functions is how you *transform collections* of data, and it's the vocabulary that does the actual work in almost every real script you'll write. All of these are **higher-order functions** — they take a function as an argument and apply it across a collection — which is the single most important idea to internalize if you're coming from a purely declarative or drag-and-drop background.

- **`map`** transforms every element of an array into something else, one-to-one. Given an array of order line items, `payload.lineItems map (item) -> item.price * item.quantity` produces a new array of the same length, where each entry is that line's total. Shape in, same shape out, different values.
- **`filter`** keeps or discards elements based on a condition, without changing the elements that survive. `payload.orders filter (order) -> order.status == "shipped"` returns only the shipped orders, unchanged, in whatever order they originally appeared.
- **`reduce`** collapses an array down into a single accumulated value — a sum, a concatenated string, a running total, a single merged object. It's the one of this group that genuinely changes the shape of the output from "a collection" to "one thing."
- **`groupBy`** buckets an array into an object, keyed by whatever expression you give it. `payload.orders groupBy (order) -> order.region` turns a flat array of orders into an object whose keys are region names and whose values are arrays of the orders in that region. This is the function you reach for the moment a requirement says "group by" in plain English.
- **`orderBy`** sorts an array by a derived key without needing you to write comparison logic yourself — `payload.orders orderBy (order) -> order.orderDate` sorts ascending by date.
- **`pluck`** is specifically for objects, not arrays: it walks the key/value pairs of an object and lets you produce a new array from them, commonly used to pull just the values (or just the keys) out of an object into a flat array.
- **`distinctBy`** removes duplicates from an array based on a derived key, keeping the first element seen for each distinct key value — useful for de-duplicating a list of records by ID without hand-rolling a seen-set.

The decision guide below is the practical payoff of learning these as a set rather than in isolation: most transformation requirements map cleanly onto exactly one of these functions once you correctly identify what shape change is actually being asked for.

### Conditionals: if-else and match-case

DataWeave has two ways to branch, and they solve different problems. **`if-else`** is the ordinary one: `if (order.total > 100) "high-value" else "standard"` evaluates a boolean condition and picks one of two expressions. Because the body of a script (and the body of most functions) is a single expression, `if-else` in DataWeave is always an expression that produces a value — there's no such thing as an `if` with no corresponding value on both branches, unlike statement-oriented languages where an `if` without an `else` is perfectly normal.

**`match`** is DataWeave's pattern-matching construct, and it's the right tool when you have more than two branches, or when you want to branch on the *shape or type* of a value rather than a boolean condition. A `match` expression tries a series of `case` clauses in order and evaluates whichever one first matches the input — matching against literal values, types, or structural patterns — with a final catch-all `else` case for anything that doesn't match any of the specific clauses. Reach for `if-else` when you have one true/false condition; reach for `match` when you have several distinct possibilities to branch across, especially when they're keyed on the type or shape of the value rather than a simple boolean test.

### Coercion: turning one type into another with `as`

Real-world data arrives as the wrong type constantly — a price comes in as the string `"19.99"` instead of a number, a date comes in as a string in some particular format instead of a proper date value. DataWeave's coercion operator is `as`, and it's how you fix this deliberately rather than hoping implicit conversion does the right thing.

`payload.price as Number` converts a string (or another compatible type) into DataWeave's `Number` type, so it can be used in arithmetic rather than string concatenation. Dates are the case where coercion needs an extra hint, because there's no single universal date string format: `payload.orderDate as Date {format: "yyyy-MM-dd"}` tells the engine exactly how to parse the incoming string into DataWeave's `Date` type, using a format pattern you supply. Get the format pattern wrong and the coercion fails loudly rather than silently producing garbage, which is the behavior you want from a type system doing its job.

### Beyond the basics: functions, types, modules, and imports

Everything above is enough to write real transformations, but it's still working script-by-script, with no way to share logic between scripts or give it real structure. Four more features are what let DataWeave scale past a single Transform Message component into something closer to an actual codebase.

**User-defined functions with `fun`** let you name a piece of transformation logic once and call it by name repeatedly, exactly like a function in any general-purpose language: `fun formatCurrency(amount) = "$" ++ (amount as String {format: "#,##0.00"})` (the `++` here is DataWeave's array/string concatenation operator). Once declared in the header, `formatCurrency` is available anywhere in the body, and you stop repeating the same formatting expression in five different places in the same script.

**Custom types** let you name a shape once instead of re-describing it inline every time you reference it — useful the moment a function's input or a variable's expected structure is complicated enough that spelling it out inline hurts readability more than it helps.

**Standard-library modules** are namespaced collections of built-in functions that go beyond the always-available core operators. `dw::core::Strings` holds string-manipulation helpers (case conversion, trimming, padding, and similar operations beyond the handful of string operators available by default). `dw::core::Arrays` holds array helpers beyond `map`/`filter`/`reduce`. `dw::core::Binaries` holds operations for binary data — including, as of DataWeave 2.11, Base64 encode/decode functions that stream their input in chunks rather than loading an entire payload into memory at once, which matters directly the first time you run a large-file transformation and watch memory usage instead of assuming it'll just work. None of these modules' functions are available by default — you bring them into scope with an `import` directive in the header, exactly like the `import * from dw::core::Strings` line shown earlier.

**`import`** is also how you reach outside the standard library, to logic your own team has written — a shared library of functions, types, or variables that more than one script or more than one application needs, so the logic is written once and imported everywhere it's needed instead of copy-pasted. This is precisely the scenario that DataWeave 2.12's new `private`, `internal`, and `@VisibleTo` annotations were introduced to support: once a script is being shared and imported by other projects, you often want to expose some functions or types as its public API while keeping others as internal implementation details that outside importers can't reach — the same encapsulation problem every programming language with a module system has to solve, and DataWeave 2.12 gives you real language-level annotations to solve it instead of a documentation convention nobody enforces.

### The canonical-model insight: format conversion is not a special skill

Here is the idea that, once it clicks, makes the rest of DataWeave feel unified instead of like a pile of separate tricks: **DataWeave doesn't transform JSON, or transform XML, or transform CSV. It parses whatever format it's given into one internal, format-agnostic model, transforms that internal model with the same expression language every time, and then serializes the result out to whatever format you asked for.**

That internal model is the same regardless of source: an object with named fields, an array of values, a scalar of some type. When you write `payload.customer.name`, you are navigating that internal model — not "JSON navigation" or "XML navigation." The exact same selector syntax, the exact same `map`/`filter`/`reduce`, the exact same `if-else`, work identically whether the data originally arrived as JSON, XML, CSV, a Java object off a connector, or anything else DataWeave can read.

The direct consequence is that **the only thing that changes between "map JSON to JSON," "convert CSV to JSON," and "convert a Java object to XML" is the `output` directive in the header** — plus, for some formats, an `input` directive telling the parser how to read the source. The transformation logic in the body doesn't know or care what format the data started or ends as. This is why an experienced DataWeave developer doesn't think of "CSV-to-JSON conversion" as a separate skill from "JSON-to-JSON reshaping" — it's the identical skill, with one line of header changed.

The diagram below is the entire idea in one picture: many formats flow in, get parsed to one shared model, get transformed once, and flow back out to many formats — and the "transform once" step in the middle is everything this lesson has been teaching.

```mermaid
flowchart LR
    J["JSON input"] --> P["Parser<br/>(input directive)"]
    X["XML input"] --> P
    C["CSV input"] --> P
    JV["Java object input"] --> P
    P --> M["Internal DataWeave model<br/>(objects, arrays, scalars)"]
    M --> T["Transformation<br/>(the body expression:<br/>selectors, map/filter/reduce,<br/>if-else, match)"]
    T --> S["Serializer<br/>(output directive)"]
    S --> J2["JSON output"]
    S --> X2["XML output"]
    S --> C2["CSV output"]
    S --> JV2["Java object output"]
```

### How the pieces of a script fit together

It's worth seeing the anatomy of a script laid out structurally, because the header/body split, and the fact that vars, funs, and types are all just named things sitting in the header available to the one body expression, is easier to hold in your head as a picture than as prose.

```mermaid
classDiagram
    class DataWeaveScript {
        header
        body
    }
    class Header {
        %dw 2.0 (version, mandatory first line)
        output directive (MIME type)
        input directive (optional)
        import statements
    }
    class Vars {
        var name = expression
    }
    class Funs {
        fun name(params) = expression
    }
    class CustomTypes {
        type Name = shape
    }
    class Body {
        single expression
        produces the output value
    }
    DataWeaveScript --> Header
    DataWeaveScript --> Body
    Header --> Vars
    Header --> Funs
    Header --> CustomTypes
    Body ..> Vars
    Body ..> Funs
    Body ..> CustomTypes
```

The dotted arrows from `Body` down to `Vars`, `Funs`, and `CustomTypes` are the point: everything declared in the header exists to be *used* by the one expression in the body. The header has no effect on its own — it's entirely in service of that final expression.

### Choosing the right collection function

The most common way beginners get stuck isn't syntax — it's picking the wrong function for the shape change they actually need. This decision guide walks through the question to ask yourself: does the output have the same number of elements as the input, fewer, one, or a regrouped/reordered version of the same elements?

```mermaid
flowchart TD
    Start["I have an array and need<br/>to produce something from it"] --> Q1{"Does the output have<br/>the same number of elements,<br/>one output per input element?"}
    Q1 -->|"Yes"| MAP["Use map<br/>(transform each element)"]
    Q1 -->|"No"| Q2{"Am I removing some<br/>elements based on a condition,<br/>keeping the rest unchanged?"}
    Q2 -->|"Yes"| FILTER["Use filter<br/>(keep/discard by condition)"]
    Q2 -->|"No"| Q3{"Do I need to collapse<br/>the whole array into<br/>one single value?"}
    Q3 -->|"Yes"| REDUCE["Use reduce<br/>(sum, concatenate, merge)"]
    Q3 -->|"No"| Q4{"Do I need to bucket<br/>elements into groups<br/>by some derived key?"}
    Q4 -->|"Yes"| GROUPBY["Use groupBy<br/>(object keyed by that value)"]
    Q4 -->|"No"| Q5{"Do I need the same<br/>elements, just reordered?"}
    Q5 -->|"Yes"| ORDERBY["Use orderBy<br/>(sort by derived key)"]
    Q5 -->|"No"| Q6{"Am I extracting one field<br/>from every key/value pair<br/>of an object?"}
    Q6 -->|"Yes"| PLUCK["Use pluck<br/>(object to a derived array)"]
    Q6 -->|"No"| Q7{"Do I need to remove<br/>duplicate elements by<br/>a derived key?"}
    Q7 -->|"Yes"| DISTINCTBY["Use distinctBy<br/>(first element per key)"]
    Q7 -->|"No"| RETHINK["Re-state the shape change<br/>in plain English, then re-check<br/>this list"]
```

That last box matters as much as the others. When none of these seven functions obviously fit, the almost-always-correct move is to go back to plain English — "for every X, I need Y" — because DataWeave's collection functions map onto plain-English shape descriptions extremely directly once the description itself is precise.

---

## The workflow (copy this)

1. **State the shape change in plain English before writing anything.** "For each order, compute the line total" (→ `map`). "Only orders from the last 30 days" (→ `filter`). "One combined total across all orders" (→ `reduce`). "Orders bucketed by region" (→ `groupBy`). Naming the shape change first tells you which function you need before you've written a line of DataWeave.
2. **Write the header before the body.** `%dw 2.0`, then `output`, then any `import` lines, then any `var`/`fun` declarations you know you'll need — even if you fill in `fun` bodies last. This forces you to decide the output format up front instead of discovering halfway through the body that you forgot it.
3. **Write the body as selectors first, transformations second.** Start by writing the plain selector path to the data you need (`payload.orders`), confirm in the preview that it resolves to what you expect, and only then wrap it in the `map`/`filter`/`reduce`/etc. that does the actual transformation.
4. **Coerce types explicitly wherever data crosses a boundary.** Anything arriving as a string that you intend to do arithmetic or date logic on gets an explicit `as Number` or `as Date {format: ...}`. Don't rely on implicit coercion for anything you're about to do math or comparisons on.
5. **Extract repeated logic into a `fun` the second time you write it, not the fifth.** If you're about to paste the same expression into a second place in the same script, that's the signal to name it as a function instead.
6. **Check the format conversion separately from the transformation logic.** If a script's job is genuinely just "same shape, different format" (JSON to XML with no field changes), confirm that by writing the simplest possible body — often just `payload` — and changing only the `output` directive. Don't let format-conversion tasks trick you into writing transformation logic that isn't actually needed.

---

## Produce the artifact

Write, by hand — not through the visual mapper — a DataWeave script with this header/body structure:

```
%dw 2.0
output application/json
import * from dw::core::Strings
var taxRate = 0.08
fun withTax(amount) = amount * (1 + taxRate)
---
{
    orderCount: sizeOf(payload.orders),
    totalWithTax: payload.orders reduce ((order, acc = 0) -> acc + withTax(order.amount)),
    shippedOrders: payload.orders filter (order) -> order.status == "shipped",
    ordersByRegion: payload.orders groupBy (order) -> order.region,
    orderSummaries: payload.orders map (order) -> {
        id: order.id,
        amount: order.amount as Number,
        label: if (order.amount as Number > 100) "high-value" else "standard"
    }
}
```

Then do these three follow-up exercises against the same input payload, each one exercising a different piece of this lesson:

1. **Change only the `output` directive** to a different format and confirm the body needs zero changes to produce a structurally equivalent result in the new format — this is the canonical-model insight made concrete.
2. **Add a `match` expression** in place of the `if-else` label logic, with at least three `case` branches (for example, "high-value," "standard," and a fallback), so you've used both conditional forms in the same script.
3. **Move `withTax` into its own reasoning:** write down, in a comment, why `taxRate` lives in the header as a `var` rather than being hard-coded inside the `fun` — the answer is that a `var` is the natural place for a named constant the function body depends on but shouldn't own.

---

## Pitfalls

**Pitfall 1: Treating the Transform Message graphical view as the ceiling of what's possible**

The tell: a requirement needs a computed value, a conditional, or a lookup, and the instinct is "I don't think the mapper can do that" followed by giving up or asking someone else to write it.

Fix: remember the mapper is only a view onto DataWeave source. Click into the source/code view of the Transform Message component and write the expression directly. There is no transformation the graphical mapper can do that the underlying DataWeave language can't — the mapper is strictly a subset of what's expressible in source.

---

**Pitfall 2: Reaching for the descendant selector (`..`) out of laziness**

The tell: using `payload..fieldName` to grab a value because it's shorter than writing out the full path, on data whose shape you actually know.

Fix: use the descendant selector only when you genuinely don't know or don't control the depth of the field you're after. On known, structured data, write the explicit path (`payload.customer.address.city`). The explicit path fails loudly (returns null, or the DataWeave engine's expected-value warning) when the shape changes; the descendant selector can silently pick up a same-named field from an unrelated part of the document and hand you the wrong value with no error at all.

---

**Pitfall 3: Forgetting that the body is one expression, not a sequence of steps**

The tell: trying to write DataWeave the way you'd write imperative code — declare something, then declare another thing, then compute a final result — and getting confused when the body doesn't parse.

Fix: everything that isn't a `var` or `fun` declaration in the header has to end up as part of the single expression tree that is the body. If you need several intermediate named values, declare them as `var`s in the header (or, for values local to one function, as parameters), then reference them in the one expression that produces the output.

---

**Pitfall 4: Coercing dates without a format string, or with the wrong one**

The tell: `payload.orderDate as Date` throws a coercion error, or silently produces an unexpected date, because the incoming string doesn't match DataWeave's default date parsing assumption.

Fix: whenever the incoming date isn't already in a standard, unambiguous format, always supply an explicit `{format: "..."}` alongside the `as Date` coercion, matching the exact pattern of the source string. Don't guess-and-check against one sample date — dates like `01/02/2026` are ambiguous between month-first and day-first conventions, and a script that "works" against one test value can silently misparse a different one.

---

**Pitfall 5: Assuming format conversion requires different techniques per format pair**

The tell: approaching "convert this CSV to JSON" as a fundamentally different problem from "reshape this JSON," and looking for CSV-specific transformation tricks.

Fix: apply the canonical-model insight directly. Write the `input`/`output` directives for the formats involved, then write the body exactly as you would for any same-format transformation, using the same selectors and higher-order functions covered in this lesson. The format is a header concern; the transformation logic is not.

---

**Pitfall 6: Copy-pasting the same expression into multiple places in a script instead of naming it**

The tell: the same multi-step calculation — a currency formatter, a discount calculation, a validity check — appears verbatim two or three times in one script's body.

Fix: pull it into a `fun` in the header the moment it's duplicated a second time, and call the named function everywhere it's needed. This isn't just style — it's the same discipline that later makes it possible to move that function into a shared library other scripts can `import`, once more than one application needs it.

---

## Terms used

- **Transform Message component:** the Mule 4 flow component whose visual mapping UI is a graphical editor over a DataWeave script; the script, not the UI, is what actually executes.
- **Header:** the top portion of a DataWeave script — version pragma, `output`/`input` directives, `import` statements, `var` and `fun` declarations — ending at the `---` divider.
- **Body:** the single expression below the `---` divider whose evaluated result becomes the script's output.
- **Output directive:** the `output <mimetype>` header line declaring the format the body's result will be serialized to.
- **Input directive:** the optional `input <name> <mimetype>` header line telling the parser how to read a named input when it can't be inferred automatically.
- **Selector:** an operator that navigates into data — single-dot for one level down, `..` (descendant) for any depth below, array-index/range selectors for positions within an array, `@` for XML attributes.
- **Higher-order function:** a function that takes another function as an argument, applying it across a collection — `map`, `filter`, `reduce`, `groupBy`, `orderBy`, `pluck`, `distinctBy` are all higher-order functions in DataWeave.
- **`map` / `filter` / `reduce` / `groupBy` / `orderBy` / `pluck` / `distinctBy`:** the core collection-transformation vocabulary — one-to-one transform, conditional keep, collapse-to-one-value, bucket-by-key, sort-by-key, object-to-array extraction, and de-duplicate-by-key, respectively.
- **`if-else`:** DataWeave's two-branch conditional expression, always producing a value on both branches.
- **`match`:** DataWeave's multi-branch pattern-matching expression, trying `case` clauses in order against a value's literal content, type, or structure.
- **Coercion (`as`):** the operator that explicitly converts a value from one DataWeave type to another, optionally with a format hint (as with `as Date {format: "..."}`).
- **`fun`:** the keyword declaring a user-defined function in the header, callable by name from the body.
- **`var`:** the keyword declaring a named value in the header, computed once and available throughout the body.
- **Custom type:** a named, reusable description of a data shape, declared in the header and referenced elsewhere in the script.
- **Module (e.g. `dw::core::Strings`, `dw::core::Arrays`, `dw::core::Binaries`):** a namespaced collection of standard-library functions brought into scope with `import`.
- **`import`:** the header directive bringing functions, types, or variables from a standard-library module or a shared library into scope for the current script.
- **`private` / `internal` / `@VisibleTo` annotations:** DataWeave 2.12 additions letting a script author mark functions or types as not part of its public, importable surface — real encapsulation for shared libraries, as opposed to a documentation convention.
- **Canonical model:** the internal, format-agnostic representation (objects, arrays, scalars) that DataWeave parses every input format into and serializes every output format out of, which is why the same transformation logic applies regardless of source or destination format.
- **DataWeave version tracking:** the fact that the DataWeave language version ships alongside the Mule runtime minor version — DataWeave 2.12.0 with Mule 4.12.0, DataWeave 2.11.x with Mule 4.11 — so a script's available language features depend on which Mule runtime it targets.

---

## Going deeper

The next lesson, L05, moves from the transformation layer to the contract layer: writing the RAML or OAS specification that a Mule application implements, and using APIkit to scaffold flows directly from that contract. Where this lesson was about shaping data once it's already inside a flow, L05 is about defining the shape of the API itself before any flow exists — the spec-first discipline that determines what your Transform Message components will actually need to produce.

Two habits from this lesson carry forward directly. First, the instinct to state the shape change in plain English before writing DataWeave will serve you again when reading a RAML/OAS response schema and figuring out what your transformation needs to build to satisfy it. Second, the canonical-model insight — that DataWeave doesn't care what format data arrives or leaves in — is exactly why API-led connectivity's layered architecture (covered in L02) works at all: a System API can speak whatever format the backend system demands, and a Process or Experience API sitting in front of it can reshape that into whatever format its consumers need, because the reshaping step in the middle is the same DataWeave skill regardless of which formats are on either side.

If you want to go beyond this lesson's scope, the natural next reading is the standard-library modules only touched on here — `dw::core::Arrays` and `dw::core::Objects` in particular carry a large amount of the day-to-day utility functions (working with keys, values, flattening, deep merges) that come up constantly once real transformations start growing beyond a single `map`/`filter`/`reduce` chain.
