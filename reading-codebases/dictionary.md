# Reading a Large Codebase Cold — Getting Productive in an Unfamiliar Repo Fast — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and arranged roughly alphabetically.

---

- **ADR (architecture decision record)**: A short document capturing a decision, the context that drove it, and the rationale future readers would otherwise have to mine from git history. ADRs are the closest thing a codebase has to a "why" layer above the code itself.

- **Altitude**: How deep you are reading at any given moment — skimming headings and function names for structure (high altitude) versus reading a single function line by line (low altitude). Controlling altitude is how you stay oriented without drowning.

- **Architecture overview**: A durable document describing a system's major components and how they fit together. Unlike ADRs, an architecture overview describes the steady state rather than any particular decision.

- **Arrange / act / assert**: The three canonical phases of a test: set up the state you need (arrange), run the code under test (act), then verify the result matches expectations (assert). Recognizing these phases lets you read a test as a story.

- **Blast radius**: The scope of code and behavior that a change can affect. A change with a small blast radius touches one function and its callers; a change with a large blast radius ripples through a layer boundary or shared data model.

- **Boundary / seam**: A point where a request crosses from one layer, service, or module to another — an HTTP call, a queue publish, a database round-trip, or a module edge. Boundaries are where contracts must hold and where bugs often hide.

- **Call graph**: A diagram of which functions or modules call which others. Even a rough hand-drawn call graph externalizes structure that is invisible when you read files one at a time.

- **Churn**: How frequently a file or area of the codebase changes, readable from git log. High churn is a signal of risk, instability, or active development, and it tells you where to spend extra caution.

- **Coarse map**: A rough, high-level picture of a system's parts, how execution starts, and how major pieces relate — the goal of first contact with any new repo. A coarse map is intentionally incomplete; its job is orientation, not completeness.

- **Code-linked documentation**: Documentation tied to specific files and functions so it can be updated when the code drifts and so readers can verify its claims. Prose that references no specific path tends to go stale invisibly.

- **Commit**: A recorded snapshot of changes in version control, carrying a message that is supposed to explain why the change was made. Commit messages are primary evidence when reading history for intent.

- **Contract**: What a function or layer promises its callers and expects from its collaborators. A contract is often inferable from a function's signature, its test suite, and its doc comment, even when it is never stated explicitly.

- **Control flow**: The order in which functions call one another as a program executes, from entry point through nested calls to the final return. Tracing control flow is distinct from tracing data flow; a codebase has both, and they are not always parallel.

- **Convention**: An established pattern or style the codebase follows that new code should match. Violating conventions creates friction for everyone who reads the code afterward, even when the violation is technically correct.

- **Corroboration**: Confirming a conclusion with a second independent signal before trusting it. In codebase navigation, finding the insertion point via search, then confirming it via a test, is corroboration.

- **Coverage**: Which code paths the tests do and do not exercise. Low coverage means you have less executable documentation; high coverage means the tests are a more complete map of the system's behavior.

- **Data-access layer**: The code that reads from and writes to storage — SQL queries, ORM calls, Redis commands. A clean data-access layer presents a simple interface to the service layer and hides storage details.

- **Data flow**: How a value moves and changes through a system — created somewhere, transformed at boundaries, persisted, and consumed. Data flow is complementary to control flow and is often more useful for understanding bugs.

- **Describe block**: A grouping construct in many test frameworks that labels the unit under test (e.g., `describe('UserService', ...)` in Jest). Describe blocks make the test file's structure readable as a table of contents for the module.

- **Domain-mirroring structure**: Organizing a codebase so its directory layout and call graph reflect the problem domain rather than the accidents of the team's growth. When structure mirrors domain, navigation follows mental model.

- **Drift**: The gradual divergence of documentation, comments, or variable names from the code they describe. Drift is inevitable in any living codebase; code-linked documentation and regular ADRs slow it.

- **DTO (data transfer object)**: A plain data shape — no behavior, just fields — passed between layers or across a service boundary. DTOs make the contract at a boundary explicit and reduce coupling between layers.

- **End-to-end (e2e) test**: A test that drives a full user-visible flow through the system, typically from the HTTP edge or UI all the way through the database. E2e tests are the most expensive to run and maintain but confirm that layers actually integrate.

- **Entry point**: A place where execution begins: a `main` function, a server bootstrap and its route table, a CLI command handler, a queue or event subscriber, or a scheduled job. Every user-visible behavior can be traced back to an entry point.

- **Factory**: A helper function or class that constructs objects or state for tests. Factories let tests declare intent ("give me a published post") without spelling out every field, and they reveal which state is load-bearing.

- **Find-references**: Listing every place a symbol is used, structurally rather than textually. Find-references uses the language server's understanding of the code, so it finds callers across renames and ignores string literals that look like the name.

- **First-party vs. vendored**: Code the team wrote by hand versus third-party dependency code stored in directories like `node_modules`, `vendor/`, or `site-packages`. You read first-party code; you treat vendored code as a black box unless debugging a library bug.

