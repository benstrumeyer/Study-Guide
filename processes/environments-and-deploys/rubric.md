# Environments, Config & Deploy Safety — Build Once, Promote Many — Rubric

## How to use this

Rate yourself 1–10 on each dimension below. Be honest — this maps directly to the ten rungs of the concepts guide. A score of 1–3 means you have the vocabulary but not the habit; 4–7 means you apply the principle under pressure but still have gaps; 8–10 means the behavior is reflexive and you can teach it. Total your scores, note where you bottomed out, and use those rungs as your study target before the interview.

---

## 1. Change-Risk Awareness (Rung 1)

**1–3 (low):** Treats a deploy like pressing Save in a document editor. Assumes outages come from traffic spikes or vendor issues; is surprised when a self-inflicted config change takes down an integration. Cannot name the scariest failure mode for a PII-heavy research panel.

**8–10 (high):** Reflexively treats every deploy, config edit, and schema migration as the riskiest event of the day. Names blast radius before touching anything. Calls the silent, undetected PII break — the one nobody notices until a compliance audit — the thing to fear most, not a noisy 500 error.

Moving up looks like: before any change, writing one sentence that describes what breaks and who is affected if the change goes wrong.

---

## 2. Environment Ladder Discipline (Rung 2)

**1–3 (low):** Conflates environments or works directly on prod because "it's faster." Cannot articulate what each rung is for, what data class lives there, or who is allowed to touch it.

**8–10 (high):** Runs a clean local → dev → staging → prod ladder, knows the purpose, data class, and access rules of each rung by heart, and never does on prod what belonged one rung below. Treats a direct prod edit as a process failure, not a shortcut.

Moving up looks like: writing a one-page environment charter that assigns a data class, an allowed-access list, and a purpose statement to each rung — and posting it somewhere the whole team can see it.

---

## 3. Parity Rigor (Rung 3)

**1–3 (low):** Calls a half-configured sandbox "staging" and trusts green results from it. Unaware of which mismatches between environments hide bugs until they explode in prod.

**8–10 (high):** Maintains a parity checklist spanning runtime version, schema state, integration wiring, config shape, and data volume/shape. Knows perfect parity is impossible on a real glue stack and consciously prioritizes the dimensions that have historically bitten the team, documenting accepted gaps explicitly.

Moving up looks like: producing a parity delta document that lists every known difference between staging and prod, with a risk rating and a mitigation for each.

---

## 4. Config & Secret Hygiene (Rung 4)

**1–3 (low):** Hardcodes environment-specific values, pastes prod API keys into AI-generated scaffolding, or commits secrets to version control. Does not distinguish config (safe to version) from secrets (must be vaulted).

**8–10 (high):** Keeps code identical across environments with config injected at deploy time via environment variables or a secrets manager. Never lets a prod key near a repository. When a key is found committed, rotates it (not just deletes it) and treats the rotation as a non-negotiable first step before any cleanup.

Moving up looks like: auditing one AI-generated integration project for hardcoded values and replacing every instance with an injected variable, then documenting the pattern for the next project.

---

## 5. Artifact Immutability — Build Once (Rung 5)

**1–3 (low):** Rebuilds the application separately for dev, staging, and prod — each potentially producing different behavior. Cannot name the commit or build version currently running in prod.

**8–10 (high):** Builds one immutable, versioned artifact and promotes those exact bytes up the ladder. Knows the live commit SHA and build ID by name at any moment. Where the platform forces a rebuild (e.g., certain serverless/edge targets), documents the gap and uses pinned dependency locks and reproducible build configs to minimize divergence.

Moving up looks like: adding a `/version` endpoint or a build-info artifact that exposes the commit SHA and build timestamp, so prod's identity is always answerable in seconds.

---

## 6. Pipeline Structure & Gating (Rung 6)

**1–3 (low):** Deploys by hand with steps remembered from memory. Checks are skippable under time pressure. A failed test or scan step passes silently downstream because nobody wired a fail-closed gate.

**8–10 (high):** Runs a build → test → scan → deploy conveyor where every gate is fail-closed: the belt stops on any failure and nothing reaches the next stage until the prior one is green. Discipline lives in automation, not in anyone's memory or willpower.

Moving up looks like: identifying the one manual step that is most often skipped under pressure and writing it into the pipeline as a required, automated check.

---

## 7. Pipeline-as-Code & Migration Safety (Rung 7)

