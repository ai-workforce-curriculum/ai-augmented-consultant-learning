# Quiz 01 — Hypothesis-Driven Consulting with AI Co-Pilots

Ten multiple-choice questions covering Chapters 1–5 of `mod-102`. Each question tests understanding of the frame the chapter sets up, not recall of its phrasing. Answers and short explanations are at the bottom.

---

## Questions

**1. You give an AI co-pilot the root question "where should this bank cut costs?" and your own full governing thought, then ask for "the issue tree." The model returns a clean six-branch tree in under a minute. By Chapter 1's account, what is the most load-bearing problem with the way you just used the model?**

- A. You should have asked for 20 branches, not 6 — more branches is always better widening.
- B. You collapsed widen, prune, and structure into one pass and let the model do your pruning for you — the governing thought should have been kept out of the widen prompt and used as the scalpel on a wider candidate set *you* then pruned.
- C. The model should never see the root question verbatim — paraphrasing it protects against anchoring.
- D. Six-branch trees are always overlapping; the correct number is three.

**2. A junior consultant shows you a retailer growth tree that splits into *customer acquisition* / *customer retention* / *pricing*. Under *customer acquisition* they have added a child labelled *lapsed-customer re-acquisition*. Under the two Chapter 1 MECE failure modes, what is the specific failure here and what does it tell you about AI-drafted trees?**

- A. A CE failure — the tree is missing an "operations" branch.
- B. An ME failure — *lapsed-customer re-acquisition* overlaps with the *retention* branch; AI drafts over-generate with synonyms and near-duplicates because the model is rewarded for fluency, not disjointness.
- C. A governing-thought failure — there is no Answer sentence at the root.
- D. Not a MECE failure — overlap between siblings and non-siblings does not count.

**3. You have three AI-drafted SCQAs for a CFO pre-read. Draft A reads most punchily; Draft B surfaces the master-data gap at the pivot; Draft C's Complication, if you delete it, still leaves the Answer following straight from the Situation. Chapter 2 gives you four criteria for picking the honest draft. On those criteria, which draft do you pick and why?**

- A. Draft A — punchiness is the default sign the storyline will land with a time-pressed CFO.
- B. Draft B — it puts the disconfirming evidence in the Complication, which is one of the four Chapter 2 criteria; drafts whose Complication does not pivot (Draft C) or buries the counter-evidence (Draft A) are weaker on the honesty criteria.
- C. Draft C — a short Complication is a sign of elegance; the fact that deleting it does not change the Answer means the Situation is doing enough work.
- D. Pick whichever draft the model flagged with highest confidence; the model has the training-distribution advantage on register.

**4. You are rewriting a model-drafted SCQA in your voice. Chapter 2 names a specific test for whether the Complication is "doing work." Which of the following best captures that test and what to do when it fails?**

- A. Count the words in the Complication; if it is shorter than the Answer, it is doing work.
- B. If you delete the Complication sentence and the Answer still follows from the Situation alone, the Complication is decorative — rewrite it so the C → A pivot is a real pivot (given S + this C, Answer is X; without this C, Answer would be Y).
- C. If the Complication cites a specific number, it is doing work; if it is qualitative, rewrite.
- D. If the model's Complication uses your governing thought verbatim, it is doing work.

**5. A colleague argues that pre-wiring a hypothesis is ceremony: "We know what we're looking for; writing it down in advance is bureaucracy." Based on Chapter 3's three concrete payoffs, which of the following is the sharpest response?**

- A. Pre-wiring catches analytic plans that cannot discriminate between H+, H−, and H' before you burn a week; it breaks the confirmation loop by giving you a scoring rubric written before the data arrives; and it shortens the write-up because the rubric is already in place. The 30–60-minute cost returns in days saved.
- B. Pre-wiring is McKinsey tradition; the bureaucracy critique is valid for AI-era engagements, which should instead rely on model-generated running critique.
- C. Pre-wiring is a form of risk management for the partner; it is primarily about auditability, not about the analysis itself.
- D. Pre-wiring is only useful when the hypothesis is quantitative; for qualitative hypotheses the signal lists are implicit.

