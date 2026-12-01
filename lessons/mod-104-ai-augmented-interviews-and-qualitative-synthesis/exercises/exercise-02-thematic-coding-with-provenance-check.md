# Exercise 02 — Thematic Coding with a Provenance Check

**Estimated effort:** 3 hours.

## Objective

Run the [Chapter 3](../03-ai-assisted-thematic-coding-under-supervision.md) five-step coding loop over a single interview transcript end-to-end: commission Shape B-interview; verify every proposed quote verbatim; verify every proposed theme traces to the transcript; purge confabulated and framework-smuggled themes; write up the kept themes in your own voice. The target output is a **verified coded summary** of one interview plus a **purge log** that names what the model proposed, what you kept, and what you discarded and why.

The point of the exercise is to feel the specific AI-failure modes thematic coding produces — in particular the slightly-paraphrased quote and the framework-smuggled theme — and to build the operational muscle of the verbatim-verification pass. A consultant who has purged confabulated themes with their own eyes on a real transcript is a consultant who will not trust the next model-drafted theme without checking.

## Prerequisites

- [Chapter 3](../03-ai-assisted-thematic-coding-under-supervision.md) of this module; the operating rule at its head is the invariant this exercise operates.
- An enterprise or no-train-tier AI assistant that can take a long text input (NotebookLM is strongly preferred because it is grounded; Claude Projects, ChatGPT with a file upload, or a bespoke RAG you control are also fine). The free consumer tiers are not acceptable for real client transcripts under the Chapter 2 data-handling posture; for learning, if you are working against a synthetic transcript, any tool is fine.
- A **transcript**. Pick, in order of preference:
  - *(a)* a transcript from a real interview you conducted with explicit consent and under a no-train posture (ideally one tied to your [Exercise 01](exercise-01-ai-assisted-question-ladder-for-one-stakeholder-type.md) guide);
  - *(b)* a publicly available interview transcript appropriate for your engagement context (a transcribed earnings-call Q&A section, a public policy-hearing transcript, a long-form podcast transcript on a relevant topic) — treat it as if it were an interview for coding purposes, and do not pretend its participants consented to use you did not have;
  - *(c)* a synthetic transcript you write (or ask the model to produce) for a specific engagement context, 20–40 minutes long with 2–5 themes buried in natural-shape dialogue; be explicit that it is synthetic in all downstream files so it does not get mistaken for real data later.
- A workpaper folder with `transcript.md` (or the transcript file in its native format with timestamps visible), `prompts/shape-b-interview.md`, `runs/`, `verification/`, `summary.md`, and `purge-log.md`.

## Steps

1. **Prepare the transcript.** Clean obvious artifacts (speaker misattribution, dropped words) by hand. Confirm any Chapter-2 scrubbed sections are absent. Version-stamp the file (`transcript-v1.md`). If you are working from a synthetic or public transcript, note the provenance in a header line.
2. **Craft the Shape B-interview prompt.** Fill in the Shape B-interview skeleton from Chapter 3 with the engagement charter one-liner, the issue-tree sub-branch, the hypothesis under test, and the interviewee role. Keep the negative constraints — in particular, *do not paraphrase inside a quote*, and *do not import framework vocabulary*. Save as `prompts/shape-b-interview.md`.
3. **Run Shape B-interview.** Run the prompt against your chosen tool with the transcript as input (upload to NotebookLM, as a file in Claude Projects, etc.). Save the raw output verbatim to `runs/{tool}-{YYYY-MM-DD-HHMM}.md`.
4. **Verify every quote verbatim.** For each quote the model proposed, open the transcript, find the timestamp or locator, and compare word-for-word. For each quote, record in `verification/{run-id}.md`:
   - *proposed quote* (verbatim from the model output),
   - *transcript passage* (verbatim from the transcript at the timestamp),
   - *verdict*: *match* / *light cleaning needed* / *material-cleaning (i.e. a paraphrase disguised as a quote)* / *misattributed timestamp* / *confabulated (no supporting passage found nearby)*,
   - *disposition*: keep as-is / rewrite to verbatim / drop.
5. **Verify every theme traces back.** For each proposed theme, read the kept quotes in their transcript context. Record:
   - whether the theme is *supported by at least one verbatim-verified quote in context*,
   - whether the theme imports *framework vocabulary the interviewee did not use* — if so, propose a replacement label in the interviewee's own words,
   - the *theme verdict*: keep / rewrite-label / purge,
   - the *theme-level disposition*: with final label, final quotes list, and *supporting / disconfirming / orthogonal* marker against the hypothesis under test.
