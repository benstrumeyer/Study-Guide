# Hardening AI-Generated Code as a Staff-Level Developer — Owning What the Machine Writes — Dictionary

Every term used across the ten lessons, defined in plain English — a single reference to bookmark when a word from the ladder stops you cold.

---

- **Acceptance (the moment of)**: The instant you take a suggestion into your codebase — pressing Tab, pasting a block, or merging a PR. It is the point at which authorship and accountability transfer to you completely; the entire ladder is organized around treating this moment with the seriousness it deserves rather than as a frictionless reflex.

- **Adversarial testing**: Writing tests specifically designed to *break* code rather than to confirm it works — probing empty, null, boundary, concurrent, malformed, and hostile inputs, and injecting dependency failures. Applied to generated code more aggressively than to hand-written code, because the author never built the mental model that comes from writing it.

- **Authorization check**: The code that verifies a caller is *permitted* to perform an action, as distinct from authentication (verifying who they are). One of the most common things a model silently omits, because it reasons about the happy path where the caller is assumed to be allowed.

- **Blast radius**: The scope of damage if a change is wrong — how many users, records, or services are exposed, and whether the failure is exploitable or merely fragile. Used to *target* review effort: an auth or payment path earns intense scrutiny; a copy tweak earns almost none.

- **Comprehension gate**: The rule that you do not accept a line of generated code unless you can say what it does, why it is there, and what happens on unusual input. The non-negotiable floor of the personal-craft rungs; every technique above it assumes the code was actually read.

- **Context (as engineering input)**: The material you supply to the model alongside the prompt — neighboring code, the interface to implement, conventions files, canonical examples — so its output imitates your system's patterns rather than the statistical average of its training data. Treated as a designed, versioned artifact, not throwaway chat.

- **Context file**: A durable, committed file in the repository whose purpose is to steer generation — a conventions doc, architecture notes, a "how we write a handler here" example, or always-load rules for the assistant. Turns context engineering into a reviewed, team-shared asset.

- **Context window**: The bounded span of text (code, instructions, docs) a model can consider at once. A coding assistant sees only what fits here — the file and whatever you fed it — not your whole system, which is the root cause of local-optimum output.

- **Coverage (test coverage)**: A measure of which lines or branches the test suite executes. High coverage from a generated suite is *not* evidence of correctness — the tests can execute the code while asserting the wrong thing. Coverage and mutation testing are used as automated gates to expose hollow suites.

- **Defect signature**: The characteristic *shape* of the mistakes a model makes — fabricated arguments, inverted boundary conditions inside otherwise-perfect structure, silently omitted cases, plausible-but-wrong defaults. Distinct from the mistakes a human colleague makes, which is why reading generated code is its own skill.

- **Defense in depth**: The security principle that no single control catches everything, so protection is layered and each layer assumes the ones before it may fail. Applied to guardrails: you budget layers by risk, assume defects slip through, and instrument production to catch what the pipeline missed.

- **Dependency surface**: The total set of third-party packages your code pulls in, viewed as attack surface. Generated code tends to expand it — with hallucinated, malicious, deprecated, redundant, or gratuitously heavyweight packages — which is why every dependency change is treated as a decision requiring justification.

- **Deprecated API**: A function, method, or option that still appears in code the model was trained on but has since been discouraged, replaced, or removed. Generated code reaches for these confidently because the training cutoff predates their retirement, so they look current while being wrong.

- **Fabricated API (API hallucination)**: A method call, argument, config key, or return field the model invents because it is exactly what *should* exist by the library's naming logic — and does not. Survives reading and often compilation in dynamic languages, surfacing only at runtime; caught by checking the real docs or type signatures.

- **Fluency (of generated code)**: The property that model output *reads* like expert work — clean formatting, idiomatic style, confident comments. The core hazard of the plausibility trap: fluency triggers trust heuristics that were trained on a world where looking expert correlated with being correct, a correlation generated code breaks.

- **Guardrail**: An automated check in the pipeline that catches a class of defect without human attention — a linter rule, SAST scan, dependency scanner, secret scanner, type check, or coverage gate. Each one encodes a personal-craft discipline in machine form so it scales to AI volume.

- **Hallucination**: The general phenomenon of a model producing confident, plausible output that is factually wrong. In code it manifests as fabricated APIs and invented packages; the confidence is what makes it dangerous, because nothing in the output signals doubt.

- **Happy path**: The execution path for well-formed, cooperative input where nothing goes wrong. The path the model reasons about and tests most thoroughly, and therefore the path *least* likely to contain the bug — which lives in the edge and failure cases it didn't weight.

- **Hardening**: The whole discipline this guide teaches — the work of turning raw, plausible model output into code that is correct, secure, maintainable, fitted to the system, and owned. Can happen after generation (review, refactor, test) or be reduced before it (input design, guardrails).

- **Hardening burden**: The amount of post-generation work a given output requires to become shippable. A key metric for input design: a better spec and richer context measurably lower it, moving defect prevention upstream of review.

- **Idempotent**: An operation that produces the same result whether run once or many times — e.g. a save that doesn't double-insert on a retried request. A common invariant to state explicitly as a generation constraint, because the model will often produce non-idempotent code by default.

- **Injection**: A vulnerability class where untrusted input is interpreted as code or commands — SQL injection, shell injection, template injection, path traversal. The canonical thing to check for at every crossing where external data flows into a query, shell, template, or file path; heavily over-produced by models copying tutorial-grade patterns.

