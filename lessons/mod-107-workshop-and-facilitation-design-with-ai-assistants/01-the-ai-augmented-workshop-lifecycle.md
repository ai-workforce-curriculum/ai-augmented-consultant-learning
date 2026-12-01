# Chapter 1 — The AI-Augmented Workshop Lifecycle

> *A workshop is a decision reached in a room. The AI helps you prepare the room, pressure-test the questions, surface analogues under your elbow, and reconstruct what was said. The AI does not reach the decision. The room does, and you carry the room.*

## Motivation

Client workshops are the engagement's hardest artifact. Unlike a deck that can be re-drafted overnight, a workshop happens live, in a room with people who have calendars, politics, incentives, and prior history with each other. What leaves the room — the decision, the shared understanding, the commitment — is the point. Everything upstream (pre-read, agenda, exercise design) is in service of that moment; everything downstream (synthesis, action items, follow-up memo) is in service of making it durable.

The current-generation AI stack changes the economics of the upstream and downstream work substantially. A good 15-page pre-read used to take two consultants a day and a half; with the mod-106 drafting loop and the pre-read-specific specialisation in this chapter, it takes one consultant three to four hours. A post-workshop synthesis that used to require listening back to recordings or reconstructing from flipchart photos can now, under the right discipline, run against an AI transcript and produce traceable themes in under two hours. The breakout prompts that participants will actually engage with — the ones that are concrete, decision-shaped, and unlikely to collapse into generic strategy chat — can be commissioned as candidates and chosen by the facilitator rather than invented from scratch at 9 pm the night before.

What the current stack does *not* change — and this chapter is explicit about this because Chapter 2 is the depth read — is the live room. The model cannot read the room. The model cannot tell you that the CIO just stopped engaging because a specific comment landed wrong. The model cannot sense that the quiet VP of Operations is the person whose assent the decision actually needs. Those remain facilitation craft, carried by the human who is in the room and paying attention.

This chapter is the lifecycle view. It names the four phases of an AI-augmented workshop (**pre-read**, **design**, **live**, **synthesis**), specifies what the AI is good for in each, specifies what remains the facilitator's work, and reads the whole pipeline as the specialisation of the engagement lifecycle from [`mod-101/03`](../mod-101-role-ladder-and-engagement-contract/03-the-engagement-lifecycle-under-ai-leverage.md) for the workshop slice.

## Core concepts

### The four phases, in order

**Phase 1 — Pre-read (one to two weeks before the workshop).**

The pre-read orients participants to a shared starting state and to the decision the workshop is meant to reach. A workshop whose participants arrive having read the pre-read is a different workshop — more productive by a factor the mod-106 deliverable-craft chapter argues for at length — than one whose participants arrive cold.

A workshop pre-read specialises the mod-106 drafting loop. The brief fixes:

- **The decision the workshop must reach.** Not "align on AI strategy" (a seminar). "Approve one of three Q1 pilot scopes" (a workshop).
- **The participants, named.** Who is in the room, what they walk in with, what they need to leave with. If there is a participant whose assent is load-bearing (the quiet VP from the motivation section), their needs shape the pre-read as much as anyone's.
- **The three to five starting claims the pre-read establishes.** Not everything the engagement has learned. The specific claims the workshop's conversation needs as its starting point.
- **The one or two provocations the pre-read invites participants to arrive ready to argue.** A workshop that asks for nothing from its participants gets nothing. A pre-read whose final page is "here are the three things we think you will disagree with us about; come ready" produces a workshop whose first ten minutes are substantive instead of warm-up.

The AI draft under this brief is the standard mod-106 loop: three candidate framings, chosen framing's body text, one-sentence exhibit captions, judge, rewrite, named reviewer. What is specific to the pre-read is the explicit invitation to disagreement — the provocation pages — and the length discipline: a pre-read that will not be read is worse than none. Three to six pages is the target band. Fifteen pages is a report.

**Phase 2 — Design (one week to a few days before the workshop).**

Workshop design is the choice of agenda, exercise sequence, and breakout prompts. This is where the facilitation canon (Doyle and Straus, Kaner, Brown and Macanufo) is the baseline. What the AI adds is **candidate breakout prompts** — the specific framings for the specific exercises that make a specific group of participants engage.

