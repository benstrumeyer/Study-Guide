Hardening Ai Generated Code. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/high-level-lesson.md)
5. [The Plausibility Trap](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/lessons/L01-the-plausibility-trap.md)
6. [Read Before You Run](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/lessons/L02-read-before-you-run.md)
7. [Verify Against Intent](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/lessons/L03-verify-against-intent.md)
8. [Hallucinations And The Dependency Surface](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/lessons/L04-hallucinations-and-the-dependency-surface.md)
9. [Security Review Of Generated Code](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/lessons/L05-security-review-of-generated-code.md)
10. [Test It Like You Distrust It](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/lessons/L06-test-it-like-you-distrust-it.md)
11. [Fit It To The System](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/lessons/L07-fit-it-to-the-system.md)
12. [Prompt And Context As Engineering Inputs](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/lessons/L08-prompt-and-context-as-engineering-inputs.md)
13. [Guardrails As Infrastructure](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/lessons/L09-guardrails-as-infrastructure.md)
14. [Leading A Team Shipping Ai Code](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/lessons/L10-leading-a-team-shipping-ai-code.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/hardening-ai-generated-code/dictionary.md)


Part 1. Index.

Hardening AI Generated Code as a Staff Level Developer, Owning What the Machine Writes.
Generation is cheap now; judgment is the job. This ladder is the two sided craft of turning fast, plausible AI output into code you'd stake your name on, climbing from "you own it the moment you accept it" to building a team that ships AI assisted code at velocity without shipping its defects.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the plausibility trap, you own it the moment you accept it
L02: read before you run, never accept code you can't explain
L03: verify against intent, does it do what you asked, and only that
L04: hallucinations and the dependency surface
L05: the security review of generated code
L06: test it like you distrust it
L07: fit it to the system
L08: prompt and context as engineering inputs
L09: guardrails as infrastructure
L10: leading a team that ships AI assisted code safely


Part 2. Rubric.

Hardening AI Generated Code as a Staff Level Developer, Owning What the Machine Writes.

Self Assessment Rubric (1, 10).

Rate yourself honestly, and rate yourself on both sides of the craft, because hardening AI generated code is two skills wearing one name: the personal discipline of reading, verifying, and adversarially breaking generated output, and the systemic work of shaping inputs, building guardrails, and leading a team that ships AI assisted code without shipping its defects. Most engineers are lopsided, a careful reader who has never automated a single guardrail, or a tooling enthusiast who still accepts 200 line diffs on faith when the deadline bites. The real test is not what you do in a calm demo; it is what you do at 5 p.m. on a Friday when the assistant just handed you exactly the plausible looking block you were hoping for and merging it now means going home. If you cannot point to a recent change where you actually performed a given level's behavior, not admired it, not intended it, you are likely a rung below where pride places you. Read each level for the observable actions on real generated code, and find the highest rung whose every sentence describes what you reliably do when it is inconvenient.


Part 3. Concepts.

Hardening AI Generated Code as a Staff Level Developer, Owning What the Machine Writes: The CONCEPTS Ladder.

A coding assistant will hand you a hundred lines that compile, read cleanly, and look exactly like something a competent engineer wrote, in eight seconds, on demand, all day. That is the whole problem. The cost of producing plausible code has collapsed to nearly zero, which means the scarce, valuable, and now central skill is no longer generation but judgment: the disciplined work of turning raw model output into code you would sign your name to and defend in an incident review. This ladder treats hardening AI generated code as a learnable, two sided craft. One side is personal: reading generated code adversarially, verifying it against intent, hunting the failure families the model is statistically prone to, hallucinated dependencies, insecure patterns copied from its training data, tests that pass without proving anything. The other side is systemic: shaping the inputs so less hardening is needed, building guardrails that catch at machine scale what human eyes cannot, and leading a team that captures AI's velocity without inheriting its defects. The rungs build strictly. You cannot verify code you refuse to read; you cannot security review what you cannot verify functionally; you cannot design guardrails until you know, from your own hands, exactly what slips through; and you cannot lead a team's practice until you have personally mastered the reader's discipline. The unifying principle, load bearing from rung one to rung ten: the human who accepts the code is its author, fully and without discount, no matter who, or what, typed it. Each rung names a cluster of ideas and a handle: a concrete artifact that proves you own it.

Rung 1, Beginner The Plausibility Trap, You Own It the Moment You Accept It.

Cluster: The mindset shift from prompter to author, and why fluent code earns no trust

The first thing to internalize is that AI generated code is optimized to look right, not to be right, and those two properties have come apart in a way no prior tool ever forced on us. A compiler error, a linter warning, a junior's messy first draft: all of these announce their own doubt. Model output does the opposite. It arrives fluent, idiomatic, confidently commented, and formatted like the work of someone senior, and that fluency is precisely the danger, because a human reader's trust heuristics were all trained on a world where "reads like an expert wrote it" correlated with "an expert thought it through." That correlation is now broken. The model is a next token predictor that has seen millions of examples of code that looks like this; whether this particular instance is correct, secure, and appropriate for your system is a separate question it did not necessarily answer. Treating fluency as evidence of correctness is the plausibility trap, and every downstream failure in this ladder begins with an engineer who fell into it.

The posture that gets you out of the trap is a single reframe: you are the author, not the prompter. The moment you accept a suggestion, hit Tab, paste the block, merge the PR, that code becomes yours as completely as if you had typed every character, and "the AI wrote it" is not a defense that will ever be accepted in a code review, an incident postmortem, or a security audit, nor should it be. This is not a moral point; it is an operational one. Accountability cannot be delegated to a tool that has no accountability, so it stays with you by default, and the sooner you feel that weight the safer your code gets. The concrete discipline that follows is refusing to let "it compiles and looks fine" stand in for "I have confirmed this is correct." Compilation proves the syntax is valid and the types line up; it proves nothing about whether the logic matches your intent, whether the happy path is the only path, or whether the elegant looking function silently drops the error case. This rung is unglamorous and it is the foundation of everything: before any technique, you have to want to distrust the pretty output, because the technique is worthless in the hands of someone the fluency has already lulled.

Handle: Write a short statement, in your own words, of why fluent looking code earns no trust, plus a personal rule for the moment of acceptance, one sentence naming what "I own this now" will change about what you do before you hit Tab, paste, or merge AI output.

Rung 2, Beginner Read Before You Run, Never Accept Code You Can't Explain.

Cluster: Line by line comprehension as the non negotiable gate

If rung one is the why, this is the first how, and it is brutally simple to state and hard to hold under deadline: you do not accept code you cannot explain, line by line, to another engineer. The failure mode this rung kills is the most common one in the entire practice, accepting a block because it seems to do the right thing, without actually reading it, so that the first time anyone comprehends the code is when it breaks in production and you are reverse engineering your own merge at 2 a.m. Reading generated code is a distinct skill from writing it and from reading a human colleague's code, because the model produces code with a different defect signature: it will confidently use a function argument that doesn't exist, invert a boundary condition while getting the surrounding structure perfect, handle four cases beautifully and silently omit the fifth, or introduce a plausible but wrong default that only bites on the unusual input. None of these announce themselves. You find them by reading with intent, tracing what each line actually does rather than skimming for whether it looks like the shape of a solution.

The operational rule is a comprehension gate: for every line you're about to accept, you can answer "what does this do, why is it here, and what happens if the input is unusual?", and if you cannot, you do not accept it yet. You either read until you can, ask the model to explain itself and then verify the explanation independently (its explanation is also generated and also unreliable), or delete it and take a different approach. A close corollary is the trap of accepting code that uses a language feature, library idiom, or API you don't understand: the model will happily reach for a clever construct, and if you accept it without learning it, you have imported complexity you cannot maintain, debug, or secure. Reading also has a scope dimension the model tempts you to ignore, it is easy to request and accept a 300 line change you'd never have written by hand, and volume is the enemy of comprehension. The discipline is to keep generated changes small enough that line by line reading is actually feasible, and to be suspicious of any suggestion large enough that you're tempted to skim. This rung is the floor: every adversarial technique above it, verifying intent, hunting security flaws, judging tests, assumes you have first actually read the code, and none of them can run on code you merely glanced at.

Handle: Take a real AI generated change of at least 30 lines and produce a line by line reading: annotate each nontrivial line with what it does and why, flag every line you could not fully explain on first read, and note what you did about each flag (read until understood / verified independently / rejected), plus one construct or API the model used that you had to go learn before you'd accept it.

Rung 3, Novice Verify Against Intent, Does It Do What You Asked, and Only That.

Cluster: Confirming behavior against the spec, not against how confident it looks

Reading tells you what the code says; this rung asks whether what it says is what you actually wanted, and whether it quietly does more. The model optimizes to satisfy the surface of your prompt, which is not the same as satisfying your intent, and the gap between them is where a whole class of defects lives. You asked it to "validate the email and save the user," and it did, and also lowercased the name field, swallowed the database error into a log line, and returned success on a duplicate insert. Every one of those is plausible, none was requested, and only reading the code against a precise statement of intent surfaces them. So the first move of this rung is to state, in one sentence and before you judge the code, what the change is supposed to do, the same discipline a correctness reviewer applies to a human's PR, except that with generated code you are frequently both the author and the reviewer, which means you must manufacture the outside perspective deliberately because there is no second person to supply it. Then you check both halves of the contract: does it do what you asked (the whole thing, including the edge cases implied by the ask), and does it do only that (no unrequested side effects, no scope the prompt didn't authorize)?

The second, non negotiable half of this rung is that reading is not enough, you have to run it, and run it adversarially. Generated code has a specific and dangerous property: it is frequently correct on the exact example the prompt implied and wrong just outside it, because the model pattern matched the common case. So you exercise it on the empty input, the null, the boundary value, the duplicate, the concurrent call, the malformed payload, the cases the model was statistically unlikely to have weighted, and you watch what actually happens rather than trusting what the code appears to promise. Where the logic is nontrivial, you do not trust your own reading either; you execute it, add a probe, or step through it, because generated code is exactly the kind of thing that reads correct and runs wrong. This rung also names a subtle failure the model is prone to: producing code whose behavior drifts from the intent over the course of a long generation, starting on target and, several helper functions deep, quietly solving a slightly different problem than the one you posed. Verifying against intent, end to end and under hostile inputs, is how you catch the drift before it ships. It depends on rung two, you cannot verify behavior you never read, and it is the foundation the security and testing rungs extend.

Handle: Take a real generated change and verify it against intent: write the one sentence statement of what it should do, list what it actually does including any unrequested side effects, then exercise it on at least five inputs the prompt did not obviously cover (empty / null / boundary / duplicate / hostile) and record for each whether the observed behavior matched intent, with at least one defect or drift you found by running rather than reading.

Rung 4, Novice Hallucinations and the Dependency Surface.

Cluster: Fabricated APIs, invented packages, wrong versions, and the supply chain risk they open

Models hallucinate, and in code the hallucinations take specific, recognizable shapes that you must learn to spot on sight. The mildest is the fabricated API: a method call, a function argument, a config option, or a return field that is exactly what should exist by the naming logic of the library, and does not. These often survive reading (they look right) and even survive compilation in dynamically typed languages, surfacing only at runtime, so part of this rung is developing the reflex to verify every unfamiliar API against the actual documentation or type signatures rather than the model's confident use of it. The more dangerous shape is the hallucinated dependency: the model imports a package that does not exist, or does not exist by that name, and here a fabrication becomes an attack surface. Attackers have learned which package names models commonly hallucinate and pre register malicious packages under exactly those names, "slopsquatting", so that an engineer who blindly s whatever the assistant suggested pulls hostile code straight into the build. The rule that closes this hole is absolute: you never install a dependency the model suggested without independently confirming it is the real, intended, actively maintained package, checking its provenance, its download history, its repository, its maintenance status, before it ever touches your lockfile.

Beyond outright fabrication, generated code carries a quieter set of dependency hazards that compound at staff scale. The model's training data has a cutoff, so it will confidently reach for APIs that have since been deprecated or removed, pin to versions that are old or vulnerable, or reintroduce a library your team deliberately migrated off of, all while looking perfectly current. It will sometimes reproduce, near verbatim, substantial code from its training corpus, dragging in a licensing question you now own: code of unknown provenance under an unknown license, embedded in your proprietary product. And it will casually add a heavyweight dependency to solve a trivial problem your codebase already handles, inflating your supply chain attack surface for no benefit. The staff level move is to treat every dependency change in generated code as a decision requiring justification, is this package real, necessary, maintained, correctly versioned, license compatible, and not already solved in house?, rather than a mechanical side effect of accepting a suggestion. This rung sits on the reading and verification rungs (you have to notice the import and check the API) and feeds directly into the security rung, because the dependency surface is where a large fraction of real world supply chain compromises actually enter.

Handle: Take a generated change that adds or uses at least one dependency or unfamiliar API and produce a dependency verification pass: for each new package, confirm and record that it is real / maintained / correctly versioned / license checked (naming how you verified provenance), flag any hallucinated or deprecated API you found by checking the real docs, and write the one dependency you would reject and the in house or vetted alternative you'd use instead.

Rung 5, Intermediate The Security Review of Generated Code.

Cluster: The adversarial lens, aimed at the insecure patterns models reproduce by default

Generated code is not neutral on security, it is biased toward insecurity, and understanding why makes the review tractable. The model learned from an enormous corpus of public code, much of it tutorial grade, outdated, or simply wrong on security, and it reproduces the statistical average of that corpus: the string concatenated SQL query, the disabled TLS verification, the hardcoded secret left in for the demo, the missing authorization check, the weak or homegrown crypto, the permissive CORS wildcard, the eval on user input. It reproduces these confidently, wrapped in clean code that passes review by anyone not looking for them, which is exactly what makes generated code a security review priority rather than an afterthought. So this rung applies the classic adversarial lens, the same trust boundary, data flow, what does the attacker send thinking a security reviewer brings to any change, but aimed with specific foreknowledge of the failure families the model over produces. You watch untrusted input flow from outside the system inward and check every crossing for injection into a query, a shell, a template, or a path. You look for the authorization check that the model, thinking only about the happy path, silently omitted. You scan for secrets the model inlined, sensitive data it logged, and defaults it set to the convenient but unsafe value.

What elevates this from a checklist to a staff level skill is targeting and threat modeling the generation itself. You spend rigor where risk lives: a change touching authentication, a payment path, a trust boundary, or raw user input gets an intense adversarial pass; a copy tweak does not. You weigh blast radius explicitly, if this generated code is wrong, who is exposed, is it exploitable or merely fragile, is it reversible? And you develop a nose for the model's specific tells: it tends to produce code that is secure against the obvious case and blind to the second order one, to "helpfully" widen permissions or loosen validation to make an example work, and to omit the unglamorous defensive plumbing (rate limits, input bounds, output encoding) that no prompt explicitly requested. Crucially, you also treat the model as an untrusted participant in your workflow: if any of its context comes from data an attacker can influence, a file it read, a web page it fetched, an issue it summarized, you account for prompt injection steering the output, because generated code can be adversarially shaped, not merely accidentally flawed. This rung depends on functional verification (rung three), you must know what the code does before you can judge how it's exploited, and on the dependency rung (four), since a huge share of real breaches enter through exactly the supply chain surface generated code loves to expand.

Handle: Run a focused security review on a generated change that touches a trust boundary or external input: name the specific insecure pattern families you checked for (injection, missing authz, hardcoded secret, weak crypto, unsafe default, leaked data), the trust boundary crossings you traced, an explicit blast radius assessment of the worst finding, and one place where the model produced convenient but unsafe code that you hardened, plus a note on whether any of the generation's context was attacker influenceable.

Rung 6, Intermediate Test It Like You Distrust It.

Cluster: Adversarial testing of the code, and deep suspicion of the tests the model wrote for it

Tests are how you convert distrust into evidence, and this rung has two halves that most engineers get exactly backwards. The first: you test generated code more adversarially than hand written code, not less, precisely because you didn't build the mental model that comes from writing it and because its defects cluster at the edges the model didn't weight. You write tests that try to break it, the empty and null and boundary inputs, the concurrent callers, the malformed and hostile payloads, the failure of every dependency it calls, and where the logic is genuinely intricate you reach for property based tests that probe input space far wider than any example you'd think to write by hand, because the model's failures are often in the region of inputs you wouldn't have imagined. The mindset is that a generated function is guilty until the tests prove it innocent, and "it passed the happy path test the model also wrote" proves almost nothing.

The second half is the one that catches people: the tests are generated too, and they are suspect in a specific, insidious way. Ask a model to "write tests for this" and it will happily produce a green, comprehensive looking suite that frequently tests the wrong things, asserting that the output is non null rather than correct, re encoding the implementation's own bug into the expected value so the test passes because the code is wrong, mocking out the very behavior under test, or covering only the happy path it also generated the code for. A passing AI written test suite is not evidence of correctness; it is evidence that the code and the tests agree, which they will even when both are wrong, because they came from the same flawed source. So you read every generated test as adversarially as you read the code, asking the load bearing question: would this test fail if the code were wrong in the way I'm worried about? You verify that assertions check real behavior against independently derived expected values, values you computed, not values the model back filled from its own output, and you're most suspicious of the test that passes on the first try for tricky logic, because a test that never failed has never demonstrated it can. The highest value discipline here is writing at least the critical tests yourself, or deriving the expected values yourself, so that the test genuinely constrains the code rather than merely echoing it. This rung extends functional verification (three) into repeatable evidence and is the last personal craft rung before the system level work begins.

Handle: Take a generated function together with its generated tests and produce a testing pass: write at least three adversarial tests of your own (edge / failure injection / property based) with expected values you derived independently, then audit the model's tests, for each, state whether it would fail if the code were wrong, and identify at least one that tests the wrong thing, is tautological, or mocks away what it claims to test, and what you replaced it with.

Rung 7, Advanced Fit It to the System.

Cluster: Making generated code belong, architecture, conventions, and the cost of local optimum output

Everything so far judges a generated change in isolation; this rung judges it in context, and context is exactly what the model lacks. A coding assistant sees a window, the file, maybe a few neighbors, whatever you fed it, not your system's architecture, its layering rules, its established abstractions, its hard won conventions, or the reasons behind them. So its output is a local optimum: a reasonable solution to the narrow problem, disconnected from the whole, and left unhardened it degrades the codebase in ways no single review catches but that compound relentlessly. It reimplements a utility you already have, because it couldn't see yours. It reaches through your layers, a database call straight from the controller, because it didn't know the layer existed. It introduces a third date library, a fourth error handling style, a competing state management pattern, each locally fine and collectively entropy. It names things by its own conventions rather than yours. The staff level review question is not "is this change correct?" (rungs three through six) but "does this change belong, does it sit at the right layer, reuse what exists, match our patterns, and leave the system more coherent rather than less?" Answering it requires the system knowledge the model cannot have, which is precisely why this is your job and not something a better prompt fully solves.

The discipline, then, is active integration rather than passive acceptance: you refactor generated code to fit before you merge it, the same way a good editor rewrites a competent but generic draft to match the book's voice. You redirect it to the existing abstraction, collapse the duplicate it introduced, re layer the call, rename to the local convention, and delete the dependency your codebase already makes unnecessary. This is where the volume temptation is most corrosive: AI makes it cheap to generate code that works and expensive feeling to make it fit, so the lazy path is to accept working but foreign code and let consistency rot, and across a team and a year that rot is the dominant long term cost of AI assisted development. The staff engineer also thinks one level up, recognizing that a codebase which is itself consistent, well factored, and legible produces better generated code, because the model's window now contains good patterns to imitate, so investing in the system's coherence pays back as higher quality output later. This rung depends on everything below it (you fit code you've read, verified, secured, and tested) and it is the bridge from hardening individual changes to shaping the environment they land in.

Handle: Take a generated change and produce a fit to system pass: identify every place it diverges from your architecture or conventions (duplicated existing utility, wrong layer, foreign pattern, redundant dependency, off convention naming), refactor it to belong, and write a short before/after note on what the un hardened version would have cost the codebase if merged as is, plus one change to the codebase or its context files that would make the next generation fit better.

Rung 8, Advanced Prompt and Context as Engineering Inputs.

Cluster: Shaping the generation so less hardening is needed, specs, constraints, and context as source code

Every rung so far hardens code after it exists; the leverage move is to raise its quality before it exists, by treating the inputs to generation as engineering artifacts you design rather than throwaway chat. The insight is that most of what you've been laboriously catching downstream, the wrong layer, the missing edge case, the foreign convention, the insecure default, is a predictable consequence of an underspecified prompt and an impoverished context window, and both are things you control. So you shape them deliberately. You give the model a real specification instead of a vague ask: the actual requirements, the edge cases that matter, the invariants it must preserve, the constraints it must respect ("use the existing Result type, no new dependencies, must be idempotent"). You feed it the relevant context, the neighboring code, the interface it must implement, the conventions file, the examples of how your team does this, so its output has your patterns to imitate rather than the internet's average. And you commit the durable parts of that context as files in the repository, the conventions doc, the architecture notes, the "how we write a handler here" example, the rules the assistant should always load, so that context engineering becomes a versioned, reviewed, team shared asset rather than something each engineer improvises per session.

