# Exercise 02 — SCQA Storyline Draft and Honest Rewrite

**Estimated effort:** 3 hours.

## Objective

Produce an **SCQA opener** for the front page of a real-shape deliverable using the Chapter 2 discipline: three AI-drafted SCQAs with *different Complication-to-Answer pivots*, a four-criterion pick, and a multi-pass honest-voice rewrite in the consultant's own voice. The output is the three raw drafts, a written pick-rationale, and the rewritten SCQA — plus the sentence-by-sentence rewrite log that shows which qualifiers you re-introduced, which disconfirming evidence you moved to the Complication, and which phrases came from which draft. The goal is to leave the exercise with an SCQA you would be willing to put in front of a steering committee and a workpaper trail that shows why.

## Prerequisites

- Chapter 2 of this module.
- Minto's SCQA/pyramid vocabulary (assumed; see [`mod-101/02`](../../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md) and [`PREREQUISITES.md`](../../../PREREQUISITES.md)).
- Exercise 01's issue tree (or an equivalent tree) — the SCQA Answer must map to the tree's governing thought. If you have not done Exercise 01, hand-draft a one-sentence governing thought and 2–3 supporting arguments as a prerequisite.
- A concrete deliverable context: the engagement, the audience of record (named role — CFO / CDO / board chair / operating committee), the decision the deliverable supports, and the deliverable type (memo / steering-committee deck / one-pager).
- Access to at least one AI co-pilot (Claude / ChatGPT / Gemini). Two independent providers is a stretch goal; one is the baseline.

## Steps

1. **Fix the governing thought and the deliverable context.** Write the governing thought as one declarative sentence — *this is what I recommend*. Below it, write the deliverable context in four lines: audience (named role), what they already believe, the decision the deliverable supports, the deliverable type. Save as `scqa-context.md`.
2. **Assemble the evidence block.** List the **top-3 supporting facts** for the governing thought (each with a one-line source citation — interview, verified number, research sweep) and the **top-2 disconfirming facts** — the evidence that complicates or weakens the recommendation. If you cannot name two real disconfirming facts, re-read Chapter 4; a hypothesis with no disconfirming evidence is rarely a hypothesis you have tested. Add the evidence block to `scqa-context.md`.
3. **Compose the three-draft prompt.** Use the Chapter 2 skeleton. Four parts: context block, evidence (both sides), three-draft ask with explicit *different C-A pivot per draft* (market shift / internal capability / regulatory-or-timing / stakeholder posture — pick three), register and honesty constraints (one paragraph each, < 120 words, disconfirming evidence in the Complication, state confidence honestly). Save as `scqa-prompt.md`.
4. **Run the three-draft prompt.** Paste the output as `scqa-drafts-raw.md`. Verify the model actually produced three *distinct pivots*, not three paraphrases of one. If the pivots are too similar, revise the prompt (name the three pivots explicitly) and re-run.
5. **Pick-rationale pass.** For each of the three drafts, write a short evaluation against the four Chapter 2 criteria:
   - *Pivot really pivots.* Delete the Complication sentence and ask whether the Answer still follows from the Situation.
   - *Disconfirming evidence in the Complication.* Locate the two disconfirming facts you fed the model. Are they at the pivot or buried?
   - *Confidence matches evidence.* Would a client who knows the counter-evidence call the Answer a "fair call" or "over-claimed"?
   - *Audience register fits.* Would the named audience read this in their voice and believe it?
   Pick the winner. Write a 2–3-sentence pick rationale. Save as `scqa-pick.md`.
6. **Honest-voice rewrite — pass 1 (qualifiers).** Take the winning draft and walk it sentence by sentence. Where the model sanded off an honest qualifier ("on current data", "based on interviews with eight of twelve named stakeholders", "subject to validation in the pilot", "contingent on X readiness"), re-introduce it. Document every re-introduction in `rewrite-log.md` with the original phrase, the revised phrase, and the reason.
7. **Honest-voice rewrite — pass 2 (your voice).** Read the pass-1 paragraph aloud. Where it sounds like a McKinsey report and not like you briefing the named audience over coffee, rewrite the sentence in your voice. Log the before/after and the specific quality you were going for (e.g., "replaced hedged noun-phrase with active verb; shorter sentence; audience-idiom term").
8. **Honest-voice rewrite — pass 3 (disconfirming evidence with a verb).** Walk the Complication beat. Every disconfirming fact should be named with a verb that owns an implication, not a noun phrase that hides it. *"Despite the pricing-data gap"* → *"because we cannot yet verify the pricing data, we recommend a 60-day pilot before scaling"*. Log each change.
9. **Cross-check the Answer against the governing thought.** The Answer sentence must be the governing thought in one declarative, at the honest confidence level the evidence supports. If it has drifted during rewriting, either update the governing thought (if the evidence justified the drift) or rewrite the Answer. Note the result in `rewrite-log.md`.
10. **Final SCQA (one paragraph, < 150 words).** Produce the clean final version. Below it, write 3–5 bullets naming (a) the pivot you chose and why, (b) the strongest phrase you lifted from a non-winning draft, (c) the qualifier reintroduction you are most worried the partner will push back on, (d) the disconfirming evidence that now sits in the Complication, and (e) any update to the governing thought.

