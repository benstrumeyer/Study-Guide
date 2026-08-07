# Reading a Large Codebase Cold — A Complete Mini-Course

Every engineer eventually lands in a codebase that scares them: a hundred thousand lines, three generations of conventions, a build they've never run, a feature smeared across seven files nobody can name from memory. The engineers who are fast here are not faster readers — they read *less*. They navigate instead of reading, aiming a small set of techniques at one concrete question at a time. By the end of this lesson you'll be able to land in an unfamiliar 100k-line repo and locate exactly where a change belongs within hours, not days — by reading the right ten percent and confidently ignoring the rest.

The ten levels build on each other in one continuous arc: first the mindset shift and the free orientation a repo hands you for nothing (Levels 1–2), then search as your primary movement verb (Level 3), then tracing control flow inward one hop at a time (Level 4), then externalizing that trace into a call-graph sketch with layers (Level 5), then following data instead of just calls (Level 6), then reading tests as the one form of documentation that can't lie (Level 7), then mining git history for the "why" the code can't tell you (Level 8) — and finally composing every one of those tools into a single fast hunt for the exact insertion point (Level 9), and converting each cold landing into durable knowledge that makes the next person's landing easier (Level 10). Nothing later works without the earlier rungs: you cannot triangulate an insertion point without search, tracing, data-flow, tests, and history already in hand.

**How to use this lesson.** Read it top to bottom once for the full arc, then use it as a live reference during voice conversation — ask to go deeper on any level's concepts, ask for the pitfalls again, or ask how two levels interact (e.g., "how does the call-graph sketch feed into the data trace?"). Every level ends with its hands-on "Prove it" artifact; try narrating one on a real codebase you're working in.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Arrive with a specific question instead of a vague intent to "understand the code" |
| 2 | Beginner | Read the README, manifest, and directory layout to build a coarse map before touching source |
| 3 | Novice | Use search — content search and symbol search — as the primary way of moving through code |
| 4 | Novice | Trace one entry point inward, one hop at a time, at controlled altitude |
| 5 | Intermediate | Sketch the call graph and recognize the system's layers and boundaries |
| 6 | Intermediate | Follow data — not just calls — from creation through transformation to persistence |
| 7 | Advanced | Read (and run) the test suite as the only documentation that fails when it lies |
| 8 | Advanced | Mine git history to recover the intent the code itself can't express |
| 9 | Expert | Triangulate the exact insertion point in a large unfamiliar repo within hours |
| 10 | Master | Convert cold landings into durable maps and teach the method to others |

---

## Level 1 — The Orientation Mindset: A Question, Not a Reading List

**Capability:** You've internalized that you don't need to understand a whole codebase to change it, and that reading front-to-back is a trap. You arrive with a question, not a vague intent to "understand the code."

### Teaching

The most expensive belief a newcomer holds is that they must understand the whole system before touching it. In a tiny project that's harmless; in a large one it burns days reading irrelevant code and produces a vague, evaporating "understanding" instead of the specific knowledge a task requires. The reframe: you don't *read* a large codebase, you *navigate* it, and navigation needs a destination. Before opening a single file, you should be able to say what you're hunting: "where is the password-reset email sent?", "where does the checkout total get computed?", "where would a new export format plug in?" That question is what turns an undifferentiated mass into a structure with a near part and a far part.

Think of a large repo like a foreign city you've just landed in. You don't memorize the whole street grid before doing anything — you name your destination, get a route, and consciously ignore the rest, for now. A codebase works the same way: it's a navigable layered structure, not a wall of text. Your brain can't hold fifty thousand lines at once and doesn't need to — at any moment you need three functions deeply, two dozen at medium fidelity, and everything else can be ignorable background. That permission to ignore only exists once you have a question; without one, everything looks potentially relevant and you can never stop reading.

Run the numbers: a 300k-line codebase might have fewer than 200 directly relevant lines for a specific bug — under 0.1%. Even casting a wide net rarely exceeds 1%. Reading the other 99% isn't thoroughness, it's cost — both the time and the working-memory debt of holding forty half-remembered files in your head instead of three well-understood ones. This math gets more extreme as scale increases: a 20k-line project might tolerate a front-to-back read in a day; at 100k lines that's a week wasted before you've done anything; at a million lines it's simply not an option.

Two reflexes destroy this discipline. **Editing immediately** feels productive but destroys your ability to predict impact — a change ripples to every caller and every downstream assumption, and if you don't know the call graph even roughly, you can't know what you're breaking. **Reading in directory order** feels methodical but directory structure has almost no relationship to task relevance (alphabetical, by layer, by historical accident) — you'll read irrelevant code in an order that has nothing to do with when you actually need it.

A good question is concrete enough that you'd recognize the answer. "Understand how authentication works" is a topic, not a question — it never ends. "Where is the JWT token generated at login, and what claims go into it?" has a specific artifact as its answer. The pattern is topic → behavior → specific artifact or location. Questions also come in types that call for different tools: **locate-a-behavior** ("where does X happen?") needs search and tracing; **find-an-insertion-point** ("where should Y go?") needs the fuller method; **understand-a-flow** ("how does Z work end to end?") needs tracing plus a call-graph sketch.

Equally important as the positive question is the negative space: your **ignore list**. Large codebases have gravity — one file leads to another leads to another, and without a declared stopping condition you'll read forever. Before starting, name four or five modules/subsystems/file-types you expect to be irrelevant and why. This gives you a rule for when to deliberately not descend into an interesting-looking tangent. The list will sometimes be wrong — that's fine, revise it as you learn, but write it down first so your assumptions are externalized rather than accidental.

Finally: disorientation is the *normal* starting state in a large system, not a sign you're failing. The cure is method, not more reading or heroics. When lost, return to your written question and ask: am I closer to answering it than ten minutes ago? If yes, continue. If no, check your ignore list and redirect.

**Prove it:** For an unfamiliar repo, write the one specific question you're trying to answer ("where does X happen / where would Y go?") and a one-paragraph statement of what you expect to ignore and why — before opening any source file.

