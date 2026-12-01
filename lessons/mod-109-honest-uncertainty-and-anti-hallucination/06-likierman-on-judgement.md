# Chapter 6 — Likierman on Judgement: The Six Elements Under AI Leverage

> *The model can surface options, test logic, and widen the aperture. It cannot substitute for judgement. Sir Andrew Likierman's six-element frame is the operational map for where human judgement does its work on an AI-augmented engagement.*

## Motivation

Chapter 1–5 install the operational discipline that keeps AI-produced claims honest. The discipline is necessary; it is not sufficient. An engagement whose claims are each individually verified can still land the wrong recommendation if the **judgement** that assembles the claims into a storyline, weights them against each other, decides what to recommend, and persuades the client is itself poor. Judgement is what the consultant actually sells; verification is the floor below judgement, not its substitute.

Sir Andrew Likierman's *Harvard Business Review* essay "The Elements of Good Judgment" (January–February 2020; see [`resources.md`](resources.md)) is the canonical modern treatment of judgement as a professional skill decomposable into elements that can be taught, developed, and tested. Likierman names six: **learning, trust, experience, detachment, options,** and **delivery**. The essay predates frontier generative AI and does not address it; the elements, however, transfer directly — and the AI-augmented engagement gives each element a new surface the pre-AI version did not have. This chapter is the read-across, element by element, from Likierman to the consultant's working day with AI co-pilots.

The chapter is deliberately short on prescription and heavy on reading. The read is the point: the engagement team that has read Likierman, located each element in its own engagement workflow, and discussed where AI helps and where AI harms each element, is the team that can distinguish real judgement work from model-decorated judgement.

## Core concepts

### Why read Likierman specifically

Three reasons Likierman is the load-bearing citation in this module rather than a more recent judgement-under-AI piece:

- **It separates judgement from analysis.** Likierman's definition — "the ability to combine personal qualities with relevant knowledge and experience to form opinions and take decisions" — marks a clear boundary between the analytical work AI can plausibly assist with and the judgemental work that remains a human act. The consultant who merges the two underestimates how much of their value is judgement and overestimates how much AI leverage is available.
- **It is specific enough to operationalise.** Six named elements. Each element can be mapped to a step in the engagement workflow, a review question, a sign-off column. Vaguer treatments ("use good judgement") do not pin down where the judgement is supposed to apply.
- **It is pre-AI, so the elements are not AI-coloured.** The elements name the enduring pieces of professional judgement, which lets the consultant reason clearly about which pieces AI genuinely augments, which pieces AI only appears to augment, and which pieces AI actively harms.

Read the essay first; the rest of this chapter is a crosswalk, not a summary.

### The six elements, read across to AI-augmented engagements

The crosswalks below are condensed; the point is to anchor each element in a concrete engagement move and name the AI-adjacent failure mode and the AI-genuine leverage opportunity.

**Element 1 — Learning.**

Likierman's framing: good judgement draws on a body of material the person has genuinely absorbed, not just read. Learning is active — note-taking, pattern-building, selective reading of primary sources over summaries.

AI-augmented engagement reading:

- *Where AI genuinely helps.* Casting a wider research aperture in less time — AI research assistants (Perplexity Deep Research, Claude Research, Gemini Deep Research, NotebookLM) can surface ten adjacent sources in an hour that would take a day to find by hand.
- *Where AI falsely appears to help.* Depth. Reading an AI summary of a book is not reading the book. Reading an AI summary of a 10-K is not reading the 10-K. The consultant who swaps summaries for primary sources accumulates a body of fluent-sounding paraphrase that fails under pressure — because the primary source has details and caveats the summary smoothed away.
- *Where AI actively harms.* The subtle displacement of primary-source habit. A consultant who develops the reflex "I'll ask Claude to summarise this report" instead of reading the report builds learning atrophy. The judgement that draws on genuinely-absorbed material is weaker than the judgement that draws on summary-of-material.
- *Operational move.* Keep a **primary-source reading log** — books, papers, filings, regulations — that a consultant has read end-to-end. Distinguish from the AI research log that tracks summaries and syntheses. The primary-source log is the input to this element.

**Element 2 — Trust.**

Likierman's framing: good judgement includes judgement *about sources* — which people and institutions to trust, with what track record, on what question.

AI-augmented engagement reading:

