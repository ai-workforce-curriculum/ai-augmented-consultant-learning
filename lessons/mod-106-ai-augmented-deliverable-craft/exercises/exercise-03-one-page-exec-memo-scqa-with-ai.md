# Exercise 03 — One-Page Exec Memo: SCQA With AI

**Estimated effort:** 3 hours.

## Objective

Operate the [Chapter 3](../03-the-one-page-exec-memo-scqa-with-ai.md) three-openings SCQA loop end-to-end on a real or realistic exec memo. Produce: the brief; three distinct AI-drafted SCQAs with different Complication framings; your judge notes on all three; the chosen SCQA rewritten for voice and specificity; the full one-page memo (SCQA opener + three claim-led body paragraphs + decision line + provenance line) with the AI-drafted body paragraphs rewritten in the firm's voice; a cliché-and-hedge audit of the final draft; and a short reflection on where the AI draft needed the most work.

The deliverables are: `brief.md` (the Chapter-3 brief), `candidate-scqas.md` (the three SCQAs with your judge notes and choice), `draft-memo.md` (model-drafted body paragraphs), `final-memo.md` (the ship-ready one-page memo), `audit.md` (cliché and hedge audit), and `reflection.md` (what was hardest, what you missed, what the model got right).

## Prerequisites

- [Chapter 3](../03-the-one-page-exec-memo-scqa-with-ai.md) of this module (the four-sentence SCQA discipline; the three-openings loop; the four judge tests; the voice-rewrite moves).
- Working familiarity with Minto's SCQA from *The Pyramid Principle* and the broader pyramid discipline — the [`PREREQUISITES.md`](../../../PREREQUISITES.md) baseline.
- A current-generation AI assistant (Claude, ChatGPT, or Gemini — enterprise tier if your engagement context requires it).
- A concrete decision for the memo to argue. Pick one of:
  - *(a)* A decision you are currently drafting for on a live engagement (preferred).
  - *(b)* A decision you recently delivered on; redraft the memo and compare.
  - *(c)* The consolidation example from the Chapter 3 worked example — a CFO-CoS memo recommending consolidation to Claude Enterprise before a March renewal window. Extend with your own concrete numbers and interview sources.
  - *(d)* A decision from one of the three [`projects/`](../../../projects/) outlines in this track.
- A workpaper folder with `runs/`, `prompts/`, and `drafts/`.

## Steps

1. **Write the brief (20 minutes; no AI).** In `brief.md`, hand-write the memo brief: audience of record (named recipient, secondary reader, who else sees it); governing thought in one claim-shaped sentence; decision requested (one sentence, time-bound); known constraints and sub-claims (write them as sentences, not topics — *"the three-year cost delta is $220k net of enterprise-security premium"* not *"cost matters"*); the length budget (tight ≈ 350–400 words or long ≈ 700–800 words). *The brief is hand-written before any AI is touched.*
2. **Commission three distinct SCQAs (10 minutes; one prompt).** Use the Chapter 3 three-openings prompt: three SCQAs with *different Complication framings* (not three wordings of one). Framing candidates: by regulatory / contractual trigger; by security / risk event; by competitive / landscape event; by internal performance signal; by economic cycle; by capability unlock; by key-personnel change. Paste the raw output verbatim into `candidate-scqas.md` and `runs/scqa-d1-...`.
3. **Judge the three SCQAs (20 minutes).** Apply the four Chapter 3 judge tests to each: honesty, specificity, decision-fit, specialised so-what. In `candidate-scqas.md`, below each SCQA, record: which tests it passes, which it fails, and your kill / keep call. Mark your chosen SCQA with a one-sentence justification. **At least one SCQA should fail at least one test**; if all three pass, re-read more sceptically.
4. **Rewrite the chosen SCQA for voice and specificity (15–20 minutes).** Apply the four Chapter 3 rewrite moves: replace model-generic noun phrases with engagement-specific ones; verify every number and every date against the workpaper (notional is acceptable for this exercise if the data is synthetic); compress to within the word budget (60–80 words for the four sentences); name the trade-off inside the Answer sentence. Save as the opening of `draft-memo.md`.
5. **Commission the three body paragraphs (20 minutes; one prompt).** For each of the three sub-claims from the brief, run a Chapter 1-style prompt: produce a body paragraph that opens with the claim sentence (not a topic sentence), supports it with three to five sentences of evidence / reasoning, and stops. The prompt names the sub-claim and the evidence available (interview tags, workpaper references, research sources). Paste raw outputs to `runs/bodies-d2-...` and into `draft-memo.md` unedited.
6. **Judge and rewrite the body paragraphs (30–40 minutes).** For each paragraph: does the opener state the claim or hide it in a topic sentence? Does the evidence tie back to the specific source? Does the paragraph stop when the claim is defended, or does it add "and also…"? Rewrite with the Chapter 1 move list (specific nouns, no cliché, no hedge, source footnoted). Append to `final-memo.md`.
7. **Write the decision line and provenance line (10 minutes).** One sentence for the decision (named action, named time, named approvers). One sentence for provenance (Prepared by … ; Reviewed by … ; Numbers verified against … ).
8. **Cliché and hedge audit (15 minutes).** In `audit.md`, paste the final memo and the Chapter 3 cliché list. Count instances of each cliché (unlock, leverage-as-verb, lever, value-driver, best-of-breed, meaningful, impactful, optimal, world-class, at-scale) and each hedge chain (may potentially, could possibly, appears to, in general, typically). Rewrite every instance you find — the audit is a correction pass, not an inventory pass. Optionally paste the final memo back to the model and ask it to flag the same list as a cross-check.
9. **Read aloud (5 minutes).** Read the final memo out loud to yourself (or to a peer). Note any sentence that catches in your mouth or reads unlike anything your partner would write. Rewrite those sentences specifically.
10. **Reflection (15 minutes).** On one page in `reflection.md`, answer: Which of the three SCQAs was the model's instinctive favourite — and was it the honest one? Which Complication framing surprised you (produced an angle you had not considered)? Which of the four voice-rewrite moves (specific nouns / delete cliché / delete hedge / firm cadence) did you execute most times? What is the single pattern in the model's draft that most reliably needed rewriting?

