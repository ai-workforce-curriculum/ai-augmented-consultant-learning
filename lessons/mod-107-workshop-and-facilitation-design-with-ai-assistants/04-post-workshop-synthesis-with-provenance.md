# Chapter 4 — Post-Workshop Synthesis with Provenance

> *Synthesis is not writing a summary. It is reconstructing what the room decided, in the room's own voice, with traceability back to the specific exchanges that produced the decision. Done honestly, it is the artifact the engagement is most trusted on.*

## Motivation

The synthesis is the only durable artifact the workshop produces. Participants carry away memory, and memory is unreliable at scale and across months. The written synthesis is what the engagement, the client sponsor, the participants who could not attend, and the implementation team twelve weeks later all reach for. It is the workshop's handshake with time.

Three failure modes recur in traditionally-drafted workshop syntheses, and all three are amplified by careless use of AI:

- **Consultant-imposed structure.** A consultant with a thesis writes the synthesis to support the thesis; participants read it later and recognise the thesis but not themselves. Trust erodes. The AI accelerates this failure mode because the model is a trained thesis-generator; asked to synthesise, it produces a well-structured essay that often is not what the room said.
- **Voice homogenisation.** Three participants in the room had three distinct ways of framing the problem. The synthesis flattens them to one framing. The participant whose framing was flattened reads the synthesis and knows they were flattened. The AI amplifies this because "clean, clear, well-structured prose" is one of its primary defaults; participant-voice preservation is not.
- **Decision drift.** The group reached decision X with specific caveats and one dissenting view noted. The synthesis records decision X without caveats and without the dissent. In week six the dissent becomes relevant and the engagement cannot defend the record. The AI amplifies this because asked to "summarise the outcome" it will write the cleanest version, not the most honest one.

The fix for all three is a specific discipline: **participant-voiced themes with traceable provenance back to specific transcript exchanges, decisions logged with their rationale and their dissents, and action items with named owners and dates.** The AI is a substantial labour-saver inside this discipline — it drafts theme candidates, surfaces evidence, assembles action-item lists — but the discipline is what makes the synthesis honest, not the AI.

This chapter is the operational specification of that discipline. It specialises the mod-106 drafting loop for the workshop-synthesis case and the mod-106 Chapter 5 provenance log for the transcript-traceable context.

## Core concepts

### What the synthesis is, as an artifact

A workshop synthesis has four sections, typically in this order, usually three to eight pages total:

1. **Decisions reached.** Short section at the front. One line per decision, with the rationale in one or two sentences and the dissent (if any) named.
2. **Themes from the discussion.** The substantive middle. Three to six named themes, each with two to four supporting participant exchanges cited by timestamp.
3. **Action items.** Table at the back. One row per action, with owner, date, and the decision it supports.
4. **Open questions.** Short section. Named questions the room did not resolve, with who flagged them and why they matter.

An appendix carries the provenance log — the row-by-row record of which transcript exchanges fed which claim in the synthesis. The appendix is for the engagement's own record; most participants will not read it, but the discipline of writing it changes what the body says.

A synthesis that lacks any of these four sections is incomplete. In particular, a synthesis that lacks the dissent in the decisions section and the open questions at the back is a synthesis that has smoothed the workshop into something the room did not actually produce.

### The discipline: participant-voiced themes with traceability

Themes are where the AI amplification of the failure modes is greatest, and the discipline is tightest.

**What a participant-voiced theme looks like:**

A theme that passes the discipline has three properties:

- **It uses the participants' vocabulary**, not the consultant's or the model's. If the room repeatedly called the thing "policy coherence" rather than "governance alignment", the theme name is "policy coherence". If the group's shorthand was "the vendor problem", the theme carries that shorthand with a one-line translation, not a consultancy-cleaner rebranding.
- **It cites specific exchanges.** The theme is written with reference to the moments in the transcript that produced it. The provenance row for the theme names the timestamps and speakers. A theme that cannot name three or more specific moments that produced it is not a theme — it is a consultant assertion.
- **It preserves disagreement where disagreement exists.** A theme that has a 70/30 split in the room writes both the 70% view and the 30% view, with the proportions implicit in which view was more frequent and whose voices carried it. Flattening the 30% to not-exist is the voice-homogenisation failure.

