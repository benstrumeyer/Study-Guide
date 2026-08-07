# Prompts as Versioned Code
> A prompt that lives as a hardcoded string is a change nobody reviewed, tested, or can roll back — treat it like the code it functionally is.

**Tier:** 7/10 - Advanced | **Lesson handle:** `prompts-as-versioned-code`

## Intuition

Picture two teams shipping the same feature: an LLM-powered support triage that classifies incoming tickets.

Team A keeps the prompt as an f-string inside `triage_handler.py`. Someone notices the model is misclassifying refund requests, opens the file, tweaks a sentence, and pushes. It ships with the next deploy of the whole service. Three days later, accuracy on a different ticket type quietly drops. Nobody can say what the prompt looked like last Tuesday. Nobody can say who changed it, or why, without spelunking through `git blame` on a file that also contains routing logic, retry code, and logging. Rolling back means rolling back the deploy — API changes, dependency bumps, and all.

Team B keeps the prompt as a named, versioned template in its own file, separate from the code that calls it. The change to the refund-request instruction is a diff against `triage_classifier@v3` with a changelog entry: "v4: added explicit refund-vs-return distinction, tightened output enum." It goes through the same review a code change would. It's evaluated against a golden set before merge (that's the next lesson). When the regression shows up, someone points at the exact version diff, and rolling back is a one-line config change — pin back to `v3` — with zero code deploy.

Both teams are "prompting an LLM." Only one of them is doing prompt engineering as a discipline. The difference isn't cleverness of wording — it's treating the prompt as an artifact with an identity, a history, and a release process, exactly like you'd treat a function signature or a database migration.

This lesson is about that infrastructure. Not what to write in a prompt (rungs 1-4 covered that), not how to constrain its output (rung 5), not how to fit it in a budget (rung 6) — but how to manage the prompt itself as it changes over time, across a team, across environments, in production.

## What's actually happening

### The core problem: prompts change constantly, silently, and irreversibly

A prompt is not "done" when it first works. It changes because:

- The model gets updated (a new model version answers differently to the same words — see the Master-tier lesson on model-specific behavior).
- Real production inputs surface edge cases the prompt didn't anticipate.
- Downstream code changes what output shape it expects.
- Someone reads the prompt again in six months and realizes a sentence is ambiguous.

Every one of those changes has the same blast radius as a code change: it can break behavior for every caller, silently, with no compiler error and no test failure unless you built the tests yourself (rung 8). But because prompts are just strings, teams routinely handle them with none of the discipline they'd apply to actual code:

- No name — it's "the prompt" or "the system message," not `refund_classifier.system`.
- No version — there's exactly one copy, and editing it *is* the deploy.
- No changelog — the reason for a wording change lives, if anywhere, in a Slack thread.
- No diff review — a one-word change ("must" → "should") can silently flip behavior, and it goes out with whatever else is in that PR, reviewed by someone skimming a giant string literal.
- No rollback — "revert the prompt" means "find the old version in git history, if it's even in a diffable location, and manually copy it back."

The fix is not a new invention — it's applying version control's oldest ideas (identity, immutable versions, diffs, changelogs, environment pinning) to an artifact that most teams don't yet think of as code.

### Get the prompt out of the string literal

The first move, and the one that unlocks everything else, is physical separation: the prompt template does not live inline in the function that calls the model.

```python
# Before: the prompt is welded to the code that uses it
def classify_ticket(ticket_text):
    system = "You are a support ticket classifier. Categorize the ticket " \
             "into one of: billing, technical, refund, other. Respond with " \
             "only the category name."
    return call_model(system, ticket_text)
```

```python
# After: the prompt is a named, loaded artifact
def classify_ticket(ticket_text):
    prompt = load_prompt("ticket_classifier", version="v4")
    return call_model(prompt.system, ticket_text)
```

This looks cosmetic but it isn't. Once the prompt is its own artifact, it can have things a string literal can't meaningfully have:

- **A name** independent of any one call site, so the same template can be reused and the same name can be traced across every place it's used.
- **A version** that increments on meaningful change, independent of the surrounding code's version.
- **A file (or row, or object) that a diff tool can show cleanly** — a template-only diff, not a diff buried inside 40 lines of unrelated Python.
- **A place for metadata** — model it was tuned for, expected variables, changelog, owner.

You don't need a bespoke system to get this. A prompt can be a `.txt`/`.md` file with a naming convention, a YAML/JSON file with fields, a row in a database table, or an entry managed by a dedicated prompt-management product. The mechanism matters far less than the property: **the prompt has an address that is not "wherever it happens to be typed in the code."**

### Template, don't concatenate

Once separated, the natural next step is templating: the prompt is a template with named slots, not a Python f-string assembled ad hoc at each call site.

