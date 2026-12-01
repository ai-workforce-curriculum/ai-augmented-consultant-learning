# Exercise 02 — Exhibit Honesty Review (Tufte / Knaflic Style)

**Estimated effort:** 3 hours.

## Objective

Operate the [Chapter 2](../02-exhibits-that-pass-the-tufte-knaflic-bar.md) exhibit-honesty discipline end-to-end against five AI-drafted exhibits on a single data set. Produce: the data and the data question written out; five raw AI-drafted charts (three candidates for one headline exhibit plus two single-shot exhibits across different chart types); a critique sheet applying the three honesty tests and the six AI-specific failure modes to each; one rewritten exhibit that would ship to a steering committee; and a short reflection on where the model's first-pass defaults were honest vs. dishonest.

The deliverables are: `data.md` (the data set and the five data questions), `runs/` (the raw AI outputs — code or image per chart), `critique.md` (the per-chart Tufte-bar critique), `final-exhibit.(png|svg|pdf)` (the rewritten headline exhibit), `final-exhibit-caption.md` (its action-title annotation), and `reflection.md` (what the exercise taught you about model defaults).

## Prerequisites

- [Chapter 2](../02-exhibits-that-pass-the-tufte-knaflic-bar.md) of this module (three tests; six AI failure modes; six-question chart-choice walk; the commissioning prompt).
- Working familiarity with Tufte's *The Visual Display of Quantitative Information*, Knaflic's *Storytelling with Data*, and Cleveland's hierarchy of perceptual encodings (position > length > angle > area > colour). If any of this is new, read Knaflic Chapters 1–3 before starting.
- A current-generation AI assistant that supports in-chat code execution for plotting (Claude with code execution, ChatGPT with Advanced Data Analysis, or Gemini with Code Interpreter) *or* in-chat image generation of charts, *or* a spreadsheet-native AI (Copilot in Excel, Gemini in Sheets).
- A concrete data set. Pick one of:
  - *(a)* A verified workpaper from your own engagement (preferred — real numbers, real decisions). Strip the client identifying information if you are working outside an enterprise tier.
  - *(b)* The consolidation example data used in the Chapter 2 example (vendor-mix cost, Zendesk, Claude Enterprise), extended to include at least one additional dimension (a segment, a time series, a sensitivity).
  - *(c)* A public data set with a defensible decision frame — e.g., OECD AI data, a single sector from BLS employment data, or a named vendor's public pricing. Cite the source in `data.md`.
- A workpaper folder with `runs/`, `prompts/`, and `drafts/` subdirectories.

## Steps

1. **Write the data and the data questions (20 minutes; no AI).** In `data.md`, record: the data set (paste the numbers or link the workpaper), the units, the vintage, the source, and **five distinct data questions** the data could answer. The five should span: (i) change over time, (ii) comparison across categories, (iii) part-to-whole, (iv) a 2-D cut (e.g., segment × region), and (v) a sensitivity or scenario band. Pick *one* of the five as the "headline" exhibit — the one you will fully rewrite in step 5.
2. **Commission three candidates for the headline exhibit (Step D1 from Chapter 2; 15 minutes).** Use the four-part prompt shape from Chapter 2 (role / context / task / negative constraints) — the task explicitly asks for three candidate charts with chart type, axes, colour-encoding rule, and annotation. Paste raw outputs (code and / or image) to `runs/headline-d1-...`. Save the prompt to `prompts/`.
3. **Commission single-shot exhibits for the other four questions (15 minutes total).** For the four remaining questions, ask the model for *the* chart (one shot each). Paste raw outputs.
4. **Critique all five charts (60 minutes).** In `critique.md`, for each chart record:
   - **Test 1 (chart type to data question).** Does the chart type match the data question? If no, what honest chart type would? Which of the model's defaults (pie > 5 slices, stacked area on time series, dual axes, etc.) did it hit?
   - **Test 2 (honest scales).** Zero baseline on bars? Honest aspect ratio? Consistent small-multiples scales? Appropriate log vs linear? Dual axes used honestly or dishonestly?
   - **Test 3 (chart junk / pre-attentive deceit).** 3D or gradients? Minimal colour palette with grey + highlight, or every series a different colour? Direct labels or legend? One annotation or many? Thin or thick gridlines?
   - **The six failure modes.** Which of the six Chapter-2 failure modes did this chart hit? Mark each on the critique.
   - **Six-question walk.** What is the data question in one sentence? Scale or change? Series count? Baseline needed? One thing to see? Could a table win?
