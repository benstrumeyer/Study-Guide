# Quality Assurance — Strategy, Process & Release Quality — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and ordered roughly alphabetically.

---

- **Acceptance criteria**: The explicit, testable conditions a feature must satisfy before it is considered complete. Acceptance criteria are written from the user's perspective and answer the question "how will we know this works?" — they bridge requirements and test cases.

- **Accessibility (a11y)**: The degree to which software can be used by people with disabilities — visual, motor, cognitive, or auditory. The abbreviation "a11y" counts the eleven letters between the "a" and "y" in "accessibility." First-class accessibility means it is designed in, not bolted on.

- **Actual result**: What the software actually did when the test steps were followed. Pairing the actual result with the expected result is the core of a defect report — without both, the bug is ambiguous.

- **Adversarial testing**: A mindset and set of techniques where the tester actively tries to make the software fail, rather than confirming it works. Adversarial testing asks "how could a user, attacker, or bad input break this?" and is the engine behind good exploratory sessions.

- **Assistive technology**: Hardware or software that helps people with disabilities interact with computers — screen readers, refreshable Braille displays, switch devices, voice-control software. QA must verify that assistive technology can actually operate the product, not just that the product looks accessible.

- **Automated check**: A script or tool that executes a predefined assertion against the software and reports pass or fail without human judgment. An automated check confirms a known expectation; it cannot discover unexpected failures the way a human can.

- **Backlog**: The prioritized list of work items — features, bugs, tech debt — waiting to be done. In QA contexts, the bug backlog is the set of known defects that have been filed but not yet fixed; managing its health is part of ongoing triage.

- **Blast radius**: The breadth of users, features, or systems affected if a particular bug is not fixed. A defect that corrupts the login flow has a large blast radius; a cosmetic glitch on one rarely visited page has a small one.

- **Blameless review**: A retrospective practice that examines what went wrong and why without attributing fault to individuals. The goal is to improve the system — processes, tooling, communication — rather than to punish people, which makes participants more willing to share honest information.

- **Blocking gate**: A quality gate that stops the pipeline entirely if it fails — no deployment, no merge, no release until the condition is satisfied. Blocking gates are reserved for failures serious enough that proceeding would be objectively unsafe or meaningless.

- **Boundary testing**: Exercising inputs at the exact edges of valid ranges and just outside them, because software most often breaks at boundaries. If a field accepts 1–100, boundary tests include 0, 1, 100, and 101.

- **Bug report**: A structured document that communicates a defect to the team in enough detail that a developer can reproduce and fix it. A good bug report contains steps, expected result, actual result, environment, and evidence — everything someone who wasn't present needs to see the problem.

- **Can't-reproduce**: A disposition applied to a bug when the team is unable to observe the failure using the information provided. A can't-reproduce defect is not closed — the bug may still exist, and the reporter should be asked for more detail or a better reproduction.

- **Canary release**: A deployment strategy where a new version is rolled out to a small percentage of users first — the "canary in the coal mine." If error rates stay normal, the release continues expanding; if they spike, the canary is pulled back before most users are affected.

- **Charter (test charter)**: A short, focused statement that guides one exploratory testing session, typically in the form "Explore [area] with [technique] to discover [information]." A charter gives the session purpose and scope without scripting every step.

- **Checklist**: A flat list of items to confirm during testing, used when the sequence matters less than coverage. Checklists are faster than full test scripts but trade repeatability and precision for speed; they work well for release smoke tests and subjective checks.

- **Code review**: The practice of having a peer read and critique code before it is merged. From a quality perspective, code review is a shift-left activity that catches defects, design problems, and maintainability issues before software even reaches a testing environment.

- **Color contrast**: The ratio of luminance between foreground text and its background. Accessibility guidelines specify minimum contrast ratios so that text is legible for users with low vision or color blindness; failing contrast is one of the most common accessibility defects.

- **Cost of a defect**: The total resources consumed to detect, diagnose, fix, and verify a bug — plus any customer or business impact it caused. Defects found in production are dramatically more expensive than defects found in development, which is the economic foundation of shift-left quality.

