# Exercise 04 — AI Interview Ethics and Consent Script

**Estimated effort:** 2 hours.

## Objective

Operate the [Chapter 2](../02-consent-data-handling-and-the-ethics-of-ai-assisted-interviews.md) consent and data-handling discipline end-to-end for a specific engagement: answer the three pre-invite questions (jurisdictional recording rules, client AI-governance posture, record-status posture); draft the **written consent preamble** that goes with the interview invite and the **spoken consent script** the interviewer will say at the top of the call; name the **data-handling table** that catalogues where each AI-consumable artifact lives, who has access, how long it is retained, and how it is deleted. The target output is a bundle that could be reviewed by the engagement partner and the client's legal team as a defensible consent-and-data posture for the engagement's interview programme.

The point of the exercise is not to produce a universal template. It is to force the specific *per-engagement* decisions — which jurisdictions, which tools, which record-status posture — and to practise saying the consent words out loud, because the spoken version is where this discipline either holds or fails.

## Prerequisites

- [Chapter 2](../02-consent-data-handling-and-the-ethics-of-ai-assisted-interviews.md) of this module.
- A concrete engagement context (same selection rule as [Exercise 01](exercise-01-ai-assisted-question-ladder-for-one-stakeholder-type.md)): own engagement / `projects/` outline / scratch-built using a [`mod-101/01`](../../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md) archetype. The context must include: a sector; a client geography / footprint; at least one specific interviewee role (same as Exercise 01 if you are threading the exercises).
- A known AI tool stack the engagement will use — specifically, the transcription service and the summarisation / coding model. If your engagement does not yet have a stack selected, pick a plausible pair (e.g. enterprise-tier Otter or Rev for transcription; NotebookLM or an enterprise Claude Projects for summarisation) and document the selection assumption.
- A workpaper folder with `scope-and-jurisdictions.md`, `consent-preamble.md`, `consent-script-spoken.md`, `data-handling-table.md`, and `edge-cases.md`.
- Important — this exercise does not generate legal advice. In a real engagement, the client's legal / compliance team is the authority on the exact language and the applicable regimes. Use this exercise to produce a defensible first draft that would be reviewed by legal; keep that caveat explicit in your deliverables.

## Steps

1. **Answer the three pre-invite questions** in `scope-and-jurisdictions.md`:
   - *Recording-consent rules.* Where the interviewer, the scribe, and the interviewee are each located; whether any party is in an all-party / two-party consent jurisdiction (several U.S. states, some non-U.S. jurisdictions); the explicit *conservative default* the engagement will adopt (the Chapter 2 recommendation is to operate as if the strictest applicable regime applies). Name the regimes your engagement touches (e.g. GDPR / UK GDPR / CCPA / CPRA / state wiretap laws) and flag that the final regime determination is with the client's legal team.
   - *Client AI-governance posture.* The approved-vendor list (name the tools); the client's DPA / no-train posture (yes / no / partial); data-residency constraints; retention defaults.
   - *Record-status posture.* The engagement's default (the Chapter 2 recommended default is non-attributed-with-role); the exceptions (sponsor interviews, named-with-consent exhibits); the operational rule for off-the-record requests mid-call.
2. **Draft the written consent preamble.** `consent-preamble.md` is the paragraph (or two) that goes into the interview invite. It names the engagement team, the purpose of the conversation, the recording and transcription request, where the data lives, which AI tools will touch it (by name), the retention horizon, the deliverable-attribution posture, and the revocation / correction path. Keep it plain-language; it is read, not spoken.
3. **Draft the spoken consent script.** `consent-script-spoken.md` is the version the interviewer says at the top of the live call. It covers the same clauses as the preamble but is shorter and in the interviewer's voice. The yes-answer at the end is what the recording captures. Write it to be spoken at ~140 words per minute; aim for a 60–90 second total.
4. **Read the spoken script aloud and time it.** If it runs long, cut. If it runs short, check you have not lost a clause. If a sentence is hard to say naturally, rewrite until it is easy. (This is not optional; a script that lives only on paper is a script the interviewer will improvise around, and the improvisation is where the posture breaks.)
5. **Build the data-handling table.** `data-handling-table.md` catalogues every AI-consumable artifact the engagement will create — audio file, transcript, per-interview summary, Shape B-interview coded output, matrix, stakeholder-sentiment map, exhibit drafts — and for each names: *where it lives, who has access, how long it is retained, how it is deleted*. Fill the table against the specific tool stack your engagement is using.
6. **Walk the edge-case register.** In `edge-cases.md`, write short operational responses to each of these mid-interview or post-interview situations:
   - *An interviewee pauses mid-answer and asks to go off-the-record.* What the interviewer says and does; what happens to the timestamp range in the transcript and the coding pass; whether the fact-shape informs later interviews.
   - *A third party (colleague, family member) joins or is overheard.* How consent is re-confirmed; whether the recording continues.
   - *An interviewee revokes consent two weeks after the interview.* What is deleted, what is retained (if anything), what happens to derived findings that depended on their input.
   - *An interviewee replies to the quote-check email with "please don't use any of my quotes."* How the exhibit changes; whether the finding stays with paraphrase-only; whether the matrix row's cell is replaced with a paraphrase marker.
   - *The transcription vendor has a security incident while the engagement's transcripts are in their environment.* The notification path to the client; the retention-and-deletion check; the engagement-team posture.
   - *An AI vendor silently changes its default no-train posture between engagement start and end.* How the engagement detects it; what the engagement does with content already processed; whether vendor swap is required.
