# Judgment: What Belongs in Postman, and What Doesn't

> Collection hygiene as a governed system, git-connected workspaces and team roles, and deliberately routing work to curl, .http files, k6, contract brokers and code tests.

**Tier:** Master
**Lesson handle:** Audit a real collection your team depends on, classify every request, and write a one-page decision doc on what stays and what moves.

## Intuition

Every tool built for exploration eventually gets used for infrastructure. A spreadsheet becomes the company's accounting system. A shared doc becomes the source of truth for a process nobody wrote down anywhere else. A Postman collection, saved once to answer "does this endpoint work," becomes over eighteen months the only living description of how the API actually behaves — three hundred requests deep, half of them duplicates of each other with one header changed, half the environments pointing at services that were decommissioned last spring, and nobody left on the team who remembers which assertions were load-bearing and which were copy-pasted as a placeholder in 2024 and never touched again.

This is not a Postman problem. It is what happens to any shared, mutable, low-friction tool when nobody owns its shape. A codebase resists this decay because it has forcing functions built in: a compiler that fails on nonsense, a test suite that fails on regressions, a diff that a reviewer has to approve, and a blame log that says who wrote a line and when. A GUI tool historically had none of those forcing functions — you could delete a folder of requests with two clicks and nobody would know until the next person who needed them found them gone, and you could edit a shared environment's variables in a browser tab and every teammate's next run would silently pick up your change.

The final rung of this ladder is about closing that gap deliberately: treating an API-testing practice as a system you design and govern, not a pile of requests you accumulate. That means naming the specific ways collections rot, building structural countermeasures for each one, using the git-connected workspace model that v12 makes possible to get real code-review discipline over a thing that used to be a shared mutable blob, and — the part most guides skip because it's less flattering to the tool — knowing exactly which jobs do not belong in Postman at all, and having the discipline to route them elsewhere even when Postman *could* technically do them.

Think of it like a toolshed. A GUI-based HTTP client is a fantastic multitool: pliers, screwdriver, wire stripper, all in one folding case, brilliant for the job that shows up unannounced. But you would not frame a house with a multitool. Framing a house needs a table saw, a nail gun, a level, each purpose-built. The senior move is not owning more tools than everyone else — it's knowing which tool a given cut actually calls for, and being willing to put the multitool down.

## What's actually happening

**How collections rot, mechanically.** Every failure mode here has the same root cause: the collection has no schema for what belongs in it, and nothing stops entropy from accumulating.

- *Duplicated, drifting requests.* Someone needs "the same request as this other one, but for staging" or "almost the same request, but with a different body." The fast path is duplicate-and-edit. Six months later there are four near-identical requests, each fixed independently when the API changed, and they have quietly diverged — three assert one status code, one asserts another, and nobody can say which is current without re-testing each one against the live API.
- *Dead environments holding stale secrets in initial values.* An environment gets created for a demo, a spike, or a service that later got retired. It never gets deleted because deleting things feels risky and nobody's job. The initial values on it — remember, initial values sync to every teammate — still hold a token issued against a service that no longer exists, or worse, one that still works and that nobody remembers granting.
- *Unread assertions outliving their author.* A `pm.test` written by someone who left the team a year ago is still green every run, but nobody could tell you today whether it is checking something real or checking a stale assumption that happens to still be true by accident. A passing suite with unread assertions is not confidence — it is unexamined risk wearing a green checkmark.
- *Per-request auth instead of inheritance.* Someone hardcodes a bearer token into one request's headers instead of setting auth at the collection level, usually under deadline pressure. The next credential rotation updates the collection's auth helper and misses that one request, which now silently fails — or worse, silently succeeds against a token that should have been revoked.
- *Folder structures fossilized from one sprint.* A folder named `Sprint-14-Bugfixes` or `New-Checkout-Flow-Testing` made total sense to the person who created it and means nothing to anyone six months later, including that person. The collection's navigation stops mapping to the API's actual shape and starts mapping to a snapshot of one team's planning tool from a specific week.

