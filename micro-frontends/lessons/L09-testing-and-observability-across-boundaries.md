# L09: Testing and Observability Across Boundaries

> **Confidence in a system no one team fully owns**: isolation tests + contract tests + a thin integration smoke layer, plus cross-remote session correlation, error attribution, and graceful degradation.

**Tier:** Expert  ·  **Lesson handle:** A testing-and-observability plan for a multi-remote app: what is tested in isolation vs by contract vs by integration smoke test, plus how a session is correlated across remotes, how errors are attributed, and how a failed or slow remote degrades gracefully.

---

## Intuition

Picture a relay race run by four clubs. Each club has its own training facility, its own coaching staff, and its own schedule. When the meet comes, the clubs assemble on a single track, hand off a single baton, and the clock runs for the whole race — not per club.

Notice the asymmetry. Each runner trains mostly alone. The sprinter from Club A hammers starts and drive phase in a gym that Club B has never visited. That is **isolation testing**: you build confidence in the internal correctness of one piece without dragging in every other piece. It is fast, it is cheap, it is the bulk of your test mass.

But no amount of perfect solo training proves that the baton exchange will work. The handoff zone is a two-athlete contract: the outgoing runner commits to a certain angle, a certain speed, a certain palm position; the incoming runner commits to a certain reach. If Club A trains to hand at the left hip and Club C trains to receive at the right shoulder, the baton hits the track — even though both runners looked flawless in isolation. That is the job of **contract testing**: each side independently verifies its half of the exchange.

You still run a few full relays before the actual meet. Not every day — full relays are expensive to coordinate. But you need at least a couple of end-to-end reps to confirm the track layout, the timing of the exchange zones, and that everyone shows up wearing timing chips. That is the **integration smoke test**: a small, deliberately thin suite that confirms the assembled system can complete the critical paths, without trying to be exhaustive.

Now add a broadcast crew. A commentator tracks one baton across all four exchange zones, attributing every stumble to the right runner, keeping a single narrative thread even though the baton passed through four different hands. That is **session correlation and error attribution**: the ability to say "this particular user's session touched Remote A at T+0, Remote B at T+3 seconds, hit a latency spike owned by Remote C at T+7, and threw an error owned by Remote D at T+9."

This three-layer test strategy plus observability spine is the entire game at rung 9. Everything else in this lesson is detail in service of that structure.

---

## What's actually happening

### The defining hard problem

A micro-frontend architecture distributes ownership. That is the point — separate teams can deploy separately without coordinating. But it creates a testing and monitoring blind spot that does not exist in a monolith: **no single team has full sight of the running product**.

In a monolith, one test suite can cover the whole surface. One error log has one owner. One trace covers the whole call path. When something breaks in production you grep the single codebase, run the single test suite, look at the single log stream.

In a multi-remote MFE app, the shell team can see the shell. The checkout remote team can see checkout. The recommendations remote team can see recommendations. Nobody sees the assembled whole except the user in a browser tab — and even that view is ephemeral and hard to reproduce. When a bug surfaces, the first question is almost always "which team's remote did this come from?" and without deliberate instrumentation the answer is a shrug followed by a long Slack thread.

This blind spot has three distinct failure modes that simply do not appear in a monolith:

**Failure mode 1 — Integration seam breakage.** The shell and a remote agreed on a contract at some point in the past. Both teams kept deploying. A small, "backward-compatible" change on one side broke an assumption the other side was making. Neither team's isolation tests caught it because each team's tests only exercise their own side. Nobody wrote a contract test. The break surfaces in production.

**Failure mode 2 — Version skew.** A shared singleton — say, a router or a design-system component — is used by three remotes. One remote upgrades to a new major version. The other two do not. The singleton can only be loaded once at runtime, so whichever version loads first wins. The other remotes silently receive an API that does not match what they were compiled against. No test caught it because each remote's isolation tests ran against their local version.

**Failure mode 3 — Cascading degradation.** One remote is slow or fails to load. In a poorly-wired shell, the whole page hangs or blanks out. The error is attributed to the shell ("the page is broken") rather than to the specific remote. The user is stuck. The on-call engineer gets paged for "site down" when really "Recommendations widget is down."

