# Exercise 03 — Cross-Interview Synthesis Matrix

**Estimated effort:** 3 hours.

## Objective

Build the [Chapter 4](../04-interview-to-insight-artifacts-summary-matrix-and-sentiment-map.md) cross-interview synthesis matrix end-to-end across a small bundle of coded interviews. Operate Shape B-corpus to propose cross-interview themes; apply Shape F patches as new interviews are added; preserve divergence as its own cell state; carry every cell to a verbatim-verified quote with a timestamp; derive draft finding sentences for the rows that have crossed the strength threshold. The target output is a **matrix in workpaper form** with rows, columns, cells, strength labels, and draft finding sentences, plus a short **synthesis memo** summarising what the matrix shows at the engagement's current state.

The point of the exercise is to practise the synthesis-under-supervision move — letting the model propose cross-interview structure while the consultant decides which rows are findings, which divergences are preserved, and which strengths have been earned.

## Prerequisites

- [Chapter 3](../03-ai-assisted-thematic-coding-under-supervision.md) and [Chapter 4](../04-interview-to-insight-artifacts-summary-matrix-and-sentiment-map.md) of this module.
- An enterprise or no-train-tier AI assistant that can take a long structured input (NotebookLM preferred; Claude Projects or ChatGPT with multi-file upload acceptable).
- **A bundle of 3–5 verified coded interview summaries.** In order of preference:
  - *(a)* interviews from your own engagement, each coded via [Exercise 02](exercise-02-thematic-coding-with-provenance-check.md);
  - *(b)* interviews from a past engagement you can re-process under the Chapter 2 data-handling posture;
  - *(c)* public-domain interview sets (earnings-call Q&As from peer companies; policy-hearing transcripts on a shared topic; a set of long-form podcast interviews on a common theme) coded via Exercise 02 first;
  - *(d)* a synthetic bundle you (or the model) write to a shared engagement context, with the synthetic provenance clearly marked on every file.
- A workpaper folder with `summaries/` (the verified per-interview summaries from Exercise 02), `prompts/`, `runs/`, `matrix.md` (or a spreadsheet file in a shared tool), `synthesis-memo.md`, and `patches/` to retain the Shape F patch history.

## Steps

1. **Catalogue the bundle.** In a one-line table at the top of `matrix.md` (or a header sheet in the spreadsheet), list each interview by ID, interviewee role (non-attributed), date, charter-relevance, and the issue-tree sub-branch it pressure-tested. This is the column header set for the matrix.
2. **Run Shape B-corpus.** Prepare `prompts/shape-b-corpus.md` as a Shape B-corpus prompt populated with the engagement context and the bundle of verified summaries. Run against your chosen tool with all the summaries as input. Save raw output verbatim to `runs/{tool}-{YYYY-MM-DD-HHMM}.md`. Shape B-corpus should return cross-interview themes (convergent / divergent), single-anchor themes, and a stakeholder-sentiment pass per theme.
3. **Audit the proposed themes.** Before translating anything into matrix rows, audit the proposed themes for the Chapter 3 failure modes at the *cross-interview* scale:
   - *merged across interviews*: theme description stitches quotes from different interviews into a composite; verify each quote individually against its own transcript via the per-interview summaries.
   - *framework-smuggled*: theme labels import vocabulary the interviewees did not use.
   - *single-anchor inflation*: theme claimed as cross-interview but only one interview actually bears it when quotes are checked.
   - *sentiment averaged*: the sentiment read smooths real divergence into a single label.
   Note each category in `patches/audit-shape-b-corpus.md` with the specific proposed theme and the finding.
