# L10 — The Architect: Testability by Construction Across the Org

*Set the org-wide conventions — injectable time/network/randomness as a platform default, a CI policy for flaky-by-nature tests, and a chaos/DST program — so every team inherits testable async/distributed code instead of relearning L01-L09 from an outage.*

## Intuition

Every lesson before this one assumed something you don't actually get for free: that the code in front of you *can* be tested the way the lesson describes. L02 assumed you can inject a clock. L04 and L06 assumed you can swap in a fake broker or a fault-injecting proxy instead of the real network. L08 assumed the whole system was built against a substrate that can be seeded and replayed. None of that is true by default. It's only true if someone, earlier, made time, network, identity, and randomness into seams — explicit, swappable dependencies — instead of ambient global calls sprinkled through the codebase.

Here's the failure mode this lesson exists to prevent: a strong engineer reads L01 through L09, gets excited, goes to add a virtual-clock test to a service, and discovers the retry loop calls `time.Now()` directly forty-three times across six files, none of them behind an interface. Retrofitting a clock seam into code that was never built with one is a multi-day refactor with regression risk, not an afternoon. Multiply that by every service in the org and you get the actual steady state most companies live in: these techniques are known, maybe even taught in a wiki page somewhere, and almost nobody uses them, because the *cost of adopting them* is paid one service at a time, after the fact, usually only once that service has already caused an incident. The org relearns L01-L09 the hard way, service by service, outage by outage, instead of once.

The fix isn't "write better lessons" — you're reading the better lesson. The fix is architectural and organizational: make the seams a platform default that new services get for free from day one (testability by construction), make CI able to tell the difference between a test that's flaky because concurrency is genuinely probabilistic and a test that's flaky because someone wrote a bug (the flaky-by-nature CI policy), run a standing program that actually exercises faults instead of only theorizing about them (the org-wide fault-injection program), and give a new engineer a fast, repeatable procedure for the moment they open a "failed once, can't reproduce" ticket (the heisenbug triage playbook). This lesson is the org chart and the checklist for making the other nine lessons the default instead of the exception.

## What's actually happening

**Retrofitting is a cost curve, not a fixed cost.** The cost of adding a clock/network/randomness seam to a piece of code grows with how much other code already depends on its *absence* — how many call sites, how many tests already implicitly assume real time, how many downstream services assume its IDs are real UUIDs generated a particular way. Day zero, a seam is a five-line interface and a constructor argument. Two years and forty engineers later, it's a migration with a deprecation cycle. Nobody schedules "go back and make service X testable" as its own project — it only happens reactively, after an incident makes the lack of testability visible and expensive. Testability-by-construction is the practice of paying the (small) cost at day zero, as a platform default, so it never compounds.

**The four seams that belong in the platform, not the feature.** Every lesson in this guide leaned on one of these. If they live in a shared platform library that new services import by default, every team inherits L01-L09's tooling without having to rediscover it:

| Seam | What it replaces | Enables | Retrofit cost if skipped |
|---|---|---|---|
| Injectable clock | `time.Now()` / `Date.now()` / `System.currentTimeMillis()` called directly | L02 virtual clocks, L05 timestamp-based conflict tests | High — call sites scattered everywhere; timestamps often persisted, so behavior changes ripple into storage format |
| Injectable network client | HTTP/gRPC/broker clients constructed inline, no seam to intercept | L04 fault-injecting fake brokers, L06 network fault injection, L07 realtime harnesses | Medium-high — usually contained to a client layer, but "usually" hides the services that didn't contain it |
| Injectable ID/UUID generator | `uuid.New()` called directly at the point of use | Deterministic test fixtures, L08 seeded reproducibility (a DST run needs IDs to be a function of the seed, not of wall-clock entropy) | Medium — IDs often leak into logs, URLs, and other services' assumptions before anyone notices they're non-deterministic |
| Injectable random source | `rand.Intn()` / `Math.random()` called directly (load-balancer jitter, tie-breaks, sampling) | L03 stress-test reproducibility, L08 deterministic simulation, L09 seeded fault schedules | Medium — same shape as the clock problem, smaller blast radius per call site |