---

## Level 2 — Reading the Map the Repo Already Gives You

**Capability:** You orient from README, manifest, and directory layout before touching source — extracting the team's vocabulary, the build/test/run commands, and the entry points, and distinguishing first-party code from vendored/generated code.

### Teaching

Before any source file, a repo hands you a map for free — most newcomers walk past it. The **README** (plus CONTRIBUTING, AGENTS.md, and any `docs/`) is the team's handshake: what the system is, its major named parts, and critically its *vocabulary* — the words they use in commit messages, PR titles, and variable names, which is exactly what you'll be searching for once you reach Level 3. AGENTS.md in particular sometimes carries the clearest architectural description in the whole repo, since agents need unambiguous direction humans can sometimes muddle through without. Treat all prose as potentially stale, though — documentation drifts silently while code doesn't. When prose and manifest disagree, the manifest is right (it's what the toolchain reads); when prose and code disagree, code is right.

The **directory layout** is a second free map — an informal architecture diagram. Common shapes: layered-by-role (`controllers/`, `models/`, `services/`) names *what* each file does; feature-by-domain (`auth/`, `billing/`, `notifications/`) names *what problem* it solves and groups everything for that concern together; a monorepo (`apps/`, `packages/`) means multiple deployables sharing libraries. None is "correct" — recognizing which one you're in tells you where to look for a given kind of logic.

The **package manifest** (`package.json`, `go.mod`, `pyproject.toml`, `pom.xml`, `.csproj`, `Cargo.toml`, `Gemfile`, etc.) is the richest and most underused map. It's usually the most readable file in the repo — structured and declarative. Extract: the language/framework (from the dependency list's shape), and — the single highest-value item — the **defined scripts**: named build/test/run/lint commands that encode exactly what the team runs, not a guess. Dependencies also recontextualize everything downstream: an ORM tells you the data layer's patterns; a queue client tells you there are async workers; a specific third-party API client tells you an integration point exists.

From the manifest and layout you extract **entry points** — the doors into the system: a server bootstrap and route table (HTTP), a worker/consumer entry point (queue/event processing), a CLI command table, or a scheduled job trigger. Systems commonly have more than one kind, and missing a whole entry-point family (e.g., only finding the HTTP server and never noticing the background workers) is a common orientation failure. You're not reading these deeply yet — just naming the doors and roughly where they lead.

Equally critical is learning what to *ignore*: `node_modules/`, `vendor/`, `site-packages/`/virtualenvs — never first-party. `dist/`, `build/`, `.next/`, `target/` — compiled output, not source. Generated code (protobuf stubs, ORM-generated schema classes, codegen output) often literally says "DO NOT EDIT" — believe it, and read the source definition (the `.proto`, the schema) instead. A quick heuristic: if a path sits inside something in `.gitignore`, it was probably generated or installed, not hand-written.

**Prove it:** Produce a one-page repo orientation: language/framework and the build/test/run commands from the manifest scripts; the top-level directory map with one line each; the system's entry points; and which directories are dependencies or generated output to ignore.

---

## Level 3 — Search as the Primary Navigation Verb

**Capability:** You navigate by search, not scrolling, choosing content search versus symbol-aware search for the question at hand, and narrowing an over-broad query with filters, word boundaries, and case sensitivity.

### Teaching

In a large codebase, search replaces scrolling as the way you move. Think of a research library with 300,000 books — nobody walks the stacks; everyone uses the catalog. **Content search** (ripgrep, editor find-in-files) is brute-force pattern matching over raw text — it has no model of the language, so it can't distinguish two functions with the same name, but it finds text anywhere: templates, SQL strings, YAML, shell scripts, comments. Its single highest-value target is a **user-visible string**: an exact error message, route path, config key, or UI label. These are gold because they appear verbatim, in one place, close to the logic that produces them — the fastest known bridge from a symptom to code.

