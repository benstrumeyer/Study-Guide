# Ruthless Prioritization When Everything Is Yours

> When the entire backlog belongs to one person, prioritization stops being a planning exercise and becomes a survival skill.

**Tier:** Core · **Lesson handle:** prioritization

---

## Intuition

You will never finish the list. That is not a failure state — it is the permanent condition. Every engineer at a 100-person company has more requests than capacity. You have that problem *and* no one to absorb the overflow. There is no junior to hand the ticket to, no teammate to run parallel, no manager to buffer the interrupt.

The default failure mode is silent overcommitment: you say yes to everything, half of it stalls, and trust with leadership erodes because "Ben said he'd do it and it didn't happen." The fix is not to work harder. It is to make the triage visible, make the trade-offs explicit, and get leadership aligned on what's falling off before it falls off.

Prioritization is also how you protect the quality of what you *do* ship. A distracted engineer who is context-switching between five half-finished things makes architecture mistakes that take months to undo (see [L06-operational-safety](../../only-engineer/lessons/L06-operational-safety.md) on blast radius). Ruthless prioritization is your blast-radius prevention upstream.

---

## What's actually happening

### The interrupt tax is larger than it looks

Every time someone pulls you into Slack, a bug report, or a "quick question," you don't just lose five minutes. You lose the mental state you were building. Research on deep work consistently shows that recovery to full focus after an interrupt takes 15–25 minutes. Three interrupts in a morning = no meaningful maker-time that day.

At a non-technical company, you are also the de-facto IT help desk, the data person, the "can you just pull that report" person, and the person who gets looped in on vendor calls. Nobody is being malicious — they just don't know who else to ask. If you don't design your availability explicitly, the company will design it for you, and it will look like 100% reactive support.

### Urgent vs. important when you're the only filter

| | Urgent | Not urgent |
|---|---|---|
| **Important** | Production outage, data loss, security incident | Architecture decisions, reliability work, documentation, reducing tech debt |
| **Not important** | Most Slack pings, most "quick questions," most "while you're at it" requests | Speculative features, premature optimization, nice-to-haves |

The trap: everything feels urgent when it arrives in your DMs. The non-technical colleague sending the message isn't triaging — they're just asking. You are the triage layer. If you don't actively sort the matrix, you spend all your time in the top-right quadrant (urgent / not important) and important-but-not-urgent work never happens. That's where reliability, documentation, and bus-factor reduction live — the work that protects you (see [L09-documentation-as-survival](../../only-engineer/lessons/L09-documentation-as-survival.md)).

### Impact × Effort × Reversibility

Your triage rubric needs three axes, not two:

- **Impact**: What breaks, or what opportunity is missed, if this doesn't happen? Quantify where possible — revenue, user count, regulatory risk, team hours saved.
- **Effort**: Honest estimate in hours, including integration, testing, and the inevitable yak-shave. The first estimate is usually wrong; double it for anything touching infrastructure.
- **Reversibility**: Can this be undone cheaply if it's wrong? Irreversible decisions (schema migrations, vendor lock-in, public API contracts) deserve more runway than reversible ones, even if they score high on impact/effort.

A high-impact, low-effort, reversible item goes now. A high-impact, high-effort, irreversible item needs a decision document and calendar space — not a reactive yes in Slack (that decision dynamic lives in [L04-owning-decisions-solo](../../only-engineer/lessons/L04-owning-decisions-solo.md)).

---

## The workflow (copy this)

### Step 1 — Maintain one canonical list

All requests go into a single place: a Notion page, a Linear board, a GitHub Projects board — pick one and make it the only place. When a request arrives by Slack, email, or in-person, it goes on the list or it doesn't exist. This is not bureaucracy. It is the physical constraint that makes triage possible.

### Step 2 — Score on entry, not on execution

When a new item lands, immediately tag it:

| Field | Options |
|---|---|
| Impact | High / Medium / Low |
| Effort | Small (< 4h) / Medium (1–3d) / Large (> 3d) |
| Reversibility | Easily reversible / Costly to undo / Irreversible |
| Requestor urgency | Blocking someone now / Needed this week / Needed this quarter / Nice to have |
| Category | Feature / Reliability / Security / Compliance / Ops/IT / Debt |

### Step 3 — Keep three explicit buckets visible to leadership

This is the artifact. Update it weekly. Share it in your team channel or a standing ops doc. Do not keep it in your head.

**Current commitments** — the 2–4 things you are actively working on this sprint/week. Nothing else gets your maker-time.

**Explicitly deferred** — items that are real, prioritized, but not scheduled yet. They have a reason attached: "waiting on vendor contract," "after the Q3 launch," "needs product decision first."

**Declined / dropped** — items you have explicitly decided not to do, with a one-line rationale. These should never silently disappear. Visibility here is self-protection: when someone asks "whatever happened to X," you have a documented answer.

### Step 4 — Use "yes, and here is what falls off"

When a new request arrives and your commitments are full, the response is not "no" and not silent overcommitment. It is:

> "Yes, I can do that. To fit it in this week, I'll need to push [specific deferred item] to next week. Does that trade-off work for you?"

This does two things: it makes the cost of the yes concrete, and it gives the requestor agency over the trade-off instead of leaving them surprised later. If they say "no, don't push X," they have just prioritized for you.

### Step 5 — Protect maker-time structurally