The testing and observability plan you produce at the end of this lesson exists to prevent all three failure modes and give you the minimum instrumentation to detect and recover when they happen anyway.

---

### Testing layering: isolation, contract, and integration smoke

Think of your test suite as a pyramid — not because that metaphor is novel, but because the shape reflects real cost and feedback speed.

**The wide base: isolation tests.**

Isolation tests live inside a single remote (or the shell) and exercise that unit's behavior without reference to any other deployed piece. This is where the bulk of your test coverage lives. An isolation test for the Checkout remote verifies that the cart total computes correctly, that the shipping address form validates, that the "place order" button fires the right events. It does not need a real shell. It mounts the remote into a test harness that stands in for the shell.

The test harness for isolation testing is small and should be written once per remote. It provides the minimal shell contract surface: a mount target DOM node, a stub props object matching the shape the shell would provide, and a stub event listener that captures events the remote would emit. Everything else — routing, auth token, design-system components — is either stubbed or real, depending on what gives you the fastest meaningful feedback.

Isolation tests are cheap to run, fast to write, and give the team immediate feedback on every commit. They are the foundation. But they cannot catch integration seam breakage because the seam is deliberately absent from them.

**The contract layer.**

Contract testing is the discipline of verifying both sides of a published API independently, without running both sides simultaneously in the same process. The shell team writes a test that says: "when I mount Remote X, I will pass it props shaped like this, and I expect it to emit events shaped like that." The Remote X team writes a test that says: "when I receive props shaped like this, I behave correctly and emit events shaped like that." The two test suites do not run together — but they verify compatible shapes. If the shell team changes the prop shape without updating their test, their test fails. If the Remote X team changes the event shape without updating their test, their test fails.

The mechanism for making this reliable is a shared contract artifact — often a JSON schema or a TypeScript interface that both sides reference. The shell team and the remote team agree to publish this artifact as a versioned document. When either side wants to change the shape, they propose a change to the contract artifact, the other team reviews it, and both sides update their tests before anyone deploys. The artifact is the source of truth; the tests are the enforcement.

Contract testing sounds formal, but the minimum viable version is simple: a handful of tests per boundary, checking the prop shapes and event shapes explicitly. The payoff is enormous relative to the investment because it catches the most common class of integration seam breakage before anything is deployed.

What contract testing does not cover: whether the remote mounts at all, whether the shell's routing decisions are correct, whether the assembled page looks right. That is the job of the integration smoke layer.

**The thin top: integration smoke tests.**

Integration smoke tests run against an assembled, live-ish version of the whole application — either a staging environment or a controlled local composition that loads the real (or close-to-real) remote bundles. They are deliberately few and deliberately shallow: pick the five or ten most critical user journeys, assert that they complete successfully, and stop there.

The integration smoke suite is not meant to be comprehensive. Comprehensive integration testing of a multi-remote app is logistically nightmarish — you would need to coordinate deploys of every remote to every environment before every test run, which defeats the purpose of independent deployability. The smoke suite is a sanity check: "does the composed product start, can a user log in, can they complete a checkout, can they navigate between remotes?" If the smoke suite passes, you have reasonable confidence the seams are intact for the critical paths.

Smoke tests break more often than isolation or contract tests, and they are slower. That is expected. When a smoke test fails, the first debugging question is "which seam broke?" — and if you have good contract tests, you can often answer that question without running the full app.

The three layers together give you:

- Fast, owner-level confidence: isolation tests
- Seam-level confidence without assembling the product: contract tests
- Assembled-product confidence on critical paths: integration smoke tests

A team that has all three can deploy independently with genuine confidence. A team that only has isolation tests is flying blind on the seams. A team that only has end-to-end tests is running a coordination tax on every deploy.

---

### Why a giant end-to-end suite is the wrong answer

The temptation, especially early, is to write one big end-to-end suite and call it a day. It seems thorough. It runs real code in a real browser. What could go wrong?

Everything, eventually.

