# Better Stack

> External uptime probing plus a public status page — the black-box half of monitoring, and the one artifact a non-technical stakeholder can read without an engineer in the room. **Concept guide:** [slos-and-alerting](../slos-and-alerting/_index.md) and [incident-response](../incident-response/_index.md) in the study-guides workspace.

**Where this sits in the stack.** [OpenTelemetry](./opentelemetry.md) instruments the code; [Grafana Cloud](./grafana-cloud.md) stores and alerts on what it emits; Better Stack watches from **outside the perimeter** and tells the world what it saw. Grafana answers *"why is it slow."* Better Stack answers *"is it up, from out there, right now"* — and then publishes that answer. These are different questions, and conflating them is the single most common error in this area.

**Free tier (verified).** 10 monitors and 10 heartbeats, 1 status page, 3-minute checks, e-mail and Slack alerts. Note carefully what is **not** free: 30-second checks are the fastest paid tier, and unlimited phone/SMS/voice alerting requires a paid responder licence ($29/mo annual, $34/mo monthly). Plan the on-call story around that, not around a half-remembered marketing line.

## Uptime & Status Page Comparison

| | **Better Stack (ours)** | **Pingdom** | **UptimeRobot** | **Checkly** | **Datadog Synthetics** | **Statuspage** | **Grafana Cloud (contrast)** |
|---|---|---|---|---|---|---|---|
| **Vantage point** (the axis) | **Black-box** — outside the perimeter, no code access | Black-box | Black-box | Black-box, incl. scripted browser flows | Black-box, but living inside a white-box platform | **Neither** — it publishes, it never probes | **White-box** — inside the process |
| Question it answers | "Is it reachable and correct from out there?" | same | same | "Does the multi-step user journey still work?" | same, correlated with internal traces | "What do we tell customers?" | "Why is it slow, and what broke?" |
| Billing unit | monitors + responder licences | uptime checks + RUM pageviews | monitors | **per check run** | per 10k API test runs / per 1k browser test runs | **per subscriber** | series + GB ingested |
| Free tier | 10 monitors, 10 heartbeats, 1 status page, 3-min checks, e-mail + Slack | trial only | 50 monitors, 5-min interval, 1 status page | 10k API + 1k browser check runs/mo, 10 uptime monitors, 1 user | none | 100 subscribers, 25 components, 2 team members, 2 metrics | 10k series, 50 GB logs/traces |
| Phone / SMS / voice alerts | paid responder licence ($29/mo annual, $34/mo monthly) — **not on free** | SMS bundled into tiers | SMS and voice via purchased credits | via integrations | via Datadog's alerting stack | n/a | via IRM (3 active IRM users free) |
| Status page included | **yes** — 1 free, custom subdomain | add-on | 1 free | — | — | **the entire product** | n/a |
| Heartbeat / cron monitoring | yes — 10 free | — | yes | — | — | n/a | via absence-of-metric alerts |
| Survives your infra being down | **yes** — separate failure domain | yes | yes | yes | partially — shares a vendor, not your infra | yes | **no** — dies with the thing it watches |

That last row is why Better Stack is not redundant with Grafana Cloud, and it is not a nice-to-have subtlety. When your service is truly down, it emits no telemetry. The Grafana graph does not turn red; **it goes quiet** — which looks identical to a quiet Sunday. Only a prober in a separate failure domain can distinguish "healthy and idle" from "dead."

## Black-Box vs White-Box vs Synthetic vs RUM

| | Definition | Example |
|---|---|---|
| **Black-box monitoring** | Probing the system from outside as a user would, with no knowledge of internals. Detects *symptoms*. | Better Stack requests `GET /health` from three regions every 3 minutes and expects 200 within 2 s |
| **White-box monitoring** | Observing internal state the system reports about itself. Explains *causes*. | An OTel span showing 610 ms inside one Postgres query, stored in Grafana Cloud |
| **Synthetic monitoring** | Scripted, *artificial* transactions run on a schedule against production — black-box, but exercising a multi-step flow rather than a single endpoint. | A scripted login → add-to-cart → checkout run every 5 minutes |
| **RUM (Real User Monitoring)** | Passive measurement of *actual* user sessions in the browser or app. | p75 Largest Contentful Paint across real Chrome sessions in the EU |
| **Heartbeat / dead-man's switch** | Inverted probing: the job calls *you*, and silence is the alert. Catches things that fail by not running. | The nightly backup pings a Better Stack heartbeat URL; no ping by 03:15 pages someone |

The pairing that matters: **black-box detects, white-box diagnoses.** Symptoms page you; causes are what you open next. A team with only black-box monitoring knows it is broken and not why. A team with only white-box monitoring finds out from a customer.

## The Status Page Is a Stakeholder Artifact, Not an Engineering One

Worth stating plainly because engineers routinely undervalue it: the free status page is often **the single most valuable artifact you produce for a non-technical stakeholder** — a founder, a client, an account manager, a customer. It is the one thing they can read without an engineer translating for them.

Everything else in this stack requires interpretation. A Grafana dashboard needs someone to explain what p99 means and whether that spike is bad. A trace waterfall is unreadable to anyone outside the team. A status page says **"Checkout — Operational"** in plain language, timestamped, on your own subdomain, with an incident history anyone can scroll.

The second-order effect is what makes it worth the setup time during the calm: it converts inbound "is it just me?" interruptions into a URL. During an incident, that deflection is worth more than a dashboard, because the scarcest resource in an incident is the responder's attention — see [incident-response](../incident-response/_index.md).