```
# ticket_classifier.prompt (v4)
---
name: ticket_classifier
version: 4
model_target: claude-sonnet
variables: [ticket_text, category_list]
---
You are a support ticket classifier.

Categorize the ticket into exactly one of these categories: {{category_list}}.

Ticket:
<ticket>
{{ticket_text}}
</ticket>

Respond with only the category name, nothing else.
```

The variables are declared, not implicit. Anyone reading the template file can see exactly what it needs without reading the calling code. This matters for review: a reviewer looking at a prompt diff can now tell whether a change touches the instruction text, the delimiter structure, or the variable contract — three different kinds of risk (rung 2 covered why delimiters and structure matter; here the point is that changes to them are now visible and reviewable as such).

### Name, version, changelog: the three fields that make a prompt manageable

Three pieces of metadata turn a template into a manageable artifact:

**Name.** A stable identifier independent of file location or version — `ticket_classifier`, not `prompt_v2_final_FINAL`. The name is what calling code references; the version is what changes underneath it.

**Version.** An explicit, monotonically increasing marker — `v1`, `v2`, `v3`, or semver if the team already thinks that way. The version is what makes "which prompt produced this output" an answerable question, and what makes rollback a pointer change instead of an archaeology project.

**Changelog.** A one-line-per-version record of *what changed and why* — not a vague "improved prompt" but "v4: added explicit refund-vs-return distinction after seeing refund tickets misclassified as 'other' in prod; tightened output to enum-only to stop trailing punctuation breaking the parser." This is the single highest-leverage piece of discipline in this lesson: six months from now, when the classifier misbehaves on a new edge case, the changelog is what tells you whether this is a known tradeoff from v4 resurfacing, or genuinely new territory.

> **Common misconception:** "The changelog is what git log already gives me." Git log tells you *that* a file changed and shows you the diff; it does not tell you *why*, in prompt-specific terms — which failure mode motivated the wording change, what alternative wording was rejected and why, what eval score moved. A generic commit message ("update prompt") thrown at a 40-line prompt diff is functionally no changelog at all. The changelog needs to be prompt-aware, not just version-control-aware.

### Environments: which version runs where

Code has long since solved "which build runs in staging vs. production" — prompts need the same answer, and for the same reason: you want to validate a change somewhere before it's serving real users.

The pattern is a pinning/config layer that maps environment → prompt version, separate from the template store itself:

```mermaid
flowchart TD
    A[Template store<br/>ticket_classifier: v1, v2, v3, v4] --> B{Environment config}
    B -->|dev| C["ticket_classifier@v5-draft"]
    B -->|staging| D["ticket_classifier@v4"]
    B -->|production| E["ticket_classifier@v3"]
    C --> F[Iterate + eval freely]
    D --> G[Soak before promotion]
    E --> H[Serving real users]
```

**Environments can run different prompt versions without a code deploy — promotion is a config change, not a redeploy.**

This buys you the same thing environment staging buys for code: a new prompt version can be exercised against real traffic patterns in staging, or A/B tested in production behind a flag (rung 8), before it becomes *the* version everyone gets. And critically, when v5 turns out to regress something v4 didn't, "roll back" is repointing the production config at v3 — not reverting a service deploy that also touched unrelated code.

### Rollback is the point, not a nice-to-have

It's worth being explicit about why this whole apparatus exists: **prompt behavior changes are hard to predict and easy to get subtly wrong**, more so than most code changes, because the "logic" is natural language interpreted by a model whose behavior on the exact input distribution you'll see in production is not fully knowable in advance. That's not a reason to avoid changing prompts — it's a reason to make changing them cheap to undo.

A rollback-ready setup means: when a prompt change causes a regression, the fix is "point the environment config back at the last known-good version," available to anyone with deploy access, taking effect immediately, with no risk of reintroducing an unrelated code bug that shipped in the same commit. That property — *cheap, safe, fast reversal* — is the entire payoff of versioning prompts in the first place. Everything else (naming, changelogs, diffable templates) exists in service of making rollback possible and making the *next* forward change reviewable.

### What review looks like for a prompt diff

Once a prompt is a standalone artifact, it can go through a pull request like code — but reviewing it well requires different eyes than reviewing code, because the "bug" categories are different:

- **Ambiguity introduced by a wording change.** Does the new sentence admit two readings? (Rung 1: the model conditions on the literal text, not the intended meaning.)
- **Structural drift.** Did a delimiter get removed or a section reordered in a way that breaks the role/task/context/format skeleton (rung 2)?
- **Silent contract changes.** Did the output format change in a way that will break a downstream parser expecting the old schema (rung 5), without a corresponding code change on the same PR?
- **Unstated model-target dependency.** Was this tuned and tested against one model, in a codebase that might later swap models (Master-tier lesson) without re-validating the prompt?
- **Missing eval evidence.** Rung 8 covers this in depth, but the review gate here is simple: a prompt change without a golden-set run attached is a code change without a test run attached. Treat it the same way.

