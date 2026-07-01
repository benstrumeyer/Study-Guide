# The Hardening Review as a Repeatable Pipeline

> Turn ad-hoc vigilance into ordered review gates every AI draft must pass — automated where mechanical, human where it's judgment.

**Tier:** Expert · **Lesson handle:** A hardening checklist PR template marking each gate as CI-automated or human-judgment, with a documented reject/iterate loop and a human-approval gate for participant-facing or destructive actions.

---

## Intuition

Think about how a commercial kitchen handles food safety. The head chef doesn't just "keep an eye on things." There are stations — receiving, prep, cook, plate — and at each station there are specific checks written on laminated cards. A line cook doesn't plate food that hasn't passed the cook station. Nobody improvises the health protocol; the protocol is the discipline that lets improvisation happen safely everywhere else. When an inspector finds a violation, it doesn't just get fixed once — the card gets updated so the station never misses it again.

Now picture how most teams handle AI-generated code. The developer reviews it, merges it when it looks right, and relies on accumulated professional judgment to catch the dangerous parts. That works when the reviewer is caffeinated, not under a deadline, and has reviewed similar code before. It fails silently when any of those conditions slip. And with AI-generated code, the failure modes are not random — they cluster into predictable categories (the rungs you've climbed through this guide): phantom packages, over-permissioned service accounts, raw user input threaded straight into a query, hardcoded tokens, swallowed errors, missing retry guards. These are the laminated-card violations. They repeat across projects, across tools, across developers.

**The senior engineer's job at rung 9 is not to review harder. It's to build the kitchen.** A repeatable hardening pipeline replaces "I reviewed it carefully" with "it passed eight ordered gates, four of which a machine checked before a human touched it." When something slips through, you don't just fix the instance — you tighten the gate so the class of problem can't recur. That's what makes the pipeline compounding: every incident makes the next deployment safer.

---

## What's actually happening

When you receive an AI draft — a Lovable-generated webhook handler, a Base44 sync job, a Cursor-written participant-status update — you are receiving code that was optimized to satisfy the stated prompt. The model has no persistent awareness of your threat model, your access control rules, your PII obligations, or the brittleness of the five other integrations the new code will touch. It produced something that plausibly works for the happy path. Your job is to verify that it also behaves safely on the unhappy path, the adversarial path, and the path where a downstream vendor changes their API at 2 a.m.

The hardening pipeline imposes order on that verification. Gates run from cheapest and most mechanical to most expensive and most judgment-intensive, so you fail fast on the easy catches and reserve human attention for the subtle ones. Here is how the gates map to the rungs of this guide, and why the order matters.

**Gate 1 — Dependency and supply-chain scan.** Run before anything else because a compromised package poisons every subsequent gate. If the AI invented a package name or pulled in a dependency with a known CVE, you want that failure before you spend twenty minutes reviewing auth logic. `npm audit`, `pip-audit`, or `osv-scanner` are mechanical. A human then eyeballs the lockfile diff for names that look plausible but aren't well-known.

**Gate 2 — Auth and least-privilege review.** The AI's default is to use whatever credential it saw in context or whatever role makes the code work in a demo. A human reads every permission claim: what service account is this running as, what scopes are requested, what data can this token reach that the task never asked for. This is a judgment gate — a machine can lint for `*` wildcard scopes but can't evaluate whether `read:participants` is the right scope for a task that only needs `read:participant_status`.

**Gate 3 — Input validation at the boundary.** Every payload that crosses a seam — incoming webhook body, URL parameter, file upload, API response parsed as trusted data — must be validated against an explicit schema before it goes anywhere. CI can enforce that a schema file exists and that the code calls the validator. A human checks that the schema is tight (no `additionalProperties: true` left over from a scaffold) and that validation failure produces a proper rejection rather than a silent fallthrough.

**Gate 4 — Secret scan.** Mechanical and CI-mandatory. `truffleHog`, `gitleaks`, or your CI provider's native secret scanning catches hardcoded tokens, connection strings, and API keys before they land on a branch. This gate should be impossible to bypass — block the merge if it fails, no exceptions. The human role here is to verify that any legitimate secrets are being loaded from the right vault or environment source, not just that the string doesn't look like a secret pattern.

**Gate 5 — Error handling and logging review.** The AI produces try/catch blocks that frequently swallow exceptions or log a string instead of a structured object. A human reads every error path: does this throw or return a typed error? Does the log emit a correlation ID, the operation name, and the sanitized context needed to reconstruct what happened? For a participant-facing integration, does an upstream failure produce a response the participant sees, or does it produce a silent 200 that looks like success?

**Gate 6 — Tests on risk paths.** Not coverage for its own sake — tests that exercise the paths where failure is expensive: the payment webhook that fires twice, the deactivation that only half-completes, the survey submission that collides with a concurrent update. CI runs them. A human reviews whether the test actually asserts the right postcondition (not just "no exception thrown") and whether the risk paths are the ones the tests cover.

**Gate 7 — Idempotency check.** Every write that can be retried — webhook handler, scheduled sync, bulk status update — must be idempotent. A human reads the write operations and asks: if this fires twice with the same payload, what happens? Is there a deduplication key? Does an insert use `ON CONFLICT DO NOTHING` or does it silently create a duplicate participant record? This is judgment — a linter can flag missing upsert patterns but can't evaluate whether the business logic requires exactly-once semantics.

**Gate 8 — Security assumption re-examination.** The final human gate before the ship decision. Step back and read the code for what it *assumes* rather than what it *does*. Does it assume the caller is authenticated when the route is actually public? Does it assume the upstream webhook signature has already been verified when it hasn't? Does it assume the data it reads from a shared table was written by this service and is therefore trustworthy? These are the gaps between what the spec said and what the AI produced — the place where confident-but-wrong is most dangerous.

**Final gate — Human-approval gate and audit log for participant-facing or destructive actions.** Before anything ships that can mutate participant PII, trigger a payment, or delete records, a named human approves the deployment. That approval is recorded: who, when, what was deployed, what the hardening checklist showed. This is the PanelOps decline-before-execute principle expressed at the deployment level, not just the runtime level. The audit log is what you hand to an operations leader who asks "how do we know this was safe to ship?"

---

## The workflow (copy this)

```mermaid
flowchart TD
    A[AI Draft] --> G1[Gate 1: Deps / Supply-chain\nCI: npm audit · osv-scanner]
    G1 -->|fail| R[Reject / Iterate]
    G1 -->|pass| G2[Gate 2: Auth & Least Privilege\nHuman judgment]
    G2 -->|fail| R
    G2 -->|pass| G3[Gate 3: Input Validation\nCI: schema lint · human: schema tightness]
    G3 -->|fail| R
    G3 -->|pass| G4[Gate 4: Secret Scan\nCI: truffleHog · gitleaks]
    G4 -->|fail| R
    G4 -->|pass| G5[Gate 5: Error Handling & Logging\nHuman judgment]
    G5 -->|fail| R
    G5 -->|pass| G6[Gate 6: Tests on Risk Paths\nCI: test suite · human: assertion quality]
    G6 -->|fail| R
    G6 -->|pass| G7[Gate 7: Idempotency Check\nHuman judgment]
    G7 -->|fail| R
    G7 -->|pass| G8[Gate 8: Security-Assumption Re-exam\nHuman judgment]
    G8 -->|fail| R
    R --> A
    G8 -->|pass| H[Human-Approval Gate\nAudit log entry]
    H -->|approved| S[Ship]
    H -->|declined| R
```

*The hardening pipeline: CI handles the mechanical gates; humans own the judgment gates; every failure loops back to the draft, not forward to ship.*

The pipeline is not sequential in wall-clock time for small changes — gates 1, 4, and the CI portions of 3 and 6 run in parallel on push. What is sequential is the *decision*: you do not advance to the next gate on a failed previous gate. A draft that fails the dependency scan does not get an auth review until the dependency issue is resolved, because fixing the dependency might change the code.

**The reject/iterate loop is the whole point.** "Reject" is not a negative judgment about the AI's output. It is the instruction to return to the draft with a specific finding: "the webhook handler doesn't validate the HMAC signature before processing — fix that and resubmit." The AI can often fix mechanical findings in one pass. Judgment findings require a human to specify what the correct behavior should be, because the AI doesn't know your access control model.

**Reviewing code you didn't write.** When you receive an AI draft, read it twice with different questions. First pass: what is this code trying to do? Build a mental model of the intent. Second pass: does the implementation actually match that intent, and does the intent match what was asked? The gap between asked and produced is where the dangerous surprises live — the extra field being written to a table, the query that returns more rows than the spec required, the scope that grants write access when the task only needed read. Scope creep in AI-generated code is rarely malicious; it's the model generalizing from training data where the common pattern happens to be more permissive.

---

## Produce the artifact

Write a hardening checklist as a PR description template. It should live at `.github/PULL_REQUEST_TEMPLATE/hardening.md` (or equivalent for your platform). It must:

1. List all eight gates in order.
2. Mark each gate as `[CI]` (automated, blocks merge) or `[Human]` (reviewer must check the box before approval).
3. For each gate, include one line describing what "pass" looks like — not a vague "reviewed" but a specific outcome: "no new packages without a matching lockfile entry and a pinned version" or "every write operation has a deduplication key verified against the spec."
4. Include a final section for participant-facing or destructive deployments: a named-approver checkbox and a prompt to paste the audit log entry reference.
5. Include a field: "Findings sent back to draft:" — a bulleted list of what was rejected and what the AI was told to fix, so the review history is preserved in the PR.

The template is reusable. Every AI-generated PR in the codebase uses it. Over time the "findings sent back to draft" field becomes a corpus of failure patterns — which gates catch the most findings, which types of prompts produce which failure modes — and you use that data to improve your prompting templates and your CI gate coverage.

---

## Pitfalls

**Turning the checklist into a formality.** The fastest way to destroy a gate system is to let engineers check boxes without doing the work. This happens when the checklist is long enough to be respected but vague enough to be meaningless. Fight this by making each gate's pass criterion specific and verifiable. "Reviewed auth" is a vibe. "Confirmed service account uses `panel_read_only` role, not `panel_admin`, and verified this is correct per the integration spec" is a gate.

**Automating the wrong things.** Secret scanning and dependency auditing should be automated because they are mechanical and consistent. Auth review and security-assumption re-examination should not be automated, because the thing you're checking is whether the code's assumptions match your specific system's threat model — and no linter knows your threat model. Misallocating human attention (spending it on formatting, spending it on things a machine could check) is a gate failure even when every box is ticked.

**Treating the pipeline as a one-time pass.** A change that passes the pipeline and ships is not permanently safe. If the scope of the integration changes — new data fields, new upstream service, new participant cohort — the relevant gates should re-run for the changed surface. The pipeline is per-change, not per-service.

**Skipping the reject/iterate record.** When a finding sends a draft back, the natural instinct is to fix it and move on. Resist that. Record what was found and what instruction was given. This record is: (a) your audit trail showing the review happened, (b) your training data for improving prompts, and (c) your defense when someone asks "how did this ship if there was a concern." No record = the concern might as well not have been raised.

**Conflating "the AI fixed it" with "it's fixed."** When a mechanical finding goes back to the AI and the AI produces a corrected draft, that corrected draft re-enters the pipeline at gate 1 — it does not skip to where it left off. A fix for a secret scan finding can introduce a new dependency. A fix for a missing validator can accidentally widen the auth scope. Small fixes get a lighter pass, but they do not skip gates.

---

## Terms used

**Gate** — A defined checkpoint in the hardening pipeline. A gate has a specific check, a specific pass criterion, and a defined owner (CI or human). A failing gate stops forward progress.

**Reject/iterate loop** — The path a draft takes when it fails a gate: a specific finding is documented, the draft is returned with an instruction, and the revised draft re-enters the pipeline. Not a punishment — the mechanism by which the pipeline improves the output.

**CI-automated gate** — A gate whose check is implemented as a machine step in the continuous integration pipeline (secret scan, dependency audit, schema lint, test suite). It blocks merge without human intervention when it fails.

**Human-judgment gate** — A gate whose check requires a reviewer to apply contextual knowledge that a machine cannot have: your access control model, your threat model, your business rules about which operations are destructive.

**Human-approval gate** — A final, named-approver checkpoint before participant-facing or destructive deployments ship. Distinct from the review gates — this is a deploy-time decision, not a code-review decision. Its outcome is recorded in an audit log.

**Audit log** — An append-only record of who approved what, when, and on what basis. For participant-facing integrations handling PII, the audit log is a compliance artifact, not just an operational convenience.

**Scope creep (in AI-generated code)** — The AI producing behavior beyond what the prompt asked for — an extra mutation, a widened query, an over-permissioned scope — usually because the training-data pattern for similar tasks was more permissive. A human gate must hunt for the gap between asked and produced.

**Idempotency key** — A value embedded in a write operation that allows the receiving system to detect and discard a duplicate. Required on any write that can be retried: webhook handlers, scheduled syncs, payment triggers.

**Supply-chain attack** — A compromise that enters through a dependency rather than through the application code directly. The AI inventing a plausible-sounding package name creates an opening for dependency confusion attacks.

**Decline-before-execute** — The principle (embodied in PanelOps) that participant-facing or destructive actions require explicit human approval before execution, not just after logging. The human-approval gate is decline-before-execute at the deployment level.

---

## Going deeper

The eight gates in this lesson map directly to the eight preceding rungs of this guide. If a gate is catching a high volume of findings, the solution is rarely to tighten the gate — it's to go back to the prompting template that produces drafts feeding that gate and add a constraint. If the auth gate catches missing least-privilege on every webhook handler draft, add "use the `panel_read_only` service account, not the admin credential" to the webhook prompt template. The pipeline's findings are signal about where your prompts are under-specifying.

For the operations leader who owns the SaaS estate: the hardening pipeline is how you get a verifiable answer to "how do we know this AI-generated integration is safe to run against participant PII?" The answer is not "we trust the developer's judgment" — it is "every change passed eight ordered gates, four of which were machine-checked and four of which required a named reviewer, and participant-facing deployments required a named approver whose decision is in the audit log." That answer survives a compliance review. The vibe answer does not.

The pipeline also changes the economics of catching problems. A finding caught at gate 1 (dependency scan, CI, seconds after push) costs almost nothing to fix. A finding caught at gate 8 (security-assumption re-examination, human, after tests are written and the feature is almost shipped) costs a full rework. A finding caught in production after it has touched participant PII costs a breach notification, a compliance event, and the trust of every researcher who depends on the GEG panel data being clean. Front-loading the mechanical gates is not bureaucracy — it is arithmetic.

Finally: the pipeline is itself a codebase artifact. The PR template, the CI configuration, the gate definitions — these live in version control, they get reviewed when they change, and they get updated when a new failure mode teaches you there is a missing gate. The pipeline compounds. Every incident that exposes a gap and closes it makes the next deployment safer than the last. That is the senior engineer's actual leverage: not reviewing every line faster, but building a system where the reviewable surface gets smaller and the automated surface gets larger over time, without ever trading away the human judgment that protects real people's data.