6. **Write the verified coded summary.** Produce `summary.md` in the Chapter 4 per-interview summary shape (header, context block, themes with inline verbatim quotes and timestamps, signals and disconfirming notes, follow-ups, provenance line). Draft in the model's voice if useful via Shape E; rewrite in your own voice. The summary is 1–2 pages.
7. **Fill the purge log.** `purge-log.md` names every proposed theme and quote that did not survive, categorised by the failure modes from Chapter 3 (confabulated quote / slightly-paraphrased quote / composited quote / confabulated theme / framework-smuggled theme / sentiment-overreach / single-anchor inflation). The log is short; one line per purged item is enough, plus a two-sentence note at the bottom on which failure modes this tool / run produced most of.
8. **Spot the single-anchor warning.** For every theme that stands on exactly one quote, mark it *single-anchor* in both the summary and the purge-log note. In a cross-interview setting this would be a lead; in this single-interview exercise, name it as such.

## Starter guidance

- The temptation during Step 4 is to read the proposed quote and the transcript passage, decide they *mean the same thing*, and mark *match*. The exercise is about catching the cases where they do not. Treat any word change — including a filler word — as *light cleaning needed* and record the exact words.
- Material-cleaning cases (a hedge dropped, a qualifier lost, a stronger-weaker swap) are the ones that matter for the exercise's learning goal. Look for them deliberately; they tend to cluster in the model's most "quotable" sentences.
- When a theme survives Step 5 but the label uses framework vocabulary, rewrite the label *before* carrying it into the summary. If the interviewee said *"we're drowning in Excel"*, the theme label is *"drowning in Excel"* (or *"spreadsheet overload"*), not *"data maturity stage 1"*.
- The sentiment-overreach check is sometimes the hardest to see because the sentiment label often reads right. The test: does the quoted word carry the sentiment on its own? If you had to read the quote to someone with no context, would they describe the speaker as the sentiment says? If no, the sentiment is interpolation.
- If the model proposes a composited quote (two passages stitched into one sentence with no indication of a time-gap), split it with an explicit `[...]` or use only the longer / more load-bearing half. Composite quotes are hard to defend in a quote-check email.
- Do not try to fix everything by re-prompting. For this exercise, accept the first-pass output, do the verification pass by hand, and record the failures. Re-prompting can mask the exact category of failure you are trying to learn to detect.

## Acceptance criteria

The deliverables are complete when:

- `transcript-v1.md` exists with provenance in the header and any scrubbed sections removed.
- `prompts/shape-b-interview.md` is a Shape B-interview prompt with the four parts explicit and all the negative constraints from Chapter 3 carried through.
- A raw output file exists in `runs/` with run metadata (tool, model / version if surfaced, subscription tier, date-time).
- `verification/{run-id}.md` has one entry per proposed quote with the four fields (proposed, transcript, verdict, disposition) populated.
- `summary.md` is a 1–2 page per-interview summary in the Chapter 4 shape, with every quote verbatim-verified against the transcript, every theme traced to a verbatim-verified quote, and a provenance line.
- `purge-log.md` names every proposed theme and quote that did not survive, categorised by Chapter 3 failure mode, with a short tool-level note at the bottom.
- Single-anchor themes are explicitly flagged in both the summary and the purge-log note.
- No theme in the summary carries framework vocabulary the interviewee did not use.

## Stretch goals

- **Triangulate inside the corpus — run the same transcript through a second independent tool.** Produce a second `runs/` file and a second `verification/` file. Compare the two tools' proposed theme sets on (a) which themes appear in both, (b) which quotes were cited by both, (c) which proposed quotes were real vs. confabulated by each tool. Note the tool-level pattern in `purge-log.md`.
- **Carry a disconfirming-evidence hunt.** For the hypothesis under test, pick the strongest disconfirming theme / quote the transcript carries (even if the model did not flag it) and write a half-page note on how the finding sentence should change if this disconfirming evidence is load-bearing. This is the Chapter 3 "minority view is data" discipline applied inside a single interview.
- **Draft the quote-check email.** For the one quote you most want to use in a client-facing exhibit, draft the 100-word quote-check email the Chapter 5 recognition test calls for. The email is the operational prep for Exercise 04's consent-script companion.
- **Carry forward to Exercise 03.** Keep the verified summary; it is the first row-set for the cross-interview matrix. Coding three or four interviews this way in parallel gives you the real input for the next exercise.
