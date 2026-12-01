# Exercise 01 — Slide Draft With AI and Honest Rewrite

**Estimated effort:** 3 hours.

## Objective

Operate the [Chapter 1](../01-the-minto-standard-ai-augmented-drafting-loop.md) four-step drafting loop end-to-end on a five-slide recommendation deck. Produce: a hand-written brief; three candidate pyramid outlines from the model with your chosen outline marked; the full draft deck in the model's voice; the honest rewrite in your voice; a short diff note describing what you kept, what you killed, and why. The target is not a shipped deck — it is a clean demonstration that you can carry the governing thought, action-title discipline, and voice through an AI-drafted artifact without losing any of them to the model.

The deliverables are: `brief.md` (the Step-1 brief, hand-written), `candidate-outlines.md` (three outlines from Step 2, your choice marked), `draft-deck.md` (the model-drafted bodies and captions from Step 2), `final-deck.md` (your rewrite from Step 4), and `diff-note.md` (a half-page reflection on the kill / keep calls).

## Prerequisites

- [Chapter 1](../01-the-minto-standard-ai-augmented-drafting-loop.md) of this module (the four-step loop; the governing-thought discipline; the five judge tests).
- Working familiarity with Minto's SCQA, pyramid, MECE, and action-title discipline — the [`PREREQUISITES.md`](../../../PREREQUISITES.md) baseline. If any of these is new, read Minto's Chapter 1 and the summary in [`mod-101/02`](../../mod-101-role-ladder-and-engagement-contract/02-the-operating-contract-classical-canon-plus-ai-augmented-specifics.md) before starting.
- Access to a current-generation AI assistant (Claude, ChatGPT, or Gemini — enterprise tier if your engagement context requires it; the no-train personal tier is acceptable for a training exercise if no client data is involved). Note the model and version at the top of your runs folder.
- A concrete recommendation to argue. Pick one of:
  - *(a)* A recommendation you are currently drafting on a live engagement (preferred — bring the real brief).
  - *(b)* A recommendation from your most recent engagement that you would re-draft under the loop (strong second choice).
  - *(c)* The specialty-coffee subscription consolidation example used across this module's chapters, extended with your own concrete sub-claims.
  - *(d)* A synthetic engagement from one of the three [`projects/`](../../../projects/) outlines in this track.
- A workpaper folder with sub-directories for `runs/` (raw model outputs with tool / model / date metadata), `prompts/` (your prompts, so the exercise is reproducible), and `drafts/` (your working drafts).

## Steps

1. **Write the brief (Step 1 of the loop; no AI; 20–30 minutes).** On one half-page, write the five items the Chapter 1 brief fixes: the audience of record (named roles, not generic stakeholders), the single governing thought (one claim-shaped sentence), the decision the audience must leave with, the three to five sub-claims that support the governing thought (each written as a *sentence*, not a topic), and the format constraint (five slides, firm house template, one exhibit per slide). Save as `brief.md`. *Critical: the brief is hand-written before any AI is touched. If the model drafts the brief, the pyramid is the model's.*
2. **Commission three candidate outlines (Step 2 D1; 10 minutes).** Craft the D1 prompt from Chapter 1 — three distinct pyramid outlines with *different top-level groupings* (not three rewrites of one outline). Candidate groupings to choose among: by actor, by driver, by phase, by option, by trade-off, by decision-point. Paste the model's raw output to `runs/d1-{tool}-{YYYY-MM-DD-HHMM}.md` verbatim. Mark the outline you choose in `candidate-outlines.md` with a one-sentence justification for the choice.
3. **Commission the slide bodies (Step 2 D2; 15 minutes).** Pass the chosen outline back to the model with the D2 prompt — body text for each of the five slides, action-title headlines, two-to-four supporting bullets, one exhibit caption per slide. Paste the raw output to `runs/d2-...` and keep it in `draft-deck.md` unedited.
4. **Commission the exhibit captions (Step 2 D3; 10 minutes).** For every exhibit named in the draft, run the D3 prompt — one sentence per caption that states what the exhibit tells the audience about the governing thought. Paste raw output.
5. **Judge the five slides (Step 3; 25 minutes).** Run each of the five judge tests from Chapter 1 against each slide: single governing thought, pyramid shape, action titles, so-what, voice. For each slide, in `diff-note.md`, record: whether it passes each test, which specific content failed, and your kill / keep / rewrite call. **At least one slide should fail at least one test** on a current-generation model's first-pass draft; if yours all pass, re-read the drafts more sceptically — you are probably being generous to the model.
6. **Rewrite for voice and specificity (Step 4; 45–60 minutes).** For the slides you kept, execute the Chapter 1 four rewrite moves: replace model-generic noun phrases with engagement-specific ones; pin every load-bearing number and quote to a source (even a notional one for this exercise — "source: engagement workpaper X.Y"); tighten the action titles; cut. Save the result as `final-deck.md`. Keep the headline, body, exhibit caption, and source note per slide.
7. **The governing-thought reader prompt (10 minutes).** Paste the final deck into the model and ask the Chapter-1 reader prompt: *"state the governing thought of this deck in one sentence; list the three nearest alternative thoughts the deck could be making; show which slide in the current draft contradicts each alternative."* Save the output. If the model's statement of your governing thought does not match the one in `brief.md`, there is drift you did not catch; address it in the final-deck or note the gap in `diff-note.md`.
8. **Write the diff note (10–15 minutes).** On one page, summarise: which outline you chose and why; two to four kill calls you made in step 5 (what was killed, why); two to four rewrite moves you made in step 6 (what shifted, why); one place where the model's draft was better than yours would have been from scratch (genuine wins matter); one place where the governing-thought-reader prompt caught drift you missed.

