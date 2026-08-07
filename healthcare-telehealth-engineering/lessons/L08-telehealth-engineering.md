# Telehealth Engineering
> Real-time video is PHI end to end — the safeguards you already know have to survive contact with WebRTC.

**Tier:** 8/10 - Advanced | **Lesson handle:** `telehealth-engineering`

*Educational content, not legal or compliance advice. Consult qualified counsel and a compliance professional for anything you ship.*

## Intuition

Every other lesson in this guide has been about data at rest, in a database, in a log line — things that sit still long enough for a control to wrap around them. Telehealth breaks that assumption. A video visit is PHI that is *born* live, streamed across a mesh of servers you may not fully control, sometimes recorded into a file that outlives the call, and displayed on a screen that could be facing a coworker's desk. The stethoscope moment — a clinician looking at a patient's face and hearing their voice — has been turned into packets, and every safeguard from Lessons 3-7 (access control, encryption, audit logging, minimum-necessary) still applies, but now it has to apply to a moving target with sub-second latency requirements.

The temptation for engineers is to treat "add video" as a UI feature: drop in a WebRTC SDK, get a green checkmark on a demo, ship it. The HIPAA reality is that you've just added a new PHI transmission and storage system to your architecture, with its own vendor chain (Lesson 4), its own encryption surface (Lesson 5), its own access control problem (Lesson 6), and — if you record — a new category of ePHI that needs retention and disposal planning (Lesson 9). This lesson is about the places that are specific to real-time video: the waiting room, consent, recording, and the actual path a video frame takes from one camera to another.

## What's actually happening

Think of a telehealth visit as PHI moving through four distinct zones, each with its own risk profile:

