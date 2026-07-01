# Problem Reasoning & Engineering Judgment — From Reacting to the Ask to Architecting the Question — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and listed roughly alphabetically.

---

- **Analysis paralysis**: The state of collecting more information or generating more options past the point where additional analysis changes the decision. The cost of continuing to think exceeds the value of the uncertainty it might remove. Recognizing this threshold is a core skill of Rung 10.

- **And then what?**: The two-word forcing function for tracing second- and third-order effects. After identifying the first-order effect of a decision, you ask "and then what?" to surface the downstream consequences — and then ask it again. Stopping after one round is one of the most common reasoning failures.

- **Anchoring**: The cognitive tendency to let the first number, framing, or option you encounter pull all subsequent estimates toward it. In problem reasoning, the stated problem often anchors you to a particular solution space before you've checked whether that space is right.

- **Asked-for vs wanted**: The distinction between the literal request a person made and the underlying outcome they actually need. Solving the asked-for thing can fail the person entirely if the two diverge. Surfacing this gap is the central task of Rung 1.

- **Assumption**: A belief you are treating as true without having verified it. Assumptions are unavoidable; the discipline is to make them explicit, label them, and decide which ones are load-bearing enough to check. Unmarked assumptions are the hidden inputs to most bad decisions.

- **Back-of-envelope estimate**: A rough, order-of-magnitude calculation done quickly to test whether an idea is plausible before investing in detailed analysis. It is not meant to be precise; it is meant to rule things out fast and size the problem.

- **Blast radius**: How much breaks if a given assumption turns out to be wrong, or if a given change goes badly. High blast radius means many downstream things are affected; low blast radius means the damage is contained. Knowing blast radius before acting is part of risk-first ordering.

- **Breaks-at-scale**: A solution that works correctly under current load or data volume but will fail or degrade unacceptably as the system grows. Identifying breaks-at-scale requires asking what happens when the numbers are ten times or a hundred times larger.

- **Carve at the joints**: To decompose a problem along its natural seams — the boundaries where real independence exists — rather than at arbitrary lines. A decomposition that cuts through a coupled piece forces you to carry that coupling as hidden state. The phrase comes from Plato's Phaedrus.

- **Checkable claim**: A belief that has been stated specifically enough that evidence could confirm or deny it. Turning a vague assumption into a checkable claim is the first step toward building a falsifiable hypothesis.

- **Cheap experiment**: The smallest, fastest, lowest-cost test that resolves a meaningful amount of uncertainty about a load-bearing belief. Cheap experiments are prioritized over thorough ones when the goal is to fail fast and learn before committing resources.

- **Clarifying question**: A question asked to surface a missing fact whose answer would meaningfully change your approach. A good clarifying question is targeted — it addresses a specific fork — and is framed as a statement-plus-default so the asker does not seem helpless.

- **Confirmation bias**: The tendency to seek, notice, and weight evidence that supports what you already believe while discounting evidence that contradicts it. Actively seeking disconfirming evidence is the structural counter to confirmation bias.

- **Constraint**: A condition the solution must satisfy. Constraints bound the solution space; ignoring them produces solutions that cannot actually be used. Every constraint should be classified as hard or soft and its origin examined.

- **Convention (vs law)**: A practice that is widely followed but is not a physical or logical necessity — it exists because people agreed to it, or because it worked well enough historically. First-principles reasoning requires distinguishing conventions (which can be changed) from genuine fundamental constraints (which cannot).

- **Coupled parts**: Sub-problems or components whose behavior or solution depends on each other, such that changing one requires revisiting the other. Failing to identify coupling leads to solutions that break when the parts are integrated.

- **Decomposition**: The act of breaking a large, complex problem into smaller sub-problems that can be reasoned about individually. Good decomposition reveals structure; bad decomposition creates artificial boundaries that hide the real dependencies.

- **Disconfirming evidence**: Evidence that would falsify or weaken your current hypothesis. Actively looking for disconfirming evidence is the antidote to confirmation bias and the test of whether a hypothesis is being held honestly.

- **Do-nothing baseline**: The explicit option of taking no action, included in every option set as a genuine choice. The do-nothing baseline makes the costs and risks of acting visible by comparison, and prevents action bias from disguising inaction as unthinkable.

- **Engineering judgment**: The practiced ability to make reasonable decisions under uncertainty, incomplete information, and real-world constraints — without requiring certainty before acting. Engineering judgment is not intuition; it is disciplined reasoning made faster through experience.

