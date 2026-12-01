# Exercise 01 — AI-Drafted Market Sizing with Verified Numbers

**Estimated effort:** 3 hours.

## Objective

Operate the Chapter 1 → Chapter 2 pipeline end-to-end on a single market-sizing workstream: commission the AI-drafted sizing structure, source the inputs, write and reperform the arithmetic, cross-check via a second method, and ship a verified sizing figure with the number-verification working paper that justifies it. The target output is a **sizing exhibit** (one chart or one table — not a slide deck) and a **number-verification workpaper** (from [Chapter 2](../02-the-number-verification-discipline.md)) that a sceptical partner could walk back from the exhibit to raw sources in under a minute.

The point of the exercise is not to be right about the market size. It is to practise the *commissioning-and-verifying* move such that an AI-drafted sizing — which produces a plausible answer in under a minute — becomes a defensible sizing that would survive partner scrutiny. The reproducible analytical path, not the central number, is the deliverable.

## Prerequisites

- [Chapter 1](../01-commissioning-ai-drafted-quantitative-analysis.md) and [Chapter 2](../02-the-number-verification-discipline.md) of this module; [Chapter 3 Pattern 1](../03-the-consulting-analysis-patterns.md#pattern-1--market-sizing-bottom-up-and-top-down) in particular.
- Access to at least one enterprise or no-train-tier AI assistant that supports in-chat code execution for arithmetic (Claude with code execution, ChatGPT with Advanced Data Analysis, or Gemini with Code Interpreter — a text-only chat is acceptable but forces the arithmetic to be hand-run or run in a separate spreadsheet).
- A concrete sizing question. Pick from (in order of preference):
  - *(a)* a sub-branch from [Exercise 01 of mod-102](../../mod-102-hypothesis-driven-consulting-with-ai-copilots/exercises/exercise-01-issue-tree-with-ai-generated-candidate-branches.md) that implies a market-sizing need;
  - *(b)* the specialty-coffee subscription example used throughout the module chapters;
  - *(c)* a sector-realistic sizing question you build from scratch, with a specific geography, year, and business decision the sizing supports.
- A workpaper folder where you can keep `question.md`, `prompts/shape-p1.md`, `prompts/shape-p2.md`, `prompts/shape-p3.md`, `runs/`, `workpaper.xlsx` (or `.csv` or `.ipynb`), `exhibit.png` (or `.md`), and `provenance-log.md`.
- Access to at least three primary data sources for the sector you pick (a government statistics site, an industry association or market-research summary the model can find, and a public competitor filing or vendor site).

## Steps

1. **Write the sizing question.** On one half-page, write: the business decision the sizing supports (one sentence); the specific market being sized (geography, year, denomination, segment); the issue-tree branch this sizing pressure-tests (if the sizing is part of a wider engagement scaffold) or a one-sentence hypothesis if standalone; the available data sources with access paths. Save as `question.md`. *This is the Chapter 1 "business question in one sentence" discipline applied to a sizing-specific workstream.*
2. **Run Shape P1 — draft the sizing structure.** Craft the [Shape P1 prompt from Chapter 1](../01-commissioning-ai-drafted-quantitative-analysis.md#shape-p1--the-draft-the-structure-name-the-inputs-i-need-prompt) with your context, asking for a *bottom-up sizing tree* with every leaf named as a quantity, labelled with a unit, and labelled with which available source supplies it (or flagged `NO SOURCE`). Save the prompt as `prompts/shape-p1.md`. Paste the raw output to `runs/shape-p1-{tool}-{YYYY-MM-DD-HHMM}.md` verbatim.
3. **Run Shape P1 again — top-down.** Re-run Shape P1 with the task adjusted to produce a *top-down* category chain (global or continental market × category share × sub-category × geographic share). The two sizings must use *different* top-level denominators — if the bottom-up starts from "US coffee-consuming households" and the top-down starts from "global coffee market", the triangulation has a chance of being real. Save the raw output similarly.
4. **Source the leaves.** For every leaf in both trees, find a primary source and record it in the workpaper per the [Chapter 2 column schema](../02-the-number-verification-discipline.md#the-workpaper-shape): `id`, `label`, `value`, `unit`, `vintage`, `source`, `source_class`, `computation`, `depends_on`. Any leaf flagged `NO SOURCE` either gets sourced or gets dropped from the structure; do NOT fill a leaf with a model-generated figure. Where a leaf can only be sourced to a secondary (a market-research summary rather than the raw survey), note the limitation in `verification_notes`.
5. **Run Shape P2 — the arithmetic.** With all leaves sourced and populated, run [Shape P2](../01-commissioning-ai-drafted-quantitative-analysis.md#shape-p2--the-write-the-code--formula-against-named-inputs-prompt) in the environment that matches the workpaper (spreadsheet formulas, Python, or SQL). The model produces the chain of formulas with per-line source references. Save the prompt and the raw output; paste the formulas into the workpaper.
6. **Reperform via a different path.** Run the arithmetic again, independently, via a different mechanism. If the primary path is a spreadsheet, rerun as Python. If the primary is Python, hand-compute on a scratch pad for the final figure and reconcile. The two paths must use the same sourced inputs and agree to the penny (modulo documented rounding).
7. **Reconcile bottom-up and top-down.** Compute the gap between the two central estimates. If they diverge by more than, say, 25%, locate the input most likely driving the divergence (walk back through the leaves). Note where both methods share a load-bearing input — that overlap compresses the triangulation.
8. **Run Shape P3 — hostile pre-flight.** Feed the model the two structures and their arithmetic and run [Shape P3](../01-commissioning-ai-drafted-quantitative-analysis.md#shape-p3--the-critique-the-structure-as-a-hostile-reviewer-prompt), asking it to prioritise failure modes. Expect at least one of: a hallucinated denominator you missed; a vintage mismatch; a shared-assumption triangulation; a unit error. Address each in the workpaper (add a verification step, source a replacement input, qualify the exhibit footnote).
9. **Draft the exhibit.** The exhibit shows both estimates and their band — a horizontal bar from downside to upside with both the bottom-up and the top-down central estimates marked; or a side-by-side table. Headline: the *band*, not either central point. Footnote: the key sources, the vintage, the limitations, the shared-assumption qualifier if relevant.
10. **Write the provenance log.** `provenance-log.md` records: the AI tool and model version for each Shape P1/P2/P3 run; the date of each run; the sources touched; the verification steps performed; the partner-walk-back readiness statement. The log is what a partner spot-audit reads first.

## Starter guidance

- The hardest step is (4), sourcing the leaves. The AI-drafted structure will typically have 7–12 leaves, and the honest answer is that at least 2–3 of them do not have a clean primary source; they have a secondary or a judgement range. That is not a failure — that is the *honest* state of most market sizings. Record the limitation in `verification_notes` and carry it to the exhibit footnote.
- Do not accept a leaf because "it looks like a reasonable number for the sector". The model is excellent at producing plausible-looking numbers; plausibility is not the test. Primary source is the test; where unavailable, named limitation is the test.
- If the model produces a top-down chain that lands at the same figure as the bottom-up by using the same underlying household-count or category-share figure, that is the shared-assumption failure mode — the "two methods agree" claim is weaker than it looks. Note it in step 7 and address it with a different top-down approach.
- Run the model's Shape P3 pass *before* you draft the exhibit. The hostile-review pass should change what the exhibit says; if it does not, the review was performative.
- Keep the chat / tool-run transcripts. The provenance log references them; the workpaper is the citable artifact; the chat history is the audit trail.

## Acceptance criteria

The deliverables are complete when:

- `question.md` names the business decision, the market scope (geography / year / denomination / segment), the hypothesis or issue-tree branch, and the available sources.
- `prompts/shape-p1.md`, `prompts/shape-p2.md`, and `prompts/shape-p3.md` carry the four-part prompt shape (role / context / task / negative constraints) with your context explicit.
- `runs/` has at least one raw-output file per Shape P1 (bottom-up and top-down), Shape P2, and Shape P3, each with tool / model / date metadata.
- `workpaper.xlsx` (or equivalent) has every leaf with the full [Chapter 2 column set](../02-the-number-verification-discipline.md#the-workpaper-shape) populated. No leaf has a value without a source; no leaf has a secondary source without a `verification_notes` entry explaining the limitation.
- The bottom-up and top-down central figures are recorded, their gap is quantified, and any shared-assumption overlap is explicit in the workpaper.
- The arithmetic has been reperformed via a different path (spreadsheet checked in Python, or vice versa) and the two paths agree.
- `exhibit.png` (or a markdown description) shows the *band* as the headline, not either central point. The footnote names sources, vintage, and limitations.
- `provenance-log.md` records the tool runs, source touches, verification steps, and a readiness statement: *"the exhibit is ready for the partner walk-back test"* or, if not, what is still missing.
- You can, in a dry-run against yourself or a study partner, walk from any number on the exhibit back to raw inputs in under a minute.

## Stretch goals

- **Second-tool triangulation.** Run Shape P1 (bottom-up or top-down) a second time in a different AI tool (if the first was Claude, run the second in Gemini or ChatGPT). Compare the two structures: which drivers did only one tool surface? What do the differences imply about the model's priors for this sector?
- **Sensitivity on the headline.** Extend the exhibit with a one-way sensitivity table showing the central estimate at the low / mid / high of the three most-important inputs. This is a bridge to [Exercise 03](exercise-03-cost-reduction-waterfall-and-sensitivity.md) and sets up [Exercise 04](exercise-04-scenario-band-and-uncertainty-exhibit.md).
- **Analyst scoping pack.** If this were a real engagement with an analyst on the team, write the [Chapter 5 scoping pack](../05-build-vs-commission-delegation.md#the-scoping-pack-what-the-consultant-hands-over) you would hand the analyst to produce the workpaper. The pack takes under two hours; the move is to practise the commissioning layer, not the IC layer.
- **Hostile-reviewer walkthrough.** Partner with another learner and have them run the partner walk-back test against your exhibit: they pick numbers at random and you walk them to source. Note any walk-back that took over a minute and tighten the workpaper accordingly.