5. **Rewrite the headline exhibit (45–60 minutes).** Pick the best of the three candidates from step 2. Execute the Chapter 2 rewrite moves: fix any failed test from step 4; apply direct labelling; set the honest baseline; reduce colour to grey + one highlight; write the one-sentence annotation that states the exhibit's claim against the governing thought. Export the rewritten chart to `final-exhibit.(png|svg|pdf)`. Write the final annotation / action-title caption to `final-exhibit-caption.md` — one sentence stating what the exhibit tells the audience, with a footnote naming source, vintage, and any gross-vs-net or shared-assumption qualifier.
6. **Model-as-reader pass (10 minutes).** Paste the rewritten exhibit back to a fresh model context and run the Chapter 2 reader prompt: *"read this chart as an exec audience would. What is the one thing it is telling you? What claim, if any, is it making that the data does not support? What would you improve for honesty, not prettiness?"* Capture the output. Address any legitimate issue; note any model-caught issue that your critique in step 4 missed.
7. **Reflection (15 minutes).** On one page in `reflection.md`, answer: Which of the six failure modes did your model hit most often? Which test (1, 2, or 3) was hardest for the model to pass? Where was the model's default *honest* without prompting? What is the one prompt-engineering move you would add to the step-2 commissioning prompt to prevent the single most common failure you saw?

## Starter guidance

- **Pick a data set that invites dishonesty.** A data set where the differences are small (3–5% deltas on a $1M baseline) will make the model's default auto-tight y-axis look most dramatic — the single most common dishonest default. If your data has only large, obvious differences, the exercise is too easy.
- **Keep the headline data question narrow.** "What is the cost delta between our current vendor mix and the two consolidation options over three years?" is sharp; "What does the data say about vendors?" is not. Sharpness in the data question is what forces the chart-type match.
- **Do not fight the model's first pass by hand-building a different chart.** Keep the model's first pass as-is, then run it through the critique. The point of the exercise is to see *what the model's defaults are* and build a reflex for catching them.
- **Record the six failure modes as you go, not after.** Create a running tally in `critique.md`. The cumulative count across five charts is the diagnostic — if auto-tight y-axis shows up on four of five, that is your single most important prompt-engineering fix.
- **The rewrite is an honesty rewrite, not a prettiness rewrite.** A chart that is *less visually striking* but *more honest* passes; a chart that is *more polished* but still has a truncated y-axis fails. Tufte's data-ink ratio is the operative test, not visual appeal.
- **For the one-sentence annotation on the headline:** make it a *claim* (what the chart tells you) not a *description* (what the chart shows). "Consolidating saves $220k over three years" is a claim; "Three-year TCO by vendor" is a description.

## Acceptance criteria

The deliverable set is complete when:

- `data.md` records the data set (or a link to it), units, vintage, source, and five distinct data questions spanning change / comparison / part-to-whole / 2-D cut / sensitivity. One is marked as the headline.
- `runs/` has raw outputs for the three headline-candidate charts (step 2) and the four single-shot charts (step 3), each with tool / model / date metadata.
- `critique.md` applies all three Chapter 2 tests and the six-failure-mode checklist to all five charts (the three candidates can share a critique entry if the same issue repeats). Each critique names the specific honest chart type where the model's choice was dishonest.
- `final-exhibit.(png|svg|pdf)` is the rewritten headline exhibit. It passes all three Chapter 2 tests on re-read. It uses grey + one highlight colour, direct labels (not legend-only), a single one-sentence annotation, zero-baselined axis (for bars), and no chart junk.
- `final-exhibit-caption.md` contains a one-sentence claim-shaped annotation plus a footnote naming source, vintage, and any gross-vs-net or shared-assumption qualifier.
- The model-as-reader pass output is saved and any legitimate issue it raised is either addressed in the final exhibit or explicitly noted in the reflection.
- `reflection.md` names: the most-hit failure mode across the exercise, the hardest test for the model, the one place the default was honest unprompted, and one prompt-engineering fix you would add.

## Stretch goals

- **Dishonest-chart gallery.** Deliberately generate the *most dishonest* chart the data could support — truncated axis, 3D, decorative trendline, dual axes with a non-correlation. Place it beside the honest rewrite. The pair is a teaching artifact for a peer or junior analyst; it makes the honesty test vivid.
- **Second-tool triangulation.** Run step 2 (headline D1) in a *different* AI tool from the one you used for the main exercise. Compare the three candidates each tool produced. Which tool's defaults were more honest on the three tests? Which failure modes were tool-specific? Note in reflection.
- **Qualitative exhibit specialisation.** Pick a non-numeric exhibit from the Chapter 2 list (2×2 matrix, decision tree, scorecard). Commission a candidate; apply the three tests specialised for qualitative exhibits (every cell is content; axes are load-bearing; AI surface good / substance weak). Add to the critique.
- **Hostile reviewer specialisation on the exhibit.** Pick a hostile persona (the client's analytics team lead, the CFO's data-sceptic chief of staff) and run the Chapter 4 pre-flight against the rewritten headline exhibit specifically. The pre-flight should find at least one issue the Chapter 2 tests did not — e.g., selective data sample, missing counter-exhibit, unqualified claim. Capture in reflection.
- **Chapter 5 provenance for the exhibit.** Draft the full provenance row for the headline exhibit — id, label, drafted_by (model + consultant), drafted_on, source, verified_by, verified_on, verification_notes (chart rewritten from model draft; direct-labelled; annotation specifies qualifier). This is the atomic shape the provenance log will take across a full deliverable.
