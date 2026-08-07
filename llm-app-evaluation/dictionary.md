# LLM App Evaluation — Dictionary

**acceptance criteria** — The explicit conditions a response must meet to count as correct or good enough, defined before testing begins so pass/fail isn't decided by gut feel after the fact.

**adversarial case** — A test input deliberately crafted to trick, confuse, or break the system, such as a prompt injection attempt or a trick question designed to induce a wrong answer.

**BLEU** — A deterministic metric (originally for machine translation) that scores text by counting overlapping word sequences (n-grams) between the output and a reference text; poor at judging meaning, only surface overlap.

**blocking gate** — A regression gate configured to actually stop a deployment or merge when eval scores fall below a threshold, as opposed to one that only reports the failure.

**boundary input** — A test input sitting right at the edge of a valid range or category (e.g., empty string, max token length, zero items), where off-by-one and edge-handling bugs tend to hide.

**Cohen's kappa** — A statistic that measures agreement between two raters (human or judge) while correcting for the agreement expected by pure chance; used to check whether an LLM judge's ratings are trustworthy relative to a human.

**continuous integration** — The practice of automatically running tests (including evals) on every code or prompt change, so regressions are caught immediately rather than after they ship.

**cosine similarity** — A measure of how similar two vectors are based on the angle between them, commonly used to compare embeddings and judge semantic closeness between two pieces of text.

**deterministic metric** — A scoring method that always produces the same result for the same input, with no LLM judgment involved — e.g., exact-match, regex checks, or schema validation.

**drift** — Gradual, often silent change in model behavior or output quality over time, caused by model updates, data distribution shifts, or prompt/context changes.

**edge case** — An input at the unusual or extreme end of what the system might realistically encounter, likely to expose bugs that common-case testing misses.

**embedding** — A numeric vector representation of text (or other data) that captures semantic meaning, allowing similarity between pieces of text to be computed mathematically.

**eval** — Short for "evaluation": a structured, repeatable test that measures whether an LLM application's outputs meet a defined bar, as opposed to spot-checking outputs by eye.

**eval cost** — The time, compute, and (for LLM-as-judge methods) API spend required to run an evaluation suite; a practical constraint on how large and how often evals can run.

**eval signal** — How informative and trustworthy an eval's score actually is about real-world quality; a metric can be "loud" (easy to compute, always available) but low-signal if it doesn't track what actually matters to users.

**evaluation harness** — The infrastructure and tooling that runs eval test cases against a system, scores the outputs, and reports results — the "test runner" for LLM applications.

**exact-match** — A deterministic scoring check that passes only if the output is character-for-character identical to the expected output; strict and easy to compute, but brittle to harmless variation.

**expected output** — The reference answer or acceptable output range associated with a test case, against which the actual output is compared.

**failure-mode map** — A catalog of the distinct ways a system tends to fail (e.g., hallucination, refusal, wrong format, stale info), built from analyzing failures so tests and fixes can target them deliberately.

**false negative** — An eval that reports a failure when the output was actually acceptable — wastes engineering time chasing a non-bug and erodes trust in the eval.

**false positive** — An eval that reports success when the output was actually bad — the more dangerous failure mode, since it lets real problems ship undetected.

**feedback loop** — The cycle of collecting evidence of failures (from evals or production), fixing the system, and re-testing, ideally short and tight so quality improves iteratively.

**flaky eval** — A test that passes or fails inconsistently across runs of the same input, usually due to model non-determinism or a poorly specified scorer; undermines confidence in the whole suite.

**golden dataset** — See golden set; the two terms are typically used interchangeably to mean the curated, trusted set of examples used for evaluation.

**golden set** — A hand-curated, high-confidence set of test cases (inputs plus verified expected outputs) used as the trusted benchmark for evaluating a system.

**Goodhart's law** — The principle that "when a measure becomes a target, it ceases to be a good measure" — once a team optimizes directly for an eval score, the score stops reliably tracking the underlying quality it was meant to represent.

**ground truth** — The verified, correct answer for a given input, used as the standard against which model output is judged.

**guardrail metric** — A metric tracked not to optimize but to make sure a change doesn't quietly break something important (e.g., safety, latency, cost) while other metrics improve.

**held-out set** — A portion of data deliberately withheld from development and tuning, used only for a final, unbiased evaluation so results aren't inflated by the system having been tuned against the same data.

**human-in-the-loop review** — A step where a person manually reviews model outputs (or judge decisions) rather than relying solely on automated scoring, typically used for ambiguous or high-stakes cases.

**inter-rater agreement** — The degree to which multiple raters (human or LLM judges) agree on the same evaluation, used to check whether a rubric or judge is consistent and reliable.

**judge calibration** — The process of checking and adjusting an LLM-as-judge's scoring so it aligns with human judgment, often by comparing judge scores to a human-labeled sample and measuring agreement.

