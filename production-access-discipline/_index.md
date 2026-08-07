# Production Access Discipline

This guide is for anyone who can currently reach a production system from their own laptop — by SSH, by a shared credential, by a VPN that only decides in-or-out — and wants that path to be an intentional, bounded, revocable thing instead of an ambient fact of life. It applies whether "production" is a single droplet running a side project or a fleet behind an enterprise SSO.

The load-bearing idea: the access layer is a security boundary you harden **once**, and that hardening pays for years. Application-level security has to be re-earned on every feature, every dependency bump, every new endpoint — it decays continuously. The path a human takes to reach the running system is different: fix it — identity, short-lived credentials, a brokered session, an audit trail — and it stays fixed while everything built on top of it changes underneath it. This guide is about that one seam.

It deliberately leaves out how secrets themselves are stored, rotated, and injected once an identity is authorized to use them — that's [../secrets-management/_index.md](../secrets-management/_index.md). It leaves out how environments (dev/staging/prod) are separated and promoted — that's [../environments/_index.md](../environments/_index.md). And it leaves out the human operational rituals — on-call, incident runbooks, change review — that surround an access event rather than gate it — that's [../processes/_index.md](../processes/_index.md).

## Start here

- [./rubric.md](./rubric.md) — how mastery of this ladder is assessed at each tier
- [./concepts.md](./concepts.md) — the core mental models before touching any lesson
- [./high-level-lesson.md](./high-level-lesson.md) — the whole guide compressed to one pass
- [./dictionary.md](./dictionary.md) — terms defined once, referenced everywhere
- [./tools.md](./tools.md) — the actual products and services named across the ladder
- [./debug.md](./debug.md) — when an access path breaks, how to find out why

## The ladder

| Lesson | Tier | What you'll be able to do |
|---|---|---|
| [L01 — Deployment Is What Makes It Real](./lessons/L01-deployment-makes-it-real.md) | Beginner | See the access layer as a security boundary in its own right, and inventory every real path from your own machine into production |
| [L02 — The Red Flags, Catalogued](./lessons/L02-red-flags-catalogued.md) | Novice | Name the unmanaged-access habits you're carrying, why each one is a real liability, and kill one this week |
| [L03 — Identity Before Access](./lessons/L03-identity-before-access.md) | Novice | Make every privileged action attributable to a named human — SSO, MFA, no shared credentials, no root login |
| [L04 — The Access Layer — One Seam to Harden](./lessons/L04-the-access-layer.md) | Intermediate | Replace a raw SSH hop with a brokered, per-identity, revocable session, and close inbound 22 for real |
| [L05 — Short-Lived Everything](./lessons/L05-short-lived-everything.md) | Intermediate | Move from static keys to ephemeral credentials by default, and audit/expire every long-lived credential you hold |
| [L06 — Just-in-Time and Break-Glass](./lessons/L06-jit-and-break-glass.md) | Intermediate | Stand up eligible-but-not-active elevation with a bounded window, plus a break-glass path that alerts loudly on use |
| [L07 — Network-Level Security You Should Be Conscious Of](./lessons/L07-network-level-defence.md) | Advanced | Bind the database to private/localhost only, prove it from outside, and explain why the network layer still matters under zero trust |
| [L08 — Audit, Attribution, and Proving It](./lessons/L08-audit-attribution-proof.md) | Advanced | Ship auth/sudo logs off-box, alert on interactive login, and answer "who touched prod at 03:00" with evidence |
| [L09 — Operating Without Standing Access](./lessons/L09-operating-without-standing-access.md) | Expert | Do real operational work without logging in — pipelines, runbooks, read replicas — by converting one recurring SSH task into a pipeline job |
| [L10 — Designing the Regime](./lessons/L10-designing-the-regime.md) | Master | Choose and sequence an access model proportional to your org, and write a one-page access policy that closes your own gaps |

## Companion guides

- [../secrets-management/_index.md](../secrets-management/_index.md) — once an identity is authorized, this is how the actual credentials it uses are stored, rotated, and injected
- [../environments/_index.md](../environments/_index.md) — the dev/staging/prod boundary this guide assumes already exists and is protecting the "prod" side of
- [../networking/_index.md](../networking/_index.md) — the general networking foundation that L07's segmentation and private-networking practices build on
- [../tailscale/_index.md](../tailscale/_index.md) — the specific mesh-VPN tool used as a worked example for closing inbound SSH in L04
- [../threat-modeling/_index.md](../threat-modeling/_index.md) — the discipline for deciding which of this guide's controls actually matter for your blast radius
- [../incident-response/_index.md](../incident-response/_index.md) — what happens after an access event goes wrong, using the audit trail this guide builds in L08
- [../aws/_index.md](../aws/_index.md) — home of IAM Identity Center, SSM Session Manager, and PIM-adjacent tooling referenced in L04 and L06
- [../azure/_index.md](../azure/_index.md) — home of Entra PIM and Azure Bastion, the identity-aware proxy and JIT tooling referenced in L04 and L06
- [../cicd-pipelines/_index.md](../cicd-pipelines/_index.md) — where deploys-through-pipelines-not-hands, the core move of L09, actually lives
- [../occupational-hazards/_index.md](../occupational-hazards/_index.md) — the wider catalogue of habits-that-feel-reasonable-but-aren't that L02's red flags belong to
