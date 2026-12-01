# Chapter 2 — SCQA Storylines: AI Drafts, Consultant Rewrites for Honest Voice

> *Three AI drafts, one honest rewrite. The model is a drafting instrument; the voice is yours.*

## Motivation

SCQA — Situation, Complication, Question, Answer — is the one-paragraph opener for every memo you write and the one-slide opener for every deck you present. It is the compressed storyline: in four beats, the client reads *where we are*, *what has changed*, *what we have to decide*, *and what we recommend*. Minto puts it at the top of the pyramid; Rasiel treats the ability to say it in one breath as the proof you understand the engagement. If the SCQA is wrong, the rest of the deliverable is wrong, regardless of how good the analysis beneath it is.

AI co-pilots are very good at drafting SCQAs. That is exactly the problem. The model can produce three polished SCQAs in thirty seconds that read the way a McKinsey slide reads: fluent, balanced, commercial. The polish masks three recurring failures that are the material risk of this phase.

- **Confidence inflation.** Model-drafted SCQAs tend to state recommendations with more confidence than the evidence supports. The qualifiers — *"on current data"*, *"subject to pilot results"*, *"contingent on data-foundation readiness"* — are the first thing to get sanded off because they interrupt the sentence rhythm the model has learned.
- **Voice homogenisation.** Three model drafts sound like one model draft wearing three hats. The register drifts toward a corporate consensus voice that is nobody's — not yours, not the client's. In an engagement where the Partner's voice and your voice are load-bearing (the client is buying you), homogenised voice is a credibility leak.
- **Disconfirming-evidence erasure.** The model drafts the SCQA that *fits the recommendation*. It does not write a Complication that honestly names the evidence pointing the other way. The resulting A is coherent with its C, but a client who knows the counter-evidence will read it as a pitch, not a diagnosis.

This chapter is the discipline for using the AI co-pilot as a drafting instrument — three drafts fast — and then doing the work of picking the honest one and rewriting it for voice and disconfirming-evidence coverage. The move is the same widen-and-prune shape as Chapter 1, run on prose rather than structure.

## Core concepts

### SCQA, briefly — the shape it must land

The four beats, in the order Minto names them:

- **Situation.** The client's world at a specific point in time, in neutral language the client would accept without caveat. Anchors the reader.
- **Complication.** Something has changed, something is wrong, something has forced the question. The Complication is what makes the current Situation inadequate. In honest SCQAs this is also where disconfirming evidence lives — the thing that makes the answer not obvious.
- **Question.** What has to be decided now, phrased so a reasonable executive could ask it. One question, not three.
- **Answer.** Your recommendation, in one sentence, with the honest confidence level. The Answer is the top of the pyramid; the rest of the deliverable is the supporting argument.

The common failure that shows up even in human-written SCQAs — and is dramatically worse in model-written ones — is a Complication that is actually just a Situation in a worried tone. If removing the Complication beat does not change the Answer, the Complication is not doing work. A real Complication is the pivot: *given the Situation plus this specific Complication, the Answer is X; without the Complication, the Answer would be Y*. The model will not write that pivot unless you ask for it.

### The three-draft prompt and why three

Three is a deliberate number. One model-drafted SCQA tempts you to accept it; five is more drafts than you can hold in your head at once; three forces a comparative read and surfaces the model's register range without flooding the decision. Rasiel's generation of consultants did the same thing with manual whiteboarding (three storyline candidates before picking one); the AI co-pilot compresses that from a day to minutes without changing the shape.

The three-draft prompt has four parts, parallel to Chapter 1's widen prompt:

1. **Context block.** Client, engagement, audience of the deliverable (which executive, which committee, which board; what they already believe and do not believe), deliverable type (memo, deck, one-pager).
2. **Inputs to the SCQA.** Your governing thought (the recommendation you *currently* hold), the top-3 pieces of supporting evidence you have, and — critically — the top-2 pieces of disconfirming evidence that complicate the recommendation. If you do not give the model the disconfirming evidence, it will not invent it.
3. **Three-draft ask.** Three SCQAs, each with a *different Complication-to-Answer pivot* — for example: one where the Complication is a market shift that forces the decision; one where it is an internal capability gap; one where it is a time-pressure or regulatory window. The point is to stress-test *which pivot is actually the right story for this audience*.
4. **Register and honesty constraints.** Audience register (e.g., *"CFO reading before a 45-minute steering; understands finance, not AI"*), length constraint (one paragraph, under 120 words), and explicit honesty constraints: *"state confidence honestly"*, *"include disconfirming evidence in the Complication"*, *"do not sand off qualifiers"*.

