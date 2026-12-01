# Exercise 01 — Workshop Pre-Read Drafted With AI

**Estimated effort:** 2 hours.

## Objective

Commission a four-page workshop pre-read under the [Chapter 1](../01-the-ai-augmented-workshop-lifecycle.md) lifecycle for a concrete workshop decision. Produce: the hand-written workshop brief; three candidate framings from the AI; the chosen-framing drafted pre-read with provocations; a named-reviewer sign-off row; and the AI-use disclosure paragraph that will sit in the pre-read before the agenda. The target is not a shipped pre-read — it is a clean demonstration that you can carry the workshop's governing decision, provoke the room to disagreement, and keep the AI as drafter and yourself as author of the thinking.

The deliverables are: `workshop-brief.md`, `candidate-framings.md` (three framings with your choice marked), `pre-read.md` (your final four-page pre-read in `.md` with placeholder exhibits), `ai-use-paragraph.md` (the Chapter-5 disclosure paragraph tailored to this workshop), and `diff-note.md` (a half-page reflection on what the AI drafted well and what you rewrote).

## Prerequisites

- [Chapter 1](../01-the-ai-augmented-workshop-lifecycle.md) of this module (the four-phase lifecycle; the pre-read brief shape; the provocation discipline).
- [Chapter 5](../05-ai-disclosure-consent-and-the-data-boundary.md) of this module (the AI-use paragraph shape).
- Working familiarity with the [`mod-106`](../../mod-106-ai-augmented-deliverable-craft/) drafting loop, especially [`mod-106/01`](../../mod-106-ai-augmented-deliverable-craft/01-the-minto-standard-ai-augmented-drafting-loop.md) and [`mod-106/03`](../../mod-106-ai-augmented-deliverable-craft/03-the-one-page-exec-memo-scqa-with-ai.md). If either is new, read them before starting.
- Access to a current-generation AI assistant (Claude, ChatGPT, Gemini) at an enterprise or no-training tier; note the model and version at the top of your `runs/` folder.
- A concrete workshop to pre-read. Pick one of:
  - *(a)* A workshop you are actually running in the next 2–8 weeks (strongly preferred).
  - *(b)* A workshop you ran in the last six months that would have benefited from a sharper pre-read (strong second choice).
  - *(c)* The AI-operating-model workshop example from Chapter 1 (one-day exec workshop for a $4B diversified-industrials client), extended with your own choice of decision, participant list, and starting claims.
  - *(d)* A workshop implied by one of the three [`projects/`](../../../projects/) in this track — e.g., the diagnostic-readout workshop implied by [`project-101`](../../../projects/project-101-ai-augmented-strategy-diagnostic/).
- A workpaper folder with sub-directories for `runs/` (raw model outputs with tool/model/date metadata), `prompts/` (your prompts, so the exercise is reproducible), and `drafts/`.

## Steps

1. **Write the workshop brief (no AI; 20–25 minutes).** On one page, write the five items the Chapter 1 pre-read brief fixes: the specific decision the workshop must reach (not a theme — a decision); the participants, named with one-line role + context for each; the three to five starting claims the pre-read establishes (sentences, not topics); the one or two provocations the pre-read invites participants to arrive ready to argue; and the format constraint (four pages, firm template, three to five exhibits, one back-page AI-use paragraph). Save as `workshop-brief.md`. *Critical: the brief is hand-written before the model is touched.*
2. **Commission three candidate framings (10–15 minutes).** Craft the Chapter 1 D1 analogue prompt: three distinct framings with different top-level groupings (e.g., by decision-point, by participant role, by horizon, by driver). Each framing names the four to five page-headlines as claim-shaped sentences and names the exhibit that supports each. Paste raw output to `runs/d1-{tool}-{YYYY-MM-DD-HHMM}.md`. Mark the framing you choose in `candidate-framings.md` with a one-sentence justification.
3. **Commission the page bodies (15–20 minutes).** Pass the chosen framing to the model with a D2 prompt — draft the body text for each of the four pages (one claim per page, two to four supporting sentences, placeholder for the exhibit). Paste raw output to `runs/d2-...` and keep it unedited in `drafts/page-bodies-raw.md`.
4. **Commission the provocation page (10 minutes).** The Chapter 1 pre-read ends with a "come ready to argue" page. Prompt the model for five candidate provocations under the brief; pick two; save the three others for retro. The two chosen provocations go on the final page of the pre-read.
5. **Judge the draft (20 minutes).** Run each of the Chapter 1 pre-read tests against the drafted pages: (a) does each page support the governing decision; (b) does reading the page headlines in order give the pre-read's argument; (c) does the provocation page invite real disagreement rather than ritual engagement; (d) is the length budget respected (four pages, no bloat); (e) does the voice sound like the firm rather than the model. Write the per-page verdicts to `diff-note.md`. **At least one page should fail at least one test on a first-pass model draft** — if yours all pass, re-read more sceptically.
6. **Rewrite for voice, specificity, and participant-fit (30–40 minutes).** For each surviving page: replace model-generic noun phrases with specific ones (name the division, the vendor, the function); pin every number to a workpaper reference (notional is fine for exercise purposes — "workpaper 2026-01-10 cell X.Y"); tighten the headlines to carry the specific claim in the client's vocabulary; cut. Rewrite the provocation page so the two provocations are concrete enough that no participant could truthfully say "I don't have a view on this". Save as `pre-read.md`.
7. **Draft the AI-use disclosure paragraph (10 minutes).** Specialise the Chapter 5 pre-read paragraph for this specific workshop: name the specific AI tools in play (facilitator-side assistant model + transcription tool if any); state what each sees and does not see; state the specific opt-outs; cite the specific DPA or data-residency note the client needs. Save as `ai-use-paragraph.md`. Position in the pre-read is the back of page 1 or an inside-front-cover note.
8. **Name the reviewer (5 minutes).** Add one row to the bottom of `pre-read.md` in mod-106 Chapter 5 provenance-footer shape: drafted-by (you + named model and date), source (your workshop-brief and any workpaper refs), verified-by (a named human — for this exercise, a peer or self-verify with pause-and-re-read; in real engagement, the EM), verified-on, notes.
9. **Write the diff note (10–15 minutes).** On one page: name which framing you chose and why (link to the alternatives that lost); two kill-or-rewrite calls from step 5 with the reasoning; one place where the model's draft was genuinely better than cold-drafting would have been; one place where the provocation would not have fired in the room and your rewrite made it fire; the two unused provocations from step 4 with a note on why you rejected them.

