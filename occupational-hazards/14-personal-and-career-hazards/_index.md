# Personal & Career Hazards

> The career landmines compound silently over years — the heroics, blame, and context-hoarding that look productive today are exactly what burn you out and cap your impact.

---

### Sustainability

- **Heroics over sustainability until trust becomes burnout** — Default to sustainable pace: scope down, push back on unrealistic deadlines, and name the tradeoff explicitly ("I can ship X by Friday or Y by next week, not both"). Trust built on heroics is fragile and demands perpetual escalation.
- **No boundaries and never taking time off** — Block PTO in the calendar and actually disconnect; set an OOO with a named backup. If the system breaks without you present, that's a design flaw to fix, not a badge of honor.
- **Tying your identity to the code you wrote** — Treat your code as the team's asset, not your monument. Welcome rewrites and deletions of your work; if a refactor deletes 500 lines you wrote, that's a win.
- **Ignoring operational and on-call work where trust is built** — Rotate on-call willingly and carry pages to completion. Ops work is where cross-team trust is earned and where you learn what your architecture actually costs at 3 AM.

---

### Blame & Learning

- **Skipping postmortems on incidents you caused** — Write the postmortem yourself when you caused the incident; own the timeline, publish it, and drive the action items to done. Silence after an outage destroys more trust than the outage itself.
- **Accepting "human error" as a postmortem root cause** — Push every postmortem past "human error" to the system condition that made the error easy to make: missing guard rail, absent runbook, no staged rollout. The fix is always structural, never "be more careful."
- **Blaming individuals instead of the system that allowed it** — In retros and postmortems, redirect from "who" to "what": what process, tooling, or review gap made this failure mode reachable? Name the system fix, assign an owner, set a due date.

---

### Leverage & Influence

- **Working on what's interesting over what's important** — Before starting new work, ask: "Is this on the critical path for the team's current objective?" If not, park it or raise it in planning. Interesting work that doesn't matter is a career trap.
- **Not building relationships outside your team** — Block 30 minutes a week for skip-levels, cross-team 1:1s, or Slack conversations with adjacent engineers. Technical influence travels through relationships, not PRs.
- **Optimizing individual output over team output** — Measure yourself by team throughput, not personal story count. Unblocking a teammate stuck for a day is usually higher leverage than shipping your next ticket.
- **Hoarding context and becoming a bus-factor liability** — Write things down immediately: decisions in ADRs, tribal knowledge in runbooks, onboarding steps in the repo wiki. If you are the only person who can answer a question, that is a bug, not seniority.
- **Chasing the seductive rewrite over the boring unblock** — Default to incremental improvement (expand/contract, strangler-fig) over full rewrites. Before proposing a rewrite, document the specific measurable problems it solves and get alignment; rewrites that lack a forcing function rarely ship.
- **Never mentoring, so your leverage stays capped at your own hands** — Actively pair with at least one junior or mid engineer per quarter: assign them real work with real stakes, give structured feedback on PRs, and celebrate when they outgrow needing you.

---

## Pre-flight checklist

- **Sustainability** — Am I doing this because it's the right call, or because I'm afraid to say no? Is there a backup who can own this while I'm out?
- **Boundaries / identity** — Would I be defensive if this code were deleted tomorrow? If yes, recalibrate.
- **On-call** — Have I closed every page I carried, not just acknowledged it?
- **Postmortem** — Did I publish a postmortem and get past "human error" to a structural fix with an assigned owner?
- **Blame** — Am I naming a person or a system gap? Only system gaps get action items.
- **Priority** — Is what I'm about to start on the team's critical path?
- **Relationships** — Have I talked to anyone outside my team this week?
- **Team output** — Is there a blocked teammate I should unblock before starting new work?
- **Bus factor** — Is this decision, context, or runbook written down somewhere others can find it?
- **Rewrite vs. unblock** — Have I written down the specific measurable problems this rewrite solves and gotten alignment?
- **Mentoring** — Do I have at least one person I'm actively growing right now?