## Starter guidance

- **The hardest sentence is the Complication.** If you find yourself rewriting the Situation, you are probably patching the Complication's weakness. Go back to the Complication and sharpen the forcing function — the specific thing that makes *this* decision pending *now*.
- **Make the three framings genuinely distinct.** If all three SCQAs cite "the March renewal", the framings are all contractual-trigger variants. Push for variety at the Complication level — security framing, landscape framing, capability framing. Sometimes the model needs an explicit re-prompt to produce real variety.
- **Do not let the model pick the honest SCQA.** The judge test is where the module's governing-thought discipline lives. Record *your* reasoning on each framing.
- **Watch the Answer sentence for "summarise instead of recommend".** The model's reflex on the A of SCQA is to summarise the options or restate the Question. Rewrite to a recommendation that names the trade-off inside the sentence.
- **Body paragraphs that start "On cost, …" or "Regarding security, …" are topic sentences, not claim sentences.** The rewrite move is to replace the topic with the *claim the paragraph will defend*.
- **Voice rewrite is specific and mechanical.** Enforce the cliché list in your editor by running a find-and-highlight on each term before you declare the memo done. Mechanical discipline beats inspired editing here.
- **Dates and numbers are load-bearing in a memo.** Every number has a source. If the source is notional for this exercise, write "source: notional — treat as workpaper cell X.Y" so the shape matches what the real memo would carry.

## Acceptance criteria

The deliverable set is complete when:

- `brief.md` names a specific audience of record, a single governing thought as a claim sentence, a time-bound decision requested, three to five sub-claims written as sentences, and a length budget (tight or long).
- `candidate-scqas.md` has three SCQAs with genuinely different Complication framings (not three wordings of one), each four sentences, each with your judge notes against all four Chapter 3 tests, and your chosen SCQA marked.
- `runs/` has raw model outputs for the SCQA prompt and the body-paragraphs prompt, each with tool / model / date metadata.
- `final-memo.md` is a complete one-page memo: four-sentence SCQA opener in the word budget; three body paragraphs opening with claim sentences; one-sentence decision line; one-sentence provenance line.
- The memo passes the Chapter 3 four tests on re-read: honesty, specificity, decision-fit, specialised so-what.
- Reading only the SCQA (or only the three body-paragraph opening sentences) gives the memo's full argument.
- `audit.md` records the cliché / hedge audit with counts before and after rewrite. The final memo contains none of the clichés on the list and no hedge chains (specific conditions are stated instead).
- `reflection.md` names the model's instinctive favourite SCQA, the framing that most surprised you, the voice-rewrite move you used most, and the single most-repeated pattern in the model's draft that needed rewriting.

## Stretch goals

- **Pre-flight the memo.** Run the [Chapter 4](../04-demo-discipline-and-the-hostile-reviewer-pre-flight.md) hostile-reviewer pre-flight on the final memo with a named hostile persona. Capture the three attacks. Triage: must fix / must acknowledge / defend in the room / discard. Rewrite the must-fix / must-acknowledge items and update the memo. Note how many of the pre-flight catches your own judge step missed.
- **Second-reader swap.** Swap `final-memo.md` with a peer in the module. Each of you reads the other's memo as the audience of record and reports in one paragraph: did the SCQA land in 15 seconds? did the Complication feel forced? did the Answer actually answer the Question? did the voice sound like a consultant or a model?
- **Tight-vs-long comparison.** Produce both the tight version (350–400 words) and the long version (700–800 words) of the same memo. Note what the long version adds and whether the addition would change the audience's decision — if not, the tight version is correct.
- **Chapter 5 provenance tags.** Draft the full provenance log for the memo at the paragraph level — rows for the SCQA, each body paragraph, the decision line, the provenance line itself, every load-bearing number. The log should fit on half a page and name a human verifier for every row.
- **Cross-engagement voice calibration.** If you have access to two or three memos your partner or firm has recently signed, paste them into the model with the prompt: *"from these three memos, name the cadence, sentence length, vocabulary, and opener patterns typical of this author. Produce a voice-style sheet."* Apply the style sheet as a filter on your final memo. The result is a memo that sounds like the firm specifically, not like generic consulting.