None of these are exotic. They are the predictable output of a shared, easily-edited surface with no review gate — the same decay that hits any wiki, shared spreadsheet, or unowned config file. What makes it worse in Postman specifically is that a collection *looks* authoritative right up until the moment someone actually runs it and discovers half of it lies.

**The structural countermeasures.** Each rot pattern above has a fix that is structural, not just a one-time cleanup — meaning it changes how the collection is *built* going forward, not just how it looks today.

- Duplication → **inherited auth and scoped variables** instead of copy-paste. A request that differs from another only by environment should be *one* request run against *two* environments, not two requests. If a request differs by more than environment, that's a sign it belongs in a different, purpose-scoped collection rather than a sibling of the thing it was copied from.
- Dead environments → a **named owner and a review cadence**. Every environment gets a person (or team) responsible for it, and environments without a live consumer get deleted, not archived-and-forgotten. Deleting is safer than it feels, because —
- Unread assertions and silent deletion risk → **reviewed diffs**. This is the biggest structural lever on the whole list, and it's covered on its own below.
- Per-request auth → **auth set once, at collection level, and inherited everywhere**, exactly as built at Rung 5. Any request overriding that inheritance should be a flagged exception with a comment explaining why, not a silent default.
- Fossilized folders → **single-purpose collections** with folder structure that mirrors the API's actual resource model or a named test scenario, revisited on a cadence rather than left as sediment from whichever project last touched it.

```mermaid
flowchart TD
    R1["Duplicated, drifting requests"] --> F1["Inherited auth + one request<br/>run across environments,<br/>not copy-pasted per environment"]
    R2["Dead environments with<br/>stale secrets in initial values"] --> F2["Named owner per environment<br/>+ scheduled deletion of unused ones"]
    R3["Unread assertions outliving<br/>their author"] --> F3["Reviewed diffs —<br/>every assertion has a<br/>traceable author and reason"]
    R4["Per-request auth instead<br/>of inheritance"] --> F4["Auth set once at collection level,<br/>overrides are flagged exceptions"]
    R5["Folder structure fossilized<br/>from one sprint"] --> F5["Single-purpose collections,<br/>folders mirror the API's<br/>resource model, not a sprint name"]

    classDef rot fill:#5a1f1f,stroke:#c0392b,color:#fff
    classDef fix fill:#1f3d2b,stroke:#2ecc71,color:#fff
    class R1,R2,R3,R4,R5 rot
    class F1,F2,F3,F4,F5 fix
```

**Reviewing collection changes like code.** This is the countermeasure that subsumes most of the others, and it used to be aspirational advice — "you *should* review changes to shared collections" — with no real mechanism behind it, because a collection lived as a single JSON blob synced through Postman's own cloud storage. Anyone with edit access could change it, the change applied immediately to everyone, and there was no diff view, no pull request, no required approval. You could look at *a* version history in the app, but there was no way to gate a change behind a reviewer's sign-off before it took effect.

**Collection schema 3.0.0 — YAML, multi-file on disk — is what makes literal code review possible**, because it's the format Native Git workflows support. Once a collection is a directory of YAML files in a repository instead of a single JSON blob in a cloud workspace, everything that already works for code works for the collection: a change is a branch, the branch is a diff, the diff goes through a pull request, a reviewer reads exactly what changed — this assertion was added, that folder was restructured, this variable's default was edited — approves or requests changes, and the merge is the point at which the change actually takes effect for the team. A stale environment doesn't just get deleted by whoever felt like it; the deletion is a reviewable diff with a name attached. An assertion doesn't quietly stop meaning anything; changing or removing it is a change someone signed off on, with a commit message explaining why.

This doesn't happen automatically just because the format changed — a git-connected workspace is a capability, not a mandate. A team that connects its workspace to git but still lets anyone push straight to the main branch has the format without the discipline. The judgment call at this rung is recognizing that the tooling finally supports the discipline you should have wanted all along, and choosing to actually require it: branch protection, required reviewers, and a habit of reading collection diffs with the same attention you'd give a code diff, because a wrong assertion or a leaked initial-value secret is exactly as consequential as a bug in application code.