- **Cross-browser testing**: Verifying that software behaves correctly across different web browsers. Because browsers implement standards differently and users distribute across many browser versions, a feature that works in one browser can silently break in another.

- **Cross-device testing**: Verifying that software behaves correctly across physical device types — phones, tablets, laptops, desktops, different screen sizes. Layout, touch targets, performance, and input methods all vary by device.

- **Cross-platform testing**: Verifying that software behaves correctly across operating systems or runtime environments. A desktop app that works on Windows may have rendering, file-path, or permission differences on macOS or Linux.

- **Cycle time**: The elapsed clock time from when work starts on an item to when it is delivered to users. In quality terms, shorter cycle time means defects are found and fixed faster; long cycle times accumulate risk and make changes harder to attribute.

- **Defaults with deviation**: An org-level quality pattern where sensible, safe behaviors are the automatic starting point, and teams must explicitly opt out with justification rather than opt in. This inverts the common situation where risky shortcuts are the path of least resistance.

- **Defect**: Any gap between the software's observed behavior and its expected, intended behavior that is harmful to users or the product. Defects are not limited to crashes — wrong data, misleading UI copy, and missed accessibility requirements are all defects.

- **Definition of done**: A shared, explicit list of conditions that must all be true before any piece of work is declared complete. Without a written definition of done, "done" means something different to every person on the team, which produces unpredictable quality.

- **Detectability**: How easy it is to notice a defect when it occurs. A defect with low detectability silently corrupts data or produces wrong output without obvious signals; high detectability means the failure is loud and immediate. Detectability affects how long a bug survives before being fixed.

- **Disposition**: The decision made about a bug during triage — what will be done with it. Common dispositions include fix, won't-fix, can't-reproduce, duplicate, and deferred. A defensible disposition is one that can be explained to a stakeholder with a clear rationale.

- **Duplicate defect**: A bug report that describes the same underlying failure as an existing open report. Marking a defect duplicate links it to the canonical report and keeps the bug backlog from inflating; it does not mean the bug is unimportant.

- **Edge case**: An input, state, or condition that falls at the extreme or unusual end of what the software must handle. Edge cases are where assumptions baked into the code tend to break — the empty list, the maximum-length string, the user who has never logged in before.

- **Entry criteria**: The conditions that must be satisfied before a test phase or quality gate can begin. Typical entry criteria include: code is merged, build passes, the test environment is stable. If entry criteria are not met, testing is likely to be blocked and misleading.

- **Environment (test environment)**: The complete configuration in which testing occurs — operating system, browser version, database state, third-party service connections, hardware, and configuration flags. Documenting the environment is essential because the same steps can produce different results in different environments.

- **Error tracking**: Automated collection and aggregation of runtime exceptions from production systems. Tools in this space capture stack traces, affected user counts, and frequency, giving the team real signal about what is actually breaking in the wild.

- **Escaped defect**: A bug that reached production without being caught during development or pre-release testing. Tracking escaped defect rates is one of the most honest measures of QA effectiveness, because it reflects failures the process failed to stop.

- **Evidence (repro artifacts)**: Supporting materials attached to a bug report that help others reproduce and understand the failure — screenshots, screen recordings, log files, network traces, crash dumps. Evidence bridges the gap between "it happened on my machine" and "here is proof."

- **Exit criteria**: The conditions that must be satisfied before a test phase is considered complete and the product can advance to the next stage. Exit criteria answer "when are we done testing?" — without them, testing can end arbitrarily or drag on indefinitely.

- **Expected result**: What the software should do when the test steps are followed, based on requirements, designs, or prior agreed behavior. The expected result is written before running the test, not inferred after seeing what happened.

- **Expected vs. actual behavior**: The central comparison in any bug report. Expected behavior is what the specification or user expectation calls for; actual behavior is what the software produced. The gap between them is the defect.

- **Exploratory testing**: Simultaneous test design and execution where the tester uses skill, intuition, and real-time learning to discover problems that scripted tests would miss. Exploratory testing is not random clicking — it is disciplined, charter-driven investigation.