The move: take each named exercise in your agenda (a 2x2, a pre-mortem, a dot-vote, a role-play, an affinity grouping, a "what would it take to…" ladder), write a one-paragraph *exercise brief* that fixes the participants, the pre-read context, and the decision slice this exercise supports, and ask the model for three distinct candidate prompts. Three, not one — the same discipline as outlines in mod-106. A model-generated candidate prompt will often land at the altitude of "discuss AI opportunities in your function" — a prompt that produces 30 minutes of nothing. A good candidate prompt is concrete, decision-shaped, and grips: *"name one AI use case in your function that, if we shipped it in Q1 and it broke on day three, would still be worth the engineering spend; and name one that would not be."* The candidate-generation loop surfaces that kind of prompt faster than cold-drafting does.

The design phase is also where the **facilitator-run-sheet** is built: the minute-by-minute agenda the facilitator will carry into the room. The AI can draft a timeboxed run-sheet from the agenda; the facilitator always edits it. Exercise transitions, buffer time, the moment the break happens, the handful of names the facilitator will specifically invite into the conversation — these are the facilitator's judgement, informed by which humans are in the room.

**Phase 3 — Live (the workshop itself).**

In the live phase the facilitator carries the room. The AI role in the live phase is *strictly* facilitator-side support (Chapter 3 is the depth read): a model prompted with the pre-read, the agenda, the engagement context, and the facilitator's own working notes, accessible on a second screen the room does not see, available for three narrow queries:

- *Counter-example on demand.* "The CFO just said 'nobody has made this work at our scale' — give me three public cases of enterprises at or above $5B revenue that have operationalised the pattern she just dismissed."
- *Pattern name on demand.* "The VP of Operations and the Head of CX are talking past each other. What is the standard name of the disagreement they are having?"
- *Analogue on demand.* "The group is stuck choosing between option A (long horizon, high ceiling) and option B (short horizon, lower ceiling). Pull me three analogues from other industries where a similar choice was made and name the three-year outcome."

The three queries have a shape: they treat the model as a very fast librarian, not as a facilitator. The facilitator decides whether to use what comes back; often the facilitator reads the response, says nothing, and keeps the room moving. The model is support; the facilitation is still craft.

What the AI does *not* do in the live phase: it does not surface decisions, it does not propose next steps, it does not read emotional temperature, it does not speak into the room, and it does not manage speaking order. Those are the facilitator's, and treating them as model-automatable is the failure mode Chapter 2 names explicitly.

The live phase also includes **AI-assisted transcription**, which is a disclosure-and-consent artifact as much as a note-taking one. Chapter 5 is the depth read on that; the operational rule in this chapter is: no transcription runs without explicit consent from the room, and the transcription tool's data-handling posture is known and documented *before* the workshop, not asked about after.

**Phase 4 — Synthesis (the 24–48 hours after the workshop).**

The synthesis is the artifact that makes the workshop durable: a document, usually three to eight pages, that captures what was said, what was decided, what remains open, and who owns the next move on each action item.

The AI role in synthesis is substantial and operates through the mod-106 drafting loop against the workshop transcript and the facilitator's running notes. What is specific to the workshop-synthesis case — and the Chapter 4 depth read — is **traceability**: every theme named in the synthesis cites the specific exchange in the transcript that produced it. The consultant does not get to assert "the group converged on X"; the synthesis shows who said what, when, and how the convergence happened. That discipline — participant-voiced, exchange-traceable — is what distinguishes a honest workshop synthesis from a consultant's imposition of post-hoc structure.

### What the AI is good for in each phase, and what it is not

| Phase | AI is good for | AI is bad at |
|---|---|---|
| Pre-read | Candidate framings; body-text drafting; exhibit captions; compressing a long analysis to three pages; generating provocation questions. | Picking the one provocation that will actually land; voice; the governing thought; verifying numbers (the analyst does that under [`mod-105/02`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/02-the-number-verification-discipline.md)). |
| Design | Candidate breakout prompts; candidate exercise sequences; timeboxed run-sheets; checklist of standard failure modes for each exercise type. | Choosing the exercise mix for a specific room; reading political dynamics; deciding who to invite to speak first. |
| Live | Counter-examples on demand; pattern names; analogues; fast lookup; fact-check of a specific claim; transcription under consent. | Reading the room; speaking into the room; owning decisions; managing speaking order; detecting disengagement; carrying tact. |
| Synthesis | Transcript-to-themes drafting; action-item extraction; drafting the follow-up memo; cross-referencing against the pre-read to show what shifted. | Picking the themes that actually matter; participant voice (surface voice pattern is easy, deep voice is not); knowing which dissenting view was the one the room should have listened to. |