## Starter guidance

- **Pick a decision that is actually contested.** If every sub-claim is uncontroversial, the deck does not need to exist; a memo would do. Picking a contested recommendation makes the governing-thought and voice tests bite. If you cannot think of a contested recommendation in your current engagement, pull one from an engagement you shipped twelve months ago — the retrospective distance makes the exercise sharper.
- **Do not let the model pick for you.** If you ask the model which of its three outlines is best, you have handed the choice back and the exercise is over. The choice is the consultant's work. (The model's opinion *about its three outlines* is a weak signal; it is biased toward whichever outline is closest to its training-data median for the topic.)
- **The judge step is where the discipline actually lives.** A rushed judge step produces a rewrite that is cosmetic; a careful judge step produces a rewrite that changes the deck. Budget at least twenty-five minutes.
- **Voice rewrite is specific.** The Chapter 1 move list — replace "the organization" with the specific team, delete "unlock" / "leverage" / "best-of-breed", tighten headlines, cut bullets — is mechanical. Do all four moves on every slide. Mechanical rewrite still produces a sharper deck than inspired rewrite applied selectively.
- **If any of the five slides is on the governing thought *but* is on a sub-claim the brief does not list**, that sub-claim either belongs in the brief (so revise the brief) or does not belong in the deck (so kill the slide). Never leave a slide whose sub-claim the brief does not endorse.
- **Keep every raw run.** The `runs/` folder is the audit trail. In a real engagement the folder would be the input to the [Chapter 5](../05-deliverable-provenance-and-the-reviewer-of-record.md) provenance log. For this exercise it is also the input to the exercise's acceptance criteria.

## Acceptance criteria

The deliverable set is complete when:

- `brief.md` names a specific audience of record (named roles), a single governing thought in one claim-shaped sentence, a specific decision requested, three to five sub-claims written as sentences, and a five-slide format constraint.
- `candidate-outlines.md` contains three distinct outlines (not three rewrites of one) with three distinct top-level groupings, and your chosen outline is marked with a one-sentence justification.
- `runs/` has at least one raw-output file per Draft step (D1, D2, D3) with tool / model / date metadata.
- `draft-deck.md` is the unedited model output for all five slides.
- `final-deck.md` has all five slides (or the surviving subset after kill calls) with: action-title headlines, body text, one exhibit caption per slide, one source note per load-bearing claim. Every slide passes the five Chapter 1 judge tests on re-read.
- Reading the headlines of `final-deck.md` in order gives the deck's full argument without needing to read the bodies (the action-title / headline-only test).
- The governing-thought-reader prompt on the final deck returns a one-sentence governing thought that matches the one in `brief.md` or the diff note explicitly addresses the drift.
- `diff-note.md` names at least two kill calls, at least two rewrite moves, one place where the model's draft was a genuine win, and one place where the reader prompt caught drift.

## Stretch goals

- **Run the Chapter 4 hostile-reviewer pre-flight** against `final-deck.md`. Pick a specific hostile persona (a named client-side sceptic or an archetypal CFO / CISO / procurement lead). Capture the three strongest attacks and the resulting edits. Note any attack the pre-flight found that the Chapter-1 judge step missed — this is diagnostic for where your judge discipline has blind spots.
- **Run the exercise a second time with a different top-level grouping.** Take your second-choice outline from step 2 and draft the same recommendation through it. Which grouping produced a sharper deck? Which produced a more resilient deck under the pre-flight? Note the answer in `diff-note.md` — the comparison is where the judgement layer of the module lives.
- **Peer-review swap.** Swap `final-deck.md` and `brief.md` with a peer in the module. Each of you plays the hostile-reviewer prompt for the other's deck live. The catch rate from a human peer vs the model's hostile pre-flight is a useful calibration for how much you should rely on each.
- **Draft the Chapter 5 provenance log for the five slides.** Even for this exercise, go through the mechanics: one row per slide plus one row per exhibit plus one row per load-bearing number. Fill in `drafted_by`, `source`, `verified_by` (self-verify under the pause-and-re-read discipline for a training exercise). The log takes 20 minutes and is the full connective tissue between this exercise and the rest of the module.
