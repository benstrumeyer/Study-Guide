# Estimation & Communication

> Status and estimates are how an org plans around you — surfacing a slip one day late costs ten days of downstream re-planning; getting it right costs five minutes.

---

### Estimates

- **Treating an estimate as a promise** — Give a range with an explicit best/likely/worst, e.g. "3–5 days if auth is stable, 8 if not." Never quote a single number without also quoting its confidence level.
- **Estimating without naming assumptions** — List the two or three load-bearing assumptions before the number lands: "This assumes the API contract is frozen and no migration is needed." If an assumption breaks, the estimate resets — and everyone already knows why.
- **Agreeing to scope in a meeting without thinking it through** — Say "let me sanity-check the size and confirm by EOD" before committing. A 30-minute offline review prevents a week of overrun.
- **Saying yes to everything instead of 'yes, and here's what drops'** — When asked to add scope, name what gets deprioritized: "Yes, I can add X — that pushes Y to next sprint. Is that the right trade?" Force the tradeoff to be made explicitly, not silently absorbed.

---

### Proactive Signals

- **Going dark on a task when status updates are cheap** — Send a one-liner every 1–2 days on anything longer than a day: "Still in flight, on track / blocked by Z." Silence reads as risk.
- **Not flagging slippage or risk the moment you see it** — The moment you suspect you'll miss a date, say so. "I'm seeing X; current estimate is now Y" is recoverable. Surprising people at deadline is not.
- **Surprising your manager instead of pre-warning them** — If something is going sideways, tell your manager before they hear it from someone else. A pre-warning is a gift; a surprise is a liability.
- **Staying stuck for hours to avoid a five-minute question** — Set a personal time-box (e.g. 30 minutes of genuine effort). If you're still blocked, ask — and lead with what you already tried.

---

### Legibility

- **Asking for help without 'I tried X, saw Y, expected Z'** — Always structure asks as: what you tried, what you observed, what you expected. This filters trivial answers and gets you unblocked faster.
- **Not writing decisions down in ADRs or postmortems** — Any non-obvious decision that took more than an hour to reach belongs in an ADR. Any outage that cost more than an hour to resolve belongs in a postmortem. Future-you and future-teammates pay the debt otherwise.
- **Not making work legible to non-technical stakeholders** — Strip jargon; lead with impact: "The cache change cuts p99 latency from 800 ms to 120 ms" beats "we added Redis." Translate before you send, not after you're asked.
- **Burying the risk or ask at the bottom of a wall of text** — Put the ask or blocker in the first sentence. Background and detail follow. Readers skim; the critical bit must survive a three-second scan.
- **Reporting only progress, never the remaining unknowns** — End every status update with: "Known unknowns remaining: [list]." Progress without unknowns is half a picture and breeds false confidence.

---

## Pre-flight checklist

- [ ] Estimate is a range, not a point — assumptions named inline.
- [ ] Any new scope commitment got a 30-minute offline sanity check first.
- [ ] Named what drops when saying yes to something new.
- [ ] Sent a status signal in the last 1–2 days on anything in-flight.
- [ ] Flagged slippage or risk as soon as it appeared — no delay.
- [ ] Didn't stay blocked more than 30 minutes without asking for help.
- [ ] Help request includes: tried X, saw Y, expected Z.
- [ ] Non-obvious decisions written into an ADR; outages into a postmortem.
- [ ] Stakeholder update leads with impact, not implementation.
- [ ] Ask or blocker is the first sentence, not the last.
- [ ] Status update names remaining unknowns, not just progress.
