# Internationalization & Localization: Debugging at Staff Level

> How i18n actually fails in production, the order you look at things, and when a staff engineer stops root-causing a garbled screen and just pins the locale to stabilize it.

i18n bugs have a signature that makes them uniquely nasty: they are almost never reproducible in the environment where you write the code. Your machine is `en-US`, ASCII, Gregorian, left-to-right, and in your own time zone — which is precisely the one configuration under which every i18n bug hides. The failure lives in a locale you don't run, a script you can't read, a plural form English doesn't have, or a time zone twelve hours away. So staff-level debugging here is less about a debugger and more about *reconstructing the exact locale conditions* under which the bug is true, fast, and then bisecting along the axis (encoding, catalog, format, or zone) the symptom points to. This page assumes the vocabulary of [the concepts ladder](./concepts.md) and the instruments on [the tools page](./tools.md).

## How this layer fails

The characteristic failure modes of i18n, specific to this domain:

- **Mojibake and encoding corruption.** A name like "José," "北京," or "مرحبا" arrives as `JosÃ©`, question marks, boxes, or truncates mid-character. This is an *encoding* failure (Rung 1): some layer in the pipe — DB column, connection charset, HTTP header, file read, font — disagreed that the bytes were UTF-8. The tell is that it's *byte-consistent*: the same input always corrupts the same way, and pure-ASCII input is fine.

- **The un-externalized string.** A user-visible string is hardcoded in the source, so it never enters the catalog, never reaches a translator, and shows up in English (or your dev language) in every other locale (Rung 2). Silent, common, and invisible in English.

- **The concatenation scramble.** A sentence assembled with `+` reads backwards, ungrammatical, or nonsensical in a language with different word order — because English order was welded into the code (Rung 3). The fragments are all "translated," yet the sentence is wrong.

- **The wrong plural form.** "1 items," or a Polish/Arabic/Russian sentence using the wrong form for a given count, because the plural was a code ternary or the ICU message lacks the categories that language needs (Rung 4).

- **The formatted-value error.** `1,234.56` where a German expects `1.234,56`; March 4th read as April 3rd; a currency symbol on the wrong side or the wrong symbol entirely — hand-formatting, or the wrong locale threaded into `Intl` (Rung 6).

- **The time-zone / day-boundary bug.** An event shows the wrong wall-clock time, or lands on the wrong *calendar day*, for a user in another zone — because something stored a naive local time, hardcoded an offset, or bucketed "by day" in the server's zone instead of the viewer's (Rung 7).

- **The RTL layout break.** In Arabic/Hebrew the interface doesn't mirror: arrows point the wrong way, padding is on the wrong side, bidi text scrambles when an English brand name sits inside an Arabic sentence — because direction was hardcoded into CSS (Rung 8).

- **The missing translation / bad fallback.** A key resolves to a blank, a raw key string (`checkout.cart.empty`), or an unexpected language, because the fallback chain or locale negotiation is wrong (Rung 9).

- **Text-expansion breakage.** A layout that's fine in English clips, overflows, or wraps ugly in German (~35% longer) or a longer language — a latent layout bug a different language merely *exposed*.

## The triage sequence — the first fifteen minutes

Order matters because the axes are stacked: an encoding failure will masquerade as a translation failure, and a wrong locale will masquerade as a wrong formatter. Work from the most foundational axis up.

1. **First, pin down the exact locale, and confirm the reporter's locale ≠ yours.** The single most wasted hour in i18n debugging is trying to reproduce in `en-US`. Get the precise BCP 47 tag, the time zone, and ideally a screenshot. If you can't see it, you can't fix it — reproduce *in that locale* before touching code. This step is first because it gates everything: half of "bugs" evaporate or transform the instant you actually run the reported locale.

2. **Second, ask "is this corruption, or is it wrong content?"** Look at the characters themselves. Garbled bytes / question marks / boxes → **encoding** axis (Rung 1) — go straight to the pipeline, not the catalog. Legible-but-wrong text → **content/format** axis. This fork is second because encoding sits *underneath* translation: a mojibake string is not a translation bug no matter how much it looks like one, and chasing it in the catalog is pure waste.

3. **Third, if it's wrong content, ask "is it hardcoded or mistranslated?"** Turn on **pseudo-localization**. If the offending string stays plain (un-accented) while everything around it transforms, it was never externalized — it's a *source* bug (Rung 2). If it pseudo-localizes but the real translation is wrong/missing, it's a *catalog/workflow* bug (Rung 9). This one observation, third because it's nearly free once you're in the right locale, splits the entire remaining search space cleanly in two.

4. **Fourth, match the symptom to its axis and stop widening.** Wrong number/date/currency → formatting (Rung 6); wrong plural/gender → the ICU message (Rungs 4–5); wrong time or day → zone (Rung 7); mirrored/scrambled layout → RTL/bidi (Rung 8). By now the first three steps have told you *which* axis; resist the urge to keep looking everywhere.