- **Fact**: A piece of information that has been directly verified against reality. Facts are not inferred or assumed; they were observed, measured, or confirmed. The discipline of Rung 4 is keeping facts, inferences, and guesses in separate mental buckets.

- **Falsifiable hypothesis**: A hypothesis stated specifically enough that a possible observation or experiment could prove it wrong. If no result could falsify the claim, it is not a hypothesis — it is an unfalsifiable belief, and it cannot be tested.

- **First-order effect**: The direct, intended consequence of a decision or action. First-order effects are usually visible and are the ones people optimize for. They are the starting point, not the ending point, of good consequence tracing.

- **First-principles reasoning**: Rebuilding your understanding of a problem from the most fundamental truths rather than from analogies, conventions, or prior solutions. It is expensive — it strips away useful shortcuts — and is most valuable when inherited assumptions are actively blocking a better answer.

- **Fork (in the approach)**: A point where two plausible interpretations of a problem or two plausible values of a missing fact would lead you down meaningfully different solution paths. A good clarifying question identifies a fork and resolves it.

- **Fundamental constraint**: A limit imposed by physics, mathematics, logic, or an irreducible system requirement — not by convention, history, or habit. Fundamental constraints cannot be reasoned away; conventions can.

- **Gamed metric**: A metric that, once adopted as a target, gets optimized in ways that improve the number without improving the underlying thing the number was meant to measure. See also: Goodhart effect.

- **Goodhart effect**: The principle that when a measure becomes a target, it ceases to be a good measure. Named after economist Charles Goodhart, it is a specific form of incentive ripple where the measurement system itself distorts behavior.

- **Guess**: A belief held with little supporting evidence, formed quickly to fill a gap. Guesses are not inherently bad — they are often necessary to get started — but they must be labeled as guesses and not allowed to silently harden into facts.

- **Hard constraint**: A constraint that the solution absolutely cannot violate. Crossing a hard constraint makes the solution unacceptable regardless of its other merits. Examples include regulatory requirements, physical limits, or non-negotiable stakeholder needs.

- **Import of a constraint**: A constraint that was carried in from a prior context, prior project, or prior design without checking whether it actually applies to the current situation. Imported constraints are worth questioning explicitly.

- **Incentive ripple**: A downstream behavioral change triggered by an incentive created by a new policy, metric, or system change. People respond to incentives in ways the designer did not anticipate, and those responses are second- or third-order effects.

- **Independent parts**: Sub-problems or components whose solutions do not affect each other, allowing them to be solved separately and in parallel. Correctly identifying independent parts is the payoff of good decomposition.

- **Inference**: A belief derived by reasoning from facts or other beliefs, rather than directly observed. Inferences can be wrong even when the reasoning is valid, because the premises may be incomplete. Labeling inferences separately from facts prevents quiet promotion.

- **Kill result**: An experimental result that, by ruling out a hypothesis, saves you from investing significant effort in the wrong direction. A kill result is a success, not a failure — it is the cheapest possible way to learn you were wrong.

- **Load-bearing belief**: An assumption or inference that a significant part of your reasoning, plan, or design depends on. If a load-bearing belief is wrong, a large portion of what you built on top of it fails. Load-bearing beliefs are the ones most worth converting into falsifiable hypotheses.

- **Moved bottleneck**: A situation where fixing one bottleneck simply shifts the constraint to a new location in the system, leaving overall throughput largely unchanged. Identifying moved bottlenecks requires tracing second-order effects through the full system.

- **Option set**: The complete set of distinct approaches under consideration for a decision. A decision is bounded by its option set — a brilliant evaluation of three bad options still produces a bad decision. Generating a genuinely diverse option set is the first task of Rung 7.

- **Point of sufficient information**: The moment at which additional information or analysis is unlikely to change the decision you would make, and acting becomes cheaper than continuing to investigate. Recognizing this point is what separates decisive engineers from paralyzed ones.

- **Prior art**: Existing solutions, designs, or approaches to problems similar to the one you face. Prior art is worth surveying before reasoning from first principles, because it encodes real-world constraints and failure modes that pure reasoning might miss.

- **Production probe**: A small, targeted change or observation run against a live system to gather data that cannot be obtained in a test environment. Production probes are cheap experiments when the production environment is where the uncertainty lives.

- **Prototype**: A working but deliberately incomplete or non-production-quality implementation of an idea, built to test a specific hypothesis or demonstrate feasibility. A prototype is a cheap experiment in code; it is not a product.

- **Provenance (of a belief)**: Where a belief came from — what evidence, reasoning, or source gave rise to it. Tracing provenance is the habit of asking "how do I know this?" It distinguishes facts from inferences from guesses and makes quiet promotion visible.