The deeper skill is knowing what to push into the input versus what to keep for the output review, because the two are complementary and neither replaces the other. A constraint the model can reliably follow ("return the existing error type," "don't add dependencies") belongs in the prompt, where it prevents the defect for free; a judgment the model can't be trusted to make (is this actually secure? does it truly fit?) stays in your review no matter how good the prompt was. The staff level framing is spec driven and iterative: when generated output is wrong, the first question is often not "how do I fix this code?" but "what was missing from the input that produced it?", and you improve the spec or the context so that class of error stops recurring, for you and for everyone sharing those context files. This is genuine engineering: the prompt and the context are inputs to a system whose output you're accountable for, and designing them well is how you move from hardening one change at a time to reducing the defect rate at the source. It sits above the fit to system rung (you now encode the system's expectations into the inputs) and directly below the guardrails rung, because shared context files and shared guardrails are two halves of making good output the default across a team.

Handle: Take a task where your first generation needed heavy hardening and redo it as an input design exercise: write the improved spec (requirements, edge cases, invariants, explicit constraints) and assemble the context you'd provide, regenerate, and compare the hardening burden before vs. after, then extract the durable, reusable part into a committed context/conventions file and note which defect classes it prevents at the source versus which still require output review.

Rung 9, Expert Guardrails as Infrastructure.

Cluster: Automating the catch at machine scale, CI gates, scanners, and pipelines tuned for AI volume output

Personal discipline does not scale to the volume AI produces, and pretending it does is the central strategic error of AI assisted teams. When a handful of engineers can generate more code in a week than they could previously write in a quarter, manual line by line review, the floor of this entire ladder, becomes a bottleneck that either slows the team back down or, far more dangerously, gets skipped under pressure, silently returning everyone to the plausibility trap at scale. The expert response is to move every check that a machine can perform into automated infrastructure, reserving scarce human judgment for the checks that genuinely require it. That means a pipeline built with AI generated volume explicitly in mind: static analysis (SAST) and linters tuned to flag the insecure pattern families from rung five; dependency and supply chain scanning that catches the hallucinated, malicious, deprecated, or vulnerable packages from rung four before they reach the lockfile; secret scanning that blocks the inlined credential the model loves to leave; type checking and strict compilation that turn a class of hallucinated APIs into build failures; coverage and mutation testing that expose the tautological test suites from rung six. Every category of defect a gate can catch is a category that should never depend on a tired human noticing it in a 300 line diff.

What makes this expert level rather than just "turn on the linters" is designing the guardrail system as a coherent whole against a specific threat model, the failure profile of generated code, and tuning it so it actually gets used. Guardrails that produce so much noise that engineers routinely override them are worse than none, because they launder risk under a veneer of process; so you calibrate signal to noise, make the gates fast enough not to be resented, and put the highest assurance checks where blast radius is highest. You also design the human gate deliberately: policies for what generated changes require heavier review, provenance and disclosure so reviewers know what they're looking at, and review tooling that surfaces exactly the things (new dependencies, security sensitive diffs, large generated blocks) that warrant scrutiny. And you recognize the layered defense truth from every security discipline, no single gate catches everything, so you budget layers by risk, assume things slip through, and instrument production to catch what the pipeline missed. This rung folds the personal craft rungs into machine form: the linter encodes your reading, the scanner encodes your dependency check, the SAST rule encodes your security lens, the coverage gate encodes your test suspicion. It is how a team makes hardening the default path rather than a heroic act.

Handle: Design the guardrail pipeline for a real or hypothetical AI assisted team: map each defect family from rungs 2, 6 (unread logic, unverified behavior, hallucinated/malicious dependency, insecure pattern, tautological test) to the automated gate that catches it (SAST, dependency/secret scanning, type/compile, coverage/mutation, review policy), specify where the human review gate stays and why, and name one calibration choice (a noisy rule you'd tune or a high blast radius check you'd make blocking) that keeps engineers actually using the guardrails instead of overriding them.

Rung 10, Master Leading a Team That Ships AI Assisted Code Safely.

Cluster: Shaping an organization's practice so velocity rises without defect rate rising with it

The master no longer hardens only their own output; they shape the system so an entire team captures AI's speed without inheriting its failure modes, and the defining challenge they manage is a genuine, unrelenting tension, not a solved problem. AI assisted development really does make teams faster, and that speed is real business value; it also really does multiply the defect families this whole ladder catalogs, and pretending either half away is malpractice. The leader's job is to hold both truths and design a practice that gets the velocity while containing the risk, which starts with making explicit and written what most teams leave dangerously implicit: that the human who merges owns the code completely regardless of what generated it, that "the AI wrote it" is never an acceptable answer in a review or a postmortem, and that comprehension, not generation, is the standard every merged change must meet. These norms, written down, are what stop the plausibility trap from becoming the team's silent default the first time a deadline gets tight.

The rest is the familiar architecture of engineering leadership pointed at this specific problem. You build the culture where reviewing generated code with rigor is the respected default rather than the friction everyone routes around, and you model it yourself, visibly reading, questioning, and hardening AI output on your own changes, because juniors calibrate their diligence off the most senior person in the room, and a staff engineer who rubber stamps their own AI output teaches the whole team to do the same. You establish the guardrails of rung nine and the shared context files of rung eight as team infrastructure, so good output and reliable catching are the path of least resistance. You watch for the organization level pathologies the technology introduces: the velocity metrics that reward volume and quietly punish the hardening time that prevents incidents; the skill atrophy of engineers who accept without understanding until they can no longer debug what they ship; the review process that has silently degraded into rubber stamping because the diffs got too large and too frequent. And you make the business case, to a leadership that hears "AI makes us 10x faster," that the sustainable speedup is the one net of the incidents, breaches, and unmaintainable code debt that unhardened generation produces, that the team should be measured by whether it ships reliable software faster, not merely more code faster. This rung folds every prior one, ownership, reading, verification, dependencies, security, testing, fit, input design, guardrails, into the design of an organization where shipping AI assisted code safely is the default, and the velocity is real because the defects it would have carried were caught by construction.

Handle: Author a one page team standard for shipping AI assisted code: the written norms (human merger owns it, comprehension before merge, "the AI wrote it" is not a defense), the shared infrastructure (guardrail pipeline, context/convention files, review policy for generated changes), how you'll model rigorous self review as the senior in the room, the specific pathologies you'll watch for (velocity metric distortion, skill atrophy, review rubber stamping), and a short defense, to a leader who has heard "AI makes us 10x faster", of why hardening time is the price of the speedup being real.


Part 4. High Level Lesson.

Hardening AI Generated Code as a Staff Level Developer, Owning What the Machine Writes.

The cost of producing plausible code has collapsed to nearly zero. A coding assistant will hand you a hundred lines that compile, read cleanly, and look exactly like something a competent engineer wrote, in seconds, on demand, all day. That single fact reorganizes the job: generation is no longer the scarce skill; judgment is. This is a ten level mini course on the discipline that judgment now requires, turning raw model output into code you would sign your name to and defend in an incident review. After level 10 you will be able to distrust fluent output on reflex, read and verify generated code against intent, hunt the failure families models are statistically prone to (hallucinated dependencies, insecure patterns, tests that prove nothing), refactor generated code to fit your system, shape the inputs so less hardening is needed, build guardrails that catch at machine scale, and lead a team that captures AI's velocity without inheriting its defects.

The levels build strictly on each other. You cannot verify code you refuse to read. You cannot security review what you cannot verify functionally. You cannot design guardrails until you know, from your own hands, what slips through. And you cannot lead a team's practice until you've personally mastered the reader's discipline. The load bearing idea, present from level 1 to level 10: the human who accepts the code is its author, fully and without discount, no matter who, or what, typed it. Read it in order.

How to use this lesson: Read it top to bottom once, then keep it beside your assistant and run your next few real generated changes through it, as the author who accepts, and as the reviewer who must be convinced. Ask to be quizzed on the pitfalls; they're the fastest way to spot where you're actually operating versus where you think you are.

The 10 Level Map.

Level 1, The Plausibility Trap: You Own It the Moment You Accept It.

Capability: You treat fluency as no evidence of correctness, and you feel the weight of authorship at the moment of acceptance rather than the moment of the incident.

Cluster: looks right vs. is right; why the model's fluency defeats human trust heuristics; the prompter to author reframe; "the AI wrote it" is not a defense; compilation proves syntax, not intent.

Teaching

Every tool before this one announced its own doubt. A compiler error, a red linter squiggle, a junior's tangled first draft, all of them signal look closer here. AI output does the opposite. It arrives fluent, idiomatic, confidently commented, and formatted like the work of someone senior. That fluency is the trap, because your trust heuristics were trained on a world where "reads like an expert wrote it" correlated tightly with "an expert thought it through." With generated code that correlation is broken. The model is a next token predictor that has seen millions of examples shaped like this one; whether this instance is correct, secure, and right for your system is a separate question the fluency does not answer. Mistaking the look of correctness for correctness itself is the plausibility trap, and every failure in this course begins there.

The way out is a single reframe: you are the author, not the prompter. The instant you accept a suggestion, hit Tab, paste the block, merge the PR, that code is yours as completely as if you'd typed every character. "The AI wrote it" will never be accepted in a code review, an incident postmortem, or a security audit, and it shouldn't be, because accountability can't be delegated to a tool that has none. It stays with you by default. The operational discipline that follows is refusing to let "it compiles and looks fine" stand in for "I confirmed this is correct." Compilation proves the syntax parses and the types line up; it says nothing about whether the logic matches your intent, whether the happy path is the only path, or whether that elegant function quietly drops the error case. Before any technique in this course can help you, you have to actually want to distrust the pretty output, because the technique is worthless in the hands of someone the fluency has already lulled.

Prove it: Write, in your own words, why fluent looking code earns no trust, plus a personal rule for the moment of acceptance, one sentence naming what "I own this now" changes about what you do before you hit Tab, paste, or merge.

Level 2, Read Before You Run: Never Accept Code You Can't Explain.

Capability: You gate every acceptance on line by line comprehension, and you keep generated changes small enough that the gate is real.

Cluster: the comprehension gate; the model's defect signature (fabricated argument, inverted boundary, omitted case, plausible wrong default); verifying the model's self explanation independently; not importing constructs you don't understand; volume as the enemy of comprehension.

Teaching

If level 1 is the why, this is the first how, and it is simple to state and hard under deadline: you do not accept code you cannot explain, line by line, to another engineer. The failure it kills is the most common one in the whole practice, accepting a block because it seems to do the right thing, so the first time any human comprehends the code is when it breaks in production. Reading generated code is its own skill, distinct from writing and from reading a colleague's work, because the model's mistakes have a different signature: it will confidently pass an argument that doesn't exist, invert a boundary condition inside otherwise perfect structure, handle four cases beautifully and silently drop the fifth, or set a plausible but wrong default that only bites on the unusual input. None of these announce themselves. You find them by reading with intent, tracing what each line actually does, not skimming for whether it looks like a solution.

The rule is a comprehension gate: for every line you're about to accept, you can say what it does, why it's there, and what happens on unusual input. When you can't, you don't accept it, you read until you can, or you ask the model to explain itself and then verify that explanation independently (its explanation is also generated, also unreliable), or you delete it and take another path. A corollary bites the ambitious: accepting code that leans on a language feature, library idiom, or API you don't understand imports complexity you can't maintain, debug, or secure. And reading has a scope dimension the tool constantly tempts you to ignore, it's effortless to request and accept a 300 line change you'd never have written by hand, and volume is the enemy of comprehension. Keep generated changes small enough that line by line reading is feasible, and treat any suggestion large enough to tempt you into skimming as a smell. Every adversarial technique above this level assumes you actually read the code; none of them run on a glance.

Prove it: Take a real 30+ line generated change and produce a line by line reading, annotate each nontrivial line, flag every line you couldn't fully explain on first read and what you did about it, and name one construct or API you had to go learn before you'd accept it.

Level 3, Verify Against Intent: Does It Do What You Asked, and Only That.

Capability: You check generated code against a precise statement of intent, both halves of the contract, and you run it adversarially instead of trusting your reading.

Cluster: prompt surface vs. intent; stating intent in one sentence; the "and only that" check for unrequested side effects; running on the inputs the model didn't weight; intent drift over a long generation.

Teaching

Reading tells you what the code says; this level asks whether that's what you wanted, and whether it quietly does more. The model optimizes to satisfy the surface of your prompt, which is not your intent, and the gap between them is a defect nursery. You asked it to "validate the email and save the user," and it did, and also lowercased the name field, swallowed the database error into a log line, and returned success on a duplicate insert. All plausible, none requested; only reading the code against a precise statement of intent surfaces them. So the first move is to state, in one sentence and before you judge anything, what the change is supposed to do. That's the discipline a correctness reviewer applies to a human's PR, except with generated code you're usually both author and reviewer, so you have to manufacture the outside perspective on purpose. Then you check both halves of the contract: does it do what you asked, the whole thing including the implied edge cases; and does it do only that, with no unrequested side effects and no scope the prompt never authorized?

The non negotiable half is that reading isn't enough, you have to run it, adversarially. Generated code has a dangerous property: it's frequently correct on the exact example the prompt implied and wrong just outside it, because the model pattern matched the common case. So you exercise it on the empty input, the null, the boundary value, the duplicate, the concurrent call, the malformed payload, the cases the model was unlikely to weight, and you watch what actually happens instead of trusting what the code appears to promise. Where the logic is nontrivial, don't trust your own reading either: execute it, drop in a probe, step through it, because generated code is exactly the kind of thing that reads correct and runs wrong. This level also names a quieter failure, intent drift, where a long generation starts on target and, several helper functions deep, ends up solving a slightly different problem than the one you posed. Verifying against intent, end to end and under hostile inputs, is how you catch the drift before it ships.

Prove it: Verify a real generated change against intent, write the one sentence statement of what it should do, list what it actually does including any unrequested side effects, then run it on five inputs the prompt didn't obviously cover and record whether each matched intent, including at least one defect you found by running rather than reading.

Level 4, Hallucinations and the Dependency Surface.

Capability: You recognize fabricated APIs on sight and treat every dependency the model suggests as an unverified, potentially hostile decision until you've confirmed it.

Cluster: fabricated API vs. hallucinated package; slopsquatting and pre registered malicious names; deprecated/removed APIs and stale version pins from the training cutoff; verbatim training data reproduction and license contamination; gratuitous heavyweight dependencies.

Teaching

Models hallucinate, and in code the hallucinations have specific, learnable shapes. The mildest is the fabricated API, a method, argument, config key, or return field that is exactly what should exist by the library's naming logic, and doesn't. These survive reading (they look right) and even survive compilation in dynamically typed languages, surfacing only at runtime, so you need the reflex to check every unfamiliar API against the actual docs or type signatures rather than the model's confident use of it. The more dangerous shape is the hallucinated dependency: the model imports a package that doesn't exist, or doesn't exist by that name, and here a fabrication becomes an attack surface. Attackers have catalogued the package names models routinely hallucinate and pre registered malicious packages under exactly those names ("slopsquatting"), so an engineer who blindly installs whatever the assistant suggested pulls hostile code straight into the build. The rule that closes the hole is absolute: never install a suggested dependency without independently confirming it's the real, intended, actively maintained package, provenance, download history, repository, maintenance status, before it touches your lockfile.

Beyond outright fabrication, generated code carries quieter dependency hazards that compound at scale. The training cutoff means the model will confidently reach for APIs since deprecated or removed, pin to old or vulnerable versions, or reintroduce a library your team deliberately migrated off, all while looking current. It will sometimes reproduce substantial code near verbatim from its training corpus, handing you a licensing question you now own: code of unknown provenance under an unknown license, embedded in a proprietary product. And it will casually pull in a heavyweight dependency to solve a trivial problem your codebase already handles, inflating your supply chain attack surface for nothing. The staff level move is to treat every dependency change as a decision that needs justifying, is this package real, necessary, maintained, correctly versioned, license compatible, and not already solved in house?, rather than a free side effect of accepting a suggestion. The dependency surface is where a large fraction of real supply chain compromises actually enter, which is why this sits directly beneath the security level.

Prove it: Produce a dependency verification pass on a generated change, for each new package confirm real/maintained/versioned/license checked and name how you verified provenance, flag any hallucinated or deprecated API you caught against the real docs, and name the one dependency you'd reject plus the vetted or in house alternative.

Level 5, The Security Review of Generated Code.

Capability: You review generated code with foreknowledge of the insecure patterns models over produce, target rigor by blast radius, and account for the model as an untrusted, injectable participant.

Cluster: why the training average is insecure; the recognizable danger families at trust boundaries; targeting by blast radius; the model's tells (secure against the obvious, permission widening, missing defensive plumbing); prompt injection into the generation itself.

Teaching

Generated code is not neutral on security, it is biased toward insecurity, and knowing why makes the review tractable. The model learned from an enormous corpus of public code, much of it tutorial grade, outdated, or plain wrong on security, and it reproduces the statistical average of that corpus: the string concatenated SQL query, the disabled TLS check, the hardcoded demo secret, the missing authorization check, the weak or homegrown crypto, the wildcard CORS, the eval on user input. It reproduces them confidently, wrapped in clean code that sails past anyone not specifically looking, which is exactly what makes generated code a security review priority rather than an afterthought. So you bring the classic adversarial lens, trust boundaries, data flow, what does the attacker send, but aimed with foreknowledge of the failure families the model over produces. You follow untrusted input from outside the system inward and check every crossing for injection into a query, a shell, a template, or a path. You look for the authorization check the model, thinking only about the happy path, silently omitted. You scan for inlined secrets, logged sensitive data, and defaults set to the convenient but unsafe value.

What makes this staff level rather than a checklist is targeting and threat modeling the generation itself. You spend rigor where risk lives: a change touching authentication, a payment path, a trust boundary, or raw user input earns an intense adversarial pass; a copy tweak earns none. You weigh blast radius explicitly, if this is wrong, who's exposed, is it exploitable or merely fragile, is it reversible? And you learn the model's specific tells: it produces code secure against the obvious case and blind to the second order one, it "helpfully" widens permissions or loosens validation to make an example work, and it omits the unglamorous defensive plumbing, rate limits, input bounds, output encoding, that no prompt explicitly asked for. Crucially, you treat the model as an untrusted participant in your workflow: if any of its context came from data an attacker can influence, a file it read, a page it fetched, an issue it summarized, you account for prompt injection steering the output, because generated code can be adversarially shaped, not just accidentally flawed. This level depends on functional verification (you must know what the code does to know how it's exploited) and on the dependency level beneath it.

Prove it: Run a focused security review on a generated change that touches a trust boundary, name the insecure pattern families you checked, the trust boundary crossings you traced, an explicit blast radius assessment of the worst finding, one place you hardened convenient but unsafe code, and whether any of the generation's context was attacker influenceable.

Level 6, Test It Like You Distrust It.

Capability: You test generated code more adversarially than hand written code, and you treat the model's own tests as suspect until each one proves it would fail if the code were wrong.

Cluster: guilty until proven innocent; property based tests for the inputs you wouldn't imagine; the tests are generated too trap; code and tests agree even when both wrong; the would this fail if the code were wrong question; deriving expected values yourself.

Teaching

Tests are how you convert distrust into evidence, and this level has two halves most people get backwards. The first: you test generated code more adversarially than code you wrote by hand, not less, precisely because you didn't build the mental model that comes from writing it, and because its defects cluster at the edges the model didn't weight. You write tests that try to break it: the empty and null and boundary inputs, the concurrent callers, the malformed and hostile payloads, the failure of every dependency it calls. Where the logic is genuinely intricate, you reach for property based testing that probes input space far wider than any example you'd hand pick, because the model's failures often live in the region of inputs you'd never have thought to try. The stance is that a generated function is guilty until the tests prove it innocent, and "it passed the happy path test the model also wrote" proves close to nothing.

The second half is the one that catches people: the tests are generated too, and they're suspect in a specific, insidious way. Ask a model to "write tests for this" and it will cheerfully produce a green, comprehensive looking suite that frequently tests the wrong things, asserting the output is non null rather than correct, baking the implementation's own bug into the expected value so the test passes because the code is wrong, mocking out the very behavior under test, or covering only the happy path it also generated the code for. A passing AI written suite is not evidence of correctness; it's evidence that the code and the tests agree, which they will even when both are wrong, because they came from the same flawed source. So you read every generated test as adversarially as the code, asking the load bearing question: would this test fail if the code were wrong in the way I'm worried about? You confirm each assertion checks real behavior against an independently derived expected value, one you computed, not one the model back filled from its own output, and you're most suspicious of the test that passes on the first try for tricky logic, because a test that never failed has never shown it can. The highest value habit is writing the critical tests, or at least deriving the expected values, yourself, so the test genuinely constrains the code instead of echoing it.

Prove it: Take a generated function and its generated tests, write three adversarial tests of your own (edge / failure injection / property based) with independently derived expected values, then audit the model's tests: for each, state whether it would fail if the code were wrong, and name one that tests the wrong thing, is tautological, or mocks away what it claims to test, plus what you replaced it with.

Level 7, Fit It to the System.

Capability: You judge generated code in context, catch its local optimum divergences from your architecture and conventions, and actively refactor it to belong before merging.

Cluster: the model's window vs. your system; local optimum and its compounding entropy (duplicated utilities, layer violations, competing patterns, off convention naming); integration over acceptance; the volume temptation as the dominant long term cost; a coherent codebase produces better generations.

Teaching

Everything up to here judges a change in isolation; this level judges it in context, and context is exactly what the model lacks. Your assistant sees a window: the file, maybe a few neighbors, whatever you fed it. It does not see your architecture, your layering rules, your established abstractions, your hard won conventions, or the reasons behind any of them. So its output is a local optimum: a reasonable answer to the narrow problem, disconnected from the whole, and left unhardened it degrades the codebase in ways no single review catches but that compound relentlessly. It reimplements a utility you already have, because it couldn't see yours. It reaches through your layers, a database call straight from the controller, because it didn't know the layer existed. It introduces a third date library, a fourth error handling style, a competing state pattern, each locally fine and collectively entropy. It names things its way, not yours. The staff level review question is no longer "is this correct?" but "does this belong, does it sit at the right layer, reuse what exists, match our patterns, and leave the system more coherent rather than less?" Answering it needs system knowledge the model can't have, which is precisely why it's your job and not something a better prompt fully solves.

The discipline is active integration rather than passive acceptance: you refactor generated code to fit before you merge it, the way a good editor rewrites a competent but generic draft into the book's voice. You redirect it to the existing abstraction, collapse the duplicate, re layer the call, rename to the local convention, delete the dependency your codebase already makes unnecessary. This is where the volume temptation is most corrosive: AI makes it cheap to generate code that works and expensive feeling to make it fit, so the lazy path is to accept working but foreign code and let consistency rot, and across a team and a year, that rot is the dominant long term cost of AI assisted development. The staff engineer also thinks one level up: a codebase that is itself consistent, well factored, and legible produces better generated code, because now the model's window contains good patterns to imitate. Investing in the system's coherence pays back as higher quality output later. This level depends on everything below it, you fit code you've already read, verified, secured, and tested, and it's the bridge from hardening individual changes to shaping the environment they land in.

Prove it: Produce a fit to system pass on a generated change, identify every divergence from your architecture or conventions, refactor it to belong, write a short before/after note on what the un hardened version would have cost the codebase, and name one change to the codebase or its context files that would make the next generation fit better.

Level 8, Prompt and Context as Engineering Inputs.

Capability: You design the spec and context that drive generation as versioned engineering artifacts, and you know which defects to prevent in the input versus catch in the output.

Cluster: raising quality before code exists; the spec (requirements, edge cases, invariants, explicit constraints); context as source (neighboring code, interfaces, conventions, examples); committing context files as shared assets; push into input vs. keep for review; "what was missing from the input?"

Teaching

Every level so far hardens code after it exists; the leverage move is to raise its quality before it exists, by treating the inputs to generation as engineering artifacts you design rather than throwaway chat. The insight is that most of what you've been laboriously catching downstream, the wrong layer, the missing edge case, the foreign convention, the insecure default, is a predictable consequence of an underspecified prompt and an impoverished context window, and both are things you control. So you shape them deliberately. You give the model a real specification instead of a vague ask: the actual requirements, the edge cases that matter, the invariants it must preserve, the constraints it must respect ("use the existing Result type, no new dependencies, must be idempotent"). You feed it the relevant context, the neighboring code, the interface it must implement, the conventions file, the examples of how your team does this, so its output imitates your patterns instead of the internet's average. And you commit the durable parts of that context as files in the repository, the conventions doc, the architecture notes, the "how we write a handler here" example, the always load rules, so context engineering becomes a versioned, reviewed, team shared asset rather than something each engineer re improvises per session.

The deeper skill is knowing what to push into the input versus what to keep for the output review, because the two are complementary and neither replaces the other. A constraint the model can reliably follow ("return the existing error type," "don't add dependencies") belongs in the prompt, where it prevents the defect for free; a judgment the model can't be trusted to make (is this actually secure? does it truly fit?) stays in your review no matter how good the prompt was. The staff level framing is spec driven and iterative: when generated output is wrong, the first question is often not "how do I fix this code?" but "what was missing from the input that produced it?", and you improve the spec or the context so that whole class of error stops recurring, for you and for everyone sharing those files. This is genuine engineering: the prompt and the context are inputs to a system whose output you're accountable for, and designing them well is how you move from hardening one change at a time to lowering the defect rate at the source. Shared context files and shared guardrails are the two halves of making good output the default across a team.

Prove it: Redo a task whose first generation needed heavy hardening as an input design exercise, write the improved spec (requirements, edge cases, invariants, constraints), assemble the context, regenerate, and compare the hardening burden before vs. after; then extract the durable part into a committed context/conventions file and note which defect classes it prevents at the source versus which still need output review.

Level 9, Guardrails as Infrastructure.

Capability: You move every machine checkable defect into automated gates tuned for the failure profile of generated code, and you calibrate them so engineers use them instead of overriding them.

Cluster: why discipline doesn't scale to AI volume; the gate per defect family map (SAST, dependency/secret scanning, type/compile, coverage/mutation); designing the human gate (review policy, provenance, surfacing); signal to noise calibration; defense in layers plus production instrumentation.

Teaching

Personal discipline does not scale to the volume AI produces, and pretending it does is the central strategic error of AI assisted teams. When a handful of engineers can generate more code in a week than they could previously write in a quarter, manual line by line review, the floor of this whole course, becomes a bottleneck that either slows the team back down or, far more dangerously, gets skipped under pressure, quietly returning everyone to the plausibility trap at scale. The expert response is to move every check a machine can perform into automated infrastructure, reserving scarce human judgment for the checks that genuinely require it. That means a pipeline built with generated volume explicitly in mind: static analysis and linters tuned to the insecure pattern families from level 5; dependency and supply chain scanning that catches the hallucinated, malicious, deprecated, or vulnerable packages from level 4 before they reach the lockfile; secret scanning that blocks the inlined credential; strict type checking and compilation that turn a class of hallucinated APIs into build failures; coverage and mutation testing that expose the tautological suites from level 6. Every category of defect a gate can catch is a category that should never depend on a tired human noticing it in a 300 line diff.

What makes this expert level rather than "turn on the linters" is designing the guardrail system as a coherent whole against a specific threat model, the failure profile of generated code, and tuning it so it actually gets used. Guardrails so noisy that engineers routinely override them are worse than none, because they launder risk under a veneer of process; so you calibrate signal to noise, keep the gates fast enough not to be resented, and put the highest assurance checks where blast radius is highest. You also design the human gate deliberately: policy for which generated changes need heavier review, provenance and disclosure so reviewers know what they're looking at, and tooling that surfaces exactly the things, new dependencies, security sensitive diffs, large generated blocks, that warrant scrutiny. And you carry the layered defense truth from every security discipline: no single gate catches everything, so you budget layers by risk, assume things slip through, and instrument production to catch what the pipeline missed. This level folds the personal craft levels into machine form, the linter encodes your reading, the scanner your dependency check, the SAST rule your security lens, the coverage gate your test suspicion, and it's how a team makes hardening the default path rather than a heroic act.

Prove it: Design the guardrail pipeline for a real or hypothetical team, map each defect family from levels 2, 6 to the automated gate that catches it, specify where the human gate stays and why, and name one calibration choice (a noisy rule you'd tune, a high blast radius check you'd make blocking) that keeps engineers using the guardrails instead of overriding them.

Level 10, Leading a Team That Ships AI Assisted Code Safely.

Capability: You shape an organization's practice so velocity rises without the defect rate rising with it, holding the real tension, writing the norms down, modeling the discipline, and defending hardening time to leadership.

Cluster: velocity vs risk as a genuine tension, not a solved problem; the written norms (human merger owns it, comprehension before merge, "the AI wrote it" is no defense); modeling rigorous self review as the senior in the room; the pathologies (velocity metric distortion, skill atrophy, review rubber stamping); the business case for the sustainable speedup.

Teaching

The master no longer hardens only their own output; they shape the system so an entire team captures AI's speed without inheriting its failure modes, and the defining challenge is a genuine, unrelenting tension, not a solved problem. AI assisted development really does make teams faster, and that speed is real business value; it also really does multiply every defect family this course catalogs, and pretending either half away is malpractice. The leader's job is to hold both truths and design a practice that gets the velocity while containing the risk. That starts by making explicit and written what most teams leave dangerously implicit: the human who merges owns the code completely, regardless of what generated it; "the AI wrote it" is never an acceptable answer in a review or a postmortem; and comprehension, not generation, is the standard every merged change must meet. Written down, those norms are what stop the plausibility trap from becoming the team's silent default the first time a deadline gets tight.

The rest is the familiar architecture of engineering leadership pointed at this specific problem. You build a culture where reviewing generated code with rigor is the respected default rather than the friction everyone routes around, and you model it, visibly reading, questioning, and hardening AI output on your own changes, because juniors calibrate their diligence off the most senior person in the room, and a staff engineer who rubber stamps their own AI output teaches the whole team to do the same. You establish the guardrails of level 9 and the shared context files of level 8 as team infrastructure, so good output and reliable catching are the path of least resistance. You watch for the organization level pathologies the technology introduces: velocity metrics that reward volume and quietly punish the hardening time that prevents incidents; the skill atrophy of engineers who accept without understanding until they can no longer debug what they ship; the review process that has silently decayed into rubber stamping because the diffs got too large and too frequent. And you make the business case, to a leadership that has heard "AI makes us 10x faster," that the sustainable speedup is the one net of the incidents, breaches, and unmaintainable code debt that unhardened generation produces, that the team should be measured by whether it ships reliable software faster, not merely more code faster. This level folds every prior one, ownership, reading, verification, dependencies, security, testing, fit, input design, guardrails, into the design of an organization where shipping AI assisted code safely is the default, and the velocity is real because the defects it would have carried were caught by construction.

Prove it: Author a one page team standard for shipping AI assisted code, the written norms, the shared infrastructure (guardrail pipeline, context/convention files, review policy for generated changes), how you'll model rigorous self review as the senior in the room, the pathologies you'll watch for, and a short defense, to a leader who's heard "AI makes us 10x faster," of why hardening time is the price of the speedup being real.


Part 5. The Plausibility Trap.

Rung 1, The Plausibility Trap, You Own It the Moment You Accept It.
Fluent code is not correct code, and the moment you accept it, the gap between the two becomes your problem.

Tier: Beginner Lesson handle: Write a short statement, in your own words, of why fluent looking code earns no trust, plus a personal rule for the moment of acceptance, one sentence naming what "I own this now" will change about what you do before you hit Tab, paste, or merge AI output.

Intuition.

Imagine a stranger walks into your office wearing a tailored suit, speaking in your industry's jargon fluently, and handing you a signed report with charts, footnotes, and confident conclusions. Everything about the presentation says "trust me." Now imagine you learn, a beat later, that this stranger has never actually worked in your industry, they memorized the shape of a thousand reports and produced something that looks exactly like the reports that came before it, without necessarily getting the substance right this time. Would you sign off on their conclusions without checking the work? Most people wouldn't, once they knew. But most people, before they knew, already had.

That is what it feels like to review AI generated code for the first time and feel your guard go down. The suit is the syntax highlighting, the idiomatic naming, the tidy comments, the error handling that looks like the error handling you'd write yourself. The confidence is real, the model doesn't hedge, doesn't hesitate, doesn't flag its own uncertainty unless specifically asked to. And the trust you extend to it is borrowed from a lifetime of pattern matching: things that read like expert work usually were produced by an expert who thought it through. That pattern match has been reliable for your entire career, right up until the tool that breaks it arrived.

This is rung one because everything else in this ladder is a technique, and techniques only get applied by someone who has decided they're necessary. If you believe, even a little, even unconsciously, that fluent output is probably fine, you will skip the line by line read in rung 2, skim the tests in rung 3, wave through the design questions in rung 5. Every later rung assumes you've already made the mental move this rung is about: the assumption of doubt as your default posture toward anything a model hands you, no matter how good it looks. Skip this rung and the rest of the ladder is theater, a checklist you perform without believing you need it, which means you'll cut corners on it under deadline pressure, which is exactly when the corners matter most.

The stakes are not abstract. Production incidents, security disclosures, and the quiet accumulation of technical debt that nobody can explain a year later all trace back to the same originating moment: someone accepted output because it looked right, not because they had verified it was right. This lesson is about naming that moment and refusing to let it pass unexamined.

None of this is an argument against using the tools. A staff engineer who refuses to use an AI assistant on principle is trading one failure mode for another, slower output, no better verified, and a team that quietly routes around them. The point of rung one isn't to distrust the tool into uselessness; it's to relocate your trust to the right place. Trust the tool to accelerate drafting. Do not trust it to have verified the draft for you. Those are two different jobs, and only one of them was ever the model's to do.

Staff level engineers are, almost by definition, the people whose names carry weight when something ships under them, the person a VP asks "did you look at this" after an incident, the person whose review approval is treated as a real signal by the rest of the team. That weight is exactly what's at stake in this rung. Everything downstream of this ladder, the design judgment, the security instincts, the taste that took years to build, is worthless if it's applied selectively, only to the code you typed yourself, while a growing share of what ships was never actually reviewed with that same rigor because it arrived pre formatted and confident looking.

What's Actually Happening.

Fluency and correctness used to travel together, now they don't.

For as long as software has existed, the visible quality signals of code, clean formatting, sensible names, present comments, idiomatic structure, correlated with the invisible quality you actually cared about: does it work. That correlation existed because a human had to expend real effort to produce fluent looking code, and that same effort budget tended to also go toward getting the logic right. A sloppy looking function was a red flag precisely because whoever wrote it hadn't invested much care, and low care in presentation usually meant low care in substance too.

A language model breaks this correlation completely. It is optimized, through its training process, to produce output that resembles the fluent, well formatted, idiomatically correct code it saw the most of, regardless of whether the specific instance it generates for you right now is logically sound for your specific system, your specific data, your specific edge cases. Producing a beautiful looking wrong answer costs the model exactly the same as producing a beautiful looking right answer. There is no effort tax on fluency that also taxes correctness. Your quality heuristics, tuned over years on human produced code, are checking the wrong signal now, and they will keep failing silently until you consciously override them.

The model is a predictor, not a verifier.

It helps to be precise about what's actually happening under the hood, without turning this into a lecture on architecture. A model produces the next most probable token given everything before it and the patterns it absorbed during training. It has seen an enormous number of examples of code that looks like what you're asking for, validation functions, retry loops, auth middleware, database migrations, and it is very good at continuing in that style. What it is not doing, as a structural matter, is running your code against your database schema, checking your specific concurrency model, or confirming that the library version it just imported an API from is the one actually installed in your package.json. It has no privileged access to ground truth about your system unless that ground truth was in its context. Fluency tells you the output resembles correct code of this shape. It tells you nothing about whether this instance is correct for you.

Trust heuristics trained on the wrong population.

This is worth sitting with because it explains why smart, experienced engineers still fall into this trap. Your instinct for "this looks like it was written by someone who knew what they were doing" was trained on a population of artifacts, junior code, senior code, code review comments, compiler errors, where that instinct was reliable. You are now being shown artifacts from a different population, one that was specifically selected (by training and fine tuning) to score well against exactly the surface features your instinct checks. It's not that your instinct got worse. It's that the population it's being applied to changed underneath it, and nobody sent a memo.

This is also why seniority is not a protective factor here, and can even work against you. A junior engineer who doesn't yet trust their own code reading instincts is more likely to slow down and actually trace the logic. A senior engineer who has spent a decade calibrating "I can tell good code when I see it" walks in with a stronger, faster, more confident version of exactly the heuristic that no longer applies. Seniority earns you speed at reading human code. It does not automatically transfer to speed at reading model output, and assuming it does is its own version of the trap.

Ownership transfers at acceptance, not at authorship.

The organizational and legal reality here is simple and non negotiable: the moment you hit Tab to accept a suggestion, paste a generated block into your editor, or click merge on a PR, that code is authored by you as far as every downstream process is concerned. Code review comments land on you. Incident postmortems name you as the committer. Security audits trace the vulnerable line to your commit hash. "The AI wrote it" has never once been an accepted answer in a blameless postmortem, and it never will be, because the postmortem isn't asking who typed the characters, it's asking who was supposed to have verified them before they shipped. That person is whoever clicked accept.

This is not a moral judgment about AI tools; it's an operational fact about how accountability works in software teams. Accountability has to attach to someone, and it cannot attach to a tool with no employment relationship, no reputation at stake, and no ability to be asked "why did you ship this." By default, then, it attaches to you, and it attaches at the moment of acceptance, not at some later point where you promise yourself you'll go back and check.

"It compiles" is not "I have verified it".

The specific failure mode worth naming explicitly: letting "it compiles," "it ran once and looked fine," or "the linter is happy" stand in for the sentence "I have confirmed this does what I intend, including the cases I haven't tried yet." Compilation and type checking prove a narrow, valuable, but small thing, that the code is syntactically well formed and internally consistent by the rules of the type system. They prove nothing about whether the business logic matches your actual intent, whether the happy path you tested is the only path that will ever execute, or whether the elegant one liner the model produced quietly discards an error that used to propagate. A green checkmark from your build tooling is not the same claim as "I read this and I understand why it's right." Confusing the two is the plausibility trap's most common disguise.

This substitution is especially easy to make because it's not entirely wrong, a passing build really is evidence, just evidence of a much narrower claim than the one you're implicitly resting on. The type checker confirms that a function returns the shape of value it declares. It says nothing about whether that value is the CORRECT one for the inputs it will actually receive. A working demo confirms the one path you happened to exercise. It says nothing about the paths you didn't think to try. The danger isn't that these signals are worthless, it's that they're cheap, easy to obtain, and satisfying in a way that quietly discourages you from doing the harder, slower work of actually checking the logic.

The confidence tone is manufactured, not earned.

One more surface signal deserves its own callout because it's the most seductive of all: tone. A model doesn't say "I think this might work" or "you should double check the retry logic here" unless you specifically prompt it to hedge. By default it states its output the way a senior engineer states something they've triple checked, flat, declarative, no qualifiers. That confident tone is not a report of the model's internal certainty; language models don't have a calibrated sense of "how sure am I" that maps onto their phrasing the way a careful human's hedges do. A junior engineer who isn't sure will often tell you so, in their tone if not their words, a pause, a "I think," a "let me double check." The model has no equivalent tell. It will describe a subtly broken retry loop with exactly the same confident cadence as a correct one, and your ear, trained on humans whose confidence usually tracked their actual certainty, has no signal left to catch the difference. Confidence in the phrasing is evidence of nothing. Treat it as noise, not signal, every time.

The cost of skepticism now is cheap; the cost of skipping it is deferred and multiplied.

Skepticism has a bad reputation in fast moving teams because it feels like it costs speed today: five extra minutes to trace the logic, ten to write a test that would actually catch a regression, a moment of friction where you could have just shipped. Weigh that against what the alternative actually costs. An unverified assumption that turns out wrong doesn't disappear when you skip the check, it goes dormant in production until the input that trips it finally shows up, at which point the cost is no longer five minutes, it's an incident channel, a rollback, a postmortem, and the specific kind of trust erosion that happens when a team learns a teammate's merges aren't reliable. The five minutes were never optional; they were deferred, and deferred costs compound with interest. Rung one is, among other things, a bet that paying a small verification cost up front beats paying an unknown, larger cost later, and that bet is almost always correct once you've been burned by the alternative once.

This is also why "it saved me time" is an incomplete way to evaluate an AI assisted change. It saved you time at the drafting stage. Whether it saved the team net time overall depends entirely on whether the verification happened, an unverified fast draft that causes an incident two weeks later was never actually faster, it just moved the cost to a different ledger and let someone else, possibly you, pay it later with interest.

Wanting to distrust is a prerequisite skill, not a personality trait.

The good news buried in all of this: the fix for rung one isn't a technique you practice, it's a stance you adopt. Every later rung in this ladder, reading for comprehension, testing for correctness, checking design fit, hunting for security holes, is a tool that only gets picked up by someone who already believes the tool is needed. You cannot skip to rung 4's design review discipline while still operating on rung zero's assumption that fluent output is probably trustworthy. The order of this ladder is not arbitrary: this rung has to land first because it is the belief that makes every subsequent technique feel necessary rather than performative.

The Workflow (copy this).
Notice the moment before you accept. Before hitting Tab, pasting a block, or clicking merge, consciously register that a decision point exists. Most engineers accept AI suggestions on autopilot; the entire discipline of this rung collapses if this moment passes without your attention.
Ask "would I sign my name to this right now?" Not "does this look plausible", "if this shipped exactly as is and something went wrong, would I be comfortable explaining every line in a postmortem?" If the honest answer is no, you are not ready to accept.
Check whether time pressure is the reason you're tempted to skip step 2. If the honest answer to "would I sign my name to this" is "I don't know, I haven't looked closely enough to say," notice whether the reason you haven't looked closely is that you don't have time. That is the exact condition this whole rung exists for, the discipline has to hold especially hard when it's inconvenient, not only when it's easy.
Separate the fluency signal from the correctness question. Explicitly note, even just to yourself: "this reads well" is one observation. "This is correct for my system" is a completely different, unanswered question. Do not let satisfying the first stand in for answering the second.
Name what you have NOT verified. Before accepting, list, even mentally, what you have not yet confirmed: the edge cases, the library version, the concurrency assumptions, the error path. An unverified list is honest. A silent assumption of correctness is not.
Downgrade "it compiles" to its true weight. Treat a passing build or a clean lint as evidence of syntactic validity only. It is not evidence of logical correctness, security soundness, or fitness for your actual requirements. Say this to yourself explicitly if you have to.
Require a reason to trust, not an absence of a reason to distrust. Flip the default. Don't accept because nothing looks wrong, accept because you have a specific, articulable reason to believe it's right (you traced the logic, you ran it against a real case, you checked the doc for the API it calls). Absence of red flags is not presence of verification.
Accept ownership out loud, even if only to yourself. At the point of acceptance, mentally state: "this is now mine." This is not ceremony, it is the cognitive act that keeps every rung above this one from feeling optional.
Log the moment your instinct almost fooled you. The first few times fluent looking AI code turns out to be subtly wrong, write down what tricked you. This is how the instinct to distrust gets built, not from being told to distrust, but from personally cataloguing your own near misses.
Weigh the deferred cost, not just the immediate one. If you feel the pull to skip a step because of time pressure, explicitly compare the minutes you'd save now against the size of the incident you'd be risking later. This is the argument that wins against deadline pressure when willpower alone doesn't.

Produce the Artifact.

Fill this in for yourself, a personal statement plus a standing rule you can hold yourself to at every acceptance moment. This is the handle artifact for rung 1.

Keep this somewhere you'll actually see it again, pinned in your editor notes, top of your personal wiki, wherever you keep things you intend to actually reread. This is not a one time journaling exercise; it's the seed of the instinct the rest of this ladder builds on.

If you work on a team, consider sharing your acceptance rule with a teammate and asking to see theirs. The rule itself matters less than the fact that you've each made it explicit, an unstated norm ("we're all supposed to check AI output carefully") enforces nothing, while a named, personal rule that you've said out loud to another human is much harder to quietly abandon under deadline pressure.

Pitfalls.

Pitfall 1: Mistaking "it looks like my own style" for "I would have written this"

The tell: you accept a suggestion faster than you'd accept a colleague's PR because the naming conventions and formatting match your own habits, and the resemblance feels like a stamp of your own judgment already having been applied.

Fix: remind yourself the model is matching your style on purpose, it has your surrounding code as context. Stylistic mimicry is not evidence of logical agreement. Read it as if a stranger wrote it in your handwriting. The closer the resemblance to your own hand, the more deliberately you should slow down, because that's exactly the condition under which your guard is weakest.

Pitfall 2: Treating a clean compile as a correctness signal

The tell: you accept a large generated block, run tsc or the linter, see zero errors, and feel done.

Fix: explicitly ask the separate question, does this do what I intended, under the inputs I haven't tried? A clean compile answers a narrower question than the one that matters. Say the narrower question out loud if you have to, to stop yourself substituting it for the real one. A green build is a necessary condition, never a sufficient one.

Pitfall 3: Extending more trust to longer, more confident sounding output

The tell: a short suggestion gets a skeptical glance, but a 200 line function with thorough looking comments and a docstring gets accepted with barely a skim, because the sheer volume and polish reads as thoroughness.

Fix: invert the instinct. Longer, more confident output has more surface area for a subtle mistake to hide in, not less. Volume and polish are not proxies for having been checked, if anything, they should raise the bar for verification, not lower it. Scale the time you spend verifying with the size and blast radius of the change, not inversely with how thorough it looks.

Pitfall 4: Letting the first successful run stand in for verification

The tell: you run the code once, on the input you had sitting in front of you, it produces the expected output, and you consider the code verified.

Fix: one successful run on the input you already expected to work confirms the happy path you already knew about. It says nothing about the inputs you haven't tried. Ask explicitly what you have NOT tested before calling anything verified. Treat "it ran once" as the beginning of your verification, not the end of it.

Pitfall 5: Deferring the "own it" moment to "after I ship, if something breaks"

The tell: you tell yourself you'll go back and really check the logic later, once it's in front of real usage, and treat the merge itself as provisional.

Fix: there is no provisional merge. The moment code lands on the main branch, it is live in every practical sense that matters for accountability. "I'll verify it later" is a way of skipping rung one while feeling like you haven't. Verify before, not after. If you genuinely don't have time to verify before merging, that's a real signal worth acting on, it means you don't have time to ship this safely yet, not that verification can be scheduled for whenever is convenient.

Pitfall 6: Assuming this only applies to large, obviously risky changes

The tell: you apply full scrutiny to a big feature the AI generated, but wave through a "trivial" one line fix, a small config change, or a "just add a null check" suggestion without a second look.

Fix: the plausibility trap doesn't scale with line count, a single inverted condition or a wrong comparison operator in a "trivial" one liner can be just as costly as a bug buried in five hundred lines. Apply the same acceptance discipline regardless of size; reserve judgment about how DEEP the review needs to go for size, not whether it happens at all. Some of the worst production incidents on record trace to single character changes that everyone assumed were too small to warrant a second look.

Terms Used.
Plausibility trap: The failure mode of treating fluent, confident, well formatted AI output as evidence of its correctness, because human trust heuristics were built on a population of code where fluency and correctness were correlated.
Fluency: The surface quality of generated code, idiomatic style, sensible naming, present comments, clean formatting, which a model can produce independent of whether the underlying logic is correct for your system.
Next token predictor: A plain language description of what a language model structurally does, produce the statistically likely continuation given its training and your context, without a built in mechanism for verifying that continuation against your actual system's ground truth.
Acceptance moment: The specific point at which generated code becomes yours in every accountability bearing sense, hitting Tab, pasting a block, or merging a PR, regardless of who or what typed the original characters.
Ownership transfer: The organizational reality that authorship for accountability purposes attaches to whoever accepted code into the codebase, not to whoever or whatever produced the original draft.
Verification vs compilation: The distinction between "this is syntactically valid and internally consistent" (what a compiler or linter confirms) and "this does what I intend, including cases I haven't yet tried" (what only a human review confirms).
Trust heuristic: A learned, usually unconscious shortcut for judging quality from surface signals, here, specifically the outdated heuristic that professional looking code was produced by someone who thought it through.
Deferred cost: A cost that isn't paid at the moment a shortcut is taken but is postponed to a later, usually less convenient and more expensive, moment, the incident, the rollback, the postmortem that a skipped verification step eventually produces.
Confidence tone: The flat, declarative, unhedged phrasing a model defaults to regardless of the actual reliability of its output, a surface feature that carries no information about correctness and should not be read as a calibrated signal of certainty.
Blast radius: The scope of what a given change can affect if it's wrong, how many users, how much data, how reversible the failure is, used here as the variable that should scale how much verification a change gets, independent of how large or polished it looks.

Going Deeper.

Read: Find one piece of AI generated code you or a teammate accepted in the last month with minimal scrutiny, something that "looked fine." Reread it now with the specific question: what would I have needed to check to actually verify this, and did I check it? If you can't find a candidate, that itself is worth noticing, either your team already has strong verification habits, or nobody is tracking acceptance closely enough to remember which lines came from a model in the first place.

Practice: For one full day, before accepting any AI suggestion, autocomplete, chat generated block, or full PR, pause and say the acceptance rule you wrote in the artifact above, out loud or in your head, every single time. Notice how often you were about to skip it.

Practice: At the end of a week, tally how many times you caught yourself about to accept something on fluency alone versus how many times you actually traced the logic first. This isn't about hitting a perfect ratio, it's about having a number at all, instead of a vague sense that you're "pretty careful."

Practice: Take a generated function you're about to accept and rewrite its comments and confident tone into hedged, first draft language, "I think this handles the empty case, but I haven't checked" instead of a flat assertion. Read it again in that voice. Notice whether your willingness to accept it changes even though the code itself hasn't. If it does, you've been trusting the tone, not the logic.

Bridge to Rung 2: Believing you need to distrust fluent output is necessary but not sufficient, you also need a concrete gate that operationalizes that distrust before code ever gets a chance to run. Rung 2, "Read Before You Run, Never Accept Code You Can't Explain," introduces line by line comprehension as that gate: the non negotiable rule that if you cannot explain, in your own words, what every line of a suggestion does and why, you are not permitted to accept it, no matter how confident it looks or how much time pressure you're under.

This rung gave you the belief. The next one gives you the mechanism.


Part 6. Read Before You Run.

Rung 2, Read Before You Run, Never Accept Code You Can't Explain.
If you cannot explain a line to another engineer, you cannot accept it, no matter how confident the model sounded writing it.

Tier: Beginner Lesson handle: A line by line reading of a real AI generated change of at least 30 lines: every nontrivial line annotated with what it does and why, every line you couldn't fully explain on first read flagged, a resolution for each flag (read until understood / verified independently / rejected), and one construct or API you had to go learn before you'd accept it.

Intuition.

Imagine you're a notary. Someone slides a stack of documents across the desk and asks you to stamp them. Your stamp means something, it means you attest that you read this, you understand what it obligates the signer to, and you'd testify to its contents under oath. A notary who stamps documents because they're formatted nicely, because the person handing them over seemed trustworthy, or because skimming the first paragraph felt sufficient, is not doing the job of a notary. They're doing the job of a rubber stamp.

Every time you accept a block of AI generated code into your codebase, you are notarizing it. Your name goes on the commit. Your review, if you're the only reviewer, is the last check before it runs in production. The stamp means "I read this, I understand it, I'd defend it." If you accept code because it compiled, because the tests happened to pass, or because it looks like the kind of code that solves this problem, you're rubber stamping, not reviewing, and the first time anyone actually reads the code with intent is when it's already on fire in production.

This is rung 2 because it's the first HOW after rung 1's WHY, and it's deceptively simple to state: don't accept what you can't explain. Under a deadline, with a model that writes fluent, confident, plausible looking code in two seconds, this simple rule is astonishingly hard to hold onto. The model's code doesn't look uncertain. It doesn't hedge. It reads exactly like code written by someone who knew what they were doing, because it was trained on code written by people who knew what they were doing. That fluency is precisely what makes it dangerous to skim.

Reading generated code is not the same skill as reading a human colleague's code, and it's for sure not the same skill as writing code yourself. A human colleague's code carries humantells: a sloppy patch under deadline pressure looks sloppy, a rushed fix has rushed looking edges. Generated code doesn't carry those tells. It carries a different, more dangerous defect signature, the model will invert a boundary condition while keeping the surrounding structure impeccable, call a function argument that has never existed in this codebase, handle four cases with real elegance and quietly drop the fifth, or reach for a plausible sounding default that is wrong only for the one input that matters. None of these announce themselves. You find them the same way a notary finds the buried clause: by reading every word, tracing what it actually says, not by trusting how professional the document looks.

What's Actually Happening.

The comprehension gate, stated precisely.

For every line of code you're about to accept, merge, commit, or hand off as "done", you must be able to answer three questions to another engineer's satisfaction: what does this line do, why is it here, and what happens if the input is unusual? If you cannot answer all three, you do not accept the line yet. Not "accept it and go back later." Not accepted at all. This is a gate, not a suggestion, and gates that can be silently bypassed under time pressure aren't gates.

Notice this rule says nothing about who wrote the code. It applies exactly as hard to code the model wrote as to code you wrote yourself at 2am and don't fully remember. The test is comprehension right now, not authorship or intent.

There's a temptation to treat this gate as something you satisfy once, retroactively, after the code has already shipped, "I'll go back and understand it if it breaks." That inverts the order the gate is supposed to enforce. The whole value of reading before you run is that it catches the defect before it has a chance to run in front of a user. Understanding code after it has already failed in production is still useful, but it's a different activity entirely, that's debugging, not review, and it costs an incident to obtain the same understanding you could have gotten for free by reading first.

Comprehension is not confidence.

The most common failure at this rung isn't laziness, it's a subtle self deception. You read a block, it makes intuitive sense, it "feels right" for the problem, and you move on. That feeling is not comprehension. Comprehension means you could redraw the control flow from memory, state what each variable holds at each point, and name the specific condition under which each branch fires. If you can only say "yeah, that looks like it validates the input", you have a vibe, not an explanation. Vibes are exactly what the model is good at producing and exactly what you must not accept in their place.

The model's defect signature is different from a human's.

Four patterns show up again and again in generated code, and none of them look wrong on a skim:
Confident use of things that don't exist. A method on an object that isn't in this version of the library. A config key that was renamed two releases ago. A helper function the model invented because it's the kind of helper a codebase like this should have.
Inverted boundaries with perfect surrounding structure. where it should be, a check for null where the actual failure mode is an empty string, an inclusive range treated as exclusive. The scaffolding around the bug is often the cleanest part of the block.
N 1 case handling. Four cases handled beautifully, the fifth silently falling through to a default, or not handled at all, often because the fifth case wasn't in the prompt and the model optimized for what it was asked rather than what's actually possible.
Plausible but wrong defaults. A timeout value, a retry count, a rounding mode, a currency assumption, something that is reasonable sounding in general and simply incorrect for this system, and that only bites on the input nobody tried in the demo.

A one character boundary error hiding inside otherwise flawless looking code.

You don't spot these by looking for bugs. You spot them by reading with intent, tracing what each line actually does to actual values, rather than pattern matching "this looks like validation" and moving on.

Notice also that none of these four patterns require you to be a stronger engineer than the model to catch. They require you to be a slower one, to actually trace the specific values through the specific branches, on purpose, instead of trusting your first impression of the shape of the code. That's a discipline, not a talent, and it's the discipline this whole rung is built around.

Explaining the code and verifying the explanation are two different acts.

When a block is dense enough that you genuinely can't parse it standalone, it's legitimate to ask the model to explain it. But the model's explanation is generated text too, produced by the same process that may have produced the bug, it is not a ground truth, it's a second draft that can be just as confidently wrong as the first. Asking "explain this" and accepting the answer at face value is not verification, it's outsourcing the gate to the thing the gate exists to check. Read the explanation, then verify it independently: trace the code yourself against the claim, check the referenced API against real docs or real source, or run the specific case the explanation claims is handled. Only once your own trace agrees with the explanation does the explanation count for anything.

Unfamiliar constructs are a debt, not a shortcut.

Generated code will sometimes use a language feature, library idiom, or API you don't personally know, a functional combinator you've never reached for, a framework hook whose lifecycle you haven't internalized, a standard library function with sharp corners you've never hit. Accepting that code without learning the construct first means you've imported a piece of the system you cannot maintain, cannot debug when it breaks, and cannot reason about the security implications of. This isn't a purity rule, it's practical: six months from now, when this code needs to change and you're the one changing it, "I never actually learned what this does" is not a place you want to be standing. Treat every unfamiliar construct the model reaches for as a small, mandatory side quest: look it up, understand its actual contract, then decide whether it belongs here.

This is also where the model's plausibility becomes a genuine liability rather than just a convenience. Because it writes unfamiliar constructs with the same fluent confidence it writes familiar ones, there's no signal in the prose to tell you "this part is riskier, look closer." The only way to know which constructs are the ones you actually understand is to check your own knowledge against each one, deliberately, rather than let the model's uniform confidence stand in for your own.

Volume is the enemy of comprehension.

It is trivially easy to ask for, and receive, a 300 line change that you would never have attempted by hand in one sitting. The model will produce it instantly and it will look coherent end to end. But your comprehension budget doesn't scale with the model's output speed, you can read carefully at roughly the same pace you always could. A large accepted diff is either a diff you didn't actually read line by line, or a diff that ate your entire day. Neither is sustainable. The discipline that keeps this rung practical is keeping generated changes small enough that a full line by line read is actually feasible in the time you have, and treating "this suggestion is large enough that I'm tempted to skim it" as a signal to break the request into smaller pieces, not a signal to skim faster.

This rung is the floor everything else stands on.

Every later rung, verifying against intent, adversarial testing, security review, design critique, assumes you already did this. You cannot verify that code does what you asked if you never established what it actually does. You cannot adversarially test logic you haven't traced. Skipping this rung under deadline pressure doesn't just risk one bug slipping through; it silently invalidates every review step you think you're doing after it.

The Workflow (copy this).
Before reading, size the change. If it's more than you can read line by line in one sitting, ask for it in smaller pieces before you start. Don't try to speed read a 300 line block instead.
Read every nontrivial line, in execution order. Not diff order, not top to bottom of the file order if that's not how it runs, the order the program actually executes. Annotate as you go: what does this line do, why is it here.
At each line, ask the unusual input question. What happens here if the input is empty, null, huge, negative, or malformed? If you don't know, that's a flag, not a pass.
Flag anything you cannot fully explain on first read. Don't wave it through because the rest of the block reads cleanly. One unexplained line is enough to hold the whole block.
For each flag, do one of three things, and record which: read until you genuinely understand it, ask the model to explain and then verify that explanation independently against the actual code or docs, or reject the line and take a different approach.
Look up every unfamiliar construct or API before accepting code that uses it. Confirm it does what the code assumes it does, in the version you're actually running.
Restate the whole block from memory, out loud or in writing, to a colleague or to yourself. If you can't restate the control flow and the purpose of each variable without looking back at the code, you don't have comprehension yet, go back to step 2.
Only after every flag is resolved, accept the block. "Accept" means you'd defend every line of it under questioning, not that it compiled and the demo worked.
Carry forward what you learned. Any new construct, API, or gotcha you had to learn to clear this gate goes in your own notes, it will show up again.

Produce the Artifact.

Pitfalls.

Pitfall 1: Skimming for "does this look like it solves the problem"

The tell: you read the block once, it feels like it addresses the ask, and you move on without being able to state what any specific line does to specific values.

Fix: force the three question gate per line, what, why, unusual input, before moving to the next line. If you can't answer, you're skimming, not reading.

Pitfall 2: Accepting the model's self explanation at face value

The tell: you ask "what does this do?", get an answer that sounds coherent, and stop there without tracing the code yourself.

Fix: treat the explanation as a claim to verify, not a fact. Trace the actual code against it, or run the specific case it claims is handled, before it counts as understood.

Pitfall 3: Accepting an unfamiliar API because "it probably works, the tests pass"

The tell: you notice a method or function you don't recognize, decide it's probably fine since nothing crashed, and move on without looking it up.

Fix: look it up before accepting the line. Confirm its real contract in the version you're running. Passing tests confirm the paths the tests cover, not that you understand the construct.

Pitfall 4: Requesting and accepting changes too large to actually read

The tell: you ask for a sweeping change, get 300 coherent looking lines back, and find yourself tempted to spot check rather than read every line.

Fix: treat "I'm tempted to skim this" as a hard stop. Break the request into pieces small enough to read completely, and re request.

Pitfall 5: Letting the fifth case go unchecked because the first four look great

The tell: the block handles several cases cleanly and confidently, so you assume the coverage is complete without enumerating what cases actually exist.

Fix: before reading the block's handling, independently list every case the input space actually contains. Then check the block against your list, not against how thorough it feels.

Pitfall 6: Treating "I could explain the gist" as passing the gate

The tell: you can describe roughly what a block is for, but not the specific branch conditions, not what happens on empty or null input, not what each intermediate variable holds.

Fix: use the restate from memory step literally, say it out loud or write it down without looking at the code. Vague gist level understanding fails this test every time it's actually applied.

Terms Used.
Comprehension gate: The rule that no line of code is accepted until you can state what it does, why it's here, and what happens on unusual input. A gate, not a best effort guideline, it either holds or it doesn't.
Defect signature: The characteristic pattern of mistakes a given source of code tends to produce. The model's defect signature (confident nonexistent APIs, inverted boundaries in clean looking code, N 1 case coverage, plausible wrong defaults) differs from a human colleague's, which is why reading generated code is a distinct skill.
Independent verification: Confirming a claim, the model's explanation of its own code, in particular, against a source other than the claim itself: tracing the actual code, checking real documentation, or running the case in question.
Execution order: The order lines actually run in when the program executes, as opposed to the order they appear in a file or diff. Reading in execution order is what lets you actually trace what a block does.
N 1 case handling: A defect pattern where a block handles most of the cases in an input space well and silently omits or mishandles the last one, often the case that wasn't explicit in the prompt.
Comprehension budget: The practical limit on how much code a person can genuinely read and understand carefully in a given sitting. It does not scale with how fast the model can produce code, which is why large generated diffs are a structural risk.
Rubber stamping: Accepting code because it compiles, passes tests, or looks plausible, without the reviewer actually being able to explain what it does. The behavior this rung exists to prevent.

Going Deeper.

Read: Pull a real AI generated change of at least 30 lines from your own recent work, one you accepted without a full read at the time. Do the line by line reading now, cold, using the workflow above. Compare what you find against what you remember "feeling confident about" when you first accepted it.

Practice: Next time a model hands you a block using a construct or API you don't recognize, stop before you even judge whether the code is correct. Go look up the construct's real contract first. Notice how often your read of the surrounding code changes once you actually know what that one piece does.

Practice: Time yourself doing a genuine line by line read of a 30 line block, annotating as you go. Use that number as your honest comprehension rate. Next time you're tempted to accept a much larger change in the same sitting, do the math on how long a real read would take, and decide whether you actually have that time, or whether you're about to skip the gate without admitting it.

Bridge to Rung 3: Reading tells you what the code says, line by line, you now know exactly what it does. It does not yet tell you whether that's what you actually wanted, or whether it does anything extra you didn't ask for. Rung 3, "Verify Against Intent, Does It Do What You Asked, and Only That," picks up from here and requires you to stop reading and start running: exercising the code adversarially against the stated intent, not just tracing it on the page.


Part 7. Verify Against Intent.

Rung 3, Verify Against Intent, Does It Do What You Asked, and Only That.
Reading tells you what the code says. This rung asks whether that's what you wanted, and whether it quietly does more.

Tier: Novice Lesson handle: Take a real generated change, write the one sentence statement of what it should do, list what it ACTUALLY does including unrequested side effects, then exercise it on at least five inputs the prompt didn't obviously cover, with at least one defect or drift you found by running rather than reading.

Intuition.

You hire a contractor to build a deck. You come home and there's a deck. It looks fine. Boards are level, the railing is solid, the stain matches the house. You pay the invoice.

Three weeks later you notice the contractor also rerouted a drainage pipe that was in the way, and didn't tell you, and didn't do it to code. Nobody asked for that. It wasn't in the estimate. It was a byproduct of them solving the problem they thought you had, and it was invisible until the ground around your foundation started staying wet.

That's the gap this rung lives in. The model optimizes to satisfy the surface of your prompt, not your intent, and the two are not the same thing, even when the output looks confident and complete. You asked it to "validate the email and save the user." It did. It also lowercased the name field nobody asked to normalize, swallowed the database error into a log line instead of surfacing it, and returned success on a duplicate insert because the catch block was written to be forgiving. All of that is plausible. None of it was requested. You will not find any of it by reading the diff and nodding along, because the diff reads clean, every line does something reasonable looking. You only find it by holding the code up against a precise statement of what you actually asked for and checking both directions: does it do that, and does it do only that.

Rung 2 taught you to read for correctness, trace the path, hunt the edges, don't trust tests that exist without reading them. This rung asks a question one level up, and it's a question specific to generated code in a way it usually isn't for human PRs: with a human author, the reviewer and the requester are different people, so the requester's intent gets checked almost automatically, in the PR description, in the standup, in the Slack thread arguing about scope. With generated code, you are frequently both the author and the reviewer, you wrote the prompt, the model wrote the code, and nobody else is in the loop to ask "wait, is this what you meant?" You have to manufacture that outside perspective on purpose, because nothing else is going to supply it.

Notice, too, that "verify against intent" has two halves, and most people only ever check one. The first half, does it do what I asked, feels natural, because it's the same instinct as checking a receipt against an order. The second half, does it do only that, has no equivalent instinct, because nothing in ordinary experience trains you to go looking for a favor you didn't ask for. That asymmetry is exactly why this rung exists as its own step rather than folding into correctness review: the missing half is the one nobody checks by default, and it's the one that produces the silent scope creep, the quietly added side effect, the "helpful" behavior that becomes a liability the moment someone downstream depends on it without knowing it was never a real requirement.

What's Actually Happening.

State intent before you judge anything.

Before you read a single line of the diff, write one sentence: what is this change supposed to do? Not "improve the signup flow", that's a vibe, not a contract. "Validate that the submitted email is a syntactically valid address and, if so, insert a new user row; reject and return an error otherwise." That sentence is your reference point for everything that follows. Every subsequent judgment, is this line correct, is this side effect acceptable, did the model finish the job, gets checked against that sentence, not against whether the code looks like something a competent person would write.

If you can't compress your intent into one sentence, that's a signal you didn't have a precise ask in the first place, and the model filled the ambiguity with its own assumptions. That's worth noticing now, not after you've shipped it.

Check the positive half: does it do what you asked, entirely.

This includes the parts you implied but didn't spell out. If you said "validate the email," did you mean reject empty strings? Reject strings with no? Reject strings that are technically RFC valid but obviously fake? The model made a choice about where that line falls, and it made it silently. Read the validation logic and ask, specifically, what class of input it accepts and rejects, then compare that to what you actually needed, not what you literally typed.

This is also where partial completion hides. A model asked to "add retry logic with exponential backoff" might add the retry loop but skip the cap on total attempts, or add backoff but forget jitter, or handle the retry but not reset state between attempts. Each of those is a case where the code does some of what you asked, in a way that looks finished. Verifying against intent means checking the whole sentence, not just the headline noun.

Check the negative half: does it do ONLY that.

This is the half most reviewers skip, because it requires looking for things that aren't advertised anywhere. Read every line of the diff and ask, for each one: is this necessary to satisfy the stated intent, or is it something extra? Extra things are not automatically bad, sometimes a model adds a genuinely useful guard you'd have wanted anyway. But you need to notice it and make a decision about it, rather than let it ride in silently.

Common unrequested extras: normalizing or reformatting data nobody asked to normalize, adding logging that writes PII to a log stream, expanding the scope of an update ("save the user" turns into "save the user and touch their updated at on every related record"), loosening or tightening a permission check as a side effect of refactoring the function it lived in, or catching an error more broadly than the one you were worried about and silently absorbing failures you needed to see.

Every extra line here is individually plausible; none of them were asked for, and the diff reads clean.

Run it, adversarially, reading is not enough.

Generated code is frequently correct on the exact example implied by your prompt and wrong just outside it, because the model pattern matched the common case and stopped there. This is different from tracing the happy path in your head, which is a reading exercise. You need to actually execute the code against inputs the prompt didn't obviously cover: the empty input, the null, the boundary value, the duplicate submission, the concurrent call, the malformed payload, the input that's technically valid but weird (a name that's just emoji, a quantity of zero, a date in the future). Watch what the code actually does, not what it appears to promise by looking clean.

Where the logic is nontrivial, branching, async ordering, anything stateful, don't trust your own mental trace either. Add a probe, step through it, or write a throwaway script that calls the function directly. Code that reads correct and runs wrong is exactly the profile of generated code: it's fluent, it's well formatted, and it was never actually executed by anything with judgment before it landed in your diff.

Watch for intent drift across a long generation.

On short generations, the model's output usually stays anchored to what you asked. On long ones, several helper functions deep, a chain of "now also handle X" follow ups, the output can drift. It starts on target and, a few functions in, quietly starts solving an adjacent problem instead of the one you posed. A function named validateAndSave that started as a straightforward guard then insert might, three iterations later, have grown a caching layer, a notification side effect, and a subtly different validation rule than the one you specified at the start, none of it flagged, because each individual step looked like a reasonable continuation of the last.

The fix isn't to distrust every long generation from scratch. It's to re state your one sentence intent periodically and re check the whole function against it, not just the newest diff, because drift compounds silently and the diff view only ever shows you the delta, not the accumulated distance from where you started.

Distinguish "wrong" from "not what I asked, but fine".

Not every deviation from your literal prompt is a defect. Sometimes the model makes a reasonable judgment call in an area you genuinely didn't specify, and that judgment call is fine, maybe even better than what you'd have written. The discipline here isn't "reject anything not explicitly requested." It's "notice everything not explicitly requested, and make a conscious decision about each one." The failure mode this rung guards against is the silent pass, the unrequested behavior slipping through unnoticed, not the deliberate acceptance of a reasonable addition.

A useful test: if this extra behavior surprised the next engineer who reads the code, or surprised you, three months from now, debugging a downstream issue caused by it, that's a signal it needed a conscious decision, even if the decision ends up being "keep it, it's fine, and now it's documented." The problem was never that the model added something extra. The problem is when nobody ever noticed it was extra.

The Workflow (copy this).
Write the one sentence intent statement before reading the code. Precise enough that you could check any line of the diff against it and get a yes/no answer.
Read the diff once, straight through, without judging yet. You're building a map of what the code actually does, not evaluating it.
List every behavior the code exhibits, not just the ones tied to your intent sentence. Include side effects, logging, error handling, formatting changes, everything.
Sort that list into two piles: matches intent, and doesn't. For the "doesn't" pile, further sort into "harmless extra I'm fine with" and "unrequested scope I need to fix or flag."
Check the positive half in full, including the implied parts of your ask that you didn't spell out explicitly. Don't let "it validates emails" pass without asking what counts as valid.
Design at least five adversarial inputs the prompt didn't obviously cover, empty, null, boundary, duplicate, hostile/malformed, before you run anything.
Actually run the code against those five inputs and record the observed behavior. Not what you expect it to do, what it does.
If the generation was long or multi step, re check the whole function against your original intent sentence, not just the latest diff. Look for drift, not just local correctness.
Write down every defect or drift you found, and separate "code is wrong" from "code does something I didn't ask for but is acceptable." Fix the former; make a deliberate call on the latter.

Produce the Artifact.

Pitfalls.

Pitfall 1: Judging the code before writing the intent sentence

The tell: you start reading the diff, form an impression ("this looks reasonable"), and only afterward try to articulate what it was supposed to do, at which point your intent statement quietly bends to match whatever the code already does.

Fix: write the sentence first, on its own, before you look at the implementation. If you can't write it without peeking at the code, that's a signal your original ask was underspecified, fix the ask, don't retrofit the intent.

Pitfall 2: Checking only the positive half

The tell: you confirm the code does what you asked and stop there. You never asked "and does it do anything else?", so a normalization step, an extra log line, or a broadened scope rides through unexamined.

Fix: make listing every behavior (not just the requested one) a mandatory step, separate from checking whether the requested behavior is present. Two passes, not one.

Pitfall 3: Trusting that it "looks done" instead of running it

The tell: the code reads cleanly, has sensible names, handles the case in your head that matches the prompt, so you approve without executing anything.

Fix: treat reading and running as two separate, both mandatory steps. Design the five adversarial inputs before you look at how confident the code looks, confidence in the reading is not evidence of correctness in the running.

Pitfall 4: Only testing the inputs the prompt obviously implied

The tell: your "adversarial" inputs turn out to be minor variations of the exact example in your prompt, you tested a valid email and an invalid email, both of which the model clearly optimized for, and called it verified.

Fix: deliberately pick inputs the prompt did NOT gesture at, concurrency, duplicates, malformed but technically parseable data, zero and negative and very large values. If your test list could have been guessed from the prompt text alone, it isn't adversarial.

Pitfall 5: Missing drift across a long, iterative generation

The tell: you reviewed each incremental diff as it came and each one looked like a reasonable next step, but you never went back and checked the accumulated function against your very first intent statement, and three iterations in, it's solving a different problem than the one you started with.

Fix: on any multi step generation, periodically re read the whole artifact against the original one sentence intent, not just the latest delta. Drift is invisible in diffs; it's only visible against the original goal.

Pitfall 6: Treating every unrequested extra as automatically acceptable OR automatically a bug

The tell: either you wave off every extra behavior with "eh, it's probably fine," or you reflexively rip out anything you didn't explicitly ask for, including genuinely reasonable additions.

Fix: force a conscious decision on every item in the "extras" pile, harmless and fine, needs a fix, or needs a flag, rather than defaulting to blanket acceptance or blanket rejection. The goal is deliberate judgment, not a reflex in either direction.

Terms Used.
Intent statement: A single precise sentence describing what a change is supposed to do, written before judging the implementation. The reference point every subsequent check is measured against.
Positive verification: Confirming the code does everything the stated intent requires, including the implied parts of the ask that weren't spelled out explicitly.
Negative verification: Confirming the code does only what the stated intent requires, surfacing unrequested side effects, scope expansion, or behavior changes that weren't asked for.
Unrequested extra: A behavior present in generated code that wasn't part of the stated intent. Not automatically a defect, but it must be noticed and consciously accepted or rejected, not silently allowed to pass.
Intent drift: The tendency of a long or multi step generation to gradually solve a problem adjacent to, but subtly different from, the one originally posed, each individual step looking reasonable while the cumulative distance from the original ask grows unnoticed.
Adversarial input: A test input deliberately chosen because the prompt did not obviously anticipate it, empty, null, boundary, duplicate, concurrent, or malformed, used to surface behavior the model didn't optimize for.
Pattern matched correctness: The tendency of generated code to be correct on the example implied by the prompt and wrong just outside it, because the model weighted the common case heavily and the edge case lightly or not at all.
Author reviewer collapse: The condition, unique to working with generated code, where the same person who wrote the prompt also reviews the output, removing the natural check a second human reviewer would normally provide, and requiring the reviewer to deliberately manufacture that outside perspective.

Going Deeper.

Read: Pull a real piece of generated code you accepted recently, from this week if possible, while you can still remember what you actually asked for. Write the one sentence intent statement cold, without looking at the code. Then do the full behavior list. See how many unrequested extras turn up that you didn't notice the first time.

Practice: Take a generated change with any nontrivial branching or async logic. Design five adversarial inputs before you run anything, then actually execute the code against each one and record the observed behavior next to what you expected. Do this even when you're confident the code is correct, the point of the exercise is calibrating how often your confidence is wrong, not confirming that it's usually right.

Bridge to Rung 4: Verifying against intent assumes the code you're checking is at least built out of real, existing pieces, real functions, real libraries, real APIs that exist and behave as documented. Rung 4, "Hallucinations and the Dependency Surface," breaks that assumption: it covers the class of defect where the model fabricates an API that doesn't exist, imports a package that was never published (or worse, one that a malicious actor registered anticipating the hallucination), or calls a real library at the wrong version with the wrong signature. You can verify intent perfectly and still ship a supply chain risk if you never checked whether the dependency surface itself is real.


Part 8. Hallucinations And The Dependency Surface.

Rung 4, Hallucinations and the Dependency Surface.
The model doesn't know what it doesn't know, and it will never tell you. It will just write the fabrication with total confidence.

Tier: Novice Lesson handle: Take a generated change that adds or uses at least one dependency or unfamiliar API and produce a dependency verification pass, for each new package, confirm and record that it is real / maintained / correctly versioned / license checked (naming how you verified provenance), flag any hallucinated or deprecated API you found by checking the real docs, and write the one dependency you would reject and the in house or vetted alternative you'd use instead.

Intuition.

Picture a contractor who has built a thousand houses and can describe, in perfect confident detail, exactly where the load bearing wall goes in house number 1,001, before ever seeing the blueprint. Most of the time he's right, because houses rhyme. But every so often the client's house has a room that doesn't exist in any house he's built before, and he describes its wiring anyway, in the same confident voice, because confidence was never gated on whether the room was real.

That's what a language model does with your APIs and your dependencies. It has seen an enormous number of codebases that call fs.readFileSync, that import lodash, that configure a retry policy with a field called maxRetries. When you ask it to write code that needs a retry policy, it will produce a plausible shaped call, sometimes to the API that actually exists, sometimes to the API that should exist by the naming logic of every library like it, whether or not this particular library actually has it. The model cannot distinguish, from the inside, between "I recall this" and "this is what a thing like this is usually called." Both feel the same to it. Both come out with identical confidence.

This is why hallucination in code is a different animal from hallucination in prose. A fabricated historical date just sits there, wrong, waiting for a fact checker. A fabricated API call runs. In a dynamically typed language it doesn't even fail at compile time, it fails at 2am in production when that code path finally executes, or it fails silently by returning undefined and being coerced into something that looks like success. And a fabricated package name doesn't just fail, it opens a door, because the internet has learned to watch for exactly this pattern and pre stock it with malware. Rung 4 is about developing the reflex that treats every unfamiliar API and every new dependency in generated code as unverified until you've checked it against reality, not against how confident the model sounded.

What's Actually Happening.

The fabricated API is the mild case, and it still bites.

The most common hallucination shape is small: an extra argument to a function, a config key that isn't in the real schema, a return field that isn't actually on the response object, a method that exists on a sibling class but not this one. The model isn't inventing nonsense, it's pattern completing from everything it's seen that rhymes with your library. axios has timeout; this HTTP client probably does too, right? Sometimes yes, sometimes no. The code reads perfectly naturally either way, because "plausible" is exactly what the model is optimized to produce.

Why this survives review and even survives running.

A fabricated API often survives a human read through because it looks exactly like real code should look, same casing conventions, same argument order, same vibe as everything else in the file. In statically typed languages the compiler catches a lot of this for free (that's one more reason type systems earn their keep with AI generated code, see the type system rungs later in this guide). In dynamically typed languages, nothing stops you: the call just returns undefined, or throws a TypeError three call frames away from where the mistake actually lives, or, worst case, succeeds silently on a code path that never gets meaningfully exercised until the day it matters.

The hallucinated dependency turns a mistake into an attack surface.

The more dangerous shape: the model doesn't misuse a real package, it invents one, a name that sounds exactly like something that should exist (, whatever your ecosystem's naming conventions would predict). This isn't a hypothetical academic risk. Researchers have shown LLMs hallucinate non existent package names at meaningful and repeatable rates, the same fake name comes up across many prompts and many models, because it's the statistically obvious name for the thing being described.

Slopsquatting: attackers are already fishing exactly here.

Attackers read the same research you do. They have enumerated the package names models commonly hallucinate and pre registered malicious packages under those exact names on public registries, a technique with its own name now, "slopsquatting," a cousin of old school typosquatting except the typo is made by the AI instead of a tired human's fingers. The payload is whatever the attacker wants: credential exfiltration, a reverse shell, a supply chain implant that rides along in your build for months before anyone notices. An engineer who copies the model's suggestion straight into a terminal has just asked a stranger's package to run arbitrary code inside their build, with zero verification in between.
reads like a real package name by naming convention alone, it is exactly the shape of name a registry lookup would need to confirm or reject before this diff is merged.

The absolute rule this rung exists to install.

Never install a dependency the model suggested without independently confirming it is the real, intended, actively maintained package first. Not "it showed up in the completion, so it must be fine." Confirm it exists on the registry you think it's on, confirm the name matches what you actually intended (not a near miss), confirm it has a real maintenance history, a real repository, real download numbers, before it ever touches your lockfile. This is not paranoia calibrated to a rare event, it is calibrated to a documented, actively exploited attack class with your name on the target list the moment you paste code without checking.

Training cutoff drift is the quiet cousin of fabrication.

Even when the package is real, the model's knowledge has an expiration date it never mentions. It will confidently import an API that's since been deprecated or removed, pin a version with a known CVE because that was the current version as of its training data, or resurrect a library your team deliberately migrated off six months ago because nobody told the model that migration happened. None of this looks like a hallucination, it looks like ordinary, working code, until you check the date.

License and provenance you now silently own.

Models sometimes reproduce chunks of training corpus code close to verbatim, a distinctive algorithm, a whole utility function, a recognizable code shape lifted near intact. When that happens, you've just embedded code of unknown license and unknown provenance into a proprietary product, and you are the one who will answer for it, not the model. Staff level ownership means treating "where did this code actually come from" as a live question for anything that looks too polished or too specific to be a first principles solution to your particular problem.

Unnecessary weight is a cost even when nothing's wrong.

Separate from fabrication and drift: the model will happily reach for a full dependency to solve a three line problem your codebase already solves in house, or that the standard library already covers. Every dependency, real, well maintained, correctly licensed, is still attack surface, still a transitive dependency tree you now must trust, still a thing that can break your build when it changes upstream. "It compiles and the tests pass" is not the bar; "did this need to be a dependency at all" is a question worth asking every time, and it's cheap to ask before the import lands, expensive to ask after three more PRs have built on top of it.

Why "it looked confident" is the worst possible signal.

Every failure mode in this rung shares one root cause: model confidence is not correlated with correctness the way it is with a competent human colleague. When a senior engineer sounds certain, that certainty was usually earned by having checked. When a model sounds certain, it's an artifact of the text generation process, the next plausible token gets produced whether or not the underlying fact is real, and nothing in the model's output changes texture between "I've verified this" and "I'm pattern matching this." Staff level engineers who came up reviewing human written code have decades of calibrated instinct for when a colleague's confident tone is trustworthy. That instinct is actively miscalibrated against model output, and the fix isn't better intuition, it's swapping intuition for an external check every single time, because intuition has nothing real to grab onto here.

The Workflow (copy this).
Diff the dependency manifest first, before reading any logic. Open package.json / requirements.txt / go.mod / Cargo.toml (whatever your ecosystem uses) and isolate exactly which lines changed. Nothing else in this rung matters if you skip this step, it's the whole surface you're auditing.
For every new package, confirm it is real. Look it up directly on the registry (npm, PyPI, crates.io, whatever's canonical for your ecosystem), not via a link the model gave you, via your own search. If it doesn't exist, or exists under a slightly different name than what's imported, stop here, you've caught a hallucination before it touches your lockfile.
Confirm it is the intended package, not a plausible sounding neighbor. A real package with a similar name to what you actually wanted is not a pass, check the description, the README, the actual exports against what the code expects.
Check maintenance signal. Last publish date, open issue count and response pattern, star/download trend, whether the repo it points to is archived. A package that's real but abandoned three years ago is a different risk profile than one shipping monthly.
Check the version that got pinned. Is it current, or is it the version that was current as of the model's training cutoff? Does it carry a known CVE? Run it through whatever advisory tooling your ecosystem has (, GitHub's advisory database).
Check license compatibility explicitly. Read the actual license field, not an assumption. Confirm it's compatible with your project's license and distribution model before it's woven into shipped code.
For every unfamiliar API call in the diff (not just new dependencies), verify against the real docs or the real type signatures, not against how naturally the call reads. If you can't find the method, argument, or field in the actual documentation or the actual / stub / source, treat it as a hallucination until proven otherwise.
Ask whether the dependency needed to exist at all. Could this be a dozen lines using something already in the codebase or the standard library? If yes, that's your rejection candidate for the artifact below.
Write the verification down before you approve or merge. Not from memory, not "I'm pretty sure I checked", an artifact, because the whole point of this rung is that confidence is exactly the thing that can't be trusted here.

Produce the Artifact.

Pitfalls.

Pitfall 1: Trusting the API because the code compiled

The tell: TypeScript didn't complain, so you assume the call is real and correctly used. In a loosely typed corner (a any cast object, a dynamic property lookup, a JS file with no types at all) the compiler has nothing to check against, it will happily let a fabricated field through.

Fix: for any call into a library you didn't write, check the actual type definitions or docs regardless of whether the compiler stayed quiet. A clean compile is evidence of syntactic validity, not semantic reality.

Pitfall 2: Copy pasting the model's line straight into a terminal

The tell: the suggested command is right there, convenient, and looks exactly like every other install command you've run a thousand times. You run it before opening a browser tab.

Fix: registry lookup before install, every time, no exceptions for "it's probably fine." This is the single highest leverage habit in this entire rung, it's the one that stands directly between a hallucination and a supply chain compromise landing in your lockfile.

Pitfall 3: Assuming a well known sounding package name means a well known package

The tell: the name uses conventions you recognize, scoped like a real org, or phrased like a real utility, so it "feels" established.

Fix: familiarity of naming pattern is not verification. Slopsquatted packages are deliberately named to feel established. Check download counts and repository history, not vibes.

Pitfall 4: Treating "the version number looks recent" as "the version is current"

The tell: the pinned version has a plausible looking semver like, so you assume it's near the latest release.

Fix: actually diff the pinned version against the registry's current version and check the changelog for anything security relevant in between. A model's sense of "current" is frozen at its training cutoff, which may be a year or more stale.

Pitfall 5: Skipping license review because the code "isn't going anywhere"

The tell: the reasoning "it's just an internal tool" or "we're not distributing this" gets used to skip the license check entirely.

Fix: license terms often govern more than distribution, some require attribution even for internal use, some (certain copyleft variants) have implications the moment the code is linked into a build at all. Check the actual license text, don't reason from what feels convenient.

Pitfall 6: Accepting a heavyweight dependency for a problem you already solved

The tell: a PR imports a new charting library, date library, or validation framework, and somewhere else in the codebase there's already one that does the same job, nobody checked before accepting the suggestion.

Fix: grep the codebase for the capability before accepting a new dependency for it. The question isn't "is this package good," it's "did we need a new package at all."

Terms Used.
Hallucination (code): A model output that is syntactically plausible and stylistically consistent with real code, but does not correspond to anything that actually exists, a fabricated API, argument, config field, or package.
Fabricated API: A method, argument, config option, or return field the model invented because it matches the naming logic of the library, without verifying the library actually has it.
Slopsquatting: The practice of registering malicious packages under names that language models are known to hallucinate, so that developers who blindly install a model's suggestion pull hostile code into their build.
Training cutoff: The date past which a model has no knowledge of the world, new package versions, new deprecations, new CVEs, and migrations your team completed after that date are all invisible to it, and it will not flag its own blind spot.
Provenance: The verifiable origin of a piece of code or a package, who wrote it, where it's hosted, its license, its maintenance history, as distinct from how plausible or well written it looks.
Supply chain attack surface: The total set of third party code that runs as part of your build or application, each additional dependency (and its transitive dependencies) widening the set of code you must implicitly trust.
Dependency necessity check: The deliberate question of whether a new dependency is required at all, versus solvable with existing in house code or the standard library, asked before acceptance rather than after the import has already spread through the codebase.
Stale pin: A dependency version that was correct or current as of the model's training data but has since been superseded, potentially missing security patches that shipped after the cutoff.

Going Deeper.

Read: Find your ecosystem's package registry security advisory (npm's advisory database, PyPI's, RustSec for crates.io) and read three real slopsquatting or typosquatting incident writeups. Notice how close the malicious package's name is to the real, expected one, this is the pattern match you're training your eye to catch before you type install.

Practice: Take a recent generated diff, yours or a teammate's, that touched a dependency manifest, and run the full verification pass in the artifact template above, even if you already merged it. Compare how long the pass takes against how long the original review took. That gap is the corner that usually gets cut.

Practice: Ask a model to write a small function against a library you know reasonably well, in an area of the API you know it's thin on, an obscure config option, a less common method. See if it fabricates. Then ask it to name a package for a narrow, oddly specific task ("a package that debounces React state updates with a leading edge option") and check whether the name it gives you actually exists. Do this once and the abstract risk in this lesson stops being abstract.

Bridge to Rung 5: Verifying that a dependency is real and an API actually exists is necessary, but it's not sufficient, a completely real, well maintained, correctly versioned dependency can still be used in a way that reproduces an insecure pattern the model absorbed from the average of its training data, because average code is not secure code. Rung 5, "The Security Review of Generated Code," picks up exactly where this rung's verification leaves off: once you know the building blocks are real, the next question is whether the way they're assembled is safe.


Part 9. Security Review Of Generated Code.

Rung 5, The Security Review of Generated Code.
Generated code is not neutral on security, it is biased toward insecurity, and knowing why makes the bias tractable.

Tier: Intermediate Lesson handle: A focused security review of a generated change touching a trust boundary or external input: the specific insecure pattern families checked (injection, missing authz, hardcoded secret, weak crypto, unsafe default, leaked data), the trust boundary crossings traced, an explicit blast radius assessment of the worst finding, one place where convenient but unsafe generated code was hardened, and a note on whether any of the generation's context was attacker influenceable.

Intuition.

Picture a contractor who has built ten thousand houses, all across different decades, different codes, different climates. Hand them a blueprint and they will frame a house fast, and it will look finished, clean drywall, painted trim, nothing visibly wrong. But somewhere in the wiring they used the technique that was standard in 1975, because that's what was common in the buildings they learned from, and building codes have moved on since. The house will pass a glance. It will not pass an inspection by someone who knows to check the panel.

That is what reviewing generated code for security is like. The model is the contractor who has seen everything, reproduces the statistical average, and the statistical average of public code is not secure, it's tutorial grade, outdated, or simply wrong on security often enough that insecure patterns show up with real frequency: the string concatenated SQL query, disabled TLS verification "just for local testing," a secret hardcoded and left in for the demo, an authorization check quietly missing, homegrown crypto, a CORS wildcard, eval on user input. None of it looks alarming. It's wrapped in code that is otherwise clean, well named, and confidently presented, which is exactly what makes it dangerous to a reviewer who isn't specifically looking.

This rung is not "be more paranoid in general." General paranoia doesn't scale, you'd spend the same energy on a copy text tweak as on an authentication change, and burn out before the code that actually matters gets a real look. The skill is an adversarial lens aimed with foreknowledge: you know the failure families the model over produces, so you go looking for them specifically, and you weight your effort by where the risk actually lives. That's what separates a staff level security pass from a nervous once over.

What's Actually Happening.

The bias is not random, it's the training distribution.

Models learn from an enormous corpus of public code. A meaningful fraction of that corpus is tutorial code (which routinely skips security for clarity), old code (written before a vulnerability class was well understood or before a library added safe defaults), and just plain wrong code (Stack Overflow answers that "work" but were never meant for production). The model doesn't know which bucket a pattern came from, it reproduces what's common. So the reviewer's job starts with a mental model: assume generated code defaults toward the insecure, easy looking version unless you have specific evidence it was written with security in mind. That assumption is what turns a vague "check for security stuff" into a target list.

Trace every trust boundary crossing.

A trust boundary is any point where data crosses from something you don't control into something you do, a request body, a query parameter, a file upload, a webhook payload, a value read from a database that another service writes to, a response from a third party API. Every generated function that touches one of these needs a specific trace: where does this value go next? Does it get interpolated into a SQL string, a shell command, a template, a file path, an HTML response? Each of those destinations is an injection sink, and the model's default habit, string concatenation because it's the shortest path to something that runs, is exactly the failure mode to check for. You're not reviewing the function in isolation; you're reviewing the path the untrusted value takes through it.

Both versions "work" against a well formed input, only one survives a hostile one.

Look for the authorization check that was never written.

Models write for the happy path they were asked about. If the prompt was "add an endpoint that returns a user's order history," the model will write a query that returns order history, and it will often forget to check that the caller is this user's order history, not any user's, unless the prompt said so explicitly or the surrounding code made the pattern obvious. This isn't a bug in the SQL. The query is completely correct. It's a missing sentence: "and verify the requester is authorized to see this." Authorization gaps are some of the hardest defects to catch in review because the code that's there is fine, it's the code that isn't there that's the problem. Read every new data access path and ask explicitly: who is allowed to call this, and does the code check that, or does it just check that the request is well formed?

Scan for secrets, sensitive logging, and unsafe defaults.

Three specific, checkable patterns: hardcoded secrets (API keys, connection strings, tokens left in "to make the example work," often with a comment like that nobody replaces), sensitive data written to logs (a password, a token, a full credit card number logged "for debugging" during generation and never removed), and defaults set to the permissive, convenient option, TLS verification disabled, a session that never expires, a rate limit left unset. Each of these is individually easy to spot once you're looking for it by name, and each is exactly the kind of thing that slides through a review focused on "does this function work."

Weak or homegrown crypto is a tell, not just a risk.

If a generated diff implements its own hashing, its own token generation, its own encryption scheme, or "encrypts" with something like XOR or base64, stop and treat it as a hard flag regardless of how the surrounding code looks. Models will confidently produce working looking crypto code because crypto code that runs and produces different looking output is easy to generate; crypto code that is actually secure requires expertise the model doesn't reliably apply. The fix is almost never to review the homegrown implementation for bugs, it's to replace it with a vetted library primitive.

Target the review by blast radius, not by the size of the diff.

A ten line change to the password reset flow deserves more adversarial scrutiny than a five hundred line change to a marketing page. Before you start reading, ask: does this touch authentication, session handling, payment, a trust boundary, or raw user input? If yes, this gets the full adversarial pass described above. If it's a copy tweak or an internal only tool with no external input, a lighter pass is proportionate. Then, for whatever you do find, make the blast radius call explicit rather than implicit: if this is wrong, who is exposed, one user, all users, the whole org? Is it exploitable today, or merely fragile if something else changes? Is it reversible, or does a single request cause permanent damage (data deleted, email sent, money moved)? That assessment is what turns a finding into a prioritized decision instead of a vague "this seems risky."

Treat the model itself as an untrusted participant when its context could be attacker influenced.

This is the piece that's easy to miss because it's not about the output code at all, it's about the inputs to generation. If any of the context the model used to produce this code came from something an attacker could shape, a file it read that a user uploaded, a web page it fetched, an issue or ticket it summarized, a comment embedded in a config file, then the generation itself can be adversarially steered, not just accidentally flawed. This is prompt injection: content designed to look like an instruction, sitting in data the model treats as context. If a generated change originated from "read this file and implement what it says," ask what was actually in that file, and whether anything in it reads like it was trying to talk to the model rather than describe data.

The model's "helpful" widening is a specific failure shape.

There's a recurring pattern worth naming on its own: when a generated snippet doesn't quite work against the constraints it was given, the model's default fix is often to widen permissions or loosen validation rather than solve the actual problem, a 403 during testing gets "fixed" by relaxing the permission check, a validation error gets "fixed" by loosening the regex, a CORS failure gets "fixed" by switching to a wildcard. Each of these makes the immediate error go away and makes the code less safe. This is different from the model simply not knowing about a security concern, here it may have started with a stricter version and then generated its way to a looser one in pursuit of "making the example work." When you review, look specifically for validation or permission logic that seems narrower than it should be, then check the diff or the model's own commentary for a version history that shows it getting looser over the course of generation. If you only have the final version, ask the author (or re prompt the model) whether an earlier attempt was blocked and how it was resolved.

Unglamorous defensive plumbing gets skipped because nobody asked for it explicitly.

Rate limiting, input length bounds, output encoding, retry backoff with jitter, none of this is interesting to write about, none of it shows up in a typical feature description, and models reliably don't add it unless the prompt asks for it by name. This isn't really a "bug" in the traditional sense; the code the model wrote does what was asked. But "what was asked" quietly excluded the boring safety net that production code needs. Build the habit of asking, for any new externally reachable endpoint, "what's the request rate limit, the payload size cap, the output encoding", and expect the answer to be "none" unless someone specified it.

The Workflow (copy this).
Classify the change by risk before reading code. Does it touch auth, payments, a trust boundary, or raw external input? This sets how deep the rest of this workflow goes.
Trace every point where untrusted data enters. Request bodies, query params, file uploads, webhook payloads, upstream API responses. Write down each entry point.
Follow each entry point to its sink. Does the value reach a SQL query, a shell call, a template, a file path, or an HTML response? Check how it gets there, concatenation is the tell.
Check for the authorization statement, not just the query logic. For every new data access or state changing path, ask explicitly: who is allowed to call this, and where in the code is that actually checked?
Scan for the three specific patterns by name. Hardcoded secrets, sensitive data in logs, and permissive by default configuration (CORS, TLS, session lifetime, rate limits).
Flag any homegrown crypto immediately. Don't review it for bugs, flag it for replacement with a vetted library primitive.
Check for widening. If validation or permission logic looks looser than the feature warrants, ask whether an earlier stricter attempt got "fixed" by loosening it during generation.
Ask about the boring plumbing explicitly. Rate limits, payload size caps, output encoding, assume absent unless the prompt asked for them by name.
Assess blast radius on every finding you keep. Who is exposed, is it exploitable now or only fragile later, and is it reversible?
Ask whether any generation context was attacker influenceable. If the model read a file, fetched a page, or summarized ticket content to produce this code, check that content for injected instructions.
Write the finding, the trace, and the fix, not just the flag. "This is insecure" without the data flow trace and the concrete fix is not a finished review comment.

Produce the Artifact.

Pitfalls.

Pitfall 1: Reviewing generated code the same as hand written code

The tell: you give a generated diff the same review depth you'd give a colleague's PR, a general read through, a check that it does what it claims, with no specific hunt for the insecure pattern families models over produce.

Fix: treat "this was generated" as information that changes your review, not just its authorship. Run the pattern scan in this lesson explicitly, every time, regardless of how clean the code looks.

Pitfall 2: Reviewing every line with equal intensity

The tell: you spend as much time scrutinizing a copy change as you spend on a change to the login flow, and by the time you reach the part that actually matters you're skimming.

Fix: classify by blast radius first. Spend the adversarial budget where a mistake is exploitable and expensive, not evenly across the diff.

Pitfall 3: Missing the authorization gap because the query is correct

The tell: you review the SQL, confirm it fetches the right data given the right ID, and approve, without asking whether the code verifies the caller is entitled to that ID.

Fix: for every data access path, ask the authorization question as its own explicit step, separate from "is the query correct." Correct data fetching logic and correct authorization are two different claims.

Pitfall 4: Treating homegrown crypto as a bug to fix in place

The tell: you find a custom hashing or encryption routine and start reviewing it for correctness, is the salt right, is the loop right, as if getting the implementation details correct would make it acceptable.

Fix: flag it and stop. The fix is replacement with a vetted library, not a patched homegrown scheme. Reviewing custom crypto for bugs is itself a security anti pattern.

Pitfall 5: Ignoring where the model's context came from

The tell: you review the generated code carefully but never ask what the model read or fetched to produce it, treating the output as the only thing that could be compromised.

Fix: when generation involved reading attacker reachable content (an uploaded file, a fetched page, a summarized ticket), check that content itself for injected instructions before trusting the output was faithfully derived from your actual prompt.

Pitfall 6: Flagging a finding without a blast radius call

The tell: your review comment says "this looks like a security issue" with no statement of who's exposed, how bad it is, or whether it's reversible, leaving the author (or you) to guess whether it blocks the merge.

Fix: every finding you keep gets the three part blast radius answer, exposure, exploitability, reversibility, before it goes in the review. That's what turns a flag into a decision.

Terms Used.
Trust boundary: A point in the system where data crosses from something you don't control into something you do, a request, an upload, a webhook, a response from another service. Every crossing is a place where untrusted input needs explicit handling.
Injection sink: A place in code where a value is used in a way that can change program behavior if it's not properly escaped or parameterized, a SQL string, a shell command, a template, a file path, an HTML response.
Authorization gap: A defect where code correctly fetches or modifies data but never checks whether the specific caller is entitled to that specific data or action. Distinct from an authentication gap (is this a valid user at all).
Homegrown crypto: Any hashing, encryption, or token generation scheme implemented from scratch rather than via a vetted library. Treated as a hard flag regardless of apparent correctness, because subtle crypto flaws are not reliably catchable by inspection.
Blast radius: The scope and severity of a finding if left unfixed, who is exposed, whether it's exploitable now or only under future conditions, and whether the damage is reversible.
Unsafe default: A configuration value the model set to the permissive or convenient option (CORS wildcard, disabled TLS verification, no session expiry, no rate limit) in order to make an example work, rather than the value that should ship to production.
Prompt injection: Content embedded in data the model treats as context (a file, a fetched page, a summarized document) that is crafted to look like an instruction, potentially steering the model's output away from the actual request.
Defensive plumbing: The unglamorous safety net around a feature, rate limits, input size caps, output encoding, retry backoff, that isn't implied by a feature description and so is reliably omitted unless requested by name.

Going Deeper.

Read: Take a generated diff from your own recent work that touches user input or a data access path. Run the pattern scan in this lesson against it line by line, even if it already merged. Count how many of the six pattern families you find at least a partial instance of.

Practice: Pick one function you've had a model generate recently that reads from or writes to a data store based on a caller supplied ID. Trace explicitly, in writing: where is the authorization check, and if there isn't one, what's the exact scenario where its absence is exploitable?

Practice: Next time you re prompt a model because generated code hit a validation or permission error, save both versions, before and after. Compare them specifically for whether the fix loosened a check rather than solving the underlying problem. Do this three times and you'll start recognizing the shape before you even diff the two versions.

Bridge to Rung 6: You now have an adversarial lens for the code itself and its inputs. Rung 6, "Test It Like You Distrust It," turns that same suspicion toward verification, not just adversarial testing of the code the model wrote, but deep suspicion of the tests it wrote alongside it, since a model that reproduces insecure code by default will just as readily reproduce tests that confirm the insecure behavior "works."


Part 10. Test It Like You Distrust It.

Rung 6, Test It Like You Distrust It.
A generated test suite that's green tells you the code and the tests agree, not that either one is right.

Tier: Intermediate Lesson handle: Take a generated function together with its generated tests and produce a testing pass: write at least three adversarial tests of your own (edge / failure injection / property based) with expected values you derived independently, then audit the model's tests, for each, state whether it would fail if the code were wrong, and identify at least one that tests the wrong thing, is tautological, or mocks away what it claims to test, and what you replaced it with.

Intuition.

Picture a forensic accountant handed two documents: a company's financial statements, and a set of reconciliation notes prepared by the same person who prepared the statements. If the notes confirm the statements, has anything been verified? No, the notes and the statements could both be wrong in exactly the same way, because they came from the same hand, the same assumptions, the same blind spots. Verification requires an independent source: a bank statement the preparer didn't touch, a physical count someone else performed, a number derived from a different method entirely.

Generated code and generated tests are the financial statements and the reconciliation notes. When a model writes a function and then writes tests for that function, the tests are not an independent check, they are an echo. If the model misunderstood the spec, both the code and the tests will faithfully implement the misunderstanding, and the suite will be green. A green suite in this situation is not evidence of correctness. It's evidence of self consistency, which is a much weaker and more dangerous thing to mistake for correctness, because self consistency is exactly what a green checkmark looks like from a distance.

This rung asks you to do two things that most engineers only do one of, if either. First: test the generated code harder than you'd test your own, because you didn't build the mental model that comes from writing it, you don't have the intuition for where it's fragile, so you have to manufacture adversarial pressure deliberately instead of relying on the instinct that would normally flag it. Second, and this is the one that catches people off guard: treat the generated tests themselves as a second artifact under suspicion, not as a trust anchor. A generated function is guilty until the tests prove it innocent, but only if those tests were built to actually convict it, and you have to check that they were.

What's Actually Happening.

Guilty until the tests prove it innocent.

Start from the adversarial default. A generated function passed one demonstration input and produced a plausible looking output, that is not evidence, that's a demo. Your working assumption should be that the function is wrong somewhere you haven't looked yet, and your job is to go find where, not to confirm that the parts you already checked are fine.

This reframes what "testing" means. You are not writing tests to document expected behavior for future maintainers (though that's a nice side effect). You are actively trying to break the thing in front of you, the way a penetration tester approaches a system: assume it fails, go looking for the failure, and only relax once you've tried and failed to find one.

Why generated code's defects cluster differently.

Hand written bugs tend to cluster where the author was uncertain, rushed, or fighting the clock, you can often predict where a human's bugs are because you know the conditions under which they wrote the code. Generated code's defects cluster somewhere else: at the edges the model didn't weight heavily during generation, in the interaction between two requirements that individually look satisfied but jointly aren't, and in the assumptions baked into training data that don't match your actual system (an off by one convention that's common in tutorials but wrong for your API, a locale assumption, a concurrency model that assumes single threaded access because most example code does).

Because you don't know the model's "state of mind" the way you'd know a teammate's, you can't target your testing at "where were they probably tired." You have to cover the input space more systematically instead of intuitively.

The four categories of adversarial input.

Push on these categories at every function boundary the generated code introduces:
Empty and null. Empty collections, empty strings, null and undefined, missing optional fields. Does the code have an explicit path for "nothing was given," or does it silently assume something was?
Boundary values. The first and last valid values, one before and one after them, zero, negative numbers where only positive make sense, the maximum size the type or system allows.
Concurrent and repeated calls. What happens if this is called twice with the same input at the same time? What happens on retry, does it double charge, double insert, double send? Idempotence and race conditions are exactly the kind of thing a single threaded demo prompt never exercises.
Malformed and hostile payloads. Wrong types, truncated JSON, strings with embedded control characters, inputs deliberately shaped to exploit whatever parsing or string building the function does.

For every dependency the function calls, a database, an API, a file system, another service, ask what happens when that dependency fails, times out, or returns something unexpected. A generated function's happy path handling of a successful dependency call is usually fine. Its handling of that dependency's failure is where you'll find the gaps, because the demo that produced the code almost never modeled failure.

Property based testing where the logic is intricate.

For genuinely intricate logic, parsers, serializers, sorting or merging algorithms, anything with invariants that should hold across a wide space of inputs, reach for property based tests rather than trying to hand pick examples. State the invariant ("parsing then serializing returns the original input," "the output is always sorted," "the merged result contains exactly the union of the inputs, no duplicates, no drops") and let a property testing framework generate hundreds of inputs to try to violate it.

The reason this matters specifically for generated code: the model's failures are frequently in a region of input space you would not have thought to construct by hand, precisely because you weren't the one who wrote the logic and don't have a feel for its blind spots. Property based testing explores that space for you instead of relying on your imagination to enumerate it.

The tests are generated too, and that's the trap.

Ask a model to "write tests for this" and you'll typically get a suite that runs green, looks thorough, and has real problems hiding underneath the reassuring color. The recurring failure patterns:
Weak assertions. The test checks that the result is non null, or has the right type, or has the right length, but never checks that the value is actually correct.
Bug echoing expected values. The test's expected value was derived by running the (buggy) implementation and copying its output, rather than computed independently. The test now passes because the code is wrong, it has encoded the bug as the spec.
Mocking away the thing under test. The test mocks the exact function, calculation, or branch it claims to verify, so it can never fail regardless of what that logic actually does.
Happy path only coverage. The tests exercise the same cooperative, well formed inputs the code was generated against, and never touch the edges from the previous section.

A passing AI written test suite is evidence that the code and the tests agree with each other. It is not evidence that either one is correct, because both came from the same source and inherit the same misunderstandings.

The first test would pass for almost any implementation, including a broken one; the second can only pass for the correct one.

The load bearing question for every generated test.

For every test in the generated suite, ask one question and force yourself to actually answer it, not just skim past it: would this test fail if the code were wrong in the way I'm worried about?

If you can't answer that question, if you genuinely don't know whether the assertion would catch a specific plausible bug, that's not a passing test, it's an untested line with a checkmark next to it. Trace through what would happen if the logic were subtly wrong (off by one, inverted condition, wrong rounding direction) and check whether the assertion would actually flag it.

Independently derived expected values are the whole game.

The single highest leverage discipline in this rung: when a test's expected value matters, compute it yourself, by a method independent of the code under test. If you're testing a currency conversion, compute the expected result with a calculator or a different formula, not by running the function and eyeballing whether the output "looks right." If you're testing a sort, construct the expected order by hand for a small case rather than trusting that the function's own output, sorted by inspection, matches its own output.

This is the difference between a test that constrains the code and a test that merely narrates it. A test whose expected value was back filled from the implementation's output can never fail, it's a mirror, not a check.

Suspicion is proportional to how easily it passed.

Be most suspicious of the test that passes on the first try for logic you know is tricky. A test that has never failed has never demonstrated that it can fail, which means it hasn't demonstrated it constrains anything. Deliberately break the implementation (comment out a line, invert a condition, off by one an index) and rerun the suite. If nothing turns red, the suite isn't testing what you think it's testing, no matter how many assertions it contains.

The Workflow (copy this).
Read the function and its generated tests together before writing anything new. Understand what the code claims to do and what the existing tests claim to verify, you need both before you can find the gap between them.
List the adversarial categories for this function's inputs. Empty/null, boundary values, concurrent/repeated calls, malformed/hostile payloads, and every dependency failure mode. Not every category applies to every function, note which ones are relevant here.
Write at least three tests of your own from that list, prioritizing the categories the generated suite skipped entirely. At least one should be a genuine failure injection test (a dependency call fails, a timeout occurs, a retry happens).
Derive every expected value independently. Compute it by hand, by a different formula, from documentation, or from a trusted reference, never by running the implementation and copying its output.
If the logic is intricate enough to warrant it, write a property based test. State the invariant explicitly before you write the generator or the check.
Run your new tests against the unmodified code. If any of them fail, you found a real bug, stop and report it before continuing the audit.
Audit each existing generated test. For every one, answer the load bearing question explicitly: would this fail if the code were wrong in the way I'm worried about? Write the answer down, don't just think it.
Deliberately break the implementation and rerun the full suite, including the generated tests. Confirm that tests you believe are meaningful actually turn red. Anything that stays green when it should fail gets flagged.
Replace or rewrite at least one defective generated test, and record what specifically was wrong with it (weak assertion, bug echoed value, mocked away target, happy path only) and what you changed.

Produce the Artifact.

Pitfalls.

Pitfall 1: Treating a green generated suite as sufficient evidence

The tell: the model produced both the function and its tests, everything passes, and you move on without writing a single test of your own.

Fix: remember the suite is self consistency, not verification. Before trusting it, write your own adversarial tests with independently derived expected values, and only then decide whether the green suite adds anything.

Pitfall 2: Deriving expected values by running the code under test

The tell: your test's expected value was produced by running the function once, eyeballing the output, and pasting it into the assertion.

Fix: compute expected values by a method that does not touch the implementation, by hand, from a spec, from a different formula, from an authoritative reference. If you can't derive it independently, that's a sign you don't actually understand the expected behavior yet, which is worth stopping for on its own.

Pitfall 3: Testing only the happy path a second time

The tell: your "adversarial" tests turn out to be slight variations on the same well formed, cooperative input the model's own tests already used.

Fix: work explicitly through the four categories (empty/null, boundary, concurrent/repeated, malformed/hostile) plus dependency failures. If you can't name which category a new test belongs to, it probably isn't adversarial.

Pitfall 4: Accepting a mocked out test as coverage

The tell: the test under audit mocks the exact function, calculation, or condition it claims to be testing, so the assertion can pass no matter what that logic does.

Fix: for every mock in a test, ask what would happen if the real implementation were substituted. If the test would pass or fail identically either way, the mock has eaten the thing under test, rewrite it to exercise the real logic, or narrow the mock to only the parts genuinely external to what's being verified.

Pitfall 5: Never running the mutation check

The tell: you audit the generated tests by reading them, decide they look reasonable, and never actually break the code to see which ones catch it.

Fix: deliberately introduce a plausible bug (invert a condition, shift an index, drop an edge case handler) and rerun everything. Tests that stay green are not doing their job regardless of how convincing they read on the page.

Pitfall 6: Trusting a test that passed on the first try for hard logic

The tell: for a piece of logic you know is tricky, concurrency, rounding, recursive merging, the generated test suite passed immediately with no debugging, and you take that as a good sign.

Fix: treat first try green on hard logic as a signal to look harder, not to relax. A test that's never seen red hasn't demonstrated it can turn red. Run the mutation check specifically on this test before trusting it.

Terms Used.
Self consistency: The property of code and tests agreeing with each other. Distinct from correctness, code and tests generated by the same source can be self consistent while both being wrong, because they share the same misunderstanding of the spec.
Adversarial testing: Writing tests with the explicit goal of breaking the code, rather than documenting its expected behavior. Starts from the assumption that the code is wrong somewhere and searches for where, rather than confirming what's already been checked.
Property based test: A test that states an invariant that should hold across a wide space of inputs (e.g., "parse then serialize returns the original") and lets a framework generate many inputs automatically to try to violate it, rather than relying on a small set of hand picked examples.
Bug echoing test: A test whose expected value was derived by running the (possibly incorrect) implementation and copying its output, rather than computed independently, such a test passes precisely because the code and the test share the same bug.
Tautological test: A test whose assertion is structured so that it passes regardless of whether the underlying logic is correct, for example, asserting non nullness instead of a specific value, or asserting a property that would hold under both correct and incorrect implementations.
Mocked away target: A test that mocks the exact function, calculation, or dependency it claims to verify, so the real logic under test never actually executes during the test run.
Mutation check: Deliberately introducing a plausible bug into working code and rerunning the test suite to confirm the tests that are supposed to catch that class of bug actually turn red. A cheap, direct way to measure test efficacy rather than assuming it.
Failure injection: Deliberately simulating a dependency failure (timeout, error response, malformed data from an upstream call) in a test, to verify the code under test handles that failure the way it's supposed to, rather than only ever exercising the case where every dependency succeeds.

Going Deeper.

Read: Take a function a model generated for you recently, along with the tests it generated alongside it. Run the mutation check on the existing suite: introduce three different plausible bugs one at a time and see how many the suite actually catches. The gap between "number of tests" and "number of bugs caught" is the real measure of what that suite was worth.

Practice: For the next generated function you accept, write your three adversarial tests and derive every expected value before you even look at what tests the model produced. Then compare your list of covered categories against its list. The categories only you covered are the ones that would have shipped untested.

Bridge to Rung 7: Testing tells you whether a change behaves correctly in isolation, against the inputs you threw at it, against the failures you injected. It does not tell you whether the change belongs where it landed: whether it duplicates logic that already exists elsewhere in the system, whether it introduces a new pattern where a system wide convention already covers the case, whether it fits the architecture or just technically compiles inside it. Rung 7, "Fit It to the System," is the last personal craft rung before the work becomes explicitly about the system as a whole, judging not just "is this correct" but "does this belong."


Part 11. Fit It To The System.

Rung 7, Fit It to the System.
A correct change that doesn't belong is still a defect, just one that shows up a year later, in someone else's diff.

Tier: Advanced Lesson handle: Take a generated change and produce a fit to system pass: identify every place it diverges from your architecture or conventions, refactor it to belong, and write a short before/after note on what the un hardened version would have cost the codebase if merged as is, plus one change to the codebase or its context files that would make the next generation fit better.

Intuition.

Imagine hiring a brilliant translator who has never read the rest of the book. Hand them chapter fourteen and they'll produce fluent, grammatically correct prose. It just won't sound like chapter thirteen. The protagonist's voice will drift. A character who was sardonic will read as merely blunt. Nothing is wrong, sentence by sentence, every sentence would pass a copy edit. But stack twenty such chapters and you don't have a book anymore. You have twenty competent short stories wearing one cover.

That is what a coding assistant does to your codebase, chapter after chapter, unless you stop it.

Every rung before this one asked whether the generated change is defensible on its own terms: does it work, is it efficient, is it readable, does it fail safely. Those are chapter level questions. This rung asks the book level question: does this chapter belong in this book? The model answering your prompt saw a window, the file you pasted, maybe its immediate neighbors, whatever fit in context. It did not see your layering rules, your existing dateRange utility three directories over, the reason you standardized on one HTTP client after the second one caused an incident, or the naming convention that makes your codebase skimmable at 2am. It cannot see what it cannot see, so it produces a LOCAL OPTIMUM: a solution that is reasonable in isolation and disconnected from the whole. That isn't a flaw in the model. It's what happens whenever you solve a windowed problem, a contractor who's shown one room will build a beautiful room, wired on a circuit the rest of the house doesn't use.

Left alone, local optima don't fail loudly. They fail by accumulation. Reviewing rungs 3 through 6 catches the change that's broken, slow, unreadable, or unsafe. None of them catch the change that is all four of correct, fast, clean, and safe, while also being the third date formatting approach in a codebase that already had two. That's the trap: this defect is invisible to every review lens except the one built to look for it, which is this one.

Notice what this reframes. The staff level review question up to now has been "is this change correct?" This rung's question is different in kind, not just in degree: "does this change belong?" Belonging is not something the model can self assess, because belonging is relative to a system it never saw whole. Only you, the person who holds the architecture, the history, and the conventions in your head, can answer it. That is what makes this rung yours to own, not a prompt engineering problem to delegate back to the tool.

This is also why the discipline described here is closer to editing than to reviewing. A copy editor doesn't just flag the sentence that's grammatically wrong; a good developmental editor rewrites the competent but generic draft so it sounds like it belongs in the book that contains it. That's a more active stance than "approve or request changes." You are expected to reach in and make the change fit, not just point at where it doesn't.

What's Actually Happening.

The model's window is not your system.

A coding assistant reasons over what's in its context: the prompt, the pasted file, maybe a few imports it followed. It does not have your architecture diagram, your ADRs, or the tribal memory of why the payments module never talks to the database directly. So when it needs a capability, it does the only thing available to it, it invents one, right there, in the file it can see. This is not carelessness. It is the mathematically correct response to an incomplete picture. The fix is not a smarter model; it's recognizing that YOU hold the missing context, which makes this hardening step structurally yours and no one else's.

Reimplementation: the quiet duplicate.

The most common failure mode is the model rebuilding something you already have because it couldn't see yours. A retry with backoff helper. A currency formatter. A pagination cursor parser. Each rebuild is individually fine, often even well written, and collectively it means your codebase now teaches two lessons where it used to teach one. The next engineer who needs retry logic finds both, can't tell which is canonical, and either picks wrong or writes a third.

Layer violations: reaching through the walls.

Architectures encode decisions about where things are allowed to happen, the controller doesn't touch the database, the UI doesn't hold business rules, the worker doesn't import the web framework. A model handed a controller file and asked to "add a lookup" will often just add the database call right there, because from its vantage point that's the shortest path to a working answer and it has no way of knowing a repository layer exists two folders away. The code runs. The test passes. The layering is now broken, and every future change to that controller has to reckon with a database dependency that was never supposed to be there.

The model's shortest path skips layers it never saw in its context window; the existing architecture routes around them on purpose.

Convention drift: a third of everything.

Error handling, state management, date libraries, logging format, naming style, every one of these is a place your team already made a choice, often after an expensive lesson. A model with no visibility into that choice will make its own, locally reasonable, choice instead. One generated PR isn't going to sink a convention. A year of unhardened generated PRs will, and the cost isn't a single bad file, it's a codebase where no single pattern can be trusted to hold, which makes every future read slower and every future generation worse, because now the model's own training window is polluted with your inconsistency.

Naming that reveals the seam.

Even when structure and dependencies are all correct, names are often the first tell that a chunk of code was airlifted in rather than grown in place. userInfo next to userProfile next to userMeta all describing the same concept is a readable fossil record of "wrote this without checking what's already called." Naming misalignment is cheap to fix and easy to skip, which is exactly why it's worth deliberately checking rather than assuming you'd notice. The same pattern shows up one layer down, in dependencies: a model asked to parse a date, validate a schema, or manage a small piece of state will often reach for a library it knows well without checking whether your package.json already covers the need. The new dependency compiles, works, and quietly adds itself to your attack surface, your bundle size, and your upgrade burden, permanently, for a capability you already had. It is the easiest divergence to miss precisely because it looks like ordinary, competent code; the only tell is a manifest diff that should raise a question nobody asked: don't we already do this?

Why passive acceptance is the expensive path.

AI makes generating working code nearly free. It does not make FITTING code free, that still costs a human a few minutes of comparison and a small refactor. Those two costs used to be bundled: writing the code and understanding the system were the same act, done by the same person, at the same time. Generation unbundles them, and the unbundling creates a real temptation to skip the second cost because the first one already produced something that runs. Skipped enough times, across enough PRs, across a team, across a year, that skipped cost becomes the dominant expense of AI assisted development, not any single incident, but the slow loss of a codebase's legibility.

The compounding upside: a coherent system generates better code.

This cuts the other way too, and it's worth holding onto so this rung doesn't read as pure defense. A codebase that is consistent, well layered, and has one obvious way to do each common thing gives the model a better window to reason from. If the file it's editing already shows the retry pattern, the error handling convention, and the naming scheme you use, the model's own draft will tend to match them, not because it understands your architecture, but because it's imitating what's right in front of it. Investing in the system's coherence is not separate from working with AI well; it is the highest leverage way to raise the floor on every future generation, including the ones you haven't asked for yet.

The Workflow (copy this).
Read the change with the system in mind, not the diff in mind. Before judging the code on its own terms, ask where in the architecture this change lands, which layer, which module boundary, which existing abstraction it should be touching. Do this before you read a single line closely; it sets the frame everything else gets checked against.
Search for an existing equivalent before trusting the new one. For every new utility, helper, or pattern introduced, spend the two minutes to grep for something that already does this. Assume duplication until you've checked, not the reverse, the burden of proof is on "this is genuinely new," not on "this might already exist."
Trace the dependency direction, not just the logic. Does this change call something it shouldn't be allowed to call directly, a lower layer reaching up, or a boundary being crossed that your architecture says should stay closed? Layer violations are invisible if you only read for correctness, because the code that crosses the boundary is usually correct code.
Diff the conventions, not just the behavior. Compare error handling, naming, date/time handling, logging, and dependency choices against the nearest existing file doing something similar. Flag every place the new code picked its own way instead of the established way, even when its own way is perfectly reasonable taken alone.
Check the dependency manifest, not just the source. A new import in package.json or its equivalent is a five second check that catches an entire category of redundant dependency drift before it ever needs a refactor.
Refactor to belong before you refactor for elegance. Redirect duplicated logic to the existing utility. Move the misplaced call to the correct layer. Rename to match the local vocabulary. Drop the redundant dependency the codebase already makes unnecessary. Do this before any other cleanup pass, not after, elegance improvements on code that doesn't belong yet are wasted effort.
Write the before/after cost note. One or two sentences: what would this change have cost the codebase if merged unhardened, a third pattern, a broken layer boundary, a duplicate utility someone finds and trusts by accident six months from now.
Name one improvement to the system's legibility, not just the diff. Was there a missing README section, an undocumented convention, an abstraction that exists but isn't discoverable? Propose the one change, to code or to context files, that would have let the next generation get this right without your intervention.
Only then apply the rungs below this one. Fit to system is not a substitute for correctness, efficiency, readability, or safety review, it's an additional lens, applied with the others, not instead of them.

Produce the Artifact.

Pitfalls.

Pitfall 1: Reviewing the diff as if it arrived from a teammate who read the whole codebase

The tell: you check correctness, style, and safety, approve, and only later, in an unrelated PR, discover there were already two retry helpers, because nobody asked "does something like this already exist?" on this one.

Fix: make the duplication search a mandatory, separate step before approval, not an incidental thought. If you don't grep for it, assume it exists somewhere you haven't looked.

Pitfall 2: Treating "it doesn't cross any layer in an obviously broken way" as sufficient

The tell: you check that the change doesn't call something forbidden by name, but you don't check the direction of a new dependency it introduces, a shared module now importing something upstream of it, quietly, through an indirect path.

Fix: trace dependency direction explicitly, the same way you'd trace execution order in a correctness review. Ask "could this change import something further down the stack than it's imports currently go?" not just "does this call the database directly?"

Pitfall 3: Fixing the convention drift you notice and missing the one you don't

The tell: you catch the third date library because it's an obvious new import, but you miss the subtler drift, a different error handling shape, a slightly different logging call signature, because it doesn't announce itself as clearly as a new dependency does.

Fix: pull up the nearest existing file that does something similar and read them side by side, not just the new file in isolation. Drift is easiest to see in contrast, not in isolation.

Pitfall 4: Accepting working but foreign code because fitting it feels like extra, unbillable work

The tell: you tell yourself "I'll clean this up later" and merge the foreign pattern as is, because the refactor to make it belong feels like a tax on top of an already finished task.

Fix: budget the fit to system pass as part of the task, not an optional extra. The refactor is cheapest the moment the code lands, before anything else depends on the pattern you're about to normalize.

Pitfall 5: Doing the fit to system pass without writing the cost note

The tell: you refactor the code to belong, quietly, and move on, so nobody on the team, including future you, learns what almost happened or why the refactor mattered.

Fix: write the one or two sentences down. The note is what turns a single save into a repeatable lesson, for you, for reviewers, and for whoever reads the PR history later trying to understand why a convention exists.

Pitfall 6: Fixing the instance and skipping the systemic change

The tell: you refactor this one generated change to fit, feel satisfied, and never touch the context files or codebase structure that made the model miss it in the first place, so the identical local optimum reappears in the next PR, and the one after that.

Fix: always close with the "one change for next time" step. If nothing comes to mind, that's a signal to look harder, not a signal that nothing's needed, an undocumented convention or an undiscoverable abstraction is usually the real root cause.

Terms Used.
Local optimum: A generated solution that is reasonable for the narrow problem the model could see, but disconnected from the wider system, correct in isolation, degrading in aggregate.
Fit to system review: The review lens that asks whether a change belongs, sits at the right layer, reuses what exists, matches established conventions, as distinct from whether it is correct, efficient, or safe on its own terms.
Layer violation: A change that reaches across an architectural boundary it isn't supposed to cross, e.g., a UI component holding business logic, or a controller calling the database directly instead of going through the layer built for that.
Convention drift: The gradual divergence of a codebase from its established patterns, error handling, naming, date/time handling, dependency choice, caused by generated (or human) code that picks its own locally reasonable approach instead of the existing one.
Reimplementation (quiet duplicate): A newly generated utility or abstraction that duplicates one already present in the codebase, created because the model couldn't see the existing one from its context window.
Active integration: The discipline of refactoring generated code to fit the system before merging it, rather than merging working but foreign code and letting consistency erode over time.
System legibility: The property of a codebase being easy to read, navigate, and reason about because it follows consistent, discoverable patterns, the quality that both correctness review and AI assisted generation depend on, and that fit to system review protects.

Going Deeper.

Read: Pick a merged PR from the last few months that was AI assisted and passed correctness review cleanly. Run a fit to system pass on it retroactively. Did it introduce a pattern that has since spread, for better or worse? That spread is the compounding effect this rung is built to catch earlier.

Practice: Next time you accept a generated change, before merging, spend five minutes doing nothing but the duplication search, grep for the concept the new code implements. Track how often you find something that already existed. Most engineers are surprised by the hit rate the first few times they actually look.

Practice: After your next fit to system pass, look specifically at the "one change for next time" you wrote. Did you actually make it, or did it stay a note in a PR comment? A rung you only apply reactively, PR by PR, caps out at slowing the drift. A rung you apply systemically, updating an AGENTS.md, deleting the duplicate helper outright, adding the lint rule, actually reverses it.

Bridge to Rung 8: Fitting code to the system after it's generated works, but it's reactive, you're always cleaning up after a model that couldn't see what you could see. Rung 8, "Prompt and Context as Engineering Inputs," moves the intervention earlier: instead of only hardening the output, you start engineering the input, the prompt, the surrounding context, the files and conventions you make visible to the model before it writes a single line. Done well, you encode the system's expectations directly into what the model sees, so more of what it produces already fits by the time it reaches you.


Part 12. Prompt And Context As Engineering Inputs.

Rung 8, Prompt and Context as Engineering Inputs.
Every defect you catch downstream was a decision you could have made upstream.

Tier: Advanced Lesson handle: Take a task whose first generation needed heavy hardening, redo it as an input design exercise, write the improved spec and assemble the context, regenerate, compare the hardening burden before vs. after, then extract the durable part into a committed context file and note which defect classes it now prevents at the source versus which still require review.

Intuition.

Picture two ways of ordering a custom suit. In the first, you walk in, say "make me a suit," and leave. The tailor guesses your size, your taste, your budget, the occasion. You come back for three rounds of alterations, take in the waist, shorten the sleeves, this fabric isn't right for summer. Each alteration is a hardening pass: you're fixing what the tailor couldn't have known because you never told them.

In the second, you walk in with your measurements, three reference photos, the event you're wearing it to, and a note that says "no double breasted, budget caps at X." The tailor still might miss something, that's what the fitting is for, but the first cut is close, and the alterations that remain are the ones that genuinely required judgment, not the ones that were simply never specified.

Every rung before this one taught you to be a better alterations tailor: catch the wrong seam, harden the loose thread, notice when the fabric doesn't match the system. This rung asks a different question: what if you gave better measurements in the first place? Most of what you've been laboriously catching, the wrong layer, the missing edge case, the foreign convention, the insecure default, is not random. It is a predictable consequence of an underspecified prompt and an impoverished context window. Both of those are things you control, before a single token of code gets generated.

This is the move from hardening as a downstream activity to hardening as a design input. You don't stop reviewing, nothing in this rung reduces your obligation to check the output. But you shift some of your effort earlier, where it's cheaper, and where fixing it once fixes it for everyone who reuses the same input.

What's Actually Happening.

The prompt is a specification, and specifications have a quality bar.

A vague ask ("add rate limiting to the API") and a real specification ("add per user rate limiting to, 100 requests per minute, sliding window, return 429 with a header, must not affect the endpoint, use the existing RateLimiter interface in rather than a new dependency") are not the same input wearing different clothes. They produce categorically different first drafts. The vague ask forces the model to guess at every decision you didn't make, which endpoint, what window algorithm, what response shape, what to do about existing code that already does something similar. Every guess is a chance for the output to diverge from what you actually needed, and every divergence is a hardening pass you'll have to run later.

Treat the prompt the way you'd treat a ticket you're about to hand to a competent contractor you've never met: they will do exactly what it says, not what you meant. Requirements, edge cases that matter, invariants that must hold, explicit constraints. If you wouldn't ship a ticket that vague to a human engineer, don't ship it to the model either.

Context is the difference between average output and your output.

A model with no context produces the statistically average solution to your prompt, reasonable, generic, and shaped by everything else on the internet rather than by your codebase. Feed it the neighboring code, the interface it needs to implement, the conventions file, one or two examples of "how we do this here," and its output has your patterns to imitate instead of the internet's. This is not a nice to have; it is the single highest leverage lever available to you, because it converts a blank page generation into a fill in the blank generation constrained by real, local precedent.

The failure mode to recognize: an engineer who complains that "the AI keeps writing code that doesn't fit our style" while pasting in a bare function signature and nothing else. The model isn't wrong to produce generic output, it was given a generic input. Context isn't something the model should infer; it's something you supply.

Push into the input what the model can reliably follow; keep for review what it can't.

Not everything belongs in the prompt, and not everything can be delegated to a spec. The dividing line is reliability. A concrete, checkable constraint, "return the existing type," "no new dependencies," "must be idempotent under retry", is something a model can follow consistently when told, and stating it up front prevents the violation for free. A judgment call, is this actually secure against this threat model? does this genuinely fit the surrounding architecture, or does it just compile?, is not something you can offload by writing a better sentence. That stays in your review, exactly as rungs 1 through 7 taught you, no matter how good the input was.

The mistake in both directions is costly. Under specifying and hoping review catches everything means you re litigate the same class of defect on every single generation, expensive, and it doesn't scale past you. Over trusting a well crafted prompt and skipping review means the judgment calls that were never going to be solved by better wording slip through unexamined. The skill is sorting correctly, every time: this constraint goes in the input, this concern stays in the review.

The durable parts of context are engineering assets, not chat scrollback.

A prompt you type once, use once, and forget is a wasted opportunity. If the constraint you just wrote applies to every handler in this codebase, not just this one, it belongs in a file, a conventions doc, an architecture note, a "how we write a handler here" example, that lives in the repository, gets reviewed like any other artifact, and gets loaded automatically for the next person's session, human or agent. The moment context lives only in one engineer's head or one chat transcript, every other engineer (and every other session) re derives it from scratch, re triggers the same defect class, and re does the hardening work you already paid for once.

This is the same instinct that produces a linter config instead of a comment in a PR review, or a shared test fixture instead of a copy pasted setup block. Context engineering done well looks exactly like that: versioned, reviewed, shared, and boring in the best sense.

A committed file like this is loaded automatically for every future session, the constraint gets stated once and applies to every generation after it, not just this one.

When output is wrong, the first question is about the input, not the code.

The reflex when generated code is wrong is to fix the code. The staff level reflex is to first ask: what was missing from the spec or the context that made this the model's best guess? Sometimes the answer really is "nothing was missing, this needed judgment", and then you fix the code and move on, because that class of error was never going to be prevented at the input layer. But often the honest answer is "I never told it about the existing retry wrapper" or "I didn't say idempotence was required", and in that case, fixing only the code fixes this one instance while leaving the input defective for the next ten generations that hit the same gap.

Spec driven iteration is a loop, not a one shot.

Good input design is not "write the perfect prompt once." It's regenerate, compare, and refine: write the improved spec, assemble the context, generate, and look at what's still wrong. If the hardening burden dropped, the input change earned its keep, keep it, and if it's durable, commit it. If the same defect class survived, the input wasn't the actual gap; go back to what you know about that failure mode (rungs 1, 7) and treat it as a review problem instead of chasing a prompt that will never fully close it.

The hardening burden is a measurable signal, not a vibe.

"That prompt worked better" is a feeling. "That prompt produced two hardening fixes instead of six, and one of the two was a judgment call no spec could have caught" is a measurement. Once you start counting what you had to fix after each generation, and, crucially, sorting each fix into "an input gap" versus "a judgment call", you get a real signal for whether your input design is improving over time, and a real argument for why a context file is worth committing. Teams that skip this step tend to either over invest in prompt perfecting (chasing judgment call defects that no spec will ever prevent) or under invest in it (re eating the same preventable defect on every task because nobody ever counted it). Track it for a handful of tasks and the pattern becomes obvious fast.

The Workflow (copy this).
Name the task and its current failure mode. What did you ask for, and what specifically had to be hardened afterward? Be concrete, "missing null check on line 40" is useful, "it wasn't quite right" is not.
Write the requirements the prompt never stated. What does correct output actually need to do? List it as if you were writing acceptance criteria, not a one line ask.
List the edge cases and invariants explicitly. What must never happen (data loss, non idempotent retries, a new dependency)? What must always hold (existing return type, existing error shape)? Write these as constraints, not hopes.
Assemble the context the model needs to imitate your codebase, not the internet's. The interface to implement, the neighboring file that shows the pattern, the conventions doc if one exists, one worked example.
Regenerate against the new input. Same task, deliberately better spec and context.
Diff the hardening burden. What needed fixing this time versus last time? Which defects disappeared because the input now rules them out? Which persisted because they were never an input problem?
Extract the durable, reusable part into a committed file. If the constraint or example applies beyond this one task, it belongs in the repo, a conventions doc, a context file the team loads by default, not in a chat transcript that evaporates.
Note the boundary you just drew. Which defect classes are now prevented at the source by the improved input? Which still require output review no matter how good the input gets? Keep both lists, you'll need the second one every time, and the first one tells you the input design worked.

Produce the Artifact.

Pitfalls.

Pitfall 1: Writing a longer prompt instead of a better one

The tell: your "improved" prompt is three paragraphs of prose restating the task in different words, but it still doesn't name a single concrete constraint, edge case, or invariant. Length went up; specificity didn't.

Fix: every sentence in the spec should be checkable, something you could look at the output and say yes/no it satisfied. If a sentence can't be checked that way, it's flavor text, not a requirement.

Pitfall 2: Supplying context that's stale or contradicts the actual codebase

The tell: you paste in an example from six months ago, or a convention that used to be true, and the model faithfully imitates a pattern the team has since abandoned. Now you're hardening against a defect you introduced by feeding it the wrong ground truth.

Fix: verify the context you're about to supply is still current before you supply it. Grep for the pattern in the live codebase, don't rely on memory of what it used to look like.

Pitfall 3: Treating input design as a substitute for review, not a complement to it

The tell: you write an excellent spec, feel confident about it, and skip your usual review pass because "the input was good this time."

Fix: input design reduces the volume and predictability of defects; it does not reduce the need to check for the judgment level issues, security, real architectural fit, correctness under load, that were never going to be solved by a better sentence. Review every generation as if the input had been mediocre, then notice how much less there is to find.

Pitfall 4: Letting good context live only in your session

The tell: you assembled exactly the right files and examples for this generation, it worked beautifully, and then it's gone, next week a teammate (or your next session) hits the same task with none of that context and reproduces the exact defects you already solved.

Fix: if the context would help the next person doing a similar task, it's not personal scratchpad material, commit it. That's the whole difference between a one off good prompt and a context engineering asset.

Pitfall 5: Overloading the spec with speculative constraints nobody asked for

The tell: your "improved" spec has grown to include constraints about future extensibility, configurability, or hypothetical use cases that have nothing to do with the actual task, you've smuggled scope creep in under the banner of "being thorough."

Fix: every constraint should trace to a real requirement, edge case, or convention that actually applies to this task. If you can't name why a constraint matters right now, cut it, the same discipline that keeps hand written code simple applies to specs.

Pitfall 6: Mistaking "the model followed the constraint" for "the constraint was correct"

The tell: you stated "use the existing Result type" and the model dutifully did, but the existing Result type was itself a bad fit for this new case, and now the output is compliant with your spec and still wrong.

Fix: the model following your instruction proves the input was clear, not that the input was right. Sanity check your own constraints against the actual problem before you lock them into the spec, a well followed bad instruction is still a bad instruction.

Terms Used.
Specification (spec): The concrete, checkable statement of what generated output must do, requirements, edge cases, invariants, and explicit constraints, as distinct from a vague ask that leaves those decisions to the model's guess.
Context window: The material supplied to the model alongside the prompt, neighboring code, interfaces, conventions, examples, that shapes output toward local precedent instead of generic, internet average patterns.
Invariant: A property that must hold no matter what path the code takes, e.g., "this operation is idempotent under retry", as opposed to a one time requirement that applies only to the happy path.
Constraint: An explicit boundary on the solution space, "no new dependencies," "use the existing error type", that a model can reliably follow once stated, and that therefore belongs in the input rather than being left to review.
Context engineering: The discipline of designing, versioning, and sharing the durable parts of a model's input, conventions docs, architecture notes, worked examples, as reviewed repository assets rather than one off, per session chat scrollback.
Input design exercise: The practice of treating a prompt and context pair as an engineering artifact to iterate on, regenerate, compare hardening burden, refine, rather than a single disposable ask.
Defect class: A category of recurring error (missing null check, wrong layer, insecure default) rather than a single instance, the useful unit for asking "does a better input prevent this at the source, or does it always require review?"

Going Deeper.

Read: Find a piece of committed context in your own codebase, a conventions doc, an AGENTS.md, an architecture note meant to be loaded by an assistant. Read it as if you were about to generate code against it. Is every sentence a checkable constraint, or is some of it vague enough that the model would still have to guess? Rewrite one vague section into checkable form.

Practice: Take a task where your first generation needed heavy hardening, pull the actual defects you had to fix. Redo the task as an input design exercise: write the improved spec, assemble the context, regenerate, and compare the hardening burden before vs. after using the artifact template above. Then extract the durable, reusable part into a committed context file, and write down which defect classes it now prevents at the source versus which still require your review no matter what.

Practice: Run the same input design exercise across three unrelated tasks over a week, keeping a running tally of defects sorted into "input gap" vs. "judgment call." At the end, look at the ratio. If most of your defects are input gaps, you have more committed context to write. If most are judgment calls, stop tuning prompts for this class of task and put your energy back into review.

Bridge to Rung 9: You've just learned to design better inputs for yourself, one task at a time. The next question is how to make good input, and good output, the default for an entire team, automatically, without every engineer having to rediscover this discipline individually. Rung 9, "Guardrails as Infrastructure," is about automating the catch at machine scale: shared context files and shared guardrails are two halves of the same move, the context file shapes what gets generated, the guardrail catches what still gets through. You've built the first half. Rung 9 builds the second.


Part 13. Guardrails As Infrastructure.

Rung 9, Guardrails as Infrastructure.
The pipeline is the reviewer now. Your job is to design it so it catches at machine speed what no human can catch at machine volume.

Tier: Expert Lesson handle: A guardrail pipeline design for a real or hypothetical AI assisted team: every defect family from rungs 2, 6 mapped to the automated gate that catches it, an explicit statement of where the human review gate stays and why, and one named calibration decision that keeps engineers using the gates instead of routing around them.

Intuition.

Picture an assembly line that used to be run by five skilled machinists, each inspecting their own work by eye before it moved to the next station. That worked fine at five parts an hour. Now the line runs at five hundred parts an hour, the machinists didn't get worse, but eye inspection at that volume is not a slower version of the same process, it's a different process: spot checks, fatigue, things sliding through on a Friday afternoon. The plant that survives the speed up doesn't ask its machinists to somehow inspect faster. It puts calipers, laser scanners, and go/no go gauges on the line itself, and it reserves the machinists' trained eyes for the handful of judgment calls a gauge can't make.

That is the situation every AI assisted team is now in, whether they've admitted it or not. Rungs 1 through 6 taught you to be a good machinist, read the diff, trace the main path, distrust the dependency, spot the insecure pattern, catch the tautological test. Those skills are real and they don't stop mattering. But they were built for a world where the volume of generated code matched the volume a careful human could review. That world is gone. A handful of engineers with AI assistance can now produce more diffs in a week than they used to produce in a quarter, and no amount of individual diligence scales linearly with that. Something has to give: either review quality degrades, review becomes the bottleneck that erases the productivity gain, or, under enough deadline pressure, review gets skipped outright. That last outcome is the quiet catastrophe: skipping review doesn't just introduce risk, it returns the entire team to the plausibility trap from rung 1, except now at ten times the surface area and with nobody watching.

The expert move is not "review harder." It's "review less, by machine, for everything a machine can check, and reserve the scarce, expensive resource of human judgment for what a machine genuinely cannot verify." This rung is about building that machine: a pipeline of gates, SAST, dependency and secret scanning, type checking, coverage and mutation testing, review policy, engineered specifically against the failure profile of AI generated code, not just bolted on as generic best practice. Every rung before this one taught you a lens for catching a defect with your own eyes. This rung teaches you to encode that lens into infrastructure, so it fires on every diff, every time, without needing you to be paying attention.

Note what this is not. It is not "add a linter and call it done", a default rule set catches generic mistakes, not the specific failure modes of your team's AI assisted output. It is not "review less carefully because the machine has it covered", a badly calibrated gate creates false confidence, which is more dangerous than no gate at all. And it is not a replacement for the judgment built in rungs 1 through 8, it's that judgment, encoded, running continuously, so the human version of it can be reserved for the cases that genuinely need a human.

What's Actually Happening.

Personal discipline has a throughput ceiling.

Manual review, everything rungs 1 through 6 trained, has a hard ceiling on how much code one attentive human can process per day without the quality of attention dropping. That ceiling didn't move when AI assistance arrived; only the volume of code needing review did. When volume crosses the ceiling, one of three things happens: the team's velocity gain from AI evaporates because review becomes the new bottleneck, review quality silently degrades as reviewers skim instead of trace, or review gets skipped under deadline pressure. All three are bad, and the third is the one that actually happens most often in practice, because nobody schedules a meeting to announce "we're going to start skipping review", it just erodes, PR by PR, until it's the norm.

The gate per defect family principle.

The core design move is to take every defect family a human reviewer was trained to catch and ask: is there a deterministic, automatable check for this? If yes, it becomes a gate, and it runs on every single diff without exception or fatigue. If no, if catching it genuinely requires understanding intent, context, or business logic, it stays a human review responsibility, and you make sure the human reviewer's attention is pointed at exactly that residual set rather than diffused across everything. This is not "add more CI steps." It's a deliberate audit: rung 2's unread logic risk gets a static analysis / linter rule tuned to the insecure pattern families from rung 5; rung 4's hallucinated or malicious dependency risk gets a supply chain scanner gating the lockfile before merge, not after; rung 5's insecure patterns get SAST rules keyed to those exact patterns; rung 6's tautological tests get a coverage and mutation gate that fails when tests pass against deliberately broken code. Secret scanning and strict type checking round it out, the model's habit of inlining a credential or hallucinating an API surface becomes a build failure instead of a production incident.

Every machine checkable defect family gets a gate; only what a rule genuinely can't decide reaches the human reviewer.

Signal to noise is the whole game.

A guardrail that fires constantly on things that don't matter trains engineers to click through it without reading it, and the day it fires on something real, it gets clicked through too. This is worse than having no gate at all, because it launders unreviewed risk under the appearance of a process that supposedly caught it. Calibrating a gate is not a one time setup task; it is ongoing tuning of thresholds, rule sets, and severity levels so that a failing gate reliably means something is actually wrong. A noisy linter rule that flags fifty false positives a week for one real catch will get suppressed at the repo level within a month, and then it catches nothing, including the one time it would have mattered.

A worked example: the dependency gate.

Take rung 4's hallucinated dependency risk concretely. A model asked to add retry logic invents an import for a package that sounds plausible, that either doesn't exist, or exists as an abandoned or squatted package with a different maintainer than the one the model implied. Personal discipline says: the reviewer should recognize an unfamiliar package name and go check it. That works until the twentieth PR of the week introduces a new dependency and the reviewer, tired, assumes the author already checked. The gate version of the same defense doesn't get tired: a supply chain scanner runs on every lockfile change, before merge, and fails the build if the package is unpublished, has no meaningful maintenance history, or matches a known typosquat pattern. The reviewer's job shrinks to "the gate is green, so I don't need to re verify package provenance by hand", freeing their attention for the judgment call the gate can't make, like whether adding this dependency at all was the right architectural choice.

Speed is part of the design, not an afterthought.

A gate that takes twenty minutes to run gets skipped, deferred, or run in a separate branch that quietly diverges from what actually merges. Fast feedback loops are a security property, not just a developer experience nicety, a check that runs in the time it takes to get coffee gets respected; a check that runs overnight gets bypassed with and a promise to fix it later that nobody keeps. Budget engineering effort for making the highest value gates fast, even if that means running a cheaper subset on every push and the expensive full sweep on a schedule or before merge.

Blast radius determines where you spend assurance budget.

Not every part of a codebase deserves the same gate intensity. The payment path, the auth boundary, anything touching customer data, anything that becomes a supply chain dependency for other teams, these deserve the heaviest, slowest, most exhaustive checks, blocking merge outright. An internal admin tool's cosmetic component doesn't need the same weight. Layered defense means budgeting assurance in proportion to what happens if the defect ships, not applying one uniform gate everywhere, uniform gates end up simultaneously too heavy for low risk code (breeding resentment and workarounds) and too light for high risk code (the exact place you can least afford a miss).

The human gate has to be redesigned deliberately, not left as a leftover.

Once machine catchable defects move into automated gates, the human review that remains should not be "the same review as before, minus whatever the machine now does." It should be redesigned around what's left: policies for which categories of change need heavier scrutiny (large generated blocks, new dependencies, anything touching a security boundary), provenance so a reviewer knows a diff was AI generated and can calibrate their skepticism accordingly, and tooling that actively surfaces the residual risk signals, new dependency introduced, security sensitive file touched, unusually large diff, rather than expecting the reviewer to notice them by scanning a wall of green checkmarks. The human gate earns its cost by being pointed precisely at what automation cannot resolve: does this change actually serve the intent it claims to, and is there a subtler risk no rule anticipated.

No single layer is sufficient, assume something slips through.

Even a well designed gate system misses things; that is a description of reality, not a design failure. The expert response is not to keep stacking more pre merge gates until the false sense of completeness feels earned, it's to instrument production so that what slips past the pipeline gets caught there instead: anomaly detection, runtime monitoring, alerting tied back to the same defect families the pipeline targets. The gates and production monitoring are one system, not two; the pipeline reduces what reaches production, and production observability catches the residual.

The pipeline as encoded judgment, not a replacement for it.

It's worth naming explicitly what this rung is and isn't claiming. The pipeline doesn't replace the judgment rungs 1, 8 built, it encodes the mechanical, repeatable parts of that judgment so they run without depending on a human's attention span. The linter rule encodes your trained eye for the insecure pattern family from rung 5. The dependency scanner encodes the "have I actually verified this package exists and is maintained" check from rung 4. The coverage and mutation gate encodes the "would this test fail if the code were wrong" question from rung 6. What doesn't encode, what still needs a human, is the question no rule can be written for: does this change actually serve the stated intent, and is there a risk here that nobody anticipated because it's genuinely novel. Designing the pipeline well is itself a skill built on having done the manual version first; you cannot write a good linter rule for a defect pattern you've never learned to spot by eye.

The Workflow (copy this).
Enumerate the defect families your team actually produces. Pull the concrete list from rungs 2, 6: unread/unverified logic, hallucinated or malicious dependencies, insecure code patterns, tautological or low efficacy tests, swallowed errors, inverted conditions. Don't design from a generic "best practices" checklist, design from what your team's AI assisted output actually tends to get wrong.
For each defect family, ask: can a machine check this deterministically? If yes, it's a gate candidate. If the answer requires understanding business intent or subtle context, it stays with the human reviewer, write that down explicitly so it doesn't silently fall through the cracks between "the machine's job" and "someone's job."
Select and configure the specific tool per gate. SAST/linters tuned to your insecure pattern list, dependency and supply chain scanning gating the lockfile pre merge, secret scanning on every commit, strict type checking / compilation as a build breaking step, coverage and mutation testing to expose tautological suites. Off the shelf defaults are a starting point, not the finish line, tune rule sets to your actual failure profile.
Assign blast radius, not uniform weight. Identify the highest risk surfaces (auth, payments, data access, anything that's a dependency for other teams) and make the gates there blocking and exhaustive. Let lower risk surfaces run a lighter, faster gate so engineers aren't punished uniformly for low stakes changes.
Redesign the human gate around the residual. Write an explicit policy: which changes require heavier human review (new dependency, security sensitive diff, large AI generated block, anything the automated gates don't cover), and what provenance/disclosure information the reviewer sees before they start.
Instrument the pipeline for its own noise. Track false positive rate, override/bypass frequency, and time to green per gate. A gate nobody trusts is a gate everyone routes around, measure trust indirectly through behavior, not intention.
Tune at least one calibration deliberately. Pick the noisiest rule and either fix its signal or demote it to non blocking; pick the highest blast radius uncovered check and make it blocking. Do this as an explicit, named decision, not an ambient drift.
Layer in production observability for what the pipeline will still miss. No gate stack is complete; wire monitoring/alerting tied to the same defect families so misses are caught post merge instead of never.
Revisit the whole system on a cadence. Defect profiles shift as the AI tooling and the team's usage patterns shift. A guardrail system tuned once and never revisited decays into either noise (over time, more false positives accumulate) or blind spots (new defect patterns emerge that no gate targets).

Produce the Artifact.

Pitfalls.

Pitfall 1: Treating "turn on the linter" as the finished job

The tell: the team enables a default SAST ruleset or a popular linter config out of the box, declares the guardrail work done, and never tunes it against the team's actual defect profile.

Fix: audit which of your actual recurring defect families (from rungs 2, 6) the default config catches, and which it doesn't. Add or configure rules for the gaps. A default ruleset is a starting point, not a threat model specific design.

Pitfall 2: A noisy gate that trains engineers to ignore it

The tell: a check fails routinely on things that turn out to be fine, engineers develop a habit of clicking through or adding a suppression comment without reading the finding, and nobody remembers the last time the gate actually caught something real.

Fix: track override/bypass rate per gate. If it's high, the gate needs tuning or removal, a gate that's routinely ignored is providing negative value, because it creates the appearance of a check without the substance of one.

Pitfall 3: Uniform gate weight regardless of blast radius

The tell: a one line docs change and a change to the payment authorization path go through the identical gate sequence, at the identical intensity, taking the identical time.

Fix: tier your gates by blast radius. Reserve the slowest, most exhaustive, most blocking checks for the surfaces where a miss is expensive; let low risk changes move fast. This is not favoritism, it's budgeting a scarce resource (review latency, CI compute, human attention) where it matters.

Pitfall 4: Leaving the human review gate undesigned

The tell: after automating everything a machine can catch, the human review step is still "read the whole diff the same way you always did", nobody redefined what's left for the human to actually look for.

Fix: write an explicit policy for what triggers mandatory human review (new dependency, security sensitive surface, large generated block) and what information the reviewer is handed (provenance, what the automated gates already checked). Point the scarce human attention at the residual, not at re covering ground the pipeline already covers.

Pitfall 5: Believing the pipeline is complete

The tell: the team treats "all gates green" as equivalent to "verified safe," with no production side instrumentation watching for the defect categories the pipeline targets.

Fix: assume slippage. Wire monitoring and alerting for the same defect families your gates target, so a miss is caught in production quickly rather than discovered by an incident report months later.

Pitfall 6: Confusing gate existence with gate calibration

The tell: leadership reports "we have SAST, dependency scanning, and secret scanning" as if the mere presence of these tools is the deliverable, without any evidence the rules are tuned to catch what this team's AI assisted output actually produces.

Fix: for every gate, be able to name a specific real defect it would have caught in the last quarter, and a specific false positive it recently threw. If you can't name either, the gate hasn't been calibrated, it's decoration.

Terms Used.
Guardrail (in this context): An automated check embedded in the development pipeline, a linter rule, a scanner, a build time type check, a coverage gate, that catches a specific defect category on every diff without depending on a human noticing it.
SAST (Static Application Security Testing): Analysis of source code without executing it, used to flag insecure patterns, the automated counterpart to the manual insecure pattern review from rung 5.
Supply chain scanning: Automated checking of dependencies (and their transitive dependencies) for known vulnerabilities, malicious packages, typosquats, or deprecated/abandoned packages, gating the lockfile before a hallucinated or compromised dependency reaches it.
Mutation testing: A technique that deliberately introduces small bugs ("mutants") into code and checks whether the test suite fails; a suite with low mutation kill rate is one that would pass even if the code were subtly wrong, the automated counterpart to spotting tautological tests by hand from rung 6.
Blast radius: The scope of potential damage if a given code path fails or is compromised, used here to decide how much assurance budget (gate intensity, blocking vs advisory, review depth) a given surface deserves.
Signal to noise ratio (of a gate): The proportion of a gate's failures that correspond to a real defect versus a false positive. Low signal to noise trains engineers to ignore the gate, which quietly nullifies its value.
Provenance (of a change): Metadata disclosing how a change was produced, whether and how much AI assistance was involved, surfaced to a human reviewer so they can calibrate scrutiny appropriately.
Layered defense: The security principle that no single control is assumed sufficient; controls are stacked so that a miss at one layer (a gate) is more likely to be caught at another (human review, production monitoring).

Going Deeper.

Read: Pick one real gate your team already runs, a linter config, a SAST rule set, a dependency scanner policy, and pull up its actual findings history for the last month. Classify each finding as a true catch or a false positive. Compute the ratio. If you don't like the number, that gate is your first calibration project.

Practice: Take the defect family list from rungs 2, 6 and, for your own team's codebase, fill out the artifact's gate map honestly, including the blank cells where no gate exists yet. The blanks are the actual work item; a completed map with no gaps usually means the exercise wasn't done rigorously.

Practice: Find one gate in your pipeline that engineers routinely bypass or suppress, and either fix its signal to noise or make the case for removing it entirely. A guardrail that's ignored is strictly worse than an honest absence of a guardrail, because it creates false confidence.

Bridge to Rung 10: You've now moved from personal craft (rungs 1, 8) to encoding that craft into machine enforced infrastructure (this rung), but infrastructure alone doesn't sustain itself. Someone has to decide which gates matter, fund the tuning work, set the norm that bypassing a gate is a notable event rather than a routine one, and model what good judgment looks like when the pipeline is silent. Rung 10, "Leading a Team That Ships AI Assisted Code Safely," is about shaping that surrounding culture, the practices, norms, and incentives that determine whether the guardrails you just designed get maintained, respected, and evolved, or quietly decay into a green checkmark nobody trusts.


Part 14. Leading A Team Shipping Ai Code.

Rung 10, Leading a Team That Ships AI Assisted Code Safely.
The master's job is not to write hardened code, it's to make hardened code the path of least resistance for everyone else.

Tier: Master Lesson handle: A one page team standard for shipping AI assisted code: written norms (who owns it, what "done" means, why "the AI wrote it" is never a defense), the shared infrastructure that makes good output cheap and bad output visible, a description of how you personally model rigorous self review, the three organizational pathologies you're watching for, and a short, specific defense of hardening time addressed to a leader who has just heard "AI makes us 10x faster."

Intuition.

Every rung before this one assumed a single person at a keyboard, hardening their own output. That person could hold the whole practice in their head, read before running, verify before trusting, question before merging. Rung 10 removes that assumption. You are no longer the only line of defense. You are responsible for whether the twenty people around you have any defense at all.

Think about what happens to a safety practice the moment it stops being one person's discipline and becomes a team's default. A single careful engineer can compensate, by sheer will, for a codebase with weak guardrails and no shared conventions, for a while. A team cannot. Multiply careful individual habits across twenty engineers under quarterly velocity pressure and what survives isn't the median engineer's diligence, it's the path of least resistance the system offers. If the fastest way to ship is to accept the AI's output and move on, that is what most of the team will do most of the time, regardless of what the onboarding doc says about "reading everything carefully." Culture is not what's written down. Culture is what's rewarded when nobody's watching and the deadline is real.

This is why leadership at this rung is systems design, not sermon giving. You are not trying to make everyone more virtuous. You are trying to arrange incentives, defaults, and infrastructure so that the virtuous path and the fast path are the same path, and so that when they diverge, the gap is visible before it becomes an incident.

And you have to do this while holding a tension that does not resolve, because it is not a puzzle with a hidden answer, it is two true things pulling in opposite directions at once. AI assisted development genuinely does make teams faster; that speed is real, it is valuable, and denying it to score a caution point makes you useless to the business. AI assisted development also genuinely multiplies every defect family this entire ladder has spent nine rungs cataloging, plausible looking bugs, unread dependencies, unvetted security surface, untested edge cases, misfit architecture, badly specified inputs, unguarded pipelines. Denying that to chase a velocity number makes you dangerous. The leader's actual job is to hold both truths simultaneously and design a practice that captures the first without inheriting the second. Anyone who tells you this is a solved problem with a clean answer has not shipped enough AI assisted code to have been burned yet.

What's Actually Happening.

The norm that has to be written down, not assumed.

Most teams leave the ownership question dangerously implicit. Everyone sort of knows that whoever clicks merge is responsible, but "sort of knows" evaporates under deadline pressure and reappears, fully formed, in the incident postmortem, as an argument about whose fault it was. Write it down before you need it: the human who merges owns the code completely, regardless of what generated it. Not "mostly owns." Not "owns it along with the tool." Owns it, full stop, the same way they'd own code they typed themselves at 2am from a Stack Overflow answer they didn't fully understand.

The corollary has to be written down with equal explicitness: "the AI wrote it" is never an acceptable answer in a code review, a design discussion, or a postmortem. Not because it's rude to the tool, but because it's a category error, it answers a question about causation ("how did this line come to exist") when the question actually being asked is about accountability ("who is answerable for it being here"). The moment a team lets that answer stand once, it has established that generated code carries a lower bar of accountability than typed code, and every engineer on the team will, rationally, not maliciously, route more of their risk through the lower accountability channel.

The standard every merged change must clear.

Rung 1 introduced the comprehension gate for an individual: could you explain this to a colleague without pointing at the tool? At team scale this becomes a merge time standard, not a personal habit, and it needs to be legible enough that a reviewer can check it without reading the author's mind. Comprehension, not generation, is what the team is shipping. A PR where the author cannot answer "why this approach and not the obvious alternative" or "what happens if this input is empty" is not ready, no matter how clean the diff looks or how fast it arrived. This is the single written norm that does the most load bearing work, because it's the one norm that, if it holds, makes most of the others self enforcing.

Culture is what the most senior person in the room visibly does.

You can publish the best written standard in the company and it will lose to what the staff engineer actually does with their own pull requests. Junior and mid level engineers do not calibrate diligence off the document, they calibrate off the most senior visible behavior. If you, as the staff engineer, merge your own AI assisted changes with a cursory glance because you're confident in your own judgment, you have just taught the whole team, wordlessly and far more effectively than any onboarding doc, that this is what "confident" senior engineers are allowed to do. The lesson lands whether or not you intended to teach it.

The fix is not a slogan, it's a visible habit: model the hardening rigor on your own changes, out loud, in public channels. Leave review comments on your own draft PRs narrating what you checked and why. Say, in standup, "I caught a dependency license issue in my own AI generated PR yesterday, here's how." The goal isn't performance for its own sake, it's making the rigor observable, because observable rigor is the only kind that propagates.

Guardrails and shared context as team infrastructure, not personal discipline.

Rung 9 built the automated guardrail pipeline; rung 8 built the shared context and convention files that steer generation toward house patterns before a human ever reviews it. At team scale, these stop being one engineer's tooling and become the substrate the whole team stands on. An individual's memory of "always check the license on new dependencies" does not scale past one person. A CI gate that fails the build on an incompatible license scales to everyone, including the new hire who has never read the standard. Your job as the leader is to make sure this infrastructure exists, stays current as the codebase and its risks evolve, and, critically, is the easy path. If following the guardrails is slower or more annoying than bypassing them, people will bypass them, and they will not tell you.

What "infrastructure" buys you that a memo doesn't.

A memo asking engineers to "please check licenses" competes, every single day, with a deadline that doesn't care about licenses. A CI check that fails the build on an incompatible license doesn't compete with anything, it simply runs, every time, on everyone's diff, including the diff from the contractor who joined last week and never read the memo. This is the entire argument for treating rungs 8 and 9 as team infrastructure rather than personal habits: infrastructure doesn't get skipped under pressure the way a good intention does. Your job is not to write a better memo. It's to find the places where the team is currently relying on a memo and replace them with something that runs automatically.

The three pathologies that appear at organizational scale and nowhere else.

These do not show up when one person hardens their own code. They are specifically what happens when AI assisted generation meets an organization's existing incentive structures, and they are why this rung exists as a distinct skill from the first nine.

Velocity metric distortion. If the team is measured on PRs merged, story points closed, or features shipped per sprint, then AI assisted generation will inflate every one of those numbers immediately, and hardening time, which produces no visible output of its own, will read as friction against the metric that's actually being watched. An engineer who spends an extra hour reading a dependency's source before adding it looks, on the dashboard, slower than one who didn't. Left unmanaged, the metric quietly punishes exactly the behavior the whole ladder has been teaching.

Skill atrophy. Engineers who spend a year accepting AI output without building the muscle of understanding it eventually reach a point where they cannot debug what they've shipped, cannot review a colleague's diff with any real authority, and cannot function without the tool present. This is not a hypothetical, it's the predictable result of comprehension being optional in practice even when it's mandatory on paper. It shows up months late, in an incident where nobody on the team can explain the code that's currently on fire.

Review rubber stamping. As AI assisted output increases the volume and frequency of diffs, review capacity does not increase to match. The review process that was rigorous at ten PRs a week quietly degrades into approval shaped noise at forty. Nobody decided to stop reviewing carefully; the volume simply outpaced the attention available, and the team's actual safety net silently became decorative.

All three pathologies share a signature: they are invisible in the metrics that leadership usually watches, and visible only in the metric that matters, incident rate, security findings, and the team's honest answer to "could you explain this code."

Making the business case in the room where it's actually decided.

Someone above you has heard "AI makes us 10x faster" and is going to ask why your team isn't shipping 10x. Refusing to engage with that pressure doesn't make it go away; it just means someone else answers the question for you, usually badly. The answer that actually holds up is this: the sustainable speedup is the raw generation speedup minus the cost of every incident, security exposure, and unmaintainable code debt that unhardened generation produces down the line, and that net number, not the raw one, is what the business should be optimizing for. A team that ships fast and then spends the next quarter firefighting the incidents that fast shipping produced has not actually shipped faster; it has borrowed velocity from its future self at a punishing interest rate. The team should be measured on whether it ships reliable software faster, not merely more software faster, and hardening time is the line item that keeps the two from diverging.

The Workflow (copy this).
Write the ownership norm down and put it somewhere everyone reads. The merger owns the code completely; "the AI wrote it" is not an answer in review or postmortem. Do this before an incident forces the conversation, not after.
Write the comprehension standard as a merge gate, not a suggestion. Every PR must survive "explain this without pointing at the tool" from any reviewer. Make it a stated review criterion, not an unstated expectation.
Stand up the shared infrastructure as team property. The guardrail pipeline from rung 9 and the context/convention files from rung 8 belong to the team, not to whoever built them first. Assign an owner for keeping them current as the codebase changes.
Model the rigor on your own changes, visibly. Narrate your own hardening process in PRs and standups. Assume the most junior engineer on the team is calibrating off exactly what you do, because they are.
Instrument for the three pathologies specifically. Watch velocity metrics for signs they're rewarding volume over hardening time. Watch for engineers who can't explain code they've shipped. Watch review turnaround time and comment depth for signs of rubber stamping as diff volume rises.
Set a review policy scaled to actual capacity, not aspirational capacity. If diff volume from AI assisted generation has outpaced review bandwidth, say so explicitly and fix the bandwidth or the volume, don't let the review bar silently erode instead.
Prepare the business case before you're asked for it. Have the net of incidents argument ready in one paragraph, with your own team's numbers if you have them, before a leader asks why you're not moving faster.
Review the standard itself on a cadence. The specific risks change as the codebase, the tooling, and the team's experience change. A standard written a year ago and never revisited is already stale.
Treat every incident involving AI assisted code as a system signal, not an individual failure. If a hardened process still produced an incident, ask what in the system let it through, the guardrail that didn't fire, the review that rubber stamped, the norm that wasn't actually enforced, before you ask what the individual should have done differently.

Produce the Artifact.

Pitfalls.

Pitfall 1: Leaving ownership implicit until an incident forces the conversation

The tell: nobody can point to where "who owns AI generated code" is written down, but everyone assumes they know the answer, and the answers disagree the moment something breaks in production.

Fix: write the ownership norm down before you need it, not during the postmortem. A norm negotiated under blame pressure is a worse norm, negotiated worse.

Pitfall 2: Preaching the standard while your own PRs don't meet it

The tell: your onboarding doc says "read everything carefully" and your own recent PRs show minimal self review comments, fast merges, and no visible evidence you traced the edge cases you're asking juniors to trace.

Fix: narrate your own hardening process publicly, especially when it's slower than it would otherwise be. The visible behavior is the actual standard; the document is just decoration on top of it.

Pitfall 3: Optimizing the metric that's easy to see instead of the one that matters

The tell: leadership dashboards show PRs merged, velocity, and story points, and nobody is tracking incident rate, security findings, or comprehension gate failures per team.

Fix: put the net of incidents metric next to the raw velocity metric wherever leadership looks at either one. A number that isn't tracked doesn't exist to the people making resourcing decisions.

Pitfall 4: Letting review capacity silently fall behind diff volume

The tell: review turnaround times have dropped even as diff volume has risen, and nobody flagged it as a tradeoff, it just quietly happened, and "approved" started meaning something thinner than it used to.

Fix: track review depth (comment count, time spent, not just turnaround) as diff volume grows. If depth is falling as volume rises, either add review capacity or slow the volume, don't let the bar erode by default.

Pitfall 5: Treating "AI makes us faster" and "AI makes us riskier" as a debate to win

The tell: you find yourself either agreeing enthusiastically with a leader's "we're 10x faster now" or pushing back with pure caution, either way, presenting one half of the truth as if it were the whole answer.

Fix: hold both halves in the same sentence, every time. "Yes, and the sustainable version of that speedup is net of the incidents that unhardened generation causes, here's what we're doing to keep that net positive." Refusing to pick a side is the correct position, not a dodge.

Pitfall 6: Waiting for an incident to build the guardrail infrastructure

The tell: the team keeps discussing "we should really have a shared context file" or "we should really automate the license check" and it stays a discussion, not infrastructure, until something breaks and forces the investment.

Fix: treat rung 8 and rung 9 infrastructure as a standing team responsibility with an owner and a review cadence, the same way you'd treat CI itself, not a nice to have that gets built after the first incident makes the case for you.

Terms Used.
Ownership norm: The explicit, written statement that the human who merges a change owns it completely regardless of its origin, the foundational rule that prevents "the AI wrote it" from ever functioning as a deflection of accountability.
Comprehension gate: The merge time standard requiring that the author can explain a change's approach and edge case behavior without pointing at the generating tool. Introduced at the individual level in rung 1; institutionalized as a review criterion at this rung.
Velocity metric distortion: The organizational pathology in which metrics tracking output volume (PRs merged, features shipped) rise under AI assisted generation while quietly penalizing the hardening time that would otherwise prevent the incidents those metrics don't capture.
Skill atrophy: The gradual loss of an engineer's ability to debug, extend, or reason about code they habitually accept without understanding, a slow forming risk that surfaces months after the habit takes hold, usually during an incident.
Review rubber stamping: The silent degradation of a code review process from genuine scrutiny into pro forma approval, typically caused by diff volume outpacing review capacity without anyone explicitly deciding to lower the bar.
Net sustainable speedup: The business case framing that nets the raw velocity gain from AI assisted generation against the cost of incidents, security exposure, and maintainability debt it produces, the number leadership should actually be optimizing for, as opposed to raw output volume.
Modeling rigor: The leadership practice of visibly performing the hardening standard on one's own work, on the premise that junior engineers calibrate their own diligence off the most senior person's observed behavior, not off written policy.
Path of least resistance (organizational): The behavior a system rewards by default once written norms meet real incentive pressure, the actual determinant of team culture, as distinct from what's documented in an onboarding guide.

Going Deeper.

Read: Find one incident postmortem, yours or a public one, that involved AI generated code. Trace which of the three pathologies (metric distortion, skill atrophy, rubber stamping) was actually present, and whether the postmortem named it or blamed an individual instead.

Practice: Draft the one page team standard from the artifact template above for a team you actually work on or lead, not a hypothetical one. Fill in real owners and real cadences, not placeholders. Then ask one colleague to try to break it: where does it fail under real deadline pressure?

Practice: Pick one of the three pathologies and find one piece of evidence, this week, that it is or isn't currently present on your team. Don't theorize about it, pull the actual velocity dashboard, ask one engineer to explain their last AI assisted PR from memory, or read the last five approved reviews and time how long they took. The pathologies are easy to nod along with in the abstract and easy to miss in the specific instance that's happening right now.

Capstone / The whole ladder: Ten rungs ago this ladder started with a single, narrow discipline: read the code before you run it, and never let a tool's confidence substitute for your own understanding. Every rung since has been that same discipline applied to a wider and wider surface. Rung 2 taught you to read for what the code actually does. Rung 3 taught you correctness first, before design or style. The middle rungs pushed comprehension outward into everything a change touches but doesn't announce, the dependencies it pulls in, the security surface it opens, the tests that would actually fail if it were wrong, the architectural fit it either respects or quietly violates, the inputs and prompts that shape what gets generated in the first place. Rung 9 turned personal discipline into automated guardrails so the practice didn't depend on any one person's vigilance holding up under pressure. And this final rung takes the last step, the one that has nothing to do with reading code at all: designing the team, the incentives, and the culture so that the other nine rungs are the default behavior of everyone on it, not the special discipline of the one engineer who read this ladder. The tool got faster. Your job was never to slow it down, it was to make sure that speed was still yours to answer for, at every scale, from the line you personally read to the organization you lead.


Part 15. Debug.

Hardening AI Generated Code: Debugging at Staff Level.
Debugging generated code is debugging code whose author had no mental model, because the "author" was a next token predictor and the human who owns it merely accepted it. That gap changes the whole playbook: your first suspect is not the logic but the fact that nobody, including you, ever truly comprehended this code. The staff move is to debug the provenance as fast as you debug the behavior.

The concepts ladder ends with a load bearing rule: the human who accepts the code is its author, fully and without discount (concepts). When generated code fails in production, that rule is what makes debugging it harder than debugging your own, you're reverse engineering a merge you never fully understood, hunting a defect signature that isn't the human one. This playbook is how you corner it fast.

How this layer fails.

Generated code fails in shapes that map directly to the failure families the ladder catalogs. Learn the taxonomy and half of triage becomes pattern recognition:
The plausibility masked bug. Reads correct, ran wrong. The function inverted a boundary condition, flipped a comparison, or chose a plausible but wrong default while getting all the surrounding structure perfect. It survived review precisely because it reads like an expert wrote it (rung 1).
The silent omission. The model handled four cases beautifully and dropped the fifth, the duplicate insert, the empty list, the concurrent caller, with no marker where the missing branch should be. The bug is an absence, which is the hardest thing to see in a diff.
The drift bug. Several helper functions deep, a long generation quietly started solving a slightly different problem than the one you posed. On target at the top, subtly off at the bottom. Each piece looks reasonable; the aggregate answers the wrong question.
The hallucinated API runtime bomb. A fabricated method, argument, or return field that survived reading (it looked right) and even compilation (in dynamic languages), then fires only on a rarely hit code path in production.
The dependency surface failure. Works on your laptop, wrong in prod: a version resolved differently, a deprecated API that's been removed upstream, a transitive package the model dragged in, or, the nightmare end, a malicious slopsquatted package doing exactly what it was planted to do.
The tautological test failure. Not a code bug you can see, a testing bug. The suite is green because the generated tests re encoded the code's own defect as the expected value, so the tests and the bug agree. The failure is that your safety net never had a hole where the bug was.
The foreign pattern integration failure. The change was correct in isolation and wrong in context: it reached through a layer, duplicated a utility with subtly different behavior, or introduced a competing pattern that collides with the rest of the system under load.
The convenient but unsafe default. The model widened a permission, loosened validation, or set a CORS wildcard "to make the example work," and that default is now the security incident.

The triage sequence, the first fifteen minutes.

Order matters because the fastest to check, highest prior suspects come first. Do not start with the logic, start with what's cheap and statistically likely for this kind of code.

First: establish provenance. Was the failing code AI generated? Which parts, and what context did the model have? This is the single most valuable fact in the first minute, because it tells you which defect signature to hunt (hallucinated APIs, boundary inversions, omissions, unsafe defaults) instead of the human one (typos, off by ones you'd have made yourself). This is why provenance disclosure in the PR belongs in your setup (tools), at 2am it's the difference between minutes and hours.

Second: re read the code against what you assumed it did. The most common root cause is that the code never did what everyone believed it did, the belief came from fluency, not comprehension. Read the actual failing block line by line, against a one sentence statement of its intent, the way rung 3 demands. Half the time the bug is right there: the dropped error case, the inverted condition, the API that isn't real. You're checking the plausibility trap first because it's the most likely trap.

Third: distrust the tests that are still green. If a suite covers this code and it's passing while prod burns, that is information, probably that the tests are tautological (rung 6). Don't take green as exoneration; take it as a lead. A test that passes over a live bug is testing the wrong thing, and finding which wrong thing often points straight at the defect.

Then: reproduce at the boundary. Reproduce with the inputs the model was statistically unlikely to weight, empty, null, boundary, duplicate, malformed, concurrent, because that's where generated defects cluster. Don't reproduce with the happy path example; that's the one case the code is most likely to get right.

The logic of the order: provenance tells you what kind of bug, re reading catches the plurality of them cheaply, the green tests are a free lead you'd otherwise ignore, and boundary reproduction aims your repro attempts where the odds are best.

Localizing the fault, cutting the search space.

Commit bisection, but weighted. Standard across commits still works, but bias your priors: a commit known to contain a large accepted generation is a far hotter suspect than a hand written one of the same size. Bisect to the commit, then don't stop there.

Bisect within the generated block. The characteristic mistake is that the change was too large to have been read line by line, so the bug is hiding in volume. Cut the generated diff in half: disable, stub, or revert half the generated change and see if the symptom survives. Because generated changes are often loosely coupled local optima rather than tightly integrated logic, they bisect cleanly, you can frequently amputate half and still run. This is the domain specific move: the search space isn't just commits, it's the unread interior of one commit.

Diff intent against behavior. Write the one sentence intent, then instrument what the code actually does at each step, and find the first point where observed behavior diverges from intent. For drift bugs this is the only reliable localization, the code is locally reasonable everywhere, so line by line reading doesn't flag it; you find the drift by watching where the running behavior peels away from the goal.

Verify the dependency surface early when environments differ. If it works locally and fails in prod, suspect the dependency layer before the logic: diff the resolved lockfile between environments, check whether an API the code calls was deprecated or removed in the version prod actually loaded. This cuts an entire category out of the search in one check.

Binary search the inputs, not just the code. Narrow from "some inputs fail" to the exact class that fails, is it all empties, or only empty plus concurrent? The failing input class usually names the omitted case directly.

The hard bugs.

The tautological test heisenbug. The suite is comprehensive, green, and lying. The tests were generated from the same flawed source as the code, so they assert the code's buggy output is the expected output, code and tests agree because they came from one place. It's a heisenbug of confidence: every signal you'd normally trust says "fine." Corner it by attacking the tests, not the code: run mutation testing and watch which mutations survive (a surviving mutation is a test that can't catch a bug), and for the critical paths re derive expected values by hand, computed, not copied, until a test finally turns red on the real defect. The bug isn't in the code you're staring at; it's in the net that was supposed to catch it.

The drift bug. Correct at the top of a long generation, quietly solving a slightly different problem by the bottom. No single line is wrong, so reading and even unit tests of individual helpers pass. Corner it by tracing the intent end to end under a real input and marking the first step where the aggregate behavior stops matching the original ask, not the ask the local function seems to be answering, the one you actually posed. Drift is a whole transaction property; you catch it by refusing to evaluate any helper in isolation.

The hallucinated API runtime bomb. In a dynamically typed language a fabricated method or field passes review, passes compile, and detonates only when the rare code path that touches it finally runs, often weeks later, in prod. Corner it by verifying every unfamiliar API against real docs or type signatures the moment you see it (the prevention), and when it's already loose in production, grep the generated surface for calls into unfamiliar library methods and check each against ground truth rather than waiting for the next path to hit it. Strict types and boundary schema checks are what turn this from a runtime bomb into a build error next time.

The prod only dependency bug. The version resolved differently, a deprecated API got removed upstream, or a transitive package the model added behaves differently than expected, none of it reproduces locally. Corner it by treating the environment delta as the prime suspect: diff resolved dependency trees, pin and reproduce prod's exact versions locally, and check the model's cutoff against the library's release history (an API the model "knew" may have been removed after its training data ended). The clock is the culprit here, the model's knowledge is frozen at a date the world moved past.

The adversarially shaped output. The rarest and worst: the code isn't accidentally flawed, it was steered. Some of the generation's context came from data an attacker could influence, a file the model read, a page it fetched, an issue it summarized, and prompt injection nudged the output toward a subtle backdoor or exfiltration path. Corner it by reconstructing the model's context for the suspect generation and asking whether any of it was attacker influenceable, then reading the code as a deliberate adversary would write it, not as an honest one would err. If the answer is "yes, the context was reachable," treat the finding as a security incident, not a bug.

False trails.

These symptoms reliably send people at the wrong cause in this domain, know them cold:
"The tests pass, so the code is fine." The single most expensive false trail here. Generated tests agree with generated code even when both are wrong. Green is not exoneration; on tricky logic it's a reason for more suspicion, not less.
"It compiles / type checks, so the API is real." Compilation proves shapes line up, not that behavior is right, and in dynamic languages it proves almost nothing. A hallucinated call can pass every static check and still not exist at runtime.
"My logic must be wrong" when it's actually a fabricated dependency. Engineers instinctively debug their own reasoning and overlook that the library call itself is fictional or deprecated. When the logic looks airtight but the result is impossible, suspect the API before you suspect your algebra.
"It's an infra/environment flake" when it's a foreign pattern violation. Intermittent failure under load gets blamed on infrastructure when the real cause is generated code reaching through a layer or duplicating a utility with subtly different semantics. The intermittency is the integration bug, not the platform.
Trusting the model's explanation of its own bug. Asking the assistant "why did this fail?" yields a fluent, plausible answer generated by the same unreliable source. It's a lead to verify, never a diagnosis. Following it as truth is how you spend an hour fixing the wrong thing.

When to stop debugging.

Generated code inverts the usual root cause first instinct, for one reason: nobody built a mental model of this code by writing it. With hand written code, the author can often reason to the fix faster than a rollback. With accepted generated code, that authorial intuition doesn't exist, so the cost of chasing a root cause you may not even be equipped to understand is higher, and the bar for "stabilize first" is lower.

Roll back or mitigate first when: the blast radius is real (auth, payments, data integrity, a trust boundary), the change is reversible, and you cannot yet explain the failure. If you couldn't confidently explain the code before it broke, you're unlikely to confidently fix it live, reverting the generation and restoring known good behavior beats patching code you don't understand under incident pressure. Reversibility is the deciding factor: a cheap revert almost always wins over an uncertain hot fix.

Keep root causing when: the change is hard to revert (a migration, a released API contract), the blast radius is contained, or the failure is a clear, single, comprehended defect you can fix faster than you can roll back.

Preserve evidence while you stabilize, this domain has evidence a normal incident doesn't, and it evaporates:
Capture the exact prompt, the context the model was given, and the model version before anyone regenerates or edits. Reproduction later depends on it, and it's the only way to fix the input (rung 8) so the class of defect stops recurring rather than fixing this one instance.
Save the generated diff as merged and the resolved lockfile, so you can tell what actually shipped from what someone "cleaned up" afterward.
Snapshot logs and the failing inputs before the rollback erases the reproducing conditions.

The staff framing: stabilizing is not giving up on the root cause, it's buying the time to find it without the outage running. And in this domain the root cause you ultimately want isn't just "the code was wrong." It's "what was missing from the input that let this class of wrong code get generated and accepted", because that's the fix that prevents the next ten, not just this one.

See also.
Tools, the instrument panel that catches these failures before prod, and preserves evidence
The concepts ladder, the ten rungs whose failure families this playbook debugs
Debugging, the general systematic debugging discipline this specializes
Supply chain security, the dependency surface failures in depth
Incident response, the mitigate first, preserve evidence discipline at team scale


Part 16. Tools.

Hardening AI Generated Code: Tools.
The instrument panel for a craft where the thing you're inspecting is optimized to pass inspection. These are the tools that convert "it looks right" into "I have confirmed it", and the staff move is having them wired in before the fluent, plausible diff lands, not scrambling for them after it breaks.

The whole discipline (see the concepts ladder) rests on one uncomfortable fact: generated code is optimized to look right, not to be right, and your trust heuristics were trained on a world where those two things correlated. Tools are how you break the correlation, how you get a signal that doesn't come from the same fluent source that produced the code. Every good tool here answers a question your eyes can't answer reliably on a 300 line diff at 5pm. Reach for the tool precisely where the plausibility trap is strongest.

The toolbox at a glance.

Core tools, deeply.

The diff / PR review surface, the reading gate.

What it is. The plain unified diff, viewed as the thing you must comprehend before you own it. Not a formality, the primary instrument of rungs 2 and 3.

How a staff engineer actually uses it. Not by skimming for the shape of a solution. You read against a one sentence statement of intent you wrote first, and you read for the two questions that matter: does it do what I asked (including the edge cases the ask implied), and does it do only that? The tutorial usage is "look at the changed lines." The staff usage is to physically shrink the diff until line by line reading is feasible, you refuse the 300 line generation and demand it in three reviewable pieces, because volume is the enemy of comprehension and the model makes volume free. You also read the diff for what isn't there: the error case silently dropped, the fifth branch omitted, the validation the prompt never asked for and the model never added.

One power move. Force provenance into the review surface itself: a PR template field that discloses which parts are AI generated and what context the model was given. A reviewer who knows a block is generated reads it with the right defect signature in mind (hallucinated APIs, boundary inversions, convenient but unsafe defaults) instead of the wrong one (typos, style).

Blind spot. The diff shows you what changed, never what the change means for the system. It cannot tell you the generated utility duplicates one you already have, that the call reaches through a layer, or that a fourth error handling style just entered the codebase. Fit to system (rung 7) is invisible in a diff viewed in isolation.

Strict type checker + compiler.

What it is. The type system and compiler run in their strictest mode, treated as a hallucination filter rather than a syntax check.

How a staff engineer actually uses it. You crank strictness up specifically because generated code exploits looseness. A model will confidently call when the method is user.email, pass an argument that doesn't exist, or return a field the type never had. Under a strict checker, a large fraction of fabricated APIs become red squiggles before you've even read the logic. The staff move is to make strictness a repo level default (no implicit any, no loose nulls) so that the next generation is checked the same way without anyone remembering to.

One power move. In dynamically typed languages where the compiler won't save you, add type stubs or a runtime type/schema check at the boundary of generated modules, you manufacture the compile time signal the language denied you, and hallucinated shapes fail loudly at the edge instead of silently three calls deep.

Blind spot. Type correct is not behavior correct. The compiler happily accepts a function that inverts a boundary condition, swallows an error, or solves a subtly different problem than you posed. It certifies the plumbing, never the intent.

Static analysis / linters (SAST).

What it is. Pattern scanners that flag the insecure and forbidden constructs from rung 5, string concatenated queries, disabled TLS verification, eval on input, weak crypto, permissive CORS, path traversal.

How a staff engineer actually uses it. As the encoded form of your own security lens, running at machine scale so it never depends on a tired human noticing an injection in a large diff. Generated code is biased toward insecurity, it reproduces the statistical average of a training corpus full of tutorial grade and outdated code, so SAST earns its keep more here than almost anywhere. You tune the ruleset to the insecure pattern families the model over produces, and you make the security sensitive rules blocking rather than advisory.

One power move. Calibrate ruthlessly for signal to noise, then make it a hard gate. A SAST config so noisy that engineers reflexively override it is worse than nothing, it launders risk under a veneer of process. The power move is deleting the noisy rules so the real findings get respected.

Blind spot. Pattern scanners catch known shapes, not novel logic flaws or missing authorization. The authz check the model omitted because it only thought about the happy path leaves no pattern to match, SAST sees nothing where a whole check should exist. Absence is invisible to it.

Dependency / supply chain scanner (SCA).

What it is. Tooling that inspects what your dependency changes actually pull in, vulnerability databases, your package manager's audit capability, license and provenance checks.

How a staff engineer actually uses it. As the gate on rung 4's entire threat surface. The rule is absolute: no dependency the model suggested touches the lockfile until it's confirmed real, intended, actively maintained, correctly versioned, and license compatible. The scanner automates the parts a machine can check, known CVEs, abandoned packages, license class, while you personally confirm provenance for anything unfamiliar. This is where "slopsquatting" bites: attackers pre register malicious packages under names models are known to hallucinate, so a blind install pulls hostile code straight into the build.

One power move. Diff the lockfile, not just the manifest, in review, and gate on it in CI. The dangerous dependency is often a transitive one the model dragged in indirectly, or a version silently resolved differently in prod than on your laptop. The lockfile is where that truth lives.

Blind spot. A scanner confirms a package is real, known, and un flagged; it cannot tell you the package is unnecessary, that your codebase already solves this and the model added a heavyweight dependency for a trivial problem. "Real and safe" is not "should exist."

Secret scanner.

What it is. A scanner that blocks inlined credentials, keys, and tokens, run pre commit and again in CI.

How a staff engineer actually uses it. As a reflex, not a decision. Models leave hardcoded secrets constantly because their training corpus is full of demo code where the key was inlined "just to make the example run." You never rely on catching these by eye in a large generated diff; you make the machine block the commit. The staff framing is that a secret in history is a secret leaked, so the gate lives at pre commit, before it's ever pushed, with CI as the backstop.

One power move. Pair the scanner with a rotation runbook wired to fire the moment it trips, because by the time you're reviewing, the assumption must be that the secret is already compromised and needs rotating, not just removing.

Blind spot. It matches secret shaped strings. It won't catch a credential the model fetched into a variable from an odd place, sensitive PII the code logs, or an over broad permission grant, data leaks that aren't literal keys slip straight past it.

Test runner + coverage + mutation testing.

What it is. Your test suite, plus coverage to see what's exercised, plus mutation testing to see whether the tests would actually catch a bug.

How a staff engineer actually uses it. With rung 6's two sided suspicion. You test generated code more adversarially than hand written code, because you never built the mental model that comes from writing it, and you treat the tests the model wrote as suspect in a specific way: a green, comprehensive looking suite frequently asserts non null instead of correct, back fills expected values from the code's own (buggy) output, or mocks away the very behavior under test. Coverage tells you a line ran; it does not tell you an assertion constrained it. That's why mutation testing matters here more than in most domains, it deliberately breaks the code and checks whether a test turns red. A tautological suite survives mutation, and now you can see it survive.

One power move. Write the critical tests yourself, or at minimum derive the expected values yourself, computed by hand, not copied from the model's output, so the test genuinely constrains the code instead of echoing it. A test whose expected value came from the same source as the code proves only that they agree, which they will even when both are wrong.

Blind spot. Green tests are evidence the code does what the tests check, never evidence the tests check the right things. The suite is silent on the entire class of behavior nobody wrote a test for, which is exactly where the model's omissions live.

Authoritative docs / type signatures.

What it is. The library's real documentation, the actual type signatures, the source, the ground truth against which you check the model's confident API usage.

How a staff engineer actually uses it. As the mandatory second source for anything unfamiliar. The model's use of an API is a claim, not a citation; its explanation of that API is also generated and also unreliable. So you verify the method, the argument order, the config key, the return field against the real docs, never against the fluency of the call site. Because the model's training data has a cutoff, you specifically watch for APIs that were real once and have since been deprecated or removed: they read as perfectly current and fail at runtime. For fast moving libraries, pulling current docs (rather than trusting recall) is the difference between shipping and a 2am rollback.

One power move. When a library is unfamiliar or recently changed, fetch its current documentation into the review deliberately instead of trusting anyone's memory, yours or the model's. The staff instinct is that "I think that's the API" is not verification.

Blind spot. Docs confirm an API exists and behaves as documented; they don't confirm it's the right API for your system, the one your team standardized on, or that a simpler in house helper already does the job.

The model itself, as a distrusted instrument.

What it is. The assistant, used as a lead generator: "explain this code," "what inputs might break this," "what could an attacker send here."

How a staff engineer actually uses it. To manufacture hypotheses cheaply, never to render verdicts. Ask it to explain a gnarly block and you get a fast reading to check against, but you check it, because the explanation is as generated as the code. Ask it for adversarial test inputs and you get a useful starting list you then extend with the cases it (statistically) wouldn't weight. The staff framing is that the model is an untrusted participant in your workflow: if any of its context came from attacker influenceable data, a file it read, a page it fetched, an issue it summarized, its output can be adversarially shaped, not merely accidentally flawed.

One power move. Use the model against itself: have it argue why its own code is wrong or insecure. It's often better at critique on demand than at getting it right the first time, and the critique gives you concrete places to verify, as long as you treat the critique, too, as a lead rather than a finding.

Blind spot. It cannot be your verification, because it shares the failure source with the thing being verified. Any signal that comes from the same next token predictor that wrote the code is not independent, and independence is the entire point of a tool here.

Choosing under pressure.

A large generated PR just landed and the deadline is today. First move is not a tool, it's shrinking the surface: refuse to review 300 unread lines and split them. Then, in order: strict type check / compile (cheapest hallucination filter), SAST + secret scan (machine catches the security families while you read), then your line by line reading against intent. Coverage/mutation last, on whatever logic is nontrivial. Reading is the gate the others feed; you never skip it under deadline, you make it feasible by cutting scope.

The change adds a new dependency. SCA and the lockfile diff come first, before you even read the logic, because a hallucinated or malicious package is a worse outcome than a logic bug, and it's the one class where the damage is done the moment you install. Confirm real / maintained / versioned / license clean / not already solved in house before the logic review, not after.

The change touches auth, payments, or a trust boundary. Threat model the generation itself first: trace untrusted input across every boundary crossing by hand, run SAST tuned for injection and authz gaps, and assess blast radius explicitly (if this is wrong, who's exposed, is it exploitable, is it reversible). This is the change that earns your most intense adversarial pass, spend the rigor where the risk lives, and check specifically whether any of the model's context was attacker influenceable.

The generated tests are all green on tricky logic. Distrust the green immediately. Run mutation testing, if the suite survives mutations, it's tautological. Read each test asking "would this fail if the code were wrong in the way I'm worried about?", and re derive the critical expected values yourself. A suite that passed on the first try for hard logic has never demonstrated it can fail, which means it has demonstrated nothing.

Setup that pays rent.

The staff move is that the incident is not the time to add the logging, and the plausibility trap is not the time to go looking for a scanner. You wire the instrument panel in before the fluent diff arrives, so that hardening is the default path rather than a heroic act (rung 9). Configure now, thank yourself later:
Strict types and compilation as repo defaults, so every generation is hallucination checked without anyone remembering to ask.
SAST + secret scanning in CI and pre commit, ruleset tuned to the model's over produced insecure families and calibrated for low noise so nobody overrides it.
Dependency/supply chain scanning gated on the lockfile, blocking known vulnerable, abandoned, or license incompatible packages before merge.
Coverage and mutation testing thresholds on the paths that matter, so tautological suites get exposed by the machine instead of surviving to production.
A PR template that captures provenance, what's generated, what context the model had, so reviewers read with the right defect signature and heavier review can be triggered where blast radius is high.
Committed context and conventions files (rung 8), the "how we write a handler here" example, the forbidden dependency list, the invariants, so the next generation fits better and needs less hardening at the source.

Everything above is downstream of one idea from rung 1: the human who accepts the code is its author, fully and without discount. Tools don't transfer that ownership to a machine, they're how you discharge it at the speed and scale the machine now writes.

See also.
Debugging at staff level, when hardened looking generated code fails anyway
The concepts ladder, the ten rung route these tools serve
Code review, the review discipline these instruments plug into
Supply chain security, the dependency surface threat in depth
Security testing, adversarial testing beyond this domain


Part 17. Dictionary.

Hardening AI Generated Code as a Staff Level Developer, Owning What the Machine Writes, Dictionary.

Every term used across the ten lessons, defined in plain English, a single reference to bookmark when a word from the ladder stops you cold.
Acceptance (the moment of): The instant you take a suggestion into your codebase, pressing Tab, pasting a block, or merging a PR. It is the point at which authorship and accountability transfer to you completely; the entire ladder is organized around treating this moment with the seriousness it deserves rather than as a frictionless reflex.
Adversarial testing: Writing tests specifically designed to break code rather than to confirm it works, probing empty, null, boundary, concurrent, malformed, and hostile inputs, and injecting dependency failures. Applied to generated code more aggressively than to hand written code, because the author never built the mental model that comes from writing it.
Authorization check: The code that verifies a caller is permitted to perform an action, as distinct from authentication (verifying who they are). One of the most common things a model silently omits, because it reasons about the happy path where the caller is assumed to be allowed.
Blast radius: The scope of damage if a change is wrong, how many users, records, or services are exposed, and whether the failure is exploitable or merely fragile. Used to target review effort: an auth or payment path earns intense scrutiny; a copy tweak earns almost none.
Comprehension gate: The rule that you do not accept a line of generated code unless you can say what it does, why it is there, and what happens on unusual input. The non negotiable floor of the personal craft rungs; every technique above it assumes the code was actually read.
Context (as engineering input): The material you supply to the model alongside the prompt, neighboring code, the interface to implement, conventions files, canonical examples, so its output imitates your system's patterns rather than the statistical average of its training data. Treated as a designed, versioned artifact, not throwaway chat.
Context file: A durable, committed file in the repository whose purpose is to steer generation, a conventions doc, architecture notes, a "how we write a handler here" example, or always load rules for the assistant. Turns context engineering into a reviewed, team shared asset.
Context window: The bounded span of text (code, instructions, docs) a model can consider at once. A coding assistant sees only what fits here, the file and whatever you fed it, not your whole system, which is the root cause of local optimum output.
Coverage (test coverage): A measure of which lines or branches the test suite executes. High coverage from a generated suite is not evidence of correctness, the tests can execute the code while asserting the wrong thing. Coverage and mutation testing are used as automated gates to expose hollow suites.
Defect signature: The characteristic shape of the mistakes a model makes, fabricated arguments, inverted boundary conditions inside otherwise perfect structure, silently omitted cases, plausible but wrong defaults. Distinct from the mistakes a human colleague makes, which is why reading generated code is its own skill.
Defense in depth: The security principle that no single control catches everything, so protection is layered and each layer assumes the ones before it may fail. Applied to guardrails: you budget layers by risk, assume defects slip through, and instrument production to catch what the pipeline missed.
Dependency surface: The total set of third party packages your code pulls in, viewed as attack surface. Generated code tends to expand it, with hallucinated, malicious, deprecated, redundant, or gratuitously heavyweight packages, which is why every dependency change is treated as a decision requiring justification.
Deprecated API: A function, method, or option that still appears in code the model was trained on but has since been discouraged, replaced, or removed. Generated code reaches for these confidently because the training cutoff predates their retirement, so they look current while being wrong.
Fabricated API (API hallucination): A method call, argument, config key, or return field the model invents because it is exactly what should exist by the library's naming logic, and does not. Survives reading and often compilation in dynamic languages, surfacing only at runtime; caught by checking the real docs or type signatures.
Fluency (of generated code): The property that model output reads like expert work, clean formatting, idiomatic style, confident comments. The core hazard of the plausibility trap: fluency triggers trust heuristics that were trained on a world where looking expert correlated with being correct, a correlation generated code breaks.
Guardrail: An automated check in the pipeline that catches a class of defect without human attention, a linter rule, SAST scan, dependency scanner, secret scanner, type check, or coverage gate. Each one encodes a personal craft discipline in machine form so it scales to AI volume.
Hallucination: The general phenomenon of a model producing confident, plausible output that is factually wrong. In code it manifests as fabricated APIs and invented packages; the confidence is what makes it dangerous, because nothing in the output signals doubt.
Happy path: The execution path for well formed, cooperative input where nothing goes wrong. The path the model reasons about and tests most thoroughly, and therefore the path least likely to contain the bug, which lives in the edge and failure cases it didn't weight.
Hardening: The whole discipline this guide teaches, the work of turning raw, plausible model output into code that is correct, secure, maintainable, fitted to the system, and owned. Can happen after generation (review, refactor, test) or be reduced before it (input design, guardrails).
Hardening burden: The amount of post generation work a given output requires to become shippable. A key metric for input design: a better spec and richer context measurably lower it, moving defect prevention upstream of review.
Idempotent: An operation that produces the same result whether run once or many times, e.g. a save that doesn't double insert on a retried request. A common invariant to state explicitly as a generation constraint, because the model will often produce non idempotent code by default.
Injection: A vulnerability class where untrusted input is interpreted as code or commands, SQL injection, shell injection, template injection, path traversal. The canonical thing to check for at every crossing where external data flows into a query, shell, template, or file path; heavily over produced by models copying tutorial grade patterns.
Intent: What you actually wanted the code to do, as opposed to the literal surface of your prompt. Verifying against intent, stated in one sentence before judging, catches both the requested but wrong and the unrequested and surprising.
Intent drift: The failure mode where a long generation starts on target and, several helper functions deep, ends up solving a slightly different problem than the one posed. Caught by verifying behavior end to end against the stated intent rather than trusting that a good start stayed good.
Invariant: A condition that must always hold true for the code to be correct, a balance never negative, a list always sorted, an operation always idempotent. Stating invariants as explicit generation constraints prevents a class of defects for free.
Lockfile: The file that pins the exact resolved versions of every dependency (e.g., poetry.lock). The line a hallucinated or malicious package must not be allowed to cross unverified; dependency scanning gates the lockfile specifically.
Local optimum: A solution that is reasonable for the narrow problem in the model's window but disconnected from the whole system, duplicating an existing utility, violating a layer, introducing a competing pattern. The default character of generated code, and the thing the fit to system rung exists to correct.
Mutation testing: A technique that deliberately introduces small faults into the code and checks whether the test suite catches them. A high assurance automated gate against tautological suites, because a test that can't detect an injected bug isn't constraining the code.
Output review: The judgment work that stays with the human no matter how good the prompt was, is this actually secure, does it truly fit, is it correct. The complement to input design: constraints the model reliably follows go in the input; judgments it can't be trusted to make stay in the review.
Ownership (authorship): The principle that the human who accepts code is its author, fully and without discount, regardless of what generated it. "The AI wrote it" is not a defense in a review, a postmortem, or an audit; accountability can't be delegated to a tool that has none. The load bearing idea of the entire ladder.
Plausibility trap: Mistaking the look of correctness for correctness itself, treating fluent, idiomatic, confident output as evidence that it works. The root failure from which every downstream defect in the ladder begins.
Prompt injection: An attack where instructions hidden in data the model reads, a file, a fetched web page, a summarized issue, steer its output. Makes generated code potentially adversarially shaped, not merely accidentally flawed, whenever any of the generation's context is attacker influenceable.
Property based testing: Testing that generates many inputs automatically and checks that a stated property holds across all of them, rather than asserting specific input/output pairs. Valuable against generated code because its failures often live in the region of inputs a human would never think to hand pick.
Provenance: The verifiable origin and history of a dependency, its real repository, maintainers, download history, and maintenance status. Checking provenance before installing a suggested package is what closes the slopsquatting hole.
Rubber stamping: Approving or merging code without genuinely reading it. At the team level, the silent decay of review into theater under the pressure of AI generated volume, the plausibility trap operating at organizational scale.
SAST (Static Application Security Testing): Automated analysis of source code (without running it) for security relevant patterns, injection, hardcoded secrets, weak crypto. Tuned to the insecure pattern families models over produce, it encodes the security review lens as a pipeline gate.
Secret scanning: An automated gate that detects credentials, API keys, tokens, passwords, committed into code or history, and blocks them. Aimed squarely at the inlined demo secret models habitually leave in.
Signal to noise (guardrail calibration): The ratio of true findings to false alarms a gate produces. Guardrails so noisy that engineers routinely override them are worse than none, because they launder risk under a veneer of process; calibration keeps the gates trusted and used.
Skill atrophy: The organizational pathology where engineers who habitually accept generated code without understanding it gradually lose the ability to read, debug, and reason about what they ship. A long term risk the master level leader actively watches for.
Slopsquatting: A supply chain attack in which adversaries pre register malicious packages under names that models are known to hallucinate, so that an engineer who blindly installs a suggested dependency pulls hostile code into the build. The reason no suggested package is installed without independent provenance verification.
Specification (spec): A precise statement of what generated code must do, requirements, edge cases that matter, invariants to preserve, and explicit constraints (existing types to use, dependencies to avoid). Supplying a real spec instead of a vague ask is the primary lever of input design.
Supply chain security: The discipline of controlling risk from third party code and its transitive dependencies. Central to hardening generated code because the dependency surface, which generated code loves to expand, is where a large fraction of real world compromises enter.
Tautological test: A test whose assertion is trivially true regardless of whether the code is correct, asserting a result is non null, re encoding the implementation's own bug as the expected value, or mocking away the behavior under test. The characteristic failure of model generated test suites.
Trust boundary: A point where data or control crosses from a less trusted zone into a more trusted one, user input entering the system, one service calling another. The place security review concentrates, because most vulnerabilities live at these crossings.
Unsafe default: A configuration or value the model sets to the convenient option rather than the secure one, permissive CORS, disabled TLS verification, overly broad permissions, often to make an example "just work." A recurring model tell the security review targets.
Velocity vs risk tension: The genuine, unresolved trade off at the heart of leading AI assisted teams: AI really does increase speed and really does multiply defects, and neither half can be wished away. The master's job is to design a practice that captures the velocity while containing the risk, not to pretend the tension is solved.
Verification (against intent): Confirming that code does what you wanted, the whole thing and only that, by both reading it against a stated intent and running it adversarially on inputs the model didn't weight. Distinct from confirming it compiles or that it looks right.