End-to-end tests in a multi-remote system are expensive in several compounding ways. First, they require all remotes to be deployed in a compatible state to run at all — which means any team's deploy pipeline is now a dependency of every other team's test run. Second, they are slow: a full browser-driven E2E run takes minutes, sometimes tens of minutes, and you will accumulate hundreds of scenarios. Third, they are brittle: they break for unrelated reasons (network flakiness, environment drift, test-id changes in a remote you don't own), creating noise that erodes trust in the suite. Fourth, and most destructively, they attribute failures ambiguously — when a scenario fails, it is often unclear which remote's change caused it.

A large E2E suite also creates a perverse incentive: teams start to wait for the E2E suite to pass before deploying, which re-introduces the coordination coupling that independent deployability was supposed to eliminate.

The goal is not to eliminate end-to-end testing. The integration smoke layer is a minimal end-to-end layer. The goal is to keep that layer thin, covering only the critical paths, and to push the bulk of the confidence-building work down into contract tests and isolation tests where it is cheap, fast, and clearly owned.

---

### Session correlation across remotes

Switch from testing to observability. A user sits down at their browser and spends twenty minutes on your product. In those twenty minutes, their session touches the shell, loads the recommendations remote, navigates to a checkout remote, pops a modal from the account remote. Each of those remotes may have its own error tracking, its own logging pipeline, its own team reviewing incidents.

Without deliberate correlation, these are four separate, unrelated streams of telemetry. A support engineer trying to reconstruct what happened to that user has to manually cross-reference timestamps, hope that no clock skew exists, and stitch the story together by hand. An on-call engineer looking at an uptick in errors at 2 a.m. cannot tell if it is one user hitting a known edge case or a widespread regression.

Session correlation solves this with a single idea: every event, log line, and error emitted anywhere in the product during a given user session should carry the same session identifier. The identifier is created once — typically by the shell when it initializes — and propagated to every remote that mounts.

Practically, this means the shell passes a session ID to each remote as a prop (or via a shared context mechanism the remotes read at mount time). Each remote initializes its own telemetry pipeline with that session ID as a persistent tag. Every log line, every error, every trace span recorded by any remote from that point forward carries the tag. When you query your observability platform for `session_id = X`, you get the full picture: every event from every remote in chronological order.

The session ID is distinct from the user ID (which is an identity concept) and from the trace ID (which is a per-request concept in distributed systems). The session ID is a browser-session-level grouping primitive. A single user may have multiple sessions over time. A single session will have many trace spans, many log lines, many events.

---

### Trace context propagation across the composition seam

Session correlation handles browser-level grouping. Distributed tracing handles the finer-grained, latency-attributed picture of what happened at what time and how long each piece took.

In a traditional server-side distributed system, trace context propagates via HTTP headers (the W3C Trace Context standard defines `traceparent` and `tracestate` headers for this purpose). A request enters the system, a trace ID is assigned, every downstream service reads the header and continues the trace, and you end up with a single trace tree that shows every hop.

In a browser-composed MFE app, the "composition seam" is not an HTTP boundary — it is a JavaScript boundary. The shell mounts a remote by calling its JavaScript API. There is no HTTP header to carry the trace context.

You have to propagate trace context explicitly. The most common approach: the shell holds a current trace context object, and when it mounts a remote it passes the current trace context (or at minimum the trace ID and span ID) as a prop. The remote's telemetry SDK accepts this context, adopts it as the parent, and creates child spans beneath it.

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

```js
// shell passes the current trace context to the remote at mount time
mount(container, {
  ...props,
  traceContext: { traceId: '4bf92f3577b34da6a3ce929d0e0e4736', spanId: '00f067aa0ba902b7' },
})
``` Every operation the remote performs — an API call, a render that takes too long, an error — is recorded as a child span of the shell's trace, so the full assembled picture is visible in one trace tree.

If remotes make their own outbound API calls (which they commonly do — a checkout remote calls the checkout service, a recommendations remote calls the recommendations service), those calls should also carry the trace context forward. This means the trace spans the browser, the CDN that serves the remote bundles, and every backend service the remote touches, in one coherent picture.

Teams that skip trace propagation across the seam end up with trace forests instead of trace trees: lots of disconnected small traces, each covering one slice, none of them connecting to tell the full story of a user operation.

---

### Error attribution per remote

Error tracking in a multi-remote app needs a labeling discipline or it collapses into noise. The shell is the outermost layer — so uncaught errors from any remote, if they bubble up without attribution, look like shell errors. Your error tracker shows "TypeError in shell.js" when the actual source is a deeply nested widget owned by the recommendations team.

Two things fix this:

**Source maps and bundle identity.** Each remote should be built with source maps and deployed with a bundle identity tag (a build ID, a team name, a remote name) that is set in the error tracking configuration. When an error is captured, the bundle identity tag travels with it. An error from the checkout remote is tagged `remote: checkout`; an error from the recommendations remote is tagged `remote: recommendations`. In your error tracking platform you can now filter, alert, and route by remote identity.

**Error boundaries as attribution walls.** An error boundary (the React terminology is standard enough to use here; the concept exists in every major framework under some name) is a component that wraps a remote and catches errors that propagate upward from within it. The error boundary is the place to do two things: first, record the error with the remote's identity tag before it escapes into the shell's error context; second, render a contained fallback UI so the rest of the page survives.

Without error boundaries, one remote throwing an uncaught error can unmount the entire shell and render a blank page. With error boundaries, that remote's section shows a fallback ("We're having trouble loading this section — try refreshing") while the rest of the app continues normally. The user experience is degraded but functional. The on-call engineer gets an alert attributed to the specific remote, not a vague "site down."

---

### Graceful degradation

Graceful degradation is the design principle that a partial failure produces a partial product, not a total failure. In MFE terms: if a remote fails to load, fails to mount, or loads so slowly it times out, the shell should present the rest of the product intact with a contained, user-readable fallback in the remote's slot.

There are three distinct degradation scenarios worth designing for explicitly:

**Load failure.** The remote bundle fails to fetch (CDN outage, deployment error, network issue). The shell should detect this, catch the module-loading error, and render a fallback in the mount target. It should also record the failure with the remote identity tag and the failure mode ("load failure" vs "runtime error" vs "timeout").

**Runtime error.** The remote bundle loads and starts to mount, but throws an error during initialization or render. The error boundary catches this, renders a fallback, and records the error with attribution.

**Slow load or slow render.** The remote is not failing, just slow. If the shell has no timeout strategy, a slow remote can delay the entire page's time-to-interactive. The shell should implement a loading timeout: if the remote has not mounted within a threshold (you set this based on your performance budget, not a fabricated number), show a skeleton or fallback and log a warning attributed to the remote. When the remote eventually finishes loading, the shell can swap the fallback for the real content — or not, depending on the UX.

The right timeout threshold for your product depends on your users, your network environment, and your performance budget. The key insight is that the threshold should be explicit and per-remote, not a global "slow page" detection.

---

### Performance attribution and per-remote budgets

Performance monitoring in a monolith has one subject: the whole app. In a multi-remote app, the right subject is each remote independently, plus the assembled total.

Per-remote performance attribution means: when you observe a slow page load or a slow user interaction, you can identify which remote's code is on the hot path. This requires that your performance instrumentation records which remote's bundle is executing at any given moment. In practice this often means:

- Each remote marks its own mount start and mount complete times, recording the delta as a metric tagged with the remote identity.
- The shell records overall page-ready time and compares it to the sum of remote mount times to detect overhead in the composition layer itself.
- Long tasks in the browser's performance timeline are annotated with the remote identity where possible (the remote's code can add a `performance.mark` with its identity before and after expensive operations).

