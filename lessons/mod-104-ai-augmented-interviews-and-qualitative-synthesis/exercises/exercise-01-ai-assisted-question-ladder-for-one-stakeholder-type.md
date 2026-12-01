# Exercise 01 — AI-Assisted Question Ladder for One Stakeholder Type

**Estimated effort:** 2 hours.

## Objective

Operate the Chapter 1 question-ladder discipline end-to-end on a single scoped interview: write the context block that anchors the ladder on an issue-tree branch and a hypothesis under test; run Shape D to widen the candidate question set with AI; prune and order to a one-page discussion guide; cross-check against the engagement charter one-liner. The target output is the **finished one-page discussion guide** that you would carry into the interview, plus the workpaper artifacts (context block, raw AI-widened candidate set, pruning notes) that let an engagement partner audit how the guide reached its final shape.

The point of the exercise is not to conduct an interview. It is to practise the *commissioning and pruning* move — handing a scoped job to the model such that (a) the candidate set is genuinely wider than you would have produced yourself, (b) the disconfirming-shape questions are in the set, and (c) the finished ladder is in your own voice and short enough to read in the room.

## Prerequisites

- [Chapter 1](../01-the-ai-augmented-interview-lifecycle-question-ladders-and-live-support.md) of this module.
- Access to at least one enterprise or no-train-tier AI assistant that can take a long structured prompt (Claude, ChatGPT, or Gemini is fine; NotebookLM is less suited because Shape D is a widening generation, not a corpus-grounded read).
- A concrete engagement context. Pick from (in order of preference):
  - *(a)* an issue-tree branch from [Exercise 01 of mod-102](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/exercises/exercise-01-issue-tree-with-ai-generated-candidate-branches.md) that you have tied to a hypothesis;
  - *(b)* a `projects/` outline in this track (e.g. [`project-101-ai-augmented-strategy-diagnostic`](../../../projects/project-101-ai-augmented-strategy-diagnostic/));
  - *(c)* a sector-realistic engagement you build from scratch, using one of the three archetypes in [`mod-101/01`](../../mod-101-role-ladder-and-engagement-contract/01-level-30-scope-and-the-ladder-around-you.md).
- A specific **stakeholder type** to target: role + seniority + any known disposition toward the engagement thesis. One stakeholder type only; this exercise is single-ladder.
- A workpaper folder where you can keep `context-block.md`, `prompts/shape-d.md`, `runs/`, `discussion-guide.md`, and `pruning-notes.md`.

## Steps

1. **Write the context block.** On one half-page: the engagement charter one-liner; the issue-tree sub-branch(es) this interview pressure-tests; the specific hypothesis under test, phrased as the if/then from [`mod-102/03`](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/03-hypothesis-pre-wiring-with-expected-signal-lists.md) ("*if the answer is X, what we expect to see / not see*"); the interviewee's role + seniority + disposition; the interview length and the time budget inside it (rapport, substantive, wrap). Save as `context-block.md`.
2. **Craft the Shape D prompt.** Fill in the Shape D skeleton from Chapter 1 with your context. Keep the four parts (role / context / task / constraints) explicit and keep the disconfirming-shape requirement in the task. Save as `prompts/shape-d.md`.
3. **Run Shape D.** Paste into your chosen tool. Request 15–25 candidate questions grouped by sub-theme. Save the raw output verbatim to `runs/{tool}-{YYYY-MM-DD-HHMM}.md`. Do not edit the output in the file.
4. **Audit the candidate set.** Before pruning, scan the raw output for: (a) questions that assume a quantitative figure the context did not give you; (b) questions that import framework vocabulary the engagement is not using; (c) leading or double-barrelled questions; (d) explicit disconfirming-shape questions (there should be at least one per sub-theme — if not, the model failed the constraint and the prompt or the context block needs to be rewritten before you keep going). Note each in `pruning-notes.md` with the category.
5. **Prune and order.** Reduce to 8–15 questions that will fit the substantive time budget. Keep at least one disconfirming-shape question. Order broad-to-narrow within sub-themes and safe-to-probing overall; close with the "what else should I be asking a {role} about this that I have not asked?" question. Note the cut rule you used per dropped question in `pruning-notes.md`.
6. **Rewrite in your own voice.** Walk each kept question and rewrite it so it sounds the way *you* would ask it — short sentences, one idea per question, no AI-smooth phrasing. Attach probes as sub-bullets for the 2–4 questions that deserve a two-step follow-up.
7. **Write the one-page discussion guide.** The finished `discussion-guide.md` has the top block (3–5 lines of context the interviewer re-reads at the top of the call), the ladder in order, and the closing block (the "what else" question; a one-line reminder to run the Chapter 2 consent script). It fits on one page because that is what you will read in the room.
8. **Cross-check against the charter.** Walk the finished guide against the charter one-liner. Any question that does not, directly or indirectly, serve the charter is a question you are spending the interviewee's time on for its own sake. Strike, or justify explicitly in `pruning-notes.md` why it stays.