**Team workspaces, roles, and the API Catalog.** Above the single collection sits the organizational layer: **team workspaces** as the shared space a group of people work in, **role-based access** controlling who can edit versus merely view or run, and the **API Catalog** as the org-wide management plane above individual workspaces — the place an organization tracks what APIs and services exist across all its teams, not just what's in any one workspace. The point of naming this layer is not to pretend deep operational fluency with it — treat it as the governance shape to recognize and reach for, not a feature list to recite. What matters for judgment is knowing that collection hygiene doesn't stop at "my collection is clean" — at organizational scale the same rot patterns (duplication, orphaned ownership, drift) happen *between* teams' collections and APIs, and the Catalog is Postman's answer to needing visibility over that at the org level.

**Multi-protocol reach and Agent Mode.** Worth naming plainly, without overclaiming operational experience with any of it: v12 Postman's reach extends past plain HTTP to **GraphQL, gRPC, WebSocket, Socket.IO, and MQTT**, plus support for **MCP**, and it has an **Agent Mode**. Knowing this exists matters for judgment in one specific way — it keeps you from reflexively reaching for a second, protocol-specific tool the moment a service isn't plain REST, when the client in front of you may already speak that protocol. It does not mean every protocol is equally well-supported or that Postman is automatically the right home for testing it; that's a case-by-case call, same as everything in the next section.

## The workflow (copy this)

The routing decision is the actual skill this rung teaches. Before building anything, ask: what *kind* of work is this, and which tool is built for that kind of work?

```mermaid
flowchart TD
    Q["New API-testing need"] --> T{"What is this,<br/>fundamentally?"}
    T -- "One-off call,<br/>ticket-pasteable" --> A["curl<br/>no state, no account,<br/>no export step"]
    T -- "Request set that should<br/>live in the repo, reviewed<br/>in normal code PRs" --> B[".http / .rest files<br/>plain text, diffable"]
    T -- "Shared exploration,<br/>docs, auth-flow debugging,<br/>mocking, smoke checks" --> C["Postman<br/>collection + workspace"]
    T -- "Load, stress, soak,<br/>throughput, latency" --> D["k6 / Gatling / JMeter"]
    T -- "Will the next deploy<br/>break a consumer?" --> E["Consumer-driven contract<br/>testing + broker +<br/>can-i-deploy gate"]
    T -- "Business logic,<br/>edge cases, deep<br/>functional regression" --> F["The application's own<br/>test framework, in-repo"]
    T -- "CORS, SameSite,<br/>preflight, fetch stack" --> G["A real browser<br/>Postman is not one"]

    classDef postman fill:#1f3d2b,stroke:#2ecc71,color:#fff
    class C postman
```

Work each branch as a real decision, not a reflex:

1. **curl (or HTTPie) for one-offs.** If the request exists to answer a question right now, or to paste into a ticket so a colleague can reproduce something without installing anything, curl wins. No account, no workspace to keep in sync, no state you forgot about. This was true at Rung 1 and it's still true here — the honest boundary never moved, it just now sits inside a bigger map of boundaries.
2. **`.http` / `.rest` files for requests that belong in the repo.** When a set of requests documents how to call *this service*, and the people who need to review changes to it are the same people reviewing the code, a plain-text `.http` file with a REST-client editor extension is simpler than a synced cloud collection. It's diffable with zero setup, has no separate sync model to reason about, and lives exactly where the code that implements the endpoints lives. Postman's v3 YAML format narrows the gap considerably — a git-connected collection is also diffable and in-repo now — but a flat `.http` file is still the lower-friction choice when all you actually need is "a few requests, versioned with the code."
3. **k6 (or Gatling, or JMeter) for load.** The Collection Runner is a functional test runner; cranking its iteration count does not produce meaningful concurrency, and using it that way mostly measures your own laptop and network. Load testing is a distinct discipline — ramping virtual users, holding sustained throughput, measuring latency percentiles under contention — and it needs a tool built for that measurement, not a client dressed up to attempt it.
4. **Consumer-driven contract testing for "will this deploy break someone."** A schema assertion in a post-response script tells you that *this* response matched *this* schema on *this* run. It says nothing about which consumers depend on which fields, and it cannot stop a provider's deploy. That's a different question with a different mechanism: consumer-driven contract tests recorded against a broker, and a `can-i-deploy`-style gate that checks a proposed provider version against every consumer's recorded expectations before the deploy is allowed to proceed. If the actual fear is "our API team ships and breaks the mobile team without warning," a Postman collection — however thorough — is the wrong shape of tool for that fear.
5. **The application's own test framework for business logic.** This is the hardest one to accept because it's the most tempting to skip: writing assertions in the language and framework the application itself is written in, in the same repository, running in the same CI. An assertion that lives in a GUI's post-response script lives outside your refactoring tools (rename a field and nothing tells the collection to update), outside blame history (no `git blame` on a Scripts tab), and outside your reviewers' normal habits (nobody reads Postman diffs with the rigor they read a pull request, even with git-connected workspaces, because it isn't where they're used to looking). Deep functional regression coverage belongs in code tests for the same reason application logic belongs in the application: it's where the people who maintain it actually look.
6. **A real browser for CORS and cookies.** Said at Rung 6 and worth repeating at the top: Postman is an HTTP client, not a browser. It does not enforce CORS, and it does not reproduce a browser's `SameSite` cookie behavior. A request that "works in Postman" tells you nothing about whether it will work from the frontend that actually has to run in a browser.

