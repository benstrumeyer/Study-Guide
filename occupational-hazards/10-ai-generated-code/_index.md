# AI-Generated Code

> A confident junior who never says "I'm not sure" just drafted your production handler — the cost of reading it carefully is five minutes; the cost of skipping that read is a silent bug in prod.

---

### Trust & comprehension

- **Accepting code you cannot explain line by line** — Read every generated line before merging; if you can't explain what a block does, delete it and rewrite that part yourself or ask the model to re-explain until you can.
- **Over-trusting confident output as if confidence implied correctness** — Treat AI output like a stranger's PR: it may be plausible-sounding and still wrong; verify logic against docs, tests, or a manual trace, not tone.
- **Installing a dependency the model invented** — Before `npm install <pkg>`, verify the package exists on the registry (`npm info <pkg>`); hallucinated package names are a supply-chain attack vector.
- **Copying generated SQL/regex/shell without reading what it does** — Paste SQL into a read-only explain plan, paste shell into `shellcheck`, paste regex into a test harness with known inputs before running anything.
- **Plausible-but-wrong queries or scope errors** — For any generated query touching multiple tables or using window functions, manually trace the join path and verify the row scope; run a `SELECT COUNT(*)` sanity check before a destructive follow-up.

---

### Safety gaps in generated code

- **Missing error handling and input validation** — After accepting generated code, audit every external input and every I/O call for missing guards; generators optimize for the happy path and routinely drop error branches.
- **Hardcoded or leaked secrets in generated snippets** — Grep the output for `key`, `token`, `secret`, `password`, `Bearer`; move any value to env vars before the code ever touches version control.
- **Naive or absent auth checks in generated handlers** — For every generated route or resolver, confirm there is an explicit auth/authz check at the entry point; models frequently omit middleware or generate it as a stub comment.
- **Silent data mutations** — Read generated write paths (UPDATE, DELETE, upsert, patch) for side-effects not mentioned in your prompt; add a log or audit trail if the mutation is non-obvious to the next reader.
- **Code that subtly breaks an existing invariant** — Before merging, cross-reference generated code against your domain invariants (unique constraints, state-machine transitions, cascades); models don't know your implicit rules.

---

### Agent workflow guardrails

- **No tests written for AI-generated logic** — Write at least one unit test for every non-trivial generated function before merging; agents can pass their own made-up assertions but not yours.
- **Not diffing everything the agent changed beyond the target file** — Run `git diff --stat` and review the full diff, not just the file you asked about; agents routinely touch imports, configs, or lock files as side effects.
- **Letting an agent auto-commit or auto-merge its own output** — Never grant an agent commit or merge permissions; all commits must go through your own `git add -p` review so you see exactly what ships.
- **Trusting agent claims of success without running the code** — An agent saying "done, all tests pass" means nothing until you run the test suite yourself locally; agents frequently hallucinate green output.

---

## Pre-flight checklist

- [ ] Can explain every generated line — deleted what I can't
- [ ] Verified all dependencies exist on the real registry
- [ ] Read generated SQL/regex/shell; ran explain/shellcheck/test harness
- [ ] Grepped output for hardcoded secrets; moved to env vars
- [ ] Confirmed auth/authz check exists on every generated handler
- [ ] Audited write paths for silent mutations or broken invariants
- [ ] Wrote at least one test for non-trivial generated logic
- [ ] Ran `git diff --stat` — reviewed full diff, not just target file
- [ ] Did not give the agent commit or merge permissions
- [ ] Ran the test suite myself before calling it done