The pattern across the table is the mod-106 one — **the human carries judgement; the model carries volume** — specialised for the fact that the "volume" here includes the live-transcript size that no human can realistically read in two hours, and the "judgement" includes what the facilitator saw in the room that is not in the transcript.

### The two invariants across the lifecycle

**Invariant 1 — The AI is not the facilitator.** In every phase, the AI's role is to support the facilitator. Even in the pre-read and synthesis phases where the AI does substantial drafting, the facilitator carries what the workshop is *for* and what the room needs. The failure mode is designing the workshop around what the AI can produce rather than what the client needs the room to reach.

**Invariant 2 — The room decides.** Workshops produce decisions that have standing because the people in the room made them. A workshop whose "decision" was drafted by AI and rubber-stamped by the room is not a decision; it is a presentation with a vote. Participants can tell the difference, and they lose trust in the engagement when the pattern repeats. Every AI artifact in the lifecycle — pre-read, candidate prompts, synthesis — is in service of a decision the room actually makes. If the AI is making the decision, the workshop is theatre.

### The role matrix for a two-day workshop

A concrete two-day workshop (e.g., "AI operating-model design for a $2B B2B company") carries four roles that the lifecycle distributes across:

| Role | Responsibility | AI assistance |
|---|---|---|
| Facilitator (consultant lead) | The room. Agenda. Transitions. Reading temperature. Deciding the live course-corrections. | Pre-read drafting; design candidates; live counter-examples/pattern names/analogues on the facilitator's own screen. The AI reports to the facilitator. |
| Scribe / note-taker (consultant or analyst) | The written record of what was said. The on-the-fly capture of decisions and action items. | AI-assisted transcription under consent; live affinity grouping of themes during longer breakout debriefs. The scribe owns the transcript's accuracy; the AI is a support. |
| Partner / client-sponsor co-pilot | The relationship. Side conversations at breaks. Reading pre-existing political history the engagement team does not fully carry. | Light. Partner's role is relational. If the partner uses the AI at all during the workshop it is pre-session for context brief, not live. |
| Analyst (often remote) | Pre-read exhibits; verification of any live-raised number; synthesis workpaper after the workshop. | Full mod-105 commissioning for exhibits; mod-104 for any quotes lifted into synthesis. The analyst carries numbers and quotes; the AI commissions and the analyst verifies. |

The role matrix is the engagement-team specialisation of the handoff contracts from [`mod-101/04`](../mod-101-role-ladder-and-engagement-contract/04-handoff-contracts-with-adjacent-ic-roles.md) for the workshop context.

### The timing view

A rough-shape calendar for a two-day workshop happening on a Thursday–Friday:

- **T-10 days:** workshop brief finalised; pre-read drafting begins in the mod-106 loop; agenda first-cut.
- **T-7 days:** pre-read draft 2 in EM review; agenda stable; design-phase candidate-prompt generation for each breakout.
- **T-5 days:** pre-read shipped to participants with the workshop invitation; facilitator-run-sheet first cut.
- **T-3 days:** facilitator rehearsal; facilitator-side assistant prompt library dry-run against sample scenarios; disclosure script and consent language confirmed with client sponsor.
- **T-1 day:** room set up; transcription tool tested and consent-form printed; facilitator reads the pre-read once more.
- **T-0 (Thu–Fri):** workshop. Facilitator-side assistant live. Scribe operates the transcript with disclosure stated to the room at open.
- **T+1 day:** synthesis draft 1 under the Chapter 4 loop; action-item list and decision log circulated as draft to engagement team.
- **T+3 days:** synthesis + decision log shipped to participants with the follow-up memo. Provenance log attached.

The timing is not sacred; a one-day workshop compresses the pre and post phases to about three and one days respectively. What is invariant is the *order* — pre-read lands before design is finalised; design is complete before the facilitator-side assistant library is built; the facilitator-side assistant is dry-run before the live phase; synthesis runs on a transcript that has consent on the record.