## Starter guidance

- The hardest step is (6), the voice rewrite. The AI-widened candidate set almost always carries a slightly generic, consulting-voice rhythm — questions that start with "could you walk me through" or "how would you characterise". Those can be fine; rewritten in your voice they are often "tell me about {specific}" or "what did {specific} look like last quarter?". The goal is not better questions; it is questions that sound like you asking them.
- The disconfirming-shape question is the one most often cut by novice consultants because it feels adversarial. Keep at least one. Frame it as curiosity, not challenge — "is there a part of your operation where this is *not* the case?" works better than "but isn't the opposite true?".
- If the model refuses or truncates for your long prompt, do not strip the constraints to appease it. Shorten the context block if needed; keep the negative constraints.
- Do not aim for exactly 15 questions. The target is "the ladder you will actually ask in the time you have." If you can only honestly ask 8, write 8. Over-stuffing the guide is a common failure; interviewees detect when you are rushing them.
- If your context stakeholder is a role you have not interviewed before, consider a short Shape C widen first (from [`mod-103/01`](../../mod-103-ai-augmented-research-and-competitive-intelligence/01-commissioning-the-ai-research-assistant-stack.md)) to generate a candidate set of sub-themes this role is likely to have views on, then run Shape D against the tightened sub-theme set.
- Keep every file. The raw AI output is the provenance trail; the pruning notes are your audit; the finished guide is the artifact you bring into the room.

## Acceptance criteria

The deliverables are complete when:

- `context-block.md` names the charter one-liner, the issue-tree sub-branch(es), the if/then hypothesis, the interviewee role + seniority + disposition, and the interview time budget.
- `prompts/shape-d.md` is a Shape D prompt with the four parts explicit and the disconfirming-shape requirement in the task.
- A raw AI output file exists in `runs/` verbatim with its run metadata (tool, model / version if surfaced, subscription tier, date-time).
- `pruning-notes.md` records: (a) audit notes against the four categories in Step 4; (b) the cut rule used per dropped question; (c) justification for any question that stays despite a weak charter link.
- `discussion-guide.md` is one page, has a top-block context (3–5 lines), has 8–15 questions grouped by sub-theme in order, carries at least one disconfirming-shape question, and closes with the "what else?" question and a consent-script reminder.
- The discussion guide is readable in the room — short sentences, one idea per question, in the interviewer's voice.
- A one-line provenance footer on the guide notes which Shape D run it was derived from and the date the guide was finalised.

## Stretch goals

- **Run Shape D through a second independent tool.** Compare the two raw candidate sets on sub-theme coverage, framework-vocabulary smuggling, and disconfirming-question coverage. Do not merge the candidate sets into a longer one; use the comparison to tighten the final ladder.
- **Build two ladders for two stakeholder types.** Pick a second stakeholder (different function, different seniority) on the same issue-tree branch and run the exercise again. Compare the two finished guides for how differently the same sub-branch is probed when the room has a CFO in it vs. a frontline manager; note which sub-questions carried across and which did not.
- **Draft the pre-call brief.** On a single sheet, write the two-paragraph pre-call brief the consultant will read in the 15 minutes before the call: the three things they most want to learn, the two questions they are *holding back* for the end, and the one disposition read they want to come out of the call with. This is the pre-call artifact Chapter 1 names but does not operate in depth.
- **Carry forward to Exercises 02–04.** If your context is a real engagement you are working on, run the interview against this guide and keep the transcript / notes — they are the corpus for [Exercise 02](exercise-02-thematic-coding-with-provenance-check.md) and feed into the matrix for [Exercise 03](exercise-03-cross-interview-synthesis-matrix.md). The guide you build here is how the module's full exercise chain starts to stitch together.