- **Fixture**: Preset data or state that a test relies on. Reading a test's fixtures tells you what conditions the author thought were worth testing under.

- **Generated code**: Files produced by tooling rather than written by hand — compiled protobuf stubs, codegen output, build artifacts, some schema migrations. Generated files appear in the repo but are not source; reading them as if they were hand-authored wastes time.

- **Git blame**: A command that attributes each line of a file to the commit that last changed it. Blame is the entry point for reading history: it takes you from a confusing line to the commit that introduced it.

- **Git log -- path**: A git command that shows the commit history of a specific file or directory rather than the entire repo. Essential for understanding how a module evolved without reading every commit.

- **Glob**: A path pattern (e.g., `src/**/*.ts`) used to restrict a search to certain files or directories. Globs let you scope ripgrep or your editor's file finder to the area you care about and filter out noise.

- **Global config**: Configuration values that are available everywhere in the system, a common form of hidden shared state. Global config is easy to miss when tracing a call because it flows through the system invisibly.

- **Go-to-definition**: Jumping from a name's use site to the declaration of that name. It is the single most important navigation action in a language-server-equipped editor because it replaces guessing with certainty.

- **Happy path**: The normal, successful execution path through a function or feature — no errors, no edge cases, just the main flow. Tracing the happy path first gives you the scaffold on which edge cases and error handling hang.

- **i18n key**: An indirection where user-visible text is referenced by a lookup key (e.g., `t('errors.notFound')`) rather than as a literal string. When searching for displayed text, you may need to search for the key rather than the phrase.

- **Identity vs. representation**: The distinction between what a value fundamentally is (its identity or domain meaning) and how it is displayed or serialized in a particular context. A timestamp is one identity with many representations; confusing them is a common source of bugs.

- **Insertion point**: The exact file, class, or function where a planned change belongs. Finding the insertion point is the terminal goal of navigation; everything else — search, trace, test-reading, history — is triangulation toward it.

- **Integration test**: A test exercising how multiple components work together, typically without mocking the database or a service dependency. Integration tests reveal whether layers actually honor each other's contracts.

- **Interpolation**: Building a string from parts at runtime (e.g., `` `Hello, ${name}` ``). Interpolated strings cannot be found by a literal search; searching for a fragment or the surrounding variable names is the workaround.

- **Issue / ticket**: A tracked task or bug in a project management tool, frequently linked from a pull request. Issues carry the original constraints and discussion that motivated a change, context the code itself cannot express.

- **Layer / layering**: The separation of a system into strata with distinct responsibilities — transport, service/domain, data-access — with each layer depending only on layers below it. Recognizing layering tells you where to look for a given kind of logic.

- **Leaky abstraction**: A layer whose boundary does not actually hide its internals from the layers above, forcing callers to know about implementation details they should not see. Leaky abstractions blur layering and make call graphs harder to follow.

- **Legibility**: The property of a codebase being easy for a newcomer to orient in and navigate. Legibility is built deliberately — through domain-mirroring structure, module READMEs, and code-linked documentation — and erodes without maintenance.

- **Load-bearing call**: The one call in a function that actually carries the behavior you are hunting, as opposed to the boilerplate and orchestration around it. Learning to spot the load-bearing call is how you descend selectively.

- **Mapping / transformation**: Converting data from one shape to another, typically at a layer boundary. Transformation code is where field names change and values are adapted; it is where subtle bugs in data flow tend to live.

- **Mental model**: The working internal picture of a system, built just deep enough to act. A good mental model is useful but intentionally incomplete; building a complete model before acting is a trap.

- **Monorepo**: A single repository that holds multiple packages or applications, usually organized under `packages/` or `apps/`. Navigation in a monorepo requires an extra scoping step: identify which package owns the behavior before diving in.

- **Module README**: Orientation prose placed at a module or package boundary, describing what the module is for, what it exports, and what you should know before modifying it. A well-maintained module README is the fastest path to understanding a package in a monorepo.

- **Navigate vs. read**: The distinction between treating a codebase as a structure you move through toward a specific question versus text you consume linearly. You will never finish reading a large codebase; you can always navigate to an answer.

- **Onboarding doc**: Documentation written specifically for newcomers, pointing at real entry points and explaining how a request flows through the system. Onboarding docs age quickly; treat them as starting hints, then verify against the code.

- **ORM entity**: An object mapped to a database row by an object-relational mapper. Reading ORM entities tells you the data model's field names, types, and relationships without reading raw SQL.

- **Package manifest**: The file that declares a project's language, framework, dependencies, and runnable scripts — `package.json`, `go.mod`, `pyproject.toml`, `pom.xml`, `.csproj`, `Cargo.toml`, and so on. Reading the manifest is the second thing you do in any new repo.

- **Pattern-fitting change**: The smallest change that conforms to the codebase's existing conventions and layering rather than expressing a greenfield ideal. Pattern-fitting changes are easier to review, easier to revert, and cheaper to maintain.

- **Persistence**: Writing data to durable storage so it survives a process restart. Persistence is where state transitions become permanent; tracing data flow to and from persistence points is how you find data-model bugs.