### The distinction between a workshop and a meeting

A specific lifecycle question that appears again and again in engagement planning: *is this thing a workshop, a working session, a steering review, or a town hall?* The AI assistance differs materially across the four.

| Format | Purpose | AI role |
|---|---|---|
| Workshop (this module's focus) | Decision reached through structured participation; outputs are shared understanding + decisions + action items. | Full lifecycle as this chapter specifies. |
| Working session | Problem-solving by the engagement team plus a few client counterparts; outputs are analysis progress, not decisions. | mod-106 drafting for interim artifacts; no live facilitator-side assistant required, though many of the same prompt patterns apply. |
| Steering review | Status + decision check-in with the steering committee; outputs are go/no-go and resource releases. | Full mod-106 deliverable craft for the deck; the live phase here is a deck read-through, not a workshop. |
| Town hall / all-hands | One-to-many information transfer plus Q&A; outputs are understanding, not decisions. | Pre-brief on Q&A anticipation and FAQ drafting; live phase is usually not AI-assisted beyond transcription. |

Mis-naming the format — calling a town hall a workshop so it sounds participatory, or calling a workshop a working session so it carries less weight — is the first failure mode of workshop design. The pre-read brief in Phase 1 should name the format explicitly, and the brief's **decision line** is the test: *if there is no concrete decision the room needs to leave with, this is not a workshop*.

## Example: the lifecycle applied to a one-day AI-operating-model workshop

A $4B diversified industrials client's executive team (CEO's chief of staff, CFO, COO, CIO, Chief Legal, Head of HR, two divisional presidents) has asked the engagement to run a one-day workshop on *"what we will stand up as the AI operating model for the enterprise over the next 18 months"*. Date: three weeks out. Format: in-person, 8 participants, 8 am to 5 pm, with a 90-minute lunch during which the CEO joins for one specific decision.

**T-21: brief.**

The engagement lead writes the one-page workshop brief:

> *Decision: the exec team approves (a) the operating-model shape for the next 18 months — centralised CoE vs federated vs hybrid — and (b) the named exec sponsor.*
> *Format: one-day workshop, 8 participants named, in-person, with CEO join at 12:30 for the sponsor decision.*
> *Starting claims the pre-read establishes: (1) current state is three parallel pilots with no governance; (2) three peer-industry benchmarks exist for the operating-model choice; (3) the Chief Legal and the CIO have a specific point of disagreement on a vendor-lock-in question — the pre-read names this explicitly.*
> *Provocations: two — "the hybrid model is the obvious answer and probably wrong" and "the choice of exec sponsor matters more than the choice of model".*

**T-14: pre-read draft 1.**

The consultant runs the mod-106 loop under the brief. Model drafts three candidate framings (by decision-point, by horizon, by stakeholder-role). The consultant picks by decision-point. Draft 2 lands in engagement-manager review. Length: six pages plus a two-page appendix with the capability matrix.

**T-10: pre-read ships + design phase begins.**

The EM reviews, the analyst verifies the one load-bearing cost figure against [`mod-105`](../mod-105-ai-augmented-quantitative-analysis-and-modelling/) workpaper, the pre-read ships Monday morning. Simultaneously the consultant designs the agenda:

- 8:00–8:30 open and ground-rules; disclosure script stated.
- 8:30–9:30 pre-read-anchored discussion (facilitator-led).
- 9:30–11:00 breakout 1 — operating-model shape (two groups of 4, 2x2 exercise on centralisation axis vs decision-horizon axis).
- 11:00–11:30 breakout debrief (affinity grouping of outputs).
- 11:30–12:30 breakout 2 — risk pre-mortem on the leading operating-model shape.
- 12:30–14:00 lunch with CEO join at 12:30; sponsor decision.
- 14:00–15:00 breakout 3 — 60-day action-plan sprint.
- 15:00–16:00 debrief and decision ratification.
- 16:00–17:00 closing: each participant names their one commitment for Q1.

For each breakout, the consultant commissions three candidate prompts from the model. Breakout 1's chosen prompt: *"as a 4-person group, place our three parallel pilots on the centralisation-vs-horizon 2x2; decide whether the implied shape is federated-short, federated-long, central-short, or central-long; name one thing you believe about the choice that you do NOT expect the other group to agree with"*. The "name one thing you expect disagreement on" phrasing is the AI-draft's contribution — it produced that framing on candidate 2, and the facilitator picked it for its grippiness.