- **Intent**: What you actually wanted the code to do, as opposed to the literal surface of your prompt. Verifying against intent — stated in one sentence before judging — catches both the requested-but-wrong and the unrequested-and-surprising.

- **Intent-drift**: The failure mode where a long generation starts on-target and, several helper functions deep, ends up solving a slightly different problem than the one posed. Caught by verifying behavior end-to-end against the stated intent rather than trusting that a good start stayed good.

- **Invariant**: A condition that must always hold true for the code to be correct — a balance never negative, a list always sorted, an operation always idempotent. Stating invariants as explicit generation constraints prevents a class of defects for free.

- **Lockfile**: The file that pins the exact resolved versions of every dependency (e.g. `package-lock.json`, `poetry.lock`). The line a hallucinated or malicious package must not be allowed to cross unverified; dependency scanning gates the lockfile specifically.

- **Local optimum**: A solution that is reasonable for the narrow problem in the model's window but disconnected from the whole system — duplicating an existing utility, violating a layer, introducing a competing pattern. The default character of generated code, and the thing the fit-to-system rung exists to correct.

- **Mutation testing**: A technique that deliberately introduces small faults into the code and checks whether the test suite catches them. A high-assurance automated gate against tautological suites, because a test that can't detect an injected bug isn't constraining the code.

- **Output review**: The judgment work that stays with the human no matter how good the prompt was — is this actually secure, does it truly fit, is it correct. The complement to input design: constraints the model reliably follows go in the input; judgments it can't be trusted to make stay in the review.

- **Ownership (authorship)**: The principle that the human who accepts code is its author, fully and without discount, regardless of what generated it. "The AI wrote it" is not a defense in a review, a postmortem, or an audit; accountability can't be delegated to a tool that has none. The load-bearing idea of the entire ladder.

- **Plausibility trap**: Mistaking the *look* of correctness for correctness itself — treating fluent, idiomatic, confident output as evidence that it works. The root failure from which every downstream defect in the ladder begins.

- **Prompt injection**: An attack where instructions hidden in data the model reads — a file, a fetched web page, a summarized issue — steer its output. Makes generated code potentially *adversarially shaped*, not merely accidentally flawed, whenever any of the generation's context is attacker-influenceable.

- **Property-based testing**: Testing that generates many inputs automatically and checks that a stated property holds across all of them, rather than asserting specific input/output pairs. Valuable against generated code because its failures often live in the region of inputs a human would never think to hand-pick.

- **Provenance**: The verifiable origin and history of a dependency — its real repository, maintainers, download history, and maintenance status. Checking provenance before installing a suggested package is what closes the slopsquatting hole.

- **Rubber-stamping**: Approving or merging code without genuinely reading it. At the team level, the silent decay of review into theater under the pressure of AI-generated volume — the plausibility trap operating at organizational scale.

- **SAST (Static Application Security Testing)**: Automated analysis of source code (without running it) for security-relevant patterns — injection, hardcoded secrets, weak crypto. Tuned to the insecure-pattern families models over-produce, it encodes the security-review lens as a pipeline gate.

- **Secret scanning**: An automated gate that detects credentials — API keys, tokens, passwords — committed into code or history, and blocks them. Aimed squarely at the inlined demo secret models habitually leave in.

- **Signal-to-noise (guardrail calibration)**: The ratio of true findings to false alarms a gate produces. Guardrails so noisy that engineers routinely override them are worse than none, because they launder risk under a veneer of process; calibration keeps the gates trusted and used.

- **Skill atrophy**: The organizational pathology where engineers who habitually accept generated code without understanding it gradually lose the ability to read, debug, and reason about what they ship. A long-term risk the master-level leader actively watches for.

- **Slopsquatting**: A supply-chain attack in which adversaries pre-register malicious packages under names that models are known to hallucinate, so that an engineer who blindly installs a suggested dependency pulls hostile code into the build. The reason no suggested package is installed without independent provenance verification.

- **Specification (spec)**: A precise statement of what generated code must do — requirements, edge cases that matter, invariants to preserve, and explicit constraints (existing types to use, dependencies to avoid). Supplying a real spec instead of a vague ask is the primary lever of input design.

- **Supply-chain security**: The discipline of controlling risk from third-party code and its transitive dependencies. Central to hardening generated code because the dependency surface — which generated code loves to expand — is where a large fraction of real-world compromises enter.

- **Tautological test**: A test whose assertion is trivially true regardless of whether the code is correct — asserting a result is non-null, re-encoding the implementation's own bug as the expected value, or mocking away the behavior under test. The characteristic failure of model-generated test suites.

- **Trust boundary**: A point where data or control crosses from a less-trusted zone into a more-trusted one — user input entering the system, one service calling another. The place security review concentrates, because most vulnerabilities live at these crossings.

- **Unsafe default**: A configuration or value the model sets to the convenient option rather than the secure one — permissive CORS, disabled TLS verification, overly broad permissions — often to make an example "just work." A recurring model tell the security review targets.

- **Velocity-vs-risk tension**: The genuine, unresolved trade-off at the heart of leading AI-assisted teams: AI really does increase speed *and* really does multiply defects, and neither half can be wished away. The master's job is to design a practice that captures the velocity while containing the risk, not to pretend the tension is solved.

- **Verification (against intent)**: Confirming that code does what you wanted — the whole thing and *only* that — by both reading it against a stated intent and *running* it adversarially on inputs the model didn't weight. Distinct from confirming it compiles or that it looks right.