- Block 3–4 hours of focus time on your calendar, 4 days a week. Treat it as a meeting you can't move.
- Set Slack to do-not-disturb during those blocks. Post your availability window publicly ("I check Slack at 9am, 12pm, and 4pm").
- Batch async requests: answer Slack threads in the designated windows, not on arrival.
- Define a real escalation path for emergencies: one channel (#incidents or similar) that you monitor live. Everything else is async.

This isn't about being unavailable. It's about making your availability legible so that colleagues know when to expect you, and so you can actually ship the important work (see [L05-managing-up-and-sideways](../../only-engineer/lessons/L05-managing-up-and-sideways.md) for how to communicate this upward).

---

## Produce the artifact

**The Prioritization Board** — a living doc, updated at minimum weekly, shared with leadership.

Here is a minimal template. Keep it in whatever tool your company already uses.

---

### Current commitments (this week)

| Item | Why now | Est. done |
|---|---|---|
| Migrate auth tokens to short-lived JWTs | Security audit finding, compliance deadline | Fri |
| Fix export crash on reports > 10k rows | Blocks sales demo Thursday | Wed |

### Explicitly deferred

| Item | Why deferred | Revisit |
|---|---|---|
| SSO integration | Waiting on vendor quote | Next sprint |
| Automated nightly DB backup | Blocked by infra cost approval | When approved |
| Admin dashboard v2 | Lower priority than auth work | Q4 |

### Declined / dropped

| Item | Reason |
|---|---|
| Custom CSV importer for one client | Engineering cost > client value; recommended manual import for now |
| Slack bot for internal notifications | Ops team has a no-code tool that does this already |

---

The board is also a communication tool. When a VP asks "why isn't X done yet," you don't defend yourself — you open the board and point. Either X is in deferred with a clear reason, or it was triaged lower than items that are done. The conversation becomes about priorities, not about your output.

---

## Pitfalls

**Pitfall 1 — The verbal yes without updating the board.**
Someone asks in a hallway conversation, you say "sure, I'll take a look." It never lands on the list. Three weeks later it surfaces as a broken promise. Discipline: every yes gets written down within the hour, or it doesn't count.

**Pitfall 2 — Keeping the board in your head.**
A private Notion page only you can see is almost as bad as no system. Leadership needs to see the trade-offs to trust your triage. Visibility is not overhead — it is the mechanism that prevents the "why isn't X done" conversation from being adversarial.

**Pitfall 3 — Filling all your capacity with commitments.**
If you commit to 100% of your available hours, any interrupt blows your week. Cap explicit commitments at ~70% of your real capacity. The rest absorbs the emergencies you can't forecast.

**Pitfall 4 — Treating all requestors as equal urgency.**
A CEO ping and a sales rep ping are not the same organizational priority, even if they arrive in the same channel. Calibrate requestor weight to business impact, not communication volume.

**Pitfall 5 — Never revisiting the deferred list.**
Items that stay in deferred indefinitely become invisible technical debt. Schedule a monthly pass: promote, drop, or flag for a conversation. Stale deferred items breed resentment.

**Pitfall 6 — Using the board as a shield instead of a tool.**
The point is transparency and shared prioritization, not "I documented why I didn't do it." If something important keeps getting deferred, escalate the conversation — don't just keep re-deferring it (see [L07-saying-no-and-boundaries](../../only-engineer/lessons/L07-saying-no-and-boundaries.md)).

---

## Terms used

**Maker-time** — Extended uninterrupted blocks reserved for deep implementation work, as distinct from manager-time (reactive, meeting-heavy). Coined by Paul Graham; foundational to the interrupt-tax problem.

**Interrupt tax** — The hidden cost of context switches. Each interrupt doesn't just cost its duration; it costs the re-focus time on the other side.

**Triage** — Medical term adopted in engineering: the rapid sorting of incoming work by severity and urgency to route each item to the right response (now / scheduled / deferred / declined).

**Explicit deferred** — A named, visible holding state for real work that is not currently scheduled. The alternative — letting items disappear — destroys trust.

**Bus factor** — The number of people who would need to be hit by a bus before the system becomes unmaintainable. When you're the only engineer, it is 1. Addressed directly in [L06-operational-safety](../../only-engineer/lessons/L06-operational-safety.md).

**Reversibility** — The degree to which a decision or change can be undone cheaply. A core axis in prioritization because irreversible work warrants more deliberation regardless of urgency.

**RICE scoring** — A common prioritization framework: Reach × Impact × Confidence ÷ Effort. Useful as a starting template; adapt it to include reversibility for infrastructure decisions.

---

## Going deeper

- **"Staff Engineer" — Will Larson.** The chapter on staff-plus execution patterns covers how senior engineers manage their own work queue without a team structure. The solo-engineer problem is an extreme version of this.

- **"Deep Work" — Cal Newport.** The empirical case for maker-time blocks and the cognitive cost of the always-on interrupt culture. Directly applicable to the availability design problem above.

- **"The Eisenhower Matrix"** (urgent/important quadrant) — The original framing behind the triage table in this lesson. Widely documented; a simple tool to make visible in a shared doc with leadership.

- **RICE scoring** — Documented by Intercom; a lightweight numerical rubric (Reach, Impact, Confidence, Effort) for ranking items when gut instinct isn't sufficient. Extend with a reversibility column for engineering-specific decisions.
