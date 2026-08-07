---
tags: [ai-generated-code, code-review, software-quality, security, staff-engineering, tools]
---

# Hardening AI-Generated Code: Tools

> The instrument panel for a craft where the thing you're inspecting is optimized to pass inspection. These are the tools that convert "it looks right" into "I have confirmed it" — and the staff move is having them wired in *before* the fluent, plausible diff lands, not scrambling for them after it breaks.

The whole discipline (see [the concepts ladder](./concepts.md)) rests on one uncomfortable fact: generated code is optimized to *look* right, not to *be* right, and your trust heuristics were trained on a world where those two things correlated. Tools are how you break the correlation — how you get a signal that doesn't come from the same fluent source that produced the code. Every good tool here answers a question your eyes can't answer reliably on a 300-line diff at 5pm. Reach for the tool precisely where the plausibility trap is strongest.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| The diff / PR review surface | "Can I explain every line of what I'm about to own?" | Every accept, every merge — the non-negotiable reading gate |
| Strict type checker + compiler | "Do the APIs it called actually exist with these shapes?" | First pass on any generated change; turns a class of hallucinations into build errors |
| Static analysis / linters (SAST) | "Did it reproduce a known insecure or forbidden pattern?" | Any change touching input, queries, auth, crypto, shell, templates |
| Dependency / supply-chain scanner (SCA) | "Is this package real, maintained, safe, and correctly versioned?" | The instant a generated change adds or bumps a dependency |
| Secret scanner | "Did it inline a credential the model 'helpfully' left in?" | Pre-commit and in CI, on every generated diff, always |
| Test runner + coverage + mutation testing | "Would these tests fail if the code were wrong?" | After generation, and *especially* on the suite the model wrote for itself |
| Authoritative docs / type signatures | "Is this API the model used the real one, or a plausible fiction?" | Every unfamiliar method, argument, config key, or return field |
| The model itself (as a distrusted instrument) | "What does this code claim to do?" — a lead to verify, never a verdict | To generate a reading hypothesis or adversarial test ideas — then confirm independently |

## Core tools, deeply

### The diff / PR review surface — the reading gate

**What it is.** The plain unified diff, viewed as the thing you must comprehend before you own it. Not a formality — the primary instrument of rungs 2 and 3.

**How a staff engineer actually uses it.** Not by skimming for the shape of a solution. You read *against a one-sentence statement of intent you wrote first*, and you read for the two questions that matter: does it do what I asked (including the edge cases the ask implied), and does it do *only* that? The tutorial usage is "look at the changed lines." The staff usage is to physically shrink the diff until line-by-line reading is feasible — you refuse the 300-line generation and demand it in three reviewable pieces, because volume is the enemy of comprehension and the model makes volume free. You also read the diff for what *isn't* there: the error case silently dropped, the fifth branch omitted, the validation the prompt never asked for and the model never added.

**One power move.** Force provenance into the review surface itself: a PR template field that discloses which parts are AI-generated and what context the model was given. A reviewer who knows a block is generated reads it with the right defect signature in mind (hallucinated APIs, boundary inversions, convenient-but-unsafe defaults) instead of the wrong one (typos, style).

**Blind spot.** The diff shows you what changed, never what the change *means for the system*. It cannot tell you the generated utility duplicates one you already have, that the call reaches through a layer, or that a fourth error-handling style just entered the codebase. Fit-to-system (rung 7) is invisible in a diff viewed in isolation.

### Strict type checker + compiler

**What it is.** The type system and compiler run in their strictest mode, treated as a hallucination filter rather than a syntax check.

**How a staff engineer actually uses it.** You crank strictness *up* specifically because generated code exploits looseness. A model will confidently call `user.getEmailAddress()` when the method is `user.email`, pass an argument that doesn't exist, or return a field the type never had. Under a strict checker, a large fraction of fabricated APIs become red squiggles before you've even read the logic. The staff move is to make strictness a repo-level default (no implicit any, no loose nulls) so that the *next* generation is checked the same way without anyone remembering to.

**One power move.** In dynamically typed languages where the compiler won't save you, add type stubs or a runtime type/schema check at the boundary of generated modules — you manufacture the compile-time signal the language denied you, and hallucinated shapes fail loudly at the edge instead of silently three calls deep.

**Blind spot.** Type-correct is not behavior-correct. The compiler happily accepts a function that inverts a boundary condition, swallows an error, or solves a subtly different problem than you posed. It certifies the plumbing, never the intent.

### Static analysis / linters (SAST)

**What it is.** Pattern scanners that flag the insecure and forbidden constructs from rung 5 — string-concatenated queries, disabled TLS verification, `eval` on input, weak crypto, permissive CORS, path traversal.

