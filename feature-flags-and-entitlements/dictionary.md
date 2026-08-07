# Feature Flags & Entitlements — Dictionary

**A/B test** — An experiment with (at least) two variations shown to different users, where the difference in a measured outcome is used to decide which variation is better. The statistical/measurement layer on top of a flag-like mechanism.

**allow list** — A targeting rule that explicitly names the users, accounts, or segments who *get* a feature (everyone else falls through to the default). Opposite of a block list.

**audit log** — A recorded history of who changed which flag/entitlement/experiment, when, and to what value. Needed for compliance, incident forensics, and trust in a flag system that can change production behavior without a deploy.

**billing system** — The system of record for what a customer is subscribed to and paying for (plan, seats, add-ons, invoices). Entitlements are typically derived from or synced with the billing system, since what a customer is allowed to use should track what they're paying for.

**boolean entitlement** — An entitlement that is simply on or off for a given customer (e.g., "has SSO" — yes/no), as opposed to one with a numeric limit.

**build vs buy** — The decision of whether to build a flag/experiment/entitlement system in-house or adopt a vendor (e.g., LaunchDarkly, Split, Statsig) or open-source tool. Driven by scale, compliance needs, engineering bandwidth, and how core the capability is to the product.

**canary release** — Releasing a change to a small subset of production traffic or instances first (the "canary"), watching for problems, before rolling out further. A specific application of progressive rollout focused on infrastructure/deploy safety rather than user targeting.

**combinatorial explosion** — The exponential growth in the number of possible code states/paths as more flags accumulate simultaneously in a codebase, making the system harder to reason about and test exhaustively. A key driver of flag debt and a reason to keep the number of live flags small.

**dark launch** — Shipping code to production and running it (sometimes on real traffic, hidden from users) before it's user-visible, to validate performance and correctness ahead of the actual release. A release-toggle technique.

**default variation** — The variation a flag serves when no targeting rule matches — the fallback behavior. Choosing this deliberately (usually "off" or the safe/old behavior) is part of safe flag design.

**deploy** — The act of shipping code to production (a build lands on servers/CDN). Distinct from "release" — with flags, you can deploy code that stays dark until a flag turns it on.

**entitlement** — A permanent business rule describing what a specific customer is allowed to use, based on what they pay for (plan, seats, add-ons). Entitlements are not meant to be deleted after a rollout — they persist for the life of the customer relationship and typically live in or near the billing system.

**evaluation context** — The set of attributes (user id, account id, plan, region, custom attributes) passed to a flag/entitlement check at runtime, which the targeting rules and evaluation logic use to decide what value to return.

**exposure logging** — Recording which users were actually shown which variation in an experiment (and when), so the analysis can be tied to who was truly exposed rather than who was merely eligible.

**experiment** — A controlled test that assigns users to variations and measures the effect on defined metrics, in order to make a data-backed decision. Distinct from a flag: an experiment's purpose is measurement, not just deployment control, and it has a defined start/end and analysis.

**experiment platform** — The system (e.g., Statsig, Optimizely, GrowthBook, or an in-house tool) that handles random assignment, sticky bucketing, exposure logging, and statistical analysis for experiments — often integrated with but conceptually distinct from a flag service.

**experiment toggle** — A flag used specifically to drive an A/B test's variations, wired to an experiment platform for randomized assignment and metric measurement, rather than just being manually turned on/off by an operator.

**feature flag** — A conditional in code that lets a specific piece of functionality be turned on or off (or varied) without a new deploy, by checking a runtime value instead of being hard-coded. The umbrella term/mechanism underlying flags, kill switches, and permission checks alike.

**feature gate** — Synonym often used interchangeably with "feature flag" or "permission toggle," emphasizing that the check "gates" access to a feature rather than varying its rollout percentage. Some teams use it specifically for entitlement-style checks embedded in code.

**feature toggle** — Synonym for feature flag; the term popularized by Martin Fowler's writing on the technique, often used interchangeably with "feature flag" in the industry.

**flag cleanup** — The deliberate practice of removing a flag and its associated conditional code once a rollout is complete or an experiment has concluded, collapsing the code path to a single behavior. The counter-practice that prevents flag debt.

**flag debt** — The accumulated cost and risk of leaving flags in code after they've served their purpose — extra branches to test, stale flags nobody remembers the meaning of, and combinatorial explosion of possible states.

**flag evaluation** — The runtime act of resolving a flag's value for a given evaluation context — running the targeting rules, rollout percentage, and default to produce the variation the current user/request should see.

**flag SDK** — The client library embedded in an application that performs flag evaluation, typically by fetching/caching rules from a flag service and evaluating them locally (or by calling out per-request), so checks are fast and don't require a network round trip on every call.

**flag service** — The backend system (vendor or in-house) that stores flag definitions, targeting rules, and rollout percentages, and serves them to SDKs. Distinct from the billing system (which owns entitlements) and the experiment platform (which owns randomized assignment/measurement), though the three are often wired together.

**governance** — The policies and process around who can create, modify, and delete flags/entitlements/experiments, including review requirements, naming conventions, and expiry policies — the organizational counterpart to flag cleanup discipline.

