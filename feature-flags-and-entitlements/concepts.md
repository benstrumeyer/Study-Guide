# Feature Flags & Entitlements — The Route Up

The spine of this guide is one distinction most teams get wrong: three things that look identical in code — a `flag`, an `entitlement`, and an `experiment` — have completely different **lifetimes** and **owners**. Rungs 1-2 build the base idea, rung 3 draws the central line, rungs 4-8 give each concept its own machinery, and rungs 9-10 are the discipline and architecture that keep them from rotting into a tangle.

Each rung assumes only the ones below it.

---

### Rung 1 — What a Flag Is
**Cluster:** runtime conditional; on/off branch; read at runtime vs baked at build time; the basic `if (flag)` shape.
**Handle:** A flag is an if-statement you can flip without shipping new code.
[Lesson →](./lessons/L01-what-a-flag-is.md)

### Rung 2 — Deploy vs Release
**Cluster:** deploy (code in prod, dormant) vs release (users can see it); dark launch; ship-then-reveal; flags as the enabler of trunk-based, frequent merging.
**Handle:** Deploy puts the code in production; release lets users see it — a flag cuts the wire between the two.
[Lesson →](./lessons/L02-deploy-vs-release.md)

### Rung 3 — The Three Lookalikes
**Cluster:** flag vs entitlement vs experiment; the conflation trap; classifying by lifetime and owner, not syntax; who owns which.
**Handle:** Same switch, three lifetimes — flags you delete, entitlements you keep, experiments you measure.
[Lesson →](./lessons/L03-three-lookalikes.md)

### Rung 4 — The Flag Taxonomy
**Cluster:** release / ops / permission / experiment toggles; the two axes — longevity and dynamism; matching lifespan to type.
**Handle:** Four toggles on two axes: how long it lives and how fast it changes.
[Lesson →](./lessons/L04-flag-taxonomy.md)

### Rung 5 — Targeting & Segments
**Cluster:** evaluation context; user attributes; segments; targeting rules; a flag as a function of who is asking; allow/block lists.
**Handle:** A flag is not on or off — it is a function of who is asking.
[Lesson →](./lessons/L05-targeting-and-segments.md)

### Rung 6 — Rollout & Kill Switch
**Cluster:** progressive/percentage rollout; canary; ramping; sticky bucketing; the ops kill switch for instant no-deploy shutdown.
**Handle:** Turn it up slowly; turn it off instantly.
[Lesson →](./lessons/L06-rollout-and-kill-switch.md)

### Rung 7 — Entitlements & Packaging
**Cluster:** plans, tiers, packaging; boolean vs metered entitlements; quotas and limits; where entitlement state lives (billing/plan system) and how it is synced/cached to the app.
**Handle:** Entitlements answer "what did they pay for?" — and that answer lives with billing, not inside a toggle.
[Lesson →](./lessons/L07-entitlements-and-packaging.md)

### Rung 8 — Experiments & Measurement
**Cluster:** A/B testing; random assignment; exposure logging; primary vs guardrail metrics; statistical significance; sample ratio mismatch; the experiment platform.
**Handle:** It is only an experiment if you are measuring the difference.
[Lesson →](./lessons/L08-experiments-and-measurement.md)

### Rung 9 — Flag Debt & Cleanup
**Cluster:** stale-flag hazard; dead branches and false safety; flag ownership and expiry; cleanup discipline; testing with flags and the 2^N combinatorial explosion.
**Handle:** Every short-lived flag is a promise to delete it; a stale flag is that promise, broken and wired into prod.
[Lesson →](./lessons/L09-flag-debt-and-cleanup.md)

### Rung 10 — System Architecture
**Cluster:** placing each concern in its right home (flag service vs billing vs experiment platform); build vs buy; governance and audit; safe defaults when the flag service is down; keeping the three systems separate.
**Handle:** Right concern, right home — flag service, billing, experiment tool — never one blob of `if`.
[Lesson →](./lessons/L10-system-architecture.md)
