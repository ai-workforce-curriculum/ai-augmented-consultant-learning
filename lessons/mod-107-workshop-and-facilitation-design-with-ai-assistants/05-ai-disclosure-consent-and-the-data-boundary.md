# Chapter 5 — AI Disclosure, Consent, and the Data Boundary

> *The AI in the room is a named participant. Participants know it is there, know what it can hear, know what leaves the room with it, and have said yes. If any of those four is missing, the AI does not run.*

## Motivation

Chapters 1 through 4 operated the lifecycle, the scope, the live assistant, and the synthesis. Each assumes the AI is in the room with the participants' knowledge and consent. This chapter is the depth read on how that knowledge and consent are actually established — the disclosure script, the data boundary, the consent artifact, and the handling of the awkward edge cases.

The chapter matters for four reasons that compound:

- **Legal.** The EU AI Act Article 50 requires disclosure where participants are "interacting with an AI system"; the fact pattern of a workshop with a facilitator-side assistant and AI-assisted transcription plausibly triggers it. GDPR and jurisdictional-equivalent consent rules apply to the transcript as personal data. State-level biometric-privacy laws (Illinois BIPA and peers) apply to voice recordings. The engagement does not get to decide whether these rules apply; it gets to decide whether to run the workshop in compliance with them or not.
- **Contractual.** The client's DPA and acceptable-use policy with the firm sometimes forbid certain AI-adjacent uses by default. A workshop that runs an AI-assisted transcript in violation of the DPA is a contract issue the engagement will own afterwards.
- **Relational.** Participants who discover after the workshop that AI was in the loop — that the transcript ran through an LLM they did not know about, that the facilitator was being prompted by an assistant they did not see — trust the engagement less. Trust is the engagement's only asset at the senior-client-facing level; eroding it to save five minutes of disclosure is a bad trade.
- **Reputational.** A specific failure mode: a participant mentions to a peer that a workshop was "AI-assisted" without the detail, the peer spreads a rumour that the engagement "used AI to write the synthesis", and the firm's reputation for honest consulting work takes a quiet hit. Pre-empted by clear disclosure at the open, this failure mode does not occur.

This chapter is the operating discipline for disclosure and consent. It is intentionally boring and specific. The specificity is the point: disclosure is a legal/relational artifact that works because it is written down, said out loud, and signed off on — not because it is thoughtfully gestured at.

## Core concepts

### The four questions disclosure answers

Any disclosure to the room has to answer four questions explicitly, in simple language, before the workshop proper begins:

1. **What AI is in the room?** Named models and named tools — *"we are using Claude Opus 4.7 as a facilitator-side assistant visible only on my laptop, and Otter.ai on an enterprise tier for transcription"*. Not generic *"AI tools"*. Named specifically.
2. **What can it hear?** The transcription tool hears everything spoken aloud and records it. The facilitator-side assistant does not hear the room at all; it only receives what the facilitator types to it. The distinction matters because it is the input to the next question.
3. **What leaves the room with it?** The transcription vendor's servers (specifically, the vendor's enterprise-tier under the engagement's DPA) receive the audio and the transcript. The facilitator-side assistant's vendor receives whatever the facilitator types — which, under the Chapter 3 discipline, is paraphrases of participant positions plus the pre-read context. Named vendors; named data flows; named retention policy (usually "retained for 30 days, no training, deleted on engagement close").
4. **What are participants' choices?** Explicit opt-out options. A participant who does not want to be transcribed can ask for transcription to be paused during specific comments. A participant who objects to the facilitator-side assistant can ask the facilitator to work without it (which is acceptable because Chapter 3's discipline is that the facilitator can run the workshop without the assistant). Participants who do not want direct quotes attributed to them in the synthesis can say so and the synthesis anonymises them.

The four questions are the content; the delivery is what the next sections specify.

### The disclosure script, specified

At the open of the workshop, before the agenda, the facilitator reads or paraphrases a short script. Target length: 90 to 120 seconds spoken. One concrete shape:

> *"Before we start, a quick disclosure about the AI tools we are using today.*
>
> *First, I have a facilitator-side assistant open on my laptop — this is Claude Opus 4.7 running under our firm's enterprise agreement, with no training on our content. It is loaded with the pre-read, the agenda, and the engagement context. I use it when I want a fast analogue, a counter-example, or a specific framing — it responds to me, I decide whether anything in the response is useful, and anything that lands in this room will land in my voice. The assistant does not hear the room; it only sees what I type. It is on my screen alone.*
>
> *Second, we have transcription running on Otter.ai enterprise tier. The transcription hears everything we say, records it, and produces a transcript the engagement team uses to write the synthesis you will receive on Monday. The transcript is stored on \[named vendor\] servers under \[named DPA\]; the vendor does not train on it; we delete it 30 days after the engagement closes. If any of you wants transcription paused for a specific comment, say 'off the record' and we will pause; say 'back on' when you are done. If any of you wants to not be quoted by name in the synthesis, let me know by the end of the day and the synthesis will paraphrase without attribution for your comments.*
>
> *That is the full picture. Is there anything you want me to clarify before we begin?"*

Three properties of this script matter:

- **Specificity.** Named models, named tools, named data flows, named retention. The word "AI" alone does not appear generically — every reference is to a specific system.
- **Participant agency.** Every AI use has an opt-out. The transcription opt-out is comment-level ("off the record"); the assistant opt-out is global ("if any of you objects, I'll work without it"); the synthesis attribution opt-out is comment-level by participant.
- **Invitation to clarify.** The final sentence is not a formality. Participants sometimes do ask; the facilitator should budget a minute to answer specifics.

The script is rehearsed. A script read for the first time at the open of a workshop lands awkwardly; a script rehearsed twice in the week before lands as part of the facilitation. Chapter 1's T-3 preparation step includes rehearsing this.

### Written consent: when and in what form

For most workshops the verbal disclosure at the open plus a note in the pre-read is sufficient. The note in the pre-read is a two-paragraph section before the agenda, titled *"AI use during this workshop"*, that previews what the disclosure script will cover. This gives participants time to raise concerns in advance.

Three categories of workshop require **written consent** in addition to the verbal and pre-read disclosure:

- **Regulated-industry clients.** Financial services, healthcare, public sector, education. Written consent protects the client and the engagement; it is often the client's own compliance team's requirement.
- **Workshops with external participants.** A workshop that includes customers, partners, suppliers, or other parties who are not employees of the client company. External participants do not have the client's internal AI-use briefing; written consent gives them the specific information and a decision point.
- **Workshops in jurisdictions with specific consent rules.** EU-based workshops under GDPR + EU AI Act. State-specific recording-consent jurisdictions in the US (all-party-consent states: California, Florida, Illinois, Maryland, Massachusetts, Montana, Nevada, New Hampshire, Pennsylvania, Washington — list may change; the engagement checks before each workshop).

A simple written consent form carries: the content of the four disclosure questions, a signature line, and an opt-out box for each specific AI use. Form is signed before the workshop begins (at the door is acceptable; better is sent with the pre-read and returned in advance). Unsigned attendees are either (a) worked with on paper-only modes — no transcription, no assistant for their portions — or (b) asked to decide in the five-minute period before the workshop opens. The decision is the participant's; the engagement does not pressure.

### The data boundary: what the AI tools actually see

The disclosure must be consistent with what actually happens. This section specifies what each tool genuinely sees and what leaves the room, because disclosure that mis-represents the data flow is worse than no disclosure.