- **Feature flag**: A configuration toggle that enables or disables a feature at runtime without a code deployment. Feature flags allow teams to deploy code before a feature is publicly visible, then release by flipping a switch — and roll back by flipping it back.

- **Feature request**: A request for new or changed functionality, not a report of broken behavior. Distinguishing feature requests from defects matters during triage because they have different workflows — features go to the product backlog, defects go to the bug queue.

- **Flaky test (flakiness)**: A test that sometimes passes and sometimes fails on the same code without any change, typically because it depends on timing, test ordering, or external state. Flaky tests erode trust in the test suite — when everything is red, nothing is.

- **Focus management**: The deliberate control of which UI element has keyboard focus at any moment, and how focus moves when the user interacts with the page. Poor focus management makes keyboard-only and screen-reader users get lost in the interface — a common and serious accessibility failure.

- **Go/no-go**: A formal, structured decision point immediately before a release where stakeholders weigh the quality evidence and decide whether to proceed. A go/no-go meeting should have defined criteria, honest data, and real authority to stop the release.

- **Goodhart's law**: The principle that when a measure becomes a target, it ceases to be a good measure. In QA, this appears when teams optimize for metric numbers — defect counts, test-pass rates, coverage percentages — rather than actual quality; the metric looks good while the product gets worse.

- **Guardrails**: Structural constraints in processes, tooling, or pipelines that make it difficult to do the wrong thing accidentally. A required code review before merge is a guardrail; a mandatory smoke test before deployment is a guardrail. Guardrails work even when people are distracted or in a hurry.

- **Happy path**: The primary, successful flow through a feature — the sequence of steps a user follows when everything works as intended. Happy-path tests are necessary but not sufficient; they confirm the core use case while leaving failure modes untested.

- **Inspection (end-of-line)**: A quality approach that checks for defects only at the end of the development process, before shipping. End-of-line inspection catches problems late and expensively; modern QA practice shifts detection upstream toward the moment defects are created.

- **Intermittent (non-reproducible) bug**: A defect that cannot be reliably triggered on demand — it appears sometimes and disappears under the same apparent conditions. Intermittent bugs are among the hardest to fix because the failure must first be made predictable before its root cause can be diagnosed.

- **Keyboard operability**: The ability to fully operate a user interface using only a keyboard, without a mouse or touch input. Keyboard operability is a foundational accessibility requirement; users who rely on keyboard navigation or assistive technology depend on it.

- **Maintenance cost**: The ongoing effort required to keep an automated test suite passing as the product changes. High maintenance cost — brittle tests that break on every UI change — can make automation a net negative if the cost exceeds the value of regression coverage.

- **Manual pass**: A structured, documented round of testing performed by a human tester following prepared test cases. A manual pass is not ad-hoc clicking — it produces a record of what was tested, what passed, and what failed.

- **Minimal reproduction**: The smallest, simplest version of a bug that still reliably triggers the failure. Stripping a reproduction down to its minimum removes noise, speeds diagnosis, and makes it far easier for a developer to find and fix the root cause.

- **Mitigation**: An action that reduces the likelihood or impact of a risk without necessarily eliminating it. In a test plan, mitigations describe what the team will do if a risk materializes — for example, delaying a feature or adding a manual workaround.

- **Monitoring**: Continuous observation of a live system to detect anomalies, degradation, or failures in real time. Monitoring closes the shift-right loop: it is how the team discovers problems that escaped pre-release testing before customers have been suffering long.

- **Negative testing**: Testing that deliberately provides invalid, unexpected, or out-of-range inputs to verify that the software handles them gracefully — returning an error rather than crashing, corrupting data, or silently accepting bad input.

- **Observability**: The degree to which the internal state of a system can be inferred from its external outputs — logs, metrics, traces. A highly observable system makes it easy to diagnose failures in production; a low-observability system hides what went wrong.

- **Out of scope**: An explicit declaration of what will not be tested in a given phase or plan. Defining out-of-scope items is as important as defining scope — it surfaces assumptions, prevents misunderstandings, and forces a conscious decision about what risk is being accepted.

- **Pipeline**: An automated sequence of steps — build, test, deploy — triggered by a code change. In quality contexts, the pipeline is where quality gates live; it transforms the pipeline from a delivery mechanism into a gatekeeping mechanism.

