# Chapter 2 — Consent, Data-Handling, and the Ethics of AI-Assisted Interviews

> *The interviewee is the one whose voice is on the recording. Every ethics question in this chapter resolves to: did they know, did they agree, and could they revoke? Everything else is implementation detail.*

## Motivation

The AI moves in [Chapter 1](01-the-ai-augmented-interview-lifecycle-question-ladders-and-live-support.md) assume you have an audio recording and a transcript. Neither exists by default. Both depend on the interviewee agreeing — knowingly, freely, and specifically — to being recorded, and on the resulting audio and transcript being handled within a data-protection posture the client can defend to its own legal, compliance, and regulator interlocutors. Getting this wrong is the fastest way to turn an interview programme into an engagement-ending incident.

Two shapes of failure recur:

- **The quiet default.** A consultant turns on "Zoom AI Companion" or an in-built transcription toggle at the start of every meeting and never asks. The interviewee may or may not notice; the recording and its derived summary end up in a vendor cloud the client never approved; a sensitive quote surfaces months later in a context the interviewee did not sign up for. The consultant did not intend harm; the engagement is in breach anyway.
- **The over-generous disclosure.** A consultant promises "this is completely confidential" to extract candour, when in fact the engagement contract and the client's policies require the interview content (not just the finding) to be shared back to specific client sponsors. The interviewee speaks freely under a false premise; the consultant is now choosing between betraying the promise and burying load-bearing evidence.

The ethics of AI-assisted interviews are not a separate topic from "ordinary" interview ethics — they are the same obligations, operated in a world where the audio, the transcript, and the derived summaries are AI-consumable artifacts that can cross organisational boundaries in ways paper notes never did. This chapter is the depth read on the specific consent, data-handling, and record-posture questions the Level-30 consultant has to answer before an interview starts and must be able to re-answer at any point during the engagement.

The classical research-ethics canon — the Belmont principles of respect, beneficence, and justice; the Nuremberg-derived informed-consent discipline; institutional-review-board practice — sits behind this chapter as the ethical frame. The regulatory layer — GDPR (where the interview touches an EU/EEA data subject), the UK GDPR / Data Protection Act 2018 (UK subjects), CCPA / CPRA (California residents), and two-party vs. one-party consent for recording under U.S. state wiretap law and parallel laws in other jurisdictions — is the legal frame. The client-side AI-governance posture — DPA, approved-vendor list, no-train commitments, residency, and retention — is the operational frame and gets its own depth read in [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/).

## Core concepts

### Three questions the consultant answers before the invite goes out

Every AI-assisted interview resolves to three questions, in this order. Answering them *before* scheduling is cheap; answering them *after* a tense moment with an interviewee is a lot more expensive.

1. **Does this interviewee need to consent to a recording, under which jurisdiction's rules?** Where the interviewee is, and where you are, both matter. Several U.S. states (notably California, Illinois, Massachusetts, Pennsylvania, Washington, among others) are "all-party" / "two-party" recording-consent states: lawful recording requires every party on the call to consent, not just the one doing the recording. Federal U.S. law and many other states are "one-party". For a video call with participants in different jurisdictions, the conservative default is to operate as if the strictest applicable jurisdiction applies — i.e., always get explicit consent from every participant. Separately, GDPR / UK GDPR / CCPA / CPRA may apply to the *processing* of the recording regardless of where the call was made, depending on the interviewee's residency and the client's footprint; the client's legal team names the applicable regime for the engagement at the charter stage. (The specific statutes and their current state are catalogued in [`resources.md`](resources.md); check them at the start of each engagement because rules move.)
2. **Does the client's AI-governance posture allow the audio / transcript to leave the client's environment?** The transcription service you use ingests the audio; the summarisation model you use ingests the transcript. Each is a vendor whose contract, data-residency, and no-train posture must be reconcilable with the client's DPA ([`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/)). "This is on my personal laptop in a free-tier transcription service" is almost never an acceptable posture for interview content that touches client-confidential information.
3. **What is the record-status posture — on-the-record, off-the-record, background, or Chatham-House — the interviewee is agreeing to?** This is not a legal question; it is a promise the consultant makes about how the interview content can be used. The default in a consulting engagement is "non-attributed in the deliverable unless we specifically re-asked and you agreed to be named". Interviewees should know, in plain language, what the default is before they start speaking. The classical journalism-ethics distinctions (on-the-record / on-background / deep-background / off-the-record) are a useful vocabulary even if the exact labels are adapted for the consulting context.

All three questions have to be answered *and* communicated to the interviewee. The communication is the consent script, which is treated as an artifact below.

### The consent script, as an artifact