1. **The waiting room** — a pre-visit holding state where a patient has already disclosed something (their name, appearance, sometimes a check-in form) but treatment hasn't started. This is PHI. If it's visible to other patients or held in a session that isn't properly isolated per-patient, that's a minimum-necessary and possibly an unauthorized-disclosure problem.
2. **The call itself** — the live audio/video stream, plus the signaling data that sets it up (who's calling whom, session identifiers, sometimes chat messages exchanged during the visit).
3. **The recording, if any** — a persisted artifact that turns a transient encounter into a stored ePHI file, with its own access controls, retention clock, and disposal obligation.
4. **The infrastructure in between** — the actual servers and network paths (signaling server, TURN relay, media server if you use an SFU/MCU) that touch the stream, each of which is a potential business associate or subprocessor.

The engineering habit that keeps this tractable is to draw the literal path a packet takes and ask, at every hop, "does this component *need* to see decrypted PHI, and if so, is it under a BAA, encrypted, access-controlled, and logged?" WebRTC's own architecture actually helps here — media is end-to-end encrypted between peers by default (SRTP/DTLS) — but "by default" doesn't mean "always," and the moment you add anything server-side (recording, transcription, an SFU that needs to inspect streams, an AI note-taker) you've inserted a new party into the trust boundary.

```mermaid
sequenceDiagram
    participant P as Patient (browser/app)
    participant WR as Waiting room service
    participant SIG as Signaling server
    participant TURN as TURN/SFU relay
    participant C as Clinician (browser/app)
    participant REC as Recording store (if enabled)

    P->>WR: Join session (identity + consent check)
    WR-->>P: Isolated per-patient waiting state
    C->>SIG: Admit patient
    SIG->>P: Session offer/answer (SDP)
    SIG->>C: Session offer/answer (SDP)
    P->>TURN: Encrypted media (SRTP/DTLS)
    C->>TURN: Encrypted media (SRTP/DTLS)
    TURN-->>P: Relayed encrypted media
    TURN-->>C: Relayed encrypted media
    opt Recording enabled
        C->>P: Explicit recording consent prompt
        TURN->>REC: Recorded stream (encrypted at rest)
    end
```

**The takeaway: every box on this diagram that touches PHI needs its own answer to "BAA, encryption, access control, logging" — the call itself isn't one control boundary, it's five or six.**

### Waiting room isolation

A waiting room is a pre-visit lobby state, and it's easy to build it like a chat room: everyone waiting for the same clinician sits in one list. That list is itself PHI exposure — patient names (and sometimes reasons for visit, if your intake form surfaces anything there) visible to other patients, or worse, one patient's video/audio preview leaking into a shared pre-call screen before the clinician admits them. The engineering posture is the same minimum-necessary rule from Lesson 2, applied to a UI: each patient's waiting-room session should be its own isolated context, with no visibility into who else is waiting, and no live media exchanged until the clinician actively admits that specific patient into a private room.

### Consent

Telehealth consent is doing two different jobs that engineers often collapse into one checkbox:

- **Consent to receive care via telehealth** — often a clinical/legal requirement independent of HIPAA, sometimes state-specific, establishing that the patient agrees to be treated this way instead of in person.
- **Consent to recording** — a separate decision, because recording changes what happens to the encounter after it ends. A patient can consent to a video visit and still reasonably expect it isn't being saved.

These need to be captured, timestamped, and tied to the specific session — not a one-time "I agree to telehealth" buried in account signup months earlier. If recording is toggled on, the system should be able to show, per session, that the consent for *that* recording was captured, not just that the account has telehealth enabled somewhere in its history.

> **Common misconception:** "The patient joined the video call, so they consented to whatever we do with it." Joining a call is consent to the visit happening over video. It is not consent to recording, to a third-party transcription bot silently listening in, or to the call being visible to anyone besides the treating clinician. Each additional use needs its own clear disclosure and consent capture.

### Recording as a new PHI lifecycle

The moment you record, you've created a new file category, and everything from Lesson 9 (retention, disposal, patient rights) now applies to it specifically. Practically, recording changes several things at once:

- **Storage** — the recording needs encryption at rest (Lesson 5) and its own access-controlled location, not a generic file share.
- **Access** — who can *view* a recording after the fact is a narrower group than who could be in the live call; treat recording access as its own role, not inherited from "clinician."
- **Audit logging** — viewing a stored recording is a PHI access event exactly like opening a chart, and needs to hit the same audit log from Lesson 7. "We logged the call happening" is not the same as "we logged every time someone played back the recording afterward."
- **Retention** — a recording is a data type with its own retention clock, which may differ from the clinical note generated from it. Don't assume "keep it as long as the record" is the right default without deciding it deliberately.
- **Third-party AI scribes** — if an AI note-taking or transcription vendor listens to the call (live or from a recording), that vendor is a business associate that needs a BAA before it ever hears audio, per Lesson 4. This is one of the most common places telehealth products quietly add an uncovered vendor.

### Mapping the WebRTC media path

WebRTC's headline feature is that media between two peers is encrypted end-to-end via SRTP over DTLS — the media itself doesn't need a server in the middle to decrypt it just to relay it. But almost no production telehealth product is truly peer-to-peer, because NAT traversal and reliability require infrastructure:

- **Signaling server** — negotiates the connection (who's calling whom, session setup) but typically does not see media content. It does see metadata: participant identities, session timing, sometimes IP addresses. That metadata can itself be PHI-adjacent (a signaling log that shows "Patient X connected to Dr. Y's telehealth session at 3:04pm" is telling you about a treatment relationship) and belongs in your PHI inventory even if audio/video never touches that server.
- **STUN/TURN relay** — STUN just helps peers discover their public address; TURN relays media when a direct peer-to-peer path can't be established (common on restrictive networks). A TURN relay can be pure pass-through of already-encrypted packets, in which case it may plausibly sit in a reduced-risk category — but only if you've verified it never decrypts, never logs payload, and is run by a vendor under contract, not "still counts as a conduit because it's just relaying." Don't assume conduit status; verify it the way Lesson 4 describes.
- **SFU (Selective Forwarding Unit)** — many multi-party or recorded telehealth setups use an SFU that receives each participant's encrypted stream and forwards it to others, and in recording setups, often needs to be the one composing/writing the recording — meaning it may need decrypted media, which puts the SFU operator squarely in business-associate territory, not conduit territory.
- **Transcription/AI layers** — anything listening to audio to generate text or summaries is receiving PHI, full stop, whether it's real-time or post-hoc.

The engineering discipline is to actually draw this diagram for your own stack — not assume WebRTC's marketing about end-to-end encryption means your specific deployment never has a server touching plaintext media. If you add recording, an SFU, or an AI scribe, you've added a party that sees PHI, and that party needs the same BAA and safeguard treatment as any other vendor in the chain.

## The workflow (copy this)

1. **Draw the actual media path for your stack.** List every hop a video/audio stream or its signaling data passes through: browser/app -> signaling server -> STUN/TURN -> SFU/MCU (if any) -> recording store (if any) -> transcription/AI layer (if any) -> playback. Use the sequence diagram above as your starting template.
2. **Classify each hop: conduit or business associate.** For each component, determine whether it ever has access to decrypted media/signaling PHI. If yes, it's a business associate needing a BAA (Lesson 4) — don't lean on the conduit exception without verifying it holds.
3. **Isolate the waiting room per patient.** No shared visibility into who else is waiting; no live media exchanged before explicit clinician admission.
4. **Capture two distinct consents, per session.** Telehealth-as-modality consent, and recording consent — separately, timestamped, tied to the specific session, not a blanket account-level flag.
5. **Treat the recording as a first-class ePHI asset.** Assign it encryption at rest, its own access-controlled location, a defined retention period, and audit logging on every playback — not just on capture.
6. **Verify encryption end to end, not just "WebRTC is encrypted."** Confirm SRTP/DTLS is actually enforced for your specific SDK/vendor configuration, and separately confirm the recording is encrypted at rest and in transit to storage.
7. **Log admission and access events, not just the call.** Who was admitted, when, by whom, and — separately — who viewed the recording afterward, feeding the same audit log from Lesson 7.
8. **BAA every vendor that can see or hear PHI**, including AI scribes and transcription services, before they go live on a single real patient session.

## Produce the artifact

Build a **telehealth media-path map** for your own product (or a hypothetical one), one row per hop:

| Hop | Component/vendor | Sees decrypted PHI? | Conduit or business associate? | BAA in place? | Encrypted at rest/in transit? | Logged? |
|---|---|---|---|---|---|---|
| Signaling | ... | metadata only | ... | ... | ... | ... |
| Media relay | ... | ... | ... | ... | ... | ... |
| SFU/recording composer | ... | ... | ... | ... | ... | ... |
| Recording storage | ... | ... | ... | ... | ... | ... |
| Transcription/AI scribe | ... | ... | ... | ... | ... | ... |

Fill every cell honestly, including the ones that embarrass you. A blank "BAA in place?" cell next to "sees decrypted PHI? yes" is the finding that matters — that's the vendor you go get a BAA from before the next real patient session, not after.

## Pitfalls

- **Trusting "WebRTC is encrypted" as the whole answer.** SRTP/DTLS encrypts media between endpoints, but the moment you add a server that needs plaintext (recording, SFU, transcription), that server is now a party that can see PHI — and needs its own BAA and safeguards.
- **Treating TURN relays as automatically conduit-exempt.** A relay that only ever forwards already-encrypted bytes may plausibly qualify, but a misconfigured or vendor-managed relay that decrypts or logs payload does not. Verify, don't assume.
- **Collapsing telehealth consent and recording consent into one checkbox.** Consenting to a video visit is not consenting to it being recorded, transcribed, or reviewed by an AI tool.
- **Shared waiting rooms that expose other patients' presence or preview media.** Minimum-necessary applies to the lobby, not just the exam room.
- **Recording without a retention decision.** "We'll figure out how long to keep these later" means the recordings accumulate indefinitely with no disposal plan — a retention and disposal gap, not a neutral default.
- **Logging that the call happened but not who viewed the recording afterward.** A recording is accessed every time it's played back, and each playback is a PHI access event that belongs in the audit log.
- **Adding an AI scribe or transcription vendor without a BAA "because it's just for internal notes."** If it hears PHI, it's a business associate, regardless of how the output is used downstream.
- **Assuming a single "is this encrypted" checkbox covers the whole path.** Encryption needs to be verified at each hop separately: browser-to-relay, relay-to-relay if multi-hop, and recording-in-transit-to-storage are three different questions.

## Terms used

- **WebRTC** — the browser/app standard for real-time peer-to-peer audio, video, and data, underlying most telehealth video products.
- **SRTP/DTLS** — the encryption protocols WebRTC uses to protect media in transit between peers.
- **Signaling server** — the component that negotiates a WebRTC session (who's connecting to whom) without necessarily carrying the media itself.
- **STUN** — a protocol that helps a device discover its public network address for peer-to-peer connection setup.
- **TURN** — a relay server used when a direct peer-to-peer media path isn't possible; it forwards media traffic between endpoints.
- **SFU (Selective Forwarding Unit)** — a media server that receives each participant's stream and forwards it to others, common in multi-party or recorded calls; may require decrypted access to media depending on configuration.
- **Conduit exception** — the narrow HIPAA carve-out for entities that merely transmit PHI without accessing it in any meaningful way (see Lesson 4); does not apply to anything that decrypts, stores, or processes content.
- **Waiting room** — the pre-visit holding state where a patient checks in before being admitted to a private session with a clinician.
- **Business associate (BA)** — a vendor or service that creates, receives, maintains, or transmits PHI on a covered entity's behalf (Lesson 1/4); requires a BAA before handling any real PHI.

## Going deeper

- Read your video vendor's own security/architecture documentation for exactly where media is decrypted server-side (recording, transcription, moderation features) — don't infer this from general WebRTC knowledge, since specific product configurations vary.
- If you use a third-party telehealth platform rather than building your own WebRTC stack, confirm their BAA explicitly covers video, recording, and any AI features you enable — a general platform BAA doesn't automatically extend to every add-on feature.
- Revisit Lesson 4 (BAAs and the vendor chain) when adding any new telehealth-adjacent vendor — AI scribes and transcription tools are the most common place teams forget this step.
- Revisit Lesson 9 for how to actually decide and enforce a retention period once recordings exist.

## Check yourself

1. Why isn't "WebRTC encrypts media end-to-end" sufficient to conclude your telehealth product's video path is fully protected?
2. What are the two separate consents a telehealth visit needs, and why can't one checkbox cover both?
3. Give an example of a component in the WebRTC media path that might qualify as a conduit, and one that almost certainly doesn't. What's the distinguishing question you ask?
4. A recording has been sitting in storage, encrypted, for six months, and nobody has viewed it. Has anything in the audit log been missed so far? What about the day someone finally plays it back?
5. Why is a shared list of "patients currently waiting" in a telehealth waiting room a minimum-necessary problem, even before any video starts?

<details><summary>Answers</summary>

1. Because "encrypted end-to-end" only describes the direct peer-to-peer path; any server added for recording, multi-party relay (SFU), or transcription may need to decrypt media to do its job, which inserts a new party that sees PHI in plaintext — a fact that has to be evaluated per-hop, not assumed away by WebRTC's general encryption story.
2. Consent to receive care via telehealth (agreeing to be treated over video instead of in person) and consent to recording (agreeing that the specific session will be saved). One checkbox can't cover both because a patient can reasonably want video care without wanting it recorded — they're independent decisions with different downstream consequences.
3. A TURN relay that only ever forwards already-encrypted SRTP packets without decrypting or logging payload content could plausibly qualify as a conduit. An SFU that composes a recording (and therefore needs decrypted media) almost certainly does not. The distinguishing question: does this component ever have access to decrypted PHI, even transiently?
4. Nothing has necessarily been missed yet — the recording sitting untouched, encrypted, doesn't generate an access event. But the moment someone plays it back, that playback is a PHI access event and needs to be captured in the same audit log used for chart access (Lesson 7) — a gap here is "we log calls happening but not recordings being viewed afterward."
5. Because other patients in the waiting list can see who else is present (and possibly preview media or intake info), which discloses PHI (the fact that a named patient is seeking care) to people who have no treatment relationship to them and no need to know — a minimum-necessary violation before any clinical content is even exchanged.

</details>

## TL;DR

- Real-time video is PHI end to end — every hop in the media path (signaling, relay, SFU, recording, transcription) needs its own answer on encryption, access control, BAA status, and logging.
- WebRTC's built-in SRTP/DTLS encryption covers the peer-to-peer path, but any server that decrypts media (recording, SFU composition, AI transcription) becomes a business associate, not an automatic conduit.
- Isolate waiting rooms per patient — no shared visibility into who else is waiting, no live media before explicit admission.
- Capture telehealth-modality consent and recording consent separately, per session, timestamped — never inferred from "they joined the call."
- A recording is a new ePHI asset the moment it's created: it needs encryption at rest, its own access controls, a defined retention period, and audit logging on every playback, not just at capture.
- Don't assume the conduit exception applies to relays or infrastructure vendors — verify they never decrypt, store, or log PHI content before treating them as out of scope.
- AI scribes and transcription tools are PHI recipients like any other vendor and need a BAA before hearing a single real patient session.
- This is educational content, not legal or compliance advice — validate your specific architecture and consent flows with qualified counsel and a compliance professional.