**6. Chapter 3 names a specific failure mode in which the "counter-hypothesis" (H') list a team writes down is really just the negation of H restated. Which of the following correctly captures the Chapter 3 distinction and the fix?**

- A. H': "AI-forecasting does not improve inventory ≥ 2%" is a counter-hypothesis because it specifies a threshold.
- B. H': "the client cannot capture the gains because of a specific structural reason (e.g., unreconciled master-data hierarchies)" is a real counter-hypothesis — a different explanatory frame with its own signals, not the absence of H's effect. The fix for a ¬H-shaped H' is to force a different explanatory frame.
- C. There is no meaningful distinction; "H is false" and "H' is true" are equivalent in the pre-wiring frame.
- D. The counter-hypothesis should be whichever hypothesis the model proposes first when asked for alternatives.

**7. You ask an AI co-pilot at the end of a long drafting session "any concerns with my hypothesis?" and get back a hedged, polite list of generic risks. Chapter 4 names three mechanisms that make the model's default posture agreement. Which of the following best captures the mechanisms and the design implication for a sharper sceptic prompt?**

- A. The model is biased toward agreement by alignment training; the fix is to use an uncensored model.
- B. The model defaults to agreement because of instruction-following gradient, statistical completion pressure toward confirming continuations, and inability to see outside your frame. The design implications are to change the stated task to "argue against me," pull against the completion distribution with a specific adversarial frame (pre-mortem / hostile reviewer / counter-hypothesis / outside-view), and run the prompt in a fresh session so the drafting session's earlier agreement does not contaminate the critique.
- C. The model agrees because it does not have enough context; the fix is to paste more of the engagement's materials into the same session.
- D. The model agrees because you asked in a conversational register; the fix is to use a formal tone.

**8. Chapter 4 triages each sceptic-prompt critique into one of four buckets: strengthen, yield, document, reject. A critique lands in reject — but you cannot write a one-sentence justification for the rejection. By Chapter 4's discipline, what does that tell you and what should you do?**

- A. The critique is wrong — rejection is the default when a sentence does not come to mind.
- B. The critique is wrong — write the justification in the deliverable's caveats instead.
- C. The rule is that if you cannot write the justification sentence, upgrade the critique from reject to strengthen or document. The missing sentence is where confirmation bias sneaks back in; the safeguard is the honesty discipline that refuses the quiet reject.
- D. Run the sceptic again in the same session and hope the model drops the critique.

**9. Chapter 5 gives the AI co-pilot a *bounded* role at each of the three daily touchpoints. Which allocation of roles matches the chapter's design?**

- A. Morning: expansive brainstormer (generate the day's plan). Afternoon: client-voice reader. End-of-day: narrow sceptic.
- B. Morning: narrow sceptic (one weakest-link constraint; not an inventory of risks). Afternoon: drafting assistant for the day's findings paragraph, consultant rewrites in voice. End-of-day: client-voice reader prompted as the specific named client sponsor, consultant judges on-axis / drift / reframe.
- C. Morning: drafting assistant for the SCQA. Afternoon: expansive brainstormer for next-day work. End-of-day: narrow sceptic ranked list.
- D. Any role at any touchpoint; the point is that AI is "in the room" at each beat, not that its role is bounded.

**10. Your end-of-day sanity check comes back as "drift" — today's findings paragraph does not bend the engagement toward the client's stated problem. Chapter 5 says most drifts are not findings, but occasionally drift *is* the finding. When drift appears to be real (the client's question needs reframing), which of the following is the chapter's disciplined move?**

- A. Quietly reframe the question in tomorrow's morning review and reshape the pre-wiring; wait to tell the partner until the next weekly beat so you have more evidence first.
- B. Pull the work back to the charter; drift is always an anchoring error, never a finding.
- C. Name the drift in writing with its cause; verify the reframe against a Chapter 4 sceptic prompt specifically on "should we reframe from X to Y?"; walk it to the partner the same day or first-thing next morning (they own the client relationship and decide whether to raise it at steering); and update the governing thought, pre-wiring, tree, and SCQA as the start of a new hypothesis-testing cycle, not a cosmetic edit.
- D. Ask the AI co-pilot to generate the reframed question and treat its answer as the new charter.

---

## Answer key

1. **B.** Chapter 1's widen–prune–structure loop is deliberately asymmetric: the model widens, the consultant prunes and structures. Giving the model your governing thought in the widen prompt is an explicit negative constraint — the prompt skeleton says *"Do not use any specific hypothesis I may hold. I will prune for that myself"* — because the governing thought is the scalpel in the prune pass, not an input to widening. Accepting a single AI-drafted tree collapses the three passes into one and is named in the Motivation as "the trap."
2. **B.** Chapter 1's "ME failure — overlapping branches" example is this exact tree: *acquisition / retention / pricing* with *lapsed-customer re-acquisition* under acquisition overlaps with *retention*. The chapter explains why AI drafts over-generate with synonyms and near-duplicates — fluency and completeness are rewarded, disjointness is not. Chapter 1, "MECE, the two tests the model fails at."
3. **B.** Chapter 2's four criteria are: *pivot really pivots*, *disconfirming evidence in the Complication*, *confidence matches evidence*, *audience register fits*. Draft B wins on criterion 2 (disconfirming evidence at the pivot). Draft C fails criterion 1 (deleting the Complication still leaves the Answer following from the Situation — the C → A pivot is decorative). Draft A's punchiness is a trap — "resist the urge to pick the one that reads best." Chapter 2, "Picking the honest draft."
4. **B.** Chapter 2, "SCQA, briefly — the shape it must land": *"If removing the Complication beat does not change the Answer, the Complication is not doing work. A real Complication is the pivot: given the Situation plus this specific Complication, the Answer is X; without the Complication, the Answer would be Y."* Length, number content, and governing-thought verbatim use are not the test.
5. **A.** Chapter 3, "Why pre-wire — the three concrete payoffs" names exactly these three: catching plans that cannot discriminate before you burn a week, breaking the confirmation loop with a rubric written before the data arrives, and shortening the write-up. The chapter also states the 30–60-minute cost returns in days saved. B, C, and D each mis-frame the chapter's argument.
6. **B.** Chapter 3, "The three-list format" and "Starter guidance" (in Exercise 03 and the chapter example): H' must be *"not the negation of H, but a competing world."* A ¬H-shaped H' is named as the most common failure; a real H' names a different explanatory frame — e.g., master-data unreconciliation blocks the gain — which generates its own discriminating signals.
7. **B.** Chapter 4, "Why the model agrees by default — three mechanisms": instruction-following gradient, statistical completion pressure, and bounded framing. The chapter's design responses: change the stated task to "argue against me" (the four sceptic prompts), name the framings explicitly to pull against the completion distribution, and use fresh sessions to prevent drafting-session contamination (Chapter 4, "Prompt contamination and session hygiene").
8. **C.** Chapter 4, "Triage: three buckets" (plus reject): *"Rejecting is where confirmation bias sneaks back in. The honest discipline is: if you reject a critique, write down why in a sentence; if you cannot write the sentence, upgrade it from reject to strengthen or document."* The missing justification is the signal that the reject was not honestly reasoned.
9. **B.** Chapter 5, "The co-pilot's specific role at each touchpoint": morning is a *narrow sceptic* with a hard one-link constraint (not an inventory); afternoon is a *drafting assistant* whose first draft the consultant rewrites in voice (Chapter 2 honest-voice move); end-of-day is a *client-voice reader* prompted as the specific named sponsor. The chapter names "co-pilot creep" as the failure mode when roles widen; bounded roles are the fix.
10. **C.** Chapter 5, "When drift is the finding": name the drift in writing with its cause, verify with a Chapter 4 sceptic prompt specifically on the reframe, walk it to the partner the same day or first-thing next morning (they own the client relationship), and treat the reframe as the start of a new hypothesis-testing cycle — updating the governing thought, pre-wiring, tree, and SCQA. A is explicitly ruled out ("Do not quietly reframe without them"); B over-generalises; D collapses the consultant's judgement into the model.

---

*Change log — v0.1, quiz-01-hypothesis-driven-consulting-with-ai-copilots.*