## Produce the artifact

**The collection lifecycle, end to end.** Below is the shape a healthy collection moves through — and the honest exits along the way, where the right move is retiring part of it into a better home rather than letting it accumulate forever.

```mermaid
stateDiagram-v2
    [*] --> Exploring
    Exploring: Exploring — ad hoc requests, reading the API
    Exploring --> Documented: worth saving and sharing
    Documented: Documented — folders, descriptions, examples
    Documented --> Parameterized: needs to run against more than one deployment
    Parameterized: Parameterized — environments, scoped variables
    Parameterized --> Asserted: needs pass/fail, not just "I looked at it"
    Asserted: Asserted — post-response scripts, schema checks
    Asserted --> Automated: needs to run without a human watching
    Automated: Automated — CLI or Newman in CI, mocks, monitors
    Automated --> Governed: needs owners and review to stay trustworthy
    Governed: Governed — git-connected workspace, roles, reviewed diffs
    Governed --> RetiredElsewhere: the real job outgrew this tool
    RetiredElsewhere: Retired elsewhere — moved to code tests, k6, or a contract broker
    RetiredElsewhere --> [*]

    Asserted --> RetiredElsewhere: deep regression belongs in code
    Automated --> RetiredElsewhere: real need was load or contract gating
```

The artifact this rung asks for is not code — it's a decision document, because the skill being tested is judgment, not implementation. Produce:

1. **An inventory.** Walk one real, currently-used collection your team relies on. Classify every single request into one of: exploration scrap that should be deleted, documentation others rely on, a smoke check run after deploys, part of a functional regression suite, or something load-adjacent that snuck in because the runner was handy.
2. **A routing decision per bucket.** For each bucket, name where it should actually live using the routing map above — some of it legitimately stays in Postman (documentation, smoke checks, exploration, mocking, auth-flow debugging are all things Postman is genuinely good at). Some of it should move: functional regression to the app's test suite, anything load-shaped to k6, anything about consumer compatibility to a contract broker, anything that's really "just a request for the repo" to a `.http` file.
3. **Ownership and review.** Name who owns what remains in Postman, and write down the actual review process for changing it — ideally "it's a git-connected workspace, changes are pull requests, here's who approves" rather than "everyone can edit it and we trust each other," because trust is not a review process.
4. **Present it to someone who disagrees.** A decision doc that has never met resistance hasn't been tested. If a teammate would keep the regression suite in Postman because rewriting it in code is a real cost, that's a legitimate argument to have out loud — the point of this rung is making the tradeoff explicit and defensible, not enforcing one particular answer.

## Pitfalls