The common thread: none of these are exotic. Each is "don't call the ambient global directly, take an interface in your constructor." The entire retrofit-cost problem exists because that one habit wasn't the *default* on day one — it was left to individual engineer discipline, which is inconsistent across forty teams by construction.

**Flaky-by-nature vs. flaky-by-bug is a classification problem CI has to make correctly, or the whole discipline collapses.** L01's core claim is that some tests are *supposed* to be probabilistic — a soak test that provokes a race 1-in-200 runs (L03), a convergence test with a generous bounded-poll timeout (L05), a DST run exploring a large seed space (L08) are all, by design, not going to pass 100.000% of the time under every condition. If your CI treats every intermittent failure identically — "flaky, retry it, move on" — you get two failure modes at once: real bugs hide behind a blanket "it's just flaky" shrug, and the deliberately-probabilistic tests get quietly disabled by an engineer under deadline pressure because nobody distinguished them from noise. The org needs a policy that tells these apart mechanically, not by vibes:

| Signal | Flaky-by-nature (expected) | Flaky-by-bug (a defect) |
|---|---|---|
| Failure rate under repeated runs | Stable, low, roughly matches a known probability (e.g., "hits the race window ~0.5% of runs" — see L01's inventory) | Correlates with recent code changes, load, or environment — often trending upward |
| Reproducible with the recorded seed? | Yes — same seed, same schedule, same outcome (L03/L08) | Often no — if it doesn't reproduce with its own seed, that's itself the bug (nondeterminism outside the injected seams — see the heisenbug playbook below) |
| Does it test a documented probabilistic guarantee? | Yes — convergence-within-bound, race-provocation-rate, DST fault coverage | No — it's asserting a should-be-deterministic outcome |
| Owner can explain *why* it's probabilistic | Yes, in one sentence, citing the mechanism | No, or the explanation is "it's always been like that" |
| Correct CI action | Run in the flaky-by-nature lane: seed-replay on failure, statistical pass threshold, no auto-retry-and-ignore | Quarantine, ticket, fix-or-delete on an SLA |

This table is the actual decision tool a CI bot or a human triager applies to a red build — it's the operational form of the sampling-vs-proof idea from L01, turned into a policy the org can automate.

**Fault injection has to be a program, not a one-time initiative.** A single "chaos day" run once, written up, and never repeated tells you about the system as it existed on that day. Services change weekly; the fault-tolerance behavior that was correct in March silently regresses by June because nobody re-verified it. The techniques in L06 (network fault injection in CI) and L08 (deterministic simulation testing) are *tools*; the org-wide fault-injection program is the *cadence and ownership* that keeps those tools pointed at production-shaped systems on a schedule, with a name attached to the results and a documented blast-radius limit so the exercise doesn't itself cause the outage it's trying to prevent.

**Heisenbugs need a triage playbook because the instinct under pressure is exactly wrong.** L01 explained the mechanism: observation perturbs timing, which shifts which interleaving gets sampled, which makes bugs look like they "fixed themselves" when they didn't. Under on-call pressure, a new engineer's first instinct is almost always to add a `console.log`, re-run, see it pass, and close the ticket — which is precisely the move most likely to hide the bug rather than confirm its absence. A playbook exists to override that instinct with a checklist that doesn't depend on the engineer already having internalized L01-L09.

## The workflow

Rolling out testability-by-construction across an org is itself a project with phases — it does not happen by memo.

1. **Audit the current seam coverage.** Grep the codebase (or use static analysis) for direct calls to `time.Now()`/`Date.now()`, direct client construction (`new http.Client()`, `grpc.Dial()` outside a factory), direct `uuid.New()`/`rand.*` calls, outside of an approved platform package. This produces a service-by-service score, not a pass/fail — it's the baseline you're improving against, and it tells you which services are cheapest to convert first (fewest call sites) so early wins are visible.
2. **Build the four seams as a platform library**, not as a convention documented in a wiki page that nobody reads. A library that ships `platform.Clock`, `platform.NetworkClient`, `platform.IDGenerator`, `platform.RandomSource` interfaces plus real and fake implementations, with the fake implementations wired to the service-scaffolding template so a brand-new service gets them by default and has to *opt out* deliberately rather than opt in.
3. **Add enforcement, not just availability.** A library nobody is required to use gets used by the three teams that already agreed with you. Add a lint rule or static-analysis check that fails CI on a direct call to the banned globals outside the platform package itself, with an explicit, logged exception list for the services still mid-migration (see step 5) so the rule can ship without requiring the whole org to convert simultaneously.
4. **Define and publish the flaky-by-nature CI policy** (the decision table above, formalized) plus the tooling to act on it automatically: seed capture on every stress/soak/DST-style test failure, a quarantine label with an SLA, and a dashboard that separates the flaky-by-nature failure rate (expected to be nonzero, tracked as a trend) from the flaky-by-bug quarantine backlog (expected to trend toward zero).
5. **Migrate existing services incrementally, prioritized by incident history, not by codebase size.** A service that has already caused a heisenbug-shaped incident is the one to convert first, because you have concrete proof the seam gap has already cost real time; use the lint-exception list from step 3 as the literal migration tracker — the list only ever shrinks.
6. **Stand up the fault-injection/DST program with a named owner and a cadence**, not an ad hoc "let's chaos-test sometime." Typically a platform/reliability team owns the tooling and schedule; each service team owns responding to findings against their own service within an agreed window. Publish the cadence (see the artifact below) so it's a calendar commitment, not a favor someone does when they have spare time.
7. **Write the heisenbug triage playbook and put it where a paged engineer will actually find it** — linked from the on-call runbook and the "flaky test" issue template, not buried in a design doc. Test it by having someone who did *not* write it triage a real historical heisenbug ticket using only the playbook, and fix whatever step they got stuck on.
8. **Review adoption quarterly, not once.** Track the seam-coverage score from step 1 over time, the flaky-by-bug quarantine backlog size, and the fault-injection program's finding-to-fix latency. Testability-by-construction that isn't remeasured decays the same way any other unmonitored engineering standard does — new services get added by new teams who never saw the memo.

## Produce the artifact

The artifact is the org-level charter itself: a document with four parts, each concrete enough that a new engineer or a new service can act on it without a meeting. Below is a worked charter — trim the specifics to your stack, keep the shape.

### Part 1 — Platform conventions: the four seams

```go
// platform/clock.go — the only sanctioned way to read "now" or set a timer.
// Services import this; nothing outside this package calls time.Now() directly.
type Clock interface {
    Now() time.Time
    After(d time.Duration) <-chan time.Time
    NewTimer(d time.Duration) Timer
}

func RealClock() Clock          { return &realClock{} }        // production default
func FakeClock(start time.Time) *FakeClockImpl { ... }          // test default, advanceable per L02

// platform/network.go — the only sanctioned way to construct an outbound client.
type NetworkClient interface {
    Do(ctx context.Context, req Request) (Response, error)
}

func RealNetworkClient(cfg Config) NetworkClient { ... }
func FaultInjectingClient(inner NetworkClient, faults FaultSchedule) NetworkClient { ... } // wraps real or fake, per L06

// platform/idgen.go — the only sanctioned way to mint an entity ID.
type IDGenerator interface {
    NewID() string
}

func RealIDGenerator() IDGenerator            { return uuidGenerator{} }
func SeededIDGenerator(seed int64) IDGenerator { ... } // deterministic given a seed, required for L08 DST runs

// platform/random.go — the only sanctioned way to draw randomness
// (load-balancer jitter, tie-breaks, sampling decisions).
type RandomSource interface {
    Float64() float64
    Intn(n int) int
}

func RealRandomSource() RandomSource             { return cryptoBackedSource{} }
func SeededRandomSource(seed int64) RandomSource { return rand.New(rand.NewSource(seed)) }
```

The enforcement rule that makes this a convention instead of a suggestion, wired into CI as a required check:

```yaml
# .lint/no-naked-globals.yml
rule: no-direct-time-network-random-calls
banned-symbols:
  - time.Now
  - time.After
  - uuid.New
  - rand.Intn
  - rand.Float64
  - http.DefaultClient
allowed-in:
  - platform/**            # the seam implementations themselves
exceptions-file: .lint/legacy-exceptions.yml   # migration tracker — see workflow step 5; shrinks only
severity: error
```

### Part 2 — CI stability gate and quarantine policy

```yaml
# ci/stability-policy.yml
lanes:
  deterministic:
    # ordinary unit/integration tests — zero tolerance for intermittent failure
    retry_on_failure: false
    failure_action: block_merge

  flaky_by_nature:
    # race-provocation (L03), convergence (L05), realtime soak (L07),
    # DST runs (L08) — tests that are probabilistic BY DESIGN
    requires_seed_capture: true       # every run logs its seed; failures MUST log seed
    pass_threshold: "documented per test — e.g. 495/500 runs, see test's own header comment"
    on_failure:
      - replay_with_recorded_seed      # first response is always deterministic replay, never "just rerun"
      - if_seed_replay_reproduces: open_ticket_as_real_bug   # seed-reproducible == not noise, see triage playbook
      - if_seed_replay_does_not_reproduce: log_as_expected_variance  # within documented pass_threshold

quarantine:
  eligible_when: "failure is confirmed flaky-by-bug (not flaky-by-nature) and root cause is not yet fixed"
  requires: [ticket_link, owner, quarantine_reason]
  sla_days: 14
  escalation: "unresolved past SLA -> test is deleted, not left quarantined indefinitely"
  dashboard: quarantine-backlog-size tracked weekly, reviewed at the quarterly adoption review (workflow step 8)
```

The line that matters most in that policy: quarantine is a *deadline*, not a shelf. A quarantine list that only grows is a graveyard, not a safety valve — see Pitfalls.

### Part 3 — Chaos/DST program: cadence and ownership

| Activity | Cadence | Owner | Scope / blast radius |
|---|---|---|---|
| CI-layer network fault injection (L06) | Every PR, automatically | Service team (self-service, platform-provided tooling) | Integration-test environment only, never staging/prod |
| DST run against a service's core state machine (L08) | Weekly, scheduled | Service team; platform team maintains the harness | Fully simulated substrate — no real infra touched |
| Chaos day: real-infra fault injection in staging | Monthly | Platform/reliability team runs it; service teams observe and respond | Staging only, explicit blast-radius doc signed off before the run, kill-switch owner named |
| Production game day (partition, node kill, latency injection) | Quarterly | Platform/reliability team leads; service team on-call shadows | Production, off-peak window, pre-declared abort criteria, customer-facing status page primed |
| Linearizability/history-check audit (L09) on a critical-consistency service | Quarterly, rotating through services by risk tier | Platform team runs the checker; service team owns findings | Recorded histories from the chaos day/game day above — no extra load generated |

Every row has an owner by name in the real charter, not just by role — "the platform team" without an accountable individual is how a cadence quietly stops happening after the person who cared about it moves teams.

### Part 4 — One-page heisenbug triage playbook (onboarding doc)

```
YOU GOT PAGED / ASSIGNED A "FAILED ONCE, CAN'T REPRODUCE" TICKET. DO THIS, IN ORDER:

1. DO NOT add a log line and re-run as your first move. (L01: observation
   perturbs timing — a "fixed" repro after adding logging is usually a
   DIFFERENT interleaving, not a fixed bug.)

2. Check: does the failing test belong to the flaky-by-nature lane
   (Part 2 above)? If yes and it has a recorded seed, replay with that
   exact seed FIRST. A seed that reproduces the failure = real bug, skip
   to step 4. A seed that doesn't reproduce = within documented variance,
   log it, move on.

3. If it's NOT a flaky-by-nature test (i.e. it's supposed to be
   deterministic), the nondeterminism itself is the bug. Classify which
   of the six sources it is (L01's taxonomy): thread scheduling, network
   timing, clock skew, I/O completion order, randomness/IDs, or process
   lifecycle. This tells you which seam (Part 1) should have made this
   controllable and probably wasn't wired in yet.

4. Reproduce without perturbing timing: use a race detector (-race / TSan)
   or a scheduler-perturbing stress harness (L03) rather than print
   debugging. Run 50-500x under jitter, not once under a debugger.

5. Once reproduced, write the interleaving inventory row (L01's artifact
   shape) for the specific bad ordering before writing the fix — this
   is what lets code review verify you fixed the actual race, not just
   the symptom you happened to see.

6. Land the fix, then confirm it under the SAME provocation mechanism
   that reproduced the bug (step 4), not just "the original test passes
   now." A fix that only passes the original deterministic-looking test
   often just changed the timing odds, per step 1.

7. If the root seam was missing (step 3 found no clock/network/ID/random
   injection point), file the seam gap against Part 1's migration
   tracker (.lint/legacy-exceptions.yml) — don't just patch around it
   locally. The point of this program is that the NEXT engineer doesn't
   redo steps 1-6 on the same service.
```

## Pitfalls

- **Building the seam library and never enforcing it.** A `platform.Clock` interface that exists but that most services don't import is a documentation exercise, not an adopted convention. Without the lint/CI enforcement from workflow step 3, adoption plateaus at whichever teams happened to care, and the audit from step 1 never moves.
- **Quarantine becomes a graveyard.** Without the SLA-and-delete escalation in Part 2, quarantined tests accumulate indefinitely, the backlog dashboard becomes noise nobody looks at, and "quarantined" quietly comes to mean "permanently disabled," which defeats the entire point of distinguishing flaky-by-bug from flaky-by-nature in the first place.
- **Teams mislabel flaky-by-bug as flaky-by-nature to dodge the fix.** The classification table in "What's actually happening" only works if someone can be challenged on it — require the one-sentence mechanism explanation ("this test is flaky-by-nature *because* it's exercising a 0.5% race window we've inventoried, see L01") to be written down, not asserted. A label with no citation is a way to make a real bug disappear from the deterministic lane's zero-tolerance policy.
- **A mandate with no migration path for existing services.** Announcing "all services must use `platform.Clock` starting today" without the incremental migration tracker (the lint-exceptions file) either blocks every team's CI simultaneously or gets ignored because it's unenforceable at scale. The exceptions list is what makes the rule shippable on day one instead of theoretical.
- **Chaos/DST program without a declared blast radius.** A production game day run without an explicit scope document and a named kill-switch owner is how a fault-injection exercise becomes the outage it was meant to prevent. Every row in the cadence table needs its blast-radius line filled in before the first run, not improvised live.
- **A program that atrophies because it's too expensive to run at the stated cadence.** If the monthly chaos day requires two engineers' full day of prep every time, it will quietly slip to quarterly, then to "whenever we remember." Budget the program's actual operating cost (tooling, engineer-hours, on-call coverage) against the cadence you publish, or publish a cadence you can actually sustain.
- **Over-standardizing seams for teams that don't need them.** A three-person team building an internal batch script does not need the full platform seam library wired in from day one — testability-by-construction is a default for services in the async/distributed critical path, not a mandate applied uniformly regardless of blast radius. Scope the mandate to where L01-L09's techniques actually apply, or the platform team spends its credibility enforcing a rule that looks like bureaucracy in the cases where it doesn't pay for itself.
- **An onboarding playbook that's aspirational and untested.** A triage doc that was written once and never walked through by someone other than its author accumulates gaps at exactly the step where a real engineer would get stuck. Workflow step 7's requirement — have someone else triage a real historical ticket using only the doc — is what catches this before a paged engineer at 3am discovers it the hard way.
- **Treating this lesson's charter as a one-time deliverable.** Testability-by-construction, the CI policy, and the fault-injection cadence all decay without the quarterly review in workflow step 8 — new services onboard without the seams, the quarantine backlog creeps up, and the chaos program's finding-to-fix latency grows unnoticed until an incident forces a re-audit that could have been routine.

## Terms used

- **testability-by-construction** — the org-wide platform convention that injectable clock, network, ID-generator, and random-source seams are the default a new service gets from its scaffolding template, not a retrofit performed after an incident exposes their absence. The core idea this lesson operationalizes.
- **flaky-by-nature-ci-policy** — the CI classification and handling policy that distinguishes tests which are probabilistic by design (race-provocation, convergence, DST, realtime soak) from tests which are flaky due to an accidental defect, using seed-replay reproducibility and a documented pass threshold as the deciding signal, with different CI lanes and different actions for each.
- **org-wide-fault-injection-program** — the standing cadence-and-ownership structure (CI-layer injection on every PR, weekly DST runs, monthly staging chaos days, quarterly production game days, quarterly consistency audits) that keeps L06/L08/L09's techniques pointed at production-shaped systems on a schedule, rather than as one-off exercises.
- **heisenbug-triage-playbook** — the numbered, paged-engineer-facing procedure that overrides the instinct to "add a log line and re-run" with a sequence grounded in L01's observer-effect mechanism: classify the nondeterminism source, reproduce without perturbing timing, fix against the real interleaving, and feed seam gaps back into the migration tracker.
- **retrofit cost curve** — the observation that adding an injectable seam to code gets more expensive the longer that code has existed without one, because call sites, persisted data formats, and downstream assumptions accumulate around the seam's absence; the economic argument for why testability-by-construction has to be a day-zero default rather than a planned future cleanup.
- **stability gate** — the CI check that blocks merges based on test-lane policy: zero tolerance for the deterministic lane, a documented statistical pass threshold with mandatory seed-replay for the flaky-by-nature lane.
- **quarantine SLA** — the fixed window (e.g., 14 days) a flaky-by-bug test is allowed to sit disabled-with-a-ticket before automatic escalation to deletion, preventing quarantine from becoming a permanent, unmonitored graveyard.
- **blast radius** — the explicitly declared scope of a fault-injection exercise (which environment, which services, which abort criteria, who holds the kill switch) that must be signed off before a chaos day or game day runs, distinguishing deliberate fault injection from an accidental outage.
- **seed capture / seed-replay** — recording the seed that drove a probabilistic test's specific run so a failure can be deterministically replayed (per L03/L08) as the first triage step, instead of re-running blind and hoping to re-sample the same rare interleaving.

## Going deeper

This lesson is the capstone — it doesn't introduce a new testing technique so much as it makes the previous nine the default instead of the exception. Every sibling lesson is both a prerequisite (its technique is what the platform seams and the fault-injection program exist to make routine) and a "further reading" for the specific seam or policy area it deep-dives:

- [[./L01-sampling-not-proof.md]] — the sampling-vs-proof framing underlying the entire flaky-by-nature CI policy, and the interleaving-inventory habit the triage playbook's step 5 depends on.
- [[./L02-virtual-clocks.md]] — the clock seam this lesson's platform library formalizes as an org default; read it for the full advanceable-clock implementation this charter only sketches.
- [[./L03-provoking-races.md]] — the race-provocation and seed-replay mechanics that the CI stability-gate policy and the heisenbug playbook's step 4 both lean on directly.
- [[./L04-message-ordering-delivery.md]] — the fault-injecting fake broker pattern the network seam (Part 1) needs to support.
- [[./L05-eventual-consistency.md]] — a worked example of exactly the kind of documented, bounded probabilistic test the flaky-by-nature lane in Part 2 is built to accommodate.
- [[./L06-network-fault-injection.md]] — the CI-layer fault-injection technique that the org-wide program's every-PR row (Part 3) runs at scale, and the real-infra fault injection the chaos-day rows extend into staging.
- [[./L07-realtime-streaming-testing.md]] — another concrete flaky-by-nature test shape (seeded soak tests over simulated clients) the CI policy needs to classify correctly rather than lump in with ordinary flakiness.
- [[./L08-deterministic-simulation-testing.md]] — the seeded substrate that requires the ID-generator and random-source seams from Part 1 to be wired correctly; the weekly DST-run row in Part 3's cadence table is this lesson applied on a schedule.
- [[./L09-linearizability-verification.md]] — the history-based correctness check that the quarterly consistency-audit row in Part 3 runs against the chaos/game-day fault schedules.

Related guides in this corpus: [[../sre-reliability-engineering/_index.md]] for the production-facing half of the fault-injection program (game days, blast-radius discipline, and incident response this charter's Part 3 assumes already exists organizationally); [[../testing-in-ci/_index.md]] for the mechanics of wiring the stability-gate lanes and quarantine automation into a real CI pipeline; [[../testing-strategy/_index.md]] and [[../quality-assurance/_index.md]] for where this charter sits inside a broader org-level test strategy and QA program; [[../debugging/_index.md]] for general debugging technique the heisenbug playbook specializes for the async/distributed case; [[../distributed-systems/_index.md]] and [[../concurrency/_index.md]] for the underlying primitives every seam and every fault-injection technique in this guide ultimately targets.