**guardrail metric** — A metric watched during an experiment to make sure the variation isn't causing unacceptable harm (e.g., crash rate, latency, revenue) even if it's not the metric being optimized for. A regression here can abort the experiment regardless of the primary metric's result.

**holdout** — A group of users deliberately excluded from a feature or a whole class of experiments for an extended period, used to measure the long-term/cumulative effect of shipping features rather than any single one.

**kill switch** — An ops toggle whose specific purpose is to instantly disable a feature or code path in production during an incident, without a deploy or rollback. The emergency-stop use case of a flag.

**long-lived flag** — A flag that is intentionally kept around indefinitely — this is really the entitlement or permission-toggle pattern wearing flag infrastructure, and should be recognized and managed differently from short-lived rollout flags (or migrated out of the flag service entirely).

**metered entitlement** — An entitlement with a numeric limit tied to usage (e.g., "10,000 API calls/month," "5 seats"), requiring metering to track consumption against the limit, as opposed to a simple boolean entitlement.

**metering** — The process of measuring and recording a customer's actual usage of a resource or feature, used to enforce metered entitlements and/or for usage-based billing.

**ops toggle** — A flag type used to control operational behavior (e.g., disabling a subsystem, switching a backend, throttling a queue) rather than a user-facing feature. Kill switches are the canonical ops toggle.

**packaging** — How a company bundles features, limits, and support into named plans/tiers for sale (deciding what goes in Free vs Pro vs Enterprise). Packaging decisions are the upstream business input that entitlements ultimately encode in the product.

**percentage rollout** — A progressive rollout mechanism that serves a variation to a specified percentage of users (e.g., 5%, then 25%, then 100%), typically with sticky bucketing so each user consistently lands on the same side.

**permission toggle** — A flag type that gates access to a feature based on who the user/account is (role, plan, entitlement) rather than a rollout percentage — functionally the flag-shaped implementation of an entitlement check.

**plan** — A named bundle of features, limits, and price that a customer subscribes to (e.g., Free, Pro, Enterprise). Plans are what entitlements are ultimately derived from.

**primary metric** — The single metric an experiment is designed to move and is judged on (e.g., conversion rate, revenue per user) — decided before the experiment runs to avoid cherry-picking after the fact.

**progressive rollout** — The general practice of releasing a change to gradually larger portions of traffic/users over time (via percentage rollout, ramp, or canary) instead of flipping it on for everyone at once, so problems are caught at small blast radius.

**quota** — A specific numeric ceiling a customer is entitled to (e.g., "1,000 rows," "3 projects") — the concrete number that a metered entitlement enforces.

**ramp** — The act of increasing a progressive rollout's exposure over time (e.g., ramping from 1% to 10% to 50% to 100%), often with defined checkpoints or automated criteria for advancing.

**random assignment** — Assigning each user to an experiment variation via a randomization process (rather than by explicit targeting), so that variation groups are statistically comparable and any measured difference can be attributed to the variation itself.

**release** — The point at which a shipped feature becomes visible/available to users — which, with flags, can happen well after deploy, and can happen gradually rather than all at once.

**release toggle** — A flag type used to hide in-progress or newly deployed work from users until it's ready, decoupling deploy from release. The canonical "meant to be short-lived and deleted after full rollout" flag.

**sample ratio mismatch** — A red flag in experiment analysis where the actual observed split between variations differs from the intended assignment ratio (e.g., 60/40 instead of 50/50) by more than chance would explain — usually signals a bug in randomization, exposure logging, or filtering, and invalidates the experiment's results until resolved.

**segment** — A named, reusable group of users/accounts defined by shared attributes (e.g., "enterprise accounts in EU," "beta testers"), used as a building block in targeting rules across multiple flags.

**short-lived flag** — A flag intended to exist only for the duration of a rollout or experiment and then be deleted — the healthy default lifecycle for release toggles and experiment toggles, in contrast to long-lived flags.

**statistical significance** — A measure of how likely an observed difference between experiment variations is to be due to chance rather than a real effect, typically expressed via a p-value or confidence interval threshold agreed on before the experiment runs.

**sticky bucketing** — Ensuring a given user is consistently assigned to the same variation across sessions/requests (usually via a hash of their user id), so their experience doesn't flicker between variations during a rollout or experiment.

**stale flag** — A flag left in code long after its rollout or experiment concluded, whose purpose nobody remembers and whose branches may no longer reflect any live decision — the primary hazard flag cleanup discipline exists to prevent.

**targeting rule** — A condition (based on the evaluation context — user attributes, segment membership, plan, etc.) that determines which variation a flag serves to a given request.

**tier** — Often used interchangeably with "plan," or to describe a level within a plan structure (e.g., pricing tiers within an Enterprise plan) — the label for a bundled level of entitlements.

**trunk-based development** — A source-control practice of merging small changes directly into the main branch frequently, rather than long-lived feature branches, relying on feature flags (release toggles) to keep unfinished work hidden from users in production.

**variation** — One of the possible values a flag can return (e.g., "control" and "treatment," or "red-button" vs "blue-button," or simply true/false) — targeting rules and rollout percentages decide which variation a given evaluation resolves to.