- *Where AI genuinely helps.* Checking known-source track records (vendor's past performance, analyst-house's past accuracy, research firm's methodology record) via AI-assisted retrieval across public filings and track-record disclosures.
- *Where AI falsely appears to help.* The AI's own trustworthiness. A model's agreement with a claim is not a vote of trust in the claim; the model is not an epistemic peer. A consultant's instinct that "the model and I both think this is true, so it's probably true" is Dell'Acqua *et al.*'s confidence-without-accuracy pattern (Chapter 7).
- *Where AI actively harms.* Corroboration illusion across models. Two frontier models trained on overlapping distributions will produce confidently-agreeing confabulations in exactly the areas where their training distributions have the same gaps. A consultant who runs a claim past two models and treats agreement as corroboration has run one check, not two.
- *Operational move.* **Trust-weight sources explicitly** in the ledger. The primary-source column carries the source; a notes column carries why the source is trusted for this claim (the vendor's filing track record, the analyst-house's methodology transparency, the regulator's publication-of-record status). Model agreement is not a trust-weight.

**Element 3 — Experience.**

Likierman's framing: judgement draws on relevant past experience — not just years in the job, but specific encounters with similar problems, similar stakeholders, similar outcomes.

AI-augmented engagement reading:

- *Where AI genuinely helps.* Surfacing analogues — "what other firms faced a similar strategic question, and what did they do?" — and prompting the consultant to recall their own past engagements that touched a similar surface. The model as an analogue generator; the consultant as the one who selects and reasons about the analogue.
- *Where AI falsely appears to help.* Inventing precedents. The model will confabulate specific past engagements, specific client decisions, specific outcomes that match the current question too neatly to be true. The analogue is believable because it is generated to be believable.
- *Where AI actively harms.* Fast-track experience illusion. A consultant two years into a career who runs ten AI-generated case comparisons per engagement can feel like a consultant ten years in — until a specific question requires a judgement calibrated on actual exposure the consultant has not had. The model cannot give the consultant experience; the model can only decorate the lack of it.
- *Operational move.* **Analogues are candidates, not evidence.** When the model produces an analogue, the consultant either (a) opens the primary record of the analogue and reads it, converting it to learning per Element 1, or (b) marks the analogue as a candidate for the consultant's reading list, or (c) discards it. An analogue that enters a client conversation without one of these three passes is a liability.

**Element 4 — Detachment.**

Likierman's framing: good judgement includes the ability to step back from immediate pressure — commercial, political, emotional — and see the question from a wider frame. Detachment is the hardest element for people under time pressure.

AI-augmented engagement reading:

- *Where AI genuinely helps.* Posing the "step back" question explicitly. A model prompted with "ignore the client-sponsor framing; what does the engagement's governing thought look like if we assume the sponsor is wrong about X?" produces a useful counter-view that a stressed consultant may not reach alone.
- *Where AI falsely appears to help.* The model's own detachment. Models do not have skin in the game; they also do not have the sense of the engagement's specific weight. A model that says "step back and consider" is not actually stepping back; it is producing a step-back-sounding response. The consultant does the detachment work; the model may prompt it.
- *Where AI actively harms.* Pseudo-detached framings that are actually just rephrased versions of the same assumption. A model asked to steelman the counter-view sometimes produces a steelman that shares the original view's blind spots. The detachment has to come from a reader with a genuinely different vantage.
- *Operational move.* **Install a human detachment reviewer**, not a model one. A second consultant from an adjacent engagement, or the principal, or the firm's methods-and-tools group, reads the storyline once at the mid-engagement mark with explicit license to step back. The model is a conversation partner; the human is the reviewer.

**Element 5 — Options.**

Likierman's framing: good judgement surfaces real options — more than one, each defensible — before converging. Teams that converge too fast miss the one that would have mattered.

AI-augmented engagement reading:

- *Where AI genuinely helps.* This is the single element where AI's leverage is strongest. Prompted to "generate five distinct options we could recommend, with the structural assumption each one requires" the model widens the aperture faster than any other method. The consultant's time moves from option-generation to option-evaluation.
- *Where AI falsely appears to help.* Volume-without-diversity. A model asked for five options will produce five options; two of them often share structural assumptions, two are slight variants of a third, and the ostensible divergent view is a straw man. The consultant who treats the five as five distinct options has one option in four disguises.
- *Where AI actively harms.* Anchoring on the first-produced option. A model's first option, produced quickly, often becomes the default even when the consultant intended it as a starting point for widening. The subsequent options get evaluated against the first rather than on their own.
- *Operational move.* **Generate options in distinct passes with explicit diversity constraints.** The first pass asks for five options assuming the client is correct about their framing; the second pass asks for five options assuming the client is wrong about their framing; the third pass asks for five options assuming the timeline is twice as long. The nine-to-fifteen candidates that survive are then pruned to the three the consultant takes forward. The pruning is the consultant's judgement.

**Element 6 — Delivery.**

Likierman's framing: good judgement includes the ability to execute on the decision once made — to write it, communicate it, persuade, and see it through contact with reality.

AI-augmented engagement reading:

- *Where AI genuinely helps.* Drafting — speeding up the move from decision to communicable artifact. First-pass memos, first-pass slide bodies, first-pass workshop pre-reads all land in less time with the model as a drafting co-pilot (per `mod-106`, `mod-107`).
- *Where AI falsely appears to help.* Voice. The consultant's voice — the specific phrasing, the specific hedges, the specific places the consultant chooses to be direct versus diplomatic — is what the client is actually buying from this specific consultant. A deliverable written in model-default voice is a deliverable the client could have generated themselves. The consultant's judgement is in the voice; the voice is not AI-augmentable without loss of judgement.
- *Where AI actively harms.* Authorship atrophy. A consultant who routinely ships model-drafted-and-edited text writes less over time; the writing muscle that is actually a judgement muscle degrades.
- *Operational move.* **Draft-then-rewrite** rather than draft-then-edit. The model produces a draft; the consultant *rewrites* the draft in their own voice before it enters the deliverable. Rewrite is longer than edit; rewrite preserves judgement; the ledger (Chapter 5) records whose voice is on the artifact.

### What the six elements tell the engagement team to do

A single-slide version of the Likierman read, built as a running reminder in the engagement workspace:

| Element | Model's job | Human's job | The failure mode |
|---|---|---|---|
| Learning | Accelerate aperture | Read primary sources | Summary-displaces-source |
| Trust | Check public track records | Trust-weight sources explicitly | Corroboration illusion across models |
| Experience | Surface candidate analogues | Convert analogues to actual reading or discard | Invented precedents |
| Detachment | Prompt step-back | Step back (with human reviewer) | Pseudo-detached framing |
| Options | Widen aperture fast | Prune to real choices; enforce diversity | Volume-without-diversity |
| Delivery | Draft | Rewrite in voice | Authorship atrophy |

A team that keeps the slide visible during the engagement makes judgement moves on purpose, not by accident.

### Reading Likierman alongside `mod-102`

Chapter 6 overlaps deliberately with `mod-102` Chapter on hypothesis-driven consulting. `mod-102` is the depth read on how hypothesis trees, MECE, SCQA, and pre-wiring operate under AI co-pilots; this chapter adds the judgement layer that sits above those operations. The hypothesis the engagement commits to is a judgement call; the AI co-pilot helps produce the tree, not the commitment.

### Reading Likierman alongside `mod-107`

Likierman's **delivery** element names something the facilitation-and-workshop chapter in `mod-107` operationalises — the step from analytic decision to client-facing moment. AI assistants can support workshop design and live facilitation support; they cannot read the room, cannot judge which stakeholder is holding back, cannot decide which disagreement to let play out. Those are delivery-element judgement moves, and they stay with the consultant.

## Example: a 90-minute read-and-reflect on a running engagement

An operational version of this chapter, run as a team-level ritual at the mid-engagement mark.

**Setup (10 min).** The engagement team reads Likierman's essay beforehand and arrives having each identified one personal example per element from their own engagement work (past or current).

**Round 1 — element location (20 min).** The team walks the current engagement's artifacts (research log, interview-synthesis matrix, quantitative-model workbook, current deck) and places each one against the six-element frame. Which artifact exercises which element? Which element has no artifact — a possible gap?

**Round 2 — model-involvement reality check (20 min).** For each element, the team names where AI co-pilots are involved on the current engagement and discusses the three-way distinction per element: real help, false help, active harm. The honest answers surface quickly in a team that has been working together for weeks.

**Round 3 — one operational move per element (20 min).** The team decides one concrete change to the engagement's workflow per element — a new reading-log entry, a new trust-weight column in the ledger, a new analogue-conversion rule, a new detachment-reviewer slot, a new option-diversity constraint, a new rewrite-not-edit rule. Six small moves.

**Round 4 — the uncomfortable one (10 min).** Each team member names one personal pattern they want to change in response to the reading. The pattern is logged privately; the next team retrospective returns to it.

**Close (10 min).** Pattern-level notes added to the engagement's post-mortem template so the Likierman read leaves a trace for the next engagement.

The ritual costs 90 minutes. The engagement that runs it mid-cycle produces a materially different deliverable from the engagement that does not — not because the analytic work differs, but because the judgement work is being done on purpose.

## Summary

- Likierman's six elements — learning, trust, experience, detachment, options, delivery — are the enduring frame for professional judgement; they transfer intact to AI-augmented engagements and name where human judgement does its work.
- Each element has a three-way AI reading: real help (where the model genuinely augments), false help (where the model appears to augment but produces an illusion), active harm (where the model's involvement degrades the element).
- The operational moves are small: a primary-source log, a trust-weight column, an analogue-conversion rule, a human detachment reviewer, an explicit option-diversity constraint, a rewrite-not-edit norm.
- The chapter reads across to `mod-102` on hypothesis-driven work and to `mod-107` on workshop and facilitation delivery.
- A 90-minute team ritual mid-engagement makes the judgement work visible and deliberate.
- Judgement is what the consultant actually sells; verification is the floor below judgement, not its substitute.