## Localizing the fault — cutting the search space in half

i18n has unusually clean bisection axes because the layers are orthogonal. Use them:

- **Bisect the encoding pipeline by re-inspecting the bytes at each hop.** Mojibake is a relay race where one runner dropped the baton. Check the value as it sits in the database, as it comes over the wire, and as it renders — the corruption appears at exactly one boundary, and everything upstream of that boundary is clean. That single transition (e.g., clean in the DB, garbled after the API) halves the problem to one layer's charset config. ASCII-vs-non-ASCII is itself a bisector: if ASCII is fine and only accented/CJK/RTL input breaks, it's categorically encoding, not logic.

- **Bisect content-vs-plumbing with pseudo-loc.** As above — pseudo-loc is a binary probe that separates "the code failed to externalize/format this" from "the translation content is wrong." Almost nothing else lets you cut cleanly along that seam without a real translation existing.

- **Bisect a bad value from its formatting by inspecting the raw value first.** For a wrong date/number/time, always ask: *is the underlying machine value correct, and only the presentation wrong, or is the value itself wrong?* Format at the edge means the raw value (an ISO instant, a number) should be inspectable before formatting. If the raw UTC instant is right and only the displayed time is off → formatting/zone selection. If the stored value is already wrong → the bug is upstream at write time, and no formatting fix will save it. This split saves you from "fixing" a formatter that was innocent.

- **Bisect locale-threading by forcing a locale explicitly.** When formatting is wrong, hard-pin the locale at the formatting call and see if it corrects. If forcing `de-DE` fixes it, the formatter is fine and the bug is that the *wrong locale was being threaded in* (negotiation/fallback). If forcing the locale *doesn't* fix it, the formatter itself is being bypassed by hand-formatting.

- **Bisect a day-boundary bug by comparing two zones deliberately.** For "wrong day" bugs, render the same instant in the reporter's zone and in UTC. If they disagree across a midnight, you've confirmed a zone-relative bucketing bug and localized it to *where the day boundary is computed* — server zone vs viewer zone — rather than to the timestamp itself.

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

- **The double-encoding / round-trip mojibake.** Text that's been decoded as the wrong charset and *re-encoded* as UTF-8 — so it's now "validly" stored garbage, not a transient display glitch. It's a heisenbug because a naive "view" may re-corrupt or accidentally-correct it, and because it often only bites a subset of rows written during one misconfigured window. Corner it by inspecting the *actual bytes* (not a rendered view) of a known-bad value and identifying the exact wrong charset that produces that byte pattern — the corruption is deterministic and reversible *if* you can name both the wrong and right encodings. Then the real question is data remediation, not display: how many rows, written when, and can they be losslessly repaired.

- **The plural bug that only exists in one language.** Your English `one`/`other` message looks complete and passes every test you wrote — because you wrote them in English. It's a prod-only bug in Polish or Arabic because those languages need `few`/`many` branches your message never had, and the category depends on the *actual formatted number and locale*, not the integer. Corner it with `Intl.PluralRules`: enumerate the categories the target language actually requires and assert the catalog message covers every one. Never debug it by reading the English source — the source is, by construction, the place the bug is invisible.

- **The DST / "wrong day" heisenbug.** An event fires or displays an hour off, or on the wrong day, but *only for part of the year*, or *only for users in certain zones*, or *only around the DST transition* — because someone hardcoded an offset (`UTC-5`) instead of using the IANA zone, or computed "start of day" in the wrong zone. It's a clock-related heisenbug: it fixes itself when DST flips and comes back six months later. Corner it by reconstructing the exact instant, the exact IANA zone, and the exact moment relative to that zone's DST rules — then reproduce by pinning the clock to that instant. The fix is almost always "stop storing/deriving local time; store the UTC instant and convert with the tz database at render" (Rung 7).

- **The bidi injection scramble.** An Arabic sentence with an interpolated English brand name, phone number, or user-supplied value renders in visually jumbled order — the neighboring text's direction gets "infected" by the run you dropped in. It's maddening because the *strings* are all correct; only their visual arrangement is wrong, and it depends on the specific mix of directional characters at runtime. Corner it by isolating the interpolated run (`dir="auto"`, `<bdi>`, or Unicode isolate marks) so a placeholder's direction can't leak into the sentence around it — and reproduce it deterministically by feeding the exact real-world value (the actual Arabic + Latin mix) rather than a clean test string.