**Transcription tool.** Sees the audio of the full workshop. Processes it on vendor-controlled servers (which, for enterprise-tier under DPAs, are usually in a client-selected region — US, EU, or UK, depending on the vendor's offering). Produces a transcript. Retains the audio and transcript under the DPA's retention policy. Does not use the content for model training (enterprise-tier guarantee; check the specific DPA).

**Facilitator-side assistant.** Sees (a) the context-load prompt — pre-read, agenda, participant context — which is the engagement's own material plus the client's sanctioned pre-read; (b) the facilitator's queries, which are usually paraphrases of what is happening in the room. The queries do not include verbatim participant quotes unless the facilitator explicitly paraphrases them out. Under Chapter 3's discipline, queries say *"the COO just raised the concern about peer-scale operationalisation"*, not *"the COO just said 'nobody at our scale has made this work'"* with attribution.

The distinction between transcription-sees-everything and assistant-sees-facilitator-paraphrases is load-bearing. It means that:

- The transcription vendor's DPA covers the complete workshop content. The facilitator-side assistant's vendor sees a different, narrower slice.
- A participant who opts out of transcription has a cleaner cut: nothing they say reaches the transcription vendor, and the facilitator does not paraphrase their comment to the assistant. The facilitator just carries the comment in their own head and in paper notes.
- A participant who objects to the assistant specifically — without objecting to transcription — can be accommodated by the facilitator pausing assistant use for the sensitive portions.

**Synthesis-time model use.** Whatever model runs the synthesis (usually a different session from the facilitator-side assistant) sees the cleaned transcript. The same DPA considerations apply; the engagement's firm-level policy and the client's engagement contract govern which model this is. Chapter 4's loop uses whatever the engagement is standardised on (typically the firm's enterprise Claude or ChatGPT).

The disclosure script should accurately reflect which of these three tools (transcription, facilitator-side assistant, synthesis-time model) are in play. If synthesis will be drafted with AI, that should be disclosed — usually at the end of the workshop as the follow-up is previewed, not at the open. "The synthesis you'll receive Monday will be drafted using our enterprise AI tools against the transcript; the engagement team will verify every theme against the transcript before shipping" is the shape.

### The vendor-DPA check, in practice

Before the workshop, the engagement's team lead confirms:

- The transcription vendor's enterprise-tier DPA is signed by the firm and covers the workshop's client (if the client is not under an existing MSA, this may require a point-in-time addendum).
- The DPA specifies no-training, retention period, data-residency region, and sub-processor list acceptable to the client.
- The facilitator-side assistant's vendor is on the firm's approved list for this engagement, and the client has not objected to the specific vendor.
- Any client-specific restrictions (e.g., *"no vendor whose data centres include the APAC region for this engagement"*) are checked.

This work is the mod-108 depth read; mod-108 teaches how a consultant reads a DPA. For this chapter the operational test is: *before the workshop, the team lead can state in one sentence, for each AI tool in play, where the data goes, who holds it, how long, and whether the vendor trains on it.* If any of the four is unknown, the tool does not run.

### The awkward edge cases

Three recurring edge cases that need named handling:

**The off-the-record moment.** A participant says something and immediately says "off the record" or something equivalent after. The transcription has already captured the comment. Three operational moves:

- The scribe (and the facilitator, who may be the scribe) notes the request immediately.
- At the synthesis step, the specific transcript segment is redacted — not just left out of the synthesis, but marked in the transcript itself as "redacted at participant request at HH:MM" and the audio is deleted from the vendor as per the DPA's deletion-on-request clause.
- The participant is informed afterwards that the redaction happened and asked to confirm.

This handling costs the engagement 10 minutes per redaction and is cheap insurance against the participant discovering later that the comment is on a transcript somewhere.