**1–3 (low):** Pipeline is clicked together in a CI console that no one can audit or reproduce. Migrations are applied blind against prod, sometimes destructively, with no rollback plan and no test against a prod-shaped dataset.

**8–10 (high):** Pipeline definition lives in version control, is reviewed in PRs, and is fully reproducible. Migrations are first-class artifacts: written additive-first, tested against a prod-shaped snapshot, gated behind a required approval before touching prod, and never destructive without an explicit forward-only plan and stakeholder sign-off.

Moving up looks like: checking the current pipeline definition into source control (if it isn't already) and writing the first migration that runs through a staging snapshot before it touches prod data.

---

## 8. CI/CD Model Fit & the Human Gate (Rung 8)

**1–3 (low):** Uses "CI/CD" as one word with no clear distinction between continuous integration, continuous delivery, and continuous deployment. Either ships everything automatically to prod with no gate, or has no automated model at all.

**8–10 (high):** Defines the three precisely: CI validates every commit; continuous delivery produces a deploy-ready artifact after every green build; continuous deployment removes the human gate entirely. Deliberately runs continuous delivery — not deployment — for any change that touches PII, financial incentive payouts, or biometric video data, and articulates exactly where the human gate may someday relax and where it must stay forever.

Moving up looks like: writing a one-paragraph policy statement that names which change categories require a human approval gate and which may flow automatically, and getting a stakeholder to sign it.

---

## 9. Rollback Readiness (Rung 9)

**1–3 (low):** Rollback is an unrehearsed scramble or a full rebuild from source. Unaware that an irreversible schema migration can make a code rollback impossible even when the artifact is sitting there ready to go.

**8–10 (high):** Rollback is a rehearsed, documented procedure that repoints traffic or the runtime to a known-good immutable artifact. Distinguishes rollback (revert to prior version) from roll-forward (cut a new fix forward) and chooses deliberately between them. Designs migrations additively — expand/contract pattern — specifically to preserve the rollback option for the code layer even while the schema evolves.

Moving up looks like: running a rollback drill in staging — triggering a bad deploy, then executing the rollback procedure against the clock — and documenting the result, including what the migration constraint actually prevented.

---

## 10. Preview Environments & No Accidental Prod (Rung 10)

**1–3 (low):** Tests changes against prod resources by accident — a misconfigured env var, a hardcoded URL, or a shared staging database that points at real participant records. Previews, if they exist at all, are wired to live data.

**8–10 (high):** Every feature branch or pull request gets a prod-shaped preview environment wired to safe, non-prod resources via per-branch environment variable injection. Accidental testing-in-prod is structurally impossible, not just policy-prohibited. No real GEG participant record is ever touched by a preview or a test run.

Moving up looks like: setting up one preview environment for a current project, verifying it resolves to non-prod resources for every integration, and documenting the env-var pattern so it becomes the team default.

---

## 11. Legibility to the Non-Technical Owner (Rungs 1 & 10)

**1–3 (low):** Explains deploys in engineering jargon. The operations owner cannot tell what changed, who approved it, how to undo it, or whether her panel data was exposed. She has to ask a developer every time.

**8–10 (high):** Produces a change log and deploy-safety brief in the owner's language after every significant change: what changed, when, who approved it, what the undo path is, and whether any participant PII was in scope. Can deliver the one sentence she must believe — "I won't make your integrations and your data my mess" — and back it with receipts she can read herself.

Moving up looks like: drafting a one-page deploy brief template in plain English, filling it out for the last deploy that touched participant data, and asking a non-technical colleague whether it answers their questions without follow-up.

---

## 12. Honesty About Tradeoffs

**1–3 (low):** Presents textbook ideals — perfect parity, fully automated continuous deployment, binary artifact immutability — as if they are always achievable on any stack. Does not acknowledge the realities of AI-generated glue code, Supabase-hosted schemas, or third-party SaaS integrations.

**8–10 (high):** Names exactly where the ideal breaks on a real AI-glued, Supabase-backed, webhook-wired estate — and teaches the graceful degradation: pinned dependency versions as a parity substitute, prioritized parity dimensions over exhaustive parity, documented and risk-rated gaps, and additive migrations as a rollback preservative. Holds the principle while adapting the practice.

Moving up looks like: auditing one current project against each rung's ideal, writing down every place the ideal is not met, rating each gap by risk, and proposing the lowest-cost mitigation for the top three.