- **Positive testing**: Testing that confirms the software does what it should with valid, expected inputs. Positive testing establishes baseline confidence; it is necessary but must be paired with negative testing to cover the full behavior envelope.

- **Precondition**: The state the system and test data must be in before a test case can be executed. If preconditions are not met — the user doesn't exist, the feature flag is off, the environment is misconfigured — the test result is meaningless.

- **Priority**: How urgently a bug needs to be fixed relative to other work — a product and business judgment. Priority is set by the team based on user impact, business cost, and available capacity; it can differ from severity. A cosmetic bug on a key marketing page may be high priority despite low severity.

- **Progressive release**: A release strategy that gradually rolls a new version out to increasing percentages of users over time. Progress is gated on quality signals — error rates, latency, user feedback — so problems can be caught and rolled back before full exposure.

- **Quality (fitness for use)**: The degree to which a product meets the needs of its users in its real context of use. This framing, from quality management tradition, distinguishes quality from mere conformance to spec — software can pass every test and still fail to be useful.

- **Quality assurance (QA)**: The organizational discipline of ensuring that the processes used to build software are likely to produce a good product. QA is proactive and systemic — it asks whether the development process has the right practices, not just whether the current build passes tests.

- **Quality control**: The activities that detect defects in specific work products — testing a build, reviewing a spec, inspecting code. Quality control is reactive compared to QA; it catches problems after they exist rather than preventing them from forming.

- **Quality gate**: A defined checkpoint in the development or delivery pipeline that the software must pass before proceeding to the next stage. Quality gates make quality a precondition of progress, not an afterthought.

- **Regression**: A previously working behavior that stops working because of a new change. Regressions are the ever-present tax of software change; every modification risks breaking something that was already working correctly.

- **Regression suite**: The collection of tests run to detect regressions — to confirm that new changes have not broken existing behavior. A well-designed regression suite is scoped, fast enough to run frequently, and focused on the behaviors most at risk.

- **Release readiness**: The state of a product at a moment in time: does the available quality evidence — test results, open defects, monitoring data, stakeholder sign-off — support shipping? Release readiness is an assessment, not a feeling.

- **Reversibility**: How easily the consequences of a bug can be undone. A bug that corrupts stored data has low reversibility; a bug that shows the wrong label has high reversibility. Reversibility affects both severity assessment and the urgency of a fix.

- **Risk (likelihood × impact)**: A framework for quantifying uncertainty about failure. Likelihood is the probability that a problem occurs; impact is the harm if it does. Multiplying them produces a risk score that helps allocate finite testing effort to the areas that matter most.

- **Risk-based testing**: An approach to test planning that explicitly allocates more testing effort to higher-risk areas and less to lower-risk ones. Risk-based testing accepts that complete testing is impossible and makes the prioritization decision transparent and defensible.

- **Rollback**: Reverting a deployed change to a previous known-good version. The ability to roll back quickly and safely reduces the cost of a bad release; teams that can rollback in minutes absorb production incidents far better than teams that cannot.

- **Scope**: The explicit definition of what will be tested in a given test plan or phase — which features, platforms, user flows, and environments are included. Scope prevents scope creep and ensures the team agrees on what "covered" means.

- **Screen reader**: Assistive technology software that reads screen content aloud for users who are blind or have low vision. Screen readers navigate by the semantic structure of a document — headings, landmarks, labels — not by visual layout, which is why semantic HTML and ARIA attributes matter.

- **Screen-reader semantics**: The underlying markup and roles that a screen reader uses to interpret and announce UI elements. Semantic HTML — using button, nav, label, h1–h6 correctly — gives screen readers the information they need; non-semantic markup like div soup does not.

- **Session notes**: The written record produced during an exploratory testing session — bugs found, areas covered, questions raised, anomalies noticed but not yet classified. Session notes are the artifact that makes exploratory testing accountable and reproducible by others.

- **Severity**: How bad a bug is when it occurs — the technical impact on the user or system. Severity is an engineering judgment: does the system crash, lose data, produce wrong output, or merely look slightly off? Severity is independent of how many users are affected or how urgent a fix is.

