Contract Testing. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/high-level-lesson.md)
5. [The Contract You Never Signed](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/lessons/L01-the-contract-you-never-signed.md)
6. [Breaking Vs Non Breaking Taxonomy](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/lessons/L02-breaking-vs-non-breaking-taxonomy.md)
7. [Compatibility Two Directions Deploy Order](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/lessons/L03-compatibility-two-directions-deploy-order.md)
8. [Schemas Are The Artifact Not The Contract](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/lessons/L04-schemas-are-the-artifact-not-the-contract.md)
9. [Consumer Driven Contracts](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/lessons/L05-consumer-driven-contracts.md)
10. [Provider Verification](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/lessons/L06-provider-verification.md)
11. [Contract Tests In The Test Topology](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/lessons/L07-contract-tests-in-the-test-topology.md)
12. [The Broker And Can I Deploy](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/lessons/L08-the-broker-and-can-i-deploy.md)
13. [Contracts Beyond Request Response](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/lessons/L09-contracts-beyond-request-response.md)
14. [Org Wide Contract Governance](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/lessons/L10-org-wide-contract-governance.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/dictionary.md)
18. [Design](https://github.com/benstrumeyer/Study-Guide/blob/main/contract-testing/_design.md)


Part 1. Index.

Contract Testing, Consumer Driven Contracts & API Compatibility.

Contract testing makes the implicit agreement between two independently deployed services explicit, versioned, and machine checked, consumer driven contracts (Pact), provider verification, and a contract broker's can i deploy gate replace a shared staging environment as the place compatibility gets proven. It climbs from recognizing an implicit contract and classifying breaking changes, through backward/forward compatibility and consumer driven contracts, up to async/event contracts, the expand contract pattern, and org wide contract governance.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: The Contract You Never Signed
L02: Breaking vs. Non Breaking, A Taxonomy for Change
L03: Compatibility Has Two Directions, And an Order to Deploy In
L04: Schemas Are the Artifact, Not the Contract
L05: Consumer Driven Contracts, Let the Consumer Write the Spec
L06: Provider Verification, Prove the Real Server Honors It
L07: Where Contract Tests Live in the Test Topology
L08: The Broker and Can I Deploy
L09: Contracts Beyond Request/Response
L10: Architecting Contract Testing Across an Organization


Part 2. Rubric.

Contract Testing, Consumer Driven Contracts & API Compatibility: Self Assessment Rubric.

Rate yourself on each dimension independently, most engineers are strong on writing a basic consumer side Pact test (dimension 5) and weak on operating the broker (dimension 8) or org wide governance (dimension 12). Your overall level is closer to your lowest honest dimension than your average, since a contract testing practice that skips provider verification or ignores async boundaries produces false confidence no matter how polished the consumer side tests look.


Part 3. Concepts.

Contract Testing, Consumer Driven Contracts & API Compatibility: Concepts Ladder.

The route up, rung by rung, each one a short statement of the idea, expanded fully in its matching lesson.
Implicit contracts, every integration point between independently deployed services already has an agreement about shape and behavior, written down or not; "the contract" is defined by what a real consumer depends on, not by provider intent.
Breaking vs. non breaking changes, a working taxonomy for classifying a shape/behavior/semantic diff (field removal, type change, required vs optional, enum growth, renamed field, status code change) as safe or breaking.
Backward and forward compatibility, precise definitions from both producer and consumer perspective, and how they constrain the order in which a provider and its consumers can safely deploy relative to each other.
Schema as the contract artifact, OpenAPI/JSON Schema/protobuf/GraphQL SDL as the shared source of truth for shape, schema versioning schemes, and what a schema can never capture (side effects, ordering, idempotency, business semantics).
Consumer driven contracts (CDC), inverting who writes the spec: the consumer's actual usage, recorded from real code, becomes the source of truth instead of a hand written provider spec.
Provider verification, running consumer recorded contract expectations against the real provider codebase (using provider states) in CI, so violations are caught before either side deploys.
Contract tests in the test topology, placing contract tests deliberately between integration and e2e, and understanding the specific failure mode (the shared staging deploy standoff) they solve that unit and e2e tests can't.
The contract broker and can i deploy, coordination infrastructure that tracks which consumer/provider version pairs are verified compatible per environment, and gates deploys on that instead of a shared staging environment.
Automated breaking change detection, schema diffing/linting tools wired into CI as a gate, plus semver enforcement, so a breaking change is caught by a machine before a human has to notice it.
Async and event contract testing, extending consumer driven contracts to message/event boundaries via a schema registry, where there's no synchronous request to intercept and "consumer" can mean an unknown number of subscribers.
The expand contract pattern and multi consumer deprecation, migrating a schema in safe, ordered steps (expand, migrate consumers, contract) and running a deprecation timeline when many independent consumers can't move in lockstep.
Org wide contract governance, ownership of provider obligations to N consumers, mandatory CI gates, deprecation SLAs, and the broker/registry as platform infrastructure that makes contract testing the organization's default, not one team's experiment.


Part 4. High Level Lesson.

Contract Testing, Consumer Driven Contracts & API Compatibility: A Ten Level Mini Course.

Two independently deployed services that talk to each other are married whether or not they filed paperwork. This guide is about making that marriage's terms explicit, testable, and safe to change, from the very first idea ("a contract exists even if nobody wrote it") up through running contract testing as mandatory infrastructure across an entire organization. By Level 10 you'll be able to: read a consumer's real code to find its true dependencies on a provider; classify any schema/behavior diff as safe, breaking, or "depends"; sequence a breaking change into a safe multi deploy migration; tell the difference between a schema and the contract it only partially describes; write and verify consumer driven contracts (Pact style); place contract tests correctly in a test topology; run a broker with as a deploy gate; extend all of this to async/event boundaries; and write the governance policy that makes contract testing an organization's default rather than one team's side project.

How to use this lesson. Read it top to bottom once, each level builds on the term and mental model of the one before. Then use it as a spoken review companion: ask to go deeper on any level's concepts, request a worked example redone with your own service names, or quiz yourself against the "Prove it" line at the end of each level.

The 10 Level Map.

Level 1, The Contract You Never Signed.

Capability: recognize that every integration point already has a real, binding agreement, defined by what a consumer's code actually does, not by what the provider intended.

Concepts in this level's cluster: implicit contracts.

Teaching. Nobody negotiates most contracts between services. The moment sends its first and parses the response, a contract exists, enforceable in the sense that breaking it pages someone at 2am. The core idea, get it exactly right: the contract is defined by what a real consumer depends on, not by what the provider intended to offer. A provider can publish a beautiful OpenAPI spec, mark a field "internal, do not use," and still be bound by a contract it never agreed to, because some consumer somewhere reads that field. Provider intent is a wish; consumer dependency is the contract. The uncomfortable corollary: you cannot learn your API's contract by reading your own code or docs, only by reading the consumers.

Every call between two services does three things at once, and only one is visible: (1) a wire event happens (request/response, visible in logs); (2) a shape is exchanged (JSON, protobuf, visible in a spec, if one exists); (3) an agreement is exercised, the consumer's code branches on a status code, reads a field, assumes an array is non empty, assumes a POST is retry safe. That third thing is almost never written down, and it's the actual contract. Two consumers of the identical endpoint can have different contracts, because they depend on different subsets of the response, one cares about array ordering, another cares that total cents is an integer, not a float. This reframes "breaking": a change is breaking relative to a specific consumer's actual reliance, not by an abstract rule. Removing a field nobody reads isn't breaking even though it "changes the schema"; adding a required request field silently is breaking even though it "only adds." This is Hyrum's Law: given enough users of an API, every observable behavior will eventually be depended on by somebody, whether or not it's part of the documented contract.

The gap between "what's in the written spec" and "what a consumer actually depends on" is where almost every integration incident originates, the undocumented header used for de duplication, the null vs absent distinction nobody thought was meaningful, the status code that used to only be 404 and now can also be 410. The workflow for surfacing this by hand: pick one integration point narrowly (one endpoint, one consumer); pull the written spec as a baseline; go to the consumer's actual call site (not a wrapper, not a mock); read outward and log every field accessed, every status branched on (including the default/catch all, silence there is itself a dependency, "nothing outside my known set arrives"), every header read (even ones that look like internal plumbing), and every behavioral assumption (retry/idempotency, ordering, null vs. absent handling); cross reference each against the spec (fully documented / partially / undocumented); write the inventory; and, critically, flag, don't fix. This is inventory, not remediation.

Do this per consumer, never merged across consumers: a change that's perfectly safe for one consumer (say, sending instead of omitting it) can crash another that does on absence but never learned to handle explicit null. There is no single "the contract for this endpoint", there's a contract per consumer, and a change is only non breaking if it respects all of them. Common pitfalls: trusting docs as ground truth and skipping the code read (the docs as contract fallacy); dismissing an undocumented dependency because "that's just internal debugging cruft" (provider intent doesn't ship, behavior does); treating null and absent as the same thing when consumer code often branches differently on them; the unhandled status code black hole, where any catch all "else" branch is itself a hidden contract that every new status code silently violates; sampling one consumer and calling it "the" contract; and reading a generated SDK/wrapper instead of the real call site, which overcounts what's possible and misses what's actually touched.

Prove it: build a contract inventory document for one real integration point, one endpoint, one consumer, sourced entirely from reading that consumer's actual code (never from provider docs as the source of truth). Columns: element, type (field/status/header/behavior), what the consumer actually relies on, source file:line, in written spec? (yes/partial/no), and risk if changed. Every row must trace to a line of code you actually read.

Level 2, Breaking vs. Non Breaking: A Taxonomy for Change.

Capability: classify a real diff as safe, breaking, or "depends," using a repeatable lookup table instead of gut feel.

Concepts in this level's cluster: breaking vs. non breaking taxonomy across shape/behavior/semantic axes.

Teaching. "Breaking change" is not a synonym for "field removal", some removals are safe (nobody reads that field), some additions are not (a strict deserializer throws on an unknown field). There are three axes of change, and conflating them is why these discussions go in circles: shape changes (fields, types, required ness, nesting, enums, structure); behavior changes (status codes, error conditions, idempotency, side effects, rate limits, ordering, what the endpoint does); and semantic changes (structure and declared type stay identical, but meaning shifts, amount silently goes from dollars to cents, or used to include trialing accounts and now doesn't). A schema diff tool can only ever see shape, and fragments of behavior (status codes declared in OpenAPI); it is structurally blind to semantics. This is the load bearing fact of the whole lesson: automated tools catch shape regressions, never semantic ones.

Directionality matters too: every shape change affects a producer (serializing) and a consumer (deserializing), and "breaking" only means something once you say for whom. A request field becoming required is safe for the provider (who reads it) and breaking for old consumers (who never learned to send it), the writer/reader roles flip between response fields (provider writes, consumer reads) and request fields (consumer writes, provider reads). And breaking ness is ultimately a function of consumer behavior, not schema syntax: a Go client that drops unknown fields silently survives an addition a strict Pydantic model  would reject on the identical diff.

The taxonomy, as a decision table (the reusable artifact): adding an optional response field is safe (unless the consumer uses closed validation); adding a required response field is safe for reads; removing a response field is breaking; adding an optional request field is safe; adding a required request field is breaking; removing an optional request field depends on whether the provider validates strictly; field required becomes optional is safe, optional becomes required is breaking; type widening (int becomes number) depends on consumer strictness, type narrowing is breaking; enum growth depends on whether any consumer has an exhaustive switch with no default arm (this is the single most underrated breaking change category, it feels purely additive and isn't); enum removal is breaking; field rename is breaking (functionally a simultaneous remove+add); nesting changes are breaking (any dotted path access breaks even though "the data is the same"); adding a new success status code depends on whether consumers check exact codes or ranges; changing an existing status code is breaking; a new error code depends on whether there's a default error handler. Four categories are flagged "always audit manually" because a schema diff structurally cannot see them: pagination default changes, idempotency guarantee removal, unit/precision changes (the single most dangerous silent breaking category, passes every automated check), and ordering guarantee removal.

The classification process: separate a diff into shape/behavior/semantic buckets (a single PR often mixes all three); look up shape changes in the table; for every "depends" row, go find actual consumers, grep their code or check their deserialization mode, don't guess; assume every semantic change is breaking until proven otherwise, and document it separately since no tool catches it; then run the same diff through an automated tool (oasdiff/ for REST, for protobuf, for GraphQL) and reconcile, where the tool says "safe" and you say "breaking" is your semantic blind spot; where the tool says "breaking" and you say "safe," it's usually being conservative by design (e.g., flagging any enum addition regardless of consumer exhaustiveness). Pitfalls: treating "the schema diff tool passed" as proof of safety (it proves shape safety only); classifying by syntax instead of real consumer behavior ("adding a field is always safe" is false for strict validators); ignoring enum growth; confusing schema required with data always present (old rows predating a migration may lack a "required" field, that's a backfill problem, not a pure schema problem); and trusting a tool's default severities without reading its actual rule list.

Prove it: build a classification worksheet against 8 10 real historical PRs to a shared API/schema (columns: change, category, classification, consumer affected, specific behavior broken), then run the same diffs through an automated schema diff tool and build a reconciliation table showing where you agree and, most valuably, where you disagree and why.

Level 3, Compatibility Has Two Directions, And an Order to Deploy In.

Capability: define backward and forward compatibility precisely from both sides, and sequence a real breaking change into individually safe deploys via expand contract.

Concepts in this level's cluster: backward and forward compatibility; the expand contract pattern (introduced here, extended at the event schema and org wide scale in Levels 9 and 10).

Teaching. "Is this change breaking?" is really shorthand for: breaking for which combination of versions, running in which order? In a rolling deploy, P old and C new, or P new and C old, coexist for real, if only for seconds. Compatibility is two properties pointing opposite directions. Backward compatibility (provider's obligation): a new provider version P new still gets correct behavior from C old, unmodified, this is what lets the provider deploy first, without waiting for consumers. Forward compatibility (consumer's obligation): a new consumer version C new still gets correct behavior from P old, this is what lets a consumer deploy first, ahead of the provider. The direction of "surprise" runs opposite ways: backward compat means a new provider surprises an old consumer (and must not); forward compat means a new consumer surprises an old provider (and must not). Governed, respectively, by Level 2's rules applied to the response (provider writes, consumer reads) and to the request (consumer writes, provider reads), remembering the writer/reader role flip is what keeps you from misclassifying request shape changes.

Most real changes, a rename, a type change, a field split, can't be cleanly one direction in a single deploy. Take customer name becomes customer first name+customer last name: deploy the provider renamed alone, and C old reading customer name gets null, not backward compatible. Deploy a new consumer reading the new names first, provider hasn't caught up, not forward compatible either. There's no ordering of "just ship it" that avoids breaking someone. The fix isn't a smarter single deploy, it's refusing to make the move atomically, and instead moving through an intermediate state where both shapes are valid: expand becomes migrate becomes contract.

Expand: the provider adds the new shape alongside the old, removing nothing, purely additive, hence backward compatible by Level 2's taxonomy, and the provider can ship it unilaterally. Critical rule: the expand step must be fully rolled out across every provider instance before any consumer starts migrating, during the provider's own rolling deploy, a consumer reading new fields the moment it sees them from one pod can hit an older pod on the next request and get nulls. Migrate: each consumer independently, on its own schedule, switches from old shape to new, no ordering constraint between consumers, since the provider has been serving both shapes since expand; verify migration (don't assume it) via contract test evidence or field access telemetry, not tribal memory. Contract: once every consumer is verified off the old shape, the provider removes it, this step is genuinely breaking by Level 2's definition, but safe because there's no real consumer left depending on what's removed (Level 1's contract is what consumers depend on resurfacing at gate time). Rollback constraint worth internalizing: once any consumer has migrated, the provider can no longer safely roll back past expand, that would break the already migrated consumers.

Pitfalls: the one step rename (removing old and adding new in the same deploy, "if it feels atomic, it's two deploys wearing a trenchcoat"); contracting on faith (removing the old field because "I'm pretty sure everyone migrated," no broker check, no telemetry); the partial rollout race (a consumer reading new fields before the provider's own rollout is 100% complete); the forward compat blind spot on defaults (a migrated consumer that doesn't null check, breaking on an emergency provider rollback past expand); the forever field (expand ships, nobody owns tracking stragglers, contract never happens, two representations drift out of sync for years); the required field in expand trap (assuming "expand is always safe" and adding a new required request field, which breaks consumers on the writer/reader flip logic from above); and confusing REST deploy order framing with schema registry BACKWARD/FORWARD framing (registries define these in terms of reader/writer schema, a different and confusingly inverted feeling framing from "who deploys first", Level 9 covers the registry version in full, don't port REST intuition uncritically).

Prove it: for one real schema change (e.g., a field split), produce all three artifacts, the expand phase schema diff plus dual populated response, a per consumer migration table (consumer, change, deploys when, depends on), and the contract phase schema diff, plus a timeline diagram showing the provider's expand deploy, each consumer's independent migrate deploy, and the gated contract deploy.

Level 4, Schemas Are the Artifact, Not the Contract.

Capability: treat a formal schema as a necessary but partial artifact, write and version one deliberately, and name precisely everything it cannot capture.

Concepts in this level's cluster: schema as the contract artifact (OpenAPI/JSON Schema/protobuf/GraphQL SDL); schema versioning schemes; what a schema can never capture.

Teaching. A schema is a formal, machine checkable description of shape: field names, types, nullability/optionality, enum values, required vs optional, status codes as a set. Four dominant formats, each tied to a wire protocol: OpenAPI/Swagger for REST/HTTP+JSON (paths, methods, bodies, headers, status codes); JSON Schema for any JSON payload's structural rules; Protocol Buffers for gRPC/binary (field numbers, not just names, are part of the compatibility contract); GraphQL SDL for GraphQL's types/queries/mutations/subscriptions. What they share: they answer "what does a valid message look like," and a machine can check conformance, giving you codegen, mechanical diffing (Level 2's taxonomy made runnable), and a single reviewable PR artifact. What they share as a boundary: a validator happily passes a DELETE that returns 204 while the resource is silently half deleted, because "half deleted" isn't a shape.

Schema versioning is deliberate, not incidental, the version communicates how much trust a consumer can place in "nothing broke." Three approaches: file/path versioning, coarse, forces migrating an entire surface at once even for one field's change; semver on the schema document itself, MAJOR for breaking, MINOR for additive, PATCH for docs only, ideally driven mechanically by a diff tool rather than a human's guess; per field/per message versioning (protobuf field numbers never reused; GraphQL's lifecycle), compatibility discipline baked into the format itself. The version number is a promise: "2.4.0, up from 2.3.0" should mean, mechanically, "nothing that validated against 2.3.0 stops validating against 2.4.0", which is exactly backward compatibility (Level 3) restated as versioning policy.

The crux of this level, the behavioral gap, walked concretely through five categories a schema cannot express: side effects (does cancelling an order also reverse a payment capture synchronously, or fire an inventory release event asynchronously with no upper bound latency guarantee? the schema is silent); ordering guarantees (is a transactions array sorted newest first, and is that stable across pagination? JSON Schema can say "array of transaction objects," never "sorted by created at descending"); idempotency (a PUT is idempotent by HTTP convention, not by enforcement, nothing in an OpenAPI spec verifies that calling it twice doesn't double charge); rate limits (429 might be a declared status code; the actual limit, 100/min sliding window, burst tolerance, isn't expressible in standard OpenAPI); error semantics (does 404 mean "never existed" or also "exists but you're not authorized," deliberately conflated to avoid leaking existence? is a 500 ever safely retriable on this specific endpoint?). The pattern: schemas describe structure of data at rest; contracts describe behavior over time. A type system cannot express "and don't do this twice."

The workflow: pick an endpoint with real named consumers; write the schema for its current, real behavior, not an aspirational one; assign it a version and explicitly state the scheme; then write down everything the schema can't express by walking the five categories against the real implementation (read the handler code, check what actually happens on retry); for each behavioral rule, note how someone would verify it (the seam Level 6's provider verification picks up); and bump the version deliberately on every future touch, cross checking whether the change needs a schema update, an appendix update, or both. The artifact pattern that makes this durable is a separate, deliberately maintained behavioral contract appendix alongside the schema, not a YAML comment (which recreates the staleness problem), naming side effects (sync vs. async, with real latency figures), idempotency reality (accidental vs. enforced), ordering guarantees (or their absence), rate limits, and error semantics (what 404 actually means here, what's safely retriable). Pitfalls: "fully typed" mistaken for "fully specified" (100% OpenAPI coverage still ships behavioral breaks); trusting free text description fields as the behavioral contract (never machine checked, goes stale instantly); confusing "the schema hasn't changed" with "nothing changed" (a provider can rewrite its entire internals, sync to async, a silently reordering index, without touching the schema); versioning the whole API instead of the artifact's real granularity; skipping the appendix because "we'll write good tests" (tests prove behavior at write time; the appendix teaches a new engineer six months later without reading the handler); auto generating schema from code and calling it done (codegen can't generate "and this isn't actually idempotent"); and bumping PATCH for a behavior only change like a tightened rate limit, which no diff tool will ever flag.

Prove it: write a versioned schema fragment for one real endpoint with an explicit version scheme statement, paired with a behavioral contract appendix covering all five categories (side effects, ordering, idempotency, rate limits, error semantics) for that same endpoint, sourced from reading the real handler, not invented.

Level 5, Consumer Driven Contracts: Let the Consumer Write the Spec.

Capability: write a real Pact style consumer test that records actual usage from real consumer code as an executable, machine checkable artifact.

Concepts in this level's cluster: consumer driven contracts (CDC).

Teaching. Traditionally the provider team authors the spec; consumers read it and hope it stays true. Specs drift, a provider ships a field rename that technically isn't in the "required fields" list, nobody re reads the spec, and consumers break in production. CDC flips authorship. Each consumer writes a test against a mock of the provider, encoding exactly the requests it sends and exactly the parts of the response it actually reads. Running that test produces a pact file, a machine readable record of real usage, not aspirational documentation, generated by executing real consumer code. The provider (Level 6) later replays this file against its real implementation. The mental shift: stop asking "what does the provider promise?" and start asking "what does this consumer's code actually require to function?" A provider's spec might declare twelve fields on a Payment object; a given consumer might use two, CDC captures the two, and that precision is the whole point.

Mechanically, three steps: the consumer team writes a test against their own code that hits a mock provider (spun up by Pact, or Spring Cloud Contract on the JVM) instead of the real one, setting up an interaction, "when I send this request, the mock should return this response." Running the test simultaneously verifies the consumer's own client/parsing code and records the interaction to a pact file as a byproduct of passing. That file travels to the provider, whose replay (Level 6) is what turns the hypothesis into a fact, a passing consumer test alone tells you nothing about the real provider; it only proves the consumer's logic is correct if the provider behaves as stated. Skipping provider verification and calling the consumer test alone "contract tested" is the single most common and dangerous CDC shortcut.

Three concrete failure modes CDC catches that provider authored specs miss: a provider adding a new required field the consumer never asked for, irrelevant to the consumer's actual contract, so no false confidence either way; a provider changing a field's semantics without changing shape (status used to mean payment status, now shipment status), a CDC matcher on the value space (e.g., a regex over allowed values) fails verification when a semantically different value like shipped appears where was expected; and a consumer depending on undocumented behavior (empty array vs. null on zero results), the consumer's actual mock interaction pins the exact shape needed, and provider verification proves the real endpoint matches it. A provider rarely has one consumer, might have, and a, each producing its own pact file. The provider's true combined obligation is the union of only the fields real consumers actually use, almost always smaller than its full spec, and a change safe for two consumers can still break the third, which is exactly why verification (L6) must replay every published pact and the broker (L8) tracks the full consumer list at scale.

CDC assumes you can identify and reach the consumer team to write a contract and wire it into CI, true for internal microservices, false for a public API with unknown, unbounded external consumers, where you fall back to provider authored schema as contract (Level 4) plus strict semver and deprecation policy (Level 10). Rule of thumb: if you can list every consumer by name and get a PR merged in their repo, CDC fits; otherwise it doesn't. The workflow: identify one real call your consumer code makes (grep the actual HTTP client call, not a hypothetical); write a Pact consumer test that starts an in process mock provider, declares the interaction under a named provider state, points the real consumer client code at the mock, and asserts correct parsing; run it, which writes a pact JSON file as a side effect; publish the pact to the broker with a real version identifier; and let the provider's CI pick it up. The critical discipline: write the contract from what the code does, not from what you wish the API supported, an aspirational "I'd like a refundedAt field" recorded as if it were current usage is a feature request wearing a contract's clothes, not a consumer driven contract.

Two mechanics matter in the produced pact file: matching rules ( means "must be a number," not "must be exactly 4999"; pins a pattern, not a literal string) are the difference between asserting shape/constraints and pinning brittle incidental example data, without them every pact would break on any value change; provider state ("a payment with ID pay 123 exists and is paid") is a label naming a precondition, meaningless until the provider wires up code that can actually establish it (Level 6). Pitfalls: treating a green consumer test as "the API works" (it only proves your parsing code, nothing about reality, skipping provider verification is the most common CDC failure); over specifying the contract with fields the consumer doesn't read (copy pasting the full example response recreates the provider spec problem inside a CDC tool); using literal values instead of matchers everywhere (pins incidental data forever, trains teams to see contract tests as annoyingly brittle and start ignoring failures); writing contracts for wished for behavior instead of exercised behavior; skipping error path interactions (recording only the happy path misses every distinct 404/500/validation error shape the consumer actually branches on); assuming this covers async, it doesn't, there's no request to intercept for message/event boundaries (Level 9); and never publishing the pact file, leaving it a local artifact with zero cross team safety.

Prove it: write a real, runnable Pact consumer test for one actual call your consumer code makes, asserting only the fields your code touches (with proper matchers, not literals), covering at least one happy path and one error path interaction, and generate the resulting pact JSON file.

Level 6, Provider Verification: Prove the Real Server Honors It.

Capability: wire a CI job that replays a consumer's recorded pact against the actual, real provider codebase, using provider state handlers to set up realistic preconditions.

Concepts in this level's cluster: provider verification.

Teaching. Level 5 got you a pact file, a claim, not a fact. It has never touched the provider's actual code; it doesn't know if the route handler still exists, still returns that field, still behaves that way with zero rows instead of three. Provider verification turns the claim into a fact: replay each recorded request against the real provider, real router, real controller, real serialization, real middleware, not a hand maintained fake of it. The wrinkle that makes this non trivial: an endpoint often needs different behavior for different consumer expectations (order 42 exists with three line items vs. order 42 doesn't exist), each recorded as a separate interaction tagged with a plain English provider state. Verification's second job, beyond replaying requests, is actually putting the provider into that state (seed the test DB, stub a downstream call) before firing the request.

Mechanically: fetch the pact(s), from a broker, querying for pacts where you're the provider, for consumer versions currently deployed; stand up the real provider in test mode (real routing/controller/serialization code path, but a test database and stubbed external calls); for each interaction, resolve the provider state by running a registered state handler; replay the exact recorded request; diff the real response against the recorded expectation semantically, respecting matching rules, extra fields the provider added since recording are fine (forward compatible), missing fields or wrong types are a mismatch; and publish the pass/fail result back to the broker, which later powers (Level 8). The critical inversion from a normal test: in an ordinary integration test you write both the request and the assertions, testing your own beliefs about your own system. In provider verification, the request and expected response are data you don't control, authored by someone else's real usage. You're not asserting what you think should happen, you're asserting what someone else actually depends on, which is why it catches things ordinary tests miss.

Choosing how to set up provider state matters more than it looks: data existence states are seeded directly into the real test database (fast, exercises real queries, needs migrations kept current); downstream response states are stubbed at the network boundary (keeps verification hermetic, but the stub must stay in sync with the downstream's own real contract, ideally its own pact); feature flagged states are set directly (cheap, but can mask flag interaction bugs); time dependent states need a frozen/injected clock (skipping this is a top cause of flaky verification); auth/identity states should use a real test mode issued token, not a bypass header (a bypass header verifies nothing about the auth layer). The workflow: register provider state handlers for every distinct string used across every consumer's interactions (real setup code, not a stub); wire the verifier (pulling pacts from the broker, publishing results, tagged with the provider's own git commit as its version); boot the real app in CI before the verifier runs; run on every PR, not just merge to main, so it's a gate not a report; publish results back to the broker; and give developers a fast local path so they find out before even opening a PR.

Pitfalls: state handlers that don't actually change state (log a message or set an in memory flag but never touch the real persistence layer the app reads, produces false failures or, worse, false passes); verifying against a mock/stub of the provider instead of the provider itself (defeats the entire point, turns it back into "does our understanding of our contract match our understanding of our contract"); provider state string mismatches ( vs, silent skip in some frameworks, hard failure in others; treat these strings as an API in their own right, agree on a naming convention); verifying only the latest consumer pact instead of every version currently deployed (consumerVersionSelectors should target deployedOrReleased plus mainBranch, not just newest); order dependent or leaky state handlers (a beforeEach reset to a truly known state before every interaction is not optional at scale); treating a passing verification as done forever (a pact verified against commit abc123 says nothing about abc124, must re run on every relevant change); confusing "verification passed" with "safe to deploy" (that further question needs the broker plus, Level 8); faking expensive to construct states with a "close enough" happy path handler (reintroduces exactly the gap CDC removes, a signal the state belongs in an integration/e2e test instead); and letting the state handler registry sprawl unowned as consumers multiply (near duplicate states proliferating with nobody owning cleanup, the seed of Level 10's governance problem).

Prove it: wire a provider verification test into CI for a real provider and one of its consumer's pacts, including at least one real state handler that seeds actual data (not a shortcut), running on every PR and publishing results, then deliberately break something the pact depends on and confirm the CI job fails with a diff naming the exact interaction and field.

Level 7, Where Contract Tests Live in the Test Topology.

Capability: place contract tests deliberately between integration and e2e tests, and use them to retire the shared staging deploy standoff.

Concepts in this level's cluster: contract tests in the test topology.

Teaching. "Does Payments still accept the shape Checkout sends it" doesn't fit the classic pyramid: it's not a unit test (mocking Payments away can't tell you Payments changed), not really an integration test (that's your own service plus your own infra), and technically an e2e test but a sledgehammer for a thumbtack if it means running the whole journey through five real services to check one field rename. Without a deliberate slot, this check either doesn't happen, or happens the expensive way: a shared staging deploy standoff, N teams contend for one shared environment to prove compatibility, so nobody can deploy until everyone's current deploy is also compatible, and nobody can tell whether a new staging failure is theirs or someone else's, because "fine" is defined relative to whatever else happens to be sitting in that environment at that moment.

A realistic test topology has five layers: unit (one function, all collaborators mocked, ms, seconds, every commit); integration (one service plus its own real infra, seconds, minutes, every commit); contract (one boundary between two services, real provider code, no real network hop, no full environment, seconds, minutes, every commit in both consumer's and provider's CI); e2e/system (a full journey across N real running services, minutes, tens of minutes, scheduled or pre release, not every commit); and manual/exploratory (hours, occasionally). Contract is the load bearing row because it answers what neither of the others can: integration proves your service works against its own infra but says nothing about whether the service you call still behaves as you think; e2e proves the whole chain works right now but requires the whole chain deployed simultaneously, exactly the shared staging bottleneck. Contract tests answer "does the boundary between A and B still hold, independent of whether the rest of the system is deployed anywhere", narrower, cheaper, more frequently askable, and the question that actually causes most boundary incidents (one edge quietly stopped matching, not the whole system falling over).

Provider verification (Level 6) is the mechanism that makes this trustworthy rather than aspirational, it's not enough for the consumer to write down what it expects; someone runs those expectations against the actual provider codebase, and that's what resolves the standoff: nobody waits for a shared environment where both happen to run compatible versions, because the provider verifies against a recorded contract, not against the consumer's live process. It's worth naming why this specific placement is load bearing: push contract checks earlier into unit territory (mocked) and you lose the "against the real provider" property, becoming a hand maintained mock that silently drifts; push them later into e2e territory (needing a deployed environment) and you lose the "independent of the rest of the system being up" property, you've just built a faster e2e test.

A worked pipeline: consumer side CI runs unit and integration on every commit, plus a job (needs only unit) that runs the pact style consumer test and publishes to the broker with zero network dependency on the provider being deployed anywhere; e2e smoke runs only nightly or pre release tag. Provider side CI mirrors this with a job that boots the real service, pulls pending contracts, applies provider states, replays, and publishes results, slower than a unit test (booting a real process) but nowhere near e2e slow (no second real service, no shared environment). The gate (Level 8) sits after this, checking whether the version about to deploy is verified compatible with whatever's currently deployed of everything it talks to, replacing "deploy to shared staging and see what breaks."

Producing this artifact for real means drawing a component/dependency map and overlaying which test type owns each boundary, then auditing existing e2e tests against a simple heuristic: "does this test still tell me something if I replace every real downstream service with a contract verified double?" If yes, the assertion is entirely about what got sent and what came back, it's a contract test wearing an e2e costume; retire it. If no, the assertion depends on real cross service state changing (inventory actually decrements, a charge actually posts, two concurrent requests race), it earns its keep as e2e and stays. If every one of your e2e tests turns out to belong in the "retire" column, that's a sign you don't have enough contract coverage yet, not that e2e is unnecessary. Pitfalls: deleting e2e coverage entirely (contract tests verify interfaces, not outcomes, "got a 200" is a contract fact, "money actually moved and the ledger balanced" is not); running provider verification nightly instead of per commit/per deploy (an eight hour window is enough to ship and deploy a breaking change); keeping redundant e2e tests "just in case" (doubles maintenance cost, teams start skipping the slow suite, erasing the actual outcome level safety net); the provider team treating verification as the consumer's problem (if it's bolted onto only the consumer's pipeline, the team who can fix a break never sees it); confusing contract test placement with unit test placement (a mocked provider test with no publish step and no real provider verification ever running catches nothing the provider changed); confusing it with e2e placement (standing up the full provider service and a real network hop is just a slow, flaky e2e test in a costume); stale provider states (a fixture accurate a year ago, never updated as the domain model evolves, gives a green check that means less than it appears to); and making the broker a hard dependency with no fallback (an outage blocks every deploy, truncated

Prove it: draw a test topology diagram for one real multi service system, component/dependency map, an overlay naming which test type owns each boundary and which CI stage/trigger runs it, and a table auditing your actual existing e2e tests as "keep" or "retire" against the contract double heuristic.

Level 8, The Broker and Can I Deploy.

Capability: stand up a contract broker with environment tagging and wire into a real pipeline as a hard deploy gate.

Concepts in this level's cluster: the contract broker and can i deploy.

Teaching. Suppose the standoff from Level 7 is solved on paper: both sides write and run contract tests, both pass. Someone still has to answer, concretely, at 4:55pm on a Friday: "is it safe to deploy v2.3.1 to production right now, given whatever version of and are currently running there?" Nobody knows, the tests that passed did so against whatever commit each team happened to have checked out days ago, with no record. This is the moment teams either invent a doomed spreadsheet or build a broker. The broker is boring infrastructure by design: a database with an API that answers one question well, for this consumer version and this provider version, has verification ever succeeded, and is that verification still the one currently deployed to the environment you care about?

Two mechanisms do the real work. Mechanism 1: the broker is a compatibility graph, not a file server. It stores pact files (Level 5) and verification results (Level 6), but its real value is the edges. Every provider verification run, pass or fail, publishes a result with both version identifiers attached, building a graph you can query for any pair. Mechanism 2: environments are tags on versions, and is a graph query. A version is a git SHA that has been deployed somewhere, the broker lets you tag a version with an environment (production, staging) the moment it's deployed there. then asks: if I deploy version X of service A into environment E, will it be compatible with whatever versions of A's known consumers/providers are currently tagged as deployed to E? That's a live, environment scoped question, not "did these versions ever pass a test once", it's the mechanism that finally kills the shared staging environment as a coordination device, because the broker already knows, from independently run CI, whether a pair is compatible.

A worked trace: a consumer merges a change, publishes a new contract version to the broker; the provider's CI (triggered via webhook) pulls it, runs verification, publishes PASS/FAIL tagged with both versions; the provider deploys to staging, and the pipeline calls the broker to record that deployment/tag; later, wanting to deploy to production, the provider's CI asks; the broker finds every consumer currently tagged production for this provider, checks whether a PASS edge exists against the candidate version, and green lights or blocks accordingly. Nobody spun up a shared environment, and nobody had to remember to ask the other team what version they're on.

The workflow: stand up the broker (self hosted Pact Broker, Postgres backed, or Pactflow as hosted SaaS, treated with the same operational rigor as your artifact registry: backups, TLS, auth, uptime expectations, because it's now on the critical path of every deploy); publish contracts with real, stable version identifiers, a full git SHA, never latest or a branch name, since that's the single most common broker misconfiguration and makes the graph meaningless; wire a webhook so provider verification runs automatically the moment a new contract publishes, closing the loop without a human coordination step; tag deployments as they happen as part of the deploy pipeline itself, and call on rollback or the broker's picture of "what's live" drifts from reality; and gate the actual deploy on, retrying for a minute or two on UNKNOWN (verification still in flight) rather than hard failing, since blind failing on UNKNOWN turns a timing race into a false positive outage.

Pitfalls: version tags that aren't stable identifiers (publishing against latest or a branch answers "was some build on this branch ever compatible," not "is this exact build compatible"); forgetting on rollback (a silent rollback leaves the broker approving deploys against a version that isn't actually running); treating the broker as a pact file dump and never calling or tagging environments (gets you an audit trail and zero deploy safety, the value is entirely in the gate); UNKNOWN treated as FAIL without retry (a false positive pipeline outage that leads teams to disable the gate entirely); one broker instance per team (recreates the siloed knowledge problem the broker exists to solve); no monitoring on the broker itself (once it's a hard gate, it's a single point of failure for every deploy, decide up front whether an outage fails deploys open or closed, and document it); and confusing "verification passed" with "deployed" (a green edge means the pair can be compatible if both are deployed together, not that either side has shipped, skipping the deploy time check and deploying anyway defeats the whole mechanism).

Prove it: stand up a broker (self hosted or hosted), wire a real CI pipeline that publishes contracts with git SHA versions, runs provider verification with results published back, tags deployments to at least one environment, and gates a deploy job on, then deliberately break the gate (a consumer contract change unverified against the provider) and confirm the deploy step never fires.

Level 9, Contracts Beyond Request/Response.

Capability: extend consumer driven contract testing to async/event boundaries via a schema registry, and sequence a genuinely multi consumer deprecation with a real enforcement mechanism.

Concepts in this level's cluster: async and event contract testing; the expand contract pattern at the event/message boundary and multi consumer deprecation.

Teaching. Everything through Level 8 assumes there's a request and a response to intercept. That assumption fails for a message on a Kafka topic, an SNS event, a RabbitMQ job: publishes OrderPlaced and returns immediately, structurally unable to know who reads it, when, or whether at all. Zero, one, or fifty consumers can subscribe to the same topic and the producer's code never changes, decoupling not just in deploy schedule but in existence. That's a feature for architecture and a liability for contract testing: if you don't know who's listening, you don't know whose expectations you're about to violate.

Why the HTTP mechanics don't transfer: a Pact HTTP consumer test works because real client code makes a real call against a mock server with a clear request/response pair to record. A message consumer has a handler invoked asynchronously whenever the broker delivers, there's no call to mock. Message pacts (Pact's term for this; other CDC tools have equivalents) shift what's recorded: the consumer test invokes its real handler directly with a constructed message body, and the pact captures that body. Provider verification then generates a real message via the producer's actual message building code and checks it against every consumer's recorded body, same spirit as Level 6, applied to a payload instead of an exchange.

The schema registry becomes the primary safety net, not a secondary one. In REST, the broker (Level 8) tracks specific consumer/provider version pairs, that only works because it knows who the consumers are. For events, most of "did I break someone" protection has nowhere to live except the schema itself, enforced mechanically at publish time by a schema registry (Confluent Schema Registry for Kafka is canonical; AWS Glue and Azure Schema Registry play the same role). Every schema version registers against a subject, and the registry enforces a compatibility mode: BACKWARD (new schema can read data written with the previous one, protects consumers upgrading after the producer); BACKWARD TRANSITIVE (can read data from any previous schema); FORWARD (data written with the new schema can be read by the previous one, protects consumers who haven't upgraded); FULL (both hold, either side can deploy first safely); NONE (no check, used deliberately and briefly). This is the mechanical, registry enforced version of Level 3's backward/forward theory, but with real teeth: a registry in BACKWARD/FULL mode hard rejects an incompatible registration at publish time, before a single message ships, which is strictly more protection than CDC alone gives, applying even to consumers the producer has never met.

The anonymous subscriber problem: unlike an HTTP provider (which can often enumerate callers via access logs or API keys), a Kafka topic doesn't require subscribers to register anywhere visible. Consumer group IDs and offsets give a partial signal, but a stateless reader, an analyst's one off console consumer session, or a raw assign and seek job won't show up. The broker's core mechanism, "we know every consumer/provider pair, so we can gate on it", doesn't fully transfer; you compensate mechanically (the registry blocks bad schemas regardless of who's listening) and organizationally (maintaining your own consumer registry by policy, since the platform won't hand you one for free, the seed of Level 10's governance). Replay changes what "migrated" even means: an HTTP consumer that upgrades is done; an event consumer rebuilding state from a compacted topic's beginning re reads messages in whatever shape they were written years ago, an old shape can't be fully retired just by changing what new messages look like; it's baked into disk. Delivery semantics are part of the implicit contract too (Level 1's framing, extended): at least once delivery means every handler eventually sees a duplicate, a non idempotent consumer has an implicit dependency on "exactly once" that the broker never promised and no schema can express; a multi partition topic only guarantees order within a partition, not globally, so a consumer assuming global ordering has an implicit contract with the producer's partitioning key nobody wrote down. Neither a message pact nor a registry check catches either, they're shape only tools; state delivery assumptions explicitly (AsyncAPI doc, README, consumer registry entry).

No single check is sufficient alone: registry compatibility catches shape breaks against anyone, known or not, but misses semantic drift and delivery assumptions; message pacts catch a specific known consumer's real handler breaking, but miss anyone not in the registered pact set; a manual consumer registry/deprecation timeline tracks coordination but is a tracking artifact, not a test; consumer group lag monitoring catches a tracked group falling behind post cutover but misses stateless readers entirely.

The workflow for a genuinely breaking event schema change: classify it with Level 2's taxonomy first (is it actually breaking, or does it just feel scary); design and register the expand shape, confirming the registry accepts it under the current compatibility mode as a hard CI gate; update the producer to dual populate old and new fields with a publish contract test proving the real message building code does so; build (or refresh) a best effort consumer registry from every available source, ACL grants, consumer group offset audits, service catalog, team channels, marked explicitly as incomplete, not guaranteed; get each known consumer to write or update their own subscribe contract independently (don't write it on their behalf, that reintroduces the hand written spec problem CDC exists to avoid); publish a deprecation timeline naming every consumer, an owner, a deadline, and the sunset mechanism, the concrete technical trigger (a flag flip, a schema version bump) that actually enforces the deadline, as distinct from a soft announcement nobody acts on; track migration status visibly against the deadline; execute the sunset with a canary cutover (a percentage of traffic/partitions first) rather than an all at once flip, so a missed consumer surfaces as a partial, contained signal; and handle stragglers with a pre declared exception plan and rollback trigger decided before the deadline, not while paged.

Pitfalls: treating registry compatibility as a complete contract test (it validates shape, not semantics, a field can stay technically valid and silently carry degraded meaning); trusting your consumer list is complete (say so explicitly, back it with lag/error monitoring as a technical fallback); no real deadline because there's no natural enforcement point (an HTTP provider can just 404 an old endpoint on a day it chooses; an event producer can keep a field "alive" forever unless someone with real authority owns the date, Level 10's mandate); forgetting replay/rebuild consumers (a consumer rebuilding full state from topic history hits old shape messages regardless of what's new today, either backfill the topic or accept the reading code must stay tolerant indefinitely, a real permanent cost); skipping either the registry check or the message pact (they catch different failure modes; running only one leaves exactly the other's gap open); wrong deploy order across independent teams (the producer must dual populate before any consumer reads the new field, Level 3's ordering constraint, now spread across N teams on N release calendars); duplicate/out of order processing masquerading as a contract bug (a consumer group reset combined with at least once delivery can look like a schema mismatch when it's really an idempotency gap); one deadline with wildly different blast radii used as an excuse to let low stakes consumers' casualness drag the whole migration; and assuming a subject's compatibility mode is actually set correctly (a subject accidentally left in NONE, common right after a registry migration, will happily accept a breaking change with zero warning; audit configs, don't assume them).

Prove it: for one real event schema change, produce the registered expand phase schema with its compatibility mode CI gate, a producer side publish contract test proving the real message builder dual populates, a consumer side subscribe contract for at least one real consumer, and a deprecation timeline table (consumer, owner, status, deadline) plus a named sunset mechanism.

Level 10, Architecting Contract Testing Across an Organization.

Capability: design and defend the org wide policy layer, ownership, mandatory gates, deprecation SLAs, broker as platform, and outcome metrics, that makes contract testing the organization's default.

Concepts in this level's cluster: org wide contract governance.

Teaching. Every earlier level assumed a team that already believes in contract testing, already runs a broker, already knows which states to write. That's the easy 20%. The hard 80% is contract testing surviving contact with an organization: forty services, twelve teams, and a provider team that just got paged by a consumer it never knew existed. Contract testing doesn't fail technically at scale, scales fine to thousands of pacts. It fails organizationally, because nobody owns the obligation, nobody enforced the gate, nobody set a clock on deprecation, and nobody funded the broker as if it were production infrastructure.

Four failure modes appear only at organizational scale, each needing a different governance answer. Ownership diffusion: a provider ships a change, five consumers depend on it, some in a different business unit the provider team has never spoken to, when it breaks consumer number 4, whose fault is it, and without an explicit rule this becomes an expensive Slack argument every single time. Gate inconsistency: Team A wires as a hard blocker, Team B as an ignorable notification, Team C never wires it in, the org has contract testing in name but not enforcement, which is the single most common way these programs quietly die (not rejection, but being optional everywhere except the one team that championed it). Deprecation without a clock: a provider marks v1 superseded by v2; nine consumers use it, six migrate, three don't because nothing made staying on v1 cost them anything, eighteen months later the provider still runs two versions, doubling maintenance forever, because deprecation without a deadline is just "supporting it forever" with extra steps. Broker as afterthought infrastructure: deployed as a side project with no on call, no backup, no upgrade path, works for eight months, then goes down during a release freeze and thirty engineers discover simultaneously that their release process has a single point of failure nobody was watching. The org wide answer to all four has the same shape: write down who's on the hook (ownership); make the gate non optional and centrally enforced (mandatory CI gates); put a number and a date on staleness (deprecation SLA); fund the coordination layer like production (broker as platform). None of these are technical problems, they're policy problems enforced by technical means.

A composite scenario shows how these rarely fail in isolation: a pricing team renames a field and flips its semantics; nobody knows three other services read it because the architecture diagram is two reorgs stale (ownership diffusion); one consumer's pipeline blocks the deploy via, another only logs a warning nobody reads, a third was never onboarded to the broker at all (gate inconsistency); the change ships anyway since two of three gates didn't stop it; a consumer silently gives customers 100x too large discounts for four hours before a finance alert catches it, not a CI failure, the exact production incident contract testing exists to prevent; the postmortem reveals this endpoint was "deprecated" eight months ago on a Confluence page nobody enforced (deprecation without a clock); and when the platform team scrambles to check the broker's compatibility matrix, it's been down for six days on an unmonitored instance (broker as afterthought). Every governance mechanism below exists to close one specific gap this scenario exposes.

The rollout workflow, itself a project with phases: inventory the actual dependency graph first, don't trust the stale architecture diagram; reconcile broker derived data (real, exercised pact relationships) against traffic derived data (service mesh access logs, API gateway logs, distributed tracing) to find what's really talking to what, which is Level 1's "the contract is defined by real usage" applied at organizational scale; anything calling a provider with no corresponding pact is rollout backlog, not a team doing something wrong. Define ownership on paper, one row per provider service in the service catalog (owning team, on call, consumers from the broker matrix), a table, not prose, because prose ownership rots silently while a required catalog field fails visibly when left blank; this doesn't mean the provider writes every consumer's pact (consumers still own that per CDC), only that when the matrix says "provider X breaks consumer Y," team X is who gets paged. Decide gate placement and make it uniform: exactly one point in every pipeline where runs as a blocking step, centralized in a shared CI template, not copy pasted per repo, so using the standard deploy path is compliance, which is what prevents Team C from quietly never wiring it in. Attach a deprecation SLA to every breaking change with a fixed clock, not a vibe: announce (expand ships, broker tags old version deprecated with a sunset date), migrate (a tracked window, e.g. day 0, 60), warn (an automated reminder to lagging teams and their EM at roughly 75% through the window), contract (old version starts failing by policy, this is the enforcement, not a calendar reminder), escalate (unmigrated consumers become a cross team incident escalated to both EMs). The duration is a business call (60 days is reasonable for internal services, 6 12 months for external partner APIs); the shape, announce, track, warn, hard cut, escalate, is what prevents "d truncated

The artifact that ties this together is a one page org standard (ownership rules, the five item mandatory gate list, the deprecation SLA table, the broker as platform commitments, and the outcome metrics list) ending in an explicit economic case: framed not as "correctness" or "best practice", a values debate you can lose to deadline pressure, but as insurance, converting an unplanned 2am multi team incident into a failed CI check at 2pm that one engineer fixes before merge. The break was always going to happen; the standard only changes when you find out. Pitfalls: writing the standard but not centralizing gate enforcement (a wiki page policy gets partial compliance and false confidence); a deprecation SLA with no technical enforcement, just a Slack reminder (a suggestion, not an SLA, the old version's must actually start failing past the date); treating the broker as a pet project once more than two teams depend on it for deploy unblocking; assigning ownership to a generic "API team" catch all that gets paged for services it doesn't actually operate or understand; rolling out hard blocking gates everywhere on day one before pact coverage is real (breaks every deploy in the company simultaneously, roll out advisory/logged first, then flip to blocking per service once coverage exists); confusing adoption metrics for outcome metrics (a rollout progress slide that says nothing about incidents actually prevented); having no fallback for broker downtime (the only two outcomes without one are blocking every deploy in the org, or someone quietly disabling the gate under pressure and never re enabling it); and selling the standard on testing philosophy instead of economics (naming the actual cost of your last integration break incident in engineer hours is the argument that survives a deadline pressured exec's pushback).

Prove it: write the one page org contract testing standard for your own org (or a realistic hypothetical one), ownership table, the five mandatory CI gates, a deprecation SLA timeline with real day numbers, the broker's platform ownership and fallback commitments, the outcome metrics list, and a closing economic case paragraph you could say out loud to a deadline pressured VP.

Glossary.

Anonymous subscriber problem: the pub/sub property that a topic's consumers aren't necessarily known to the producer or platform team, unlike an HTTP provider that can often enumerate real callers.

Backward compatibility: a new provider version doesn't break existing consumers still running old code; lets a provider deploy ahead of its consumers.

Behavioral contract: the set of rules a schema cannot express, side effects, ordering guarantees, idempotency, rate limits, error semantics.

Bounded context (integration boundary): a boundary around a domain model where terms and rules have one consistent meaning; crossing it is exactly where an implicit contract needs to become explicit.

Breaking change: a change to shape or behavior that at least one real consumer's existing code cannot tolerate, defined by real usage, not provider intent.

Breaking change linter (openapi diff / buf breaking / graphql inspector): a tool that diffs two schema versions and flags compatibility rule violations automatically in CI.

Can i deploy: a CI check against a broker answering whether a service version is safe to deploy given the currently deployed versions of everything it talks to.

Compatibility mode (BACKWARD/FORWARD/FULL/NONE, plus TRANSITIVE variants): the registry enforced rule for which schema changes are accepted against prior versions, the mechanical enforcement of backward/forward theory.

Consumer driven contract (CDC): a contract whose source of truth is the consumer's actual recorded usage, rather than a hand written provider spec.

Consumer registry (event context): an out of band, policy maintained catalog of who reads a given topic.

Consumer version selector / deployment tag: a label used by the broker and can i deploy to determine which versions are currently compatible in which environment.

Contract broker: coordination infrastructure storing published contracts and verification results, tagged by environment, answering can i deploy queries.

Contract test: a test verifying two independently deployed components agree on their interface, sitting between integration and e2e tests.

Deprecation window / sunset header: a published time period (and often an HTTP header) signaling a field/endpoint/schema is going away, with a deadline.

Deprecation SLA: a fixed timeline (announce, migrate, warn, contract, escalate) attached to a retiring schema version, with a technical enforcement mechanism.

Expand contract pattern: expand (add the new shape alongside the old), migrate (move consumers over independently), contract (remove the old shape), keeps every intermediate deploy state compatible.

Forward compatibility: an old provider (or old consumer) can safely handle data/calls produced by a newer version.

Hyrum's Law: with enough consumers, every observable behavior of a system will eventually be depended upon by somebody, documented or not.

Implicit contract: the full set of a consumer's actual dependencies on a provider's shape and behavior, whether or not written down.

Matching rule: pact metadata (like, regex, eachLike) turning a literal example value into a type/pattern assertion instead of pinning exact incidental data.

Message pact / asynchronous contract: a Pact style consumer expectation recorded against a message body and the real handler function, instead of a request/response pair.

Non breaking (backward compatible) change: a change every existing consumer's code continues to work against unmodified.

Org wide contract governance: the policy layer (ownership, mandatory gates, deprecation SLAs, platform funded broker, outcome metrics) making contract testing an enforced default.

Pact / pact file: the dominant CDC framework and the JSON artifact it generates from a consumer test, recording exact requests and expected responses, later replayed in verification.

Provider state: a named precondition a provider verification test sets up on the real provider before replaying a recorded interaction.

Provider verification: running a consumer's recorded contract expectations against the real provider codebase in CI, using provider states.

Schema artifact (OpenAPI / JSON Schema / protobuf / GraphQL SDL): a formal, machine readable description of shape, fields, types, required vs optional, not of behavior.

Schema registry (e.g., Confluent/Avro): a service storing and versioning message/event schemas, enforcing compatibility rules at publish time.

Schema versioning: a deliberate scheme for evolving a schema over time (path versioning, semver on document, field level versioning), distinct from semver on the API as a whole.

Semantic versioning (semver) for APIs: encoding compatibility intent in a version number, major for breaking, minor for additive, patch for fixes.

Shared staging deploy standoff: the failure mode where multiple teams contend for one shared staging environment, creating a bottleneck and false confidence.

Subject: a schema registry's named, versioned schema stream for a topic, conventionally /.

Sunset mechanism: the concrete technical trigger (flag flip, schema bump, compatibility mode change) that actually stops supporting a deprecated shape.

Tolerant reader: a consumer implementation that only reads the fields it needs and ignores unknown ones, surviving non breaking changes automatically.


Part 5. The Contract You Never Signed.

L01, The Contract You Never Signed.

Intuition.

You have never signed a contract with the team. Nobody sat down with 's engineers and 's engineers in a room and negotiated terms. And yet a contract exists, a real one, enforceable in the sense that breaking it will page someone at 2am. It was formed the moment sent its first request and parsed the response. From that instant on, whatever reads out of that response, every field, every status code, every header, every assumption about ordering or timing, is a term of the deal, whether or not anyone wrote it down.

This is the single idea this whole guide is built on, so get it exactly right before moving anywhere else: the contract is defined by what a real consumer depends on, not by what the provider intended to offer. A provider team can publish a beautiful OpenAPI spec, mark half the fields "internal, do not use," and still be bound by a contract they never agreed to, because some consumer, somewhere, is depending on the field they marked internal. Provider intent is a wish. Consumer dependency is the contract.

The corollary is uncomfortable: you cannot know what your API's contract is by reading your own code or your own docs. You can only know it by reading the consumers. This is the opposite of how most engineers think about API design, provider first, "here's what I built, here's the doc, go use it." Contract testing starts from the other end: "here's what is actually being used; that's the thing I'm not allowed to break."

Two services that talk to each other over a wire, a queue, or a shared database are married whether they filed paperwork or not. This lesson is about learning to see the marriage, to look at an integration point everyone treats as "just an HTTP call" and recognize it as a set of binding, if unwritten, promises.

Why does this matter at a staff level and not just as a testing technicality? Because the cost of missing an implicit contract doesn't show up where you're looking. It shows up as an incident three weeks after a "safe, fully tested" deploy, traced back through a support ticket, a stack trace in a service nobody remembered depends on yours, and a git blame that lands on a PR titled "cleanup: remove unused looking field." The fix at that point is a hotfix and a postmortem. The fix at this point, before the change ships, is one afternoon spent reading a consumer's code. Contract testing as a discipline exists because "read the consumer's code before you change the provider" doesn't scale past a handful of services and a handful of engineers who all sit near each other; everything from L02 onward is about preserving this lesson's habit of mind once that stops being true.

What's actually happening.

Every time service A calls service B, three things happen simultaneously, and only one of them is usually visible:
A wire event happens. A request goes out, a response comes back (or a message is published and, at some later point, consumed). This is the part everyone sees in logs and traces.
A shape is exchanged. JSON, protobuf, whatever, some structured data crosses the boundary. This is the part that shows up in an API spec, if one exists.
An agreement is exercised. The consumer's code does something specific with what it received: branches on a status code, reads a field into a variable, checks a header, assumes an array is non empty, assumes a POST is safe to retry. This is the part that is almost never written down anywhere, and it's the actual contract.

Most teams think "the contract" is item 2, the schema. It isn't. The schema is an artifact that describes part of the contract (more on that gap in L04). The contract itself is item 3: the specific, load bearing ways a specific consumer's code depends on the provider's behavior. Two consumers hitting the identical endpoint can have different contracts with the same provider, because they depend on different subsets of the response. might depend on being the primary SKU; a consumer of the same endpoint might not care about item order at all but depends on total cents being an integer, not a float, because it feeds a ledger that cannot tolerate floating point drift.

This reframes what "breaking" means. A change is breaking not by some abstract semver rule but relative to a specific consumer's actual reliance. Removing a field nobody reads is not breaking, even though it "changes the schema." Adding a new required field to a request body silently is breaking, even though it "only adds." Reordering an array that has never had a documented ordering guarantee can still be breaking, if a consumer built logic on the order that happened to hold in practice. Whether the provider meant for the order to be relied upon is irrelevant, Hyrum's Law: given enough users of an API, every observable behavior of the system will be depended on by somebody, whether or not it's part of the contract.

The gap between "what's in the written spec" and "what a consumer actually depends on" is where almost every production incident from an API change originates. It's rarely the documented, obvious contract that breaks. It's the undocumented header a consumer keys off for de duplication, the null vs. omitted distinction nobody thought was meaningful, the status code that used to only ever be and now can also be. This lesson is about training yourself to go find that gap before it finds you, by reading the consumer's actual code, not the provider's stated intentions.

Three ways to source the same inventory, in order of preference:

Static reading of the actual call site is the primary method for the artifact in this lesson because it's the only one of the three that tells you what the code will do on inputs it hasn't seen yet, which is exactly the question a breaking change decision needs answered. The other two are useful correctness checks, not substitutes.

The workflow.

This is a repeatable process for surfacing the implicit contract at one real integration point. Do this once, by hand, before you touch any contract testing tooling, the tooling in later lessons automates exactly this activity, and it will make no sense until you've done it manually and felt how much lives outside the spec.
Pick one integration point, narrowly. Not "the orders API", one endpoint (or one topic), and one specific consumer of it. " as called by " is a scope. "Everything exposes" is not a scope, it's a project.
Find the written spec, if one exists. Pull the OpenAPI/protobuf/GraphQL SDL definition, or the hand written docs page. Read it once and note what it claims: field names, types, required/optional, enum values, status codes, described error semantics. This is your baseline, the documented contract.
Go to the consumer's repository and find the actual call site. Not a wrapper, not a mock, not a test fixture, the real code path that fires in production. grep for the endpoint path or the client method that calls it.
Read outward from the call site and log every dependency you find. Concretely, look for:
Every field the response is destructured into or accessed by key.
Every status code branched on, including the else/default branch (what happens on a code nobody anticipated?).
Every header read, including ones that look like internal plumbing (rate limit counters, idempotency markers, feature flag hints).
Behavioral assumptions: retry logic and what it assumes about idempotency/safety, timeout values and what they assume about provider latency, ordering assumptions on arrays, whether null and "field absent" are handled the same way or differently, whether an empty array and a missing array are handled the same way.
Anything parsed out of a string that "shouldn't" be structured data, error messages matched with a regex, IDs whose format is assumed (UUID vs. incrementing int), timestamps whose precision or timezone is assumed.
Cross reference every dependency against the written spec from step 2. For each one, mark: fully documented, partially documented (e.g., field is documented but its "required ness" as actually relied on isn't), or undocumented (nothing in the spec mentions it at all).
Write the inventory. Turn steps 4, 5 into a structured document, the artifact for this lesson. This is not busywork; it's the thing that gets handed to the provider team, or turned into the first consumer driven contract test in L05.
Flag, don't fix. The point of this lesson is inventory, not remediation. You are not yet deciding whether the undocumented dependencies are "allowed", you're making them visible. Decisions about what's safe to change come in L02 once you have a taxonomy; decisions about formalizing this into an enforced spec come in L05, L06.

Produce the artifact.

The artifact is a contract inventory document for one real integration point, built entirely from reading consumer code, never from provider docs as the source of truth (docs are cross referenced, not trusted). Below is a worked example end to end, followed by the reusable template.

Scope: as called by.

Step 2, the written spec (excerpt of what 's OpenAPI doc actually declares):

Step 3, 4, the actual consumer code:

Step 5, 6, the inventory, cross referenced against the spec above:

How to build this table for your own integration point:
Columns are fixed: Element, Type (field / status code / header / behavior), what the consumer relies on (in your own words, not the spec's), exact source location, spec coverage (Yes / Partial / No), and risk if changed.
Every row must trace to a line of consumer code you actually read, not to a memory of "I think we use that field." If you can't point to the line, it doesn't go in the inventory yet.
Sort or flag the "No"/"Partial" rows separately, that's the deliverable's headline. A reviewer should be able to scan just those rows and see every place this consumer depends on something the provider has never promised.
Do this per consumer. If three services call the same endpoint, you get three inventories (or three columns in one table), they will not be identical, and the differences are exactly why "the contract" isn't singular per endpoint.
Timestamp it. This is a snapshot of consumer behavior on a specific date against a specific commit of the consumer's code, it goes stale the moment either side ships. (L05 and L08 cover how to stop re doing this by hand.)

Definition of done for the inventory. Before you call it finished, check it against these:
Every row cites a specific file and line in the consumer's repo, no row sourced from memory, from the provider's docs, or from "I'm pretty sure we use that."
The default/catch all branch (if one exists) has its own row, silence there is itself a dependency ("nothing outside my known set arrives"), not an absence of one.
Every field access has been checked for how null is handled versus how an absent key is handled, even if they turn out to behave the same.
Every array access has been checked for an ordering or non emptiness assumption, even if none exists.
Every header read (not just the ones that look meaningful) has a row, including anything that looks like internal plumbing.
Retry, timeout, and idempotency assumptions are captured as behavior rows, not skipped because they're not "fields."
Each row's "in written spec?" column has actually been checked against the spec text, not assumed.
The inventory is scoped to one consumer, if a second consumer of the same endpoint exists, it gets its own pass, not a merged guess.

Why "per consumer" isn't optional, a second, contrasting example. Point 4 of the workflow above insists you scope the inventory to one consumer at a time. Here's why that's load bearing and not just process hygiene. Take the same endpoint, but now inventory, a batch job that reconciles shipped orders against inventory counts overnight:

Two consumers of the identical endpoint, two different implicit contracts. doesn't care about items ordering at all, row 3 from the table simply doesn't exist here. But it has a dependency doesn't: any status code outside its known set is fatal to the whole batch job (raise for status throws, unhandled, and the job halts), where 's equivalent gap just shows a degraded UI to one user. And it correctly handles discount cents being absent (via ) in a way does not, but nobody has verified it handles discount cents being explicit null, which would silently subtract None from an int and crash Python at runtime just as surely as row 5 crashed the frontend, just via a different mechanism.

This is the entire point: a change that is perfectly safe for (say, always sending instead of omitting it when there's no discount) can be catastrophic for, and vice versa. There is no single "the contract for this endpoint" to check against, there is a contract per consumer, and a change is only non breaking if it respects all of them.

Pitfalls.

The docs as contract fallacy. Trusting the OpenAPI spec as ground truth and skipping the consumer code read entirely. Rows 3, 6, and 8 above don't exist in the spec. If you'd only read the docs, you would have shipped a "safe, documented, backward compatible" change that broke three things.

The provider intent trap. "That header is just internal debugging cruft, consumers shouldn't be relying on it" is a true statement about intent and an irrelevant one about reality. If row 8's header gets renamed in a "harmless internal cleanup" PR, double fires analytics events in production. Intent doesn't ship; behavior does.

Null vs. absent, treated as the same thing. JSON has two ways to say "no value" and most consumer code only correctly handles one of them. in a schema tells you almost nothing about how the consumer actually branches on it, you have to read the branch.

The unhandled status code black hole. Any consumer with a catch all "else" branch on HTTP status has an invisible contract: "no status code outside this known set will ever arrive." Every new status code the provider adds is a breaking change to that consumer, even though REST convention says adding a more specific status code is usually safe. It's only safe for consumers that were built to expect it.

Sampling one consumer and calling it "the" contract. There is no single contract for an endpoint, there's one implicit contract per consumer, and they can conflict (one consumer wants a field always present, another has no opinion, a third breaks if it's ever present). An inventory for says nothing about 's reliance on the same endpoint. Don't generalize past what you actually read.

Treating "not in the spec" as "not real." The gut reaction to finding an undocumented dependency (row 3, ordering) is to say the consumer is "wrong" to rely on it. Maybe, that's a conversation to have, but until that conversation happens and something changes, it is a live, breakable dependency in production. The inventory's job is to make it visible, not to adjudicate whose fault it is.

Confusing a snapshot with a system. Doing this exercise once by hand for one endpoint is the right first move, but it does not scale and it does not stay accurate. The moment 's code changes, this table is stale. That's the seam the rest of this guide exists to close, from a taxonomy for judging changes (L02), to automatically generated, always current versions of exactly this table sourced from real consumer test runs instead of a human reading code (L05), verified against the real provider in CI (L06).

Reading a wrapper or SDK instead of the call site. Many consumers don't call the provider directly, they go through a generated client, an internal SDK, or a thin HTTP wrapper library. Reading the wrapper's type definitions tells you what's possible to access, not what the calling code actually accesses. The inventory has to trace through to the real business logic call site (orderSummary.ts, not the generated OrdersApiClient), or it will overcount dependencies that don't exist and miss ones hidden behind destructuring or spread operators a few layers up.

Treating "we tested it manually and it looked fine" as equivalent to the inventory. A manual smoke test exercises one code path with one set of inputs, it will not surface the default branch dependency (row 7) or the null vs absent dependency (row 5) unless the tester happens to construct exactly the input that triggers them. The inventory is valuable precisely because it's built by reading every branch, not by observing one run.

Terms used.
Provider (producer), the service that exposes an API, publishes events, or otherwise offers behavior for others to depend on.
Consumer, any service, client, or code path that calls a provider and depends on some part of its shape or behavior.
Implicit contract, the full set of a consumer's actual dependencies on a provider's shape and behavior, whether or not any of it is written down.
Written spec, the documented artifact (OpenAPI, protobuf, GraphQL SDL, hand written docs) that describes some subset of the implicit contract from the provider's point of view.
Coverage gap, a dependency a consumer actually has that the written spec does not mention at all, or mentions incompletely (e.g., a field's type is documented but a downstream assumption about its ordering or nullability semantics isn't).
Breaking change (working definition for this lesson; full taxonomy in L02), any change to a provider's shape or behavior that violates a dependency a real consumer's code has on it, regardless of whether the change looks "safe" against the written spec.
Hyrum's Law, with enough consumers, every observable behavior of a system (documented or not) will eventually be depended upon by someone.
Default/catch all branch, the code path a consumer falls into when a response doesn't match any case it explicitly handles; a hidden contract in itself ("nothing outside my known set will ever arrive").
Null vs. absent, the distinction between a JSON field being present with value null versus not appearing in the payload at all; frequently handled inconsistently by consumer code even when a schema treats both as "no value."
Contract inventory, this lesson's artifact: a per consumer, per integration point document listing every field, status code, header, and behavior the consumer's real code depends on, sourced from reading that code, cross referenced against the written spec.
Call site, the actual line(s) of consumer code that invoke the provider (directly or through a thin wrapper) and consume its response; the required source for an inventory, as opposed to a type definition, SDK signature, or the provider's own docs.
Tolerant reader, a consumer implementation pattern (only reading the specific fields it needs, treating unknown fields/values as ignorable rather than fatal) that narrows the implicit contract on purpose; the opposite of what rows 3, 6, and 7 in the worked example show.

Going deeper.

Sibling lessons in this guide build directly on the inventory habit from this lesson:
L02, Breaking vs. Non Breaking: A Taxonomy for Change, turns the "risk if this changes" column above into a rigorous, reusable classification.
L03, Compatibility Has Two Directions, And an Order to Deploy In, what the inventory implies about deploy ordering between this provider and this consumer.
L04, Schemas Are the Artifact, Not the Contract, a deeper look at exactly what the written spec in step 2 can and can't ever capture (rows 3, 6, 8 above are the "can't").
L05, Consumer Driven Contracts: Let the Consumer Write the Spec, automates this lesson's manual workflow: the inventory becomes a machine checkable pact generated from consumer test code.
L06, Provider Verification: Prove the Real Server Honors It, closes the loop by running that generated pact against the real provider.
L07, Where Contract Tests Live in the Test Topology, situates this inventory driven check relative to unit, integration, and e2e tests.
L09, Contracts Beyond Request/Response, the same inventory exercise applied to an event/message boundary, where "the consumer" may not even be knowable in advance.
L10, Architecting Contract Testing Across an Organization, what it looks like when every provider owns an inventory like this for every consumer, enforced by platform infrastructure instead of one engineer's afternoon.

Existing corpus guides worth cross referencing./api design/ index.md, designing the shape this lesson teaches you to read from the outside in./api design beyond rest/ index.md, the same implicit contract problem shows up identically in GraphQL, gRPC, and RPC style APIs./microservices/ index.md, why independently deployed services produce this problem in the first place./distributed systems/ index.md, the deeper failure modes (partial failure, retries, idempotency) that showed up as "behavior" rows in the inventory above./testing strategy/ index.md and./integration e2e testing/ index.md, where contract tests fit among other kinds of tests you already run./message queues/ index.md, background for L09's async version of this same exercise./domain driven design/ index.md, bounded contexts as the organizational reason implicit contracts form at team boundaries in the first place.

A concrete next step if you want to internalize this before reading L02: pick a real integration point in a codebase you have access to, and build the nine row table above for it. You will almost certainly find at least one "No" in the spec coverage column you didn't expect.


Part 6. Breaking Vs Non Breaking Taxonomy.

L02, Breaking vs. Non Breaking, A Taxonomy for Change.

Intuition.

You've felt this before, even if nobody called it "contract testing." You add a field to an API response. Ship it Friday. Monday, a downstream team's dashboard is blank because their deserializer throws on unknown fields. You didn't remove anything, didn't rename anything, you added something, and it still broke a consumer.

Meanwhile, the same week, someone else removes a field nobody reads, ships it with zero warning, and nothing breaks.

Same category of action, "change a schema", wildly different outcomes. The instinct to treat "breaking change" as a synonym for "field removal" is the single most common source of production incidents in this space, because it's wrong on both ends: some removals are safe, some additions are not.

L01 established that the contract is defined by what a real consumer depends on, not by what the provider intended. This lesson turns that idea into something you can actually run against a diff. A taxonomy isn't a philosophy, it's a lookup table. Given a diff to a schema, you should be able to classify it in under a minute, without guessing, and increasingly, without a human at all.

The goal of this lesson is to build that lookup table for real, stress test it against real PRs, and then hand the same PRs to a schema diff tool to see where the machine agrees with you and where it doesn't. Disagreement is the interesting part, it tells you exactly where "safe by the schema" and "safe for the actual consumer" diverge.

What's actually happening.

There are three axes of change, and conflating them is why "breaking change" discussions go in circles.

1. Shape changes, the structure of the data itself: fields, types, required ness, nesting, enum values, array vs. scalar.

2. Behavior changes, what the endpoint does: status codes, error conditions, idempotency, side effects, rate limits, ordering guarantees.

3. Semantic changes, the meaning of a field or operation stays structurally identical but the interpretation shifts: amount was in dollars, now it's in cents; used to include trialing accounts, now it doesn't.

A schema diff tool can only ever see axis 1, and sometimes fragments of axis 2 (status codes are usually declared in OpenAPI). It is structurally blind to axis 3. This is the load bearing fact of this whole lesson: automated tools catch shape regressions; they cannot catch semantic regressions. Any taxonomy that pretends otherwise will give you false confidence exactly where you need caution most.

The second thing actually happening is directionality. Every shape change has two people who can be affected, the producer (serializing) and the consumer (deserializing), and "breaking" only means something once you say for whom. A field becoming optional to required is safe for whoever's producing it (they were already sending it) and breaking for whoever's consuming it if their deserializer enforces the schema strictly. Flip it: required to optional is safe for lenient consumers and breaking for consumers who assume presence and dereference without a null check. This is why the taxonomy below has a "depends on the consumer" column that isn't a cop out, it's the honest answer for a meaningful fraction of real diffs.

The third thing: breaking ness is a function of consumer behavior, not schema syntax. Two consumers reading the identical diff can have opposite outcomes. A Go client with a struct tag for unknown fields silently drops additions. A strict Pydantic model with throws on the same addition. The schema didn't change meaning between those two calls, the blast radius did. This is exactly why L05's consumer driven contracts exist: they let you stop guessing about consumer behavior and instead assert it directly, per real consumer. But you don't need CDC to build a first pass taxonomy, you need it to know that a manual taxonomy will always have an irreducible "depends" bucket, and that's the honest state of the world, not a tooling gap you can spec your way out of.

The workflow.

Here's the taxonomy, built as a decision table. This is the artifact you'll actually use, pin it somewhere your team can see it.

Two columns matter more than the "default": the "Depends" rows and the semantic rows, because those are where a taxonomy stops being a spreadsheet and starts requiring judgment, or requires you to go find out what consumers actually do (L05 territory).

Step by step process for classifying a real diff:
Separate the diff into shape / behavior / semantic buckets. A single PR often mixes all three, e.g., "add refund status field (shape) + change the meaning of to now exclude disputed refunds (semantic)."
For each shape change, look it up in the table above. Most land in Safe or Breaking immediately.
For every row that lands in "Depends," go find the actual consumers. Not hypothetically, grep their code, check their deserialization mode, or ask them. This is the manual labor the taxonomy can't remove; it can only tell you where the labor is required.
For every semantic change, assume Breaking until proven otherwise, and document it separately from the shape diff, because no tool will catch it and the changelog is the only artifact that will.
Run the same diff through an automated schema diff tool and record where it agrees/disagrees with your manual call. Disagreement in the "tool says safe, I say breaking" direction is your semantic blind spot. Disagreement in the "tool says breaking, I say safe" direction usually means the tool is conservative by design (e.g., flags any enum addition as breaking regardless of consumer exhaustiveness), useful to know, but not a reason to override it silently.

Classifying one diff: shape/behavior land in the taxonomy table, semantic changes are assumed breaking until proven otherwise.

Produce the artifact.

The artifact is two parts: a classification worksheet run against 8 10 real historical PRs to a shared API/schema, and the same diffs run through a schema diff tool for comparison.

Part A, the worksheet. One row per PR. Use your actual git history, pick a schema/API that has real consumers (internal service boundary, public API, whatever you have). If you don't have 8 10 PRs with obvious contract changes, look at PRs that touched openapi.yaml, schema.graphql, or a serializer/DTO file.

For each row, the "specific consumer behavior affected" column is the whole point, it's what turns this from an abstract taxonomy exercise into evidence you can bring to a design review. "This is breaking" is an opinion. "This is breaking because 's reconciliation job dereferences order.legacy id at " is a fact someone can verify or refute in thirty seconds.

Part B, run it through automation. Pick a schema diff tool matching your artifact type and run it against the same diffs:
REST/OpenAPI: oasdiff or
protobuf/gRPC:
GraphQL SDL:
JSON Schema: or a custom Ajv based comparator

Example, config, since it's the cleanest illustration of automated enforcement:

Example, oasdiff for an OpenAPI diff, run in breaking only mode:

Now fill a third table, the reconciliation:

The rows where the tool says "not flagged" and you say "breaking" are the artifact's real payoff. They map exactly onto the semantic change rows in the taxonomy table, proving, with your own data, that "the CI check passed" and "nothing broke" are different claims. Keep this reconciliation table; it's the single best piece of evidence for justifying investment in consumer driven contracts (L05) later, because it shows precisely what schema diffing can't reach.

Pitfalls.

Treating "the schema diff tool passed" as proof of safety. It proves shape safety. It says nothing about the rounding change, the removed idempotency guarantee, or the pagination default. Teams that lean on automated gates without a semantic review step get burned by exactly this category, repeatedly, because each incident feels like a one off until you see five of them in the reconciliation table.

Classifying by syntax instead of by real consumer behavior. "Adding a field is always safe" is a rule of thumb, not a law. It's false for any consumer using closed/strict schema validation ( in JSON Schema, in Pydantic, protobuf's stricter reflection based deserializers in some languages). Always check what your actual consumers do before defaulting to "safe."

Ignoring enum growth as a breaking change category. This is the most underrated entry in the table. Adding a value to an enum feels additive and harmless, and it is harmless, until you hit a consumer with an exhaustive switch statement, a database CHECK constraint mirroring the enum, or a UI dropdown that silently omits the new value from a filter, causing data to become invisible rather than erroring. Always ask: does any consumer branch exhaustively on this enum?

Confusing "required" at the schema level with "always present" at the data level. A field can be schema required and still functionally absent for the class of records that existed before the migration that added it. Old rows in the database may not have a value, even if new writes are enforced going forward, this is a versioning/backfill problem, not a pure schema problem, and the taxonomy above assumes a clean cutover, which is rarely how migrations actually happen (see L11's expand contract pattern for the real sequencing).

Trusting the tool's default severity without reading its assumptions. Every schema diff tool ships opinionated defaults, some treat all enum additions as breaking, some don't; some treat response field additions as breaking if is set anywhere in the spec, some ignore it. Read the tool's breaking change rule list once, in full, before trusting its verdict as ground truth. Silent disagreement between your manual taxonomy and the tool's defaults is a sign the config needs tuning, not that one of you is simply wrong.

Building the taxonomy once and never revisiting it. New change types show up as your API grows (webhooks, streaming responses, GraphQL directives, gRPC streaming semantics). The table above is a starting taxonomy for request/response REST and RPC shapes, extend it explicitly when you hit a new category rather than force fitting it into an existing row.

Terms used.
Breaking change, a change that causes at least one real, currently deployed consumer to fail, error, or silently produce a wrong result, without that consumer changing its own code.
Non breaking (safe) change, a change that no currently deployed consumer's behavior is affected by, verified rather than assumed.
Shape change, a structural difference in the data contract: fields added/removed/renamed, types changed, required ness flipped, nesting altered.
Behavior change, a difference in what an operation does at runtime that isn't captured purely in data shape: status codes, side effects, idempotency, rate limits, ordering.
Semantic change, the shape and declared type are unchanged, but the meaning of the value changes (units, precision, rounding rule, inclusion criteria for a status).
Widening / narrowing (type change), widening enlarges the set of valid values a field can take (int becomes number); narrowing shrinks it (string becomes enum). Widening is usually safer than narrowing, but "usually" is doing real work in that sentence, see the type widening row above.
Exhaustive matching, consumer code (a switch/match with no default arm, or equivalent) that assumes it has enumerated every possible value of a field; the classic failure mode for enum growth breaking changes.
Schema diff tool, automated tooling (, oasdiff, ) that statically compares two versions of a schema artifact and flags differences classified as breaking by configurable rules.
Depends on the consumer, the classification bucket for changes whose breaking ness is determined by how a specific consumer parses/validates/branches on the data, not by the schema diff alone.

Going deeper.

This lesson gave you a taxonomy you can run by hand and a first pass at automating the shape level portion of it. Two directions from here:
L03 (Compatibility Has Two Directions) takes the "Safe" and "Breaking" verdicts from this lesson and asks the next question: given this classification, in what order can the provider and its consumers actually deploy relative to each other? A breaking change to the request isn't automatically a "never ship it", it might just mean "ship the provider only after every consumer has migrated," which is a backward/forward compatibility question, not a taxonomy question.
L05 (Consumer Driven Contracts) is the direct answer to this lesson's biggest limitation: the "Depends" bucket. Instead of manually grepping consumer code or guessing at deserialization strictness, CDC has each consumer record its actual expectations as executable assertions, so "depends on the consumer" becomes "here's exactly what each consumer asserts, checked automatically" rather than an educated guess.
The semantic change blind spot doesn't fully close until you pair this lesson with rigorous./writing good tests/ index.md writing good tests discipline on the producer side (unit/property tests that pin down units, rounding, and ordering guarantees as explicit, documented behavior) and./api design/ index.md api design conventions that make semantic meaning explicit in the schema itself where possible (e.g., naming a field total cents instead of total, so the unit is part of the contract, not tribal knowledge).
For the automation half specifically, see./cicd pipelines/ index.md cicd pipelines for how a schema diff tool becomes a hard CI gate (L09 covers this in more depth for the async/event case) rather than a report someone reads after the fact.

Sibling lessons in this guide:
Previous: L01, The Contract You Never Signed
Next: L03, Compatibility Has Two Directions, And an Order to Deploy In
L04, Schemas Are the Artifact, Not the Contract
L05, Consumer Driven Contracts, Let the Consumer Write the Spec
L09, Contracts Beyond Request/Response


Part 7. Compatibility Two Directions Deploy Order.

L03, Compatibility Has Two Directions, And an Order to Deploy In.

Intuition.

L02 gave you a taxonomy for sorting a single diff into "safe" or "breaking." That's necessary but not sufficient. The moment you have two independently deployed services, you have two independently moving deploy pipelines, and at almost every point in time there is some version of the provider running next to some version of a consumer that isn't the version it was tested against. "Is this change breaking?" is really shorthand for a sharper question: breaking for which combination of versions, running in which order?

Compatibility isn't one property, it's two, and they point in opposite directions:
Backward compatible: the new provider still keeps old consumers happy. This is what lets you ship the provider first and leave consumers alone.
Forward compatible: the old provider still keeps a new consumer happy. This is what lets you ship a consumer first, ahead of the provider catching up.

Most real schema changes, a rename, a type change, a field split, aren't cleanly one or the other in a single deploy. So you don't do them in one deploy. You break the change into a sequence of deploys, each of which is a pure backward compatible or forward compatible step on its own, and the sequence as a whole gets you from old shape to new shape without ever landing on an unsafe version combination. That sequencing pattern has a name: expand contract.

What's actually happening.

Precise definitions, from both sides.

Take a provider P and a consumer C. In a rolling deploy, at any instant you might have P old talking to C new, or P new talking to C old, every combination that can coexist during the rollout window will happen, even if only for seconds.

Backward compatibility (stated from the provider's obligation):
A new provider version P new is backward compatible with respect to a given consumer if C old, unmodified, unaware anything changed, continues to get correct behavior when calling P new.

Mirror it from the consumer's side, because the same property has a consumer facing failure mode: a consumer instance that hasn't rolled forward yet (C old still running during its own rolling deploy) must keep working against whatever provider version is live. Backward compatibility is what makes it safe for the provider to deploy without waiting for consumers.

Forward compatibility (stated from the consumer's obligation):
A new consumer version C new is forward compatible with respect to a given provider if it continues to get correct behavior when calling P old, the provider version that hasn't shipped the change yet.

Mirrored from the provider's side: P old, never having been told a new consumer shape exists, must not choke when it receives a call from C new. Forward compatibility is what makes it safe for a consumer to deploy without waiting for the provider.

Put the two side by side:

That last row matters more than it looks. For a response field, the provider produces the data and the consumer reads it, additive changes (new optional field) are backward compatible almost for free, because a reasonable consumer ignores fields it doesn't recognize. For a request field, the roles of writer and reader flip: the consumer produces the data and the provider reads it. So making a request field newly required is a change the provider makes to what it accepts, but it breaks old consumers who never learned to send it, that's a backward compatibility violation on the request side, using the exact same reasoning, just with the writer/reader roles swapped. If you only ever reason about "provider vs. consumer" and forget "who's writing, who's reading," you'll misclassify request shape changes.

Why a single deploy usually can't do both.

A rename is the clean illustration: customer name becomes customer first name + customer last name.
Deploy the provider with the field renamed, nothing else changed: C old reads customer name, gets null or a KeyError. Not backward compatible.
Deploy a new consumer that reads the new field names first, provider hasn't caught up: C new reads customer first name from P old's response, gets nothing. Not forward compatible either.

There is no ordering of "just ship it" that avoids breaking someone. The fix isn't a smarter single deploy, it's refusing to make the atomic move at all, and instead moving through an intermediate state where both shapes are simultaneously valid.

The workflow.

Expand becomes Migrate consumers becomes Contract.
Expand. The provider adds the new shape alongside the old one. Nothing is removed. This step, by construction, is purely additive, which by L02's taxonomy is the textbook backward compatible change. The provider can deploy it unilaterally; no consumer has to move, act, or even know yet.
Migrate. Each consumer, independently, on its own schedule, switches its reads (or writes) from the old shape to the new one. Because the provider has already been serving both shapes since step 1, there's no ordering constraint between consumers, Consumer A can migrate this week and Consumer C next quarter, and no combination of migrated/unmigrated consumers is unsafe, because the old shape is still being served throughout.
Contract. Once every consumer has been verified as migrated, not assumed, verified, the provider removes the old shape. This step is the one that's actually breaking, by definition (L02: field removal). It's only safe because, at the point it ships, there is no longer any real consumer depending on what's being removed. Recall L01: the contract is defined by what a real consumer depends on, the contract step is exactly "delete what's no longer part of anyone's contract."

The critical rule that makes step 1 actually deliver on its promise: the expand step must be fully rolled out across every provider instance before any consumer begins migrating. During the provider's own rolling deploy, old and new provider pods sit behind the same load balancer. If a consumer starts reading the new fields the moment it sees them from one instance, the next request that happens to land on a not yet updated pod gets nulls. Expand isn't "safe to build on" until it's fully live, not just started.

Produce the artifact.

Schema change: Orders service response field is being split into and, to support proper sort by last name in downstream reporting.

Consumers.

Step 1, Expand (provider only).

OpenAPI diff, purely additive:

Provider populates all three fields on every response during this phase:
Compatibility direction required: backward., and, all still on old code, all still reading only customer name, see no change in behavior.
Deploy order: provider deploys alone. No consumer deploy required or expected. Rollout must reach 100% of provider instances (verified via deploy dashboard / canary completion, not assumed) before step 2 begins.
HTTP signal: add a Deprecation header (RFC 8594) on responses, or a changelog/Slack note, giving consumers a heads up and a target contract date, this is the seed of the deprecation timeline that L10 formalizes org wide.

Step 2, Migrate consumers (each consumer, independently).
Compatibility direction required: none new is introduced, this step is safe precisely because step 1 already made the provider backward compatible with both old and new consumer expectations. A migrated consumer isn't relying on anything the provider doesn't already serve, so there's no forward compatibility gap to worry about here, and no dependency between consumers.
Deploy order: consumers deploy in any order, any pace, fully decoupled from each other and from the provider.
Verification gate before moving to step 3: each consumer's contract test pact (L05/L06) must show it no longer asserts on customer name. Confirm via the broker's matrix (L08) or, lacking that, via provider side field access logging/telemetry on customer name, not tribal memory.

Step 3, Contract (provider only, gated).
Compatibility direction required: backward compatibility is intentionally broken relative to customer name readers, that's fine, because the gate condition for entering this step is "there are no remaining real readers of customer name left to break." The step is a controlled, verified breaking change, not an accidental one.
Deploy order: provider deploys alone, but only after all three consumers have confirmed migration. If even one consumer (including an undocumented internal one, a nightly reconciliation job, an analytics export, anything reading the API that never got a pact written for it) still reads customer name, this step must not ship. This is L01's lesson resurfacing at deploy gate time: an unverified assumption that "everyone's off the old field" is exactly the kind of implicit contract that bites.
Rollback constraint worth stating explicitly: once any consumer has migrated (step 2), the provider can no longer safely roll back past step 1, a rollback that removes the new fields would break the already migrated consumers, inverting the whole point of the exercise. Practically: don't let "roll back the provider" become the default incident response once step 2 has started; the safe rollback target is the expand state, not pre expand.

The sequence, end to end.

Pitfalls.

Terms used.
Backward compatibility, a new provider version continues to satisfy consumers still running old code; lets the provider deploy without waiting for consumers.
Forward compatibility, a new consumer version continues to work against a provider still running an old version; lets a consumer deploy without waiting for the provider.
Writer / reader roles, whoever produces a piece of data (provider for responses, consumer for requests) is the writer; compatibility rules for a field depend on which side is writing it, not just which side is "the provider."
Expand contract pattern, a three phase migration sequence (expand: add new shape alongside old; migrate: consumers switch over independently; contract: remove old shape) that turns one unsafe atomic change into a sequence of individually safe deploys.
Deprecation window, the period between marking a field/endpoint deprecated (expand) and actually removing it (contract), during which consumers are expected to migrate; formalized org wide as an SLA in L10.
Version skew, the fact that, during any rolling deploy, multiple versions of a service (or of provider and consumer) are live simultaneously; the reason compatibility has to be reasoned about pairwise, not "old vs. new" as a single global state.
Rolling deploy, a deploy strategy that replaces instances gradually rather than all at once, which is precisely what creates the mixed version windows that backward/forward compatibility rules exist to protect.
Dual write / dual read, the expand phase technique of a provider populating (writing) both old and new field shapes at once, so consumers can read either one during migration.

Going deeper.
L02, Breaking vs. Non Breaking Taxonomy  supplies the per field classification (safe/breaking) that this lesson sequences into deploy steps, read it first if a specific change's classification is unclear.
L04, Schemas Are the Artifact, Not the Contract  covers how the markers and versioning scheme used in the expand step get tracked formally.
L08, The Broker and Can I Deploy  is the tooling that answers "has everyone actually migrated?" instead of trusting memory, the exact gate the contract step needs.
L09, Contracts Beyond Request/Response  redoes this same expand contract logic for event/message schemas, where "consumer" can mean an unknown number of subscribers and the registry's BACKWARD/FORWARD terminology inverts the framing used here.
L10, Architecting Contract Testing Across an Organization  turns the ad hoc "someone remembers to do the contract step" into a mandatory deprecation SLA with an owner and a deadline./release management/ index.md, canary and blue green deploy strategies are the mechanics underneath "the provider's rollout must be 100% complete before consumers migrate."./distributed systems/ index.md, version skew as a general distributed systems concern (Kubernetes' own API deprecation policy, which guarantees N 2 version support, is a well documented real world instance of exactly this pattern)./api design/ index.md, the Deprecation and Sunset HTTP headers (RFC 8594) used to formally signal the deprecation window to consumers.


Part 8. Schemas Are The Artifact Not The Contract.

L04, Schemas Are the Artifact, Not the Contract.

Intuition.

You inherit a service. Someone hands you openapi.yaml, 900 lines, fully typed, examples for every field. You breathe a sigh of relief, "at least the contract is documented." Then in week two you learn: calling twice with the same idempotency key sometimes creates two orders (it's not actually idempotent, despite the header). Calling returns before the downstream inventory release event has actually fired, so a client that immediately re queries inventory sees stale data. is usually sorted by creation time but under high load falls back to an unordered index scan. None of this is in the schema. All of it is contract.

The schema told you the shape of the door. It did not tell you what's on the other side of it, how long it takes to open, or whether you can slam it twice without breaking something.

This lesson draws the line precisely: a schema is a necessary, high leverage artifact for describing shape, and shape is exactly the part that's cheap to validate mechanically, diff automatically, and version formally. But "contract" (as L01 defined it, what a real consumer actually depends on) is bigger than shape. It includes side effects, ordering, idempotency, rate limits, and error semantics, none of which a type system captures. Treating the schema as if it were the whole contract is how teams end up "fully typed" and still get paged.

What's actually happening.

A schema is a formal, machine checkable description of the shape of an interface: field names, types, nullability/optionality, enum values, required vs optional, request/response structure, status codes as a set. Four dominant formats, each tied to a wire protocol:

What all four have in common: they answer "what does a valid message look like," and a machine can check "does this concrete request/response conform." That's their power, you get automated verification for free: schema validators, codegen, linters, diff tools. That's also their exact boundary. A JSON Schema validator will happily pass a DELETE response that returns while quietly leaving the resource half deleted, because "half deleted" isn't a shape, it's a behavior.

Why schema as contract artifact matters (the shared source of truth):

Once a schema is the agreed, versioned artifact between provider and consumer teams, three things become possible that aren't possible with tribal knowledge or hand read source code:
Codegen, client SDKs and server stubs generated from the same file, eliminating an entire class of "I read the field name wrong" bugs.
Mechanical diffing, you can diff two versions of a schema and get a structured list of what changed (see L02's taxonomy). This is the machine checkable precursor to automated breaking change detection (L07 territory, foreshadowed here).
A single reviewable PR, a schema change is a code review artifact. A team can require sign off on openapi.yaml changes the same way they require sign off on a migration. Behavior changes rarely get this treatment because they're not concentrated in one file.

Why schema versioning is deliberate, not incidental:

A schema isn't just written once, it evolves, and the version scheme communicates how much trust a consumer can place in "nothing broke." Three common approaches:
File/path versioning, coarse grained, whole API major version. Simple, but forces consumers to migrate an entire surface at once even if only one field changed.
Semver on the schema document itself ( in OpenAPI), MAJOR.MINOR.PATCH where MAJOR = breaking, MINOR = additive/non breaking, PATCH = doc/description fixes only. This is the version of the artifact, and it should be driven mechanically by a diff tool, not by a human's guess (this is the seed for L07's CI gate).
Per field/per message versioning (protobuf field numbers, GraphQL deprecation directives), the schema format itself has compatibility rules baked in (e.g., protobuf field numbers are never reused; GraphQL fields are additive by default and removal requires an explicit lifecycle). This pushes compatibility discipline into the format itself rather than relying on a human maintained version number.

The version number is a promise. "This is 2.4.0, up from 2.3.0" should mean, mechanically and provably, "nothing that validated against 2.3.0 stops validating against 2.4.0." That promise is exactly backward compatibility (L03) restated as a versioning policy.

What a schema can never capture, the behavioral gap:

This is the crux of the lesson. Walk through each category concretely:
Side effects. returns. The schema says nothing about whether this also: reverses a payment capture, releases inventory, sends a cancellation email, fires a order.cancelled event to a queue, or does none of these until an async worker picks it up. A consumer polling for "is the refund done" has no schema derived way to know when it's safe to check.
Ordering guarantees., is the array sorted newest first, oldest first, or by no guaranteed order at all? JSON Schema can constrain that it's an array of transaction objects. It cannot say "sorted by created at descending, stable across pagination." If the provider changes the underlying index and the order silently shifts, every schema validator on earth still passes.
Idempotency. A PUT is idempotent by HTTP convention, but conventions aren't enforcement. Does calling twice with the same body produce the same final state with no duplicate side effects (e.g., no double charging on retry)? Nothing in the OpenAPI spec verifies this, it has to be a documented, and separately tested, promise.
Rate limits. might be in the schema's set of possible status codes. The actual limit, 100 req/min per API key, sliding window vs. fixed window, whether burst is allowed, is not expressible in OpenAPI's type system (you can bolt on an vendor extension, but it's not enforced or validated by any standard tool):
Error semantics. The schema might declare, and as possible responses with a shared ErrorResponse shape. It does not say: is returned for "resource never existed" and also for "resource existed but you're not authorized to see it" (a common security by obscurity pattern)? Is a ever retriable, or does retrying a on this endpoint risk a duplicate side effect? Those are the questions that actually change how a client is written, and they live entirely outside the schema.

The pattern across every example: schemas describe structure of data at rest (the shape of a request or a response, frozen at one instant). Contracts describe behavior over time (what happens when you call it, what happens when you call it again, what order things happen in, what you can rely on under load). A type system, by construction, cannot express "and don't do this twice."

The workflow.
Pick the endpoint that actually has consumers. Not a toy, one with at least one real caller you can name (internal service or external partner). This grounds the whole exercise in L01's definition of contract: what a real consumer depends on.
Write the schema for its current, real behavior, not the aspirational future version. If the endpoint accepts a field the docs don't mention but a client relies on, put it in the schema. The schema must describe reality, not intent.
Assign it a version and pick a version scheme. State explicitly which scheme (semver on the doc, path versioning, or field level) and what MAJOR/MINOR/PATCH (or equivalent) will mean for future changes to this specific artifact.
Now write down everything you just described that the schema can't express. Walk the five categories, side effects, ordering, idempotency, rate limits, error semantics, against your actual endpoint. Don't invent hypotheticals; interrogate the real implementation (read the handler code, check what it actually does on a retry, check whether the queue write happens before or after the response is sent).
For each behavioral rule you find, note how someone would actually verify it (a note for later lessons: this is precisely the seam where a contract test picks up where schema validation stops, L06 formalizes "provider verification" against exactly this kind of list).
Bump the schema version deliberately the next time you touch the endpoint, and cross check: did the change require an update to the behavioral appendix too? A field addition might be schema only; changing what happens on retry is appendix only; changing a status code's meaning is both.

Produce the artifact.

Below is a versioned OpenAPI fragment for one real shaped endpoint, on an order management service, followed by the behavioral contract appendix that names what the schema doesn't say.

Pitfalls.
"Fully typed" mistaken for "fully specified." A team with 100% OpenAPI coverage and strict linting can still ship a change that breaks every consumer, because the break was behavioral (an endpoint that used to be synchronous became eventually consistent) and no type changed at all.
Treating the schema's description fields as the behavioral contract. Free text descriptions in OpenAPI/JSON Schema are not machine checked, get stale immediately, and nobody re reads them on every PR. They're documentation, not contract. The appendix pattern above works specifically because it's a separate artifact that has to be deliberately updated, putting the same content in a YAML comment inside the schema just recreates the staleness problem with extra steps.
Confusing "the schema hasn't changed" with "nothing changed." A provider can rewrite an endpoint's entire internal implementation, swap from synchronous to async processing, change a database index that silently changes list ordering, start rate limiting where it didn't before, without touching a single line of the schema, and ship it as a non event. The schema being stable is not evidence the contract is stable.
Versioning the whole API instead of the artifact's actual granularity. Path based versioning  is coarse: a one field addition to one endpoint forces no version bump (good, it's additive) but a breaking change to one endpoint out of fifty forces every consumer of the untouched forty nine to think about migration too, because the version label is API wide. Prefer semver on the document (or field level versioning in protobuf/GraphQL) when consumers only use a subset of the surface.
Skipping the appendix because "we'll just write good tests." Tests verify behavior exists at write time. The appendix exists so a new engineer, six months later, adding a new consumer, can learn the idempotency/ordering/error rules without reading the handler source or waiting to get paged. Tests and appendix are complementary, not substitutes, L06 will show the appendix's rules as the literal source for what provider verification tests should assert.
Auto generating the schema from code and calling it done. Codegen from code (e.g., deriving OpenAPI from FastAPI/NestJS decorators) is great for keeping shape in sync, but it mechanically cannot generate the appendix, no decorator says "and this is not actually idempotent." The appendix is always a human authored, deliberately reviewed artifact.
Bumping PATCH for a behavior change because "the shape didn't change." If a rate limit tightens from 1000/min to 100/min, no field in the schema changed, but a consumer that worked yesterday now gets 429s it's never seen. This is a contract break invisible to schema diffing. It belongs in the appendix, and arguably should trigger the same MAJOR equivalent communication (changelog, deprecation notice) as a real breaking schema change, even though no automated diff tool will ever catch it.

Terms used.
Schema, a formal, machine checkable description of message shape: field names, types, required/optional, enums, status codes. Says nothing about behavior.
OpenAPI / Swagger, the dominant schema format for REST/HTTP+JSON APIs; describes paths, operations, request/response bodies.
JSON Schema, a general purpose vocabulary for validating the structure of any JSON document; often embedded inside OpenAPI.
Protocol Buffers (protobuf), a binary serialization format with its own schema language, used heavily with gRPC; field numbers (not just names) are part of the compatibility contract.
GraphQL SDL (Schema Definition Language), the type language for a GraphQL API's queries, mutations, subscriptions, and types.
Schema versioning, a deliberate policy for how a schema's version number (or path segment) communicates the compatibility guarantee of a given change; commonly semver on the document, path versioning, or field level versioning.
Behavioral contract, the set of rules a schema cannot express: side effects, ordering guarantees, idempotency, rate limits, and error semantics. What L01 calls "the contract" minus the part a schema captures.
Idempotency key, a client supplied token intended to let a provider deduplicate retried requests; its presence in a schema does not guarantee the provider actually enforces deduplication (see artifact section 2).
Codegen, generating client SDKs or server stubs directly from a schema file, eliminating hand transcription of field names and types.

Going deeper./api design/ index.md, the broader discipline of designing the shape this lesson's schema captures; read for REST resource modeling and request/response design choices that precede contract concerns./api design beyond rest/ index.md, schema formats and shape concerns for GraphQL, gRPC, and event driven APIs, extending this lesson's four format table./distributed systems/ index.md, for the underlying reasons behind ordering guarantees, eventual consistency, and idempotency being hard in the first place (why section 1 3 of the appendix exist at all)./domain driven design/ index.md, bounded contexts and the language of a domain often shape which behavioral rules (side effects, invariants) belong in a service's public contract versus its private implementation./microservices/ index.md, why independently deployed services accumulate exactly this shape/behavior split at every boundary, motivating the whole contract testing guide.
Sibling lessons./L03 compatibility two directions deploy order.md for how the version bump policy here constrains deploy order./L05 consumer driven contracts.md and./L06 provider verification.md for how the appendix's rules become executable, verified in CI assertions instead of a markdown file someone forgets to update./L07 contract tests in the test topology.md for where automated schema diffing (mentioned in the versioning section above) actually gets wired into a CI gate.


Part 9. Consumer Driven Contracts.

L05, Consumer Driven Contracts, Let the Consumer Write the Spec.

Intuition.

In L04 you saw that a schema is an artifact, not the contract itself, it's someone's attempt to write down an agreement that already exists between two independently deployed services. Traditionally that "someone" is the provider team: they publish an OpenAPI spec, consumers read it, and everyone hopes the spec stays true. But specs drift. A provider ships a field rename that technically isn't in the spec's required fields list, nobody re reads the spec, and three consumers break in production because they were all silently depending on that field's exact name.

Consumer driven contracts (CDC) flips the authorship. Instead of the provider declaring "here is what I offer, trust me," each consumer writes a test against a mock of the provider that encodes exactly the requests it sends and exactly the parts of the response it actually reads. Running that test produces a contract file, a precise, machine readable record of real usage. That file is not aspirational documentation; it's evidence, generated by executing real consumer code. You'll hand that file to the provider team in L06, who replay it against their real implementation. If the provider ever breaks something a consumer depends on, the replay fails, before either side deploys, not after a customer files a ticket.

The mental shift: stop asking "what does the provider promise?" and start asking "what does this consumer's code actually require to function?" Those are frequently different sets. The provider's OpenAPI spec might declare twelve fields on a Payment object; a given consumer might use two. CDC captures the two, not the twelve, and that precision is the whole point, not a limitation.

What's actually happening.

An implicit contract exists the moment two services are deployed independently and one calls the other. It exists whether or not anyone wrote it down, and its true content is defined by consumer behavior, not provider intent. If your calls on and reads response.body.status and response.body.amountCents, then those two fields, with those types, at that path, under a 2xx status are the contract, regardless of what the provider's README says it "supports." Every other field in the response is irrelevant to this contract, even if the provider considers it core to the resource.

CDC makes this implicit thing explicit and executable in three steps:
The consumer team writes a test against their own code, but the test doesn't hit the real provider, it hits a mock provider spun up by a contract testing library (Pact is the dominant one; also Spring Cloud Contract on the JVM side). The consumer's test code sets up an interaction: "when I send this request, the mock should return this response."
Running the test does two things simultaneously. It verifies the consumer's own HTTP client / parsing code works against a realistic response (a normal integration test does this too). And, the CDC specific part, it records the interaction to a contract file (a "pact file," JSON) as a byproduct of the test passing.
The contract file becomes an artifact that travels to the provider. In L06 you'll see the provider replay every recorded interaction against its real, running code. Until that replay happens and passes, the contract is just a hypothesis the consumer's mock agreed to, the mock will happily return whatever you told it to, correct or not. The mock is not proof the provider actually behaves this way; it's proof the consumer code behaves correctly if the provider behaves this way. Provider verification (L06) closes that gap.

This is the load bearing distinction people miss: a passing Pact consumer test tells you nothing about the real provider. It tells you the consumer's parsing/handling logic is correct against a stated expectation, and it produces the artifact that lets someone else check whether that expectation is true. Skipping provider verification and treating the consumer test alone as "contract tested" is a common and dangerous shortcut, see Pitfalls.

A passing consumer test proves the consumer's parsing logic, not the real provider, that proof waits for L06.

Why invert authorship at all?.

Three concrete failure modes that provider authored specs don't catch, but CDC does:

None of these require a human to notice a diff. They require the provider's real code to be run against the consumer's actual expectations.

The N consumers reality.

A provider rarely has one consumer. might be called by, and a, each reading a different subset of fields, each producing its own pact file (, ). This is a feature, not a fragmentation problem: it means the provider's true combined obligation is the union of only the fields real consumers actually use, which is almost always smaller than what its OpenAPI spec advertises. It also means a change that's safe for two consumers can still break the third, provider verification (L06) has to replay every published pact, not just one, and the broker (L08) is what tracks "every consumer this provider is accountable to" at scale so nobody has to remember the list by hand.

When CDC is (and isn't) the right tool.

CDC assumes you can identify and reach the consumer team to get a contract written, it works because both sides are inside a feedback loop you can wire into CI. That assumption holds for internal microservices, which is the common case. It breaks down for a public API with unknown, unbounded external consumers (you can't ask a third party integrator to write a Pact test against your mock), where you fall back to provider authored schema as contract (L04) plus strict semver and deprecation policy (L10) instead. A useful rule of thumb: if you can list every consumer by name and get a PR merged in their repo, CDC fits; if you can't, it doesn't, and you need the provider spec first approach with looser guarantees.

The workflow.

Concretely, here's what a consumer side CDC session looks like, using Pact (JS) as the reference tool, the same shape applies to Pact JVM/.NET/Python or Spring Cloud Contract's consumer side.
Identify one real call your consumer code makes. Not a hypothetical one, grep your own codebase for the actual HTTP client call. In this lesson: calls 's to check whether an order's payment cleared before releasing shipment.
Write a Pact consumer test in the consumer's test suite. This test:
Starts an in process mock provider on a random port.
Declares the interaction: given a provider state ("a payment with ID pay 123 exists and is paid"), on receiving, respond with a specific status and body.
Points the real consumer client code (the actual class that calls payments service in production) at the mock's URL instead of the real service.
Asserts the consumer code parses the mock's response correctly.
Run the test. Pact's mock server intercepts the request, matches it against the declared interaction, returns the canned response, and, if the interaction was matched and the test passed, writes a pact JSON file to disk (e.g., ).
Publish the pact file to the broker (L08 covers the broker in depth; for now: it's a versioned store the provider CI job pulls from).
Provider team's CI picks it up and runs verification (L06). You, as the consumer author, are done, but the loop only closes once that verification passes.

The critical discipline in step 1 and step 2: write the contract from what the code does, not from what you imagine the API supports. A common anti pattern is writing an aspirational contract, "I'd like the provider to also return a refundedAt field", and recording that as if it were current usage. That's not a consumer driven contract, that's a feature request wearing a contract's clothes. If you want new provider behavior, ask for it (or if your org practices "consumer driven" more loosely, propose the pact as a desired future state and let the provider team explicitly accept it before you rely on it), don't smuggle it in as an "existing" contract.

Produce the artifact.

Below is a real, runnable Pact JS consumer test for the call described above, plus the pact file it generates.

Consumer code under test:

Pact consumer test:

Running executes both interactions against the in process mock and writes the generated contract to:

Two details worth internalizing:
matchingRules is the difference between "exact literal" and "shape." doesn't mean "the provider must always return exactly 4999", it means "must return a number." doesn't pin the literal string paid, it means "must match this pattern." Without matching rules, every pact would be brittle to any value change, which defeats the purpose. This is what lets a contract test the shape and constraints the consumer relies on, not incidental example data.
providerState is a label, not a mechanism. It says "given the world is in this state," and it's meaningless until the provider team wires up code that can actually put their system into that state before replaying the interaction (L06). At consumer authoring time, you're just naming the precondition you need.

Pitfalls.
Treating a green consumer test as "the API works." It proves your consumer's client code parses a response shaped the way you declared, nothing about whether the real provider produces that shape. Skipping provider verification (L06) and calling this "contract tested" is the single most common CDC failure; you've built an elaborate mock and validated nothing about reality.
Over specifying the contract with fields the consumer doesn't read. If you copy paste the provider's full example response into your willRespondWith body instead of asserting only what your code touches, you've recreated the provider authored spec problem inside a CDC tool, now the provider can't safely add or reshape unrelated fields without "breaking" a contract that never should have cared about them. Assert only what you consume.
Using literal values instead of matchers for everything. with no like wrapper pins the literal integer 4999 forever, so the provider's response for a different payment ID with a different amount looks like a break in verification tooling that doesn't understand provider states properly, and worse, trains the team to see contract tests as annoyingly brittle and start ignoring failures.
Writing contracts for behavior you wish existed, not behavior your code exercises. If the consumer test asserts a refundedAt field your client code never reads and the provider doesn't currently return, you're not recording an implicit contract, you're forging one. Either the provider doesn't know it's now "obligated" to this until it fails verification confusingly, or worse, someone loosens the test to make it pass and the contract file becomes fiction.
Skipping the "does not exist" / error path interaction. Teams often record only the happy path. If your consumer code branches on 404 vs. 500 vs. validation error shapes, each of those is a distinct implicit contract the provider can silently break (e.g., changing a 404 body from to ). Record every response shape your code actually branches on.
Forgetting this only covers synchronous request/response. CDC as shown here assumes a consumer that calls a provider and gets a response back in the same call. Event/message contracts need a different mechanism entirely, there's no request to intercept, covered in L09.
Not versioning/publishing the pact file at all, treating it as a local test artifact that lives only in the consumer's repo. An unpublished contract can't be verified by the provider's CI and can't be tracked by the broker (L08), so it provides zero cross team safety, it's just a fancy integration test with delusions of grandeur.

Terms used.
Implicit contract, the agreement between an independently deployed consumer and provider that exists by virtue of real usage, whether or not it's written down anywhere; defined by what the consumer actually depends on.
Consumer driven contract (CDC), a contract whose content is authored by recording a consumer's actual, real usage against a mock provider, rather than hand written by the provider team.
Mock provider, an in process fake server (spun up by the Pact library, or equivalent) that a consumer test talks to instead of the real provider, configured to return exactly the interactions the consumer declares.
Interaction, one request/response pair recorded in a pact: a given provider state, a specific request, and the expected response shape.
Provider state, a named precondition (e.g., "a payment with ID pay 123 exists and is paid") that the interaction assumes; meaningful only once the provider wires up code to actually establish that state during verification (L06).
Matching rule, metadata in the pact file (like, regex, eachLike, etc.) that turns a literal example value into a type or pattern assertion, so the contract checks shape/constraints instead of pinning exact incidental data.
Pact file, the generated JSON artifact recording every interaction from a passing consumer test; the thing that travels from consumer CI to the broker to provider CI.
Consumer test vs. provider verification, the consumer test proves the consumer's code is correct given the mock's behavior; provider verification (L06) proves the mock's behavior matches reality. Both are required; neither alone is "contract testing."

Going deeper.
This lesson only covers the consumer half. The pact file you just generated is inert until./contract testing/L06 provider verification.md replays it against a real running provider, read that next, it's the other half of this same loop.
The providerState strings you write here are a promise to the provider team about what precondition setup they'll need to build; see how that's actually wired in L06's provider state handlers.
For how many consumer versions and provider versions get tracked, matched, and gated on deploy, see./contract testing/L08 the broker and can i deploy.md, the broker is what makes the pact file you produced today useful across an entire org instead of a file sitting in someone's directory.
If your consumer talks to the provider over a queue/topic instead of HTTP, the "mock provider intercepts a request" mechanism here doesn't apply at all, see./contract testing/L09 contracts beyond request response.md for the schema registry based equivalent.
For the taxonomy of what counts as a breaking change in the first place (so you know which fields in your willRespondWith are worth protecting with a matcher vs. which are incidental), revisit./contract testing/L02 breaking vs non breaking taxonomy.md.
Broader placement of this technique relative to integration and e2e tests, and the specific "shared staging deploy standoff" failure mode CDC exists to solve, is in./contract testing/L07 contract tests in the test topology.md and the corpus guide./integration e2e testing/ index.md.
For the general testing pyramid vocabulary this lesson assumes (unit/integration/e2e, test doubles, flaky vs. deterministic), see./testing strategy/ index.md and./writing good tests/ index.md.
Pact isn't the only implementation of this idea, Spring Cloud Contract does the same consumer driven inversion for JVM shops with a Groovy/YAML DSL instead of a JS/Ruby/Java API; the concepts in this lesson (interaction, matcher, provider state) map directly across tools.


Part 10. Provider Verification.

L06, Provider Verification, Prove the Real Server Honors It.

Intuition.

L05 got you a pact file: a recording of exactly what a consumer expects from a provider, captured from real consumer code talking to a mock. That file is a claim, not a fact. A claim sitting in a broker or a JSON file on disk has never touched the provider's actual code. It doesn't know if the provider's route handler still exists, still returns that field, still returns that status code, or still behaves that way when the database has zero rows instead of three.

Provider verification is the step that turns the claim into a fact. You take the pact, the literal request/response pairs the consumer recorded, and you replay each request against the real provider application: real router, real controller, real serialization, real middleware. Not a hand maintained fake of the provider. The actual thing that will run in production. If the real response matches what the consumer recorded, the pact is verified. If it doesn't, you have a break, and you have it in CI, on a pull request, days or weeks before either side would have discovered it in a shared staging environment or, worse, in production.

The one wrinkle that makes this non trivial: a single endpoint often needs to behave differently for different consumer expectations. when order 42 exists and has three line items is a different response than when order 42 doesn't exist. The consumer recorded both scenarios as separate interactions in the pact, each tagged with a provider state, a plain English label like "order 42 exists with 3 line items" or "order 42 does not exist." Provider verification's second job, beyond replaying requests, is setting up the provider's actual state (seed the test database, stub a downstream call, whatever it takes) so that when the request replays, the provider is actually in the condition the consumer assumed.

What's actually happening.

Mechanically, provider verification is a test, but an unusual one, because its assertions come from an external file instead of code you wrote.
Fetch the pact(s). The provider's CI pulls the relevant pact file(s), either from a broker (query "give me every pact where I'm the provider, for consumer versions currently deployed to production/staging") or, in the L5 minimal case, directly from a file path or URL the consumer's build published.
Stand up the provider in test mode. This is the real application, the real HTTP server, or in process equivalent, started with a test configuration: an in memory or ephemeral database, external calls stubbed at the network boundary, but the actual routing/controller/serialization code path.
For each interaction in the pact, resolve the provider state. Every interaction carries a providerState string (e.g. ). The verification framework looks up a state handler registered under that exact string and runs it before firing the request. The state handler's job is arranging real data or real stubs so the claim is true when the request lands.
Replay the recorded request. The framework fires the exact method, path, headers, query params, and body the consumer sent, against the real provider, over the real (test mode) HTTP stack.
Diff the real response against the recorded expectation. Not byte for byte, semantically, respecting the matching rules the consumer set (type match, regex match, "array of any length," etc., from L05). Extra fields the provider added since the pact was recorded are fine (open matching, forward compatible). Missing fields, wrong types, or wrong status codes are a mismatch.
Report and publish results. Pass/fail per interaction, rolled up per pact. If pulled from a broker, the verification result, pass, provider version, git commit, is published back to the broker, which is what later powers (L08).

Provider verification replays a consumer's recorded pact against the real, running provider, not a stub of it.

The critical inversion to hold onto: in a normal integration test, you write both the request and the assertions, you're testing your own beliefs about your own system. In provider verification, the request and the expected response are data you don't control, authored by someone else's test run, sometimes someone on another team. You're not asserting what you think should happen. You're asserting what someone else is depending on actually happening. That's why it catches things ordinary tests miss: it's an assertion your team never thought to write, because your team doesn't know every way it's being consumed.

Here's what a real mismatch looks like when step 5 fails, this is the actual signal a provider engineer sees on a red PR:

That's a diff you can act on in thirty seconds: the consumer, the interaction, the exact JSON path, the exact type mismatch. Compare that to what a shared staging break usually looks like, a Slack message that says "checkout is broken, anyone touch orders service recently?", and it's clear why this is worth the setup cost.

The workflow.

Concretely, for a provider team (say, consumed by, whose pact came out of L05):

1. Register provider state handlers. Every providerState string used across every consumer's interactions needs a matching handler. This is the part teams underestimate, it's real setup code, not a stub.

2. Wire the verifier. Using Pact's provider verification tooling (illustrated with, but PactFlow/Pact4J/pact go follow the same shape):

3. Boot the real app before the verifier runs.

4. Run on every PR, not just merge to main. A break should stop a PR from merging, not get discovered after. This is what makes provider verification a gate, not a report.

5. Publish the result back to the broker. This is what lets (L08) later answer "is it safe for to go to production given every consumer currently deployed there?" Without publishing, verification is just a local pass/fail with no memory.

6. Give provider developers a local, fast path. CI is the gate, but a developer changing locally shouldn't have to push and wait for CI to find out they broke. Expose the same verifier as an npm script  pointed at local pact files or a broker read, so it runs in a couple seconds against the dev's own running instance before they even open a PR.

Choosing how state gets set up.

Not every provider state needs the same setup mechanism. Picking the wrong one is the most common source of flaky or slow verification suites:

A network boundary stub for the "downstream service response" row above, using nock, inside a state handler:

Produce the artifact.

The artifact for this lesson is the provider verification test itself, wired into CI, plus its state handlers, the thing that makes L05's recorded pact mean something. Concretely, for the provider and its consumer from L05:

Minimal end to end, assuming a broker (self hosted or PactFlow) is already reachable, the local file variant swaps pactBrokerUrl for and drops publishing:

What "done" looks like: push a commit to that removes a field 's recorded pact depends on, or that changes a status code from to for the "order exists" state. The workflow above runs, the verifier replays the recorded interaction against the real running app, the response fails the match, the step exits non zero, and the PR shows a red check with a diff naming exactly which interaction and which field broke, not "some test somewhere failed," but "the consumer's expectation broke, field was expected as a number, got undefined."

Pitfalls.

State handlers that don't actually change state. The single most common way teams fake themselves out: a stateHandlers entry that logs a message or sets an in memory flag but never touches the real data layer the app reads from. The request replays, the app's real query returns nothing (because nothing was actually seeded), and you get a false failure, or worse, a false pass because the app's error handling path happens to coincidentally match what the consumer expected for the empty case. Fix: state handlers must exercise the same persistence layer as the running app, not a shortcut.

Verifying against a mock of the provider instead of the provider. Some teams, wanting fast CI, spin up a lightweight stub server that mimics 's routes and verify against that. This defeats the entire point, you've turned provider verification back into "does our understanding of our own contract match our understanding of our own contract," which is exactly the tautology CDC exists to avoid. The provider under test must be the real deployable artifact (or as close as / an in memory DB honestly allows).

Provider state string mismatches. The consumer wrote; the provider registered a handler for. Silent skip in some frameworks, hard failure in others, check which your tool does. Treat these strings as an API in their own right: agree on a naming convention (lowercase, present tense, parameterizable) and, where the framework supports it, use parameterized states  instead of a combinatorial explosion of literal strings.

Verifying only the latest consumer pact. If the broker holds pacts from five different versions and you only verify the newest, you can silently break a version still deployed in production. (or your tool's equivalent) is the fix, verify against what's actually running, not just what's newest in git.

Order dependent or leaky state handlers. If interaction A's state handler doesn't clean up after itself and interaction B assumes a clean slate, verification becomes flaky and order sensitive, passes locally, fails in CI, or vice versa. A beforeEach reset (as in the example above) that truly resets to empty/known state before every single interaction is not optional at scale.

Treating a passing verification as "done forever." A pact verified today against commit abc123 says nothing about commit abc124. Verification must run on every relevant change, every PR to the provider, and ideally re run whenever a new pact version is published by a consumer, even if the provider hasn't changed. Broker webhooks exist specifically to trigger this re verification automatically (covered more in L08).

Confusing "verification passed" with "safe to deploy." Verification tells you the provider as of this commit satisfies the pact as of this consumer version. It does not by itself answer "given everything currently deployed to production, is it safe to deploy this provider version right now." That question needs the broker's deployment records plus, the subject of L08. Provider verification is necessary but not sufficient for that decision.

Skipping states that require expensive setup by faking a happy path only handler. If a provider state needs a genuinely complex fixture (a multi step saga, a third party callback), the temptation is to write a handler that "close enough" fakes it. This reintroduces exactly the gap CDC removes. If the state is expensive to construct, that's a signal, either the provider's test seams need improving, or the consumer's interaction is testing something too deep for a contract test and belongs in an integration/e2e test instead (see L07 for where that line sits).

Letting the verification suite silently grow stale as consumers multiply. The first consumer's pact is easy, one set of states, one handler file. By the fifth consumer (, ), state handlers collide, near duplicate states proliferate ( vs vs, three different consumers describing the same precondition three different ways), and nobody owns cleanup. Left unmanaged, provider verification becomes the thing teams quietly disable rather than untangle. Treat the state handler registry as a shared artifact with an owner, not a dumping ground, this is the seed of the org wide governance problem in L10.

Running verification before the database migration that a new state depends on. If a consumer's new pact interaction assumes a column or table that a companion PR is adding, and CI runs provider verification before migrations apply (or against a stale schema cache), the failure looks like a contract break when it's actually a sequencing bug in the pipeline. Make sure the "migrate test DB" step in CI genuinely runs before the app boots, every time, not just when someone remembers.

Terms used.
Provider verification, running a consumer's recorded pact interactions against the actual provider codebase (not a stub of it), asserting real responses match recorded expectations.
Provider state, a plain English label attached to a pact interaction (e.g. ) describing the precondition the provider must be in for that interaction to be meaningful; resolved by a state handler before the request replays.
State handler, provider side setup code, keyed by provider state string, that arranges real data/stubs so the named precondition is actually true when the recorded request fires.
Consumer version selector, a query against the broker (e.g. "main branch," "currently deployed to production") that determines which pact versions get verified, so verification tracks what's actually running, not just the newest commit.
Verification result, the pass/fail outcome of running one provider version against one pact, published back to the broker and later consumed by (L08).
Matching rules (recap from L05), the type/regex/"any value"/array shape rules recorded in the pact that let the verifier accept forward compatible provider responses (extra fields) while still catching real breaks (missing fields, wrong types, wrong status).

Going deeper.
Provider verification is the half of CDC that makes the "consumer writes the spec" claim credible instead of aspirational, L05's pact is inert data until this lesson's CI job gives it teeth. If you haven't internalized how the mock/interaction pair gets recorded, that context lives in.
The result this lesson produces, a verified (provider version, pact version) pair, published to the broker, is the raw material queries against. See for how those results become a deploy gate instead of just a CI report.
This lesson deliberately sits between integration and e2e in the test pyramid: it exercises real provider code (unlike a pure unit test) without needing a real network call to a real running consumer (unlike e2e). The specific staging environment failure mode this sidesteps, and exactly where the boundary with integration/e2e tests sits, is.
For the general vocabulary of what counts as a break in the first place (which is what the verifier's diff is actually checking against), see.
Provider states composing correctly across many consumers, without state handler sprawl, becomes an org scale concern once you have more than a couple of consumers per provider, see.
Outside this guide: the corpus's covers the broader mechanics of gating merges on CI results, which provider verification plugs directly into; covers the deployment independence assumption that makes provider verification necessary in the first place (if provider and consumer always deployed together, you wouldn't need this).


Part 11. Contract Tests In The Test Topology.

L07, Where Contract Tests Live in the Test Topology.

Intuition.

Draw the classic test pyramid and try to place "does the Payments service still accept the request shape Checkout sends it" on it. It doesn't fit. It's not a unit test, a unit test mocks Payments away, so it can't tell you Payments changed. It's not really an integration test either, if "integration test" means Checkout talking to its own database. And it's technically an end to end test, but running the whole checkout journey through five real services just to check one field rename is a sledgehammer for a thumbtack.

That gap is where teams get hurt. Without a deliberate slot for it, the check either doesn't happen (nobody notices Payments renamed card last4 to lastFourDigits until a customer can't pay), or it happens the expensive way: a shared staging environment where every service's latest deploy has to coexist, and nobody can deploy until everyone's deploy is "green" against everyone else's. That's the shared staging deploy standoff, five teams, one staging environment, and a Slack channel called that never stops pinging.

Contract tests exist to fill that exact gap: fast enough to run on every commit like a unit test, but checked against the real provider like an e2e test, because they're scoped to only the boundary, not the whole system. Placing them correctly in your topology is what makes that payoff real. Place them wrong (or skip the placement decision entirely) and you just end up with a fourth kind of slow, flaky test.

Here's what the standoff looks like from the inside, concretely. It's Friday, 3pm. wants to deploy a fix. deployed to staging an hour ago and is mid verification. deployed this morning and staging has been flaky since. Payments can't get a clean signal, is staging red because of their change, or because of one of the other two? They wait. Checkout, watching the same shared environment, sees Payments' deploy land and now can't tell if a new staging failure is theirs or Payments'. Nobody can safely say "my code is fine" because "fine" is defined relative to whatever else happens to be sitting in that one shared environment at that moment. That's not a tooling problem, it's a topology problem: three teams are using an environment as their integration point instead of using each other's actual, versioned behavior as the integration point.

What's actually happening.

A test topology is not just "the pyramid", it's the actual set of test types your CI runs, what each one exercises, how long each takes, and what stage of the pipeline runs it. For a multi service system, a realistic topology has five layers:

The load bearing row is Contract. It sits between Integration and E2E because it answers a question neither of the others can:
Integration tests prove your service works against its own infra. They say nothing about whether the service you call still behaves the way you think it does.
E2E tests prove the whole chain works right now, in one environment, at one moment in time, but they require that whole chain to be deployed and healthy simultaneously, which is exactly the shared staging bottleneck.

Contract tests answer: "does the boundary between A and B still hold, independent of whether the rest of the system is deployed anywhere?" That's a narrower, cheaper, more frequently askable question, and it's the one that actually causes most production incidents at service boundaries, not "the whole system fell over," but "one edge quietly stopped matching."

Provider verification is the mechanism that makes this trustworthy rather than aspirational. It's not enough for the consumer team to write down what they expect (that's L05's CDC file). Someone has to run those expectations against the actual provider codebase, not a stub, not the provider's own hand written tests, the real request handling code, and prove it still produces matching output. That's provider verification: the provider's CI pulls the consumer authored contract, stands up the real provider (or the real provider process against test doubles for its downstream dependencies, using provider states to seed the right server side conditions, see L06), replays every interaction the consumer recorded, and asserts the responses still match. If it fails, the provider team finds out in their own CI, before they deploy, without needing a shared staging environment or the consumer's code anywhere in sight.

This is the piece that resolves the deploy standoff. Nobody needs to wait for a shared environment where both services happen to be running compatible versions, the provider verifies against a recorded contract, not against the consumer's live process. Consumer and provider can deploy independently, in either order, as long as their respective contract checks pass.

It's worth naming why this specific placement, between integration and e2e, is load bearing and not arbitrary. Push contract checks earlier (into unit test territory, mocked) and you lose the "against the real provider" property that makes provider verification meaningful; you're back to a hand maintained mock that silently drifts from reality. Push them later (into e2e territory, requiring a deployed environment) and you lose the "independent of the rest of the system being up" property that breaks the standoff, you've just built a faster e2e test, not a contract test. The whole value of this layer comes from sitting exactly at the boundary: real provider code, no real network topology.

The workflow.

Here's the placement worked through as an actual CI pipeline, not just a diagram. Assume a consumer service  and a provider service.

Consumer side pipeline ( CI):

Provider side pipeline ( CI):

Notice what each stage buys you and where the cost lives:
Unit and integration run on every commit in both services independently, cheap, no cross service coordination, catch logic bugs.
Contract consumer runs on every commit in the consumer's CI, with zero network dependency on the provider being deployed anywhere. It's as fast as a unit test suite because it is one, structurally, it just also emits an artifact (the contract) as a side effect.
Contract provider verify runs on every commit (or on every contract publish, via broker webhook) in the provider's CI, against the provider's own real code. It's slower than a pure unit test (you're booting the real service process) but nowhere near e2e slow, because there's no second real service and no shared environment, just the one process replaying pre recorded interactions.
E2E/smoke is now deliberately small and deliberately infrequent, a handful of true cross service business journey tests, run on a schedule or as a pre release gate, not blocking every commit from every team.

The gate (L08 covers this in depth) sits after step 3, checking the broker for "is the version of me I'm about to deploy verified compatible with whatever's currently deployed of everyone I talk to." That's the piece that replaces "deploy to shared staging and see what breaks."

Produce the artifact.

The artifact for this lesson is a test topology diagram for one real multi service system, draw yours; here's a worked example for an online retailer's checkout path, with 4 services plus a browser client.

Component/dependency map:

Test topology overlay, where each test type sits, per boundary:

Which existing staging/e2e tests this makes redundant:

The pattern in that table is the artifact's real payoff: contract tests absorb every e2e test whose actual assertion is "did I call you correctly and did you answer in the shape I expect," and leave e2e tests to own only the ones whose assertion is about emergent, cross service state that no single boundary contract can express. If you draw this diagram for your own system and every one of your e2e tests turns out to belong in the "retire" column, that's a sign you don't have enough contract coverage yet, not that you don't need e2e tests at all.

A quick heuristic for classifying an existing e2e test while you draw your own version of this diagram: ask "does this test still tell me something if I replace every real downstream service with a contract verified double?" If yes, the assertion is entirely about what got sent and what came back at each hop, it's a contract test wearing an e2e costume; retire it in favor of the pairwise contracts. If no, the assertion depends on state changing somewhere real (a row updates, a balance changes, two requests race each other), it earns its keep as e2e and should stay.

The keep or retire test for an existing e2e case, applied per test.

Pitfalls.
Deleting e2e coverage entirely. Contract tests verify interfaces, not outcomes. "Checkout got a 200 from Payments" is a contract fact; "money actually moved and the ledger balanced" is not. Keep a small, curated e2e suite for genuine business outcome assertions, don't let "we have contract tests now" become an excuse to stop testing the real system ever runs end to end.
Running provider verification nightly instead of per commit/per deploy. If verification only runs overnight, a provider can merge and deploy a breaking change in the eight hours between runs, and you're back to finding out in production. Provider verification belongs in the pre deploy gate, not the housekeeping cron.
Keeping the redundant e2e tests "just in case." If you add contract tests but don't retire the shape checking e2e tests they replace, you've added a test suite, not replaced one. Maintenance cost doubles, the full suite stays slow, and teams quietly start skipping the e2e run, which erases the actual safety net (the outcome level tests you did mean to keep).
Provider team treats verification as the consumer's problem. If 's own CI doesn't run the provider verify job, if it's bolted on only in the consumer's pipeline, or run by a separate "contract testing team", then the provider can still merge and deploy without ever seeing a failure. The entire point of placing provider verification in the provider's own pipeline is that the team who can fix the break is the team who sees it, before they ship.
Confusing contract test placement with unit test placement. A common mistake is writing the "contract test" as a mocked provider unit test with a Pact library import and calling it done, no publish step, no provider verification ever runs. That's a unit test wearing a contract test costume: it catches nothing the provider changed, because nothing about it ever touches the provider's real code.
Confusing contract test placement with e2e placement. The opposite mistake: standing up the full provider service, its real database, and a real network hop for "contract" tests. That's an e2e test wearing a contract test costume, it's now exactly as slow and flaky as the thing contract tests exist to avoid, and it usually means someone skipped provider states in favor of "just point it at a shared instance."
Stale provider states. Provider verification is only as honest as its fixtures. If "SKU 4471 has 3 units in stock" was accurate a year ago but nobody updates provider states as the domain model evolves (a reserved quantity field gets added, say), verification keeps passing against a fixture that no longer resembles real data, a green check that means less than it appears to.
Making the broker a hard, unmitigated dependency with no fallback. Once and provider verify both depend on the broker being reachable, a broker outage can block every deploy across every team simultaneously, a new, worse version of the shared staging standoff, just moved to a different piece of infrastructure. (L08 covers broker resilience and self hosting tradeoffs.)

Terms used.
Test topology, the actual arrangement of test types your system runs (unit, integration, contract, e2e, manual), what each exercises, and which CI stage each lives in, as opposed to the idealized "pyramid," which doesn't have a native slot for boundary scoped tests.
Shared staging deploy standoff, the failure mode where N services share one staging environment, so no team can safely deploy until every other team's current staging deploy is also compatible; deploys queue, block, and conflict.
Provider verification, running a consumer recorded contract's interactions against the real, running provider codebase (not a stub or the provider's own hand written tests) to prove the provider still produces matching responses; see L06 for the full mechanics.
Provider states, named setup fixtures ("SKU 4471 has 3 units in stock") that a provider verify run applies before replaying a given contract interaction, so the provider's own data store is in the state the interaction assumes.
Contract consumer test, the consumer side test that exercises the consumer's real client code against a recorded/mocked provider double and, as a side effect, emits the contract artifact to be published.
Broker, the coordination service that stores published contracts and verification results, keyed by consumer/provider version pairs (introduced here, owned by L08).
can i deploy, the gate, backed by the broker, that checks whether a given service version is verified compatible with whatever's currently deployed of the services it talks to (or that talk to it) before allowing a deploy (owned by L08).
E2E / system test, a test that runs a full user journey across multiple real, running services; in this topology, deliberately kept small and run on a schedule or pre release gate rather than per commit.
Ephemeral environment, a short lived, on demand deployed environment (as opposed to a shared, always on staging environment) sometimes used for the remaining e2e tests to sidestep the standoff for the tests that still need one.

Going deeper.
L05 Consumer Driven Contracts, Let the Consumer Write the Spec, where the contract artifact placed in this topology actually comes from.
L06 Provider Verification, Prove the Real Server Honors It, the mechanics of the provider verify stage this lesson places in the pipeline.
L08 The Broker and Can I Deploy, the coordination infrastructure this lesson's pipeline diagrams assume, and what replaces the deploy standoff at the deploy gate level.
L09 Contracts Beyond Request/Response, how this topology changes when the boundary is an event, not a synchronous call (the Notifications edge sketched above).
L10 Architecting Contract Testing Across an Organization, what it takes to make "contract tests own the boundary, e2e owns the outcome" the default across every team, not one team's local convention.
testing strategy, the general test pyramid and test selection principles this lesson extends with a boundary scoped layer.
integration e2e testing, deeper treatment of what e2e/system tests should and shouldn't cover, relevant to the "keep or retire" decision in this lesson's artifact.
cicd pipelines, pipeline staging, job dependency graphs, and gating patterns referenced in the workflow section.
testing in ci, runtime budgets, flake management, and per commit vs. scheduled test selection.
microservices, the service boundary and independent deployability assumptions this whole topology is built on.
release management, how deploy gates like can i deploy fit into a broader release process.


Part 12. The Broker And Can I Deploy.

L08, The Broker and Can I Deploy.

Intuition.

Picture the deploy standoff from L07 solved on paper: consumer and provider both write contract tests, both run them in CI, both pass. Great. Now someone asks the question that actually matters at 4:55pm on a Friday: "is it safe to deploy v2.3.1 to production right now, given whatever version of and and are currently running there?"

Nobody in the room knows. The contract tests that passed did so against whatever commit each team happened to have checked out when they ran three days ago. There's no record of it. This is the moment teams either invent an elaborate spreadsheet ("compatibility matrix.xlsx", last updated by someone who left the company) or they build, or adopt, a broker.

The broker is boring infrastructure, and that's the point. It's a database with an API in front of it that answers exactly one question well: for this consumer version and this provider version, has verification ever succeeded, and is that verification still the one currently deployed to the environment I care about? Everything in this lesson is really about turning "I think it's fine" into "the broker says it's fine," and wiring that answer into a CI gate so nobody has to ask the question out loud.

What's actually happening.

Two mechanisms do all the work here, and they're worth separating cleanly because teams conflate them constantly.

Mechanism 1: the broker is a compatibility graph, not a file server. Yes, it stores the contract/pact files (the recorded consumer expectations from L05) and the verification results (the pass/fail outcomes from L06). But its real value is the edges it maintains. Every time a provider verification job runs, pass or fail, it publishes the result back to the broker with both version identifiers attached. Over time this builds a graph where you can ask, for any pair of versions, "does an edge exist, and is it green?"

Mechanism 2: environments are tags on versions, and can i deploy is a graph query. A version isn't just a git SHA, it's a git SHA that has been deployed somewhere. The broker lets you tag a version with an environment name (production, staging, qa) the moment you deploy it there. then asks: "if I deploy version X of service A into environment E, will it be compatible with whatever versions of A's known consumers/providers are currently tagged as deployed to E?" That's a live, environment scoped question, not "did these two versions ever pass a test," but "would these two specific, currently running versions be compatible if I add this new one."

This is the mechanism that finally kills the shared staging environment as a coordination device. You don't need a shared environment where both sides sit and eyeball each other's behavior, because the broker already knows, from independently run CI verification jobs, whether any given pair is compatible. The environment tag just tells it which pair is the live pair to check against.

A worked trace, using the becomes relationship from earlier lessons:
merges a change, records a new consumer contract at version, publishes it to the broker.
's CI (triggered via webhook, see below) pulls that contract, runs provider verification against, and publishes the result.
deploys to staging. The deploy pipeline calls the broker: "record deployment, tag as staging."
Later, wants to deploy f4e5d6c to production. Before deploying, CI asks.
The broker finds every consumer currently tagged production for, say, and checks: does a PASS edge exist between and? If yes, deploy is green lit. If no such edge exists (verification never ran against that pair) or the edge is FAIL, the gate blocks.

Every edge in this trace comes from independently run CI jobs, no shared environment, no live coordination between teams.

Notice what didn't happen: nobody spun up a staging environment with both services running, and nobody had to remember to ask the other team "hey, are you still on the old version?" The broker already knew.

The workflow.

1. Stand up the broker. Self hosted Pact Broker (Ruby/Docker image, backed by Postgres) or Pactflow (hosted SaaS version of the same thing) are the dominant options in the Pact ecosystem; the same pattern exists in other tools under different names (Postman/Newman doesn't have a real equivalent, which is one reason CDC tooling tends toward Pact for this specific lesson). Minimal Docker Compose for self hosted:

This is genuinely all the infrastructure most orgs need. It's a Postgres backed Sinatra app. Treat it like any other piece of internal platform infrastructure: backups on the Postgres volume, TLS in front of it, auth (basic auth is fine for a start; SSO/API token auth for anything beyond a handful of teams), and it should live somewhere with the same uptime expectations as your artifact registry, because it is now on the critical path of every deploy.

2. Publish contracts with real version identifiers, not "latest." This is the single most common broker misconfiguration. The version tag must be something that uniquely and permanently identifies a build, a full git SHA, not a branch name, not latest, not a semver that gets reused across commits.

The flag matters for a second reason: it lets the broker distinguish "this contract came from main" from "this contract came from a feature branch," which feeds into pending/WIP pact handling (L06 covers ) so exploratory consumer branches don't block unrelated provider deploys.

3. Wire a webhook so provider verification runs automatically when a new contract is published. Without this, provider verification is something a human remembers to trigger, which means it doesn't happen. The broker supports webhooks that fire on contract publish and hit the provider's CI API to kick a build:

This closes the loop: consumer publishes a contract becomes provider's CI is triggered automatically becomes provider runs verification becomes provider publishes the pass/fail result back to the broker, tagged with the provider's own version. No human coordination step exists between "consumer changed how it calls the API" and "provider knows whether it still honors that."

4. Tag deployments as they happen, this is the part teams forget. The check is only as good as the deployment tag data feeding it. This call has to be part of the deploy pipeline itself, immediately after (or as part of) the actual deploy step:

If a rollback happens, call (or for the rolled back to version), otherwise the broker's idea of "what's live in production" drifts from reality and starts giving wrong answers, which is worse than not having the gate at all because it erodes trust in it.

5. Gate the actual deploy on. This is the payoff step, the CI/CD job that would deploy now first asks permission:

The flags matter in practice: if a consumer's provider verification webhook hasn't finished running yet, the answer is UNKNOWN rather than PASS/FAIL, and blind failing on UNKNOWN produces flaky, annoying blocks. Retrying for a minute or two covers the normal case where verification is still in flight.

Produce the artifact.

Two coupled artifacts: the broker configuration itself, and a representative CI pipeline stage that calls it. Below is a condensed but complete example for a GitHub Actions pipeline deploying.

Broker side: environment and webhook setup (one time, via CLI or Terraform style config)

CI side: (relevant stages only)

To prove the artifact actually gates: deliberately break it. Merge a consumer contract change that removes a field still relies on, skip running provider verification for it (simulate the CI webhook failing), then run. It should come back FAIL or UNKNOWN and the job should never execute. That's the concrete, demonstrable proof this lesson's artifact does its job, a red in a CI log, with the deploy step never firing.

Pitfalls.
Version tags that aren't stable identifiers. Publishing contracts against latest or a branch name instead of a git SHA makes the broker's graph meaningless, you can no longer answer "is this exact build compatible," only "was some build on this branch ever compatible."
Forgetting on rollback. The broker's picture of "what's live" only reflects reality if every deploy and every rollback calls it. A silent rollback leaves the broker thinking a newer, since reverted version is still live, and starts approving deploys against a version that isn't actually running anymore.
Treating the broker as a pact file dump instead of using environments/tags. Some teams stand up a broker, publish contracts and verification results, and stop there, never calling, never tagging environments. That gets you a nice audit trail and zero deploy safety. The value is entirely in the gate, not the storage.
UNKNOWN treated as FAIL without retry. If provider verification hasn't finished yet, returns UNKNOWN, not FAIL. Hard blocking on UNKNOWN without a retry window turns a timing race into a false positive outage of your deploy pipeline, and teams respond by disabling the gate entirely rather than fixing the retry logic.
One broker instance per team. The entire value proposition is a single source of truth for cross service compatibility. Multiple brokers per org (one per team, un federated) recreate exactly the siloed knowledge problem the broker exists to solve, now you've built infrastructure for a problem you haven't actually solved.
No monitoring on the broker itself. Once is a hard gate, the broker is a single point of failure for every deploy across every team using it. If it goes down with no fallback, every pipeline stalls. Decide up front, and document, whether a broker outage fails deploys open or closed, and alert on broker uptime the way you'd alert on the artifact registry.
Confusing "verification passed" with "deployed." A green edge in the broker means the pair can be compatible if both are deployed together, it doesn't mean either side has actually shipped. Some teams read a passing verification as "we're done," skip the deploy time check, and deploy anyway against a different live version than what was verified.

Terms used.
Broker, the coordination service (self hosted Pact Broker, Pactflow, or equivalent) that stores contracts, verification results, and deployment/environment tags, and answers compatibility queries.
Verification result, the pass/fail outcome of running a specific consumer contract against a specific provider version, published back to the broker (see L06).
Environment tag / deployment record, a broker record stating "version X of service Y is currently deployed in environment E," created via., the query (CLI command or CI action) that checks, for a candidate version deploying to a target environment, whether it's verified compatible with every currently tagged version of its consumers/providers in that environment.
Webhook (broker), an HTTP callback the broker fires on events (e.g., "contract content changed") to trigger the provider's CI pipeline automatically, closing the loop between "consumer published a new contract" and "provider verified against it."
Pending pacts, contracts from branches not yet merged to main, marked so their failure doesn't block the provider's deploy pipeline while still surfacing the result (see L06).
UNKNOWN (can i deploy status), the state when no verification result yet exists for a version pair, distinct from FAIL; usually resolved by retrying while a verification job is still in flight.

Going deeper.
Pact Broker documentation, and deployment/release support: https://docs.pact.io/pact broker/can i deploy, the canonical reference for every flag used above.
Pactflow's "Independent Deployability" explainer connects this lesson back to the L03 compatibility direction discussion and is worth reading once the mechanics here are solid.
For the org scale version of this, many providers, many consumers, mandatory gates as policy rather than one team's setup, see L10.
Compare the broker's coordination role to how cicd pipelines and release management guides handle deployment gating generally (feature flags, canary analysis, manual approval gates), is a domain specific instance of the same "don't deploy on faith" principle applied specifically to service compatibility.
If your architecture includes async messaging, the broker/can i deploy pattern extends, with real differences, to event contracts; see L09 before assuming the same webhook/gate wiring applies unchanged to a schema registry.


Part 13. Contracts Beyond Request Response.

L09, Contracts Beyond Request/Response.

Intuition.

Everything in L01 through L08 rests on one quiet assumption: there's a request, and there's a response. A consumer calls a provider, the provider answers, and a tool like Pact can sit in the middle, mocking the provider on the consumer side, replaying the recorded call on the provider side, because there's a concrete wire interaction to intercept and record. That assumption holds for REST, GraphQL, gRPC. It does not hold for a message dropped on a Kafka topic, an event published to SNS, or a job enqueued on RabbitMQ.

An event has no call to intercept. publishes an OrderPlaced message and returns immediately, it doesn't know, and structurally can't know, who reads that message, when they read it, or whether they read it at all. Zero consumers, one consumer, or fifty consumers can subscribe to the same topic, and the producer's code never changes. This is the whole point of pub/sub: producer and consumer are decoupled not just in deploy schedule (which HTTP contracts already handle) but in existence, a topic can have subscribers the platform team has never heard of.

That decoupling is a feature for architecture and a liability for contract testing. If you don't know who's listening, you don't know whose expectations you're about to violate. And when you do need to change the shape of an event, not "can I ship this," but "how do I change something N independent teams depend on, none of whom report to me, none of whom I can force to deploy on my schedule", you're not solving a contract verification problem anymore. You're solving a coordination problem, and the artifact for that isn't a passing CI job. It's a deprecation timeline with real names, real dates, and a mechanism that actually enforces the deadline instead of a Slack message everyone forgets.

This lesson covers both halves: how consumer driven contract testing extends to message boundaries via a schema registry, and how you sequence a genuinely breaking event schema change across every consumer you know about, and the ones you don't, yet.

What's actually happening.

Why the HTTP contract testing mechanics don't transfer directly. A Pact HTTP consumer test works because the consumer's real client code makes a real call against a mock server, and Pact records the request/response pair it observes. There's a wire interaction with a clear beginning and end. A message consumer doesn't make a call, it has a handler function that gets invoked, asynchronously, whenever the broker decides to deliver a message. There's no request to mock. So "message pact" tooling (Pact supports this under the name asynchronous or message pacts; the same idea exists in other CDC tools) shifts what gets recorded: instead of a request/response pair, the consumer test invokes its real handler function directly with a constructed message body, and the pact captures that body as the expectation. Provider verification then generates a real message using the producer's actual message building code and checks it against every consumer's recorded body, same spirit as L06's provider verification, applied to a payload instead of an HTTP exchange.

The schema registry becomes the primary safety net, not a secondary one. In the REST world, a broker (L08) tracks specific consumer/provider version pairs and gates deploys on them, that only works because the broker knows who the consumers are. For events, a large fraction of "did I break someone" protection has nowhere to live except the schema itself, enforced mechanically at publish time. That's the job of a schema registry (Confluent Schema Registry is the canonical example for Kafka; AWS Glue Schema Registry and Azure Schema Registry play the same role elsewhere): every schema version gets registered against a subject (typically ), and the registry enforces a compatibility mode before it will accept a new version:

This is the mechanical, registry enforced version of the backward/forward compatibility theory from L03. The difference is enforcement: an HTTP provider could ship a breaking change and just hope nobody notices until a contract test catches it. A schema registry in BACKWARD or FULL mode will hard reject the registration outright, the producer's deploy fails at publish time, before a single message goes out with the bad shape. That's strictly more protection than CDC alone gives you, and it's protection that applies even against consumers the producer has never met.

The anonymous subscriber problem. Unlike an HTTP provider, which can often enumerate real callers from access logs, API keys, or a gateway's request metrics, a Kafka topic (or SNS topic, or RabbitMQ exchange) does not require subscribers to register anywhere the producer can see. Anyone with read ACLs can start a consumer group and start reading. Kafka does give you a partial signal, consumer group IDs and their committed offsets are visible via, but that only surfaces consumers using the consumer group protocol. A stateless reader, an analyst's one off session, a Flink job doing a raw assign and seek, or another org's ETL pulling from a shared cluster won't necessarily show up. This means the L08 broker's core mechanism, "we know every consumer/provider version pair, so we can gate on it", doesn't fully transfer. You compensate two ways: mechanically (the registry blocks incompatible schemas regardless of who's listening) and organizationally (you maintain your own consumer registry by policy, because the platform won't hand you one for free, this is the seed of L10's governance model).

Replay changes what "migrated" even means. An HTTP consumer that upgrades is done, the old code isn't running anymore. An event consumer that rebuilds its state from the beginning of a compacted topic will re read messages produced years ago, in whatever shape they were written in at the time. If your consumer does full history replays (common for materialized views, audit logs, or anything backed by a compacted topic), then an old schema shape isn't something you can fully retire just by changing what new messages look like, it's baked into every message already on disk. "Contract" in the expand contract sense can mean "the producer stops emitting the old shape" without ever meaning "the old shape is fully gone from the topic." Plan for that distinction explicitly; it changes what your sunset mechanism can actually promise.

Delivery semantics are part of the implicit contract too. L01's framing, the contract is defined by what a real consumer depends on, not by provider intent, applies to more than field shape at a message boundary. At least once delivery (the default for most brokers, including Kafka with typical consumer configurations) means every consumer's handler will, eventually, see a duplicate of some message. A consumer that isn't idempotent has an implicit dependency on "this handler runs exactly once," which is a promise the broker never made and the schema can't express. Ordering is the same story: a topic with multiple partitions only guarantees order within a partition, not across the whole topic, so a consumer that assumes global ordering has an implicit contract with the producer's partitioning key that nobody wrote down. Neither a message pact nor a schema registry check catches either of these, they're shape only tools. Treat delivery semantics assumptions as contract requirements to state explicitly (in the AsyncAPI doc, in a README, in the consumer registry entry), not as something a passing contract test proves for you. Cross reference resilience failure handling's idempotency lesson for how consumers should actually be built to survive this.

What each check does and doesn't catch, concretely, since it's easy to assume one tool covers everything:

No single row is sufficient alone. The artifact below uses at least the first three together, because each closes a gap the others leave open.

The workflow.
Classify the change using the same taxonomy as L02, is this actually breaking, or does it just feel scary? A genuinely additive field with a sensible default is often safe under BACKWARD compatibility and needs no deprecation process at all.
Design the expand shape. Decide what the new field/structure looks like sitting alongside the old one, and confirm the registry will accept it under your subject's current compatibility mode before you write any code.
Register the expand schema and verify compatibility in CI (the registry's check, or your registry client's equivalent) as a hard merge gate, this is non negotiable, not advisory.
Update the producer to dual populate old and new fields, and write the producer side publish contract test that proves the real message building code emits both.
Build (or refresh) the consumer registry. Combine every source you have: platform ACL grants, consumer group offset audits, a service catalog, and asking in team channels. Mark it explicitly as best effort, not guaranteed complete, the point isn't certainty, it's doing better than nothing and being honest about the gap.
Get each known consumer to write or update their subscribe contract, independently, on their own schedule, against the expand schema. Don't write these on their behalf, the value of a consumer driven contract is that it comes from the team that actually knows what their handler depends on; a platform team guessing at five other teams' expectations reintroduces the hand written spec problem CDC exists to avoid (L05).
Publish the deprecation timeline, one document naming every consumer, an owner, a deadline, and the sunset mechanism, and socialize it loudly (ticket, channel post, migration guide with before/after code samples) rather than assuming people read the schema registry's changelog. If your AsyncAPI doc supports it, mark the deprecated field with a date directly in the spec, so the deadline lives next to the schema, not only in a wiki page that goes stale:
Track migration status against the deadline and escalate as it approaches, this is a project management artifact now, not a CI job. A simple visible dashboard (even just the table from the artifact section, updated weekly) beats chasing status in DMs.
Execute the sunset mechanism on the deadline, using every available signal (consumer group lag, verification results, direct confirmation) to sanity check that it's actually safe. Prefer a canary cutover (a percentage of traffic or partitions first) over a single all at once flip, so a missed consumer surfaces as a partial, contained signal instead of a full outage.
Handle stragglers with a pre declared plan, a documented exception with a new deadline for the one team that's behind, not an indefinite slip for everyone. Decide the rollback trigger and who can pull it before the deadline arrives, not while paged.

Produce the artifact.

Scenario. publishes OrderPlaced events to the topic. Today the schema carries a single customerEmail field. Product wants multi channel contact (email, SMS, push) captured per order, so the field needs to become a customerContacts array. Five known consumers read this topic, and a Flink job on the data platform team.

Schema v1 (current, registered as ):

Schema v2 (expand phase), adds customerContacts, keeps customerEmail nullable with default so it's still BACKWARD compatible:

CI gate, compatibility check before registration:

Producer side publish contract test, proves the real message building code, not a hand written example, satisfies the registered schema:

Consumer side subscribe contract, records what its real handler expects, reading the new field:

Provider side verification, 's CI replays its real message builder against every consumer pact published to the broker, including 's:

Two independent checks, catching two different failure modes: the schema registry check catches "this change breaks compatibility for anyone, known or not", the load bearing one given the anonymous subscriber problem. The message pact catches "this change breaks a specific known consumer's actual handler logic", semantics the schema alone can't see (a field that's still a valid string but no longer means what needs it to mean, for instance).

The deprecation timeline, the second half of the artifact, one document, socialized outside of CI:

The sunset mechanism, what actually enforces 2026 07 15, not what we hope happens:
2026 07 14, producer stops populating customerEmail behind a feature flag, canaried at 5% of partitions first.
2026 07 15, flag flips to 100% if no alert fired. customerEmail is now always null on new messages (still schema legal, it's nullable).
Monitoring: dashboard on 's consumer group lag and its downstream job's null rate for the field; a spike or error triggers a page to team data platform, not a silent data quality regression discovered a month later.
Rollback plan: if any known consumer breaks post cutover, re enable the flag immediately for all traffic, extend that one team's deadline as a documented exception, leave already migrated consumers alone.
After 2 weeks clean, contract phase completes: a new schema version removes the customerEmail field definition entirely (still BACKWARD compatible, since dropping an optional field with a default is a safe removal), and the AsyncAPI doc drops the / annotation that had been marking it since the expand phase.

Pitfalls.
Treating registry compatibility as a complete contract test. It validates shape, not semantics. A field can stay a technically valid string long after it stops carrying real data, and no compatibility check will flag that 's risk score silently degraded. This is L04's "what a schema can never capture," applied at the worst possible moment, during a migration, when you most need to know something broke.
Trusting your consumer list is complete. Consumer group offsets only surface consumers using that protocol. Stateless readers, ad hoc scripts, and other teams' direct ACL jobs won't appear. Say so explicitly in the deprecation doc, and back it with a technical fallback (lag/error monitoring) rather than assuming the table is exhaustive.
No real deadline because there's no natural enforcement point. An HTTP provider can just 404 an old endpoint on a day they choose. An event producer can keep a field "alive" forever because "someone might still read it," and nobody ever forces the decision. Get a staff eng or leadership sponsor to own the date, or it slips indefinitely, this is exactly the mandate L10 covers.
Forgetting replay/rebuild consumers. A consumer that rebuilds its whole state from topic history will hit old shape messages produced years ago, regardless of what new messages look like today. Either backfill the topic (rewrite/recompact with the new shape) or accept the consumer's reading code must stay tolerant of the old shape indefinitely, that's a real, permanent cost, not a rounding error.
Skipping either the registry check or the message pact. They catch different failure modes, one protects against unknown consumers, one against known consumers' actual logic. Running only one leaves exactly the gap the other was covering.
Wrong deploy order across independent teams. The producer must ship the expand schema and start dual populating before any consumer is asked to read the new field, the same backward/forward ordering constraint from L03, just now spread across N teams on N different release calendars instead of one pipeline you control.
Duplicate/out of order processing masquerading as a contract bug. If a consumer's migration involves reprocessing (a consumer group reset, a replay), at least once delivery and reordering can produce bugs that look like schema mismatches but are really idempotency gaps, cross reference resilience failure handling before assuming the schema is at fault.
One deadline, wildly different blast radii, and using that as an excuse to let everyone slip. missing the deadline is a revenue/risk incident; an internal dashboard missing it is an annoyance. They can share the same hard date, don't let the low stakes consumers' casualness become cover for the whole migration dragging.
Assuming the schema registry's compatibility mode is set correctly in the first place. A subject accidentally left in NONE mode (common right after a registry migration, or on a topic nobody's touched the config for) will happily accept a breaking change with zero warning, the entire mechanical safety net this lesson leans on only works if the mode is actually enforced. Audit subject configs, don't assume them.

Terms used.
Message pact / asynchronous contract: a Pact style consumer expectation recorded against a message body and the real handler function, instead of an HTTP request/response pair.
Schema registry: centralized, versioned store for topic schemas (Avro/Protobuf/JSON Schema) that enforces a compatibility mode at registration time (see L04 for schema formats generally).
Compatibility mode (BACKWARD / FORWARD / FULL / NONE, plus TRANSITIVE variants): the registry enforced rule for which changes are accepted against prior schema version(s); the mechanical enforcement of L03's backward/forward theory.
Subject: the registry's named, versioned schema stream for a topic, conventionally /.
Anonymous subscriber problem: the pub/sub property that a topic's consumers aren't necessarily known to the producer or platform team, unlike an HTTP provider that can often enumerate real callers.
Consumer registry (event context): an out of band, policy maintained catalog of who reads a given topic, compensating for what the broker won't tell you natively.
Expand contract (event schema): the additive then migrate then remove pattern from database migrations, applied to event schemas, dual population, N independent consumer migrations on their own schedules, then removal.
Deprecation timeline: the artifact naming every known consumer, an owner, a migration deadline, and the sunset mechanism that actually enforces it.
Sunset mechanism: the concrete technical trigger, a flag flip, a schema version bump, a compatibility mode change, that stops supporting the deprecated shape, as distinct from a soft announcement nobody acts on.
Replay / rebuild consumer: a consumer that reprocesses a topic's full or compacted history, meaning retired schema shapes can resurface long after every known team has "migrated."
Log compaction / retention: topic configuration determining whether old shape messages persist indefinitely, which bounds what a schema change can ever fully retire versus permanently accommodate.

Going deeper.
L03 Compatibility Has Two Directions, the deploy ordering theory this lesson enforces mechanically via registry compatibility modes.
L04 Schemas Are the Artifact, Not the Contract, schema formats (Avro/Protobuf/AsyncAPI) and what schema still can't capture, which is exactly what bites you mid migration here.
L05 Consumer Driven Contracts and L06 Provider Verification, the synchronous world originals of the message pact and provider verification pattern used above.
L08 The Broker and Can I Deploy, why that model assumes a known set of consumers, and why that assumption doesn't survive contact with an anonymous topic subscriber.
L10 Architecting Contract Testing Across an Organization, where a consumer registry and deprecation SLAs stop being one team's spreadsheet and become mandated platform policy./message queues/ index.md, delivery semantics, consumer groups, and compaction/retention mechanics referenced throughout this lesson./distributed systems/ index.md, the broader eventual consistency and coordination background behind "you can't force N teams to deploy in lockstep."./api design beyond rest/ index.md, AsyncAPI as the documentation level contract artifact for event driven APIs, including its native deprecated / sunset date annotations.
Confluent's Schema Registry compatibility documentation and Pact's message pact documentation are the concrete tool references behind the artifact above.


Part 14. Org Wide Contract Governance.

L10, Architecting Contract Testing Across an Organization.

Intuition.

Every lesson before this one assumed a team that already believes in contract testing, already has a broker running, and already knows which consumer states to write. That's the easy 20%. The hard 80% is what happens when contract testing has to survive contact with an organization: forty services, twelve teams, three of whom report to a VP who wants to know why "another testing thing" needs headcount, and a provider team that just got paged at 2am because a consumer they'd never heard of broke on a field rename.

Contract testing doesn't fail technically at scale. scales fine to thousands of pacts. It fails organizationally, because nobody owns the obligation, nobody enforced the gate, nobody set a clock on the deprecation, and nobody funded the broker as if it were production infrastructure (because on the day it goes down, it effectively is).

This lesson is not about a new testing technique. Every technique was covered in L01, L09. This lesson is about the policy document, the CI gate placement, the SLA, and the budget line that turn "a discipline three senior engineers care about" into "the way this company ships APIs." Think of it the way you'd think about a linting or a security scanning rollout: the tooling is a solved problem; the org rollout is the actual project.

What's actually happening.

There are four separate failure modes that show up only at organizational scale, each requiring a different governance answer:

1. Ownership diffusion. A provider team ships a change. Five consumers depend on that endpoint. Three are in the same org, two are in a different business unit that the provider team has never spoken to. When the change breaks consumer number 4, whose fault is it, the provider's, for not knowing consumer number 4 existed, or consumer number 4's, for never registering a pact? Without an explicit ownership rule, this becomes a Slack argument every single time, and the argument itself is more expensive than the incident.

2. Gate inconsistency. Team A wires into their pipeline as a hard blocker. Team B wires it as a Slack notification someone might read. Team C never wired it in at all because their pipeline predates the initiative. The org now has contract testing in name but not in enforcement, coverage without protection. This is the single most common way contract testing programs quietly die: not from being rejected, but from being optional everywhere except the one team that champions it.

3. Deprecation without a clock. A provider decides is superseded by. Nine consumers use v1. Six migrate within a month. Three don't, because their roadmap has other priorities and nobody made "still on v1" cost them anything. Eighteen months later the provider team is still running two API versions, doubling their maintenance burden indefinitely, because deprecation without a deadline is just "supporting it forever" with extra steps.

4. Broker as afterthought infrastructure. The pact broker (or schema registry) is deployed as a side project on someone's laptop turned EC2 instance, with no on call, no backup, no upgrade path. It works fine for eight months. Then it goes down during a release freeze, calls start failing, and thirty engineers across the org discover simultaneously that their release process has a single point of failure nobody was watching. The broker is coordination infrastructure now, it needs the same operational rigor as your CI runners or your artifact registry, because when it's down, nobody can deploy.

The org wide answer to all four is the same shape: write down who's on the hook (ownership), make the gate non optional and centrally enforced (mandatory CI gates), put a number and a date on staleness (deprecation SLA), and fund the coordination layer like production (broker as platform). None of these are technical problems. They're policy problems that happen to be enforced by technical means.

A composite scenario, because these four rarely fail in isolation. Picture "OrderCo," 40 services, 12 teams. The team ships a field rename (discountPct becomes discountRate, and the semantics quietly flip from percentage of 100 to a 0, 1 fraction). Nobody on the pricing team knows that, and a third party service all read that field, because the architecture diagram is two reorgs out of date (failure mode 1, ownership diffusion). 's pipeline has wired in and blocks the pricing team's deploy; 's pipeline was set up before the initiative and only logs a warning to a channel nobody reads; was never onboarded to the broker at all (failure mode 2, gate inconsistency). Pricing ships anyway, because two of three gates didn't stop them. silently starts giving customers discounts 100x too large. It takes four hours and a finance alert to notice, not a CI failure, a production incident, the exact 2am page outcome contract testing exists to prevent. In the postmortem, someone points out this endpoint was "deprecated" eight months ago in favor of, but the deprecation notice was a Confluence page nobody enforced, so three teams were still on with no consequence for staying (failure mode 3). And when the platform team scrambled to check the broker's compatibility matrix during the incident to see who else was affected, the broker had been down for six days because it ran on a t3.micro nobody monitored (failure mode 4), so even the tooling that should have made the blast radius knowable couldn't answer the question. Every governance mechanism in this lesson exists to close one specific gap this scenario exposes.

The workflow.

Rolling out org wide contract governance is itself a project with phases, you don't write a policy doc and expect compliance to appear.

Step 1, Inventory the actual dependency graph.
Before writing any policy, find out what's really talking to what. Don't trust the architecture diagram; it's stale. Two credible sources:
Broker derived: if any pacts already exist, / the broker's network graph shows real, exercised relationships.
Traffic derived: service mesh telemetry (Envoy/Istio access logs), API gateway logs, or even distributed tracing (Jaeger/Datadog APM service maps) show who actually calls whom in production, which is the ground truth "the contract is defined by what a real consumer depends on" from L01.

Reconcile the two. Anything calling a provider without a corresponding pact is your rollout backlog, not a set of teams doing something wrong, just teams who haven't been onboarded yet.

Step 2, Define ownership on paper, one sentence per provider.
For every provider service, one team is accountable for its contract obligations, meaning they run provider verification in their pipeline, they respond to failures, and they own the deprecation clock for their own deprecated versions. This doesn't mean they write every consumer's pact (consumers still own recording their own expectations per CDC, L05), it means when the matrix says "provider X breaks consumer Y," team X is who gets paged, not a shared inbox nobody watches. Make this legible with a one row per service table in the service catalog rather than prose, because prose ownership statements rot silently while a required catalog field at least fails visibly when left blank:

This table is the artifact that makes "who gets paged" a lookup instead of a Slack argument, and it's exactly what was missing in the OrderCo scenario above.

Step 3, Decide gate placement and make it uniform.
Pick exactly one place in the pipeline where (or your registry equivalent compatibility check) runs, and make every team's pipeline look the same at that point. Typically:
Provider CI: after provider verification tests pass, before the deploy job, run as a blocking step, not advisory.
Consumer CI: after a new pact is published, before the consumer's own deploy, the same check in reverse, is the version of each provider currently in production compatible with what I just recorded?

The policy sentence that makes this real: "No service deploys to any shared environment without a passing can i deploy gate. This applies to every team, with no opt out, enforced centrally in the shared pipeline template, not copy pasted per repo." Centralizing this in a shared CI template (a reusable GitHub Actions workflow, a shared Jenkins library, a Spinnaker stage template) is what prevents Team C from quietly never wiring it in, they inherit the gate by using the standard deploy pipeline at all.

Step 4, Attach a deprecation SLA to every breaking or superseding change.
When a provider needs to retire a schema version or a field, the org sets a fixed clock, not a vibe. A workable default:

The SLA duration is a business decision (60 days is a reasonable default for internal services; external partner APIs often need 6, 12 months), but the shape, announce, track, warn, hard cut, escalate, is what prevents "deprecated" from meaning "supported forever."

The deprecation SLA as a lifecycle with a technical enforcement point at Contract, not a calendar reminder.

Step 5, Fund and operate the broker like platform infrastructure.
Concretely this means: it's in the platform/infra team's service catalog, not a side project; it has an on call rotation or at minimum a paging alert on downtime; it's backed up; it has an upgrade cadence; and, critically, its downtime has a documented fallback. A common fallback: if the broker is unreachable, gate failures degrade to a manual sign off from a release manager rather than blocking all deploys org wide, so a broker outage becomes "deploys are slower today," not "the company can't ship."

Step 6, Instrument outcome metrics, not just adoption metrics.
Adoption metrics ("% of services with pacts") tell you rollout progress. Outcome metrics tell you whether the investment is paying for itself:
Count of production incidents caused by an integration break that a contract test would have caught (post incident review tags this).
Count of incidents contract tests did catch pre deploy (broker's rejection count over time, this is your saved incident count).
Mean time from "provider wants to deploy a breaking change" to "all consumers migrated" (your deprecation SLA's actual performance vs. its target).
Shared staging deploy standoff incidents (L07), should trend to zero as contract tests replace staging as the coordination point.

Produce the artifact.

One page org contract testing standard. This is the actual deliverable a staff engineer would put in the platform team's internal wiki and socialize at a tech leads sync. It should fit on one page, if it needs three, it won't get read, and an unread policy is not a policy.

That last paragraph, the economic defense, is worth rehearsing verbatim before you present this standard, because it's the one paragraph a VP actually reads. Executives don't push back on "should we test integrations correctly." They push back on "why does shipping take longer now." The honest answer is that it doesn't take longer in aggregate, it moves the cost from an unscheduled, expensive, all hands incident to a scheduled, cheap, one engineer CI failure. Lead with that reframe, not with the testing philosophy.

Pitfalls.

Writing the standard but not centralizing gate enforcement. If "run before deploy" lives only in a wiki page, some teams will do it and some won't, and six months later you'll have partial coverage that gives false confidence, "we do contract testing here" while a third of services silently don't gate on it. Put the gate in the shared pipeline template so using the standard deploy path is compliance, not a checklist item a team can skip under deadline pressure.

Deprecation SLA with no enforcement mechanism, just a calendar reminder. A Slack bot that pings "hey you're still on v1" is not a deprecation SLA, it's a suggestion. The mechanism has to be technical: the old version's starts returning false past the sunset date. If there's no consequence, "deprecated" quietly means "permanently supported," and the provider team pays for two versions forever.

Treating the broker as a pet project. The broker/registry becomes single point of failure infrastructure the moment more than two teams depend on to unblock deploys. Running it on a personal instance, an unmonitored container, or without backups is fine for a pilot and a liability the day it's load bearing for org wide release velocity. Migrate it to platform ownership before it becomes critical, not after the outage that proves it was.

Ownership assigned to "the API team" as a catch all. A generic "integrations" or "API team" that owns provider verification for services it doesn't actually operate creates a responsibility gap, they get paged for things they can't fix and don't have context on. Ownership should map to the team that owns the deploy button for that service, full stop.

Rolling out the gate as blocking everywhere on day one. If you flip to hard blocking for every service simultaneously, and half of them don't have pacts recorded yet, you've just broken every deploy in the company. Roll out in advisory (non blocking, logged) mode first, drive pact coverage up, then flip to blocking per service once coverage is real, otherwise the rollout itself becomes the incident that makes people distrust the whole initiative.

Confusing adoption metrics for outcome metrics. "% of services with a broker entry" looks great in a slide and tells you nothing about whether contract testing is actually preventing incidents. Track incidents prevented and incidents missed, or you're optimizing for the appearance of governance rather than governance.

No fallback for broker downtime. If the only failure mode you've designed for the broker is "it's always up," the first outage either blocks every deploy in the org (bad) or someone quietly disables the gate under pressure and never re enables it (worse, now you've silently regressed to no coverage). Design the degraded mode path (manual sign off) as part of the standard, not as an improvisation during the incident.

Selling the standard on testing philosophy instead of economics. Pitching this to leadership as "correctness" or "best practice" invites a values debate you can lose to deadline pressure. Pitch it as insurance against a cost that's already being paid in the form of production incidents and cross team firefighting, a cost that's currently invisible because it's distributed across incident reviews rather than aggregated into one line item. If you can't name the last integration break incident and its cost in engineer hours, gather that before you pitch, not after someone asks for it in the room.

Terms used.
Org wide contract governance, the policy layer (ownership, mandatory gates, deprecation SLAs, platform funded broker, outcome metrics) that makes contract testing an enforced organizational default rather than a practice a few teams opt into.
Provider obligation, a provider team's accountability to verify and maintain compatibility for every consumer that depends on it, tracked per service in a catalog, not per incident.
Mandatory CI gate, a or breaking change linter check that is centrally enforced (via shared pipeline templates) and blocking, with no per team opt out.
Deprecation SLA, a fixed timeline (announce date, sunset date, escalation trigger) attached to any schema version being retired, with a technical enforcement mechanism (the gate starts failing) rather than a calendar reminder alone.
Expand contract pattern (recap from concepts ladder), the safe migration sequence: expand the schema to support both old and new shape, migrate consumers at their own pace within the SLA window, then contract by removing the old shape once the sunset date passes.
Broker as platform infrastructure, treating the pact broker or schema registry with the same operational rigor (on call, backups, documented downtime fallback, upgrade cadence) as CI runners or artifact registries, because deploys across the org depend on its availability.
Outcome metrics vs. adoption metrics, adoption measures rollout progress (% of services onboarded); outcome measures whether the practice is actually preventing incidents (incidents prevented vs. missed, SLA adherence, standoff frequency).
Deploy standoff (recap from L07), the shared staging failure mode where two teams' deploys are mutually blocked pending manual integration verification; the standard's success is measured partly by this trending to zero.

Going deeper.
Read the org's own (or Pactflow) analytics dashboard docs on network graphs and deployment tracking, most of "Step 1: inventory the dependency graph" and "Step 6: outcome metrics" are built in features you don't need to hand roll.
Look at how handles versioning and deprecation policy for prior art on SLA structuring outside the contract testing context specifically, deprecation timelines for public APIs (Stripe's, GitHub's) are a good outside benchmark for what "generous but finite" looks like.
Cross reference for how to structure a shared/reusable pipeline template, the mechanism that makes "mandatory gate" actually mandatory rather than aspirational is a CI/CD platform concern, not a contract testing concern.
and cover the ownership boundary problems (who owns what, Conway's Law effects on API boundaries) that make "provider obligation to N consumers" a real organizational design question, not just a policy sentence.
For the economic defense framing, look at how security teams justify SAST/DAST gates to execs, "shift left" cost arguments (cheap early catch vs. expensive late catch) are structurally identical to the contract testing pitch and often already have exec buy in you can borrow language from.
If your org is large enough to have multiple brokers (per business unit) rather than one shared instance, research federation patterns, Pactflow and modern schema registries (Confluent Schema Registry, Buf Schema Registry) increasingly support cross org federation, which becomes relevant past roughly 50+ services.


Part 15. Debug.

Contract Testing: Debugging at Staff Level.
When a contract test goes red, or worse, goes green while production breaks, the fault is almost never where the stack trace points. This is the playbook for cornering the failure modes that live in the seam between two codebases, a broker, and whatever's actually deployed.

Debugging contract testing is a peculiar discipline because the thing under test is a relationship, not a program. A red pact could mean the provider broke, the consumer over recorded, the broker is lying about what's deployed, a state handler seeded the wrong data, or CI ran a migration in the wrong order. The stack trace tells you which interaction failed; it rarely tells you which of those five things is true. Staff level debugging here is mostly about localizing which side of the seam the fault is on before you touch any code.

This assumes the vocabulary from the concepts ladder and the dictionary. The instruments referenced live in tools.md.

How this layer fails.

Contract testing has its own characteristic pathologies, distinct from ordinary test failures. Learn to recognize them on sight:
The over recorded pact. A consumer test records more than the consumer needs, every field the mock returned, pinned to literal values instead of matching rules. Now the provider breaks on changes the consumer never cared about, and the "break" is a false alarm that trains the team to ignore red. This is the single most common self inflicted wound.
The stale verification. A pact was verified green against provider commit abc123. The consumer then published a new pact with a new expectation. Nothing re verified the provider, because no webhook fired. The broker still shows green from the old pact. You are now flying on a verification that describes a contract that no longer exists.
The broker that lies about production. says yes, the deploy breaks anyway, because a service was deployed by hand outside the pipeline, or a rollback wasn't recorded, so the broker's model of "what's live" diverges from reality. The gate is only as honest as the deploy recording discipline feeding it.
The lying state handler. A provider state handler logs a message or sets an in memory flag but never touches the persistence layer the app actually queries. Verification fails because the seeded data isn't there, or, more insidiously, passes because the app's empty case error path happens to match what the consumer recorded for that state. Green for the wrong reason.
The shape identical semantic break. Every schema diff is clean, every pact is green, and production is on fire, because a field that used to mean dollars now means cents, or a status code kept its number but changed its meaning. Shape testing is structurally blind to this class; see L04.
The deploy order violation. Both sides are individually verified, both are individually green, and the integration still breaks, because they were deployed in the wrong order relative to a forward/backward compatibility constraint. Neither side's tests are wrong; the sequence was. This is the L03 failure wearing an incident's clothing.
The flaky verification. Verification passes locally, fails in CI, or passes on rerun, because a state handler leaked data into the next interaction, a clock wasn't frozen, or interactions are order dependent. The contract isn't wrong; the harness is non deterministic.

The triage sequence, the first fifteen minutes.

Order matters here because each step cuts the search space for the next. Do not skip ahead to reading code.

First: read the verifier's diff, not the stack trace. Pact's failure output names the consumer, the exact interaction, the provider state, and the precise JSON path with expected vs actual. That one block localizes the fault to a single field on a single interaction, an enormous cut. The temptation is to dive into provider code immediately; resist it until you've read what actually failed. Ninety percent of the time the diff is the answer.

Second: establish which side moved. Ask the broker: did the provider change (new provider commit since last green) or did the consumer change (new pact version)? This is the pivotal fork. If the provider moved and broke a pact that was green before, you likely have a real provider regression. If the consumer moved and recorded a new expectation, the question flips to "is this expectation legitimate, or did the consumer over record?" The same red result means opposite things depending on which side moved, and the broker's history tells you which.

Third: confirm the state was actually true. Before blaming the provider's response, verify the provider state handler put the app into the precondition the interaction assumed. Log or inspect the data the app read during the failing interaction. A shocking fraction of "provider broke" turns out to be "the state handler didn't seed what it claimed," which is a harness bug masquerading as a contract break. This step is cheap and rules out the lying state handler class before you go deeper.

Fourth, only now: read the provider code path. With the field, the interaction, the direction of change, and the confirmed state in hand, you're finally reading code with a precise question, not a vibe. You know whether you're looking for "why did this field disappear from the response" (provider regression) or "should this field have been here at all" (consumer over reach).

The ordering is the whole point: the diff cuts to a field, the direction cuts to a side, the state check cuts out the harness, and only the residue needs code reading. Jumping straight to code reading throws all three cuts away.

Localizing the fault, bisection in a two body problem.

The search space in contract testing is two dimensional: which side (consumer or provider) and which version. Cut both.

Cut the side first, with a mock. The fastest bisection is: does the recorded pact replay green against a hand built mock that returns exactly what the pact expects? If yes, the pact is internally consistent and the fault is in the real provider's divergence from it, look provider side. If even a faithful mock can't satisfy the pact, the pact itself is malformed (contradictory matching rules, impossible state), look consumer side. This splits the two codebases in one cheap check.

Cut the version with the broker's matrix. The broker records the full grid of (consumer version no provider version no verification result). Walk it backward to the last green pair. The delta between the last green and first red provider commit is your bisection window on the provider; the delta between pact versions is your window on the consumer. You're doing, but across two repos, with the broker as the oracle for "was this pair ever green."

Cut the field with matching rules. When a pact fails on a large response body, temporarily loosen matching on everything except the suspect field (match the rest as "any value"). If it goes green, you've confirmed the single field is the fault and not some second, hidden mismatch further down the body. Then tighten back one field at a time. This is binary search over the response shape rather than over versions.

Cut real vs harness with a local verify. If CI is red but you can't reproduce locally, run the exact same verifier against your local instance with the same consumer version selector. Green locally + red in CI localizes the fault to the environment: a missing migration, a stale schema cache, a clock difference, an unseeded CI database, not the contract. That gap between "green on my machine" and "red in CI" is itself the most informative signal you have.

The hard bugs.

These are the nightmares, the ones that eat an afternoon if you fight them head on and fold in ten minutes once you know their shape.

The green but broken semantic drift. Schema clean, pact green, prod broken. A staff engineer corners this by refusing to trust shape level tools for meaning: reproduce the actual production symptom, then trace the value through both sides, what did the provider intend the field to mean, what does the consumer interpret it as. The break is a meaning mismatch that no structural tool can see (a price that silently switched units, a timestamp that changed timezone assumptions). The fix is never in the test; it's a semantic contract that shape testing was never going to catch, and the lesson is to add an example based interaction that pins the meaning, not just the type. See L04.

The heisenbug flaky verification. Passes on rerun, fails at random. The culprit is almost always shared mutable state across interactions or an unfrozen clock. Corner it by forcing interaction isolation: a hard beforeEach reset to a known empty state before every single interaction, and a frozen/injected clock for anything time dependent. If it stabilizes, a leaky state handler was the cause. The staff tell: flakiness that correlates with interaction order is state leakage; flakiness that correlates with time of day is an unfrozen clock.

The stale verification phantom. The broker shows green, the integration is broken, and everyone's confused because "the tests pass." The bug is that the green result verifies an old pact; the consumer's live expectation is newer and was never checked against the current provider. Corner it by comparing the pact version the green result was recorded against with the pact version the consumer is actually publishing now. When they differ, the green is a ghost. The permanent fix is broker webhooks that re verify on every new pact, otherwise this recurs forever.

The deploy order race. Both sides green, integration broken, and it "worked in staging." Two independently valid versions were deployed in an order that violated a compatibility direction, the provider dropped an old shape response before the last old consumer was gone, or a consumer started requiring a field before the supplying provider shipped. Corner it by reconstructing the deploy timeline from the broker's environment records, not the code. The tell is that rolling either side back individually fixes it, proof the fault is the sequence, not either artifact. The fix lives in gating both sides and, structurally, in the expand contract discipline of L03.

The invisible async subscriber. An event schema evolves, the registry passes it as compatible, and something breaks downstream that nobody knew was listening. Corner it by treating "who consumes this topic" as an unknown to be discovered, not assumed, trace actual topic consumption from the broker/registry's client records or the message system's consumer group metadata, because on an event boundary the contract's other party is anonymous by default. This is the structural gap L09 exists to name.

False trails.

Symptoms in this domain that reliably send people at the wrong cause:
"The pact is red, so the provider broke." Not necessarily, a consumer that over recorded turns a harmless provider change into a red. Always establish which side moved before assigning blame. Red is a claim of disagreement, not a verdict on who's wrong.
"The schema diff is clean, so we're safe." Shape clean says nothing about meaning or usage. A semantic drift passes every structural check, and a "breaking" diff to a field no live consumer reads is a false alarm. The diff tests structure, never significance.
" said yes, so the broker was wrong." The broker faithfully answered the question it was asked; the fault is almost always that it was told something false, an unrecorded manual deploy, a rollback nobody logged. Suspect the deploy recording discipline before you suspect the gate logic.
"It's flaky, so it's a Pact bug." Framework flakiness is rare; harness non determinism is common. Leaky state and unfrozen clocks masquerade as tool instability. The tool is almost never the problem.
"It passes locally, so CI is misconfigured." Sometimes, but the local green/CI red gap far more often reveals a real environmental dependency your local run happened to satisfy (a migration, a seed, a timezone). Treat the gap as a finding about hidden dependencies, not a CI annoyance to wave away.
"Verification passed, so it's safe to deploy." Verification proves this provider commit satisfies this pact version. It does not account for everything else currently live. That's a question, and conflating the two is how a green verification precedes a broken deploy.

When to stop debugging.

The staff move is knowing when root causing is the wrong use of the next thirty minutes. Contract testing failures often gate deploys or, worse, are already causing a production integration break, and in those cases stability comes first, understanding second.

Rollback first triggers. If a bad provider version is already deployed and breaking live consumers, roll the provider back before you diagnose, the broker's environment history tells you the last known good version, and reverting to it is faster and safer than a forward fix under pressure. Contract testing's whole point is that you have a recorded last good state to return to; use it. Root cause on the restored safe system, not the burning one.

Mitigate first triggers. If a red contract gate is blocking a deploy you're confident is actually safe (you've confirmed the red is an over recorded pact or a stale verification), the mitigation is to fix the pact or the verification, not to bypass the gate, never disable the check to ship. A staff engineer treats "disable the contract test to unblock" as the one move that's almost always wrong, because it silently removes the protection for every future deploy, not just this one.

Preserve evidence while you stabilize. Before rolling back or fixing forward, capture the exact broker state that produced the wrong answer: the verification result IDs, the consumer and provider versions, the environment records, and the failing verifier diff. The broker's history is your black box, pull the relevant records before a new deploy overwrites the environment view, because once you record the rollback, the broker's picture of "what was live during the incident" is gone. The rollback fixes production; the captured broker matrix is what lets you actually find the deploy order or stale verification root cause afterward, calmly.

The judgment line. Keep root causing while the failure is contained to CI and nobody's paged. The moment it's a live integration break, flip to stabilize then diagnose, restore the last broker verified good pair, preserve the matrix, and do the forensics on a system that's no longer bleeding. Contract testing is unusually kind here: because "compatible" is a recorded fact, "the last safe state" is a thing you can actually name and return to, which is a luxury most debugging doesn't get.

See also./tools.md, the instruments referenced throughout this playbook./concepts.md, the concepts ladder these failures are failures of./lessons/L03 compatibility two directions deploy order.md, the deploy order race in full./lessons/L06 provider verification.md, provider verification and the state handler bugs./lessons/L08 the broker and can i deploy.md, the broker, the gate, and how they lie when starved of data./testing in ci/ index.md, the CI gating context where local green/CI red gaps live./microservices/ index.md, the deployment independence that makes deploy order bugs possible


Part 16. Tools.

Contract Testing: Tools, The Staff Engineer's Instrument Panel.
The instruments that turn "we think these two services still agree" into a machine checked fact, what each one answers, how a staff engineer actually drives it, and the question it can never answer.

Contract testing is unusual among testing disciplines: the interesting failures live between two codebases that no single test suite owns, and the truth you're chasing is distributed across a broker, a schema, and whatever's actually deployed right now. So the toolbox isn't one test runner, it's a small constellation of instruments, each answering a different slice of "are these two things still compatible, and is it safe to move." Knowing which one to reach for under pressure is most of the job.

This page assumes the vocabulary from the concepts ladder and the dictionary, pact files, provider states, backward/forward compatibility, the broker. If a term here feels thin, that's where it's defined in full.

The toolbox at a glance.

Core tools, deeply.

Pact (the consumer test + provider verifier).

What it is. Pact is two halves of one framework. On the consumer side it intercepts the calls your real client code makes against a mock provider and records them as a pact file, the literal request/response pairs, plus matching rules (this field is a number, this array is any length). On the provider side, the verifier replays each recorded interaction against your real running application and diffs the real response against the recorded expectation., Pact4J, and PactNet are language bindings over the same shared specification, so a JavaScript consumer and a Java provider interoperate through the same pact file.

How a staff engineer actually uses it. The tutorial teaches you to write a consumer test and feel clever. The staff move is to treat the pact as the minimum you depend on, not a mirror of the API. You deliberately record only the fields your consumer reads and the interactions it actually makes, because every field you record is a field you've now made the provider responsible for keeping forever. Over recording turns a tolerant reader into a brittle one and drags the provider into breaking on changes your consumer never cared about. You also lean hard on matching rules instead of literal values: match price as a number, not as, or your pact fails every time the provider's test fixture drifts by a cent, teaching everyone to ignore red.

One power move. Wire the provider verifier as a fast local npm/gradle/go task ( or equivalent) pointed at the developer's own running instance, so a provider engineer can find out they broke in two seconds at their desk, before they push, before CI, before it's anyone else's problem. The gate lives in CI; the feedback should live on the laptop.

Its blind spot. Pact verifies shape and the specific behaviors a consumer recorded. It says nothing about behaviors nobody recorded, ordering guarantees, idempotency, rate limits, the side effect that a POST actually charged a card, or whether latency tripled. A green pact is "the provider returns what this consumer's data reading code expects," not "the integration is correct." Semantics that live outside the request/response shape (see L04) are simply out of frame.

Pact Broker / PactFlow (the memory).

What it is. The broker is the coordination substrate, a service that stores published pacts and verification results, tags them by branch and environment, and exposes the graph of who verified what. PactFlow is the hosted commercial version with extra governance features; a self hosted Pact Broker is the open source core. Without it, verification is a local pass/fail with no memory, and you're back to hoping.

How a staff engineer actually uses it. The broker is not a dashboard you look at, it's the system of record that deploys query. The staff framing is: the broker is where "compatible" stops being a belief in someone's head and becomes a queryable fact keyed by environment. You make sure every consumer publishes its pact tagged with its git branch, every provider publishes its verification result with its git SHA, and every deploy records itself to the broker so the environment view reflects reality. The broker is only as trustworthy as the deploy recording discipline behind it; a broker that doesn't know what's actually in production gives confidently wrong answers.

One power move. Configure broker webhooks so that when a consumer publishes a new pact, the provider's verification pipeline fires automatically, even though the provider's code didn't change. This closes the gap where a consumer adds a new expectation and nobody re checks the provider against it until the next unrelated provider PR, weeks later.

Its blind spot. The broker only knows what you tell it. It cannot see a service someone deployed by hand outside the pipeline, a consumer that talks to the provider without a pact, or a version that was rolled back manually without recording it. Its picture of "what's live" is a reported picture, and every unreported deploy is a lie it will repeat with total confidence into a answer.

(the gate).

What it is. A CLI check, run against the broker, that answers one precise question: given the versions of everything currently deployed to the target environment, is this specific version of my service verified compatible with all of them? It returns pass/fail and a table of the pairs it checked. It's the mechanism that replaces "deploy to shared staging and pray" with a deterministic pre deploy assertion.

How a staff engineer actually uses it. As a blocking step in the pipeline, positioned immediately before promotion, with the environment named explicitly (, in Pact's CLI terms). The staff nuance is understanding what a pass and a no data both mean: a pass means every relevant pair was checked and matched; a "no verification results" answer is not a pass, it means the broker has never been told these two versions are compatible, and treating that as green is how you ship a break. Fail closed on missing data, never open.

One power move. Gate not just the provider's deploy but the consumer's deploy too. Teams reflexively gate the provider ("don't ship a server that breaks a client") and forget the symmetric case: a consumer that starts depending on a new field can't safely go live until a provider version that supplies it is actually deployed. Running on both sides catches the deploy order trap from L03.

Its blind spot. It answers "is this pair verified compatible," which is only as good as your verification coverage. If a consumer under recorded its pact, will happily green light a deploy that breaks the un recorded behavior. It's a coordination gate, not a correctness oracle, it trusts the pacts completely.

Schema diff linters (openapi diff, graphql inspector).

What it is. Tools that mechanically diff two versions of a schema artifact and classify each change against the breaking/non breaking taxonomy from L02. handles OpenAPI, handles Protobuf, handles GraphQL SDL. They encode the rules ("removing a field is breaking; adding an optional one is not") so a machine flags violations before a human reviews the PR.

How a staff engineer actually uses it. As the cheap fast gate that runs before the expensive one. Pact verification needs a running app, a database, provider states, it's heavy. A schema diff runs in seconds against two files. The staff move is to run the linter first on every schema touching PR so obvious breaks (someone deleted a field, tightened a type, made an optional field required) die instantly with a clear message, and the heavyweight consumer driven verification is reserved for catching what a static diff can't, namely, which consumers actually depend on the thing that changed.

One power move. Configure the linter to diff against the schema version currently deployed in production, not against the previous git commit. Diffing against tells you what this PR changed; diffing against what's live tells you what's actually dangerous to ship, which is a different and more useful question when multiple PRs are in flight.

Its blind spot. A schema diff is consumer blind. It can tell you a field was removed; it cannot tell you whether any live consumer reads that field. It will flag a "breaking" change to a field nobody uses (safe in reality) and cannot flag a semantic break that keeps the shape identical (a field that now means cents instead of dollars, see the false trails in debug.md). Shape, not usage; structure, not meaning.

Schema registry (Confluent Schema Registry + Avro/Protobuf).

What it is. For async/event boundaries there's no synchronous request to intercept, so Pact's model doesn't fit cleanly. A schema registry stores and versions the schemas attached to message topics and enforces a compatibility mode (backward, forward, or full) on producers and consumers at publish/read time. Avro and Protobuf are the usual on the wire formats; the registry is the gatekeeper that rejects an incompatible schema evolution before it can poison a topic.

How a staff engineer actually uses it. The critical decision is choosing the compatibility mode per topic deliberately, because it encodes who is allowed to deploy first. BACKWARD compatibility (new schema can read old data) lets consumers upgrade before producers; FORWARD (old schema can read new data) lets producers move first; FULL demands both. Picking the mode is really picking your deploy order freedom, which is the L03 idea wearing event shaped clothes. See L09 for the full async treatment.

One power move. Set the topic's compatibility mode to match the actual population of subscribers and fail the producer's build when it tries to register an incompatible schema, so the break is caught at the producer's CI, not scattered across every consumer's dead letter queue hours later when the poison message lands.

Its blind spot. The registry enforces schema shape compatibility, but on an event boundary it fundamentally does not know who is subscribed. A synchronous consumer driven contract records a specific consumer's needs; a registry just guards the schema against an anonymous, open ended set of readers. It cannot tell you that the analytics team quietly started consuming your topic last quarter and depends on a field you're about to drop.

The provider state harness (seed / stub / freeze).

What it is. Not one tool but a category: the setup machinery that puts the real provider into the precondition a recorded interaction assumes. Direct test database seeding for data existence states, network boundary stubbing (WireMock, nock, MSW) for downstream service states, and a controllable clock (fake timers) for time dependent states. This is the layer L06 shows in depth.

How a staff engineer actually uses it. They match the mechanism to the state and refuse the shortcut. A data state seeds the real persistence layer the app queries, not an in memory flag the handler sets and the app never reads, the number one way teams fake themselves into a false pass. A downstream dependency state is stubbed at the network boundary so verification stays hermetic. A time dependent state freezes the clock, because "subscription renewed in the last 24h" is a coin flip otherwise and forgetting it is the top cause of flaky verification.

One power move. Treat the provider state registry as a shared, owned artifact the moment you have a second consumer. Parameterize states  instead of letting literal strings multiply, and give the registry an owner, because unmanaged, it sprawls into the thing teams quietly disable rather than untangle, which is the seed of the governance problem in L10.

Its blind spot. A state handler proves the provider behaves correctly for the precondition you constructed. If your construction is subtly unrealistic, a seeded row that a real production write would never produce, you can verify green against a state that can't actually occur, and the bug hides in the gap between your fixture and reality.

Choosing under pressure.

"A consumer's PR is red, the verifier says the provider doesn't honor its pact." Read the verifier's diff first; it names the exact interaction and JSON path. Do not touch the provider yet. Decide whether the consumer recorded something it doesn't actually need (fix the over strict pact) or whether the provider genuinely changed (that's a real break, escalate to a deploy order decision). The instrument that answers "is this a real break" is the diff itself, it's already telling you.

"Someone touched an OpenAPI/proto/SDL file." Schema diff linter first, always, it's seconds and catches the obvious. If it's clean, that only means the shape is compatible; you still need Pact verification to learn whether a live consumer depends on the specific thing that changed. Fast gate, then the real one.

"We're about to deploy and want to know if it's safe." against the target environment, fail closed on missing data. Not staging, not a smoke test, not vibes, the broker already knows what's live and what's verified. If it says no data, that's a no, not a maybe.

"It's an event/message boundary, not an HTTP call." Schema registry with a deliberately chosen compatibility mode, not Pact, there's no request to intercept. The question shifts from "does the provider honor this consumer" to "is this schema evolution compatible with what any subscriber could already be reading," and the registry is the tool built for that shape. L09 is the map.

Setup that pays rent.

The staff instinct: the incident is not the time to add the instrument. Everything below is configured before you need it, so that when a break happens the tooling is already answering.
A broker that knows what's actually deployed. A broker nobody records deploys into is a broker that lies. Wire deploy recording into the pipeline on day one, every promotion records the version to its environment, so 's picture of production is real, not aspirational. This is the single highest leverage piece of setup; without it every downstream answer is guesswork.
as a blocking gate, failing closed. Add it to the pipeline before you have your first cross team break, configured so that missing verification data blocks the deploy rather than waving it through. Retrofitting a gate after a bad deploy is how you learn to fail closed the expensive way.
Schema diff linting on every schema PR. The cheap gate belongs in CI from the first schema commit, diffing against what's live in production. It costs seconds and it stops the embarrassing class of break (deleted field, tightened type) before the heavy machinery ever runs.
Broker webhooks for re verification. Configure them early so a new pact from any consumer automatically re triggers provider verification. Without this, verification silently goes stale the moment a consumer adds an expectation between provider changes, and staleness is invisible until it isn't.
A parameterized, owned provider state registry. Before the second consumer arrives, decide the naming convention (lowercase, present tense, parameterized) and name an owner. State handler sprawl is not a big bang failure; it's the slow accretion that makes the suite un runnable, and the cheapest time to prevent it is when there's only one consumer to set the pattern.
A local fast verify path for provider developers. Expose the verifier as a one command local task pointed at the developer's own instance, established as the norm before the team's muscle memory forms around "push and wait for CI." Feedback that arrives in seconds at the desk is what makes the whole discipline feel like a help instead of a tax.
Explicit per topic compatibility modes on every event stream. For async boundaries, set the registry's compatibility mode consciously at topic creation, it encodes deploy order freedom, and the default is rarely the one you'd choose on purpose.

See also./concepts.md, the concepts ladder these tools operationalize./debug.md, the debugging playbook for when these instruments disagree with reality./lessons/L06 provider verification.md, the verifier and provider state harness in full./lessons/L08 the broker and can i deploy.md, the broker and the deploy gate, deep./testing in ci/ index.md, the CI gating mechanics these tools plug into./microservices/ index.md, the deployment independence that makes these tools necessary at all


Part 17. Dictionary.

Contract Testing, Consumer Driven Contracts & API Compatibility, Dictionary.

Every term used across the ten rungs of this guide, defined in plain English.

Backward compatibility: A new provider version doesn't break existing consumers still running old code, old consumer code can call the new provider version without modification. It's the compatibility direction that lets a provider deploy ahead of its consumers.

Bounded context (integration boundary): A boundary around a domain model where terms and rules have one consistent meaning; crossing it into another team's or service's model is exactly where an implicit contract needs to become explicit. Contract testing targets these boundaries specifically, not internal module seams.

Breaking change: A change to shape or behavior that at least one real consumer's existing code cannot tolerate, a field removal, a type change, a newly required field, a renamed field, or a changed status code the consumer actually depends on. Whether a change is breaking is defined by real consumer usage, not by provider intent.

Breaking change linter (openapi diff / buf breaking / graphql inspector): A tool that diffs two versions of a schema and flags changes that violate compatibility rules, run automatically in CI. It automates the taxonomy of breaking vs. non breaking so violations are caught by a machine before a human notices.

Can i deploy: A CI check, usually run against a contract broker, that answers "is this version of my service safe to deploy given the currently deployed versions of everything it talks to?" It blocks a deploy when the target version pair hasn't been verified compatible.

Consumer driven contract (CDC): A contract whose source of truth is the consumer's actual usage of a provider, recorded from real consumer code, rather than a hand written provider spec. It inverts the traditional model so the provider verifies against what consumers really call, not what someone assumed they'd call.

Consumer version selector / deployment tag: A label (often a git branch, environment name, or version tag) attached to a recorded contract or a deployment, used by the broker and can i deploy to determine which consumer and provider versions are currently compatible in which environment.

Contract broker: Coordination infrastructure (e.g., a self hosted Pact Broker) that stores published contracts and verification results, tags them by environment, and answers can i deploy queries. It replaces a shared staging environment as the place compatibility is proven.

Contract test: A test that verifies two independently deployed components agree on their interface, sitting deliberately between integration and end to end tests in the suite's topology. It catches integration breakage without requiring both sides to be deployed and running together.

Deprecation window / sunset header: A published time period and, often, an HTTP header signaling that a field, endpoint, or event schema is going away, giving every known consumer a deadline to migrate before the old shape is removed.

Expand contract pattern: A three step migration sequence, expand (add the new shape alongside the old), migrate (move consumers to the new shape one at a time), contract (remove the old shape), that keeps every intermediate deploy state compatible for a rolling, multi consumer change.

Forward compatibility: An old provider version, or an old consumer, can safely handle data produced by a newer version, code written today keeps working when it later encounters payloads shaped by a newer schema. It's the direction that lets a schema evolve ahead of every reader understanding the new fields.

Non breaking (backward compatible) change: A change that every existing consumer's code continues to work against unmodified, an added optional field, a widened enum, a newly tolerated extra value. Safe to ship without coordinating a lockstep consumer deploy.

Pact / pact file: Pact is the most widely used consumer driven contract testing framework; a pact file is the JSON artifact it generates from a consumer test, recording the exact requests a consumer makes and the responses it expects, later replayed against the real provider in verification.

Provider state: A named precondition ("user 123 exists", "cart is empty") that a provider verification test sets up on the real provider before replaying a consumer's recorded interaction, so the interaction is checked against realistic data rather than an empty database.

Provider verification: Running a consumer's recorded contract expectations against the real provider codebase, not a mock of it, in CI, using provider states, so a violation is caught before either side deploys.

Schema artifact (OpenAPI / JSON Schema / protobuf / GraphQL SDL): A formal, machine readable document describing the shape of an API or message, its fields, types, and required vs optional structure, serving as the shared source of truth for that shape, though not for the behavior around it.

Schema registry (e.g., Confluent/Avro): A service that stores and versions the schemas used on message/event topics, enforcing compatibility rules on producers and consumers who publish or read from those topics, since there's no synchronous request to intercept the way Pact intercepts an HTTP call.

Schema versioning: A deliberate scheme (e.g., embedding a version in the URL, header, or schema itself) for evolving a schema over time while making clear which version is in play, distinct from semver, which versions the API as a whole.

Semantic versioning (semver) for APIs: Encoding compatibility intent in a version number, a major bump for breaking changes, minor for backward compatible additions, patch for fixes, and enforcing that convention so a version number alone signals whether an upgrade is safe.

Shared staging deploy standoff: The failure mode where multiple teams contend for one shared staging environment to prove their changes work together, creating a bottleneck and false confidence since only one combination of versions can be tested at a time. Contract tests solve this by letting each side verify compatibility independently, without a shared environment.

Tolerant reader: A consumer implementation that only reads the fields it actually needs and ignores unknown or additional fields, so it survives non breaking provider changes automatically instead of breaking on any shape it doesn't recognize.


Part 18. Design.

Design Spec, Contract Testing, Consumer Driven Contracts & API Compatibility.

Source: cluster: testing

Scope: consumer driven contracts (Pact), provider verification, schema/contract compatibility, backward/forward compatibility, breaking change detection across service boundaries.

Concepts ladder (12 rungs becomes mapped to 10 lessons).
Implicit contracts
Breaking vs. non breaking changes
Backward and forward compatibility
Schema as the contract artifact
Consumer driven contracts (CDC)
Provider verification
Contract tests in the test topology
The contract broker and can i deploy
Automated breaking change detection
Async and event contract testing
The expand contract pattern and multi consumer deprecation
Org wide contract governance

Lessons (10).

Rubric dimensions (12).
Recognizing implicit contracts at integration points you didn't design
Classifying a change as breaking, non breaking, or "depends on the consumer"
Reasoning about backward/forward compatibility and safe deploy ordering
Writing and versioning formal schemas, and naming what they can't capture
Writing consumer driven contract tests grounded in real consumer code
Running provider verification against real, not mocked, provider behavior
Placing contract tests correctly within a suite's overall test topology
Operating a contract broker and can i deploy deployment gating
Automating breaking change detection as a CI gate
Extending contract testing to async/event boundaries and many consumers at once
Sequencing multi consumer migrations with the expand contract pattern and a deprecation policy
Setting org wide contract ownership, governance, and the economic case for it

Dictionary terms (22).

Consumer driven contract (CDC), Pact / pact file, Provider verification, Provider state, Contract broker, Can i deploy, Breaking change, Non breaking (backward compatible) change, Backward compatibility, Forward compatibility, Schema versioning, Semantic versioning (semver) for APIs, Schema artifact (OpenAPI / JSON Schema / protobuf / GraphQL SDL), Expand contract pattern, Deprecation window / sunset header, Schema registry (e.g., Confluent/Avro), Tolerant reader, Shared staging deploy standoff, Breaking change linter (openapi diff / buf breaking / graphql inspector), Contract test, Consumer version selector / deployment tag, Bounded context (integration boundary).

Existing guide crosslinks (12).

testing strategy, integration e2e testing, microservices, api design, api design beyond rest, distributed systems, message queues, cicd pipelines, release management, domain driven design, testing in ci, writing good tests.

Missing concept guides.

None flagged.