A skeleton:

```
Context: {client / sector / size / deliverable type / audience + what they
already believe}

My governing thought (do not restate blindly, use as input):
"{one sentence recommendation}"

Top-3 supporting evidence:
1. ...
2. ...
3. ...

Top-2 disconfirming / complicating evidence:
1. ...
2. ...

Draft 3 SCQAs for the opening paragraph of this deliverable.
Each must use a different Complication-to-Answer pivot (market shift /
internal capability / regulatory or timing window / stakeholder posture
— pick three).

Hard constraints:
- One paragraph each, under 120 words.
- Situation / Complication / Question / Answer must each be there and distinct.
- Include the disconfirming evidence in the Complication, not buried later.
- State confidence honestly ("on current data", "contingent on ___",
  "subject to pilot results") where that is the honest reading.
- Register: {audience register}.
```

The prompt deliberately moves the disconfirming evidence out of your private notes and into the model's input. Most of this chapter's quality comes from that single move.

### Picking the honest draft

With three drafts in hand, resist the urge to pick the one that reads best. Read against four criteria instead:

- **Complication pivot really pivots.** For each draft, ask: *if I deleted the Complication sentence, would the Answer still follow from the Situation?* If yes, the draft's Complication is decorative and the storyline is actually weaker than it reads. Prefer the draft where the C → A pivot does work.
- **Disconfirming evidence is in the Complication.** For each draft, locate the two disconfirming facts you fed the model. If they are missing, or buried as parenthetical qualifiers in the Answer, the draft is dishonest-by-omission. Prefer the draft that puts them at the pivot.
- **Confidence matches evidence.** For each draft, read the Answer sentence and ask: *if a client who knows the counter-evidence read only this sentence, would they say "that's a fair call" or "that's over-claimed"?* Prefer the "fair call" draft, even if it is less punchy.
- **Audience register fits.** For each draft, ask: *would the named audience read this in their voice and believe it?* A draft that reads brilliant for a board reads weird for a CFO reading at 7 am and vice versa. Prefer the fit.

Typically one draft wins on two or three criteria. Pick that one. The other two inform the rewrite — a phrase from draft B that handled register better, a Complication framing from draft C that was more honest. Three drafts to compare, one to rewrite.

### The honest-voice rewrite

The honest-voice rewrite is where the chapter's real work happens. It has three concrete moves.

- **Reintroduce qualifiers the model sanded off.** Walk the chosen draft sentence-by-sentence and reintroduce every honest qualifier that belongs: *"on current data"*, *"based on interviews with eight of twelve named stakeholders"*, *"subject to validation in the pilot"*, *"contingent on data-foundation readiness"*. If a sentence reads worse with the qualifier added, the sentence was over-claimed; the fix is the qualifier, not removing it. This is Likierman's *judgement is observable in choices* in paragraph form.
- **Rewrite in your actual voice.** The model's voice is the blended consensus voice of the training distribution. Your voice has specifics the model cannot generate — the way you phrase disagreement, the words you use for uncertainty, the rhythm of your sentences, the way you name the client. Read the draft aloud. Where it sounds like a McKinsey report and not like you briefing the CFO over coffee, rewrite. This is the slowest part of the chapter; it is also non-delegable.
- **Name the disconfirming evidence with a verb.** The weakest honest-voice failure is to acknowledge disconfirming evidence with a noun phrase ("despite the pricing-data gap"). The strongest is to acknowledge it with a verb that owns the implication ("because we cannot yet verify the pricing data, we recommend a 60-day pilot before scaling"). Verbs force you to say what you will *do* about the complication; nouns let it sit.

The rewrite loop is: read aloud → reintroduce qualifier → rewrite sentence in your voice → check Complication's verb is honest → repeat until the paragraph reads like you wrote it from scratch. In practice, two to four passes; past that, diminishing returns.

### Minto's governing thought carries through

The SCQA is the top of the pyramid. The Answer sentence *is* the governing thought from Chapter 1, now compressed to a single declarative. If the Answer in your rewritten SCQA does not match the governing thought you held during the issue-tree work, one of two things is true: either the evidence has moved your view and the governing thought now needs updating (good — [`mod-102/05`](05-the-daily-hypothesis-cadence-with-an-ai-co-pilot.md) is the ritual for doing this), or the model's drafts have drifted your Answer away from your evidence-backed view (bad — rewrite until the Answer matches the governing thought).