**How a staff engineer actually uses it.** As the encoded form of your own security lens, running at machine scale so it never depends on a tired human noticing an injection in a large diff. Generated code is *biased toward insecurity* — it reproduces the statistical average of a training corpus full of tutorial-grade and outdated code — so SAST earns its keep more here than almost anywhere. You tune the ruleset to the insecure-pattern families the model over-produces, and you make the security-sensitive rules blocking rather than advisory.

**One power move.** Calibrate ruthlessly for signal-to-noise, then make it a hard gate. A SAST config so noisy that engineers reflexively override it is *worse than nothing* — it launders risk under a veneer of process. The power move is deleting the noisy rules so the real findings get respected.

**Blind spot.** Pattern scanners catch known shapes, not novel logic flaws or missing authorization. The authz check the model omitted because it only thought about the happy path leaves no pattern to match — SAST sees nothing where a whole check should exist. Absence is invisible to it.

### Dependency / supply-chain scanner (SCA)

**What it is.** Tooling that inspects what your dependency changes actually pull in — vulnerability databases, your package manager's audit capability, license and provenance checks.

**How a staff engineer actually uses it.** As the gate on rung 4's entire threat surface. The rule is absolute: no dependency the model suggested touches the lockfile until it's confirmed real, intended, actively maintained, correctly versioned, and license-compatible. The scanner automates the parts a machine can check — known CVEs, abandoned packages, license class — while you personally confirm provenance for anything unfamiliar. This is where "slopsquatting" bites: attackers pre-register malicious packages under names models are known to hallucinate, so a blind install pulls hostile code straight into the build.

**One power move.** Diff the *lockfile*, not just the manifest, in review — and gate on it in CI. The dangerous dependency is often a transitive one the model dragged in indirectly, or a version silently resolved differently in prod than on your laptop. The lockfile is where that truth lives.

**Blind spot.** A scanner confirms a package is real, known, and un-flagged; it cannot tell you the package is *unnecessary* — that your codebase already solves this and the model added a heavyweight dependency for a trivial problem. "Real and safe" is not "should exist."

### Secret scanner

**What it is.** A scanner that blocks inlined credentials, keys, and tokens — run pre-commit and again in CI.

**How a staff engineer actually uses it.** As a reflex, not a decision. Models leave hardcoded secrets constantly because their training corpus is full of demo code where the key was inlined "just to make the example run." You never rely on catching these by eye in a large generated diff; you make the machine block the commit. The staff framing is that a secret in history is a secret leaked — so the gate lives at pre-commit, before it's ever pushed, with CI as the backstop.

**One power move.** Pair the scanner with a rotation runbook wired to fire the moment it trips, because by the time you're reviewing, the assumption must be that the secret is already compromised and needs rotating, not just removing.

**Blind spot.** It matches secret-shaped strings. It won't catch a credential the model fetched into a variable from an odd place, sensitive PII the code logs, or an over-broad permission grant — data leaks that aren't literal keys slip straight past it.

### Test runner + coverage + mutation testing

**What it is.** Your test suite, plus coverage to see what's exercised, plus mutation testing to see whether the tests would actually *catch a bug*.

**How a staff engineer actually uses it.** With rung 6's two-sided suspicion. You test generated code *more* adversarially than hand-written code, because you never built the mental model that comes from writing it — and you treat the tests the model wrote as *suspect in a specific way*: a green, comprehensive-looking suite frequently asserts non-null instead of correct, back-fills expected values from the code's own (buggy) output, or mocks away the very behavior under test. Coverage tells you a line ran; it does not tell you an assertion constrained it. That's why mutation testing matters here more than in most domains — it deliberately breaks the code and checks whether a test turns red. A tautological suite survives mutation, and now you can *see* it survive.

**One power move.** Write the critical tests yourself, or at minimum derive the expected values yourself — computed by hand, not copied from the model's output — so the test genuinely constrains the code instead of echoing it. A test whose expected value came from the same source as the code proves only that they agree, which they will even when both are wrong.

**Blind spot.** Green tests are evidence the code does what the tests check — never evidence the tests check the right things. The suite is silent on the entire class of behavior nobody wrote a test for, which is exactly where the model's omissions live.

### Authoritative docs / type signatures

**What it is.** The library's real documentation, the actual type signatures, the source — the ground truth against which you check the model's confident API usage.

**How a staff engineer actually uses it.** As the mandatory second source for anything unfamiliar. The model's use of an API is a *claim*, not a citation; its explanation of that API is also generated and also unreliable. So you verify the method, the argument order, the config key, the return field against the real docs — never against the fluency of the call site. Because the model's training data has a cutoff, you specifically watch for APIs that were real once and have since been deprecated or removed: they read as perfectly current and fail at runtime. For fast-moving libraries, pulling *current* docs (rather than trusting recall) is the difference between shipping and a 2am rollback.

