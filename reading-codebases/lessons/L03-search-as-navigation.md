# Lesson 3 — Search as the Primary Navigation Verb

> **The fastest way through a large codebase is not reading — it is asking questions and jumping to answers.** Search is the verb that carries you from a symptom to the code that caused it, from a user-visible string to the logic behind it, from a name you just saw to every place it's used.

**Tier:** Novice  ·  **Lesson handle:** A search log — the exact query (string/regex + filters) that found a feature from a user-visible symptom, plus one case where find-references/go-to-definition beat grep and why.

---

## Intuition

Imagine a university research library with three hundred thousand books. Nobody — not even the head librarian — navigates it by starting at shelf A1 and walking until they find what they need. That would take weeks, and you would still miss half of it. What the library has instead is a catalog: a keyword index that maps a subject, author, or title fragment to a shelf location. You search the catalog, get a location, walk to that shelf, and you are already standing in the right section. You might browse one row of adjacent books from there, but the walk itself was nothing — the catalog did the work.

A large codebase is that library. The files on disk are the books. The text inside them — error messages, route paths, function names, config keys, SQL table names, UI labels — is the content. Content search (ripgrep, your editor's "find in files") is the keyword catalog. Symbol-aware navigation (go-to-definition, find-all-references) is the structured author/title index, the one that knows which books are by the same author and which ones cite each other. You don't walk the stacks. You use both catalogs, choosing the right one for the question you're trying to answer.

The mental shift this lesson is asking you to make is subtle but fundamental: stop thinking of search as "the thing I do when I'm lost" and start thinking of it as "the primary verb of navigation." You are not lost. You are asking a question. The question always has a most-specific foothold — some string of text, some symbol name, some pattern — and your job in the first ten seconds is to identify that foothold and search for it. Everything after that is refinement.

---

## What's actually happening

### Content search — ripgrep and editor find-in-files

Content search is brute-force pattern matching over the raw bytes of every file. Tools like ripgrep (`rg`) do this very fast — they are designed to recurse a directory tree, skip binary files and common junk directories (`.git`, `node_modules`, `target`, `__pycache__`), and return every line that matches. Your editor's "find in files" panel does the same thing with a GUI around it.

Content search has no model of the language. It does not know that two functions named `render` are different symbols. It does not know that a string is inside a comment. It treats the file as text. This is both a weakness and a strength. The weakness is precision: if you search for a short, common word, you will get thousands of hits across unrelated files. The strength is breadth: it finds strings in template files, in SQL embedded as string literals, in YAML config, in shell scripts, in Markdown docs, in test fixture files — anywhere the text appears, regardless of language or file type.

The single highest-value foothold for content search is a **user-visible string**: an exact error message the user saw in the browser, an exact route path from the network tab, an exact config key from a settings file, an exact label from the UI. These strings are valuable because they appear verbatim, in one place, close to the logic that produces them. When a user reports "I get the error 'subscription limit reached'", that phrase almost certainly appears as a string literal somewhere in the codebase. One search and you are standing next to the code that raises it. No amount of architectural knowledge gets you there faster.

### Narrowing — filters, globs, and boundaries

A raw content search often returns too many results. The solution is never to give up — it is to add constraints until the signal-to-noise ratio is acceptable. The three main constraint tools are:

**File-type and path filters.** Most search tools let you restrict the search to certain file extensions or path patterns. In ripgrep: `rg "subscription limit" --type ts` to search only TypeScript files, or `rg "subscription limit" -g "src/billing/**"` to restrict to a subdirectory. In your editor, the "files to include" box does the same job. If you're looking for a backend error, restrict to the backend. If you're looking for a UI string, restrict to frontend templates. This single habit cuts noise by an order of magnitude.

**Word boundaries.** Searching for `user` will match `user`, `users`, `username`, `userAgent`, `superuser`, and so on. Adding a word boundary (`\buser\b` in regex) matches only the standalone word. Not every search tool exposes this as a flag — in ripgrep you write it into the pattern itself or use `-w` for whole-word matching.

**Case sensitivity.** By default most tools are case-sensitive, which is usually what you want. Occasionally the text you're searching for is inconsistently capitalized across the codebase (error messages that appear in both title case and lowercase, config keys that vary). Turn off case sensitivity when hunting for those.

**Longer literals.** The most reliable narrowing is simply making the search string longer. Instead of `error`, search `subscription limit reached`. Instead of `send`, search `sendPasswordResetEmail`. The more specific the string, the fewer false positives.

The refinement loop looks like this: run the search, count the hits, if the count is overwhelming add one constraint and re-run. You are rarely more than two or three refinements away from a useful result.

```bash
rg "Your trial has expired"                     # unfiltered — see the spread first
rg "Your trial has expired" -g "src/billing/**" # narrowed to the likely directory
rg "\bDB_HOST\b" -i                             # whole-word, case-insensitive
```
*Three refinements of the same search: broad, path-filtered, then whole-word/case-insensitive.*

### Regex for patterns, not just fixed strings

Sometimes you don't know the exact string — you know the shape of it. This is where regular expressions earn their place. Some concrete examples of when regex beats a fixed string:

- You want to find every HTTP route definition but they're written as `router.get("/some/path", ...)` with different paths — the pattern `router\.(get|post|put|delete|patch)\(` finds them all.
- You want to find every place a particular config key is read, but the key might be accessed as `config.get("DB_HOST")` or `os.environ["DB_HOST"]` or `process.env.DB_HOST` — a regex across the key name `DB_HOST` with no method-specific prefix finds all three.
- You want to find every SQL query that touches a table without knowing what the queries look like — `FROM\s+users\b` finds `FROM users` regardless of whitespace.

Regex is not always the right tool. When you have an exact string, use it — it's faster to type and produces fewer surprises. Reach for regex when the thing you're looking for is a pattern: a shape, a family of names, a structural form.

One practical note: resist the urge to write a very clever regex that matches everything in one shot. A moderately specific regex that returns twenty hits and requires a ten-second visual scan is better than a clever one that takes you twenty minutes to write and debug. The goal is to get to the right file, not to write beautiful regular expressions.

### Symbol-aware navigation — go-to-definition and find-references

Language servers (LSP) give your editor a structural understanding of the code. When you invoke go-to-definition on a function call, the language server follows the actual import graph and type information to find that function's declaration — not just a textual match of the name. When you invoke find-all-references on a type name, you get every use of that specific symbol, not every textual occurrence of a word that happens to spell the same.

This structural awareness is the key distinction. Content search finds the text; symbol navigation finds the thing. The difference matters most when:

- **Names are overloaded.** If a codebase has fifteen things named `handle` or `process` or `render`, content search for `handle` returns all of them. Find-references on the specific `handle` you care about returns only the callers of that one function.
- **You want every caller, not just one.** If you need to understand everywhere a function is used to assess the blast radius of changing it, find-all-references gives you the complete list. Grep might miss callers that use an aliased import, or a re-export, or a different spelling of the same symbol.
- **You want to jump to a declaration across files.** Go-to-definition is faster than grep when you have a symbol name in front of you — one keystroke, instant navigation, no need to think about what file it might be defined in.

Symbol navigation has blind spots too. It generally works best in statically typed languages (TypeScript, Go, Rust, Java, C#). In dynamically typed languages (Python, Ruby, JavaScript without TypeScript), the language server's confidence varies — it can often still navigate, but it may miss some call sites where the type couldn't be inferred. In templates, SQL strings, shell scripts, or config files, the language server simply has no model; those are invisible to it.

### The grep vs. LSP spectrum — choosing the right tool

Think of this as a spectrum with two poles:

**Grep wins when:**
- You're searching for a string that appears verbatim in the code (error messages, route paths, config keys, SQL table names, environment variable names, feature flag names, UI labels).
- The target spans multiple languages or file types in one search (backend error code + frontend display string + test fixture + documentation).
- The names involved are dynamically constructed at runtime (a function whose name is built from a string — `handler_${event.type}` — will never be reachable by find-references).
- You're in a language where the LSP's reference coverage is incomplete.
- You want to search across comments, documentation strings, and test descriptions.

**LSP wins when:**
- You have a specific symbol in front of you and want every structural caller or implementor.
- The symbol name is short or common, making grep too noisy.
- You're doing a renaming or refactor assessment and need precision, not just coverage.
- You want to follow the actual type hierarchy — who implements this interface, what is this abstract method's concrete implementation.
- You need the exact declaration of a function, not just a file that mentions its name.

In practice you use both in the same session. You often start with grep — because you're starting from a symptom, not a symbol — and then switch to LSP once you're inside the code and holding a specific symbol name you want to follow. The handoff is natural: grep gets you to the right file, LSP navigates you within and across files once you're oriented.

---

## The workflow (copy this)

This is the standard procedure for navigating from a user-visible symptom to the code behind it.

**Step 1: Identify the most specific user-visible string.**
Start from whatever surface prompted the question: an error message, a network request path, a UI label, a log line, a config key name, a feature flag. Write it down exactly as it appears. The more specific and unusual the string, the better your first search will be. "Error" is useless. "Your trial has expired and your account has been locked" is almost certainly unique.

**Step 2: Run the content search with no filters first.**
`rg "Your trial has expired"` — let it run across the whole repo. Look at the count and the file spread. If you get two or three results, you're done with step 2. If you get fifty results spread across thirty files, proceed to step 3.

**Step 3: Add the cheapest constraint that cuts noise.**
Usually this is a file type or path filter. If the string is a UI label, add `--type tsx` or `-g "src/frontend/**"`. If it's a backend error, add `--type go` or `-g "pkg/**"`. Re-run. If the results are now manageable, stop narrowing.

**Step 4: Add word boundary or case constraints if still noisy.**
If the literal is a short word that matches as a substring elsewhere, add `-w` (whole word) or rewrite as `\b<term>\b`. If capitalization is inconsistent, add `-i`. Re-run.

**Step 5: Scan the results, pick the most likely file.**
Read the short context around each result. You're looking for the file that is doing the logic, not the file that is just displaying or logging. A file in `src/billing/` that defines a function named `checkTrialExpiry` is more interesting than a test fixture that contains the error text.

**Step 6: Open that file and locate the symbol you want to follow.**
You are now at the foothold. Read the immediate context — the ten to twenty lines around the match. Find the function or handler that produces or consumes this string.

**Step 7: Switch to symbol navigation for the next hop.**
Put your cursor on a function name, type name, or identifier that you want to trace further. Use go-to-definition if you want to see its declaration. Use find-all-references if you want to see everything that calls or depends on it. You are now using the structured catalog instead of the keyword catalog — because you have a specific symbol, not just a symptom.

**Step 8: Log your search.**
Write down: the query you used, the filters you applied, the file you landed in, and why you chose that file over the alternatives. This is the artifact for this lesson, but it's also genuinely useful — you will need to re-navigate to this spot, and the log saves you the discovery work.

---

## Produce the artifact

Your deliverable is a search log. It has two parts.

```
=== SEARCH LOG ===

--- Part A: Symptom to code via content search ---

Symptom / starting point:
  [The user-visible string, error message, route, config key, or log line you started with]

Query 1:
  Command: rg "<literal>" [flags]
  Hits: [approximate count]
  Assessment: [too broad / too narrow / useful]

Query 2 (if needed):
  Command: rg "<refined>" [additional flags]
  Hits: [approximate count]
  Assessment: [too broad / too narrow / useful]

Query 3 (if needed):
  Command: rg "<further refined>" [additional flags]
  Hits: [approximate count]
  Assessment: [landed]

Landing file: [path/to/file.ext]
Landing function/line: [function name or line number]
Why this file over the alternatives: [1-2 sentences]

--- Part B: One case where LSP beat grep ---

Symbol in question: [the function/type/method name]
Why grep was wrong tool here:
  [one of: name too common / overloaded / aliased / dynamic / needed structural completeness]
LSP action used: [go-to-definition / find-references / symbol search]
What it revealed that grep would have missed:
  [1-2 sentences — the concrete extra value]
```

Fill this out for one real feature in whatever codebase you're working in. The point is not the document itself — it is the habit: making your search explicit enough to write down, so you can see where it was sharp and where it was sloppy.

---

## Pitfalls

**Pitfall 1: Grepping a word that's everywhere**
The tell: you search for `error`, `handler`, `user`, `request`, `get`, or any other word that the entire codebase is saturated with. You get fifteen hundred hits. You feel lost.
Fix: never search a word shorter than about eight characters unless it's genuinely unusual for this domain. Use the most specific phrase available. If you only have a short word, add a longer context — the line around it, the function it appears in, the error code that accompanies it. `error` is useless; `error code 4031` is a scalpel.

**Pitfall 2: Forgetting that user-visible strings may be assembled, not literal**
The tell: you search for the exact error message the user saw, get zero results, and conclude it isn't in the codebase.
Fix: user-visible strings are sometimes built from parts at runtime (interpolation), stored under a translation key (i18n), or assembled by a template. If the literal search fails, try searching a stable fragment that is unlikely to be generated — the most unusual substring, not the whole sentence. Try searching for the i18n key if you can guess its shape. Try searching for a nearby identifier you can infer from the context. If you know the message comes from the backend, look for the error code alongside it.

**Pitfall 3: Trusting grep for call-site completeness on overloaded names**
The tell: you grep for `processPayment`, find six call sites, and start assessing blast radius. But the codebase has three different `processPayment` functions in different modules, and grep finds all six combined.
Fix: once you're inside the code and holding a specific symbol, switch to find-references. Let the language server give you the structurally correct set of callers for that one function. Grep for the initial foothold; LSP for the precise inventory.

**Pitfall 4: Ignoring case and whole-word defaults**
The tell: you search for `Invoice` and miss all the places where it's referenced as `invoice` (lowercase) in JSON config, SQL queries, or Python files where the convention is snake_case. Or you search for `id` and match `userId`, `clientId`, `invalid`, `middleware`, and fifty other things.
Fix: consciously decide whether the search should be case-sensitive before you run it. For user-visible strings and error messages, exact case usually works. For symbol-like names in a polyglot codebase, try both cases or use a case-insensitive search for the first pass. Add `-w` (whole word) when the term is short and appears as a substring elsewhere.

**Pitfall 5: Not searching the team's vocabulary**
The tell: you're looking for where payments are handled and you search for `payment`, but the team calls the concept `billing` everywhere. You get thin results and conclude the feature is hard to find.
Fix: before you commit to a search term, spend two minutes in the README, directory names, and package manifest to learn the team's actual vocabulary for the concept you're investigating. The words the team uses in their directory structure (`src/billing/`, `pkg/invoicing/`, `modules/subscriptions/`) tell you the search terms that will work. Searching the team's vocabulary instead of your vocabulary is a quiet superpower.

**Pitfall 6: Skipping the log and relying on memory**
The tell: you find the file after three searches, do your work, and then two days later you need to return to it and have to redo the entire discovery.
Fix: write the search log at the moment you land, not later. It takes ninety seconds. The query you used, the file you landed in, the function name, and why this file was the right one. This is the artifact of this lesson, but it also compounds: after you've written twenty search logs, you will start to notice which search strategies you reach for habitually and which ones you keep reinventing from scratch.

---

## Terms used

- **ripgrep** — A fast recursive content-search tool (command `rg`) that searches literal strings and regex patterns across all files in a directory tree, skipping binary files and common junk directories.
- **regex** — A pattern language for describing shapes of text rather than fixed strings; used when the search target varies across occurrences but follows a predictable structure.
- **word boundary** — A regex/search constraint (often written `\b` or accessed via a `-w` whole-word flag) that matches a term only when it appears as a standalone word, not as a substring of a longer word.
- **glob** — A path pattern such as `src/**/*.ts` that restricts a search to files matching a directory or extension pattern; the primary tool for path-based narrowing.
- **language server (LSP)** — A background process that understands a language's type system and import graph, enabling go-to-definition, find-all-references, and symbol search in a structurally aware way.
- **go-to-definition** — A navigation action that jumps from a symbol's use site to its declaration, following the actual import graph rather than doing a textual search.
- **find-references** — A navigation action that lists every place a specific symbol is used, structurally rather than textually — the precise inverse of go-to-definition.
- **symbol search** — Searching for declared names (functions, types, classes, interfaces) across a codebase using the language server's index rather than raw text matching.
- **i18n key** — An indirection where user-visible text is referenced by a lookup key rather than stored as a literal string; the key is in the code, the human-readable string is in a separate translation file.
- **interpolation** — Building a string from parts at runtime by embedding variable values into a template; a literal grep for the final string will fail because it was never written whole in source.
- **user-visible string** — Any text that appears both in the running application (as an error message, UI label, route path, log line, or config key) and verbatim as a string literal somewhere in the source; the fastest bridge from symptom to code.
- **control flow** — The order in which functions call one another as a program runs; navigating control flow means following calls inward or outward from a point of interest.
- **navigate vs. read** — The distinction between moving through a codebase toward a specific question (navigation) and reading it linearly from beginning to end; large codebases require navigation, not reading.

---

## Going deeper

**Read:** The ripgrep documentation (`rg --help` or `man rg`) is short and worth skimming once — particularly the sections on file-type filtering (`-t`, `--type-list`), glob patterns (`-g`), and context lines (`-C`, `-B`, `-A`). Understanding these options cold means you can reach for the right refinement instantly rather than fumbling with syntax under pressure.

**Practice:** Take any codebase you have access to. Pick a user-visible string — an error message, a button label, a log line — that you do not know the origin of. Run the search workflow above from scratch. Write the search log. Then pick one symbol you found along the way and run find-all-references on it. Write the second part of the log. The whole exercise should take under fifteen minutes and will build the muscle memory the workflow needs.

**Bridge to Rung 4:** Search gives you a foothold — a specific line, a specific function, a specific file. What it does not give you is direction. Once you're at the foothold, the next question is: which way do you go? Inward toward the logic that produces the result, or outward toward the callers that triggered it? Rung 4 — Tracing One Entry Point Inward — takes the foothold that search delivers and teaches you how to follow a single path of control one hop at a time at controlled altitude, descending only when necessary and knowing when to stop. Search is how you land. Tracing is how you move once you've landed.