Per-remote performance budgets are the governance side of this: each team agrees to a maximum mount time and a maximum bundle size contribution, and CI fails if they exceed it. One team's performance regression becomes visible and attributable in their own pipeline rather than as a mysterious overall slowdown.

---

### Tooling, approached qualitatively

This lesson stays qualitative on specific products because the tooling landscape changes faster than a study guide should try to track, and because the concepts matter more than any particular vendor.

For **error tracking**, you want a tool that supports custom tags (for remote identity and session ID), source map uploading (for meaningful stack traces from minified bundles), and alert routing (so the checkout team gets alerted for checkout errors, not the shell team). Most mature error tracking platforms support all of this; the discipline is in configuring the tags and source maps for each remote's build pipeline.

For **distributed tracing**, you want a tool that supports the W3C Trace Context standard (so trace propagation between browser and backend uses a common format), custom span attributes (for remote identity, session ID, bundle version), and a UI that can display a multi-layer trace tree. Again, several platforms exist; the work is in the instrumentation discipline: propagating trace context across the composition seam and tagging each span with the right attributes.

For **contract testing**, the core need is a shared artifact (schema or type file) that both sides reference, and a test runner that can verify each side against the artifact independently. Some teams use formal consumer-driven contract testing frameworks; others use a shared TypeScript types package and verify conformance in their isolation tests. The formal frameworks add features like a broker that mediates between consumer and provider test runs, which is worth exploring if your organization grows large enough that informal coordination becomes a bottleneck.