Treat the consent language as a *reusable artifact* on your engagement, not as an improvised sentence at the start of each call. The script is co-drafted with the client's legal / compliance team at the charter stage (so it is consistent across the engagement team, consistent with the client's DPA, and sayable in a way the consultant will actually say when they are tired at 4pm on a Friday).

A general shape — not verbatim, because the specifics depend on the engagement's jurisdictional footprint and the client's policies, and your client's legal team is the authority for the exact words:

- **Who you are and the engagement purpose.** One or two sentences, matched to what the interviewee was told in the invite.
- **The recording request.** Plain language: that you would like to record the audio, what tool will do the recording, that a transcript will be produced, and how long both will be retained.
- **Where the recording and transcript will live and who can access them.** Which cloud / environment (client-owned, consultancy-owned, vendor-owned), under which contractual posture, and which engagement-team members (and client sponsors, where relevant) will have access.
- **Which AI tools will touch the transcript.** Specifically — e.g., "we will use NotebookLM / an enterprise-tier Claude / an in-house RAG stack — under a no-train posture — to help us summarise and theme the content; we will not feed your audio or transcript to any tool outside that list." Where the client's AI policy requires a named vendor list, name it.
- **How the content will appear in the deliverable.** Will the interviewee be named? Quoted verbatim? Attributed only by role? Aggregated? Under what circumstances could they be named (e.g., with re-consent for a specific quote)?
- **Revocation and correction.** How the interviewee can withdraw consent (and what that means operationally — can derived findings still be used? how long is the window?) and how they can correct a quote they believe has been misrepresented.
- **The explicit ask.** The question that produces a yes/no answer. "May I start the recording now?" is the phrase; the recording does not start until the yes is audible on the eventual recording itself.

The script lives in the engagement workpaper and is attached to the interview invite as a short "about this conversation" preamble. The spoken version in the call is the same substance, shorter, and not read verbatim like a script — but every clause must appear.

### What "off-the-record" actually means in a consulting engagement

The journalism vocabulary is often borrowed and often misused. In a consulting engagement, the distinctions worth operating with are:

- **On-the-record.** The interviewee has consented to being named and quoted. Rare outside sponsor interviews; use sparingly because many interviewees self-censor under it.
- **Non-attributed with role.** The interviewee may appear in the deliverable as "a merchandising director" or "a finance leader we interviewed", with verbatim or lightly cleaned quotes, but without their name. This is the typical consulting default and should be the stated default in the consent script unless the client has asked otherwise.
- **Non-attributed, non-quoted.** The interviewee's content informs the finding but no quote from them appears in the deliverable. Useful when the content is sensitive, when the interviewee is easily identifiable from the role alone, or when they asked for this posture explicitly.
- **Background / not for the deliverable at all.** The interviewee is helping you understand the situation; nothing from the conversation is intended for the deliverable, explicitly or paraphrased. Useful for scoping and stakeholder-map interviews.
- **Off-the-record.** In the strictest journalism sense, the content cannot be used at all. In practice, in a consulting engagement, this is rare because the engagement's whole point is to inform the client; "off-the-record" is more usefully read as "do not use any of this specifically; use it only to inform what you ask other people". Do not promise strict off-the-record when you cannot operationally hold the line.

The interviewee is told the posture *at the start* of the call. If they want to downgrade a specific comment mid-call ("that part is not for the deck"), honour it immediately, mark the timestamp in your notes, and operationally scrub that timestamp range out of the thematic-coding pass later ([Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md)).

A specific trap to avoid: the "soft promise" at the start — "oh, don't worry, none of this is attributed, we're just having a conversation" — when the engagement scope and the client sponsor actually expect to see a finding with content clearly traceable to this interviewee's role. Say what is actually true. If a quote from a finance director will appear as a quote from "a finance director in the leadership team", say so, because the finance director will know when they read the deck.

### Data-handling — does the audio leave the client?

The AI-augmented part of the interview lifecycle is where data crosses boundaries that paper notes never did. The audio file, the transcript, the per-interview summary, the thematic-coding working files, and the cross-interview matrix are all AI-consumable artifacts. For each, answer the four questions:

1. **Where does the data live?** On the client's own cloud tenant? On the consultancy's cloud tenant under a DPA with the client? On a vendor's cloud with the consultancy as data controller and the vendor as processor? On the vendor's cloud with the vendor as controller? These are not the same; the client's legal team cares which.
2. **Who has access?** The engagement team is obvious. The client sponsors — do they? The vendor's support staff — can they? A vendor's AI training pipeline — is it opted out, by contract, auditable? "No-train" is a contract clause, not a marketing claim; verify it in the vendor's terms and the signed order form, not in a blog post.
3. **How long is it retained?** The engagement has a natural retention horizon (end of engagement + agreed retention window). Vendor services have their own retention defaults (days, weeks, indefinite). Reconcile; where they differ, the engagement's horizon wins.
4. **How is it deleted?** When the engagement ends or when an interviewee revokes consent, the deletion is a specific operation — not "we'll just not look at it again". Deletion includes vendor-side purge, consultancy-side purge, and the specific derived artifacts (the summary, the matrix row).