A useful house rule: nobody merges a prompt template change without (a) a changelog line stating the behavioral intent, and (b) evidence — even lightweight — that the new version doesn't regress on cases the old version handled. That second point is where this lesson hands off directly to the next.

## The workflow (copy this)

1. **Extract.** Find every prompt string embedded in application code. Pull each into its own file/record with a name.
2. **Template.** Convert inline concatenation/f-strings into a template with explicitly declared variables.
3. **Version.** Give the first extracted copy `v1`. From now on, every meaningful change increments the version — never edit a version in place once it has shipped anywhere.
4. **Changelog.** For every version bump, write one line: what changed, why, what evidence (eval score, observed failure) motivated it.
5. **Reference by name + version from code**, never by inline content. Calling code asks for `ticket_classifier@production`, not a hardcoded string.
6. **Pin per environment.** Maintain an environment → version mapping (config file, database table, or feature-flag system) separate from the template store.
7. **Review like code.** Prompt version bumps go through the same PR/review gate as code, with a reviewer checking ambiguity, structural drift, and output-contract changes specifically.
8. **Gate on eval before promotion.** Don't promote a new version to staging/production without running it against a golden set (rung 8) — even a small one beats none.
9. **Promote by repointing config**, not by redeploying code. Staging → production promotion is "change what version the `production` key points to."
10. **Keep rollback one step away at all times.** Never delete or overwrite an old version while a newer one is unproven — old versions are your rollback targets, not clutter.

## Produce the artifact

Take one prompt currently embedded as a string literal in a real (or realistic) project and turn it into a versioned artifact. Concretely, produce:

1. A **template file** with a name, an explicit variable list, and a `version: 1` marker (front matter or equivalent).
2. A **changelog** with one real entry: `v1: initial extraction from <file:line>, no behavior change.`
3. An **environment map** (even a two-line YAML/JSON: `{dev: v1, staging: v1, production: v1}`) that the calling code reads instead of hardcoding a version.
4. A **second version, `v2`**, where you deliberately change one thing (tighten the output format, fix an ambiguous instruction, add a missing edge case) — with its own changelog line naming the specific behavior change and why.
5. A one-paragraph **rollback drill**: write out, as if it really happened, what you'd change to revert production from `v2` back to `v1` after a regression — and confirm it touches only the environment map, not the template store or the application code.

If you don't have a live project handy, do this against a toy example: a one-sentence email-tone classifier, a short summarizer, or a text-to-category prompt. The exercise is about the *scaffolding*, not the sophistication of the prompt itself.

## Pitfalls

- **Versioning the wrapper code but not the prompt text.** Bumping your Python package version while the prompt string inside it silently changes gives you no way to answer "what prompt produced this output" — the prompt needs its own version, decoupled from the code's.
- **"v2_final_actually_final" naming.** Ad hoc suffixes instead of a real version field make programmatic pinning and rollback impossible — you can't write `environment: production -> v2_final_actually_final` into a config and trust it forever.
- **Changelog entries that just say "improved prompt."** Six months later this tells you nothing. Write what changed and why, every time, or the changelog is decoration.
- **Editing a shipped version in place.** If `v3` is live in production and you "just fix a typo" directly in the `v3` file, you've broken the immutability that makes rollback and reproducibility work. Typo fix is `v4`.
- **No environment pinning — one global "the prompt."** Without an environment map, you can't validate a change anywhere before every user sees it, and "rollback" means finding the old text and manually restoring it under time pressure.
- **Treating prompt changes as too lightweight to review.** A one-word change can flip model behavior (rung 1); the cost of a real review is small next to the cost of an unreviewed regression reaching production.
- **Forking a prompt per caller instead of parameterizing it.** If three call sites need slightly different behavior, resist copy-pasting the template three times with tiny edits — each copy now drifts independently and none of them get the same review/changelog discipline. Use variables or a shared base template with call-site parameters instead.
- **Coupling the prompt version to the model version without saying so.** A prompt tuned against one model can behave differently on another (Master-tier lesson). If a prompt's behavior depends on a specific model, say so in its metadata — don't let that dependency be implicit and get silently violated on the next model swap.

## Terms used