**T-3: rehearsal and prompt library.**

Facilitator rehearses the transitions. The facilitator-side assistant (Chapter 3 depth read) is set up on a second screen with the pre-read, the agenda, the engagement context, and a prompt library of five live-use templates. The disclosure script is finalised with the client sponsor; consent form for AI-assisted transcription is printed.

**T-0: live workshop.**

The disclosure is stated at open. Transcription runs with consent on the record. The facilitator uses the facilitator-side assistant three times during the day: (1) for a counter-example when the COO asserts "no $4B peer has made the centralised model work", (2) for a pattern name when the CIO and Chief Legal re-enact their vendor-lock-in disagreement for the fourth time and the facilitator wants to name the pattern back to them before proposing a route through, (3) for an analogue at 2:45 pm when the group stalls on action-plan sequencing and the facilitator wants a parallel from the client's prior ERP rollout timeline.

**T+1: synthesis.**

The consultant runs the Chapter 4 synthesis loop on the transcript. Draft synthesis: six pages. Three themes identified — each cites two to four specific exchanges from the transcript with timestamp and speaker. Decision log: the operating-model-shape decision and the sponsor decision, each with a two-sentence rationale and the dissent noted (Chief Legal's reservation about vendor-lock-in exposure). Action items: 11, each with a named owner and a date. Provenance log attached.

**T+3: ship.**

Synthesis + decision log + action items + follow-up memo ships Tuesday morning. Participants have what they need to act; the engagement has an artifact they can refer back to in week 12 when the Chief Legal says "I never agreed to that" (the dissent-noted row covers this). The workshop is durable.

Total AI-assistance across the lifecycle:

- Pre-read: ~3 hours of consultant time; model drafted three candidate framings and body text.
- Design: ~90 minutes of candidate-prompt generation; facilitator chose and refined.
- Live: facilitator-side assistant used three times during the day; each use took under 60 seconds.
- Synthesis: ~2.5 hours of consultant time against a 9-hour transcript; model drafted candidate themes and action-items which the facilitator and scribe verified against transcript rows.

Without AI, the same lifecycle would have taken something like 20–25 consultant hours across the four phases. With AI and the discipline this chapter teaches, it takes 10–12. The time saved is not the point in itself; the point is that the saved hours are reinvested in the rehearsal, the facilitator judgement, and the synthesis-verification pass — *the places where facilitation craft actually lives*. The failure mode is treating the saved hours as a profit line and shipping a thinner workshop faster.

## Summary

- A workshop is a decision reached in a room. Every AI artifact in the lifecycle — pre-read, candidate prompts, facilitator-side support, synthesis — is in service of a decision the room actually makes. If the AI is making the decision, it is not a workshop.
- The lifecycle has four phases: **pre-read, design, live, synthesis**. The AI's role and the facilitator's role differ across the four in a specific pattern.
- The pre-read is a mod-106 specialisation: brief, candidate framings, chosen framing's body, exhibit captions, judge, rewrite, named reviewer; plus the provocation discipline and the three-to-six-page length band.
- The design phase uses the model for candidate breakout prompts, candidate exercise sequences, and a draft run-sheet; the facilitator chooses the mix, timing, and the specific names to invite to speak.
- The live phase uses a facilitator-side assistant (Chapter 3) for counter-examples, pattern names, and analogues on demand. The AI does not read the room, does not speak into the room, and does not own decisions.
- The synthesis phase produces participant-voiced themes with transcript traceability, a decision log with rationale, and action items with owners — the Chapter 4 depth read.
- Two invariants: the AI is not the facilitator; the room decides.
- The role matrix distributes facilitator, scribe, partner, and analyst across the lifecycle; the AI reports to the facilitator in the live phase and supports the drafting in the pre and post phases.
- A workshop is not a working session, a steering review, or a town hall. If there is no concrete decision the room must leave with, the format is not a workshop and the AI assistance pattern differs.
- The saved hours from AI assistance are reinvested in rehearsal, facilitator judgement, and synthesis verification. Treating them as a profit line produces a thinner workshop shipped faster — the failure mode worth naming.