The sanity check: read the Answer sentence of the rewritten SCQA, then read the leaves of your issue tree. The Answer must be the aggregated conclusion that falls out of the leaves if the analyses return the results you expect. If it is not, either the tree is wrong (Chapter 1 did not do its job) or the SCQA is wrong (this chapter did not do its job). Fix whichever is wrong, not both.

### When a model draft is simply better than yours

It happens. Occasionally the model's second draft phrases the Complication in a way you would not have, and it is honestly better: sharper, more honest, more fitting to the audience. The right move is not to discard it out of pride — it is to adopt the phrasing and ensure it is phrasing you would be comfortable defending in a steering committee. The question is not *who wrote this line* but *do I believe it and can I defend it*. Likierman's *judgement is observable in choices* applies to adoption of model output too.

What separates adoption from capitulation is the review step. A phrase you adopted from a model draft is one you have to be able to **justify at a hostile reviewer's table** — the Chapter 4 sceptic-prompt discipline is the pre-check. If you can defend it in a hostile-reviewer prompt without flinching, adopt it. If not, rewrite.

### The disclosure norm the SCQA has to live with

[`mod-101/02`](../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md) sets the honest-disclosure norm. In SCQA practice, the implication is narrow: you do not need to disclose that an SCQA was drafted by an AI assistant — AI-drafted opening paragraphs are now a drafting-tool norm, not a change in what the client is buying — but you *do* need to be in the position where that disclosure would not embarrass you. The rewrite layer is what makes that true. A rewritten SCQA, in your voice, defending the evidence you have, is yours regardless of which keystrokes produced the first draft. A copy-pasted model draft with your name on it is not.

[`mod-109`](../mod-109-honest-uncertainty-and-anti-hallucination/) is where the disclosure norm gets operationalised end-to-end; this chapter's contribution is to make the rewrite habit non-negotiable so the disclosure norm is honest.

## Example: a CFO memo's SCQA, three drafts, then rewritten

Return to the mid-market retailer's merchandising-AI engagement. You are drafting the CFO's one-page pre-read for a steering committee that decides whether to fund a six-month pilot of AI-assisted demand forecasting, assortment planning, and markdown optimisation.

**Governing thought:** *The client should fund the pilot in demand forecasting and assortment planning (deep), scope markdowns to an opportunistic lane, and defer pricing / supplier negotiation until data foundations are in place; the pilot should be run with a named client owner and a 60-day review cadence.*

**Top-3 supporting evidence.** (1) Industry benchmark peers running similar AI-forecasting pilots reported 2–5% inventory-cost reductions; (2) client's own historical markdown data shows a 30% skew into end-of-season dumps that a better forecast would flatten; (3) three of the five merchandising directors interviewed independently flagged forecasting as their most-wanted tool.

**Top-2 disconfirming evidence.** (1) Peer benchmarks are from retailers 3–5x the client's size with cleaner master data; the applicability gap is non-trivial. (2) The client's master-data layer has three overlapping product hierarchies from past M&A, and no one owns reconciling them — any pilot will be slowed by this.

**Prompt the model with all of the above; ask for three SCQAs, under 120 words each, with different C-A pivots. The model returns (abbreviated):**

**Draft A (market-shift pivot).** *"{Client} operates in a mid-market specialty retail segment where AI-enabled forecasting is becoming a competitive baseline (Situation). Peer retailers are deploying machine-learning forecasters with reported 2–5% inventory-cost reductions, raising the cost of inaction for {Client} (Complication). Should {Client} invest in AI-assisted merchandising, and if so, where (Question)? We recommend funding a six-month pilot focused on demand forecasting and assortment planning, with markdowns as an opportunistic add-on, and deferring price and supplier use-cases to a follow-on phase (Answer)."*

**Draft B (internal-capability-gap pivot).** *"{Client}'s merchandising decisions today rely on manual forecasting models and category-manager intuition built over a decade of category experience (Situation). Three of five merchandising directors have independently flagged forecasting as their most constrained decision area, and historical data shows 30% of margin erosion comes from end-of-season markdowns driven by forecast miss (Complication). Where would AI-augmented merchandising most materially change outcomes (Question)? A six-month pilot of AI-assisted forecasting and assortment planning, with named merchandising ownership and 60-day review cadence, would address the most binding constraint; pricing and supplier use-cases wait (Answer)."*