- **Prompt template** — a prompt with explicit, named variable slots, stored separately from the code that fills them in, as opposed to a string assembled ad hoc at the call site.
- **Prompt versioning** — assigning an explicit, immutable, monotonically increasing identifier to each meaningfully different revision of a prompt, so any specific revision can be referenced, diffed, and restored.
- **Changelog (prompt-specific)** — a per-version record of what behavior changed and why, distinct from a generic commit message, aimed at answering "why does this version behave differently from the last one."
- **Environment pinning** — mapping each deployment environment (dev/staging/production) to a specific prompt version, independent of the application code's deploy state, so promotion and rollback are config changes.
- **Golden set** — a fixed, curated set of example inputs (with expected properties or outputs) used to evaluate whether a prompt version regresses known-good behavior before it's promoted; covered in depth in the next lesson and in llm-app-evaluation.
- **Rollback** — reverting to a previously known-good prompt version, ideally as a single environment-config change rather than a code deploy or manual text restoration.
- **Prompt drift** — unintended, often gradual divergence in a prompt's effective behavior, whether from uncontrolled in-place edits, model updates, or accumulating small changes without review.

## Going deeper

Vendor prompting guides (Anthropic's and others') consistently push toward treating prompts as iterative, testable artifacts rather than one-shot writing exercises — the versioning/changelog/rollback discipline in this lesson is the natural extension of that guidance into a team and production setting. The specific tooling choice (flat files in git, a database-backed prompt-management service, a dedicated prompt-ops product) is an implementation detail; what's invariant across vendors and tools is the set of properties this lesson asked for — named, versioned, diffable, changelogged, environment-pinned, rollback-ready. Evaluate any specific product or framework you're considering against that checklist rather than against feature lists.

The natural next step is rung 8, **Testing, Regression, and A/B Evaluating Prompts** — this lesson built the shelf a prompt version sits on; that lesson builds the gate that decides whether a new version is allowed to sit there.

## Check yourself

1. Why is "the prompt lives in a string literal inside the calling function" a problem even if the prompt itself is well-written?
2. What's the difference between a generic git commit message on a prompt change and a proper prompt changelog entry — and why does that difference matter six months later?
3. Why does environment pinning need to be a layer *separate* from the prompt template store, rather than, say, a `production_version` field baked into the template file itself?
4. A teammate says "I fixed a typo directly in the `v3` prompt file that's live in production, no need to bump the version, it's just a typo." What's wrong with that reasoning?
5. What specifically makes rollback of a *prompt* change cheaper than rollback of a typical *code* change, when the system is set up the way this lesson describes — and what breaks that cheapness if the setup is skipped?

<details><summary>Answers</summary>

1. Because "well-written" isn't the property at risk — traceability and reversibility are. Even a perfect prompt embedded in code can't be named, versioned independently of the surrounding code, diffed cleanly in review, or rolled back without a full code deploy. The problem is structural, not about the wording quality.
2. A generic message ("update prompt") records that something changed; a prompt changelog entry records *what behavior changed and why* — which failure motivated it, what evidence (eval score, observed bug) supports it. Months later, when a related issue resurfaces, the changelog tells you whether it's the known tradeoff from that change resurfacing or new territory — the generic message tells you nothing.
3. Because different environments need to point at different versions *simultaneously* (staging testing v5 while production still serves v4), and promotion needs to be a single config change, not an edit to the template's own metadata (which would mean editing the artifact itself just to change what's "live," conflating the template's identity with its deployment state).
4. Editing a shipped, referenced version in place breaks immutability: any output logged as "produced by v3" is now attributed to text that no longer matches what's in the store, and rollback to "v3" would restore the typo-fixed text, not what was actually live at the time. Even a typo fix should be its own version bump with its own changelog line.
5. Because rollback becomes a single environment-config pointer change — no rebuild, no redeploy, no risk of also reverting unrelated code shipped in the same commit. If templates aren't separated/versioned/pinned per environment, "rollback" degenerates into manually finding old prompt text (in git history, chat logs, or memory) and hand-restoring it, often under production-incident time pressure.

</details>

## TL;DR

- A prompt is functionally code: it has behavior, it changes, and unmanaged changes cause regressions — treat it with the same discipline.
- Get prompts out of string literals into named, standalone templates with explicitly declared variables.
- Every prompt needs three things to be manageable: a stable **name**, an incrementing **version**, and a **changelog** explaining what changed and why (not a generic commit message).
- **Environment pinning** (dev/staging/production → specific version) is a layer separate from the template store — it's what makes promotion and rollback config changes, not deploys.
- Never edit a shipped version in place — bump the version, even for "just a typo."
- Review prompt diffs like code diffs, watching specifically for ambiguity, structural drift, and silent output-contract changes.
- Gate promotion on evaluation evidence (golden-set runs) — the next lesson builds this gate in full.
- The entire payoff is **cheap, fast, safe rollback** — everything else in this lesson exists to make that possible.