- **Shift-left**: Moving quality activities earlier in the development process — writing tests before code, reviewing specs before implementation, running checks in local development rather than waiting for a CI pipeline. Shift-left reduces the cost of defects by catching them when they are cheapest to fix.

- **Shift-right**: Extending quality activities into and after production — monitoring, feature flags, canary releases, error tracking, user feedback loops. Shift-right acknowledges that not all defects can be caught before release and builds the capability to detect and respond to them quickly.

- **Smoke test**: A shallow, fast set of checks that verify the most critical functionality works at all — enough to confirm the build is worth testing further. A smoke test answers "is the application basically alive?" before investing effort in deeper validation.

- **Steps to reproduce**: The precise, ordered sequence of actions a tester followed that triggered the bug. Steps must be specific enough that anyone — including someone who has never seen the bug — can follow them and reliably observe the same failure.

- **Support matrix**: The explicit, documented list of browsers, operating systems, devices, and assistive technologies that the team commits to supporting. A support matrix is ideally derived from actual usage data and gives the team a principled scope for cross-surface testing.

- **Test automation**: The use of code or tools to execute tests and verify assertions without human intervention. Test automation is most valuable for stable, repetitive checks that would otherwise consume significant human time; it is not universally superior to manual testing.

- **Test case**: A documented description of a single testing scenario — including preconditions, steps, expected result, and pass/fail criteria. Test cases make testing repeatable and reviewable; they are the unit of work in a structured manual pass.

- **Test data**: The specific input values, records, and system states used in a test. Good test data includes representative valid cases, boundary cases, and invalid cases; bad test data produces tests that pass coincidentally and fail to cover real scenarios.

- **Test plan**: A document that describes the strategy, scope, approach, resources, schedule, and risks for a body of testing. A working test plan is a living document consulted and updated throughout development, not a bureaucratic artifact written once and filed.

- **Time-boxed session**: An exploratory testing session with a fixed duration — typically 45 to 90 minutes — after which the tester stops, reviews notes, and files findings. Time-boxing creates accountability, prevents endless wandering, and makes session coverage measurable.

- **Time-to-detect**: How long it takes from when a defect enters the codebase to when it is discovered. Short time-to-detect means problems are found quickly, when they are cheapest to fix; long time-to-detect means bugs accumulate and compound.

- **Triage**: The process of reviewing newly filed bugs to assess their validity, severity, and priority, and to assign them a disposition. Regular triage keeps the bug backlog healthy and prevents a pile of unreviewed reports from obscuring what actually needs attention.

- **Usability testing**: Observing real users — or representative participants — attempt tasks with the software to identify friction, confusion, and failures that technical testing does not surface. Usability testing measures whether the software is understandable and efficient for humans, not just technically correct.

- **Validation**: Confirming that the software meets the needs of its users — "are we building the right thing?" Validation asks whether real users can accomplish their goals with the product, which is a broader question than whether the code matches the specification.

- **Verification**: Confirming that the software matches its specification — "are we building the thing right?" Verification checks whether the implementation corresponds to what was designed or written down, not whether the design was correct in the first place.

- **Warning gate**: A quality gate that surfaces a failure visibly — a failing check, a highlighted metric — without stopping the pipeline. Warning gates create accountability without blocking delivery; they are appropriate for important-but-not-critical signals that teams should address without mandatory blocking.

- **Won't-fix**: A disposition for a defect that the team has consciously decided not to fix. A won't-fix decision should include a rationale — the cost exceeds the benefit, the behavior is by design, or the affected path is being removed — and is not the same as ignoring the bug.

- **Working as designed**: A disposition applied when reported behavior is the intentional product of a deliberate design decision, not a bug. When a team calls something "working as designed," they should be able to point to the decision and explain why the design is correct; the term is abused when used to dismiss legitimate user problems.

- **Workaround**: A way for a user or operator to achieve their goal despite the presence of a bug, without the bug itself being fixed. The existence of a workaround reduces a defect's effective severity and may affect its priority; no workaround means users are fully blocked.