- **Quiet promotion (of an inference to a fact)**: The gradual, unmarked process by which an inference — or even a guess — starts being treated as a verified fact through repetition, without anyone explicitly checking it. It is one of the most common and dangerous reasoning failures.

- **Reasoning by analogy**: Applying the structure or lessons of a familiar problem to a new one. Analogy is useful and fast, but it can mislead when the two situations differ in a way that matters. Good reasoners use analogy explicitly and check where it breaks down.

- **Reasoning trace**: An explicit, step-by-step record of how you arrived at a conclusion — what you assumed, what you inferred, and what you verified. A reasoning trace makes your thinking auditable and is the primary tool for diagnosing where reasoning went wrong.

- **Real problem vs the stated problem**: The distinction between the problem as described by the requester and the underlying problem that actually needs solving. These often differ. Solving the stated problem while missing the real problem is a complete failure regardless of technical quality.

- **Recombination**: The step after decomposition in which independently-solved sub-problems are assembled back into a coherent whole. Recombination surfaces integration problems that were hidden during decomposition, especially in coupled parts.

- **Residual uncertainty**: The uncertainty that remains after all cheap experiments have been run and all available information has been gathered. Residual uncertainty must be accepted and managed — it cannot always be eliminated — and decisions must account for it explicitly.

- **Restate the problem**: To play back the problem in your own words, capturing what is being asked, what success looks like, and what constraints apply — before doing any solving. Restating the problem surfaces misunderstandings early, when fixing them is cheap.

- **Reversible vs irreversible**: The classification of a decision by whether it can be undone at acceptable cost. Reversible decisions deserve less deliberation; irreversible decisions justify more. Stakes and reversibility together determine how much rigor a decision warrants.

- **Risk-first ordering**: The practice of tackling the highest-risk or most uncertain sub-problem first, rather than the easiest or most familiar one. Risk-first ordering prevents the failure mode of building everything before discovering the hard part is unsolvable.

- **Second-order effect**: The consequence of the first-order effect — what happens as a result of the direct result. Second-order effects are often more important than first-order effects and are almost always less visible.

- **Silent failure**: A failure mode where something goes wrong but produces no obvious signal — no error, no alert, no visible degradation. Silent failures are dangerous because they can persist indefinitely. Good designs make failures loud.

- **Sizing the experiment**: Deciding how large, long, or expensive an experiment needs to be to produce a result that would actually change your beliefs or your decision. An undersized experiment is inconclusive; an oversized one wastes resources that could run multiple experiments.

- **Soft constraint**: A constraint that the solution should satisfy but that can be relaxed if necessary, with an acknowledged trade-off. Soft constraints become negotiating surfaces when hard constraints conflict; treating them as hard prematurely closes off valid solutions.

- **Solve-a-smaller-version**: The technique of deliberately simplifying a problem — reducing the scale, removing dimensions, or fixing variables — to gain insight about the full problem. A smaller version is often solvable and its solution reveals the structure of the larger one.

- **Spike**: A short, time-boxed investigation into an unknown — a piece of code, a design sketch, or a quick prototype — intended to reduce uncertainty rather than to produce a production artifact. A spike is a cheap experiment in the form of exploratory work.

- **Stakes and reversibility**: The two axes that determine how much rigor a decision deserves. High stakes or low reversibility justifies more deliberation; low stakes and high reversibility justifies acting quickly and learning from the result.

- **Statement-plus-default**: A way of framing a clarifying question as a statement of your current assumption plus an invitation to correct it, rather than as an open question. For example: "I'm assuming we need this to work on mobile — is that right?" It is faster, more specific, and less burdensome than asking an open question.

- **Steelman**: The strongest, most charitable version of an argument, option, or position — the version its best proponent would put forward. Steelmanning an option before rejecting it ensures you are rejecting the real thing, not a weakened version of it.

- **Strawman option**: A deliberately weak or implausible option included in an option set only to make the preferred option look better by comparison. Strawman options corrupt decision-making; a real option set requires genuinely distinct, viable alternatives.

- **Third-order effect**: The consequence of the second-order effect — the ripple that reaches further from the original action. Third-order effects are rarely traced in practice and are where unintended consequences most often live.

- **Trade-off**: A situation in which gaining more of one desirable property requires accepting less of another. Trade-offs are not problems to be solved; they are structures to be made visible, named, and owned. Pretending a trade-off does not exist is not a resolution — it is a hidden decision.