**One power move.** When a library is unfamiliar or recently changed, fetch its current documentation into the review deliberately instead of trusting anyone's memory — yours or the model's. The staff instinct is that "I think that's the API" is not verification.

**Blind spot.** Docs confirm an API exists and behaves as documented; they don't confirm it's the *right* API for your system, the one your team standardized on, or that a simpler in-house helper already does the job.

### The model itself — as a distrusted instrument

**What it is.** The assistant, used as a lead-generator: "explain this code," "what inputs might break this," "what could an attacker send here."

**How a staff engineer actually uses it.** To *manufacture hypotheses cheaply*, never to render verdicts. Ask it to explain a gnarly block and you get a fast reading to check against — but you check it, because the explanation is as generated as the code. Ask it for adversarial test inputs and you get a useful starting list you then extend with the cases it (statistically) wouldn't weight. The staff framing is that the model is an *untrusted participant in your workflow*: if any of its context came from attacker-influenceable data — a file it read, a page it fetched, an issue it summarized — its output can be adversarially *shaped*, not merely accidentally flawed.

**One power move.** Use the model against itself: have it argue why its own code is wrong or insecure. It's often better at critique-on-demand than at getting it right the first time, and the critique gives you concrete places to verify — as long as you treat the critique, too, as a lead rather than a finding.

**Blind spot.** It cannot be your verification, because it shares the failure source with the thing being verified. Any signal that comes from the same next-token predictor that wrote the code is not independent — and independence is the entire point of a tool here.

## Choosing under pressure

**A large generated PR just landed and the deadline is today.** First move is *not* a tool — it's shrinking the surface: refuse to review 300 unread lines and split them. Then, in order: strict type check / compile (cheapest hallucination filter), SAST + secret scan (machine catches the security families while you read), then your line-by-line reading against intent. Coverage/mutation last, on whatever logic is nontrivial. Reading is the gate the others feed; you never skip it under deadline, you make it *feasible* by cutting scope.

**The change adds a new dependency.** SCA and the lockfile diff come first, before you even read the logic — because a hallucinated or malicious package is a worse outcome than a logic bug, and it's the one class where the damage is done the moment you install. Confirm real / maintained / versioned / license-clean / not-already-solved-in-house *before* the logic review, not after.

**The change touches auth, payments, or a trust boundary.** Threat-model the *generation itself* first: trace untrusted input across every boundary crossing by hand, run SAST tuned for injection and authz gaps, and assess blast radius explicitly (if this is wrong, who's exposed, is it exploitable, is it reversible). This is the change that earns your most intense adversarial pass — spend the rigor where the risk lives, and check specifically whether any of the model's context was attacker-influenceable.

**The generated tests are all green on tricky logic.** Distrust the green immediately. Run mutation testing — if the suite survives mutations, it's tautological. Read each test asking "would this fail if the code were wrong in the way I'm worried about?", and re-derive the critical expected values yourself. A suite that passed on the first try for hard logic has never demonstrated it *can* fail, which means it has demonstrated nothing.

## Setup that pays rent

The staff move is that the incident is not the time to add the logging — and the plausibility trap is not the time to go looking for a scanner. You wire the instrument panel in *before* the fluent diff arrives, so that hardening is the default path rather than a heroic act (rung 9). Configure now, thank yourself later:

- **Strict types and compilation as repo defaults**, so every generation is hallucination-checked without anyone remembering to ask.
- **SAST + secret scanning in CI and pre-commit**, ruleset tuned to the model's over-produced insecure families and calibrated for low noise so nobody overrides it.
- **Dependency/supply-chain scanning gated on the lockfile**, blocking known-vulnerable, abandoned, or license-incompatible packages before merge.
- **Coverage and mutation-testing thresholds** on the paths that matter, so tautological suites get exposed by the machine instead of surviving to production.
- **A PR template that captures provenance** — what's generated, what context the model had — so reviewers read with the right defect signature and heavier review can be triggered where blast radius is high.
- **Committed context and conventions files** (rung 8) — the "how we write a handler here" example, the forbidden-dependency list, the invariants — so the *next* generation fits better and needs less hardening at the source.

Everything above is downstream of one idea from rung 1: the human who accepts the code is its author, fully and without discount. Tools don't transfer that ownership to a machine — they're how you *discharge* it at the speed and scale the machine now writes.

## See also
- [Debugging at staff level](./debug.md) — when hardened-looking generated code fails anyway
- [The concepts ladder](./concepts.md) — the ten-rung route these tools serve
- [Code review](../code-review/_index.md) — the review discipline these instruments plug into
- [Supply-chain security](../supply-chain-security/_index.md) — the dependency-surface threat in depth
- [Security testing](../security-testing/_index.md) — adversarial testing beyond this domain