The client's **DPA** (data-processing agreement) with the consultancy, and the consultancy's DPAs with each vendor in the stack, are the contracts that answer these questions. The [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/) depth read is the operating discipline for vendor selection in the first place; this chapter's job is to make sure the interview content *uses* the approved stack rather than going around it.

The specific concrete failures the discipline exists to prevent:

- A consultant uses a free-tier transcription service that trains on uploaded audio by default; the audio contains client-confidential names and commercial-sensitive numbers; the service's model is now trained on them.
- A consultant uses a "built-in AI assistant" in a video-conferencing product without checking whether it is in the client's approved-vendor list; the derived summary lives in the vendor's cloud under default retention; a later vendor-side incident exposes the summary.
- A consultant feeds a long transcript into a general-purpose model under a personal API key (no enterprise terms); the data is now mixed into an environment with no client-specific protection.

None of these require malice. All happen when the AI convenience is reached for without a check against the data-handling posture.

### Specific consent-aware behaviours during the live call

A short operational checklist for the interview itself:

- The consent ask is recorded. The yes is audible on the eventual recording. This is both a legal convenience (a durable record of consent) and a prompt for the consultant to say the words, not skip them.
- The recording is explicitly started *after* the consent ask and visibly indicated on the call (e.g., the platform's "recording in progress" chip is visible to all participants). Do not attempt to "pre-record" and then edit; the recording starts after consent.
- If the interviewee pauses mid-answer to request off-the-record, stop the recording and make a note of the timestamp. Restart only after they confirm you may do so. If the platform does not support stopping mid-call, state clearly on the recording that the next section is off-the-record and will be scrubbed from the transcript.
- If a third party joins or is overheard (a colleague walks in; a child is in the room; a spouse interjects), re-confirm consent. New voice on the recording means new consent.
- When quoting from the interview in a deliverable, the default is to re-check with the interviewee for any direct quote that could be identifying. "Quote verification" is a short email exchange; many consulting teams skip it and pay for it later when the interviewee reads the deck and feels mis-quoted.

### Where legal recording is not permissible — the recording-forbidden path

Some interviews cannot be recorded — regulatory-side conversations, interviews with people under a confidentiality obligation they cannot wave off, interviews in jurisdictions or contexts where recording is unlawful or culturally inappropriate, interviews where the interviewee simply declines. The AI moves from [Chapter 1](01-the-ai-augmented-interview-lifecycle-question-ladders-and-live-support.md) still work; they are just shaped around the absence of a transcript:

- **Prep.** Unchanged. The Shape D question-ladder widen is independent of whether the interview will be recorded.
- **Live.** A human scribe takes notes by hand, including verbatim quote fragments where they can be captured. The consultant does not attempt to transcribe silently; attention to the interviewee is still the budget.
- **Post.** The notes are the source. The AI summarisation prompt (Shape B / interview-corpus, [Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md)) runs against the notes rather than a transcript. The *provenance* is weaker — quote fragments are what the scribe heard, not verbatim from an audio — and this is called out in the per-interview summary explicitly: *"source: hand-written contemporaneous notes; quotes are reconstructions and have not been verified against a recording".* The hand-written notes are the "primary source" for the verification loop in [Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md).

The discipline is to be honest about the provenance downgrade rather than pretend the AI summary is anchored on a transcript when it is not.

### The ethics of AI-only interviewing — a note on scope

A question that is beginning to arise in field practice: can the AI *conduct* the interview — e.g., an AI voice agent runs a survey-style interview, transcribes, and summarises? The honest answer for the Level-30 consultant is that this is outside the current chapter's scope, for two reasons. First, the trust relationship that makes a consulting interview productive (the interviewee opens up because a human is listening with judgement) is precisely what an AI voice agent does not have; the move substitutes a different artifact — a more structured, less rich one — and should be scoped to a different kind of question (a wide-sample survey of a relatively narrow set of themes). Second, the consent, data-handling, and voice-biometrics questions around AI-agent interviews are an active regulatory and ethical area; the module's current posture is to defer to client policy and legal review on a case-by-case basis. Where the engagement team wants to use AI-agent interviews as a complement to human interviews (e.g., for a large-N post-pilot pulse), treat the design and consent as a specific sub-engagement with its own charter and its own legal sign-off. The AI-augmented *human* interview is what this module teaches; the AI-conducted interview is a separate practice.

## Example: the consent ask on a cross-jurisdictional interview

Return to the retailer example. The CFO interview is scheduled. The CFO is based in Chicago (Illinois); the lead consultant is in Toronto; the analyst is in London. The transcription service is an enterprise instance of a vendor on the client's approved-vendor list, hosted in a region that satisfies the client's data-residency posture; the summarisation model is an enterprise Claude under a no-train posture, also approved. The engagement DPA is executed.

**The script.** Co-drafted with the client's legal team at the charter stage. The call-open version is roughly:

> *"Thanks for making time. Quick orienting bits before we start, if that's OK. We're part of the team working with {client sponsor} on {charter one-liner}. Today we're focused on data readiness and governance for AI-assisted forecasting; the plan is a 45-minute conversation. If you're comfortable, I'd like to record the audio and have a transcript produced — we'll use {approved transcription vendor}, which is on {client}'s approved list; the recording and transcript stay in {client}'s environment, and only the engagement team — me, {colleague}, {colleague} — has access. We'll use {approved summarisation tool} under a no-train contract to help us summarise and theme the content across interviews; nothing from this call will go to any tool outside that list. In the deliverable, your views will appear as 'a finance leader in the leadership team' and may be quoted; if a specific quote could identify you, we'll come back to check with you before it's used that way. You can stop the recording at any point, flag anything as off-the-record, or ask us to correct the record afterwards. Does that all work for you? ... Great, I'll start the recording now."*

**What this script does.** Names the engagement and the purpose. Names the tools. Names the vendors. Names the retention / access posture by reference to the client's own policies. Names the record-attribution posture (non-attributed, by role, with re-check for identifying quotes). Names revocation. Produces an audible yes on the eventual recording.

**What this script does not do.** Promise confidentiality the engagement cannot deliver. Promise that AI will not touch the content. Hide which tools are in the stack. Attempt to legalese the interviewee into a worse posture than the one the client has already agreed to.

**During the call.** The CFO mentions, at minute 22, that a specific procurement conversation last quarter went badly and asks that *"that part not be in anything written down"*. The consultant acknowledges, flags the timestamp in their notes (and, with the analyst, in the scribe's parallel notes), and confirms that the section will be scrubbed from the transcript and will not inform the thematic coding. At the end of the call, the consultant re-confirms by name: *"Just to confirm — the procurement-conversation part around minute 22, we'll scrub from the record and it won't appear in any form in the work-product."*

**After the call.** The analyst scrubs the timestamp range from the transcript and the audio (where the tooling permits); the summary explicitly notes that the section is scrubbed and why; the thematic-coding pass in [Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md) is run against the scrubbed transcript, not the raw one. When a direct quote from this interview is proposed for use in the voice-of-stakeholder exhibit in [Chapter 5](05-voice-of-customer-exhibits-and-when-to-delegate-to-the-analyst.md), the consultant emails the CFO to confirm the quote and the attribution-by-role, *before* partner pre-read.

## Summary

- The ethics of AI-assisted interviews are the same obligations as classical interview ethics, operated in a world where the audio, transcript, and derived summaries are AI-consumable artifacts that cross organisational boundaries in ways paper notes never did.
- Three questions answered before the invite: *does this interviewee need to consent to a recording, under which jurisdiction's rules; does the client's AI-governance posture allow the audio and transcript to leave the client; what record-status posture (attributed / non-attributed-with-role / non-attributed-non-quoted / background / off-the-record) is the interviewee being promised?*
- The consent script is an artifact co-drafted with the client's legal team at the charter stage. It names engagement purpose, the recording request, the tools, the retention and access posture, the deliverable-attribution posture, and revocation. The spoken version is shorter but covers every clause. The yes is audible on the recording.
- "Off-the-record" is a useful vocabulary when you actually operate the discipline — scrub timestamps, exclude from coding, do not paraphrase. Do not promise a posture you cannot operationally hold.
- Data-handling has four questions per artifact: *where does it live, who has access, how long is it retained, how is it deleted?* The DPA chain (client ↔ consultancy ↔ each vendor) is what answers them; [`mod-108`](../mod-108-client-side-ai-policy-and-vendor-selection/) is the depth read.
- Where recording is not permissible, the AI moves still work on hand-written notes, with the provenance downgrade stated honestly in the per-interview summary.
- AI-conducted interviews (AI voice agents) are a separate practice with its own consent, data, and legal questions and are out of scope for this module.
- [Chapter 3](03-ai-assisted-thematic-coding-under-supervision.md) picks up the thematic-coding discipline over the transcripts and notes this chapter has made it legal and safe to collect.