A raw search often returns too many hits; the fix is never to give up but to add constraints: **file-type/path filters** (restrict to `--type ts` or `-g "src/billing/**"`), **word boundaries** (`\buser\b` so "user" doesn't match "username" or "superuser"), **case sensitivity** toggled deliberately, and simply **longer, more specific literals** ("subscription limit reached" beats "error"). The refinement loop: run, count hits, if overwhelming add one constraint, re-run — you're rarely more than two or three refinements from a clean result.

**Regex** earns its place when you know the *shape* of a target but not its exact text: finding every route definition (`router\.(get|post|put)\(`), every place a config key is read regardless of access style, every SQL query touching a table regardless of whitespace. Don't over-invest in a "perfect" regex — a moderately specific one you can scan in ten seconds beats a clever one that takes twenty minutes to write.

**Symbol-aware navigation** — go-to-definition and find-all-references, powered by a language server (LSP) — understands the code's *structure*, not just its text. It wins when names are overloaded (fifteen things named `handle`), when you need every caller for a blast-radius assessment (grep might miss an aliased import or re-export), or when you just want to jump from a use-site to a declaration instantly. It has blind spots too: it works best in statically typed languages, and it's blind to templates, SQL strings, shell scripts, and dynamically-constructed names (`` `handler_${type}` `` will never be found by find-references).

The practical rule: **grep for footholds, LSP for precision**. You typically start from a symptom (grep gets you into the right file), then once you're holding a specific symbol, switch to LSP for the structurally exact set of callers or the exact declaration. The handoff between the two, in the same session, is normal and expected.

**Prove it:** Take a user-visible symptom or feature in an unfamiliar repo and find its code by search alone: record the exact query (string/regex, the filters you applied to narrow it), and show one case where you used "find references"/"go to definition" instead of grep and why.

---

## Level 4 — Tracing One Entry Point Inward

**Capability:** You can pick one entry point and follow execution inward one hop at a time — reading for shape not depth, descending only into the load-bearing call, stepping over the rest, and knowing when to stop.

### Teaching

With an entry point in hand and search to jump around, you can follow execution *inward*. Picture a river delta: dozens of channels fan out, and if you need to find where one specific tributary originates, you don't survey every channel — you follow the one moving in the right direction and ignore every branch that veers away. A codebase works the same way in reverse: execution starts at the entry point (the "sea") and flows inward toward the calculation or data-access logic (the "mountains").

The discipline is **reading for shape, not depth**. You open the entry point and, instead of reading top to bottom, you skim it for its *skeleton* — the handful of calls it makes — without yet caring what those calls do internally. This is the high-altitude hover: far above the terrain, seeing landmarks without reading street signs. Of the calls you catalog, exactly one is usually the **load-bearing call** — the one whose internals actually carry the behavior you're hunting. Heuristics for spotting it: names are usually honest (`calculateTotal` probably computes pricing); the call in the *interior* of a function (between the guard clauses at the top and the response construction at the bottom) is usually the meaty domain call; and you can follow the data shape — whichever call produces or transforms the value you actually care about.

Once identified, you **descend one hop** — go-to-definition into that call — and repeat the exact same procedure in the new function: skim for shape, identify the load-bearing call, step over the rest, descend again. The word "one" matters: you don't click through every function you see, only the single load-bearing one, each time. The calls you don't descend into are **stepped over** — noted, set aside, revisited only if your first guess proves wrong.

**Altitude control** is the core discipline: high altitude is skimming function boundaries (O(function count)); low altitude is reading line-by-line (O(line count)) — and those can differ by 50x in a complex module. Spend nearly all your time at high altitude, dropping to low altitude only once, for the one function where your question is actually answered. The **back command** (your editor's navigation stack) is the rope that lets you climb out to the exact call site you descended from — use it reflexively rather than manually re-navigating.

**Knowing when to stop** is the most underrated skill here. The test: can you state, in plain domain English, what the current function does? "This computes the total price by applying discount rules" — you're in the right layer, stop. "This constructs and fires a SQL query" — if you were hunting a pricing bug, you went one hop too deep; climb back. Descending past the target layer adds complexity to your mental model without adding resolution to your actual question, and invites speculative rabbit holes (is the ORM caching wrong? is the connection pool stale?) that are almost never where the real answer lives.

This lives between two failure modes: the **breadth-first reader** who opens every call at every hop and ends up with fifteen tabs and no thread (useful for building a whole-system map, useless for answering one question fast), and the **accidental deep-reader** who correctly picks the load-bearing call but keeps descending past it into framework internals. The correct approach is single-path, biased toward shallowness until evidence demands depth.

**Prove it:** Pick one entry point and trace a single execution path to the behavior you care about, writing the linear "first this calls that calls that" narrative — naming the calls you descended into and at least two you deliberately stepped over, and where you stopped and why.

---

## Level 5 — Sketching the Call Graph and the Layers

**Capability:** You externalize who-calls-whom into a rough sketch, recognize the system's layering (transport/service/data-access) and the seams between them, and read a function's contract from its signature alone.

### Teaching

A single traced path lives fine in your head; the structure of a whole *feature* does not. As you trace, you **draw** — even rough boxes and arrows on scrap paper or in a plain-text file, made *while* tracing, not as a summary afterward. The act of drawing is generative, not transcriptive: forcing yourself to name a box surfaces confusion you'd otherwise paper over, and drawing two functions' arrows into the same downstream box makes a shared dependency visible in a way reading each function in isolation never would. Keep the sketch rough — perfectionism (aligning boxes) loses the thread of the trace. Use abbreviations for speed; readability for others comes later.

The sketch immediately reveals **layering**, because most server-side systems separate concerns into recognizable strata regardless of language: the **transport/handler layer** is the edge that speaks HTTP/CLI/queue — you recognize it by framework-specific imports (request/response types, route decorators); it should be thin, parsing and delegating. The **service/domain layer** holds business logic — it knows what an order-being-valid means, what discount rules apply — and shouldn't care whether it was invoked from HTTP, CLI, or a test; you recognize it by domain-type imports without framework types. The **data-access layer** reads and writes storage — SQL, ORM calls, cache ops — and, when clean, hides storage details from layers above (the service asks "give me the user" and gets a domain object, not a raw row). In messy codebases these blur — label what you actually see ("service — but contains a raw SQL call, weirdly"), because the messiness itself is diagnostic information, not something to paper over with an idealized label.

Between layers are **seams/boundaries** — points where a request crosses from one region to another. Mark these explicitly (double line, different color): **outbound HTTP/RPC calls** (network latency and failure modes now apply), **queue publish/subscribe** (the downstream processing happens later, in a different execution context — two adjacent-looking boxes are actually separated by time), **database round-trips** (where transactions begin/end and most data-integrity constraints live), and **module seams** even within one process. A common trap: a boundary hidden inside an innocent-looking helper function — check what a helper actually imports/calls before abstracting it away, because if it quietly makes a DB call, that's a boundary crossing you must not omit from the sketch.

Read a node's **contract from its signature** without opening its body: parameter types tell you what a caller must provide, the return type tells you what's promised on success, declared exceptions or naming conventions (`getOrNull` vs `getOrThrow`) tell you what can go wrong. A signature like `findOrderById(id: OrderId): Promise<Order | null>` is a complete contract you can trust without reading the implementation — this is exactly what licenses you to *not* read most of the codebase. In well-typed, well-named codebases, trust the signature until proven wrong; in loosely typed ones, verify more, and note explicitly when you find a violation.

Keep the **happy path visually distinct from error/edge branches** — a dotted arrow or a side note ("throws ValidationError → handled in handler") signals that a non-trivial control-flow path exists even if you didn't trace it deeply. This matters because a layer that handles errors gracefully and one that silently swallows them have very different contracts even with identical happy-path signatures — and silent failures at a boundary are a classic source of hard-to-reproduce production bugs.

Real systems range from cleanly layered (directory structure mirrors the layers, imports only flow downward — your sketch nearly draws itself) to a "big ball of mud" (functions calling every direction, handlers embedding SQL) — most production systems sit in between, mostly clean with a few historical shortcuts. Your sketch should capture what's actually there, including **leaky abstractions** (a repository returning raw DB rows instead of domain objects), because that porousness tells you exactly where a future change is fragile.

**Prove it:** For one feature, produce a call-graph sketch (boxes = functions/modules, arrows = calls) that marks the layers it crosses and at least one boundary (HTTP/queue/DB/module seam), and annotate one node's contract — what it promises and expects — inferred from its signature alone.

---

## Level 6 — Following the Data, Not Just the Calls

**Capability:** You trace a value's life — creation, validation, mapping, business transform, persistence, consumption — forward and backward, read the data model as a first-class map, and answer "if this field changes, what breaks?" by searching reads/writes rather than guessing.

### Teaching

Control flow tells you the order things happen; it doesn't tell you what the program is actually *doing*, which is moving and reshaping data. Picture a postal sorting center: a package enters with a sender, recipient, weight, and barcode; at each hub it's re-labeled, re-weighed, re-declared, and re-keyed into a different database — the *same underlying package*, but its shape changes at every hop. If the weight is wrong on the customs form, you won't find the bug by reading the truck routes (control flow) — you find it by asking who last wrote the weight (data flow).

A value's life follows a recognizable arc. **Creation**: an HTTP body arrives, a DB read returns a row, a default gets constructed — the loosest, least-validated shape the value will ever have. **Validation**: required fields checked, types coerced — this is usually the first shape change, turning a plain object into a validated command; downstream code proceeds on the assumption these checks passed. **Mapping**: explicit or implicit renaming/dropping/defaulting of fields at every boundary — the least glamorous code in the system and the site of a disproportionate number of bugs; `userId` becomes `createdBy` becomes `user_id` becomes `author`, and if you skip tracing the mapping explicitly you'll lose the value in the chain. **Business transform**: the domain layer applies rules — a price goes from null to computed, a status from pending to active — this is where the value's *meaning* changes, not just its shape. **Persistence**: the value (or a projection of it) becomes a row or document; not every domain field is stored, and not every stored field maps cleanly back (row IDs, lock versions, timestamps are infrastructure artifacts). **Consumption/return**: the stored value is projected back out, usually stripping internal fields and adding display/aggregate ones.

Tracing **forward** means walking this arc and writing the shape down at each stop — you don't read every line, just find the moments the shape changes. Tracing **backward** is often more efficient when you already know a value is *wrong* somewhere downstream: ask at what point it was last correct. Check the response — wrong there too? Check persistence — wrong there too? Check the domain object — wrong there too? Check the input — was it correct on entry? This bisects the search space; most real backward traces converge in two or three hops, because the bug lives exactly in the step between the last-correct and first-incorrect representation.

Treat the **data model** — schema, ORM entities, DTOs, type definitions — as a first-class artifact, read *before* you trace, not discovered incidentally. Entity names tell you the domain's bounded contexts; foreign keys tell you the relationships; nullable columns and defaults tell you what's optional versus required. ORM annotations like `@Transient` or `lazy: true` change behavior invisibly and will mislead a trace if missed.

A key untangling concept: **identity vs. representation**. The same underlying user might appear as a DB row, an ORM entity with a lazy-loaded `roles` relation, a `UserDTO`, a `CurrentUser` JWT-claim object, a `PublicUserProfile` with email stripped, and an `AuthorSummary` embedded elsewhere — all representations of one identity. When a field is wrong in one representation but right in another, don't assume two separate bugs; trace which representation is populated from which source and where they diverge.

Not all state flows explicitly through arguments and returns — **shared mutable state** and **global config** thread invisibly through a system (a feature flag checked inside a service, a logging context accumulating fields). When an explicit forward trace checks out clean but the value is still wrong, the fix isn't to guess — it's to grep for every read and write of the suspected name.

This is the **gating question** for any proposed change: *what reads this, and what writes it?* Never reason your way to an answer ("the discount field is only used in the total calc") — search. Find-references on a typed field gives you the structurally exact list; grep gives you a noisier but still-necessary list in loosely typed code. That enumerated list — not architectural intuition — is the actual blast radius of a change.

**Prove it:** Trace one piece of data end to end (creation → transformations → persistence → consumption), naming its shape at each layer boundary, and run one backward trace from a value to where it originates — then answer "if this field changes, what reads and writes it?" from the trace, not from guessing.

---

## Level 7 — Tests as Executable Documentation

**Capability:** You read the test suite as the most honest documentation in the repo — learning a component's contract, using setup/fixtures to learn construction, picking the right altitude (unit/integration/e2e), and using a test as an active probe by running it and deliberately breaking the code.

### Teaching

Prose documentation rots silently. Tests rot loudly — a test that no longer describes the code *fails*, and that failure is surfaced in CI where everyone sees it. This single property makes the test suite the most trustworthy documentation in the repo. Every non-trivial function has a contract — given inputs and preconditions, it produces certain outputs and effects — and the test suite is the team's best machine-verifiable attempt at writing that contract down. Reading a test means reading a stated claim: "when the system is in state S and receives input X, the component produces output Y." The assertion at the bottom *is* the specification; the code under test is just the mechanism that must satisfy it. What is *not* asserted is information too — a test checking only `status === 200` without checking the body shape tells you the author committed to the status, not the body.

There's a real gap between **what the README says** (aspiration, written once in an earlier era) and **what the tests say the last green build actually did** (ground truth, verified by CI). In any actively evolving codebase, these drift apart — not from negligence, just the physics of code changing faster than prose. When you need a precise behavioral answer ("does this treat null the same as an empty array?"), check the tests first, not the README.

The **arrange block** of a test — its setup — is a consistently underused gift. Constructing an object correctly from production wiring (DI containers, factories, middleware chains spread across many files) can take an afternoon to reverse-engineer; the test's arrange block has already done that work, showing the minimal dependency set and exactly how to fake the rest. **Fixtures** (preset data/state) and **factories** (helper constructors with sensible defaults) reveal which fields the team considers load-bearing versus ignorable.

Different **altitudes** answer different questions. A **unit test** pins one function's contract in isolation with everything external faked — the right altitude for "what does this function promise?" An **integration test** exercises components together, often with a real database — right for "how does this layer hand off to the next?" An **end-to-end test** drives a full user-visible flow from the outside in — right for "what does the system do when a user does X?" but useless for pinpointing which of fifteen internal components is responsible for a specific behavior (like reading a film review to learn the film stock's chemistry). Identify a test file's altitude before reading assertions — check what's mocked; if everything external is faked, you're at unit altitude.

The advanced move is the **active probe**: don't just read passively. Find the most specific test for your suspected behavior, run it, confirm it passes (your baseline). Then make a *surgical, single-variable* deliberate break in the code you suspect — comment one line, invert one condition, change one return value — and run the test again. If it fails, you've confirmed with machine precision that this test watches exactly this code, before you've changed anything real. This eliminates a class of errors passive reading can't: build caches, feature flags, and runtime polymorphism can all mean the code you're staring at isn't the code actually executing — a probe that fails on break and passes on revert cannot be wrong, because the machine ran it. Break one thing at a time; if you change three lines and it fails, you don't know which one mattered.

Finally, **absence of a test is information, not neutrality**. An untested branch usually means one of: the behavior was added hastily without tests, the author was genuinely unsure what it should do, or it was only validated at a higher altitude. All three tell you the same practical thing: this is uncorroborated territory, more likely to harbor a regression if you touch it, and worth naming explicitly as a risk.

**Prove it:** For a component in an unfamiliar repo, learn its contract from its tests alone: list the behaviors/edge cases the tests assert, show how the setup constructs the needed state, then run one test and break the code to confirm it covers the spot you care about — noting any untested branch.

---

## Level 8 — Reading Git History for Intent and Context

**Capability:** You treat version control as the record of *why*, using `git blame` to trace a puzzling line to its commit/PR/ticket, the pickaxe (`git log -S`/`-G`) to find where a behavior was introduced, and file history to read a module's evolution and ownership.

### Teaching

Code records *what* a system does now; it cannot record *why* it does it that way or what bug an odd-looking line is silently preventing. Picture a building renovated many times over sixty years — the drywall (current source) hides a structural cable installed decades ago for a reason nobody documented in the visible surface. Git history is the permit archive beneath the drywall.

**`git blame`** attributes every line of a file to the commit that *last* changed it — note the word "last": if a line was recently reformatted or shifted by an adjacent insertion, blame points at a cosmetic commit ("fix formatting") that tells you nothing; the real author is one revision deeper (`git blame <hash>^ -- <file>` steps back past the cosmetic commit). When blame does land on a meaningful commit, the message is your first stop — well-maintained repos separate a short "what" subject line from a body explaining the "why": the problem, the alternatives considered, the constraint that ruled them out. This is exactly the information that stops you from deleting a guard clause that's silently preventing a race condition.

From the commit, the natural next hop is the **pull request** — often the richest documentation in the whole repo, because it captures the *review conversation*: a reviewer asking "why not use the existing cache?" and the author explaining a TTL problem discovered under load, none of which made it into the commit message. From the PR, the final hop is the linked **ticket/issue**, which carries the original problem statement and constraints that never made it into code comments at all ("we cannot change this API because customer X is pinned to this behavior"). This three-hop path — blame → commit → PR → ticket — typically costs three to five minutes and turns "this code does X" into "this code does X because Y was a hard constraint we chose over Z."

The **pickaxe** answers a different question: not "who touched this line" but "when was this string/pattern introduced anywhere in history." `git log -S<string>` finds every commit that changed the *count* of an exact literal (added/removed it) — use it for exact terms like a function name or feature flag. `git log -G<regex>` is broader, matching any diff line against a pattern — use it when you need to match a family of shapes, not one literal. Pair either with `-p` to see the diff inline, `--all` to search every branch, and `--` plus a path to scope the search. A classic pattern: you find a constant `MAX_RETRY_ATTEMPTS = 7` — an odd number — pickaxe it, and discover it was set after a 2024 incident postmortem where three retries proved insufficient during a network partition. Now you know never to casually lower it.

**`git log -- <path>`** (with `--follow` across renames — essential, since without it history appears to start at the rename as if the file materialized from nothing) shows a file's evolution. Read it forward (`--reverse`) for the origin story; read it backward (default) for recent maintenance patterns. Pairing with `-p` to read actual diffs, not just messages, for the last twenty commits gives a remarkably clear picture in twenty to forty minutes.

Read history **forensically and architecturally**: a file that accreted through fifty small commits over three years has *strata* — the function at the top written in year one uses style A, later additions use style B introduced by a new teammate — read naively this looks like inconsistency, read forensically it's sediment, each layer sensible when written. This also identifies **ownership** empirically: the person with thirty commits over two years, not necessarily whoever committed most recently (recent commits might just be dependency bumps or lint passes — read commit *content*, not just recency, to find who has real domain understanding). **Churn** — how frequently a file changes — is a risk signal: high-churn areas carry a larger blast radius for your change and deserve extra caution regardless of whose fault the churn is.

History quality exists on a spectrum. In a rich-history repo (strong PR culture, ticket links, no history-rewriting), three hops almost always work. In a poor-history repo (squashed merges, sparse "wip" messages, force-pushed history), blame still tells you *when* and *by whom* even when it can't tell you *why* — but the PR link is almost always preserved even in squash workflows, so open the PR anyway; and reading the *diff itself* (what code was removed when this line was added) often recovers context the message never states.

The governing rule: **before you delete, refactor, or "clean up" anything that looks unnecessary or wrong, blame it first.** The cost is two minutes. The cost of skipping it can be a production incident when the "obviously redundant" line was protecting against a scenario your test suite doesn't cover.

**Prove it:** Use git history to recover the intent behind one piece of code you didn't write: `git blame` a puzzling line to its commit/PR/ticket, use `git log -S`/`-G` to find where a behavior was introduced, and write what the history explained that the code alone could not.

---

## Level 9 — Finding the Insertion Point Without Reading Everything

**Capability:** You compose every lower-level tool into a deliberate hunt — triangulating from several cheap independent signals, scoping ruthlessly, and landing on the smallest pattern-fitting change rather than the greenfield-ideal one — and can state the insertion-point claim before writing a line of code.

### Teaching

This is the defining behavior the whole ladder builds toward: landing in a 100k-line codebase you've never seen and locating exactly where a change goes within *hours*, not days, and not by reading it all. Picture a detective called to a large office building after hours — they don't check every room; they take three cheap independent clues (a badge-swipe log, a coffee stain on an elevator button, a witness's description) and triangulate: when several signals converge on the same room, they walk directly there.

**Five cheap signals**, run in parallel rather than as strict sequential chapters: **(1) Search for a user-visible foothold** — not trying to find the final answer, just a handhold close enough to orient from. **(2) Trace inward from the nearest entry point** — a few controlled-altitude hops, stepping over boilerplate, to locate which layer and module the change lives in. **(3) Follow the data to the boundary** — the seam where the relevant value crosses layers or changes representation is almost always where the insertion point sits. **(4) Confirm with a test probe** — the most honest signal, because it fails loudly when wrong: run the nearest test, break the suspected function, watch for the expected failure. **(5) Check history for owner and shape** — a quick `git log -n 20 --oneline` and a blame tell you who owns this area and whether recent commits suggest this file is where "this kind of change" typically lands.

No single signal is decisive — a string can appear in a test fixture or translation file before it appears in real logic; a trace can guess the wrong load-bearing call; history can be noisy in a high-churn file. **When three or more arrows point at the same function in the same file, stop searching and claim it.** This is **corroboration**: one signal can be coincidental, two or more independently agreeing is meaningful.

The discipline that makes this fast is **ruthless scoping**: at every branch point, ask "does this path cross my insertion point?" If probably not, name it explicitly and move on — "I don't know how the rate-limiter works and I don't need to for this change" is a professional judgment, not laziness. A partial mental model — understanding the insertion point, its immediate collaborators, its contract, and the blast radius — is a small, bounded, sufficient thing, even in an enormous system.

Equally expert is the *kind* of change you commit to finding: the **pattern-fitting change**, not the greenfield-ideal one. A pattern-fitting change (1) solves the actual stated problem, (2) conforms to the codebase's existing conventions/naming/layering/error-handling, (3) lives at the layer this codebase's own conventions put it in — not where you'd design it from scratch, (4) has an enumerable blast radius. Find a function that does something similar and mimic its shape, its error handling, its variable naming — not because it's perfect, but because a reviewer will recognize the pattern and existing tests will apply the same constraints to your new code. Greenfield-ideal thinking (redesigning the layer, splitting the "overloaded" function first) is a valuable instinct in a codebase you own for the long term, and almost always the wrong call three hours into a repo you don't own yet.

Before writing any code, write the **pre-implementation claim**: "The change goes in `[function]` in `[file]`. It is in the `[layer]`. It touches `[collaborators]`. I believe this because `[signals]`. The pattern I'm following is `[X]`. I am not yet understanding `[explicit ignore list]`." This is a forcing function — if you can't fill in a blank, you haven't triangulated yet, not just haven't written the note yet. The explicit ignore list is the most important part: naming what you're choosing not to understand surfaces hidden assumptions cheaply, before a reviewer or a production incident surfaces them expensively.

**Prove it:** Land in a large unfamiliar repo and locate where a real change goes within a bounded time, then write the insertion-point claim: the exact file/function, the signals that triangulated it (search + trace + data-flow + tests + history, whichever you used), the smallest pattern-fitting change, and an explicit list of what you chose not to understand.

---

## Level 10 — Building Durable Maps and Teaching the Method

**Capability:** You convert cold landings into durable, code-linked knowledge; you shape the codebase itself for legibility so future landings are shorter; and you can teach the full nine-step method to someone else and watch them apply it under pressure.

### Teaching

The master doesn't just read codebases cold faster — they reduce how often anyone has to. Picture two explorers crossing unmapped terrain: the first navigates brilliantly and comes home; the second does the same journey but draws the chart on the way back, so every future expedition is shorter. Now picture a third figure, a city planner, who never needs to draw a map at all because she laid the streets out so the structure *is* the map — that's the second mastery: shaping the system so cold reading barely qualifies as an expedition.

**The map worth keeping** has three core parts, written within the first thirty minutes after a successful cold landing, while your understanding is most accurate: an **architecture overview** (two to four paragraphs — major components, how they fit, the coarse map you wish had existed on day one); a **how-a-request-flows walkthrough** — a *concrete* walk with real file names and function names ("a POST to `/api/orders` enters at `src/routes/orders.ts:42`, validated by `OrderSchema`..."), which is the single most valuable artifact because it's exactly what every future reader otherwise does manually and inefficiently; and a **where-things-live guide** — directory-level annotations of purpose and what does *not* belong there. Two more compound the value: **module-ownership notes** (light, for routing questions, not blame) and an **onboarding doc** (operational — what to do on day one — distinct from the architecture overview's conceptual "how it works").

**Keeping maps honest** matters more than writing them, because a map that lies is worse than no map — it actively misdirects rather than merely failing to help. The mechanism that produces lying maps is **drift**: code changes, prose doesn't, with no forcing function connecting them. The defenses are unglamorous but concrete: **link every claim to a specific file and function** ("the order handler, `src/routes/orders.ts`, `OrdersRouter.post(...)`") rather than a vague architectural claim that can survive any refactor unnoticed; **name specific functions**, not layers in the abstract; **give every doc an owner** who does a light review whenever the described area changes significantly; and **treat doc updates as part of the change** — update the request-flow walkthrough in the same PR that changes the flow, reviewed like code. This is the same insight as Level 7's tests-as-documentation: the only trustworthy documentation is documentation that visibly breaks when it's wrong.

**Shaping the codebase for legibility** is the highest-leverage move, because it makes the rest of the ladder less necessary for the next person. A legible codebase has directory names that tell you what belongs (and what doesn't) — `services/` contains only services; function names are **domain names, not implementation names** (`authorizePayment`, not `processData`); the call graph, when sketched, mirrors the domain rather than the accidents of growth. Concrete moves: clear directory structure with names that answer "where would X be?" confidently; **module-boundary READMEs** — a few sentences per significant package on what it owns, what its boundary is, its entry points, its dependencies — turning "reading this module cold" into a one-minute task; **ADRs** (architecture decision records) — short, numbered, never-edited documents capturing a decision, its context, the alternatives, and the rationale, replacing the multi-hop git-blame-to-four-year-old-Slack-thread chain with a direct answer to "why is it done this way?" None of this is perfectionism or a system-wide rewrite — it's small consistent discipline applied to the places you already touch: rename the misleading function you just modified, add the module README now that you finally understand it, write the ADR for the decision you're making right now.

**Propagating the method** is the most durable investment of all — more durable than any single map, because it scales to systems you haven't charted yet. Teaching is not documentation; a junior who can recite the nine-step sequence but freezes at the keyboard has vocabulary, not skill. Real teaching means sitting alongside someone through two or three actual cold landings: asking "what question are you trying to answer?" before they search, "what do you expect to find?" before they trace, "what's the second signal confirming this?" after they land on a spot. The one-page teaching summary is scaffolding for this process, not a replacement for it — a pre-flight checklist for someone who's learning to fly, not the flying itself. It must be concrete and executable ("read the README and package manifest scripts; draw a box per top-level directory; identify entry points; write your question before searching" — not "understand the architecture"), must map each *kind* of question to its tool (content search vs. symbol search vs. git blame vs. the test suite), must name the two failure modes explicitly (too broad — trying to understand everything before acting; too narrow — opening files before having a question), and must close with the pre-implementation claim as the handoff into actually writing code.

The frame that closes the whole ladder: an individual feat of fast cold-reading is useful; a team and a codebase where cold-reading is a short walk rather than an expedition is what actually lasts. Every technique across all ten levels exists to recover information that a more legible system would have made free in the first place.

**Prove it:** After orienting in a real codebase, produce a durable artifact — an architecture/"how a request flows"/"where things live" map linked to actual files — plus a one-page teaching summary of the cold-reading method (question → map → search → trace → graph → data → tests → history → insertion point) a junior could follow.

---

## Glossary

- **ADR (architecture decision record)** — A short document capturing a decision, its context, and its rationale, so future readers don't have to mine git history for it.
- **Altitude** — How deep you're reading at a given moment: skimming for structure (high) vs. reading line-by-line (low). Controlling altitude keeps you oriented without drowning.
- **Architecture overview** — A durable document describing a system's major components and how they fit; describes steady state, unlike an ADR's single decision.
- **Arrange / act / assert** — The three phases of a test: set up state, run the code, verify the result. Recognizing these phases lets you read a test as a story.
- **Blast radius** — The scope of code and behavior a change can affect; enumerated via reads/writes and find-references, never guessed.
- **Boundary / seam** — A point where a request crosses from one layer/service/module to another (HTTP call, queue publish, DB round-trip, module edge). Where contracts must hold and bugs hide.
- **Call graph** — A diagram of which functions or modules call which others; even a rough hand-drawn version externalizes structure invisible when reading files one at a time.
- **Churn** — How frequently a file or area changes, readable from git log; a signal of risk or active development, informing how much extra caution a change needs.
- **Coarse map** — A rough, high-level picture of a system's parts and how it starts; the goal of first contact, intentionally incomplete.
- **Code-linked documentation** — Documentation tied to specific files/functions so it visibly breaks (rather than silently lying) when the code drifts.
- **Commit** — A recorded snapshot of changes, carrying a message meant to explain why; primary evidence when reading history for intent.
- **Contract** — What a function or layer promises callers and expects from collaborators; often inferable from the signature alone.
- **Control flow** — The order functions call one another as a program executes; distinct from data flow, which the two are not always parallel to.
- **Convention** — An established pattern the codebase follows; new code should match it even when a "better" alternative is technically possible.
- **Corroboration** — Confirming a conclusion with a second independent signal before trusting it; the core discipline of triangulation.
- **Coverage** — Which code paths tests do and don't exercise; low coverage means less executable documentation.
- **Data-access layer** — Code that reads/writes storage; a clean one hides storage details from the service layer above it.
- **Data flow** — How a value moves and changes through a system: created, transformed at boundaries, persisted, consumed. Complementary to control flow.
- **Describe block** — A test-framework grouping construct naming the unit under test; makes a test file's structure readable as a table of contents.
- **Domain-mirroring structure** — Organizing code so directory layout and call graph reflect the problem domain, not the accidents of the team's growth.
- **Drift** — The gradual divergence of documentation from the code it describes; inevitable without code-linking and ownership.
- **DTO (data transfer object)** — A plain data shape passed between layers or across a boundary, with no behavior — just fields.
- **End-to-end (e2e) test** — A test driving a full user-visible flow, typically from the HTTP/UI edge through the database; expensive but confirms real integration.
- **Entry point** — Where execution begins: a `main`, a server bootstrap and route table, a CLI command handler, a queue/event subscriber, a scheduled job.
- **Factory** — A helper that constructs test objects/state, letting tests declare intent without spelling out every field.
- **Find-references** — Listing every structural use of a symbol via the language server, ignoring string literals that merely look similar.
- **First-party vs. vendored** — Code the team wrote vs. third-party dependency code (`node_modules`, `vendor/`, `site-packages`); you read the former, treat the latter as a black box.
- **Fixture** — Preset data or state a test relies on; reveals what conditions the author considered worth testing.
- **Generated code** — Files produced by tooling, not hand-written (compiled protobufs, codegen, some migrations); read the source definition instead.
- **Git blame** — Attributes each line to the commit that last changed it; the entry point for recovering why a line exists.
- **Git log -- path** — Shows the commit history of one file/directory rather than the whole repo.
- **Glob** — A path pattern (`src/**/*.ts`) restricting a search to certain files or directories.
- **Global config** — Configuration available everywhere; a common form of hidden shared state that threads through the system invisibly.
- **Go-to-definition** — Jumping from a use-site to a symbol's declaration; replaces guessing with certainty.
- **Happy path** — The normal, successful execution path with no errors or edge cases; trace this first as the scaffold for everything else.
- **i18n key** — A lookup-key indirection for user-visible text; when a literal search fails, you may need to search the key instead.
- **Identity vs. representation** — What a value fundamentally is vs. how it's shaped in a given context; confusing the two is a common bug source.
- **Insertion point** — The exact file/function where a planned change belongs; the terminal goal of navigation.
- **Integration test** — Exercises multiple components together, often with a real dependency in play, revealing whether layers honor each other's contracts.
- **Interpolation** — Building a string from parts at runtime; defeats literal search, so search for a stable fragment instead.
- **Issue / ticket** — A tracked task/bug, often linked from a PR, carrying original constraints and discussion the code can't express.
- **Layer / layering** — Separation into strata (transport, service/domain, data-access) with distinct responsibilities.
- **Leaky abstraction** — A layer that doesn't actually hide its internals, blurring layering and making the call graph harder to trust.
- **Legibility** — How easy a codebase is for a newcomer to orient in; built deliberately, erodes without maintenance.
- **Load-bearing call** — The one call in a function that actually carries the behavior you're hunting; everything else is scaffolding you step over.
- **Mapping / transformation** — Converting data from one shape to another at a boundary; where field names change and subtle bugs concentrate.
- **Mental model** — The working internal picture of a system, built just deep enough to act; intentionally incomplete.
- **Monorepo** — A single repo holding multiple packages/apps; navigation requires an extra scoping step to identify the owning package.
- **Module README** — Orientation prose at a module boundary describing what it's for, what it exports, what to know before modifying it.
- **Navigate vs. read** — Moving toward a specific question vs. consuming text linearly; you'll never finish reading a large codebase, but you can always navigate to an answer.
- **Onboarding doc** — Documentation for newcomers pointing at real entry points; operational, distinct from a conceptual architecture overview.
- **ORM entity** — An object mapped to a database row; reveals field names, types, and relationships without reading raw SQL.
- **Package manifest** — Declares language, framework, dependencies, and runnable scripts (`package.json`, `go.mod`, `pyproject.toml`, etc.).
- **Pattern-fitting change** — The smallest change conforming to existing conventions and layering, rather than a greenfield ideal.
- **Persistence** — Writing data to durable storage; where state transitions become permanent.
- **Pickaxe** — `git log -S<string>` (literal) or `-G<regex>` (pattern), finding every commit that added/removed matching text.
- **Pre-implementation claim** — A written statement, before touching code, of where a change goes, why, what it touches, and what's still uncertain.
- **Probe** — Actively using a test: run it, deliberately break the suspected code, watch it fail — a falsifiable confirmation, not a passive read.
- **Pull request (PR)** — A proposed, reviewed change set; often the richest source of intent, since it contains the review discussion commit messages summarize.
- **README / CONTRIBUTING / AGENTS** — Root prose files describing the system, how to contribute, and (for AGENTS) conventions for automated agents.
- **Reads / writes** — The places data is consumed vs. produced/mutated; enumerating both is the core technique for assessing a change's blast radius.
- **Regex** — A pattern language for matching text by structure rather than fixed string; right when you know the shape but not the exact characters.
- **Regression test** — A test locking in a fixed bug or confirmed behavior; reading it tells you exactly what the broken behavior was.
- **Ripgrep** — A fast recursive content-search tool (`rg`); the primary navigation verb when you have text in hand.
- **Runbook** — Operational documentation for running/deploying/recovering a system; distinct from conceptual architecture docs.
- **Schema** — The declared structure of stored data; the data model's authoritative vocabulary, read before ORM entities or DTOs.
- **Scoping** — Deliberately bounding how much you read; deciding what to ignore is as important as deciding what to study.
- **Scripts** — Named build/test/run commands in a manifest; running them tells you how the team actually operates the project.
- **Service / domain layer** — Where business logic and domain rules live, between transport and data-access; where the interesting behavior is.
- **Shared mutable state** — Data multiple parts of the system can read and change, threading invisibly through the call graph.
- **Signature** — A function's name, parameter/return types, and declared errors; a contract in compressed form.
- **Squash** — Collapsing multiple commits into one at merge, usually preserving the PR link even when it flattens commit-level history.
- **State** — Data held in memory and mutated as a program runs; may be local, request-scoped, or global.
- **Step over / step into** — Treating a call as a black box vs. descending into it; controlled step-over is how you stay at useful altitude.
- **Symbol search** — Searching for declared names via the language server's index, rather than raw text matching.
- **Test suite** — The full collection of automated tests; the only documentation that fails when it lies.
- **Transport / handler layer** — The edge speaking HTTP/CLI/queue, adapting external input into internal calls; the first place control flow enters first-party code.
- **Tribal knowledge** — Undocumented understanding living only in people's heads; surfacing it into documentation is a core output of deep codebase work.
- **Triangulation** — Locating a target by combining several independent cheap signals that converge on the same spot, replacing exhaustive reading with targeted confirmation.
- **Unit test** — Pins a single function's or class's contract in isolation, dependencies faked; the most granular executable documentation.
- **User-visible string** — An error message, label, route, or config key appearing verbatim in the running app; the most reliable bridge from symptom to code.
- **Word boundary** — A search constraint matching a term only as a whole word, preventing `user` from matching `username` or `superuser`.