## Starter guidance

- **The decision is the test.** A workshop pre-read that cannot name a specific decision in the first sentence of the brief is a pre-read for a seminar. If your workshop is a seminar, this exercise does not apply to it — pick a different workshop or redefine the format.
- **"Come ready to argue" is the shape, not a cliché.** Provocations that are not actually arguable ("we need to use AI responsibly") produce no useful workshop energy. Provocations that are too arguable ("firing half the division is the right answer") produce defensive energy. The sweet spot is a provocation that the smartest participant in the room would acknowledge is a legitimate question but would have a view on — and know that another participant has the opposite view. The best provocations in real pre-reads tend to name a specific tradeoff the engagement has been circling: *"the hybrid operating-model answer is the obvious one and probably wrong"* or *"the sponsor choice matters more than the model choice"*.
- **The AI will under-provoke by default.** Model-drafted provocations trend toward hedging shapes — "consider whether…". Strengthen them to statements of position. The model often will not do this on first prompt; ask it specifically to *"write each provocation as a position-taking sentence that at least one participant will want to argue against"*.
- **Use your participants' vocabulary.** If the room uses "shape" instead of "model", "picking our lane" instead of "choosing a strategy", your pre-read uses the room's words. This is the single hardest thing to extract from a first-pass model draft; plan to do it in rewrite.
- **Four pages is the band.** Pages 1 (SCQA opening framing the decision), 2 (the two or three starting claims), 3 (the one or two exhibits that anchor them), 4 (the provocation page). Any more and the pre-read becomes a report; any less and the room arrives too lightly briefed. If you think you need five, it is probably two pre-reads for two workshops.
- **Keep raw runs.** `runs/` is the audit trail, both for this exercise and for the mod-106 Chapter 5 provenance discipline in a real engagement.
- **Do not let the model pick for you.** If you ask the model which of its three framings is best, you have handed the workshop over. The choice is yours.

## Acceptance criteria

The deliverable set is complete when:

- `workshop-brief.md` names: a specific decision (not a theme); the participants with one-line role + context each; three to five sentence-shaped starting claims; one or two provocations with an explicit disagreement they invite; a four-page format constraint.
- `candidate-framings.md` contains three framings with three distinct top-level groupings (not three re-writes of one), each naming four to five page headlines and a planned exhibit. Your chosen framing is marked with a one-sentence justification.
- `runs/` has at least one raw-output file per Draft step with tool/model/date metadata.
- `pre-read.md` is four pages (as rendered — a rough length check at ~400–500 words per page is fine), with page headlines that pass the "read-the-headlines-only" test, body text in your voice (not the model's), one exhibit caption per page, one source note per load-bearing claim, and a provocation page with two concrete provocations.
- `ai-use-paragraph.md` names specific AI tools (not generic "AI"), what each sees and does not see, specific opt-outs, and a DPA / data-residency note appropriate to the client in your chosen workshop.
- A provenance footer row at the bottom of `pre-read.md` names drafted-by (you + model + date), source, verified-by (named human), verified-on.
- `diff-note.md` captures: chosen framing justification; two kill-or-rewrite calls; one model-win; one provocation-strengthening rewrite; the unused provocations with reasons.

## Stretch goals

- **Rehearse the pre-read in the voice of a specific participant.** Pick the most-sceptical participant in your participant list. Re-read the pre-read aloud as if you were them. Any page where that participant would push back on wording, specificity, or framing is a page to rewrite again. Note the edits in `diff-note.md`.
- **Draft the agenda that this pre-read sets up.** On one page, draft the workshop agenda (timeboxed, with exercise names) that this pre-read orients participants toward. The agenda is the Chapter 1 design-phase artifact. The pre-read + agenda should read as two sides of the same workshop; mismatches between the two surface what the pre-read is actually prepared for.
- **Run the mod-106 Chapter 4 hostile-reviewer pre-flight** against `pre-read.md`. Pick a specific hostile participant (the client's most-sceptical exec, the quiet VP whose assent matters). Capture the three strongest attacks and the resulting edits. Note anything the pre-flight caught that the step-5 judge step missed.
- **Draft the written-consent form** for this workshop if it includes external participants or is in a regulated industry (Chapter 5). One page, four opt-out boxes, signature line. The form is a natural complement to the AI-use paragraph.