**Draft C (data-foundation timing pivot).** *"{Client}'s past three acquisitions left three overlapping product hierarchies and no owner for master-data reconciliation (Situation). Peer AI-forecasting benchmarks showing 2–5% inventory savings all come from retailers with a single hierarchy; direct transplant is implausible without data work (Complication). Should {Client} invest now, invest after data foundations, or defer (Question)? We recommend funding the pilot now but scoping it to the two use-cases least sensitive to hierarchy issues (forecasting on top-selling SKUs; assortment at category-level), with the master-data fix on the same calendar; deferring price and supplier work until the fix lands (Answer)."*

**Read against the four criteria.**

- **Pivot really pivots.** A's Complication (competitors doing it) is thin; if you delete it, the Answer still follows from the Situation. B's Complication (internal capability gap, named directors, 30% markdown) does real work. C's Complication (data foundations are dirtier than peer benchmarks assume) does real work.
- **Disconfirming evidence in Complication.** A buries both disconfirming facts. B surfaces the forecast-miss cost honestly (support) but does *not* address the master-data gap (disconfirming). C puts the master-data gap at the pivot explicitly.
- **Confidence matches evidence.** A over-reads the peer benchmarks (it is phrased as if they transplant cleanly; they don't). B is fair-call. C is fair-call and explicit about scope-limiting.
- **Audience register fits.** The audience is a CFO who understands finance and is going to probe the applicability of peer benchmarks. C is the register fit. B is second.

**Pick C.** Lift the specific numbers from B (the 30% markdown, the three-of-five directors) into the Complication of C.

**Honest-voice rewrite (your draft, out loud, three passes):**

> *"{Client} has grown through three acquisitions since 2018, and its merchandising systems carry three overlapping product hierarchies with no owner for reconciliation (Situation). AI-forecasting peer benchmarks showing 2–5% inventory savings come from retailers with clean single hierarchies; three of five of {Client}'s own merchandising directors flagged forecasting as their most constrained decision, and historical data shows 30% of margin erosion sits in end-of-season markdowns driven by forecast miss — and all three findings are contingent on master-data reconciliation getting an owner (Complication). Should {Client} fund an AI-merchandising pilot now, defer it, or sequence it after data work (Question)? We recommend funding a six-month pilot narrowly scoped to top-SKU demand forecasting and category-level assortment planning — the two use-cases least sensitive to hierarchy issues — with master-data reconciliation on the same calendar and a named merchandising owner; pricing and supplier-negotiation use-cases defer to a follow-on phase pending data readiness (Answer)."*

Qualifiers are in. Disconfirming evidence (the master-data gap) is at the pivot, not buried. The Answer is calibrated to *"narrowly scoped … on the same calendar … pending data readiness"* rather than *"transformational pilot"*. A CFO reading this at 7 am sees the trade-off, the recommendation, and the honest confidence in one paragraph. The voice is yours — the model did not write *"on the same calendar"* or *"narrowly scoped to the two use-cases least sensitive to hierarchy issues"*; you did, pulling the structural idea from C and specifying it in language you would use at the table.

## Summary

- SCQA is the one-paragraph top of every memo and deck. The AI co-pilot can draft it in seconds; the three recurring failure modes are confidence inflation, voice homogenisation, and disconfirming-evidence erasure.
- Use the model to produce **three** drafts with different Complication-to-Answer pivots. Prompt with client context, governing thought (as input, not restated), top-3 supporting and top-2 disconfirming facts, and hard honesty / register constraints.
- Pick the honest draft against four criteria: pivot really pivots, disconfirming evidence in the Complication, confidence matches evidence, audience register fits.
- Rewrite in your voice. Reintroduce qualifiers the model sanded off. Name disconfirming evidence with a verb that owns an implication, not a noun phrase that hides it. Read aloud until the paragraph sounds like you briefing the audience, not a McKinsey report.
- The Answer sentence is the governing thought in one declarative. If it has drifted from your issue-tree conclusion, either update the governing thought from evidence or rewrite the SCQA.
- The rewrite habit is non-negotiable: it is what makes the mod-101 disclosure norm honest.
- The next chapter operates the hypothesis pre-wiring move — the "if the answer is X, what do we need to see" list that cross-checks the analytic plan.
