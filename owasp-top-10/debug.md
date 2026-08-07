# OWASP Top 10: Debugging at Staff Level

> The playbook for the moment a vulnerability is suspected or a breach is live — how to triage, localize the fault, corner the classic nightmare bugs, avoid the false trails, and know when to stop root-causing and stabilize instead.

"Debugging" in this domain is not stepping through a crash. It is the harder work of diagnosing whether a reported flaw is real, tracing how far an exploit reaches, and deciding — under time pressure, often with an attacker still holding the keyboard — whether to root-cause or to slam the door first. The reasoning is the same source-to-sink data-flow analysis you learned in [L08](./lessons/L08-reading-a-diff-like-an-attacker.md), now run in reverse: instead of "could this data reach a sink," you are asking "which source reached which sink, and what did it do when it got there." Keep the [attacker's mindset](./lessons/L02-attacker-mindset.md) close — you are not debugging your intended behavior, you are debugging what someone *made* the system do.

## How this layer fails

The characteristic failure modes here are not crashes — most are *silent successes*, which is what makes them so dangerous. A security bug usually works perfectly for the legitimate user and then quietly works for the attacker too. The taxonomy:

- **The invisible authorization break.** An IDOR or missing function-level check from [L05](./lessons/L05-broken-access-control-idor.md) throws no error, logs no anomaly, and returns a clean 200. The request is well-formed and authenticated; it is simply asking for something it should not have. Nothing in a normal error dashboard will ever surface it. This is the highest-impact and lowest-visibility failure in the domain.

- **The successful injection.** A SQL, command, or template injection from [L03](./lessons/L03-injection-sql-and-friends.md) that *worked* leaves the application looking healthy — the query ran, the page rendered. The evidence lives in the database query logs or the shell audit trail, not in the app's own error stream.

- **The stored payload with a delayed fuse.** Stored XSS from [L04](./lessons/L04-xss-three-faces-and-csp.md) fails at *view* time, not *write* time. The malicious comment saved cleanly weeks ago; the symptom is a different user's session being hijacked today. Cause and effect are separated by time and by user, which is the signature of the hardest bugs in this playbook.

- **The trusted-network pivot.** An SSRF from [L06](./lessons/L06-ssrf-server-side-request-forgery.md) looks like your server making an ordinary outbound request — because it is. The failure is *where* it went: the metadata endpoint, an internal admin panel, the loopback interface. The application log shows a fetch; only the egress logs show it was to somewhere it should never reach.

- **The configuration leak.** Misconfiguration from [L07](./lessons/L07-deserialization-misconfig-crypto.md) fails by *disclosure*, not by breaking — a verbose error page hands an attacker a stack trace and internal paths, a permissive CORS policy lets a malicious origin read responses, directory listing exposes files. Everything "works"; it just works for the wrong audience.

- **The compromised credential.** A leaked secret or a reversibly-stored password from [L07](./lessons/L07-deserialization-misconfig-crypto.md) produces no failure at all until it is used — and when it is used, the request is perfectly authentic, because the attacker holds a real key. There is no bug to trip; there is only legitimate-looking access by an illegitimate actor.

The unifying property: in this domain, *absence of errors is not evidence of safety*. Your normal observability is tuned to catch things that break. These flaws are things that succeed.

## The triage sequence

When a report lands — a pentest finding, a bug bounty, an anomaly, or a full-blown "we think we're breached" — the first fifteen minutes decide whether you spend the next day informed or flailing. The order matters, and here is why it is this order.

1. **Confirm it is real, and reproduce it.** Before anything else, establish that the flaw exists and get a reproduction in hand. A huge fraction of reports are false positives — a scanner's guess, a misread. You cannot prioritize what you cannot reproduce, and a reproduction is also your future regression test ([L09](./lessons/L09-remediation-patterns-defense-in-depth.md)). *Why first:* every downstream decision — severity, rollback, disclosure — depends on the flaw being real, and nothing burns credibility faster than an all-hands over a phantom.

2. **Establish blast radius and exploitability.** Now ask what the flaw actually reaches. An IDOR on order records is a different fire than an IDOR on payment methods. A reflected XSS behind a login is smaller than a stored one on the homepage. *Why second:* severity, not chronology, drives everything after this, and the prioritize-by-exploitability-and-blast-radius judgment from [L10](./lessons/L10-designing-classes-out-of-existence.md) is what tells you whether this is a scheduled fix or a stop-the-line incident.

3. **Determine if it is being actively exploited.** A theoretical flaw and a flaw with attacker traffic in your logs right now are different situations demanding different responses. *Why third:* active exploitation flips you from "debug then fix" into "mitigate first, debug later" — the judgment call at the end of this playbook — and it changes what you must preserve for evidence.

4. **Only now, trace the root cause.** With the flaw confirmed, scoped, and its live-exploitation status known, run the source-to-sink analysis backward: which untrusted source reached which sink, and what control was missing on the path. *Why last:* root-causing is the expensive step, and doing it before you know severity and exploitation status means you might be carefully diagnosing a low-risk bug while a high-risk one burns, or leisurely tracing a flaw an attacker is actively riding.

The discipline that separates staff from mid-level here is refusing to jump straight to step 4 because it is the intellectually satisfying part. Confirm, scope, and check for active exploitation *first* — the root cause is not going anywhere, but your options for containment shrink by the minute if someone is inside.

## Localizing the fault

The domain-specific question is: given a confirmed flaw, how do you cut the search space in half? The universal lever is the trust boundary from [L02](./lessons/L02-attacker-mindset.md) — bisect along the path data travels from untrusted source to dangerous sink.

- **Bisect the data flow, not the code.** Start at the sink (the query that ran, the HTML that rendered, the outbound request that fired) and walk *backward* toward the source, asking at each boundary "was the data validated or encoded here?" The first boundary where a control *should* exist but does not is your bug. This is faster than reading forward from the input, because the sink is where the harm is concrete and observable.

- **Split by identity to localize authorization bugs.** For a suspected access-control break, the halving move is the two-account test: does the flaw reproduce across users, across tenants, across roles? If user A can reach user B's object but not an admin's, you have bounded the missing check to the object-ownership layer rather than the role layer. Each comparison halves where the check is absent.

- **Split by payload location to localize XSS.** Does the payload fire from the URL (reflected or DOM), from stored data (stored), or only after client-side JavaScript runs (DOM)? Determining *which of the three faces* from [L04](./lessons/L04-xss-three-faces-and-csp.md) you are looking at immediately tells you whether to hunt in the server's output rendering or in the browser's sink handling — two entirely different halves of the codebase.

- **Split by interpreter to localize injection.** The same "data becomes code" shape from [L03](./lessons/L03-injection-sql-and-friends.md) can live in SQL, a shell, a template, or a NoSQL query. Identifying *which interpreter* misbehaved (from the database logs, the process audit, the render path) cuts you straight to the offending call site.

- **Use the logs as a bisection oracle.** If you instrumented authorization decisions and egress traffic ahead of time (the setup-that-pays-rent move from [tools.md](./tools.md)), the logs tell you which requests reached which resources — you bisect by timestamp and principal instead of by reading code cold.

## The hard bugs

Every domain has its nightmares. Here are the ones that will eat a week if you fight them the wrong way, and how a staff engineer corners each.

**The time-and-user-separated stored payload.** Stored XSS whose symptom (a hijacked session) appears far from its cause (a comment saved weeks ago by a different account) is this domain's heisenbug. You cannot reproduce it by repeating the victim's actions, because the trigger is data already sitting in the store. *Cornering it:* stop trying to reproduce forward from the symptom. Instead, take the malicious output you observed and search the data store for its source record — the payload is persisted somewhere, and finding the row tells you the write path that failed to encode. Work from the artifact back to the write, not from the symptom forward.

**The environment-dependent leak.** The verbose error page, the debug endpoint, the permissive CORS that exists *only in production* because staging has different config. It is invisible in development and every test passes, which is exactly why it shipped. *Cornering it:* diff the configuration across environments as a first move, and treat "works in staging" as meaningless for this class — the bug *is* the config difference. Reproduce against a production-parity environment or you will chase a ghost.

**The evasion-resistant SSRF.** You added a blocklist for internal addresses and the attacker walked right through it with DNS rebinding, a redirect to an internal host, or a decimal-encoded IP. The bug looks fixed and is not. *Cornering it:* stop enumerating evasions — that game is unwinnable, as [L06](./lessons/L06-ssrf-server-side-request-forgery.md) warns. Confirm the failure by checking whether you validate the *resolved IP* at fetch time versus the string at check time, and whether you re-validate across redirects. If you are validating the string, every evasion is a symptom of the same root cause, and you are debugging the wrong layer.

**The "it's not exploitable" injection that is.** A parameter you believed was safe because it is an integer, or behind authentication, or "only internal," turns out injectable through a path you did not model. *Cornering it:* trust the data flow, not your assumptions about who can reach the input. Trace whether the value is parameterized at the sink ([L03](./lessons/L03-injection-sql-and-friends.md)); if it is concatenated, it is injectable regardless of your beliefs about the caller. The bug hides behind "but nobody could send that," which the attacker's mindset from [L02](./lessons/L02-attacker-mindset.md) exists specifically to demolish.

**The credential compromise with no bug to find.** A breach where every malicious request is perfectly authentic because the attacker holds a real, leaked key. You will exhaust yourself looking for a code flaw that does not exist. *Cornering it:* when the access is authentic but the behavior is anomalous, stop hunting for a vulnerability and start hunting for a *leaked credential* — scan history for secrets, check for a stored-plaintext or reversibly-hashed password store from [L07](./lessons/L07-deserialization-misconfig-crypto.md), and treat the key as compromised. The fix is rotation, not a patch.

## False trails

Some symptoms in this domain reliably point people at the wrong cause. Recognizing them saves hours.

- **"The scanner says critical, so it's critical."** SAST and SCA severity labels are context-free. A "critical" CVE in an unreachable transitive dependency outranks nothing; a "medium" on your request path may be the real fire. Chasing the loudest label instead of the actual exploitability is the most common misallocation of an entire security-response day.

- **"We hid the button / obscured the ID, so it's handled."** When an access-control bug is reported, the reflex is to point at the UI that "already prevents" it. But the UI is not a control ([L05](./lessons/L05-broken-access-control-idor.md)); the attacker calls the API directly. Time spent verifying that the link is hidden is time spent on a non-fix.

- **"It's escaped, so XSS is impossible."** Output that is escaped for the *wrong context* — HTML-escaped but dropped into a JavaScript string or a URL — is still exploitable. A reviewer who sees *an* escape function and stops has followed a false trail; the question is whether it is the *contextually correct* encoding from [L04](./lessons/L04-xss-three-faces-and-csp.md).

- **"The WAF would catch it."** A web application firewall blocking the textbook payload creates false confidence. WAFs are bypassable and are a compensating control, not a fix. "The WAF stops it" is not a reason to leave the underlying injection unpatched — it is a reason the patch feels less urgent than it is.

- **"No errors in the logs, so we're clean."** The defining trap of this domain, restated: these flaws succeed silently. An empty error dashboard after a suspected breach is not exoneration; it may mean your logging never captured the thing that mattered, which is why the authorization and egress instrumentation had to exist *before* the incident.

- **"The pentest was clean last quarter."** A point-in-time test covers the paths the tester walked, at the code that existed then. Every diff since is unexamined. Treating a past clean report as current safety is a false trail with a calendar attached.

## When to stop debugging

The hardest staff judgment in this domain is knowing when root-causing is the wrong use of the next hour. The rule: **if the flaw is being actively exploited, or the blast radius is severe and expanding, you mitigate first and diagnose later.** A live IDOR leaking customer data does not wait for you to write the elegant centralized fix — you take the endpoint down, or feature-flag it off, or drop in a blunt ownership check that is ugly but closes the door, *then* you go find the proper structural remediation from [L09](./lessons/L09-remediation-patterns-defense-in-depth.md). Stabilize the bleeding before you diagnose the wound.

The signals that it is time to stop root-causing and stabilize:

- Attacker traffic is present in your logs *now* — every minute of diagnosis is a minute of active loss.
- The blast radius touches credentials, payment data, or PII, where the cost of continued exposure dwarfs the cost of a crude mitigation.
- You do not yet understand the root cause, but you *do* understand how to cut off the attacker's access (kill the endpoint, rotate the leaked key, block the origin). Containment does not require diagnosis.

But mitigating is not the same as destroying the crime scene, and this is where discipline matters most. **Preserve evidence while you stabilize:**

- **Snapshot the logs before they roll off.** Authorization events, egress traffic, request traces — copy them somewhere durable *before* your mitigation or a log-retention window erases the record of what happened. You will need them for scope determination and disclosure.
- **Prefer disabling over deleting.** Feature-flag the vulnerable path off rather than ripping the code out; the vulnerable code is evidence of *how* the breach worked, and you will want it intact for the post-incident root-cause.
- **Rotate compromised credentials immediately, but record what was exposed first.** Rotation cuts off access; the record of which key leaked and what it could reach is what tells you the true blast radius.
- **Do not tip off a sophisticated attacker prematurely if you are still scoping** — but never let evidence preservation become an excuse to leave an active leak open. The bias, when data is actively leaving, is always toward closing the door.

The mark of a staff engineer in an incident is refusing to conflate two questions that feel like one under pressure: "how do I make this stop" and "why did this happen." Answer the first with mitigation and the second with diagnosis, in that order, and never let the satisfying pull of the second delay the first while data walks out the door. The root cause will still be there in an hour. The exposed records will not wait.

## See also
- [Tools](./tools.md) — the instrument panel you triage and localize with
- [Concepts ladder](./concepts.md) — the ten flaw classes and their canonical fixes
- [Incident response](../incident-response/_index.md) — the broader breach-handling process this plugs into
- [Security testing](../security-testing/_index.md) — proactively finding these flaws before an incident
- [Defense in depth](../defense-in-depth/_index.md) — the layered controls that shrink blast radius when a bug slips through