For **integration smoke testing**, a browser automation tool pointed at a staging environment is the standard approach. Keep the suite small and focused on critical paths. Run it after every staging deploy, not on every commit to every remote.

---

## The workflow (copy this)

Work through these steps in order when setting up testing and observability for a new remote or auditing an existing multi-remote system.

**Step 1 — Define what each remote owns in isolation.**

For each remote, write down: what are the inputs (props shape, context shape)? What are the outputs (events shape, mutations to shared state)? What business behaviors are entirely internal? These internal behaviors are the domain of isolation tests. Write isolation tests that cover the remote's logic, forms, calculations, and event emissions without reference to a real shell. Use a stub test harness that mimics the shell's mount interface.

**Step 2 — Write a contract for each shell-remote boundary.**

Produce one contract artifact per shell-remote boundary. The artifact specifies: the exact prop shape the shell will pass at mount time (field names, types, required vs optional), the exact event shape the remote will emit (event name, payload structure), and any lifecycle guarantees (e.g., "the shell will call unmount before re-mounting"). Commit this artifact to a location both teams can reference — a shared package, a schema file in the remote's repo, or a contract broker. Both the shell team and the remote team write tests that verify their side against the artifact.

**Step 3 — Build and maintain a thin integration smoke suite.**

Choose the five to ten user journeys that are most critical to the business. Write browser-driven tests for each. Run these tests against a staging environment that composes real (or close-to-real) remote bundles. Accept that these tests will sometimes be flaky; invest in making them deterministic rather than adding more of them. If a smoke test fails, the first question is "which contract test can we look at to narrow down the source?"

**Step 4 — Instrument session correlation and trace propagation.**

In the shell's initialization code, generate a session ID (a UUID or similar) once per page load. Pass the session ID to every remote at mount time, as a prop or via a shared context. Each remote initializes its error tracking and logging SDK with the session ID as a persistent tag. Also pass the current trace context to each remote at mount time; each remote adopts it as the parent context for all its telemetry. Verify this is working by loading the app locally and checking that a test error in one remote shows up in your error tracker tagged with both the session ID and the remote identity.

**Step 5 — Wire error attribution per remote.**

Wrap each remote's mount target in an error boundary. Configure the error boundary to: (a) catch errors, (b) record them with the remote's identity tag and the current session ID, (c) render a fallback UI appropriate for the remote's slot size and importance. Each remote's build pipeline should be configured to upload source maps to your error tracking platform, tagged with the remote name and build ID.

**Step 6 — Add degradation handling for load failure, runtime error, and slow load.**

In the shell's remote-loading code, add: a catch for module-load failures (renders fallback, records failure attributed to the remote), a timeout that triggers a fallback and warning if the remote has not mounted within your threshold, and reliance on error boundaries for runtime errors post-mount. Test all three scenarios deliberately in a local environment: block the remote's bundle URL, introduce a throw in the remote's mount function, and introduce an artificial delay. Verify the shell degrades gracefully in each case.

---

## Produce the artifact

The artifact for this rung is a **Testing and Observability Plan** for a multi-remote app. Copy this template and fill it in for your system.

