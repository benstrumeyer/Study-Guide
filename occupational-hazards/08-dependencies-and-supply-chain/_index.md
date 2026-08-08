# Dependencies & Supply Chain

> Every dependency is code you ship but did not write — cheap to vet upfront, catastrophic when a typosquatted package, unpinned bump, or abandoned maintainer compromises your build silently.

---

### Adding & Pinning

- **Adding a dependency for a 10-line utility** — Inline the code instead; a dependency adds a transitive graph, license obligation, and ongoing maintenance burden that far outweighs copying 10 lines.
- **Unpinned version ranges (`^`, `~`, `*`)** — Pin to an exact version in your manifest (`"lodash": "4.17.21"`) and commit the lockfile; ranges mean a fresh `npm install` or `pip install` can silently change behavior between runs.

```json
{
  "dependencies": {
    "lodash": "4.17.21"
  }
}
```
*Exact version, no `^`/`~` range — paired with a committed, CI-enforced lockfile.*
- **No lockfile committed or enforced in CI** — Commit `package-lock.json` / `poetry.lock` / `Cargo.lock` and add a CI step that fails if the lockfile is out of sync (`npm ci`, `pip install --require-hashes`, `cargo fetch --locked`).
- **Pulling latest base images (`FROM node:latest`)** — Pin to an image digest (`FROM node:20.14.0@sha256:<digest>`) so your container build is reproducible and cannot be silently replaced upstream.

---

### Trust & Provenance

- **Auto-merging dependency update PRs without testing** — Require at least your full test suite to pass before merging any bot-generated update (Dependabot, Renovate); treat a dep bump as a code change, not a maintenance chore.
- **Trusting an npm/PyPI package without checking it** — Before `npm install <pkg>`: check download trends on npmtrends.com, inspect the source repo, confirm the publisher identity matches, and run `npm audit` immediately after.
- **Skipping transitive deps and postinstall scripts** — Run `npm ls` or `pip-tree` to review the full dependency graph; audit `postinstall` / `prepare` hooks in `package.json` of new packages — arbitrary code runs at install time.
- **No SBOM or provenance record** — Generate a Software Bill of Materials on every release (`cyclonedx-npm`, `syft`, or GitHub's `actions/attest-build-provenance`) so you can answer "what exact versions did we ship?" after an incident.

---

### Maintenance

- **Stale dependencies carrying known CVEs** — Run `npm audit` / `pip-audit` / `trivy` in CI and block merges on high/critical findings; treat security debt like failing tests.
- **Depending on abandoned or single-maintainer packages** — Check last commit date, open-issue velocity, and bus factor before adopting; prefer packages with multiple active maintainers or foundation backing.
- **No process when a dep is yanked or taken over** — Maintain a documented runbook: subscribe to GitHub advisories for your dependencies, and define an SLA (e.g., critical CVE patched within 24 hours) before you need it.
- **Vendoring a fork and never tracking upstream security fixes** — If you vendor or fork, create a recurring calendar task (monthly minimum) to diff against upstream `CHANGELOG` and backport security fixes; note the upstream ref in the vendored directory's README.
- **Using package popularity as a proxy for safety** — Download counts reflect marketing, not security; a package with 10M weekly downloads has been typosquatted and taken over before — always verify publisher identity and inspect source regardless of popularity.

---

## Pre-flight checklist

- [ ] **Adding a dep?** Could you inline it in < 20 lines? Check publisher, source, postinstall hooks, and `npm audit` before committing.
- [ ] **Versions pinned?** Exact versions in manifest + lockfile committed + CI uses `npm ci` / `--locked`.
- [ ] **Base images pinned to digest?** `FROM image:tag@sha256:...` not `latest`.
- [ ] **Dep update PR?** Full test suite green before merge — no auto-merge without tests.
- [ ] **Transitive graph reviewed?** Run `npm ls` / `pip-tree`; inspect any `postinstall` scripts in new packages.
- [ ] **SBOM generated on release?** Can you answer "what exact versions shipped?" for this build?
- [ ] **`npm audit` / `pip-audit` in CI?** High/critical findings block the build.
- [ ] **Package maintainer health checked?** Last commit, multiple maintainers, no recent ownership transfer.
- [ ] **Vendored fork?** Upstream security diff scheduled on calendar.