**The participant who did not consent and was in the room anyway.** Sometimes a participant arrives unannounced (an exec's chief of staff who joined at the last minute, a second division president who was invited after the pre-read went out). The facilitator should:

- State the disclosure again at the first break, specifically to the new participant.
- Give them the opt-outs as if they had attended the open.
- Document the just-in-time consent in the engagement's record.

If the new participant opts out of transcription, the facilitator pauses transcription for the rest of the day (because selective pausing in real-time is unreliable), accepts the reduced-fidelity synthesis, and discloses the change to the group.

**The client sponsor who wants AI use *not* disclosed.** This is the most important edge case. A client sponsor occasionally asks the engagement to not disclose AI use to the room, for reasons that range from the reasonable (*"the room will fixate on it and miss the substance"*) to the unreasonable (*"let's see if they notice"*). The answer is **no**. The engagement does not run undisclosed AI in client workshops. The reasons:

- The legal frame (EU AI Act Article 50, consent rules, state-level recording laws) does not accept the client sponsor's wish as consent on behalf of participants.
- The relational cost of disclosure-after-the-fact (when a participant discovers AI was in play) is high.
- The firm's own standing policy (if the firm is operating this track correctly, per [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/)) will specify disclosure as a non-negotiable.

The consultant's move when the client sponsor pushes back is to explain the three reasons, offer to tighten the disclosure script to be shorter and less fixation-triggering, and hold the line. A sponsor who continues to insist is a signal of a broader relationship-level issue that the engagement partner should step into; it is not a scope issue the facilitator should negotiate alone.

### Transcription-off workshops

Some workshops run without transcription. Operational reasons include:

- Senior-executive workshops where the topic is strategic and the room's comfort with transcription is low.
- Workshops in jurisdictions where recording-consent rules are complex enough that the preparation cost outweighs the benefit.
- Follow-up workshops where the first session established enough shared context that the second does not need a transcript.

A transcription-off workshop still runs under disclosure for the facilitator-side assistant. The facilitator's running notes are the fallback for synthesis; the synthesis is produced from notes rather than from transcript. The Chapter 4 loop runs on notes with the traceability claim weakened to "facilitator's notes from HH:MM" rather than "transcript at HH:MM:SS".

The tradeoff is explicit: lower-fidelity synthesis in exchange for room comfort. For many senior workshops that tradeoff is correct.

### What "AI-assisted" means on the synthesis footer

The synthesis that ships has a provenance footer that names the AI tools used. One concrete shape:

> *"Synthesis drafted by \[Consultant name\] with Claude Opus 4.7 against the transcript recorded by Otter.ai enterprise tier. Themes and decisions verified against transcript rows by \[Scribe name\]; reviewed by \[EM name\]. Transcript retained under the engagement's DPA until 2026-07-15 (engagement close + 30 days), after which it will be deleted per vendor policy."*

The footer is the mod-106 Chapter 5 provenance-footer shape specialised for the workshop context. It is the written answer to "what AI is in this document and where did the material come from".

### The disclosure in the pre-read

Chapter 1 named the pre-read; this section specifies the AI-disclosure paragraph that lives in it. Two paragraphs, usually on the back of the first page:

> *"**AI use during this workshop.** We will use a facilitator-side AI assistant (Claude Opus 4.7 on our firm's enterprise tier) to support the facilitator with analogues and counter-examples. The assistant is on the facilitator's laptop alone; it does not see or hear the room. We will also use AI-assisted transcription (Otter.ai enterprise tier) to capture a transcript the engagement team will use to write the synthesis you receive by Monday. The transcript is stored on \[vendor\] servers under our firm's data-processing agreement; the vendor does not train on our content, and the transcript is deleted 30 days after the engagement closes.*
>
> *You can ask for transcription to pause for specific comments (say "off the record"), ask not to be quoted by name in the synthesis, or ask the facilitator to work without the assistant. A written consent form is attached if you prefer to document your opt-out choices in advance. Please raise any questions with \[engagement lead\] before the workshop."*

The pre-read paragraph lets the disclosure script at the open be shorter, because the participants have already read it. Rehearsed facilitators compress the open-script to about 60 seconds when the pre-read has done its job.

## Example: the disclosure applied to a sensitive workshop

A mid-market healthcare client is running a two-day workshop with the exec team *plus two external advisors* (a former health-system CIO, an academic specialist in provider-AI deployment). The workshop will discuss specific patient-safety considerations and a vendor shortlist.

**T-10: pre-read.**

Pre-read includes the AI-use disclosure paragraph. Pre-read ships to all 10 attendees (6 internal, 2 external, plus 2 consultant-side team).

**T-5: written consent.**

Because the workshop includes external participants and is in a regulated industry, written consent is required. Consent form is sent with the invitation. Nine signatures return by T-3. One participant — the former health-system CIO — asks a specific question about data residency; the engagement lead answers (US-based vendor, US-region storage, DPA-level deletion) and the signature returns.

**T-3: rehearsal.**

Facilitator rehearses the open-script. In rehearsal, the consultant team notices the script assumes everyone has read the pre-read's AI-use paragraph; because the two external participants are reading a lot of engagement material in the week before, they may have skimmed it. The team adds one sentence to the open-script to re-anchor: *"as covered in the pre-read's AI-use note, which some of you may have skimmed in the context of the broader pre-read — let me re-state the specifics now."* The script runs 100 seconds.

**T-0: open.**

The facilitator reads the script at 8:05 am. The former health-system CIO asks one clarifying question about whether the facilitator's assistant has access to any patient-identifying data (answer: no, the pre-read was redacted of patient identifiers specifically, and the engagement's charter prohibits patient-identifying data from touching any model). The academic specialist asks about the synthesis distribution (answer: internal to the 10 workshop participants, plus 3 named implementation-team members, not beyond). Both are satisfied.