```markdown
# Testing and Observability Plan — [App Name]

## Remotes in scope
- Shell (host)
- Remote: [Name A] — owned by [Team A]
- Remote: [Name B] — owned by [Team B]
- (add rows as needed)

---

## Testing layers

### Isolation tests (per remote)

| Remote | What's tested in isolation | Test harness / framework | Owner |
|--------|---------------------------|--------------------------|-------|
| [Name A] | [business logic, form validation, event emissions, etc.] | [stub shell harness + test runner] | [Team A] |
| [Name B] | ... | ... | [Team B] |
| Shell | [route table logic, remote-loading logic, error boundary behavior] | ... | Shell team |

### Contract tests (per boundary)

| Boundary | Contract artifact location | Shell-side test verifies | Remote-side test verifies | Owner of artifact |
|----------|---------------------------|--------------------------|---------------------------|-------------------|
| Shell ↔ Remote A | [path or package] | [prop shape sent, events expected] | [props accepted, events emitted] | [agreed owner] |
| Shell ↔ Remote B | ... | ... | ... | ... |

### Integration smoke tests

| Journey | Steps (high level) | Environment | Run trigger |
|---------|--------------------|-------------|-------------|
| User logs in | Shell loads, identity remote mounts, user authenticates | Staging | Post-deploy to staging |
| User completes checkout | Shell + checkout remote + account remote | Staging | Post-deploy to staging |
| (add critical paths only) | ... | ... | ... |

---

## Observability

### Session correlation

- **Session ID generation:** Shell generates UUID on page load (where in code: [location])
- **Propagation:** Passed to each remote as prop `sessionId` at mount time
- **SDK initialization:** Each remote's error/logging SDK initialized with `sessionId` tag on mount
- **Verification test:** Load app locally, trigger a test error in [Remote A], confirm it appears in error tracker tagged with session ID

### Trace context propagation

- **Trace context source:** Shell holds current trace context via [SDK/approach]
- **Propagation to remotes:** Passed as prop `traceContext` at mount; remotes adopt as parent context
- **Outbound calls:** Each remote's outbound fetch/XHR carries `traceparent` header from current trace context
- **Verification test:** Trigger a user action that spans shell → [Remote A] → backend; confirm single trace tree in tracing platform

### Error attribution

| Remote | Bundle identity tag | Source maps uploaded | Error boundary location | Fallback UI |
|--------|--------------------|-----------------------|------------------------|-------------|
| [Name A] | `remote: name-a, build: $BUILD_ID` | Yes — [pipeline step] | [file path in shell] | [description of fallback] |
| [Name B] | ... | ... | ... | ... |

### Graceful degradation

| Failure scenario | Detection | Shell behavior | User experience |
|-----------------|-----------|----------------|----------------|
| Remote A bundle fails to load | module-load catch in shell | Render fallback in slot, log `{remote: "name-a", failure: "load"}` | "[Section] unavailable — try refreshing" |
| Remote A runtime error post-mount | Error boundary catch | Render fallback in slot, log with attribution | Same as above |
| Remote A slow to mount (> [threshold]) | Mount timeout in shell | Render skeleton/fallback, log warning with attribution | Skeleton shown; replaced if remote recovers |
| Version skew (singleton mismatch) | Contract test catch (pre-deploy) | N/A — caught before deploy | N/A — never reaches prod |

---

## Performance attribution

| Remote | Mount-time budget | Bundle size budget | Measurement point | CI enforcement |
|--------|------------------|--------------------|-------------------|----------------|
| [Name A] | [threshold you set] | [threshold you set] | `performance.mark` in remote mount | [build check] |
| [Name B] | ... | ... | ... | ... |

---

## Gaps and open questions
- [ ] [Any boundary without a contract artifact yet]
- [ ] [Any remote without source maps configured]
- [ ] [Any smoke test journey not yet written]
- [ ] [Any remote without an error boundary]
```

---

## Pitfalls

**Pitfall 1: Relying on full-stack E2E for everything**