- **Treating "Postman can technically do this" as "Postman should do this."** The tool's flexibility is exactly what lets a load test, a contract check, and a business-logic regression all get bolted onto a collection that was never designed to hold any of them. Capability is not the bar; fit is.
- **Assuming git-connected workspaces enforce discipline automatically.** Connecting to git gives you the *capability* for reviewed diffs — branch protection, required reviewers, a habit of actually reading collection diffs — has to be turned on and practiced. A team that connects to git but still lets anyone merge straight to main has changed the storage format, not the culture.
- **Calling Newman "dead" or "deprecated."** It is not. As covered at Rung 9, Newman's npm package carries no deprecation flag and shows ongoing development; the accurate claim is narrower and sharper — it cannot run collection v3, so Postman's own guidance is to migrate to the Postman CLI for v3 collections, while 2.1.0-exported collections still run fine on Newman. Saying more than that is asserting something the evidence doesn't support.
- **Confusing "we have a lot of assertions" with "we have confidence."** A green suite full of assertions nobody has read since the author left is not evidence the system works — it's evidence nobody has looked recently. Assertion count is not a quality metric; traceable ownership is.
- **Letting the API Catalog / role-based access layer become an unexamined black box.** Naming these as the org-wide governance layer is not the same as having operated them. If you haven't used a capability, describe it as a shape to recognize rather than a workflow to prescribe in detail.
- **Using the routing decision once and never revisiting it.** A collection's right shape is a snapshot of what the API and the team needed at review time, not a permanent verdict. The same discipline that catches collection rot — periodic, owned review — applies to the routing decision itself.
- **Reaching for a bigger tool out of anxiety rather than fit.** The inverse mistake also happens: standing up a full contract-testing broker for a two-team integration that a well-maintained smoke-check collection would cover just fine. Match the tool to the actual failure mode you're worried about, in both directions.

## Terms used

- **Git-connected workspace** — a Postman workspace backed by a git repository, where collection schema 3.0.0's YAML/multi-file format lets changes be branched, diffed, and reviewed as pull requests rather than edited directly on a shared cloud blob.
- **Collection schema 3.0.0** — the YAML, multi-file-on-disk collection format introduced in v12; the only format Native Git workflows support, and the format Newman cannot run.
- **Role-based access** — permissions in a team workspace that differentiate who can edit a collection or environment from who can only view or run it.
- **API Catalog** — the org-wide management plane above individual team workspaces, for tracking APIs and services across an organization rather than within a single workspace.
- **Agent Mode** — a v12 capability named here for completeness; not covered in operational depth on this ladder.
- **`.http` / `.rest` files** — plain-text request files, readable by editor extensions, that live in a repository and are reviewed through normal code pull requests rather than through a separate collection-sync model.
- **k6 / Gatling / JMeter** — load-testing tools purpose-built for ramping concurrent virtual users and measuring throughput and latency percentiles, distinct from the Collection Runner's functional-iteration model.
- **Consumer-driven contract testing** — a testing discipline where consumers record their expectations of a provider against a shared broker, and a provider's deploy is gated on matching every consumer's recorded contract (a `can-i-deploy`-style check) before it ships.
- **Contract broker** — the shared service that stores consumer-recorded contracts and provider verification results, used to answer whether a given provider version is safe to deploy against its current consumers.
- **Collection rot** — the predictable decay of a shared, easily-edited collection with no review gate: duplicated drifting requests, dead environments with stale secrets, unread assertions, per-request auth, and fossilized folder structures.

## Going deeper

- [./L09-headless-formats-runners-and-ci.md](./L09-headless-formats-runners-and-ci.md) — the format and runner split (collection v3 vs 2.1.0, Postman CLI vs Newman) that git-connected workspaces sit directly on top of.
- [./L05-auth-helpers-and-oauth2-grants.md](./L05-auth-helpers-and-oauth2-grants.md) — the collection-level auth inheritance pattern that per-request auth drift violates.
- [./L08-schema-validation-and-the-spec.md](./L08-schema-validation-and-the-spec.md) — why schema assertions are not contract testing, argued in full at the point it first comes up.
- [../concepts.md](../concepts.md) — the full ten-rung route this lesson sits at the top of.
- [../../contract-testing/_index.md](../../contract-testing/_index.md) — where "will this deploy break a consumer" actually gets solved.
- [../../cicd-pipelines/_index.md](../../cicd-pipelines/_index.md) — the pipeline that a governed, headless collection plugs into.