## Gotchas & Mental Model Traps

1. **"Better Stack and Grafana Cloud overlap — pick one."** — The defining error in this area. They answer different questions from different vantage points and, critically, from **different failure domains**. Grafana tells you why a healthy system is slow; Better Stack tells you a dead system is dead. Choosing one leaves a hole you will find at the worst possible time.
2. **"The free tier gives us 30-second checks and unlimited call alerts."** — Verified false. Free is **3-minute checks** with e-mail and Slack. 30-second checks are the fastest paid option, and unlimited phone/SMS/voice alerting requires a paid responder licence. This matters: a 3-minute interval means your worst-case detection latency is roughly 3 minutes *before* any confirmation retries — bake that into any downtime commitment you make.
3. **"Green status page means the system is healthy."** — It means your *probes* passed. A `/health` endpoint returning 200 while checkout is silently failing is the classic false-green. Probe the paths that produce revenue, not the endpoint that is cheapest to keep green.
4. **10 monitors is a budget, so spend it like one.** — Not one per microservice. Spend it on user-facing journeys and the dependencies whose failure is invisible from inside: the public homepage, login, checkout, the API's canonical endpoint, TLS certificate expiry, DNS, and heartbeats for jobs that fail by not running.
5. **Probing from inside your own failure domain.** — A monitor that runs in the same VPC, region, or cloud account as the service it watches will go down with it. The entire value of black-box monitoring is independence; running the prober "somewhere convenient" quietly discards it.
6. **Status page hosted on the infrastructure it reports on.** — If `status.yourdomain.com` is served by the cluster that just died, you have no status page precisely when you need one. Use the vendor-hosted page on a subdomain pointed at *them*.
7. **Nobody wrote the incident-comms template before the incident.** — Status page updates get written at 2 a.m. by a stressed responder. Pre-write the templates — investigating, identified, monitoring, resolved — while calm. This is the cheapest incident-response investment there is.
8. **Alert routing that lands where nobody is looking.** — Free-tier alerts go to e-mail and Slack. Slack at 3 a.m. is not an alerting channel; it is an archive. Either buy the responder licence or be explicit that overnight detection is best-effort. Do not let that be a discovery.

## Common Misconceptions

1. **"Uptime monitoring is a subset of observability, so a real observability platform makes it redundant."** — Backwards. Observability is *self*-reporting, and a system that is truly down reports nothing. Black-box probing is the only signal whose absence is meaningful, because it is generated by a machine that is not yours.
2. **"An uptime percentage is an SLO."** — A number on a status page is a *report*. An SLO is a target with an error budget attached to a decision about whether you keep shipping. See the SLI/SLO/SLA table in [grafana-cloud.md](./grafana-cloud.md).
3. **"Synthetic checks and RUM are the same thing."** — Synthetics are scripted robots on a fixed schedule: consistent, catch problems at 4 a.m. with zero traffic, but do not reflect real users. RUM is passive measurement of real sessions: representative, but only where users actually are, and blind when nobody is on the site. You want both for different reasons.
4. **"A status page is marketing."** — It is incident tooling with an audience. Its job is to reduce inbound interruptions during an incident and to establish a public, timestamped record afterwards. The trust it builds is a side effect of doing that honestly.
5. **"Statuspage and Better Stack are alternatives."** — Only for the status-page half. Atlassian Statuspage never probes anything; it is a publishing surface priced per subscriber, fed by something else. Better Stack bundles the prober *and* the page, which is why one free tier covers both halves.
6. **"We'll add monitoring when we have users."** — Detection latency is what determines whether your first real outage is a shrug or a churn event. Ten free monitors and a status page take under an hour and are the highest-leverage hour in the whole stack.

## Further Reading

1. **[Better Stack pricing](https://betterstack.com/pricing)** — verified free tier: 10 monitors and heartbeats, 1 status page, Slack and e-mail alerts; responder licences at $34/mo monthly or $29/mo annual for phone/SMS alerting.
2. **[Better Stack uptime monitoring](https://betterstack.com/uptime)** — verified: 3-minute checks on the free tier, 30-second checks as the fastest paid option; SMS, e-mail, Slack, Teams, push, and voice-call channels.
3. **[Better Stack status pages](https://betterstack.com/status-page)** — verified: custom `status.yourdomain.com` subdomain and subscriber e-mail notifications.
4. **[UptimeRobot pricing](https://uptimerobot.com/pricing/)** — verified free tier: 50 monitors, 5-minute interval, 1 status page.
5. **[Checkly pricing](https://www.checklyhq.com/pricing/)** — verified per-check-run model; Hobby tier at 10k API and 1k browser check runs per month, 10 uptime monitors, 1 user.
6. **[Datadog Synthetic Monitoring billing](https://docs.datadoghq.com/account_management/billing/pricing/)** — verified units: charged per ten thousand API test runs and per thousand browser test runs.
7. **[Atlassian Statuspage pricing](https://www.atlassian.com/software/statuspage/pricing)** — verified per-subscriber model; free tier at 100 subscribers, 25 components, 2 team members, 2 metrics.
8. **[Pingdom pricing](https://www.pingdom.com/pricing/)** — verified structure: synthetic monitoring billed per uptime and advanced check, RUM billed per pageview; trial rather than a perpetual free tier.
9. **[Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)** — the canonical black-box vs. white-box framing and the four golden signals.
