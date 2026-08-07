# Test Data Management — Dictionary

Every term used across this guide, defined in plain English and sorted alphabetically.

---

- **Anonymization**: Irreversibly stripping or transforming data so the original individual cannot be identified, even by the party that produced it. Properly anonymized data carries no re-identification risk by definition; if it can be traced back with extra effort, it wasn't truly anonymized.

- **Approval testing**: A workflow where a human explicitly reviews and accepts ("approves") a proposed change to a golden file before it becomes the new expected baseline. The discipline lives entirely in how seriously that review is taken — an approval workflow with no real scrutiny is just a rubber stamp with extra steps.

- **Builder**: An object-construction pattern that lets a caller override only the fields it cares about while a fluent, chainable API fills in sensible defaults for the rest. Builders are typically more flexible than factories for constructing many small variations of the same object shape.

- **Data masking**: A pipeline or process that transforms a real (often production) dataset into a safe-to-use version by obscuring, substituting, or redacting sensitive fields, while trying to preserve the data's overall shape and usefulness for testing.

- **Data ownership model**: An explicit answer to who is responsible for a given piece of shared test-data infrastructure — who maintains it, who approves changes, and who gets paged when it breaks. Without an ownership model, shared test-data tooling tends to rot because everyone assumes someone else owns it.

- **Data skew / distribution fidelity**: How closely the shape of a generated dataset — value frequencies, outliers, category proportions — matches the real-world distribution it's meant to stand in for. A synthetic dataset with no skew (every value equally likely) can pass single-row validity checks while being useless for load or data-quality testing.

- **Data subsetting**: Extracting a smaller, representative slice of a larger dataset (often production) for use in a lower environment, instead of copying the whole thing. Subsetting trades full realism for lower cost, faster refresh, and reduced compliance exposure.

- **Environment parity (data)**: The degree to which the data in one environment (local, CI, staging) resembles the data in another, especially production. Perfect parity is rarely worth its cost; the real skill is deciding how much parity each tier actually needs.

- **Factory**: A function or class whose job is to construct a valid instance of a domain object with reasonable defaults, usually accepting overrides for the specific fields a given test cares about. Factories exist so that "make me a valid User" doesn't require restating every field at every call site.

- **Fixture**: A piece of test data or test-environment setup that's prepared ahead of time and reused across tests — often a static file, a database row, or a function that returns a fixed object. Fixtures are simple and predictable but tend to become a coupling point once many tests start depending on the exact same shared instance.

- **Fixture drift**: The gradual divergence between a fixture (or golden file) and the current expected reality of the system, usually because the underlying behavior changed but the fixture was never deliberately updated. Undetected drift means the fixture is silently testing the wrong thing.

- **Golden data / golden file**: A canonical, version-controlled artifact representing the expected output of some behavior, checked into the repo and diffed against on every test run. A golden file's value depends entirely on the discipline around when and how it gets re-approved.

- **Hermetic test**: A test that runs in complete isolation from anything outside its own control — no shared mutable state, no dependency on execution order, no leakage into or out of other tests or runs. Hermetic tests can run in any order, in parallel, and on any machine, and always produce the same result.

- **Idempotent seeding**: The property of a seed script that produces the same end state no matter how many times it's run — running it twice doesn't create duplicate rows or fail on a constraint violation. Idempotency is what makes a seed script safe to run repeatedly in local dev and CI without manual cleanup.

- **PII (personally identifiable information)**: Any data that could be used, alone or combined with other data, to identify a specific individual — names, emails, government IDs, precise location, and more subtle combinations of otherwise-innocuous fields. PII is the trigger for most data-protection and compliance obligations around test environments.

- **Pseudonymization**: Replacing identifying fields with consistent substitute values (tokens, hashes, or synthetic look-alikes) in a way that is technically reversible with a separately held key or mapping. Unlike anonymization, pseudonymized data is still considered personal data under most privacy regimes because re-identification remains possible.

- **Re-identification risk**: The danger that a supposedly de-identified dataset can still be traced back to a real individual, often by cross-referencing it against other available data (a classic failure mode even for "anonymized" datasets). Assessing re-identification risk means asking what an attacker with auxiliary data could reconstruct, not just whether direct identifiers were removed.

- **Referential integrity (test data)**: The property that relationships between generated or seeded records remain valid — every foreign key points to a row that actually exists, every parent-child relationship makes sense. Referential integrity matters as much at scale (thousands of synthetic rows) as it does for a single hand-crafted fixture.

- **Seed script**: A script that populates a database (or other store) with a known set of data meant to represent a baseline starting state — distinct from ad hoc fixtures in that it's typically run once to stand up an entire environment rather than per-test.

- **Snapshot testing**: A specific style of golden-file testing where a test captures the current output of a piece of code (often a UI component's rendered markup) and compares future runs against that saved snapshot, flagging any difference for human review.

- **Snapshot/restore (database)**: A database-reset technique where a known-good database state is captured as a snapshot ahead of time and restored before or between test runs, instead of rebuilding the state from scratch each time. Snapshot/restore can be fast for large datasets but requires infrastructure to manage and version the snapshots themselves.

- **Synthetic data**: Data that's artificially generated rather than copied from a real source, designed to resemble real data in shape and statistical properties without containing any actual production records. Synthetic data is the primary tool for testing at scale without carrying real PII.

- **Testcontainers / ephemeral container**: A pattern (and specific library family) for spinning up a real, disposable instance of a dependency — a database, a message queue — in a container for the lifetime of a test run, then discarding it. Ephemeral containers buy near-production realism with strong isolation, at the cost of startup time.

- **Test isolation**: The broader property, of which hermeticity is the strict form, that one test's setup, execution, and teardown don't affect the outcome of any other test. Isolation is what makes a suite safe to parallelize and reorder.

- **Test-data-as-a-platform**: The organizational stance that test-data construction, seeding, and generation are treated as a maintained, self-service internal product — with an owner, a versioned API, and documentation — rather than something every team reinvents from scratch.

- **Transactional rollback (test wrapper)**: A database-reset technique where each test runs inside a database transaction that's rolled back at the end, so nothing the test wrote is ever actually committed. It's typically the fastest reset strategy for a single-database test suite, but it doesn't work cleanly across process or connection boundaries.

- **Truncate-between-tests**: A database-reset technique where tables are emptied (truncated) between tests or test runs, rather than relying on transaction rollback. It's slower than transactional rollback but works in situations rollback can't, such as tests that span multiple connections or that must actually commit.