**11:40 am — off-the-record moment.**

The CFO makes a comment about a specific competitor vendor's ownership change and immediately says "off the record on that one". The facilitator confirms audibly ("noted, off the record"); the scribe marks the segment; the facilitator carries the substance in paper notes without quoting.

**Synthesis.**

At synthesis time, the CFO's comment is redacted from the transcript at 11:40:13–11:40:47, the audio for that segment is deletion-requested from the vendor, and the synthesis does not mention it. The provenance log's `notes` field records the redaction.

**T+3: ship.**

Synthesis ships with the Chapter 4 four sections plus the AI-use provenance footer. Participants read it; the academic specialist later mentions to the engagement partner that the disclosure discipline was the first time he had seen an engagement handle AI in a workshop in a way he would recommend to his own colleagues. That is a durable relational win.

## Summary

- The AI in the room is a named participant. Participants know it is there, know what it can hear, know what leaves the room with it, and have said yes. Four conditions; if any is missing, the AI does not run.
- Disclosure answers four questions: what AI is in the room; what can it hear; what leaves the room with it; what are participants' choices. Specifically, named, not generic.
- The disclosure script is 60–120 seconds, rehearsed, delivered at the open, and backed by an AI-use paragraph in the pre-read. The pre-read paragraph lets the script be short.
- Written consent is required for regulated industries, workshops with external participants, and jurisdictions with specific consent rules. Verbal + pre-read is usually sufficient for other workshops.
- The data boundary differs by tool: transcription hears everything and processes under the DPA; the facilitator-side assistant sees facilitator-paraphrased context only; synthesis-time model sees the cleaned transcript. The disclosure should accurately reflect each.
- The vendor-DPA check runs before the workshop. For every tool in play the team lead can state where the data goes, who holds it, how long, and whether the vendor trains on it. If any is unknown, the tool does not run.
- Edge cases: off-the-record moments (redact, delete, confirm); unannounced participants (just-in-time consent at the first break); the sponsor who wants undisclosed AI (no; the engagement holds the line).
- Transcription-off workshops are acceptable and sometimes correct — the synthesis runs from facilitator notes with weaker traceability; the tradeoff is explicit.
- The synthesis footer names the AI tools and the provenance chain. This is the mod-106 Chapter 5 shape specialised for the workshop context.
- The legal frame (EU AI Act Article 50, GDPR, state recording-consent rules), the contractual frame (DPA), the relational frame (trust), and the reputational frame (brand) all converge on the same discipline. The specificity is the point; disclosure that mis-represents the data flow is worse than no disclosure.