The tell: your CI pipeline has hundreds of browser-driven end-to-end scenarios, they take forty minutes to run, and teams wait for the suite before deploying. Every deploy by any team requires a full re-run. The suite is the bottleneck.

Fix: audit which scenarios actually test integration seams versus internal logic. Move the internal-logic scenarios to isolation tests (faster, cheaper, owned by one team). Keep the seam scenarios, but convert most of them to contract tests (no browser required, runs in seconds). Keep the full-browser suite for the critical-path smoke layer only — ten scenarios maximum.

**Pitfall 2: No contract tests, so the seam breaks silently**

The tell: a remote team ships a "non-breaking" change to their event payload — they add a required field. The shell team doesn't notice. Two weeks later, a user reports that clicking "add to cart" does nothing. The bug was present for two weeks and nobody's tests caught it.

Fix: write a contract artifact for every shell-remote boundary. Both the shell team and the remote team have tests that verify their side against the artifact. Changes to the artifact require coordination, not silent drift.

**Pitfall 3: No session correlation, so debugging is blind**

The tell: a user reports "the checkout was broken." Support logs show errors in the checkout remote. But the errors reference a session that can't be connected to the user's account history in the shell, the authentication event in the identity remote, or the prior navigation events. You have four disconnected fragments and no way to reconstruct the sequence.

Fix: implement session ID generation in the shell on page load and propagate it to every remote at mount time. Every piece of telemetry in every remote carries the session ID. When the user reports "my checkout was broken," you query by session ID and see the full picture in one place.

**Pitfall 4: Errors attributed to the shell, not the culprit remote**

The tell: your error tracker shows a spike in "TypeError" errors all attributed to `shell.js`. Your shell team spends hours debugging code they didn't write, eventually discovering the errors are coming from the recommendations remote. This happens repeatedly.

Fix: every remote must be built with source maps uploaded to the error tracker, tagged with the remote identity. Every error boundary must record the error with the remote's identity tag before re-throwing or rendering a fallback. Configure your error tracker to route alerts by remote identity tag so the right team gets paged.

**Pitfall 5: No error boundary, so one remote blanks the page**

The tell: a user navigates to the dashboard. The recommendations widget remote throws an error during render. The entire page goes blank. The user sees a white screen. Your error tracker records one error. The on-call engineer is paged for "site down" and spends ten minutes determining that the rest of the app is actually fine.

Fix: every remote must be mounted inside an error boundary in the shell. The error boundary's job is to catch errors from within the remote, render a contained fallback in that slot, and report the error with attribution — without letting the failure propagate to the rest of the shell. Test this by deliberately breaking a remote's mount function and confirming the page degrades gracefully.

**Pitfall 6: Ignoring version skew until a singleton mismatch hits prod**

The tell: Team B upgrades a shared singleton package to a new major version. The singleton has a different API than the previous version. Teams C and D haven't upgraded yet. In production, Team B's remote loads first, registers the new singleton version. Team C's remote loads, calls the old API, and silently gets undefined or throws. Teams C and D's isolation tests pass because they tested against their own version. No contract test caught the mismatch.

Fix: include the singleton version in your contract artifact for every boundary that depends on a shared singleton. If the shell manages singleton registration, the shell's contract tests should verify it provides the version each remote expects. When a major version upgrade is planned, the contract artifact change makes the coordination point explicit before any deploy.

---

## Terms used

