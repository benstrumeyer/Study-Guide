# L10 — The Architect: Making the Safe Path the Only Path

## Intuition

Picture two factory floors. On the first, a warning sign hangs over the table saw: "Keep hands clear of blade." Every worker who's been trained knows the rule. Most days it holds. Then a new hire starts, or a veteran is rushed, or the sign fades and nobody replaces it — and a hand goes where it shouldn't. On the second floor, the saw has a blade guard bolted over it and a push-stick is the only tool that physically reaches the material. There is no rule to remember, because there is no unsafe way to use the machine that's also the *easy* way to use the machine. The guard doesn't rely on anyone's training, alertness, or good day versus bad day. It's just how the machine is built.

Lessons 1 through 9 of this guide taught you to be the trained worker: map sources to sinks, canonicalize before you validate, parameterize instead of concatenate, encode per context, prove it holds with fuzzing. That's real, necessary skill — and it does not scale. It scales to one engineer, on one team, on one good day, reviewing one diff carefully. It does not scale to four hundred engineers across thirty services, half of whom have never read this guide, shipping code at 4pm on a Friday under a deadline. Every technique in L01–L09, done correctly by hand, on every call site, forever, is not a strategy — it's a hope.

This lesson is about building the blade guard: changing the codebase, the tooling, and the org's incentives so that the *safe* way to query a database, render HTML, shell out, touch the filesystem, or template a string is also the *easiest* way — and the unsafe way either doesn't compile, doesn't lint clean, doesn't merge, or requires a signature from someone who has to explain why. You're not asking four hundred engineers to remember nine lessons. You're making it so they don't have to.

## What's actually happening

**The scaling problem, stated precisely.** Every prior lesson operates at the call-site level: one query, one template, one exec call, one path join. The cost of getting it right is paid by whichever engineer touches that line, at the moment they touch it, using whatever knowledge they happen to have that day. Multiply that by every call site, every engineer, every day, forever, and the probability that *all* of them are correct *all* of the time converges to zero — not because engineers are careless, but because it's a large-numbers problem, not a skill problem. You cannot code-review your way out of a large-numbers problem; you can only reduce the number of independent decisions being made. That's the entire purpose of a platform standard: collapse "get this right at every call site" into "get this right once, in one library, and make every call site use it."

**Three levers, and they only work together.** Secure-by-default platform design has exactly three moving parts, and a program that only has one or two of them will stall:

1. **Sanctioned libraries** — one blessed, easy-to-use, hard-to-misuse API per destination (per sink class from L01's boundary map), so the correct choice requires zero security knowledge to reach for. A parameterized-query helper that takes an object and returns SQL is easier to type than string concatenation. A component library with auto-escaping is easier to reach for than raw DOM string-building. If the safe API isn't also the *convenient* API, engineers will route around it under deadline pressure — not out of malice, but because the raw API is one line shorter and ships an hour sooner.
2. **Enforcement gates** — lint rules, custom static-analysis (SAST) rules, and CI checks that make the unsafe path fail loudly and early, before a human reviewer ever has to catch it by eye. A library that's merely *recommended* in a wiki page gets forgotten within a quarter. A library whose alternative is blocked by CI gets used because there's no other option that ships.
3. **Migration and rollout** — the plan that gets you from "the standard exists" to "the standard is what actually runs in production," across a legacy codebase nobody has the appetite to rewrite in one pass, and across teams who didn't write this guide and don't report to whoever did.

Skip libraries and you have only gates — engineers hit a wall with no paved road on the other side, and they either build their own ad hoc workaround (now unreviewed and inconsistent) or get an exception approved and never revisit it. Skip gates and you have only libraries — a nice, well-designed API that half the codebase uses and half doesn't, with no mechanism forcing convergence, so the map from L01 stays permanently half-red. Skip migration and rollout and you have a standard that's true of greenfield code and false of the 200,000 lines that predate it — which is where the actual incidents keep happening, because attackers don't care which quarter the vulnerable line was written in.

```mermaid
flowchart TD
    Start{"Which lever is missing?"}
    Start -->|"No sanctioned library"| L1["Gates only:<br/>engineers hit a wall with no paved road,<br/>build unreviewed ad hoc workarounds"]
    Start -->|"No enforcement gate"| L2["Libraries only:<br/>half the codebase adopts it, half doesn't,<br/>no mechanism forcing convergence"]
    Start -->|"No migration plan"| L3["True of greenfield code,<br/>false of the legacy codebase<br/>where incidents actually happen"]
```

*Each lever compensates for a specific gap the other two leave open; drop one and that gap doesn't close.*

**Why this is a platform-team job, not a reviewer job.** Code review (see L09 for the verification half of this) catches what a specific reviewer, on a specific day, happens to notice in a specific diff. It's a detection control applied per-change. A platform standard is a prevention control applied per-organization: it changes what's possible to write, not just what's likely to be caught. The distinction matters because detection controls have a miss rate that never reaches zero and doesn't improve with headcount — adding more reviewers adds more coverage, not more certainty. Prevention controls, once built, apply uniformly to every future line of code without needing anyone to remember anything, and their failure mode is visible (a build breaks) rather than silent (a reviewer missed it).

## The workflow

1. **Aggregate the boundary maps.** Every team that's done the L01 exercise has produced a map of sinks for their service. Collect them. You're not looking for every unique call site — you're looking for the *sink classes* that recur across the org: SQL/ORM query construction, HTML/template rendering, shell invocation, filesystem path handling, structured-query builders (NoSQL/LDAP/XML), and log formatting. In most orgs this list is short — six to ten sink classes cover the overwhelming majority of injection surface, even across dozens of services.

2. **For each sink class, choose or build exactly one sanctioned library.** Prefer adopting what the language/framework ecosystem already gives you for free (an ORM's parameterized query builder, a templating engine with auto-escaping on by default, `execFile` over `exec`) over building something in-house — in-house security wrappers are themselves an unaudited attack surface and a maintenance burden nobody signed up for. Only build custom when the ecosystem's default has a known escape hatch you need to close off (e.g., wrapping a templating engine to permanently disable its "raw/unescaped" helper).

3. **Write the enforcement rule before you write the migration plan.** For each sanctioned library, write the corresponding lint rule or SAST rule that flags the *raw* API it replaces. Do this early — the rule is also your inventory tool. Running it in report-only mode across the whole codebase tells you exactly how much legacy surface you're dealing with, which becomes the input to step 6.

4. **Land the rule in CI as a blocking gate for new code first.** Never turn on a hard gate against the entire existing codebase on day one — see Pitfalls below for why that always backfires. Scope the gate to diffs that touch files not already on a suppression list (the "ratchet," step 7).

5. **Build the escape hatch before anyone needs it.** There will always be a legitimate exception — a legacy driver with no parameterized API, a perf-critical bulk path, a third-party library's constraints. Design one explicit, auditable way to bypass the gate (an inline suppression comment that requires a linked ticket and an expiry date, reviewed by a specific owner) *before* the gate goes live. If you don't build a sanctioned escape hatch, engineers build unsanctioned ones — and those don't show up in any dashboard.

6. **Prioritize legacy migration by exposure, not by convenience.** Rank existing violations by how close the sink sits to an untrusted source: public-facing endpoints first, internal admin tools second, offline batch jobs last. Where possible, automate the fix with a codemod (a scripted find-and-rewrite, e.g., `jscodeshift`/`ts-morph` transforms for common patterns like string-concatenated queries with a fixed shape) rather than hand-editing thousands of call sites — hand migration at scale reintroduces exactly the per-call-site error rate this whole lesson exists to eliminate.

7. **Ratchet the gate backward over time.** Start with a frozen baseline (a snapshot list of every existing violation, checked in as a suppression file). CI fails only on *new* violations not in the baseline. As migration proceeds, shrink the baseline file — every shrink is a small, reviewable PR, and the gate gets strictly stricter over time without ever requiring a single big-bang cutover that blocks all other work.

8. **Roll out with a golden-path scaffold, not just a policy doc.** A `create-service` or `create-endpoint` template that already wires in the sanctioned libraries by default does more for adoption than any amount of documentation, because it makes "do it right" the zero-effort default for anyone starting something new. Pair it with a short onboarding note and, if the org is large enough, a named champion per team who owns triaging that team's lint/SAST findings — a security or platform team with five people cannot personally review the output of four hundred engineers, but five champions embedded in the teams that generate the findings can.

9. **Instrument and report, don't install-and-forget.** Track, per quarter: percentage of sink call sites covered by a sanctioned library, count and age of open escape-hatch exceptions, and trend of new-violation attempts caught by the gate (a rising trend after rollout usually means the gate is working, not failing — it's catching things a human reviewer used to miss silently). A program with no dashboard loses executive sponsorship the moment its original champion changes teams.

```mermaid
flowchart TD
    PR["PR touches a sink call site"] --> Base{"File already in<br/>suppression baseline?"}
    Base -->|Yes| Warn["Warn only,<br/>counts toward baseline shrinkage"]
    Base -->|No| Lint["Lint / SAST rule runs"]
    Lint --> Viol{"Raw or unsafe API used?"}
    Viol -->|No| Merge["Merge allowed"]
    Viol -->|Yes| Hatch{"Escape hatch claimed?<br/>(ticket + owner + expiry)"}
    Hatch -->|No| Block["CI blocks the PR"]
    Hatch -->|Yes| Merge
```

*New and changed code hits the gate immediately; a legacy file rides the warn-only baseline until someone shrinks it.*

## Produce the artifact

The artifact is the actual **Input Validation & Output Encoding platform standard** — the document (or, better, the document plus the CI config it describes) that an engineer can open and know, without asking anyone, which library to use for a given sink and what will happen if they don't. Below is a worked version for a representative stack: Node/TypeScript services, PostgreSQL, server-rendered and React front ends, internal admin CLIs — matching the stack used in L01's worked example.

**1. Sanctioned library per destination.**

| Sink (from L01's map) | Raw/unsafe API (banned) | Sanctioned library/API | Why it's the easy choice |
|---|---|---|---|
| SQL / relational DB | Raw string-concatenated queries via `db.query(str)` | `pg` tagged-template helper or ORM query builder (parameterized only) — org-standard wrapper `@acme/db` | Wrapper's only exported query function takes `(sql, params[])`; there is no string-concat overload to reach for |
| HTML body/attribute | Manual template strings, `dangerouslySetInnerHTML`, `innerHTML =` | React JSX (auto-escapes by default) + `@acme/safe-html` attribute helper for the rare raw-HTML case, wrapping DOMPurify | JSX is already the default way to render; the unsafe path requires an extra, greppable, named escape hatch |
| Shell / OS commands | `child_process.exec(str)` | `child_process.execFile(cmd, argv[])` via `@acme/proc` wrapper that forbids shell:true | Wrapper's type signature only accepts an argv array, not a string — misuse is a compile error, not a runtime one (see L06) |
| Filesystem paths | Raw `fs.readFile(userPath)` | `@acme/safe-fs` `resolveWithin(root, userPath)` helper (canonicalize + containment check, see L03/L06) | One import replaces manual `path.join` + manual traversal checks engineers were writing inconsistently |
| Template engines | Handlebars with `{{{ }}}` raw helper enabled | Org Handlebars instance compiled with `noEscape: false` and the raw helper removed from the registered helper set | The dangerous helper doesn't exist in the shared instance; there's nothing to accidentally reach for |
| Structured queries (Mongo/LDAP) | Raw operator objects built from user input (`{ $where: userInput }`) | `@acme/db` Mongo helper that strips/rejects `$`-prefixed keys from any object built from request data (see L07) | Default behavior rejects the dangerous shape instead of requiring the caller to remember to check for it |
| Logging | `logger.info(\`...${userInput}...\`)` with a text formatter later parsed by the log viewer | `@acme/log` structured-logging API — `logger.info('ticket created', { subject: userInput })`, fields never string-interpolated into the message, viewer renders fields as data not markup | Structured call signature makes concatenation-into-message the awkward path, not the natural one (see L07) |

**2. CI/lint enforcement gates.**

| Rule name | Tool | Blocks | Enforcement | Rollout phase |
|---|---|---|---|---|
| `acme/no-raw-sql-concat` | Custom ESLint rule (AST check for string concatenation/template literals passed to `db.query`) | Raw SQL sinks | Blocking on new/changed files | Phase 1 (day 0) |
| `acme/no-dangerous-html` | ESLint (`no-dangerous-html` custom + `eslint-plugin-react` `no-danger`) | `dangerouslySetInnerHTML`, raw `innerHTML` | Blocking on new/changed files | Phase 1 |
| `acme/no-shell-exec` | Semgrep rule matching `child_process.exec(` and `execSync(` with any argument shape | Shell metacharacter injection | Blocking org-wide (no legacy exceptions — see below) | Phase 1 |
| `acme/no-unresolved-path` | Semgrep rule matching `fs.*(` calls where the path argument traces to a request-derived variable without passing through `resolveWithin` | Path traversal | Warn-only, ratcheting to blocking per team | Phase 2 |
| `acme/no-mongo-operator-passthrough` | Custom Semgrep rule for `$`-prefixed keys built from `req.body`/`req.query` | NoSQL operator injection | Blocking on new/changed files | Phase 1 |
| CodeQL default security query pack | GitHub CodeQL (or equivalent SAST) | Cross-cutting: SQL/command/path injection, XSS sinks the custom rules miss | Non-blocking findings feed a triage queue; promoted to blocking per-rule once false-positive rate is under a set threshold | Phase 2 |

A minimal example of rule #1 as an actual ESLint rule (illustrative, not exhaustive):

```js
// eslint-plugin-acme/rules/no-raw-sql-concat.js
module.exports = {
  meta: { type: 'problem', docs: { description: 'db.query() must not receive a concatenated/template string' } },
  create(context) {
    return {
      CallExpression(node) {
        if (node.callee.property?.name !== 'query') return;
        const arg = node.arguments[0];
        const isConcat = arg?.type === 'BinaryExpression' && arg.operator === '+';
        const isTemplateWithExpr = arg?.type === 'TemplateLiteral' && arg.expressions.length > 0;
        if (isConcat || isTemplateWithExpr) {
          context.report({ node, message: 'Use @acme/db parameterized query — see input-validation-output-encoding/L10' });
        }
      },
    };
  },
};
```

And the CI gate that makes it load-bearing rather than an editor suggestion nobody enables:

```yaml
# .github/workflows/security-lint.yml
jobs:
  security-lint:
    steps:
      - run: eslint --config .eslintrc.security.js $(git diff --name-only origin/main...HEAD)
      - run: semgrep --config .semgrep/acme-rules.yml --error --baseline-commit origin/main
```

The `--baseline-commit` flag on Semgrep (or an equivalent suppression file mechanism for other tools) is the ratchet: it fails only on findings introduced since the baseline, never on the entire legacy inventory at once.

**3. Legacy migration plan.** Three phases, in order:

1. **Freeze the baseline** (week 1). Run every rule org-wide in report-only mode; check in the resulting findings list as a suppression baseline. This is the honest inventory — it will be large, and that's expected, not a reason to delay Phase 1 gating of new code.
2. **Codemod the mechanical majority** (weeks 2–8). Most string-concatenated queries and `exec()` calls follow a small number of repeatable shapes. Write a codemod for the top two or three shapes, run it against the highest-exposure services first (public API > internal tools > batch jobs), and shrink the baseline file with each merged codemod PR.
3. **Hand-migrate the long tail with an owner and a deadline per service** (ongoing). What's left after codemods are the genuinely unusual call sites. Assign one findings-owner per service team (the champion from workflow step 8), give each an expiring exception if they can't land the fix immediately, and track baseline shrinkage on the quarterly dashboard from workflow step 9.

```mermaid
flowchart LR
    P1["Phase 1<br/>Freeze baseline<br/>(week 1)<br/>run rules org-wide, report-only"] --> P2["Phase 2<br/>Codemod the<br/>mechanical majority<br/>(weeks 2-8)"] --> P3["Phase 3<br/>Hand-migrate<br/>the long tail<br/>(ongoing, owner + deadline)"]
```

*Each phase shrinks the baseline file; nothing here waits for a single big-bang cutover.*

**4. Rollout and adoption.** A `npx create-acme-service` scaffold that ships with `@acme/db`, `@acme/proc`, `@acme/safe-fs`, and the lint config pre-wired; a one-page onboarding doc linking to this guide; a named security champion per team for findings triage; and a quarterly metrics review (baseline size, exception count/age, new-violation catch rate) presented to engineering leadership so the program has a funding line independent of any one person's tenure.

## Pitfalls

- **Turning on a hard, org-wide gate against the full legacy codebase on day one.** This is the single most common way these programs die. Thousands of pre-existing findings block every unrelated PR; teams escalate; the gate gets disabled entirely (not fixed — disabled), and it's politically much harder to re-enable a control that's already been turned off once than to ratchet one in gradually. Always gate new/changed code first, ratchet backward.
- **An escape hatch with no tracking.** A `// eslint-disable-next-line` with no linked ticket, no owner, and no expiry doesn't get revisited — it becomes permanent, and six months later nobody remembers why it's there or whether the exception still applies. Every suppression needs a ticket and a review date, or it's not an exception, it's a second unmonitored standard.
- **A sanctioned library that's harder to use than the raw API it replaces.** If `@acme/db`'s parameterized helper requires three more lines of ceremony than `db.query(rawString)`, engineers under deadline pressure will reach for the raw driver, and no lint rule fixes that because the rule itself will get the "just this once" suppression comment. The library has to win on convenience, not just on safety, or adoption stays voluntary in practice regardless of policy on paper.
- **A lint/SAST rule nobody owns.** Rules rot: frameworks upgrade, new patterns emerge that the rule doesn't cover, false positives accumulate, and engineers start reflexively suppressing findings without reading them. A rule with no named owner to triage false positives and update the pattern list becomes noise, and noise gets muted org-wide — often silently, in a config file nobody reviews.
- **Confusing "we have a security team that reviews PRs" with "we have a secure-by-default platform."** A review step is a detection control with a nonzero miss rate that doesn't improve by adding more reviewers to a growing engineering org — it's L09's job, not this lesson's. This lesson is about removing the need for a human to catch the mistake in the first place. A platform standard that still routes every sink through manual review at merge time hasn't actually reduced the org's exposure to human attention lapses; it's just centralized it onto a smaller, more overloaded team.
- **Missing new interpreter surface as the stack evolves.** GraphQL resolvers, a newly adopted templating engine, a search-index query DSL, a new message-queue payload format — each new technology adopted anywhere in the org is a new sink class that the existing rule set doesn't cover yet. Treat this as ongoing platform ownership (recurring boundary-map reviews per L01, feeding new sanctioned libraries and rules), not a project with an end date.
- **Presenting compensating controls as if they were the structural fix during migration.** A WAF rule or CSP header (L08) bought during the legacy-migration window is a reasonable stopgap, but if the quarterly dashboard reports "risk mitigated" once the WAF rule ships, the actual parameterization/encoding fix quietly falls off the roadmap. Compensating controls reduce blast radius while the structural fix is in flight; they are never the finish line.
- **No metrics, no sponsor, no survival past a reorg.** A platform standard that lives only in one engineer's head and one wiki page evaporates the moment that engineer changes teams. The dashboard from workflow step 9 isn't bureaucratic overhead — it's the artifact that lets a new owner, or a skeptical VP during budget season, see the program is working and keep funding it.

## Terms used

- **Secure-by-default / pit of success** — a design property where the path of least resistance for an engineer is also the safe path, so avoiding a vulnerability class doesn't depend on anyone remembering a rule.
- **Golden path** — the officially supported, pre-wired way to build something (a service scaffold, a sanctioned library set) that's also the fastest way, so it's chosen by default rather than by mandate.
- **Escape hatch / break-glass exception** — an explicit, auditable, time-boxed way to bypass a sanctioned default when a genuine exception exists, distinct from an unmonitored workaround.
- **SAST (static application security testing)** — automated source-code analysis (e.g., Semgrep, CodeQL) that flags dangerous patterns without executing the code, run in CI as an enforcement gate rather than only as an editor hint.
- **Ratchet / baseline suppression** — a mechanism that freezes the current set of known violations as an accepted baseline and fails CI only on new violations, letting a gate tighten incrementally rather than requiring a single blocking cutover.
- **Codemod** — a scripted, automated source-code transformation (e.g., via `jscodeshift`/`ts-morph`) used to migrate a repeatable unsafe pattern across many call sites without hand-editing each one.
- **Strangler-fig migration** — replacing a legacy system or pattern gradually, route by route or file by file, by growing the new path around the old one until the old path can be removed, rather than a big-bang rewrite.
- **Champion model** — embedding a named point-of-contact within each product team who owns triaging that team's platform-standard findings, so a small central platform/security team's judgment scales across the org without becoming a bottleneck.
- **Policy-as-code** — expressing an org standard (which libraries are sanctioned, which patterns are banned) as an executable lint/SAST rule and CI gate rather than as a document that has to be read, remembered, and voluntarily followed.

## Going deeper

- This lesson is the destination every prior lesson has been building toward: [[./L01-one-string-many-destinations.md]]'s boundary map is what you aggregate in workflow step 1; [[./L02-designing-allowlists.md]] and [[./L03-canonicalize-before-validate.md]] are exactly what a sanctioned validation library encodes so no call site has to reinvent it; [[./L04-parameterization-beyond-sql.md]], [[./L05-context-aware-encoder.md]], [[./L06-shell-and-filesystem-hardening.md]], and [[./L07-long-tail-of-interpreters.md]] are the per-sink techniques that become the sanctioned libraries in the artifact above.
- [[./L08-compensating-controls-without-theater.md]] — read alongside the Pitfalls section here: compensating controls have a real, bounded role during a legacy migration window, but this lesson is where that boundary gets enforced institutionally instead of case by case.
- [[./L09-fuzzing-and-exploit-then-fix.md]] — the verification discipline that should run *inside* CI as a companion to the lint/SAST gates in this lesson's artifact; a gate that blocks a known-bad pattern and a regression suite that proves a fixed one stays fixed are two halves of the same enforcement layer.
- Corpus context: [[../owasp-top-10/_index.md]] (the vulnerability classes this entire guide, and this lesson's enforcement gates, exist to eliminate structurally rather than detect reactively), [[../cicd-pipelines/_index.md]] (where the lint/SAST/ratchet gates in this lesson's artifact actually live and run), [[../code-review/_index.md]] (how the champion model and escape-hatch review process interact with normal PR review), [[../design-docs-adrs/_index.md]] (the platform standard itself is best maintained as a living ADR-style doc, versioned alongside the sanctioned libraries it describes), [[../testing-in-ci/_index.md]] (regression tests from L09 belong in the same CI surface as this lesson's enforcement gates).