- **The layout that only breaks in a language you didn't test.** English fits; German clips a button; a longer language overflows a fixed-width container; RTL exposes a hardcoded `left`. It's insidious because the CSS is "correct" and the bug is latent until a specific language's length or direction triggers it. Corner it with **pseudo-loc padded hard** and an **RTL screenshot-diff** in CI, so worst-case expansion and mirroring become *tested states* rather than surprises a market discovers for you (Rung 10).

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **Mojibake looks like a translation bug — it isn't.** The instinct is to "fix the translation" for garbled non-English text. But corruption is an *encoding* failure below the translation layer; the catalog is innocent. Chasing it in the TMS wastes the whole session. The tell: pure-ASCII input is unaffected.

- **A missing translation looks identical to a hardcoded string — but they live in opposite systems.** Both show English in a French build. One is a source/extraction bug (the string never left the code); the other is a workflow bug (the string is externalized but untranslated, or the fallback resolved to English). Pseudo-loc distinguishes them instantly; guessing sends you to the wrong system.

- **"The formatter is broken" usually means "the wrong locale reached the formatter."** `Intl` is CLDR-backed and almost never wrong. When a number or date formats wrong, the overwhelmingly likely cause is that the *wrong locale* (or wrong time zone) was threaded in, or that hand-formatting bypassed `Intl` entirely — not a defect in the formatter. Force-pinning the locale reveals which in one step.

- **A plural bug tempts you to add an `if` in code — the exact anti-pattern.** Under pressure, "just special-case the count" feels like a fix. It re-introduces language logic into code, which is wrong in the *next* language you didn't think of. The fix belongs in the ICU message's categories, owned by the translator (Rung 4).

- **A time-off-by-one screams "DST bug" but is often a *storage* bug.** A wrong time looks clock-related, so people dive into DST rules. Frequently the real cause is that a *naive local time was stored* in the first place — throwing away the zone — so no rendering fix can recover it. Check whether the stored value is an unambiguous instant *before* blaming the conversion.

- **"It works on my machine" is not evidence of anything in i18n.** Your machine is the one locale where every i18n bug hides. A green local run in `en-US` proves nothing about the reported locale; treating it as reassurance is how these bugs reach production in the first place.

## When to stop debugging

i18n has an unusually clean *mitigation* available that makes the mitigate-first judgment easier than in many domains: **you can almost always pin the locale.** If a specific locale is producing garbled, scrambled, or broken output that's actively harming users — mojibake in checkout, a scrambled RTL flow, a wrong currency — a staff engineer stops root-causing and stabilizes by **falling that locale back to a known-good one** (typically the source language or the nearest well-tested locale) via the fallback chain, so users see readable, correct-if-untranslated UI instead of broken UI. A readable English screen beats a garbled French one. This is the same move as rolling back a bad deploy: you make the harm stop first, then diagnose at leisure.

You reach for this when: the blast radius is user-facing and ongoing (not a cosmetic edge case), the root cause spans layers you can't safely fix hot (an encoding pipeline change, a data-remediation job), or the broken locale is a small fraction of traffic that a fallback serves acceptably. You *don't* pin-and-forget when the corruption is at **write time** — because every minute of a double-encoding or naive-local-time bug that keeps *writing* poisons more data, and there mitigation means stopping the *writes* (pause the ingest, block the path), not just the display.

Preserving evidence while you stabilize is non-negotiable, because i18n bugs are hard to reproduce later:

- **Capture the exact locale, zone, and a screenshot before you flip the fallback** — once you pin to the source language, the reproduction conditions are gone, and you cannot re-derive the reporter's locale from a fallen-back screen.
- **Snapshot the raw bytes / raw stored value of a corrupted record** before any remediation runs, so you can name the exact wrong-encoding transform and prove the repair is lossless.
- **Record the instant and the DST-relative timing** of a clock bug, because it may not recur until the next transition six months out.
- **Note which axis you'd confirmed** (encoding vs catalog vs format vs zone) so the root-cause session doesn't restart triage from zero.

The staff framing: mitigation and root-cause are not competing, they're *sequenced*. Pin the locale (or halt the poisoned writes) to stop the bleeding, preserve the evidence that makes the bug reproducible, then diagnose the axis you'd already localized — calmly, off the critical path, in the locale you finally know how to reproduce.

## See also

- [Tools](./tools.md) — the instruments this playbook reaches for.
- [The route up (concepts)](./concepts.md) — the 10-rung ladder these failures map back to.
- [Timezone-correct display lesson](./lessons/L07-timezone-correct-display.md) — the deep dive behind the DST/day-boundary nightmares.
- [Testing & i18n governance lesson](./lessons/L10-testing-and-i18n-governance.md) — pseudo-loc and CI gates that stop these bugs before prod.
- [../time-clocks-timezones/_index.md](../time-clocks-timezones/_index.md) — the mechanics behind the clock-related hard bugs.
- [../unicode-text-encoding/_index.md](../unicode-text-encoding/_index.md) — the byte-level layer under every mojibake bug.