**LLM-as-judge** — An evaluation approach where a (typically stronger or separately configured) LLM scores or compares outputs against a rubric, used when correctness is too subjective or open-ended for deterministic checks.

**model swap** — Replacing the underlying LLM powering an application (e.g., switching model versions or providers) — a common trigger for regression testing since behavior can shift even with an equivalent prompt.

**model version** — The specific identified release of a model (e.g., a dated snapshot) being used; tracked because outputs and quality can change between versions even under the same model name.

**non-determinism** — The property of LLMs producing different outputs for the same input across repeated calls, which complicates evaluation because a single pass/fail run isn't necessarily representative.

**normalized match** — A comparison that passes if the output matches the expected output after normalizing superficial differences (case, whitespace, punctuation, formatting) — looser than exact-match but still deterministic.

**offline evaluation** — Evaluation run against a fixed dataset before or outside of production, typically as part of development or CI, rather than against live traffic.

**online evaluation** — Evaluation run against real, live production traffic and outcomes, capturing behavior that offline test sets may not anticipate.

**overfitting to the eval** — Tuning a system so well to a specific eval set that it scores highly on that set without actually improving (and sometimes while worsening) real-world performance — a direct consequence of Goodhart's law.

**pairwise comparison** — An evaluation method where a judge is shown two outputs (e.g., from two model versions or prompts) and asked which is better, rather than scoring each in isolation.

**pass/fail rate** — The proportion of test cases in an eval suite that pass versus fail, the most basic summary statistic of an eval run.

**plausible failure** — An incorrect or ungrounded output that reads as confident and reasonable, making it harder to catch than an obviously broken response — the core reason LLM apps need structured evals rather than eyeballing.

**position bias** — A bias in LLM-as-judge pairwise comparisons where the judge favors whichever answer appears first (or second) in the prompt, independent of actual quality.

**production log mining** — Reviewing real production inputs and outputs to discover actual failure patterns and edge cases, then feeding those back into the test suite.

**production sampling** — Systematically pulling a subset of real production traffic for review or evaluation, used to keep test coverage grounded in what users actually do.

**prompt injection** — An attack where user-supplied input contains instructions designed to override or subvert the system's intended prompt or behavior.

**prompt-engineering-as-discipline** — Treating prompt design and iteration as a rigorous, testable engineering practice (with versioning, evals, and regression checks) rather than ad hoc trial and error.

**prompt version** — A specific tracked iteration of a prompt, versioned so that changes can be evaluated, compared, and rolled back like code.

**regression case** — A test case added specifically because a past failure occurred, ensuring that once a bug is fixed it doesn't silently come back.

**regression gate** — A check in the development or deployment pipeline that runs the eval suite and prevents a change from proceeding if scores regress.

**representative distribution** — A test set whose mix of inputs mirrors the real distribution of what the system encounters in production, so eval results generalize rather than reflecting a skewed or convenient sample.

**ROUGE** — A deterministic metric (originally for summarization) that scores text by overlap of n-grams, word sequences, or word pairs with a reference; like BLEU, measures surface overlap rather than meaning.

**rubric** — A written set of criteria describing what distinguishes a good, mediocre, and bad response, used to guide consistent scoring whether by a human or an LLM judge.

**rubric scoring** — Evaluating an output by explicitly checking it against each criterion in a rubric, producing a more structured and reproducible judgment than an unguided quality rating.

**schema validation** — A structural check that verifies an output conforms to an expected format (e.g., valid JSON matching a defined schema), independent of whether the content itself is correct.

**scorer** — The component (deterministic function, rubric-based judge, or human) that assigns a pass/fail or numeric score to a given output for a given test case.

**self-preference bias** — A bias where an LLM-as-judge tends to rate outputs generated by the same model family more favorably, independent of actual quality.

**semantic similarity** — How close two pieces of text are in meaning, typically measured via embeddings and cosine similarity rather than exact word overlap.

**silent regression** — A quality drop that isn't caught by monitoring or alerts because nothing errors outright — the output still "looks fine" on the surface — making eval coverage the main defense against it.

**slice-based analysis** — Breaking eval results down by subgroup (e.g., by input type, language, user segment) rather than looking only at an aggregate score, to reveal problems hidden by averaging.

**structural check** — A deterministic check on the shape or format of an output (e.g., correct fields present, valid syntax) rather than its semantic content.

**test case** — A single input paired with its expected output or acceptance criteria, the basic unit of an eval suite.

**threshold calibration** — Tuning the cutoff value used to decide pass/fail (e.g., a similarity score threshold) so it correctly separates good and bad outputs, balancing false positives against false negatives.

**verbosity bias** — A bias in LLM-as-judge scoring where longer responses are rated more favorably regardless of whether the extra length adds quality.

**vibes-testing** — Informally judging an LLM app's outputs by eyeballing a handful of examples and trusting one's intuition, without a structured test set or repeatable scoring — fast but unreliable and prone to missing plausible failures.