4. **Translate surviving themes into matrix rows.** For each kept theme, write a row with: theme name (in the interviewees' own words where possible), issue-tree sub-branch, convergent / divergent marker, strength (*strong / moderate / weak / single-anchor*), one cell per interview carrying one of {empty, quote with timestamp, paraphrase, disconfirm}, and a draft finding sentence. Fill the cells by walking back to each per-interview summary and its underlying transcript; do not accept the model's cell populations without the walk-back.
5. **Incremental patch simulation.** Pick one interview to add *as if it were new* (hold it aside from the Shape B-corpus input in Step 2, or pretend one of the interviews arrived last). Run Shape F against the matrix and that interview's coded output. Save the raw patch to `patches/shape-f-{new-interview-id}.md`. Audit the proposed patch against the same failure modes as Step 3. Apply the patch by hand to `matrix.md` and note any patch elements rejected and why.
6. **Mark strength transitions.** Where adding the new-interview quotes crosses a strength threshold (single-anchor → moderate on a second interview joining; moderate → strong on the Nth interview joining, where N is set by your engagement's definition), update the strength label and note the transition in the row's notes column. Strength is a consultant-owned judgement, not a model-proposed label.
7. **Preserve divergence.** For every *divergent* theme, verify both sides of the divergence have at least one verbatim-quoted cell. If one side has only paraphrases, decide whether the engagement needs to re-interview or scope the row out until it can be supported bi-directionally. Record in `matrix.md` row-notes.
8. **Draft finding sentences for rows at *strong* and *moderate* strength.** Each sentence is one or two lines and states the finding as it would appear in a client-facing deliverable (role-level attribution, honest sample size). Do not promote single-anchor rows to findings.
9. **Write the synthesis memo.** `synthesis-memo.md` is a one-page narrative on top of the matrix: what the matrix shows at the engagement's current state; which 3–5 rows are the load-bearing findings; which 1–2 divergences are themselves the finding; which single-anchor rows are the leads that want more interviews; which proposed themes were purged and the pattern of the purges. Treat the synthesis memo as the engagement-team briefing document, not the client-facing deliverable.

## Starter guidance

- Keep the matrix in a format you can audit a cell at a time. A Markdown table in a shared repo is fine; a spreadsheet is fine; a Notion / Confluence table is fine. Avoid formats where the cell contents collapse under their own weight (slide-shape matrices; mind-maps). The matrix is a workpaper, not an exhibit.
- The Shape B-corpus pass is where the "two-report, one-source" failure mode from [`mod-103/02`](../../mod-103-ai-augmented-research-and-competitive-intelligence/02-source-triangulation-and-the-verification-loop.md) reappears at the interview scale. A proposed theme may be cited across several interviews with the same anchor quote in each — because the model used the same template. Verify each anchor independently against its own transcript.
- Single-anchor themes are often where the richest finding lives, *when* another interview has not yet corroborated them. Treat them as leads, flag them in the memo, and if the engagement can commission one more interview specifically to pressure-test a lead, consider it.
- Divergence is often what the client's leadership team has not talked about openly. Treat divergent rows with special care; they are sometimes the single most actionable rows on the matrix, because the engagement can surface the disagreement into a steering-committee conversation the client has been avoiding.
- If the model proposes a strength label (*strong / moderate / weak*), ignore it. Strength is your call; the model does not have the corpus-level mental model you have.
- For Step 5 — the patch simulation — set a "cognitive hold-out" if your engagement does not have a genuine new interview. Pick an interview; pretend you have not read it; run Shape F as if it were new. The exercise is in the patch-application discipline, not in novelty.

## Acceptance criteria

The deliverables are complete when:

- The matrix catalogues all 3–5 interviews with role, date, and sub-branch.
- `prompts/shape-b-corpus.md` is a Shape B-corpus prompt with the four parts explicit.
- `runs/` contains the raw Shape B-corpus output verbatim with run metadata.
- `patches/audit-shape-b-corpus.md` records the audit against the four cross-interview failure modes with the specific findings per proposed theme.
- `matrix.md` (or the spreadsheet) has: a column per interview; a row per surviving theme; cells populated by hand from each per-interview summary and the underlying transcript; strength labels assigned by the consultant; divergence preserved as a cell state; draft finding sentences for *strong* and *moderate* rows.
- `patches/shape-f-{new-interview-id}.md` contains the raw Shape F patch for the simulated new interview; the applied-patch state is reflected in `matrix.md`; rejected patch elements are noted.
- Strength transitions are logged in row notes with the transition reason.
- `synthesis-memo.md` is one page, names 3–5 load-bearing findings, names 1–2 load-bearing divergences, and summarises the Shape B-corpus purge pattern.
- No theme on the matrix carries framework vocabulary the interviewees did not use.

## Stretch goals

- **Draft the stakeholder-sentiment map.** From the Shape B-corpus sentiment pass and the matrix, draft the map (Chapter 4 shape) with each interviewee placed by anchoring quote. Produce both the working-file version (named stakeholders) and the exhibit version (non-attributed; recognition-test discipline applied). This feeds directly into a Chapter 5 voice-of-stakeholder exhibit.
- **Design the one-minute walk-back.** For one row on the matrix at *strong* strength, write out the one-minute walk-back a partner would run: *slide → exhibit footnote → matrix row → matrix cell → transcript passage*. If any step is slower than a click or a scroll, note why and fix the artifact (not the walk-back script). This is the Chapter 4 provenance-chain discipline operated in reverse.
- **Compare Shape B-corpus to a human-only synthesis.** Produce a parallel synthesis memo *without* running Shape B-corpus — read all the per-interview summaries by hand and write down the themes you see. Compare the two memos: which themes the model surfaced that you missed; which themes you surfaced that the model did not; which themes the model confabulated that you would not have proposed. Note the pattern.
- **Draft the hostile-reviewer briefing.** On one page, write the partner-level briefing for the partner pre-read: the three findings most likely to be challenged, the strongest piece of evidence for each, the honest limitation on each (sample size, divergence, single-anchor). This is a direct input to the Chapter 5 recognition-test pass and the mod-109 engagement-team sign-off chain.
