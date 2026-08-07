# Postman

> Postman as an API development and testing tool.

## The ladder

1. [The Request Is the Whole Object](./lessons/L01-the-request-is-the-whole-object.md) — HTTP request/response anatomy inside Postman, what the app adds silently, and the honest curl boundary.
2. [Collections as the Unit of Work](./lessons/L02-collections-as-the-unit-of-work.md) — Collections, folders, ordering, examples and descriptions as the artifact everything else attaches to.
3. [Variables and the Resolution Chain](./lessons/L03-variables-and-the-resolution-chain.md) — Scope layering local→data→environment→collection→global, initial vs current values, secret type vs vault, dynamic variables.
4. [Scripts: Pre-request and Post-response](./lessons/L04-scripts-pre-request-and-post-response.md) — The unified Scripts tab, the pm.* surface, real assertions, request chaining, and the deprecated legacy APIs.
5. [Auth Helpers and the OAuth 2.0 Grant Map](./lessons/L05-auth-helpers-and-oauth2-grants.md) — Collection-level auth inheritance, the five OAuth 2.0 grant types including PKCE, and where auto-refresh does not run.
6. [Debugging: Reading What Actually Happened](./lessons/L06-debugging-what-actually-happened.md) — Console-first triage of 401s, empty variables, JWT claims, cookie-jar state, TLS/proxy failures, and the CORS boundary.
7. [The Collection Runner and Data-Driven Runs](./lessons/L07-collection-runner-and-data-driven-runs.md) — Running collections as suites, CSV/JSON data files, pm.iterationData, the data-type gotchas, and idempotent iterations.
8. [Schema Validation and the Spec](./lessons/L08-schema-validation-and-the-spec.md) — Asserting payload shape with Ajv, writing schemas with deliberate strictness, Spec Hub and OpenAPI, and why this is not contract testing.
9. [Headless: Formats, Runners, Mocks, and CI](./lessons/L09-headless-formats-runners-and-ci.md) — Collection v3 YAML vs 2.1 JSON, Postman CLI vs Newman, the headless capability gaps, mock servers, and the Postman API.
10. [Judgment: What Belongs in Postman, and What Doesn't](./lessons/L10-judgment-what-belongs-in-postman.md) — Collection hygiene as a governed system, git-connected workspaces and team roles, and deliberately routing work to curl, .http files, k6, contract brokers and code tests.

## Reference

- [Rubric](./rubric.md) — rate yourself 1-10
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
- [Tools](./tools.md) — the instrument panel
- [Debug](./debug.md) — the debugging playbook
- [High-level lesson](./high-level-lesson.md) — the whole guide as one standalone file
</content>