- **Pickaxe**: The `git log -S<string>` (literal search) or `git log -G<regex>` (regex search) flags that find every commit whose diff added or removed matching text. The pickaxe is how you locate where a behavior was introduced when you have a string to search for.

- **Pre-implementation claim**: A written statement, made before touching code, of where a change goes, why it goes there, what it touches, and what you are not yet certain about. Writing it forces you to surface gaps before they become bugs.

- **Probe**: Using a test actively — running it, then deliberately breaking the code you suspect — to confirm you have found the right spot. A probe turns a passive read into an experiment with a falsifiable outcome.

- **Pull request (PR)**: A proposed, reviewed change set submitted against a branch. PR descriptions and review comments are the richest source of intent in a git history; they contain the discussion that commit messages summarize.

- **README / CONTRIBUTING / AGENTS**: Prose files at the repo root describing what the system is, how to run it, how to contribute, and (in AI-assisted repos) conventions for automated agents. These files are the team's stated vocabulary for the system.

- **Reads / writes**: The set of places a piece of data is consumed (reads) versus produced or mutated (writes). Enumerating reads and writes for a field is the core technique for assessing the blast radius of a data-model change.

- **Regex**: A pattern language for matching text based on structure rather than a fixed string. Regex is the right tool when you know the shape of what you are searching for but not the exact characters.

- **Regression test**: A test added to ensure that a fixed bug or confirmed behavior stays correct. Regression tests are also the most reliable evidence that a bug existed; reading them tells you exactly what the broken behavior was.

- **Ripgrep**: A fast recursive content-search tool (`rg`) used to find literal strings and regex matches across a repo. Ripgrep is the primary navigation verb when you have text in hand and need to find its location.

- **Runbook**: Operational documentation for running, deploying, or recovering a system. Runbooks sometimes expose architectural decisions — like what infrastructure the service depends on — that are not obvious from the code.

- **Schema**: The declared structure of stored data (tables, columns, types, constraints) or of a data format (JSON Schema, protobuf definition). Reading the schema gives you the data model's authoritative vocabulary before reading ORM entities or DTOs.

- **Scoping**: Deliberately bounding how much of a system you read — deciding what to ignore is as important as deciding what to study. Without scoping, every investigation expands to fill all available time.

- **Scripts**: The named build/test/run commands defined in a manifest (e.g., the `scripts` field of `package.json`). Running the scripts tells you how the team operates the project; reading them tells you what tooling the project depends on.

- **Service / domain layer**: The layer where business logic and domain rules live, between the transport layer and the data-access layer. This is where the interesting behavior is; transport and data-access are plumbing.

- **Shared mutable state**: Data that multiple parts of the system can both read and change, threading invisibly through the call graph. Shared mutable state is the hardest kind of state to trace because its writes can come from anywhere.

- **Signature**: A function's name, parameter names and types, return type, and any declared errors or exceptions. A signature is a contract in compressed form; reading it tells you what a function expects and promises without reading its body.

- **Squash**: Collapsing multiple commits into one, which can flatten history but usually preserves the pull request link. When a squashed commit is confusing, the PR is the primary evidence for its intent.

- **State**: Data held in memory and mutated as a program runs. Understanding what state a module owns, where it is initialized, and where it is changed is essential to understanding its behavior under concurrent or sequential calls.

- **Step over / step into**: Deciding whether to descend into a call (step into) to read it in detail or to treat it as a black box and move on (step over). Controlled use of step-over is how you stay at useful altitude while tracing a path.

- **Symbol search**: Searching for declared names — functions, types, classes, constants — rather than arbitrary text. Symbol search uses the language server's index and finds definitions that a text search might miss due to formatting or whitespace.

- **Test suite**: The full collection of automated tests for a codebase. The test suite is the only documentation that fails when it lies; reading it tells you what contracts the team believed they were implementing.

- **Transport / handler layer**: The edge of the system that speaks HTTP, accepts CLI arguments, or listens to a queue, and adapts external input into internal calls. The handler layer is the first place control flow enters first-party code.

- **Tribal knowledge**: Undocumented understanding that lives only in the heads of people who have worked on the system. Tribal knowledge is the gap between what the code says and what experienced engineers know; surfacing it into documentation is a core output of deep codebase work.

- **Triangulation**: Locating a target by combining several independent cheap signals — search, trace, data-flow analysis, test-reading, git history — that converge on the same spot. Triangulation replaces exhaustive reading with targeted confirmation.

- **Unit test**: A test that pins a single function's or class's contract in isolation, typically with dependencies mocked or faked. Unit tests are the most granular executable documentation; each one describes one expected behavior.

- **User-visible string**: An error message, label, route path, or configuration key that appears verbatim in the running application. User-visible strings are the most reliable bridge from a symptom you can observe to the code that produced it.

- **Word boundary**: A regex or search constraint that matches a term only as a whole word, preventing a search for `user` from matching `username` or `superuser`. Word boundaries narrow noisy queries to the matches you actually want.