## Starter guidance

- The three drafts will look fluent *and* feel polished. That is the trap. Resist picking the one that reads best; read against the four criteria first.
- A common failure in Pass 2 is to over-write in a "consulting voice" that is more corporate than your real voice. The audience reads *you*, not a brand. Read aloud as you would in the room, not as you would in a slide library.
- Pass 3 is the hardest. The fix is almost always to replace a noun phrase ("the data limitation", "the capability gap", "the regulatory uncertainty") with a verb that commits ("limits scale to", "requires 60-day pilot before", "triggers the Article 50 disclosure when"). If you cannot replace the noun with a verb, the disconfirming evidence is probably being used as decoration, not as a pivot.
- If your deliverable is a deck rather than a memo, the SCQA still applies — it is the opening slide ("Situation / Complication / Question / Answer" as four bullets, or a single-slide prose variant). Draft the memo-shaped SCQA first; translate to deck form as a secondary step.
- Where the evidence genuinely does not support a confident Answer, the honest Answer is a scoped one (*"a 60-day pilot narrowly on X, with a review point at Y"*). Do not inflate confidence to match a pre-committed recommendation. [`mod-109`](../../mod-109-honest-uncertainty-and-anti-hallucination/) picks up the honest-uncertainty discipline across the whole deliverable; the SCQA is the first place it bites.

## Acceptance criteria

The deliverables are complete when:

- `scqa-context.md` contains the governing thought (one sentence), the deliverable context (audience / belief / decision / type), and the evidence block (top-3 supporting, top-2 disconfirming, each with a one-line source citation).
- `scqa-prompt.md` has the four-part prompt with three explicitly named C-A pivots.
- `scqa-drafts-raw.md` contains three *genuinely distinct* drafts, each under 120 words, each with distinct S/C/Q/A beats.
- `scqa-pick.md` evaluates every draft against the four Chapter 2 criteria and states the pick with a 2–3-sentence rationale.
- `rewrite-log.md` records every change across passes 1 / 2 / 3 with before, after, and reason. The log is specific enough that a reviewer could reconstruct the rewrite decision-by-decision.
- The final SCQA is under 150 words, has distinct S / C / Q / A beats, puts both disconfirming facts in the Complication (named with verbs that own an implication), states confidence honestly (qualifiers intact), and matches the governing thought.
- The 3–5 bullet pick-and-rewrite summary names the pivot, the lifted phrase, the risky qualifier, the disconfirming evidence in the Complication, and any governing-thought update.
- The final paragraph reads in your voice. (The test: a colleague who knows you reads it and says "yeah, that sounds like you.")

## Stretch goals

- Repeat Step 4 across **two independent providers** (Claude and GPT, or Claude and Gemini). Compare the three drafts per provider. Note (a) which provider produced the honest draft you picked, (b) which provider over-claimed confidence more, (c) which provider sanded off qualifiers more aggressively, and (d) any phrase worth lifting from the non-selected provider. Save as `scqa-provider-diff.md`.
- Walk the final SCQA past an actual colleague — a partner, a senior consultant, or a client-adjacent reviewer — and capture the one line they would rewrite. Note whether the rewrite is about voice, honesty, or structure.
- Paired with Exercise 04 (disconfirming-evidence sceptic): run the sceptic prompt against the final SCQA's Answer sentence and tighten the Complication or confidence qualifier where the sceptic finds a load-bearing weakness.
- Translate the memo-shaped SCQA into a one-slide deck form (title bar = Answer; four-bullet body = S / C / Q with evidence; qualifier footer visible). The translation exercise exposes any place the memo's honesty slipped during compression — fix it in both.