**The synthesis loop under AI:**

The loop mirrors the mod-106 drafting loop. Four moves plus a review:

- **Frame** — the consultant writes the half-page synthesis brief (below) before touching the model. The brief fixes which workshop, which decisions, what the room's distinctive vocabulary is, and which specific participants' voices need preserving (usually the quieter ones and the dissenters).
- **Draft** — the model works against the transcript (or the transcript + the facilitator's running notes) under three distinct prompts:
  - *D1 — candidate theme list.* Ask for 8–12 candidate themes drawn directly from the transcript, each with 3–5 supporting timestamps and speaker IDs. Explicitly ask the model NOT to collapse near-duplicates; the consultant will do that in the judge step.
  - *D2 — decision log.* Ask for every point in the transcript where a decision was explicitly reached (watch for phrases like "so we agree", "let's lock this in", "the decision is") or where a decision was explicitly deferred. For each, ask for the one-sentence rationale as stated in the room and the one-sentence dissent as stated in the room.
  - *D3 — action-item extraction.* Ask for every point where a named action and a named owner were spoken aloud. The model is good at this when the workshop was explicit; it is weak when the action was implicit, which is why the human review remains essential.
- **Judge** — the consultant reads the raw outputs against the five synthesis tests (below) and kills, keeps, or revises each item.
- **Rewrite** — the consultant rewrites in participant voice, preserves disagreement, pins each theme to its provenance rows, and tightens.
- **Review** — a second human reads. For high-stakes syntheses (board-facing, regulator-adjacent), the second human is the EM or the partner. For routine workshops it can be the scribe who was in the room.

**The synthesis brief, specified:**

Before the model is touched, the consultant hand-writes:

```
Workshop: <name, date>
Audience of synthesis: <who will read it — participants + implementation team + ...>
Decisions the workshop reached (as consultant remembers them): <one line per decision>
Distinctive vocabulary the room used: <the three to seven phrases the room owned>
Dissenting voices worth preserving: <named participants and which decisions they
  dissented on>
Format: <3-8 pages; decisions section, themes section, action items table, open
  questions; provenance appendix>
```

This brief is to the synthesis what the mod-106 brief is to the deliverable. If the model drafts the brief, the synthesis is the model's; the participants will know.

### The five synthesis tests

In the judge step, each candidate item is run against these five tests:

**1. The vocabulary test.** Does the item use the room's vocabulary, or the model's? If the model's candidate theme is "AI operating-model maturation" but the room repeatedly said "picking our shape", rewrite to the room's phrasing. (Add the model's phrasing as an alternative label if the implementation team needs the formal term; preserve the room's as the primary.)

**2. The traceability test.** Does the item cite at least three specific transcript exchanges with timestamps and speakers? If not, either find them or kill the item. A theme without provenance is a consultant assertion that will not survive challenge.

**3. The disagreement-preservation test.** Does the item flatten a disagreement that was live in the room? If a theme reads as consensus and the transcript shows a split, the theme is dishonest; rewrite to carry the split explicitly. A decision log row without the dissent captured is a dishonest row.

**4. The quiet-voice test.** Is the voice of the participants who spoke least present somewhere? In most workshops, 60-70% of the airtime goes to 30-40% of the participants. Synthesis drafted against a transcript alone will replicate that bias. The facilitator's running notes — who looked uncomfortable with which decision, who raised a point once and did not press it — are the correction. A synthesis that quotes only the four most-vocal participants is a synthesis that will lose the two quiet participants' commitment in week six.

**5. The action-rationale test.** Does each action item trace back to the specific decision it supports? If an action is on the list but not tied to a decision, either (a) the decision is missing from the decision log (find it, add it) or (b) the action item is a consultant addition that should be flagged as such ("recommended by engagement team — not owned by workshop") rather than attributed to the room.

Any item that fails any test is either killed or rewritten. "Good enough" is the voice-homogenisation failure in disguise.

### The provenance log: shape and fields

The synthesis provenance log is the mod-106 Chapter 5 provenance log specialised for the transcript-sourced context. One row per verifiable unit (theme, decision, action item, open question), with these fields:

| Field | What it records |
|---|---|
| `id` | Stable identifier — `T03` for theme 3, `D02` for decision 2, `A07` for action 7, `Q01` for open question 1. |
| `label` | Human-readable name — "Theme 3 — the policy-coherence shorthand", "Decision 2 — federated-short with standing policy guardrails". |
| `transcript_refs` | The three-to-five transcript exchanges that produced this item, each with `[HH:MM:SS, speaker]`. For a decision, the specific moment where the decision was named is required. |
| `drafted_by` | `consultant-initials + model:claude-opus-4-7 2026-01-18` (name the model and date). |
| `voice_check` | A one-sentence note on whose voice the item preserves and whose it may be flattening. Blank or "no concern" is acceptable for items that are clearly consensus and well-documented. |
| `verified_by` | The named reviewer. Must be a human. The scribe and the facilitator are both acceptable for routine workshops; the EM for high-stakes. |
| `verified_on` | Date. |
| `notes` | Caveats: "theme fragmented across morning and afternoon sessions"; "dissent noted at 11:47 but did not re-appear"; "action owner not explicitly named in room — assigned by engagement team as implementation default". |

The log takes about 30–60 minutes to populate for a one-day workshop and is the single most durable artifact the engagement produces for that workshop. It is the first thing to reach for when a participant pushes back in week six; it is the input to the mod-109 engagement-retro; it is the proof that the discipline was run.

### Transcripts: quality, consent, and anonymisation

The synthesis loop runs against a transcript. The transcript has three properties that matter:

**Quality.** AI-assisted transcription (Zoom's native transcript, Otter, Fireflies, Rev's AI tier, Microsoft Teams transcript, Google Meet transcript) is generally accurate enough for speaker attribution and timestamp. Technical vocabulary and proper nouns are where errors concentrate — "Claude Enterprise" rendered as "Cloud Enterprise", vendor names misspelled, participants' names drifting after the first mention. The scribe should do a 20-minute cleanup pass on the raw transcript before the synthesis loop, correcting the technical terms and the names. Without this pass, the model's synthesis will inherit the transcription errors.

**Consent.** The transcript exists because the room consented to transcription. Chapter 5 is the depth read on consent. For this chapter the operational rule is: *if the room did not consent, there is no transcript, and the synthesis runs from the facilitator's notes alone.* A synthesis from notes-alone is a smaller artifact — the traceability is at the "facilitator remembers this exchange" level rather than at the "transcript at 10:51:23 shows this exchange" level — but it can still carry the discipline.

**Anonymisation.** Internal syntheses (for the engagement team) use full names. Client-facing syntheses typically use full names as well — participants expect to be quoted. In the rare case where a specific comment is sensitive (an executive flagging a confidential corporate action, a dissent that the participant does not want on the record), the synthesis anonymises or omits by explicit arrangement with the participant. The arrangement is in the provenance log's `notes` field.

### AI-specific synthesis failure modes

Four failure modes recur when a model is asked to draft a workshop synthesis:

- **Theme over-collapse.** The model merges adjacent themes that are actually distinct in the room's thinking (e.g., "policy coherence" and "vendor lock-in", which share language but are different decisions). The fix: ask for 8–12 candidate themes, not 3–5, and do the collapse yourself.
- **Consensus hallucination.** The model writes "the group converged on X" when the transcript shows a 60/40 split. The fix: the disagreement-preservation test. The model can be prompted explicitly — *"flag every point in the transcript where at least two participants disagreed and name both positions"* — which inverts its default.
- **Action-item invention.** The model generates plausible action items that were not in the room. The fix: the action-rationale test, plus the explicit D3 prompt that says *"list only actions that were spoken aloud with a named owner; do not propose actions the group implicitly should have taken"*.
- **Voice smoothing on dissenters.** The dissenter's voice is often terse and sometimes impolite in the transcript. The model, trained toward polite prose, will rewrite it. The fix: when a dissent is important, quote the dissenter verbatim (with their consent); do not paraphrase. The quote is the preservation.

Running the five synthesis tests catches the four failure modes. Skipping the tests, which is tempting under time pressure, produces the smoothed, dishonest, consultant-imposed synthesis the chapter opened with.

### The follow-up memo

The synthesis itself is not the follow-up communication. The synthesis is the record; the follow-up memo is the communication. A good follow-up memo is a short (one-page) SCQA opening that cites the synthesis — *"as summarised in the synthesis, the workshop reached decisions X, Y, Z; the implementation team is now carrying the following three action items with these owners and these dates; the open questions on A and B will be resolved by the next steering review"* — and attaches the synthesis as an artifact.

The memo runs the mod-106 Chapter 3 one-page SCQA loop and is reviewed under the mod-106 Chapter 5 provenance discipline.

### The retro

The synthesis provenance log is also an input to the engagement's internal retro ([`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) is the depth read). Over a multi-workshop engagement, the pattern of *which themes carried through from workshop 1 to workshop 3, which decisions got re-opened, which dissents turned out to matter* is diagnostic for whether the engagement is actually making progress or re-litigating the same questions in new formats. The provenance log is what makes that pattern visible.

## Example: the synthesis on the one-day AI-operating-model workshop

The workshop from Chapter 1's extended example. T+1, Friday afternoon. The transcript is approximately 42 000 words — a one-day workshop produces about 6 000 words of transcript per hour on average.

**Step 1 — Brief (consultant, 20 minutes, no AI).**

```
Workshop: AI Operating-Model Design, 2026-01-15
Audience of synthesis: the 8 participants + CEO (observer) + the implementation
  team (3 more people) + engagement partner.
Decisions reached:
  - Federated-short with standing policy guardrails (modified from initial
    federated-short landing)
  - Named sponsor: COO
Distinctive vocabulary: "picking our shape", "the vendor problem", "policy
  coherence", "60-day sprint", "the Legal/CIO loop"
Dissenting voices worth preserving:
  - Chief Legal — dissented on the final vendor-lock-in treatment even after the
    standing-policy-guardrails addition
  - Head of HR — flagged (twice) that the sponsor choice did not address the
    talent-side implications
Format: 6 pages; decisions (1), themes (3-4), action items table, open
  questions; provenance appendix
```

**Step 2 — Draft (AI, 40 minutes, three prompts).**

- D1 (candidate themes): the model returns 11 candidate themes drawn from the transcript, each with 3–5 timestamp refs. The consultant reads them. Nine are usable; two are near-duplicates (the model's "governance" and "policy coherence" are the same theme in the room's vocabulary — the consultant merges to "policy coherence").
- D2 (decision log): the model returns two decisions (the operating-model-shape and the sponsor) with transcript refs. The consultant adds a third decision the model missed — the implicit decision to run a 60-day sprint, which was ratified at 15:58 — because the facilitator's running notes flagged it and the model did not catch the implicit ratification.
- D3 (action items): the model returns 13 candidate actions. The consultant kills two (one was implicit, not owned; one was a consultant addition that the model inherited from a draft slide) and keeps 11, aligning each with a named decision.

**Step 3 — Judge (consultant, 45 minutes).**

The consultant runs the five synthesis tests:

- Vocabulary: the model's "operating-model maturation" is retitled "picking our shape — the choice of operating-model shape". Model's "centralised vs decentralised governance" becomes "policy coherence". Two more rewrites along similar lines.
- Traceability: every theme has its transcript refs. One theme (small, "the role of the analyst function") has only two refs — the consultant decides to downgrade it to an "open question" rather than a theme.
- Disagreement preservation: the model's draft synthesis has the final decision as "the group converged on federated-short with policy guardrails". The transcript shows a 7/8 vote, with Chief Legal maintaining the dissent. The synthesis is rewritten to name the 7/8 and Chief Legal's dissent with his specific concern (*"even with guardrails, the six parallel vendor negotiations will each face the same contestability that we are not resolving today"*) quoted.
- Quiet voice: the Head of HR spoke 4 times in the full day. Her second comment, at 14:22, was the "the sponsor choice does not address the talent-side implications" flag. The model's draft did not surface it. The facilitator's running notes did. The synthesis adds it to the open questions section, named, with the timestamp.
- Action rationale: the 11 action items all trace to one of the three decisions. One action had a missing owner in the transcript; the consultant assigns the default owner in the notes field (*"owner assigned by engagement team as implementation default; to be confirmed by sponsor in first operating meeting"*) rather than fabricating a clean owner.

**Step 4 — Rewrite (consultant, 50 minutes).**

The consultant rewrites the drafts in participant voice. Two of the theme bodies get substantial rewrites because the model's prose did not match the room's. Three verbatim quotes (one per theme) are pulled from the transcript. The dissent is quoted verbatim with Chief Legal's permission (checked by text).

**R — Review (EM, Monday morning).**

The EM reads the full synthesis Monday 9 am, before it ships to participants at 11 am. Two edits: clarify that the 60-day sprint decision was reached late (15:58) and may be worth flagging to participants who were less engaged by that hour; strengthen the Head of HR open question so it reads as a question the implementation team will address, not as an unresolved complaint.

**Ship.**

Synthesis ships Monday 11 am. Six pages. Three themes, two decisions-plus-one-implicit-decision, 11 action items, three open questions. Two-page provenance appendix. Follow-up memo (one page, SCQA) attached.

**Week 6.**

The implementation team hits a snag on vendor negotiation — exactly the one the Chief Legal flagged. The engagement's partner takes a call with the client sponsor; her first question is "where were we on this in January?". The engagement pulls the synthesis, points to decision 1's dissent note and open question 2. The conversation reframes in four minutes — the engagement did not promise the problem was solved; the dissent was on the record; the implementation team can now address it with the sponsor's authority. The synthesis did what synthesis is for.

## Summary

- A workshop synthesis has four sections: decisions reached, themes from the discussion, action items, open questions — plus a provenance appendix.
- Three recurring failure modes: consultant-imposed structure; voice homogenisation; decision drift. All three are amplified by careless use of AI.
- The fix is a specific discipline: participant-voiced themes with transcript traceability, decisions logged with their rationale and dissents, action items with owners and dates.
- The synthesis loop under AI mirrors the mod-106 drafting loop: frame (the synthesis brief, hand-written), draft (three AI prompts: candidate themes, decision log, action items), judge (five synthesis tests), rewrite (participant voice, preserve disagreement, pin provenance), review (named second human).
- The five synthesis tests: vocabulary, traceability, disagreement preservation, quiet voice, action rationale. Any failed test → kill or rewrite. "Good enough" is the smoothing failure in disguise.
- The provenance log attaches to the synthesis: one row per theme / decision / action / open question, with transcript refs, voice-check note, named reviewer. Mod-106 Chapter 5 specialised for the transcript-sourced context.
- Transcripts carry three concerns: quality (scribe cleanup pass), consent (Chapter 5 is the depth read), anonymisation (by explicit arrangement where needed).
- Four AI-specific failure modes: theme over-collapse, consensus hallucination, action-item invention, voice smoothing on dissenters. Running the five tests catches them; skipping the tests under time pressure produces the dishonest synthesis.
- The follow-up memo is the communication; the synthesis is the record. The memo runs mod-106 Chapter 3's one-page SCQA.
- Over a multi-workshop engagement, the pattern of carried-forward themes, re-opened decisions, and dissents-that-mattered is the input to the mod-109 retro.
- The synthesis is the engagement's handshake with time. Done honestly, it is the artifact the engagement is most trusted on in week 6 when the implementation runs into trouble.