- **Isolation testing:** Testing a single remote (or the shell) in a controlled harness without involving any other deployed piece of the application. Verifies internal correctness.
- **Contract testing:** Verifying both sides of a published API boundary independently. Each side tests its own conformance to a shared contract artifact without needing the other side to be running.
- **Integration smoke test:** A deliberately thin suite of browser-driven tests covering critical user paths through the assembled, composed application. Not comprehensive; designed to catch gross assembly failures.
- **End-to-end testing:** Browser-driven tests that exercise the full application stack from the user's perspective. Valuable but expensive; should be kept to a minimum in multi-remote architectures.
- **Integration seam:** The boundary between two independently deployed pieces — most commonly between the shell and a remote. The point where contract tests and error boundaries are applied.
- **Shell-remote contract:** The published, versioned agreement about what props the shell passes to a remote, what events the remote emits back, and what lifecycle guarantees both sides honor.
- **Session correlation:** The practice of tagging all telemetry from all remotes in a given user session with a common session ID, enabling reconstruction of a full session timeline across independently deployed pieces.
- **Session:** A single user's continuous browser-level interaction with the product, from page load to close. Scoped more broadly than a single trace or request.
- **Error attribution:** Tagging each error with the identity of the remote that produced it (via bundle identity tags and source maps), so errors route to the correct team and are not misattributed to the shell.
- **Error boundary:** A component wrapper that catches errors propagating upward from within a mounted remote, renders a fallback UI in that slot, and prevents the failure from unmounting the rest of the shell.
- **Graceful degradation:** The design principle that a partial failure (one remote failing to load or mount) produces a partial but functional product, not a total failure.
- **Error isolation:** The combination of error boundaries and error attribution that contains failures within their source remote and prevents them from contaminating the rest of the application.
- **Trace context propagation:** Passing the current distributed trace context across a composition boundary (e.g., from shell to remote as a prop) so that telemetry from all remotes can be assembled into one coherent trace tree.
- **Distributed tracing:** An observability technique that follows a single user operation across multiple services or components, recording timing and causality as a tree of spans.
- **Session ID:** A UUID or similar identifier generated once per page load by the shell and propagated to all remotes, used to group all telemetry from a single user session.
- **Performance budget:** An explicit threshold (mount time, bundle size, long-task duration) agreed per remote, enforced in CI, so one team's regression is visible in their own pipeline.
- **Version skew:** The state where two or more remotes that share a singleton dependency have been compiled against different versions of that dependency, and the runtime receives an unexpected API.
- **Singleton dependency:** A shared dependency (router, design system, state library) that can only have one live instance in the browser at a time. Version skew in a singleton produces silent or loud runtime failures.
- **Shell:** The host application that owns the top-level route table, loads remotes, composes them into a page, and is the natural place to generate session IDs and manage error boundaries.
- **Remote:** An independently deployable UI piece that is loaded and mounted by the shell. The unit of independent deployment in a micro-frontend architecture.
- **Prop-shape drift:** Gradual divergence between the prop shape the shell sends and the prop shape the remote expects, due to changes on either side without updating the contract artifact.
- **Operational tax:** The ongoing coordination, infrastructure, and instrumentation cost that a micro-frontend architecture requires above what a monolith would require. Testing and observability is a significant component of this tax.

---

## Going deeper

**Read:** The literature on consumer-driven contract testing explains the "broker" pattern that large organizations use to mediate contract negotiations between many teams at scale. Understanding how a broker works clarifies why informal contract testing (a shared types package) suffices for small organizations but breaks down as the number of teams grows.

**Practice:** Take an existing remote in your system and write a contract artifact for its boundary from scratch: enumerate every prop the shell sends, every event the remote emits, and every lifecycle guarantee. Then write the two matching contract tests (one from the shell's perspective, one from the remote's perspective). Notice what assumptions you were making implicitly that the contract artifact now makes explicit.

**Practice:** Introduce a deliberate load failure for one of your remotes in a local environment (block its bundle URL in your browser's network tab). Observe what happens to the rest of the page. If it blanks out, you have identified a missing error boundary. Add the error boundary and repeat until the page degrades gracefully.

**Bridge to rung 10:** Everything in this lesson — the contract tests, the error boundaries, the session correlation infrastructure, the per-remote performance budgets — is part of the **operational tax** that a micro-frontend architecture charges every team, every day. Rung 10 is the architect's call: given this full price list, is the architecture justified by the organizational pressures that motivated it? Can you state, defensibly, the trigger condition under which you would recommend adopting this architecture versus staying with a modular monolith? Can you name the anti-patterns (distributed monolith, coordination paperwork masquerading as independence, slicing by technical layer) and explain why each one means you are paying the tax without receiving the benefit? The observability plan you produce at rung 9 is Exhibit A in that argument — it shows you understand what the tax is, and whether your organization is prepared to pay it.