7. **Produce a sign-off checklist.** On the last page of `consent-preamble.md` (or a sibling file), write the one-sheet checklist the consultant runs before scheduling the *first* interview on the engagement. The checklist covers: legal review of the consent preamble (yes/date); engagement-partner sign-off on the data-handling table (yes/date); approved-vendor-list confirmation (yes/date); DPA chain confirmed (yes/date); script spoken-practice complete (yes/date).

## Starter guidance

- The hardest step is (4), reading the script aloud. The written version almost always reads smoother than the spoken version; a clause you would not stumble over on paper becomes a mouthful when you read it to someone. The fix is to rewrite the mouthful, not to skip the clause.
- Do not try to make the spoken script sound legalistic. The interviewee is a human about to have a conversation; the script that respects that is one that could be mistaken for a genuinely considerate opening rather than a terms-of-service recitation. The posture is unchanged; the register is conversational.
- If your engagement crosses multiple jurisdictions, resist the urge to pick the loosest regime and defend it. The conservative default is *all-party consent and the strictest applicable data posture*. The cost of over-consent is small (a 60-second script); the cost of under-consent is an engagement-ending incident.
- The data-handling table is the artifact where "we're using an enterprise tier" turns into specifics. If you cannot name the retention default of the transcription vendor you selected, you cannot answer the client's legal team when they ask. Look it up.
- The edge-case register is where the real discipline shows. The question is not whether an off-the-record request will happen — it will. The question is whether the engagement has decided what to do about it before it happens.
- Keep the deliverables *reviewable* by a real client legal team. Short sentences. Plain language. Named tools. Named retention windows. Named deletion procedures. A client's counsel reading this bundle should be able to say "yes" or "no, change X" in 30 minutes.

## Acceptance criteria

The deliverables are complete when:

- `scope-and-jurisdictions.md` names the geographies involved, the applicable recording-consent and data-protection regimes, the engagement's conservative default, the approved-tool stack, and the record-status posture — with an explicit "legal team to confirm" caveat where appropriate.
- `consent-preamble.md` is a plain-language paragraph (or two) covering engagement team / purpose / recording request / data residency / AI tools / retention / deliverable attribution / revocation. Readable in under one minute.
- `consent-script-spoken.md` is the spoken version, shorter, in the interviewer's voice, 60–90 seconds when read aloud, ending with a yes/no ask.
- A log note in `consent-script-spoken.md` records that the script has been read aloud and timed, with the timing.
- `data-handling-table.md` is a table (or structured list) covering every AI-consumable artifact of the engagement with where / who / how long / how deleted populated, against the named tool stack.
- `edge-cases.md` has a short operational response for each of the six edge cases named in Step 6.
- A sign-off checklist exists with the five items named in Step 7, with blank date fields the engagement will fill at kickoff.
- Nothing in any deliverable promises confidentiality the engagement cannot operationally hold.

## Stretch goals

- **Reconcile against the client's DPA.** If you have access to a real engagement's data-processing agreement, walk `data-handling-table.md` against it row by row and flag any mismatches. Where the table says 90-day retention and the DPA says 30-day, the DPA wins; note the tightening and update the table. (This is the ground-level application of the [`mod-108`](../../mod-108-client-side-ai-policy-and-vendor-selection/) DPA posture.)
- **Draft the vendor-incident playbook.** Expand the vendor-incident edge case (Step 6) into a one-page playbook: who is notified, in what order; what the engagement does with transcripts in the affected environment; the communication to any interviewees whose data may have been exposed.
- **Draft the AI-conducted-interview exclusion note.** Chapter 2 explicitly puts AI-voice-agent interviews out of scope for this module. On a short sibling page in `scope-and-jurisdictions.md`, write the paragraph the engagement would use if a client proposed adding AI-conducted interviews to the programme: what questions get asked of the client's legal team, what the engagement will and will not do without that review.
- **Carry the preamble into the Exercise 01 guide and the Exercise 02 transcript.** The one-page discussion guide from Exercise 01 should name the consent script by reference; the transcript header in Exercise 02 should name the preamble version in force at the time of the call. If you are threading exercises together, cross-reference the file-paths explicitly.
